# Evidence: LEDSone UK GA4 Tracking Audit — Conversions Bot Q1–Q4

**Date:** 2026-11-30  
**Property:** LEDSone neww (408110563) — Ledsone LTD WebSite account  
**Period reviewed:** 1 Nov – 29 Nov 2026  
**Source:** GA4 Traffic Acquisition report — screenshots reviewed in session  

---

## Q1 — Meta Ads showing as Organic Social?

### Finding: PARTIAL ISSUE — UTM medium problem, not Organic Social misclassification

**Session source/medium — Facebook search results (1,331 total sessions):**

| Source / Medium | Sessions | Purchases | Revenue | Issue |
|---|---|---|---|---|
| facebook / paid | 499 | 24 | £873.75 | ✅ Correctly tagged |
| facebook / ENC10232 | 146 | 1 | £17.87 | ❌ Campaign name used as medium |
| facebook.com / referral | 115 | 1 | £56.78 | Organic click — expected |
| m.facebook.com / referral | 108 | 2 | £21.34 | Organic mobile — expected |
| facebook / PVC_Video | 102 | 1 | £80.22 | ❌ Campaign name used as medium |
| facebook / Conduit_Boxes_Video | 95 | 2 | £266.51 | ❌ Campaign name used as medium |
| facebook / ENC10233 | 79 | 1 | £33.16 | ❌ Campaign name used as medium |
| facebook / Gangbox_Video | 77 | 0 | £0.00 | ❌ Campaign name used as medium |

**Instagram search results:** Only 23 sessions, all referral, £0 revenue — not an issue.

**Root cause:** Meta paid ad campaigns are using campaign names (ENC10232, PVC_Video, Conduit_Boxes_Video, etc.) as the UTM medium instead of `paid_social`. These sessions fall into Unassigned channel group rather than Paid Social.

**Estimated misclassified paid sessions:** ~499 sessions across campaign-named mediums.

**Fix required:** Update UTM medium to `paid_social` on all Meta paid ad campaigns.

**Bot answer:** YES — but the fix is UTM medium on Meta campaigns, not Organic Social tagging.

---

## Q2 — vintageinterior.co.uk counting as referrals?

### Finding: CONFIRMED — own domain polluting referral data

**Session source/medium — vintageinterior search results:**

| Source | Sessions | Purchases | Revenue |
|---|---|---|---|
| listings.vintageinterior.co.uk / referral | 637 | 0 | £0.00 |
| order.vintageinterior.co.uk / referral | 294 | 0 | £0.00 |
| dm-dashboard.vintageinterior.co.uk / referral | 13 | 0 | £0.00 |
| **Total** | **944** | **0** | **£0.00** |

**Conclusion:** vintageinterior.co.uk is an internal domain (listings, order, dm-dashboard subdomains). 944 sessions with 0 purchases are polluting referral channel data.

**Fix required:** Add all three subdomains to GA4 referral exclusion list:
- listings.vintageinterior.co.uk
- order.vintageinterior.co.uk
- dm-dashboard.vintageinterior.co.uk

**Bot answer:** OK — exclude all vintageinterior.co.uk subdomains.

---

## Q3 — Direct traffic looks like bots?

### Finding: CONFIRMED — Direct traffic shows strong bot signals

**Default channel group — Direct row:**

| Metric | Direct | Notes |
|---|---|---|
| Sessions | 135,748 (58.53% of total) | Dominant channel — unusually high |
| Engaged sessions | 135,508 (60.34%) | — |
| Avg session duration | **6 seconds** | Real users average 30s–2m |
| Engagement rate | **99.82%** | Suspiciously perfect |
| E-commerce purchases | 308 (7.65%) | — |
| Conversion rate | **0.23%** | vs Cross-network 4.4% |
| Purchase revenue | £13,749 (9.16%) | Low vs session share |

**Bot signals:**
- 6 second average session is a primary bot indicator
- 135k sessions (58% of traffic) for a niche lighting store is implausible as genuine direct traffic
- Cross-network: 57k sessions → £86k revenue. Direct: 135k sessions → only £13k revenue
- 0.23% conversion rate vs 4.4% for paid traffic

**Fix required:** Enable GA4 built-in bot filtering + investigate IP-level sources of Direct traffic.

**Bot answer:** OK — filter bot Direct traffic.

---

## Q4 — GA4 property 431077345 — which shop?

### Finding: IDENTIFIED — Besbet Ltd (separate Google account)

**Property not found in main Ledsone LTD WebSite account.**

Properties checked in main account:
- LEDSone neww — 408110563
- Ledsone.co.uk - GA4 — 268394549
- LEDSONE UK A4 Analytics — 339887409
- ledsone_test — 308114878

**Found in separate account:**
- **Account:** Besbet UK (Besbet Ltd — 305522188)
- **Property:** Besbet Ltd — **431077345** ✅ CONFIRMED MATCH
- **Active users at time of check:** 8 (live)

**Bot answer:** Property 431077345 = Besbet Ltd (Besbet UK GA account). The 495k visits / 43 orders conversion issue is a Besbet-specific problem requiring separate investigation.

---

## Q5 — GA4 missing half orders — 1 Oct audit fix

### Finding: NOT DOCUMENTED — no evidence found

Searched all evidence files in piranav_aios/ for any GA4 order tracking fix. No matching record found on any date. This fix was either:
- Performed outside AIOS and not documented
- Performed by another team member
- The bot's date reference may be inaccurate

**Bot answer:** Cannot confirm — no record found. Requested clarification from bot.

---

## Summary Table

| Q | Topic | Bot Claim | Finding | Answer |
|---|---|---|---|---|
| 1 | Meta ads → Organic Social | YES issue | Partial — UTM medium wrong on campaigns, not Organic Social | YES fix UTM medium |
| 2 | vintageinterior referrals | YES issue | CONFIRMED — 944 sessions, own domain, 0 purchases | OK to exclude |
| 3 | Direct = bots | YES issue | CONFIRMED — 135k sessions, 6s avg, 0.23% CVR | OK to filter |
| 4 | Property 431077345 | Unknown shop | IDENTIFIED — Besbet Ltd, Besbet UK account | Besbet Ltd |
| 5 | 1 Oct GA4 order fix | Apply it | NOT FOUND in AIOS records | Requested clarification |
