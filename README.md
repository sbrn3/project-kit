# project-kit

[![Meet the AI crew behind project-kit — interactive guide](docs/banner.png)](https://sbrn3.github.io/project-kit/)

A friendly starter kit for **agentic software development** — building software with AI coding tools (Claude Code, Codex, Antigravity) in a way that stays calm, organized, and easy to pick up.

Instead of letting one huge chat improvise code and lose track of what's true, `project-kit` gives every project:
- a small set of `/…` workflow shortcuts (**skills**),
- a clear shared rulebook (`AGENTS.md`),
- simple background helpers that build, review, check, and tidy docs for you,
- and one obvious place for every fact so nothing gets duplicated or forgotten.

**[Meet the crew in your browser →](https://sbrn3.github.io/project-kit/)**

## Quick start (5 minutes)

**You'll need:** Git, Python 3, and an AI coding tool (Claude Code, Codex, or Antigravity). Optional: the [GitHub CLI](https://cli.github.com/) (`gh`) if you want GitHub repos, issues, and pull requests.

1. **Get the kit.** Clone or copy `project-kit` anywhere on your computer.
2. **Install the `/…` shortcuts.** Open a terminal inside `project-kit` and run:
   ```sh
   python scripts/install.py
   ```
3. **Create your first project.** Open your AI coding tool in the folder where you keep projects and type:
   ```text
   /new-project
   ```
   It asks a few plain questions (name, stack, devices, privacy, and whether you want a GitHub repo + Build queue issue) and sets everything up.
4. **Start building.** Inside your new project folder, type `/grill` if your idea is still rough, or `/plan` if you already know what you want to build.

## What should I type?

You don't need to memorize every command. Start from what you're trying to do:

| What you're thinking | Type this |
|---|---|
| "I'm starting a brand-new project." | `/new-project` |
| "I forgot where I left off yesterday." | `/catch-me-up` |
| "I have a rough idea — help me think it through." | `/grill` |
| "I know what I want — let's design it before writing code." | `/plan` |
| "The screen works, it just feels generic or boring." | `/level-up-ui` |
| "The screen looks messy or inconsistent." | `/visual-surgery` |
| "Run the app so I can see it (or stop a stuck server)." | `/dev` |
| "Double-check these code changes." | `/code-review` |
| "The code feels tangled — where should I simplify?" | `/improve-codebase-architecture` |
| "Save my place and wrap up for today." | `/wrap-up` |

## How a feature goes from idea to shipped

Imagine you want to add a **search bar** to your app:

1. **Shape it (`/grill`).** The AI interviews you in short rounds so you agree on what "search" should and shouldn't do before any code exists.
2. **Design it (`/plan`).** It checks the real codebase, writes an easy-to-read `plan.html` you can open in your browser, and breaks the work into small testable slices. Nothing gets built until you say yes.
3. **Build in small slices.** Your main chat stays free to talk to you while a fresh helper (`slice-builder`) builds one slice at a time and runs the tests.
4. **Verify.** Ordinary slices get `/code-review`. Riskier changes (like databases, auth, or payments) get a skeptical read-only `proofreader`, and UI/runtime changes get checked by an **Inspector** on a safe test target with synthetic data.
5. **Tidy up.** When a plan ships, the `librarian` updates your docs, keeps open issues clean and free of duplicates, and sends you a 3-line summary. For smaller side tasks, run `/wrap-up`.

## Skills at a glance

### Global only (not copied into repos)

| Skill | What it does | When to use it |
|---|---|---|
| `/new-project` | Scaffolds a new repo with the rulebook (`AGENTS.md`, `docs/agents/foreman.md`), 5 helpers, the 9 active skills, and optional GitHub repo + Build queue issue. | Once, when starting a brand-new project. For an existing codebase, use `/init` instead. |

### Active skills (copied into each project's `.agents/skills/`)

| Skill | What it does | When to use it | Good to know |
|---|---|---|---|
| `/catch-me-up` | Reads live git, worktrees, open issues, CI, `STATUS.md`, and the plan ledger; returns a short brief. Defaults to delegating heavy work to background helpers. | Opening a new session or asking "where were we?" | Read-only by default. `--fix` repairs doc drift and triages issues (only on a branch starting at `origin/main`). |
| `/grill` | Interviews you in rounds to sharpen a fuzzy design, saving agreed words in `docs/CONTEXT.md` and big decisions in `JOURNAL.md`. | Before planning, when the problem or design still has open questions. | Writes no product code. Skip straight to `/plan` if scope is already clear. |
| `/level-up-ui` | Uses lateral-thinking prompts and a taste gate to push a dull screen toward one distinctive direction (optional mockup). | When a screen *works* but feels safe, generic, or forgettable. | For fuzzy intent, use `/grill` first. For cleanup/consistency, use `/visual-surgery`. |
| `/plan` | Grades a change C0–C4 and creates proportionate docs: in-chat scope (C0–C1), or `plan.html` + `exec.md` + `PROGRESS.md` + `checks.json` (C2+), vertical slices (C3–C4), and Smart Review + audit (C4). Also handles parking (`references/parking.md`). | Before coding any non-trivial feature, fix, or refactor. | Plan only — code starts after you approve. |
| `/dev` | Runs, previews, or screenshots the app locally (synthetic data only) — or stops matching dev/test processes by exact PID. | Previewing a build or stopping stuck servers when you ask. | Stopping processes is destructive — only on explicit request. For logic bugs, try a failing test first. |
| `/code-review` | Single-pass read-only review of a diff on Standards (`AGENTS.md` hard rules, test quality) and Specification (`plan.html` / `exec.md`). | Checking a branch, PR, or ordinary slice after tests pass. | Read-only unless you ask for fixes. High-risk/`🟡` slices use `proofreader` instead. |
| `/visual-surgery` | Restyles an existing working screen using project tokens without changing behavior — or runs a read-only cross-screen check (`Audit only`). | Fixing visual drift, spacing, or contrast when direction is clear, or auditing all screens. | Not for new features or bold redesigns (use `/level-up-ui` or `/plan`). |
| `/improve-codebase-architecture` | Finds shallow pass-through modules and leaking seams; writes a self-contained HTML report in your OS temp folder with candidate refactors and one top pick. | Periodic cleanup, or when changes feel tangled and you want structural simplification ideas. | Analysis only — hand the chosen candidate to `/grill`, then `/plan`. |
| `/wrap-up` | Verifies work since `origin/main`, runs tests/checks if code changed, warns about dirty worktrees, and updates only changed doc homes. | Closing a focused side task or ending a session (never assumes commit or push permission). | For queued plans that just shipped, the Foreman and `librarian` handle closing instead. |

## Meet the crew

You only talk to one main chat (**the Foreman**). Behind the scenes, it hands focused jobs to small helpers so nothing gets messy or overloaded:

- **Planner:** interviews you, checks overlaps, and writes the approved plan before any code is edited.
- **Foreman (your main chat):** plans with you, reviews results, runs tests, and asks before anything risky.
- **`slice-builder` / `slice-builder-hard`:** builds one small slice of an approved plan and runs its tests. Never commits on its own.
- **`proofreader`:** a skeptical read-only reviewer for high-risk slices (databases, auth, payments, crypto). Tries to break the code before it ships.
- **Inspector:** tests a finished slice on a safe test target using synthetic data and reports pass/fail.
- **`librarian`:** after a plan ships, updates docs, keeps GitHub issues tidy (`group:*` labels, no duplicates, closes finished ones), audits naming/worktrees, and gives you a 3-line summary.
- **`scout`:** fast read-only helper for quick codebase lookups.

## The 4 habits behind the kit

1. **Plan before code.** Agree on what you're building in plain language before editing files.
2. **Small slices, fresh contexts.** Each slice does one useful thing end to end so helpers stay sharp and easy to check.
3. **One home for every fact.** Live queue → Build queue issue · Plan status → `docs/plans/README.md` · Needs you → `STATUS.md` · Big decisions → `JOURNAL.md` · Glossary → `docs/CONTEXT.md` · Rules → `AGENTS.md`.
4. **Tests and explicit approval.** Automated checks are the gate; agents use synthetic data only, never read secrets, and wait for your approval before committing, pushing, merging, or deleting anything.

## Layout

| Path | What it is |
|------|------------|
| `skills/` | 9 active shared workflow skills (generic, adapted per project in `.agents/skills/`) plus `/new-project`. |
| `project-template/` | Files `/new-project` copies into a new repo (`AGENTS.md`, `CLAUDE.md`, `docs/agents/foreman.md`, `STATUS.md`, `JOURNAL.md`, `docs/CONTEXT.md`, `docs/plans/README.md`, `.agents/skills/README.md`, and the 5 workers in `.claude/agents/`). |
| `docs/` | Live interactive crew guide (`docs/index.html`) and hero banner (`docs/banner.png`). |
| `scripts/install.py` | Generates `~/.claude/skills/<name>/SKILL.md` pointer files for the kit. |

## How it connects to `~/.claude`

`~/.claude/skills/<name>/SKILL.md` is a generated pointer: same frontmatter, and a body that says "read the repo's `.agents/skills/<name>/SKILL.md`, else this kit's copy". Invoking a skill loads one copy, never two.

```sh
python scripts/install.py          # (re)generate pointers after adding or renaming a skill, or editing frontmatter
python scripts/install.py --check  # report drift; exit 1 if any
```

## Rules

- Edit skills here, not in `~/.claude/skills/` (pointers get overwritten).
- Never commit credentials, transcripts, memory, history, or real user data.
- `~/.claude/skills/synced/` is managed by Claude Code and left alone by `install.py`.
