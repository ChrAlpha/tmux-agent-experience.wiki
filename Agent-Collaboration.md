<div align="right"><strong>🇬🇧English</strong> | <strong><a href="https://github.com/ChrAlpha/tmux-agent-experience/wiki/Agent-Collaboration-zh-CN">🇨🇳中文</a></strong></div>

# Agent Collaboration

Agents use the same verbs, run from their tools, and tmag tells who runs one
the way it tells which pane shows a session: from the process table. A
command whose ancestors include an agent's process is that agent's; its
session is one of those the agent's process runs, named by the variable the
agent sets for its tools (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`,
`PI_SESSION_ID` in Pi and oh-my-pi), or the only one. The variable alone proves nothing, and when nothing tells which
session it is, the agent is known and its session is not. `tmag list` marks
the caller's own session, and `--json` reports the caller as `caller`.

Every `Send`, `Halt` and `Answer` records where it came from: the pane, as
`from`, and the agent, as `by`. An agent's verb on its own session is refused
with `self`: the turn it would prompt, stop or answer is the one running the
command. An answer stands in for the person's decision, so an agent may give
one only when `@tmag-answer` is `agents`; otherwise it is refused with
`agent`. This keeps an agent from approving its own or another agent's
prompts by accident, and the log shows every decision an agent made. It is
no security boundary: an agent can type into any pane with tmux itself.

Agents do not use these verbs unless told about them: asked to message
another agent, they type into its pane with `tmux send-keys` and judge its
state from its screen. The `tmag-peers` plugin is what tells them. Its skill,
`peers`, covers when to look at and act on another agent, the verbs, and
never to fall back to tmux. An agent looks when the person asks it to involve
one, or on a signal that a peer shares its work: changes it did not make, or
a branch switch, history rewrite or process stop it is about to make. It
never checks peers routinely. It acts when the person asks, when a peer's
prompt asks within the person's work, or, on its own, to settle a collision
with a peer in the same repository: it leaves the peer's changes alone, tells
the person, and prompts the peer only if it is idle and one short message
settles it. What to do after a refusal or an error comes from tmag itself, on
the line after it, starting with `next:`. In Claude Code the plugin puts
`tmag` on the agent's `PATH`; in Codex, Pi and oh-my-pi the skill runs it from
its own directory. Either way it is a launcher that runs the binary the
agent's hooks run.

A prompt carries no sender of its own, so when an agent sends one, tmag
writes its first line from the caller it proved: which agent and session sent
it, and how to answer. An agent without the skill can follow it too:

```
[tmag] From claude 1787a44e-…, another agent. Answer in your final message.
[tmag] From claude 1787a44e-…, another agent. When done, send your answer on stdin to: tmag reply 1787a44e-… -
[tmag] Reply from codex 01a19fda-…, another agent, to your prompt. Do not reply to it.
```

The first is what `send` writes, for a sender that waits for the turn
(`send --wait`) and reads the answer with `read --last`; the second is what
`send --reply` writes, for a sender that ends its turn and takes the reply as
its next prompt; the third is what `tmag reply` writes. A prompt given to
`send` or `reply` may not itself start with `[tmag]` (a usage error), so a
first line that does was written by tmag about an agent it proved. A
person's prompt gets no such line. An agent with the skill treats such a
prompt as a colleague's request rather than the person's, and does not
answer a reply. Like the rest of the gate, this holds for prompts tmag
delivers; it is no security boundary against text typed into a pane by
other means.

`tmag reply` sends like `send`, but waits for an asker that is busy, until
its `--timeout` (one minute by default), and prompts it once it is idle;
exit 4 then means nothing was delivered. Only an agent whose session tmag
proves can send a reply or ask for one.
