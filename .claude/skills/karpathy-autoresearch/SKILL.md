---
name: karpathy-autoresearch
description: Run a keep-or-discard experiment loop against one metric. Use to improve content, conversion, SEO, speed, prompts or any scored output.
---

> Adapted from github.com/karpathy/autoresearch (MIT). Owner's CLAUDE.md and master prompt win over this skill.

# Autoresearch loop
Set up once, in `experiments/<name>/program.md`:
- **One metric**, how it is measured, and which direction is better.
- **One thing that may change**, and what must not (the scorer is read-only).
- **A fixed budget** per run (time, views or posts) so runs compare fairly.

Loop:
1. Run the baseline unchanged and log it.
2. Make one change with a stated hypothesis.
3. Run within budget. Keep output in a log file.
4. Append to `results.tsv`: id, metric, status (keep, discard, crash), description.
5. Better: keep it. Equal or worse: revert your own change. Equal but simpler: keep.
6. Next idea. Use near-misses, opposites and combinations when stuck.

Differences from upstream: live audience metrics are noisy, so set a minimum sample first and call small gaps "no difference". Stop at the agreed budget. Never loop on spending, sending, posting beyond the approved cadence, or force-resetting a shared branch.
