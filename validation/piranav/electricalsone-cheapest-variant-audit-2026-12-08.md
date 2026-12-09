# Validation — Electricalsone Cheapest-Variant Default Audit (2026-12-08)

**Req ID:** ES-CHEAPVAR-2026-12-08-001

| # | Check | Result |
|---|---|---|
| 1 | Prompt saved before audit (`prompts/shopify/shopify-cheapest-variant-default-audit.md`) | PASS |
| 2 | AIOS searched for existing cheapest-variant docs — none (only generic CRO docs) | PASS |
| 3 | All initial-variant refs found via grep across main-product, snippets, quick view, matrix | PASS |
| 4 | Price, inventory, ATC, sticky ATC, media, JSON-LD, OG tags traced | PASS |
| 5 | JS on-load behaviour checked (`product-variant.js` no init; `product-sticky-cart.js` init bug) | PASS |
| 6 | No theme files modified (`git status shopify_projects/electricalsone-theme` clean) | PASS |
| 7 | No Shopify backend data / prices / inventory touched; no deploy; no commit | PASS |
| 8 | Phase 2 plan covers all 12 requested corrections (mapped per item) | PASS |
| 9 | Plan appended to existing evidence file — no duplicate record | PASS |
| 10 | Plan includes files, per-file changes, sequence, risks, tests, rollback | PASS |
| 11 | Implementation in local theme (6 files) | PASS |
| 12 | `node --check product-variant.js` | PASS |
| 13 | `shopify theme check` — 0 new offenses (25 pre-existing unchanged) | PASS |
| 14 | No direct `selected_or_first_available_variant` left in main-product except fallback; no `option.selected_value` | PASS |
| 14b | Button-type pickers (radios + colour swatch) checked state follows `current_variant`; 0 new theme-check offenses | PASS |
| 15 | Browser tests T1–T16 on unpublished theme (+ T17: switch picker to Button in duplicate theme, repeat T1–T3) | PENDING |
| 16 | Live-vs-local drift check before push (local synced 2026-10-05) | PENDING |

**Summary:** 15 PASS · 2 PENDING (browser tests, drift check)
