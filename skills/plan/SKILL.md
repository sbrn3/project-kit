---
name: plan
description: Grade and design a change before writing any code. Produces proportionate artifacts, from a brief in-chat scope up to an owner-facing HTML plan backed by exact file recipes, vertical slices with a worker each, Smart Review and verification.
version: 6.3.0
disable-model-invocation: true
---

Generic workflow template adapted per project in `.agents/skills/plan/`: replace `{{STACK}}`, `{{GATE}}`, `{{HOTSPOTS}}`, `{{PROTECTED_MECHANISMS}}`, `{{QUEUE_ISSUE}}`, and `{{DESIGN_TOKENS}}` when copying with `/new-project`. `AGENTS.md` outranks this skill.

Plan only. Do not edit product code, install dependencies, commit, push, deploy, or apply a migration. Planning artifacts under `docs/plans/<slug>/` are allowed; read-only probes are fine.

**Bug drafts.** An `architect` worker follows this skill too, under `docs/agents/foreman.md` → Planning the bugs a build finds: it writes questions instead of asking, and stops before approval.

## Complexity grade `[always]`

File counts guide; risk overrides size. Record the grade and its triggers; re-grade if evidence crosses a boundary.

| Grade | Signals | Output |
| --- | --- | --- |
| C0 Patch | 1-2 files; obvious behaviour | In chat: intent, change, focused test, gate. Get approval, then hand over. |
| C1 Scoped | 3-4 files; one layer; one session | In chat: scope, files, risks, verification. Get approval, then hand over. |
| C2 Structured | 5-9 files; two layers; a UI direction decision; or 2-3 slices | `plan.html` (with How it works) + `exec.md` + `PROGRESS.md`; Phases 1-6 and 9. |
| C3 Sliced | 10-24 files; 3+ layers; or 3-6 slices | C2 plus slices with a worker each. Read `references/complex-plans.md`. |
| C4 Programme | 25+ files; 7+ slices; high uncertainty; or a protected mechanism | C3 plus Smart Review, final audit, `OUTCOME.md`. Read `references/complex-plans.md`. |

Protected (C4 minimum): {{PROTECTED_MECHANISMS — e.g. schema migrations, auth/security, crypto, billing, destructive resets, dependency migrations}}. C3 minimum: new cross-layer persistent state. UI needing direction mockups: C2 minimum.

Shared hotspots (count toward the slice budget): {{HOTSPOTS — list the repo's busiest files, or "none yet"}}.

C0–C1 work goes to the Foreman as a small fix: `docs/agents/foreman.md` → Handing over a small fix. If the project has no Build queue, stop after approval.

## Before Phase 1

Read `AGENTS.md`. If the project uses Git, check `git status`, fetch `origin` if configured, and compare to `origin/main` if both refs exist (`git log --oneline HEAD..origin/main`). For C2+ read `STATUS.md`, relevant `JOURNAL.md` entries, `docs/plans/README.md`, `docs/CONTEXT.md`, and any linked spec. Read related GitHub issues if GitHub is configured. Reuse the plan's notes and mockups under `docs/plans/<slug>/`, including decisions already confirmed.

## Phase 1 — Intent

Settle repo facts by inspection. Ask (one question at a time, or a structured question tool) only about product decisions that change scope. Capture: the problem and outcome, hard constraints (`AGENTS.md` hard rules and privacy), scope and non-goals, dependencies and gates, and plain-language acceptance.

**Switch to grill when uncertain.** First settle what you can from the repo. If the problem, the outcome or a decision that changes scope is still unclear, say so in one line, then read `.agents/skills/grill/SKILL.md` and follow it in this session. The switch needs no approval. Don't guess, and don't write a recipe yet. One self-contained question doesn't need a grill. Return to Phase 1 once the owner confirms the shared understanding. If the uncertainty appears in a later phase, do the same.

## Phase 2 — Evidence

Trace the real screens, data flow, tests, schemas, and external boundaries; cite paths and stable symbols. Keep the stack: no new framework, state library, or broad abstraction without an explicit decision. UI work: read the project's design tokens ({{DESIGN_TOKENS}}) yourself. Protected mechanisms carry `AGENTS.md` hard rules forward as explicit gates. Include any contract or inventory tests that read source files by path as callers.

**Queue check (C3-C4 only).** If the project uses a Build queue issue, find it in `docs/agents/foreman.md`. Compare the plan with every unshipped plan in the queue (reading each plan from the branch and commit in its row) plus the work in progress on the `Now:` branch. Look for shared files and symbols, the same screen or behaviour changed twice, something this plan relies on that another removes, something another plan builds that this one can reuse, and competing migration or key names. Record it in `exec.md` § Queue fit (one row per plan that matters, then name the rest as clear) with a recommended queue position and why. A contradiction between plans is the owner's decision: ask before approval. Read the issue only; never edit it. Repeat the check just before handing over if the queue has changed.

## Phase 3 — Requirements

Numbered stories, `<N>. As a <actor>, I want <behaviour>, so that <benefit>.`, proportionate to the grade; the numbers are the traceability spine. Cover the golden path, loading/empty/error/retry, accessibility (screen reader, reduce motion, large text where relevant), offline/network-loss behaviour, and the edge cases that apply to this project. Stories and testing decisions go in `exec.md` § Requirements. Out of scope goes in `plan.html` § Why as Not doing. **Testing decisions**: the seams tested, the closest existing test file and its fakes, synthetic data only, and what only a real target or device can show.

## Phase 4 — Aesthetics `[UI only]`

Extract the current surface (tokens, typography, spacing, colour, components and states, depth, motion) from the project's design tokens and style layer, or mark rows N/A with a reason. Then the direction questions (feel; pressed/focus/loading/empty/error; small and large text scale; reduced motion), then at least three structurally different directions in `docs/plans/<slug>/mockup.html` with synthetic data, achievable with the project's UI stack. `templates/mockup-template.html` is a starter only. If a grill or level-up already approved a direction, or the change extends an existing page grammar, reuse it and record that. Do not start Phase 5 until the user has a direction.

**Capture reference screenshots for every C2+ UI plan.** Once the direction is chosen, including a reused design, render the synthetic `mockup.html` and save reference pictures during planning. Follow [references/screenshots.md](references/screenshots.md). Cover each main screen at phone and desktop widths, plus distinct workflow states and relevant edge cases. Choose coverage by what changes on screen. Verify the final set against the approved design before handoff. Mockup approval alone does not authorize a build.

## Phase 5 — Recipe

Slice by usable owner outcomes. Each implementation slice completes a small journey through every applicable layer (UI/CLI, state, persistence, tests) and states its outcome and a concrete demo before listing files. Bring data-safety, upgrade handling, and failure/recovery into the first slice that needs them; never schedule them as layer-only slices. For removal work, one retired behaviour end to end (its UI, logic, and tests) is a slice. Size: at most about 8 files, at most 3 of them hotspots, within one builder's turn cap; when bigger, narrow it by behaviour, not by layer. Deletions of a retired behaviour's own files may exceed the count if they're mechanical; say so in the slice. A final audit/acceptance checkpoint may stand alone.

For C2+, copy `references/exec-template.md` to `docs/plans/<slug>/exec.md`. Per file: NEW/MODIFY/DELETE, stable symbol, the exact change and data flow, signatures or short pseudocode (never full bodies), matching tests, story IDs, risk and rollback. Define ordered commits, the branch (a sibling worktree for broad or multi-session work, per `AGENTS.md`), and a one-sentence rollback per slice. Record standing authority or unresolved product gates in § Standing decisions.

## Phase 6 — Verification

Tag every check `auto`, `in_use` or `you` in `docs/plans/<slug>/checks.json`: `id`, `kind`, `ask`, `expect`; `auto` adds a named `test`; `in_use` adds what real use shows; `you` adds `why`, `pass` and `fail`. `auto`: proved by a named test in the gate (`{{GATE}}`). `you`: only human judgement on a dev build or test target. `you` items appear in `plan.html`'s Check tab. Default to the fewest `you` items, at most 3 for ordinary work. Never hand the user a checklist in chat.

An itemised manual checklist is mandatory only when `AGENTS.md` → Verification policy asks for one: put it in the last slice of `exec.md` with every action and observable result, including failure and retry. Live checks run on a safe test target only, never a protected real-user device or production environment, with synthetic data. Visual `[UI only]`: compare against the approved mockup at narrow and wide viewports, reduce motion on. C4: independent post-build audit against `plan.html` + `exec.md`.

For each UI slice, name its reference pictures and how to reproduce them in `exec.md`. Compare the implementation with the same fixtures, dimensions, theme and text scale, then record matches, differences or gaps in `PROGRESS.md`. The interactive mockup remains authoritative for behaviour. Keep implementation evidence separate from design references.

## Owner actions

For C2+, list everything the build, checks and release need from the owner in `exec.md` § Owner actions. Walk each slice and gate through to release and ask what would make the Foreman stop. Then clear the rows under `docs/agents/foreman.md` → Clear owner actions first. Start during planning, so the owner gets one batch of requests alongside the approval question.

## Grade confirmation

After Phase 5, re-check the grade against the evidenced files, layers, slices and protected mechanisms. C3-C4: read `references/complex-plans.md` and apply it.

## Phase 9 — Artifact and approval

If this is a separate planning session with an active Foreman, approval leads to a handoff. Follow `docs/agents/foreman.md` for the queue procedure or give the owner the approved plan path or in-chat scope and checks to pass to the Foreman. The Foreman coordinates implementation.

1. Copy `templates/plan-template.html` to `docs/plans/<slug>/plan.html` and fill it. It's the owner's page, in plain language, with few words: Overview (a progress bar and one card per slice saying what it does and what you get), How it works, Why, plus Check when the owner has something to check. Delete the blocks that don't apply. Don't add stories, recipes, stat rows or tabs that only point elsewhere.
2. **How it works** (every C2+ plan): show the feature from trigger to result, with decisions, synthetic examples, and what waits on later work. Label a step `You` only when the feature needs the person's action or decision. Say what they do, when, and whether the feature waits for them. Put build approvals and owner-only verification in the approval flow and Check tab. Mark it Planned. Draw it from `exec.md` and include only steps it calls for.
3. Design (UI work): link `mockup.html` and include the reference screenshot gallery in Overview (`plan.html#pictures`). Put the owner's design decisions in Why and the current-surface table in the UI slice of `exec.md`. Open the gallery, verify the images and full-size links, and include its link in the handoff. If capture fails, name the missing views and cause. Keep generated PNGs out of Git.
4. **Check**: a short count of `auto`, `in_use` and `you` checks, the `you` items themselves, and evidence and gaps. Never label pending or skipped checks as passed.
5. `PROGRESS.md`: the title plus the format `SNN status | files N | focused result | suite result | types/lint result | gap …`.
6. One authority per concern: `plan.html` the owner's summary, how it works, why, and what to check; `exec.md` requirements and execution (and Smart Review for C4); `PROGRESS.md` the build log; `OUTCOME.md` C4 results. Cite, don't duplicate. Keep `grill-summary.md`/`level-up.md` until approval, then delete them once `plan.html` + `exec.md` hold every decision. After each slice, update only that card's `state` and `NOW` in `plan.html`.
7. After the last slice (and the C4 final audit's fixes), redraw How it works from the code as built. Mark it Built with the date, change every step that moved, and add real counts from `PROGRESS.md` (counts only).
8. Add or update the plan's row in `docs/plans/README.md` only after approval (`references/parking.md` if the owner parks it). Plan status lives there; never copy it into `STATUS.md`.
9. Present grade, scope, file and commit count, estimate, slices, gates, links and, for C3-C4, how it fits the build queue (overlaps and recommended position). For C3-C4 also show each slice's worker; only if the plan has parallel waves, ask once whether they may use worktrees (record the answer in `exec.md` § Standing decisions). List the open § Owner actions in the same message, including any `after build` rows the owner must accept. Then ask for approval. Approval alone doesn't make a plan ready: hand it over only when its owner actions are cleared. Build only after explicit approval; C3-C4 follow the execution contract in `references/complex-plans.md`.
