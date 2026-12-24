---
title: Markdown and blocks
author: Flow team
category: Tour
status: Guide
created: 2026-12-23
updated: 2026-12-23
icon: ph:text-aa
tags:
  - flow
  - markdown
  - formatting
---

# Markdown and blocks

Flow is a WYSIWYG editor, but everything you type is still Markdown underneath. This note walks through the core writing blocks so you can see how they render and confirm how they stay in the source.

## Text and inline formatting

Mix **bold**, *italic*, ***bold italic***, ~~strikethrough~~, <u>underlined</u>, `inline code`, and <mark>highlight with **nested bold** and *italic*</mark> in one line. Chemistry and math-style text work with H<sub>2</sub>O and E = mc<sup>2</sup>. Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save, or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> to paste as Markdown.

Status colours can be set with inline spans: <span style="color: #2e7d32">ready</span>, <span style="color: #ef6c00">pending</span>, <span style="color: #c62828">blocked</span>, and <span style="color: #1565c0">in review</span>.

Links, wikilinks and tags:

- External link: [GitHub Flavored Markdown spec](https://github.github.com/gfm/)
- Reference-style link: [Markdown Guide][md-guide]
- Wikilink to the welcome note: [[01_welcome_to_flow|Welcome to Flow]]
- Hashtags in prose: #flow #markdown #writing #feature-tour

<!-- HTML comments stay in the Markdown source and stay hidden in the rendered document. -->

## Headings, lists and tasks

The table of contents at the top of [[01_welcome_to_flow|Welcome to Flow]] is generated from headings. Bullets, nested lists, numbered lists and interactive task lists all round-trip as ordinary Markdown.

- Top-level bullet with **bold**, *italic* and `code`
  - Nested bullet with a [link](https://example.com)
    - Third-level bullet with <mark>highlight</mark>
- Another top-level bullet

1. Draft the launch note
2. Share it with the team
3. Archive it after the review

- [x] Collect the source material
- [x] Add the first draft
- [ ] Review with the team
  - [x] Check headings and the table of contents
  - [ ] Approve the visuals

#### Heading level 4

##### Heading level 5

###### Heading level 6

## Quotes and GitHub alerts

> A blockquote can span
> several lines and keep its original source.

Alerts call out the things readers should not miss:

> [!NOTE]
> Flow keeps the structure of your note in plain Markdown, which makes every file easy to search, diff and reuse.

> [!TIP]
> Save early and often. Untouched blocks stay exactly as written when you save.

> [!IMPORTANT]
> Linked files are read from the chapter's `media/` folder. Keep a linked file next to its note or point at a path that resolves from the note's folder.

> [!WARNING]
> Deleting a linked diagram or spreadsheet leaves the link pointing at a missing file until you restore it or update the path.

> [!CAUTION]
> Converting a Mermaid diagram to a drawing is one-way. Keep the original `.mmd` file if you may want to edit the chart as text again.

## Tables

Tables render as live grids with alignment, inline formatting and a right-click menu for rows and columns.

| Left aligned | Centered | Right aligned | Mixed content |
| :--- | :---: | ---: | :--- |
| Plain text | **Bold** | <mark>Highlight</mark> | `inline code` |
| [Link](https://example.com) | *Italic* | ~~Strike~~ | <span style="color: #1565c0">Colour</span> |

A table is also a good way to summarise a process before linking to a diagram:

| Stage | Owner | Good to know |
| :--- | :--- | :--- |
| Order placed | Storefront | Saved with a unique order number |
| Stock checked | Warehouse | Backorders are notified automatically |
| Payment charged | Finance | Failed payments are refunded and replayed |
| Order shipped | Delivery | Tracking link is sent by email |

## Code blocks

Fenced code blocks get syntax highlighting, a language picker, wrapping, copy and tab indentation.

```typescript
type DiagramKind = "mermaid" | "ofk" | "d2" | "dot";

export function validate(kind: DiagramKind, source: string): string[] {
  return source.trim() ? [`${kind}: ready to render`] : ["source is empty"];
}
```

```json
{
  "title": "Meridian Commerce release 2.4",
  "diagramSources": ["mermaid", "ofk", "d2", "dot"],
  "ready": true
}
```

```bash
# Render a D2 or Graphviz diagram with its registered CLI
d2 diagram.d2 diagram.svg
dot -Tsvg diagram.dot -o diagram.svg
```

```sql
SELECT region, SUM(revenue) AS revenue
FROM orders
WHERE status = 'shipped'
GROUP BY region
ORDER BY revenue DESC;
```

## Images, HTML and author notes

Images render inline from workspace files, URLs or data URIs. Resize an image by dragging its handles; Flow keeps the width and height attributes in the Markdown source.

![How a Flow note connects to documents, diagrams and the graph](media/02_flow_cycle.svg)

HTML details blocks fold supporting notes without cluttering the main flow:

<details>
<summary>Show the author's save checklist</summary>

This block uses HTML `<details>` and `<summary>`, which Flow preserves on save.

</details>

## What Flow keeps as written

Flow keeps a few Markdown extensions as literal source instead of rendering them: footnotes (`Text[^1]`), math (`$x^2$`) and `==highlight==` typed in a file. Use <mark>Markdown highlight markup</mark> instead of `==` in source files, and keep advanced visuals in the supported diagram, form and spreadsheet blocks.

---

Next: [[03_links_and_backlinks|Links and backlinks]] · Or jump to the [Diagrams chapter](../02_diagrams/01_mermaid.md).

[md-guide]: https://www.markdownguide.org
