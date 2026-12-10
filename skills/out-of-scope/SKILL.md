---
name: out-of-scope
description: Record and check rejected ideas in `.out-of-scope/`. Use when an idea, feature or change is rejected, or before proposing or accepting one that may have been rejected before.
---

The `.out-of-scope/` directory at the repo root keeps one file per rejected **concept**, so the reasoning survives and the same idea is not discussed again.

If the project has a `REQUIREMENTS.md`, a discarded requirement goes to its `## Discarded` section through the `requirements` skill. `.out-of-scope/` holds rejected ideas that never became requirements.

## Check

Before proposing an idea, or when the user brings one up, read every file in `.out-of-scope/`. Match by concept, not by keyword: "night theme" matches `dark-mode.md`. On a match, surface it: "This was rejected before (`.out-of-scope/dark-mode.md`) because [reason]. Do you still feel the same way?" If the user reconsiders, delete the file.

## Write

When the user rejects an idea:

1. Look for a file with the same concept. If one exists, add the new mention to it.
2. Otherwise create `.out-of-scope/<concept>.md`, named in short kebab-case so the directory listing explains itself.

Format:

```markdown
# Dark Mode

Rejected on 2026-12-10. The rendering pipeline assumes a single palette resolved at build time; theming is a concern for downstream consumers.
```

The reason is one to three sentences and says why, not just "we don't want this". It must be durable: "too busy right now" is a deferral, not a rejection, and does not belong here.
