---
name: electricalsone-theme-architecture
description: Technical architecture reference for the Electricalsone (electricalsone-theme) Shopify theme — Grocee v1.3.0 structure, rendering pipeline, template map, AI-generated blocks, PDP, custom components, tracking, known risks
metadata:
  type: docs
  project: electricalsone-theme
  created: 2026-12-08
  updated: 2026-12-08
---

# Electricalsone — Shopify Theme Architecture Reference

**Store:** electricalsone.co.uk (admin: `admin.shopify.com/store/electricalsoneuk`)
**Theme base:** **Grocee v1.3.0 by Hook Theme** (risingtheme.com) — NOT Dawn, NOT Umino. Uses Dawn-style conventions (`global.js`, `base.css`, `product-form.js`, `window.routes`) but section set is Grocee's.
**Local path:** `shopify_projects/electricalsone-theme/`
**Git repo:** `piranavakanandigitweblanka-lgtm/piranav_aios` (main)
**Deploy:** Shopify CLI / Admin upload — NOT via git push
**Related:** `docs/shopify-projects-dev-knowledge.md` (multi-theme overview), `docs/shopify/ledsone-uk-theme-architecture.md` (different base — Umino)
**Prompt:** `prompts/shopify/shopify-theme-architecture-discovery.md`

---

## 1. Directory structure (counts 2026-12-08)

| Folder | Files | Notes |
|---|---|---|
| `layout/` | 2 | `theme.liquid` (362 lines), `password.liquid` |
| `templates/` | 48 + 7 customers | 31 JSON, 17 legacy `.liquid` (mostly `page.*` and `product.*mczr*`) |
| `sections/` | 87 | No section groups (`*-group.json`) — header/footer are static `{% section %}` calls |
| `snippets/` | 104 | ~45 are `icon-*` SVG snippets |
| `blocks/` | 4 | All **AI-generated theme blocks** (`ai_gen_block_*`) — 3 are live and replace stock sections |
| `assets/` | 138 | 56 JS, 82 CSS |
| `locales/` | 52 | 31 storefront languages + schema files; `en.default.json` |
| `config/` | 2 | `settings_schema.json`, `settings_data.json` (single preset "Default") |

---

## 2. Render pipeline — `layout/theme.liquid`

**`<head>`**
1. Preloaded CSS: `swiper-bundle.min.css`, `localization.css`, `component-list-social.css` (lines 4–6, above `<html>` content)
2. Commented-out Google Ads gtag `AW-16583580616` (L11–19)
3. **Google Tag Manager `GTM-5M9B69L`** (L20–26) — active
4. `render 'meta-tags'` (L78)
5. JS (defer unless noted): `global.js`, `loadMore.js`, `swiper-bundle.min.js` (async), `instafeed.min.js` (async), `custom.js`, `slideshow.js`, `tab-active.js`, `counter-up.js`, `instagram-active.js`; `glightbox.min.js` + `welcome-video.js` only if page contains "glightbox"; `product-variant.js` on all templates **except** product
6. `{{ content_for_header }}` (L106) — Shopify apps, web pixels (Google & YouTube → GA4 G-2J8HTMWT2Q / G-03Z7F2C3X7)
7. Inline `:root` CSS variables from theme settings (fonts, colours, buttons, container width)
8. `base.css` (L215); `component-predictive-search.css` deferred if predictive search on

**`<body>`** (L255+)
```
skip link
render 'quick_view_modal'            (if settings.show_quick_view_button)
section 'announcement-bar'
section 'header'
section 'category-navigation'        ← piranav custom (category bar)
render 'breadcrumbs-navigation'      ← piranav custom, added 2025-12-31
<main> content_for_layout </main>
section 'footer'
section 'email-popup'
window.routes / cartStrings / variantStrings / countdown / shipping JS globals
conditional JS: product-form.js (drawer cart only), faq-collapse.js, wishlist.js, compare.js,
                predictive-search.js, quick_view_modal.js, render 'back-to-top'
section 'wsp-whatsapp'               ← WhatsApp float
GTM noscript (GTM-5M9B69L)
```

**Active global settings:** `cart_type: page` (cart page, not drawer → `product-form.js` not loaded globally), `predictive_search_enabled: true`, quick view / wishlist / compare / back-to-top flags unset (off).

---

## 3. Header

`sections/header.liquid` (1,164 lines) renders: `header-topbar`, `header-design-1…4`, `menu-nav`, `category-menu`, `mobile-offcanvas-menu`, `predictive-search-modal`, `cart-notification`.
Active settings: `header_design: logo__left--menu-center`, `menu: links`, `header_sticky: true`, `category_menu: false`.

---

## 4. Template map (enabled sections in render order; disabled omitted)

| Template | Live sections |
|---|---|
| `index.json` | **AI block Hero (`ai_gen_block_f74df67`)** → `category-grid` → `custom-liquid` (components section, inline CSS) → `auto-product-showcase-pro` → `featured-products-2026` → `just-for-you` |
| `product.json` | `custom-liquid` (spacer) → **`main-product`** → `product-details-tabs` → `custom-liquid` (`render 'faq-ui'`) → **AI block Product recommendations (`ai_gen_block_35248f1`)** → `compare-products` → `apps` (Judge.me review widget) |
| `product.matrix.json` | `main-product-matrix` → `product-recommendations` |
| `product.sonya.json` | `main-product` → `product-recommendations` → `product-details-tabs` → `apps` |
| `product.wall-mounting-bracket.json` | `main-product` → `featured-collection` → `product-details-tabs` → `apps` |
| `collection.json` | **AI block Collection product grid (`ai_gen_block_f11f0ae`)** → `custom-liquid` (collection description) → `custom-liquid` (`render 'faq-ui'`) |
| `collection.all-lighting.json` | Same AI grid → collection description |
| `collection.trade.json` | `main-collection-banner` → `main-collection-product-grid` (stock grid — only template still using it) → `custom-liquid` |
| `cart.json` | `breadcrumbs` → `main-cart-items` → `main-cart-footer` → `featured-collection` |
| `search.json` / `blog.json` / `article.json` / `list-collections.json` | `main-search` / `main-blog` / `main-article` / `main-list-collections` |
| `page.trade.json` | `custom-image` → `breadcrumbs` → `custom-liquid` → `apps` → `category-grid` |

**Disabled but still present:** index has 18 disabled sections (slideshow, pk-deal, pendant-builder, product-tabs ×2, featured-collection ×3, collection-list ×4, custom-image ×2 …). Stock `main-collection-product-grid`, `main-collection-banner`, `main-collection-show` and `breadcrumbs` are disabled on `collection.json`.

**Legacy `.liquid` templates (17):** `page.LED Transformers`, `page.led-transformers18`, `page.transformers2`, `page.transformersss`, `page.junction-box`, `page.metal-holders `, `page.under 2t`, `page.easy-fit-metal-shade 1`, `page.components`, `page.component-2`, `page.cat_master_all`, `page.demo`, `page.FIFTHWEEK_PROMOTION_COLLECTION`, `product.mczr`, `product.mczrmobile`, `product.bak.mczr`, `product.card/compare/custom/wishlist`, `gift_card`. Several have spaces/trailing spaces in names.

---

## 5. AI-generated theme blocks (`blocks/`)

| Block | Name | Lines | Used on | Replaces |
|---|---|---|---|---|
| `ai_gen_block_f74df67` | Hero section | 590 | `index.json` | `slideshow` (disabled) |
| `ai_gen_block_f11f0ae` | Collection product grid | 1,735 | `collection.json`, `collection.all-lighting.json` | `main-collection-product-grid` (disabled) |
| `ai_gen_block_35248f1` | Product recommendations | 1,191 | `product.json` | `product-recommendations` (disabled) |
| `ai_gen_block_613d5e5` | Back button | 232 | not referenced in templates | — |

**Collection grid block behaviour:** loops `{% for product in collection.products %}` with **no `{% paginate %}`** → Shopify returns at most **50 products**; filters are custom client-side `<select>`s over those rendered cards (not Shopify `collection.filters` / `facets.liquid`); each card embeds `data-product-json="{{ product | json }}"` (heavy HTML).

---

## 6. Product page (`sections/main-product.liquid`, 1,939 lines)

Block types: `@app`, `text`, `additinal_field` (sic), `price`, `popup_size_guide`, `popup_text`, `popup_contact_form`, `description`, `inventory`, `countdown`, `custom_liquid`, `collapsible_tab`, `share`, `variant_picker`, `buy_buttons`, `barcode`, `sku`, `vendor`, `type`, `reviews`, `rating`.
Snippets rendered: `product-page-layout-1`, `product-media`, `featured-thumbnails`, `price`, `variant-radios`, `variant-color-swatch`, `product-highlights`, `product-description-tab`, `product-sticky-add-cart`, `social-share`, `text-button-wishlist`, `text-button-compare`, `customize-button.mczr.liquid`, icons.
Contains `piranav` edit markers (also `layout/theme.liquid`, `assets/base.css`). PDP description area work: see memory/closure "Electricalsone Product Page" (2026-06-30).
Matrix variant: `product.matrix.json` → `main-product-matrix` + `snippets/variant-matrix`.

### 6.1 Variant selection logic (traced 2026-12-08)

**Live setting** (`templates/product.json` → `variant_picker`): `picker_type: dropdown`, `show_color_swatch: true`, `color_option_style: image`, `choose_options_name: Color`, `color_option_design: round`.

**Liquid branch** (`main-product.liquid` L326–372):
```
unless product.has_only_default_variant
  if picker_type == 'button'
     show_color_swatch ? render 'variant-color-swatch' (<variant-radios>, image/colour swatches)
                       : render 'variant-radios'
  else  ← LIVE
     <variant-selects> one <select> per option, ALL option values listed
     <script data-variant>  = product.variants | json
     <script data-preorder> = {variant_id: {qty, inventory_policy}}
noscript fallback: single <select name="id">, sold-out variants disabled + "Sold out" label
```
→ Because picker is `dropdown`, the swatch settings (`show_color_swatch`, `color_option_style`, `color_option_design`) have **no effect** on the live PDP.

**JS** `assets/product-variant.js` (loaded by `main-product.liquid` L855; `theme.liquid` loads it only on non-product templates). `VariantSelects` (`variant-radios` extends it) — on `change`:
1. `updateOptions` — read all `<select>` values
2. `updateOptionsParent` — update "Option: value" label
3. `updateMasterId` — find variant in `data-variant` JSON whose options match exactly
4. `toggleAddButton(true)` — disable button while loading
5. `updatePickupAvailability`, `updateContent` (set back-in-stock form URL if variant unavailable)
6. **No matching variant** → button "Unavailable", price hidden
7. **Match** → `updateMedia` (gallery jumps to variant `featured_media`) → `updateURL` (`?variant=ID` via replaceState) → `updateVariantInput` (hidden `name="id"` in product form) → `renderProductInfo`: fetch `product.url?variant=ID&section_id=…` and swap **price, inventory/stock, barcode, SKU, notify-me** HTML
8. Button state: unavailable → "Sold out" (disabled). If inventory tracked: qty ≤ 0 + policy `continue` → "Pre-order" (enabled); qty ≤ 0 + `deny` → "Sold out"; else "Add to cart"

**Observations**
- Dropdown does **not** mark or hide out-of-stock values or invalid combinations — customer only learns after selecting (button → Sold out / Unavailable). Contrast: LEDSone UK hides OOS swatches.
- `data-preorder` exposes every variant's `inventory_quantity` in page source.
- Every change makes one extra section fetch (server render) for price/stock.
- Initial variant on load = `product.selected_or_first_available_variant` (first available in admin order, or `?variant=`). ~20 PDP refs bypass `current_variant`. Sticky ATC `<select>` is not synced to the main selection (pre-existing bug). Full audit for "cheapest variant by default": `evidence/shopify/electricalsone-cheapest-variant-default-audit-2026-12-08.md`.

---

## 7. Custom / non-stock components

| Component | Type | Notes |
|---|---|---|
| `category-navigation` | section | Global category bar under header (piranav) |
| `breadcrumbs-navigation`, `breadcrumb-nav` | snippet | Global breadcrumbs (piranav, 2025-12-31) |
| `featured-products-2026` | section | Homepage featured products |
| `just-for-you` | section | Homepage personalised products (auto-switch, AIOS 2026-07-03) |
| `auto-product-showcase-pro` | section | Homepage showcase |
| `compare-products` | section | PDP comparison table (897 lines) |
| `product-highlights`, `product-description-tab` | snippet | PDP highlights / description tab |
| `Faq-UI` | snippet | FAQ accordion on PDP + collection |
| `pendant-builder`, `smart-home`, `pk-deal`, `Flash-sale`, `amz-style`, `selective-collection-grid` | section | Custom/promo sections — mostly disabled on index |
| `wsp-whatsapp` | section | WhatsApp float (global) |
| `mczr`, `customize-button.mczr`, `cart-script.mczr`, `version.mczr`, `product.mczr*` | snippet/template | MCZR product customizer app |
| `n9_addly_app`, `n9_addly_app2` | snippet | Addly app |

---

## 8. Apps & tracking

| Item | Where |
|---|---|
| GTM `GTM-5M9B69L` | `theme.liquid` head + body noscript (contains GA4 G-03Z7F2C3X7 tag) |
| GA4 G-2J8HTMWT2Q (official, property 433058040) + G-03Z7F2C3X7 | Google & YouTube app web pixel via `content_for_header` |
| Judge.me reviews | `product.json` apps block |
| Google site verification | `theme.liquid` L10 |
Ref: `reports/electricalsone/electricalsone-ga4-revenue-tracking-verification-2026-12-08.md`

---

## 9. Known risks

| # | Risk | Impact | Where |
|---|---|---|---|
| R1 | Collection AI grid has **no pagination** → max 50 products shown per collection | Products beyond 50 invisible on collection pages (UX + SEO internal linking) | `blocks/ai_gen_block_f11f0ae.liquid` |
| R2 | Collection filters are client-side over ≤50 cards, not Shopify facets | Filters incomplete for large collections; no filter URLs | same |
| R3 | `render 'faq-ui'` vs file `snippets/Faq-UI.liquid` (case differs) | Works only if Shopify resolves case-insensitively — verify on live PDP/collection | `templates/product.json`, `templates/collection.json` |
| R4 | 3 core page areas (hero, collection grid, PDP recommendations) depend on AI blocks; stock sections left disabled | Two sources of truth; edits to stock sections have no effect | `blocks/`, templates |
| R5 | 17 legacy `.liquid` templates, some with spaces / duplicates (`transformers2`, `transformersss`, `led-transformers18`) | Confusion over which template is live | `templates/` |
| R6 | `product-variant.js` loads on every non-product page; many scripts load globally | Page weight | `theme.liquid` L102 |
| R7 | GTM container also sends GA4 G-03Z7F2C3X7 in parallel with the app pixel | Verified 2026-12-08: no purchase double-count, but two GA4 sources | `theme.liquid`, GTM |

---

## 10. Where to edit

| Change | File |
|---|---|
| Global head/scripts/tracking | `layout/theme.liquid` |
| Header layout / menu | `sections/header.liquid` + `snippets/header-design-*`, `menu-nav`, `mobile-offcanvas-menu` |
| Category bar / breadcrumbs | `sections/category-navigation.liquid`, `snippets/breadcrumbs-navigation.liquid` |
| Homepage hero | `blocks/ai_gen_block_f74df67.liquid` (not `slideshow`) |
| Collection product grid / filters | `blocks/ai_gen_block_f11f0ae.liquid` (not `main-collection-product-grid`, except trade) |
| PDP main / buy box | `sections/main-product.liquid`, `snippets/product-page-layout-1`, `variant-radios`, `variant-color-swatch` |
| PDP recommendations | `blocks/ai_gen_block_35248f1.liquid` |
| PDP / collection FAQ | `snippets/Faq-UI.liquid` |
| Global styles | `assets/base.css` (+ component CSS) |
| Footer | `sections/footer.liquid` |
