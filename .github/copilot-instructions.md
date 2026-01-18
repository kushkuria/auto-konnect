# Copilot instructions for this repository ✅

**Purpose (short):** A tiny static landing page for a mobile auto-electrician service. Primary files: `index.html` (markup) and `style.css` (stylesheet).

## Quick start 🔧
- Preview locally: open `index.html` in a browser, or run a simple static server:
  - `npx serve .` or `python -m http.server 8000`
- No build step, tests, or CI detected.

## Big picture / architecture 💡
- Single-page static site (no JS, no backend). All critical content is in `index.html`.
- `style.css` contains a fuller, more modular stylesheet; however, `index.html` currently includes an internal `<style>` block that duplicates some rules.

## Important, discoverable patterns & gotchas ⚠️
- Duplicate/conflicting styles:
  - `index.html` uses classes like `.container`, `.cta`, `.box`, `.call` and contains an inline `<style>` block.
  - `style.css` uses names like `.container`, `.card`, `.btn`, `.cta-box`, `.call`.
  - When editing styles, reconcile these differences: prefer centralizing styles in `style.css` and remove the inline `<style>` in `index.html` to avoid drift.
- Class mapping example:
  - `.box` in `index.html` ≈ `.card` in `style.css` (choose one name and update both files).
  - `.cta` (index) ≈ `.btn` (style.css).
- Contact links are hard-coded and repeated in multiple places:
  - WhatsApp: `https://wa.me/254796654703?text=...`
  - Tel: `tel:+254748474191`
  - If you change a phone number or message text, update all occurrences and verify URL-encoding for `text=` parameters.
- CSS issues to watch: `style.css` contains responsive rules (media queries); ensure they are syntactically complete (e.g., closing braces) after edits.

## PR & change guidance ✅
- Small visual changes: update `style.css`, remove or migrate duplicated inline styles from `index.html`, and test in-browser (mobile & desktop).
- Content/contact changes: update both `index.html` and any example links; verify WhatsApp/tel links in a browser and on a phone.
- When renaming classes (e.g., `.box` → `.card`): search the repo for usages and update both HTML and CSS to avoid broken UI.
- Include a short description and at least one screenshot or a link to a deployed preview in the PR.

## Files to inspect when making changes 🔍
- `index.html` — the source of truth for content and markup
- `style.css` — preferred stylesheet; aim to consolidate styles here

## When unsure / next steps ✉️
- Ask the repo owner about preferences (keep inline styles vs. externalize) and the canonical phone number before wide refactors.
- If requested, I can:
  - Migrate inline styles into `style.css` and unify class names
  - Add a tiny test harness (e.g., visual checks) or a GitHub Pages deployment preview

---
If you'd like, I can open a PR that:
1) Moves inline styles from `index.html` into `style.css`,
2) Reconciles `.box`/`.card` and `.cta`/`.btn`, and
3) Verifies WhatsApp & tel links are consistent. Would you like me to proceed? 🚀
