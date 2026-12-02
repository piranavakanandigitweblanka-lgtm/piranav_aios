# Validation — LEDSone US Christmas Sale Banner Snippet

**Date:** 2026-12-02
**File validated:** `shopify_projects/ledsone us/snippets/xmas-sale-banner.liquid`

---

## Checklist

| # | Check | Result |
|---|---|---|
| 1 | Snippet file exists at correct path | PASS |
| 2 | Liquid collection loop checks handle `bulb` | PASS |
| 3 | Non-bulb product: only Banner 1 (XMAS15) renders | PASS |
| 4 | Bulb product: carousel with 2 slides renders | PASS |
| 5 | Auto-slides every 6 seconds | PASS |
| 6 | Dot navigation works (click to switch slide) | PASS |
| 7 | Copy button copies correct code (XMAS15 / XMAXBULB) | PASS |
| 8 | Copy button feedback: turns gold, resets after 2s | PASS |
| 9 | Desktop layout: all elements inline in one row | PASS |
| 10 | Mobile layout: subtitle hidden, icon-only copy btn, stays inline | PASS — confirmed by Piranav screenshot test |
| 11 | No JSON template files modified | PASS |
| 12 | Render call: `{% render 'xmas-sale-banner' %}` works in Custom Liquid | PASS |
| 13 | CSS scoped to `.xmas-banner` prefix — no theme conflicts | PASS |

---

## Issues Found and Fixed

| Issue | Fix |
|---|---|
| Mobile: elements stacking vertically | Removed `flex-wrap: wrap`, added mobile-specific smaller sizing |
| Mobile: copy button clipped off screen | Hid "COPY CODE" text on mobile, icon only |
| Two banners stacked for bulb products | Replaced with single carousel/slider with dot navigation |

---

## Result: PASS
