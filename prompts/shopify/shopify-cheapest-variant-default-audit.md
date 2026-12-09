# Prompt — Audit: Auto-Select Cheapest Available Variant on PDP Load (READ-ONLY)

**Category:** shopify
**Created:** 2026-12-08 (first used: electricalsone-theme, ES-CHEAPVAR-2026-12-08-001)
**Reusable for:** any Shopify theme under `shopify_projects/<theme>/`
**Mode:** READ-ONLY audit → report → STOP for approval

---

## Prompt (professional form)

Audit my existing Shopify theme (READ-ONLY).

**Core requirement:** automatically select the cheapest available product variant when a customer first opens a product page.

Investigate:
1. Theme architecture for the PDP (templates using the main product section, alternate product templates, quick view).
2. Variant selection logic — how the initial variant is chosen in Liquid (`product.selected_or_first_available_variant`, `product.selected_variant`) and how JS handles option changes.
3. Price rendering — every place the initial price / compare-at / discount % is printed.
4. Inventory availability — stock block, sold-out / pre-order button states, back-in-stock.
5. Add-to-Cart synchronisation — hidden `name="id"` inputs, sticky ATC, product form JS.
6. Side effects — media gallery default, URL `?variant=`, structured data / meta tags, analytics `view_item`, Google Shopping / Ads landing URLs with `?variant=`, product cards / collection "from" price.

Return: relevant files with line refs, current behaviour, conflicts, risks, and a recommended implementation (prefer server-side Liquid, respect explicit `?variant=` URLs, define tie-break and pre-order rules).

**Constraints:** do not modify theme files, Shopify backend data, prices or inventory; do not deploy or commit.

**AIOS:** search existing docs first, extend instead of duplicating, save findings under `evidence/` + update the theme architecture doc, closure, validation, PROMPT_REGISTER. Never expose secrets.

**Output:** concise technical audit report, then STOP and wait for approval before implementation.

---

## Phase 2 — Implementation Plan prompt (added 2026-12-08)

Using the read-only audit findings, prepare a detailed implementation plan (no file changes, no backend data, no deploy, no commit) covering:
1. Auto-select cheapest available variant on initial PDP load (server-side Liquid)
2. Price + discount sync · 3. Dropdown sync · 4. Correct variant image · 5. ATC uses correct variant ID
6. Inventory availability rules · 7. Preserve manual selection · 8. Respect explicit `?variant=`
9. Fix sticky ATC sync · 10. SKU / barcode / stock sync · 11. Sale badges reflect selected variant
12. Investigate Matrix template and Quick View separately

Return: files to modify, proposed changes per file, implementation sequence, risks, test cases, rollback plan. Append to the existing audit evidence file (no duplicate record). STOP for approval.
