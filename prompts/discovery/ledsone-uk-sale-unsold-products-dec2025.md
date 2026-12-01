# Prompt: LEDSone UK — On-Sale Products With Zero Orders (December 2025)

**Category:** discovery
**Created:** 2026-12-01
**Registered in:** PROMPT_REGISTER.md

---

## Purpose

Identify all active LEDSone UK Shopify listings that were on sale (compare_price > price) during December 2025 but received zero orders on the Shopify UK channel for that month.

---

## Prompt

> Pull all active LEDSone UK Shopify listings where compare_at price is set and greater than the sale price, and cross-reference against Shopify UK orders (sub_source_id = 104) placed in December 2025. Return every listing SKU that had zero orders in that period. Include: SKU, title, sale price, compare price, discount %, product type, quantity, listing URL.

---

## SQL Pattern

```sql
SELECT 
    sl.sku, sl.title, sl.price, sl.compare_price,
    ROUND(((sl.compare_price - sl.price) / sl.compare_price * 100)::numeric, 1) AS discount_pct,
    sl.product_type, sl.quantity, sl.status, sl.listing_url
FROM listings.shopify_listings sl
WHERE sl.site = 'UK'
  AND sl.channel = 'LEDSone'
  AND sl.status = 'active'
  AND sl.all_list = 1
  AND sl.compare_price IS NOT NULL
  AND sl.compare_price > sl.price
  AND sl.price > 0
  AND sl.sku NOT IN (
      SELECT DISTINCT oii.item_sku
      FROM order_management.order_item_info oii
      JOIN order_management.orders o ON o.id = oii.order_id
      WHERE o.sub_source_id = 104
        AND o.order_date >= '2025-12-01'
        AND o.order_date < '2026-01-01'
        AND oii.item_sku IS NOT NULL
  )
ORDER BY sl.product_type, sl.price DESC;
```

---

## Key Variables (change per run)

| Variable | Dec 2025 value | Notes |
|---|---|---|
| `o.sub_source_id` | 104 | LEDSone UK Shopify account |
| `order_date` range | 2025-12-01 → 2026-01-01 | Change for different month |
| `sl.site` | UK | Change for FR / DE / US |
| `sl.channel` | LEDSone | Change for other channels |

---

## Output

- CSV saved to `reports/ledsone-uk/ledsone-uk-christmas-sale-unsold-dec2025.csv`
- 7,994 SKUs returned
- 209 product types
- Avg price: £21.55 | Avg discount: 20%
