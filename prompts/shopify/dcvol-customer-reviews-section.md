# Prompt: DC Voltage — Customer Reviews Section (New)

**Category:** shopify
**Store:** dcvoltage.co.uk
**File:** `shopify_projects/DC VOL/sections/customer-reviews.liquid` (NEW)
**Registered:** 2026-12-04
**Status:** ACTIVE

---

## Prompt

Create a new Shopify section `sections/customer-reviews.liquid` for a UK lighting store (DC Voltage). The section renders manually-entered customer testimonials in a card grid matching this layout:

```
[ What our customers say ]

┌──────────┐  ┌──────────┐  ┌──────────┐
│ [image?] │  │          │  │          │
│ ⭐⭐⭐⭐⭐  │  │ ⭐⭐⭐⭐⭐  │  │ ⭐⭐⭐⭐⭐  │
│ Review.. │  │ Review.. │  │ Review.. │
│ Name     │  │ Name     │  │ Name     │
│ 1wk ago  │  │ 1wk ago  │  │ 1wk ago  │
│ [CTA →]  │  │          │  │          │
└──────────┘  └──────────┘  └──────────┘
```

### Section settings
- `heading` — text, default "What our customers say"
- `mobile_carousel` — checkbox, default true — enables mobile carousel
- `mobile_autoplay` — checkbox, default true
- `mobile_autoplay_speed` — range 2–8s, default 4

### Block type: `review` (max 12)
Each block has:
- `image` — image_picker — optional, renders full-width 16:9 at top of card, `margin: -20px -20px 14px`, `border-radius: 10px 10px 0 0`
- `rating` — range 1–5, default 5 — renders filled/empty yellow SVG stars
- `text` — textarea — review copy
- `name` — text — reviewer name
- `date` — text — display-only label e.g. "1 week ago"
- `cta_product` — product picker — links to product URL
- `cta_url` — url — fallback if no product selected
- `cta_label` — text, default "Shop this product" — pill button with arrow icon

### CTA priority: `cta_product.url` wins over `cta_url`. If neither set, no button renders.

### Grid layout
- Desktop: 3 columns
- Tablet (≤989px): 2 columns
- Mobile (≤599px): 1 column (overridden by carousel when enabled)

### Mobile carousel (JS, only on ≤599px)
- JS clones `.cr-card` elements from the grid into a separate `cr-mobile-carousel` flex container
- Hides the grid, shows the carousel
- Each card: `flex: 0 0 85%`, `scroll-snap-align: start`
- Dot indicators below — one per review, active dot black + scaled 1.25×
- Dot click scrolls to that card, stops autoplay
- Touch start pauses, touch end resumes after 1.5s and syncs active dot
- On resize back above 599px: tears down carousel, restores grid

### Preset
Pre-populate 6 blocks with real reviews from the store screenshot so the section looks complete on first add.

### Technical constraints
- CSS inline in section, no external file
- JS is self-contained IIFE using `section.id`
- No jQuery
