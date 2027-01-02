---
name: foreman
description: Start, resume or stand down as the project's Foreman. Checks who owns the build, what was left half done and whether the next approved plan can finish, then claims the role and starts the next slice. `check` only reports; `stop` hands the role back.
version: 1.1.0
disable-model-invocation: true
---

# Foreman

`docs/agents/foreman.md` holds the rules. This skill is the checklist for taking the role and
giving it back. To plan instead of build, use `catch-me-up`.

| Typed | Do |
| --- | --- |
| `/foreman` | Sections 1–4 |
| `/foreman check` | Sections 1 and 3, then report. Change nothing. |
| `/foreman stop` | Section 5 |

Typing `/foreman` is the owner's permission to update the queue's `Foreman:` and `Now:` lines and
to post a `Takeover:` comment. It doesn't approve a plan, queue one that wasn't handed over, or
widen the standing authority in the guide.

## 1. Facts

Fetch `origin` if configured. Read `AGENTS.md` and the Foreman guide, using the `origin/main`
copies if they exist, and the device guide if there is one.

If the repo has a foreman check script (for example `scripts/foreman-check.mjs`), run it and
treat its output as true. Otherwise gather the same facts with the guide's commands:

1. **Ownership:** the queue's `Foreman:`, `Now:` and target lines, and the owner's comments.
2. **Left half done:** for every worktree, uncommitted files, unfinished merges or rebases and
   unpushed commits. Also running dev servers, held test targets and CI or deploys in progress.
3. **Records:** handoffs without a queue row, and plans whose status differs between the queue,
   ledger and plan folder.
4. **Base:** `main` against `origin/main` both ways, the latest CI on `main`, and open PRs.
5. **Next plan:** its branch and commit at origin, recorded approval, `exec.md` and `PROGRESS.md`.
6. **Workers:** the seven profiles in `.claude/agents/`.

List other active sessions if your tool can. In a project without a queue, use the plan ledger
and the guide's **Local builds** section, and skip the GitHub steps.

## 2. Take the role

- **`Foreman: none`:** claim it with `<tool>-<YYYYMMDD>-<HHMM>` from the system clock. Re-read the
  issue just before editing, change only that line, then read it back.
- **Another ID:** follow **Taking over** in the guide. You need evidence that the old session and
  its commands have stopped. An old date or a quiet worktree isn't evidence. If you can't tell,
  ask the owner and stop.
- **Your own ID:** you were resumed. Carry on from `Now:`.

Uncommitted work may belong to a live Architect session. Name it and leave it alone, and build in
a separate worktree.

## 3. Can the next plan finish?

Look ahead to its release, not just its first slice:

- Its commit is at origin, the owner's approval is recorded, and no decision or hold is open.
- Retest every login, credential, running app and device it needs by using it, without printing
  secrets. A file existing proves nothing. Start from `exec.md` § Owner actions if it has one.
  Otherwise list what its gates need.
- Compare its files with open PRs and what has merged since it was written.
- Confirm the worker profiles are loaded in this session, not only present on disk. If they
  aren't, follow the guide.

## 4. Verdict

Report in at most 120 words, starting with one of:

- **READY** — name the plan and slice, set `Now:`, and start it under the guide.
- **BLOCKED** — everything needed from the owner in one numbered list. Start any slice that
  doesn't depend on it.
- **IDLE** — nothing is queued. Name approved plans that look ready but were never handed over,
  and ask before queueing one. If notes are waiting for the Librarian, send it now.

If bugs a build found have no plan or draft and no Architect worker is running, start one (`docs/agents/foreman.md` → Planning the bugs a build finds).

Then add up to three bullets for records that disagree or work left half done. Don't repair them
here.

## 5. Stand down

1. Re-read the queue. If `Foreman:` isn't your ID, change nothing and say so.
2. Let running workers finish, or stop the ones you started. Stop only processes you started.
3. Record the slice's state and gaps in `PROGRESS.md`. Commit or push only with authority, and
   name anything left uncommitted.
4. Check the outcome of any push, merge, tag or deploy you started.
5. Release the test target line if you hold it. Keep `Now:` accurate so the next Foreman can
   resume, and set `Foreman: none` last.
6. Report where the work stands, what is unsaved, and the next action.
