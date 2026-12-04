---
name: homingmbh-product-card-redesign
description: Redesign the Homingmbh Dawn-based Shopify product card to match a premium card UI — rounded outer card, inner image box, category+stock header bar, large price with OFF pill, title below price, dark ATC button + wishlist icon button. Applied to snippets/card-product.liquid and assets/component-card.css on the working copy theme only.
metadata:
  type: prompt
  category: shopify
  status: ACTIVE
  created: 2026-12-03
---

## Prompt: Homingmbh — Product Card Premium Redesign

### Context
Homingmbh DE Shopify store. Dawn-based custom theme. Working copy: `Piranav work homingmbh staging`.
Files: `snippets/card-product.liquid`, `assets/component-card.css`.
No changes to live theme.

### Reference Design (from screenshot 2026-12-03)
- Outer card: white background, 16px border-radius, subtle box-shadow, light border
- Top header bar inside card: product type (left) + "· In Stock" green dot + text (right)
- Inner image area: light grey background, 12px radius, product image centered with object-fit: contain
- Info area below image:
  - Price (large bold, left) + "X% OFF" green pill (right) — same row
  - Product title (normal weight, below price)
  - Bottom row: "Add to cart" dark button (full width, cart icon, left) + heart wishlist icon button (small square outline, right)
- No price-note, no delivery text shown in this card style

### What to Build

**`snippets/card-product.liquid`** — full restructure:
1. Add `.homin-card` outer wrapper (replaces Dawn card structure visually)
2. Add `.homin-card__header`: `card_product.type` left, stock status right (green dot if available)
3. `.homin-card__image-box`: inner image container with `object-fit: contain`, link wraps image
4. `.homin-card__price-row`: `{% render 'price' %}` left + save pill right (fix bug — use `card_product` not `product`)
5. `.homin-card__title`: h3 with product title + URL link
6. `.homin-card__actions`: ATC button (single-variant = form submit, multi-variant = link to PDP) + wishlist heart button (placeholder, no backend)

**`assets/component-card.css`** — append new `.homin-card` styles only. Do not modify existing Dawn classes.

### Key Technical Constraints
- `card_product` (not `product`) must be used for all price calculations — `product` is out of scope in this snippet
- Keep `skip_styles` guard at top (CSS deduplication for loops)
- Keep placeholder state (empty card when no product) at bottom of snippet
- Keep quick-add modal elements if `quick_add == 'standard'` is passed
- `card_product.type` = German product type (e.g. "Wandleuchten") — available as string
- Wishlist button is visual only — no app integration

### Files Modified
1. `snippets/card-product.liquid`
2. `assets/component-card.css`

### Expected Output
- All product cards (featured collection, collection grid) show new premium card design
- Category label shows product type in German
- Stock status shows green dot when available
- Save pill shows correct percentage (using card_product)
- ATC button adds to cart (single variant) or links to PDP (multi-variant)
- Live theme untouched
