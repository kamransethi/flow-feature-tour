---
title: Spreadsheets and tabular data
author: Flow team
category: Office
status: Guide
created: 2026-12-23
icon: ph:table
tags:
  - flow
  - office
  - spreadsheets
---

# Spreadsheets and tabular data

Flow opens `.xlsx` workbooks in the editable IronCalc spreadsheet editor, and can mount a CSV or XLSX sidecar directly inside a Markdown note as a `spreadsheet` block. CSV and TSV files also open as read-only grids when you click them in the Explorer.

## GROW evaluation framework

The real workbook in this chapter is the **GROW evaluation framework**, a practical engineering competency and growth evaluation workbook with six sheets: **Evaluation Rules**, **Subject Criteria**, **Leader Criteria**, **HR Criteria**, **Overseer Criteria** and **Assessment & Feedback**. It uses merged cells, column widths, styles and hundreds of formulas, and it is shared under CC BY 4.0.

Open [04_grow_evaluation_framework.xlsx](media/04_grow_evaluation_framework.xlsx) in the Explorer, or follow the link in this paragraph, to open the workbook in Flow's spreadsheet editor. Switch between the sheet tabs, select a cell to read its formula, and try formatting a cell or column.

## Inline spreadsheet block

This block mounts the CSV sidecar [05_q4_launch_budget.csv](media/05_q4_launch_budget.csv) inside the note. The grid is read-only; use **Copy** to copy the range or **Export** to copy it as a Markdown table or save it as CSV.

```spreadsheet
path: ./media/05_q4_launch_budget.csv
name: Q4 launch budget
```

## Tab-separated data

Open [06_regional_field_metrics.tsv](media/06_regional_field_metrics.tsv) from the Explorer to see a tab-separated table in the read-only grid. It holds regional order, revenue and on-time delivery figures behind the [Q4 business review deck](../05_outlines/01_html_outlines.md).

## Good to know

- IronCalc preserves the workbook features it models: sheet structure, styles, column widths, frozen panes and formulas. Excel charts, images and pivot tables are not round-tripped.
- The `spreadsheet` fence takes a `path` (relative to the note) and an optional `name`. The sidecar stays a separate file next to the document.
- Use **Open editor** on an inline spreadsheet card to open the full-size spreadsheet panel.
- Source and licence details for the workbook are in [CREDITS.md](../CREDITS.md).

Next: [Forms](../04_forms/01_forms.md) · Previous: [PDF brochures](03_pdf_brochures.md).
