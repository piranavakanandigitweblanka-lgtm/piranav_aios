# Report: LEDSone UK — GA4 Tracking Audit
**Date:** 2026-11-30  
**Property:** LEDSone neww (408110563)  
**Period:** 1 Nov – 29 Nov 2026  
**Prepared by:** Piranav  
**Triggered by:** Conversions Bot weekly check-in (Discord — ledsone Engine)

---

## Overview

Total traffic in period: **231,926 sessions | 4,025 purchases | £150,142 revenue**

This audit investigated 4 tracking health issues raised by the Conversions Bot.

---

## Issue 1 — Meta Ads UTM Medium Misconfiguration

**Status: ACTION REQUIRED**

| Channel | Sessions | Purchases | Revenue |
|---|---|---|---|
| Paid Social (correctly tagged) | 504 | 24 | £873.75 |
| Unassigned Meta campaigns | ~499 | ~5 | ~£397 |

Meta paid ad campaigns are using **campaign names as the UTM medium** (e.g. ENC10232, PVC_Video, Conduit_Boxes_Video, Gangbox_Video) instead of `paid_social`. These sessions are falling into the Unassigned channel group and are invisible in Paid Social reporting.

**Impact:** Paid Social revenue and sessions are understated. Campaign performance cannot be accurately attributed.

**Fix:** Update UTM parameters on all Meta ad campaigns — set `utm_medium=paid_social`.

**Who owns this:** Muguntha (ads)

---

## Issue 2 — vintageinterior.co.uk Internal Referral Pollution

**Status: ACTION REQUIRED**

| Source | Sessions | Purchases | Revenue |
|---|---|---|---|
| listings.vintageinterior.co.uk | 637 | 0 | £0 |
| order.vintageinterior.co.uk | 294 | 0 | £0 |
| dm-dashboard.vintageinterior.co.uk | 13 | 0 | £0 |
| **Total** | **944** | **0** | **£0** |

vintageinterior.co.uk is an internal domain. 944 sessions per month are being recorded as external referrals, polluting referral channel data and inflating session counts.

**Impact:** Referral channel is overstated by 944 sessions/month with 0 conversion value.

**Fix:** Add all three subdomains to GA4 referral exclusion list in Admin → Data Streams → Configure tag settings → List unwanted referrals.

**Who owns this:** Piranav (tracking)

---

## Issue 3 — Bot Traffic in Direct Channel

**Status: ACTION REQUIRED — HIGH PRIORITY**

| Metric | Direct | Cross-network (benchmark) |
|---|---|---|
| Sessions | 135,748 (58% of total) | 56,905 (25%) |
| Avg session duration | **6 seconds** | 1m 30s |
| Engagement rate | 99.82% | 96.2% |
| Purchases | 308 | 2,488 |
| Conversion rate | **0.23%** | **4.37%** |
| Revenue | £13,749 | £86,427 |

Direct traffic accounts for 58% of all sessions but only 9% of revenue and 0.23% conversion rate. The 6 second average session is a primary bot indicator. For comparison, paid cross-network traffic generates 19x more revenue from less than half the sessions.

**Impact:** 
- Inflated total session counts make all rate metrics (CVR, engagement) appear lower than reality
- Real channel performance is being diluted
- Reporting to management is inaccurate

**Recommended fixes (in order):**
1. Enable GA4 built-in bot filtering — Admin → Data Streams → More tagging settings
2. Investigate IP sources of Direct traffic
3. Apply session duration filter in reports (exclude <5 seconds)

**Who owns this:** Piranav (tracking)

---

## Issue 4 — Unknown GA4 Property 431077345

**Status: IDENTIFIED**

The bot flagged property 431077345 as having 495k visits and only 43 orders — an extremely low conversion rate.

This property has been identified as:
- **Business:** Besbet Ltd
- **GA4 Account:** Besbet UK (account ID 305522188)
- **Property name:** Besbet Ltd (431077345)

This is a separate business with a separate GA4 account. The low conversion rate (43 orders from 495k sessions = 0.009%) requires a separate investigation for Besbet.

**Next step:** Raise as a separate Besbet tracking/conversion investigation task.

---

## Priority Action List

| Priority | Issue | Fix | Owner | Effort |
|---|---|---|---|---|
| 1 | Bot Direct traffic — 135k fake sessions | Enable GA4 bot filter | Piranav | 10 min |
| 2 | vintageinterior referral exclusion — 944 sessions/month | Add to referral exclusion list | Piranav | 5 min |
| 3 | Meta UTM medium — campaigns misclassified | Update utm_medium on Meta campaigns | Muguntha | 30 min |
| 4 | Besbet low CVR — 495k visits, 43 orders | Separate investigation | TBD | TBD |

---

## Channel Performance Summary (1 Nov – 29 Nov 2026)

| Channel | Sessions | Share | Purchases | Revenue | CVR |
|---|---|---|---|---|---|
| Direct | 135,748 | 58.5% | 308 | £13,749 | 0.23% |
| Cross-network | 56,905 | 24.5% | 2,488 | £86,427 | 4.37% |
| Organic Social | 13,617 | 5.9% | 301 | £13,547 | 2.21% |
| Organic Search | 9,753 | 4.2% | 275 | £11,009 | 2.82% |
| Unassigned | 6,581 | 2.8% | 358 | £16,054 | 5.44% |
| Paid Shopping | 5,438 | 2.3% | 133 | £3,336 | 2.45% |
| AI Assistant | 1,857 | 0.8% | 63 | £1,918 | 3.39% |
| Referral | 1,252 | 0.5% | 9 | £383 | 0.72% |
| Organic Shopping | 898 | 0.4% | 49 | £1,944 | 5.46% |
| Paid Social | 504 | 0.2% | 24 | £873 | 4.76% |
| **Total** | **231,926** | 100% | **4,025** | **£150,142** | **1.74%** |

**Note:** Direct channel CVR (0.23%) is artificially low due to bot traffic. True CVR after bot filtering is expected to be significantly higher across all channels.
