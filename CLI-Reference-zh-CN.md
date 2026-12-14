<div align="right"><strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/CLI-Reference">🇬🇧English</a></strong> | <strong>🇨🇳中文</strong></div>

# CLI 参考

Agent hooks 和装有 `tmag-peers` skill 的 agents 会自行找到插件的 binary。在 shell 或脚本中使用 `tmag` 时，将插件的 `bin` 目录加入 `PATH`。

## 使用

```console
$ tmag list
TARGET     WINDOW  PANE  AGENT   STATE                FOR  ID                              CWD
work:1.0   api     %3    claude  blocked (permission) 12s  1787a44e                        ~/src/api
work:2.0   review  %7    codex   idle                 4m   01a19fda (started by 1787a44e)  ~/src/web
work:3.0   codex   %9    codex   unknown              -    -                               ~/src/web
-          -       -     claude  working (background) 2m   5c2e90b1                        ~/src/api

$ tmag send 01a19fda --wait "Review the diff in HEAD and list risky changes"
01a19fda idle
$ tmag read 01a19fda --last    # the reply that ended its turn
$ tmag read 01a19fda --turns 3 # its last turns: prompts and replies
$ tmag send 01a19fda "The parser moved to internal/parse.go."
sent to 01a19fda (%7) seq 43

$ tmag interrupt 01a1          # stop the running turn
$ tmag request 1787 3f9c2a01b6d4             # what an open request asks
$ tmag answer 1787 3f9c2a01b6d4 allow        # or: deny --message "not now"
$ tmag read %3 --lines 40      # recent pane output
$ tmag changes 01a1            # what its directory changed against HEAD
$ tmag changes 01a1 --base main # all its branch changed since it left main
$ tmag start codex --worktree fix/login "Fix the login redirect"
$ tmag wait 1787 --for idle    # block until the session is idle
$ tmag wait --asked --all      # an agent: until every peer it asked has settled
$ tmag watch                   # JSON lines: a snapshot, then every change
```

每行对应一个运行 agent 的 pane，其后列出没有 pane 显示的 sessions，例如 Claude Code 后台 session。WINDOW 是 tmux 为该 pane 所在 window 起的名字。ID 后的标注：调用方自己的 session 标 `(you)`；其他 session 标出启动它的 agent session（`started by ID` 或 `started by you`），调用方是 agent 时还标出它与调用方的关系：`owes you`、`you owe it`。`tmag list --mine` 只列出调用方自己的 session、它启动的 session、欠它回答的 session 和它欠其回答的 session，以及显示它们的 pane；人，或 tmag 无法证明其 session 的 agent，会得到用法错误。

Target 可以是 session id 或至少 4 个字符的唯一前缀；调用方所在 tmux session 中某个 window 的确切名称，没有 window 叫这个名字时则是某个 session 的确切名称；也可以是 tmux 所称的 pane：当前 tmux server 上 tmux 接受的任何 target-pane（`%N`、`list` 打印的 `work:1.0`、`{last}`），由 tmux 自己解析；或带 socket 名称（与 `tmux -L` 相同）或路径的 `SERVER:%N`，`list` 打印其他 server 的 pane 时即用此形式。名称从不按前缀或模式匹配，多个 window 共用的名称视为有歧义；session id 及其前缀优先匹配。对尚未显示 session 的 pane 执行 `wait`，会一直等到其中的 agent 显示出 session——刚在其中启动的 agent 从第一次 hook 起就会显示；pane 消失，或像 `remain-on-exit` 保留的那样变为 dead 时，等待即结束；在此之前，其他命令对该 pane 一律以 `unbound` 拒绝。

`tmag wait [<target>...] [--asked] [--all] [--for STATES] [--timeout D] [--json]` 可同时等待多个 session：其中任意一个（或 `--all` 时全部）到达指定状态即返回。每个目标都必须已显示 session；尚未显示 session 的 pane 需单独等待。`--asked` 会加入所有欠调用方回答的 session（见 [Asks and answers](Agent-Collaboration-zh-CN#asks-and-answers)），它们结清欠调用方的每一个 ask 或进入 blocked 时即算到达；已结束的 session 也算到达。每个到达的 session 打印一行：`ID settled, STATE` 或 `ID ended`；`--json` 时输出 `{"reached":[…]}`；超时以 `4` 退出。

## 状态

无论 session 在哪里运行，其状态都只由 agent hooks 上报：

| 状态 | 含义 |
| --- | --- |
| `working` | 一个 turn 正在运行。Kind 为 `background` 表示 main agent 的 turn 已结束，但 subagents 或后台任务仍在运行。Kind 为 `compacting` 表示正在压缩上下文：对 idle session 手动 compaction 会显示 `working (compacting)`，完成后回到 idle。 |
| `blocked` | Session 等待你回应。Kind 为 `permission`（tool 或网络批准）或 `question`（也包括 Pi extension 在 turn 期间打开的任何对话框，以及 oh-my-pi 的 `ask` tool）。Agent 及其 subagents 的所有未决请求都回应后，才会离开 blocked。请求会在以下情况关闭：发起请求的 agent 已没有该 tool 的调用在运行；该 agent 的调用全部结束或 agent 停止；main agent 的 turn 结束。仍在运行的 subagent 发起的请求可超出 main turn 的生命周期。仅通过 Claude 延迟 permission 通知获知的请求（例如 sandboxed command 的网络请求）既不标识具体调用，也不标识发起的 subagent，由下一次 tool 完成来关闭。Antigravity CLI 不会把它的请求告知任何 hook，因此它的 sessions 从不显示 `blocked`。 |
| `idle` | 等待下一个 prompt。Turn 失败后 kind 为 `error`；`inspect` 和 `--json` 会显示其 `reason`。 |
| `unknown` | 尚无状态上报。Agent 尚未上报（启动、信任对话框、插件未安装），或 tmag 无法证明 pane 对应的 session 时，该 pane 显示 `unknown`。 |

Kind 是开放集合：客户端应接受自己不认识的值。Claude 的 turn 若没有 hook 上报就结束（例如按 Esc 后），下一次 `tmag list`、snapshot 或控制检查会根据 Claude 自己的 status file 结束它：tmag 记录 `Idle`，并应用与 interrupt 相同的 idle 转换。在 Claude 终端中回应的 permission 对话框也根据同一文件关闭（见[回应请求](#回应请求)）。仅读取文件中的 `sessionId`、`status`、`statusUpdatedAt` 和 `procStart`；文件缺失、不可读、属于其他 session 或格式错误时不做改变。

Session 在 agent 上报 `SessionEnd` 时结束（Pi 和 oh-my-pi 中为退出或切换到另一个 session 时）；若承载它的进程未上报就退出，也视为结束，Antigravity CLI 的 session 总是这样结束。可选的 `last_hook_at` 是 session 最近一次 hook 联系的时间，出现在 JSON 和 `inspect` 中，独立于状态的 `since`：它保存在 record 中，在没有其他变化时最多每十秒更新一次；event 携带的是变更当时的值，仅有联系不会记录 event。联系时间不能证明状态是新的，也不授予控制权限或清理资格。

## Session 与 pane

Session 与显示它的 panes 是分开的。Claude Code、Pi、oh-my-pi、Antigravity CLI session 和通过 `--no-daemon` 启动的 Codex 运行在终端自己的 agent 进程中；默认 Codex 在共享 daemon 中运行所有 threads，Claude Code 则通过 supervisor 运行后台 sessions。

后两者的 hooks 来自不属于任何终端的进程，其环境也无法指明当前 pane，因此 `tmag` 从不信任 `$TMUX_PANE`。Pane 只有在具备以下证据时才关联 session：

| Evidence | 证明方式 |
| --- | --- |
| `process` | Session hooks 是 pane 内 agent 进程的后代。适用于 Claude Code、Pi、oh-my-pi、Antigravity CLI 和 `--no-daemon` 模式的 Codex。 |
| `title-id` | Codex pane 的 terminal title 显示了 thread id。 |

关联仅在同一个 agent 进程（pid 和启动时间均相同）继续运行于 pane 时有效；对于 Codex，还要求 title 继续显示该 session。Codex pane 显示该 session 的 subagent 时，关联仍保留，view 为 `subagent`。

Bell、`prefix + A` 和 pane 边框只作用于已关联 panes；通过 pane 投递的 send 需要这种关联，而用户在工作 session 中的 prompt 或 agent 的 prompt 会走 session 自己的渠道。tmux 展示无法表达不确定性，因此不会把猜测当作事实。Thread names 来自 prompts，可能重复，不能作为证据。

Session record 列出关联到它的 panes（最多八个），以及每个关联所对应的 client process。之后的 hook 对每个 pane 通过一次受 guard 保护的 tmux 调用来更新，无需列出 panes 或 process table：仅当 pane 仍持有该关联、仍运行关联时的程序时才写入，Codex pane 还要求其 title 仍显示该 session。tmux 表明已不再持有该关联的 pane 会移出列表，完整扫描会把它确认的关联重新列入。来自 record 未列出的 pane 中 client 的 hook 走完整证明路径。

Hooks 只在 session 开始、结束和切换时 reconcile（包括 Pi 和 oh-my-pi 的事件名）；tool hooks 不执行 reconcile。读取路径仍会 reconcile：`prune`、`status`、`jump`、picker 和控制 gate 会完整执行；`list` 与 `watch` 的 snapshot 只应用 native idle 转换。Agent 退出后由 `remain-on-exit` 保留的 pane，或命令已变化的 pane，不算 live，既不显示也不计数。

对于共享 daemon 中的 Codex，需启用一次 `thread-id` title item：在 Codex 中运行 `/title`，选择 `thread-id`，Codex 自己会保存配置。此前 sessions 仍会列出状态，但 Codex panes 显示 `unknown`。手动编辑时，等效配置为：

```toml
[tui]
terminal_title = ["activity", "thread-name", "project-name", "thread-id"]
```

运行 `claude attach` 的 pane 显示后台 session，但 tmag 无法证明关联，因此 pane 显示 `unknown`，session 则单独列出。

## 控制

tmag 为所有 agents 提供相同的控制命令：`send` 发送 prompt、`interrupt` 中断 turn、`answer` 回应请求。每种操作都有相应的 gate，tmag 按 agent、runtime、调用者以及 send 请求的回应方式选择投递渠道：

| Session | `send` | `interrupt` | `answer` |
| --- | --- | --- | --- |
| Claude Code, terminal | idle 时 pane，working 时 inbox | pane | hook |
| Claude Code, background | inbox（用户的 `--wait` 不受支持） | — | hook |
| Codex, daemon (`runtime: service`) | service：idle 时 `turn/start`，active 时用已检查的 turn 执行 `turn/steer` | service | service |
| Codex, `--no-daemon` | 仅 idle 时 pane | pane | — |
| Pi, oh-my-pi, terminal | idle 时 pane，working 时 inbox | Pi：能证明 inbox 时用 inbox，否则 pane；oh-my-pi：pane，一次 Escape | — |
| Pi, oh-my-pi，为程序而运行 | — | — | — |
| Antigravity CLI, terminal | 仅 idle 时 pane | pane | — |
| Antigravity CLI, `-p` 或 `acp`（`runtime: service`） | — | — | — |

对于 `send`，用户的 prompt 只在 session idle 时通过 pane 输入，session 工作时则走 session 自己的渠道。Agent 的 prompt 无论状态都走 session 自己的渠道；仅当 session idle 且无法证明其 inbox 时，才回退到 pane。该渠道是 Claude Code 的 inbox、Pi 和 oh-my-pi 中 tmag 的 extension，或 Codex daemon 的 control socket。

Session 的 `capabilities` 列出存在可用投递渠道的操作。没有渠道可用时，以 `unsupported` 拒绝。这些能力只由 agent 和 runtime 决定，因此即使 agent 的 inbox 尚不可证明，`send` 也会出现在列表中；实际 send 仍需要可证明的渠道，或在该 session idle 时使用 pane。每次投递的输出和 event 都通过 `via` 报告所用渠道。

## 读取回复和 turns

`tmag read ID --last` 从 agent 的 transcript 中即时读取并打印该 session 最近一个 turn 结束时的回复：Claude Code 中模型用来结束该 turn 的那条 message 的文本、Codex turn 结束时的 `last_agent_message`，Pi、oh-my-pi session 文件中的最后一条 assistant message，或未调用 tool 而结束 Antigravity CLI turn 的那条回应。因 API 错误、用量上限或被打断而结束的 Claude Code turn 没有回复，被打断或失败的 Antigravity CLI turn 也没有。tmag 不保存这些内容。

它在 session 的 main agent 结束最近一个 turn 后读取，不论 subagent 等后台工作是否仍在运行，否则返回 `busy`；只读取 hooks 上报的那个 turn，并会等待几秒，让 agent 写入 turn 结束记录。Turn 结束但没有回复，或 transcript 未及时更新时，返回 `no_reply`。

此操作不需要 pane，因此同样适用于 Codex daemon 和 Claude Code 后台 sessions。`--json` 会附带 session 和 `turn`。不带 `--last` 或 `--turns` 时，`read` 打印 pane 的近期文本。

`tmag read ID --turns N` 打印 session 最近的 1 到 20 个 turn，按时间先后排列，不论 session 处于什么状态。每个 turn 先列出它的 prompts（启动它的那条，以及运行期间到达的那些，每条都以引用格式显示），再列出它的回复。`--before ID` 用于向前翻页：改为打印该 id 所指 turn 之前的 N 个 turn；transcript 中没有该 id 的 turn 时返回 `not_found`。Turn 结束后，回复就是 `--last` 读到的那条；turn 运行期间，或结束时没有回复，回复为空。Transcript 表明并非本人发送的 prompt 会标出发送者，例如 `(peer)` 表示另一个 session 的消息，`(task)` 表示后台任务的通知。每条 prompt 和回复截断到 16 KiB；一个 turn 的 prompts 只保留第一条和最后九条。tmag 不保存这些内容。`--json` 给出 session、`turns` 和 `earlier`：transcript 中在其中第一个 turn 之前还有 turn 时为 true。每个 turn 包含 `id`、`prompts`（`text`，被标记时还有 `from`）、`reply`，tmag 在 16 KiB 处截断其回复时的 `cut: true`（回复末尾的省略号并不说明这一点；`--last` 读取完整回复，并给出其 `turn`），transcript 给出时间时的 `since` 和 `until`（turn 第一行和目前已写下的最后一行的写入时间），以及 `updates`：agent 在过程中写下的、回复以外的内容，按时间先后排列，每条包含 `text`，transcript 给出时间时还有 `at`。Claude Code 的 updates 包括模型的 narration，Claude Code 会像显示正文一样显示它。每个 turn 的 updates 只保留最后 20 条，每条截断到 2 KiB，`earlier_updates` 给出被省略的条数。

## 发送 prompt

`tmag send <target> [--wait | --reply] [--timeout D] [--json] [text | -]`
默认立即投递 prompt：idle session 会用它启动一个 turn，working session 会在
下一个步骤读到它。`--reply` 以相同方式投递，并要求接收方完成后通过 `tmag
reply` 回复；这需要 tmag 能证明调用者的 session。`--wait` 要求一个属于它自己
的 turn：session 必须 idle，prompt 会启动一个 turn，命令会等待该 turn 结束或
阻塞于请求；`--timeout`（默认 30 分钟）限制这次等待。`--wait` 与 `--reply`
不能同时使用。

调用者决定由哪个渠道承载 prompt。用户的 prompt 保留用户的身份：session idle
时，它通过显示该 session 的 pane 输入（证据为 `process` 或 `title-id`），且
该 pane 的 agent 占有终端前台并显示 main agent；挂起或处于后台的 agent、显示
subagent 的 pane 都会被拒绝。session 工作时，用户的 prompt 改走 session 自己
的渠道，因此不会向忙碌的 pane 输入。Agent 的 prompt 无论状态都走 session 自己
的渠道；仅当 session idle 且无法证明其 inbox 时，才回退到 pane。该渠道是
Claude Code 的 inbox、Pi 和 oh-my-pi 中 tmag 的 extension，或 Codex daemon 的
control socket。以 `--no-daemon` 运行的 Codex session 以及 Antigravity CLI
session 除 pane 外没有渠道，因此
只在 idle 时接收 prompt；用户的 `--wait` 无法到达没有 pane 的 Claude Code
background session。

Session 不能留有尚未确认的 tmag 投递。`--wait` 的 prompt 在 agent 启动该 turn
前一直占用；异步 prompt 则在 main agent 再次上报前占用。任一标记存在期间，再次
send 会被拒绝为 `busy`；两者都会在 15 秒后释放，若拒绝或未接收任何内容的渠道证明
prompt 未投递，则立即释放。Reply 由请求方邀请而来，只受 `--wait` 的 prompt
约束。没有渠道的 working session 会被拒绝为 `busy`，而不会向 pane 输入。Agent
对自身 session 执行 send 会被拒绝为 `self`；prompt 写入前 session 结束会返回错误
`ended`。Agent 对正在等待自己的 session 执行 `--wait` 会被拒绝为 `cycle`；深度
超过 `@tmag-peer-depth` 的 ask 会被拒绝为 `depth`；对已欠 16 个回答的 session 发起
ask 会被拒绝为 `owing`。

通过 pane 投递时使用 bracketed paste，再按 Enter。内容中的控制字符会先被移除，
防止转发文本提前结束 paste 或触发按键。Agent 输入框中的现有草稿会与 prompt
拼接：两种 agent 都没有无副作用清空草稿的按键，因此 tmag 保留草稿。Hooks 也在
相同的 session lock 下更新 session，因此 prompt 启动的 turn 总是在对应 `Send`
event 之后记录。

当接收方是绕过 permission prompts 的 Claude Code session，而消息没有声明 bypass（发送 agent 记录的 class 为 `prompting` 或未知）时，Claude 会把它暂留给用户。tmag 仍会报告消息已写入，在 `send` 和 `reply` 的 `--json` 输出中加入 `"held": true`，并在 stderr 输出
`the message waits for the person's approval in the receiver's pane`：
`send` 和 `reply` 在投递行之后输出，`send --wait` 则在开始等待前输出。用户或
owner client 的消息会声明接收方自己的 class，因此不会因为这个原因被暂留。

`send --wait` 报告 session 最终到达的状态：turn 结束时为 `ID idle`；中途停于
请求时为 `ID blocked (KIND)`。不启动 turn 的输入（例如 slash command）会在 15
秒后释放 session，此时 `send --wait` 返回 `"started": false`。Session 结束时，
`wait` 和 `send --wait` 以错误码 `ended` 退出；`--wait` 在投递后超时会说明
prompt 已投递但后续结果未知，因此应再次运行 `tmag wait`，而不是重复发送。

`Send` event 在 prompt 写入前记录。写入后的明确拒绝证明什么都没投递；其他错误则
无法确认 agent 是否接收了 prompt，错误信息会说明这一点。Gate 拒绝以 `3` 退出；
渠道明确未接收或结果未知则以 `1` 退出，并由错误信息区分。

## 回复

`tmag reply <target> [--timeout D] [--json] [text | -]` 回应要求回复的 prompt，
第一行为 `[tmag] Reply from … Do not reply to it.`，并结清该 ask；没有 ask 要求的
reply 会被拒绝为 `unasked`。它通过请求方自己的渠道——
inbox，或 Codex daemon 的 control socket——立即送出，无论请求方状态如何。只有
pane 的请求方会在 idle 时通过其 pane 接收；该请求方忙碌时，`reply` 仅针对
`busy` 拒绝重试，直到 `--timeout`（默认一分钟）。只有 tmag 能证明其 session
身份的 agent 才能发送 reply。超时以 `4` 退出，并说明是否已投递：拒绝或渠道明确
未接收都证明什么都没投递，可以再次运行；其他错误则结果未知，不得再次发送。输出为
`replied to ID (CHANNEL) seq N`；通过 pane 投递时括号内为 pane id。

## 通过 Codex daemon

Codex daemon 中的 thread 通过 daemon 的 control socket（`$CODEX_HOME/app-server-control/app-server-control.sock`）接收 prompts 和中断，无论是否有 pane 显示该 thread；终端中看到的 turn 与直接输入时一致。tmag 只为单次命令连接，随后断开。

仅当 socket 对应的进程是运行该 thread hooks 的进程或其祖先进程时，tmag 才会操作。发送前还会询问 daemon：不带 `--wait` 的 `send` 接受 idle 或 active 的 thread，`--wait` 要求 idle，`interrupt` 要求 thread 正在运行。对 active thread，不带 `--wait` 的 send 会执行 `turn/steer`，并把 `expectedTurnId` 设为 tmag 已检查的 turn；只有当它仍是 active turn 时 daemon 才会接收，不匹配则以 `changed` 拒绝且不投递任何内容。idle thread 仍使用 `turn/start`。`--wait` 保留 tmag 的 idle gate，因此其 prompt 会启动自己的 turn。由于 daemon 在响应前就运行 turn hooks，tmag 会先记录 `Send` 或 `Halt` event，再向 daemon 发出请求。

第一个连接新 daemon 的客户端可能被记录为之后 threads 的 originator，因此 tmag 只连接已经运行目标 thread 的 daemon。

## 回应请求

Session 处于 blocked 时，每个未决请求都列在 `requests` 中，包含 `id`、`kind`（`permission`、`question` 或 `plan`）、相关 `tool`，以及 subagent 请求对应的 `agent`。

`tmag request` 从 agent 持有请求的地方转发请求内容、tool 及输入，仅用于展示，不存储。用 `tmag answer TARGET REQUEST allow|deny` 作决定；拒绝时，`--message` 会将说明传给 agent。问题通过 `--answers '{"question text":"chosen label"}'` 回答。

Claude Code 插件的 `PermissionRequest` hook 为 `tmag answer-hook`：它先像普通 hook 一样上报请求，然后等待 `tmag answer`，与此同时 Claude 自己的对话框仍在屏幕上。终端和 tmag 谁先回应，就采用谁的决定。在对话框中作出的回应，Claude Code 不会告知任何 hook，但其 status file 随即会显示对话框已关闭（同时打开多个对话框时，则在最后一个得到回应后才显示）：hook 随后自行关闭请求（turn 继续时记录 `Working`，turn 结束时记录 `Idle`）并退出，`answer` 对该请求返回 `changed`。选择 No 或按 Esc 时，Claude Code 会先结束 hook，下一次 `tmag list`、snapshot 或控制检查会以同样方式关闭请求。Subagent 的请求仍只在其 hooks 上报时关闭。

后台 sessions 同样会等待，因此无需终端也能回应。发生任何失败、其 agent 退出，或等待达到 3590 秒（接近一小时）时，hook 会静默退出，保留 agent 自己的对话框处理决定。`@tmag-answer` 为 `off` 时不等待；所有 agents 的 `answer` 都会返回 `unsupported`。

对于 Codex daemon 中的 thread，`answer` 在与发往 daemon 的 `send` 相同的身份验证条件下，通过 control socket 接入。Daemon 重放仍在等待的 approvals，每个 approval 标识对应的 tool call。tmag 回应与该 request 的调用相匹配的 approval（`Bash`、`write_stdin` 对应 command approval，`apply_patch` 对应 file change），待 daemon 确认解决后断开。

Codex 的 `PermissionRequest` hook 不标识具体 call，因此 tmag 将请求关联到 agent 当时正在运行的该 tool 的唯一调用。如果有多个并发调用，则其中任一个都可能在请求批准，只能在 agent 内回应（`ambiguous`）。其他 tools（例如 MCP tools）的 approvals 也只能在 agent 内回应（`unsupported`）。

Codex 在 hooks 结束后才显示对话框，因此没有 hook 在那里等待。Codex 的决定不携带 message；以 `--no-daemon` 运行的 Codex session 只能在 agent 内回应。

Pi 和 oh-my-pi 只能在 agent 内回应：Pi 的对话框属于打开它的 extension，oh-my-pi 的 approvals 和 `ask` tool 属于它自己的 UI，没有任何渠道能够触及。tmag 仍将它们报告为 requests，因此 `tmag inspect` 和提醒会显示 session 正在等待什么。Antigravity CLI 不会把它的请求告知任何 hook：这些请求只能在 agent 内回应，tmag 看不到它们。

`answer` 在 session lock 下检查 request 是否仍打开。通过 hook 回应时，hook 接受决定后才记录 `Answer`，同时关闭 request；event 报告更新后的 session，若它是最后一个请求，session 会继续工作。通过 daemon 时，先记录 `Answer` 再发送决定，此时 session 仍为 blocked；等 Codex 上报后续行为（tool call 或 agent 继续执行）后才关闭 request。Codex 0.166 接受 `decline`，尽管其 approvals 未列出该选项。

同时回应同一 request 时，一个会送达，另一个以 `changed` 拒绝。刚在终端中回应的 request 仍可能接受一个随后被 agent 忽略的决定；实际行为以接下来的 events 为准。Sandboxed command 的网络请求不会触发 hook，只能在 agent 内回应。

## 启动

`tmag start <agent|template> [--dir D] [--worktree BRANCH] [--name NAME] [--wait | --reply] [--timeout D] [--json] [text | -]`，或 `tmag start <agent|template> --resume [--dir D] [--name NAME] [--json]`，在它所在 pane 的旁边、同一 session 中打开一个 tmux window，在其中运行 agent，agent 会替换掉该 window 的 shell。`agent` 为 `claude`、`codex`、`pi`、`omp` 或 `agy`；模板是用户设置为 `@tmag-start-NAME` 的命令，第一个词必须运行其中之一，`tmag start NAME` 即运行它。新 window 获得 tmag 运行时的 `PATH`，其 shell 会从 window 打开的目录查找其中的相对路径项：window 在那里找不到其程序的 start，或模板所写路径不是可运行程序的 start，会在打开任何 window 之前作为用法错误被拒绝（以 `2` 退出），错误后一行列出这台电脑已有的 agents。在 tmag 可能新建的 worktree 中，相对路径项视为含有该程序。目录为 `--dir`，默认为该 pane 的目录；`--worktree BRANCH` 使用仓库在 `@tmag-worktrees`（默认为主 worktree 下的 `.worktrees`）下对应该分支的 worktree：git 已列出且位于该分支的那个，或由 tmag 新建（新分支从该目录的 `HEAD` 创建）。tmag 从不删除 worktree，也拒绝已存在但不是该分支 worktree 的路径。`--name NAME` 为 window 命名，否则 tmux 以 agent 命名：最多 32 个字母、数字、`-` 和 `_`，以字母或数字开头，且不能只由 session id 所用的 `0-9`、`a-f` 和 `-` 组成。该 session 中已有 window 使用的名称会被拒绝，不打开 window；tmux 在打开 window 的同时做出判断，因此两个同时进行的 start 不会都拿到同一个名称。start 之前就被占用的名称不会新建 worktree；在新建 worktree 期间被其他 window 占用的名称同样会被拒绝，错误信息会给出保留下来的 worktree。

它会等到 pane 显示出 agent 的 session，记录 `Start` 事件（谁启动、哪个 pane、哪个目录、哪个模板）；若此前没有 agent 对该 session 的 start 记下过自己，还会把发起这次 start、且 tmag 能证明其 session 的 agent session 记为它的 `started_by`，并记录 `StartedBy` 事件：以最先拿到该 session 锁的那次 start 为准；人、owner client 或无法证明身份的 agent 发起的 start 不记录，这个位置继续保留；之后像 `send` 一样交出 prompt，包括 `--wait` 或 `--reply`、第一行、义务和各道门。Codex 和 Antigravity CLI 从第一个 prompt 起才显示 session：tmag 随它们的命令先给一个固定的 prompt，待那个 turn 结束后再交出任务。prompt 及其发送者在打开 window 之前就会检查。在 `--timeout`（默认两分钟）内未显示 session 的 pane（例如停在 trust 对话框或登录上）会保持打开。`tmag start` 以 `4` 退出，JSON 错误文档的 `pane` 字段给出 tmux server 和 pane ID。客户端可以读取该 pane 的屏幕，再用 `keys` 回应对话框。立即退出的 agent 会带走它的 window，start 会说明其 window 在显示 session 之前已关闭。tmag 只根据 tmux server 自己列出的 panes 判断 window 已关闭：该 server 未列出其 panes 时（例如响应太慢），start 会继续等待，并以超时结束，同时给出其 pane。开启 tmux 的 `remain-on-exit` 时，pane 会以 dead 状态保留，start 一看到 pane 变为 dead 就如此说明，并附上 tmux 给出的退出状态；该 pane 保留 agent 打印的内容，供用户查看。agent 已启动、但 prompt 随后失败的 start，会在错误中（`--json` 时在 `started` 中）给出该 session；此时应对它运行 `tmag send`，不要再次 `tmag start`。

带 `--resume` 时，tmag 改为打开 agent 自己的会话选择器，列出它在该目录运行过的 sessions（`claude --resume`、`codex resume`、`pi --resume`、`omp --resume`，接在模板的选项之后），window 一打开即返回，打印其 pane 和目录；`--json` 时输出 `{"pane", "dir", "seq", "resume": true}`，其中 `seq` 是 window 打开前日志的序号，不含 session。用户在那里（或用 `tmag read --lines --json` 与 `tmag keys`）选择一个 session，它会像在 pane 中启动的 agent 一样显示出来：Claude Code、Pi 和 oh-my-pi 选中即显示，Codex 从选中后的第一个 prompt 起显示。不记录 `Start` 事件。resume 不接受 prompt，也不接受 `--worktree`；只有用户能操作选择器，agent 的 resume 会以 `agent` 被拒绝。Antigravity CLI 没有选择器，因此它的 resume 会作为用法错误被拒绝。

## 替用户输入

`tmag keys <target> --screen SCREEN [--text TEXT] [KEY...] [--json]` 替用户或 owner 客户端向 pane 输入，agent 不可使用（`agent`）：用于 tmag 没有对应操作的情况，例如 trust 对话框、登录或菜单。`--screen` 是 `tmag read TARGET --lines N --json` 给出的 `screen`：N 以及这些行连同颜色、光标位置和 pane 尺寸的 digest，与它打印的文本出自同一次截取；同一文档中的 `ansi`（带颜色的这些行）、`cursor`（`x,y`，pane 中的字符格，从左上角的 0,0 数起）以及 `width` 和 `height`（pane 的尺寸，以字符格计）显示 digest 所区分的内容，例如菜单当前选中哪一项，或 pane 被调整过大小。pane 折行显示的一行作为一行给出，可能长于 `width`：客户端按 `width` 折行即可画出 pane。agent 的 pane 标题说明其工作时，`title` 即 `inspect` 给出的该标题，与屏幕出自同一次截取，不属于 `screen`。输入之前，tmag 在 pane 锁内再截取一次，仅在一致时输入，否则为 `changed`；文本以 bracketed paste 粘贴、不按 Enter，随后按下这些键（`Enter`、`Escape`、`Tab`、`BTab`、`Up`、`Down`、`Left`、`Right`、`Space`、`BSpace`、`C-c`、`y`、`n`、`0`-`9`；最多 32 个，文本最多 4 KiB），在一条 tmux 命令中完成。tmux 没有“比对后输入”：agent 在其间绘制的内容仍会先到。尚未显示 session 的 pane 也可接收按键。`Keys` 事件记录 pane 和输入量，从不记录内容。

## 改动

`tmag changes <target> [--base REF] [--file PATH] [--json]` 列出 agent 目录的工作区相对 `HEAD`（尚无提交时相对空树）的改动，包括未跟踪的文件，附 git 的两字符状态，以及 git 能统计时的增删行数；列表被截断时会注明（`truncated`）。`--file` 打印单个文件的 patch，截断于 1 MiB：路径从仓库根目录起按字面理解，须是不经过符号链接的单个文件。tmag 在被询问时从 git 读取，不运行仓库配置所指定的任何程序，也不保存任何内容。

边做边提交的 agent，相对 `HEAD` 留下的改动很少。`--base REF` 指定仓库中的一个分支、tag 或 commit（例如主 worktree 检出的分支），改为与 `HEAD` 历史和 `REF` 历史的交汇 commit 比较：列表包含分支自那以后的全部改动，无论是否已提交，但不包含 `REF` 之后自己的提交；每个文件先给出它相对 base 的差异（`A`、`M`、`D` 或 `T`），再给出它相对 `HEAD` 的状态（`HEAD` 中原样存在的文件为两个空格）；增删行数和 `--file` 的 patch 也相对 base。文件列表上方会写明 base，以及 `HEAD` 自那以后的 commits，从新到旧，最多 50 个。`REF` 不对应任何 commit，或它的历史与 `HEAD` 的历史没有交汇时，报错为 `no_base`。`--json` 增加 `base`（`ref`、`commit`、`commits`，每个含 `id`、`subject` 和 `at`，以及 `earlier_commits`），并为每个文件增加 `since`。

`tmag inspect` 还会显示 agent 为自己的 pane 设置的标题，即它自述正在做的事；`--json` 中为 `title`。文本输出还会给出启动它的 agent session（`started by:`）和它欠下的每个回答（`owes:`，含请求方、类型和深度）。

## 中断

`tmag interrupt` 中断 session 正在运行的 turn，或拒绝其正在等待的请求，从而结束该 turn。对 Claude Code、oh-my-pi 和 Antigravity CLI，它通过 pane 按一次 Escape，仅在 main agent 为 working 或 blocked 且其 pane 的 agent 占有终端时执行；idle session 以 `idle` 拒绝。对于 extension 正在提供 inbox 的 Pi，tmag 改为向已证明的 inbox 发送 interrupt 请求；extension 会检查当前 session，idle 时以 `idle` 拒绝，并对运行中的 turn 调用 `ctx.abort()`，包括存在 dialog layer 的情况。若无法证明 inbox，Pi 回退到在 pane 中按 Escape。

Claude Code、Pi 和 oh-my-pi 在空输入框中连按两次 Escape 都会打开菜单，因此一次中断后，直到 agent 再次上报或经过 90 秒，都会拒绝再次中断。Codex 随后上报 `Interrupt`，Pi 和 oh-my-pi 上报被中止 turn 的结束，session 变为 idle。处于 blocked 的 Pi 或 oh-my-pi 收到 Escape 时会拒绝其对话框，并由 agent 自行决定 turn 是否继续，随后上报其结果。Claude Code 不上报，连 idle 通知也没有，Antigravity CLI 则不触发任何 hook，因此 tmag 记录已投递的结果：`Halt` event 将 session 标记为 idle，请求标记为已拒绝。

<!-- Translation source: CLI-Reference.md @ b5dde28dd95ba301f8090a52e33c26d9ead2c65a -->
