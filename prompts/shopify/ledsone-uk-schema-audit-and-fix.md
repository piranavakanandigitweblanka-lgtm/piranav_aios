---
name: ledsone-uk-schema-audit-and-fix
description: Audit and fix all structured data schema markup on a Shopify theme against Google/Opace best practices — ProductGroup, AggregateRating, Offer, MerchantReturnPolicy
metadata:
  type: prompt
---

# Prompt: LEDSone UK Schema Audit & Fix

## Task
Audit all schema markup in a Shopify theme against the 12 schema types recommended by Opace/Google. Fix any missing or incorrect implementations.

## Schema Types to Check
1. Organization + LocalBusiness
2. Product
3. Offer (price, availability, gtin, priceValidUntil, itemCondition, MerchantReturnPolicy)
4. AggregateRating
5. BreadcrumbList
6. Article / BlogPosting
7. WebSite + SearchAction
8. ProductGroup + hasVariant
9. ItemList
10. FAQPage
11. MerchantReturnPolicy

## Files to Audit
- `snippets/structured-data-organization.liquid` — Organization, LocalBusiness, WebSite, SearchAction
- `sections/main-product.liquid` — Product, Offer, AggregateRating, ProductGroup
- `sections/main-product-layout-2.liquid` — Product, Offer, AggregateRating
- `sections/main-product-matrix.liquid` — Product, Offer, AggregateRating
- `snippets/collection-itemlist-schema.liquid` — ItemList, Offer
- `snippets/collection-breadcrumb-schema.liquid` — BreadcrumbList
- `sections/breadcrumb.liquid` — BreadcrumbList
- `sections/main-article.liquid` — Article, FAQPage
- `snippets/article-schema.liquid` — Article, FAQPage
- `sections/faq.liquid` — FAQPage

## Common Offer Issues to Fix
- `http://schema.org/` → `https://schema.org/`
- Translation strings in availability → hardcode `InStock` / `OutOfStock`
- Missing `priceValidUntil` → `{{ 'now' | date: '%s' | plus: 31536000 | date: '%Y-%m-%d' }}`
- Missing `itemCondition` → `https://schema.org/NewCondition`
- Missing `gtin12/13/14` → check `variant.barcode | size`
- Missing `hasMerchantReturnPolicy` → add with return window, fees, method, refund type

## MerchantReturnPolicy Template (LEDSone UK)
```json
"hasMerchantReturnPolicy": {
  "@type": "MerchantReturnPolicy",
  "applicableCountry": "GB",
  "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
  "merchantReturnDays": 30,
  "returnMethod": "https://schema.org/ReturnByMail",
  "returnFees": "https://schema.org/ReturnFeesCustomerResponsibility",
  "refundType": "https://schema.org/FullRefund",
  "returnPolicyUrl": "https://ledsone.co.uk/pages/return-policies"
}
```

## ProductGroup Template
```json
{
  "@type": "ProductGroup",
  "name": product.title,
  "variesBy": [product.options],
  "hasVariant": [ per variant: name, url, sku, image, gtin, additionalProperty, offers ]
}
```
