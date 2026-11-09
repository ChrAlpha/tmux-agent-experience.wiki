<div align="right"><strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Architecture-and-Contracts">🇬🇧English</a></strong> | <strong>🇨🇳中文</strong></div>

# 架构与协议

## 设计保证

- tmux 是唯一的终端运行环境：无需 daemon、wrapper 或新的启动入口。可选的 HTTP endpoint 运行在你打开的 tmux window 中。
- Agents 通过各自插件的 hooks 上报，采用 fail-open 机制：`tmag` 缺失或故障不会阻塞一个 turn。普通 CLI hook 的输入读取、发现、状态更新和维护工作共享从入口开始计算的预算。2.75 秒后开始协作式取消，在正常 OS 调度下于三秒触发 fail-open 进程退出。Answer-hook 的初始化使用独立的同类短预算，之后的 permission 等待有意延长；取消时关闭其拥有的 streams，并抑制迟到的决定输出。进程被挂起或处于不可中断的 kernel 操作时，无法保证硬实时上限。
- Binary 位于插件的 TPM 目录；session 元数据和 owner 授权的独立位置见[文件与运行占用](#文件与运行占用)。Agent 接入通过各自宿主的 plugin manager 完成。tmag 不存储 prompts 或 agent 输出；仅在请求时，`tmag read --last` 才从 agent 自己的 transcript 读取回复。

## 机器可读协议

每个 JSON document 都包含 `"schema": "tmag/v1"`。

`tmag list --json` 返回所有 sessions 及运行 agent 的 panes：

```json
{
  "schema": "tmag/v1",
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

`runtime` 为 `terminal` 时，session 运行在终端自己的 agent 进程中；为 `service` 时，session 运行在后台 service 中（Codex daemon 或 Claude Code supervisor）。

`transcript` 是 agent 写入 session transcript 的位置，使用 agent 自己的格式（`claude-jsonl` 或 `codex-rollout`）。tmag 仅报告路径，文件在第一个 turn 前可能尚不存在。`subagents` 列出 session 正在运行的 subagents。

`capabilities` 列出 tmag 可投递给该 session 的操作，见[控制](CLI-Reference-zh-CN#控制)；每次使用仍会重新检查 gate。`requests` 是 session 正在等待回应的请求，见[回应请求](CLI-Reference-zh-CN#回应请求)。Pane 没有 `session` 字段，表示其中运行的 agent 与 session 之间缺少可证明的关联。

`caller` 表示命令调用者：所在 pane，以及在 agent tool 中调用时的 `by`，含义与 events 相同。

`tmag watch` 每行输出一个 JSON document：

1. 首先输出 `{"type":"snapshot","seq":N,"sessions":[…],"panes":[…]}`。
2. 对 `seq` 之后的每个 event，输出 `{"type":"event","event":{…}}`。
3. Pane 列表变化时输出 `{"type":"panes","panes":[…]}`，包括 agent 在 pane 中启动或退出、pane 移动或关闭、pane 在 session 的 main agent 和 subagent 之间切换。

Events 包含 `seq`、`time`、`agent`、`session` 和 `event`。带有 `state` 的 event 完整报告 session：此时 `state`、`kind`、`turn`、`cwd`、`runtime`、`transcript`、`subagents`、`capabilities` 和 `requests` 表示完整当前值，省略的字段视为空值。这些内容的每次变化都会产生此类 event。

`event` 为 hook 名称，或以下值：

| Event | 含义 |
| --- | --- |
| `Attach` | Pane（`pane`）开始显示该 session，关联证据为 `evidence`。 |
| `Detach` | Pane（`pane`）不再显示该 session。 |
| `Send` | `tmag send` 通过 `via` 指定的渠道投递 prompt：`pane` 时附带对应 pane，或通过 `service`；长度为 `bytes`。 |
| `Halt` | `tmag interrupt` 通过 `pane` 或 `service` 投递中断。Claude Code 的 event 同时报告已变为 idle 的 session。 |
| `Answer` | `tmag answer` 通过 `hook` 或 `service` 对 `request` 投递 `decision`（`allow` 或 `deny`）。通过 hook 时，event 报告已关闭请求的 session；通过 service 时，报告的是 Codex 上报后续行为之前的 session。 |
| `Exit` | Session 进程未上报 `SessionEnd` 就退出；session 已结束。 |

`Send`、`Halt`、`Answer` 在来源存在时携带 `from`（命令运行的 pane）和 `by`（调用命令的 agent，包括 `agent`，以及已知时的 `session`、`subagent`），见 [Agent 协作](Agent-Collaboration-zh-CN)。

Session 只通过 events 改变，因此客户端将 events 应用到 snapshot，并在每个 `panes` document 到达时替换 pane 列表，即可持续更新。

没有 hook 的变化（pane 关闭、agent 被终止、title 显示另一个 thread）由下一次查看状态的 tmag 进程发现；`watch` 自己每两秒检查一次，并将变化记录为 event。即使修改状态的 tmag 进程在写日志前退出，下一个访问 session 的进程也会补记，因此 event 可能重复。

断开后，`tmag watch --since <last seq>` 重放遗漏的 events，并发送 pane 列表。如果相关 events 已被轮转移除，则重新发送 snapshot。

运行中的 watch 落后于保留的历史时，会以 `history_unavailable` 结束，而不是静默跳过。继续之前，应以新的 snapshot 替换本地状态。最后一次日志写入若被中断，会在下一次追加前修复；修复和结果不确定的恢复发布会使旧 cursors 失效，要求重新获取 snapshot。格式错误的完整记录会以 `integrity_loss` 终止读取或追加，并保留损坏文件供显式维护。

依赖历史的等待操作也会传递这些错误：当前 snapshot 无法证明过去发生了哪些状态转换或投递结果。

`tmag watch --resync` 允许运行中的 stream 通过新 snapshots 恢复。每次收到 snapshot，都要同时替换 session 集合和 pane 集合；合并会错误保留已消失的对象。Resync 在三十秒内最多尝试三次替换，若仍跟不上，则以 `history_unavailable` 结束。每次 snapshot 获取在五秒内最多重试三次。默认 stream 仍在发生这些终止性错误时结束。

Snapshots 是当前扫描并与 replay 重叠的结果，不是 `seq` 时刻的原子快照。扫描可能已包含更晚的状态：继续应用之后复制出来的 events 并跟随 stream，允许 replay 与待补日志的修复追上之前暂时重叠。

状态 event 的可选 `since` 保留状态及 kind 实际开始的时间，即使 event 因修复而很晚才追加。旧 events 可能没有此字段，从 event time 推导 `since` 仅为近似。

通过 SSH，远程客户端只需运行 `ssh host tmag watch`。即使没有新内容，reader 关闭 pipe，或无终端 SSH 命令的连接断开时，watch 也会结束。

Sequence numbers 在 state directory 生命周期内持续递增，初始值取目录创建时的当前时间。未使用的预留值可能产生合法间隔；间隔本身不能证明 events 丢失。将它们视为不透明的有序整数。保留策略和恢复会明确使 cursors 失效。来自另一个目录的 numeric cursors 若超出有效范围会被拒绝；运行中的 watch 还会独立于时钟检查日志身份。

在 tmux 内，相同状态也以只读 pane options 提供，供 formats 及不运行 tmag 的脚本使用：每个已关联 pane 上的 `@tmag_agent`、`@tmag_session`、`@tmag_state`、`@tmag_kind`、`@tmag_since`（Unix seconds），以及写入时 pane 的命令 `@tmag_cmd`。例如：`tmux list-panes -a -F '#{pane_id} #{@tmag_agent} #{@tmag_state}'`。

Exit codes：`0` 成功、`1` 错误、`2` usage error、`3` 被 safety gate 拒绝、`4` 超时。使用 `--json` 时，错误也输出为 `{"schema":"tmag/v1","error":{"code":…,"message":…}}`。错误码包括 `usage`、`not_found`、`ambiguous`、`refused:unbound`、`refused:busy`、`refused:background`、`refused:subagent`、`refused:changed`、`refused:idle`、`refused:unsupported`、`refused:self`、`refused:agent`、`ended`、`no_reply`、`history_unavailable`、`integrity_loss`、`limit_exceeded`、`records_unavailable`、`attachment_unavailable`、`timeout` 和 `error`。

每次 session 变更在发布前，都会整体检查其所有记录与 event：编码后的 session record 至多 4 MiB，event line（含换行）至多 64 MiB；超限时返回 `limit_exceeded`，session 和日志保持原状。控制命令在输入文本、按键或向 agent 递交之前完成检查。Hook 遇到超限时不输出内容，仅在 `hook.log` 记录 `limit_exceeded`。递交后的故障另行报告为已递交但未记入日志，不会声称已撤销操作。

完整 session 视图遇到第一个不可读、损坏、不安全或过大（超过 4 MiB）的记录时，以 `records_unavailable` 失败；旧版 tmag 留下的未完成变更若在补全时超过上述限制，也会如此。Reconciliation 保留不确定的资源和待补 event markers，并返回错误，不会将其当作不存在。Pane 的 `@tmag_` options 若标记了无法读取的 attachment 变更，则返回 `attachment_unavailable`，保留原 options。全局 reconciliation 继续前，需修复所报告的元数据。这是明确拒绝，不是部分清单，也不意味着已检查所有其他记录。

## 文件与运行占用

| 项目 | 位置 | 移除方式 |
| --- | --- | --- |
| tmux 插件及 `tmag` | `$TMUX_PLUGIN_MANAGER_PATH/tmux-agent-experience/`。 | 删除 `@plugin` 行，再按 `prefix + alt + u`。 |
| Agent 插件 `tmag`、`tmag-peers` | 各 agent 的插件目录。 | 通过对应 agent 的 plugin manager。 |
| Pane 状态 | `@tmag_*` pane options，随 pane 消失。 | `tmag uninstall --purge`。 |
| `tmag serve` | 你保持打开的 tmux window，运行时还有 `@tmag_api_addr`。 | 关闭 window。 |
| Owner credentials | `$XDG_STATE_HOME/tmag/auth/` 或 `TMAG_AUTH_DIR`，仅元数据及验证 digest。 | `tmag auth revoke` 或 `tmag uninstall --purge`。 |
| Sessions 及 event log | `$XDG_STATE_HOME/tmag/<realm>/`，默认 `~/.local/state/tmag/<realm>/`。每个 live session 一个至多 4 MiB 的文件；event log 包含当前文件和一个轮转文件，轮转阈值为 8 MiB，每行至多 64 MiB；answer hooks 等待时，sockets 位于 `req/`。Realm 标识 tmag 可见的 process table，按 container 或机器及 boot 区分，使共享 home 的 containers 保持 sessions 独立。 | `tmag uninstall --purge`；普通 reconciliation 保留其他 realms 及 legacy state trees。 |
| Coordination | `<state dir>/coord/`：一个 format marker、一个永久 namespace gate、各最多 256 个 pane/session/request-position locks，以及一个 allocation lock。 | `tmag uninstall --purge` 删除 state directory。 |
| Answer endpoints | `<state dir>/req/`：各最多 256 个 `sock-XX`、仅含身份的 `meta-XX`、固定 `temp-XX` positions。 | 旧 listener 关闭后安全复用。 |
| Session 发布临时文件 | `<state dir>/sessions/<agent>/.tmag-tmp-s-XX`：每个 agent 最多 256 个固定 positions，与其 session stripes 共用。 | 下一个使用该 position 的发布操作复用。 |

State directory 专供 tmag 使用。保留的文件及名称属于唯一受支持的写入协议。新的空目录会直接初始化固定 layout。已有 state 若缺少当前 `coord/mode` marker（`pool-v2`），普通读写会被拒绝，需显式迁移：

1. 暂停 **tmag 调用**：等待 hooks、answer hooks、`serve`、命令及 lock waiters 全部结束，并在升级期间暂停它们的启动途径。tmux 和 coding agents 的主要任务可继续运行。
2. 将所有 hooks/launchers 升级到新的 binary。之后保持旧 executable 和 rollback binary 不再写入该 state directory。
3. 在你自己的终端中，使用相同的 `TMAG_STATE_DIR`/realm 运行 `tmag prune --retire-legacy-locks`。这表示你声明上述前提已满足，并立即发布当前格式；agents 不能作此声明。未知 format markers 需先检查，或改用新的专用 state directory。

迁移保留 legacy lock inodes、sockets 和未知文件。它不会根据进程不存在、时间戳陈旧或文件未加锁推断旧机制已停用，也不会扫描或删除旧 lock files。同一目录内不支持混合版本写入或回退版本。迁往新目录时，应保留旧 tree。

Session 发布在记录旁为每个 agent 和 stripe 使用一个保留临时文件，并在同一 pinned directory 内原子 rename。发布进程被终止后，无论历史 session 数量多少，最多遗留 512 个此类临时 positions。下一个持有该 stripe lock 的发布操作复用对应 position。

运行时会检查 root、ancestry、ownership、file type 和 inode，拒绝 aliases 或操作期间被替换的目录。没有持久化的 directory-inode registry：后续调用信任操作者选定的专用目录树。恢复或替换目录树前先停止 tmag writers；不要在保留名称下放置无关文件。

Answer hooks 最多分配 256 个固定 positions；request hashes 冲突时使用其他空闲 positions。Position lock 持续整个 listener 生命周期。只有拿到 lock，并通过连接被明确拒绝证明旧 socket 已失效后，才会移除遗留 socket。

仍存活或状态不确定的 endpoints、损坏的身份元数据及 aliases 都会阻止复用。Socket 协议再次检查 request 身份；短探测仅返回身份，不返回 tool 输入。Linux 和 macOS 的 bind、connect 都在 pinned directories 内执行。Listener 关闭时，不会 unlink 可能已属于其他对象的 pathname。槽位耗尽或 ownership 不确定时，仍由 agent 屏幕上的对话框处理。

这些数量受限的遗留对象可能保留到对应位置被复用。Hooks 和普通 `prune` 不执行轮换式 artifact 清扫或 legacy-state 扫描；Session End/Exit 处理和待补 events 的落盘仍会执行，event-log 连续性及 checkpoint transaction 保持不变。

普通 reconciliation 保留其他 realms 和旧的共享 state trees。其他地方的 idle agents 可能数周不更新其元数据。

`tmag uninstall` 会打印准确的移除步骤。

<!-- Translation source: Architecture-and-Contracts.md @ 4b017169218a2a4e4b77c634fc32ba6458071273 -->
