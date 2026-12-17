---
name: tdd
description: Test-driven development. Use when building features or fixing bugs test-first, or writing integration tests.
---

Use the terms in `documentation/GLOSSARY.md` for test names, and respect the ADRs in the area you touch.

## Seams

A **seam** is the public interface where you observe behaviour without reaching inside. Tests live only at seams.

Before writing any test, list the seams you plan to test, each with one line on what it catches and what it misses, and confirm them with the user. Prefer the highest seam that reaches the behaviour.

## The loop

1. Write one failing test at a confirmed seam: **red**.
2. Write only the code that makes it pass: **green**. Nothing for future tests.
3. Refactor with the tests green.
4. Repeat, one vertical slice at a time: each test a **tracer bullet** that responds to what the last cycle taught you. Never write all the tests first.

## A good test

- Names a behaviour the caller cares about: "user can checkout with valid cart", not "checkout calls paymentService".
- Uses the public interface only, and survives refactors that keep behaviour.
- Verifies through the interface: `getUser(id)` after `createUser`, not a database query.
- Takes its expected value from an independent source (a literal, a worked example, the spec), never recomputed the way the code computes it: `toBe(15)`, not `toBe(items.reduce(...))`.
- One logical assertion.

## Mocks

Mock only at system boundaries: external APIs, time, randomness, and sometimes the file system. Prefer a test database to a database mock. Never mock your own modules or internal collaborators, and never assert on call counts or order.

At those boundaries, inject the dependency (`processPayment(order, paymentClient)`) and give each external operation its own function (`api.getUser`, `api.createOrder`) rather than one generic `fetch`, so each mock returns one shape.
