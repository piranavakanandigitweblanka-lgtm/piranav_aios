# Evidence — Electricalsone Homepage Duplicate H1 (2026-12-09)

**Req ID:** ES-H1-2026-12-09-001
**Prompt:** `prompts/shopify/shopify-homepage-duplicate-h1-logo-fix.md`
**Status:** Implemented LOCALLY — not committed, not pushed, not live.

## Problem
TinySEO headings panel (Piranav screenshot 2026-12-09 09:56): homepage H1 count = 2.
1. Empty H1: header logo wrapped in `<h1 class="header__heading mb-0">` when `request.page_type == 'index'` (`snippets/header-design-1..4.liquid`).
2. "Professional Lighting Components": hero `blocks/ai_gen_block_f74df67.liquid` L171 (correct H1).

## Change
`snippets/header-design-1.liquid`, `-2`, `-3`, `-4`: `<h1 class="header__heading mb-0">` → `<div class="header__heading mb-0">`, `</h1>` → `</div>` (1 each, with a comment marker). The class is kept; no CSS targets `header__heading` (grep of assets/*.css: 0 hits). The logo alt (`logo.alt | default: shop.name`) is unchanged.

## Validation
- `<h1` count in the header snippets is now 0.
- `shopify theme check`: 0 offenses in the 4 files.
- Pending: TinySEO on the duplicate theme homepage shows H1 = 1; logo looks unchanged on desktop and mobile.

## Noted, not changed
- Empty H2 above the "LED Bulbs" category grid (homepage).
- The cart drawer headings (H2/H3/H6) are in the markup on every page. This is normal Shopify behaviour and low priority.

---

## Part 2 — Collection pages have no H1 (ES-H1-2026-12-09-002)
**Live check** (`/collections/lamp-shades` HTML, 2026-12-09): H1 = 0; H2 = 13, with "Lamp Shades" (the page title) as an H2.
**Cause:** in `templates/collection.json` the original `main-collection-banner` section (which has `<h1 class="collection-hero__title">`) is disabled. The title is rendered by `blocks/ai_gen_block_f11f0ae.liquid` (`show_heading: true`, blank heading, so `collection.title`) as `<h2>`.
**Change:** heading tag is `h1` when `collection` exists and `template contains 'collection'`, otherwise `h2`. The class is kept, so the block CSS (size, weight, colour, margin) still applies. Description H2s are unchanged.
**Theme check:** no new offenses (the same 4 pre-existing ones at L716/L739 and the schema).
**Pending:** TinySEO on a collection page in the duplicate theme should show H1 = 1 (the collection name), with no visual change.
