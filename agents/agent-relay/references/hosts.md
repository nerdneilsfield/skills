# Hosts: send to the worker, read it back

The host only carries messages and shows state. It does not schedule your watch (see `references/schedulers.md`) and it does not decide anything. Commands below come from each project's own docs, read 2026-12-08. Flags change; if one is rejected, run the command with `--help` and use what it prints.

## Orca

Docs: https://orca.dev/docs/cli/orchestration. Orchestration is marked Experimental and must be enabled under Settings → Experimental. `orca status --json` should succeed first. Orca never types into an agent's terminal input; messages are mail the worker reads with `check`, so a receipt means stored, not read.

| Need | Command |
| --- | --- |
| Start the worker on the prompt | `orca orchestration run-create --objective "<intent line>"`, then `task-create --spec "<prompt>" --task-title "<title>"`, then `worker-start --task <taskId> --worktree current --agent codex` |
| Message it later | `orca orchestration send --to dispatch:<dispatchId> --subject "<s>" --body "<text>"` |
| Read what it did | `orca orchestration worker-read --dispatch <dispatchId> --limit 50` |
| State | `orca orchestration worker-show --dispatch <dispatchId>`; `task-list` |
| Its questions and completion | `orca orchestration check --run <runId>` (reads mail; workers report with `worker_done` and ask with `ask`) |
| Stop it | `orca orchestration worker-stop --dispatch <dispatchId>` (only when the user says so) |

After `worker-start`, end your turn; Orca wakes you when the worker reports, asks, or stops. A worker stopped at a permission prompt is waiting for a person: pass it up. `--agent` takes Orca agent IDs such as `codex` and `opencode`; whether `pi` is accepted was not confirmed, so check `orca orchestration worker-start --help`. Orca ships its own guide: `orca skills get orchestration --full`.

Images: Orca has no image flag. `worker-start` and `send` carry text only (`--spec`, `--spec-file`, `--body`, `--body-file`), and `send --file` is for mail to bots, not to workers. Put the PNG inside the worker's worktree and name its path in the spec; Codex opens it with its `view_image` tool. Goal: Orca has no command that sets a Codex goal. A `/goal ...` line in a spec or `send` body reaches the worker as plain text, not as a command. If the user wants a goal, write the finish line into the spec and say so in the confirmation line.

## herdr

Docs: https://herdr.dev/tui/docs/cli-reference/ and https://herdr.dev/tui/docs/agent-automation/. The worker is a recognised agent in a pane next to yours. Supported kinds include `codex`, `opencode`, and `pi`.

| Need | Command |
| --- | --- |
| Create a pane | `herdr pane split --current --direction right --cwd "$PWD" --no-focus` (pane id in `.result.pane.pane_id`) |
| Start the worker in it | `herdr agent start <name> --kind codex --pane <pane_id>` |
| Send the prompt | `herdr agent prompt <target> "<text>"` |
| Read output | `herdr agent read <target> --source recent-unwrapped --lines 120` |
| State | `herdr agent get <target>`; `herdr agent list` (states include idle, working, blocked, done) |
| Wait | `herdr agent wait <target> --until done --timeout <ms>`; with no timeout it waits forever, so always pass one, and do not block your turn on it |

`agent prompt` returns `agent_blocked` without sending when the worker sits at a dialog. That dialog is the user's to answer; do not use `agent send-keys` on it without their yes. A timeout or `agent_prompt_stalled` does not prove the prompt was not delivered: read the agent before sending again. `herdr agent prompt` can prompt a worker that is mid-turn.

Images: herdr sends text only. Put the PNG inside the worker's checkout and name its path in the prompt; Codex opens it with `view_image`. Goal: `herdr agent prompt <target> "/goal <objective>"` types the line into Codex's TUI as a bracketed paste and presses Enter, which runs the command only while the whole line stays under 1000 characters. A longer paste is folded into a `[Pasted Content N chars]` placeholder and goes to the model as ordinary text. Keep the line short and point it at a file in the repo, for example `/goal Complete .agent-relay/<task>.md; done when <command> exits 0`. Read the worker back to see that the goal was set. This works only for a worker started with `agent start --kind codex` (the TUI), not for `codex exec`. The flow is inferred from Codex and herdr source and was not run; Windows has extra Codex paste handling in herdr.

## Paseo

Docs: https://paseo.sh/docs/cli (the repo README, https://github.com/getpaseo/paseo, shows the same commands).

| Need | Command |
| --- | --- |
| Start the worker on the prompt | `paseo run --provider codex --no-wait "<prompt>"` (add `--quiet` to print only the agent id) |
| Message it | `paseo send <id> "<text>" --no-wait` |
| Read output | `paseo logs <id> --tail 20`; `paseo attach <id>` streams live |
| State | `paseo ls` |
| Wait | `paseo wait <id> --timeout <seconds>`; do not block your turn on it |
| Stop it | `paseo stop <id>` (only when the user says so) |

The published CLI page says `paseo send` from an agent (`PASEO_AGENT_ID` set) defaults to `queue`; Paseo's source docs and the `paseo send` help text say `steer`. Pass `--behavior` explicitly every time (`--behavior queue` unless the message must reach the worker mid-turn). `--behavior steer` adds it to the running turn; `--behavior interrupt` stops the turn first. Use steer or interrupt only for a watch escalation while the worker is mid-turn and circling. `--provider` takes a provider id, such as `codex` or `opencode`; the docs list Pi as supported but the id was not confirmed, so check `paseo provider diagnostic <provider>`. Paseo has its own `paseo schedule`; do not use it for the watch.

Images: `paseo run --image <path>` and `paseo send <id> --image <path>` attach image files (repeat the flag for several). The CLI reads the file and the daemon hands it to Codex. Goal: `paseo send <id> "/goal <objective>"` is intercepted by Paseo's Codex provider and sets the goal through Codex's app-server (`/goal pause`, `/goal resume`, `/goal clear` also work). It needs Codex 0.128.0 or newer, and it runs without cancelling a turn in progress. Send it as its own message: a message with `--image` is no longer plain text and is not read as a command. Check `paseo logs <id>` for "Goal set: ...". Whether `paseo run "/goal ..."` as the very first prompt is intercepted was not confirmed, so create the worker with the task first, then send the goal.
