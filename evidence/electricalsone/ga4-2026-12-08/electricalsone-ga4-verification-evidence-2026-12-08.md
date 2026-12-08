# Evidence — Electricalsone GA4 Revenue Tracking Verification (2026-12-08)

**Req ID:** ES-GA4-2026-12-08-001 · **Bot task:** BOT-20261126-ORGANIC-ES-GA4-01
**Prompt:** `prompts/discovery/electricalsone-ga4-organic-revenue-verification.md`
**Report:** `reports/electricalsone/electricalsone-ga4-revenue-tracking-verification-2026-12-08.md` + `.docx`

## 1. DB query (Postgres connector, source `order_management_copy`, read-only)

```sql
select property_id, count(*) n, min(date_start), max(date_end), max(run_date)
from google_search_console.ga4_organic_landing_page_revenue group by 1;
```
| property_id | rows | min | max | last_run |
|---|---|---|---|---|
| 408110563 | 1,121,218 | 2026-03-12 | 2026-12-06 | 2026-12-06 |
| 431077345 | 11,071 | 2026-07-08 | 2026-12-06 | 2026-12-06 |

431077345 top landing pages = bathroom scales, wall clocks, drywall mesh → not electricalsone.
Note: table is NOT reachable via ledsone-db-mcp (`ledsone` / `ph_dashboard` have no ga4 tables).

## 2. Live tag scan (curl, public pages)
- `https://electricalsone.co.uk/` IDs: G-2J8HTMWT2Q ×12, G-03Z7F2C3X7 ×8, AW-16583580616 ×9, GTM-5M9B69L ×2
- Google & YouTube web pixel (id 621740187) `google_tag_ids`: G-2J8HTMWT2Q, AW-16583580616, GT-TX2RBVWC, G-03Z7F2C3X7; purchase targets include MC-HVPE6BZEFT
- `gtm.js?id=GTM-5M9B69L`: contains G-03Z7F2C3X7 + events purchase, add_to_cart, begin_checkout, view_item, page_view
- Local theme `shopify_projects/electricalsone-theme/layout/theme.liquid`: GTM-5M9B69L active (L20–26); AW gtag (L11–19) and GTM-KRNTPDD8 noscript (L251) commented out

## 3. Screenshots (originals: `C:\Users\PC\Pictures\Screenshots`, copies redacted here)
| # | File | Original | Shows |
|---|---|---|---|
| 01 | 01-ga4-account-properties.png | 091001 | Account 197758311: props 273432321, 433058040 |
| 02 | 02-ga4-stream-273432321.png | 091136 | G-03Z7F2C3X7, active |
| 03 | 03-ga4-stream-433058040.png | 092914 | G-2J8HTMWT2Q, active |
| 04 | 04-shopify-google-youtube-app.png | 093217 | App → GA G-2J8HTMWT2Q, Ads 2786236184, MC 5371183714 |
| 05 | 05-ga4-433058040-ecommerce.png | 093435 | 1,734 / 127 / 119 / £1,339.42 |
| 06 | 06-ga4-433058040-transactions.png | 093543 | 9 transactions £1,339.42 |
| 07 | 07-shopify-analytics-summary.png | 093746 | 306 sessions, £1,567, 15 orders, 2.94% |
| 08 | 08-ga4-273432321-ecommerce.png | 093939 | 1,341 / 127 / 119 / £1,339.42 |
| 09 | 09-ga4-433058040-transactions-full.png | 094340 | all 9 transaction IDs |
| 10 | 10-shopify-orders-by-channel.png | 094559 | 15 orders, ES3580/ES3582 = Shop |
| 11 | 11-order-ES3575.png | 094811 | ID 6760010416283, no conversion details |
| 12 | 12-order-ES3576.png | 094850 | ID 6765657850011, no conversion details |
| 13 | 13-order-ES3586.png | 094927 | 7 Dec 18:15, no conversion details |
| 14 | 14-order-ES3588.png | 095005 | 7 Dec 23:05, no conversion details |

PII redaction: customer name/email/address panels on 11–14 covered with grey box (PIL), verified visually.

## 4. Corrections made during session
- Initial hypothesis "G-03Z7F2C3X7 double counts purchases (app + GTM)" — **disproved** by Fig 5 vs Fig 8 (identical purchases/revenue).

## 5. Changes made
None to GA4, GTM, Shopify or theme. Read-only session + report generation.
