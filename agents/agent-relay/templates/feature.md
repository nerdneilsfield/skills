# Add a feature

```text
Goal
Add this: {U: rewrite of the behavior the user wants}

Context
- Requirement or spec: {F: path of the spec or the message where the user stated it}   (delete if none)
- An existing example to follow: {U: rewrite of the example the user pointed to, if any}   {W: otherwise find the closest existing implementation in the repo, follow its pattern, and name it in your report}
- Where it likely lives: {F: file paths confirmed to exist}   {W: find the rest; list the files you read}
- Earlier decisions that apply: {F: decision and where it was recorded}   (delete if none)

Constraints
- {U: scope limits, things out of scope, dependency and approach preferences, only if the user stated them}
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.
- Do not add dependencies the user did not name.
- Do not change behavior outside this feature.
- Match the existing code style and structure.

Done when
- {U: rewrite of the acceptance behaviors the user gave, one per line}
- Each behavior above is covered by a test or by a command whose output shows it.
- Blocked: if the done condition cannot be met without a product decision, stop and put the question at the top of your report.

Verify with
- {F: test, build, and lint commands and the file they came from}   {W: otherwise find them in AGENTS.md, README, or CI config}

Deliver as
A final message with: files changed; each command run with the last lines of its output; anything not run or not verified; assumptions made; open questions.

If unsure
If something this prompt depends on is missing and the repo cannot answer it, take the smallest reversible assumption, list it under Assumptions, and carry on. If no reversible choice exists, stop and put the exact question at the top of your report.
```

If the user's description is too thin to write any acceptance behavior, ask the user. Do not write acceptance criteria for them.
