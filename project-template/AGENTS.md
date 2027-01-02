# AGENTS.md

{{What this project does, who it serves, and a link to the spec if there is one.}}
**Stack:** {{Languages, frameworks, storage, and test framework, or "Undecided".}}

## Start here

Use the workflow from the first request. Follow the matching `SKILL.md` under `.agents/skills/` in preference to host-local wrappers. This file governs conflicts.

| What the owner asks | First action |
|---|---|
| “Where did we leave off?” | Use `catch-me-up`. It opens an Architect (planning) session. |
| “Help me work out what this should do.” | Use `grill` to settle the scope and open decisions. |
| “Plan this” or a request for a new feature, fix, or refactor | Use `plan` and get approval before editing product code. |
| “Be the Foreman” or “Continue the approved build.” | Use `foreman` to check ownership and resume the active slice. |
| “Wrap up this side task.” | Use `wrap-up` to verify the work and update the affected records. |

Answer standalone questions and requests to read the docs directly.

**Send a scout for big lookups.** When a question will take a lot of reading or searching and you only need the answer, send a `scout` (a low-cost, read-only worker) and work from what it returns. Read it yourself when it is one or two known files, or files you are about to edit. This applies in every session, and counts as the owner asking for the worker.

## Hard rules

- {{Project invariants enforced by tests, or "None yet".}}
- Preserve unrelated changes. Use sibling worktrees for broad, risky, parallel, or multi-session work. With multiple active worktrees or agents, use separate branches and merge PRs in order.
- Commit, push, merge, tag, deploy, and create remote repos only with explicit owner authorization or standing authority recorded in the Foreman guide.
- Keep commits focused with agent-neutral messages. Use your own tool’s `Co-Authored-By` footer and PR generation line where applicable.
- Stop processes only on explicit request.

## Privacy

- {{Sensitive data and where it may be used.}} Use synthetic data in tests, fixtures, screenshots, and mockups.
- Store secrets in environment variables or the OS credential store. Never read, copy, or reuse `.env` files (including variants), backups, keys, or tokens.
- {{Protected devices, accounts, apps, and environments agents must never touch.}} Read [the device guide](docs/agents/device.md) before using shared test targets, if present.

## Orchestration

- Keep one Foreman session for builds. In a separate Architect session, get the owner's approval and hand the work to that Foreman. The Architect never builds.
- Read the [Foreman guide](docs/agents/foreman.md) for build state, authority, handoffs, and worker reports.
- Workers read the plan’s `exec.md` protocol and assigned slice. Workers never commit and need a Foreman assignment to use a shared test target.

## Verification policy

- Run `{{GATE}}` and applicable CI. {{Which checks CI runs on push/tag, if applicable.}}
- Require a manual checklist only for protected mechanisms ({{Protected mechanisms for this project}}). Record unverified checks as gaps.

## Project documents

- Track plan status and find plan artifacts in the [plan ledger](docs/plans/README.md). Keep lasting decisions in [JOURNAL.md](JOURNAL.md), owner actions in [STATUS.md](STATUS.md), and project terms in [docs/CONTEXT.md](docs/CONTEXT.md).
- Use the [README](README.md) for setup and commands, releases or tags for shipped revisions, and GitHub issues for ideas and bugs if GitHub is configured.
- **Source layout:** {{Key directories and their roles.}} Keep local data and scratch files in gitignored `.local/`.

## Design

{{Where to find tokens and design references, or "No UI".}}
