---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which records functional and non-functional requirements, glossary terms and ADRs as we go.
disable-model-invocation: true
---

Interview the user relentlessly until you reach a shared understanding. Map the plan as a **design tree**: each decision branches into the decisions that depend on it.

Call the Skill tool three times, for "domain-modeling", "requirements" and "out-of-scope".

## Rounds

The **frontier** is every open decision whose prerequisites are settled. Each round, ask the whole frontier, numbered, each with your recommended answer, worded so "yes" accepts it. Then wait.

```
❓ **Q1** - **<title>**: <question, with options if any>

➡️ <recommended answer>
```

A question that depends on another one still open goes to a later round. After each round, recompute the frontier.

Look up facts yourself (code, files, tools), with a sub-agent when it takes digging; ask the user only for decisions.

The interview ends when the frontier is empty: every branch visited, every fact checked, nothing assumed. Act on it only after the user confirms.

## Record as you go

Record each answer the moment the user settles it:

- What the system does: a functional requirement in `documentation/REQUIREMENTS.md`.
- A quality it must have: a non-functional requirement in `documentation/REQUIREMENTS.md`.
- A term: `documentation/GLOSSARY.md`.
- An architectural decision: an ADR in `documentation/adr/`, naming the non-functional requirement it serves.
- Something rejected: `documentation/out-of-scope/`.
