---
name: pstack-principle-foundational-thinking
description: "Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious."
disable-model-invocation: true
---

> Owner's CLAUDE.md and master prompt win over this skill. Sibling skill `X` is installed as `pstack-X`; read it at `../pstack-X/SKILL.md`. Cursor tool names map to Claude Code in `../pstack-poteto-mode/harness-claude-code.md`. `scripts/` and `docs/` paths are not bundled; skip steps that need them.

# Foundational Thinking

Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line.

Before sharing state between actors, ask what happens if another actor modifies it concurrently. If the answer is not "nothing", isolate.

Scaffold first. Whatever helps every later phase (CI, tests, shared types) goes first, after removing dead code. Keep commits small and single-purpose.
