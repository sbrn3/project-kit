---
name: wrap-up
description: Close a session or one focused side task by checking the work, updating only the documents it changed, and handing off what is left, without assuming commit or push permission.
version: 4.0.0
disable-model-invocation: true
---

# Wrap up

This does not authorize committing, pushing, merging, stopping processes, or discarding
work. For a queued plan, the Foreman and the `librarian` do this job instead
(`docs/agents/foreman.md`).

## Every time

1. If the project uses Git, run `git status --short` and fetch `origin` if configured.
   Use the base named by the owner or `git merge-base HEAD origin/main` if both refs exist.
   Without either, use the session's starting commit if known. Review the working diff and
   identify any committed changes from recent history if there is no reliable base.
2. Review the working changes and any session commits. Preserve changes this session didn't make, and name them.
3. If code changed since the last green run, run the `AGENTS.md` gate. Report failures
   and skipped checks.
4. If the user asked to commit, follow the commit rules in `AGENTS.md`. Otherwise leave
   the work uncommitted and say so.
5. Report the outcome, checks run, branch and worktree, what is left, and the next action.

**One focused task:** stop here. Add a `JOURNAL.md` entry only for a lasting decision that
isn't already recorded.

## Whole session

6. If the project uses Git, run `git worktree list`, then `git -C <path> status --short` for
   each worktree. Warn about unsaved work. Never remove a worktree.
7. Update only the homes that changed (`AGENTS.md` → Project documents); link to a fact's
   home, don't copy it. A lasting decision goes in `JOURNAL.md`. Something that needs the
   owner goes in `STATUS.md` → Needs the owner; drop the lines that are done. An idea or
   bug goes in a GitHub issue if the user agrees; close the issues this work finished.
8. If what a user sees or does changed, make the smallest matching correction to
   `README.md` and any public landing page.
