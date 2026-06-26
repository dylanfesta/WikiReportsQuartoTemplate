# Quarto Report Template

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

This repository is a template for writing scientific project reports as a
Quarto website. It provides a small reusable structure for project notes,
progress reports, and tracked attachments.

## Requirements

- [Quarto](https://quarto.org/)
- Git
- Git Large File Storage (Git LFS)

## Git LFS Setup

Project attachments under `Attachments/` are tracked with Git LFS. Before
committing or cloning repositories that use this template, verify that Git LFS
is available:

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

For a new repository based on this template, confirm that attachments are
configured for LFS:

```sh
git lfs track "Attachments/**"
git add .gitattributes
```

To check which files are currently tracked by LFS:

```sh
git lfs ls-files
```

## Render

Build the website with:

```sh
quarto render
```
