# Validation — LEDSone UK Schema Fix

**Date:** 2026-12-02
**Req ID:** LEDSONE-UK-SCHEMA-2026-12-02-001

---

## Checklist

| Check | Result |
|---|---|
| ProductGroup schema added to main-product.liquid | ✅ PASS |
| AggregateRating added to main-product-layout-2.liquid | ✅ PASS |
| Offer `http://` → `https://` in layout-2 | ✅ PASS |
| Offer translation string removed in layout-2 | ✅ PASS |
| priceValidUntil added to layout-2 + collection itemlist | ✅ PASS |
| itemCondition added to layout-2 + collection itemlist | ✅ PASS |
| gtin12/13/14 added to layout-2 | ✅ PASS |
| MerchantReturnPolicy added to all 4 Offer blocks | ✅ PASS |
| Duplicate Product schema in main-product.liquid line 1673 | ✅ SAFE — inside {% comment %} |
| main-product-matrix.liquid offer already correct | ✅ PASS — only MerchantReturnPolicy was missing |
| Files saved locally | ✅ PASS |
| Pushed to Shopify | ⏳ PENDING |

## Recommended Next Step
Run Google Rich Results Test on:
- A product page using default template
- A product page using layout-2 template
- A collection page

## Status: PASS (local) — pending upload and Rich Results Test
