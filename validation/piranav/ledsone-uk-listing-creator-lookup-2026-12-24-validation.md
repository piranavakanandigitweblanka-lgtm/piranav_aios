# Validation — LEDSone UK listing creator lookup (2026-12-24)

**Requirement ID:** SHOP-LISTING-OWNER-2026-12-24-001

| # | Check | Result |
|---|---|---|
| 1 | Item 15467938414978 found in `listings.shopify_listings` (1 parent row, site UK, `sub_source` 104) | PASS |
| 2 | Shower curtain variants resolved through the parent-child mapping (2 child SKUs) | PASS |
| 3 | "Digital Bathroom Scale with LCD Display" found by title (item 15467936973186, 3 child SKUs) | PASS |
| 4 | SKU owner found in `ph_dashboard` for all 5 SKUs (mathumathy, Thuwaraga Team) | PASS |
| 5 | Creator column searched in Postgres, the MySQL docs and `employee_management.logs` | Checked: none exists |
| 6 | Shopify admin timeline check | NOT DONE: connector re-auth needed; Piranav said to leave it |
| 7 | All queries read-only; no data changed | PASS |
