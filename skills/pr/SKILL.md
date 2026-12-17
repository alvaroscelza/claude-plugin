---
name: pr
description: "Use when writing a PR body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Write the PR body with this template, in the glossary's terms from `documentation/GLOSSARY.md`, with no preamble:

```markdown
## Summary

<the smallest visual that makes the point>

## Evidence

- **Before:** <screenshot / output / failing test>
  **After:** <screenshot / output / passing test>

## Merge Danger

**Door:** <one-way or two-way>

**Blast Radius:** <one word>

<optional: what could break>
```

## Summary

Pick one or two of these, placed next to a short sentence each:

- Pseudocode, for logic.
- A call tree, for runtime control flow.
- A component tree with the state and boundaries that matter, for UI structure.
- A shallow file tree with one comment per folder, for a refactor.
- A Mermaid sequence diagram, for interaction between parts.
- A `diff` of any of the above, when what changes matters more than the whole.
- The full code block, only when most of it is new.

Keep only the calls, files and states the reader needs.

## Evidence

A screenshot for a visual change, when the environment can take one. Otherwise test results or console output: name the test that now passes and failed before.

## Merge Danger

- **Door:** two-way if the change is cheap to roll back; one-way if it is destructive or hard to reverse (a migration, deleted data, a public contract).
- **Blast radius:** what the change can affect: layout, consumers, mobile, data.
