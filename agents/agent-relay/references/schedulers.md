# Your own timer for the watch

The watch runs on a timer inside the relay agent, not on the coordination host. Default interval: 5–10 minutes. This is the default the user chose, not a number from any tool's documentation. Read 2026-12-08. If the version you run is older than the docs, check before relying on it.

| Relay agent | Native timer | Status |
| --- | --- | --- |
| Claude Code | `/loop`, `CronCreate` | Native, documented |
| Antigravity | `/schedule` | Native, documented |
| OpenCode | Automations: `/automation` | Native since v2.4.0, found in release notes and source, not on the docs pages I read |
| Pi | None | No native scheduler. Substitutes below are not native |

## Claude Code

Docs: https://code.claude.com/docs/en/scheduled-tasks

- `/loop 10m <watch prompt>` runs the prompt every 10 minutes. With no interval, Claude picks one between 1 minute and 1 hour. `CronCreate` (5-field cron, prompt, recurring or once), `CronList`, and `CronDelete` do the same through tools.
- Session-scoped. A task fires only while Claude Code is running and idle, so do not leave your turn blocked on the worker. A task due while Claude is busy fires once when it becomes idle.
- Recurring tasks expire 30 days after creation (7 days before v2.1.330). Up to 50 per session. `CLAUDE_CODE_DISABLE_CRON=1` turns the scheduler off.
- Cloud and Desktop scheduled tasks persist, but cloud tasks run on a fresh clone and cannot see a local worker. Use `/loop`.

## Antigravity

Docs: https://antigravity.google/docs/commands/schedule/ and https://antigravity.google/docs/sidecars/

- `/schedule every 5 minutes, <watch prompt>` in the CLI, App, or IDE. The agent calls its `schedule` tool with a duration or a 5-field cron (`CronExpression`, `Prompt`, optional `MaxIterations`). `IsDaemon` keeps a cron job running after the current task ends; leave it off for the watch.
- Conversation-scoped, wakes the same conversation with its history. `/tasks` lists and cancels.
- Persistent alternative: a `schedule` sidecar or `/automation` (App only). Each run starts a fresh conversation with no memory, so the state would have to live in a file.

## OpenCode

Sources: release notes https://github.com/anomalyco/opencode/releases/tag/v2.4.0 (automations added), v2.3.1 (experimental schedules became automations), and the `automation` tools under `packages/core/src/tool/plugin/` at tag v2.4.5.

- Ask for it: `/automation every 10 minutes, <watch prompt>`. Triggers are a time, an interval, a cron, or an MCP event; a prompt action can wake the creating session. Manage with the same command: list, pause, resume, delete. On by default; `"automations": false` in config disables it.
- I read the command text and tool names, not the argument schema. Let the agent fill the arguments instead of writing them by hand.
- Before v2.3.1 the same thing was `experimental.schedules` and `/schedule`; before that, nothing native.
- If automations are disabled or the version is old, use the community plugin `opencode-routines` (https://github.com/EmilioEsposito/opencode-routines), which adds `/loop` for the same session. This is a substitute, not native.

## Pi

Docs checked: https://pi.dev/docs/latest/usage, /cli, /extensions. Pi's own pitch is a minimal harness that you extend with packages, and none of these pages documents a scheduler. Pi Durable is a library for building durable agents, not a user timer.

Substitutes, all third party and not audited:

1. `pi-scheduler` (https://pi.dev/packages/pi-scheduler): `pi install npm:pi-scheduler`, then `/loop 10m <watch prompt>`. Persists to `.pi/scheduler.json`, runs only while Pi is running and idle, recurring tasks expire after 3 days.
2. `@pi-agents/loop` (https://pi.dev/packages/@pi-agents/loop): `/loop`, plus `cron_create` and an optional `durable` flag. Recurring tasks expire after 7 days by default.
3. OS cron running `pi --print "<watch prompt>"` (documented print mode, https://pi.dev/docs/latest/cli). Each run is a fresh session with no memory, so the previous snapshot must be written to a file and read back.

## The watch prompt

Whatever the timer, the prompt it fires should read like this, with the placeholders filled and nothing else added:

```text
Watch check. Run once and end your turn. Do not create, change, or delete any timer.
Worker: <worker id and host>. Snapshot file: <path>.
1. Read the worker's status and recent output with <host command>. Run git status and git diff --stat in <repo>.
2. Compare with the snapshot file. Write the new snapshot.
3. Name a pattern only if the evidence shows it (idle, circling, defensive, plan only). Otherwise say "working" or "no change" and stop.
4. If a pattern holds after a finished worker turn, send the next message of the ladder in agent-relay and record it in the snapshot file. Do not edit files or answer the worker's questions.
```
