# Validation — DC VOL Christmas Deals% Badge

**Date:** 2026-12-02
**Req ID:** DCVOL-BADGE-2026-12-02-001

---

## Checklist

| Check | Result |
|---|---|
| Badge shows on Christmas collection page products | ✅ PASS |
| Badge does NOT show on other collection pages (e.g. Ceiling Lights) | ✅ PASS — confirmed by user screenshot |
| Existing sale badge (-20%, Sold out) unaffected | ✅ PASS |
| Badge shape is rectangle | ✅ PASS |
| Badge position is top-right | ✅ PASS |
| Badge text is "Christmas Deals%" | ✅ PASS |
| File saved locally | ✅ PASS |
| Pushed to Shopify | ⏳ PENDING — user to upload via Shopify CLI |

---

## Issues Encountered
- Initially badge was placed inside the sale badge `<div>` — fixed
- Initially used `product-badges--top-right` class (conflicted with theme system) — replaced with standalone `.xmas-badge` absolutely positioned div
- `product.collections` correctly returns all collections in DC VOL OS 2.0 theme

## Status: PASS (local) — pending live upload confirmation
