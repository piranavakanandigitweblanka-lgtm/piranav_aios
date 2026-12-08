# LEDSone UK — Live Technical SEO Audit
**Website:** https://ledsone.co.uk/  
**Date:** 2026-12-07  
**Audit type:** Read-only public investigation — Shopify platform, UK market  
**Prepared by:** Claude Code · sinrasu AIOS agent  
**Sampling method:** Foundation URLs + representative collection / product / blog / info pages + HTTP header inspection + structured data extraction via curl. PageSpeed Insights: NOT TESTED (API quota exhausted).

---

## REPORT 01 — Executive Summary

ledsone.co.uk is a technically solid Shopify e-commerce site with clean HTTPS, correct www→non-www canonicalisation, and well-implemented Product structured data with pricing, GTIN, SKU and return policy. The critical weaknesses are concentrated in three areas: (1) a corrupted, 3,205-line robots.txt with duplicated rule blocks that creates maintainability and crawler-interpretation risk; (2) an international SEO hreflang implementation with invalid `en: #` duplicate entries appearing alongside valid entries on every page; and (3) structured data issues including no `AggregateRating` on Product schema (blocking star ratings in search), breadcrumb JSON-LD exposing internal merchandising collection names like "50+orders" directly into Google's knowledge graph, and an `Organization.sameAs` array with empty string entries. Additionally, two widely-used collection URLs (`/collections/led-panel-lights`, `/collections/led-strip-lights`) return 404, suggesting broken navigation paths that may have originated from SEO-focused URL changes without redirects.

**Total URLs discovered:** 41 child sitemaps. Product URLs from sitemap_products_1 alone: appears to include thousands. Total estimated: 5,000–15,000 product URLs across 6 partitioned sitemaps.  
**URLs successfully inspected:** 14 (homepage, 2 collections, 2 products, 1 blog article, 1 about page, robots.txt, sitemap index, 5 sitemap child files spot-checked, ledsone.nl hreflang return).

**Major weaknesses:**
- Robots.txt is 3,205 lines with duplicated User-agent blocks (Shopify generation error)
- Hreflang has duplicate invalid `en: #` tags on every page alongside valid tags
- No `AggregateRating` on Product schema — blocking rich result star ratings
- Breadcrumb schema exposes internal collection names ("50+orders", "ALL PRODUCTS") to Google
- `/collections/led-panel-lights` and `/collections/led-strip-lights` return 404
- Internal app collection `recommended-products-seguno` is indexable with no noindex tag and appears in sitemap
- `Organization.sameAs` array contains empty string `""` entries — invalid schema
- HSTS max-age only 91 days (7,889,238s) — below 1-year best practice

**Highest-priority risks:**
1. Hreflang invalid `en: #` entries — may cause hreflang to be ignored or misinterpreted by Google
2. No AggregateRating on Product schema — direct loss of star-rating rich results
3. Breadcrumb schema exposing "50+orders" — confusing to Google; may affect product categorisation signals

---

## REPORT 02 — Technical SEO Scorecard

| Category | Weight | Score | Evidence | Notes |
|---|---|---|---|---|
| Crawlability and indexability | 20 | 14 | www→non-www 301 ✓; HTTP→HTTPS ✓; 2× 404 collections; seguno collection indexed | Deductions for 404 collections and unguarded internal collections |
| Site architecture | 10 | 7 | Clean /collections/, /products/, /blogs/ URL structure; breadcrumb schema exposes internal names | URL patterns solid; breadcrumb implementation issue |
| Core Web Vitals and performance | 15 | NOT TESTED | PSI API quota exhausted; server edge is gcp-asia-southeast1 | UK users may see elevated TTFB from Asian edge |
| Canonical and duplicate URL management | 10 | 8 | Canonical present on all tested pages; www→non-www consistent; paginated self-canonicals acceptable | Minor: paginated pages not pointing to page 1 |
| Structured data | 10 | 5 | WebSite ✓; Organization ✓ (with flaws); Product+Offers ✓; BreadcrumbList ✓ (with flaws); Article ✓; no AggregateRating | Multiple quality issues even where schema is present |
| On-page technical SEO | 10 | 7 | Titles, meta descriptions, H1 present on all tested pages; 5 empty alt tags on homepage; H1 contains internal code `~3377` | Solid but minor issues |
| International SEO | 10 | 5 | Hreflang present on all page types; ledsone.nl return links confirmed ✓; duplicate `en: #` invalid entries; both `en` and `en-GB` for same URL | Implementation has known invalid entries |
| Robots.txt and sitemap | 5 | 3 | Sitemap index accessible ✓; lastmod dates present ✓; robots.txt 3,205 lines with duplicate blocks; internal collection in sitemap | Robots.txt quality is poor |
| JavaScript SEO | 5 | 4 | Shopify server-renders HTML; all metadata and structured data visible in raw HTML without JS | Strong SSR implementation |
| HTTPS and security | 5 | 4 | HTTPS ✓; HTTP→HTTPS 301 ✓; HSTS present but 91-day max-age; CSP ✓; X-Frame-Options: DENY ✓; X-Content-Type-Options ✓ | HSTS below best-practice max-age |
| **Total (scored categories)** | **85** | **57** | | Excluding 15 pts Performance (NOT TESTED) |

**Adjusted estimate (treating NOT TESTED performance as average 8/15):** ~65/100  
**Scored-only rating:** 57/85 = 67%

---

## REPORT 03 — Detailed Findings

---

### TSEO-UK-001
**Category:** Crawlability  
**Severity:** HIGH  
**Affected URLs:** https://ledsone.co.uk/collections/led-panel-lights, https://ledsone.co.uk/collections/led-strip-lights  
**Observation:** Both collection URLs return HTTP 404. These are commercially significant category names likely linked from internal navigation, external sources, or historical sitemaps.  
**Evidence:** `curl -s -o /dev/null -w "%{http_code}" https://ledsone.co.uk/collections/led-panel-lights` → `404`. Same for led-strip-lights.  
**SEO Impact:** 404 on linked collection pages wastes crawl budget, loses any inbound link equity, and delivers a poor user experience from any source linking to these paths.  
**Recommended fix:** Either restore the collections under these URLs, or implement 301 redirects to the correct replacement collection URLs.  
**Validation:** Confirm 301 response code from old URL → new collection URL.

---

### TSEO-UK-002
**Category:** Robots.txt  
**Severity:** HIGH  
**Affected URL:** https://ledsone.co.uk/robots.txt  
**Observation:** robots.txt is 3,205 lines long. The `User-agent: *` rule block is duplicated at least twice with identical Disallow directives. Duplicate AI bot entries also present (Google-Extended appears twice, PerplexityBot appears twice).  
**Evidence:** `curl robots.txt | wc -l` → 3205. Manual inspection confirms the entire Disallow block repeats from line ~44 onwards.  
**SEO Impact:** Bloated robots.txt with duplicated rules creates ambiguity. Some crawlers may misparse the file. Duplicate AI bot entries suggest the file has been edited manually and incorrectly over time.  
**Recommended fix:** Regenerate robots.txt via Shopify's native robots.txt.liquid override. Remove all duplicate blocks. Keep one `User-agent: *` block. Deduplicate AI bot entries.  
**Validation:** robots.txt line count under 200. No duplicate User-agent blocks.

---

### TSEO-UK-003
**Category:** International SEO  
**Severity:** HIGH  
**Affected URLs:** All pages tested (homepage, collection, product)  
**Observation:** Every page contains duplicate `en` hreflang entries — one valid (`en: https://ledsone.co.uk/collections/ceiling-lights`) and one invalid (`en: #`). The invalid `#` entries appear to be rendered by JavaScript or a secondary Shopify theme block and are invalid hreflang references.  
**Evidence:**
```
hreflang=en: https://ledsone.co.uk/collections/ceiling-lights   ← valid
hreflang=en: #                                                   ← INVALID
hreflang=es: #                                                   ← INVALID
hreflang=pl: #                                                   ← INVALID
hreflang=nl: #                                                   ← INVALID
```
**SEO Impact:** Google's hreflang parser encountering duplicate locale entries with invalid `#` values may ignore the entire hreflang set for the page. This could prevent correct language/region targeting for UK, Spanish, Polish and Dutch markets.  
**Recommended fix:** Identify and remove the theme block or app rendering the `#` alternate links. Only one `hreflang` entry per locale per page is permitted.  
**Validation:** View source on 3 page types. Confirm zero `hreflang="#"` entries.

---

### TSEO-UK-004
**Category:** Structured data  
**Severity:** HIGH  
**Affected URLs:** All product pages  
**Observation:** Product JSON-LD schema is present with Offers, pricing, SKU, GTIN and MerchantReturnPolicy — but `AggregateRating` is entirely absent from all tested product pages.  
**Evidence:** Full Product JSON-LD extracted from `/products/e27-4w-g80-dimmable-led-vintage-filament-classic-light-bulb` contains no `aggregateRating` property.  
**SEO Impact:** Without `AggregateRating`, product pages are ineligible for star-rating display in Google Shopping and organic rich results. The site has 8,353 verified reviews (noted in EEAT audit). This review data is not being surfaced in structured data.  
**Recommended fix:** Add `aggregateRating` to the Product JSON-LD block. Pull `ratingValue` and `reviewCount` from Shopify's native review metafields or the third-party review app (Trustpilot/Stamped).  
**Validation:** Google Rich Results Test on a product page shows eligible AggregateRating.

---

### TSEO-UK-005
**Category:** Structured data  
**Severity:** HIGH  
**Affected URLs:** Product pages (confirmed on 2 tested products)  
**Observation:** BreadcrumbList JSON-LD on product pages exposes internal merchandising collection names as the middle breadcrumb step. Product 1 shows: Home > **50+orders** > [Product Name]. Product 2 shows: Home > **ALL PRODUCTS** > [Product Name]. These are Shopify internal collections, not user-facing category names.  
**Evidence:**
```json
"itemListElement": [
  {"position": 1, "name": "Home", "item": "https://ledsone.co.uk"},
  {"position": 2, "name": "50+orders", "item": "https://ledsone.co.uk/collections/50-orders"},
  {"position": 3, "name": "Vintage LED Bulb E27 G80...", "item": "https://ledsone.co.uk/products/..."}
]
```
**SEO Impact:** Google uses BreadcrumbList to understand product categorisation. "50+orders" and "ALL PRODUCTS" as category signals give Google no meaningful product category context and may appear verbatim in search result breadcrumbs as confusing path labels.  
**Recommended fix:** Products should belong to a meaningful navigation collection. BreadcrumbList should reflect the primary SEO-relevant collection (e.g. "LED Bulbs" > "E27 Bulbs"). Fix the product's primary collection assignment in Shopify Admin.  
**Validation:** View BreadcrumbList JSON-LD on product pages. Confirm collection names are user-facing category names.

---

### TSEO-UK-006
**Category:** Crawlability / Indexability  
**Severity:** HIGH  
**Affected URL:** https://ledsone.co.uk/collections/recommended-products-seguno  
**Observation:** Internal app collection `recommended-products-seguno` (from the Seguno email marketing app) returns HTTP 200, has no noindex tag, has a canonical pointing to itself, and appears in `sitemap_collections_1.xml`. It is fully indexable by Google.  
**Evidence:** `curl` → 200. `<meta robots>` → absent. Canonical: `https://ledsone.co.uk/collections/recommended-products-seguno`. Present in sitemap with lastmod 2026-12-07.  
**SEO Impact:** Crawl budget spent on internal app collections. Google may index a page titled "Recommended products (Seguno)" which provides no user value and may dilute site quality signals.  
**Recommended fix:** Add `<meta name="robots" content="noindex, nofollow">` to this collection. Also exclude from sitemap via Shopify's `robots.txt.liquid` by disallowing the specific path.  
**Validation:** View source shows noindex meta tag. Sitemap no longer includes this URL.

---

### TSEO-UK-007
**Category:** Structured data  
**Severity:** MEDIUM  
**Affected URL:** https://ledsone.co.uk/ (Organization schema)  
**Observation:** Organization JSON-LD contains `sameAs` array with multiple empty string `""` entries.  
**Evidence:**
```json
"sameAs": [
  "",
  "https://www.facebook.com/LEDSoneLTD",
  "https://uk.pinterest.com/ledsoneuk/",
  "", "", "", "", "", ""
]
```
7 of 9 entries are empty strings. Only Facebook and Pinterest are populated.  
**SEO Impact:** Empty sameAs entries are schema validation errors. Google's structured data parser may flag these. More importantly, the company's LinkedIn, YouTube, Twitter/X and other profiles — if they exist — are not linked, reducing entity authority in Google's knowledge graph.  
**Recommended fix:** Remove all empty string entries from sameAs. Add full URLs for LinkedIn company page, YouTube channel, and any other official social profiles.  
**Validation:** Schema validator shows zero validation errors on Organization block.

---

### TSEO-UK-008
**Category:** Structured data  
**Severity:** MEDIUM  
**Affected URLs:** Product pages  
**Observation:** Product JSON-LD has `"dateModified": null` — the field is present but set to null rather than a valid ISO 8601 date.  
**Evidence:** `"dateModified": null` in Product schema on tested product.  
**SEO Impact:** `dateModified: null` is a schema validation warning. Google uses modification dates as a freshness signal. Null values provide no freshness signal and may flag in Rich Results Test.  
**Recommended fix:** Populate `dateModified` with the product's actual `updated_at` Liquid variable: `"dateModified": "{{ product.updated_at | date: '%Y-%m-%dT%H:%M:%SZ' }}"`.  
**Validation:** `dateModified` shows a valid ISO date string in product JSON-LD.

---

### TSEO-UK-009
**Category:** International SEO  
**Severity:** MEDIUM  
**Affected URLs:** All pages  
**Observation:** Both `en` and `en-GB` hreflang entries point to the same URL (`https://ledsone.co.uk/`). Google recommends using the most specific locale code and not duplicating with a generic one.  
**Evidence:**
```
en-GB: https://ledsone.co.uk/
en: https://ledsone.co.uk/
x-default: https://ledsone.co.uk/
```
All three point to the same URL.  
**SEO Impact:** Redundant but not harmful on its own. However, combined with the invalid `en: #` entries (TSEO-UK-003), the multiple `en` entries increase the chance of hreflang being ignored entirely.  
**Recommended fix:** Retain `en-GB` and `x-default` pointing to ledsone.co.uk. Remove the generic `en` entry if it duplicates en-GB. Align with the resolution of TSEO-UK-003.  
**Validation:** One `en-GB` entry and one `x-default` per page. No generic `en` duplicate.

---

### TSEO-UK-010
**Category:** On-page technical SEO  
**Severity:** MEDIUM  
**Affected URL:** https://ledsone.co.uk/products/e27-4w-g80-dimmable-led-vintage-filament-classic-light-bulb  
**Observation:** H1 tag ends with `~3377` — an internal product code or sequence number that has leaked into the visible heading and into Product schema `name`.  
**Evidence:** `H1: Vintage LED Bulb E27 G80 Dimmable 4W Globe Light Warm White ~3377`  
**SEO Impact:** `~3377` is meaningless to users and search engines. It may confuse title matching and reduce click-through rate if it surfaces in search snippets.  
**Recommended fix:** Audit all product titles for appended internal codes (tilde + number pattern). Remove from product titles in Shopify Admin.  
**Validation:** H1 on affected products contains no `~` followed by digits.

---

### TSEO-UK-011
**Category:** Robots.txt  
**Severity:** MEDIUM  
**Affected URL:** https://ledsone.co.uk/robots.txt  
**Observation:** robots.txt Sitemap directive references `https://ledsone.co.uk/sitemap.xml` (non-www, correct canonical). Additionally, blog tag pages (`/blogs/new/tagged/`) are disallowed in robots.txt. These URLs also return 404 when tested. This creates a double-block (blocked + dead) which is not harmful but signals legacy cleanup is needed.  
**Evidence:** `Disallow: /blogs/new/tagged/` present in robots.txt. `curl /blogs/new/tagged/` → 404.  
**SEO Impact:** No active crawl impact, but it indicates robots.txt rules have not been cleaned up after URL changes.  
**Recommended fix:** Remove Disallow directives for URLs that no longer exist. Keep only directives that protect live, accessible paths.  
**Validation:** No Disallow rules pointing to 404 paths.

---

### TSEO-UK-012
**Category:** HTTPS and security  
**Severity:** MEDIUM  
**Affected URL:** https://ledsone.co.uk/  
**Observation:** `Strict-Transport-Security` header is present with `max-age=7889238` (~91 days). Google and Mozilla recommend 1 year (31,536,000 seconds). No `includeSubDomains` or `preload` directive present.  
**Evidence:** Response header: `strict-transport-security: max-age=7889238`  
**SEO Impact:** Short HSTS max-age means browsers re-verify HTTPS status more frequently. Without `preload`, the site is not eligible for HSTS preloading. Not an immediate SEO risk but a security hygiene gap.  
**Recommended fix:** Increase HSTS max-age to 31536000 (1 year). Add `includeSubDomains` if all subdomains support HTTPS. This is a Shopify platform setting — may require Shopify support.  
**Validation:** Response header shows `max-age=31536000`.

---

### TSEO-UK-013
**Category:** Canonical and duplicate URL management  
**Severity:** MEDIUM  
**Affected URL:** https://ledsone.co.uk/collections/ceiling-lights?page=2 (and all paginated pages)  
**Observation:** Paginated collection pages (e.g. `?page=2`) have self-referencing canonicals pointing to the paginated URL itself, not to page 1. Title tags append "– Page 2". No noindex on paginated pages.  
**Evidence:** `canonical: https://ledsone.co.uk/collections/ceiling-lights?page=2`  
**SEO Impact:** Paginated pages compete with page 1 for index positions. The "– Page 2" title suffix is visible and unhelpful. This is Shopify's default behaviour and acceptable, but adding noindex on pages 2+ is a valid alternative to consolidate link equity to page 1.  
**Recommended fix (optional):** Add `noindex` to paginated pages beyond page 1 to consolidate crawl equity. Alternatively, verify via GSC that paginated pages are not consuming significant crawl budget.  
**Validation:** Paginated pages either have noindex or confirmed low crawl frequency in GSC.

---

### TSEO-UK-014
**Category:** On-page technical SEO  
**Severity:** LOW  
**Affected URL:** https://ledsone.co.uk/  
**Observation:** 5 `<img>` tags on the homepage have empty `alt=""` attributes.  
**Evidence:** Python regex on homepage HTML: `empty_alt count: 5`  
**SEO Impact:** Empty alt attributes on decorative or structural images are acceptable. If any of the 5 contain content (product images, section headers), this is a missed keyword opportunity and accessibility failure.  
**Recommended fix:** Audit the 5 empty-alt images. Add descriptive alt text to any that are content images.  
**Validation:** All content images have non-empty alt attributes.

---

### TSEO-UK-015
**Category:** Structured data  
**Severity:** LOW  
**Affected URL:** Organization schema (homepage and sitewide)  
**Observation:** Organization schema `logo` and `image` properties use protocol-relative URLs (`//ledsone.co.uk/cdn/...`) rather than absolute HTTPS URLs.  
**Evidence:** `"logo": "//ledsone.co.uk/cdn/shop/files/electrical_parts_shop_near_me.webp?v=1781055317"`  
**SEO Impact:** Protocol-relative URLs are valid but not recommended for structured data. Schema validators may flag them. `https://` is explicitly preferred.  
**Recommended fix:** Replace `//` with `https://` in logo and image properties in the Organization JSON-LD block.  
**Validation:** Schema validator shows no warnings on logo URL.

---

### TSEO-UK-016 (PASS)
**Category:** HTTPS / Redirects  
**Severity:** PASS  
**Observation:** HTTP→HTTPS redirect confirmed (301). www→non-www redirect confirmed (301). No redirect chains observed.  
**Evidence:** `curl http://ledsone.co.uk/` → 301 → `https://ledsone.co.uk/` (direct, single hop). `curl https://www.ledsone.co.uk/` → 301 → `https://ledsone.co.uk/`.

---

### TSEO-UK-017 (PASS)
**Category:** JavaScript SEO  
**Severity:** PASS  
**Observation:** Shopify server-renders all critical page content. Title, meta description, H1, canonical, hreflang and all JSON-LD structured data are present in the raw HTML before JavaScript execution.  
**Evidence:** All metadata extracted via raw curl without rendering.

---

### TSEO-UK-018 (PASS)
**Category:** On-page technical SEO  
**Severity:** PASS  
**Observation:** Title tags, meta descriptions, H1 headings, and canonical tags are present on all 7 HTML pages tested (homepage, 2 collections, 2 products, 1 blog, 1 about page).  
**Evidence:** Python extraction via curl confirmed all fields populated.

---

### TSEO-UK-019 (PASS)
**Category:** Structured data — Article  
**Severity:** PASS  
**Observation:** Blog article JSON-LD (`@type: Article`) is present with `author.name: Dilshad Hashideen` (a real named person), `datePublished`, `dateModified`, `headline`, `image`, and `publisher`. This is correctly implemented for the tested article.  
**Note:** The EEAT audit identified "DM intern" and "led web" bylines in visible page content — this may not be consistent across all articles. Only one article was tested here.

---

### TSEO-UK-020 — NOT TESTED
**Category:** Core Web Vitals and Performance  
**Severity:** NOT TESTED  
**Reason:** Google PageSpeed Insights API returned 429 quota exhaustion on the shared anonymous API key. Test requires either a personal API key or manual PSI run.  
**Additional observation:** Response headers show `x-dc: gcp-asia-southeast1,gcp-us-west1` — the site's Cloudflare/Shopify edge is serving from Southeast Asia for this audit's originating IP. UK users should be served from European edge nodes; this requires verification via a UK-based tool (e.g. WebPageTest with London agent).  
**Recommended next step:** Run PSI manually at https://pagespeed.web.dev/?url=https://ledsone.co.uk/ for both mobile and desktop. Run WebPageTest from London.

---

## REPORT 04 — URL Inspection Table

| URL | Status | Canonical | Title present | H1 present | Meta Desc | Noindex | Notes |
|---|---|---|---|---|---|---|---|
| https://www.ledsone.co.uk/ | 301 → non-www | — | — | — | — | — | Redirects to https://ledsone.co.uk/ |
| https://ledsone.co.uk/ | 200 | ✓ self | ✓ | ✓ UK's Best Vintage & LED Lights | ✓ | NO | 2 JSON-LD blocks; 7 hreflang tags; 5 empty alt imgs |
| http://ledsone.co.uk/ | 301 → HTTPS | — | — | — | — | — | Correct HTTP→HTTPS redirect |
| https://ledsone.co.uk/collections/ceiling-lights | 200 | ✓ self | ✓ | ✓ | ✓ | NO | 5 JSON-LD blocks; hreflang present with invalid `en: #` |
| https://ledsone.co.uk/collections/led-panel-lights | 404 | — | — | — | — | — | **BROKEN** — no redirect |
| https://ledsone.co.uk/collections/led-strip-lights | 404 | — | — | — | — | — | **BROKEN** — no redirect |
| https://ledsone.co.uk/collections/recommended-products-seguno | 200 | ✓ self | ✓ Recommended products (Seguno) | — | — | NO | **Internal app collection — should be noindexed** |
| https://ledsone.co.uk/collections/50-orders | 200 | — | — | — | — | — | Internal merchandising collection; appears in breadcrumbs |
| https://ledsone.co.uk/products/e27-4w-g80-dimmable-led-vintage-filament-classic-light-bulb | 200 | ✓ self | ✓ | ✓ (contains `~3377`) | ✓ | NO | 5 JSON-LD blocks; Product+Offers+GTIN ✓; no AggregateRating; breadcrumb shows "50+orders" |
| https://ledsone.co.uk/products/ceiling-rose-pendant-light-lamp-fitting | 200 | ✓ self | ✓ | ✓ | — | — | Breadcrumb shows "ALL PRODUCTS" |
| https://ledsone.co.uk/blogs/new/how-energy-saving-light-bulbs-save-both-energy-and-money | 200 | ✓ self | ✓ | ✓ | ✓ | NO | Article JSON-LD with real author (Dilshad Hashideen) ✓ |
| https://ledsone.co.uk/pages/about-us | 200 | ✓ self | ✓ About Us | ✓ | ✓ | NO | Generic H1 "About Us" |
| https://ledsone.co.uk/robots.txt | 200 | — | — | — | — | — | 3,205 lines; duplicate blocks |
| https://ledsone.co.uk/sitemap.xml | 200 | — | — | — | — | — | Sitemap index; 41 child sitemaps; en/es/pl/nl |

---

## REPORT 05 — Prioritised Recommendations

### Priority 1 — Critical: Fix immediately

**P1-A: Restore or redirect 404 collection URLs**  
`/collections/led-panel-lights` and `/collections/led-strip-lights` return 404. Implement 301 redirects to the correct replacement collection URLs immediately. These are commercially significant category paths.  
*Effort: 15 min | File: Shopify URL Redirects*

**P1-B: Fix hreflang `en: #` invalid entries**  
Every page has invalid `hreflang="en" href="#"` (and es, pl, nl equivalents) alongside valid entries. Identify the theme block or app rendering these and remove it. This is likely a Shopify Markets or currency selector component injecting blank alternate links.  
*Effort: 1–2 hours | File: theme.liquid or currency-selector snippet*

---

### Priority 2 — High: Fix this month

**P2-A: Add AggregateRating to Product JSON-LD**  
Pull review count and average rating from the review app metafields and inject into the Product schema `aggregateRating` block. This directly unlocks star-rating rich results.  
*Effort: 2–4 hours | File: product JSON-LD snippet in theme*

**P2-B: Fix BreadcrumbList — replace internal collection names**  
Products showing "50+orders" or "ALL PRODUCTS" in breadcrumbs need their primary collection reassigned in Shopify Admin to a meaningful navigation collection. The breadcrumb JSON-LD will update automatically once the product's primary collection is correct.  
*Effort: 1–2 days (bulk product update) | Shopify Admin + bulk CSV*

**P2-C: Noindex internal app collections**  
Add `noindex` to `recommended-products-seguno` and any other internal app/merchandising collections. Exclude from sitemap.  
*Effort: 2 hours | Shopify collection settings or theme conditional*

**P2-D: Regenerate robots.txt**  
3,205 lines with duplicate blocks is a Shopify generation error. Use `robots.txt.liquid` to output a clean, deduplicated file. Remove duplicate AI bot blocks.  
*Effort: 1–2 hours | robots.txt.liquid*

**P2-E: Fix Organization.sameAs empty strings**  
Remove empty `""` entries from Organization JSON-LD sameAs array. Add LinkedIn, YouTube and other official profiles.  
*Effort: 30 min | Organization schema snippet*

---

### Priority 3 — Medium: Fix this quarter

**P3-A: Fix `dateModified: null` in Product schema**  
Replace null with `{{ product.updated_at | date: '%Y-%m-%dT%H:%M:%SZ' }}`.

**P3-B: Remove internal code `~3377` from product H1/titles**  
Audit all products for tilde+number appended to titles. Remove via Shopify bulk editor.

**P3-C: Increase HSTS max-age to 1 year**  
Request Shopify support to increase `Strict-Transport-Security max-age` to 31,536,000.

**P3-D: Audit paginated collection pages**  
Decide whether to noindex pages 2+ or confirm GSC shows acceptable crawl budget usage.

**P3-E: Resolve duplicate en / en-GB hreflang entries**  
After fixing P1-B, retain only `en-GB` and `x-default`. Remove generic `en` if it duplicates en-GB.

---

### Priority 4 — Low: Optimise when possible

**P4-A: Fix protocol-relative URLs in Organization logo/image schema → use `https://`**  
**P4-B: Audit 5 empty alt attributes on homepage images**  
**P4-C: Remove robots.txt Disallow rules pointing to 404 paths**

---

## REPORT 06 — Audit Limitations

| Item | Reason | Required for full test |
|---|---|---|
| Core Web Vitals (CrUX field data) | Requires Google Search Console — NOT available in this audit | GSC access or PageSpeed Insights with API key |
| Lighthouse lab scores (LCP, CLS, INP, FCP) | PSI API quota exhausted | Manual run at pagespeed.web.dev or fresh API key |
| UK-specific TTFB | Audit run from non-UK IP; edge node was gcp-asia-southeast1 (SIN) | WebPageTest with London agent |
| Google index status | Cannot confirm any page is actually indexed by Google | Google Search Console |
| Crawl frequency and crawl budget | Cannot observe Googlebot's actual crawl behaviour | Google Search Console > Crawl Stats |
| All product pages (title/meta quality at scale) | Only 2 product pages inspected | Screaming Frog crawl of all product URLs |
| All collection pages | Only 1 collection inspected; `/led-panel-lights` returned 404 | Full crawl |
| Shopify Admin (noindex settings) | No admin access | Shopify Admin |
| Internal search result pages | `/search` blocked by robots.txt — not crawlable | N/A |
| Paginated pages beyond page 2 | Not inspected | Full crawl |
| All 147 blog articles | Only 1 article tested; byline consistency unknown at scale | Full crawl + visual inspection |
| All hreflang return links (es, pl paths) | ledsone.nl return links confirmed ✓; /es, /pl, /nl paths not individually tested | Screaming Frog hreflang validator |

**Sampling method:** Representative page-type sampling (1 homepage, 1 collection, 2 products, 1 blog, 1 info page) plus foundation files (robots.txt, sitemap index, 2 child sitemaps). Sample covers 14 URLs of an estimated 5,000–15,000 total product URLs.

**This is a sample audit, not a complete website audit.**

---

*Audit completed: 2026-12-07 | Prepared by: Claude Code sinrasu AIOS agent | Read-only — no production changes made*
