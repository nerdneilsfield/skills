# Environment checks (read-only)

Run these when the worker keeps stopping early, circling, or shrinking scope. They explain some of those patterns, and they are cheaper than another escalation. Observe and report. Do not change the worker's configuration. A change to `AGENTS.md` or settings is a write and needs the user's yes.

| Check | How to look, read-only | Why | Source in the research notes |
| --- | --- | --- | --- |
| Reasoning effort changed mid-thread | Compare the effort at the start of the thread with the effort of later turns, from the worker's session log or its host's view | A comment on issue #60258 reports that runs finished when the turn's effort matched the thread's starting effort and stopped early more often when it did not. Small sample, not confirmed by OpenAI | §2.1 (#60258, #60133) |
| `codex exec` driving a worker that relies on `/goal` | See whether the worker was started with `codex exec`, and whether a goal was set | `codex exec` exits after the first turn and cuts off the automatic continuation of a goal that is still active. Issue #60308 reproduced on 0.159/0.164/0.167/0.171 and was open as of 2026-12-07; re-checked 2026-12-08: still open. Whether it is fixed in a pre-release newer than commit `9533536` (2026-12-07) was not checked. Interactive TUI and app-server runs are not affected | §1.5 |
| Old, strong ask-first rules in the worker's `AGENTS.md` | Read the worker's `AGENTS.md` files (repo and global) for rules such as "ask before changing anything" | OpenAI's 2026-09 blog suggests removing old strong ask-first rules, which make the model stop too early | §2.3, §6.2 |

Report each as: what you checked, what you saw, and where. Say "not checked" when you could not see it. Do not propose a configuration change as a fix; list what you found and let the user decide.

## `/goal` as a continuation tool

`/goal` is a Codex feature (CLI 0.128.0, 2026-04-30; out of experimental on 2026-05-21). It keeps a persistent objective on the thread: "A Goal says: keep working until this outcome is true" (official Goals cookbook). It runs on the worker's side, so it is not the relay's timer. The user's watch timer stays on the relay agent (`references/schedulers.md`).

Use it only if the user chooses to. A goal needs a checkable finish line; the cookbook says not to use one when the finish line is vague. The pitfall above applies: under `codex exec` it is not reliable. How a goal is set depends on the host. Codex parses `/goal` only in its TUI; `codex exec` does not, and its app-server takes a `thread/goal/set` request instead.
- Paseo: `paseo send <id> "/goal <objective>"`, as a separate text message without `--image`. Paseo turns it into `thread/goal/set`. Needs Codex 0.128.0 or newer.
- herdr: `herdr agent prompt <target> "/goal <objective>"` runs the command only if the whole line stays under 1000 characters; longer text is sent to the model as ordinary text. Point the objective at a file for details. Worker must be the TUI.
- Orca: no command sets a goal. Do not send `/goal` through `send`; it arrives as text. Put the finish line in the spec.

The objective is limited to 4,000 characters. A worker started with `codex exec` cannot keep a goal going whatever the host (issue #60308, open as of 2026-12-08).

OpenCode has its own `/goal` (2.2.1 and later). Pi has none built in; the third-party `pi-goal-x` extension adds one, and `/goal-direct <objective>` starts it without drafting (community source). Whether either can be set from outside the TUI, or through a host, was not checked. The host-specific details are in `references/hosts.md`.
