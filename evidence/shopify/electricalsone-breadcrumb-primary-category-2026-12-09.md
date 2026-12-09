# Evidence — Electricalsone PDP Breadcrumb: Primary Category Fix (2026-12-09)

**Req ID:** ES-BREADCRUMB-2026-12-09-001
**Prompt:** `prompts/shopify/shopify-breadcrumb-primary-category-fix.md`
**Status:** Implemented LOCALLY — not committed, not pushed to Shopify, not live.

## Problem (reproduced by Piranav, screenshots 2026-12-09 09:28–09:30)
| Step | URL | Breadcrumb |
|---|---|---|
| Home | `electricalsone.co.uk` | — |
| Click Lamp Shades | `/collections/lamp-shades` | Home › Lamp Shades ✅ |
| Click product | `/products/retro-barn-light-shades-modern-ceiling-pendant-easy-fit-lampshades` | Home › **Best selling products** › … ❌ |

Root cause: collection grid (`blocks/ai_gen_block_f11f0ae.liquid` L837/882/1110) links to canonical `product.url` → `collection` empty on PDP → `snippets/breadcrumbs-navigation.liquid` fell back to `product.collections.first` (visible breadcrumb AND BreadcrumbList JSON-LD).

## Decision basis
- Google breadcrumb structured data doc: breadcrumbs should "represent a typical user path", multiple trails allowed, last item `item` optional, position 1 = start.
- Semrush (2025-07-30): hierarchy breadcrumbs recommended, path/history-based not recommended; breadcrumbs not a direct ranking factor; keep consistent.
- Rejected: `within: collection` links (duplicate crawl paths, non-canonical internal links); sessionStorage history breadcrumb (path-based, visible ≠ schema).

## Change — `snippets/breadcrumbs-navigation.liquid` only
1. New block (product templates) computing `breadcrumb_collection` once:
   URL collection if not generic → non-generic collection with lowest `products_count` (most specific; ties keep Shopify order) → nil.
   Generic: exact `all, frontpage, home-page, sale, new-arrivals, new`; handle contains `best-sell, bestsell, best-seller, christmas, xmas, deal, black-friday, cyber`.
2. Visible breadcrumb uses `breadcrumb_collection` (old first-collection guess removed).
3. Product JSON-LD uses same `breadcrumb_collection`; names/URLs via `| json` (inch marks safe); positions consecutive (2 → product = 3, else product = 2).
4. Collection and page JSON-LD names switched from `"{{ … | escape }}"` to `{{ … | json }}`.
CRLF line endings preserved (320/320). `shopify theme check`: 0 offenses in file.

## Not changed (manual step)
Duplicate breadcrumb on **cart** and **page.trade** (old `breadcrumbs` section + global snippet). Local JSON templates are stale vs live (live PDP shows Button/colour-swatch picker, local `product.json` says dropdown) → do NOT push template JSON. Hide the `Breadcrumbs` section in Theme Editor on those two templates instead.

## Other observations from screenshots
- Live picker = colour swatches (Button) → confirms local drift; Phase 3b button-picker sync covers it.
- Collection page "Showing 50 of 50 products" → 50-product cap (architecture doc R1) visible live.

## Pending
Push to duplicate theme with `--only snippets/breadcrumbs-navigation.liquid` (+ variant files) → tests B1–B7 → Rich Results Test → publish → Search Console Breadcrumbs report 1–2 weeks.
