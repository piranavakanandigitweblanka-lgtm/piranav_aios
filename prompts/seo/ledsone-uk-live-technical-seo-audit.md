---
name: ledsone-uk-live-technical-seo-audit
description: Full live technical SEO audit of ledsone.co.uk — read-only public investigation covering crawlability, indexability, URL architecture, on-page technical SEO, structured data, Core Web Vitals, mobile SEO, international SEO, JavaScript rendering, and HTTPS security. 100-point scorecard. Shopify platform. UK market.
metadata:
  type: prompt
  category: seo
  website: https://www.ledsone.co.uk/
  platform: Shopify
  market: UK
  created: 2026-12-07
---

## Objective

Perform a comprehensive, read-only technical SEO audit of ledsone.co.uk (Shopify, UK market).

Audit scope:
- Crawlability and indexability
- URL architecture
- On-page technical SEO (title, meta, H1, images, internal links)
- Structured data (Organization, Product, BreadcrumbList, Article, FAQPage)
- Core Web Vitals and performance (LCP, INP, CLS, FCP) — distinguish CrUX field data from Lighthouse lab data
- Mobile SEO
- International SEO (hreflang, UK English targeting, FR/DE market references)
- JavaScript rendering
- HTTPS and security headers

## Safety constraints

READ-ONLY. Do not modify any Shopify files, admin, robots.txt, sitemap, tracking, schema, or production config.
Use only public HTTP GET/HEAD requests and publicly accessible tools.
Mark anything requiring authenticated access as NOT TESTED.

## Methodology

1. Inspect homepage, robots.txt, sitemap.xml
2. Discover publicly accessible URLs
3. Crawl representative page types (homepage, product, collection, blog, info pages)
4. Check technical SEO elements and HTTP responses
5. Run performance tests (PageSpeed Insights / Lighthouse)
6. Validate structured data and international SEO
7. Consolidate and report

## Scoring (100 points)

| Category | Weight |
|---|---|
| Crawlability and indexability | 20 |
| Site architecture | 10 |
| Core Web Vitals and performance | 15 |
| Canonical and duplicate URL management | 10 |
| Structured data | 10 |
| On-page technical SEO | 10 |
| International SEO | 10 |
| Robots.txt and sitemap | 5 |
| JavaScript SEO | 5 |
| HTTPS and security | 5 |

## Finding classification

CRITICAL / HIGH / MEDIUM / LOW / PASS / NOT TESTED

Each finding must include: Finding ID, Category, Severity, Affected URL(s), Observation, Evidence, SEO Impact, Recommendation, Validation Method.

## Deliverables

- Report 01: Executive Summary
- Report 02: Technical SEO Scorecard
- Report 03: Detailed Findings
- Report 04: URL Inspection
- Report 05: Prioritised Recommendations
- Report 06: Audit Limitations

## AIOS auto-update

Save findings to: evidence/audits/ and reports/ledsone-uk/
Update closure/README.md and PROMPT_REGISTER.md after completion.
