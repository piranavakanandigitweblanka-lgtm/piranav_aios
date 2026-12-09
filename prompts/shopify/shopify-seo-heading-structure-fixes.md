# Prompt — SEO Heading Structure Fixes from an SEO Task List

**Category:** shopify (technical SEO)
**Created:** 2026-12-09 (first used: electricalsone-theme, ES-ROBESAN-2026-12-09-001, source: Robesan / DigitWeb Lanka SEO task CSV)
**Reusable for:** any Shopify theme flagged for empty/skipped/duplicated headings

## Inputs
An SEO task list (CSV/sheet) of heading issues, plus live page HTML (fetch it and list every h1–h6 with its class to map each one to a theme file).

## Steps
1. For each flagged heading, find the source file by grepping for its class or text. Classify each task as theme code (do it) or Shopify admin data (list it only; needs owner approval).
2. Empty heading: find the setting it prints. If the setting is missing from the schema, add a real `text` setting with a meaningful default, and render the heading only when it is not blank.
3. Skipped levels (e.g. H6 under H2/H3): change to the correct level, adding a size class (e.g. `class="h6"`) so the look stays the same.
4. Duplicated heading text from hidden toggle buttons: remove the repeated text and keep the button's `aria-label`.
5. Generic H1 prefixes ("Collection: …" visually-hidden span): remove the prefix so the H1 is only the title.
6. Leave JSON templates alone when the local copy may be stale; rely on schema defaults instead.
7. Run theme check (no new offenses), then write evidence, validation, closure and register entries. Keep a task tracker with each row marked DONE / OPEN / ADMIN.

## Constraints
Local theme files only; no Shopify admin/data changes; no deploy/commit without instruction.
