# Flow feature tour

Welcome to Flow, a visual Markdown editor that lives inside your IDE. This workspace is a guided tour of what Flow can read, write and draw. It is not a test fixture: every chapter is a short, readable note that shows how a real document is organised, with the raw files kept beside it in a `media/` folder.

## Open the tour in Flow

- In VS Code, run **Flow: Open feature tour** from the Command Palette or from the editor's `⋯` menu (the entry just above **About Flow**). Flow downloads the latest tour from this repository and opens it in a new IDE window. Every run downloads a fresh copy and replaces the previous one, so edits you make to the downloaded tour are not kept.
- Or clone this repository and open its folder as your workspace in VS Code.
- Start with [[01_welcome_to_flow|Welcome to Flow]], then work through the chapters below in any order.

## Tour map

| Chapter | Start here | What it covers |
| :--- | :--- | :--- |
| **01_writing** | [Welcome to Flow](01_writing/01_welcome_to_flow.md) | The Flow editor's writing surface, Markdown blocks, wikilinks, embedded images and attachments |
| **02_diagrams** | [Mermaid](02_diagrams/01_mermaid.md) | Mermaid, OpenFlowKit, BPMN, DMN, Excalidraw, D2, Graphviz DOT/GV and Draw.io |
| **03_office** | [Word documents](03_office/01_word_documents.md) | Real Word, PowerPoint, PDF and Excel files, plus inline spreadsheet blocks and TSV data |
| **04_forms** | [Forms](04_forms/01_forms.md) | A live incident intake form and the Form designer |
| **05_outlines** | [HTML outlines](05_outlines/01_html_outlines.md) | HTML decks and pages in Flow Outline |

Every chapter follows the same pattern: a numbered note explains the format and what to try, embeds the example in place, and links to the raw source file in its `media/` folder. Numbered files mean the Explorer reads top to bottom like a table of contents.

## Supported formats at a glance

| Family | Extensions | How Flow shows it |
| :--- | :--- | :--- |
| **Markdown notes** | `.md`, `.markdown` | Flow editor with tables, tasks, alerts, panels, code blocks, images and wikilinks |
| **Mermaid** | `.mmd`, `mermaid` fences | Inline SVG preview in the note; edit the `.mmd` source file as text |
| **OpenFlowKit** | `.ofk`, `.openflow.json` | Architecture and C4 diagrams with views; canvas editor for `.openflow.json` |
| **BPMN** | `.bpmn`, `bpmn` fences | bpmn.io modeler with an inline SVG preview |
| **DMN** | `.dmn`, `dmn` fences | dmn-js modeler with decision requirements, decision tables and literal expressions |
| **Excalidraw** | `.excalidraw`, `drawing` fences | Drawing card with SVG preview and full Excalidraw editor |
| **D2** | `.d2`, `d2` fences | Preview-first editor rendered through the D2 CLI on your `PATH` |
| **Graphviz** | `.dot`, `.gv`, `dot` fences | Preview-first editor rendered through the Graphviz `dot` CLI on your `PATH` |
| **Draw.io** | `.drawio.svg`, `.drawio` | `.drawio.svg` renders as an image; `.drawio` XML opens as text |
| **Word and PowerPoint** | `.docx`, `.pptx` | Read-only Flow Office viewer with pages, slides, search and zoom |
| **PDF** | `.pdf` | Flow PDF viewer with text layer, find, zoom, highlights and notes |
| **Spreadsheets** | `.xlsx`, `.csv`, `.tsv`, `spreadsheet` fences | Editable IronCalc spreadsheet for `.xlsx`; read-only grids and inline blocks for CSV/TSV |
| **Forms** | `.form`, `form` fences | Live form renderer and form-js designer |
| **HTML outlines** | `.html`, `.htm` | Flow Outline with editable fields and a live page preview |

## Writing in Flow

Flow is WYSIWYG on the surface and plain Markdown underneath. Type Markdown directly or use the toolbar and slash menu, then save with <kbd>Ctrl</kbd> + <kbd>S</kbd>. Untouched blocks are saved exactly as written.

- **Frontmatter** at the top of a note carries a title, icon, tags, status and other properties.
- **Wikilinks** connect notes (`[[01_welcome_to_flow|Welcome to Flow]]`); **tags** like #flow #feature-tour and **backlinks** feed the knowledge graph.
- **Links and previews**: `[text](path)` is always an ordinary Markdown link. A standalone `![alt](path)` on its own line previews a supported file in place — Word, PowerPoint, PDF, HTML, spreadsheet grids (`.xlsx`, `.csv`, `.tsv`), Mermaid, D2, Graphviz, Excalidraw, BPMN, DMN, forms, OpenFlowKit and `.openflow.json` — while unsupported files fall back to a plain link. Ordinary images (`.png`, `.jpg`, `.svg` and so on) stay images; `![alt](path)` written inside a sentence also falls back to a link.
- **Attachments** can be embedded with `![[03_yosemite_brochure.pdf]]` or linked as ordinary files.
- **AI and agents** are opt-in; open **Flow: Open settings** to connect an IDE agent or local model, or explore the graph and exports without leaving your workspace.

## Drawings and diagrams

Flow treats drawings in three ways, so you can choose the right tool for the job:

1. **Diagrams as code** — Mermaid, OpenFlowKit and Graphviz are written as text and render to SVG. Mermaid fences also render on GitHub.
2. **Visual modellers** — BPMN, DMN, forms and Excalidraw open in full editors while keeping a text or JSON file on disk that diffs cleanly.
3. **Media-file embeds** — raw diagram files live in each chapter's `media/` folder. Image syntax such as `![Order pipeline](02_diagrams/media/01_mermaid_order_pipeline.mmd)` or `![Order process](02_diagrams/media/05_bpmn_order_fulfilment.bpmn)` embeds the rendered card right in the note, and the original source stays one click away.

D2 and Graphviz render through the `d2` and `dot` CLIs. If a CLI is missing, Flow's preview shows **Open download page** and **Check again** so you can install it and retry. Install D2 from [d2lang.com](https://d2lang.com/tour/install) and Graphviz from [graphviz.org](https://graphviz.org/download/).

## Real-world documents in this tour

The Office chapter uses genuine open-licensed documents instead of placeholder text: a UK Department for Education information standard (Word), a real conference deck on technology strategy (PowerPoint), the official Yosemite National Park brochure (PDF) and a practical engineering growth workbook (Excel). Sources, authors and licences are listed in [CREDITS.md](CREDITS.md).

## Chapter by chapter

### 01 Writing

- [01_welcome_to_flow.md](01_writing/01_welcome_to_flow.md) — how the tour is organised, panels, a generated table of contents and save fidelity.
- [02_markdown_and_blocks.md](01_writing/02_markdown_and_blocks.md) — inline formatting, lists, tasks, alerts, tables, code blocks, images and details.
- [03_links_and_backlinks.markdown](01_writing/03_links_and_backlinks.markdown) — a `.markdown` note with wikilinks, embedded images, chapter links and a PDF attachment chip.

### 02 Diagrams

- [01_mermaid.md](02_diagrams/01_mermaid.md) — a styled order-fulfilment flowchart and a publishing sequence diagram.
- [02_openflowkit.md](02_diagrams/02_openflowkit.md) — a two-view commerce platform architecture, plus its canvas document.
- [03_bpmn.md](02_diagrams/03_bpmn.md) — a four-lane order fulfilment process with stock and payment gateways.
- [04_dmn.md](02_diagrams/04_dmn.md) — an expense claim approval decision model with a decision table and a literal expression.
- [05_excalidraw.md](02_diagrams/05_excalidraw.md) — a release planning whiteboard with cards, arrows and a launch gate.
- [06_d2.md](02_diagrams/06_d2.md) — a production deployment topology for an edge, platform and data stores.
- [07_graphviz.md](02_diagrams/07_graphviz.md) — a service dependency graph (`.dot`) and a release pipeline (`.gv`).
- [08_drawio.md](02_diagrams/08_drawio.md) — a system context diagram as `.drawio.svg` with its editable `.drawio` XML.

### 03 Office

- [01_word_documents.md](03_office/01_word_documents.md) — read a real complex Word document in the Office viewer.
- [02_presentations.md](03_office/02_presentations.md) — step through a real conference deck.
- [03_pdf_brochures.md](03_office/03_pdf_brochures.md) — browse a real public-domain park brochure and try the PDF tools.
- [04_spreadsheets.md](03_office/04_spreadsheets.md) — open a six-sheet formula workbook, a linked CSV spreadsheet block and a TSV table.

### 04 Forms and 05 Outlines

- [01_forms.md](04_forms/01_forms.md) — fill in a live incident intake form, then open it in the Form designer.
- [01_html_outlines.md](05_outlines/01_html_outlines.md) — read an eight-slide quarterly review deck and a three-slide field notes page in Flow Outline.

## Credits

The tour notes and diagrams are original examples written for Flow. The real documents in the Office chapter come from open sources and keep their original licences; see [CREDITS.md](CREDITS.md) for links and attribution.
