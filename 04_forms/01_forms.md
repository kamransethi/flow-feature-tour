---
title: Forms
author: Flow team
category: Forms
status: Guide
created: 2026-12-23
icon: ph:list-checks
tags:
  - flow
  - forms
---

# Forms

Forms are live, interactive blocks in Flow. A form is stored as a form-js JSON schema in a `.form` file or a fenced `form` block, renders with the real form renderer inside the note, and opens in the Form designer for drag-and-drop editing. Use forms for intake requests, checklists, surveys and small structured workflows that belong next to your notes.

## Incident intake form

![Incident intake form](media/01_incident_intake.form)

This form collects the details an on-call engineer needs when something goes wrong: who is reporting, which service is affected, severity, whether customers are impacted, an estimate of affected orders and a description of what happened. Required fields and number limits are part of the schema.

Try it right in the note: pick a service and severity, tick **Customers are currently affected**, type a short description and press **Report incident**. Then double-click the card, or choose **Open in Form editor**, to open [01_incident_intake.form](media/01_incident_intake.form) in the Form designer.

## In the designer

1. Drag a field from the palette onto the canvas.
2. Select a field to edit its label, key, description, validation and default value.
3. Choose a select field to edit its option list.
4. Choose **Apply to note** (or save the file) to update the form preview.

## Good to know

- A `.form` file holds the JSON schema; link it with image syntax to embed the live form in any note.
- Required fields, number ranges and select options are validated by the renderer as you fill the form.
- The **Submit** button emits a form event; wire it to your own handler when embedding Flow forms in an app.
- Forms render live rather than as a cached SVG, so the preview always matches the schema.

Next: [HTML outlines](../05_outlines/01_html_outlines.md) · Back to [Welcome to Flow](../01_writing/01_welcome_to_flow.md).
