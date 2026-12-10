---
name: ask-matt
description: Ask which skill fits your situation. A router over the skills in this plugin.
disable-model-invocation: true
---

# Ask Matt

You don't remember every skill, so ask.

Before stating what a skill does or recommending one, read its SKILL.md: the summaries here are for orientation only.

## By situation

- **Deciding what to build or tracking it** → **`/requirements`** keeps `REQUIREMENTS.md`: list, add, refine, implement. When an idea or requirement is rejected, **`/out-of-scope`** records it in `.out-of-scope/` and checks new ideas against past rejections, so nothing is discussed twice.
- **The words are the problem** → **`/domain-modeling`**: challenge a fuzzy term, resolve an overloaded word, keep `GLOSSARY.md`, record a hard-to-reverse decision as an ADR.
- **Writing for agents** → **`/writing-for-agents`**: the reference for skills, `CLAUDE.md`/`AGENTS.md` and docs agents read. Reach for it to shrink a steering file.
- **A session went badly, or just ended** → **`/retro`** looks back over it and suggests changes to the agent's **environment**, not the code: navigation pointers, automated checks, steering files, tooling.
- **Steps only a human can take** → **`/wizard`** generates an interactive bash script for provisioning, credentials, an unfamiliar dashboard or a one-off migration. If the agent could do it itself, it should.
- **Long work you want to steer, not drive** → **`/chief-of-staff`** (beta) delegates tasks to subagents and keeps a dated wiki the next session reads.
- **Moving work elsewhere** → **`/handoff`** writes a portable, dated document. See Phase boundaries before reaching for it.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **`/handoff`** writes a portable markdown file. Narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. What it buys is portability.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`** compresses this context and seeds a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.
