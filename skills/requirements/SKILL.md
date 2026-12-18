---
name: requirements
description: Manage project requirements tracked in `documentation/REQUIREMENTS.md`. Use when the user asks what requirements are pending, wants to add, refine, implement, or discard a requirement, or mentions REQ-XXX ids, features, tasks, or roadmap items.
---

Requirements live in `documentation/REQUIREMENTS.md`. If it doesn't exist yet, create it using [template.md](template.md).

## List pending requirements

Read `documentation/REQUIREMENTS.md` and list all entries under `## Pending` with their status and description.

## Add a new requirement

First run the check of the `out-of-scope` skill. Then append under `## Pending` with the next `REQ-XXX` number and status `pending`, then ask clarifying questions to define acceptance criteria. Use the project's glossary terms.

Each requirement is either:

- **Functional**: what the system does, written as a user story: `As a <actor>, I want <feature>, so that <benefit>`.
- **Non-functional**: a quality the system must have, naming its quality attribute (performance, security, availability, cost, privacy...) and a measurable target where possible.

```md
### REQ-001: Short title
- Type: functional | non-functional (<quality attribute>)
- Status: pending
- As a <actor>, I want <feature>, so that <benefit>. (functional only)
- Acceptance criteria: ...
```

Every architectural decision serves a quality attribute, so every ADR names the non-functional requirement it serves. When a decision has no such requirement yet, record it first.

## Refine a requirement

Update the description and acceptance criteria in place.

## Implement a requirement

Implement the changes, referencing the `REQ-XXX` id in the commit message and PR description, then move the entry to `## Implemented` with the PR number.

## Discard a requirement

Remove the entry and record it with the `out-of-scope` skill, with the reason provided.
