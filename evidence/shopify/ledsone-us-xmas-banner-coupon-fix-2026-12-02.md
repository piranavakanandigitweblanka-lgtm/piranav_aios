# Evidence — LEDSone US Christmas Banner Coupon Code Fix

**Date:** 2026-12-02
**Developer:** Piranav
**Req ID:** LEDSONE-US-XMAS-2026-12-02-001

---

## Task
Fix typo in Christmas sale coupon code on LEDSone US product page banner.

## File Changed
`shopify_projects/ledsone us/snippets/xmas-sale-banner.liquid`

## What Changed
- Coupon code `XMAS15` → `XMAX15` (corrected typo)
- Updated in: comment block, banner HTML, copy button onclick, aria-label

## Lines Affected
- Line 2 — comment
- Line 3 — comment
- Line 169 — HTML comment
- Line 177 — `.xmas-banner__code-box` text
- Line 178 — `onclick` + `aria-label` on copy button

## Impact
Customers copying the coupon code from the banner now get the correct code `XMAX15` that works at checkout.

## GitHub Commit
Not pushed — pending Piranav instruction
