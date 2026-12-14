<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/CLI-Reference-zh-CN">🇨🇳中文</a></strong></div>

# CLI Reference

Agent hooks find the plugin's binary on their own, and so do agents with the
`tmag-peers` skill. To use `tmag` from a shell or a script, put the plugin's
`bin` directory on your `PATH`.

## Use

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

Each row is a pane running an agent, followed by sessions no pane shows,
such as a Claude Code background session. WINDOW is tmux's name for the
pane's window. An id is marked `(you)` for the caller's own session, and
otherwise with the agent session that started it, `started by ID` or
`started by you`, and, for an agent calling, how the session is tied to it:
`owes you`, `you owe it`. `tmag list --mine` lists only the caller's
session, the sessions it started, those that owe it an answer and those it
owes one, and the panes that show them; a person, or an agent tmag proves
no session of, gets a usage error.

A target is a session id or a unique prefix of at least 4 characters; the
exact name of a window in the tmux session the caller runs in, or of a
session when no window has it; or a pane as tmux names it: any target-pane
tmux takes on the current server (`%N`, the `work:1.0` that `list` prints,
`{last}`), which tmux itself resolves, or `SERVER:%N` with a socket name (as
for `tmux -L`) or path, as `list` prints a pane of another server. A name
never matches by prefix or pattern, and one that several windows share is
ambiguous; session ids and their prefixes are tried first. `wait` on a pane that shows no session yet lasts until its
agent shows one, as an agent started there a moment ago does from its first
hook; it ends once the pane is gone, or dead as `remain-on-exit` keeps it;
until then the other verbs refuse the pane `unbound`.

`tmag wait [<target>...] [--asked] [--all] [--for STATES] [--timeout D] [--json]`
waits on several sessions at once: until any of them, or `--all`, reaches one
of the states. Each must show a session; a pane that shows none yet is waited
for alone. `--asked` adds every session that owes the caller an answer (see
[Asks and answers](Agent-Collaboration#asks-and-answers)), which counts once
it settled every ask it owes the caller, or is blocked. An ended session
counts too. It prints a line for each that got there, `ID settled, STATE` and
`ID ended`, or `{"reached":[…]}` with `--json`; a timeout exits `4`.

## States

A session's state comes from its agent's hooks alone, wherever the session
runs:

| State | Meaning |
| --- | --- |
| `working` | A turn is running. Kind `background` means the main agent's turn ended while subagents or background tasks still run. Kind `compacting` means a compaction is in progress: a manual compaction of an idle session shows `working (compacting)` and returns it to idle when it finishes. |
| `blocked` | The session waits for you. Kind `permission` (tool or network approval) or `question` (also any dialog a Pi extension opens during a turn, and oh-my-pi's `ask` tool). It stays blocked until every open prompt, from the agent or any of its subagents, is answered. A prompt closes once no call of the tool it asked about is still running in the agent that asked, once that agent's calls settle or the agent stops, or when the main agent's turn ends; a prompt of a subagent still running outlives that turn. A prompt known only from Claude's delayed permission notification, such as a sandboxed command's network request, names neither, and the next finished tool closes it. Antigravity CLI tells no hook of its prompts, so its sessions never show `blocked`. |
| `idle` | Waiting for the next prompt. Kind `error` after a failed turn; `inspect` and `--json` show its `reason`. |
| `unknown` | Reported by nothing yet. A pane shows `unknown` while its agent has not reported (startup, trust dialogs, plugin not installed) or tmag has no proof of the session it shows. |

Kinds are open: a client accepts one it does not know. A Claude turn that
ends without a hook, as after Escape, is ended from Claude's own status file
on the next `tmag list`, snapshot or control check: tmag logs `Idle` and
applies the same idle transition as an interrupt. A permission dialog
answered in Claude's terminal closes from the same file (see
[Answering](#answering)). Only the file's `sessionId`, `status`,
`statusUpdatedAt` and `procStart` are read; a missing, unreadable, foreign or
malformed file changes nothing.

A session ends with its agent's `SessionEnd` (in Pi and oh-my-pi, when it
quits or switches to another session), or when the process it runs in exits
without one, as Antigravity CLI's always does. Optional `last_hook_at` is the session's last hook contact
in JSON and `inspect`, independently of the state's `since`: its record keeps
it, updated at most every ten seconds when nothing else changes, and an event
carries it as of the change, but contact alone logs no event. Contact time
never establishes state freshness, control authority or eligibility for
cleanup.

## Sessions and panes

A session and the panes that show it are separate. A Claude Code, Pi,
oh-my-pi or Antigravity CLI session runs in its terminal's own process, and
so does Codex started with `--no-daemon`; by default Codex runs every thread in a shared daemon, and
Claude Code runs background sessions under its supervisor. Their hooks then
come from a process no terminal owns, with an environment that names no pane,
so `tmag` never trusts `$TMUX_PANE`. A pane shows a session only on evidence:

| Evidence | Proof |
| --- | --- |
| `process` | The session's hooks descend from the pane's own agent process. Claude Code, Pi, oh-my-pi, Antigravity CLI, and Codex run with `--no-daemon`. |
| `title-id` | Codex: the pane's terminal title shows the thread id. |

The attachment holds while the same agent process (pid and start time) runs
in the pane and, for Codex, while its title shows the session. A Codex pane
that shows one of the session's subagents stays attached with view
`subagent`. Bells, `prefix + A` and the pane border act only on attached
panes; a send typed into a pane needs one, while a person's working prompt
or an agent's takes the session's own channel. tmux's displays cannot show
doubt, so a guess is never shown as a fact. Thread names prove nothing: they
come from prompts and repeat.

A session's record lists the panes attached to it, at most eight, and the
client process each is for. A later hook updates those panes through one
guarded tmux call each, without listing panes or the process table: it
writes a pane only while the pane holds the attachment and runs the program
it was attached with, and a Codex pane only while its title shows the
session. A pane tmux shows to hold the attachment no more leaves the list,
and a full pass lists again any attachment it confirms. A hook from a client
in a pane the record does not list takes the full proof path.

Hooks reconcile only on session start, end and switch (including Pi's and
oh-my-pi's event names); tool hooks do not. Read paths still reconcile: `prune`,
`status`, `jump`, the picker and the control gates make a full pass, while
`list` and `watch` snapshots only apply a native idle transition. A pane
retained by `remain-on-exit` after its agent exits, or one whose command
changed, is not live and is neither shown nor counted.

For Codex in its shared daemon, turn on the `thread-id` title item once: run
`/title` in Codex and select `thread-id`. Codex saves the choice in its own
configuration. Until then, Codex sessions are listed with their state, and
Codex panes show `unknown`. The equivalent setting, for people who edit by
hand:

```toml
[tui]
terminal_title = ["activity", "thread-name", "project-name", "thread-id"]
```

A pane that runs `claude attach` shows a background session tmag cannot
prove, and so shows `unknown`; the session is listed on its own row.

## Control

tmag carries a few verbs to a session, the same for every agent: `send` a
prompt, `interrupt` a turn, `answer` a request. Each has one gate, and which
channel carries it is tmag's business, chosen for the session's agent and
runtime, who sends, and what the send asks for:

| Session | `send` | `interrupt` | `answer` |
| --- | --- | --- | --- |
| Claude Code, terminal | pane while idle, inbox while working | pane | hook |
| Claude Code, background | inbox (a person's `--wait` is unsupported) | — | hook |
| Codex, daemon (`runtime: service`) | service: `turn/start` when idle, `turn/steer` with the checked turn when active | service | service |
| Codex, `--no-daemon` | pane while idle | pane | — |
| Pi, oh-my-pi, terminal | pane while idle, inbox while working | Pi: inbox when proven, pane otherwise; oh-my-pi: pane, one Esc | — |
| Pi, oh-my-pi, serving a program | — | — | — |
| Antigravity CLI, terminal | pane while idle | pane | — |
| Antigravity CLI, `-p` or `acp` (`runtime: service`) | — | — | — |

For `send`, a person's prompt is typed into the pane only while the session
is idle and takes the session's own channel while it works. An agent's
prompt always takes the session's own channel, whatever the state, with the
pane as a fallback only while the session is idle and its inbox cannot be
proven; that channel is Claude Code's inbox, tmag's extension in Pi and
oh-my-pi, or the Codex daemon's control socket.

A session's `capabilities` list the verbs some channel carries to it; a verb
nothing carries is refused with `unsupported`. They follow from the agent
and runtime alone, so `send` is listed before an agent's inbox is proven; the
send itself still needs a proven channel, or a pane while the session is
idle. Every delivery reports its channel as `via`, in its output and its
event.

## Reading a reply and turns

`tmag read ID --last` prints the reply that ended a session's last turn,
read from the agent's transcript at the moment of the call: the text of
the message with which Claude Code's model ended the turn, Codex's
`last_agent_message` of the turn's end, the last assistant message of a
Pi or oh-my-pi session file, or the response that ended an Antigravity CLI
turn without calling a tool. A Claude Code turn that ended on an API error,
a usage limit or an interrupt has none, nor does an Antigravity CLI turn
that was interrupted or failed. tmag keeps nothing of it. It reads a
session once its main agent ended its last turn, whatever background work,
such as a subagent, runs on (`busy` otherwise), and only the turn the
session's hooks reported, waiting a few
seconds for the agent to write that turn's end; a turn that ended without a
reply, or a transcript that does not catch up, is the error `no_reply`. It
needs no pane, so it reads sessions in the Codex daemon and Claude Code's
background sessions too. `--json` adds the session and the `turn`. Without
`--last` or `--turns`, `read` prints the pane's recent text.

`tmag read ID --turns N` prints a session's last turns, 1 to 20, oldest
first, in any state: each turn's prompts, the one that started it and those
that arrived while it ran, each quoted, then its reply. `--before ID` pages
back: it prints the N turns before the turn of that id instead, and an id of
no turn the transcript holds is `not_found`. A turn's reply is the one
`--last` reads once the turn ends, and empty while it runs and when it ended
without one. A prompt the
transcript says someone other than the person sent is marked with its
sender, such as
`(peer)` for another session's message or `(task)` for a background task's
notice. Each prompt and reply is cut at 16 KiB, and of a turn's prompts the
first and the last nine are kept. tmag keeps nothing of it. `--json` gives
the session, `turns` and `earlier`, true when the transcript holds a turn
before the first of them. Each turn has its `id`, its `prompts` (`text`,
and `from` when marked), its `reply`, `cut: true` when tmag cut that reply
at 16 KiB (an ellipsis at its end does not say so, and `--last` reads the
reply whole, with its `turn`), where the transcript gives times `since` and
`until`, when its first line and its last as far as written were written,
and `updates`, what the agent wrote on its way other than its reply, oldest
first, each its `text` and, where the transcript gives it, `at`. Claude
Code's updates include the model's narration, which Claude Code shows as it
shows text. Of a turn's updates the last 20 are kept, each cut at 2 KiB, and
`earlier_updates` counts those left out.

## Sending

`tmag send <target> [--wait | --reply] [--timeout D] [--json] [text | -]`
delivers a prompt now by default: an idle session starts a turn with it, and
a working one reads it at its next step. `--reply` delivers the same way and
asks the receiver to answer with `tmag reply` when it is done; it needs a
caller whose session tmag proves. `--wait` asks for a turn of its own: the
session must be idle, the prompt starts a turn, and the command waits until
that turn ends or blocks on a request; `--timeout` (30 minutes by default)
bounds that wait. `--wait` and `--reply` cannot be combined.

Who sends decides which channel carries the prompt. A person's prompt keeps
the person's authority: while the session is idle it is typed through the
pane that shows it, by `process` or `title-id`, when that pane's agent holds
its terminal and shows the main agent; a suspended or backgrounded agent, or
a pane showing a subagent, is refused. While the session works, a person's
prompt takes the session's own channel instead, so nothing is typed into a
busy pane. An agent's prompt always takes the session's own channel,
whatever the state, with the pane only as a fallback while the session is
idle and its inbox cannot be proven. That channel is Claude Code's inbox,
tmag's extension in Pi and oh-my-pi, or the Codex daemon's control socket.
A Codex session run with `--no-daemon`, or an Antigravity CLI session, has
no channel but its pane, so it takes a prompt only while idle; a person's
`--wait` cannot reach a Claude Code background session, which has no pane.

The session must have nothing of tmag's unconfirmed. A `--wait` prompt is
held until the agent starts its turn; an asynchronous prompt until the main
agent reports again. While either mark stands another send is refused
`busy`; both release after 15 seconds, or at once when a refusal or a
channel that took nothing proves the prompt was not delivered. A reply, which
the asker invited, is held only by a `--wait` prompt. A working session with
no channel is refused `busy` rather than typed into. An agent's send to its
own session is refused `self`, and a session that ends before the prompt is
written is the error `ended`. An agent's `--wait` to a session that waits for
it is refused `cycle`, an ask beyond `@tmag-peer-depth` is refused `depth`,
and an ask of a session that owes 16 answers is refused `owing`.

A pane send is a bracketed paste followed by Enter. Control characters are
removed first, so relayed text cannot end the paste early or press keys. A
draft left in the agent's composer is joined to the prompt: neither agent has
a key that clears a draft without side effects, so tmag does not try. Hooks
update a session under the same session lock, so the turn a prompt starts is
always logged after its `Send` event.

When the receiver is a Claude Code session that bypasses permission prompts
and the message attests no bypass (an agent whose recorded class is
`prompting`, or unknown), Claude holds it for the person. tmag still reports
the delivery as written, adds `"held": true` to the `--json` output of `send`
and `reply`, and prints
`the message waits for the person's approval in the receiver's pane` on
stderr: after the delivery line for `send` and `reply`, or before it waits for
`send --wait`. A person's or owner client's message attests the receiver's own
class and is not held for that reason.

`send --wait` reports the state the session reached: `ID idle` when the turn
is over, or `ID blocked (KIND)` when it stopped on a request. Input that
starts no turn, such as a slash command, releases the session after 15
seconds, and `send --wait` then reports `"started": false`. `wait` and `send
--wait` end with error code `ended` when the session ends; a `--wait` that
times out after delivery says the prompt was delivered and what became of it
unknown, so run `tmag wait` again rather than sending it twice.

The `Send` event is logged before the prompt is written. An explicit refusal
after the write proves nothing was delivered; any other error leaves whether
the agent took the prompt unknown, and the error says so. A gate refusal
exits `3`; a channel that took nothing, or an unknown outcome, exits `1` and
says which.

## Replying

`tmag reply <target> [--timeout D] [--json] [text | -]` answers a prompt that
asked for a reply, under the first line `[tmag] Reply from … Do not reply to
it.`, and settles that ask; a reply nothing asked for is refused `unasked`. It delivers now through the asker's own channel — an inbox, or the Codex
daemon's control socket — whatever the asker's state. A pane-only asker gets
it typed into its pane while idle; while that asker is busy, `reply` retries
until `--timeout` (one minute by default) on busy refusals alone. Only an
agent whose session tmag proves can send a reply. A timeout exits `4` and
says whether anything was delivered: a refusal or a channel that took nothing
proves nothing was, so it may run again; any other error leaves the outcome
unknown, and it must not be sent again. Output is `replied to ID (CHANNEL)
seq N`, with the pane id when typed into a pane.

## Through the Codex daemon

A thread in Codex's daemon takes prompts and interrupts through the daemon's
control socket (`$CODEX_HOME/app-server-control/app-server-control.sock`),
whether or not a pane shows it; its terminals show the turn as if typed.
tmag connects for one command and leaves. It acts only when the socket's
process is the one the thread's hooks run in, or an ancestor of it, and asks
the daemon first: `send` without `--wait` takes a thread that is idle or
active, `--wait` requires idle, and `interrupt` requires a running turn. On an
active thread, a send without `--wait` uses `turn/steer` with
`expectedTurnId` set to the turn tmag checked, so the daemon takes it only
while that is still the active turn; a mismatch is refused `changed` and
nothing is delivered. An idle thread keeps `turn/start`. `--wait` keeps tmag's
idle gate, so its prompt starts a turn of its own. The `Send` or `Halt` event
is logged before the daemon is asked, since the daemon runs the turn's hooks
before it answers. The first client to connect to a fresh daemon may be recorded as the
originator of its later threads; tmag connects only to a daemon that already
runs the thread.

## Answering

While a session is blocked, each prompt it waits on is a request in its
`requests`, with an `id`, a `kind` (`permission`, `question` or `plan`), the
`tool` asked about and, for a subagent's prompt, its `agent`. `tmag request`
shows what a request asks, the tool and its input, relayed from where the
agent holds them and never stored. `tmag answer TARGET REQUEST allow|deny`
decides it; `--message` goes to the agent with a deny, and a question is
answered with `--answers '{"question text":"chosen label"}'`.

For Claude Code the plugin's `PermissionRequest` hook is `tmag answer-hook`:
it reports the prompt like every hook, then waits for `tmag answer` while
Claude's own dialog is on screen. Whoever answers first decides, in the
terminal or through tmag. Claude Code tells no hook of an answer given in
its dialog, but its status file shows the dialog closed a moment later, or,
of several dialogs up at once, once the last is answered: the hook then
closes the request itself, logging `Working` while the turn goes on or
`Idle` once it is over, and leaves, and `answer` refuses the request as
`changed`. After No or Esc Claude Code ends the hook first, and the next
`tmag list`, snapshot or control check closes the request the same way. A
subagent's request still closes only as its hooks report it. The hook waits
in background sessions too, so their prompts can be answered with no
terminal at all. On any failure, when its agent exits, or after 3590
seconds, just under an hour, it leaves without a word and the dialog alone
decides. With `@tmag-answer` `off` it does not wait; `answer` is then
refused with `unsupported`, for every agent.

For a thread in Codex's daemon, `answer` joins the thread through the
daemon's control socket, under the same proof as a `send` to the daemon. The daemon replays
the approvals still waiting, each naming the tool call it is about, and tmag
answers the one for the request's call (a command approval for `Bash` and
`write_stdin`, a file change for `apply_patch`), then leaves once the daemon
reports it resolved. Codex's `PermissionRequest` hook does not name the call,
so a request is about the one call of its tool the agent was running when it
asked; when the agent ran several, any of them may be asking, and the request
is answered only in the agent (`ambiguous`). Approvals of other tools, such
as MCP tools, are answered only in the agent (`unsupported`). Codex shows its dialog only
after its hooks have run, so no hook waits there. A Codex decision carries no
message, and a Codex session run with `--no-daemon` can be answered only in
the agent.

Pi and oh-my-pi are answered only in the agent: a Pi dialog belongs to the
extension that opened it, and oh-my-pi's approvals and `ask` tool to its own
UI, which no channel reaches. tmag still reports them as requests, so `tmag
inspect` and alerts show what the session waits on. Antigravity CLI tells no
hook of its prompts: they are answered only in the agent, and tmag does not
see them.

`answer` checks under the session's lock that the request is still open.
Through the hook it logs `Answer` once the hook has taken the decision, and
the request closes with it: the event reports the session, working on if
the prompt was its last. Through the daemon it logs `Answer` before the
daemon is told, still blocked, and the request closes when Codex reports
what followed (the call, or the agent moving on); Codex 0.166 takes
`decline` although its approvals do not list it. Of two answers to one
request at once, one is delivered and the other refused with `changed`. A
request answered in the
terminal a moment before may still take one that the agent then ignores;
what the agent did shows in the events that follow. A sandboxed command's
network request reaches no hook, and can be answered only in the agent.

## Starting

`tmag start <agent|template> [--dir D] [--worktree BRANCH] [--name NAME]
[--wait | --reply] [--timeout D] [--json] [text | -]`, or `tmag start
<agent|template> --resume [--dir D] [--name NAME] [--json]`, opens a tmux
window beside the pane it runs in, in that pane's session, and runs the
agent there, which replaces the window's shell. `agent` is `claude`,
`codex`, `pi`, `omp` or `agy`; a template is a
command the person set as `@tmag-start-NAME`, whose first word runs one of
them, and `tmag start NAME` runs it. The window gets the `PATH` tmag runs
with, and its shell looks a relative entry of it up from the directory the
window opens in: a start whose program the window would not find there, or
whose template names a path that is no program, is refused as usage (exit
`2`) before a window opens, and the line after the error names the agents
the computer has. In a worktree tmag may yet add, a relative entry counts
as holding the program. The directory is `--dir`, by default the
pane's; `--worktree BRANCH` uses the repository's worktree for that branch
under `@tmag-worktrees` (`.worktrees` in the main worktree by default): one
git lists there on that branch, or one tmag adds, from the directory's
`HEAD` if the branch is new. tmag never removes one, and refuses a path that
exists and is no worktree on that branch. `--name NAME` names the window,
which tmux otherwise names after the agent: up to 32 letters, digits, `-` and
`_`, starting with a letter or digit, and not only `0-9`, `a-f` and `-`, which
a session id is made of. A name a window of the session has is refused and
opens no window; tmux decides it as it opens the window, so two starts at
once cannot both take one. A name taken before the start adds no worktree;
one another window takes while the worktree is added is refused too, and
the error names the worktree that stays.

It waits until the pane shows the agent's session, logs a `Start` event (who
started it, the pane, the directory, the template), and, when no agent's
start of the session recorded itself before, keeps the agent session that
runs it, if tmag proves one, as its `started_by` and logs a `StartedBy`
event: the first such start to take the session's lock records itself, a
person's, an owner client's or an unproven agent's records nothing and
leaves the place open. It gives it the prompt
as `send` does, with `--wait` or `--reply`, its first line, obligation and
gates. Codex and Antigravity CLI show their session only from its first
prompt: tmag gives them a fixed one of its own with their command, then the
task once that turn is over. A prompt and its
sender are checked before the window opens. A pane that shows no session
within `--timeout` (two minutes by default), at a trust dialog or a login
say, stays open. The command exits `4`; its JSON error document includes
`pane` with the tmux server and pane ID. A client can read that pane's
screen and use `keys` to answer the dialog. An agent that exits at once
takes its window with it, and the start says that its window closed before
it showed a session. tmag tells a window closed only from its tmux server's
own list of panes: while that server does not list them, as one too slow to
answer does, the start waits on, and ends as the timeout it is, with its
pane. With tmux's `remain-on-exit` on, which keeps the pane
dead, the start says so as soon as the pane is dead, with the exit status
tmux gives, and the pane keeps what the agent printed, for the person to
see. A start whose agent started and whose prompt then failed names the
session in its error, and in `started` with `--json`; run `tmag send` on it,
never `tmag start` again.

With `--resume`, tmag opens the agent's own picker of the sessions it ran in
the directory instead (`claude --resume`, `codex resume`, `pi --resume`,
`omp --resume`, after a template's options), and returns once the window
opens, printing its pane and directory; with `--json`, `{"pane", "dir",
"seq", "resume": true}`, where `seq` is the log's sequence number before the
window opened, and no session. The person picks a session there, or with
`tmag read --lines --json` and `tmag keys`, and it shows as one started in a
pane does: Claude Code, Pi and oh-my-pi once picked, Codex from the first
prompt after. No `Start` event is logged. A resume takes neither a prompt
nor `--worktree`, and only the person works a picker: an agent's resume is
refused with `agent`. Antigravity CLI has no picker, so its resume is
refused as usage.

## Typing for the person

`tmag keys <target> --screen SCREEN [--text TEXT] [KEY...] [--json]` types
into a pane for a person or an owner client, never an agent (`agent`): what
tmag carries no verb for, such as a trust dialog, a login or a menu.
`--screen` is what `tmag read TARGET --lines N --json` gave as `screen`: N
and a digest of those lines with their colours, the cursor and the pane's
size, from the same capture as the text it printed; `ansi`, the lines with
their colours, `cursor` (`x,y`, a cell of the pane counted from 0,0 at its
top left), and `width` and `height`, the pane's size in cells, in that
document show what it tells apart, such as which option a menu selects, or
that the pane was resized. A line the pane wrapped comes as one, longer
than `width`: a client draws the pane by wrapping it at `width`. `title`,
when the agent's pane title names its work, is that title as `inspect`
gives it, from the same capture and no part of `screen`. Right before
typing, under the pane's lock, tmag takes the same capture again and types
only if it matches, `changed` otherwise; text is pasted, bracketed and
without Enter, then the keys are pressed (`Enter`, `Escape`, `Tab`, `BTab`,
`Up`, `Down`, `Left`, `Right`, `Space`, `BSpace`, `C-c`, `y`, `n`, `0`-`9`;
at most 32, after at most 4 KiB of text), in one tmux command. tmux has no compare-and-type:
what the agent draws in between still comes first. A pane whose agent shows
no session yet takes keys too. The `Keys` event records the pane and how
much was typed, never what.

## Changes

`tmag changes <target> [--base REF] [--file PATH] [--json]` lists what the working tree
of the agent's directory changed against `HEAD`, or against nothing before
a first commit, untracked files included, with git's two status letters and
the lines added and removed where git counts them; a list cut short says
so (`truncated`). `--file` prints one file's patch, cut at 1 MiB: a path
from the repository's top, taken literally, of one file reached through no
symbolic link. tmag reads them from git when asked, runs no program the
repository's configuration names, and keeps nothing.

An agent that commits as it goes leaves little against `HEAD`. `--base REF`,
a branch, tag or commit of its repository such as the branch its main
worktree has checked out, compares instead with the commit where `HEAD`'s
history meets `REF`'s: the list holds everything the branch changed since,
committed or not, and none of what `REF` committed since, each file with its
status against `HEAD` (two spaces for one `HEAD` holds as it is) after how
it differs from the base (`A`, `M`, `D` or `T`); the counts and `--file`'s
patch are against the base too. Above the files it names the base and the
commits `HEAD` made since, newest first, the last 50 of them. A `REF` that
names no commit, or whose history and `HEAD`'s do not meet, is `no_base`.
`--json` adds `base` (`ref`, `commit`, `commits` with each `id`, `subject`
and `at`, and `earlier_commits`) and each file's `since`.

`tmag inspect` also shows the title the agent set for its pane, what it
works on as it says; `--json` carries it as `title`. Its text names the agent
session that started it (`started by:`) and each answer it owes (`owes:`,
with the asker, the kind and the depth).

## Interrupting

`tmag interrupt` stops a session's running turn, or declines the prompt it is
blocked on, which ends the turn too. For Claude Code, oh-my-pi and Antigravity
CLI it presses Escape once through a pane, only while the main agent is
working or blocked, when its pane's agent holds the terminal: an idle session
is refused with `idle`. For Pi whose extension serves its inbox, tmag sends an
interrupt request to that proven inbox instead; the extension checks the live
session, refuses an idle one with `idle`, and calls `ctx.abort()` on the
running turn, a dialog layer included. Without a proven inbox, Pi falls back
to Escape in its pane. Escape twice on an empty composer opens a menu in
Claude Code, Pi and oh-my-pi, so after an interrupt another is refused until
the agent reports again, or for 90 seconds. Codex then reports `Interrupt`,
and Pi and oh-my-pi the end of the aborted turn, and the session is idle. A
blocked Pi or oh-my-pi declines its dialog on Escape and decides itself
whether the turn goes on, which it reports. Claude Code reports nothing, not
even its idle notification, and Antigravity CLI no hook at all, so tmag
records what it delivered: the `Halt` event reports the session idle, its
prompts declined.
