---
title: BPMN
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:git-branch
tags:
  - flow
  - diagrams
  - bpmn
---

# BPMN

BPMN 2.0 is the standard notation for business processes. Flow embeds the bpmn.io modeler, so you can drag shapes from the palette, connect them, label tasks and gateways, and write the result back to the `.bpmn` file. The diagram is stored as readable XML that diffs cleanly in Git.

## Order fulfilment process

![Order fulfilment process](media/05_bpmn_order_fulfilment.bpmn)

The process spans four lanes — **Sales & customer**, **Warehouse**, **Finance** and **Exceptions** — and shows what happens when an order arrives, stock is unavailable or payment is declined. It starts when an order is placed, checks stock, reserves and packs the items in the warehouse, charges payment, sends a confirmation and ends fulfilled. Out-of-stock orders go to a backorder notification; declined payments are refunded and cancelled.

The embedded card uses the cached SVG preview. Double-click the card, or choose **Open in BPMN editor**, to edit the process in the bpmn.io modeler; **Apply to note** writes your changes back to [05_bpmn_order_fulfilment.bpmn](media/05_bpmn_order_fulfilment.bpmn).

## Try it in the modeler

1. Open `05_bpmn_order_fulfilment.bpmn` from the Explorer to open it directly in the BPMN editor.
2. Hover a task and use the context menu to change its type, label or outgoing sequence flow.
3. Select a gateway and add a condition label such as **Stock available**.
4. Choose **Apply to note** (or save the file) and watch the SVG preview refresh.

## Good to know

- **BPMN process** fenced blocks and linked `.bpmn` files use the same modeler.
- **Check syntax** validates the XML in the editor panel; diagnostics stay next to the diagram.
- **Copy** copies the BPMN XML; **Export** offers **Copy as SVG** and **Save as SVG…**.
- Keep diagram interchange (`bpmndi:BPMNDiagram`) in the file so shapes keep their positions in every tool.

Next: [DMN](04_dmn.md) · Previous: [OpenFlowKit](02_openflowkit.md).
