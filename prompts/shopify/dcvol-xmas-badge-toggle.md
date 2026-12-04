# Prompt: DC Voltage — Christmas Badge On/Off Toggle

**Category:** shopify
**Store:** dcvoltage.co.uk
**Files:** `blocks/_product-card-gallery.liquid`, `config/settings_schema.json`
**Registered:** 2026-12-04
**Status:** ACTIVE

---

## Prompt

The DC Voltage theme has a Christmas badge on product cards that shows when a product belongs to the collection `christmas-home-lighting-electrical-accessories`. The badge is hardcoded — it always shows when the collection condition is met, with no way to turn it off without a code change.

Add a global on/off toggle so the badge can be disabled sitewide from the theme editor when Christmas ends.

### Changes required

**1. `blocks/_product-card-gallery.liquid`**
Wrap the existing Christmas badge block in a `settings.enable_xmas_badge` guard:
```liquid
{%- if settings.enable_xmas_badge -%}
  {%- assign is_xmas_collection = false -%}
  {%- for col in product.collections -%}
    {%- if col.handle == 'christmas-home-lighting-electrical-accessories' -%}
      {%- assign is_xmas_collection = true -%}
      {%- break -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if is_xmas_collection -%}
    <div class="xmas-badge">...</div>
  {%- endif -%}
{%- endif -%}
```
Also fix typo: `"Christmas<br>Deals%"` → `"Christmas<br>Deals"`

**2. `config/settings_schema.json`**
Add under the existing Badges section (after `badge_text_transform`):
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
  "info": "Turn OFF after Christmas to hide badge sitewide without any code change."
}
```

### Location in theme editor
Theme Settings → Badges → Christmas badge → "Show Christmas badge" checkbox

### Deploy
```
shopify theme push --only blocks/_product-card-gallery.liquid config/settings_schema.json
```
