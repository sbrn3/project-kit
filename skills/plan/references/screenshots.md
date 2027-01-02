# Reference screenshots

Every C2+ UI plan includes pictures of its chosen design, including a reused direction. Capture them during planning from the local mockup with synthetic data. Follow the project's privacy rules. Keep production sessions, credentials and personal data out of captures and browser traces.

## Coverage

Show each main screen at phone and desktop widths appropriate to the product. Include materially different decisions, edits, confirmations and results. For a workflow with two required submissions, show each partial completion and the result after both. Add empty, interrupted, retry, constrained width and large text views where they change the design. Choose enough pictures to show the differences without a fixed quota or duplicate views.

## Capture and reproduce

Use the project's existing browser automation or screenshot tools. Do not install a dependency merely to capture a plan. If tools are unavailable, record the specific gap and missing views. Native UI projects may use their existing simulator or device capture tooling.

1. Put a scene table in the relevant UI slice of `exec.md`. Give each picture a stable ID, title, owning slice, mockup URL or fragment, starting synthetic fixture, exact actions, expected visible state, viewport dimensions, theme and text scale.
2. Make each scene reproducible from a fresh mockup load. Record a runnable capture command or script and its prerequisites beside the table. Use the project's theme and fonts. Wait for fonts, images and the final state to render. Disable motion and use consistent locale, timezone and pixel density. Hide only mockup controls such as the direction switcher, keeping product controls visible.
3. Save full-page PNGs under `docs/plans/<slug>/.local/approved/` or the project's equivalent ignored location. Verify that Git ignores the location before writing captures. Keep the scene table and reproduction recipe tracked so another checkout can regenerate the pictures.
4. Fill the Overview gallery in `plan.html#pictures` using the plan template. Caption every image with its scene ID, title, slice, dimensions and text scale when enlarged. Link each thumbnail to the full-size PNG. Show an explanatory message and reproduction command when pictures are missing on another computer.
5. Open the gallery and inspect every picture. Verify distinct visible states, correct fonts, framing and working full-size links. Fix clipping, horizontal overflow, duplicate scenes and missing images. Check the final set against the approved design before handoff.

Record the approved mockup revision and relevant style inputs in the recipe, together with browser/tool version and capture settings. A source hash or commit plus paths is sufficient. Preserve existing approved PNGs during regeneration. If the output differs, report the difference and investigate instead of silently replacing the reference. Intentional design revisions follow the existing approval scope and update the scene table, pictures and gallery together.

## Build comparison and retention

Each UI slice names its reference scenes and exact steps to reach them in the implementation. Compare at the same dimensions, theme and text scale, and use the interactive mockup for behaviour. Record matches, differences and gaps in `PROGRESS.md`. Keep implementation evidence separate from design references.

Follow the project's existing artifact retention rules. Retire local reference pictures and gallery links together when the mockup is retired. Preserve lasting design decisions in the project's usual decision record.
