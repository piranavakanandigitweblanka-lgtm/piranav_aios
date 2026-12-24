# Evidence — FR Promo Banner: add `plafonniers` (PLAFOND10, min 3) — 2026-12-24

**Requirement ID:** FR-PROMO-PLAFOND-2026-12-24-001
**Store:** ledsone.fr (`jedsz8-km.myshopify.com`; also referenced as `ledsone-fra.myshopify.com`)
**File:** `shopify_projects/ledsone-fr-theme/snippets/pk-discount-banner.liquid` (rendered by `sections/main-product.liquid` line 372)
**Prompt:** `prompts/implementation/shopify-promo-banner-config-add.md` (variant section "Threshold Different From the Snippet Default" added 2026-12-24, before the edit)
**Status:** OPEN — local edit done, NOT pushed to Shopify

## Brief (from Piranav)
Add collection https://ledsone.fr/collections/plafonniers to the PK discount banner.

Shopify discount (Admin screenshot 2026-12-24):
| Field | Value |
|---|---|
| Code | PLAFOND10 (Active) |
| Type | Amount off products — 10% |
| Applies to | Collection "Plafonniers" (54 products) |
| Minimum | **3 items** |
| Combine | Cannot combine |
| Active | from 2026-12-24 until 2027-06-30 |

## Existing CONFIG (before)
| Handle | Label | Code | Threshold |
|---|---|---|---|
| lumiere-daraignee | 2 suspensions araignée | SPIDER10 | 2 |
| applique-murale | 2 appliques murales | LUMIÈRE10 | 2 |
| lampes-suspendues | 2 lampes suspendues | PLIGHT10 | 2 |
| abat-jour | 2 abat-jour | ABAT10 | 2 |

Duplicate check: `plafonniers` not present — CLEAN. Code conflict check: `PLAFOND10` not used elsewhere — CLEAN.

## Problem found
The snippet hard-coded the unlock at quantity 2, but PLAFOND10 needs 3. Adding the entry alone would show the code at qty 2, which fails at checkout.

## Change (local, 9 insertions / 3 deletions)
| Line area | Change |
|---|---|
| Lock message span | added `id="pl-lock-text"` |
| CONFIG | `'abat-jour'` gets trailing comma; new `'plafonniers': { label: '3 plafonniers', code: 'PLAFOND10', min: 3 }` |
| After code is set | `var minQty = matched.min \|\| 2;` + lock text set from `minQty` |
| `checkQuantity()` | `qty >= 2` → `qty >= minQty` |

Existing entries unchanged; they have no `min`, so they keep threshold 2.

Note: if a product is in `plafonniers` and another CONFIG collection, `plafonniers` wins (last match in the forEach).

## Blocker
Shopify CLI 4.8.5 has no access to the FR store:
- `ledsone-fr.myshopify.com` → 404
- `jedsz8-km.myshopify.com` / `ledsone-fra.myshopify.com` → "you don't have access to this dev store"

The local theme copy is from commit 54712ba (2026-09-07), which is stale. The live snippet must be pulled before pushing, so recent theme-editor edits aren't overwritten.

## Next step
1. Piranav re-logs in to the CLI with the FR account (`shopify auth logout`, then `shopify theme list --store jedsz8-km.myshopify.com`) OR pastes the live snippet.
2. Pull the live `snippets/pk-discount-banner.liquid`, apply the same change, and diff.
3. Piranav says "go" → push with `--only snippets/pk-discount-banner.liquid` → pull back and verify.
4. Browser test: a plafonniers product (qty 1–2 locked, qty 3 shows PLAFOND10) and an abat-jour product (qty 2 still unlocks).
