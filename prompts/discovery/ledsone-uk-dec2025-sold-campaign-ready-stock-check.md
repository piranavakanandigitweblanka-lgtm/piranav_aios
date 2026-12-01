# Prompt: LEDSone UK Dec 2025 Sold — Campaign-Ready Stock Check & Consolidated Export

**Category:** discovery
**Date Saved:** 2026-12-01
**Status:** Executed — PASS

---

## Purpose

From a list of products that sold in Dec 2025 but had zero orders in 2026, identify which ones are still in stock (warehouse-level) and export a consolidated campaign-ready CSV combining single SKUs and combo/bundle products.

---

## Context

- **Platform:** LEDSone UK Shopify (`sub_source_id=104`, `site='UK'`, `channel='LEDSone'`)
- **Source list:** Products from `ledsone-uk-sold-dec2025-not-sold-2026.csv` (175 unique SKUs)
- **Goal:** December 2026 re-engagement campaign — only target products with real warehouse stock

---

## Stock Data Join Pattern

**Single-product stock (physical warehouse):**
```sql
SELECT
    p.sku,
    SUM(pps.quantity) AS warehouse_stock_total,
    SUM(pps.reserved_quantity) AS reserved_qty,
    SUM(pps.quantity - pps.reserved_quantity) AS available_stock
FROM inventory.products p
JOIN inventory.physical_product_stock pps ON pps.inventory = p.id
WHERE p.sku = ANY(ARRAY[...target skus...])
GROUP BY p.sku
HAVING SUM(pps.quantity - pps.reserved_quantity) > 0
```

**Combo product stock (via component SKUs):**
```sql
-- Get component SKUs via order_combo, then check each component's stock
SELECT
    oii.item_sku AS combo_sku,
    MIN(COALESCE(FLOOR((pps.quantity - pps.reserved_quantity) / oc.qty), 0)) AS available_stock,
    STRING_AGG(oc.sku || '(x' || oc.qty || ')=' || FLOOR((pps.quantity - pps.reserved_quantity) / oc.qty), ' | ') AS components_stock
FROM order_management.order_item_info oii
JOIN order_management.order_combo oc ON oc.order_item_info_id = oii.id
JOIN order_management.orders o ON o.id = oii.order_id
JOIN inventory.products ip ON (ip.sku = oc.sku OR ip.sku_original = oc.sku)
JOIN inventory.physical_product_stock pps ON pps.inventory = ip.id
WHERE o.sub_source_id = 104
  AND oii.item_sku = ANY(ARRAY[...target skus...])
GROUP BY oii.item_sku, oc.order_item_info_id
HAVING MIN(COALESCE(FLOOR((pps.quantity - pps.reserved_quantity) / oc.qty), 0)) > 0
```

---

## Output CSV Format

16 columns:
`SKU, Type, Dec 2025 Qty Sold, Dec 2025 Orders, Shopify Product ID, Listing Title, Shopify Handle, Current Price (GBP), Compare Price (GBP), Product Type, Shopify Listed Qty, Available Stock, Image URL, Listing Status, Listing URL, Components Stock`

- **Type** = `Single` or `Combo`
- **Components Stock** = pipe-separated `SKU(xQty)=AvailableStock` for combos, blank for singles

---

## Key Notes

- `listings.shopify_listings.quantity` = Shopify-displayed qty (capped, NOT real warehouse stock)
- `inventory.physical_product_stock.quantity - reserved_quantity` = real available warehouse stock
- Combo products have stock at component level only — combo SKU shows 0 in physical_product_stock
- Use `order_management.order_combo` to get component SKUs per combo order line

---

## Expected Output

- Input: ~175 SKUs
- Expected output: 100–150 campaign-ready products (singles + combos with stock)
- Filter: `available_stock > 0` AND `shopify_product_id IS NOT NULL` preferred but include unlisted combos too
