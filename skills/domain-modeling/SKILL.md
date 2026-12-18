---
name: domain-modeling
description: Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing `documentation/GLOSSARY.md`, or recording or editing an ADR.
---

Use this when the model changes: a term is defined or a decision is made. Reading the glossary for vocabulary is not this skill.

## Files

```
documentation/
├── GLOSSARY.md        terms, format in GLOSSARY-FORMAT.md
├── REQUIREMENTS.md
├── out-of-scope/
└── adr/               decisions, format in ADR-FORMAT.md
    └── 0001-slug.md
```

If `documentation/GLOSSARY-MAP.md` exists, the repo has several contexts, each with its own `documentation/` folder; see [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md). Create files only when there is something to write.

## During the session

- When the user's term conflicts with the glossary, say so at once: "The glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"
- When a term is vague or overloaded, propose one precise term: "account: the Customer or the User?"
- Stress-test relationships with concrete edge-case scenarios that force a precise boundary.
- When the user states how something works, check the code. Surface contradictions.
- Write each resolved term to `GLOSSARY.md` immediately, in [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md). The glossary holds definitions only: no implementation details, no specs, no notes.
- Offer an ADR only when [ADR-FORMAT.md](ADR-FORMAT.md)'s bar is met.
