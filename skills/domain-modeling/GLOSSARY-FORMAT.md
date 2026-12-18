# GLOSSARY.md format

```md
# {Context name}

{One or two sentences: what this context is and why it exists.}

## Language

**Invoice**:
A request for payment for an **Order**, sent to its **Customer** after delivery.
_Avoid_: Bill, payment request
```

- When several words name one concept, pick one and list the rest under `_Avoid_`.
- One or two sentences per term: what it is, not what it does.
- Bold other glossary terms inside a definition.
- Only terms specific to this project. General programming concepts (timeouts, error types) don't belong.
- Group terms under subheadings when clusters emerge.

## Several contexts

A large repo can split into contexts with their own vocabulary, each with `src/<context>/documentation/GLOSSARY.md` and `adr/`. Then `documentation/GLOSSARY-MAP.md` lists them and how they relate, and `documentation/adr/` keeps the system-wide decisions:

```md
# Glossary map

## Contexts

- [Ordering](../src/ordering/documentation/GLOSSARY.md): receives and tracks customer orders
- [Billing](../src/billing/documentation/GLOSSARY.md): generates invoices and processes payments

## Relationships

- **Ordering → Billing**: Ordering emits `OrderShipped`; Billing consumes it to invoice
```

Read the map first and open only the context the topic belongs to. If unclear, ask.
