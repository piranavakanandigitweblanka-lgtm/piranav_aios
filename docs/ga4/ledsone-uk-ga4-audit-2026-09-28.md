# GA4 Audit — LEDSone UK
**Date:** 28 September 2026
**Prepared by:** Piranavakanan Lingeswaran
**Property:** LEDSone neww — 408110563
**Store:** ledsone.co.uk
**Source file:** `C:\Users\PC\Downloads\Ga4 audit.docx` (original Word doc)

---

## 1a. Shopify Apps

**Apps (Settings > Apps):**
Flow, Translate & Adapt, Messaging, Forms, Alt Text Updater, Klaviyo: Email Marketing & SMS, Essential Upsell, Sales Data, Infinite Google Ads ($19.99/30 days), Shopify Claude Connector App, configurator-listing-push, Judge.me Reviews ($15.00/30 days), lighting-configurator, Trustpilot Reviews, SEOWILL – Redirects, Multifeeds ($20.95/30 days), Syncee for Suppliers, Spocket for Suppliers, Collective, Bundles, Order Printer, Search & Discovery, Order Printer (legacy)

**Sales Channels:**
Pinterest (Action needed), Online Store, Inbox, TikTok, Google & YouTube, Shop, Microsoft Channel, AppScenic, Point of Sale, Faire, Collective: Supplier, Buy Button, Facebook & Instagram

> Note: Simprosys not listed as an app — appears only as a custom pixel.

---

## 1b. Customer Events — All Pixels

All pixels are Connected.

| Pixel Type | Status | Data |
|---|---|---|
| Facebook & Instagram | App | Server + Web Optimized |
| Google & YouTube | App | Server + Web Optimized |
| Google ads conversion Tracking | Custom Web | — |
| Infinite Google Ads App | Web | Optimized |
| Judge.me Reviews | App | Web Always on |
| Klaviyo | App | Server + Web Optimized |
| Microsoft Channel | App | Web Optimized |
| Multifeeds | Custom Web | — |
| Pinterest | App | Server + Web Optimized Setup |
| Tracking Pixel | Custom Web | — |
| Simprosys Google Shopping Feed | Custom Web | — |
| TikTok | App | Server + Web Optimized |

---

### Custom Pixel 1 — Simprosys Google Shopping Feed
- Permission: Required (Marketing + Analytics + Preferences)
- Data sale: Qualifies as data sale — stops if customer opts out
- Code: Loads external JS from storage.googleapis.com — tracking logic hidden in external file
- Keywords found: G- ✗ | gtag ✗ | GTM- ✗ | dataLayer ✗ | purchase ✗ | checkout_completed ✗
- ⚠️ Warning: "Pixel will not track any customer behavior because it is not subscribed to any events"
- **GA4 risk: None visible**

---

### Custom Pixel 2 — Setup Tracking Pixel
- Permission: Required (Marketing + Analytics; Preferences unchecked)
- Data sale: Does not qualify as data sale
- Code: Loads external minified JS from scripts.tryscaleup.org (Google Ads pixel service)
- Keywords found: G- ✗ | gtag ✗ | GTM- ✗ | dataLayer ✗ | purchase ✗ | checkout_completed ✗
- ⚠️ Warning: "Pixel will not track any customer behavior because it is not subscribed to any events"
- **GA4 risk: None visible**

---

### Custom Pixel 3 — Multifeeds 🚨 HIGH RISK
- Permission: **NOT REQUIRED — "The pixel will always run" — ignores cookie consent**
- Data sale: Does not qualify as data sale
- GTM container found: **GTM-M77CFCHZ** (different from Infinite app's GTM-KJGF2S5Q)
- Keywords found: gtag ✓ | GTM- ✓ (GTM-M77CFCHZ) | dataLayer ✓ | purchase ✓ | checkout_completed ✓ | googletagmanager ✓
- Sends purchase event to dataLayer with transaction_id on checkout_completed via GTM-M77CFCHZ
- **What is inside GTM-M77CFCHZ is UNKNOWN — may send GA4 purchases**
- Fires for ALL visitors regardless of consent

---

### Custom Pixel 4 — Google ads conversion Tracking
- Permission: NOT REQUIRED — "The pixel will always run"
- Data sale: Does not qualify as data sale
- Keywords found: gtag ✓ | dataLayer ✓ | checkout_completed ✓ | googletagmanager ✓
- Sends: Google Ads conversion **AW-904743911/nbHfCN6N1doYEOeXta8D** ONLY — NO GA4
- Includes transaction_id (event.data.checkout.order.id) and value
- ⚠️ Same conversion label as Google & YouTube app → **Google Ads duplicate conversion**

---

### Custom Pixel 5 — Infinite Google Ads Pixel 🚨 HIGH RISK
- Permission: NOT REQUIRED — "The pixel will always run"
- Data sale: Qualifies as data sale — stops if customer opts out of data sale
- GTM container: **GTM-KJGF2S5Q** (confirmed from app settings)
- GA4 ID: **G-YXN7NVRK1K** (confirmed from app settings)
- Keywords found: gtag ✓ | GTM- ✓ | G- ✓ | dataLayer ✓ | purchase ✓ | checkout_completed ✓ | googletagmanager ✓
- Pushes purchase event to dataLayer with `ga4MeauserMentIdByInfinte: G-YXN7NVRK1K`
- **transaction_id: event.clientId — WRONG: sends browser client ID (UUID), NOT Shopify order ID**
- **Force-overrides consent: hardcodes analytics_storage: granted, ad_storage: granted for ALL users**
- ✅ Confirmed GA4 purchase sender — **DUPLICATES the Google & YouTube app**

---

## 1c. Google & YouTube App Settings

| Service | Account / ID |
|---|---|
| Google Analytics (GA4) | G-YXN7NVRK1K (labelled "LEDSone neww") |
| Google Ads | 4503486236 (LEDSone) |
| Google Merchant Center | 5308512543 |
| Google Business Profile | ledwebuk@gmail.com |

**Conversion event settings — checkout_completed sends to two destinations:**
1. G-Google Shopping App Purchase — GA4 via G-YXN7NVRK1K ✓
2. Custom destination: AW-904743911/nbHfCN6N1doYEOeXta8D — Google Ads

> ⚠️ The Google Ads label AW-904743911/nbHfCN6N1doYEOeXta8D is ALSO sent by the "Google ads conversion Tracking" custom pixel → **Google Ads duplicate conversion.**

Other settings: Enhanced conversions On, Customer Match On, Conversion measurement On.

---

## 1d. Infinite Google Ads App Settings

| Setting | Value |
|---|---|
| Google Ads Customer ID | LEDSone – 4503486236 |
| GTM Container ID | GTM-KJGF2S5Q |
| GTM Account ID | ledsone uk ltd – 4703145181 |
| Google Pixel ID | AW-904743911 |
| Purchase Label | -tomCMeM2KMbEOeXta8D |
| Add to Cart Label | vRI6CM2M2KMbEOeXta8D |
| Begin Checkout Label | obiOCMqM2KMbEOeXta8D |
| Page View Label | a7IbCPXF5aMbEOeXta8D |
| **GA4 Measurement ID** | **G-YXN7NVRK1K** |
| UET Bing Tag ID | (empty) |

Active pixel statuses: Dynamic Remarketing, Purchase, Add to Cart, Begin Checkout, Page View, Enhanced Conversions, Include Taxes and Shipping.

> ✅ Confirmed: Infinite app sends GA4 purchases to G-YXN7NVRK1K via GTM-KJGF2S5Q — same property as Google & YouTube app. **DUPLICATE.**

---

## 1e. Theme Code Search & App Embeds

| Search term | Result |
|---|---|
| G- | 5,083 hits in 364 files — all CSS/JS coincidences, no GA4 IDs |
| gtag | 6 hits in 3 files — CSS class names only, no GA4 code |
| GTM- | Not found ✓ |
| googletagmanager | Not found ✓ |
| checkout_completed | Not found ✓ |

**Confirmed: No Google tracking code is hard-coded in the theme.**

**App embeds active in live theme:**

| Embed | Status |
|---|---|
| Infinite Google Ads | ON |
| Broken link monitor (SEOWILL) | ON |
| Google site verifications (Multifeeds) | ON |
| Essential Upsell | ON |
| Klaviyo Onsite Javascript | ON |
| Judge.me | ON |
| Forms | ON |
| Online store chat (Inbox) | ON |
| Store widget (Google & YouTube) | Off |
| Lighting cart preview | Off |

> Note: Infinite Google Ads app embed ON — injects GTM-KJGF2S5Q on storefront pages (not checkout).

---

## 1f. Checkout Scripts & Cookie Banner

**Additional scripts (Settings > Checkout):**
```html
<!-- Google tag - Thank You Page -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-904743911"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-904743911');
  gtag('event', 'conversion', {
    'send_to': 'AW-904743911/-tomCMeM2KMbEOeXta8D',
    'value': {{ total_price | money_without_currency }},
    'currency': '{{ shop.currency }}',
    'transaction_id': '{{ order.order_number }}'
  });
</script>
```

> ⚠️ **THIS SCRIPT NO LONGER RUNS** — Shopify stopped Additional scripts on thank-you page for non-Plus stores on **26 Aug 2026**. Dead code.
> Would have sent `{{ order.order_number }}` as transaction_id (correct Shopify order number format).

**Cookie banner:**

| Setting | Value |
|---|---|
| Automated settings | On |
| Regions | Austria, Belgium + 19 others (21 total — EU/EEA + UK) |
| Style | Accept / Decline / Manage preferences |
| Position | Bottom center |

> Impact: UK visitors who click Decline are excluded from Required pixels. However, Multifeeds, Google ads conversion Tracking, and Infinite Google Ads Pixel have Permission: Not required — they fire for ALL visitors regardless.

---

## 1g. GA4 Property & Data Streams

**Property details:**

| Field | Value |
|---|---|
| Property name | LEDSone neww |
| Property ID | 408110563 ✓ |
| Reporting time zone | United Kingdom — GMT+00:00 |
| Currency | British Pound (£) ✓ |

**Data streams in property 408110563 — only ONE stream:**

| Stream URL | Stream ID | Measurement ID | Status |
|---|---|---|---|
| https://ledsone.co.uk/ | 6219544409 | G-YXN7NVRK1K | Active ✓ |

**Other properties checked:**

| Property name | Property ID | Measurement ID | Note |
|---|---|---|---|
| LEDSone neww | 408110563 | G-YXN7NVRK1K | Main property, active |
| Ledsone.co.uk – GA4 | 268394549 | G-9GSNSLTKM2 | Data collection NOT active |

> G-VBQNE13B1P location: UNKNOWN — not found in properties checked.
> Other accounts (Electricalsone 197758311, LEDSONE UK – A4 Analytics 339887409, ledsone_test 308114878) were not checked.

---

## 1h. Transaction ID Check

**Exploration:** Free-form | Last 7 days (24–30 Sep 2026) | Property 408110563
Rows: Transaction ID | Values: E-commerce purchases, Purchases, Purchase revenue | 500 rows | Sorted by E-commerce purchases descending.

| Transaction ID | E-commerce purchases | Purchases | Purchase revenue |
|---|---|---|---|
| (not set) | 24 | 24 | £1,269.73 |
| (blank) | 10 | 10 | £253.55 |
| UUID format (e.g. 00518d73-7927-4e85-97b6-79d13716bba9) | 1 each | 1 each | various |
| **TOTAL** | **1,664** | **1,664** | **£56,950.55** |

**Findings:**
- Purchases with "(not set)" transaction ID: 24 out of 1,664 (1.4%)
- Any transaction ID with 2+ purchases (duplicates)? NO — every UUID = exactly 1 purchase
- ID format: UUID (browser client IDs from Infinite Google Ads pixel `event.clientId`) — NOT Shopify order IDs
- Cannot be matched to Shopify orders

---

## Summary of Key Findings & Risks

### 🚨 Critical Issues

**1. GA4 Purchase Duplicate — Two senders to G-YXN7NVRK1K**
- Google & YouTube app (app pixel) → sends GA4 purchase ✓
- Infinite Google Ads app (custom pixel "Infinite Google Ads Pixel" via GTM-KJGF2S5Q) → also sends GA4 purchase to same G-YXN7NVRK1K
- **Result: every purchase counted twice in GA4 property 408110563**

**2. Wrong Transaction ID Format**
- Infinite Google Ads pixel sends `transaction_id: event.clientId` (UUID format)
- UUID IDs cannot be matched to Shopify orders
- Explains why GA4 data import has no usable transaction IDs

**3. Multifeeds GTM Container — Unknown GA4 Risk**
- Multifeeds loads GTM-M77CFCHZ (separate, uninspected container)
- Fires for ALL visitors (Permission: Not required)
- May send additional GA4 purchases — must be investigated

**4. Google Ads Duplicate Conversions**
- AW-904743911/nbHfCN6N1doYEOeXta8D sent by both Google & YouTube app AND Google ads conversion Tracking pixel
- Infinite app sends separate Google Ads conversions via GTM-KJGF2S5Q

**5. Consent Override by Infinite Google Ads Pixel**
- Force-sets `analytics_storage: granted` and `ad_storage: granted` for ALL users, overriding cookie consent

---

## Open Questions for URAI (at time of audit)

1. Which property does G-VBQNE13B1P belong to?
2. What tags are inside GTM-M77CFCHZ (Multifeeds container)? Does it send GA4 purchases?
3. What transaction_id does the Google & YouTube app send — Shopify order ID or another format?
4. Is property 268394549 (G-9GSNSLTKM2) still needed? Data collection is not active.

---

## Recommended Fix (pending URAI approval at time of audit)

- Keep Google & YouTube app as the **ONLY** GA4 purchase sender to property 408110563
- **Step: In Infinite app settings, clear the GA4 Measurement ID field (remove G-YXN7NVRK1K)**
- Investigate GTM-M77CFCHZ contents before deciding on Multifeeds pixel
- Do NOT change anything until URAI approves

---

## Stage 5 — Traffic Source Labels (To Do at time of audit)

Not yet completed. After URAI review:
- GA4 Admin > Data display > Channel groups — screenshot and note any custom channel groups
- Explore: Rows = Session source/medium + Session default channel group | Values = Sessions + Ecommerce purchases | Top 25 rows
- Ask Meta ads team which UTM parameters their ads use (utm_source / utm_medium)
- Send all findings to URAI

---

## AIOS Links
- **Evidence (Q1–Q5 bot answers):** `evidence/piranav/ledsone-uk-ga4-tracking-audit-conversions-bot-2026-11-30.md`
- **Validation:** `validation/piranav/ledsone-uk-ga4-tracking-audit-conversions-bot-validation-2026-11-30.md`
