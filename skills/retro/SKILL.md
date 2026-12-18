---
name: retro
description: "Conduct a retrospective on the current coding session."
disable-model-invocation: true
---

The user has asked for a **retrospective** on the current session. You are suggesting improvements to the coding agent's **environment** so future sessions go better.

## Steps

1. Call the Skill tool with `writing-for-agents`.
2. Go through the current session: every correction from the user, retry, workaround, and slow search.
3. Find candidates in these categories:
   - **Behavior rules**: the user corrected how you work. One rule in the plugin's `CLAUDE.md` if it applies to every repo, else in the project's `CLAUDE.md`.
   - **Automated checks**: a lint, type, test or CI check would have caught a mistake. Read the repo's check commands and CI first: an existing check that is unwired or broken is the finding. A repo with no pre-commit hook and no CI running its checks is a finding too. Prefer a check over a written rule for anything mechanical.
   - **Navigation**: finding a file or fact took long; a pointer in `CLAUDE.md` or a doc would help.
   - **Skills**: a skill misfired, didn't load or missed a case, or a repeated procedure should become one.
   - **Tool economy**: expensive or repeated tool calls that could be streamlined.
   - **No-ops**: steering-file instructions that change nothing.
   - **Information access**: you had to ask for something you could have read (logs, a service, a dashboard).
4. Present them most severe first, as a numbered list: one line each, with the change and where it goes. Apply the ones the user accepts.
