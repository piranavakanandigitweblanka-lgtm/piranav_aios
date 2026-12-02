---
name: ledsone-us-xmas-sale-banner-snippet
description: Create a Shopify custom snippet for a Christmas sale promotional banner for LEDSone US collection pages — dark gold design with copy-code button
metadata:
  type: prompt
  project: ledsone-us
  category: shopify/snippet
  created: 2026-12-02
---

# Prompt: LEDSone US Christmas Sale Banner Snippet

## What to build
A Shopify Liquid snippet (`xmas-sale-banner.liquid`) for a Christmas promotional banner to display at the top of the USA bulb collection page.

## Design spec
- Background: Dark Charcoal/Black (#1A1A1A or #121212) with subtle Gold Border (#C59B27)
- Left badge: Festive Gold Gradient (#C59B27), text "SAVE 20%" in dark charcoal font
- Center text line 1 (white serif): "CHRISTMAS SALE Dec 1–31"
- Center text line 2 (warm gold): "On Orders $150+ (Bulbs Only)"
- Coupon code box (right): dashed dark gold border, text "XMAXBULB" in warm gold serif font
- Copy button (far right): dark charcoal background, clipboard icon, text "COPY CODE" in white/light gold
- Full-width, responsive (stacks on mobile)

## Files to create/modify
1. `snippets/xmas-sale-banner.liquid` — new snippet with inline CSS + JS copy-to-clipboard
2. `templates/collection.bulb.json` — add a custom-liquid section at the top that renders the snippet

## Technical constraints
- Shopify Liquid — no external dependencies
- Copy-to-clipboard via vanilla JS (`navigator.clipboard.writeText`)
- Button feedback: text changes to "COPIED!" for 2 seconds then resets
- Self-contained: all CSS scoped to `.xmas-banner` class prefix to avoid theme conflicts
- Mobile responsive: stacks vertically below 600px

## Expected output
Snippet file ready to push via Shopify CLI to the LEDSone US theme.
