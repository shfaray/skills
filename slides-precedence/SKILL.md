---
name: slides-precedence
description: |
  Routing patch for the three installed presentation skills, whose triggers all overlap on "слайды", "презентация", "deck", "slides" and "PPT".
  Read this before loading pptx, slides or baoyu-slide-deck, so exactly one of them owns the request.
  Триггеры: слайды, презентация, презентацию, колода, дек, .pptx, .potx, powerpoint, slide deck, make a deck.
---

# Slides precedence

Three skills claim the same words and produce three different artifacts. Pick the
owner from the output, not from the wording of the request.

## Owner table

| The deliverable is | Owner | Notes |
|---|---|---|
| A `.pptx` or `.potx` file — new, edited, templated, merged, or read | `pptx` | Also covers extracting text/notes from an existing deck. |
| An HTML page / `.html` deck, Chart.js charts, brand tokens | `slides` | Knowledge base only: `references/*.md`. |
| Raster slide images (PNG) for reading, sharing, social scroll | `baoyu-slide-deck` | Images first, then optional `merge-to-pptx.ts` / `merge-to-pdf.ts`. |

"Сделай презентацию" with no format named → ask one question (`pptx` / HTML /
images) and stop. Do not guess, and do not load two of them to "compare".

## Rules

- `pptx` wins every request that names a `.pptx`/`.potx` path or asks to edit an
  existing deck. That is its exclusive territory, `baoyu` and `slides` never take it.
- Load one owner. The other two stay out of context; their rules do not apply.
- `baoyu` bans HTML/CSS slide rendering and demands a confirmation before
  generating. Both are scoped to `baoyu` only — never carry them into a `pptx` or
  `slides` task.
- `baoyu` merging images into a `.pptx` is still `baoyu`'s job. Hand the result to
  `pptx` only if the user then wants the file edited.
- Do not narrow the triggers inside `pptx`, `slides` or `baoyu-slide-deck`. They are
  reinstalled by `npx skills update` and the edit would be lost. This file is the
  override layer.

## Local environment

- `pptxgenjs` is installed globally, `python-pptx` and `defusedxml` for the user.
  `pptx/scripts/*` and `baoyu`'s merge scripts both `require('pptxgenjs')`.
- `bun` is missing; `baoyu` falls back to `npx -y bun`.
- LibreOffice runs inside the distrobox container `fedora` via `~/.local/bin/soffice`.
  `pptx` thumbnails and any PDF export need `libreoffice-impress` there — plain
  `soffice` reports "source file could not be loaded" without it.
- `baoyu` has no `baoyu-image-gen`; use the runtime's own `generate_image` tool as
  its "other runtime-native image tool" backend.
