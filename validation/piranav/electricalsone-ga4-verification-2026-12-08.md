# Validation — Electricalsone GA4 Revenue Tracking Verification (2026-12-08)

**Req ID:** ES-GA4-2026-12-08-001

| # | Check | Result |
|---|---|---|
| 1 | GA4 integration identified on Shopify (Google & YouTube app → G-2J8HTMWT2Q) | PASS |
| 2 | Both GA4 streams "Data collection active in past 48 hours" | PASS |
| 3 | Ecommerce funnel events present in 433058040 (view → cart → purchase → revenue) | PASS |
| 4 | GA4 transaction sum = report total (9 rows = £1,339.42) | PASS |
| 5 | No purchase double counting (273432321 = 433058040 purchases & revenue) | PASS |
| 6 | All 6 Shopify-vs-GA4 order gaps explained (2 Shop app, 4 no conversion data) | PASS |
| 7 | ES3586 / ES3588 recheck after GA4 processing (9–10 Dec) | PENDING |
| 8 | Reporting service account has Viewer on 433058040 | OPEN |
| 9 | Rows for 433058040 in `ga4_organic_landing_page_revenue` | FAIL (0 rows as of 2026-12-06 load) |
| 10 | Word doc generated: 14 images, 10 tables, all sections present (python-docx read-back) | PASS |
| 11 | Customer PII redacted on screenshots 11–14 (visual check) | PASS |
| 12 | Screenshot count: 14 originals = 14 copies, chronological order 09:10 → 09:50 | PASS |

**Summary:** 9 PASS · 1 PENDING · 1 OPEN · 1 FAIL (DB load — blocked on access)
