# Validation: LEDSone DE — Christmas Badge Collection Toggle — 2026-12-04

**Session Date:** 2026-12-04
**Files:** `snippets/product-item.liquid`, `config/settings_schema.json`, `assets/product.css`
**Result:** PASS (static) — browser validation pending CLI push

---

## Static Checks

| # | Check | Result |
|---|---|---|
| 1 | Badge block placed inside `bls__product-img` wrapper | PASS |
| 2 | `settings.enable_xmas_badge` guard wraps entire badge block | PASS |
| 3 | Collection loop checks `col.handle == 'weihnachtsbeleuchtung-angebote'` | PASS |
| 4 | Loop uses `break` after first match — no unnecessary iterations | PASS |
| 5 | Badge only renders when `is_xmas == true` | PASS |
| 6 | `enable_xmas_badge` checkbox added to `settings_schema.json` under Badges | PASS |
| 7 | Default value is `true` — badge on by default | PASS |
| 8 | `javascript:void(0)` fixed to `#` in `content_terms_conditions` | PASS |
| 9 | `.xmas-deal-badge` CSS — `position: absolute`, `top: 36px`, `right: 0` | PASS |
| 10 | Badge positioned right side — does not overlap left-side sale/sold-out labels | PASS |
| 11 | `enable_sale_label`, `enable_sold_out` unaffected — independent settings | PASS |
| 12 | Sections reverted: `custom-collection.liquid`, `new-layout.liquid`, `hvc-products.liquid` clean | PASS |

---

## Browser Validation (pending push)

| Check | Status |
|---|---|
| Badge appears on `weihnachtsbeleuchtung-angebote` collection products | PENDING |
| Badge does NOT appear on products outside that collection | PENDING |
| Toggle OFF hides badge sitewide | PENDING |
| Sale % badge and sold-out badge unaffected by toggle | PENDING |
| Badge position correct — no overlap with other labels | PENDING |

**Next step:** `shopify theme push --only snippets/product-item.liquid config/settings_schema.json assets/product.css` from `shopify_projects/ledsone_de/`
