# Refactor (behavior stays the same)

```text
Goal
Restructure this without changing what it does: {U: rewrite of what the user wants changed and why}

Context
- Code in scope: {F: file paths or symbols confirmed to exist}   {W: if the user named only an area, find its boundaries and list them in your report}
- The reason or pain point: {U: rewrite of the reason or pain point the user gave}   (delete if none)
- Earlier decisions that apply: {F: decision and where it was recorded}   (delete if none)

Constraints
- {U: what must not change, such as a public interface, and what may, only if the user stated it}
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.
- No behavior change. No feature work, bug fixes, or style churn outside the code in scope.
- Do not weaken, skip, or delete a test.
- Keep the change reviewable: if it grows past the stated scope, stop at a working state and report.

Done when
- {U: rewrite of the end state the user gave}
- The checks below pass after the change exactly as they did before it.
- Blocked: if the done condition cannot be met without a product decision, stop and put the question at the top of your report.

Verify with
- {F: test, build, and lint commands and the file they came from}   {W: otherwise find them in AGENTS.md, README, or CI config}
- Run them before you start and record the result as the baseline. Run them again after. A check that fails before you start is reported, not fixed.

Deliver as
A final message with: files changed; the baseline and final result of each command; anything not run or not verified; assumptions made; open questions.

If unsure
If something this prompt depends on is missing and the repo cannot answer it, take the smallest reversible assumption, list it under Assumptions, and carry on. If no reversible choice exists, stop and put the exact question at the top of your report.
```
