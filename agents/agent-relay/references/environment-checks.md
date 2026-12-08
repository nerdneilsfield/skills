# Environment checks (read-only)

Run these when the worker keeps stopping early, circling, or shrinking scope. They explain some of those patterns, and they are cheaper than another escalation. Observe and report. Do not change the worker's configuration. A change to `AGENTS.md` or settings is a write and needs the user's yes.

| Check | How to look, read-only | Why | Source in the research notes |
| --- | --- | --- | --- |
| Reasoning effort changed mid-thread | Compare the effort at the start of the thread with the effort of later turns, from the worker's session log or its host's view | A comment on issue #60258 reports that runs finished when the turn's effort matched the thread's starting effort and stopped early more often when it did not. Small sample, not confirmed by OpenAI | §2.1 (#60258, #60133) |
| `codex exec` driving a worker that relies on `/goal` | See whether the worker was started with `codex exec`, and whether a goal was set | `codex exec` exits after the first turn and cuts off the automatic continuation of a goal that is still active. Issue #60308 reproduced on 0.159/0.164/0.167/0.171 and was open as of 2026-12-07. Interactive TUI and app-server runs are not affected | §1.5 |
| Old, strong ask-first rules in the worker's `AGENTS.md` | Read the worker's `AGENTS.md` files (repo and global) for rules such as "ask before changing anything" | OpenAI's 2026-09 blog suggests removing old strong ask-first rules, which make the model stop too early | §2.3, §6.2 |

Report each as: what you checked, what you saw, and where. Say "not checked" when you could not see it. Do not propose a configuration change as a fix; list what you found and let the user decide.

## `/goal` as a continuation tool

`/goal` is a Codex feature (CLI 0.128.0, 2026-04-30; out of experimental on 2026-05-21). It keeps a persistent objective on the thread: "A Goal says: keep working until this outcome is true" (official Goals cookbook). It runs on the worker's side, so it is not the relay's timer. The user's watch timer stays on the relay agent (`references/schedulers.md`).

Use it only if the user chooses to. A goal needs a checkable finish line; the cookbook says not to use one when the finish line is vague. The pitfall above applies: under `codex exec` it is not reliable. This skill does not know the command syntax for setting a goal through Orca, herdr, or Paseo; check the host's own docs.
