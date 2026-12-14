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

A paired device manages them too, without a terminal: `GET /v2/credentials`
lists them, `POST /v2/credentials/pair` with a `label` makes an invitation
whose code another device redeems at `POST /v2/pair`, and `POST
/v2/credentials/revoke` with a `credential` revokes one, the device's own
included. A device paired that way is paired by the credential that made the
invitation, as `paired_by` says and `tmag auth list` shows, and lives no
longer than it: revoking a credential revokes those it paired and those they
paired, and its open invitation, so a stolen token pairs nothing that outlives
its revocation. `tmag auth revoke` says what went with it. A store that
records who paired whom is one an older tmag refuses to read rather than drop
that record.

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
opens the agent's window beside serve's; with `resume: true` and neither of
those, it opens the agent's picker of sessions there instead and returns
once the window opens, its receipt `resume: true` with `pane` and `dir` and
no session (see [Starting](CLI-Reference#starting)); `keys` types for the owner into a pane
that still shows the `screen` a `GET /v2/read` with `lines` gave (see
[Typing for the person](CLI-Reference#typing-for-the-person)). `GET
/v2/changes` reads what an agent's directory changed, with `base` since it
left that branch (see [Changes](CLI-Reference#changes)). Every control result
reports `via`, the channel that carried it. Owner callers have no agent identity, so
an owner's prompt carries no sender line. `GET /v2/info` lists the supported
operation names, and says in `notify` whether serve's tmux server tells the
owner of alerts away from the terminal: its `@tmag-notify` is set and its
`@tmag-alert` names an alert (see [Notifications](Notifications)); when
serve cannot read those options, `notify` is absent rather than false. It
never returns the command, which may hold a secret such as a topic.

A start waits at most twenty seconds for the new window to show a session,
where `tmag start` waits two minutes; past that the HTTP response is 504.
Its JSON body includes `pane` alongside `error`, with the `server` and `id`
of the pane that stayed open. A client can read that pane and answer a
startup dialog there. Once the session shows, the prompt in `text` has the
rest of the operation's two minutes. A start of an agent or template whose
program serve's `PATH` lacks, a relative entry of it looked up from `dir`,
is refused with 400 before a window opens. `GET /v2/read` with `lines`
carries the agent's `title` as `inspect` gives it, read with the screen and
no part of `screen`; with `turns`, it gives each turn's times, `since` and
`until`, and its `updates`, says in `earlier` whether the transcript holds
a turn before the first, and pages back with `before`, a turn's id, to the
turns before that one, as `read --turns --json` does (see
[Reading a reply and turns](CLI-Reference#reading-a-reply-and-turns)); a
turn whose reply tmag cut at 16 KiB says `cut: true`, and `last=1` gives
the reply whole, with its `turn`, once the main agent ended that turn,
whatever background work runs on. A
command's failure says in its code what a client can tell apart,
`no_repository` for changes in a directory outside git among them. A target
that names a pane is `not_found` only once its tmux server listed its panes
without it; a pane of a server that did not list them is an `error`, after
which nothing was done.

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
