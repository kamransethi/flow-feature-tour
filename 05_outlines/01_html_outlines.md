---
title: HTML outlines
author: Flow team
category: Outlines
status: Guide
created: 2026-12-23
icon: ph:browser
tags:
  - flow
  - outlines
  - html
---

# HTML outlines

Flow opens `.html` and `.htm` files in the **Flow Outline** instead of showing them as raw source. The outline groups a page into slides and fields so you can read, rehearse and edit a deck or a web page in a structured view, with a live rendered preview beside it. Use **Open as text** when you want to see or edit the HTML source.

## Q4 business review deck

The deck in `media/` is a realistic eight-slide quarterly business review for Meridian Commerce. Each slide has a kicker, a headline, a short lede, bullet points, a callout and a source footer, and the story moves from performance through checkout, fulfilment and operations to the next quarter's priorities.

Open [01_quarterly_business_review.html](media/01_quarterly_business_review.html) in the Explorer, or follow the link in this paragraph, to open the deck in Flow Outline. Step through the slides, jump to a field to edit its text, and switch to the preview to see the rendered slide.

## Field notes page

[02_field_notes.htm](media/02_field_notes.htm) uses the `.htm` extension and shows that Flow treats both HTML endings the same. It has three slides of regional visit notes, a local SVG mark (`media/03_outline_mark.svg`) and a styled highlight box on each slide. Switch to the preview on slide 1 to see the mark render beside the title.

## Good to know

- `.html` and `.htm` files open in Flow Outline by default; use **Open as text** to see the source.
- The outline view shows slides in order and lists each editable field underneath its slide heading.
- The preview pane renders the real page, including local stylesheets, images and scripts.
- Keep images and other page assets in the same `media/` folder and reference them with relative paths so the outline and preview both resolve them.

Back to [Welcome to Flow](../01_writing/01_welcome_to_flow.md) · Previous: [Forms](../04_forms/01_forms.md).
