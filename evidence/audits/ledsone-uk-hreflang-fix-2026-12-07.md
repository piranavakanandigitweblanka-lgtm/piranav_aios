---
name: ledsone-uk-hreflang-fix-2026-12-07
description: Fix for TSEO-UK-003 — invalid hreflang="en:#" entries from language-switcher.liquid on ledsone.co.uk. Removed hreflang attribute from <a> tags in footer/header language switcher dropdown.
metadata:
  type: evidence
  date: 2026-12-07
  severity: HIGH
  status: RESOLVED
---

# TSEO-UK-003 Fix — hreflang `#` entries removed

**Finding:** Invalid `hreflang="#"` entries on every page from language switcher `<a>` tags  
**Fix date:** 2026-12-07  
**File changed:** `shopify_projects/ledsone-uk-theme/snippets/language-switcher.liquid` line 15  
**Push method:** Shopify CLI — `shopify theme push --only snippets/language-switcher.liquid`

## Before (broken)
```html
<a href="#" hreflang="{{ language.iso_code }}" lang="{{ language.iso_code }}" data-value="{{ language.iso_code }}">
```

## After (fixed)
```html
<a href="#" lang="{{ language.iso_code }}" data-value="{{ language.iso_code }}">
```

## Verification
- Before: 12 hreflang instances in view-source (6 correct `<link>` + 1 en-GB + 4 broken `<a>` + 1 header)
- After: 8 hreflang instances — all correct `<link rel="alternate">` tags, zero `href="#"` entries
- Confirmed via view-source on https://ledsone.co.uk/ — count shows 2/8

## SEO impact resolved
Google can now correctly read the full hreflang set without ambiguity. UK/ES/PL/NL market separation signals are clean.
