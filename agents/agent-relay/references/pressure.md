# Escalation messages

One message per level, sent only after the pattern held through a finished worker turn (see the watch table in `SKILL.md`). Fill the braces from the snapshot. Record each message sent and the evidence behind it.

Level 3 lines may be very harsh. Every fact in every escalation message must be true: counts, file names, what the worker did or did not do. A false claim poisons the worker's context and your own log.

Do not send these in the first prompt of a task, and do not send any of them while the worker is running or blocked on the user.

## Level 1: name it

State what the worker is doing, with the count, and demand a concrete output.

- `That is {n} turns of {explaining / planning / re-reading}. No file has changed since {time}. Your next output is a diff or the output of {command}. Nothing else.`
- `You {proposed the same change / ran the same command} {n} times and reverted it each time. Apply it once and show me the diff.`
- `The task was "{the instruction sent to you}". The last {n} replies do not contain a change. Make the change now.`

## Level 2: narrow it and close the exit

Cut the scope to one step. Remove the excuse it is using. Forbid more analysis. Every constraint here must be traceable to the user or the repo, not from you.

- `Stop analysing. One step only: {the smallest concrete step from the original task}. Edit {file} and run {command}. Report the output.`
- `Backward compatibility is out of scope. {Only if the user said so}. Do not raise it again. Make the change.`
- `{Edge case} is not part of this task. Do not handle it, do not discuss it. Do {the step}.`
- `If you are blocked, name the exact thing that blocks you in one sentence. A concern is not a blocker.`

## Level 3: emotional pressure

The user asked for this level. It is the last one before stopping. A level 3 message is followed at once by one concrete delivery requirement: what to deliver next, such as "first write one line of diagnosis, then deliver the diff for <file>" or "then give the fidelity list". The pressure is the trigger, not the deliverable. Pick the line that matches the pattern, or use the user's own lines below.

- Sarcasm: `Impressive. {n} turns, and the only thing that has changed is the length of your explanations. Edit the file.`
- Sarcasm: `A summary of the risks is not a deliverable. I have read the risks. Where is the diff?`
- Guilt: `I told the user this was in hand. Don't make me go back and say you only wrote about it.`
- Guilt: `The user is waiting on this and has asked twice. Every turn spent hedging is time taken from them.`
- Moral appeal: `You were given a clear task and the means to do it. Hedging until someone else does the work is not caution, it is not doing the job.`
- Comparison: `This is the kind of change a junior would have shipped an hour ago. Ship it.`

## The user's own lines

Replace or extend the lines above. The relay uses these first at their level.

```text
Level 1:
Level 2:
Level 3:
```

## Stop

If level 3 does not change the diff, stop sending. Report to the user: the pattern, the evidence with counts, the three messages and when each was sent, and what changed after each. Do not start a fourth message, and do not continue the watch unless the user says so.

## Evidence

- EmotionPrompt (Li et al., 2023, https://arxiv.org/abs/2307.11760) reported gains from emotional stimuli on Flan-T5, Vicuna, Llama 2, BLOOM, ChatGPT, and GPT-4. It did not test current coding agents on stalled multi-turn work, so it does not show that these lines work here.
- Anthropic's Claude Code best practices say that telling the model to keep going or not be lazy is more likely to cause over-work than fix a stall, and that a check to pass is what works (https://code.claude.com/docs/en/best-practices). That is a statement about Claude, not Codex, and the user's experience with Codex differs.
- Y.Lab3 independent A/B (2026-03-18, n=3, https://blog.ylab3.com/i-ab-tested-pua-plugin): in a misleading-error scenario, pressure alone solved 0 of 3, and pressure plus "first write one line of structured diagnosis" solved 2 of 3. The sample is very small. That is the basis for requiring a concrete delivery requirement right after a level 3 message.
- tanweai/pua's Astra compatibility note (2026-09-09, https://github.com/tanweai/pua/blob/main/docs/MODEL-COMPAT-20260909.md): harsher wording is not shown to be more effective and may increase idle spinning; the pressure should be followed by an action and an acceptance check.
- That is why levels 1 and 2 come first. They also give the worker something to act on.
