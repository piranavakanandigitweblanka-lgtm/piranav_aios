# Evidence — Homingmbh Umino 2.4.0: go-live hardening, seasonal banners, AI-search schema (2026-12-23)

**Requirement ID:** HOMING-UMINO240-2026-12-23-B
**Store:** homingmbh.myshopify.com
**Theme:** `mega-store-fixed-umino-2-4-0` (214393061713, UNPUBLISHED). The live theme `homingmbh staging` (207642034513) was not touched.
**Local copy:** `shopify_projects/mega-store/`
**Prompt:** `prompts/shopify/homingmbh-umino-2-4-0-theme-setup.md`. These sections were appended before each task (Rule 1):
- M4
- Seasonal banners
- UK reuse
- Pre-publish fixes
- AI-search schema

Continues `evidence/piranav/homingmbh-umino-2-4-0-theme-setup-2026-12-22.md` and the HOMING-UMINO240-2026-12-23 closure row.

---

## 1. Gap fix M4: breadcrumb + BreadcrumbList JSON-LD (commit f9fb1f2)

File changed: `snippets/breadcrumbs.liquid`.

- **Fallback category on product pages.** When a product is opened without `/collections/x/` in the URL, the breadcrumb now shows the product's most specific collection: the one with the lowest `all_products_count`, skipping `frontpage` and `all`.
- **BreadcrumbList JSON-LD.** It mirrors the visible trail on page, product, collection, blog and article templates, using absolute URLs.
- **Screenshot (mobile):** `/products/viktorianische-garten-mastleuchte-ip55-e27-wasserdicht` shows "Startseite / Außenleuchten / …".

## 2. FAQ product inventory (read-only)

**15 active products** have `custom.faq_schema` (442 products scanned):
- **Wandleuchten (1):** ~1009.
- **Außenleuchten (2):** ~1003, ~1004.
- **Steampunk/Rohr (1):** the 5-flammig Rohr pendant.
- **Netzteile (4):** ~1005 to ~1008.
- **Lampenschirme (7):** ~1013 to ~1019.

No collection has a FAQ yet.

## 3. Seasonal banners section (commit 577719f)

**New files:**
- `sections/homin-seasonal-banners.liquid`
- `snippets/homin-seasonal-banner-content.liquid`

**Season blocks:**
- Each Season block has:
  - Start and end dates: `MM-DD` repeats yearly (wrap-around allowed); `YYYY-MM-DD` is a one-off date.
  - 1 main banner: desktop and mobile image, link, alt text, optional heading, text and button.
  - Up to 3 sub banners.
- One Default block (max 1) is the fallback.
- If seasons overlap, the first matching block in editor order wins.

**Scheduling:**
- Liquid pre-selects the season with `'now'`.
- JS re-checks using `Europe/Berlin`, so cached pages never show an old season.
- Inactive seasons sit in `<template>`, so their images are not downloaded.
- In the theme editor, the block's preview checkbox and `shopify:block:select` switch the season shown.

**Homepage:** added to `templates/index.json` **disabled**, at order position 2, with 7 German seasons plus Default. It was rebuilt on top of a fresh pull, because the team had changed index.json in the meantime: one section disabled, one collection list added. Their changes were kept.

## 4. LEDSone UK copy, local files only (commit 60d3930)

**Files:**
- `shopify_projects/ledsone-uk-theme/sections/ledsone-seasonal-banners.liquid`
- `shopify_projects/ledsone-uk-theme/snippets/ledsone-seasonal-banner-content.liquid`

**What changed from the Homingmbh version:**
- English labels.
- `Europe/London` time zone.
- UK presets: New Year, Boxing Day, Christmas, Black Friday 2026, Halloween, Spring, Summer, Autumn, plus Default.

**Not pushed.** Piranav copies the code into the UK theme manually.

## 5. Go-live readiness audit, verdict NOT READY

**Blockers:**
1. The Umino licence is empty (`purchase_code` ""). Homingmbh needs its own licence.
2. The Product JSON-LD availability was invalid (`schema.org/auf Lager`). **Fixed** in commit 6ac103f.
3. The top bar says 30-day returns, but the refund policy created 2026-12-23 says 14 days. A UWG risk; decision pending.
4. There is no Impressum. The Widerrufsbelehrung link was missing from the footer; **fixed** (menu item added).
5. A real-browser check and a test order are still pending. Screenshots show image skeletons and fallback fonts, probably a limit of the screenshot environment.

**Should-fix:**
- Judge.me `review_data: sample_data`.
- Clarity is off.
- Leuchtmittel has only 1 active product.
- Vendor names are mixed.
- Shipping overlap at exactly €30.
- No H1 on the homepage.

**Theme check:** 694 errors, 430 warnings. Almost all are missing translations in the unused locales es/fr/it, plus parser-strictness errors in stock Umino files. None come from homin files.

**Store facts:**
- 415 active / 27 draft products.
- Policies: PRIVACY_POLICY, TERMS_OF_SERVICE, and REFUND_POLICY (new, gid ShopPolicy/70711083345: 14 days, free return shipping).

## 6. Pre-publish fixes

**Code fix (commit 6ac103f):** `sections/main-product.liquid` and `sections/main-product-layout-2.liquid` now output `availability` as `https://schema.org/InStock|OutOfStock`. The visible "auf Lager" label is unchanged.

**Admin change, additive (`menuUpdate`):** `footer-rechtliches` (Menu/357371806033) now has 3 items:
- Datenschutzerklärung
- AGB
- **Widerrufsbelehrung (new)**, linked to `/policies/refund-policy`

The existing item IDs were kept.

## 7. Structured data for AI search (commits e0e0257 + 3a1aee6)

**New snippets:**
- `homin-schema-site.liquid`:
  - **Organization**, on every page:
    - A fixed `@id` and root URL, plus the logo.
    - The `shop.address` PostalAddress, plus a ContactPoint with phone, email and languages de/en.
    - `sameAs` listing only the social links that are filled in.
  - **WebSite + SearchAction**, homepage only.
- `homin-product-schema.liquid`:
  - Product data: up to 10 images, sku/mpn, gtin when the barcode is valid, category, brand.
  - Per-offer data: price, stock, NewCondition, seller `@id`.
  - Shipping details for DE (€4.99, free from €30; handling 0–1 days, transit 1–3 days). Only output when the currency is EUR.
  - MerchantReturnPolicy: DE, 14 days, by mail, FreeReturn.
  - These values are constants at the top of the snippet.
- `homin-collection-schema.liquid`: CollectionPage plus an ItemList of the current page's products, offset by pagination.

**Wired into these files:**
- `snippets/header.liquid`: replaced the old Organization block.
- `sections/main-product.liquid` and `sections/main-product-layout-2.liquid`: replaced the inline Product JSON-LD.
- `sections/main-collection-product.liquid`: renders the collection snippet inside the paginate block.

**Small fixes:**
- `snippets/meta-tags.liquid`: og:image now uses https.
- `sections/main-article.liquid` and `sections/main-article-portfolio.liquid`: `@id` now uses `article.url`.

**Data facts (100 active products sampled):**
- SKU: 145 of 145 variants have one.
- Barcode / EAN: 0.
- Vendor: "Homin" on all 100.
- SEO description: 98 have one.
- Reviews: 0 with a rating.

## Incidents

**INC-2026-12-23-01: missing snippet broke the test theme for about 1 minute.**
- **What happened:** pushing 10 files rejected `homin-schema-site.liquid`. Liquid parse error on line 65: a `{search_term_string}` literal inside a Liquid string. `header.liquid`, which renders that snippet, did upload, so the unpublished test theme briefly referenced a missing snippet.
- **Fix:** built the URL template with `capture`, pushed again and verified (commit 3a1aee6). The live theme was not affected.
- **Lesson:** a multi-file push is not atomic. Push new snippets before the files that render them, or check the push output for errors before treating it as done.

## Verification

- Every push was pulled back and diffed with CR stripped.
  - M4: 1 of 1 file VERIFIED.
  - Seasonal: 3 of 3 VERIFIED.
  - Availability fix: 2 of 2 VERIFIED.
  - Schema: 10 of 10 VERIFIED, after the fix push.
- Theme check: no new offences in any file I created or changed.
- **Screenshots (mobile):**
  - Product with breadcrumb.
  - Netzteil product page after the schema change.
  - `/collections/wandleuchten` after the schema change.
  - All render without Liquid errors.
- **Not verified:** the rendered JSON-LD itself. The storefront returns 429 to curl, and the shop is password-protected. Run the Rich Results Test after publishing.

## GitHub (piranav_aios, main, not pushed)

Commits: 0cbe3c9, 54d288e, c5ac956, f9fb1f2, 577719f, 60d3930, 6ac103f, e0e0257, 3a1aee6, plus the closure commit.
