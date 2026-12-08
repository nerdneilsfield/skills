# Code review

```text
Goal
Review this change: {U: rewrite of what the user wants reviewed}

Context
- The change: {F: base commit or branch and the head, from git, or the diff file path}
- What it should do: {F: path of the spec or the message where the user stated it}   {U: rewrite of what the user said it should do}   (delete if none)
- Repository rules that apply: {F: AGENTS.md or contributing doc path}   {W: otherwise find the repo's own conventions}

Constraints
- Read-only. Do not edit files, create commits, or push.
- {U: the focus or exclusions the user stated, such as correctness only}
- Report only problems you can describe with a concrete failure: the input or sequence that breaks, and what goes wrong.
- Skip style and naming unless the repo's own rules require them.

Done when
- Every changed file has been read, and each finding is reported with its failure scenario, or you state that you found none.

Verify with
- For each finding: file and line, and either a command that shows it or the reasoning steps to the failure.
- {F: test command and the file it came from}   {W: otherwise find it}   Run it if it is cheap and say what it showed.

Deliver as
A final message: findings ordered by severity, each with file and line, the failing scenario, and the evidence; then Checked and clean (what you looked at that had no problem); then Not checked. "No findings" is a valid result.

If unsure
Do not pad the list to look thorough. Mark a doubtful point as Unverified with what would settle it. If you cannot tell what the change is meant to do, say so first instead of reviewing against a guess.
```
