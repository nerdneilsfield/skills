# Default requirements list (written by the user)

The user writes this list once and keeps it. The relay attaches it, unchanged, to every task prompt, after the template and before or after the initiative block (see `templates/README.md`). The content is the user's, so it is a `{U}` source. It is not an intent the relay added, and it is not removed as an unsourced line.

Put it here or in a file the user names. If the user later wants it in the worker's `AGENTS.md` instead, that is a write to the worker's repo: ask the user first. OpenAI's Codex best practices count repeating durable rules in every prompt as a common mistake and prefer `AGENTS.md`, so this stays in one place and is copied, not rewritten.

Keep ask-first entries few. Rules that make the worker ask before acting make it stop more often (OpenAI blog 2026-09, and the community warnings in the research notes).

The block below is the draft from the research notes (§9.1). The user fills in or rewrites it. `{user fills in: ...}` is a placeholder for the user, not for the relay.

```text
Default requirements (set by the user; apply to every task unless the task says otherwise)

Do by default, without asking:
- Run the verification commands for this task and report the command and its output.
- Fix failures that this change caused, including in adjacent code, callers, types, and config, then rerun the affected checks.
- Update docs, examples, and callers that this change makes wrong.
- Make routine, reversible implementation decisions yourself and list them under Assumptions.

Do not do unless the task asks:
- New features, abstractions, compatibility layers, feature flags, dependencies, or tests that only restate the implementation.
- Fixing unrelated problems found along the way. List them in the report.
- Commits, pushes, deletes, migrations, or anything irreversible.

Free to change: {user fills in: directories or modules}
Stop only when: the done condition is met, the user stops you, or you are concretely blocked. When blocked, say what is left and what you need.
```

Both halves matter. "Do by default" is the user's authorization for initiative. "Do not do" stops over-design. A task can override any line; when it does, the task's own line wins, and the confirmation sentence says so.
