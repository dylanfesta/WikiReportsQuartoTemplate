---
name: progress-reports
description: Use when the user wants to create, view, or update project progress reports in the ProgressReports folder. Progress reports are Quarto documents named for the report due date and linked from index.qmd.
metadata:
  author: Dylan Festa
  version: "1.0"
license: MIT
---

# Progress Reports Skill

## Overview

This skill manages project progress reports for the Quarto report wiki. Reports are short Quarto documents that summarize progress for a due date, usually weekly or biweekly.

## File Naming Convention

- **Location**: `ProgressReports/`
- **Format**: `YYYYMMDD.qmd` (for example, `20260626.qmd`)
- **Date**: Use the date the report is due. If the user does not provide a due date, ask the user which date to use.

## Workflow

### Create or Update a Progress Report

When the user asks to create or add to a progress report:

1. Determine the report due date.
2. Check whether `ProgressReports/YYYYMMDD.qmd` already exists.
3. If it does not exist, create it using the template below.
4. Add or update the requested report content.
5. Make sure `index.qmd` links to the report in the `# Example of Progress Reports` section.
6. Run `quarto render` to regenerate the website.

### Report Template

When creating a new progress report, keep the header style consistent with the current template:

```markdown
---
title: "Progress report, Day YYYY-MM-DD"
author: "Dylan Festa"
lightbox: true
categories:
  - report
---

*Summary of progress for the week ending Day, Month D, YYYY.*

[Back to home](../index.qmd)

## Title placeholder

```

Use the actual weekday and due date in the title and summary, following the existing example:

```markdown
title: "Example progress report, Friday 2026-06-26"
```

### Linking in Index

The `index.qmd` file has a `# Progress Reports` section where reports should be linked:

```markdown
# Progress Reports
*(weekly or byweekly)*

- [YYYY-MM-DD](./ProgressReports/YYYYMMDD.qmd) --- Brief description
```

Do not add a duplicate link if the report is already listed.

## Examples

### User: "Create a progress report due June 26, 2026"

Actions:

1. Create `ProgressReports/20260626.qmd` if needed.
2. Use the title format `Progress report, Friday 2026-06-26`.
3. Add a homepage link: `- [2026-06-26](./ProgressReports/20260626.qmd) --- Progress report`.
4. Run `quarto render`.

### User: "Add these notes to the next progress report"

Actions:

1. Use the due date provided by the user. If none is provided, use the current date.
2. Open or create `ProgressReports/YYYYMMDD.qmd`.
3. Add the notes under the most relevant section.
4. Ensure the homepage link exists.
5. Run `quarto render`.

## Commands

After making changes, always run:

```bash
quarto render
```

This regenerates the HTML site from the Quarto documents.
