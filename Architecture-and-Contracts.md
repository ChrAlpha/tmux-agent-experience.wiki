<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Architecture-and-Contracts-zh-CN">🇨🇳中文</a></strong></div>

# Architecture and Contracts

## Design guarantees

- tmux stays the only terminal runtime: no daemon, no wrapper, no new entry
  point. The optional HTTP endpoint runs in a tmux window you open.
- Agents report through their own plugin hooks (in Pi and oh-my-pi, an
  extension that runs the hook without waiting on it), which fail open: a
  broken or missing `tmag` never blocks a turn. An ordinary CLI hook shares one entry
  budget across input, discovery, state changes and housekeeping. Cooperative
  cancellation begins after 2.75 seconds, with a fail-open process cutoff at
  three seconds under normal OS scheduling. Answer-hook setup has that short
  budget separately from its intentional permission wait; cancellation closes
  its owned streams and suppresses late decision output. Process suspension or
  an uninterruptible kernel operation cannot provide a hard real-time bound.
- The binary lives in the plugin's TPM directory; session metadata and owner
  authorization have the separate locations listed in [Footprint](#footprint).
  Agent integrations use each host's plugin manager. Prompts and agent
  output are never stored: a prompt sent through an inbox is written to the
  agent's channel and kept nowhere, and `tmag read --last` and `--turns` read
  an agent's reply and turns from its own transcript when asked.

## Machine contract

Every JSON document carries `"schema": "tmag/v2"`.

`tmag list --json` gives every session and every pane running an agent:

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

`runtime` is `terminal` for a session in its terminal's own agent process and
`service` for one in a background service (the Codex daemon, Claude Code's
supervisor, Pi or oh-my-pi running for a program: their rpc, json and print
modes, which they report, and Antigravity CLI's print mode and `acp` server).
`transcript` is where the agent writes the session's transcript, in the
agent's own format (`claude-jsonl`, `codex-rollout`, `pi-jsonl` for Pi and
oh-my-pi's session files, or `agy-jsonl` for Antigravity CLI's
`transcript_full.jsonl`); tmag only says
where it is, and the file may not exist before the first turn. `subagents`
lists the session's running subagents. A session that failed a turn has
`reason`, why it ended, with kind `error`. Kinds are open: a client accepts one
it does not know. tmag adds `compacting` while Claude Code, Codex or Pi
compacts a working turn; a manual compaction of an idle session shows
`working (compacting)` and returns it to idle. `capabilities` lists the verbs tmag
can carry to the session (see [Control](CLI-Reference#control)); each still
checks its gate when used, and an inbox it uses must be the session's
recorded socket. `requests` are the prompts it waits on (see
[Answering](CLI-Reference#answering)). `owes` are the answers the session
owes agents that asked it with `send --reply` (`kind` `reply`) or `send
--wait` (`final`), oldest first: each names its asker in `to` (`agent` and
`session`), its `depth`, the `turn` a final ask started once the session
reported it, and `since` (see [Asks and answers](Agent-Collaboration#asks-and-answers)).
`started_by` is the first proven agent session (`agent` and `session`) whose
`tmag start` of the session recorded itself, kept from then on, a session a
template resumed included; a person's start, an owner client's, and that of
an agent whose session tmag cannot prove record none and leave the place to
a later agent's start.
A pane's `window` is tmux's current name of its window.
A pane without `session` runs an agent tmag has no proof for.
`caller` is who ran the command: its pane, and `by` the agent whose tool ran
it, as in events.

`tmag watch` prints one JSON document per line: first
`{"type":"snapshot","seq":N,"sessions":[…],"panes":[…]}`, then
`{"type":"event","event":{…}}` for every event after `seq`, and
`{"type":"panes","panes":[…]}` whenever the pane list changes (an agent starts
or exits in a pane, a pane moves or closes, a pane switches between a
session's main agent and a subagent). Events carry `seq`, `time`, `agent`,
`session` and `event`. An event with `state` reports the session in full:
`state`, `kind`, `reason`, `turn`, `cwd`, `runtime`, `transcript`,
`subagents`, `capabilities`, `requests`, `owes` and `started_by` are then what
the session is, and a field left out is empty. Every change to any
of them is such an event. `event` is the hook's name (for Pi and oh-my-pi,
the agent's own name for the event tmag's extension reports), `SessionEnd`
for a session that ended, whatever the agent calls that, or one of:

| Event | Meaning |
| --- | --- |
| `Attach` | A pane (`pane`) started showing the session, by `evidence`. |
| `Detach` | A pane (`pane`) stopped showing the session. |
| `Send` | `tmag send` delivered a prompt `via` `pane` (then through `pane`), `service` or `inbox`, `bytes` long. An agent's ask reports the session, with what it now owes. |
| `Halt` | `tmag interrupt` delivered an interrupt `via` `pane` (then through `pane`), `service` or `inbox`. For Claude Code it reports the session, now idle. |
| `Answer` | `tmag answer` delivered a `decision` (`allow` or `deny`) on `request`, `via` `hook` or `service`. It reports the session: through the hook with the request closed, through the service before Codex reports what followed. |
| `Idle` | A Claude turn that its native status file proved over while no hook did, with any permission dialog it left open; reports the session idle. |
| `Working` | A Claude permission dialog that its native status file proved closed while no hook did, answered in the agent while the turn goes on; reports the session with the request closed. |
| `Exit` | The session's process exited without `SessionEnd`; the session is gone. |
| `Owes` | What the session owes changed outside its hooks and a prompt to it: its reply settled an ask, its asker ended, or a prompt it was not given took its ask back. Reports the session. |
| `Start` | `tmag start` started the session's agent in `pane`, in `cwd`, by `template` when one. |
| `StartedBy` | After a `Start`, the agent session that started the session, now its `started_by`. Reports the session. |
| `Keys` | A person typed into `pane` with `tmag keys`: `keys` keys after `bytes` of text, never the text. |

`SessionEnd` and `Exit` list in `owes` what the session ended owing. A
`Send` of tmag's own notice to an asker carries `notice`, the `seq` of the
end it tells of, and no `by`.

`Idle` and `Working` read only `sessionId`, `status`, `statusUpdatedAt` and
`procStart` from the status file a Claude hook recorded; a missing,
unreadable, foreign or malformed file changes nothing.

`Send`, `Halt`, `Answer` and `Owes` carry `from`, the pane the command ran in, and
`by`, the agent whose tool ran it (`agent`, and `session` and `subagent` when
known), when there is one (see [Agents acting on agents](Agent-Collaboration)).

A change is made where it lives, the session's record or the pane's options,
and then logged, best effort: if the tmag process that made it dies before
logging it, the session's next event, or the next snapshot, reports it. A
client that applies events to the snapshot and replaces its pane list with
each `panes` document stays current, and tolerates an event it has already
applied. Changes that come without a hook (a pane closes, an agent is killed,
a title shows another thread) are found by whichever tmag process looks next,
`watch` itself every two seconds.

Sequence numbers run without gaps through the retained log, from the current
time in microseconds when the log was created; treat them as ordered,
otherwise opaque integers. Whenever a watch cannot vouch that it sent every
event since the last, because events rotated away unread or the log was
recreated, it sends a new snapshot and goes on from it: replace both the
session collection and the pane collection whenever a snapshot arrives,
including when either is empty. After a disconnect, `tmag watch --since
<last seq>` replays what was missed and sends the pane list, or starts with a
new snapshot when it cannot.

A snapshot is not an atomic image at `seq`: it is read after `seq`, so it may
already show changes whose events follow, and applying such an event again
changes nothing. A state event's `since` is when that state and kind began.

Over SSH, a remote client needs nothing else: `ssh host tmag watch`. A watch
ends as soon as nobody reads it, even with nothing to send: when its reader
closes the pipe, or when the connection of a command ssh runs without a
terminal drops.

Inside tmux, the same state is in pane options, read-only, for formats and
scripts that do not run tmag: `@tmag_agent`, `@tmag_session`, `@tmag_state`,
`@tmag_kind` and `@tmag_since` (Unix seconds) on every attached pane, and
`@tmag_cmd`, the pane's command when they were written. For example
`tmux list-panes -a -F '#{pane_id} #{@tmag_agent} #{@tmag_state}'`.

Exit codes: `0` ok, `1` error, `2` usage, `3` refused by the safety gate, `4`
timeout. With `--json`, errors are also printed as
`{"schema":"tmag/v2","error":{"code":…,"message":…}}`; codes are `usage`,
`not_found`, `ambiguous`, `refused:unbound`, `refused:busy`,
`refused:background`, `refused:subagent`, `refused:changed`,
`refused:idle`, `refused:unsupported`, `refused:self`, `refused:agent`,
`ended`, `no_reply`, `records_unavailable`, `timeout` and `error`. On stderr,
a line starting with `next: ` follows an error when tmag knows what to do
next.

What a hook accepts is bounded where it is read: a path longer than any path
is dropped, names and ids are cut to 256 bytes, and a session keeps at most 32
pending prompts, 64 requests, running calls and background tasks, and 32
subagents. A session's record and its events stay small whatever an agent
sends. Failures after a delivery are of another kind: tmag reports the prompt,
interrupt or answer delivered but not logged, and does not claim it undone.

A session record tmag cannot read is left out of views and reconciliation,
and `tmag doctor` reports it; the session's next hook writes it anew.

## Panes and reconciliation

A pane shows a session only on proof: process ancestry, or Codex's `thread-id`
title item. A session's record lists every pane attached to it, on any
server, with the client process each attachment is for: an Attach lists the
pane before it writes the pane's options, a full pass lists again each
attachment it confirms, and a pane leaves the list only once tmux shows it
holds the attachment no more: cleared by a Detach, closed, gone with its
server, or attached to another session. A record lists at most eight panes;
a ninth pane showing the same session stays unattached. A hook updates the
listed panes, one guarded tmux call each, without listing panes or the
process table, and makes no tmux call when what the panes show did not
change. The guard checks inside tmux that the pane still holds the
attachment and runs the program it was attached with; a Codex pane's title
is read first, and the pane is written only while it shows the session. A
pane the hook cannot write stays listed for the next full pass, and a hook
whose agent is a client in a pane the record does not list, or in one it
could not write, takes the full proof path.

Hooks reconcile only on session start, end and switch, including Pi's and
oh-my-pi's event names. Read paths still reconcile: `prune`, `status`, `jump`, the picker
and the control gates make a full pass; `list` and `watch` snapshots apply only
a native Claude idle transition. A full pass re-reads the process table after
the panes it judges, so a newer attachment is never detached on older evidence.

The pane options' live predicate requires the pane's current command to equal
`@tmag_cmd` and the pane not to be dead (`pane_dead` false). A pane retained by
`remain-on-exit` after its agent exits, or one whose command changed, shows
nothing and is not counted by `#{tmag_status}`.

## Reaching an inbox

`tmag send` hands a prompt to the session's own agent, never through a busy
pane. Its channel is an inbox or, for a Codex daemon thread, the daemon's
control socket; a person's prompt takes it while the session works, and an
agent's takes it in any state, with the pane as an idle fallback. An inbox
is a Unix socket the agent serves for messages: Claude Code's cross-session
socket, or the one tmag's extension serves in Pi and oh-my-pi. The session's
hooks record the socket and the process that serves it; `send` dials it and
proves the peer is that process, still running with the same start time
(`SO_PEERCRED` on Linux, `LOCAL_PEERPID` on macOS), and is refused `unbound`
otherwise. Under the session's lock, an inbox the record no longer names is
refused `changed`; the extension's request names the session it is for, and
a process that now serves another refuses it `changed`, delivering nothing.

A Claude message attests the sender's permission class in its envelope's
`from-mode`: a person or owner client speaks with the receiver's own class, an
agent with its own recorded class (`bypass` for `bypassPermissions`,
`prompting` otherwise), and neither when tmag cannot prove one. The message
line also names the receiver session tmag recorded. Claude silently drops a
frame whose `session_id` does not match the session its process serves after
`/clear` or `/resume`; that close looks the same as acceptance or a hold, so
tmag reports the frame read, never that the session took it. A bypass receiver
holds a message that attests no bypass; tmag reports the delivery as written
and, when it knows the receiver is bypass and no bypass was attested, says the
message waits for the person's approval in the receiver's pane.

The agent queues the prompt in any state, so an idle session starts a turn and
a working one reads it at its next step. A `Send` event reports `via` `pane`,
`service` or `inbox` and is logged before the write; only an explicit refusal
proves nothing was delivered — any other error leaves that unknown. tmag keeps
the prompt nowhere.

The same extension socket carries an interrupt for Pi:
`{"interrupt":true,"session":ID}`. The extension checks the live session,
refuses `changed` for another session, `idle` for a session with no running
turn, and `unsupported` when it serves no abort; the `Halt` event then reports
`via` `inbox`. oh-my-pi has no such abort and keeps the pane's Escape.

## Footprint

| Piece | Where | Removed by |
| --- | --- | --- |
| tmux plugin and `tmag` | `$TMUX_PLUGIN_MANAGER_PATH/tmux-agent-experience/` | removing the `@plugin` line, then `prefix + alt + u` |
| Agent plugins `tmag` and `tmag-peers` | each agent's plugin directory; for Pi and oh-my-pi, the tmux plugin's `plugins/pi` and `plugins/omp`, which they install by path; for Antigravity CLI, its copies of the tmux plugin's `plugins/agy` | the agent's plugin manager, for Pi and oh-my-pi before the tmux plugin |
| Pane state | `@tmag_*` pane options, gone with the pane | `tmag uninstall --purge` |
| `tmag serve` | a tmux window, while you keep it open, and `@tmag_api_addr` while it runs | closing the window |
| Owner credentials | `$XDG_STATE_HOME/tmag/auth/`, or `TMAG_AUTH_DIR`: metadata and verification digests | `tmag auth revoke`, or `tmag uninstall --purge` |
| Sessions and event log | `$XDG_STATE_HOME/tmag/v3/<realm>/` (default `~/.local/state/tmag/v3/<realm>/`): one small file per live session, the current event file, with an 8 MiB rotation threshold, and one rotated file. `v3` names the layout of the state, and the realm the process table tmag sees, one per container or machine and boot, so containers that share a home directory keep their sessions apart | `tmag uninstall --purge`; ordinary reconciliation leaves other realms and other layouts' state alone |
| Locks | `<state dir>/locks/`: at most 256 pane and 256 session lock files, beside the event log's, the hook log's and the alert command's | removing the state directory once no agent runs: `tmag uninstall --purge` keeps them, for the hooks that run meanwhile |
| Session write temporaries | `<state dir>/sessions/<agent>/.tmp-XX`: at most 256 per agent, one per session lock | the next write under that lock |
| Answer sockets | `/tmp/tmag-<uid>/`: one socket per answer hook waiting | the hook, as it leaves; one killed before is removed by a later hook after a minute |

A state directory holds one layout of tmag's state. A tmag of another layout
keeps its state elsewhere: the default directory is named after the layout,
so an upgrade starts afresh beside the old state, which it neither reads nor
changes, and sessions reappear as their agents' hooks report them. Delete an
old layout's directory once no tmag of that layout runs. A directory named by
`TMAG_STATE_DIR` serves one layout: point it at a fresh directory when
upgrading across layouts.

A session record is written to the temporary of its lock and renamed over
the record, so a reader sees one whole record or the other. The state
directory is tmag's own; tmag does not defend it against other programs.

An answer hook listens on a socket of its own under `/tmp/tmag-<uid>`, a
directory tmag uses only if it belongs to the user alone, as tmux does for
its own sockets. The socket's name derives from the state directory and the
request, and the hook answers only messages naming its request. A refused
connection proves a hook gone. A hook that cannot listen leaves the agent's
own on-screen dialog in control.

Ordinary reconciliation leaves other realms and other layouts' state alone.
Idle agents elsewhere may leave their metadata untouched for weeks.

`tmag uninstall` prints the exact removal steps.
