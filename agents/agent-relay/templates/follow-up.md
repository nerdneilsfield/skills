# Follow-up, correction, or added instruction

Use this when the worker already has the task and the user adds to it, or the worker's last turn missed. It is not a pressure message; those are in `references/pressure.md`.

```text
Goal
Still to do: {U: rewrite of what the user wants now}

Context
- The original task: {F: where it was sent, as it was sent}
- What came back: {F: what you observed, such as the diff stat, a command's output verbatim, or the worker's own sentence quoted}
- What is wrong or new: {U: rewrite of the user's correction or addition}   {F: for a miss, the line of the original task it fails, quoted next to what was observed}

Constraints
- {U: anything the user said to keep, drop, or avoid}
- Everything in the original task still applies unless a line above overrides it.
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.
- Do not redo work that was correct.

Done when
- {U: rewrite of the condition the user gave}   {F: otherwise the original task's done condition}

Verify with
- {F: the original task's verify command}   {W: otherwise find it in AGENTS.md, README, or CI config}

Deliver as
A final message with: what changed in this turn; each command run with the last lines of its output; anything not run or not verified; assumptions made; open questions.

If unsure
If something this prompt depends on is missing and the repo cannot answer it, take the smallest reversible assumption, list it under Assumptions, and carry on. If no reversible choice exists, stop and put the exact question at the top of your report.
```

## Limit

This is the second correction on the same point at most. If a second correction did not land, do not send a third. Write a fresh prompt from the template that matches the task, put in what was learned as `{F}` facts, and tell the user you restarted it.
