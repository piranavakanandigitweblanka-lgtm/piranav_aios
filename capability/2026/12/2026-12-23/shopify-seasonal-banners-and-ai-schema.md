# Capability: Shopify date-scheduled seasonal banners + AI-search structured data (Umino themes)

**Date:** 2026-12-23
**Project:** Shopify themes (Homingmbh Umino 2.4.0; LEDSone UK Umino 1.6.0 local copy)
**Status:** ACTIVE (Homingmbh on unpublished theme 214393061713; UK files local only)

---

## 1. Seasonal banners section

### What it does
- One homepage section holds many **Season** blocks: New Year, Spring, Summer, Autumn, Halloween, Black Friday, Christmas, Boxing Day, and so on.
- Each season has **1 main banner and up to 3 sub banners**, each with a desktop image, mobile image and link.
- The section shows the season whose date range contains today. When no season matches, it shows a Default block.

### Where it lives
| Store | Section | Snippet |
|---|---|---|
| Homingmbh | `shopify_projects/mega-store/sections/homin-seasonal-banners.liquid` | `snippets/homin-seasonal-banner-content.liquid` |
| LEDSone UK (manual copy) | `shopify_projects/ledsone-uk-theme/sections/ledsone-seasonal-banners.liquid` | `snippets/ledsone-seasonal-banner-content.liquid` |

### How it works
- **Dates:** `MM-DD` repeats every year (wrap-around such as 12-31 → 01-06 works). `YYYY-MM-DD` is a one-off date.
- **Overlap:** the first matching block in editor order wins.
- **Server side:** Liquid pre-selects the season with `'now'`, so there is no flash.
- **Browser side:** JS re-checks with the store time zone (`Europe/Berlin` / `Europe/London`), so cached HTML never shows an old season.
- **Fast loading:** inactive seasons are in `<template>`, so no images download until a season is used.
- **Theme editor:** the "Preview this season" checkbox and `shopify:block:select` switch the season shown.

### How to reuse on another store
1. Copy the 2 files with a store-specific prefix, and update the `render` name inside the section.
2. Change the time zone string in the section JS.
3. Change the preset season names and dates in the schema.
4. Check the theme has `container` / `container-fluid` classes. If not, change the Width option values.

## 2. AI-search structured data (Homingmbh)

### What it does
- Outputs complete JSON-LD so Google (rich results, Merchant listings, AI Overviews), ChatGPT and Perplexity can read the shop.
- **Organization:** logo, address, contact, sameAs.
- **WebSite + SearchAction.**
- **Product**, with:
  - Images, sku/mpn, gtin, condition, seller.
  - Shipping details and merchant return policy.
- **CollectionPage + ItemList.**
- **BreadcrumbList.**
- **FAQPage:** comes from the `custom.faq_schema` metafield through `sections/homin-faq.liquid`.

### Where it lives (`shopify_projects/mega-store/snippets/`)
| Snippet | Rendered from |
|---|---|
| `homin-schema-site.liquid` | `snippets/header.liquid` |
| `homin-product-schema.liquid` | `sections/main-product.liquid` and `sections/main-product-layout-2.liquid` |
| `homin-collection-schema.liquid` | `sections/main-collection-product.liquid` (inside the paginate block) |
| `breadcrumbs.liquid` (BreadcrumbList) | `sections/breadcrumb.liquid` |

### Keep in sync
The constants at the top of `homin-product-schema.liquid` must match Shopify shipping settings and the refund policy:
- Shipping cost and free-shipping threshold.
- Handling and transit days.
- Return days.

### Gotchas
- **No literal `{...}` inside a Liquid string literal.** It fails to parse. Use `capture` instead (see the SearchAction fix).
- **A multi-file `theme push --only` is not atomic.** Push new snippets first, and check the CLI output for errors.
- **Never take availability from translations.** Locale strings must not feed schema.org enum URLs.
