# Prompt templates for the worker

Pick one by task type, copy its prompt block, fill every field by rewriting the user's intent, and remove the tags before sending. The user's own words are not sent to the worker; keep them on your side to check the rewrite. If a required field (Goal, Done when, Constraints) has no `{U}` or `{F}` and cannot be `{W}`, run the grill step in `SKILL.md` before the intent sentence. The fields are fixed and in this order: Goal, Context, Constraints, Done when, Verify with, Deliver as, If unsure.

| Task | Template |
| --- | --- |
| Something is broken | [bug-fix.md](bug-fix.md) |
| New behavior | [feature.md](feature.md) |
| Restructure, same behavior | [refactor.md](refactor.md) |
| Find out, change nothing | [investigate.md](investigate.md) |
| Tests for existing code | [write-tests.md](write-tests.md) |
| Review a diff | [code-review.md](code-review.md) |
| The worker's last turn missed, or the user adds an instruction | [follow-up.md](follow-up.md) |
| Build a UI that must match a prototype 1:1 | [ui-fidelity.md](ui-fidelity.md) |

## Tags

| Tag | Fill with | Never fill with |
| --- | --- | --- |
| `{U: ...}` | A precise engineering rewrite of what the user said, in your words, where each sentence traces to a sentence the user said | The user's words copied verbatim; an intent the user did not state |
| `{F: ...}` | A checked fact, with its source named: a file path you confirmed exists, a decision and where it was recorded, a command from the repo's own files, error text copied verbatim | A fact from memory, a path you did not open |
| `{W: ...}` | Nothing. The line stays as written and tells the worker to find it | An answer you worked out yourself |

A field with only `{U}` and nothing from the user is empty: ask the user, or use the template's `{W}` fallback where there is one. Intent, scope, and preference have no `{W}` fallback, because the repo cannot answer them.

The tags are for your own check and are removed before sending; a useful source such as a file path stays as plain text.

Two more `{U}` sources are not the user's words in this conversation: the default requirements list (`templates/defaults.md`), which the user wrote in advance, and the initiative block below, which follows the OpenAI GPT-6.2 guide and which the user approved. Attach both unchanged to every task prompt. Do not rewrite or shorten them, and do not treat them as the relay's own intent.

## Every task prompt carries two fixed blocks

Append these to the end of every task prompt, whatever the template. They are fixed text.

### Initiative and follow-through

Wording follows the OpenAI GPT-6.2 model guide's task-completion and ambiguity blocks (research notes §1.1).

```text
Initiative and follow-through
Do not end your turn while the task is incomplete if there is a next step within the task's scope and the default requirements that you can take. Take that next step yourself.
Only stop to ask when there is a significant change in task scope, you are concretely blocked, a decision needs the user, or the next action is irreversible or destructive.
If details are unclear, make a reasonable, reversible assumption, state it under Assumptions, and continue.
Before ending a turn, check that your work covers every part of the task and that the done condition in this task is verified.
```

### Default requirements

Attach [the user's default requirements list](defaults.md) unchanged.

The list's Free to change line is the exception: the relay derives that scope for each task, read-only, and shows it in Assumptions (correctable) before sending. The rest of the list is the user's own content. See `templates/defaults.md`.

## Field rules

- **Done when** is a condition a command can check. Write it as: "Done = `<verification command>` exits 0 (and lists what remains)". If no command can check it, name the observable result and how it is shown, for example a diff of screenshots. Add how to stop when blocked: "If the verification cannot pass without a product decision, stop and put the question at the top of the report."


Lines with no tag are fixed text. They say nothing about this task, so they stay. Do not add lines of your own to a template.

## Sources

Fields and fixed lines follow the OpenAI Codex best practices and prompting guide, Anthropic's Claude Code best practices, and this repository's `agent-brief`. What each contributed is in `references/sources.md`.
