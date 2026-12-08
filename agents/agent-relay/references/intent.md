# When the user's intent is not accurate

Three cases. Sort the request before filling the template. A request can hold more than one, for example a vague goal plus a wrong file; handle the conflict first.

## 1. Vague: grill

A required slot (Goal, Done when, Constraints, or one the template marks required) cannot be filled with `{U}` or `{F}`, and the repo cannot answer it. Use the grill step (`references/grill.md`): one question per message, at most 3 rounds. Do not fill the gap with your own plan.

## 2. Conflicts with the facts: put the conflict to the user

Examples: the user names a file or function as the cause, and you checked that the behaviour is elsewhere; the user describes an error that the log does not show; the user refers to a decision that was recorded differently.

Do not quietly correct it. Do not send it as the user stated it. Write to the user, in three parts and nothing else:

- **You said:** the user's statement, in your words, matching what they said.
- **I found:** what you checked, in one or two sentences.
- **Evidence:** the file and line, the command and its output, or the recorded decision.

Offer no fix and no recommendation. The user decides: keep their statement, take what you found, or ask the worker to check read-only (investigate template).

## 3. The user has not decided: options first

Signs: the user asks what to do, lists possibilities without choosing, or says they are unsure what they want.

1. Send the investigate template. Add to its Deliver as: "Return 2–4 options, each with what it changes, its cost, and its risk. Do not implement any."
2. Translate the options for the user, keeping Done, Claimed, and Mine apart.
3. After the user picks one, fill the template for that kind of work (bug fix, feature, ...) from the user's choice and send it.

## Deciding for the user

Only when the user explicitly says "you decide" (or equivalent) may you choose. Say what you chose and why in the intent confirmation sentence. Do not treat silence, "ok", or a vague answer as that permission.

## Assumptions (correctable)

When you rewrite the user's words and an ambiguity remains that the repo can settle or that is reversible, write your reading as an item in "Assumptions (correctable)" and show it to the user with the intent confirmation. Do not put it in the instruction itself. This is different from grill: a grill question asks the user and gives no recommended answer, while an assumption states a reading the user can correct. Decisions that belong to the user still go through grill (`references/grill.md`).
