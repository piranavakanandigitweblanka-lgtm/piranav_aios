# Prompt: DC Voltage — Collection Show Section Enhancements

**Category:** shopify
**Store:** dcvoltage.co.uk
**File:** `shopify_projects/DC VOL/sections/collection-show.liquid`
**Registered:** 2026-12-04
**Status:** ACTIVE

---

## Prompt

You are enhancing the `collection-show.liquid` section for a Shopify store (DC Voltage UK lighting store). The section displays products from a single collection in a grid with a "Load More" button.

Apply all of the following enhancements in one pass:

### 1. Header layout redesign
Replace the centred heading block with a 3-column flex header:
- **Left:** product count pill — `X Products` — grey background, uppercase, 12px, `border-radius: 999px`
- **Centre:** heading + subheading (unchanged content)
- **Right:** outlined pill button/link pointing to `collection.url`, controlled by `button_label` schema setting, arrow `→` icon animates right on hover
- On mobile (<600px): heading moves full-width to top row, count + button on second row

### 2. Carousel mode
Add `enable_carousel` checkbox schema setting (default: false).
- When ON: render products as `display:flex`, `overflow-x:auto`, `scroll-snap-type:x mandatory`, prev/next circle arrow buttons
- Arrows auto-hide at start/end of scroll
- Carousel uses `cp-carousel` and `cp-carousel-wrap` classes
- When OFF: existing grid + Load More button unchanged

### 3. Auto-rotate (carousel only)
Add `carousel_autoplay` checkbox (default: false) and `carousel_speed` range 2–10s (default: 4).
- JS `setInterval` scrolls 2 cards per tick, loops back to start at end
- Pauses on `mouseenter` / `touchstart`, resumes on `mouseleave` / `touchend` (1.2s delay after touch)
- Arrow clicks stop timer, scroll, then restart

### 4. Grid column controls
Add CSS custom properties `--cp-cols-desktop`, `--cp-cols-tablet`, `--cp-cols-mobile` written as inline `style` on the section wrapper from schema range settings:
- Desktop: 2–6 cols, default 5
- Tablet: 1–4 cols, default 3
- Mobile: 1–3 cols, default 2
Media queries use `repeat(var(--cp-cols-mobile, 2), 1fr)` etc.

### 5. Mobile initial product count
Add `products_to_show_mobile` range 1–10 (default 4) under Grid mode settings.
Liquid always renders using desktop count. JS on load checks `window.innerWidth <= 599` and re-applies hidden/visible using the mobile count. Debounced resize listener re-applies on viewport change.

### Technical constraints
- All CSS is inline in the section file (not in `base.css`)
- JS is self-contained IIFE using `section.id` for all element IDs to support multiple instances
- No jQuery, no external dependencies
- Schema must include a `"Grid mode settings"` header grouping the column + initial count settings
