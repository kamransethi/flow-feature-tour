---
title: DMN
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:table
tags:
  - flow
  - diagrams
  - dmn
---

# DMN

DMN 1.3 decision models make business rules explicit. Flow embeds the dmn-js modeler with three complementary views: the decision requirements diagram (DRD), decision tables and literal expressions. Edit any view, then **Apply to note** to write the XML back to the `.dmn` file.

## Expense claim approval

![Expense claim approval decision model](media/06_dmn_expense_approval.dmn)

The model has three inputs — **Expense amount**, **Category** and **Receipt attached** — and two decisions. **Approval route** uses a decision table with four rules to pick an approver and decide whether the claim is auto-approved. **Approved amount** uses a literal expression to deduct €25 when no receipt is attached.

The embedded card shows the DRD. Double-click the card, or choose **Open in DMN editor**, to switch between the **Decision requirements diagram**, **Decision table** and **Literal expression** views. The source is [06_dmn_expense_approval.dmn](media/06_dmn_expense_approval.dmn).

## Rule highlights

| Expense amount | Receipt attached | Approver | Auto-approved |
| :--- | :---: | :--- | :---: |
| &lt; 50 | Yes | Auto-approved | Yes |
| &lt; 50 | No | Line manager | No |
| 50–500 | Either | Line manager | No |
| &gt; 500 | Either | Finance director | No |

## Good to know

- **DMN decision** blocks and linked `.dmn` files open in the same modeler.
- `hitPolicy="UNIQUE"` keeps rules unambiguous; use `FIRST` when order matters.
- Decision tables are the clearest way to review rules with people outside engineering.
- The DRD is the map: arrows show which inputs and decisions feed each decision.

Next: [Excalidraw](05_excalidraw.md) · Previous: [BPMN](03_bpmn.md).
