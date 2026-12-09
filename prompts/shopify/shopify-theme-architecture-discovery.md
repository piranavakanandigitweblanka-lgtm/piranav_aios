# Prompt — Shopify Theme Architecture Discovery (read-only)

**Category:** shopify
**Created:** 2026-12-08 (first used: electricalsone-theme, ES-THEME-2026-12-08-001)
**Reusable for:** any local theme under `shopify_projects/<theme>/`
**Existing outputs using this pattern:** `docs/shopify/ledsone-uk-theme-architecture.md`, `docs/shopify/ledsone-de-theme-architecture.md`

---

## Objective

Produce a technical architecture reference for a Shopify theme so any future session can locate the right file before editing. Read-only — no theme changes.

## Steps

1. **Duplicate check:** search `docs/shopify/` and `docs/shopify-projects-dev-knowledge.md` for an existing architecture doc for this theme — extend it if found.
2. **Theme identity:** `config/settings_schema.json[0]` → theme_name, version, author.
3. **Folder counts:** layout, templates, sections, snippets, blocks, assets (JS/CSS split), locales, config. Note whether section groups (`*-group.json`) exist.
4. **Render pipeline:** walk `layout/theme.liquid` top to bottom — head CSS/JS, conditional script loads (settings flags), tracking tags, body order (announcement → header → … → `content_for_layout` → footer → popups).
5. **Templates:** for key JSON templates (index, product, product.*, collection, collection.*, cart, search, blog, article, page.*), list section order and mark disabled sections. Identify which section/block actually renders the main content (stock section vs AI-generated theme block vs custom-liquid).
6. **Header:** which snippets `sections/header.liquid` renders and the active `header_design` from `config/settings_data.json`.
7. **PDP:** block types handled in `sections/main-product.liquid` and the snippets it renders.
8. **Custom vs stock:** flag custom sections/snippets (owner markers e.g. "piranav", known AIOS work, app snippets).
9. **Risks:** disabled-but-present duplicates, AI blocks replacing stock sections, filename case mismatches in `render`, legacy `.liquid` templates, tracking duplicates.

## Constraints

- Read-only. Do not edit theme files.
- Counts must come from commands, not estimates.
- Save output as `docs/shopify/<theme>-theme-architecture.md`; update `docs/shopify-projects-dev-knowledge.md` pointer/base-theme row if wrong.

## Expected Output

- Architecture doc (identity, folder counts, render pipeline, templates map, header, PDP, collection, custom components, apps/tracking, risks, where-to-edit table)
- Evidence, validation, closure row, PROMPT_REGISTER row
