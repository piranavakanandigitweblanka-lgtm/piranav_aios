# Evidence — Electricalsone Collection Grid: 50-Product Cap → Pagination (2026-12-09)

**Req ID:** ES-PAGINATION-2026-12-09-001
**Prompt:** `prompts/shopify/shopify-collection-grid-pagination-fix.md`
**Status:** Implemented LOCALLY — not committed, not pushed to Shopify, not live.

## Problem (Piranav screenshots 2026-12-09 09:43–09:44)
- Admin: Lamp Shades smart collection (tag = lamp-shades AND inventory > 0) — "Collection items 66" with status filter Active+Draft+Unlisted+Suspended.
- Storefront `/collections/lamp-shades`: "Showing 50 of 50 products".
- Live check: 50 unique `data-product-url` links on page 1; `?page=2` returns the same "50 of 50" (no pagination).
- Public published count not retrieved (`products.json` returned HTTP 429, not retried).

## Root cause — `blocks/ai_gen_block_f11f0ae.liquid`
- `{% for product in collection.products %}` with no `{% paginate %}` → Shopify caps the loop at 50.
- Counter used `collection.products.size` (also capped at 50); JS `countProducts()` set total = DOM card count.
- Used by `templates/collection.json` and `templates/collection.all-lighting.json` → every large collection affected.

## Change (block only)
1. `{% paginate collection.products by 48 %}` … `{% endpaginate %}` wraps the custom element.
2. `data-total-products="{{ collection.products_count }}"` on the element; both "of N" counters use `collection.products_count`.
3. `{% render 'pagination', paginate: paginate %}` after the grid when `paginate.pages > 1` — existing theme snippet, crawlable `<a href="?page=N">` links.
4. JS: `totalProducts = parseInt(dataset.totalProducts) || products.length`.
Card markup/CSS untouched. LF endings preserved.

## Validation
`shopify theme check`: 4 offenses in file, all pre-existing (ImgWidthAndHeight/RemoteAsset L716, HardcodedRoutes L739, ExcessiveSettingsCount schema) — none in edited lines.

## Known limitation
Price/Stock dropdowns are client-side → filter only the current page (48). Follow-up: native Shopify filters (`collection.filters`) and optional "Load more".
