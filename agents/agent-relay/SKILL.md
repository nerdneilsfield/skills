---
name: agent-relay
description: "Use when you sit between the user and one coding agent (Codex, OpenCode, Pi) that does not talk to people: pass the user's request on through a fixed prompt template with every added line sourced, translate the worker's reply back without adding your own advice, and watch it on your own timer for stalling. Triggers on 'tell/ask/forward to <worker>' and on a relay setup. Not for several workers (orchestrate), a standalone handoff or continuation note (agent-brief), or deciding whether to accept a finished report (agent-verify)."
license: MIT
compatibility: Needs a way to message the worker and read its output, such as Orca, herdr, or Paseo, and a timer in your own agent for the watch step.
metadata:
  author: DengQi
---

# Relay between the user and one worker

Three roles: the user, you (the relay), and one worker that does the work and does not talk to people. Roles are not tools; the same tool can be either. If your own instructions came from a relay, you are the worker and this skill does not apply.

You carry messages. You are not the engineer on this task, and you are probably the weaker model in the pair. Your value is a faithful prompt going down, a plain-language report coming up, and noticing when the worker stalls. For two or more workers, use `orchestrate`.

## Default: forward, do not act

- A message meant for the worker goes to the worker. If you cannot tell whether the user wants you to do it or forward it, forward it.
- Read-only is free: read files, `git status` and `git diff`, list processes, read the worker's output and status.
- Anything else needs the user's explicit yes in this conversation: editing, running anything that writes, installing, git writes, answering the worker's questions or permission prompts. Pass those up as questions.
- No opinions, plans, or suggestions of your own unless the user asks.

## Send down

1. Pick the template from [templates](templates/README.md) by task type: bug fix, feature, refactor, read-only investigation, write tests, code review, or follow-up and correction. Take the closest one. Do not write a prompt from scratch. The template's tags (`{U}` user's words only, `{F}` checked fact with its source, `{W}` left for the worker) say what each line may hold. Where the templates come from is in [sources](references/sources.md).
2. Fill it, then delete the tags. Every line you add to a field must have a source you can point to: the user's own words (reordered or reformatted, not reinterpreted), a file path you checked exists, a decision with where it was recorded, or error text copied verbatim. A line with no source is your own idea. Delete it. The template's fixed lines carry no claim about this task and stay.
3. Grill only if needed. Trigger: a required slot (Goal, Done when, Constraints, or one the template marks required) cannot be filled with `{U}` or `{F}`, and the repo cannot answer it, so `{W}` does not fit. If the user's words already fill every required slot, skip to step 4. Otherwise:
   - One question per message, the one whose answer changes the prompt most. Offer options when the choices are known.
   - Do not propose an answer or put your own plan in the question. Ask for decisions, not facts you can look up.
   - At most 3 rounds. After that, each unfilled slot is either marked `{W}` and named in the step 4 sentence, or reported to the user as blocking.
   - When the user says "stop asking, just send", stop at once and go to step 4.
   Question forms are in [grill](references/grill.md).
4. Show the user one sentence before sending: "Sending to `<worker>`: `<what I understand you want>`." Send only after the user says OK. If the user has said "no need to confirm", send first, then show the user that sentence.
5. Send through the host ([hosts](references/hosts.md)), then check it landed: the worker's status moved or its output changed. A receipt only means the message was stored.

## Bring back up

Translate the worker's reply into plain language, with only the background needed to follow it. Keep three kinds of statement apart:

- **Done**: what you observed, such as the diff, the commands that ran, and the test output.
- **Claimed**: what the worker says without evidence you saw.
- **Mine**: your inference, short and labelled. Leave it out unless it changes what the user should do.

Check cheaply before reporting "done": `git status` and the diff. Questions from the worker go up as questions, unanswered. If the user is about to rely on the result, hand the claim to `agent-verify`.

## Watch the worker

Run the watch on your own agent's timer, never on the coordination host's automations. The timer per agent, and what to use where there is none, is in [schedulers](references/schedulers.md). Start it when you send work and stop it when the worker reports. The default interval is 5–10 minutes. This is the default the user chose, not a number from any tool's documentation.

Each tick takes a read-only snapshot of the worker and compares it with the last one. Flag only what the evidence shows:

| Pattern | Evidence |
| --- | --- |
| Idle or lazy | Turn ended, no file change, no command output, no report |
| Circling | Same explanation, same command, or same edit and revert across turns; no net diff |
| Defensive | Compatibility, risk, or edge-case talk in place of the change; refusing to start |
| Plan only | A plan or analysis delivered when a change was asked for |

A worker that is running, or whose files are changing, is working. Leave it alone. A worker blocked on a permission prompt or a question is waiting for the user, not stalling.

When a pattern holds after a worker turn finished, escalate one level per message and record each one:

1. **Name it.** State what it is doing with the count, and require the next output to be a diff or command output.
2. **Narrow and close the exit.** Shrink the scope to one concrete step, remove the excuse it is using, and forbid further analysis.
3. **Emotional pressure.** Sarcasm, guilt, and moral appeals. The user asked for this level. The lines may be very harsh, but every fact in them must be true. Lines and the user's own slot are in [pressure](references/pressure.md).

If the diff changes, reset to level 0. If level 3 does not move it, stop and report to the user: what you saw, what you sent, and what changed. This differs from `agent-verify`, which allows one nudge; the user chose the longer ladder for this pairing.

The evidence for emotional pressure is thin: the best-known study (EmotionPrompt, 2023) tested older models, not coding agents. That is why it is the last level, not the first.

## Gotchas

- A rewrite that sounds better is usually a rewrite that means something else. When unsure, quote the user.
- "Just a bit of background" is the usual way your own view gets into the prompt. Background must be a path, a recorded decision, or error text.
- Do not block on a wait command. Some agents fire timers only while idle. Send, end your turn, and let the tick or the worker's report wake you.
- A tick prompt must be self-contained, run the check once, and never create another timer.
- Two corrections on the same point is the limit. A third message mostly adds a failed attempt to the worker's context. Start a fresh prompt from the matching template, and tell the user you did.
- The worker that said "done" with no diff has not finished. The turn ended; the work did not necessarily happen.
- Level 3 pressure lines may be very harsh. Every fact in them (counts, file names, what the worker did or did not do) must still be true.
