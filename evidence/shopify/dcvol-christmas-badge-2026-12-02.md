# Evidence — DC VOL Christmas Deals% Badge

**Date:** 2026-12-02
**Developer:** Piranav
**Task Assigner:** Sajeepan
**Req ID:** DCVOL-BADGE-2026-12-02-001

---

## Task
Add a "Christmas Deals%" badge to product cards for products in the `christmas-home-lighting-electrical-accessories` collection on the DC Voltage Shopify theme (DC VOL).

## Requirement Source
User screenshot showing: pink badge, top-left, text "CYBER DEAL %" → clarified to: red gradient badge, top-right, text "Christmas Deals%", rectangle shape.

Collection URL: https://dcvoltage.co.uk/collections/christmas-home-lighting-electrical-accessories

---

## File Changed
`shopify_projects/DC VOL/blocks/_product-card-gallery.liquid`

## What Was Added

### Liquid — collection check + badge HTML
Placed after `.product-badges` closing `</div>`, before `{% if settings.quick_add %}`:

```liquid
{%- assign is_xmas_collection = false -%}
{%- for col in product.collections -%}
  {%- if col.handle == 'christmas-home-lighting-electrical-accessories' -%}
    {%- assign is_xmas_collection = true -%}
    {%- break -%}
  {%- endif -%}
{%- endfor -%}
{%- if is_xmas_collection -%}
  <div class="xmas-badge">
    <span class="xmas-badge__icon">🎄</span>
    <span class="xmas-badge__text">Christmas<br>Deals%</span>
  </div>
{%- endif -%}
```

### CSS — badge styles
Added inside `{% stylesheet %}`:
- Position: absolute, top-right (10px, 10px)
- Background: red gradient `#c8003a → #e8004a`
- Rectangle with 6px border-radius
- Box shadow for depth
- pointer-events: none

---

## Result
- Badge shows only on products in the christmas collection ✅
- Existing sale/sold-out badges unaffected ✅
- Badge is rectangle shaped ✅
- Position: top-right ✅
- Text: "Christmas Deals%" with 🎄 icon ✅

## GitHub Commit
Not pushed — pending Piranav instruction
