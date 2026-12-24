---
title: Excalidraw drawings
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:pencil-simple
tags:
  - flow
  - diagrams
  - excalidraw
---

# Excalidraw drawings

Drawings are for the moments when a sketch is faster than a formal model: planning boards, wireframes, annotations and working sessions. Flow embeds Excalidraw as a drawing editor and stores the drawing as plain JSON in an `.excalidraw` file. The file stays diff-friendly and can be opened in the full drawing editor with freehand drawing, shapes, arrows, text, colours and grouping.

## Release 2.4 planning board

![Release 2.4 planning board](media/07_excalidraw_release_planning.excalidraw)

This board is a snapshot from a sprint planning session: four columns (Backlog, In progress, In review, Done) hold sticky-note tasks, a launch gate sits in the corner and a decision banner runs along the bottom. Each card has an owner and a short status so the board reads without extra explanation.

Double-click the card, or choose **Open in drawing editor**, to open [07_excalidraw_release_planning.excalidraw](media/07_excalidraw_release_planning.excalidraw) on the full canvas. Drag a card, add a note or draw an arrow, then **Apply** to write the scene back; the preview refreshes.

## Good to know

- A `.excalidraw` file is linked with image syntax, so `![Planning board](media/07_excalidraw_release_planning.excalidraw)` renders in place.
- **Copy** copies the drawing for pasting into Excalidraw; **Export** offers **Copy as SVG** and **Save as SVG…**.
- Small drawings can also live inline in a note as a fenced `drawing` block.
- Use **⋯ → Save to a file…** on an inline drawing to move it into a reusable `.excalidraw` file.

Next: [D2](06_d2.md) · Previous: [DMN](04_dmn.md).
