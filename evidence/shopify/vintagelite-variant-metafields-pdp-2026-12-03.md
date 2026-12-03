---
name: vintagelite-variant-metafields-pdp-2026-12-03
description: Evidence for Vintagelite PDP variant metafields implementation — dynamic title (Phase 2 Step 1), variant description drawer (Phase 2 Step 2), and lower PDP description (Phase 2 Step 3). Title and drawer user-reported verified. Lower description locally implemented.
metadata:
  type: evidence
  status: PHASE 2 STEPS 1+2 USER-REPORTED VERIFIED — STEP 3 LOCALLY IMPLEMENTED
  created: 2026-12-03
---

# Evidence — Vintagelite PDP Variant Metafields Implementation

**Date:** 2026-12-03
**Branch:** `feature/vintagelite-variant-metafields`
**Theme path:** `shopify_projects/Vintagelite/`
**Git repo:** standalone at `shopify_projects/Vintagelite/.git`
**Status:** Phase 2 Steps 1 (title) and 2 (drawer) user-reported verified on storefront. Phase 2 Step 3 (lower description) locally implemented, not yet separately verified. Not pushed to separate preview; changes were applied to the active theme. Not committed to git.

---

## What Was Built

### Phase 2, Step 1 — Dynamic Variation Title

**Files changed:**
- `sections/main-product.liquid` — added `display_title` assign with `custom.variation_title | default: product.title`, added `id="ProductTitle-{{ section.id }}"` to title div
- `assets/product-info.js` — added `updateSourceFromDestination('ProductTitle')` after existing update calls

**Behaviour:**
- On variant selection, Dawn fetches the section HTML for the new variant
- `updateSourceFromDestination('ProductTitle')` swaps the title div's innerHTML from the fetched response into the live DOM
- If variant has `custom.variation_title` → shows that value in H1 and H2
- Fallback: shows `product.title`

### Phase 2, Step 2 — Variant Description Drawer

**Files changed:**
- `sections/main-product.liquid` — added hidden `VariantDescriptionContent-{{ section.id }}` div after section.blocks `{%- endfor -%}` (line 664), outside the block loop, inside `product-info`
- `assets/product-info.js` — added `updateSourceFromDestination('VariantDescriptionContent')` after ProductTitle call
- `templates/product.json` — modified `openDrawer()` in `custom_liquid_EddnqA` block to read from hidden source before opening drawer

**Behaviour:**
- On variant selection, `updateSourceFromDestination` keeps the hidden source div fresh with the new variant's description
- When SHOW DESCRIPTION button is clicked, `openDrawer()` reads from the hidden source and writes into `.vie-drawer-body` before the drawer opens
- Fallback order: `custom.variant_description` → `product.metafields.custom.description` → `product.description`

---

## Metafields Confirmed

| Metafield | Type | Scope | Storefront API |
|---|---|---|---|
| `custom.variation_title` | Single line text | Per-variant | Enabled |
| `custom.variant_description` | Rich Text | Per-variant | Enabled |

Black and Chrome test variants both have content saved in both metafields (confirmed in Shopify Admin before implementation).

---

## Code Diff Summary

### sections/main-product.liquid

**Title block (lines 100–108):**
```liquid
{%- assign display_title = product.selected_or_first_available_variant.metafields.custom.variation_title | default: product.title -%}
<div id="ProductTitle-{{ section.id }}" class="product__title" {{ block.shopify_attributes }}>
  <h1>{{ display_title | escape }}</h1>
  <a href="{{ product.url }}" class="product__title">
    <h2 class="h1">{{ display_title | escape }}</h2>
  </a>
</div>
```

**Hidden source element (lines 665–674 — after endfor, outside loop):**
```liquid
{%- assign v = product.selected_or_first_available_variant -%}
<div id="VariantDescriptionContent-{{ section.id }}" style="display:none;" aria-hidden="true">
  {%- if v.metafields.custom.variant_description != blank -%}
    {{ v.metafields.custom.variant_description | metafield_tag }}
  {%- elsif product.metafields.custom.description != blank -%}
    {{ product.metafields.custom.description | metafield_tag }}
  {%- else -%}
    {{ product.description }}
  {%- endif -%}
</div>
```

### assets/product-info.js (lines 194–195)
```javascript
updateSourceFromDestination('ProductTitle');
updateSourceFromDestination('VariantDescriptionContent');
```

### templates/product.json — openDrawer() in custom_liquid_EddnqA
```javascript
function openDrawer() {
    var src = document.querySelector('[id^="VariantDescriptionContent-"]');
    if (src) {
        var body = drawer.querySelector('.vie-drawer-body');
        if (body) body.innerHTML = src.innerHTML;
    }
    drawer.classList.add('vie-drawer-open');
}
```

---

## Validation Results (Local — Code-Level)

| Check | Result |
|---|---|
| JSON parses valid | PASS |
| VariantDescriptionContent ID count in liquid | 1 — PASS |
| Hidden div outside block loop | PASS (line 665, after line 664 endfor) |
| Hidden div inside product-info | PASS |
| 3-tier fallback present | PASS |
| metafield_tag preserved | PASS |
| ProductTitle update intact | PASS |
| closeDrawer() unchanged | PASS |
| vie-description-drawer ID unchanged | PASS |
| FAQ IIFE unchanged | PASS |
| CSS unchanged | PASS |
| JSON-LD still uses product.title | PASS |
| No tracking modification | PASS |
| Git diff — only 3 approved files | PASS |

---

## Git Status

```
Branch: feature/vintagelite-variant-metafields
Modified (uncommitted):
  assets/product-info.js
  sections/main-product.liquid
  templates/product.json
```

**Not pushed. Not published to Shopify.**

---

## User-Reported Storefront Verification (2026-12-03)

**Source:** Completed user guide — `docs/shopify/vintagelite-variant-content-user-guide-2026-12-03.docx`
**Type:** User-reported visual verification. Not automated test output.

| Item | Status |
|---|---|
| Shopify Admin bulk-edit workflow completed | User-reported ✓ |
| Black variant — Variation Title visible on storefront | User-reported ✓ |
| Black variant — description visible on storefront | User-reported ✓ |
| Chrome variant — Variation Title visible on storefront | User-reported ✓ |
| Chrome variant — description visible on storefront | User-reported ✓ |
| Variant switching updates content without page refresh | User-reported ✓ |
| Fallback: no Variation Title → shows `product.title` | Documented in guide ✓ |
| Fallback: no Variant Description → `custom.description` → `product.description` | Documented in guide ✓ |
| Phase 2 Step 3 lower PDP description — separate verification | NOT YET VERIFIED |

---

## User Guide

**File:** `docs/shopify/vintagelite-variant-content-user-guide-2026-12-03.docx`
**SHA256:** `61ac097f2e030b2f05a5843ac956d0a01fdef4f9f5d7b05e7f4495688d297f8d`
**Content:** 8-step Shopify Admin bulk-edit workflow for adding Variation Title and Variant Description metafields to Vintagelite product variants. Includes screenshots, fallback behaviour explanation.

---

## Pending

- Phase 2 Step 3 lower PDP description — separate storefront verification
- Git commit — awaiting Piranav approval

---

## Phase 2, Step 3 — Lower PDP Description (2026-12-03)

**File changed:** `sections/main-product.liquid` only (lines 744–763)

**Root cause identified in investigation:** Lower description div (lines 744–748 original) was outside `</product-info>`. Dawn's `updateSourceFromDestination` uses `this.querySelector()` scoped to `product-info` — it cannot reach elements outside it. The `{%- when 'description' -%}` block in the section.blocks loop was fully commented out and produced no output.

**Fix applied:**

1. Added `id="LowerDescription-{{ section.id }}"` to the lower description div
2. Replaced `{{ product.description }}` with the 3-tier fallback (identical to drawer and hidden source): `custom.variant_description` → `product.metafields.custom.description` → `product.description`
3. Removed stale `{{ block.shopify_attributes }}` reference (artifact — `block` was out of loop scope at this position)
4. Added `<script>` block subscribing to `PUB_SUB_EVENTS.variantChange` via `DOMContentLoaded`

**JavaScript implementation:**

```javascript
document.addEventListener('DOMContentLoaded', function () {
  subscribe(PUB_SUB_EVENTS.variantChange, function (event) {
    if (!event || !event.data || event.data.sectionId !== '{{ section.id }}') return;
    var src  = document.getElementById('VariantDescriptionContent-{{ section.id }}');
    var dest = document.getElementById('LowerDescription-{{ section.id }}');
    if (src && dest) dest.innerHTML = src.innerHTML;
  });
});
```

**Why `DOMContentLoaded`:** `pubsub.js` is loaded `defer` from `<head>`. An inline body script executes before deferred scripts. `DOMContentLoaded` fires after all deferred scripts complete — `subscribe` and `PUB_SUB_EVENTS` are guaranteed available.

**Why `event.data.sectionId !== '{{ section.id }}'` guard:** `variantChange` carries the `sectionId` of the `product-info` element that published it. The guard ensures only the correct section's event updates this element. Prevents cross-section contamination if multiple product sections ever render on one page.

**Why `getElementById` not prefix selector:** Uses exact section-scoped IDs rendered server-side from `{{ section.id }}`. More precise than prefix selectors.

**Timing guarantee:** `updateSourceFromDestination('VariantDescriptionContent')` runs in `handleUpdateProductInfo` → then `publish(variantChange)` fires → subscriber reads already-updated hidden source → writes to lower description. No race condition.
