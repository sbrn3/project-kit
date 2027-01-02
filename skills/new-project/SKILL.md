---
name: new-project
description: Stand up a brand-new project directory with the split role rulebook, 7 worker definitions, 10 active workflow skills, and optional GitHub Build queue setup. Use when the user says "/new-project", "set up a new project", "scaffold a project", "start a new repo", or "add the standard skills and docs to this directory". For documenting an EXISTING codebase, use the built-in /init instead.
version: 3.4.0
---

# new-project

Scaffold a fresh project with Project Kit. The kit root (`<kit>` below) is two levels up from the directory containing this skill, usually the `project-kit` folder. Set up the directory, git, the split rulebook, 7 workers, 10 active workflow skills and an optional GitHub Build queue. To document an existing codebase, use the built-in `/init` instead.

## 1. Confirm the essentials (one round of questions)

Ask only for information the owner hasn't already provided. The stack can stay undecided.

- **Project name and target directory** (absolute). Default: kebab-case of the name under the current working directory.
- **Stack**, or "undecided".
- **Devices or test targets?** (e.g. phone/emulator, browser, staging server, or CLI-only — and whether any real-user device, app, or environment must be protected from agents.)
- **Privacy & protected data/mechanisms?** (what data is sensitive, where secrets live, and what changes count as protected / C4 minimum, e.g. migrations, auth, crypto, billing.)
- **Git repo?** (default yes)
- **Create a GitHub repository and pinned "Build queue" issue?** Ask explicitly — **create them only if the owner says yes.**

## 2. Create the directory and git (and optional GitHub repo + Build queue)

`mkdir -p <dir>`, then `git init` unless the user said no. If a scaffolding CLI fits the stack and the user wants it (`npm create vite@latest`, `uv init`, `cargo init`, …), run it first and layer the kit on top.

**Only if the owner said yes to GitHub:**
1. Create the repository (confirm visibility: private by default unless requested): `gh repo create <owner>/<name> --private --source <dir>`.
2. Create the `orchestration` label: `gh label create orchestration --description "Pinned build queue issue" --repo <owner>/<name>`.
3. Open and pin a `"Build queue"` issue (`gh issue create --title "Build queue" --label orchestration ...`) with the body layout from `docs/agents/foreman.md`:
   - `Foreman: none`
   - `Now: idle — queue empty`
   - Optional device/target lock line (only if Step 1 named a shared test target)
   - Ordered table: `| # | Slug | Branch | Commit | Status |`
   Pin it (and lock to collaborators if desired) and record the issue number and owner GitHub login for Steps 3–4.
4. Optionally create the 6 starter `group:*` labels for the `librarian` (`gh label create --force`): `group:small-bugs` (`d93f0b`), `group:deep-bug` (`b60205`), `group:ui-polish` (`fbca04`), `group:product` (`0e8a16`), `group:big-feature` (`1d76db`), and `group:housekeeping` (`6e7781`) — customize as the project grows.

## 3. Copy the template

Copy everything under `<kit>/project-template/` into `<dir>` (including the dot-folders `.agents/`, `.claude/agents/`, and `.gitignore`), without overwriting files a scaffolding CLI already made; merge `.gitignore` instead.

This gives the project:
- `AGENTS.md`, `CLAUDE.md`, `docs/agents/foreman.md`
- `STATUS.md` ("Needs the owner" only), `JOURNAL.md`, `README.md`, `docs/CONTEXT.md`, `docs/plans/README.md`
- `.agents/skills/README.md`
- `.claude/agents/`: `slice-builder.md`, `slice-builder-hard.md`, `inspector.md`, `proofreader.md`, `librarian.md`, `scout.md`

- **Local projects:** if the owner deferred or declined GitHub, keep **Local builds** in the Foreman guide and omit **GitHub Build queue** and **GitHub release housekeeping**. Work is tracked in the plan ledger. Remove unconfigured queue placeholders from the adapted skills and skip their GitHub-only steps.
- **Device guide:** for a web app used on desktop and phone, or if Step 1 identified test targets or protected hardware, copy `project-template/docs/agents/device.md` and fill in the project's targets, launch/reset steps, and privacy rules. Remove sections that do not apply. For projects without an applicable target, omit the guide and remove its references from `AGENTS.md` and `docs/agents/foreman.md`.
- Fill every `{{…}}` placeholder: project name, today's date, stack, gate command, privacy rule, protected targets/mechanisms, queue issue number, and owner GitHub login. Leave a placeholder only where the fact is genuinely unknown, and call it out in the report.
- Keep the filled `AGENTS.md` at 60 lines or fewer. Put setup and run commands in `README.md`, name the verification gate in `AGENTS.md` (or say there is no gate yet), and link to longer device or Foreman procedures. If a scaffolder already made an `AGENTS.md`, merge the applicable workflow rules without discarding its project-specific instructions.
- Add stack-specific ignores (dependencies, build output) to `.gitignore`.

## 4. Copy only the 10 active skills that fit the stack

Copy from `<kit>/skills/` into `<dir>/.agents/skills/` **only** from the 10 active skills:
`catch-me-up`, `foreman`, `grill`, `plan`, `code-review`, `wrap-up`, `dev`, `level-up-ui`, `visual-surgery`, `improve-codebase-architecture`.

Never copy `new-project`, which is global only.

Skip what cannot apply:
- No UI: skip `level-up-ui` and `visual-surgery`.
- No runnable app or dev server: skip `dev`. If the need for UI or dev tooling is undecided, keep the relevant skills unadapted.

Adapt the copied files so each invocation needs no translation:
- **Stack known:** replace `{{STACK}}`, `{{GATE}}`, `{{HOTSPOTS}}`, `{{PROTECTED_MECHANISMS}}`, `{{QUEUE_ISSUE}}`, `{{DESIGN_TOKENS}}`, `{{HARD_RULES}}`, and `{{PROTECTED_TARGET}}` across the copied skills (including `references/` and `templates/`) and all 7 workers in `.claude/agents/`. Delete guidance that cannot apply. If live checks need browser or device tools, add them to the `tools` line in `inspector.md`.
- **Stack undecided:** mark a skill's row `no` if it still needs adaptation and adapt the skill the first time it is used.

Update `.agents/skills/README.md`'s **Active skills** table: remove any skipped skills and mark each kept row's `Adapted?` column.

## 5. Report

Before reporting, check that local links resolve (including skill links copied in Step 4), that the Foreman guide matches the setup, and that required instructions fit within `AGENTS.md`'s line budget.

Report the directory, what was created, whether a GitHub repo and Build queue issue were created (and their URL/number), any placeholders left and why, which skills and workers are adapted, and the next step (usually `/grill` or `/plan`).

Tell the owner to **start sessions inside the repository folder**. Claude Code loads the workers in `.claude/agents/` from there. If they keep several worktrees in one parent folder, they should start in a worktree, because starting in the parent leaves the workers unloaded and their jobs can fall back to the session's model.

Offer a first commit ("Scaffold project: docs + workflow skills" plus the harness attribution footer) and make it only if the user says yes.

## Maintaining the kit

- Never edit `<kit>` for one project's needs; project changes go in that project's `.agents/skills/`.
- A new shared skill: add `<kit>/skills/<name>/`, run `python scripts/install.py` in `<kit>` to generate its pointer in `~/.claude/skills/`, commit in `<kit>`.
- Never copy real data, secrets, or `.env*` contents into a project or the kit.
- One `AGENTS.md` is the source of truth; no `.cursorrules` / `copilot-instructions.md` unless asked.
