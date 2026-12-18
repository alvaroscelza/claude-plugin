---
name: writing-for-agents
description: Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md.
---

Rules for any document an agent reads: a skill, a `CLAUDE.md` / `AGENTS.md`, a doc reached by a pointer.

## Pointers and load

A **pointer** is a line in context that names material outside it and says when to read it: a skill's `description`, a line in `CLAUDE.md` naming a doc. Its wording decides whether the agent reaches the material. If the agent misses a needed doc, sharpen the pointer before inlining the doc.

- Name what the material is, then one trigger per distinct case. Collapse synonyms.
- Put the key word first. Cut anything the body already says.
- Every always-loaded line (`CLAUDE.md`, skill descriptions) costs tokens every turn. Keep those minimal; move detail behind pointers.

## Structure

- Put steps (what to do, in order) at the top. Keep reference (rules, facts) in the same file when every case needs it; move it to a separate file behind a pointer when only some cases do.
- Keep a concept's definition, rules and caveats under one heading.
- A document too long for its job thins attention even when every line is live. Split by case or by sequence.
- Split a sequence when later steps tempt the agent to rush the current one; the split only helps across a real context boundary (a subagent or a new session).

## Steps

End every step on a **completion criterion** the agent can check: "every modified model accounted for", not "understanding reached". Vague criteria cause premature completion; exhaustive ones ("every rule applied") force thorough work.

## Wording

- Prefer a **leading word**, an existing concept the model already knows, over a sentence describing it: _tight_ loop instead of "fast, deterministic, low-overhead". Reuse the same word everywhere it applies.
- State the behaviour you want, not the one you forbid: "write one-line comments", not "don't write long comments". A prohibition makes the forbidden thing more likely; keep one only as a hard guardrail, paired with the positive target.

## Pruning

- One meaning, one place. Duplicates cost tokens, drift apart and overstate importance.
- Don't restate what the environment already says (`package.json` scripts, config, directory layout, `--help`). Write down what the agent can't find by looking: unwritten conventions, the reason behind a choice, gotchas.
- Delete **no-ops**: instructions the model already follows by default, and explanations of things it already knows. Delete the whole sentence, not words from it. If a word is too weak to change the default (_thorough_), use a stronger one (_relentless_).
- Delete lines that stopped describing current behaviour.

## Skills

- **Model-invoked** (no `disable-model-invocation`): the agent and other skills can call it, and so can the user. Its `description` is always loaded, so write it as a pointer with triggers. Use it when the agent or another skill must reach it.
- **User-invoked** (`disable-model-invocation: true`): only the user can call it, at no context cost. The `description` is a one-line summary for the user.
- Reference shared by several user-invoked skills goes in a model-invoked skill or a plain file any of them can point to.
