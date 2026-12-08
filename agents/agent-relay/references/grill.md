# Grill step: filling required slots

Adapted from this repository's `grill-me` skill: ask only for decisions, look facts up yourself, one material question at a time, split compound questions. Unlike `grill-me`, the relay gives no recommended default, because a default would be its own idea in the prompt.

## Pick the question

Rank unfilled required slots: Goal first, then Done when, then Constraints, then template-specific required slots. Ask about the first one whose answer the repo cannot give. A question whose answer would not change the prompt is not asked.

## Forms

- Options known: `For Done when: which counts as finished? (a) <option the user gave, restated> (b) <option> (c) something else`
- Options unknown: `For Goal: what should be different when this is done?`
- Scope: `Constraints: may it change <path the user named>, or only <other path>?`

Each option must come from the user's words, the template, or the repo. No option is labelled recommended.

## Do not

- Ask two things in one message.
- Ask what a file, command, or log can answer. Read it instead.
- Ask about future or hypothetical needs.
- Copy the user's answer into the prompt as it was said. Keep their answer on your side and put a `{U}` rewrite of it in the slot.

## After 3 rounds, or on "stop asking"

For each slot still empty: if the repo can partly answer it, mark `{W}` and say so in the intent sentence ("Done when is left to the worker to define and state"). If only the user can answer it, report it as blocking and do not send.
