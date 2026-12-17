---
name: delegate-to-subagents
description: Use when a user request contains work that is clear enough to hand off — independent pieces, mechanical edits, lookups, boilerplate, tests, docs — and the current context is large or the current model is more capable than the work needs. Applies to any task type, not only code.
---

# Delegate to Subagents

## Core idea

Your context is expensive. A fresh subagent on an equal or cheaper model, given a tight brief, often does clear work for far fewer tokens. Default to asking "could someone with an empty context do this from a short brief?" before doing it yourself.

## When to delegate

Delegate when **all** hold:
- The work is clear: goal, inputs, and done-criteria fit in a short brief.
- It is independent: it does not need your running conversation or the result of another unfinished step.
- Checking the result is cheaper than doing the work.

Keep it yourself when the work needs ongoing judgment with the user, depends on context you can't summarize briefly, or is smaller than the brief you would write (a one-line edit).

## Pick the model

Never pick a tier above your own. Choose the lowest tier that can do it reliably:

| Work | Tier |
|---|---|
| Mechanical edits, renames, formatting, doc tweaks, simple lookups, summarizing a file | Lowest (e.g. Haiku) |
| Normal feature code, tests, refactors with clear spec, research across a few files | Middle (e.g. Sonnet) |
| Design decisions, subtle debugging, ambiguous specs | Equal to yours, or keep it |

## Ask first

Before spawning, ask the user in one short message: what you'd delegate, to which model, and why. Spawn only after a yes. Settle any spec gaps in the same question.

Example: "The README update and the `formatCurrency` helper are independent. I'd send the README to a Haiku subagent and the helper + tests to a Sonnet subagent, in parallel. OK to spawn both?"

## After approval

- Do not pre-read big files yourself to "help" — the subagent reads them in its own context. Put paths, not contents, in the brief.
- Brief = goal, exact files/paths, constraints, how to verify, what to return (short summary).
- Spawn independent subagents in one batch so they run in parallel.
- Verify cheaply (diff, test command, spot check). Don't trust the summary blindly.
