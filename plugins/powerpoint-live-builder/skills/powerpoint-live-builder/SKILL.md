---
name: powerpoint-live-builder
description: Create polished editable teaching and lesson-preparation PowerPoint decks with learning objectives, learner analysis, knowledge-point sequencing, examples, practice, summaries, AI-generated instructional illustrations, sampled/feathered image-background blending, click-to-reveal elements, Office validation, and an optional visible blank-to-finished demonstration in Microsoft PowerPoint. Use for classroom .pptx creation or redesign, courseware, trial lessons, training lessons, beginner explanations, dynamic board-writing effects, sequential teaching reveals, live Codex PPT demonstrations, PowerPoint AppleScript on macOS, or COM/VBA automation on Windows.
---

# PowerPoint Live Builder

Create the finished `.pptx` first, validate it, and add native PowerPoint animation. Treat the live build as a separate optional presentation mode.

This skill is subject-agnostic but teaching-centered. Apply it to mathematics, engineering, language, vocational education, science, humanities, software, professional training, and other lessons. Never reuse the bundled example's subject, school, palette, page count, or chalkboard style unless the user explicitly requests them.

## Non-negotiable behavior

- Ask about subject/topic, learner level, lesson duration, teaching context, learning objectives, difficult points, page count, visual style, brand, and animation behavior when missing and materially consequential. Do not invent school facts or teaching requirements.
- Default to output only. Do not open applications or demonstrate the build unless the user explicitly asks to see it.
- When the user explicitly requests a demonstration, show the real Microsoft PowerPoint front end and build every requested page from a blank canvas by revealing or creating elements in layer order.
- Preserve the normal deliverable while using a separate `-现场搭建演示.pptx` copy for demonstrations.
- Prefer Microsoft PowerPoint. WPS macOS lacks a dependable external animation/document object model; do not promise equivalent automation.
- Preserve editable text, shapes, formulas, and images. Avoid flattening whole slides into screenshots.

## Workflow

1. Load the available presentation skill and use its required artifact creation and render/verify workflow.
2. Read the source material completely and plan the lesson before authoring. Read `references/teaching-workflow.md`.
3. Generate original raster illustrations with the image-generation skill when custom teaching visuals improve comprehension.
4. Build the deck as a distinct output file. Use consistent slide size, visual hierarchy, margins, and brand accents.
5. Blend illustrations using the exact procedure in `references/visual-quality.md`; do not eyeball a color from a screenshot.
6. Render every slide, inspect all pages, run the slide-overflow test, and validate the `.pptx` with Office tooling when available.
7. Add native click-to-reveal animation with the platform script in `scripts/`.
8. Confirm all slide XML files contain animation timing before delivery.
9. If the user explicitly requests a live demonstration, read `references/live-demonstration.md` and run the platform-specific reveal workflow.

## Animation defaults

- Keep full-slide background, persistent header chrome, page number, and footer visible when the deck structure makes those elements identifiable. Otherwise animate all shapes rather than assuming template-specific shape indexes.
- Animate meaningful content in pedagogical order: problem/context, prior knowledge, diagram or evidence, labels, derivation or reasoning, conclusion, then practice prompt.
- Use a restrained fade entrance, `0.35–0.5 s`, triggered on page click.
- Do not animate decorative borders separately when they logically belong to a label; group them when supported or reveal them consecutively.
- If the user asks for automatic playback, change triggers to `after previous` and set deliberate delays. Do not silently switch click animations to automatic.

## Platform routing

- **macOS + Microsoft PowerPoint:** use `scripts/add-animations-macos.applescript`; use `scripts/live-reveal-macos.sh` only after an explicit demonstration request.
- **Windows + Microsoft PowerPoint:** use `scripts/powerpoint-windows.ps1`, which calls the PowerPoint COM object model.
- **WPS:** deliver the `.pptx`, but explain that native PowerPoint animation/live automation may not be fully compatible.
- **No desktop automation capability:** still produce and validate the `.pptx`; explain that the live UI demonstration is unavailable in that environment.

## Resources

- `references/visual-quality.md`: exact image-background sampling, feathering, layout, and QA rules.
- `references/teaching-workflow.md`: general lesson-preparation structure and classroom quality checks.
- `references/live-demonstration.md`: safe output-only versus live-show behavior and presentation sequence.
- `references/platform-automation.md`: macOS AppleScript and Windows COM mapping.
- `scripts/sample-and-feather.sh`: sample image pixels and create an edge-feathered transparent PNG without recoloring it.
- `scripts/add-animations-macos.applescript`: add click-fade effects to an unanimated deck on macOS.
- `scripts/live-reveal-macos.sh`: create a separate live copy, hide shapes, then reveal all pages in PowerPoint.
- `scripts/powerpoint-windows.ps1`: add animations or run the live reveal on Windows.
