---
name: prototype
description: Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whether a state model or logic feels right, or explore what a UI should look like.
---

A prototype is **throwaway code that answers one question**.

## Pick a branch

- "Does this logic or state model feel right?" → [LOGIC.md](LOGIC.md).
- "What should this look like?" → [UI.md](UI.md).

If the question is ambiguous and the user isn't reachable, pick the branch that matches the surrounding code (backend module → logic, page or component → UI) and state the assumption at the top of the prototype.

## Rules for both

1. Write the question at the top of the prototype, visible, before any code.
2. Place it next to the code it is for, named so it is obviously a prototype. Follow the project's existing routing and folder conventions.
3. Keep state in memory. Use a database only if persistence is the question, and then a scratch one named "PROTOTYPE, wipe me".
4. Write only what makes it run: no tests, no error handling, no abstractions, no generalising.
5. Show the full relevant state after every action, or on every variant switch.
6. The user works only on the web: deliver the prototype as a file sent in chat or as screenshots, never as a command to run.
7. When it has answered the question: fold the validated decision into the real code, rewritten properly. Commit the prototype to a throwaway branch, out of main. Record the verdict and the question it settled with the `requirements` skill, or as an ADR if it is architectural, naming the throwaway branch.
