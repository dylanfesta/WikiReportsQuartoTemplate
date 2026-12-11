# Figures

Quarto provides comprehensive support for figures including sizing, layout, subfigures, and accessibility features.

## Basic Figure Syntax

### **PREFERRED: Simple Markdown Images**

**Always use simple markdown syntax for static images. This is the first choice.**

```markdown
![Caption text](image.png)
```

When `lightbox: true` is set in the YAML header, all images automatically get lightbox functionality.

> **Project attachments:** In this template, store static images and other attachments in `Attachments/` with timestamped filenames (`YYYYMMDD[-HHMMSS]-original-filename.ext`). See the `add-attachments` skill ([`.agents/skills/image-attachments/SKILL.md`](../../image-attachments/SKILL.md)) for the attachment workflow and relative-path conventions.

### With Attributes

```markdown
![Caption text](image.png){width=50%}
```

### Cross-Referenceable Figure

```markdown
![Caption text](image.png){#fig-example}

See @fig-example.
```

**Note:** Simple markdown is preferred over code blocks for static images.

## Figure Attributes

Common attributes for images:

| Attribute   | Description  | Example                  |
| ----------- | ------------ | ------------------------ |
| `width`     | Image width  | `width=50%`, `width=4in` |
| `height`    | Image height | `height=3in`             |
| `fig-align` | Alignment    | `fig-align="center"`     |
| `fig-alt`   | Alt text     | `fig-alt="Description"`  |

### Sizing

Multiple units supported:

```markdown
![](image.png){width=50%}
![](image.png){width=400px}
![](image.png){width=4in}
![](image.png){width=10cm}
```

### Alignment

```markdown
![Left aligned](image.png){fig-align="left"}
![Centered](image.png){fig-align="center"}
![Right aligned](image.png){fig-align="right"}
```

### Alt Text for Accessibility

```markdown
![Caption](image.png){fig-alt="Detailed description for screen readers"}
```

Alt text differs from caption - it describes the image content for accessibility. Since Quarto 1.11, `fig-alt` is also honored in `docx` output as Word alternative text for both static and computational figures (leaving visible captions unchanged). See the `alt-text` skill ([`.agents/skills/alt-text/SKILL.md`](../../alt-text/SKILL.md)) for guidelines on writing effective chart and figure alt text.

## Computational Figures

Figures generated from code use hashpipe options:

````markdown
```{language}
#| label: fig-scatter
#| fig-cap: "Scatter plot showing the relationship."
#| fig-alt: "Scatter plot with positive trend."
#| fig-width: 8
#| fig-height: 6
#| fig-align: center

# code that produces a figure
```
````

### Figure Options

| Option             | Description      | Example                         |
| ------------------ | ---------------- | ------------------------------- |
| `fig-cap`          | Caption          | `"Figure caption."`             |
| `fig-subcap`       | Subcaptions      | `["A", "B"]`                    |
| `fig-alt`          | Alt text         | `"Description."`                |
| `fig-width`        | Width in inches  | `8`                             |
| `fig-height`       | Height in inches | `6`                             |
| `fig-align`        | Alignment        | `"center"`                      |
| `fig-cap-location` | Caption position | `"bottom"`, `"top"`, `"margin"` |
| `fig-format`       | Output format    | `"png"`, `"svg"`, `"pdf"`       |
| `fig-dpi`          | Resolution       | `300`                           |

## Subfigures

Group multiple images with a shared caption:

```markdown
::: {#fig-comparison layout-ncol=2}

![First image](image1.png){#fig-first}

![Second image](image2.png){#fig-second}

Comparison of two approaches.
:::

See @fig-comparison, particularly @fig-first.
```

### From Code

````markdown
```{language}
#| label: fig-panels
#| fig-cap: "Panel figure."
#| fig-subcap:
#|   - "Distribution of X"
#|   - "Distribution of Y"
#| layout-ncol: 2

# code that produces two figures (one per panel)
```
````

## Figure Layouts

For arranging multiple figures, use layout divs. See [layout.md](layout.md) for full layout options.

### Basic Layout

```markdown
::: {layout-ncol=2}
![](image1.png)

![](image2.png)
:::
```

### Layout Attributes

| Attribute       | Description         | Example             |
| --------------- | ------------------- | ------------------- |
| `layout-ncol`   | Number of columns   | `layout-ncol=2`     |
| `layout-nrow`   | Number of rows      | `layout-nrow=2`     |
| `layout`        | Custom layout array | `layout="[[1,1]]"`  |
| `layout-valign` | Vertical alignment  | `layout-valign=top` |

## Figure Panels

For images without individual captions:

```markdown
::: {#fig-panel layout-ncol=2}
![](plot1.png)

![](plot2.png)

Multiple plots in a panel.
:::
```

## Caption Location

### Document Level

```yaml
fig-cap-location: top
```

### Per Figure

````markdown
```{language}
#| label: fig-example
#| fig-cap: "Caption on top."
#| fig-cap-location: top

# code that produces a figure
```
````

Options: `top`, `bottom`, `margin`.

## Lightbox

Enable click-to-zoom for images (HTML only):

```markdown
![](image.png){.lightbox}
```

Or for a group:

```markdown
::: {.lightbox}
![](image1.png)

![](image2.png)
:::
```

### Lightbox Options

```markdown
![](image.png){.lightbox group="gallery" description="Detailed view"}
```

### **Enable Globally (RECOMMENDED)**

**Set `lightbox: true` in the YAML header to enable lightbox for all images. When this is set, you don't need to add `{.lightbox}` to individual images.**

```yaml
---
title: "My Report"
lightbox: true
---
```

Or with options:

```yaml
lightbox:
  match: auto
  effect: zoom
  loop: true
```

## Linked Images

Make images clickable:

```markdown
[![Caption](thumbnail.png)](fullsize.png)
```

Or link to URL:

```markdown
[![Logo](logo.png)](https://example.com)
```

## Figure Divs

For complex figure content:

```markdown
::: {#fig-custom}

<iframe src="interactive.html"></iframe>

Custom interactive figure.
:::
```

## Document Defaults

Set figure defaults in YAML:

```yaml
format:
  html:
    fig-width: 8
    fig-height: 6
    fig-format: svg
    fig-dpi: 300
    fig-align: center
```

## Resources

- [Quarto Figures](https://quarto.org/docs/authoring/figures.html)
- [Figure Layout](https://quarto.org/docs/authoring/figures.html#figure-panels)
- [Lightbox](https://quarto.org/docs/output-formats/html-lightbox-figures.html)
