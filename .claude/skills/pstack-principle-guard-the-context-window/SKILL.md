---
name: pstack-principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---

> Owner's CLAUDE.md and master prompt win over this skill. Sibling skill `X` is installed as `pstack-X`; read it at `../pstack-X/SKILL.md`. Cursor tool names map to Claude Code in `../pstack-poteto-mode/harness-claude-code.md`. `scripts/` and `docs/` paths are not bundled; skip steps that need them.

# Guard the Context Window

**Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**Pattern:**
- **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.
