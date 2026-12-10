---
name: pstack-why
description: "Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior."
disable-model-invocation: true
---

> Owner's CLAUDE.md and master prompt win over this skill. Sibling skill `X` is installed as `pstack-X`; read it at `../pstack-X/SKILL.md`. Cursor tool names map to Claude Code in `../pstack-poteto-mode/harness-claude-code.md`. `scripts/` and `docs/` paths are not bundled; skip steps that need them.

# Why

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
