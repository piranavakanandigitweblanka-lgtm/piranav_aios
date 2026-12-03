---
name: vintagelite-variant-metafields-pdp
description: Implement variant-specific title and description display on a Shopify Dawn-based PDP using custom metafields, Dawn's updateSourceFromDestination pattern, and a custom drawer. Reusable for any Dawn theme with variant metafields and a custom_liquid drawer.
metadata:
  type: prompt
  category: shopify
  status: ACTIVE
  created: 2026-12-03
---

## Prompt: Shopify Dawn PDP — Variant Metafields Title + Description Drawer

### Context
Dawn-based Shopify theme with:
- `custom.variation_title` metafield (Single line text, per-variant)
- `custom.variant_description` metafield (Rich Text, per-variant)
- An existing SHOW DESCRIPTION custom drawer embedded as a `custom_liquid` block in `templates/product.json`
- Dawn's pub/sub variant-change system (`product-info.js`, `updateSourceFromDestination`)

### What to Build

**Phase 1 — Variant Title (live update):**
In `sections/main-product.liquid`, inside the `{%- when 'title' -%}` block:
1. Assign `display_title` = `product.selected_or_first_available_variant.metafields.custom.variation_title | default: product.title`
2. Add `id="ProductTitle-{{ section.id }}"` to the title div
3. Use `display_title` for both H1 and H2

In `assets/product-info.js`, inside `handleUpdateProductInfo()`, after existing `updateSourceFromDestination` calls:
```javascript
updateSourceFromDestination('ProductTitle');
```

**Phase 2 — Variant Description (drawer):**
In `sections/main-product.liquid`, after the section.blocks `{%- endfor -%}` and before the product details link (OUTSIDE the block loop, inside `product-info`):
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

In `assets/product-info.js`, add after `ProductTitle` call:
```javascript
updateSourceFromDestination('VariantDescriptionContent');
```

In `templates/product.json`, find the custom_liquid drawer block and modify `openDrawer()`:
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

### Key Technical Constraints
- `updateSourceFromDestination(id)` matches IDs as `${id}-${sectionId}` in fetched HTML and `#${id}-${this.dataset.section}` in live DOM
- The hidden source div must be OUTSIDE the section.blocks loop — placing it inside creates duplicate IDs (one per block)
- `product.selected_or_first_available_variant` resolves correctly in section fetches using `option_values` parameter
- The drawer is moved to `document.body` by its IIFE — the hidden source element stays in `product-info`; `document.querySelector` finds it correctly
- Use `| metafield_tag` for Rich Text metafields — do NOT use `| value` or plain output
- The hidden source is never moved; only the drawer is moved to body

### Files Modified
1. `sections/main-product.liquid`
2. `assets/product-info.js`
3. `templates/product.json`

### Fallback Order (description)
1. `custom.variant_description` (variant-level Rich Text)
2. `product.metafields.custom.description` (product-level Rich Text)
3. `product.description` (standard Shopify field)

### Expected Output
- Variant title updates immediately on variant selection (no page reload)
- SHOW DESCRIPTION drawer always shows the currently selected variant's description when opened
- SEO, JSON-LD, tracking unaffected
- FAQ drawer and all other drawer functionality unaffected
