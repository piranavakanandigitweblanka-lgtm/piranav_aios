# Prompt: LEDSone UK — "Delivery before Christmas" Product Card Message with On/Off Toggle

**Category:** shopify
**Store:** ledsone.co.uk (`ledsone.myshopify.com`)
**Theme:** `shopify_projects/ledsone-uk-theme/` (Umino v1.6.0)
**Files:** `config/settings_schema.json`, `snippets/product-item.liquid`
**Registered:** 2026-12-09
**Status:** ACTIVE
**Related:** `prompts/shopify/dcvol-xmas-badge-toggle.md`, `prompts/shopify/ledsone-de-xmas-badge-collection-toggle.md` (same `enable_xmas_badge` toggle pattern)

---

## Original instruction (Piranav, casual)
> "on this card i would like to [screenshot] the christmas badge also show with on off way"
> Screenshot: product cards with "✔ In stock. Delivery before Christmas***" under the price.

## Prompt

On the LEDSone UK theme product card (`snippets/product-item.liquid` — used by collections, search, recommendations, recently viewed, carousels), the stock line under the price shows "In Stock" / "Some options sold out" / "Out of Stock" (block starting at comment `piranav add stock icon 2026/01/22`).

Add a Christmas delivery message appended to the **"In Stock"** state, so the card reads:
`✔ In Stock. Delivery before Christmas***`

It must be switchable sitewide from the theme editor with no code change.

### Changes required

**1. `config/settings_schema.json`** (file is single-line minified JSON — edit carefully, validate JSON after)
In the `Product` settings group, immediately after the `enable_sold_out` checkbox (Badges header), add:
```json
{"type":"header","content":"Christmas delivery message"},
{"type":"checkbox","id":"enable_xmas_badge","label":"Show Christmas delivery message on product cards","default":true,"info":"Turn OFF after the Christmas delivery cut-off to hide the message sitewide."},
{"type":"text","id":"xmas_delivery_text","label":"Christmas delivery text","default":"Delivery before Christmas***"}
```

**2. `snippets/product-item.liquid`** — inside the existing `.product-stock` block:
- Compute `show_xmas_delivery` only when `settings.enable_xmas_badge` is ON.
- Show the message ONLY when stock is physically present — i.e. the variant (or any variant, when no variant is passed) has `inventory_management == blank` (not tracked) OR `inventory_quantity > 0`. Do NOT rely on `variant.available` alone, because it is also true for 0-stock "continue selling" (oversell) variants — promising Christmas delivery for those would be false.
- Append `<span class="xmas-delivery">. {{ settings.xmas_delivery_text | default: 'Delivery before Christmas***' | escape }}</span>` after "In Stock" in both In Stock branches (variant passed / all variants available).
- Do not change "Some options sold out" or "Out of Stock" states. Do not change sold-out / pre-order badge logic.
- Allow the in-stock span to wrap (`flex-wrap`) so the longer text fits narrow cards.

### Constraints
- Liquid only; no JS / `.min` assets touched (avoids DR-010 min-drift risk).
- Setting id `enable_xmas_badge` kept consistent with DE + DC VOL themes.
- Local edit only → Piranav reviews → upload to a duplicate/working theme via Shopify CLI → preview → publish. Never push straight to live.

### Deploy (after approval)
```
shopify theme push --only config/settings_schema.json --only snippets/product-item.liquid --theme <working-theme-id>
```

### Expected output
- Theme Settings → Product → "Christmas delivery message" checkbox + text field.
- ON: in-stock cards show "✔ In Stock. Delivery before Christmas***". OFF: cards show "✔ In Stock" only.
