# Project Kit

[![Project Kit. Meet your AI crew. Explore the seven helpers and try a working picnic checklist.](docs/banner.png)](https://sbrn3.github.io/project-kit/)

**An AI project kit for building your first app or website.**

Got a demo you love and want to keep building it? Starting with an idea? Project Kit gives Claude Code, Codex or Antigravity instructions for seven roles. Tell the Architect what you want, agree on one small change and try it yourself. The crew leaves notes so you can pick up where you left off.

[Try the picnic checklist](https://sbrn3.github.io/project-kit/) · [Meet the crew](https://sbrn3.github.io/project-kit/#view-crew) · [Explore the design philosophy](https://sbrn3.github.io/project-kit/#detailed)

## Quick start (5 minutes)

Already in a project that uses the kit? Open that project and ask for what you need in plain language. Its [`AGENTS.md`](project-template/AGENTS.md#start-here) tells the agent what to do first when you say “Where did we leave off?” or “Plan this change.”

Choose **one** coding tool. You'll also need Git and, for the shortcut installer, Python 3.10 or later. VS Code is an optional editor. The [GitHub CLI](https://cli.github.com/) is useful if you want the crew to work with a GitHub repository, issues and pull requests.

1. **Get the kit.** In a terminal, go to the folder where you keep projects and run

   ```sh
   git clone https://github.com/sbrn3/project-kit.git
   cd project-kit
   ```

2. **Choose how to start.**

   - **Claude Code** — Run `python scripts/install.py` from the kit folder. This creates shortcuts in `~/.claude/skills/` that point back to this copy of the kit. Keep it in place. In the folder where you keep projects, ask Claude Code to run `/new-project`.
   - **Codex or Antigravity** — Open the kit folder and tell your agent “Use Project Kit to start a picnic checklist app alongside this folder.” The agent should start by reading and following [`skills/new-project/SKILL.md`](skills/new-project/SKILL.md) in the same session.

3. **Answer the remaining setup questions.** The skill asks about the project, devices, and privacy. You can leave the technology undecided and keep the project local.

4. **Open the new project folder** and choose a starting point.

   **I’ve made a demo.** If you made a [Claude Artifact](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them), share a copy of the code with Claude Code or describe how it works. Keep your original. Try this request.

   > Here’s my picnic checklist. Keep my list and add a counter so I can see how many things I’ve packed. Tell me what you can reuse and show me the plan before changing any files.

   **I’ve got an idea.** Start with one thing you want to try.

   > Plan a picnic checklist I can open in my browser. It should count the items I tick and start fresh when I reload. Show me the plan before changing any code.

   Use `/grill` for open questions or `/plan` for a clear change. If your tool doesn't recognise a shortcut, ask it to read the matching `.agents/skills/<name>/SKILL.md` in your project.

5. **Hand the approved plan to the Foreman.** Keep one Foreman chat open for builds. Open a separate chat whenever you want to plan a change, including while a build is underway. Once you've approved the plan, give the Foreman its link or the approved summary for a small change. If you use a GitHub Build queue, the planning chat follows the queue handoff. Then ask the Foreman to show you how to try the result.

[See how the tools fit together](https://sbrn3.github.io/project-kit/#setup-1) · [Explore a local-only setup](https://sbrn3.github.io/project-kit/#queue-8)

## New to agentic coding?

A coding agent can work on the files in a project folder with your permission. You describe the result you want in plain English. The Builder makes the change and the Inspector tries it. You decide what to keep.

[Follow the animated handover](https://sbrn3.github.io/project-kit/#view-story) to see why the counter stayed at zero after 12 tests passed. The [Builder and Inspector reports](https://sbrn3.github.io/project-kit/#handoffs-7) show what each helper actually checked. The example runs in your browser without installing the kit or connecting a GitHub account.

## What should I type?

A **skill** gives instructions for a task. A **role** says who carries it out and what they're allowed to change. Follow a skill name for its source or open [the interactive examples](https://sbrn3.github.io/project-kit/#skills-1).

| What you want to do | Skill | What you get |
| --- | --- | --- |
| Start a new project | [`/new-project`](skills/new-project/SKILL.md) | A project folder, shared rules, worker definitions and the skills that fit your project. |
| Remember where you left off | [`/catch-me-up`](skills/catch-me-up/SKILL.md) | A planning brief: what shipped, where each plan is up to, what needs you and what to plan next. |
| Open or close the build session | [`/foreman`](skills/foreman/SKILL.md) | A check for anything that would stop the build, then the next approved slice. |
| Work through a rough idea | [`/grill`](skills/grill/SKILL.md) | Questions that settle the scope, vocabulary and important decisions. |
| Agree on a change | [`/plan`](skills/plan/SKILL.md) | A plan sized to the change, with a way to check the result. |
| Explore a new visual direction | [`/level-up-ui`](skills/level-up-ui/SKILL.md) | A design proposal and, where useful, a mockup for review. |
| Polish an existing screen | [`/visual-surgery`](skills/visual-surgery/SKILL.md) | Visual fixes that preserve behaviour, or a read-only audit. |
| Run or preview the app | [`/dev`](skills/dev/SKILL.md) | A local preview using test data. Stopping processes needs an explicit request. |
| Check a change against the plan | [`/code-review`](skills/code-review/SKILL.md) | A review of ordinary changes against the project rules and agreed behaviour. |
| Find a useful refactor | [`/improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | An HTML report suggesting where to simplify and why. |
| Finish a side task | [`/wrap-up`](skills/wrap-up/SKILL.md) | Verification and updates to the records affected by your work. |

## How a feature goes from idea to shipped

You work with the **Architect** to settle the scope and approve the plan. The **Foreman** coordinates the build and relays the results. It comes back to you if a decision changes the approved scope, an action needs permission, or a check needs your judgement. The other helpers work through those two sessions.

Follow the [picnic example step by step](https://sbrn3.github.io/project-kit/#workflow-1) or see [the full workflow](https://sbrn3.github.io/project-kit/#steps-1).

1. **Agree on the outcome.** The Architect asks whether the page should remember ticks after a refresh. You choose a fresh list each time. Saving ticks remains a separate idea.
2. **Build one small change.** The Foreman gives the Builder [a brief](https://sbrn3.github.io/project-kit/#handoffs-2) with allowed files and checks. The Builder tests the maths and flags an interaction it hasn't tried.
3. **Check the running page.** The Inspector taps “Picnic rug” on a safe test target. The box changes, but the count stays at zero. The Foreman records the [failed check](https://sbrn3.github.io/project-kit/#queue-4).
4. **Fix and recheck.** The Builder adds a test for the tap, then fixes the counter. The Inspector tries the original failure and related actions. [See what happens after two failed repairs](https://sbrn3.github.io/project-kit/#cases-5).
5. **Verify the release.** The Foreman checks the exact revision, permissions and results. After the change ships, the Librarian updates the records and prepares [three lines for you](https://sbrn3.github.io/project-kit/#handoffs-6).

## How planning scales

For small changes (C0–C1), the plan can stay in chat. Larger changes (C2–C4) get written [plan records](project-template/docs/plans/README.md#plan-records). C3 and C4 divide the work into testable slices. C4 adds a wider review and an outcome record. See [how planning works](https://sbrn3.github.io/project-kit/#skills-4) and [how to park a plan](skills/plan/references/parking.md).


## Meet the crew

The [crew guide](https://sbrn3.github.io/project-kit/#detail-crew) shows each role's brief, boundaries and example work. The Architect and Foreman are coordinating roles. A tool can give a worker a fresh context through a subagent or a separate session.

| Role | Responsibility |
| --- | --- |
| [Architect](skills/plan/SKILL.md) | Turns the request into an agreement you can approve. An [Architect worker](project-template/.claude/agents/architect.md) drafts fixes for bugs a build finds. |
| [Foreman](project-template/docs/agents/foreman.md) | Coordinates the queue, delegates one slice at a time and verifies the evidence before acting. |
| [Builder](project-template/.claude/agents/slice-builder.md) | Changes the assigned files and runs tests. A [second variant](project-template/.claude/agents/slice-builder-hard.md) handles tricky slices. |
| [Inspector](project-template/.claude/agents/inspector.md) | Tries the running build against the plan and reports passes, failures and anything it couldn't check. |
| [Scout](project-template/.claude/agents/scout.md) | Answers a narrow question by reading the code. |
| [Proofreader](project-template/.claude/agents/proofreader.md) | Independently reviews risky work and describes how to reproduce any failure. |
| [Librarian](project-template/.claude/agents/librarian.md) | Reconciles documentation and ordinary issues with what shipped. |

**Start your coding tool inside the project folder.** Claude Code loads these workers, and the lower-cost models chosen for routine jobs, only from there. If you keep several worktrees in one parent folder, open a worktree.

## The 4 habits behind the kit

1. **Plan before code.** You decide the outcome and [approve a specific revision](https://sbrn3.github.io/project-kit/#reasons-3).
2. **Keep the job small.** A fresh worker gets [one testable change](https://sbrn3.github.io/project-kit/#reasons-2) and the context it needs.
3. **Give each fact one home.** Keep lasting decisions and [evidence outside the chat](https://sbrn3.github.io/project-kit/#reasons-7) so a new session can resume.
4. **Check the work and the permission.** The Foreman verifies the results and checks authority for each action. Standing authority starts off. See the [working rules](https://sbrn3.github.io/project-kit/#rules-1).

## Where the work lives

You choose the order. On GitHub, the Foreman updates the pinned **Build queue** issue. A local project uses its plan ledger. The [project document map](project-template/AGENTS.md#project-documents) points to agreed decisions, build evidence and requests for you. [Compare the queue before and after a release](https://sbrn3.github.io/project-kit/#queue-1) to see where ideas go while you consider them.

## Layout

| Path | What it contains |
| --- | --- |
| [`skills/`](skills/) | The setup skill and ten shared workflow skills. |
| [`project-template/`](project-template/) | The [shared rulebook](project-template/AGENTS.md), worker definitions, Foreman instructions and starter documents. |
| [`docs/`](docs/) | The [interactive guide](https://sbrn3.github.io/project-kit/) and README banner. |
| [`scripts/install.py`](scripts/install.py) | The shortcut installer for Claude Code. |

## Skill shortcuts

The installer generates small `SKILL.md` pointer files in `~/.claude/skills/`. Each shortcut prefers the project's own instructions, falling back to this kit. The setup skill always points to the kit. After moving the kit or changing skill names or metadata, run the installer again.

```sh
python scripts/install.py
python scripts/install.py --check
```

The check reports missing, changed or extra pointers. Edit the original skills in the kit or your project. Regenerating the shortcuts overwrites changes made to a pointer. Claude Code manages `~/.claude/skills/synced/` separately.

## Keep the kit safe to share

Use synthetic data for examples, screenshots and tests. Keep credentials, transcripts, personal data and private session history out of the repository. Review [the project rules](project-template/AGENTS.md) and [the Foreman's responsibilities](project-template/docs/agents/foreman.md) before giving a session ongoing permissions.
