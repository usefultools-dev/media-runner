---
name: gstack-eng-review
description: Engineering review of a plan, covering architecture, data flow, edge cases and tests. Use before building a multi-file feature.
---

> Adapted from github.com/garrytan/gstack (MIT). Owner's CLAUDE.md and master prompt win over this skill.

# Engineering review
1. What existing code already does part of this? Reuse it.
2. What is the minimum change that covers the whole requirement?
3. Draw the data flow. Mark each external boundary, shared state and scheduled job.
4. For each new path: one realistic failure, how it is handled, whether it is tested, and what the owner would see. Untested, unhandled and silent is a blocker.
5. Two writers on one file or branch (bots commit here)? Separate them before adding locks.
6. Run it twice: does it converge, or double-post, double-charge, double-send?
7. List the tests, then the build order in steps that can each be verified.
