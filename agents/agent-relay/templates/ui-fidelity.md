# UI fidelity (match a prototype)

Use when the user wants a UI built to match a prototype exactly. The prototype is the only design source. Initiative is authorized for the engineering work, not for the design.

```text
Goal
Implement the UI so that it matches the prototype 1:1: {U: rewrite of what the user wants built}

Context
- Prototype (the only design source): {F: path of the prototype file(s) or screenshot(s), confirmed to exist}
  Prototype image(s): <absolute path inside the checkout>. Open each with your image viewer tool (Codex: view_image) before you start and again before you report.
- Prototype source (if the prototype is code, e.g. HTML from another tool): {F: path}
- States covered by the prototype: {U: rewrite of the states the user named}   {W: list the states the prototype shows and the states it does not show (hover, empty, error, mobile)}
- Where the UI lives: {F: file paths confirmed to exist}

Constraints
- The prototype decides layout, spacing, typography, colors, icons, imagery, visible copy, and section order. No creative liberties: do not reinterpret any of them.
- Do not add visible elements, labels, badges, explanatory text, or decoration that the prototype does not show.
- Do not remove elements the prototype shows.
- Implementing the functionality is not enough. The result is done only when it looks like the prototype.
- If the prototype and the repo's design system conflict, or the prototype is ambiguous, do not choose. List it as a deviation with the question.
- Authority: {U: commit or push permission, only if the user gave it}. Otherwise do not commit or push.

Done when
- For every prototype state and each viewport it shows ({F: viewport sizes, if known from the prototype files}), the rendered page matches the prototype.
- The fidelity list below is empty, apart from items the user has accepted.
- If the comparison cannot be made (the app does not start, a state cannot be reached), stop and put the reason at the top of the report.

Verify with
- Start the app. With Playwright (or the built-in browser), screenshot each state at the prototype's viewport and at the prototype's own size.
- Compare each screenshot with its prototype image. Where possible, make an overlay: prototype underneath, rendered screenshot on top with its text in red and background removed.
- If a pixel-diff tool exists in the repo, run it and report the diff percentage. Threshold: {U: rewrite of the user's threshold}   (otherwise report the number, do not invent a threshold)

Deliver as
A fidelity list, one row per difference:
| state / viewport | element | prototype | rendered | fixed? / why not |
Then: pairs of prototype and rendered screenshots (and overlay images if made); commands run with output; assumptions; open questions.
Functional checks (build, clicking) do not replace this list.

If unsure
If a design detail is unclear in the prototype, do not fill it in yourself. Add it to the fidelity list as an open deviation with the question. For engineering details that do not change the look, take the smallest reversible assumption, list it under Assumptions, and continue.
```

Sources (research notes §5 and §9.2): OpenAI's `frontend-app-builder` skill for "No creative liberties", the fidelity ledger, and "Functional QA does not count as fidelity QA"; the official Codex frontend use case for Playwright comparison; the r/codex overlay-image technique (2026-09-16). Attaching the image depends on the host: Paseo has `paseo run --image <path>` / `paseo send <id> --image <path>`, and may be sent on the same message as the prompt; Orca and herdr send text only, so the path in the prompt is the route for them. Details in `references/hosts.md`.
