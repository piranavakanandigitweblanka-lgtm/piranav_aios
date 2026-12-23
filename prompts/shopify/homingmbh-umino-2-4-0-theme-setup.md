# Prompt — Homingmbh: Umino 2.4.0 Theme Setup (Phased)

**Category:** shopify
**Created:** 2026-12-22
**Requirement ID:** HOMING-UMINO240-2026-12-22
**Status:** ACTIVE — Step 1 in progress

> **2026-12-22 UPDATE — version decision:** Piranav chose **Umino 2.8.0** (theme `umino-2-8-0`, ID **214392635729**, local `shopify_projects/umino-2-8-0/`, sourced from LEDSone US export `copy-of-umino-2-8-0` 24NOV2026). 2.8.0 already ships `de.json`. Apply every step below to 2.8.0 with that theme ID and folder. 2.4.0 work (commits 8400e31, e19f589) is kept as reference only.
> **2026-12-22 UPDATE 2 — reverted to 2.4.0:** Piranav switched back to **Umino 2.4.0** (theme `mega-store-fixed-umino-2-4-0`, ID **214393061713**, local `shopify_projects/mega-store/`). 2.8.0 work (commits f92589a, 4923226, 0ef7f3d, cf65015) is parked, not deleted. The purchase code found in the 2.8.0 export (`aa85c49c-…`) came with the LEDSone US export — do not activate it on Homingmbh.
> **Licence prerequisite:** Umino locks the theme editor without an active purchase code bound to the store domain (Blueskytechco check-license API). One ThemeForest Regular Licence = one store. Homingmbh needs its own code before Step 4.

---

## Context

- Store: Homingmbh (homingmbh.de / homingmbh.myshopify.com), Germany, EUR, Basic plan
- Target theme: `mega-store-fixed-umino-2-4-0` (ID 214393061713), UNPUBLISHED
- Live theme (do not touch): `homingmbh staging` (ID 207642034513, Dawn 15.3.0)
- Local folder: `piranav_aios/shopify_projects/mega-store/` (Umino 2.4.0 by Blueskytechco)
- Settings schema already fixed (missing `label` + `javascript:` href) — see `prompts/shopify/shopify-theme-upload-empty-settings-schema-fix.md`

## Prompt

> Prepare the Umino 2.4.0 theme on Homingmbh for launch, in phases. Work only on the unpublished theme 214393061713. Never publish without Piranav's explicit approval.
>
> **Step 1 — Baseline.** Commit `shopify_projects/mega-store/` to git (exclude zip files). Then `shopify theme pull --path shopify_projects/mega-store --store homingmbh.myshopify.com --theme 214393061713` so local matches Shopify exactly. Report the diff (expected: `config/settings_data.json` rewritten by Shopify) and commit the pulled state.
>
> **Step 2 — Fix broken code.** From `shopify theme check`: LiquidHTMLSyntaxError in cart (`main-cart-items`), menus (`horizontal-menu`, `vertical-menu`, `menu-splits`), `filter-current`, `my-account`, `slideshow`, `page-carrer`, `main-password-header`, `gift_card`; MissingAsset `custormer.css` (6 account sections); ValidSchema duplicate keys in `product-sidebar`, `templates` property in `product-recommendations` / `email-signup-banner`. Minimal fixes, theme check before/after, push only changed files.
>
> **Step 3 — German.** Add `locales/de.json` (and `de.schema.json` if needed) covering all keys in `en.default.json`.
>
> **Step 4 — Brand setup.** Logo, favicon, colours, fonts, header/footer menus from the current Homingmbh branding — via `config/settings_data.json` / theme editor, not hardcoded CSS.
>
> **Step 5 — Port customisations** from `homingmbh staging` (mega menu, PDP thumbnail position) where Umino lacks an equivalent.
>
> **Step 6 — Test + publish decision.** Desktop/mobile preview of home, collection, product, cart, account. Piranav decides on publish.

## Constraints

- Push with `--theme 214393061713` and `--only <files>` — never `--live`, never `--allow-live`.
- Commit to git before each push (Rule 2 equivalent for themes).
- Do not edit Umino's purchase code; Homingmbh needs its own licence.

## Expected output per step

Files changed, theme check counts before/after, Shopify file sizes after push, commit hash.

## Cleanup job 4 — German price wording (PAngV) — added 2026-12-22

> Check that every place a customer can add to cart shows the legally required price note for Germany: **"inkl. MwSt. zzgl. Versandkosten"** next to the price (product page, quick view), and that the cart shows a tax/shipping note. Read `shop.taxesIncluded` and `shopPolicies` via Admin GraphQL first. If a shipping policy exists, link "Versandkosten" to it (`products.product.shipping_policy_html`); otherwise show plain "zzgl. Versandkosten" (new key `products.product.shipping_excluded`). Implement as one reusable snippet (`snippets/tax-note.liquid`) rendered under the price in `main-product`, `main-product-layout-2` and `product-quickview` — outside `.bls__price` so variant-change JS does not overwrite it. Grundpreis (unit price): confirm the `price` snippet and variant JS already render/update `unit_price`; only required for goods sold by weight/volume/length/area (lamps per piece are exempt). Add keys to `de.json` and `en.default.json`, theme check, commit, push `--only` to 214393061713, verify checksums, screenshot a product page.

## Main menu build (Umino horizontal-menu) — added 2026-12-22

> Replace the Umino demo top menu on theme 214393061713 with the Homingmbh structure. The Umino horizontal menu is built from section blocks in `config/settings_data.json` → `sections.horizontal-menu` (block types: `menu_item` multi-column parent, `link` child link-list using a Shopify menu handle, `collection`, `banner`, `dropdown`, `single_link`). Steps: (1) read collections + product counts and existing menus via Admin GraphQL; only link collections with products; (2) create Shopify navigation menus for the link-list columns with `menuCreate` (additive only — never edit `main-menu`, `footer`, `hauptnavigation`, which the live theme uses); (3) pull fresh `settings_data.json` from the theme (the editor may have saved since), replace only `horizontal-menu` blocks/block_order, keep section settings; (4) validate JSON, commit, push `--only config/settings_data.json`, pull back and diff to verify; (5) screenshot desktop. Target structure: Leuchten ▾ (Wandleuchten, Außenleuchten, Tisch- & Stehleuchten) · Lampenschirme · Lampenzubehör ▾ (Textilkabel & Kabelzubehör, Lampenfassungen, Baldachine & Deckenrosetten, Abzweigdosen & Verbinder, Netzteile & LED-Treiber, Elektro) · Leuchtmittel · Steampunk. Warn the user to reload/close the theme editor before saving, or a stale save will revert the menu.

> **Side menu ("All Departments", `sections.vertical-menu`)** — same method: rebuild with `single_link` / `dropdown` blocks for every collection that has products (dropdowns use additive menus `menu-leuchten`, `menu-lampenzubehoer`, `menu-kabel`), title "Alle Kategorien", `limit_show_item` = number of items (max 15).

## Contact page cleanup — added 2026-12-22

> On theme 214393061713, replace the Umino demo contact page (`templates/page.contact.json`, section `page-contact`) with Homingmbh content: German headings, **contact form + company address only** (Homin GmbH, Kronenstraße 2, 78647 Trossingen, Deutschland — from `shop.shopAddress`), no phone, no opening hours, Google Map off (`show_map: false`, GDPR — no third-party embed before consent). Remove the meaningless "save my name/email/website for next comment" checkbox from `sections/page-contact.liquid` and add a GDPR note under the form linking to `shop.privacy_policy.url` (new key `templates.contact.form.privacy_note_html`). Fix `templates.contact.form.page_contact_successs` (it is back-in-stock wording) in `de.json` and `en.default.json`. Pull fresh template first (editor may have saved), theme check, commit, push `--only`, verify checksums.

## Homepage: fill sections with Homingmbh collections — added 2026-12-22

> On theme 214393061713 edit only `templates/index.json` (pull fresh from Shopify first — the editor may have saved). Keep the slideshow. Product carousels: "Beliebte Lampenschirme" (lampenschirme), "Wandleuchten" (wandleuchten, banner link to it), "Lampenzubehör" (lampenzubehoer, replaces demo "Top Rated Products"); "View All" → "Alle ansehen". Collection packery → "Unsere Kategorien" with 5 tiles leuchten, lampenschirme, lampenzubehoer, leuchtmittel, rohr-und-steampunk-leuchten (image falls back to `collection.featured_image` = first product image). Set `"disabled": true` (not delete) on demo sections: B&O/Cellphone banner, "Our Collections" (collection-list-menus), "Deals & Promotions". Icon row: real facts only — Versand in 1 Werktag (from Trossingen), Sichere Zahlung, 14 Tage Widerrufsrecht, Kontakt (form link). Only collections with products. Validate JSON, commit, push `--only templates/index.json`, verify checksum, screenshot.

---

## Cookie banner: German text + working privacy link (2026-12-22)

**Prompt (professional form):**
On the Homingmbh store's unpublished Umino 2.4.0 theme (ID 214393061713), translate the theme's EU cookie bar to German and fix its broken link.

**Constraints:**
- Pull a fresh `config/settings_data.json` first; the team edits in the theme editor.
- Edit only the `message_cookie` and `cookie_button_text` settings. Make the edit as a text replacement so the file is not re-serialised.
- The link must point to `/policies/privacy-policy`, Shopify's built-in privacy policy URL. Do not use `/pages/...`.
- The Umino bar only dismisses itself: it sets the `cookie_bar` cookie and does not call Shopify's Customer Privacy API. The wording must therefore not claim that clicking records consent. Use a neutral notice and a "Verstanden" button, and do not add a refuse button that does nothing.
- Commit, then `shopify theme push --only config/settings_data.json`, then verify the checksum.

**Follow-up for the merchant:** real GDPR/TTDSG consent needs Shopify's own cookie banner (Settings → Customer privacy) or a consent app. Once that is on, switch the theme bar off (Theme settings → EU Cookie Bar GDPR) so only one banner shows.

## Terms & Conditions tick box: link to AGB (2026-12-22)

**Prompt (professional form):**
On theme 214393061713, fix the "I agree with Terms & Conditions" checkbox shown in the cart, mini-cart, product page and quick view.

**How it works now:**
- The text comes from the theme setting `content_terms_conditions`.
- `theme.min.js` intercepts clicks on `.bls__terms-conditions a` (`preventDefault`) and opens the `#popup-terms-conditions` dialog.
- `snippets/content-bottom.liquid` fills that dialog from `pages[settings.page_terms_conditions]`, which is the page `term-condition`. That page does not exist.

**Fix:**
- In `snippets/content-bottom.liquid`, fall back to `shop.terms_of_service.body` when the page setting is blank or the page does not exist.
- Set `page_terms_conditions` to "".
- Set `content_terms_conditions` to German: "Ich habe die AGB gelesen und akzeptiere sie", with the link pointing to `/policies/terms-of-service`. That link keeps working if JS fails.

**Constraints:**
- Pull a fresh `settings_data.json` first and edit it as text.
- Run theme check, commit, push only the two files, then verify.

## Go-live cleanup: product page + footer demo text (items 5–14) — added 2026-12-22

> On theme 214393061713 (never the live theme 207642034513), remove the remaining demo/English and legally risky content. Pull `templates/product.json`, `templates/product.layout-2.json` and `config/settings_data.json` fresh from Shopify first (the team edits in the theme editor).
>
> **Product templates:**
> - `review_sold.show_sold_product` → false. This is the random "X sold in Y hours" counter, which is fake urgency (UWG).
> - Sidebar `shipping` block in German, real facts only: Versand in 1 Werktag from Trossingen; Sichere Zahlung (PayPal, Karte, Klarna); Kundenservice via chat/e-mail. Do not make a 15-day or 24-hour promise.
> - Tabs: "Description" → "Beschreibung". "Shipping & Returns" → "Versand & Widerruf", using the real rates from Shopify delivery profiles: DE 4,99 €, free from 30 €, Express 26 €; EU 20,99 €; International 100,99 €; 14-day Widerruf linking to `/policies/refund-policy`. Disable the duplicate "Return Policies" tab. Translate the sidebar category title.
> - Recently viewed → German.
> - layout-2: copy the German `delivery_return` text, and disable the demo carousels (`top-selling-digital`, `top-deals-digitals`).
> - Leave the Judge.me `review_data` setting alone: the live theme uses the same value, so verify on the storefront instead.
>
> **Footer (`settings_data` → `footer-2`):**
> - German headings: Kontakt / Informationen / Rechtliches / Newsletter, with German newsletter text.
> - `store_address` becomes one line with separators. It is a single-line `text` setting, so line breaks are lost.
> - Copyright "© 2026 Homin GmbH. Alle Rechte vorbehalten." with no myshopify link.
> - Clear the demo social links (Shopify/Blueskytechco).
> - New additive menu `footer-rechtliches` (Datenschutzerklärung, AGB) shown in the previously disabled column. Never edit `main-menu`, `footer` or `hauptnavigation`.
>
> Edit the JSON in a structured way, keeping the `/* */` header. Run theme check, commit, push `--only` the 3 files, then verify by pulling back.

## Collection grid: up to 6 products per row + spacing + modern card hover — added 2026-12-22

> On theme 214393061713, extend the Umino `main-collection-product` section so the products-per-row option goes up to **6** (schema range max 4 → 6). Also accept `column=5|6` in the URL query parsing, and add **5- and 6-column buttons** to `snippets/collection-toolbar.liquid`. The existing `collection.min.js` switcher already sets `data-view-mode` and `grid-columns-N`, so it needs no JS change.
>
> Add a new asset `assets/homin-collection-grid.css`, loaded by the section, containing:
> - **Responsive column steps**, so 5–6 columns never get cramped: <768 px = 2; 768–1023 = 3; 1024–1279 = max 4; 1280–1399 = max 5; ≥1400 = the chosen value. The 5/6 toolbar buttons are hidden on screens too small for them.
> - **Consistent spacing**: a new section setting "Grid spacing" (px, default 24, half on mobile) drives both the horizontal and the vertical gap.
> - **A modern 2026/27 product-card hover**, behind a new section setting "Modern card hover effect" (default on):
>   - 14 px radius;
>   - soft layered shadow;
>   - 4 px lift;
>   - 1.04 image zoom with an ease-out curve;
>   - `:focus-within` gets the same treatment for keyboard users;
>   - hover only on `(hover:hover)` devices;
>   - no motion under `prefers-reduced-motion`.
>
> Scope the CSS to `#bls__product-grid`, so carousels elsewhere are untouched.
>
> Then: set the collection template to 6 per row; run theme check; commit; push `--only` the changed files; verify; screenshot a collection at desktop size.

## Feature-gap audit: live theme vs Umino 2.4.0 — added 2026-12-23

> **Read-only.** Compare the live Homingmbh theme `homingmbh staging` (207642034513, Dawn-based custom) with the Umino 2.4.0 working theme (214393061713). List every storefront element, feature, app embed, template, page, setting or custom code that exists on live but is **missing or weaker** in Umino.
>
> **Method:**
> - Pull the full live theme into the scratchpad with `shopify theme pull`. Never push to the live theme.
> - Diff the templates and their sections, `config/settings_data.json` (including app embeds), custom snippets and assets, the header/footer groups, custom metafield usage, and structured data.
> - Cross-check pages and menus via Admin GraphQL.
>
> **Output:**
> - A prioritised gap list (Must / Should / Nice).
> - For each gap: where it lives in live, the Umino equivalent (if any), and the effort to port.
> - Save it as a report in `reports/` if it is large.

## Gap fixes M1 + M2: FAQ block port + missing wishlist/recently-viewed pages — added 2026-12-23

> **M2 (Shopify admin, additive):** the Umino 2.4.0 theme (214393061713) hard-codes `/pages/wishlist` and `/pages/recently-viewed-products`. Create these two pages with `pageCreate`:
> - "Wunschliste", template suffix `wishlist`
> - "Zuletzt angesehen", template suffix `recently-viewed-products`
>
> Publish both. Translate the page-heading text in `templates/page.recently-viewed-products.json` to German.
>
> **M1 (theme):** port the live theme's `snippets/product-faq-ui.liquid` into Umino, unchanged in logic:
> - It reads the metafield `custom.faq_schema` (product → collection → page).
> - It outputs the FAQPage JSON-LD and builds an accordion.
> - Wrap it in a new section `sections/homin-faq.liquid`.
> - Add that section to `templates/product.json`, `product.layout-2.json` and `collection.json`, below the main content.
>
> Pull fresh first. Never touch the live theme 207642034513. Then theme check, commit, push `--only`, verify, screenshot a product that has FAQ data.

## Gap fix M4: breadcrumb JSON-LD + category fallback — added 2026-12-23

> On theme 214393061713, edit `snippets/breadcrumbs.liquid`:
> - **Product pages reached without a collection in the URL:** pick the product's most specific collection, meaning the one with the fewest products. Skip `frontpage`/`all`. Show it in the visible trail.
> - **Output `BreadcrumbList` JSON-LD** that mirrors the visible trail for page, product, collection, blog and article.
> - Use absolute URLs (`request.origin`), the `| json` filter and consecutive positions.
>
> Pull fresh first. Then theme check, commit, push `--only`, verify.

## Seasonal banner section (date-scheduled main + sub banners) — added 2026-12-23

> On theme 214393061713, build a new reusable section `sections/homin-seasonal-banners.liquid`.
>
> **Layout:**
> - **1 main banner + up to 3 sub banners per season.**
> - Each banner has a desktop image, a mobile image, a link and alt text.
> - The main banner can also have an optional heading, text and button.
> - Layouts: "Main left + subs right" or "Main on top + subs below". There are settings for gap, corner radius, container and padding.
>
> **Blocks:**
> - `campaign` (season): name, start date, end date, "preview in editor" checkbox, plus all the image/link fields.
>   - `MM-DD` means recurring every year, wrap-around allowed (e.g. 12-31 → 01-06).
>   - `YYYY-MM-DD` means a one-off date.
> - `default` (fallback, max 1): shown when no season matches.
> - If seasons overlap, the first matching block in the editor order wins.
>
> **Scheduling:**
> - **Liquid** pre-selects with `'now'` so there is no flash.
> - **JS** re-checks with the current date in `Europe/Berlin`, so Shopify page caching never shows a stale season.
> - Inactive seasons are rendered inside `<template>`, so their images are not downloaded.
> - Theme editor: the block marked as preview shows; `shopify:block:select` shows the selected season.
>
> **Images and accessibility:**
> - Responsive `<picture>` with a mobile source; eager loading for the first section.
> - Accessible links; reduced-motion safe.
>
> Add it to `templates/index.json` **disabled**, until the merchant uploads images. Then: theme check, commit, push `--only`, verify.

## Reuse: seasonal banners for LEDSone UK (local files only) — added 2026-12-23

> Copy the seasonal banner section and snippet into `shopify_projects/ledsone-uk-theme/`:
> - Name them `sections/ledsone-seasonal-banners.liquid` and `snippets/ledsone-seasonal-banner-content.liquid`.
> - Use English labels and UK seasons: New Year, Boxing Day, Christmas, Black Friday, Halloween, Spring, Summer, Autumn.
> - Switch seasons at midnight UK time (`Europe/London`).
> - Do NOT modify any other theme file, do NOT push. Piranav copies the code into the theme manually.

## Pre-publish fixes: Product JSON-LD availability + Widerrufsbelehrung footer link — added 2026-12-23

> **1. Product JSON-LD availability.** On theme 214393061713, fix the Product JSON-LD in `main-product` and `main-product-layout-2`:
> - The `availability` value currently comes from a locale string (`products.product.instock` → "auf Lager"), which produces an invalid schema.org URL.
> - Replace it with the fixed values `https://schema.org/InStock` / `https://schema.org/OutOfStock`.
> - Pull fresh first. Then theme check, commit, push `--only`, verify.
>
> **2. Footer link.** Add "Widerrufsbelehrung" (SHOP_POLICY, refund policy) to the additive menu `footer-rechtliches` with `menuUpdate`, keeping its existing items. Never edit `main-menu`, `footer` or `hauptnavigation`.

## AI-search / structured data upgrade — added 2026-12-23

> On theme 214393061713, upgrade the JSON-LD so Google, AI Overviews, ChatGPT and Perplexity can read the shop correctly. Pull fresh first. Then theme check, commit, push `--only`, verify.
>
> **1. New `snippets/homin-schema-site.liquid`**, replacing the Organization block in `header.liquid`:
> - **Organization**, with:
>   - URL = `routes.root_url`, plus the logo from `logo_image_desktop`.
>   - `PostalAddress` from `shop.address`, plus `shop.phone` / `shop.email` as `contactPoint`.
>   - `sameAs` listing only the non-blank social links.
> - **WebSite** with a `SearchAction` (homepage only).
>
> **2. New `snippets/homin-product-schema.liquid`**, replacing the inline Product JSON-LD in `main-product` and `main-product-layout-2`:
> - Product fields: all images (max 10), sku/mpn, gtin from the barcode when present, brand, `productGroupID`.
> - Per-offer fields:
>   - `itemCondition` NewCondition, seller Organization.
>   - `shippingDetails` for DE: €4.99 below €30, free from €30; handling 0–1 days, transit 1–3 days.
>   - `hasMerchantReturnPolicy`: DE, 14-day finite window, by mail.
> - Rates and days are constants at the top of the snippet.
>
> **3. New `snippets/homin-collection-schema.liquid`**, rendered from `main-collection-product`: `CollectionPage` + `ItemList` of the products on the current page.
>
> **4. Small fixes:**
> - `meta-tags`: `og:image` to https only.
> - `main-article` / `main-article-portfolio`: `mainEntityOfPage` uses `article.url`.
