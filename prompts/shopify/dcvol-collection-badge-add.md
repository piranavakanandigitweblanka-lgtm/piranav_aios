---
name: dcvol-collection-badge-add
description: Add a custom styled badge to product cards for products belonging to a specific Shopify collection, without affecting existing sale/sold-out badges
metadata:
  type: prompt
---

# Prompt: Add Collection-Specific Product Badge — DC VOL Shopify Theme

## Task
Add a visually styled badge to product cards that appears only on products belonging to a specific collection. The badge must be independent of the existing sale/sold-out badge system.

## Files to Edit
- `shopify_projects/DC VOL/blocks/_product-card-gallery.liquid`

## Where to Add (Liquid)
Inside `{% capture children %}`, after the closing `</div>` of the `.product-badges` block and before `{% if settings.quick_add %}`:

```liquid
{%- assign is_xmas_collection = false -%}
{%- for col in product.collections -%}
  {%- if col.handle == 'YOUR-COLLECTION-HANDLE' -%}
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

## CSS to Add (inside `{% stylesheet %}`)
```css
.xmas-badge {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 10;
  display: flex;
  align-items: center;
  gap: 4px;
  background: linear-gradient(135deg, #c8003a, #e8004a);
  color: #ffffff;
  padding: 5px 9px;
  border-radius: 6px;
  font-size: 10px;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  box-shadow: 0 2px 6px rgba(200, 0, 58, 0.45);
  pointer-events: none;
}
.xmas-badge__icon { font-size: 12px; line-height: 1; }
.xmas-badge__text { text-align: left; }
```

## Key Technical Notes
- `product.collections` returns all collections the product belongs to — works correctly in DC VOL OS 2.0 theme
- Badge is absolutely positioned independently — does NOT interfere with the `.product-badges` system
- `pointer-events: none` prevents the badge from blocking click events on the product card
- Position: top-right (`top: 10px; right: 10px`)

## Expected Output
A red gradient rectangle badge with Christmas tree emoji and "Christmas Deals%" text in the top-right corner of product images, visible only on products in the target collection.
