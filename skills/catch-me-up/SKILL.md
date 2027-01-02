---
name: catch-me-up
description: Open an Architect (planning) session with a short brief on what changed, where each plan is up to, what needs the owner and what is worth planning next. Changes no files, apart from clearing bug drafts the owner has answered; may leave one note for the Librarian. Build sessions use `foreman` instead.
version: 3.1.0
disable-model-invocation: true
---

# Catch me up

There are two kinds of session. The **Architect** shapes and approves work: `catch-me-up` →
`grill` if the idea is unclear → `plan` → owner approval → hand over. The **Foreman** builds it,
starting with `foreman`. This skill opens an Architect session.

It edits no files, branches or issues, apart from Section 4. Don't fix what you find. Section 3 passes it on.

## 1. Facts

If the repo has a catch-me-up script (for example `scripts/catch-me-up.mjs` or `.py`), run it and
treat its output as true. Don't repeat commands it already covers.

Otherwise, gather facts directly:
- If `origin` is configured, fetch it, then compare `HEAD` with `origin/main` in both directions.
- Run `git status --short`, `git log --oneline -10` and `git worktree list`, then
  `git -C <path> status --short` for other worktrees. Look in each for plans not yet on `main`.
- Read `docs/plans/bug-drafts.md` in any worktree that has it.
- Read `STATUS.md`, `docs/plans/README.md`, and the newest 2–3 entries of `JOURNAL.md`.
- If the project uses GitHub, run `gh issue list --state open --limit 100` and read the body and
  owner comments of the Build queue issue if `docs/agents/foreman.md` names one. A `Handoff:` with
  no queue row is waiting for the Foreman. Without a queue, take the current plan from the ledger.

Read `AGENTS.md` from `origin/main` if that copy exists and your branch copy may be stale.

If your tool can list other active sessions, note related ones without messaging or waiting on
them.

## 2. Brief (at most 180 words)

Use only these sections, with one clause per bullet and no preamble. Write "none" for an empty one.

- **Ready for you**: bug fixes to approve, marking protected ones, and questions to answer, each
  with its recommended answer. Not counted in the 180 words.
- **Since last time** — up to 3 bullets: what shipped, and anything failing, diverged or unsaved.
- **Plans** — each plan in hand and its next step (grill, plan, approve or hand over), then those
  waiting for the Foreman, then what is being built.
- **Worth planning** — open issues counted by group label if the project has them, then the top 3 by
  harm or value, each with its number and a reason of at most 10 words. Skip any that a plan
  already covers.
- **Needs the owner** — how many items `STATUS.md` lists, and the one that matters most.
- **Next** — one action for this session: grill, plan, approve, hand over or an owner check. At
  most one alternative.

Never suggest building, or running `foreman`, in this session. Work that is ready to build belongs
under **Plans** as waiting for the Foreman. If the queue says `Foreman: none`, say there that no
build session is open.

List every open issue only if the owner asks.

## 3. Note for the Librarian

If records are wrong (a fixed issue still open, a stale ledger row, a feature request labelled as a
bug), leave one note as `docs/agents/foreman.md` → **Notes for the Librarian** describes. Check each
point first and skip anything already noted. A handoff the Foreman hasn't picked up yet isn't an
error. End the brief with one line saying what you noted. Without a Build queue, tell the owner
instead.

Never put real user data or secrets in the brief, a note or a command.

## 4. The owner's reply on bug drafts

Hand over, and clear the drafts, as step 6 of `docs/agents/foreman.md` → Planning the bugs a build finds describes.
