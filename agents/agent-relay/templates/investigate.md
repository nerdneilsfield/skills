# Investigate (read-only)

```text
Goal
Find out: {U: rewrite of the user's question as a precise question}

Context
- What is already known: {F: facts with where they came from, such as error text copied verbatim or a recorded decision}   (delete if none)
- Where to start: {F: file paths confirmed to exist}   {W: find the rest; list what you read}

Constraints
- Read-only. Do not edit, create, or delete files. Do not run anything that writes, installs, or changes state. No commits.
- {U: anything else the user restricted, only if they stated it}
- Do not propose changes unless the question asks for them.

Done when
- The question above is answered, with a file and line for each claim, or you say what stopped you.

Verify with
- Evidence for each finding: the file and line, or the command and its output.

Deliver as
A final message in three parts: Observed (read or ran, with file and line or command output); Inferred (your reasoning, marked as such); Unknown (what you could not determine and what would settle it).

If unsure
Do not guess. Put it under Unknown. If the question itself is unclear, answer the part that is clear and state the exact question you could not answer.
```
