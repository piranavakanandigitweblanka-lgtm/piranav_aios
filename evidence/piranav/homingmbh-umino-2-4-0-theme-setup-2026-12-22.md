# Evidence — Homingmbh Umino 2.4.0 theme setup (2026-12-22)

**Requirement ID:** HOMING-UMINO240-2026-12-22
**Store:** homingmbh.de (`1vwdeh-v6.myshopify.com`)
**Theme worked on:** `mega-store-fixed-umino-2-4-0` — ID 214393061713 — UNPUBLISHED
**Live theme (not touched):** `homingmbh staging` — ID 207642034513 — MAIN
**Local source:** `shopify_projects/mega-store/` (git-tracked)
**Prompt:** `prompts/shopify/homingmbh-umino-2-4-0-theme-setup.md`. All sections were appended before each task ran.
**Deploy method:**
- Shopify CLI `shopify theme push --theme 214393061713 --only <files>`.
- Every push was preceded by a fresh `theme pull` and followed by a pull-back verify.

---

## Work done (in order)

| # | Task | Files / objects | Commit |
|---|---|---|---|
| 1 | Baseline 2.4.0 + settings_schema fixes; 2.8.0 trial then reverted to 2.4.0 | theme files | 8400e31, e19f589, f92589a … 3149aa2 |
| 2 | Fake urgency off (UWG) — cleanup job 1 | settings | 1090c59 |
| 3 | Slideshow bug fixes | section | 1d0d5b7 |
| 4 | PAngV price note "inkl. MwSt. zzgl. Versandkosten" on product page + quick view | `snippets/tax-note.liquid` (new), 3 sections, de/en locale key | 84b7f41 |
| 5 | Top menu replaced with Homingmbh collections | `settings_data.json` (horizontal-menu), new menus `menu-leuchten`, `menu-lampenzubehoer` | 84c629e |
| 6 | "All Departments" → "Alle Kategorien" side menu (13 items) | `settings_data.json` (vertical-menu), new menu `menu-kabel` | b692f4d |
| 7 | Contact page in German: form + address only, no map, privacy note | `templates/page.contact.json`, `sections/page-contact.liquid`, de/en locales | 29c4c38 |
| 8 | Homepage built from Homingmbh collections, "Unsere Kategorien" grid, real service facts, demo sections disabled | `templates/index.json` | 417d516 |
| 9 | Cookie bar in German, link to `/policies/privacy-policy`, neutral "Verstanden" button | `settings_data.json` | 95d8e67 |
| 10 | Terms & Conditions tick box in German, link to AGB, popup falls back to the Shopify ToS policy | `snippets/content-bottom.liquid`, `settings_data.json` | 3872541 |
| 11 | Go-live cleanup (details below) | `product.json`, `product.layout-2.json`, `settings_data.json`, new menu `footer-rechtliches` | 477005e |
| 12 | Footer "Informationen" column on its own menu | new menu `footer-informationen`, `settings_data.json` | 6af4ebd |
| 13 | Kept the team's logo and favicon; re-applied the German footer after a stale editor save overwrote it; mobile logo = desktop logo | `settings_data.json`, `index.json` | 7a912b5 |
| 14 | Collection grid: up to 6 per row with responsive step-down, 5/6 toolbar buttons, grid spacing setting, modern card hover | `assets/homin-collection-grid.css` (new), `sections/main-collection-product.liquid`, `snippets/collection-toolbar.liquid`, `templates/collection.json` | 86c1eb6, ace5c2d |

Sync commits for the team's editor saves: 80e5cc4, ee046fd, 224f32b, 340ceae.

**Go-live cleanup (row 11) covered:**
- Fake "sold" counter off.
- German product sidebar and tabs, with real shipping rates.
- Demo tabs and carousels off.
- German footer and address.
- Legal menu added.
- Demo social links removed.

---

## Shopify admin objects created (additive only)

The existing `main-menu`, `footer` and `hauptnavigation` menus were not edited.

| Menu handle | Items |
|---|---|
| `menu-leuchten` | Wandleuchten, Außenleuchten, Tisch- & Stehleuchten |
| `menu-lampenzubehoer` | Textilkabel & Kabelzubehör, Lampenfassungen, Baldachine & Deckenrosetten, Abzweigdosen & Verbinder, Netzteile & LED-Treiber, Elektro |
| `menu-kabel` | 4 cable sub-collections |
| `footer-rechtliches` | Datenschutzerklärung, AGB (SHOP_POLICY links) |
| `footer-informationen` | Über uns, Kontakt (PAGE links) |

---

## Facts read from the store (GraphQL)

**Shipping (General profile):**
- DE Standard: €4.99 for orders €0–30, €0 from €30.
- DE Express: €26.
- EU: €20.99.
- International: €100.99.

**Policies:** only PRIVACY_POLICY and TERMS_OF_SERVICE exist. Missing: refund/Widerruf, shipping, Impressum.

**Leuchtmittel collection:** 24 products, of which 23 are DRAFT. This explains why the tile shows "(1)".

**Empty collections (0 products):**
- 13 Transformatoren collections
- 6 Wandleuchten sub-collections
- 4 Lampenschirme sub-collections
- Pendelleuchten
- Deckenleuchten

**Collection images:** no collection has its own image.

**Licence:** the Umino `purchase_code` is empty on 214393061713. The LEDSone US code must not be used here.

---

## Incidents

**Stale theme-editor save (2026-12-22, ~12:08 UTC):**
- What happened: a team member saved `settings_data.json` from an editor session opened before row 11. The save reverted the German footer.
- What Claude did: detected it via a pre-edit pull, re-applied the footer on top of the fresh file and kept the team's new logo and favicon. Commit 7a912b5.
- Lesson: always pull before editing editor-managed JSON. Ask editors to reload before saving.

---

## Verification method

- Every push was verified by pulling the file back and comparing it with the local file: either `diff` with CRLF stripped, or a structured JSON compare.
- Every push showed "VERIFIED" or an empty diff.
- Screenshots were taken with the Shopify `theme_screenshot` tool after a `rebase`:
  - home: desktop and mobile
  - product page `/products/vintage-wandleuchte-industrial-schwarz-messing`
  - collection page `/collections/lampenschirme`: desktop and mobile
- Theme check: no new offences in the changed files. Pre-existing ones remain: futura_n4 deprecated font, and VariableName warnings in `main-collection-product`.

---

## GitHub

- All commits are local on `main`.
- **Not pushed.** Pushing requires Piranav to say "push", and to select account **piranavakanandigitweblanka-lgtm**.
