# Evidence — LEDSone UK "Delivery before Christmas" Card Message + On/Off Toggle

**Requirement ID:** LEDSONE-UK-XMAS-2026-12-09-001
**Date:** 2026-12-09
**Theme:** `shopify_projects/ledsone-uk-theme/` (Umino v1.6.0, ledsone.co.uk)
**Prompt:** `prompts/shopify/ledsone-uk-xmas-delivery-card-toggle.md`
**Request:** Piranav screenshot — cards showing "✔ In stock. Delivery before Christmas***", with on/off control.

## Pre-change investigation (same session)
- Card snippet: `snippets/product-item.liquid` — rendered by 20+ sections (collections, search, recommendations, recently viewed, carousels, wishlist).
- Stock line under price (custom, 2026-01-22 / fixed 2026-10-07) uses `v.available` → also TRUE for 0-qty "continue selling" (oversell) variants. Image badge shows "Pre-order" in that case while text shows "In Stock" — pre-existing inconsistency, NOT fixed in this task (reported to Piranav).
- No existing UK Christmas setting. Reused id `enable_xmas_badge` (same as DE + DC VOL themes).

## Changes (local only)
| File | Change |
|---|---|
| `config/settings_schema.json` | Product group, after `enable_sold_out`: header "Christmas delivery message", checkbox `enable_xmas_badge` (default ON), text `xmas_delivery_text` (default "Delivery before Christmas***"). JSON validated with `json.loads`. |
| `snippets/product-item.liquid` | `show_xmas_delivery` computed only when toggle ON AND stock physically present (`inventory_management == blank` or `inventory_quantity > 0`; any variant if none passed). Appends `<span class="xmas-delivery">. {text}</span>` after "In Stock" in both In Stock branches. Small scoped CSS for wrapping. Partial / Out of Stock / badges untouched. |

Diff: 2 files, +30 / −5.

## Behaviour
| Case | Toggle ON | Toggle OFF |
|---|---|---|
| In stock (qty > 0 or untracked) | ✔ In Stock. Delivery before Christmas*** | ✔ In Stock |
| Oversell (available, qty ≤ 0) | ✔ In Stock (no Christmas promise) | ✔ In Stock |
| Some options sold out | unchanged | unchanged |
| Out of Stock | unchanged | unchanged |

## Not done
- Not uploaded to Shopify. Not committed (awaiting Piranav preview test, same as electricalsone pending pattern).
- "***" footnote text/terms not added — Piranav to confirm where the asterisk explanation lives.

## Upload error fix (2026-12-09)
Piranav's push of `settings_schema.json` failed:
`FileSaveError: Section 20: setting with id="content_terms_conditions" default is invalid richtext: Attribute 'href="javascript:void(0)"' is not permitted on tag '<a>'`
- Pre-existing Umino default (GDPR setting → Terms & Conditions text), not introduced by this task — Shopify validates schema defaults on upload.
- Fix: default link `javascript:void(0)` → `/policies/terms-of-service`. Only occurrence in file. JSON re-validated.
- No live impact: store has a saved value for `content_terms_conditions` in `settings_data.json`, so the default is not used.
