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

## Tags

| Tag | Fill with | Never fill with |
| --- | --- | --- |
| `{U: ...}` | A precise engineering rewrite of what the user said, in your words, where each sentence traces to a sentence the user said | The user's words copied verbatim; an intent the user did not state |
| `{F: ...}` | A checked fact, with its source named: a file path you confirmed exists, a decision and where it was recorded, a command from the repo's own files, error text copied verbatim | A fact from memory, a path you did not open |
| `{W: ...}` | Nothing. The line stays as written and tells the worker to find it | An answer you worked out yourself |

A field with only `{U}` and nothing from the user is empty: ask the user, or use the template's `{W}` fallback where there is one. Intent, scope, and preference have no `{W}` fallback, because the repo cannot answer them.

The tags are for your own check and are removed before sending; a useful source such as a file path stays as plain text.

Lines with no tag are fixed text. They say nothing about this task, so they stay. Do not add lines of your own to a template.

## Sources

Fields and fixed lines follow the OpenAI Codex best practices and prompting guide, Anthropic's Claude Code best practices, and this repository's `agent-brief`. What each contributed is in `references/sources.md`.
