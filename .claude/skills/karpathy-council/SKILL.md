---
name: karpathy-council
description: Get independent answers, anonymous cross-review, then one verdict. Use for expensive or hard-to-reverse decisions.
---

> Adapted from the idea in github.com/karpathy/llm-council (reimplemented, no code copied) (MIT). Owner's CLAUDE.md and master prompt win over this skill.

# Council
1. Give 3 subagents the same brief, with no hint of the preferred answer.
2. Label the answers A, B, C. Have a fresh reviewer rank them for accuracy and insight without knowing the authors.
3. Write one verdict: the choice, why, the strongest dissent, and what would change it.
Costs several times a normal answer, so use it rarely. No paid API is needed. Agreement is a signal, not proof.
