---
name: catch-me-up
description: Orient a new session from live git, worktree, issue, CI, and plan-ledger facts, and hand back a short brief. Read-only by default; `--fix` also repairs stale docs, relabels feature-request bugs as ideas, re-triages ideas, and batches real bugs.
version: 2.0.0
disable-model-invocation: true
---

# Catch me up

Facts come from the repo's script or live git/GitHub checks; this skill adds judgement.
Default mode is read-only and should finish in well under a minute.

## 1. Facts

If the repo has a deterministic catch-me-up script (for example `scripts/catch-me-up.mjs`
or `.py`), run it and treat its output as true — do not re-run commands it already covers.

Otherwise, gather facts directly:
- Read `STATUS.md`, `docs/plans/README.md`, and the newest 2–3 entries of `JOURNAL.md`.
- If the project uses Git, run `git status --short` and `git worktree list`, then
  `git -C <path> status --short` for other worktrees. Read `git log --oneline -10` if `HEAD` exists.
- If `origin` is configured, fetch it. If both refs exist, run `git log --oneline HEAD..origin/main`
  and `git log --oneline origin/main..HEAD`.
- If the project uses GitHub, run `gh issue list --state open --limit 30` and read the Build
  queue issue if one is configured in `docs/agents/foreman.md`. Without a queue, take the
  current plan from the ledger.
- If your tool can list other active sessions, note related ones without messaging or
  waiting on them.

Read `AGENTS.md` from `origin/main` if that copy exists and your branch copy may be stale.

## 2. Brief (hard cap ~180 words)

Only these sections. No preamble. One clause per bullet. Empty section → "none".

- **State** — up to 3 bullets: branch, what shipped last, anything dirty, divergent, or
  failing in CI.
- **Orchestration** — the Build queue's `Foreman:`/`Now:` lines and next plan (if
  used), plus any other active sessions.
- **Doc drift** — count plus the one or two that matter; mention `--fix`.
- **Bugs** — one line per open issue: `#n title — <=10-word read`, marking any that look
  like feature requests; skip the `orchestration`-labelled issue.
- **Needs the owner** — how many items `STATUS.md` lists, and the one that matters most.
- **Next** — one recommended action. At most one alternative.

## Work in the background by default

For the rest of the session, delegate every investigation, measurement, build, gate, check,
and review to a fresh background worker or subagent (the cheapest role that fits) so the
main chat stays free for the owner's questions, decisions, and short reports. Run only
quick read-only status calls inline.

Stop here unless the user ran `/catch-me-up --fix` or asks for triage.

## 3. `--fix` — repair and triage (writes allowed)

Only on a branch that starts at current `origin/main` (a fresh `docs/…` or `chore/…` branch
in its own worktree, or an up-to-date `main` checkout). Never write these docs on an
unrelated feature branch — each worktree would drift its own copy. If no suitable checkout
exists, say so and stop.

1. **Doc drift.** Flip landed items in `docs/plans/README.md` to `shipped` with evidence
   inline, add a plan folder's missing row or remove a duplicate row, and drop a `STATUS.md`
   "Needs the owner" line that is done. Re-word surrounding prose the flip makes false.
   Flag anything ambiguous instead of guessing. Don't touch app code, branches, or hard rules.
2. **Feature requests out of the bug list.** For each open issue describing a new capability
   with no broken behaviour behind it, keep it open as an idea:
   `gh issue edit <n> --remove-label bug --add-label enhancement`.
   Flag borderline cases instead of relabelling. **Never** reclassify, comment on, or close
   an `orchestration`-labelled issue.
3. **Re-triage the ideas.** Order open `enhancement` issues by leverage and dependency and
   group related ones into batches that could each ship as one plan. Report the order in the
   brief; don't edit the issues or the queue. The owner sets the build order.
4. **Batch the real bugs** into 2–4 groups by shared surface or root cause: issue numbers,
   one-line theme, size (S/M/L), and whether each fits an active plan.

Add to the brief: **Docs fixed**, **Reclassified** (`#n → enhancement`), **Idea order**,
**Bug batches**. The cap rises to ~250 words.

Never expose real user data or secrets in the brief or in any command.
