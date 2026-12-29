# Production gate

Adapted from nextlevelbuilder/ui-ux-pro-max (`ux-guidelines.csv`, 119 rules) and design-for-ai `checklists.md`. The chosen direction must be *able* to pass this before handoff. Copy the relevant lines into `level-up.md` as build constraints. This is resilience, not idealised design: it must hold at narrow widths, zoom, text scaling, touch, and keyboard.

## Non-negotiable

- **Contrast** - body text 4.5:1 minimum against its actual background in every theme; large text 3:1. Focus indicator meets minimum area and contrast.
- **Not color alone** - badges, statuses, validation, chart series carry a second signal (icon, text, shape, position).
- **Keyboard** - every interactive element reachable, visible focus ring, logical order, skip-to-content, focus stays at least partially visible when scrolled.
- **Icons** - SVG from the app's existing set. Never emoji as icons.
- **Motion** - honor `prefers-reduced-motion`. Duration scales with distance and context. No infinite loops. A rapid re-trigger may cancel a transition, but the final semantic state, focus, and content must still be correct. Prefer transform/opacity (cheap) over layout-triggering properties.
- **Labels** - every input has a visible associated label; required fields marked; each invalid field has an inline error; errors are announced and linked from an error summary.

## Text and layout resilience

- Essential text reflows without clipping at 375, 768, 1024, 1440 px, at 200% browser zoom, and under user text-scaling / spacing overrides. Heading balanced-wrap is a nice-to-have, never relied on for meaning.
- Chips and tags wrap or collapse to a "+n" control; a chip/badge label stays whole on one line and survives a width change.
- Badges communicate state; chips represent values - keep the distinction.
- No horizontal page scroll. Wide content (tables, code, long IDs) scrolls inside its own container.
- Line length capped for readability; adequate line-height.
- Avoid `100vh` for mobile-critical layout.
- Images scale with their container.
- Guard against layout shift from late-loading images, badges, validation text, and web fonts.
- Check stacking context / `z-index` / `overflow: hidden` for clipped or unreachable elements (fixed headers over content, etc).

## Touch

- Adequate spacing between adjacent targets; pointer targets meet 24 CSS px unless an exception applies.
- Hover-only affordances have a non-hover equivalent.
- Custom gestures do not shadow system gestures.

## Feedback and safety

- Async actions: immediate press feedback, loading state matched to expected wait, disabled re-submit, explicit success and failure messages.
- Destructive actions confirmed or undoable.
- Empty states guide the user somewhere.
- Multi-step processes show progress.

## State and content

- Locale-appropriate dates; large numbers formatted.
- Only synthetic data in mockups, screenshots, and fixtures (never real user or sensitive data).
- All user-generated content rendered as HTML goes through `esc()`.
- Current location/section indicated in nav; URL reflects state where shareable.

## Project-specific

- Works across every supported theme via tokens, not per-theme overrides.
- Matching tests pass and the `AGENTS.md` gate is green.
- No new font, icon set, or dependency introduced just for aesthetics.
- Component logic, events, queries, form semantics, and route behavior unchanged unless the user approved a behavior change.
