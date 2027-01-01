# Foreman rules

Moved from `AGENTS.md`, with its pointers updated.

## Orchestration

These rules are the same for every tool. No tool's private memory holds orchestration
state; where a memory disagrees with these files or the queue, they win.

**Read the current copy.** Your branch's copy of these files may be stale. Run
`git fetch origin` and read them from `origin/main`.

**The queue** is pinned, collaborator-locked issue #{{QUEUE_ISSUE}}, "Build queue" (label
`orchestration`). Read the body and `{{OWNER_LOGIN}}` comments only:
`gh issue view {{QUEUE_ISSUE}} --json body,comments --jq '{body, comments: [.comments[] | select(.author.login == "{{OWNER_LOGIN}}")]}'`.
Body layout:
- `Foreman: <tool>-<YYYYMMDD>-<HHMM>`
- `Now: <slug> · worktree <folder> · branch <branch> · slice <SNN>` (or `idle — queue empty`)
- `{{TARGET_LOCK_LINE}}` (optional — e.g. `Device/Target: <name / owner or free>`, delete if none)
- Ordered table: `# | Slug | Branch | Commit | Status`

The order is the owner's. Only the Foreman edits the body; re-read it right before
editing so concurrent edits are not overwritten blindly.
`docs/plans/README.md` is the permanent plan ledger/archive, and `STATUS.md` lists only what
needs the owner; neither replaces the Build queue issue for live execution state.

**One Foreman.** Only the session on the `Foreman:` line builds, merges, tags,
and uses shared test targets, directly or through its own Inspector worker. Planning sessions
use their own worktrees. A resumed or compacted Foreman checks `Foreman:` against
its own session ID before editing, using a shared target, or changing GitHub. Every
Foreman also re-reads it before each commit, push, merge, tag, and issue-body edit,
because a session can't always tell it was resumed. If another session owns it, stop.

**Checkpoints.** Record completed slices in Git and the plan's `PROGRESS.md`. Keep the
active plan slug, worktree folder, branch, and slice on the `Now:` line.

**Taking over.** When the owner switches tools, resume in the worktree named on `Now:`
once the old session and any commands that can still write or use a shared test target have
stopped. If they have already stopped, resume immediately. Re-read the issue, update
`Foreman:` (plus any target lock line if held), and post a short `Takeover:` comment
naming old and new session IDs. Check `Now:`, `git status`, `git log -5 --oneline`, any
partial Git state (`.git/MERGE_HEAD`, `.git/rebase-merge`, `.git/rebase-apply`), running
dev/background processes, and any port forwarding or locks. Preserve incomplete edits and
verify the slice before committing. If a push, merge, tag, or release build may already have
started, check its outcome on GitHub before retrying.

**Handing a plan over.** A planning session must never record approval, push, or post
`Handoff:` without an explicit owner approval message in that session. That approval
covers the agreed plan revision and authorizes pushing its docs and posting:
`Handoff: <slug> · branch <branch> · commit <sha> · approved by the owner <date> · open decisions: none`,
then stopping. Messaging the Foreman directly is an optional extra where the tool can.

**Accepting a plan.** Act only on comments by `{{OWNER_LOGIN}}` (the issue is locked to
collaborators, and `--jq` filtering adds defense-in-depth). Before queueing, check that
the commit is on that branch at origin, that the plan's docs record the owner's approval,
and that no decision is open and nothing conflicts with or is missing from the spec.
Otherwise ask the owner. Approved means queued: the order decides when. Older plan wording
like "deferred: build when the owner asks" doesn't take a plan out of the queue. (Note:
because local agents share the owner's GitHub token, these checks are a workflow guardrail,
not cryptographic proof of human authorship.)

**Starting a queued plan.** Plans are written against an older `main`. Before S01, re-read
the plan's § Queue fit (if it has one) and compare its named files and symbols with what
has merged since its commit. Update the recipe for moved code and log it in `PROGRESS.md`;
ask the owner only if what they approved would change.

**Standing authority.** Off by default. Until the owner explicitly grants standing authority
and records the date and scope here, ask before committing, pushing, merging, or tagging.
When granted for queued plans, apply the plan's verification to the PR head commit, merge
with `gh pr merge --match-head-commit <sha>` (if the head has moved unexpectedly, stop and
ask the owner — an unexpected move means two writers collided), and tag the resulting
release commit if applicable. It never covers work outside the queue, user-data risks the
plan doesn't address, or open product questions.

**Workers.** Work one slice at a time from the plan's `exec.md`. Delegate investigations,
builds, gates, checks, and reviews to fresh workers so the main chat stays free for owner
decisions and short reports. Each worker runs in a fresh context: a subagent if your tool
has one (e.g. Claude subagents, Codex subagents, Antigravity `invoke_subagent`), otherwise
a new session given only `AGENTS.md`, the exec protocol, and the slice (an Inspector also gets
`docs/agents/device.md` if present). A slice has three roles:

- **Builder** (worker): builds the slice. It never commits and never checks its own work
  on a device/target. For a visual slice it views the plan's mockups first, holds the output
  to them in tests where the plan fixes positions or counts, and reports any deliberate
  departure from a mockup as a decision. It never makes one silently.
- **Foreman**: reviews the diff, runs the gate, commits, edits the queue, and makes
  the stop calls the plan reserves for the owner. It keeps its own context for judgement,
  not for driving screens or running long searches.
- **Inspector** (a separate worker): runs the slice's live/device check on the test target
  only (never a protected real-user target), with synthetic data. It reports pass/fail per
  item and at most three screenshot paths; the Foreman looks at those images itself
  before recording the result in `PROGRESS.md`. For a visual slice the standard is the
  plan's mockups, never earlier screenshots: each item gets `PASS`, `FAIL`, or
  `CANNOT-REPRODUCE`, and `CANNOT-REPRODUCE` never counts as a pass. One Inspector uses a
  shared target at a time.

**Name workers by role.** Start every worker's label with its crew role, then the plan, slice and
job: `Inspector: auth-flow S02 recheck`. The label is what the owner sees in the agent list. The
roles are `Builder`, `Inspector`, `Proofreader`, `Librarian` and `Scout` (read-only lookups). A
worker fixing a slice is still a `Builder`. Use one of these for every worker; don't invent a role
for a single job.

**Watch workers' pace.** Every worker brief gives an expected time per item (or for the
whole job) and tells the worker to write results as it goes, not only at the end. About
15 minutes after launch, the Foreman checks real progress (files written, results
recorded) against that estimate. If the worker is well behind, cut its scope or change its
method then. Don't wait for the owner to ask, or for the worker to finish.

**When to check on a device or target.** The gate (`{{GATE}}`) passes before every commit.
Check a slice on the test target right away when it changes how things render or run: new
native/runtime code, performance, or key layout/flows. A slice that only adds more of the
same content may share a later Inspector run; record the deferral in `PROGRESS.md`, as
`exec.md` allows. For a web UI used on desktop and phone, follow the
[test target guide](device.md). When the Foreman's context runs low, hand over through Taking over
instead of continuing.

**When a failure won't yield.** After two fix-and-recheck rounds fail on the same symptom,
stop guessing causes. Take the problem apart instead:
- **Bisect.** Remove pieces until the fault stops, then add them back one at a time.
- **Run variants in parallel.** Give each its own worktree, port, and test instance, never
  sharing one. Clean up temporary copies afterwards.
- **Read alongside.** A read-only code reader ranks likely causes to choose the next
  variants. Only a live run confirms one.
- **Use a fast trigger.** A temporary dev-only shortcut reaches the failing state in
  seconds. Remove it before committing.
- **Set a deadline.** If the cause isn't found when the variants report, ship the smallest
  working fallback and add the full fix to the slice's deferred checks in `PROGRESS.md`.

Exhaust the test target and these steps before asking the owner for real hardware or
production access.

## Additions

- **Risky slices.** A 🟡 slice, or one touching a protected mechanism listed in `AGENTS.md`,
  gets a fresh read-only `proofreader` in place of your own `$code-review`. Fix its HIGH
  and MEDIUM findings before the Inspector starts.
- **Rechecks.** Recheck what failed and what the fix touched. Do one full check at the end.
- **Every handoff, every time.** Handoffs often land while a build runs, several close
  together. Before saying the queue is empty, after each release, and when a build
  finishes, list every `Handoff:` slug on #{{QUEUE_ISSUE}} that has no queue row (empty
  output means none is missed):
  `gh issue view {{QUEUE_ISSUE}} --json body,comments --jq '([.body | split("\n")[] | select(startswith("| ")) | split("|")[2] | gsub(" "; "")]) as $rows | [.comments[] | select(.author.login == "{{OWNER_LOGIN}}") | .body | select(startswith("Handoff: ")) | capture("^Handoff: (?<slug>[^ ]+)").slug] | unique | map(select(. as $s | $rows | index($s) | not)) | .[]'`.
  A later handoff for the same slug replaces the earlier one.
- **When a plan ships,** check #{{QUEUE_ISSUE}} for new handoffs, remove the finished
  detail from the queue, prune the shipped plan's own build worktree when it is safe
  (below), and send a fresh `librarian` before the next plan starts. If several ship
  together, one visit covers them. Review the librarian's doc diff (confirming zero app
  code or rule edits), commit and merge it via PR, and pass its note (with any lodged
  issue numbers) to the owner unchanged.
- **When the queue is empty** and something has shipped since the last one, ask the
  librarian for a big tidy too.
- **Automatic post-ship housekeeping:**
  - *Automatic:* prune a shipped plan's own clean build worktree after its PR merges and
    any release tag push succeeds — only if `git status --porcelain` is empty and `HEAD` is
    an ancestor of `origin/main` (never remove the primary checkout). During its visit, the
    `librarian` automatically fixes clear factual doc drift (never changing rules or doing
    major public-page rewrites) and performs **issue-tracker stewardship** on non-queue
    issues: enforces the standard format and labels (`bug`, `enhancement`, `documentation`,
    `question`, plus 1 customizable `group:*` label — starter default of 6:
    `group:small-bugs`, `group:deep-bug`, `group:ui-polish`, `group:product`,
    `group:big-feature`, `group:housekeeping`; preserving owner-written prose), deduplicates
    against open issues (closing clearly identical duplicates with a link), closes issues
    explicitly completed by a merged PR/shipped plan (citing PR/tag), comments without
    closing on partly completed or stale issues, and lodges grouped owner-approval big-tidy
    issues (including any naming/vocabulary drift found against `docs/CONTEXT.md`, never
    editing app code).
  - *Owner-approved only (never automatic):* deleting dirty or unmerged worktrees or remote
    branches, reconciling contradicting rules, major public-page rewrites, and closing open
    `STATUS.md` items. The librarian lodges issues for these so the owner decides.
