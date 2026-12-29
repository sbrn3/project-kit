# AGENTS.md — shared contract for Claude Code, Codex and Antigravity

Repository skills under `.agents/skills/` are the canonical workflow instructions.
Host-local skills (Claude Code's `~/.claude/skills/`, Codex wrappers, Antigravity's global skills)
may provide discovery shims and tool-specific syntax, but defer to the matching repository
skill and to this file on any conflict.

## What this is

{{One paragraph: what the project does and for whom. Link the spec or approved plan if there is one.}}

## Stack

{{Languages, frameworks, key libraries, storage, test framework and environment. "Undecided" until the first plan sets it.}}

## Commands

```sh
{{Run, test, typecheck, lint, build commands copied from the real config.}}
```

**The gate is `{{GATE}}`.** {{Note what CI runs on push/tag, if applicable.}}

## Devices and protected targets

{{List any real-user devices, accounts, production environments, or apps agents must never touch.
If the project uses a test device, emulator, or shared staging target, link `docs/agents/device.md`.
Delete this section if none.}}

## Source layout

- {{directory}}: {{what it holds}}
- `docs/plans/`: plan folders and `README.md` triage ledger
- `.agents/skills/`: canonical workflow skills (see its `README.md` for adaptation state)
- `.claude/agents/`: worker role definitions (`slice-builder`, `slice-builder-hard`, `proofreader`, `librarian`, `scout`)
- `.local/`: local data and scratch; gitignored

## Hard rules

{{Invariants enforced by tests that must not break, or "None yet".}}

## Privacy

- {{What data is sensitive here, and where it may and may not go.}}
- Use **synthetic data only** in mockups, screenshots, fixtures, and tests.
- Secrets live in environment variables or the OS credential store, never in the repo.
- Never read, copy, or reuse `.env*` files, backups, API keys, or login tokens.

## Design

{{Where the visual tokens and design references live; single theme or multi-theme. "No UI." if none.}}

## Project documents — keep these current

Every fact has one home, and everywhere else links to it.

| Fact | Home |
|---|---|
| What is released | GitHub releases (or git tags) |
| What is being built, and what's next | Build queue, issue #{{QUEUE_ISSUE}} (or `docs/plans/README.md` if no GitHub repo) |
| Status of each plan | `docs/plans/README.md` |
| Ideas and bugs | GitHub issues |
| Lasting decisions, and why | `JOURNAL.md`, with details in the plan |
| What needs the owner | `STATUS.md` |

| File | Role |
|---|---|
| `JOURNAL.md` | Lasting decisions and why, newest first. Details stay in the plan. |
| `README.md` | Public pitch + how to run the repo + hard rules. |
| `docs/CONTEXT.md` | Glossary of canonical project terms. Definitions only. |
| `docs/plans/<slug>/` | One folder per C2-C4 change: `plan.html` owns approved intent/scope; `exec.md` owns recipes; `PROGRESS.md` owns live status; C4 adds `OUTCOME.md` after completion. `grill-summary.md` / `level-up.md` / `mockup.html` remain evidence/scratch. |
| `docs/plans/README.md` | Index / triage ledger of all plans. |

## Orchestration

One orchestrator session builds, merges, tags, and uses shared test targets. The live queue is
pinned issue #{{QUEUE_ISSUE}}, "Build queue". No tool's private memory holds orchestration state;
where a memory disagrees with these files or the queue, they win.

- **Orchestrating, taking over, or handing a plan over:** read `docs/agents/orchestrator.md`.
- **Checking on a device or shared target:** read `docs/agents/device.md` (if present).
- **Building a slice:** read this file, the plan's `exec.md` § Protocol, your slice and the files it names.
- Your branch's copies may be stale: run `git fetch origin` and read them from `origin/main`,
  for example `git show origin/main:docs/agents/orchestrator.md`.

If you are not the session on the queue's `Orchestrator:` line, never merge, tag, edit the queue,
or use a shared test target unless the orchestrator gave you that job as its worker. Workers
never commit.

**Worker reports.** Reply in this form, at most 150 tokens, with details in a file. Fill in every
line; write `none` rather than leave one out. A report is a claim: the orchestrator still checks.

Builder:
```
STATUS: done | partly done | blocked
CHANGED: <files>
GATE: <gate results>
CHOICES I MADE: <anything the plan didn't decide, or any departure from a mockup>
NOT SURE ABOUT: <or unchecked>
DETAILS: <file>
```
Checker:
```
BUILD: <commit actually tested>
RESULT: <n> PASS · <n> FAIL · <n> CANNOT-REPRODUCE
FAILED OR COULDN'T CHECK: <item: what was seen, or why not>
ANYTHING ODD: <problems outside the list>
DETAILS: <results file, up to three screenshots>
```

## Working rules

- Preserve unrelated pre-existing changes in the working tree.
- Commits: narrow, by concern, agent-neutral message body. End with a `Co-Authored-By:` line
  naming the model that wrote the change, in its tool's own format; PR descriptions end with
  that tool's generation line if it has one. Never name another tool or model.
- Commit, push, merge, tag, deploy, and create remote repos each require explicit owner
  authorization (or standing authority recorded in `docs/agents/orchestrator.md`).
- Use a sibling **worktree** for broad, risky, multi-session, or parallel work. Two or more
  active worktrees/agents → separate branches, merge via PR in order.
- Process termination (the `dev` skill) is destructive — only on explicit request.

## Verification policy

Automated (`{{GATE}}`) plus CI is the real ship gate. Add a mandatory manual checklist **only**
when a change touches a protected mechanism ({{e.g. schema migrations, auth/security, crypto,
billing, destructive actions}}). Record anything that could not be verified as a gap, never as a
pass.
