# Evidence: LEDSone UK — Sold Dec 2025, Zero Sales 2026

**Date:** 2026-12-01
**Req ID:** LEDSONE-UK-2026-12-01-002
**Result:** PASS

---

## Task

Find LEDSone UK Shopify products that sold in December 2025 but had zero orders in 2026 (Jan 1 – Dec 1, 2026).

---

## Query Parameters

| Parameter | Value |
|---|---|
| Sub source | sub_source_id = 104 (LEDSone UK Shopify) |
| Sold-in period | 2025-12-01 to 2025-12-31 |
| Zero-sales check | 2026-01-01 to 2026-12-01 |
| Listing filter | site=UK, channel=LEDSone, all_list=1 |

---

## Results

| Metric | Value |
|---|---|
| Unique SKUs sold in Dec 2025 but not 2026 | 175 |
| Raw query rows (before dedup) | 206 |
| Duplicate rows (same SKU, multiple listings) | 31 |
| SKUs with NULL listing_title (delisted) | 22 |
| SKUs still active on site | 153 |

---

## Top 15 by Dec 2025 Qty Sold

| Rank | SKU | Dec 2025 Qty | Dec 2025 Orders | Product Type | Price |
|---|---|---|---|---|---|
| 1 | CRSF100BM+PHSH1PBRYB+LSDO400OR+ICST64E27 | 15 | 2 | Ceiling and Pendant Lights | £21.80 |
| 2 | WSWTBM+ICT45E2760 | 12 | 1 | (delisted) | — |
| 3 | ENC96 | 10 | 1 | Pendant Lighting | £20.19 |
| 4 | CRSF100BM+PHBL1PBRBM+SCRN70BM+WCBV62BM+ICST64E27 | 10 | 1 | Pendant Lighting | £18.49 |
| 5 | ENC3402 | 10 | 1 | Ceiling and Pendant Lights | £24.47 |
| 6 | ENC6526 | 8 | 1 | (delisted) | — |
| 7 | CRSF100CO+PHMU1PBRCO+LSDO210BC | 8 | 1 | pendant lightss | £14.30 |
| 8 | CRSF100CO+WSNW170CO+SCRN70CO+LSFT220CO | 6 | 1 | Wall Light | £15.89 |
| 9 | LHHGE27WH2PK | 6 | 2 | Lamp Holders | £5.39 |
| 10 | CCGNNWE362PK | 5 | 1 | Constant Current Transformer | £15.89 |
| 11 | PSOS5TBRGB+ICST64E27 | 5 | 3 | Pendant Lighting | £20.59 |
| 12 | CO332AGYFPK | 5 | 1 | Junction Boxes & Connectors | £8.45 |
| 13 | LSCO360BM2PK+RPR44WH2PK | 5 | 2 | Lampshade | £24.99 |
| 14 | CRSF120YB+WSRH230YB+LSMS320YE | 4 | 1 | Wall Light | £14.99 |
| 15 | CRSF2003RR+PHNW1RRR3PK | 4 | 1 | Pendant Lighting | £24.85 |

---

## Delisted SKUs (NULL listing_title) — 22 SKUs

These were sold in Dec 2025 but are no longer in the active catalogue:

| SKU | Dec 2025 Qty | Order Title (from order data) |
|---|---|---|
| WSWTBM+ICT45E2760 | 12 | Retro Oval Bulkhead Cage Wall Ceiling Mount |
| ENC6526 | 8 | Vintage Industrial Adjustable Glass Wall Sconce |
| PHUH1HETBM+SCRN70BM+LSGD280AR+LDMST64E274 | 4 | Modern Ceiling Pendant Glass Shade Cone |
| CRSF100BM+PHSH1PBRYB+SCRN70BM+LSPG250AR | 4 | Industrial Suspended Ceiling Lights |
| CRFF140BM+WSNW170BM+WCBNBM+ICST64E27 | 4 | Vintage Metal Dome Shade Wall Sconce |
| CRSF100BM+PHTT1PBRBM+LSCYRO120BM | 3 | Modern Crystal Pendant Light |
| CRSF100BM+PHRI1PBRYB+LSGD280AR+ICST64E27 | 3 | Modern Ceiling Pendant Glass Shade Bowl |
| CRFF5005BM+CL3B30BM2PK+CO122PCL2PK+LHTTAGU10BM5PK+LDGU10WD55PK | 3 | 5 Way LED Spotlight Black |
| ENC8807 | 3 | Modern Crystal Pendant Gold |
| CRSF120BC | 3 | Ceiling Rose Brushed Copper |
| CRSF100BB+PHCH1PBRBB+WCBCBB+LDMST64E274 | 2 | Bird Cage Pendant With Bulb |
| CRSF100FG+PHSH1HETYB+LSGD280AR+ICST64E27 | 2 | Modern Ceiling Pendant Glass Shade Bowl FG |
| ENC9101 | 2 | Shaded 2M Pulley Pendant Light Black |
| CRFF2008BM+PHNW2RBM8PK+SPUWBM8PK+SPWRBM8PK+ICST64E27408PK | 1 | 8 Light Spider Pendant |
| WLFSWDBM+WCWODVBM+ICST64E27 | 1 | Wood Hemp Rope Wall Lamp Diamond Shade 1 Pack |
| WLFSWDBM2PK+ICST64E272PK+WCWODVBM+WCBKHE | 1 | Wood Hemp Rope Wall Lamp 2 Pack |
| ENC8828 | 1 | Modern Crystal 3 Head Pendant Gold |
| ENC9083 | 1 | Shaded 2M Pulley Pendant Green |
| ENC9084 | 1 | Shaded 2M Pulley Pendant Red |
| ENC9085 | 1 | Shaded 2M Pulley Pendant Brushed Copper |
| LDCWE275+LDWWE2798PK | 1 | LED GLS 9W Bulb Warm White E27 |
| CRSF2003FG+WCCY1ROGD3PK+LDDTCE27123PK | 1 | Modern 3-Light Crystal Pendant Clear Glass |

---

## Output Files

| File | Description |
|---|---|
| `reports/ledsone-uk/ledsone-uk-sold-dec2025-not-sold-2026.csv` | Full deduplicated CSV — updated 2026-12-01 to include Shopify Product ID column |
| `prompts/discovery/ledsone-uk-sold-dec2025-not-sold-2026.md` | Reusable SQL prompt |
| `validation/piranav/ledsone-uk-sold-dec2025-not-sold-2026-validation.md` | Validation checks |

---

## Data Quality Notes

- Deduplication: LEFT JOIN on shopify_listings returned 206 rows for 175 unique SKUs. Kept highest dec2025_qty_sold row per SKU; preferred non-null listing_title on ties.
- Some compare_price < price anomalies present (data entry errors in Shopify, not real sales).
- Zero-sales check covers Jan 1 – Dec 1, 2026 only. Products that sold Dec 1–Dec 31, 2026 (future) are not captured.
