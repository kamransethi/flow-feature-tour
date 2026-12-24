---
title: Mermaid
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:flow-arrow
tags:
  - flow
  - diagrams
  - mermaid
---

# Mermaid

Mermaid turns short text definitions into flowcharts, sequence diagrams, state machines, class diagrams and more. GitHub renders Mermaid too, so these diagrams stay readable everywhere your Markdown goes. Flow 11.x is bundled in the editor and follows the current Flow theme.

The two diagrams below live as `.mmd` files in this chapter's `media/` folder and are linked with ordinary image syntax. Flow recognises the `.mmd` extension and renders the Mermaid preview in place, just like a fenced Mermaid block.

## Order fulfilment flow

![Order fulfilment flow](media/01_mermaid_order_pipeline.mmd)

The flowchart uses subgraphs for the storefront, operations and delivery stages, and named style classes for entry points, decisions, success and cancellation. Hover the card for **Open in Mermaid source**, **Copy**, **Export** and **More**; choose **Open in Mermaid source** to edit the `.mmd` file as text.

The source file is [01_mermaid_order_pipeline.mmd](media/01_mermaid_order_pipeline.mmd). Try changing a task label or adding a branch, then save: the preview updates.

## Publishing sequence

![Publishing sequence](media/02_mermaid_publish_sequence.mmd)

A sequence diagram shows how an author, the Flow editor, a diagram engine and a preview CDN cooperate. Use `alt`/`else` blocks for decisions and `Note` for the rules that apply across the whole flow.

The source file is [02_mermaid_publish_sequence.mmd](media/02_mermaid_publish_sequence.mmd).

## Good to know

- Mermaid also works inline in a note with a fenced `mermaid` code block; the raw `.mmd` file form keeps large or shared diagrams reusable.
- **⋯ → Edit inline** opens a split editor when the diagram is a fence in the note.
- **⋯ → Convert to drawing…** turns a Mermaid chart into an editable Excalidraw drawing and backs up the original source as a `.mmd` file. Conversion is one-way.
- **⋯ → Convert to OpenFlowKit…** lists what the conversion would lose before asking you to confirm.

Next: [OpenFlowKit](02_openflowkit.md) · Back to [Welcome to Flow](../01_writing/01_welcome_to_flow.md).
