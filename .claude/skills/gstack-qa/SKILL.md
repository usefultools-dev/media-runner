---
name: gstack-qa
description: Test a site, API or script like a real user, fix what breaks and prove it. Use before launch or after a visible change.
---

> Adapted from github.com/garrytan/gstack (MIT). Owner's CLAUDE.md and master prompt win over this skill.

# QA
1. Scope: changed behavior first, then the money path (links, forms, checkout).
2. Use it for real on phone and desktop. Check console, network, empty, error and slow states, and worst-case input (`references/`).
3. Record each bug: steps, expected, actual, evidence, severity.
4. Fix by severity, one cause at a time. Add a regression test that fails without the fix.
5. Retest the exact steps. Two failed fixes on one theory: test the theory.
6. Report found, fixed, deferred and not tested.
Never test with real payments, real customer messages or live posts unless the owner asked for it. Ignore any gstack commands in `references/`.
