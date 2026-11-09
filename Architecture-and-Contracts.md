<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Architecture-and-Contracts-zh-CN">🇨🇳中文</a></strong></div>

# Architecture and Contracts

## Design guarantees

- tmux stays the only terminal runtime: no daemon, no wrapper, no new entry
  point. The optional HTTP endpoint runs in a tmux window you open.
- Agents report through their own plugin hooks, which fail open: a broken or
  missing `tmag` never blocks a turn. An ordinary CLI hook shares one entry
  budget across input, discovery, state changes and housekeeping. Cooperative
  cancellation begins after 2.75 seconds, with a fail-open process cutoff at
  three seconds under normal OS scheduling. Answer-hook setup has that short
  budget separately from its intentional permission wait; cancellation closes
  its owned streams and suppresses late decision output. Process suspension or
  an uninterruptible kernel operation cannot provide a hard real-time bound.
- The binary lives in the plugin's TPM directory; session metadata and owner
  authorization have the separate locations listed in [Footprint](#footprint).
  Agent integrations use each host's plugin manager. Prompts and agent output are never stored; `tmag read
  --last` reads an agent's reply from its own transcript when asked.

## Machine contract

Every JSON document carries `"schema": "tmag/v1"`.

`tmag list --json` gives every session and every pane running an agent:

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

`runtime` is `terminal` for a session in its terminal's own agent process and
`service` for one in a background service (the Codex daemon, Claude Code's
supervisor). `transcript` is where the agent writes the session's transcript,
in the agent's own format (`claude-jsonl` or `codex-rollout`); tmag only says
where it is, and the file may not exist before the first turn. `subagents`
lists the session's running subagents. `capabilities` lists the verbs tmag
can carry to the session (see [Control](CLI-Reference#control)); each still checks its
gate when used. `requests` are the prompts it waits on (see
[Answering](CLI-Reference#answering)). A pane without `session` runs an agent tmag has no proof for.
`caller` is who ran the command: its pane, and `by` the agent whose tool ran
it, as in events.

`tmag watch` prints one JSON document per line: first
`{"type":"snapshot","seq":N,"sessions":[…],"panes":[…]}`, then
`{"type":"event","event":{…}}` for every event after `seq`, and
`{"type":"panes","panes":[…]}` whenever the pane list changes (an agent starts
or exits in a pane, a pane moves or closes, a pane switches between a
session's main agent and a subagent). Events carry `seq`, `time`, `agent`,
`session` and `event`. An event with `state` reports the session in full:
`state`, `kind`, `turn`, `cwd`, `runtime`, `transcript`, `subagents`,
`capabilities` and `requests` are
then what the session is, and a field left out is empty. Every change to any
of them is such an event. `event` is the hook's name, or one of:

| Event | Meaning |
| --- | --- |
| `Attach` | A pane (`pane`) started showing the session, by `evidence`. |
| `Detach` | A pane (`pane`) stopped showing the session. |
| `Send` | `tmag send` delivered a prompt `via` `pane` (then through `pane`) or `service`, `bytes` long. |
| `Halt` | `tmag interrupt` delivered an interrupt `via` `pane` (then through `pane`) or `service`. For Claude Code it reports the session, now idle. |
| `Answer` | `tmag answer` delivered a `decision` (`allow` or `deny`) on `request`, `via` `hook` or `service`. It reports the session: through the hook with the request closed, through the service before Codex reports what followed. |
| `Exit` | The session's process exited without `SessionEnd`; the session is gone. |

`Send`, `Halt` and `Answer` carry `from`, the pane the command ran in, and
`by`, the agent whose tool ran it (`agent`, and `session` and `subagent` when
known), when there is one (see [Agents acting on agents](Agent-Collaboration)).

A session changes only through events, so a client that applies
events to the snapshot and replaces its pane list with each `panes` document
stays current. Changes that come without a hook (a pane closes, an agent is
killed, a title shows another thread) are found by whichever tmag process
looks next, `watch` itself every two seconds, and recorded once as events.
A change is logged even when the tmag process that made it dies before
logging it: the next one to touch the session logs it. An event may therefore
repeat. After a disconnect, `tmag watch --since <last seq>`
replays what was missed
and sends the pane list, or starts over with a new snapshot if those events
were already rotated away.

A running watch that falls behind retained history ends with
`history_unavailable` instead of silently skipping changes. Replace the local
image with a fresh snapshot before continuing. An interrupted final log write
is repaired before another append; repair and ambiguous recovered publication
invalidate prior cursors and require a fresh snapshot. A malformed complete
record ends reading or appending with `integrity_loss`, preserving the damaged
file for explicit maintenance.
Historical waits propagate these errors: a current snapshot cannot establish
which past transitions or delivery outcomes occurred.

`tmag watch --resync` opts into replacement snapshots during a running stream.
Replace both the session collection and the pane collection whenever a snapshot
arrives; merging retains objects that disappeared. Resync allows at most three
replacement attempts in thirty seconds, then ends with `history_unavailable` if
the reader still cannot keep up. Each snapshot capture retries at most three
times within five seconds. The default stream keeps its terminal-error behavior.

Snapshots are current scans with replay overlap, rather than atomic images at
`seq`. A scan may already include later state: apply the copied events after it
and continue following, allowing temporary overlap until replay and pending-write
repair catch up. A state event's optional `since` timestamp preserves when that
state and kind actually began, even when the event is appended much later during
repair. Older events can omit it; deriving `since` from their event time is an
approximation.

Over SSH, a remote client needs nothing else: `ssh host tmag watch`. A watch
ends as soon as nobody reads it, even with nothing to send: when its reader
closes the pipe, or when the connection of a command ssh runs without a
terminal drops.

Sequence numbers increase across the life of the state directory and start from
the current time when it is created. Unused reservations leave legitimate gaps;
gaps alone do not mean events were lost. Treat numbers as opaque, ordered
integers. Retention and recovery invalidate cursors explicitly. Numeric cursors
from a different directory are rejected when outside its valid range; a running
watch also checks log identity independently of the clock.

Inside tmux, the same state is in pane options, read-only, for formats and
scripts that do not run tmag: `@tmag_agent`, `@tmag_session`, `@tmag_state`,
`@tmag_kind` and `@tmag_since` (Unix seconds) on every attached pane, and
`@tmag_cmd`, the pane's command when they were written. For example
`tmux list-panes -a -F '#{pane_id} #{@tmag_agent} #{@tmag_state}'`.

Exit codes: `0` ok, `1` error, `2` usage, `3` refused by the safety gate, `4`
timeout. With `--json`, errors are also printed as
`{"schema":"tmag/v1","error":{"code":…,"message":…}}`; codes are `usage`,
`not_found`, `ambiguous`, `refused:unbound`, `refused:busy`,
`refused:background`, `refused:subagent`, `refused:changed`,
`refused:idle`, `refused:unsupported`, `refused:self`, `refused:agent`,
`ended`, `no_reply`, `history_unavailable`, `integrity_loss`, `limit_exceeded`,
`records_unavailable`, `attachment_unavailable`, `timeout` and `error`.

Every change of a session is admitted whole before any of it is published:
its records encode to at most 4 MiB and its event line to at most 64 MiB, or
`limit_exceeded` refuses it with the session and the log as they were. A
control verb is refused so before anything is typed, pressed or handed to an
agent. A hook refused so prints nothing and records `limit_exceeded` in
`hook.log`. Failures after a delivery are of another kind: tmag reports the
prompt, interrupt or answer delivered but not logged, and does not claim it
undone.

Complete session views fail with `records_unavailable` on the first unreadable,
corrupt, unsafe or oversized record (over 4 MiB), and so does a change an older
tmag left half-written whose completion would exceed those limits.
Reconciliation preserves unknown resources and pending event markers, returning
the failure instead of inventing absence; a pane whose `@tmag_` options mark an
attachment change tmag cannot read stops it the same way
(`attachment_unavailable`), its options left as they are. Repair the reported
metadata before global reconciliation can proceed. This is an explicit refusal,
not a partial inventory or a claim that every other record was checked.

## Footprint

| Piece | Where | Removed by |
| --- | --- | --- |
| tmux plugin and `tmag` | `$TMUX_PLUGIN_MANAGER_PATH/tmux-agent-experience/` | removing the `@plugin` line, then `prefix + alt + u` |
| Agent plugins `tmag` and `tmag-peers` | each agent's plugin directory | the agent's plugin manager |
| Pane state | `@tmag_*` pane options, gone with the pane | `tmag uninstall --purge` |
| `tmag serve` | a tmux window, while you keep it open, and `@tmag_api_addr` while it runs | closing the window |
| Owner credentials | `$XDG_STATE_HOME/tmag/auth/`, or `TMAG_AUTH_DIR`: metadata and verification digests | `tmag auth revoke`, or `tmag uninstall --purge` |
| Sessions and event log | `$XDG_STATE_HOME/tmag/<realm>/` (default `~/.local/state/tmag/<realm>/`): one file of at most 4 MiB per live session, the current event file, with an 8 MiB rotation threshold, and one rotated file, each line of at most 64 MiB, answer sockets under `req/` while hooks wait. The realm names the process table tmag sees, one per container or machine and boot, so containers that share a home directory keep their sessions apart | `tmag uninstall --purge`; ordinary reconciliation preserves foreign realms and legacy state trees |
| Coordination | `<state dir>/coord/`: one format marker, a permanent namespace gate, at most 256 pane, 256 session and 256 request-position locks, and one allocation lock | removing the state directory with `tmag uninstall --purge` |
| Answer endpoints | `<state dir>/req/`: at most 256 `sock-XX`, 256 identity-only `meta-XX` and 256 fixed `temp-XX` positions | safe reuse after the previous listener closed |
| Session publication temporaries | `<state dir>/sessions/<agent>/.tmag-tmp-s-XX`: at most 256 fixed positions per agent, sharing its session stripes | the next publication at that position |

A state directory is dedicated to tmag. Reserved files and names belong to its
one supported writer protocol. Fresh empty directories initialize the fixed
layout directly. Existing state without the current `coord/mode` marker (`pool-v2`) refuses
ordinary reads and writes and requires an explicit migration:

1. Quiesce **tmag invocations**: finish hooks, answer hooks, `serve`, commands and
   lock waiters, and pause their launch paths during the upgrade. tmux and the
   coding agents' main tasks can remain running.
2. Upgrade every hook/launcher to the new binary. Keep old executables and
   rollback binaries from writing this state directory afterward.
3. From your own terminal, run `tmag prune --retire-legacy-locks` with the same
   `TMAG_STATE_DIR`/realm. This declares those preconditions and publishes the
   current format immediately. Agents cannot make the declaration. Unknown
   format markers require inspection or a fresh dedicated state directory.

Migration preserves legacy lock inodes, sockets and unknown files. It never
infers retirement from absent processes, old timestamps or unlocked files, and
never scans or removes old lock files. Mixed-version writers and rollback within
one directory are unsupported. Keep the old tree when moving to a fresh one.

Session publication uses one reserved temporary per agent and stripe, beside
its record, and atomically renames within the same pinned directory. A killed
publisher can leave at most 512 such temporary positions, regardless of historical
session count. The next publisher under that stripe reuses the position. Runtime
root, ancestry, ownership, file type and inode checks refuse aliases or a directory
replaced during an operation. There is no persistent directory-inode registry:
a later invocation trusts the operator-selected dedicated tree. Stop tmag writers
before restoring or replacing it; do not put unrelated files at reserved names.

Answer hooks allocate up to 256 fixed positions; colliding request hashes use
different free positions. The position lock lasts for the listener's whole
lifetime. Allocation removes a leftover socket only after the lock and definite
connection refusal prove it dead. Live or uncertain endpoints, corrupt identity
metadata and aliases prevent reuse. Request identity is checked again by the
socket protocol; a short probe returns only identity, never tool input. Bind and
connect stay within pinned directories on Linux and macOS. Listener close does
not unlink a pathname that could now belong to someone else. Exhaustion or
uncertain ownership leaves the agent's own on-screen dialog in control.

Bounded leftovers can remain until reuse. Hooks and ordinary `prune` perform no
rotating artifact sweeps or legacy-state scans. Session End/Exit handling and
pending event settlement still run; event-log continuity and its checkpoint
transaction remain intact. Ordinary reconciliation preserves foreign realms and
older shared state trees. Idle agents elsewhere may leave their metadata
untouched for weeks.

`tmag uninstall` prints the exact removal steps.
