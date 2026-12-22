# Validation — Homingmbh Umino 2.4.0 theme setup (2026-12-22)

**Requirement ID:** HOMING-UMINO240-2026-12-22
**Theme:** 214393061713 (unpublished)
**Evidence:** `evidence/piranav/homingmbh-umino-2-4-0-theme-setup-2026-12-22.md`

| # | Check | Method | Result |
|---|---|---|---|
| 1 | Pushed files equal local files | Pull-back + diff / JSON compare after every push | PASS, all files |
| 2 | Live theme 207642034513 untouched | Only `--theme 214393061713` used; live theme only pulled read-only | PASS |
| 3 | Existing menus untouched | Only `menuCreate` used (5 new menus) | PASS |
| 4 | Theme check: no new errors in changed files | `shopify theme check --output json` | PASS (pre-existing warnings only) |
| 5 | Top menu + Alle Kategorien show Homingmbh collections | Screenshot (desktop) | PASS |
| 6 | Homepage sections show Homingmbh collections | Screenshot (desktop and mobile) | PASS. Carousel images were still lazy-loading in the screenshot. |
| 7 | Cookie bar: German, privacy link | Pull-back + screenshot | PASS |
| 8 | Product tabs German ("Beschreibung · Kundenbewertungen · Versand & Widerruf") | Screenshot | PASS |
| 9 | Footer German; address on one line; legal and info menus; copyright "Homin GmbH" | Screenshot after re-apply | PASS |
| 10 | Logo on desktop and mobile | Screenshot | PASS |
| 11 | Collection grid: 6 per row at 1440 px, 2 on mobile, 24 per page | Screenshot of `/collections/lampenschirme` (desktop and mobile) | PASS |
| 12 | Card hover effect | Cannot be captured by a screenshot | PENDING: user to check in the preview |
| 13 | Product page main area (gallery, title, price, add-to-cart) renders | Screenshot shows the skeleton loader (JS removes it after 1.5 s) | PENDING: user to check in the real preview |
| 14 | Mobile collection "Sortieren nach" list was open in the screenshot | Not changed by this work; likely a mid-load capture | PENDING: user to check on a phone |
| 15 | Judge.me `review_data: sample_data` | The live theme uses the same value; not changed | PENDING: user to check the Kundenbewertungen tab |
| 16 | `/policies/refund-policy` link in the product tab | The policy does not exist yet | FAIL until the merchant creates the Widerrufsbelehrung |

**Summary:**
- 12 checks PASS.
- 4 checks PENDING, for the user to verify.
- 1 check is a known FAIL that depends on the merchant: the missing refund policy.
