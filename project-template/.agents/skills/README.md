> **{{Adapted to <stack> | Unadapted}}.** Copied from Little Project Club on {{DATE}}. {{If unadapted: adapt each skill the first time it is used and mark its row.}}

# Skills

These copies are canonical for this repo. Global `~/.claude/skills/<name>/SKILL.md` entries are generated pointers to them, and the kit originals live in `project-kit/skills/`. Editing a `SKILL.md` here changes the behaviour every tool gets in this repo; `AGENTS.md` outranks skills on conflict.

## Active skills

Quick cheat sheet — not sure what to type? Pick the row matching what you're doing (start with `/catch-me-up` when resuming, `/grill` for a fuzzy idea, or `/plan` when you know what you want).

| Skill | What it does | When to use it | Adapted? |
|---|---|---|---|
| `/catch-me-up` | Reads live git, worktrees, open issues, CI, `STATUS.md`, and plan ledger; returns a short brief (and delegates heavy work to background workers). `--fix` repairs doc drift and triages issues. | Start of a session or asking "where were we?" | {{yes / no}} |
| `/grill` | Interviews you to sharpen a fuzzy design, saving terms in `docs/CONTEXT.md`, lasting decisions in `JOURNAL.md`, and a temporary handoff. | Before planning, when intent or terms are still unsettled. | {{yes / no}} |
| `/level-up-ui` | Diverges with lateral-thinking techniques and an AI-tells gate to pick one distinctive UI direction (optional mockup). | When a screen works but feels dull, safe, or generic. | {{yes / no}} |
| `/plan` | Grades a change C0–C4 and writes proportionate artifacts (`plan.html`, `exec.md`, `PROGRESS.md`, `checks.json`), slices, and verification. Also handles parking (`references/parking.md`). | Before coding any non-trivial feature, fix, or refactor. | {{yes / no}} |
| `/dev` | Runs/previews the app locally (synthetic data only) or stops matching processes by exact PID when explicitly asked. | Previewing the app or stopping stuck servers on request. | {{yes / no}} |
| `/code-review` | Single-pass read-only review of a diff on Standards (`AGENTS.md`) and Specification (`plan.html` / `exec.md`). | Checking a branch, PR, or ordinary slice (risky/`🟡` slices use `proofreader`). | {{yes / no}} |
| `/visual-surgery` | Restyles a working screen using project tokens without changing behavior, or runs a read-only cross-screen check (`Audit only`). | Fixing drift/flatness with a clear direction, or auditing consistency. | {{yes / no}} |
| `/improve-codebase-architecture` | Finds shallow modules and leaking seams; writes a temp HTML report with candidates and one top recommendation. | Periodic cleanup or when changes feel tangled (then `/grill` → `/plan`). | {{yes / no}} |
| `/wrap-up` | Verifies work since `origin/main`, runs the gate if code changed, checks worktrees, and updates only changed homes. | Closing a side task or session (queued plans use Foreman + `librarian`). | {{yes / no}} |

### Typical flow

- **Starting out:** `/catch-me-up` at the start of any session.
- **Shaping & building:** `/grill` (if fuzzy) → `/level-up-ui` (optional, if UI feels dull) → `/plan` → build slices (`slice-builder` / `proofreader` / Inspector / `librarian`).
- **Maintenance & polish:** `/dev`, `/visual-surgery`, `/code-review`, `/improve-codebase-architecture`, `/wrap-up`.
