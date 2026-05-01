# Source of truth — Kemp redesign (Elementor)

This document is the single reference for how HTML/CSS/JS are produced here and how they are used in **WordPress Elementor**.

---

## Target platform

- **WordPress** with **Elementor**.
- Page content is delivered via **Elementor HTML widgets / HTML snippets** (paste markup into Elementor).
- Assets (CSS, JS) are hosted or enqueued such that snippets can reference them by URL (theme, child theme, media library, or Elementor-compatible asset location — implementation is project-specific; the contract below is the file layout and behavior).

---

## File layout (canonical)

| File        | Role |
|------------|------|
| `index.html` | HTML only for the snippet: structure from design, **no** embedded `<style>` blocks (styles live in `styles.css`). Link to `styles.css` and `main.js` via `<link>` / `<script src="…">` as appropriate for your hosting. |
| `styles.css` | All styles: exact extraction from source, plus **only** appended responsive overrides in media queries (see below). |
| `main.js`    | **Single JavaScript file** — all JS for this project lives here. Snippets/pages load behavior via one script tag pointing at `main.js` (same URL everywhere, shared across snippets). |

Do not scatter one-off `<script>` blocks with substantial logic in snippets; prefer hooks from HTML (IDs/classes/data attributes) and handlers in `main.js`.

---

## Canonical site header (locked)

The **site header** is the full **`<nav>...</nav>`** block as implemented in **`index.html`** (and mirrored on every other page HTML file in this repo). **Do not change** its structure, classes, logo/crown markup, link targets (except normal URL updates the owner requests), social icons, or header-related CSS **unless the owner explicitly asks** in a task.

**Frozen header includes:**

- **Logo row:** `<a href="/" class="logo">` with crown image (`class="logo-crown"`, WordPress media URL) plus spaced `K<span>·</span>E…` wordmark.
- **Primary nav:** `<ul class="nav-links">` with the same items and class names; only **`class="active"`** on the `<a>` may differ per page to mark the current section.
- **Socials:** `<div class="nav-socials">` with the four white SVG links (YouTube, Instagram, TikTok, X) and `aria-label`s as currently in `index.html`.

**Allowed per-page variance:** `class="active"` on the correct nav `<a>` only.

**Implementation reference:** Copy the `<nav>` from `index.html` when adding new pages; then set `active` on the current page’s link.

---

## Head injection (WordPress URLs)

Use this block wherever you inject into **`<head>`** (theme child `header.php`, Elementor **Custom Code** → “Head”, or a site-wide snippet plugin). It wires the **shared stylesheet** and **shared script** to your hosted files on WordPress.

**You will provide** the full public URLs (or paths that resolve to URLs) for `styles.css` and `main.js` after upload. Those values get substituted below and stored in the “Recorded WordPress asset URLs” subsection so every page uses the same source of truth.

### Template (placeholders — replace when URLs are known)

```html
<!-- Kemp redesign — global assets (replace PLACEHOLDER_* with WordPress URLs) -->
<link rel="stylesheet" href="PLACEHOLDER_STYLES_CSS_URL" />
<script src="PLACEHOLDER_MAIN_JS_URL" defer></script>
```

Optional (only if your setup does not already output these globally):

```html
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Recorded WordPress asset URLs

_Fill in after you upload files and send paths/URLs; assistant or you updates this section._

| Asset      | WordPress URL |
|-----------|----------------|
| `styles.css` | `PLACEHOLDER_STYLES_CSS_URL` |
| `main.js`    | `PLACEHOLDER_MAIN_JS_URL` |

### Head block with recorded URLs (copy-paste)

_Paste the same two tags as in the template, but with the URLs from the table above. Example shape:_

```html
<!-- Kemp redesign — global assets -->
<link rel="stylesheet" href="PASTE_STYLES_CSS_URL_HERE" />
<script src="PASTE_MAIN_JS_URL_HERE" defer></script>
```

**Note:** If your theme or Elementor already loads `main.js` in the footer, keep only the `<link>` in head and enqueue the script where you prefer—still one shared `main.js` URL everywhere.

---

## Step 1 — Extract code (no changes)

1. Extract all HTML into its own structure (`index.html` or a page-specific HTML file if you maintain multiple pages — naming is your choice; behavior is “HTML-only shell”).
2. Extract all CSS into **`styles.css`**.
3. **Do not** modify, refactor, rename, clean up, or reorganize anything during extraction.
4. **Do not** change classes, IDs, structure, or formatting beyond what is strictly required to move `<style>` content into the linked stylesheet.
5. **Do not** add new styles or remove existing styles during extraction.
6. Output must be a **1:1 exact extraction** of the existing code.

---

## Step 2 — Mobile responsiveness (media queries only)

1. Use **mobile-first** `@media (min-width: …)` in **`styles.css`** (unless a task explicitly says otherwise):
   - `@media (min-width: 481px) { … }`
   - `@media (min-width: 769px) { … }`
   - `@media (min-width: 1025px) { … }`
2. **Base styles** (no media query) target the **narrowest** layout; larger breakpoints add tablet/desktop behavior. Match the same visual ranges as before: **0–480px**, **481–768px**, **769–1024px**, **1025px and up**.
3. When changing breakpoints, avoid unrelated refactors — only media-query structure and cascade needed for the same look.
4. **Desktop at 1025px and up** must match the original full-width layout.

---

## JavaScript — one file, script inclusion

- All interactive behavior is implemented in **`main.js`**.
- Each HTML snippet includes the same script once (or the theme enqueues `main.js` site-wide):  
  `<script src="PATH_TO/main.js" defer></script>` (or placement you standardize on).
- Avoid duplicate in-snippet logic; if multiple widgets need the same behavior, use shared selectors or data attributes and one initialization path in `main.js`.

---

## Elementor-specific notes

- Paste **HTML fragment** content into Elementor’s HTML widget as needed; ensure **paths** to `styles.css` and `main.js` are absolute URLs in production (e.g. `https://example.com/wp-content/.../main.js`).
- If Elementor strips or alters some tags, follow Elementor’s allowed markup for that widget and adjust **only** when required by Elementor — document any such exception in the task for that page.
- No framework conversion: **no** Tailwind, **no** Bootstrap unless explicitly requested.

---

## General rules

- **Site header:** Treat the header as **locked** — see [Canonical site header (locked)](#canonical-site-header-locked).
- Do not introduce new class names or restructure HTML unless required for extraction (e.g. moving styles to external file).
- Do not optimize, minify, or “improve” code unless explicitly requested.
- If anything is unclear, **preserve the original exactly** and note the ambiguity rather than guessing.

---

## Workflow reminder

1. Build/extract here: `index.html` + `styles.css` + `main.js`.
2. Upload or enqueue CSS/JS; paste HTML into Elementor snippets.
3. After each deliverable in chat, confirm readiness before processing the next file.
