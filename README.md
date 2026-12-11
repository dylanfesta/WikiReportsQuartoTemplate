# Quarto Report Template

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

This repository is a template for writing scientific project reports or small wikis as Quarto website, published on gitHub pages. It provides a small reusable structure for project notes, progress reports, and tracked attachments.

## Requirements

- [Quarto](https://quarto.org/)
- Git
- Git Large File Storage (Git LFS)

## Git LFS Setup

Project attachments under `Attachments/` are tracked with Git LFS. Before committing or cloning repositories that use this template, verify that Git LFSis available:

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
