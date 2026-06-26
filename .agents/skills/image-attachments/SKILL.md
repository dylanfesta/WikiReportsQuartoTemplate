---
name: add-attachments
description: Use when the user wants to attach any file to pages. Handles copying files from temp folder to Attachments folder with timestamped naming and proper Quarto formatting.
metadata:
  author: User
  version: "1.0"
license: MIT
---

# Image Attachments Skill

## Overview

This skill handles image attachments for the project. Attachments are usually dropped in the `temp` folder. When the user asks to add an attachment to the report, this skill will:
1. Copy the image to the `Attachments` folder with a timestamped filename
2. Link the image in the specified markdown page

## File Naming Convention

- **Source Location**: `temp/` folder
- **Destination Location**: `Attachments/` folder
- **Format**: `YYYYMMDD[-HHMMSS]-original-filename.ext` (e.g., `20260526-143022-my_image.png`)
  - Uses current date and time when the image is processed

## Required Header Configuration

All documents with images must include `lightbox: true` in the YAML header:

```yaml
---
title: "My Report"
lightbox: true
---
```

## Workflow

### Attaching an Image to a Page

When the user asks to attach an image from `temp` to a specific page:

1. **Identify the image file** in the `temp` folder
2. **Generate timestamped filename** using current date/time: `YYYYMMDD-HHMMSS.ext`
3. **Copy the image** from `temp/` to `Attachments/` with the new name
4. **Insert image markdown** into the target page
5. **Run `quarto render`** to regenerate the HTML

### Image Markdown Format

When inserting images, use the following format:

```markdown
![Alt text describing the image](./Attachments/YYYYMMDD-HHMMSS-original-filename.ext)
```

**Key elements:**
- **Alt text**: Descriptive text for accessibility
- **Path**: Relative path from the page location to `Attachments/`. **Important**: The path depends on where the markdown file is located. For example: 
  - From `index.qmd` or files in root: `./Attachments/YYYYMMDD-HHMMSS.ext`
  - From files in subdirectories like `Logs/` folder: `../Attachments/YYYYMMDD-HHMMSS.ext`
  - From files in subdirectories like `Reports/Q2/Q2-results.qmd` folder: `../../Attachments/YYYYMMDD-HHMMSS.ext`

When `lightbox: true` is set in the header, all images will automatically have lightbox functionality.

### HTML Attachments

HTML files in `Attachments/` can be linked like other documents or embedded directly as iframes when the page should show the interactive output inline.

```html
<iframe src="../Attachments/try_umap_1vs1_multiselection_plot_globalz.html" width="1000" height="800" style="border:1px solid #ccc; border-radius:4px;"></iframe>
```

### Cross-Referencing Images

Once an image is added with a label, it can be referenced elsewhere in the document:

```markdown
As shown in @fig-unique-label, the results demonstrate...
```

## Examples

### User: "Attach the screenshot.png from temp to today's log"

**Actions:**
1. Check for `temp/screenshot.png`
2. Generate timestamp: `20260526-143022`
3. Copy: `temp/screenshot.png` → `Attachments/20260526-143022-screenshot.png`
4. Add to `Logs/20260526.qmd`:
   ```markdown
   ![Screenshot of the experiment results](./Attachments/20260526-143022-screenshot.png)
   ```
5. Run `quarto render`

### User: "Add the chart.jpg to the Reports/Q2/q2-results.qmd page"

**Actions:**
1. Check for `temp/chart.jpg`
2. Generate timestamp: `20260526-143545-chart.jpg`
3. Copy: `temp/chart.jpg` → `Attachments/20260526-143545-chart.jpg`
4. Add to `reports/q2-results.qmd`:
   ```markdown
   ![Q2 performance chart](../../Attachments/20260526-143545-chart.jpg)
   ```
5. Run `quarto render`

### User: "Reference the screenshot I added earlier"

**Actions:**
1. Find the image label in the document (e.g., `#fig-screenshot-exp`)
2. Insert cross-reference: `As shown in @fig-screenshot-exp`


## Best Practices


### 1. Descriptive Alt Text
Provide meaningful alt text for accessibility:
- Good: `![Experiment setup showing the reactor configuration]`
- Bad: `![image]`, `![screenshot]`

### 2. Image Format
Simple markdown syntax is used - no additional attributes needed:
- Good: `![Alt text](./Attachments/20260526-143022.png)`
- Bad: `![Alt text](./Attachments/20260526-143022.png){.lightbox}`, `![Alt text](./Attachments/20260526-143022.png){width=80%}`

### 3. Link documents and pdfs
- [Documents/file.pdf](Documents/file.pdf) is the way to link documents


## Common Commands

### Check temp folder for images
```bash
ls -la temp/
```

### List all attachments
```bash
ls -la Attachments/
```

## Error Handling

If the temp folder has multiple files, and it is not clear which one the user is referring to, ask the user to specify the file.
- "I see multiple images in temp: file1.png, file2.jpg. Which one should I attach?"

If the target page doesn't exist:
- "The page 'Reports/q2-results.qmd' doesn't exist. Should I create it?"

If no files are found in temp:
- "No files found in the temp folder. Please drop the file you wish to attach there first."
