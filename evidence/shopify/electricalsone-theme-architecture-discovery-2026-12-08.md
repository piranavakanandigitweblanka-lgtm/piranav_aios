# Evidence — Electricalsone Theme Architecture Discovery (2026-12-08)

**Req ID:** ES-THEME-2026-12-08-001
**Prompt:** `prompts/shopify/shopify-theme-architecture-discovery.md`
**Output:** `docs/shopify/electricalsone-theme-architecture.md`
**Scope:** read-only, local copy `shopify_projects/electricalsone-theme/` (git-clean at time of check)

## Commands / outputs

| Check | Output |
|---|---|
| `settings_schema.json[0]` | `theme_name: Grocee`, `theme_version: 1.3.0`, `theme_author: Hook Theme` |
| Folder counts | assets 138 (56 JS / 82 CSS), blocks 4, config 2, layout 2, locales 52, sections 87, snippets 104, templates 48 (+7 customers) |
| Section groups | none (`ls sections/*.json` empty) |
| `layout/theme.liquid` | 362 lines; body: announcement-bar → header → category-navigation → breadcrumbs-navigation → content_for_layout → footer → email-popup → wsp-whatsapp |
| Header settings | `header_design: logo__left--menu-center`, `header_sticky: true`, `category_menu: false` |
| Global settings | `cart_type: page`, `predictive_search_enabled: true` |
| index.json live | ai_gen_block_f74df67 > category-grid > custom-liquid > auto-product-showcase-pro > featured-products-2026 > just-for-you (18 disabled) |
| product.json live | custom-liquid > main-product > product-details-tabs > custom-liquid(faq-ui) > ai_gen_block_35248f1 > compare-products > apps(Judge.me) |
| collection.json live | ai_gen_block_f11f0ae > custom-liquid(description) > custom-liquid(faq-ui) |
| main-product.liquid | 1,939 lines, 21 block types |
| AI collection grid | `for product in collection.products` — grep for `paginate` returns no match → 50-product cap |
| FAQ snippet | file `snippets/Faq-UI.liquid`; templates call `render 'faq-ui'` (2 refs) |
| Custom markers | `piranav` in main-product.liquid, theme.liquid, base.css |

## Correction
`docs/shopify-projects-dev-knowledge.md` listed base theme as "Custom (Dawn-derived)" → corrected to Grocee v1.3.0.

## Changes
No theme files changed. Docs only.
