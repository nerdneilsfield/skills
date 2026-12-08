# Bug fix

```text
Goal
Fix this bug: {U: rewrite of the symptom and the expected behavior the user described}

Context
- Error or output, verbatim: {F: pasted text and where it came from}   (delete this line if there is none)
- How to reproduce: {U: rewrite of the reproduction steps the user gave}   {W: if none were given, find or write the smallest reproduction before changing code}
- Where to look: {F: file paths confirmed to exist, each from the user or from a trace}   {W: find the rest; list the files you read in your report}
- Earlier decisions that apply: {F: decision and where it was recorded}   (delete if none)

Constraints
- {U: scope limits and approach preferences, only if the user stated them}
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.
- Fix the cause, not the symptom.
- Do not weaken, skip, or delete an existing test or check to get a pass.
- Change only what the fix needs.

Done when
- {U: rewrite of the acceptance condition the user gave}
- The reproduction no longer fails, and a test that fails before the fix and passes after it covers the bug.
- Blocked: if the done condition cannot be met without a product decision, stop and put the question at the top of your report.

Verify with
- {F: test command and the file it came from}   {W: otherwise find the command in AGENTS.md, README, or CI config}
- Run it before the fix to see the failure, and again after.

Deliver as
A final message with: files changed; each command run with the last lines of its output; anything not run or not verified; assumptions made; open questions.

If unsure
If something this prompt depends on is missing and the repo cannot answer it, take the smallest reversible assumption, list it under Assumptions, and carry on. If no reversible choice exists, stop and put the exact question at the top of your report.
```
