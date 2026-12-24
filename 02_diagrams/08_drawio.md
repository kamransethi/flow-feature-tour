---
title: Draw.io files
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:browsers
tags:
  - flow
  - diagrams
  - drawio
---

# Draw.io files

Flow does not bundle a Draw.io editor, but it works well with `.drawio.svg` files and keeps plain `.drawio` XML visible as text. If you use the [Draw.io Integration](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio) extension, double-clicking a local `.drawio.svg` file opens it there; Flow shows `.drawio.svg` files as images everywhere else.

## System context

![Meridian Commerce system context](media/11_drawio_system_context.drawio.svg)

The system context summarises who uses Meridian Commerce and which external services it depends on. People are on the left, the platform is in the middle, external dependencies are on the right, and a small legend explains the colours.

Two versions live side by side in `media/`:

- [11_drawio_system_context.drawio.svg](media/11_drawio_system_context.drawio.svg) is the image version that renders inline in this note and opens in Draw.io Integration when installed.
- The editable Draw.io XML lives in [12_drawio_system_context.drawio](media/12_drawio_system_context.drawio); Flow opens `.drawio` files in the text editor so the diagram structure stays reviewable.

## Good to know

- Embed `.drawio.svg` like any other image: `![System context](media/11_drawio_system_context.drawio.svg)`.
- Double-clicking a `.drawio.svg` in Flow asks VS Code to open it with the Draw.io Integration extension when it is available.
- Keep the Draw.io XML and its exported `.drawio.svg` together in `media/` so the picture and the source never drift apart.
- A `.drawio` file without an SVG export stays a text file in Flow; export from Draw.io first when you want an inline preview.

Next: [Office documents](../03_office/01_word_documents.md) · Previous: [Graphviz](07_graphviz.md).
