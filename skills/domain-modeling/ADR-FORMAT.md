# ADR format

ADRs live in `documentation/adr/` as `0001-slug.md`, `0002-slug.md`: scan for the highest number and add one.

```md
# {Short title of the decision}

{1-3 sentences: context, decision, and why.}

Serves: REQ-XXX
```

`Serves` names the non-functional requirement in `documentation/REQUIREMENTS.md` the decision answers to. If there is none, record it first with the `requirements` skill.

Add **Considered Options** only when the rejected alternatives are worth remembering, and **Consequences** only for non-obvious effects.

## When to write one

All three must hold:

1. **Hard to reverse**: changing your mind later costs real effort.
2. **Surprising without context**: a reader of the code would wonder why.
3. **A real trade-off**: there were genuine alternatives.

Typical cases: architectural shape, how contexts integrate, technology with lock-in (database, auth provider, deployment target; not every library), ownership boundaries, deliberate deviations from the obvious path, and constraints not visible in the code (the constraint itself is a non-functional requirement; the ADR records the decision it forced).

## When a decision changes

The code says what the app does; the ADR says why. When the code moves on, write a new ADR, list the old approach under its Considered Options ("we did this and dropped it because..."), and delete the old ADR; git keeps it. Delete any ADR that fails the bar above.
