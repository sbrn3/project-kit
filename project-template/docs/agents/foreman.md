# Foreman guide

Use the project's plan and build records as the source of truth. If the project keeps its current rules on `origin/main`, fetch `origin` and read `AGENTS.md` and this guide from that branch before taking over or acting on the queue.

Keep the Foreman session open across builds. Use a separate session to shape and plan the next change. If that session writes plan files while the Foreman is building, use a separate worktree. After approval, hand over through the Build queue if configured. Otherwise, give the Foreman the approved plan path or the approved in-chat scope and checks for a small change.

**Starting and standing down.** Use the `foreman` skill. It checks ownership, half-done work and
release blockers before the first slice, and hands the role back at the end.

## Local builds

For a project without a Build queue, find the approved work in the [plan ledger](../plans/README.md). Read its `exec.md` and `PROGRESS.md` to find the next unfinished slice and any gaps. The session the owner asked to continue coordinates the build once any previous writer and shared-target user have stopped. Keep the ledger's plan status and the plan's slice progress current. Follow the same worker, verification, and authority rules below.

## GitHub Build queue

**The queue** is pinned issue #{{QUEUE_ISSUE}}, "Build queue" (label `orchestration`).
Read the body and `{{OWNER_LOGIN}}` comments only:
`gh issue view {{QUEUE_ISSUE}} --json body,comments --jq '{body, comments: [.comments[] | select(.author.login == "{{OWNER_LOGIN}}")]}'`.
Body layout:
- `Foreman: <tool>-<YYYYMMDD>-<HHMM>`
- `Now: <slug> · worktree <folder> · branch <branch> · slice <SNN>` (or `idle — queue empty`)
- `{{TARGET_LOCK_LINE}}` (optional — e.g. `Device/Target: <name / owner or free>`, delete if none)
- Ordered table: `# | Slug | Branch | Commit | Status`

The order is the owner's. Only the Foreman edits the body. Re-read it right before
editing so concurrent edits are not overwritten blindly. Use the issue for live execution
state and the [plan ledger](../plans/README.md) for the permanent plan history.

**Two kinds of session.** The **Architect** runs `catch-me-up`, `grill` and `plan`, gets the owner's
approval and hands over. It never builds. The **Foreman** builds, ships and sends the Librarian.
`wrap-up` is for rare work outside both, such as editing these rules.

**One Foreman.** Only the session on the `Foreman:` line builds, merges, tags,
and uses shared test targets, directly or through its own Inspector worker. Architect sessions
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

**Handing a plan over.** An Architect must never record approval, push, or post
`Handoff:` without an explicit owner approval message in that session. That approval
covers the agreed plan revision and authorizes pushing its docs and posting:
`Handoff: <slug> · branch <branch> · commit <sha> · approved by the owner <date> · open decisions: none · owner actions: cleared`,
then stopping. Messaging the Foreman directly is an optional extra where the tool can.

**Clear owner actions first.** Resolve every possible owner action before handoff, so an approved
build runs without waiting for the owner. List them in the plan's `exec.md` § Owner actions:
decisions, credentials and accounts, logins, apps that must be running, devices, permissions, and
release approvals. The Architect clears each row before handing over:
- Do the work yourself where authorized. Ask the owner for the rest in one batch.
- Prove access by using it, without printing secrets. A file or account existing is not proof.
- Get decisions and release approvals now, naming the exact actions covered. A requested preview
  is replaced by mockup approval only if the owner agrees.
- Mark a row `after build` only if it can't be done until the build exists. Say why, and whether
  it blocks release. The owner must accept each one when approving the plan.

Don't hand over while any other row is open. This rule never waives a safety gate or an existing
hold, and the Foreman still stops for a new product question or user-data risk.

**Handing over a small fix.** C0–C1 work has no plan folder. Once the owner approves the scope in
chat, that approval authorizes posting this on #{{QUEUE_ISSUE}}:
```
Handoff: issue-<n> · branch main · commit <origin/main sha> · approved by the owner <date> · open decisions: none · owner actions: cleared
Scope: <what changes, and what doesn't>
Check: <the focused test, and anything to look at>
```
`issue-<n>` is the GitHub issue it fixes; file one first if there is none, with the owner's
agreement. The Foreman queues it like a plan, builds it on its own branch and closes the issue when it
ships. It needs no ledger row. If it turns out to be C2 or larger, or touches a protected mechanism,
the Foreman sends it back for a plan.
Bugs drafted after a ship are handed over under [Planning the bugs a build finds](#planning-the-bugs-a-build-finds).

**Notes for the Librarian.** An Architect that finds wrong records doesn't fix them. It posts at most
one comment per session on #{{QUEUE_ISSUE}}, one line per problem with its evidence:
`Librarian: <what is wrong> · <where you saw it>`
Skip anything already noted there. Notes need no separate approval. They report
drift only: they never approve work, set build order or ask for app changes.

The Foreman gives waiting notes to the Librarian at its next visit, and sends one for them alone when
the queue is idle. Notes are claims to check, so the Librarian verifies each before acting and drafts
a reply. After any doc changes merge, the Foreman posts it, which closes the note:
`Librarian done: <comment number> · <what was fixed, filed or left, and why>`

**Accepting a plan.** Act only on comments by `{{OWNER_LOGIN}}`, even if the issue is locked.
Before queueing, check that
the commit is on that branch at origin, that the plan's docs record the owner's approval
(for a small fix, that its comment does and gives a scope and check),
that every § Owner actions row is cleared or is an `after build` row the owner accepted,
and that no decision is open and nothing conflicts with or is missing from the spec.
Otherwise ask the owner. Approved means queued: the order decides when. Older plan wording
like "deferred: build when the owner asks" doesn't take a plan out of the queue. (Note:
because local agents share the owner's GitHub token, these checks are a workflow guardrail,
not cryptographic proof of human authorship.)

**Starting a queued plan.** Plans are written against an older `main`. Before S01, retest the
access in § Owner actions, since logins and keys expire. Report every failure to the owner in one
message, and continue with any slice that doesn't need it. Then re-read
the plan's § Queue fit (if it has one) and compare its named files and symbols with what
has merged since its commit. Update the recipe for moved code and log it in `PROGRESS.md`;
ask the owner only if what they approved would change.

## Standing authority

Standing authority is off by default. Until the owner explicitly grants standing authority
and records the date and scope here, ask before committing, pushing, merging, or tagging.
When granted for queued plans, apply the plan's verification to the PR head commit, merge
with `gh pr merge --match-head-commit <sha>` (if the head has moved unexpectedly, stop and
ask the owner — an unexpected move means two writers collided), and tag the resulting
release commit if applicable. It never covers work outside the queue, user-data risks the
plan doesn't address, or open product questions.

## Workers

Work one slice at a time from the plan's `exec.md`. Delegate investigations,
builds, gates, checks, and reviews to fresh workers so the main chat stays free for owner
decisions and short reports. Each worker runs in a fresh context: a subagent if your tool
has one (e.g. Claude subagents, Codex subagents, Antigravity `invoke_subagent`), otherwise
a new session. Give the worker `AGENTS.md`, the exec protocol, the assigned slice, and its
format from [Worker reports](#worker-reports). Include the role instructions when the tool
does not load the role profile, and `docs/agents/device.md` for an Inspector if present.

**Use the named workers and their models.** Each job below has a profile in `.claude/agents/`.
Claude Code loads these only when the session starts inside the repository.

| Job | Profile | Claude model |
| --- | --- | --- |
| Ordinary slice or fix | `slice-builder` | Sonnet |
| 🟡 slice or fix | `slice-builder-hard` | Opus |
| Live check | `inspector` | Sonnet |
| Review of a risky slice or C4 plan | `proofreader` | Opus |
| Lookup or bounded question | `scout` | Haiku |
| Records after shipping | `librarian` | Sonnet |
| Bug planning after a ship | `architect` | Sonnet |

- Before the first worker of a session, check that these profiles are available. If they are
  missing, tell the owner and suggest restarting inside the worktree named for the build.
- If you continue without them, give a general worker the matching profile's instructions **and
  set its model explicitly** from the table. A general worker with no model set inherits the
  session's model, which can use up a plan's limits quickly.
- **Difficulty picks the builder; risk picks the review.** Tag a slice 🟡 only when the builder must
  work out something the plan can't spell out: a tricky algorithm, concurrency or recovery logic,
  a migration that rewrites existing data, or code with no pattern to follow. A small, fully
  specified change to a protected mechanism goes to `slice-builder` and still gets a `proofreader`.
  If an older plan tagged a slice 🟡 for risk alone, use `slice-builder` and note it in `PROGRESS.md`.
- Use Sonnet for a job the table doesn't cover. Use Opus outside its rows only when a Sonnet
  worker has failed on the same problem, and say so in the worker's label.
- In a tool without these models, match the same split: a low-cost model for lookups, a
  mid-range one for ordinary work and the strongest for 🟡 slices and proofreading.

A slice has three roles:

- **Builder** (worker): builds the slice using the [Builder instructions](../../.claude/agents/slice-builder.md).
- **Foreman**: checks `git diff --name-only` and newly added files against the slice's allowed files,
  rejects out-of-scope edits, runs the gate, and records results. Ask the owner to make decisions
  the plan reserves for them. Commit or update the queue only with authority.
- **Inspector** (a separate worker, using the [Inspector instructions](../../.claude/agents/inspector.md)): runs the slice's live/device check on the test target
  only (never a protected real-user target), with synthetic data. It reports pass/fail per
  item and at most three screenshot paths; the Foreman looks at those images itself
  before recording the result in `PROGRESS.md`. For a visual slice the standard is the
  plan's mockups, never earlier screenshots: each item gets `PASS`, `FAIL`, or
  `CANNOT-REPRODUCE`, and `CANNOT-REPRODUCE` never counts as a pass. One Inspector uses a
  shared target at a time.
  Every screen check brief says `Android: yes` or `Android: no, because <reason>`. Say yes when
  the check depends on the keyboard, touch, browser chrome or installed-app behavior. See
  [Android emulator](device.md#android-emulator).

**Name workers by role.** Start every worker's label with its crew role, then the plan, slice and
job: `Inspector: auth-flow S02 recheck`. The label is what the owner sees in the agent list. The
roles are `Builder`, `Inspector`, `Proofreader`, `Librarian`, `Architect` and `Scout` (read-only lookups). A
worker fixing a slice is still a `Builder`. Use one of these for every worker; don't invent a role
for a single job.

**Watch workers' pace.** Every worker brief gives an expected time per item (or for the
whole job) and tells the worker to write results as it goes, not only at the end. About
15 minutes after launch, the Foreman checks real progress (files written, results
recorded) against that estimate. If the worker is well behind, cut its scope or change its
method then. Don't wait for the owner to ask, or for the worker to finish.

## Verification and rechecks

**Before a commit**, pass the gate from `AGENTS.md`. For ordinary slices, run `$code-review`
from the commit where the slice started. For a 🟡 slice or one touching a protected mechanism
listed in `AGENTS.md`, use a fresh read-only `proofreader` instead. Fix its HIGH and MEDIUM
findings before the Inspector starts.

**Final audit.** If a `proofreader` already cleared each risky slice, the C4 final audit covers how
the slices fit together, the released result and anything changed since those reviews. It doesn't
repeat them.

**When to check on a device or target.**
Check a slice on the test target right away when it changes how things render or run: new
native/runtime code, performance, or key layout/flows. A slice that only adds more of the
same content may share a later Inspector run; record the deferral in `PROGRESS.md`, as
`exec.md` allows. Recheck what failed and what the fix touched, then do one full check at the end.
For a web UI used on desktop and phone, follow the [test target guide](device.md).
When the Foreman's context runs low, hand over using the local or queue procedure above.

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

## GitHub release housekeeping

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
  issue numbers) to the owner unchanged. Then follow [Planning the bugs a build finds](#planning-the-bugs-a-build-finds).
- **When the queue is empty** and something has shipped since the last one, ask the
  librarian for a big tidy too. If nothing has shipped but notes are waiting, send it for the notes.
- **Automatic post-ship housekeeping:**
  - *Automatic:* prune a shipped plan's own clean build worktree after its PR merges and
    any release tag push succeeds, only if `git status --porcelain` is empty and `HEAD` is
    an ancestor of `origin/main`. Preserve the primary checkout and the bug-drafts worktree. The [Librarian instructions](../../.claude/agents/librarian.md)
    govern document reconciliation and issue stewardship.
  - *Owner-approved only (never automatic):* deleting dirty or unmerged worktrees or remote
    branches, reconciling contradicting rules, major public-page rewrites, and closing open
    `STATUS.md` items. The librarian lodges issues for these so the owner decides.

## Planning the bugs a build finds

A build turns up faults outside its plan. They are planned after the ship, for the owner to approve
in one sitting. Bugs only: features and visual redesigns still start with the owner. This needs
GitHub issues. Without them, tell the owner about the `Found:` lines and stop there.

1. **Record it and carry on.** Whoever finds a fault outside the current plan adds a `Found:` line
   to that plan's `PROGRESS.md`, with synthetic evidence only. A worker that can't edit that file
   puts it in its report for the Foreman to add. A small fix has no `PROGRESS.md`, so its lines go
   in the PR description. A fault that stops the current slice meeting its own plan is part of the
   slice, not a `Found:` line. Tell the owner straight away about possible data loss or exposed
   private data.
2. **File after the ship.** The Librarian files each as a `bug` with a `group:*` label, unless an
   issue or a queued or handed-over plan already covers it. This is standing permission.
3. **Start the Architect worker.** Once the Librarian's changes have merged, if any bug filed under
   step 2 has no plan and no draft, the Foreman starts one [`architect`](../../.claude/agents/architect.md)
   worker and names those issues in its brief. Other open bugs join only if the owner asks. It may run
   while the next build goes on. One at a time, and it never uses a shared test target. While it
   runs, end the queue's `Now:` line with `· bug drafts being written`, and remove that after step 5.
4. **Keep drafts local.** All drafts live in one worktree, `<repo folder>-bug-drafts`, on branch
   `plan/bug-drafts`, which is never pushed or merged. The Foreman creates it from `origin/main` if
   it is missing, and merges `origin/main` into it before starting the worker. A C0-C1 draft is a
   short scope (cause, change, files, focused test, risk) in `docs/plans/bug-drafts.md`. C2 and
   above is a normal plan folder, `docs/plans/<slug>/`. `bug-drafts.md` also holds the index, in
   this table:

   ```
   | Issues | Draft | Grade | Protected | Status | Question |
   |---|---|---|---|---|---|
   ```

   `Issues` lists `#` numbers. `Draft` is the scope's heading or the plan's slug. `Protected` is
   `yes` or `no`. `Status` is `ready` (approve it) or `question`, where `Question` holds the
   question and the recommended answer. Keep `|` out of cells.
5. **Check and commit.** The Foreman checks the drafts and commits them on that branch. These local
   commits need no further authority. A C4 draft gets its row, marked `ready` or `question`, only
   after a `proofreader` has done its independent Smart Review.
6. **The owner replies once.** `catch-me-up` lists the drafts under "Ready for you". Small fixes can
   be approved together. Each fix with `Protected` `yes` needs its own explicit yes. If an answer
   differs from the recommendation, finish that draft with `plan` before asking for approval. That
   session then hands over:
   - **C0-C1:** the small-fix handoff. A grouped fix takes one issue number as its slug and names
     the others in `Scope`; all of them close when it ships.
   - **C2 and above:** clear owner actions, put only that plan's folder and ledger row on its own
     branch from `origin/main`, push it and post the normal `Handoff:` on #{{QUEUE_ISSUE}}.

   It then removes the handed-over and dropped rows, with their scopes or folders, from the drafts
   branch and commits locally. If `Now:` says drafts are being written, or that worktree has
   uncommitted changes, post the handoffs but leave the clearing until both are gone. This is the one time `catch-me-up` changes files, and only after the owner
   replies.
7. **No cap.** Drafts can wait. The recheck under **Starting a queued plan** covers stale ones.
   Post-ship cleanup never removes the bug-drafts worktree.

## Worker reports

Reply in the matching format, at most 150 tokens, with details in a file. Fill in every
line, using `none` for empty fields. The Foreman verifies the report.

Builder:
```
STATUS: done | partly done | blocked
CHANGED: <files>
GATE: <gate results>
CHOICES I MADE: <anything the plan didn't decide, or any departure from a mockup>
NOT SURE ABOUT: <or unchecked>
DETAILS: <file>
```
Inspector:
```
BUILD: <commit actually tested>
RESULT: <n> PASS · <n> FAIL · <n> CANNOT-REPRODUCE
FAILED OR COULDN'T CHECK: <item: what was seen, or why not>
ANYTHING ODD: <problems outside the list>
DETAILS: <results file, up to three screenshots>
```
