---
title: OpenFlowKit
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:tree-structure
tags:
  - flow
  - diagrams
  - openflowkit
---

# OpenFlowKit

OpenFlowKit (OFK) is Flow's architecture and C4 diagram language. It is built for systems that need more than boxes and arrows: containers, cloud icons, groups, descriptions, technologies and several views of one model. The same `.ofk` source can be rendered in the note, edited with a live preview, or opened on the OpenFlowKit canvas.

## Meridian Commerce platform

![Meridian Commerce platform architecture](media/03_openflowkit_platform.ofk)

This model describes a realistic online store: customers, support agents and platform engineers interact with a commerce platform made of storefront, gateway, catalogue, checkout, orders, payments, inventory, search and notification containers, backed by a database, cache, search index, object storage and an event bus. External payment, tax, carrier and messaging systems sit outside the platform boundary.

The model declares two views: **Services: Meridian Commerce Platform** (containers) and **Overview: Meridian Commerce Platform** (context). Open the `.ofk` file from the Explorer to switch views with the view picker while editing the source.

- Editable model: [03_openflowkit_platform.ofk](media/03_openflowkit_platform.ofk)
- Canvas document: open `media/04_openflowkit_platform.openflow.json` in the Explorer to edit the same architecture on the OpenFlowKit canvas.

## Good to know

- A `.ofk` file holds one model. Embed it with image syntax as `![Platform](media/03_openflowkit_platform.ofk)` and Flow renders its first view; `[Platform](media/03_openflowkit_platform.ofk)` on its own line stays an ordinary link.
- Use `%% ofk 1` at the top of the file, declare a `model { … }` section and list one or more `views { … }`.
- Icons come from the built-in icon sets such as `tabler/user`, `tabler/terminal-2` and `tech/react`.
- An `.openflow.json` document opens in the OpenFlowKit canvas in its own tab, with all network features removed.
- Use **⋯ → Edit on canvas** to change a note's diagram on the canvas, then **Apply to note** to write the text back.

Next: [BPMN](03_bpmn.md) · Previous: [Mermaid](01_mermaid.md).
