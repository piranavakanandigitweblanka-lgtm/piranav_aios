# Validation: DC Voltage Section Enhancements — 2026-12-04

**Session Date:** 2026-12-04
**Files:** `collection-show.liquid`, `customer-reviews.liquid`
**Result:** PASS (static) — browser validation pending Shopify CLI push

---

## collection-show.liquid — Static Checks

| # | Check | Result |
|---|---|---|
| 1 | Header has 3 divs: `header-left`, `header-center`, `header-right` | PASS |
| 2 | `cp-section__count` renders `total` from `collection.products.size` | PASS |
| 3 | `cp-header-btn` links to `collection.url` — not a `<button>` tag | PASS |
| 4 | `enable_carousel` checkbox in schema, default false | PASS |
| 5 | Carousel uses `scroll-snap-type: x mandatory` and `overflow-x: auto` | PASS |
| 6 | Prev/next arrows use `section.id` for unique IDs | PASS |
| 7 | `carousel_autoplay` data attribute passed to JS via `data-autoplay` | PASS |
| 8 | `carousel_speed` passed as `data-autoplay-speed`, multiplied ×1000 in JS | PASS |
| 9 | CSS custom props `--cp-cols-desktop/tablet/mobile` set on section wrapper | PASS |
| 10 | Media queries use `var(--cp-cols-mobile, 2)` fallback | PASS |
| 11 | `products_to_show_mobile` passed as `data-initial-mobile` | PASS |
| 12 | JS `isMobile()` checks `window.innerWidth <= 599` | PASS |
| 13 | Resize listener debounced at 150ms | PASS |
| 14 | Schema has `"Grid mode settings"` header grouping column + initial count settings | PASS |
| 15 | Multiple instances safe — all IDs use `section.id` suffix | PASS |

---

## customer-reviews.liquid — Static Checks

| # | Check | Result |
|---|---|---|
| 1 | Section file created at correct path | PASS |
| 2 | `image_picker` block setting renders with negative margin bleed `-20px -20px 14px` | PASS |
| 3 | Image only renders if `block.settings.image != blank` | PASS |
| 4 | Stars loop `(1..5)` adds `.cr-star--empty` class when `i > stars` | PASS |
| 5 | CTA: product URL takes priority over custom URL via Liquid `\| default:` chain | PASS |
| 6 | CTA block only renders if `cta_product != blank or cta_url != blank` | PASS |
| 7 | Mobile carousel JS clones `.cr-card` nodes — does not move/delete originals | PASS |
| 8 | Grid hidden (`display:none`) on mobile when carousel active | PASS |
| 9 | Dot indicators created per card, `is-active` class tracks position | PASS |
| 10 | Touch end syncs active dot after 300ms (scroll settles) | PASS |
| 11 | Resize teardown restores `grid.style.display = ''` above 599px | PASS |
| 12 | Preset has 6 blocks matching screenshot reviews | PASS |
| 13 | Max blocks set to 12 in schema | PASS |
| 14 | `mobile_carousel`, `mobile_autoplay`, `mobile_autoplay_speed` all in schema | PASS |

---

## Christmas Badge Toggle — Static Checks

| # | Check | Result |
|---|---|---|
| 1 | `settings.enable_xmas_badge` guard wraps entire badge block | PASS |
| 2 | Inner collection loop logic unchanged | PASS |
| 3 | Typo `Deals%` fixed to `Deals` | PASS |
| 4 | `enable_xmas_badge` checkbox added to `settings_schema.json` under Badges section | PASS |
| 5 | Default value is `true` — badge on by default | PASS |
| 6 | Info text tells merchant to turn OFF after Christmas | PASS |

---

## Browser Validation (pending push)

| Check | Status |
|---|---|
| collection-show: carousel arrows appear/hide correctly | PENDING |
| collection-show: auto-rotate advances and loops | PENDING |
| collection-show: mobile shows correct initial count | PENDING |
| customer-reviews: 3-col grid on desktop | PENDING |
| customer-reviews: mobile carousel swipeable with dots | PENDING |
| customer-reviews: auto-rotate pauses on touch | PENDING |
| customer-reviews: CTA button links to correct product | PENDING |
| customer-reviews: card with image renders flush | PENDING |

**Next step:** `shopify theme push --only sections/collection-show.liquid sections/customer-reviews.liquid` from `shopify_projects/DC VOL/` → browser test on dcvoltage.co.uk draft theme.
