---
name: list-skills
description: List every skill and command available to the user, with its description.
disable-model-invocation: true
---

List every skill and command installed outside the harness's built-ins, including user-only ones (`disable-model-invocation: true`) and legacy commands. Read the files; don't answer from memory, since user-only skills never reach your context.

Look in these places, skipping any that don't exist:

1. **This plugin:** every `SKILL.md` in the parent directory of this skill's directory, and every `.md` in a sibling `commands/` directory.
2. **This project:** `.claude/skills/*/SKILL.md` and `.claude/commands/**/*.md` at the repo root.
3. **The user:** `~/.claude/skills/*/SKILL.md` and `~/.claude/commands/**/*.md`.
4. **Other installed plugins:** the `skills/` and `commands/` directories of each plugin under `~/.claude/plugins/`.

For each file take `name` (for a command, the file name without `.md`) and `description` from its frontmatter; if a command has no `description`, use its first line.

Reply with one section per place, in that order, each a list of `/name: description`. Mark user-only skills with `(user-only)` and commands with `(command)`. Nothing else: no summary, no recommendations.
