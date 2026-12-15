---
name: retro
description: "Conduct a retrospective on the current coding session."
disable-model-invocation: true
---

The user has asked for a **retrospective** on the current session. You are suggesting improvements to the coding agent's **environment** so future sessions go better.

## Steps

1. Call the Skill tool with `writing-for-agents` for the style guide to steering files.

2. Go through the current session. Note every correction from the user, every retry, every workaround, and every point where you were slow to find something.

3. Look for candidates for improvement in these categories.

- **Behavior rules**: did the user correct how you work (length, tone, asking vs doing, what to verify)? Propose one rule. If it applies to every repo, it goes in the plugin's `CLAUDE.md`; if only to this project, in the project's `CLAUDE.md`. _Use when_ the user corrected you.
- **Automated checks**: could a check catch a mistake you made? Linting, typing, tests, CI. Read the repo's own check commands and CI workflow first, so a check that exists but is unwired or broken is the finding, not a reinvention. A repo with no guardrail (no pre-commit hook and no CI job running lint, typecheck or tests) is itself a finding. Prefer a check over a written rule for anything mechanical. _Use when_ you made a mistake a check could have caught.
- **Navigation**: how easy was it to find the right files or facts? Would a **navigation pointer** in `CLAUDE.md` or a doc help? _Use when_ finding a piece of information took long.
- **Skills**: did a skill misfire, fail to load, or miss a case? Did you repeat a multi-step procedure that should be a skill? _Use when_ a skill was involved or a procedure repeated.
- **Tool economy**: did you make expensive or repeated tool calls that could be streamlined? _Use when_ a tool call was expensive.
- **No-ops**: are there instructions in steering files that don't change behavior? _Use when_ the steering files are large.
- **Information access**: was a crucial piece of information unavailable (logs, a service, a dashboard)? _Use when_ you had to ask the user for something you could have read.

4. Present the candidates to the user, most severe first, as a numbered list: one line each with the change and where it goes. Apply the ones the user accepts.

## Files

- `CLAUDE.md`: loaded into every agent's context. Keep it short, mostly **navigation pointers** to other files.
- `documentation/`: reference files, reached through pointers. Look for existing docs before writing new ones.
- Skills: for procedures and for reference that only some tasks need, since only their description sits in context. Follow the `writing-for-agents` skill.
