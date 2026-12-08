---
name: ledsone-uk-theme-architecture
description: Technical architecture reference for the LEDSone UK (ledsone-uk-theme) Shopify theme — Umino v1.6.0 structure, rendering pipeline, templates, custom components, out-of-stock variant logic, known risks
metadata:
  type: docs
  project: ledsone-uk-theme
  created: 2026-12-08
  updated: 2026-12-08
---

# LEDSone UK — Shopify Theme Architecture Reference

**Store:** ledsone.co.uk (`ledsone.myshopify.com`)
**Theme base:** Umino v1.6.0 by Blueskytechco (ThemeForest) — section-based, NOT Dawn
**Local path:** `shopify_projects/ledsone-uk-theme/`
**Git repo:** `piranavakanandigitweblanka-lgtm/piranav_aios` (main branch)
**Deploy method:** Shopify CLI — NOT via git push
**Related:** `docs/shopify-projects-dev-knowledge.md` (multi-theme overview), `docs/shopify/ledsone-de-theme-architecture.md` (DE sibling, same Umino base)

---

## Directory Structure (counts as of 2026-12-08)

| Folder | Files | Notes |
|---|---|---|
| `layout/` | 2 | `theme.liquid` (299 lines), `password.liquid` |
| `templates/` | 314 | 217 page, 44 collection, 30 product, 7 customers, 7 article, 4 search, misc |
| `sections/` | 138 | Umino stock + LEDSone custom |
| `snippets/` | 91 | Header, footer, product card, schema, popups |
| `assets/` | 113 | JS/CSS — most have a `.min` twin |
| `blocks/` | 3 | `MainFaq` + 2 AI-generated blocks |
| `locales/` | 8 | en (default), de, fr, es, nl, pl |
| `config/` | 3 | `settings_schema.json`, `settings_data.json`, `markets.json` |

**No section groups** — no `header-group.json` / `footer-group.json`. Header and footer are hardcoded via snippets.

---

## Rendering Pipeline — `layout/theme.liquid`

```
<head>
  meta-tags → head-assets (critical / bootstrap-grid / utilities / vendor / reset / base — all .min.css)
  content_for_header → gsf-conversion-pixels → structured-data-organization → seo-noindex
<body>
  scroll-progress → umino-home
  section 'announcement'
  render 'header'        → section 'top-bar', section 'horizontal-menu', logo, top-search,
                           my-account, recently-viewed, wishlist, minicart, country/language-switcher
  {{ content_for_layout }}
  section 'order-tracking'
  render 'footer-layout' → section 'footer-1' OR 'footer-2' (settings.footer_layout)
  section 'mobile-stickybar', section 'custom-colors'
  fake-order, content-bottom, before-you-leave
  scripts-tag            → swiper, easydlg, fslightbox, theme.min.js
                           + main-product.min.js (product templates)
                           + collection.min.js (collection templates)
  third-party-scripts.js, homepage-tracker(.pk).js, whatsapp-float
```

Edit header → `snippets/header.liquid`. Edit footer → `sections/footer-1.liquid` / `footer-2.liquid`.

---

## Key Templates

| Template | Sections (in order) |
|---|---|
| `index.json` | banner-gallery, category-grid, collection-list, product-super-deal, product-collection-showcase, wholesale-trendy-discovery, ld-reviews, bulkheadblackfridaydeals, responsive-banner, Judge.me carousels |
| `product.json` | ss-feature-1, breadcrumb, **main-product**, frequently-bought-together, product-sidebar, product-information-tabs, daily-promotion, compare-products, product-super-deal ×2, compare-products-sku-rotate, custom-liquid, Essential Upsell app, product-recommendations, products-recently-viewed, related-products-app, products-carousel, product-reviews |
| `collection.json` | main-collection-heading, collection-list, spacing, **main-collection-product**, custom-text, banner-image, custom-liquid ×3, custom-html |

- 29 alternate product templates (chandelier, wall-light, lamp-holder, b2b, matrix, layout-2, context.gb/europe/international, test…). `product.mczr.liquid` / `product.mczrmobile.liquid` = MCZR configurator.
- 43 alternate collection templates (one per category).
- **Pages:** 141 are `.liquid` **Google Shopping XML feeds** (`{%- layout none -%}<rss xmlns:g=...>` looping a collection) — feed Google Ads / Merchant Center. **Do not break.** 50 are normal JSON pages (contact, trade, discounts, about, FAQ, wishlist, compare).
- `search.compare`, `search.wishlist`, `search.rv-products` — Umino trick for compare / wishlist / recently-viewed pages.

---

## LEDSone Custom Components

| Type | Files |
|---|---|
| Sections | `ld-reviews`, `bulkheadblackfridaydeals`, `piranav-promo`, `halloween-collection`, `product-faq-metafield`, `product-offer-cards`, `wholesale-trendy-discovery`, `special-deals-section`, `square-promo-grid`, `variation-split`, `main-product-b2b`, `main-product-matrix` |
| SEO snippets | `meta-tags`, `seo-noindex`, `structured-data-organization`, `collection-breadcrumb-schema`, `collection-itemlist-schema`, `article-schema`, `breadcrumbs` |
| Marketing snippets | `pk-discount-banner`, `offerbaner`, `whatsapp-float`, `amazon-reviews`, `gsf-conversion-pixels`, `offerpop` / `pendantoffpop` (commented out) |
| Assets | `homepage-tracker.js`, `homepage-tracker-pk.js`, `predictive-search-redesign.css`, `ld-reviews.css` |

---

## Out-of-Stock Variant Logic (traced 2026-12-08)

| Layer | File | Behaviour |
|---|---|---|
| Liquid (page load) | `sections/main-product.liquid:117` + `376–620` (also `main-product-layout-2:115`, `product-quickview:35`, `product-single:93`) | `variants_available_arr = product.variants \| map: 'available'`; per option value, `option_disabled` = no in-stock variant matching earlier selected options → adds `disabled` class to `.bls__option-swatch` |
| JS (LIVE) | `assets/main-product.min.js` → `updateVariantStatuses()` / `setAvailability()` | On swatch change: filters variants by selected option1; for rows 2+, allowed values = in-stock variants matching the row above; toggles `disabled`. **Option-1 row never rechecked client-side.** |
| JS (NOT LOADED) | `assets/main-product.js:654` `updateVariantAvailability()` | Custom stricter version (checks all other options) — dead code; `snippets/scripts-tag.liquid:28` loads `.min.js` only |
| CSS | `assets/product.css:1715` | **Since 2026-12-08:** `.bls__option-swatch.disabled { opacity:0.4; text-decoration:line-through; }` (previously `display:none !important` + global `select option:disabled { display:none }`) |
| Collection cards | `sections/variation-split.liquid:413` | Hides whole OOS variant cards on `collection.varation-wise` — separate concern |

**Normalization backlog:** single snippet using `value.available`; one JS source (fix `main-product.js` → regenerate min); scope CSS to `variant-selects`; hide only values with zero stock across all variants, grey combination-unavailable ones.

---

## Known Risks

1. **`.min` vs source drift** — site loads `base.min.css`, `theme.min.js`, `main-product.min.js`, `collection.min.js`. Editing the non-min file alone has no live effect. See `duplicate-risk/README.md` DR-010.
2. **Fake social proof settings** — "Fake order" popup and "Fake Sold Product" in quickview exist as theme settings. Verify status — trust/compliance risk.
3. **Filenames with spaces / trailing spaces** — `snippets/pk-description .liquid` and several page feed templates.
4. **Test templates** — `product.test`, `product.piranav-test`, `page.test_catalog`, etc.
