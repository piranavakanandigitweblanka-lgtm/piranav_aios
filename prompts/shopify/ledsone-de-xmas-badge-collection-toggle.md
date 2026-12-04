# Prompt: LEDSone DE — Christmas Badge Collection-Based Global Toggle

**Category:** shopify
**Store:** ledsone.de
**Files:** `config/settings_schema.json`, `sections/custom-collection.liquid`, `sections/new-layout.liquid`, `sections/hvc-products.liquid`
**Registered:** 2026-12-04
**Status:** ACTIVE

---

## Prompt

The LEDSone DE theme has a Christmas badge (`deal-badge`) on product cards in 3 sections. Currently the badge is section-level — it shows on ALL products in the section when `show_badge` is ON, with no collection filter and no global off-switch.

Add a global toggle that:
1. Shows the badge only on products belonging to collection `weihnachtsbeleuchtung-angebote`
2. Can be turned off sitewide from one place in Theme Settings after Christmas

### Changes required

**1. `config/settings_schema.json`**
Add after the last existing badge setting (after `enable_sold_out` / `product_label_sale_type` block), still inside the Product Badges section:
```json
{
  "type": "header",
  "content": "Christmas badge"
},
{
  "type": "checkbox",
  "id": "enable_xmas_badge",
  "label": "Show Christmas badge",
  "default": true,
  "info": "Turn OFF after Christmas to hide badge sitewide."
}
```

**2. `sections/custom-collection.liquid`, `sections/new-layout.liquid`, `sections/hvc-products.liquid`**
Replace existing `{% if section.settings.show_badge %}...<span class="deal-badge">...{% endif %}` with:
```liquid
{%- if settings.enable_xmas_badge -%}
  {%- assign is_xmas = false -%}
  {%- for col in product.collections -%}
    {%- if col.handle == 'weihnachtsbeleuchtung-angebote' -%}
      {%- assign is_xmas = true -%}{%- break -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if is_xmas -%}
    <span class="deal-badge">🎄 Christmas Deal</span>
  {%- endif -%}
{%- endif -%}
```

### Notes
- Existing `show_badge` and `badge_text` section settings are left untouched — no regression on other section behaviour
- `enable_sale_label`, `enable_sold_out` are unaffected — independent settings
- Collection handle: `weihnachtsbeleuchtung-angebote`
- Theme editor location: Theme Settings → Products → Christmas badge

### Deploy
```
shopify theme push --only config/settings_schema.json sections/custom-collection.liquid sections/new-layout.liquid sections/hvc-products.liquid
```
