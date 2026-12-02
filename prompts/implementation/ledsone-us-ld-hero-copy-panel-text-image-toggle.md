# Prompt: LD Hero — Copy Panel Text or Image Toggle

**Registered:** 2026-12-01
**Category:** shopify / implementation
**File:** `prompts/implementation/ledsone-us-ld-hero-copy-panel-text-image-toggle.md`
**Status:** ACTIVE

---

## What to Build

Add a "Text or Image" toggle to the copy panel (left column) of the `ld-hero` section in the LEDSone US Shopify theme.

Currently the copy panel always shows: eyebrow → heading → body text → CTAs.

The merchant should be able to switch the copy panel to show an image instead of the text block.

---

## Files to Edit

- `shopify_projects/ledsone us/sections/ld-hero.liquid`

No CSS changes required unless the image needs sizing rules (add to `assets/ld-hero.css` if needed).

---

## Schema Changes

Add under the "Copy panel" header in the schema:

1. `select` — id: `copy_panel_mode`, label: "Copy panel content", options: `text` (default) / `image`
2. `image_picker` — id: `copy_panel_image`, label: "Copy panel image"
3. `url` — id: `copy_panel_image_url`, label: "Copy panel image link URL"

---

## Liquid Logic

In the `ldh-copy` div, wrap the `ldh-text` block conditionally:

```liquid
{%- if st.copy_panel_mode == 'image' -%}
  {%- if st.copy_panel_image != blank -%}
    <a class="ldh-copy-image" href="{{ st.copy_panel_image_url | default: '#' }}">
      <img
        src="{{ st.copy_panel_image | image_url: width: 800 }}"
        srcset="{{ st.copy_panel_image | image_url: width: 400 }} 400w, {{ st.copy_panel_image | image_url: width: 800 }} 800w"
        sizes="(min-width: 990px) 40vw, 90vw"
        alt="{{ st.copy_panel_image.alt | default: 'Hero copy image' }}"
        loading="eager"
      >
    </a>
  {%- endif -%}
{%- else -%}
  <!-- existing ldh-text block (eyebrow / heading / body) -->
{%- endif -%}
```

CTAs (`ldh-ctas`) remain visible in both modes.

---

## Key Constraints

- Default mode must be `text` so existing live sections are unaffected
- Image mode: if no image selected, render nothing (no empty div)
- CTA buttons show in both modes
- No breaking changes to existing schema settings

---

## Expected Output

- Theme editor shows "Copy panel content: Text / Image" select
- When "Image" selected: image picker + link URL appear; image renders in copy panel replacing text
- When "Text" selected: existing eyebrow/heading/body render as before
- Both modes: CTAs still visible
