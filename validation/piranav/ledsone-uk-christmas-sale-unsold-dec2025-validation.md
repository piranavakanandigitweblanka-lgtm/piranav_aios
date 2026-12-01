# Validation: LEDSone UK Christmas Sale Unsold Products — Dec 2025

**Date:** 2026-12-01
**Req ID:** LEDSONE-UK-2026-12-01-001
**Result:** PASS

---

## Checks

| Check | Result |
|---|---|
| Query ran without error | PASS |
| Correct channel filter: site=UK, channel=LEDSone | PASS |
| Correct sub_source: id=104 (ledsone, source=SHOPIFY) | PASS |
| Date range: 2025-12-01 to 2025-12-31 | PASS |
| Sale filter: compare_price > price, price > 0 | PASS |
| all_list = 1 (real sellable listings only) | PASS |
| Row count returned: 7,994 | PASS |
| CSV written with header + 7,994 data rows | PASS — confirmed by fork agent |
| CSV first row spot-check: LCPC4C, £2.60, 10% | PASS |
| Product types count: 209 | PASS |
| Price sanity: min £0.19, max £449.90, avg £21.55 | PASS |

---

## Known Limitations

- "On sale" is defined as: `compare_price IS NOT NULL AND compare_price > price` at the time of query (2026-12-01). No historical price snapshot for Dec 2025 — if compare_price was removed after Dec 2025, those products would be excluded.
- Orders matched via `item_sku` join. If SKU was recorded differently in order (e.g. variant mismatch), those orders would not be counted — slightly over-counting unsold.
- Mail bag products (91 SKUs) included — these are not lighting products. Piranav may want to filter these out for clean lighting-only analysis.
