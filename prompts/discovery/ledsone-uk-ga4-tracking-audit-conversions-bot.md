# Prompt: GA4 Tracking Audit — Conversions Bot Q&A

**Category:** discovery  
**Date first used:** 2026-11-30  
**Status:** ACTIVE

---

## Purpose

Audit GA4 tracking health for ledsone.co.uk in response to Conversions Bot weekly check-in questions. Covers channel misclassification, referral exclusions, bot traffic, and unknown property identification.

---

## Prompt

You are auditing GA4 tracking for ledsone.co.uk. The Conversions Bot has raised the following questions. For each one, check GA4 Traffic Acquisition reports and answer YES (OK to fix), NO (not an issue), or NEEDS CLARIFICATION with supporting data:

1. Are Meta ads showing as Organic Social? Should they be tagged paid_social?
2. Are vintageinterior.co.uk links counting as referrals? Should they be excluded?
3. Does Direct traffic look like bots? Should it be filtered?
4. Which shop does GA4 property [ID] belong to?
5. Has the GA4 order-tracking audit fix been applied?

For each question provide: what the data shows, the channel/source/medium breakdown, session count, purchase count, revenue, and a recommended YES/NO/CLARIFICATION reply.

---

## Key files to check
- GA4 → Reports → Acquisition → Traffic Acquisition
- Dimension: Session default channel group (overview)
- Dimension: Session source/medium (detail)
- Dimension: Session source platform (platform breakdown)
- GA4 property switcher (for unknown property ID)
