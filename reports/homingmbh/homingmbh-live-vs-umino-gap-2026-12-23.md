# Homingmbh — Live theme vs Umino 2.4.0: feature gap report (2026-12-23)

**Live theme:** `homingmbh staging` (207642034513). Dawn-based custom theme. Read-only full pull, 368 files.
**New theme:** `mega-store-fixed-umino-2-4-0` (214393061713). Local `shopify_projects/mega-store/`.
**Method:**
- Compared templates and their sections, `settings_data` including app embeds, the header and footer groups, custom snippets, metafield usage and JSON-LD.
- Checked menus, pages, collection descriptions and product FAQ metafields via Admin GraphQL.
- Nothing was changed on either theme.

---

## MUST (fix before go-live)

| # | Gap | Live | Umino now | Fix / effort |
|---|---|---|---|---|
| M1 | **Product FAQ block + FAQPage schema** | `snippets/product-faq-ui.liquid` reads metafield `custom.faq_schema` (product → collection → page). It outputs the JSON-LD and builds an accordion. It is rendered on product and collection pages. **8 of the first 100 products have FAQ data.** | Missing: the FAQ content and the Google FAQ rich-result markup would be lost | Port the snippet and render it in the product template, plus the collection template. Small effort. |
| M2 | **Broken header links** | n/a | `/pages/wishlist` (4 links) and `/pages/recently-viewed-products` (3 links) are hard-coded in Umino. **Neither page exists.** The live wishlist page is `meine-wunschliste`. | Create pages with handle `wishlist` (template `page.wishlist`) and `recently-viewed-products` (template `page.recently-viewed-products`), or point the links at existing pages. Small effort. |
| M3 | **Microsoft Clarity tracking** | App embed **ON** | Embed present but **OFF** | Turn it on in the editor (App embeds). Behaviour analytics would stop at go-live otherwise. This only needs consent-banner handling (GDPR). |
| M4 | **Breadcrumb JSON-LD** | `snippets/breadcrumbs.liquid`: trail Home › Department › Category, plus `BreadcrumbList` schema | Visible breadcrumb only, **no BreadcrumbList schema** | Add the JSON-LD to the Umino breadcrumb section. Small effort; SEO. |

## SHOULD

| # | Gap | Live | Umino now | Fix / effort |
|---|---|---|---|---|
| S1 | **Collection SEO text with "read more / read less"** | `custom-liquid` on the collection page shows `collection.description` (H1→H2) with a toggle | Umino can show the description in its heading section, but has no toggle | No collection has a description yet, so there is **no loss today**. Port it when the SEO team writes texts. |
| S2 | **"Über diesen Artikel" bullets** | `about_item` block: the first `<ul>` of the description is shown next to the buy box | Description only in the tab below | Optional custom block in `main-product`. Medium effort. |
| S3 | **Buy-box trust lines** | `buy_meta`: Zahlung / Versand aus Trossingen 1 Werktag / 14 Tage Widerruf | Umino `delivery_return` block covers Versand + Widerruf (German) | Mostly covered. A "Sicherer Checkout" line could be added. |
| S4 | **Product details table** | `product_details`: Hersteller, Gewicht, Maße/Material/Farbe rows | Not shown | Optional. Umino has a "product information" block type. Small to medium effort. |
| S5 | **Rating stars on product cards** | Cards read `product.metafields.reviews.rating` (Judge.me sync) | Umino `product-review` reads `judgeme.badge` / `spr` | Verify stars appear once Judge.me has reviews; otherwise switch the snippet to `reviews.rating`. |
| S6 | **Mega menu depth** | `hauptnavigation`: 5 departments with 3-level subs (Transformatoren, Wandleuchten, Lampenschirme, Kabel, Leuchtmittel) | 5 top items, 2 dropdowns, plus the 13-item side menu | Many live sub-collections are **empty** (Transformatoren, Wandleuchten and Lampenschirme subs), so the Umino menu is cleaner. Add **Transformatoren** only once it has products. |
| S7 | **Footer policy links + language/country selector** | `show_policy` on (auto-lists all policies); language selector in the header and footer | Manual "Rechtliches" menu (Datenschutz, AGB); language/country selector in the footer | Add Impressum / Widerruf / Versand to `footer-rechtliches` once they exist. |
| S8 | **Delivery-date estimate (ETA)** | Built in (dispatch 1, delivery 3–5 working days) but **hidden** on live, because `card_delivery_text` is empty | Not present | No loss today. Port it if you want "Lieferung bis …" on the product page. |

## NICE / already equal

| Item | Status |
|---|---|
| Sticky add-to-cart bar | Live: `product-sticky-bar`. Umino: `product-sticky` + mobile sticky bar. Equal. |
| Wishlist | Live: custom localStorage (`wishlist.js`). Umino: built-in wishlist. Equal once M2 is fixed. Saved wishlists do not carry over (different storage). |
| Related products | Live: 6 "Das könnte Ihnen auch gefallen". Umino: "Andere Kunden kauften auch" (currently empty). Check after launch. |
| Homepage | Live: hero gallery, value props, category circles, 5 collection tiles, Wandleuchten, newsletter. Umino: slideshow, 3 carousels, category grid, service row. Equal or better. |
| Newsletter on the product page | Live has one below the product. Umino has it in the footer only. Optional. |
| Promo-code copy chip (announcement bar) | Live snippet `promo-code`. Not used right now. |
| Quick order list (B2B) | Live has Dawn quick-order snippets. Unused. |
| Collection grid | Live: 6 columns, 24 per page, horizontal filters, rating, quick add. Umino: now also 6 columns and 24 per page. Equal. |
| Product JSON-LD | Both output product structured data. Equal. |
| Judge.me review widget | Both use the app block; both have `review_data: sample_data`. Same. |

---

## Recommended order

1. **M2** pages (5 min).
2. **M3** Clarity on.
3. **M1** FAQ port.
4. **M4** breadcrumb schema.
5. Then S5 (check stars), S7 (policies) and S2/S4 if wanted.
