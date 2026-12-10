<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Agent-Collaboration-zh-CN">🇨🇳中文</a></strong></div>

# Agent Collaboration

Agents use the same verbs, run from their tools, and tmag tells who runs one
the way it tells which pane shows a session: from the process table. A
command whose ancestors include an agent's process is that agent's; its
session is one of those the agent's process runs, named by the variable the
agent sets for its tools (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`,
`PI_SESSION_ID` in Pi and oh-my-pi, `ANTIGRAVITY_CONVERSATION_ID` in
Antigravity CLI), or the only one. The variable alone proves nothing, and when nothing tells which
session it is, the agent is known and its session is not. `tmag list` marks
the caller's own session, and `--json` reports the caller as `caller`.

Every `Send`, `Halt`, `Answer` and `Owes` records where it came from: the pane, as
`from`, and the agent, as `by`. An agent's verb on its own session
is refused with `self`: the turn it would prompt, stop or answer is the one
running the command. An answer stands in for the person's decision, so an
agent may give one only when `@tmag-answer` is `agents`; otherwise it is
refused with `agent`. This keeps an agent from approving its own or another
agent's prompts by accident, and the log shows every decision an agent made.
It is no security boundary: an agent can type into any pane with tmux itself.

Agents do not use these verbs unless told about them: asked to message
another agent, they type into its pane with `tmux send-keys` and judge its
state from its screen. The `tmag-peers` plugin is what tells them. Its skill,
`peers`, covers when to look at and act on another agent, the verbs, and to
talk to agents only through tmag: tmux opens windows, tmag talks to agents. An agent looks when the person asks it to involve
one, or on a signal that a peer shares its work: changes it did not make, or
a branch switch, history rewrite or process stop it is about to make. It
never checks peers routinely. It acts when the person asks, when a peer's
prompt asks within the person's work, or, on its own, to settle a collision
with a peer in the same repository: it leaves the peer's changes alone, tells
the person, and sends it one short message (`tmag send`) only if that
settles the collision. What to do after a refusal or an error comes from
tmag itself, on the line after it, starting with `next:`. In Claude Code the
plugin puts `tmag` on the agent's `PATH`; in Codex, Pi, oh-my-pi and
Antigravity CLI the skill runs it from its own directory. Either way it is a
launcher that runs the binary the agent's hooks run. Antigravity CLI's Auto
mode runs commands in a sandbox that hides tmag, so the skill has it run tmag
through `run_command` with `BypassSandbox`. A tmag that runs in another
process table than its tmux server, a sandbox's say, can prove neither an
agent nor the person: it refuses every command but `help`, `version` and the
hooks, and its `next:` line says to run it outside the sandbox.

An agent the person asks for a peer that does not run yet starts it with
`tmag start`, in a tmux window beside its own, where the person can watch it
and take it over, and works with it like any other peer:

```sh
tmag start claude --reply --timeout 2m - <<'EOF'
Review the parser in internal/parse.go and list the bugs you find.
EOF
```

`tmag start` waits until the new agent shows its session, then delivers the
prompt as `tmag send` does (see [Starting](CLI-Reference#starting)).
`--worktree BRANCH` gives it a git worktree of its own, so it changes none of
the caller's files, and `--name NAME` names its window, which the person sees
in tmux and an agent uses as its target. To see what a peer in the same repository changed before
touching its files, an agent runs `tmag changes ID`; `tmag inspect ID` shows
the title the peer set for what it works on.

A prompt carries no sender of its own, so when an agent sends one, tmag
writes its first line from the caller it proved: which agent and session sent
it, and how to answer. An agent without the skill can follow it too:

```
[tmag] From claude 1787a44e-…, another agent. Answer in your final message.
[tmag] From claude 1787a44e-…, another agent. When done, send your answer on stdin to: tmag reply 1787a44e-… -
[tmag] From claude 1787a44e-…, another agent. No answer needed.
[tmag] Reply from codex 01a19fda-…, another agent, to your prompt. Do not reply to it.
```

The first is what `send --wait` writes, for a sender that waits for the turn
and reads the answer with `read --last`; the second is what `send --reply`
writes, for a sender that ends its turn and takes the reply as its next
prompt; the third is what `send` writes without a flag, for something a peer
should know now, and asks for no answer; the fourth is what `tmag reply`
writes. A prompt given to `send` or `reply` may not itself start with
`[tmag]` (a usage error), so a first line that does was written by tmag about
an agent it proved. A person's prompt gets no such line. An agent with the
skill treats such a prompt as a colleague's request rather than the person's;
a line ending `No answer needed.` is taken into account and not replied to;
and it does not answer a reply. Like the rest of the gate, this holds for
prompts tmag delivers; it is no security boundary against text typed into a
pane by other means.

A send without a flag delivers now through the peer's own channel — an
inbox, or the Codex daemon's control socket — whatever its state: an idle
agent starts a turn, and a working one reads the prompt at its next step.
The pane is only the fallback while the session is idle and its inbox cannot
be proven. Choose the response you need: `tmag send ID -` for what a peer
should know now, which gets the line `No answer needed.`; `send --reply` for
long work, whose answer arrives later as a prompt; `send --wait` for a short
question, which needs the peer idle and starts a turn of its own.

`tmag reply` writes the reply line and delivers now through the asker's own
channel — an inbox, or the Codex daemon's control socket — whatever its
state. A pane-only asker gets it typed into its pane while idle; while it is
busy, `tmag reply` retries until `--timeout` (one minute by default) on busy
refusals alone. It exits 4 on a timeout and says whether anything was
delivered: a refusal or a channel that took nothing proves nothing was, so
it may run again; any other error leaves the outcome unknown, and it must not
be sent again. Only an agent whose session tmag proves can send a reply or
ask for one, and a reply answers only an ask for one (see below).

## Asks and answers

Agents' relations are flat: any agent may ask any other, and none is
another's parent. Who started a session is its `started_by`, which grants
nothing; tmux and the person keep it running, in a window that stays until
closed. What a parent would give, tmag gives per ask:

- `tmag list` marks each session with the agent session that started it
  and, for an agent that runs it, how the session is tied to it: `started by
  you`, `owes you`, `you owe it`. `tmag list --mine` lists only the agent's
  own session and those tied to it, with their windows' names, which is how
  an agent finds the peers it runs again after its context was summarized.

- An agent's `send --reply` or `send --wait` is owed to it until answered.
  The receiver's `owes` in `tmag list --json` names the asker, the `kind`
  (`reply` or `final`), the `depth` and since when. A person's prompt is
  owed nothing. A session owes at most 16 answers; an ask beyond them is
  refused `owing`.
- `tmag reply` settles the oldest ask for a reply the agent owes its asker,
  which it claims before it delivers, so two replies at once answer one ask
  once. A reply to an agent that asked for none, or that asked with `send
  --wait` and reads the answer from the final message, is refused `unasked`.
  An ask of `send --wait` is settled when the turn it started ends.
- A reply is not held off by a message queued for the asker before it: the
  asker invited it. An agent that asks several peers and gathers their
  answers in one turn runs `tmag wait --asked --all`, which ends once every
  one has answered, ended, or needs the person, and takes the replies at its
  next step.
- When a session that owes a reply ends, tmag tells the asker through its
  own channel, once, in the one prompt tmag writes on its own account:
  `[tmag] Notice: codex 01a1e902-… ended without answering your prompt. No answer needed.`
  It does so from the end it logged, which lists what the session owed, in
  a detached `tmag notify --ended SEQ`, which also closes what other agents
  owed the session that ended.
- An agent's `send --wait` to a session that waits for it, itself or through
  others, is refused `cycle`: both would wait until a timeout. `send
  --reply` holds no turn and closes no cycle. Two agents that ask each other
  at the same instant can still both wait, until their `--timeout`.
- An ask from an agent that owes an answer to a session that still runs is
  one deeper than that answer. An ask deeper than `@tmag-peer-depth` (3 by
  default; `off` bounds it only at 255) is refused `depth`.

Claude Code labels every inbox message as from another session and applies
its own inbound controls. tmag attests the sender's permission class in the
message: a person or owner client speaks with the receiver's class; an agent
uses its own recorded class (`bypass` only for `bypassPermissions`,
`prompting` otherwise), and none when tmag cannot prove one. A bypass receiver
holds a message that attests no bypass (`prompting` or unknown) unless its
`crossSessionInbound` is `accept`; tmag reports the message as written and,
when it knows the receiver is bypass and no bypass was attested, prints
`the message waits for the person's approval in the receiver's pane` on stderr.
The message also names the receiver session tmag recorded, so a frame for a
session Claude no longer serves (after `/clear` or `/resume`) is dropped; that
close looks the same as acceptance or a hold, so tmag reports only that the
frame was read.
