# Evidence — LEDSone US Christmas Sale Banner Snippet

**Date:** 2026-12-02
**Developer:** Piranav
**Task assigner:** Sonya

---

## What Was Built

A Shopify Liquid snippet (`xmas-sale-banner.liquid`) for the LEDSone US store that displays a Christmas promotional banner on product pages.

### Logic
- **All products:** Shows Banner 1 — SAVE 15% / XMAS15 / On All Products
- **Bulb collection products only** (`collection.handle == 'bulb'`): Shows a carousel with 2 slides — Banner 1 (XMAS15) + Banner 2 (XMAXBULB, 20% off, $150+ orders). Auto-slides every 6 seconds with dot navigation.

### Design
- Background: Dark Charcoal #121212 with Gold border #C59B27
- Left badge: Gold gradient — SAVE 15% or SAVE 20%
- Center: White serif title + Gold subtitle
- Code box: Dashed gold border
- Copy button: Dark charcoal with clipboard icon → turns gold on copy, resets after 2s
- Mobile: Subtitle hidden, copy button icon-only — stays inline on all screen sizes

---

## Files Created / Modified

| File | Action |
|---|---|
| `shopify_projects/ledsone us/snippets/xmas-sale-banner.liquid` | CREATED |
| `shopify_projects/ledsone us/templates/collection.bulb.json` | Temporarily modified then reverted — no net change |

---

## How to Use

Paste this one line into any **Custom Liquid** block in Shopify Theme Editor on the product template:
```liquid
{% render 'xmas-sale-banner' %}
```

## Deploy Command
```
shopify theme push --only "snippets/xmas-sale-banner.liquid"
```

---

## Bulb Collection Handle Confirmed
URL: `https://ledsone.us/collections/bulb` → handle: `bulb`

---

## Status
Snippet deployed and tested. Mobile carousel working. AIOS closed 2026-12-02.
