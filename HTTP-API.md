<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/HTTP-API-zh-CN">🇨🇳中文</a></strong></div>

# HTTP API

`tmag serve` exposes this local instance through the independently versioned
[`tmag/http/v2` contract](https://github.com/ChrAlpha/tmux-agent-experience/blob/main/docs/http-api.md). `prefix + M-r` starts it in a tmux
window; closing that window stops it. Its default listener is
`127.0.0.1:7777`. The tmux plugin, hooks and CLI work independently of serve.

A client authenticates as the owner with its own bearer credential. All owner
credentials have the same authority. Each can be revoked independently through
`tmag auth`; `issue` creates a credential, `pair` opens a ten-minute, single-use
invitation, `list` shows metadata, and `revoke` withdraws one credential or all
of them. `issue` and `pair` accept a label and optional `--ttl` for the resulting
credential. Tokens are returned only on issuance; only verification digests are
stored. Existing subscriptions close within one second of revocation under a
responsive authorization store. Accepted control operations finish within their
existing timeout even if the client disconnects or loses authorization.

Credentials persist in `$XDG_STATE_HOME/tmag/auth/` (default
`~/.local/state/tmag/auth/`), independently of session realms. `TMAG_AUTH_DIR`
selects an instance's authorization directory. Separate deployments sharing a
home, including containers, must select separate directories unless they
intentionally share owner authorization. Session cleanup and upgrades keep
credentials; full uninstall with `--purge` removes this instance's credentials.
Losing that directory only signs clients out: each pairs again, and
`GET /v2/info` reports a new instance id.

## Control

An authorized client acts through the same contract: `POST /v2/act` with a
`verb` and a `target`. `send` delivers a prompt now — an idle session starts
a turn, a working one reads it at its next step, and a Codex daemon thread
joins its active turn — and carries `text`; `interrupt` stops a running
turn, and `answer` decides an open request. `start` names an `agent` or a
`template` and an absolute `dir`, with optional `worktree` and `text`, and
opens the agent's window beside serve's (see
[Starting](CLI-Reference#starting)); `keys` types for the owner into a pane
that still shows the `screen` a `GET /v2/read` with `lines` gave (see
[Typing for the person](CLI-Reference#typing-for-the-person)). `GET
/v2/changes` reads what an agent's directory changed. Every control result
reports `via`, the channel that carried it. Owner callers have no agent identity, so
an owner's prompt carries no sender line. `GET /v2/info` lists the supported
operation names.

When a start times out waiting for the new window to show a session, the
HTTP response is 504. Its JSON body includes `pane` alongside `error`,
with the `server` and `id` of the pane that stayed open. A client can read
that pane and answer a startup dialog there.

| Serve flag | Meaning |
| --- | --- |
| `--addr ADDR` | loopback listen address; when it is taken, serve says whether a tmag serve already answers there |
| `--host HOST` | additional HTTP Host value: a host name or IP address, with its port when present; repeatable |
| `--origin ORIGIN` | additional browser origin, such as `https://client.example`; repeatable |

Remote deployment supplies an encrypted tunnel or reverse proxy and configures
its public host with `--host`. Every data request still needs the owner's
credential. Proxy identity headers do not replace that credential. Independent
web clients use explicitly allowed origins. A TLS-terminating reverse proxy
also lists its public HTTPS origin, since the loopback listener itself uses HTTP.
Hosts and origins are compared as a browser writes them: lower case, an IP
address in its shortest form; a host keeps the port its Host header carries,
and an origin drops its scheme's default port and a trailing slash. Write an
internationalized name in its `xn--` form. When serve refuses a
request for its host or origin, its window names the value once, with the flag
that would admit it if it is yours.
Tunnel accounts, deployment, UI assets and multi-machine aggregation belong to
external clients. The repository's `packages/client` holds a web page for a
phone, served beside `tmag serve`; it consumes public contracts and releases
separately, on `client/v*` tags.
