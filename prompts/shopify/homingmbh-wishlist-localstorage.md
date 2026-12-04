---
name: homingmbh-wishlist-localstorage
description: Build a localStorage wishlist system for Homingmbh Shopify theme. Heart button on product cards toggles wishlist state. Dedicated /pages/wunschliste page reads localStorage, fetches products via /products/{handle}.js, renders homin-card design. No app, no login required.
metadata:
  type: prompt
  category: shopify
  status: ACTIVE
  created: 2026-12-03
---

## Prompt: Homingmbh — localStorage Wishlist + Dedicated Page

### What to Build

**1. `assets/wishlist.js`**
- localStorage key: `homin_wishlist` — array of `{ id, handle }`
- `WishlistManager` object: get, add, remove, has, toggle
- Card mode: on DOMContentLoaded, find all `[data-wishlist-btn]` buttons, set active state from localStorage, attach click toggle
- Page mode: if `#homin-wishlist-grid` exists, read localStorage, fetch each product via `/products/{handle}.js`, render homin-card HTML, inject into grid. Show empty state if list is empty.
- Heart SVG: outline when inactive, filled green when active

**2. Update `snippets/card-product.liquid`**
- Add `data-wishlist-btn` + `data-product-id` + `data-product-handle` attributes to `.homin-card__wishlist` button
- Remove `type="button"` conflicts — keep button functional
- Add `{{ 'wishlist.js' | asset_url | script_tag }}` once (guarded by skip_styles or use defer)

**3. `sections/page-wishlist.liquid`**
- Heading "Meine Wunschliste"
- `<div id="homin-wishlist-grid" class="homin-wishlist-page">` — JS renders cards here
- Empty state: `<p id="homin-wishlist-empty">` — shown by JS if list is empty
- Loads `wishlist.js` deferred
- Schema: name, padding settings

**4. `templates/page.wishlist.json`**
- Points to `page-wishlist` section

### Key Technical Constraints
- `/products/{handle}.js` returns product JSON: title, handle, id, featured_image.src, price, compare_at_price, available, product_type, variants[0].id
- localStorage survives page refresh but not cross-device
- Cards on wishlist page rendered in JS matching `.homin-card` CSS classes exactly
- Remove button on wishlist page cards updates localStorage and re-renders
- No Shopify app required
