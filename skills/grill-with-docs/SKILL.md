---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which records functional and non-functional requirements, glossary terms and ADRs as we go.
disable-model-invocation: true
---

Call the Skill tool four times, for "grilling", "domain-modeling", "requirements" and "out-of-scope".

Record each answer the moment the user settles it, where it belongs:

- What the system does: a functional requirement in `documentation/REQUIREMENTS.md`.
- A quality it must have: a non-functional requirement in `documentation/REQUIREMENTS.md`.
- A term: `documentation/GLOSSARY.md`.
- An architectural decision: an ADR in `documentation/adr/`, naming the non-functional requirement it serves.
- Something rejected: `.out-of-scope/`.
