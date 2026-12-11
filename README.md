# Quarto Report Template

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

This repository is a template for writing scientific project reports or small wikis as a Quarto website, published on GitHub Pages. It provides a small reusable structure for project notes, progress reports, and tracked attachments.

## Getting Started

1. **Plan your structure**: Decide how you want to organize your project (for example, a landing page plus topic pages, analysis notes, or daily/weekly updates) and update `_quarto.yml` if you add new directories or navbar items.
2. **Edit `index.qmd`**: Replace the template placeholder content with your project overview and outline.
3. **Use AI agents to build and maintain the report**: With the bundled skills under `.agents/skills/`, you can ask an AI coding agent to create new `.qmd` pages, link and reorganize sections, edit text, improve figure alt text, correct typos, copy and extend equations from a scientific paper, etc.
4. **Attach files of any kind**: The `image-attachments` (`add-attachments`) skill handles attachments of any type (images, PDFs, interactive HTML outputs, etc.) by copying them into `Attachments/` with timestamped filenames and inserting the right relative links into your pages.

> **Storage warning:** Attachments under `Attachments/` are tracked with Git LFS. Keep in mind that long-term Git and Git LFS storage (and bandwidth) on GitHub may be limited on free or standard plans—avoid committing very large datasets or oversized media files, and host large raw data separately when needed.

## Requirements

- [Quarto](https://quarto.org/)
- Git
- Git Large File Storage (Git LFS)

## Git LFS Setup

Project attachments under `Attachments/` are tracked with Git LFS. Before committing or cloning repositories that use this template, verify that Git LFS is available:

```sh
git lfs --version
```

If that command is not found, install Git LFS for your platform:

- macOS: `brew install git-lfs`
- Ubuntu/Debian: `sudo apt install git-lfs`
- Windows: `winget install GitHub.GitLFS`

Then initialize Git LFS for your user account:

```sh
git lfs install
```

For a new repository based on this template, confirm that attachments are configured for LFS:

```sh
git lfs track "Attachments/**"
git add .gitattributes
```

To check which files are currently tracked by LFS:

```sh
git lfs ls-files
```

## Render

Build or preview the website locally with:

```sh
quarto render
quarto preview
```

## Publishing to GitHub Pages

The workflow in [`.github/workflows/publish.yml`](.github/workflows/publish.yml) renders and publishes the website to GitHub Pages on every push to `main`. It can also be triggered manually from the repository's **Actions** tab via **Render and publish Quarto site → Run workflow**.

To enable automatic publishing on a new repository created from this template:

1. Push the repository to GitHub (public repositories get GitHub Pages for free; private repositories require GitHub Pro, Team, or Enterprise).
2. Go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions** (or run `gh api -X POST repos/{owner}/{repo}/pages -f build_type=workflow` with the GitHub CLI).
3. Push to `main` or run the workflow manually from the **Actions** tab. Your site will be published at `https://<owner>.github.io/<repo>/`.

You can customize `.github/workflows/publish.yml` to add extra rendered-page checks (e.g. `test -s _site/<page>.html`), change the Quarto version, or add Python/R/Julia steps if your project executes code in CI.

## Agent Skills

This template includes AI agent skills under `.agents/skills/`:

- `quarto-authoring`, `brand-yml`, and `alt-text`: Quarto authoring, branding, and figure accessibility guidance, originally from [posit-dev/skills (`quarto`)](https://github.com/posit-dev/skills/tree/main/quarto) and updated for Quarto CLI v1.11.9.
- `image-attachments` (`add-attachments`): Copies attachments into `Attachments/` with timestamped filenames and inserts Quarto links.
- `github-setup`: Guides repository setup on GitHub, Git LFS verification, and GitHub Pages publishing (checks for `gh` CLI availability with manual Web UI fallbacks).

## Acknowledgments

This work was supported in part by complimentary access to Google Antigravity and Gemini 4 Carbon to accelerate scientific workflows. I thank the Antigravity team for their generosity.

## License

Dedicated to the public domain under **[CC0 1.0 Universal (CC0-1.0)](./LICENSE)**. Provided strictly **as-is**, without warranty of any kind.
