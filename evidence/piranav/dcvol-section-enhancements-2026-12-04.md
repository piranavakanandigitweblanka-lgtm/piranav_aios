# Evidence: DC Voltage Section Enhancements — 2026-12-04

**Store:** dcvoltage.co.uk
**Session Date:** 2026-12-04
**Worker:** Claude Code (sinrasu)
**Status:** PASS

---

## Task 1 — collection-show.liquid Enhancements

**File:** `shopify_projects/DC VOL/sections/collection-show.liquid`

### What was built

| Enhancement | Detail |
|---|---|
| Header layout redesign | 3-column flex: count pill left · heading centre · View All button right |
| Carousel mode | `enable_carousel` checkbox — horizontal scroll-snap with prev/next circle arrows |
| Auto-rotate | `carousel_autoplay` + `carousel_speed` (2–10s) — pauses on hover/touch, loops |
| Grid column controls | Desktop 2–6, Tablet 1–4, Mobile 1–3 — via CSS custom properties on section wrapper |
| Mobile initial count | Separate `products_to_show_mobile` (1–10) — JS applies on ≤599px viewport |

### Schema settings added
- `enable_carousel` — checkbox
- `carousel_autoplay` — checkbox
- `carousel_speed` — range 2–10s
- `cols_desktop` — range 2–6, default 5
- `cols_tablet` — range 1–4, default 3
- `cols_mobile` — range 1–3, default 2
- `products_to_show_mobile` — range 1–10, default 4
- `button_label` — text (moved to top-right header link)

### CSS technique
Grid columns use `repeat(var(--cp-cols-mobile, 2), 1fr)` driven by inline CSS custom properties. No JS for column layout.

---

## Task 2 — customer-reviews.liquid (New Section)

**File:** `shopify_projects/DC VOL/sections/customer-reviews.liquid` ← NEW

### What was built

| Feature | Detail |
|---|---|
| Grid layout | 3-col desktop, 2-col tablet, 1-col mobile |
| Review block | star rating (1–5), review text, reviewer name, date label |
| Optional image | image_picker — full-width 16:9 at card top, flush bleed via negative margin |
| CTA button | product picker + fallback URL + custom label — outlined pill with arrow |
| Mobile carousel | JS clones cards, 85% width snap, dot indicators, touch-pause |
| Auto-rotate | `mobile_autoplay` + speed 2–8s, loops, pauses on touch, syncs dot on swipe |
| Preset | 6 real reviews from store screenshot pre-loaded |

### Section schema settings
- `heading` — text
- `mobile_carousel` — checkbox (default: true)
- `mobile_autoplay` — checkbox (default: true)
- `mobile_autoplay_speed` — range 2–8s

### Block settings per review
- `image` — image_picker
- `rating` — range 1–5
- `text` — textarea
- `name` — text
- `date` — text
- `cta_product` — product picker
- `cta_url` — url
- `cta_label` — text

---

## Files Changed / Created

| Action | File |
|---|---|
| Modified | `shopify_projects/DC VOL/sections/collection-show.liquid` |
| Created | `shopify_projects/DC VOL/sections/customer-reviews.liquid` |

---

---

## Task 3 — Christmas Badge Global Toggle

**Files:**
- `shopify_projects/DC VOL/blocks/_product-card-gallery.liquid`
- `shopify_projects/DC VOL/config/settings_schema.json`

### What was built

| Change | Detail |
|---|---|
| Toggle added | `settings.enable_xmas_badge` checkbox wraps entire badge block in `_product-card-gallery.liquid` |
| Typo fixed | `"Christmas<br>Deals%"` → `"Christmas<br>Deals"` (stray `%` removed) |
| Schema setting | Added under Badges section in `settings_schema.json` — header "Christmas badge" + checkbox default true |
| Theme editor location | Theme Settings → Badges → Christmas badge → "Show Christmas badge" |

### Behaviour
- **ON** (default): badge shows on products in `christmas-home-lighting-electrical-accessories` collection — same as before
- **OFF**: badge hidden sitewide instantly — no code change, no collection management needed after Christmas

---

## Git Status
Untracked — entire `shopify_projects/DC VOL/` folder is not git-tracked (Shopify CLI push is the deploy path for this theme).

## Deploy Path
Push via Shopify CLI from `shopify_projects/DC VOL/`:
```
shopify theme push --only sections/collection-show.liquid sections/customer-reviews.liquid blocks/_product-card-gallery.liquid config/settings_schema.json
```
