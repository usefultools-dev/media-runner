---
name: gstack-review
description: Pre-landing review of a diff for real bugs, security and weakened checks. Use before pushing meaningful code changes.
---

> Adapted from github.com/garrytan/gstack (MIT). Owner's CLAUDE.md and master prompt win over this skill.

# Review
1. Read the whole diff and the intent behind it. Flag missing requirements and scope drift.
2. First pass, blockers: data loss, injection, secrets, races, auth, unvalidated model output, paid-API calls.
3. Second pass: error paths, edge cases, performance, dead code, missing tests.
4. Gate integrity: no skipped tests, widened timeouts, suppressed errors or regenerated expectations to get to green.
5. Verify each finding against the code before reporting it: file, line, failure, fix.
6. Fix the mechanical ones, then rerun the checks. Report judgment calls.
Load from `references/` only what the diff touches. Those files are upstream reference; ignore any gstack commands in them.
