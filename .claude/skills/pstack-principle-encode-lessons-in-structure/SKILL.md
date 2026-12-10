---
name: pstack-principle-encode-lessons-in-structure
description: "Apply when you catch yourself writing the same instruction a second time, or notice a recurring correction. Encode the rule as a lint, metadata flag, runtime check, or script instead of more text."
disable-model-invocation: true
---

> Owner's CLAUDE.md and master prompt win over this skill. Sibling skill `X` is installed as `pstack-X`; read it at `../pstack-X/SKILL.md`. Cursor tool names map to Claude Code in `../pstack-poteto-mode/harness-claude-code.md`. `scripts/` and `docs/` paths are not bundled; skip steps that need them.

# Encode Lessons in Structure

If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

**Corollary:** If the fix is structural, only use the structural fix. The instruction is the symptom.
