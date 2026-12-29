---
name: code-review
description: Review a diff against repository standards (AGENTS.md) and its originating plan or user stories, prioritizing concrete regressions, hard rules, missing tests, and specification drift.
version: 2.0.0
disable-model-invocation: true
---

# Code review

Read-only unless the user also asks for fixes.

1. Establish the fixed point: the user-supplied commit/branch, the start of the
   current slice/task, or, after `git fetch origin`, `git merge-base HEAD origin/main`.
   State the range before reviewing.
2. Read `AGENTS.md`, the affected source/tests, approved intent from the
   originating `plan.html`, and only the assigned slice from `exec.md` when it
   exists. Use explicit user stories when no durable plan exists.
3. Review two axes:
   - **Standards:** correctness; the project's `AGENTS.md` hard rules and privacy
     constraints; data safety and replay/idempotency where applicable; platform
     UI/accessibility/motion rules; test quality; repo hygiene; avoidable complexity.
   - **Specification:** each acceptance criterion, non-goal, visual direction,
     and verification gate from the plan.
4. Do both axes yourself in one pass. Start no more agents, and let no other
   agent edit this checkout.
5. For every finding: severity, path + symbol/line, observed behavior, why it
   matters, and the smallest credible fix. Don't report preferences as defects.
6. Check tests for false confidence: missing assertions, wrong fakes, skipped
   edge cases, behavior asserted below the public seam, invariants not actually
   exercised.
7. Lead with findings by severity, then open questions, then a short coverage
   summary. Say explicitly when nothing remains and name residual verification
   limits.

If asked to apply findings, fix confirmed issues narrowly and run the `AGENTS.md`
gate; do not silently expand the review into implementation.
