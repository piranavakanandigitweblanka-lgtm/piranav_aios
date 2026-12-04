# Evidence: LEDSone DE — Christmas Badge Collection Toggle — 2026-12-04

**Store:** ledsone.de
**Session Date:** 2026-12-04
**Worker:** Claude Code (sinrasu)
**Status:** PASS (static) — browser validation pending CLI push

---

## Task — Christmas Badge on `weihnachtsbeleuchtung-angebote` Products Only

### What was built

| Change | Detail |
|---|---|
| Collection-based badge | Badge shows only on products belonging to `weihnachtsbeleuchtung-angebote` collection |
| Global on/off toggle | `enable_xmas_badge` checkbox in Theme Settings → Products → Christmas badge |
| CSS positioned | `xmas-deal-badge` — absolute, top-right of product image, red background, white text |
| `javascript:void(0)` fix | Pre-existing invalid href in `content_terms_conditions` fixed to `#` |

### Files changed

| Action | File |
|---|---|
| Modified | `snippets/product-item.liquid` — collection loop + badge inside `bls__product-img` wrapper, after label block |
| Modified | `config/settings_schema.json` — `enable_xmas_badge` checkbox added under Badges section + void(0) fix |
| Modified | `assets/product.css` — `.xmas-deal-badge` CSS added after `.bls__new-label` block |

### Badge logic (product-item.liquid)
```liquid
{%- if settings.enable_xmas_badge -%}
  {%- assign is_xmas = false -%}
  {%- for col in product.collections -%}
    {%- if col.handle == 'weihnachtsbeleuchtung-angebote' -%}
      {%- assign is_xmas = true -%}{%- break -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if is_xmas -%}
    <div class="xmas-deal-badge">🎄 Christmas Deal</div>
  {%- endif -%}
{%- endif -%}
```

### CSS (.xmas-deal-badge)
- `position: absolute; top: 36px; right: 0`
- Red background `#c0392b`, white text
- Positioned below NEU label (top-right) — no overlap with sale/sold-out labels (left side)

### Toggle behaviour
- **ON** (default): badge shows on products in `weihnachtsbeleuchtung-angebote` only
- **OFF**: badge hidden sitewide instantly — no code change needed after Christmas

---

## Deploy Command
```
shopify theme push --only snippets/product-item.liquid config/settings_schema.json assets/product.css
```
Run from `shopify_projects/ledsone_de/`

---

## Sections NOT changed
`custom-collection.liquid`, `new-layout.liquid`, `hvc-products.liquid` — reverted to original after incorrect earlier edits. Final implementation is in `product-item.liquid` only.
