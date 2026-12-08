# Write tests

```text
Goal
Write tests for: {U: rewrite of what the user wants covered}

Context
- Code under test: {F: file paths or symbols confirmed to exist}   {W: if the user named only a feature, find the code and list it in your report}
- Behavior to pin down: {U: rewrite of the behavior the user wants pinned down}   (delete if none)
- Test conventions: {F: an existing test file or doc that sets them}   {W: otherwise find the repo's test layout, framework, and naming and follow them}

Constraints
- {U: what to include or exclude, only if the user stated it}
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.
- Do not change production code. If a test cannot be written without changing it, stop and report that.
- Test behavior, not implementation details.
- Do not weaken, skip, or delete an existing test.

Done when
- {U: rewrite of the coverage target or cases the user gave}
- Every new test passes on the current code.
- Every new test fails when the behavior it covers is broken. Show how you checked.
- Blocked: if the done condition cannot be met without a product decision, stop and put the question at the top of your report.

Verify with
- {F: test command and the file it came from}   {W: otherwise find it in AGENTS.md, README, or CI config}

Deliver as
A final message with: tests added (file and name); each command run with the last lines of its output; for each new test, the evidence that it fails when the behavior breaks; anything not run or not verified; assumptions made; open questions.

If unsure
If something this prompt depends on is missing and the repo cannot answer it, take the smallest reversible assumption, list it under Assumptions, and carry on. If no reversible choice exists, stop and put the exact question at the top of your report.
```
