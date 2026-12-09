# Prompt — PDP Breadcrumb: Primary (Most Specific) Category Instead of First Collection

**Category:** shopify (technical SEO + UX)
**Created:** 2026-12-09 (first used: electricalsone-theme, ES-BREADCRUMB-2026-12-09-001)
**Reusable for:** any Shopify theme whose product breadcrumb falls back to `product.collections.first`

## Problem
Product links use the canonical `/products/<handle>` URL (correct for crawl — keep). On the product page `collection` is therefore empty and the breadcrumb falls back to `product.collections.first`, which is often a generic collection (e.g. "Best selling products"). Visible breadcrumb and BreadcrumbList JSON-LD both show the wrong parent.

## Requirements
1. Keep product URLs unchanged — do NOT switch to `product.url | within: collection` (duplicate crawl paths).
2. Do NOT build a history/path-based breadcrumb (Google: "typical user path"; Semrush: path-based not recommended).
3. Primary category selection, server-side Liquid, computed once and used by BOTH visible breadcrumb and JSON-LD:
   a. `collection` from URL if present and not generic
   b. else the non-generic collection with the fewest products (`products_count`, most specific); ties keep Shopify order
   c. else no category (Home › Product)
4. Generic collections skipped (handle match): exact `all`, `frontpage`, `home-page`, `sale`, `new-arrivals`, `new`; contains `best-sell`, `bestsell`, `best-seller`, `christmas`, `xmas`, `deal`, `black-friday`, `cyber`.
5. JSON-LD per Google breadcrumb doc: positions consecutive from 1, names via `| json` (inch marks), last item may keep page URL.
6. Do not edit JSON templates from a stale local copy — remove duplicate breadcrumb sections via Theme Editor instead.

## Constraints
Local theme files only; no Shopify backend changes; no deploy/commit without instruction. Validate with `shopify theme check`; after deploy, Rich Results Test + Search Console Breadcrumbs report.

## References
- https://developers.google.com/search/docs/appearance/structured-data/breadcrumb
- https://www.semrush.com/blog/breadcrumbs-for-websites/
