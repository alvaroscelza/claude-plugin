---
name: out-of-scope
description: Record and check rejected ideas in `documentation/out-of-scope/`. Use when an idea, feature, change or requirement is rejected, or before proposing or accepting one that may have been rejected before.
---

The `documentation/out-of-scope/` directory keeps one file per rejected **concept**, so the reasoning survives and the same idea is not discussed again.

It is the only place rejections live: a discarded requirement from `documentation/REQUIREMENTS.md` is recorded here too.

## Check

Before proposing an idea, or when the user brings one up, read every file in `documentation/out-of-scope/`. Match by concept, not by keyword: "night theme" matches `dark-mode.md`. On a match, surface it: "This was rejected before (`documentation/out-of-scope/dark-mode.md`) because [reason]. Do you still feel the same way?" If the user reconsiders, remove the concept: delete the file, or only its entry when the file groups several. If it becomes a requirement again, add it with the `requirements` skill as a new `REQ-XXX`, never reusing the old number.

## Write

When the user rejects an idea:

1. Look for a file with the same concept. If one exists, add the new mention to it.
2. Otherwise create `documentation/out-of-scope/<concept>.md`, named in short kebab-case so the directory listing explains itself.

Format:

```markdown
# Dark Mode

Rejected on 2026-12-10. The rendering pipeline assumes a single palette resolved at build time; theming is a concern for downstream consumers.
```

The reason is one to three sentences and says why, not just "we don't want this". It must be durable: "too busy right now" is a deferral, not a rejection, and does not belong here.
