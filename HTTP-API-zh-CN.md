<div align="right"><strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/HTTP-API">🇬🇧English</a></strong> | <strong>🇨🇳中文</strong></div>

# HTTP API

`tmag serve` 通过独立版本的 [`tmag/http/v2` 协议](https://github.com/ChrAlpha/tmux-agent-experience/blob/main/docs/http-api.md)暴露本地实例。`prefix + M-r` 在 tmux window 中启动它，关闭 window 即停止。默认监听 `127.0.0.1:7777`。tmux 插件、hooks 和 CLI 的运行独立于 serve。

每个客户端使用自己的 bearer credential，以 owner 身份认证。所有 owner credentials 权限相同，可通过 `tmag auth` 分别撤销：`issue` 创建 credential；`pair` 创建有效期十分钟、仅可使用一次的 invitation；`list` 显示元数据；`revoke` 撤销一个或全部 credentials。`issue` 和 `pair` 支持 label，以及为最终 credential 设置有效期的可选 `--ttl`。

Token 只在签发时返回，持久化存储仅保存用于验证的 digest。在 authorization store 响应正常的情况下，撤销后已有订阅会在一秒内关闭。已接受的控制操作仍在原有 timeout 内完成，即使客户端断开或失去授权。

已配对的设备也可以不经终端管理 credentials：`GET /v2/credentials` 列出它们；`POST /v2/credentials/pair` 携带 `label` 创建 invitation，另一台设备在 `POST /v2/pair` 兑换其 code；`POST /v2/credentials/revoke` 携带 `credential` 撤销一个 credential，也可以是本设备自己的。以这种方式配对的设备由创建 invitation 的 credential 配对，`paired_by` 会标明这一点，`tmag auth list` 也会显示；它的有效期不会超过那个 credential。撤销一个 credential 会同时撤销它配对的 credentials、这些 credentials 再配对的 credentials，以及它尚未兑换的 invitation，因此被盗的 token 配对出的任何设备都不会在它被撤销后继续生效。`tmag auth revoke` 会说明一并撤销了哪些。记录了配对关系的 authorization store 会被旧版 tmag 拒绝读取，而不是丢弃这些记录。

Credentials 持久化在 `$XDG_STATE_HOME/tmag/auth/`，默认 `~/.local/state/tmag/auth/`，独立于 session realms。`TMAG_AUTH_DIR` 用于选择实例的授权目录。共享 home 的不同部署（包括 containers）应选择不同目录，除非有意共享 owner 授权。Session 清理及升级会保留 credentials；使用 `--purge` 完整卸载时会移除当前实例的 credentials。丢失该目录只会让客户端失去授权：各自重新配对即可，`GET /v2/info` 会报告新的 instance id。

## 控制

获授权的客户端通过同一协议执行操作：`POST /v2/act`，携带 `verb` 和 `target`。`send` 立即投递 prompt——idle session 会启动一个 turn，working session 会在下一个步骤读到它，Codex daemon thread 则会并入当前 turn——并携带 `text`；`interrupt` 停止运行中的 turn，`answer` 回应未决请求。`start` 指定 `agent` 或 `template` 以及绝对路径 `dir`，可选 `worktree` 和 `text`，在 serve 旁边打开 agent 的 window；带 `resume: true` 且不带这两者时，改为在那里打开 agent 的会话选择器，window 一打开即返回，回执为 `resume: true` 加 `pane` 和 `dir`，不含 session（见[启动](CLI-Reference-zh-CN#启动)）；`keys` 替 owner 向仍显示着 `GET /v2/read`（带 `lines`）所给 `screen` 的 pane 输入（见[替用户输入](CLI-Reference-zh-CN#替用户输入)）。`GET /v2/changes` 读取 agent 目录的改动，带上 `base` 时读取它离开该分支以来的改动（见[改动](CLI-Reference-zh-CN#改动)）。每个控制结果都通过 `via` 报告所用渠道。owner 调用者没有 agent 身份，因此 owner 的 prompt 不携带发送者行。`GET /v2/info` 列出支持的操作名，并在 `notify` 中说明 serve 所在的 tmux server 是否会在 owner 不在终端前时告知提醒：设置了 `@tmag-notify`，且 `@tmag-alert` 指定了某种提醒（见[通知](Notifications-zh-CN)）；serve 无法读取这些选项时，不给出 `notify`，而不是给出 false。它从不返回命令本身，因为命令中可能含有密钥，例如 topic。

启动操作最多等待二十秒让新 window 显示 session（`tmag start` 等待两分钟），超过即返回 HTTP 504。JSON 响应在 `error` 旁给出 `pane`，其中的 `server` 和 `id` 标识保持打开的 pane。客户端可以读取该 pane，并回应启动对话框。session 一旦显示，`text` 中的 prompt 可用该操作两分钟时限的剩余时间。serve 的 `PATH` 中没有其程序的 agent 或模板（相对路径项从 `dir` 查找），会在打开 window 之前以 400 被拒绝。带 `lines` 的 `GET /v2/read` 会给出 agent 的 `title`（与 `inspect` 相同），与屏幕一同读取，不属于 `screen`；带 `turns` 时，给出每个 turn 的时间 `since` 和 `until` 以及 `updates`，在 `earlier` 中说明 transcript 中在第一个 turn 之前是否还有 turn，并可用 `before` 指定一个 turn 的 id，向前翻页到该 turn 之前的 turns，与 `read --turns --json` 相同（见[读取回复和 turns](CLI-Reference-zh-CN#读取回复和-turns)）；tmag 在 16 KiB 处截断其回复的 turn 会给出 `cut: true`；`last=1` 则在 main agent 结束该 turn 后给出完整回复及其 `turn`，不论后台工作是否仍在运行。命令失败时以其 code 说明客户端可区分的情况，其中包括目录不在 git 仓库中的 changes 返回 `no_repository`。指向 pane 的 target 只有在其 tmux server 列出的 panes 中没有它时才是 `not_found`；server 未列出其 panes 时，该 pane 的结果为 `error`，且什么也没有做。

| Serve flag | 含义 |
| --- | --- |
| `--addr ADDR` | Loopback 监听地址；被占用时，serve 会说明那里是否已有 tmag serve 在应答。 |
| `--host HOST` | 额外允许的 HTTP Host 值：主机名或 IP 地址，存在端口时需包含端口；可重复指定。 |
| `--origin ORIGIN` | 额外允许的 browser origin，例如 `https://client.example`；可重复指定。 |

远程部署需自行提供加密 tunnel 或 reverse proxy，并用 `--host` 配置公开 host。每个数据请求仍需 owner credential，代理的身份 headers 不能替代它。独立 web clients 需使用明确允许的 origins。终止 TLS 的 reverse proxy 还需将公开的 HTTPS origin 加入允许列表，因为 loopback listener 本身使用 HTTP。Hosts 和 origins 按浏览器的写法比较：小写，IP 地址取最短形式；host 保留其 Host header 携带的端口，origin 则去掉 scheme 的默认端口和末尾斜杠。国际化域名请写成 `xn--` 形式。serve 因 host 或 origin 拒绝请求时，会在其 window 中列出该值一次，并给出若它属于你、可放行它的 flag。

Tunnel 账户、部署、UI assets 和多机器聚合由外部客户端负责。仓库中的 `packages/client` 提供一个与 `tmag serve` 并排部署、供手机使用的网页，使用公开协议，并以 `client/v*` tag 独立发布。

<!-- Translation source: HTTP-API.md @ a3eeaff2b286f73cff11162ba104428445737eb2 -->
