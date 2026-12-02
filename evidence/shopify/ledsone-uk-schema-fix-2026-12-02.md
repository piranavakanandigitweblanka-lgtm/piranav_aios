# Evidence — LEDSone UK Schema Audit & Fix

**Date:** 2026-12-02
**Developer:** Piranav
**Req ID:** LEDSONE-UK-SCHEMA-2026-12-02-001

---

## Task
Full schema markup audit and fix for LEDSone UK Shopify theme against Opace/Google 12-schema checklist.

---

## Files Changed

### 1. `sections/main-product.liquid`
- **Line ~1794** — Offer: Added `hasMerchantReturnPolicy` (30 days, buyer pays, mail only, GB)
- **Line ~1836** — Added full `ProductGroup` schema with `variesBy` + `hasVariant` per variant (sku, gtin, additionalProperty, offers)

### 2. `sections/main-product-layout-2.liquid`
- **Line ~1555** — Added `AggregateRating` using `product.metafields.reviews.rating`
- **Line ~1563** — Offer fixes:
  - `http://` → `https://`
  - Translation string → hardcoded `InStock`/`OutOfStock`
  - Added `priceValidUntil`, `itemCondition`, `gtin12/13/14`, `hasMerchantReturnPolicy`

### 3. `sections/main-product-matrix.liquid`
- **Line ~515** — Offer: Added `hasMerchantReturnPolicy`
- Rest of offer already correct (gtin, https, priceValidUntil, itemCondition)

### 4. `snippets/collection-itemlist-schema.liquid`
- **Line ~20** — Offer: Added `priceValidUntil`, `itemCondition`, `url`, `hasMerchantReturnPolicy`

---

## Schema Coverage After Fix

| Schema | Status |
|---|---|
| Organization + LocalBusiness | ✅ Pre-existing |
| WebSite + SearchAction | ✅ Pre-existing |
| Product | ✅ Pre-existing |
| Offer | ✅ Fixed all 3 product layouts + collection itemlist |
| AggregateRating | ✅ Fixed layout-2, pre-existing in main + matrix |
| BreadcrumbList | ✅ Pre-existing |
| Article / BlogPosting | ✅ Pre-existing |
| FAQPage | ✅ Pre-existing |
| ProductGroup + hasVariant | ✅ Added today |
| ItemList | ✅ Pre-existing + offer improved |
| MerchantReturnPolicy | ✅ Added to all 4 Offer blocks |

## Return Policy Source
https://ledsone.co.uk/pages/return-policies
- 30 day window, buyer pays return postage, mail only, full refund

## GitHub Commit
Not pushed — pending Piranav instruction
