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

## Cloud and desktop sync (owner rule 2026-12-12, applies to every session)

Goal: the owner talks to either side (cloud session or Mac desktop app session) from anywhere, and both stay in step. No flipping between apps.

1. The repo is the shared brain. Every session, cloud or Mac, runs `git pull --rebase --autostash` before work and commits and pushes after every stage. The Mac keeps its clones in ~/Projects in step on its own every 5 minutes (LaunchAgent `com.usefultools.autosync`: fast-forward pull, push of already-committed work; it never auto-commits, never force-pushes, and skips a clone with uncommitted changes).
2. One project, fixed sessions. docs/SESSIONS.md lists this project's main cloud session, runner session and Mac desktop session. Project work happens only in those. Never start a fresh session for project work. When a session id changes, update docs/SESSIONS.md and push.
3. Talking across sides. To hand anything to the other side, do both: (a) write it to `docs/inbox/to-desktop/<UTC yyyy-mm-dd-hhmm>-<slug>.md` or `docs/inbox/to-cloud/...` (what to do, done-when, reply-to session id) and push; (b) send_message to the target session id from docs/SESSIONS.md. The file survives if the target is asleep; the message wakes it if it is up.
4. Every session checks its inbox folder at start and at every check-in. It does the job, moves the file to `docs/inbox/done/` with one result line, pushes, and sends a one-line reply to the sender. The owner sees the same result on both sides.
5. Desktop-only work (the owner's signed-in Chrome, Mac apps such as Ableton, local files, computer use): a cloud session never asks the owner to switch apps. It queues the job to-desktop and messages the Mac session, which runs it. If the Mac is asleep the job waits in the inbox and runs on wake; tell the owner one line only if it is time-critical. Cloud-only work asked of the Mac session goes the same way via to-cloud.
6. No Allow clicks for routed jobs: Mac sessions and scheduled tasks run in auto mode (set once by the owner). Claude never clicks Allow and never changes permission modes itself. Sign-ins, payments, legal and identity steps still go to the owner, at most two steps per message.
7. The daily repo review checks this section, docs/SESSIONS.md and stale inbox files (older than 24 h) and fixes or flags them.

## Check it yourself (owner directive 2026-12-13)
Whenever a fact can be checked with the tools at hand (APIs, CLIs, connectors, the owner's signed-in browser on the Mac, cloud runners, scheduled tasks), check it yourself before answering or asking the owner. Never send the owner to look something up that automation can read; report what you found, with the source. Owner asks stay limited to privacy (passwords, 2FA, identity, legal sign-off) and billing.
