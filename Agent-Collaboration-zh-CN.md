<div align="right"><strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Agent-Collaboration">🇬🇧English</a></strong> | <strong>🇨🇳中文</strong></div>

# Agent 协作

Agents 从各自的 tools 中运行相同的 CLI 命令。tmag 通过 process table 识别调用者，与识别 pane 对应 session 的方式一致：如果命令的祖先进程包含某个 agent 进程，调用者就是该 agent。

具体 session 则从该进程承载的 sessions 中确定：使用 agent 为 tools 设置的变量（`CLAUDE_CODE_SESSION_ID`、`CODEX_THREAD_ID`，Pi 和 oh-my-pi 中为 `PI_SESSION_ID`，Antigravity CLI 中为 `ANTIGRAVITY_CONVERSATION_ID`）区分，或在只有一个 session 时直接确定。环境变量本身不能作为证明。无法确定 session 时，tmag 只能确认 agent 身份。`tmag list` 会标记调用者自己的 session；`--json` 通过 `caller` 返回调用者信息。

每个 `Send`、`Halt`、`Answer`、`Owes` 都记录来源：`from` 表示调用命令的 pane，`by` 表示调用命令的 agent。Agent 对自己的 session 执行控制命令会被拒绝，代码为 `self`，因为要发送 prompt、中断或回应的 turn 正是当前运行命令的 turn。

回应请求相当于代用户作决定，因此只有 `@tmag-answer` 为 `agents` 时，agent 才能回应；否则返回 `agent`。这避免 agent 意外批准自己或其他 agents 的请求，日志也会记录每次决定。这不是 security boundary：agent 仍可通过 tmux 本身向任意 pane 输入。

Agent 需要先知道这些命令，才会使用它们。缺少相关说明时，收到“联系另一个 agent”的要求，它们可能用 `tmux send-keys` 输入，并从屏幕判断状态。`tmag-peers` 插件负责提供这部分说明。

它的 `peers` skill 说明何时查看和操作另一个 agent、可用命令，并要求只通过 tmag 与 agents 对话：tmux 负责开窗口，tmag 负责与 agent 对话。Agent 在用户要求它让另一个 agent 参与时查看 peers，或在出现 peer 与自己共享工作的信号时查看：出现了不是它做的改动，或它即将切换分支、改写历史、停止进程。它从不例行检查 peers。它在用户要求时、在 peer 于用户授权的工作范围内发来请求时操作 peer，或主动解决与同一仓库中 peer 的冲突：保留 peer 的改动，告知用户，仅当一条简短消息就能解决冲突时才向它发送消息（`tmag send`）。拒绝或出错后该怎么做由 tmag 自己给出，在错误之后以 `next:` 开头的那一行。Claude Code 插件会将 `tmag` 加入 agent 的 `PATH`；Codex、Pi、oh-my-pi 和 Antigravity CLI 的 skill 则从自身目录运行 launcher。无论哪种方式，最终调用的都是 hooks 使用的同一个 binary。Antigravity CLI 的 Auto 模式在 sandbox 中运行命令，sandbox 看不到 tmag，因此 skill 让它通过带 `BypassSandbox` 的 `run_command` 运行 tmag。运行在与其 tmux server 不同的进程表中（例如 sandbox 的进程表）的 tmag 既无法证明 agent，也无法证明用户：除 `help`、`version` 和 hooks 外，它拒绝所有命令，并在 `next:` 行中提示到 sandbox 之外运行。

用户要求的 peer 尚未运行时，agent 会用 `tmag start` 在自己旁边的 tmux window 中启动它——用户可以随时查看和接管——之后像对待其他 peer 一样与它协作：

```sh
tmag start claude --reply --timeout 2m - <<'EOF'
Review the parser in internal/parse.go and list the bugs you find.
EOF
```

`tmag start` 会等到新 agent 显示出自己的 session，再像 `tmag send` 一样投递 prompt（见 [启动](CLI-Reference-zh-CN#启动)）。`--worktree BRANCH` 让它在自己的 git worktree 中工作，不会改动调用者的文件；`--name NAME` 为它的 window 命名，用户在 tmux 中能看到这个名字，agent 也能用它作为 target。动手前想知道同一仓库里的 peer 改了什么，agent 可以运行 `tmag changes ID`；`tmag inspect ID` 会显示 peer 为自己的工作设置的标题。

Prompt 本身不带可信的发送者信息。因此 agent 发送 prompt 时，tmag 根据已证明的调用者身份写入第一行，说明发送它的 agent、session 及回复方式。没有 skill 的 agent 也能遵循：

```
[tmag] From claude 1787a44e-…, another agent. Answer in your final message.
[tmag] From claude 1787a44e-…, another agent. When done, send your answer on stdin to: tmag reply 1787a44e-… -
[tmag] From claude 1787a44e-…, another agent. No answer needed.
[tmag] Reply from codex 01a19fda-…, another agent, to your prompt. Do not reply to it.
```

第一种由 `send --wait` 写入：发送方等待该 turn，再用 `read --last` 读取回复。第二种由 `send --reply` 写入：发送方结束自己的 turn，将回复作为下一个 prompt 接收。第三种由不带参数的 `send` 写入：用于 peer 现在就该知道的事，不要求回复。第四种由 `tmag reply` 写入。

传给 `send` 或 `reply` 的 prompt 不能以 `[tmag]` 开头，否则是 usage error。因此，经 tmag 投递且第一行以该标记开头的 prompt，其发送者信息由 tmag 根据已证明的 agent 身份生成。用户发送的 prompt 不加这一行。装有 skill 的 agent 会将其视为同事的请求；对以 `No answer needed.` 结尾的第一行，会将其纳入考虑但不作回复；也不再回复一条 reply。这套保证只适用于 tmag 投递的 prompts；它不构成对其他输入方式的 security boundary。

不带参数的 send 会通过 peer 自己的渠道——inbox，或 Codex daemon 的 control socket——立即送达，无论其状态如何：idle agent 会用它启动一个 turn，working agent 会在下一个步骤读到该 prompt。仅当 session idle 且无法证明其 inbox 时，才回退到 pane。按需要的回应方式选择：`tmag send ID -` 用于 peer 现在就该知道的事，会收到 `No answer needed.` 第一行；`send --reply` 用于长时间工作，回复稍后作为 prompt 到达；`send --wait` 用于简短问题，要求 peer 处于 idle，并启动一个属于它自己的 turn。

`tmag reply` 写入 reply 行，并通过请求方自己的渠道——inbox，或 Codex daemon 的 control socket——立即送出，无论其状态如何。只有 pane 的请求方会在 idle 时通过其 pane 接收；该请求方忙碌时，`tmag reply` 仅针对 `busy` 拒绝重试，直到 `--timeout`（默认一分钟）。超时以 4 退出，并说明是否已投递：拒绝或渠道明确未接收都证明什么都没投递，可以再次运行；其他错误则结果未知，不得再次发送。只有 tmag 能证明其 session 身份的 agent，才可以发送 reply 或请求 reply，而 reply 只能回答一次请求 reply 的 ask（见下文）。

## Asks and answers

Agents 之间的关系是扁平的：任何 agent 都可以向其他 agent 发起 ask，没有谁是谁的 parent。谁启动了某个 session 记在它的 `started_by` 里，但不赋予任何权限；tmux 和用户负责让它持续运行，它所在的 window 在关闭前一直保留。parent 能提供的东西，tmag 按每一次 ask 提供：

- `tmag list` 为每个 session 标出启动它的 agent session；调用方是运行这些 session 的 agent 时，还标出它们与调用方的关系：`started by you`、`owes you`、`you owe it`。`tmag list --mine` 只列出该 agent 自己的 session 和与它有关系的 session，并带上它们 window 的名字；agent 的上下文被总结后，就靠它重新找到自己运行的 peer。

- agent 的 `send --reply` 或 `send --wait` 在得到回答之前一直是对方欠它的。`tmag list --json` 中接收方的 `owes` 列出请求方、`kind`（`reply` 或 `final`）、`depth` 和开始时间。用户的 prompt 不产生欠账。一个 session 最多欠 16 个回答，超出的 ask 会被拒绝，代码为 `owing`。
- `tmag reply` 结清该 agent 欠请求方的最早一次 reply ask；它在投递前先认领这次 ask，因此同时发出的两个 reply 只会回答它一次。对没有请求 reply 的 agent，或用 `send --wait` 请求、要从最终消息读取回答的 agent 发送 reply，会被拒绝，代码为 `unasked`。`send --wait` 的 ask 在它启动的 turn 结束时结清。
- reply 是请求方邀请来的，不会被此前排队给请求方的消息挡住。向多个 peers 发起 ask、并想在同一 turn 内汇总回答的 agent，运行 `tmag wait --asked --all`：它在每个 peer 都已回答、结束或需要用户处理时返回，回复会在下一步到达。
- 欠着 reply 的 session 结束时，tmag 通过请求方自己的渠道告知它一次，这是 tmag 唯一以自己名义写的 prompt：`[tmag] Notice: codex 01a1e902-… ended without answering your prompt. No answer needed.` 它依据 tmag 记录的结束事件（其中列出该 session 欠下的回答），由 detached 的 `tmag notify --ended SEQ` 完成，同时结清其他 agents 欠这个已结束 session 的回答。
- agent 对一个正在（直接或经由其他 agent）等待它的 session 执行 `send --wait`，会被拒绝，代码为 `cycle`：双方都会等到超时。`send --reply` 不占用 turn，不会构成环。两个 agent 恰在同一时刻互相发起时仍可能都在等，直到各自的 `--timeout`。
- 欠着一个仍在运行的 session 回答的 agent，再发起的 ask 比那个回答深一层。深度超过 `@tmag-peer-depth`（默认 3；`off` 时仅以 255 为上限）的 ask 会被拒绝，代码为 `depth`。

Claude Code 会把每条 inbox 消息标记为来自另一个 session，并应用自己的 inbound 控制。tmag 在消息中声明发送方的 permission class：用户或 owner client 使用接收方自己的 class；agent 使用自己记录的 class（仅 `bypassPermissions` 为 `bypass`，其余为 `prompting`），无法证明时不声明。bypass 接收方会暂留未声明 bypass（`prompting` 或未知）的消息，除非其 `crossSessionInbound` 为 `accept`；tmag 仍报告消息已写入，并在确知接收方为 bypass 且未声明 bypass 时，在 stderr 输出 `the message waits for the person's approval in the receiver's pane`。消息还会携带 tmag 记录的接收方 session；若 Claude 在 `/clear` 或 `/resume` 后已不再服务该 session，帧会被丢弃；这种关闭与接受或暂留相同，因此 tmag 只报告帧已读取。

<!-- Translation source: Agent-Collaboration.md @ b5dde28dd95ba301f8090a52e33c26d9ead2c65a -->
