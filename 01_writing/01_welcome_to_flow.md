---
title: Welcome to Flow
author: Flow team
category: Tour
status: Start here
created: 2026-12-23
updated: 2026-12-23
icon: ph:compass
tags:
  - flow
  - feature-tour
  - markdown
---

# Welcome to Flow

Flow is a visual Markdown editor that lives inside your IDE. Every note stays plain, portable Markdown, while tables, diagrams, forms and documents render in place around it. This tour is a small workspace of real notes: start here, then follow the chapters in order or jump straight to a format you want to see.

<img src="./media/01_tour_map.png" alt="Flow tour map" width="900" height="375" />

```toc
level: 3
```

## How this tour is organised

Each chapter is a numbered folder with numbered notes inside. Every chapter keeps its raw files in a `media/` folder, so the notes stay readable in the Flow editor and the source files remain editable on disk.

| Chapter | What you will find |
| :--- | :--- |
| **01_writing** | This guide, the writing and formatting blocks, and a linked note with backlinks and attachments |
| **02_diagrams** | Mermaid, OpenFlowKit, BPMN, DMN, Excalidraw, D2, Graphviz and Draw.io examples |
| **03_office** | Real Word, PowerPoint, PDF and Excel documents, plus spreadsheet blocks and tabular data |
| **04_forms** | A live incident intake form with editable fields and a form designer |
| **05_outlines** | HTML decks and pages that open in the Flow Outline |

::: panels
| :check:<br>Visual Markdown<br>Tables, tasks, alerts, panels, code blocks and links render in the editor. | :lightbulb:<br>Diagrams in place<br>Fenced blocks and linked media files render as SVG previews you can open and edit. | :icon[ph:rocket-bold]:<br>Real documents<br>Word, PowerPoint, PDF and Excel open beside your notes without leaving the workspace. | :icon[fa6-solid:house]:<br>Connected notes<br>Wikilinks, tags and backlinks feed the workspace graph. |
| --- | --- | --- | --- |
:::

## Start with a chapter

1. Open [[02_markdown_and_blocks|Markdown and blocks]] to see formatting, alerts, tables and code blocks.
2. Open [[03_links_and_backlinks|Links and backlinks]] to follow wikilinks, embedded images and attachments.
3. Continue to the [Diagrams chapter](../02_diagrams/01_mermaid.md) when you are ready to see drawings as code.

> [!TIP]
> You can always run **Flow: Open feature tour** from the Command Palette to open a fresh copy of this workspace in a new IDE window.

## How Flow saves your work

Flow reads and writes ordinary Markdown. When you open a note and make no edits, saving leaves the file byte-for-byte unchanged. Linked diagrams, spreadsheets and attachments live in their own files and are only written when you edit them, so the whole tour stays easy to inspect, diff and reuse.

## A quick tour of the editor

- **Write** with slash commands, the toolbar or plain Markdown syntax.
- **Draw** by linking a diagram file such as `![Order pipeline](../02_diagrams/media/01_mermaid_order_pipeline.mmd)` or a diagram fence in a note.
- **Review** documents from the Office and PDF chapters in Flow's read-only viewers or editable spreadsheet grid.
- **Connect** notes with wikilinks, tags and the knowledge graph so related material is always a click away.

Ready to write? Continue to [[02_markdown_and_blocks|Markdown and blocks]].
