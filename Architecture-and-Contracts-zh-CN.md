<div align="right"><strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Architecture-and-Contracts">🇬🇧English</a></strong> | <strong>🇨🇳中文</strong></div>

# 架构与协议

## 设计保证

- tmux 是唯一的终端运行环境：无需 daemon、wrapper 或新的启动入口。可选的 HTTP endpoint 运行在你打开的 tmux window 中。
- Agents 通过各自插件的 hooks 上报（Pi 和 oh-my-pi 中由 extension 运行 hook，且不等待其结束），采用 fail-open 机制：`tmag` 缺失或故障不会阻塞一个 turn。普通 CLI hook 的输入读取、发现、状态更新和维护工作共享从入口开始计算的预算。2.75 秒后开始协作式取消，在正常 OS 调度下于三秒触发 fail-open 进程退出。Answer-hook 的初始化使用独立的同类短预算，之后的 permission 等待有意延长；取消时关闭其拥有的 streams，并抑制迟到的决定输出。进程被挂起或处于不可中断的 kernel 操作时，无法保证硬实时上限。
- Binary 位于插件的 TPM 目录；session 元数据和 owner 授权的独立位置见[文件与运行占用](#文件与运行占用)。Agent 接入通过各自宿主的 plugin manager 完成。tmag 不存储 prompts 或 agent 输出：经 inbox 送出的 prompt 写入 agent 自己的渠道，不保存在任何地方；仅在请求时，`tmag read --last` 和 `--turns` 才从 agent 自己的 transcript 读取回复和 turns。

## 机器可读协议

每个 JSON document 都包含 `"schema": "tmag/v2"`。

`tmag list --json` 返回所有 sessions 及运行 agent 的 panes：

```json
{
  "schema": "tmag/v2",
  "seq": 42,
  "caller": { "pane": { "server": "/tmp/tmux-1000/default", "id": "%5" } },
  "sessions": [
    {
      "id": "1787a44e-244c-4c3c-aeea-40a74ff7ef8c",
      "agent": "claude",
      "state": "blocked",
      "kind": "permission",
      "turn": "00161c25-78f9-4c24-8799-5ed63c406153",
      "since": "2026-11-03T05:20:28Z",
      "cwd": "/home/me/src/api",
      "runtime": "terminal",
      "capabilities": ["send", "interrupt", "answer"],
      "requests": [
        { "id": "3f9c2a01b6d4", "kind": "permission", "tool": "Bash", "since": "2026-11-03T05:20:28Z" }
      ],
      "transcript": {
        "path": "/home/me/.claude/projects/-home-me-src-api/1787a44e-244c-4c3c-aeea-40a74ff7ef8c.jsonl",
        "format": "claude-jsonl"
      },
      "panes": [
        { "server": "/tmp/tmux-1000/default", "id": "%3", "evidence": "process", "view": "main" }
      ]
    }
  ],
  "panes": [
    {
      "server": "/tmp/tmux-1000/default",
      "id": "%3",
      "target": "work:1.0",
      "window": "api",
      "cwd": "/home/me/src/api",
      "command": "claude",
      "agent": "claude",
      "session": "1787a44e-244c-4c3c-aeea-40a74ff7ef8c",
      "evidence": "process",
      "view": "main"
    }
  ]
}
```

`runtime` 为 `terminal` 时，session 运行在终端自己的 agent 进程中；为 `service` 时，session 运行在后台 service 中（Codex daemon、Claude Code supervisor，为程序而运行的 Pi 或 oh-my-pi：即它们自行上报的 rpc、json 和 print 模式，以及 Antigravity CLI 的 print 模式和 `acp` server）。

`transcript` 是 agent 写入 session transcript 的位置，使用 agent 自己的格式（`claude-jsonl`、`codex-rollout`、Pi 和 oh-my-pi session 文件使用的 `pi-jsonl`，或 Antigravity CLI `transcript_full.jsonl` 使用的 `agy-jsonl`）。tmag 仅报告路径，文件在第一个 turn 前可能尚不存在。`subagents` 列出 session 正在运行的 subagents。Turn 失败时，session 的 `reason` 说明结束原因，kind 为 `error`。Kind 是开放集合：客户端应接受自己不认识的值。Claude Code、Codex 或 Pi 压缩 working turn 的上下文时，tmag 会加上 kind `compacting`；对 idle session 手动 compaction 会显示 `working (compacting)`，完成后回到 idle。

`capabilities` 列出 tmag 可投递给该 session 的操作，见[控制](CLI-Reference-zh-CN#控制)；每次使用仍会重新检查 gate，使用 inbox 时还必须是 session 记录的 socket。`requests` 是 session 正在等待回应的请求，见[回应请求](CLI-Reference-zh-CN#回应请求)。`owes` 是该 session 欠那些以 `send --reply`（`kind` 为 `reply`）或 `send --wait`（`final`）向它发起 ask 的 agents 的回答，按时间先后排列：每项在 `to` 中给出请求方（`agent` 和 `session`），以及 `depth`、final ask 启动的 `turn`（session 上报后才有）和 `since`，见 [Asks and answers](Agent-Collaboration-zh-CN#asks-and-answers)。`started_by` 是第一个以 `tmag start` 启动该 session 并记下自己的、经证明的 agent session（`agent` 和 `session`），此后一直保留，模板恢复的 session 也一样；人、owner client，以及 tmag 无法证明其 session 的 agent 发起的 start 不记录它，这个位置留给之后某个 agent 的 start。Pane 的 `window` 是 tmux 当前为其 window 起的名字。Pane 没有 `session` 字段，表示其中运行的 agent 与 session 之间缺少可证明的关联。

`caller` 表示命令调用者：所在 pane，以及在 agent tool 中调用时的 `by`，含义与 events 相同。

`tmag watch` 每行输出一个 JSON document：

1. 首先输出 `{"type":"snapshot","seq":N,"sessions":[…],"panes":[…]}`。
2. 对 `seq` 之后的每个 event，输出 `{"type":"event","event":{…}}`。
3. Pane 列表变化时输出 `{"type":"panes","panes":[…]}`，包括 agent 在 pane 中启动或退出、pane 移动或关闭、pane 在 session 的 main agent 和 subagent 之间切换。

Events 包含 `seq`、`time`、`agent`、`session` 和 `event`。带有 `state` 的 event 完整报告 session：此时 `state`、`kind`、`reason`、`turn`、`cwd`、`runtime`、`transcript`、`subagents`、`capabilities`、`requests`、`owes` 和 `started_by` 表示完整当前值，省略的字段视为空值。这些内容的每次变化都会产生此类 event。

`event` 为 hook 名称（对于 Pi 和 oh-my-pi，是 tmag extension 所上报事件在 agent 中的名称）；session 结束时为 `SessionEnd`，无论 agent 如何称呼这一事件；或以下值：

| Event | 含义 |
| --- | --- |
| `Attach` | Pane（`pane`）开始显示该 session，关联证据为 `evidence`。 |
| `Detach` | Pane（`pane`）不再显示该 session。 |
| `Send` | `tmag send` 通过 `via` 指定的渠道投递 prompt：`pane` 时附带对应 pane，或通过 `service`、`inbox`；长度为 `bytes`。Agent 的 ask 会同时报告 session 及其新的欠账。 |
| `Halt` | `tmag interrupt` 通过 `pane`、`service` 或 `inbox` 投递中断。Claude Code 的 event 同时报告已变为 idle 的 session。 |
| `Answer` | `tmag answer` 通过 `hook` 或 `service` 对 `request` 投递 `decision`（`allow` 或 `deny`）。通过 hook 时，event 报告已关闭请求的 session；通过 service 时，报告的是 Codex 上报后续行为之前的 session。 |
| `Idle` | Claude 的 turn 由其 native status file 证明已结束，而没有任何 hook 上报，它留下的 permission 对话框一并关闭；event 报告 session 已 idle。 |
| `Working` | Claude 的 permission 对话框由其 native status file 证明已关闭（在 agent 中回应，turn 继续），而没有任何 hook 上报；event 报告请求已关闭的 session。 |
| `Exit` | Session 进程未上报 `SessionEnd` 就退出；session 已结束。 |
| `Owes` | Session 的欠账在其 hooks 和发给它的 prompt 之外发生变化：它的 reply 结清了一次 ask、请求方已结束，或一次未被接收的 prompt 撤回了它的 ask。报告该 session。 |
| `Start` | `tmag start` 在 `pane` 中、于 `cwd` 启动了该 session 的 agent，使用模板时带 `template`。 |
| `StartedBy` | 紧随 `Start` 之后，给出启动该 session 的 agent session，即此后的 `started_by`。完整报告 session。 |
| `Keys` | 用户通过 `tmag keys` 向 `pane` 输入：在 `bytes` 字节文本之后按了 `keys` 个键，从不记录文本。 |

`SessionEnd` 和 `Exit` 在 `owes` 中列出该 session 结束时欠下的回答。tmag 以自己名义发给请求方的通知，其 `Send` 携带 `notice`（所告知的结束事件的 `seq`），且没有 `by`。

`Idle` 和 `Working` 只读取 Claude hook 记录的 status file 中的 `sessionId`、`status`、`statusUpdatedAt` 和 `procStart`；文件缺失、不可读、属于其他 session 或格式错误时不做改变。

`Send`、`Halt`、`Answer`、`Owes` 在来源存在时携带 `from`（命令运行的 pane）和 `by`（调用命令的 agent，包括 `agent`，以及已知时的 `session`、`subagent`），见 [Agent 协作](Agent-Collaboration-zh-CN)。

变更先写入它所在的位置（session 的 record 或 pane 的 options），再记入日志，best effort：若做出变更的 tmag 进程在记日志前退出，该 session 的下一个 event 或下一个 snapshot 会报告它。客户端将 events 应用到 snapshot，并在每个 `panes` document 到达时替换 pane 列表，即可保持最新；已应用过的 event 再次到达不会产生影响。

没有 hook 的变化（pane 关闭、agent 被终止、title 显示另一个 thread）由下一次查看状态的 tmag 进程发现，`watch` 自己每两秒检查一次。

Sequence numbers 在保留的日志中连续无间隔，从日志创建时的当前时间（微秒）开始；将它们视为有序、其余不透明的整数。只要 watch 无法确认自己发出了上次以来的全部 events（例如 events 未读就被轮转移除，或日志被重建），就发送新的 snapshot 并从那里继续：每次收到 snapshot，都要同时替换 session 集合和 pane 集合，即使其中一个为空。断开后，`tmag watch --since <last seq>` 重放遗漏的 events 并发送 pane 列表；无法做到时，从新的 snapshot 开始。

Snapshot 不是 `seq` 时刻的原子快照：它在 `seq` 之后读取，可能已包含其后 events 才报告的变化，再次应用这些 events 不会改变任何内容。状态 event 的 `since` 是该状态及 kind 开始的时间。

通过 SSH，远程客户端只需运行 `ssh host tmag watch`。即使没有新内容，reader 关闭 pipe，或无终端 SSH 命令的连接断开时，watch 也会结束。

在 tmux 内，相同状态也以只读 pane options 提供，供 formats 及不运行 tmag 的脚本使用：每个已关联 pane 上的 `@tmag_agent`、`@tmag_session`、`@tmag_state`、`@tmag_kind`、`@tmag_since`（Unix seconds），以及写入时 pane 的命令 `@tmag_cmd`。例如：`tmux list-panes -a -F '#{pane_id} #{@tmag_agent} #{@tmag_state}'`。

Exit codes：`0` 成功、`1` 错误、`2` usage error、`3` 被 safety gate 拒绝、`4` 超时。使用 `--json` 时，错误也输出为 `{"schema":"tmag/v2","error":{"code":…,"message":…}}`。错误码包括 `usage`、`not_found`、`ambiguous`、`refused:unbound`、`refused:busy`、`refused:background`、`refused:subagent`、`refused:changed`、`refused:idle`、`refused:unsupported`、`refused:self`、`refused:agent`、`ended`、`no_reply`、`records_unavailable`、`timeout` 和 `error`。tmag 知道下一步该做什么时，会在 stderr 的错误之后输出一行以 `next: ` 开头的提示。

Hook 接受的内容在读取处即有上限：长于任何合法路径的路径会被丢弃，名称和 id 截断到 256 字节；一个 session 最多保留 32 个待处理 prompts，64 个 requests、运行中的 calls 和 background tasks，以及 32 个 subagents。无论 agent 发送什么，session 的 record 及其 events 都保持很小。递交后的故障另行报告为已递交但未记入日志，不会声称已撤销操作。

tmag 无法读取的 session record 不会出现在视图和 reconciliation 中，由 `tmag doctor` 报告；该 session 的下一个 hook 会重新写入它。

## Pane 与 reconciliation

Pane 只有在具备证据时才显示 session：process ancestry，或 Codex 的 `thread-id` title item。Session record 列出关联到它的每个 pane（无论在哪个 server 上），以及每个关联所对应的 client process：Attach 先把 pane 列入 record，再写入该 pane 的 options；完整扫描会把它确认的每个关联重新列入；只有当 tmux 表明 pane 已不再持有该关联时（被 Detach 清除、已关闭、随其 server 消失，或已关联到另一个 session），pane 才会移出列表。一个 record 最多列出八个 pane；显示同一 session 的第九个 pane 保持未关联。Hook 更新列出的 panes，每个 pane 一次受 guard 保护的 tmux 调用，无需列出 panes 或 process table；panes 显示的内容没有变化时，不发起任何 tmux 调用。Guard 在 tmux 内检查该 pane 仍持有这一关联、仍运行关联时的程序；Codex pane 会先读取其 title，仅当 title 仍显示该 session 时才写入。Hook 无法写入的 pane 保留在列表中，等待下一次完整扫描；hook 的 agent 是某个 pane 中的 client 而 record 未列出该 pane，或 hook 无法写入该 pane 时，hook 走完整证明路径。

Hooks 只在 session 开始、结束和切换时 reconcile，包括 Pi 和 oh-my-pi 的事件名。读取路径仍会 reconcile：`prune`、`status`、`jump`、picker 和控制 gate 会完整执行；`list` 与 `watch` 的 snapshot 只应用 native Claude idle 转换。完整执行时会先列出 panes，再重新读取 process table，因此不会用较旧的证据 detach 较新的关联。

Pane options 的 live 条件要求 pane 当前命令等于 `@tmag_cmd`，且 pane 未死亡（`pane_dead` 为 false）。Agent 退出后由 `remain-on-exit` 保留的 pane，或命令已变化的 pane，不显示任何内容，也不会计入 `#{tmag_status}`。

## 送达 inbox

`tmag send` 把 prompt 交给 session 自己的 agent，从不向忙碌的 pane 输入。它的渠道是 inbox，或 Codex daemon 的 control socket；用户的 prompt 在 session 工作时走这里，agent 的 prompt 在任何状态都走这里，仅以 pane 作为 idle 时的回退。Inbox 是 agent 为消息提供的 Unix socket：Claude Code 的 cross-session socket，或 tmag 的 extension 在 Pi 和 oh-my-pi 中提供的那个。Session 的 hooks 会记录该 socket 及提供它的进程；`send` 会连接它，并证明对端正是该进程，且仍以相同的启动时间运行（Linux 使用 `SO_PEERCRED`，macOS 使用 `LOCAL_PEERPID`），否则以 `unbound` 拒绝。在 session lock 下，record 已不再指向的 inbox 会以 `changed` 拒绝；extension 的请求会携带 session，若它已在服务另一个 session，会以 `changed` 拒绝且不投递任何内容。

Claude 消息会在 envelope 的 `from-mode` 中声明发送方的 permission class：用户或 owner client 使用接收方自己的 class；agent 使用自己记录的 class（`bypassPermissions` 对应 `bypass`，其余为 `prompting`）；无法证明时不声明。消息行还会携带 tmag 记录的接收方 session。若 `session_id` 与 Claude 进程在 `/clear` 或 `/resume` 后服务的 session 不符，Claude 会静默丢弃该帧；这种关闭与接受或暂留看起来相同，因此 tmag 只报告帧已读取，而不会声称 session 接收了它。bypass 接收方会暂留未声明 bypass 的消息；tmag 仍报告投递已写入，并在确知接收方为 bypass 且未声明 bypass 时说明消息正在等待用户在接收方 pane 中批准。

无论状态如何，agent 都会把 prompt 排入自己的队列，因此 idle session 会启动一个 turn，working session 会在下一个步骤读到它。`Send` event 报告 `via` 为 `pane`、`service` 或 `inbox`，并在写入前记录；只有明确拒绝能证明什么都没投递，其他错误则使结果未知。tmag 不保存 prompt。

Pi 的同一个 extension socket 还会接收中断请求：`{"interrupt":true,"session":ID}`。Extension 会检查当前 session：其他 session 以 `changed` 拒绝，没有运行中的 turn 以 `idle` 拒绝，不提供 abort 时以 `unsupported` 拒绝；随后 `Halt` event 报告 `via` 为 `inbox`。oh-my-pi 没有这样的 abort，仍通过 pane 按 Escape。

## 文件与运行占用

| 项目 | 位置 | 移除方式 |
| --- | --- | --- |
| tmux 插件及 `tmag` | `$TMUX_PLUGIN_MANAGER_PATH/tmux-agent-experience/`。 | 删除 `@plugin` 行，再按 `prefix + alt + u`。 |
| Agent 插件 `tmag`、`tmag-peers` | 各 agent 的插件目录；Pi 和 oh-my-pi 则按路径安装 tmux 插件中的 `plugins/pi` 和 `plugins/omp`；Antigravity CLI 则使用它复制的 tmux 插件中 `plugins/agy`。 | 通过对应 agent 的 plugin manager；Pi 和 oh-my-pi 需先于 tmux 插件移除。 |
| Pane 状态 | `@tmag_*` pane options，随 pane 消失。 | `tmag uninstall --purge`。 |
| `tmag serve` | 你保持打开的 tmux window，运行时还有 `@tmag_api_addr`。 | 关闭 window。 |
| Owner credentials | `$XDG_STATE_HOME/tmag/auth/` 或 `TMAG_AUTH_DIR`，仅元数据及验证 digest。 | `tmag auth revoke` 或 `tmag uninstall --purge`。 |
| Sessions 及 event log | `$XDG_STATE_HOME/tmag/v3/<realm>/`，默认 `~/.local/state/tmag/v3/<realm>/`。每个 live session 一个小文件；event log 包含当前文件和一个轮转文件，轮转阈值为 8 MiB。`v3` 标识 state 的布局，realm 标识 tmag 可见的 process table，按 container 或机器及 boot 区分，使共享 home 的 containers 保持 sessions 独立。 | `tmag uninstall --purge`；普通 reconciliation 不触碰其他 realms 及其他布局的 state。 |
| Locks | `<state dir>/locks/`：最多 256 个 pane locks 和 256 个 session locks，另有 event log、hook log 及 alert 命令各自的 lock。 | 在没有 agent 运行时删除 state directory：`tmag uninstall --purge` 会保留它们，供期间运行的 hooks 使用。 |
| Session 写入临时文件 | `<state dir>/sessions/<agent>/.tmp-XX`：每个 agent 最多 256 个，每个 session lock 一个。 | 同一 lock 下的下一次写入。 |
| Answer sockets | `/tmp/tmag-<uid>/`：每个正在等待的 answer hook 一个 socket。 | Hook 离开时自行移除；被终止的 hook 遗留的 socket，一分钟后由之后的 hook 移除。 |

一个 state directory 只保存一种布局的 tmag state。布局不同的 tmag 把 state 放在别处：默认目录以布局命名，因此升级会在旧 state 旁边重新开始，既不读取也不修改旧 state；sessions 会随 agents 的 hooks 上报重新出现。确认没有该布局的 tmag 再运行后，即可删除旧布局的目录。通过 `TMAG_STATE_DIR` 指定的目录只服务一种布局：跨布局升级时，请将其指向新的目录。

Session record 先写入其 lock 对应的临时文件，再 rename 覆盖 record，因此读取方看到的总是完整的旧 record 或新 record。State 目录归 tmag 独有；tmag 不防御其他程序对它的改动。

Answer hook 在 `/tmp/tmag-<uid>` 下监听自己的 socket；与 tmux 对待自己的 socket 目录一样，只有该目录完全属于当前用户时 tmag 才会使用它。Socket 名称由 state directory 和 request 推导，hook 只回应指明其 request 的消息。连接被拒绝即证明 hook 已离开。Hook 无法监听时，仍由 agent 屏幕上的对话框处理。

普通 reconciliation 不触碰其他 realms 及其他布局的 state。其他地方的 idle agents 可能数周不更新其元数据。

`tmag uninstall` 会打印准确的移除步骤。

<!-- Translation source: Architecture-and-Contracts.md @ a3eeaff2b286f73cff11162ba104428445737eb2 -->
