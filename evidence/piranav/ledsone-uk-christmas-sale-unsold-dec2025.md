# Evidence: LEDSone UK Christmas Sale — Unsold Products December 2025

**Date:** 2026-12-01
**Requirement ID:** LEDSONE-UK-2026-12-01-001
**Queryable:** YES

---

## Task

Pull all LEDSone UK active Shopify listings that were on sale (compare_price > price) in December 2025 but had zero Shopify UK orders during that month.

---

## Data Sources

| Source | Table | Filter |
|---|---|---|
| Listings | `listings.shopify_listings` | site=UK, channel=LEDSone, status=active, all_list=1, compare_price > price |
| Orders | `order_management.orders` + `order_item_info` | sub_source_id=104, order_date 2025-12-01 → 2025-12-31 |

**LEDSone UK Shopify sub_source_id = 104** (name: "ledsone", source_id: 3 = SHOPIFY)

---

## Results

| Metric | Value |
|---|---|
| Total unsold sale SKUs | **7,994** |
| Product types | 209 |
| Price range | £0.19 – £449.90 |
| Average sale price | £21.55 |
| Average discount | 20% |

---

## Product Type Breakdown (top 15)

| Product Type | Count | Avg Price | Avg Discount |
|---|---|---|---|
| Pendant Lighting | 1,319 | £29.22 | 17.5% |
| Ceiling and Pendant Lights | 906 | £24.89 | 17.8% |
| Wall Light | 703 | £17.27 | 17.5% |
| Lampshade | 276 | £9.94 | 19.7% |
| Cable | 240 | £12.84 | 23.7% |
| Lamp Holders | 220 | £8.49 | 14.7% |
| Ceiling Flush Lights | 202 | £16.88 | 13.2% |
| Bulb | 151 | £10.23 | 30.4% |
| Ceiling Lights & Chandeliers | 144 | £19.31 | 21.7% |
| Ceiling Rose | 139 | £6.29 | 21.9% |
| Pendant_Holder | 134 | £22.63 | 30.6% |
| Table Lighting | 131 | £21.53 | 14.0% |
| pendant lightss | 128 | £21.62 | 16.5% |
| Lamp Shade | 119 | £10.67 | 20.8% |
| Chandelier Light | 114 | £156.21 | 21.4% |

---

## Highest-Value Unsold (Top 5)

| SKU | Title | Sale Price | Discount |
|---|---|---|---|
| MBEX5570BMRPK | Mailing Bags 1000pk | £449.90 | 10% |
| LSCA800BF+LDC35E144BPK | 80cm Round Black Gold Chandelier | £295.99 | 8.6% |
| LS2CA800BF+LDMC35E1446PK | 80cm Rectangle Black Gold Chandelier | £284.39 | 10% |
| LSCA2L600SG+LDMC35E144GPK | 60cm Crystal Chandelier | £278.89 | 10% |
| LS2CA800SG+LDC35E1448PK | 800mm Crystal Chandelier | £278.59 | 24.5% |

---

## Report File

`reports/ledsone-uk/ledsone-uk-christmas-sale-unsold-dec2025.csv`
- 7,994 data rows + 1 header
- Columns: SKU, Title, Price (GBP), Compare Price (GBP), Discount %, Product Type, Quantity, Status, Listing URL

---

## Prompt File

`prompts/discovery/ledsone-uk-sale-unsold-products-dec2025.md`

---

## GitHub / Commit

Pending commit — AIOS docs to be committed to `piranavakanandigitweblanka-lgtm/piranav_aios`
