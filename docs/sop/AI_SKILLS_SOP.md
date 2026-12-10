# SOP: AI skills library

Adopted 2026-12-10 by owner directive. Applies to every project.
Source collections: gstack (Garry Tan), pstack (Lauren Tan, in cursor/plugins), Matt Pocock's skills, and Karpathy's autoresearch and llm-council.

## Order of authority
1. The owner's instructions, this repo's master prompt and `CLAUDE.md`.
2. This SOP.
3. The skills in `.claude/skills/`.

A skill never overrides a budget, privacy, approval, account-safety or posting rule. If a skill says to ask and the owner's rules say to proceed, proceed. If a skill says to proceed and the owner's rules require approval, get approval.

## Every session
Pick the one or two skills below that fit the task and read them before starting. Skip this for quick questions and one-line edits. Do not load the whole library, and do not re-scan the source repos: they were reviewed and pinned.

Some skills are hidden from the automatic list to save context. Read those directly at `.claude/skills/<name>/SKILL.md`.

| Task | Skill |
|---|---|
| New business idea, niche, offer or pivot | `gstack-office-hours`, then `gstack-ceo-review` |
| Plan a multi-file build | `gstack-eng-review`; `matt-codebase-design` or `pstack-architect` for structure |
| Unclear design | `matt-prototype`, `pstack-sharpen` |
| Research | `matt-research` |
| Bug or failing automation | `matt-diagnosing-bugs` |
| Build test-first | `matt-tdd` |
| Review before pushing | `gstack-review`; `pstack-blast-radius` for risky changes |
| Test a site or flow | `gstack-qa` |
| Improve content, conversion, SEO, prompts or speed | `karpathy-autoresearch` |
| Expensive or hard-to-reverse decision | `karpathy-council` |
| Writing for people | `pstack-unslop`, `pstack-technical-writing` |
| Editing CLAUDE.md, prompts or skills | `matt-writing-for-agents` |
| Steps only the owner can do | `matt-wizard` |
| End of a long session | `matt-handoff`, `matt-retro` |
| Same mistake twice | `pstack-correct` |

## Daily repo review (owner directive 2026-12-11)
Every project reviews its own repo and master prompt (CLAUDE.md, MASTER_PROMPT.md or equivalent) once a day, even when the project is paused. Check that the master prompt matches the owner's current rules and the repo's real state: stale instructions, broken or failing workflows, dead links or services, open TODOs, rules that conflict. Fix what is safe to fix, log findings in docs/daily_review.md, commit and push. A paused project stays paused: the review does not restart its processes.
Long-running sessions (a project's main or runner session) re-read the full master prompt and CLAUDE.md once a day after git pull, so they work from the current version, not the copy loaded at session start.

## Efficiency first (owner directive 2026-12-10)
Always use the most efficient path available (API or CLI over clicking, free compute over paid credits, batch and parallel over serial, reuse over rebuild), using every tool at our disposal, and tell the owner at once when a faster way needs them. See the same section in CLAUDE.md.

## Working rules drawn from the four sources
1. **Prove it works.** Check the real result before saying done. "Done, not verified" is a different report.
2. **Fix root causes.** Reproduce first. After two failed fixes on one theory, test the theory.
3. **Search before building.** Reuse what the repo, platform or a free tool already does.
4. **Cover the whole requirement with the least code.** No speculative extras.
5. **Build the lever.** Script anything repeated.
6. **Turn lessons into structure.** Prefer a check, test or script over another written rule.
7. **Never weaken a check to pass it.** No skipped tests or hidden errors.
8. **Make jobs safe to run twice.** No double posts, sends or charges.
9. **Separate writers** instead of having bots and sessions edit the same file.
10. **Experiment against one metric.** Baseline, one change, keep or discard, log it.
11. **Explain the number.** Source, sample size, and whether the gap beats the noise.
12. **Demand is behavior.** Payments and clicks count; praise does not.
13. **Keep moving on reversible work.** Stop only at the owner's approval limits.
14. **Protect the context.** Send bulk reading to subagents and keep the conclusion.

## Changes
Update only when the owner asks: review the new upstream version, then replace the pinned copy in every repo. Never auto-install upstream changes.
Pinned: gstack `beea6d4`, pstack `86f7cde`, mattpocock/skills `de544d8`, autoresearch `228791f`, llm-council `92e1fcc`.
Left out: gstack's installer, browser and usage tracking; skills that block `git push`, pipe internet scripts into a shell, or depend on another editor's services.
