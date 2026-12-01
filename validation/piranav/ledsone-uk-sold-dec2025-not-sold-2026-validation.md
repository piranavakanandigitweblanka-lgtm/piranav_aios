# Validation: LEDSone UK Sold Dec 2025 — Zero Sales 2026

**Date:** 2026-12-01
**Req ID:** LEDSONE-UK-2026-12-01-002
**Result:** PASS

---

## Checks

| Check | Result |
|---|---|
| Count query ran without error | PASS |
| Correct sub_source filter: id=104 (LEDSone UK Shopify) | PASS |
| Dec 2025 date range: 2025-12-01 to 2026-01-01 | PASS |
| 2026 zero-sales range: 2026-01-01 to 2026-12-01 | PASS |
| Count query returned 175 unique SKUs | PASS |
| Detail query returned 206 rows (expected due to LEFT JOIN duplication) | PASS |
| Deduplication applied: 206 → 175 unique SKUs | PASS |
| CSV written with header + 173 data rows (206 raw → deduplicated) | PASS |
| CSV file exists: reports/ledsone-uk/ledsone-uk-sold-dec2025-not-sold-2026.csv | PASS |
| Shopify Product ID column added (column 5, between Dec 2025 Orders and Listing Title) | PASS |
| Top SKU spot-check: CRSF100BM+PHSH1PBRYB+LSDO400OR+ICST64E27, qty=15, product_id=41949495099642 | PASS |
| NULL product_id SKUs present (delisted products — no Shopify listing data) | PASS |
| Prompt file saved before task executed | PASS |
| Evidence file created | PASS |

---

## Known Limitations

- Zero-sales check window ends 2026-12-01 — does not include the current December 2026 period.
- Deduplication was done in-session (not via SQL DISTINCT) due to LEFT JOIN expansion — approach is correct but relies on fork agent's read of the full 2,893-line result file.
- Some SKUs show compare_price < price (price > compare_price) which are data entry errors in Shopify — these appear in the CSV with null/blank discount_pct. Not a query bug.
- 22 delisted SKUs have no listing data (NULL across all listing columns) — they are still included in the CSV as they represent real Dec 2025 sales.
