# Prompt — Collection Grid: Remove 50-Product Cap with Crawlable Pagination

**Category:** shopify (UX + technical SEO)
**Created:** 2026-12-09 (first used: electricalsone-theme, ES-PAGINATION-2026-12-09-001)
**Reusable for:** any Shopify theme/section/block that loops `collection.products` without `{% paginate %}`

## Problem
A `{% for product in collection.products %}` loop without `{% paginate %}` returns at most 50 products. Products 51+ are not rendered, `?page=2` returns the same 50, and counters using `collection.products.size` also stop at 50.

## Requirements
1. Wrap the product loop (and anything that reads `paginate`) in `{% paginate collection.products by N %}` (default 48 — divisible by 2/3/4 columns).
2. Render crawlable page links (`<a href="?page=2">`) — reuse the theme's existing pagination snippet if present.
3. Counter text uses the true total `collection.products_count` (and the current page range), not `collection.products.size`.
4. Keep existing card markup, styles and JS behaviour; client-side filters continue to work on the rendered page (note limitation).
5. Optional follow-up: "Load more" (progressive enhancement over the same crawlable links); native Shopify filters (`collection.filters`) for whole-collection filtering.

## Constraints
Local theme files only; no backend data changes; no deploy/commit without instruction. `shopify theme check` must not add offenses. Test on a duplicate theme with a collection > N products (page 1, page 2, last page, filters, counter, mobile).

## Expected output
Changed block/section file, evidence, validation, closure row, PROMPT_REGISTER row.
