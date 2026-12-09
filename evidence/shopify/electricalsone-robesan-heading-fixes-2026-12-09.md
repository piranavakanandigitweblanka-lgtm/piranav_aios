# Evidence — Electricalsone Robesan SEO Heading Fixes (2026-12-09)

**Req ID:** ES-ROBESAN-2026-12-09-001
**Prompt:** `prompts/shopify/shopify-seo-heading-structure-fixes.md`
**Tracker:** `reports/electricalsone/robesan-seo-task-tracker-2026-12-09.md`
**Status:** Implemented LOCALLY — not committed, not pushed, not live.

## Diagnosis (live HTML, 2026-12-09)
Homepage headings listed with classes; trade-products page H1 = "Collection:  Trade Products".

| Issue | Root cause |
|---|---|
| Empty H2 above category grid | `sections/category-grid.liquid` printed `section.settings.header`, but the schema only has a `"type": "header"` sidebar label and no such setting → always empty |
| Cart H6 ×3 | `snippets/cart-notification.liquid` L128/143/191 hardcoded `<h6>` |
| Footer "About us About us" | `sections/footer.liquid`: each H2 contains a mobile accordion `<button>` with `<span aria-hidden>{{ heading }}</span>` → text duplicated in HTML (button is visibility:hidden on desktop) |
| Trade H1 "Collection: Trade Products" | `sections/main-collection-banner.liquid`: visually-hidden span `sections.collection_template.title` + ":" inside H1 |

## Changes
1. `sections/category-grid.liquid`: new `text` setting `heading` (default "Shop Lighting Components by Category"); `<h2 class="category-grid-heading">` rendered only when not blank. Existing `.category-grid-section h2` CSS (2em, centred, mb 30px) styles it. Local `index.json` not edited (stale); the schema default applies to the existing instance.
2. `snippets/cart-notification.liquid`: `<h6 class="mb-15 mt-0">` → `<h3 class="h6 mb-15 mt-0">` ×3 (the `.h6` class keeps the font size; h3 picks up the heading font family/weight from base.css — verify visually).
3. `sections/footer.liquid`: toggle button span removed ×5 → `<button class="footer__widget_toggle" aria-label="{{ heading | escape }}"></button>`. `footer.js` binds click only (no text dependency); the button is absolutely positioned full-size, so the tap area is unchanged.
4. `sections/main-collection-banner.liquid`: hidden "Collection:" prefix removed; H1 = collection title. Affects templates using the banner (collection.trade.json active; disabled in collection.json and all-lighting).

## Validation
`shopify theme check`: only pre-existing DeprecatedFilter `img_url` warnings in these files; none on edited lines. Line endings preserved (category-grid CRLF; others LF).

## Visual change to note
The homepage will now show a visible heading "Shop Lighting Components by Category" above the category icons. It can be changed or blanked in Theme Editor → Category Grid → Heading.
