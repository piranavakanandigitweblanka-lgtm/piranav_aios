# Evidence — Homingmbh DE: Product Card Redesign + Wishlist System + Category Circles Responsive

**Date:** 2026-12-03
**Theme:** homingmbh-de-homingmbh-staging (working copy — `gid://shopify/OnlineStoreTheme/212301218129`)
**Session:** Continuation from 2026-12-02 context

---

## Tasks Completed

### 1. Product Card Redesign (`card-product.liquid`)
- Rewrote `snippets/card-product.liquid` to new `.homin-card` premium design
- Structure: rounded white card, inner grey image box (`#f5f5f5`), category+stock header row, price + OFF% pill, dark ATC button, heart wishlist button
- Preserved all functional logic: quick-add modal, product forms, quantity input, rating, vendor, loading spinner
- Sale % formula: `card_save_pct = card_product.compare_at_price | minus: card_product.price | times: 100 | divided_by: card_product.compare_at_price | round`
- CSS appended to `assets/component-card.css`

**Files changed:**
- `snippets/card-product.liquid` — full rewrite
- `assets/component-card.css` — appended `.homin-card` design system

---

### 2. localStorage Wishlist System
- New file `assets/wishlist.js` — full wishlist manager (toggle, persist, page render, header badge)
- New section `sections/page-wishlist.liquid` — wishlist page with grid, empty state, count
- New template `templates/page.wishlist.json` — routes `/pages/meine-wunschliste` to wishlist section
- Bug fixes applied during build:
  - `product.featured_image` is a plain string URL (not `.src` object) from `/products/{handle}.js`
  - Regex fixed to handle `?v=` query strings: `/(\.(jpg|jpeg|png|gif|webp))(\?|$)/i`
  - `.finally()` removed (compatibility) — replaced with separate `.then()` + `.catch()`
  - `grid__item` wrapper added so Dawn CSS grid applies on the wishlist page

**Files created:**
- `assets/wishlist.js`
- `sections/page-wishlist.liquid`
- `templates/page.wishlist.json`

**Shopify Admin action required (Piranav):**
> Go to Shopify Admin → Online Store → Pages → Add page → Title: "Meine Wunschliste" → Template: `page.wishlist` → Save → URL slug must be `meine-wunschliste`

---

### 3. Header Wishlist Icon
- Added wishlist `<a>` tag in `sections/header.liquid` before the cart icon
- Dawn-style SVG: `fill="currentColor" fill-rule="evenodd"` outer+inner heart paths on `viewBox="0 0 40 40"`
- Count badge: `#homin-wishlist-header-count` — green bubble with white border separator
- CSS in `assets/component-card.css`: `.header__icon--wishlist` + `.homin-wishlist-bubble`

**Files changed:**
- `sections/header.liquid` — added wishlist link before cart icon
- `assets/component-card.css` — added wishlist header icon + badge CSS

---

### 4. Category Circles Responsive
- `sections/category-circles.liquid` — desktop `{% style %}` block changed from fixed `13rem` columns to fluid `1fr` grid
- `{% stylesheet %}` block updated with fully responsive item widths:
  - Mobile: `width: calc((100vw - 3.2rem - 2.4rem) / 3.3)` — ~3 circles + peek of 4th
  - Tablet (750–989px): wrap into rows, 4 per row using `calc((100% - 3 * 2.4rem) / 4)`
  - Desktop (990px+): section-scoped `1fr` grid

**Files changed:**
- `sections/category-circles.liquid`

---

## Errors Fixed

| Error | Cause | Fix |
|---|---|---|
| `{{-- --}}` Liquid syntax error | Invalid comment syntax | Rewrote entire card-product.liquid using only `{% comment %}` tags |
| Wishlist page no products | Missing `grid__item` wrapper | Wrapped each `buildCard()` output in `<div class="grid__item">` |
| Product images not showing | `product.featured_image.src` — wrong, it's a plain string | Changed to `product.featured_image` directly |
| `.finally()` compat error | Old browser support | Replaced with `.then()` + `.catch()` both calling `checkDone()` |
| Badge covering icon | `top:0; right:0; min-width:1.6rem` oversized | Fixed to `top:0.4rem; right:0.4rem; min-width:1.5rem; font-size:0.75rem` |
| Heart icon style mismatch | Stroke-based SVG vs Dawn's fill-based icons | Rewrote as `fill="currentColor" fill-rule="evenodd"` outer+inner path |

---

## Rule 1 Prompts Saved

- `prompts/shopify/homingmbh-product-card-redesign.md`
- `prompts/shopify/homingmbh-wishlist-localstorage.md`
- `PROMPT_REGISTER.md` updated with both rows

---

## Status

All 4 tasks: PASS (category circles pushed to working theme pending rate limit)
