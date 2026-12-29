---
name: visual-surgery
description: Audit screens for design drift, or restyle an existing working screen that looks flat, inconsistent, or under-designed while protecting logic, data flow, and the project's visual token system.
---

# Visual surgery

Improve an existing surface without changing what it does. A request for visual
uplift authorizes diagnosis and a scoped visual implementation — not new
features or a product redesign.

1. Read the screen, its area's tests, the project's design tokens and style
   system (see `AGENTS.md` → Design), any public reference page, and nearby
   shipped screens. Consistency is measured against the project's own tokens
   and established screens — do not import a generic aesthetic.
2. Capture the current composition in seven layers: tokens, typography, spacing,
   color, components, atmosphere, and motion. Record concrete defects:
   hard-coded values that should be tokens, off-scale spacing, repeated
   structure without hierarchy, contrast failures, motion that ignores the OS
   reduce-motion setting, undersized touch/pointer targets.
3. Preserve component logic, event/gesture handlers, state wiring, navigation
   behavior, external/storage calls, and user-visible copy unless the user
   separately approves behavior changes.
4. Prefer token corrections and narrow style edits. Reuse existing UI
   primitives. Do not add a UI library, icon set, font, or dependency just to
   make a surface feel designed.
5. Use a mockup (see `/plan` Phase 4 / `templates/mockup-template.html`) when
   hierarchy or composition is still a product choice. For a small, obvious
   repair, edit directly and explain the direction.
6. Verify: the area's tests, the `AGENTS.md` gate, and a visual check — narrow
   and wide viewports, reduced motion on, keyboard/focus where relevant.
   Synthetic data only in screenshots.
7. Report what changed visually, what behavior was intentionally preserved, and
   any manual checks still open.

## Audit only

For a design-consistency check across screens. Read-only: findings don't authorize fixes.

1. Read the project's design tokens, the main screens, any reference page, and
   recent visual decisions in `JOURNAL.md`.
2. Check the seven layers in step 2 above across all of them. Also look for
   near-duplicate colors and spacing, controls rebuilt when shared primitives
   already exist, and large-text / responsive scaling.
3. Check every finding in the source, with its exact path. Separate defects from
   preferences.
4. Rank them: critical (something unreadable, broken, or lost), high (repeated
   drift on a main screen), medium (a local mismatch), low (preference).
5. Recommend the smallest fix for each: a token, a shared component, one screen,
   or a plan. Say what you checked and found sound.
