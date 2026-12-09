# Prompt — Homepage Duplicate H1: Logo Wrapped in H1

**Category:** shopify (technical SEO)
**Created:** 2026-12-09 (first used: electricalsone-theme, ES-H1-2026-12-09-001)
**Reusable for:** any Shopify theme that wraps the header logo in `<h1>` when `request.page_type == 'index'`

## Problem
Older themes wrap the header logo in `<h1>` on the homepage. When the homepage also has a real hero/banner H1, the page has two H1s, and the logo H1 is image-only (empty text in SEO tools).

## Requirements
1. Find every header snippet/section with `<h1>` conditional on `request.page_type == 'index'`.
2. Replace `<h1 ...>` / `</h1>` with `<div ...>` / `</div>`, keeping the class (no visual change). First check that no CSS targets `h1.<class>`.
3. Keep the logo `alt` text.
4. Confirm the homepage keeps exactly one meaningful H1 (the hero title).

## Constraints
Local theme files only; no deploy/commit without instruction; theme check must add no new offenses; verify with an SEO heading tool after deploy.

## Part 2 — Collection page missing H1 (added 2026-12-09, ES-H1-2026-12-09-002)
Check each key template (collection, product, page) for exactly one H1. When a custom/AI block shows the page title as `<h2>` and the theme's original H1 section is disabled:
1. Render the title as `<h1>` on that template only (e.g. `template contains 'collection'`), and keep `<h2>` elsewhere the block is reused.
2. Keep the class, so the block's own font-size, weight, colour and margin still apply.
3. Leave description headings (H2/H3) unchanged.
