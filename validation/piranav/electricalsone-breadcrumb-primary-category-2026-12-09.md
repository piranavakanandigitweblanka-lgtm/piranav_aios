# Validation — Electricalsone Breadcrumb Primary Category (2026-12-09)

**Req ID:** ES-BREADCRUMB-2026-12-09-001

| # | Check | Result |
|---|---|---|
| 1 | Prompt saved before change | PASS |
| 2 | Root cause confirmed in code + Piranav screenshots | PASS |
| 3 | `product.collections.first` removed from snippet (0 refs) | PASS |
| 4 | Visible breadcrumb + JSON-LD use same `breadcrumb_collection` | PASS |
| 5 | JSON-LD names `| json`, positions consecutive | PASS |
| 6 | `shopify theme check` — 0 offenses in file | PASS |
| 7 | CRLF line endings preserved | PASS |
| 8 | No URL / template JSON / backend changes | PASS |
| B1 | Home → Lamp Shades → product shows Lamp Shades | PENDING (duplicate theme) |
| B2 | Direct product visit shows real category, never Best selling | PENDING |
| B3 | Product only in generic collections → Home › Product | PENDING |
| B4 | Title with `"` → valid JSON-LD | PENDING |
| B5 | Rich Results Test 5 PDPs | PENDING |
| B6 | Cart / trade single breadcrumb (after Theme Editor hide) | PENDING |
| B7 | Collection pages unchanged | PENDING |

**Summary:** 8 PASS · 7 PENDING (browser)
