---
title: Graphviz DOT and GV
author: Flow team
category: Diagrams
status: Guide
created: 2026-12-23
icon: ph:graph
tags:
  - flow
  - diagrams
  - graphviz
---

# Graphviz DOT and GV

Graphviz renders directed graphs with `dot` and the DOT language. Flow treats `.dot` and `.gv` files the same way: they open preview-first, can be toggled to a source pane and render through the `dot` CLI on your `PATH`. Both are linked from notes with image syntax.

## Service dependencies

![Service dependencies](media/09_graphviz_service_dependencies.dot)

This graph shows how a storefront request flows from customers through the edge into core services and data stores. Colour-coded clusters separate **Edge**, **Core services** and **Data & messaging**, node shapes distinguish databases and queues, and edge labels state what travels over each connection.

The editable source is [09_graphviz_service_dependencies.dot](media/09_graphviz_service_dependencies.dot).

## Release pipeline

![Release pipeline](media/10_graphviz_release_pipeline.gv)

The release pipeline uses diamonds for the two quality gates (**Smoke tests?** and **Canary healthy?**) and red edges for the paths that roll back and page on-call. Using `.gv` here confirms both Graphviz extensions resolve to the same renderer.

The editable source is [10_graphviz_release_pipeline.gv](media/10_graphviz_release_pipeline.gv).

## Good to know

- `rankdir=LR` lays the graph out left to right; clusters group nodes into named boxes.
- `fontname`, `fontsize` and `fillcolor` keep labels legible and consistent across graphs.
- If `dot` is missing, the preview links to the Graphviz download page and offers **Check again**.
- Fenced `dot` blocks in notes use the same CLI renderer.

Next: [Draw.io files](08_drawio.md) · Previous: [D2](06_d2.md).
