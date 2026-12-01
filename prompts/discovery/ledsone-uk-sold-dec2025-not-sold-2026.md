# Prompt: LEDSone UK — Sold in Dec 2025 but Zero Sales in 2026

**Category:** discovery
**Date Saved:** 2026-12-01
**Status:** ACTIVE

---

## Purpose

Find LEDSone UK Shopify products that sold at least once in December 2025 but had zero orders between January 1 and December 1, 2026. Used to identify products that had a seasonal sales spike in Dec 2025 (Christmas period) but dropped out of sales in 2026 — potential re-engagement targets.

---

## Reusable Prompt Pattern

```
Query the ledsone database to find products that:
1. Had at least one Shopify UK order in December 2025 (sub_source_id = 104)
2. Had ZERO Shopify UK orders from 2026-01-01 to 2026-12-01

For each matching SKU, return:
- sku, dec2025 qty sold, dec2025 order count
- listing title, current price, compare_price, discount %, product type, current stock, listing status, listing URL
  (from listings.shopify_listings where site='UK' and channel='LEDSone' and all_list=1)

Tables:
- order_management.orders (sub_source_id, order_date, marketplace)
- order_management.order_item_info (item_sku, order_id, item_title, item_quantity)
- order_management.sub_source (id=104, name='ledsone', source_id=3 = SHOPIFY = LEDSone UK)
- listings.shopify_listings (site, channel, sku, price, compare_price, all_list, status)

Key join: order_item_info.order_id → orders.id, then LEFT JOIN shopify_listings on sku

Deduplication: same SKU may match multiple listing rows — deduplicate by keeping row with highest dec2025_qty_sold; if tied, prefer non-null listing_title.
```

---

## SQL Template

```sql
WITH dec2025_sold AS (
  SELECT
    oi.item_sku AS sku,
    MAX(oi.item_title) AS order_title,
    SUM(oi.item_quantity) AS dec2025_qty_sold,
    COUNT(DISTINCT o.id) AS dec2025_orders
  FROM order_management.order_item_info oi
  JOIN order_management.orders o ON oi.order_id = o.id
  WHERE o.sub_source_id = 104
    AND o.order_date >= '2025-12-01'
    AND o.order_date < '2026-01-01'
  GROUP BY oi.item_sku
),
sold_2026 AS (
  SELECT DISTINCT oi.item_sku AS sku
  FROM order_management.order_item_info oi
  JOIN order_management.orders o ON oi.order_id = o.id
  WHERE o.sub_source_id = 104
    AND o.order_date >= '2026-01-01'
    AND o.order_date < '2026-12-01'
)
SELECT
  d.sku,
  d.order_title,
  d.dec2025_qty_sold,
  d.dec2025_orders,
  sl.title AS listing_title,
  sl.price,
  sl.compare_price,
  CASE
    WHEN sl.compare_price IS NOT NULL AND sl.compare_price > 0 AND sl.price > 0
    THEN ROUND(((sl.compare_price - sl.price) / sl.compare_price) * 100, 1)
  END AS discount_pct,
  sl.product_type,
  sl.stock_qty AS current_stock,
  sl.status AS listing_status,
  sl.url AS listing_url
FROM dec2025_sold d
LEFT JOIN sold_2026 s ON d.sku = s.sku
LEFT JOIN listings.shopify_listings sl
  ON d.sku = sl.sku AND sl.site = 'UK' AND sl.channel = 'LEDSone' AND sl.all_list = 1
WHERE s.sku IS NULL
ORDER BY d.dec2025_qty_sold DESC, d.sku;
```

---

## Parameters to Adjust

| Parameter | Current Value | Description |
|---|---|---|
| sub_source_id | 104 | LEDSone UK Shopify — confirm in sub_source table |
| Dec 2025 date range | 2025-12-01 to 2026-01-01 | Sold-in period |
| 2026 date range | 2026-01-01 to 2026-12-01 | Zero-sales check period |
| site / channel | UK / LEDSone | shopify_listings filter |

---

## Expected Output

- Count query first: returns total unique SKU count (175 for Dec 2025 → 2026)
- Detail query: one row per SKU with listing details (deduplicate after fetching)
- CSV export: `reports/ledsone-uk/ledsone-uk-sold-dec2025-not-sold-2026.csv`

---

## Notes

- LEFT JOIN on shopify_listings causes duplicate rows per SKU (same SKU on multiple listings). Always deduplicate.
- NULL listing_title = SKU was removed/delisted from current catalogue (22 SKUs in Dec 2025 run).
- Some price anomalies: compare_price < price on a few rows = data entry error in Shopify, not a real sale.
