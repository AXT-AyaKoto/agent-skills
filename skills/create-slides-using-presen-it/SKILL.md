---
name: create-slides-using-presen-it
description: Create or edit Markdown presentation decks using AyaExpTech Presen'it!, including its Vite setup, layouts, reveal steps, and presenter notes.
---

You can use "AyaExpTech Presen'it!" to make presentation decks from Markdown files.

## Setup & Delivery

- Requires Node.js >=22.18.0 and Vite 8. Install: `pnpm add -D jsr:@ayaexptech/presen-it` (Vite+: `vp add -D jsr:@ayaexptech/presen-it`); add `vite` if absent.
- In `vite.config.ts`: `import presenit from "@ayaexptech/presen-it";` then add `presenit()` to `plugins`.
- Options: `includes` defaults to `["src/**/index.md"]`, `excludes` to `[]`, `root` to `"src"`; paths/globs are relative to Vite root. Selected files must be inside the plugin's `root`.
- Default layout: `src/slides/<name>/index.md`, optional adjacent `assets/`. A deck needs no author-written HTML or viewer entry.
- Route: remove plugin `root`, `.md`, and a final `index` path segment; append `/`. Thus `src/slides/talk/index.md` → `/slides/talk/`, built as `dist/slides/talk/index.html`. Vite `base` prefixes URLs. Duplicate deck routes or existing HTML at the same route are errors.

## Authoring

Write a markdown file (including a few directives) to create a deck.

- Separate pages with `<!-- presen-it! slide-break -->`; headings and horizontal rules do not paginate. A leading slide-break configures page 1 without an empty page.
- A page's first block, if `h2` (`##`), becomes its shared header. To keep it in the body, place a column-break before it. `h1` stays in the body.
- `<!-- presen-it! column-break -->` starts the next equal-width column; empty columns are removed.
- Break directives must stand alone between blocks. Alignment: `(center-x=true&center-y=false)`; no spaces around `=` or `&`. Defaults: horizontal left, vertical center. Slide options apply to all columns; column options override for the new column.
- The final standalone non-directive HTML comment in the last column becomes speaker notes. It is absent from projection/PDF but included in generated HTML.
- Images resolve relative to the Markdown file: `![diagram](./assets/diagram.png)`. Relative links to other selected `.md` files become deck URLs; `#N` selects page N. Vite public assets also work.
- You can also use GFM tables, strikethrough, read-only task lists, math (`$inline$` / `$$` blocks), mermaid, and alerts (`> [!NOTE]` / `TIP` / `IMPORTANT` / `WARNING` / `CAUTION`).
- Keep content within the fixed page; overflow does not create pages. Split dense slides. Use centered title/quote slides and columns for text + figures where useful.

## Reveal

`<!-- presen-it! reveal (at=N) -->` sets the entrance step for **subsequent** content. N is a non-negative integer; `<!-- presen-it! reveal -->` means step 0 (initially visible).

- Sticky in document order across columns and nested/inline content; resets to 0 on each page. Content is visible when `at <= currentStep`. Gaps cause empty advances; decreasing N is allowed.
- Forward/back navigation advances/reverses steps before pages; returning to a previous page shows its final step. Shared h2 headers are always visible. Overview/PDF show all steps.
- Use standalone block directives with blank lines, or inline directives mid-paragraph/end-of-item. A line-leading HTML comment followed by text on that same line becomes a Markdown HTML block; avoid it.
- The reveal directive does not apply to rawHTML elements. If you want to display rawHTML elements in stages, specify the step number in the `data-presenit-at` attribute of the target element, and write a dummy reveal directive as necessary.

```md
- Visible initially<!-- presen-it! reveal (at=1) -->
- Visible at step 1<!-- presen-it! reveal (at=2) -->
- Visible at step 2
```

## Frontmatter

Optional file-leading YAML between `---` lines; these are the defaults:

```yaml
title: ""
description: ""
theme: light
hue: 210
width: 1920
height: 1080
fontSize: 32
fontFamily:
    sans: [M PLUS 1, system-ui, sans-serif]
    mono: [M PLUS 1 Code, ui-monospace, monospace]
pageTransition:
    type: fade
    duration: 0.2
animation:
    duration: 0.3
break: soft
footer: ""
rawHTML: false
```

Font stacks accept CSS strings or arrays, e.g. `[M PLUS 1, system-ui, sans-serif]`. Named fonts request Google Fonts; generics alone avoid font downloads. Invalid settings warn and fall back. Custom keys do not affect slides but remain available in deck metadata.

## Preview and controls

Open the deck route and check layout, assets, and reveal order. Dev reload preserves page/step.
Presenter shows notes, timer, and next step/page; page/reveal/blackout/laser sync via BroadcastChannel between tabs in the same browser and origin for the same deck. URL `#N` is 1-based page only; `?presenter` opens presenter directly.

For an index page, import `{ decks }` from `@ayaexptech/presen-it/decks` inside the configured Vite app. Entries sorted by source path expose `url`, `route`, `source`, `title`, `description`, `slideCount`, `theme`, `hue`, `width`, `height`, `frontmatter`. All raw frontmatter is bundled publicly.
