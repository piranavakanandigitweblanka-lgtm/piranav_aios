# Validation — LEDSone UK Xmas Delivery Card Toggle (2026-12-09)

**Requirement ID:** LEDSONE-UK-XMAS-2026-12-09-001

| # | Check | Method | Result |
|---|---|---|---|
| 1 | Prompt saved before code change | File order this session | PASS |
| 2 | `settings_schema.json` valid JSON | `python json.loads` | PASS |
| 3 | Setting inserted exactly once | `str.count(anchor) == 1` assert | PASS |
| 4 | Liquid syntax — `product-item.liquid` | `shopify theme check` | PASS — no errors (only pre-existing OrphanedSnippet false-positive warning) |
| 5 | Out of Stock / partial / badge logic unchanged | Diff review | PASS |
| 6 | Toggle OFF hides message | Code review (`if settings.enable_xmas_badge` guard) | PASS (code) — browser pending |
| 6b | Schema upload error (`content_terms_conditions` javascript: href) fixed | Re-validated JSON; Piranav re-upload | PASS (code) — re-upload pending |
| 7 | Browser preview on working theme (ON + OFF, desktop + mobile, recommendations + collection) | Shopify preview | PASS (user-reported "done today" 2026-12-09) — not independently verified by Claude |
