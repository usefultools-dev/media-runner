# media-runner

## Daily repo review (owner directive 2026-12-11)
Every project reviews its own repo and master prompt (CLAUDE.md, MASTER_PROMPT.md or equivalent) once a day, even when the project is paused. Check that the master prompt matches the owner's current rules and the repo's real state: stale instructions, broken or failing workflows, dead links or services, open TODOs, rules that conflict. Fix what is safe to fix, log findings in docs/daily_review.md, commit and push. A paused project stays paused: the review does not restart its processes.
Long-running sessions (a project's main or runner session) re-read the full master prompt and CLAUDE.md once a day after git pull, so they work from the current version, not the copy loaded at session start.

## Efficiency first (owner directive 2026-12-10, applies everywhere, every time)
Goal: always do the work the most efficient way available, without waiting for the owner to ask.
- Before any task, pick the cheapest and fastest path that gets the same result: an API or CLI over browser clicking, a scheduled workflow over manual steps, free compute (GitHub Actions minutes, free tiers, local runs) over paid credits, one batch over many single calls, parallel over serial, a reused tool or existing data over rebuilding.
- Spend budget (money, credits, tokens, the owner's time) only where nothing free does the job. Measure and estimate for free first, then spend the minimum to confirm.
- GitHub is one option, not the default: use every tool and service at our disposal (connectors, APIs, CLIs, scheduled tasks, background agents, free tiers) and choose whichever is most efficient for the task.
- When a faster or cheaper way needs the owner (a token, a login, a one-time click), say so right away with the exact steps, and keep working on everything else meanwhile.
- When a better method is found mid-task, switch to it and note it in the repo so future sessions start from it.

## Website design standard (mandatory, every site)
- Every website must be interesting, colorful and extremely engaging. Never boring, never plain or gray-on-white.
- Use a bold, vibrant palette, color blocks or gradients, and lively motion where it helps.
- Every page gets appropriate imagery, including photos of real people that fit the content. Free, commercially licensed sources only (Unsplash, Pexels, Pixabay); credit where required; never pay for assets.
- Keep it accessible and fast: AA contrast, alt text on every image, compressed lazy-loaded images (WebP/AVIF), Lighthouse mobile 95+.
- Existing sites must be updated to meet this standard.

<!-- ai-skills-sop -->
## AI skills SOP (owner directive 2026-12-10)
- At the start of every session read `docs/sop/AI_SKILLS_SOP.md`. Use the matching skill in `.claude/skills/` for the task.
- The owner's rules and this repo's master prompt always win over a skill.
