# Validation: LEDSone UK Dec 2026 Campaign-Ready Products CSV

**Date:** 2026-12-01
**Req ID:** LEDSONE-UK-2026-12-01-004 / LEDSONE-UK-2026-12-01-005
**Result:** PASS

---

## Checks

| Check | Result |
|---|---|
| Stock data confirmed as real warehouse stock (not Shopify qty) | PASS — using `inventory.physical_product_stock.quantity - reserved_quantity` |
| Combo stock check via order_combo component lookup | PASS — MIN(component available stock) > 0 filter applied |
| Combo query returned 117 rows (97 unique SKUs) | PASS |
| Singles with available_stock > 0 AND product_id: 22 found | PASS |
| Pure singles not in combo file: 1 (PHSHF1PBRYB, available=3,243) | PASS |
| Consolidated CSV written with 118 rows + 1 header | PASS |
| CSV has 16 required columns | PASS |
| SKU, Type, Dec 2025 Qty Sold, Available Stock, Components Stock all present | PASS |
| Sorted by Dec 2025 Qty Sold descending | PASS — top row: WSWTBM+ICT45E2760 (qty=12) |
| No duplicate rows verified (Python script output) | PASS |

---

## File Check

```
File: reports/ledsone-uk/ledsone-uk-dec2026-campaign-ready-products.csv
Rows: 118 data + 1 header = 119 total lines
Columns: 16
```

---

## Known Limitations

- Unlisted products (no Shopify product_id): 20 combo rows have no product_id — included in CSV for reference, but cannot be targeted in Shopify campaigns without re-listing
- Combo available_stock = MIN of component stocks / component qty — if one component runs out, the combo cannot be fulfilled
- Stock snapshot taken 2026-12-01 — will change over time
- 1 pure single (PHSHF1PBRYB) has available_stock=3,243 (high reserved_qty=3 ignored — net 3,243)
