---
name: github-setup
description: Use when setting up a Quarto report repository on GitHub, configuring Git LFS for attachments, enabling GitHub Pages with GitHub Actions, or troubleshooting deployment. Always checks whether the GitHub CLI (gh) is installed and authenticated first, using gh commands when available and falling back to manual GitHub Web UI instructions otherwise.
metadata:
  author: Dylan Festa
  version: "1.0"
license: MIT
---

# GitHub & GitHub Pages Setup Skill

## Overview

This skill guides the end-to-end setup of a Quarto website repository on GitHub, including:

1. Checking whether the GitHub CLI (`gh`) is available and authenticated
2. Creating or connecting the GitHub repository
3. Verifying Git LFS tracking for `Attachments/`
4. Configuring `.github/workflows/publish.yml` for GitHub Actions
5. Enabling GitHub Pages (GitHub Actions source) and triggering the first deployment
6. Verifying the live site and troubleshooting common deployment errors

---

## Step 1: Preflight Check (`gh` CLI, Git, and Git LFS)

Before taking any GitHub actions, run a read-only preflight check to see what tools and remotes are already configured:

```bash
# 1. Check whether the GitHub CLI (gh) is installed
gh --version

# 2. Check whether gh is authenticated (and which account/scopes are active)
gh auth status

# 3. Check current Git remotes and branch
git remote -v
git branch --show-current

# 4. Check Git LFS installation and tracked files
git lfs --version
git lfs ls-files
```

### Decision Tree Based on Preflight Results

- **`gh` is installed AND `gh auth status` succeeds**:
  - Offer to automate repository creation, GitHub Pages activation, workflow triggering, and status checks via `gh`.
  - **Always ask the user to confirm** before creating a remote repository, pushing, or changing repository settings (confirm repository name, owner/organization, and `public` vs `private` visibility).
- **`gh` is installed, but NOT authenticated**:
  - Offer the user two choices:
    1. Authenticate now by running `gh auth login` (interactive, choose HTTPS or SSH and log in via browser), then use the automated `gh` steps below.
    2. Skip `gh` and follow the **Manual (GitHub Web UI)** steps below.
- **`gh` is NOT installed**:
  - Mention that `gh` can optionally be installed (`brew install gh` on macOS, `sudo apt install gh` on Debian/Ubuntu, `winget install GitHub.cli` on Windows — see <https://cli.github.com/>), and proceed with the **Manual (GitHub Web UI)** steps below.

---

## Step 2: Create or Connect the GitHub Repository

> **Visibility & GitHub Pages note:** GitHub Pages is available for free on **public** repositories. Publishing from a **private** repository requires a GitHub Pro, Team, or Enterprise plan.

### Option A: Using `gh` CLI

#### Creating a new repo from an existing local project directory

```bash
# Replace <repo-name> and choose --public or --private
gh repo create <repo-name> --public --source=. --remote=origin --push
```

To create the repo under an organization, use `<org>/<repo-name>`.

#### Creating a new repo from this template on GitHub

```bash
gh repo create <owner>/<new-repo-name> \
  --template <owner>/QuartoReportTemplate \
  --public \
  --clone
cd <new-repo-name>
```

#### Connecting an existing empty GitHub repository

```bash
git remote add origin https://github.com/<owner>/<repo-name>.git
git branch -M main
git push -u origin main
```

### Option B: Manual (GitHub Web UI)

1. On GitHub, either click **Use this template → Create a new repository** on the template repo, or create a new empty repository at <https://github.com/new>.
2. Choose the repository owner, name, and visibility (**Public** for free GitHub Pages).
3. If created from the template, clone it locally:
   ```bash
   git clone https://github.com/<owner>/<repo-name>.git
   cd <repo-name>
   ```
   Or if pushing an existing local folder to a new empty repo:
   ```bash
   git remote add origin https://github.com/<owner>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```

---

## Step 3: Verify Git LFS Setup for `Attachments/`

All files under `Attachments/` are tracked with Git LFS via `.gitattributes` (`Attachments/** filter=lfs diff=lfs merge=lfs -text`).

1. Verify Git LFS is installed (`git lfs --version`). If missing:
   - macOS: `brew install git-lfs`
   - Ubuntu/Debian: `sudo apt install git-lfs`
   - Windows: `winget install GitHub.GitLFS`
2. Initialize Git LFS (globally once per machine, or locally for this repo):
   ```bash
   git lfs install
   # or repo-local only:
   git lfs install --local
   ```
3. Pull any LFS objects after cloning:
   ```bash
   git lfs pull
   ```
4. Confirm `.gitattributes` tracks `Attachments/**` and verify tracked files:
   ```bash
   cat .gitattributes
   git lfs ls-files
   ```
5. Ensure `.github/workflows/publish.yml` checks out with `lfs: true` under `actions/checkout` so attachments are downloaded in CI instead of deployed as LFS pointer text files.

---

## Step 4: Review & Customize `.github/workflows/publish.yml`

This template includes `.github/workflows/publish.yml`, which automatically renders and deploys the Quarto website to GitHub Pages on every push to `main` (and on manual `workflow_dispatch` triggers).

### Key Components of `publish.yml`

- **`actions/checkout@v6` with `lfs: true`**: Downloads real attachment binaries from Git LFS.
- **`quarto-dev/quarto-actions/setup@v2`**: Installs Quarto (`version: '1.11.9'` by default; change to `'release'` to always track the latest stable release, or pin a specific version for reproducibility).
- **`actions/configure-pages@v5`** + **`actions/upload-pages-artifact@v4`** + **`actions/deploy-pages@v4`**: Deploys `_site/` directly as a GitHub Pages artifact. Generated HTML never needs to be committed to Git, and no personal access token (PAT) or custom secrets are required.
- **`permissions`**: Top-level `contents: read`; deploy job adds `pages: write` and `id-token: write`.

### Common Customizations for New Projects

- **Add page sanity checks** under `Check rendered site`:
  ```yaml
  - name: Check rendered site
    run: |
      test -s _site/index.html
      test -s _site/report.html
  ```
- **Different default branch**: Update `branches: [main]` if the repository uses another branch name.
- **Computational code cells (Python / R / Julia)**:
  - Either use `execute: freeze: auto` in `_quarto.yml` and commit `_freeze/` so CI renders without executing code, **or**
  - Add language setup steps (e.g., `actions/setup-python`, `r-lib/actions/setup-r`, or `julia-actions/setup-julia`) before `quarto render`.

---

## Step 5: Enable GitHub Pages (GitHub Actions Source)

GitHub Pages must be configured to deploy from **GitHub Actions** (not from a `gh-pages` branch or `/docs` folder).

### Option A: Using `gh` CLI

Check if Pages is already enabled:

```bash
gh api repos/{owner}/{repo}/pages
```

- If it returns **404 (Not Found)**, enable Pages with GitHub Actions as the build source:
  ```bash
  gh api -X POST repos/{owner}/{repo}/pages -f build_type=workflow
  ```
- If Pages already exists (for example, set to legacy branch mode), switch it to GitHub Actions:
  ```bash
  gh api -X PUT repos/{owner}/{repo}/pages -f build_type=workflow
  ```

*(Note: `gh api` automatically expands `{owner}` and `{repo}` from the current Git repository's `origin` remote.)*

### Option B: Manual (GitHub Web UI)

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. Confirm Actions are enabled under **Settings → Actions → General**.

---

## Step 6: Trigger, Monitor, and Verify Deployment

### Option A: Using `gh` CLI

Trigger the workflow manually (or push a commit to `main`):

```bash
gh workflow run publish.yml
```

Monitor recent runs and watch the live deployment:

```bash
gh run list --workflow=publish.yml --limit 5
gh run watch
```

If a run fails, inspect the failed step logs directly:

```bash
gh run view <run-id> --log-failed
```

Retrieve the live published URL once deployed:

```bash
gh api repos/{owner}/{repo}/pages --jq .html_url
```

### Option B: Manual (GitHub Web UI)

1. Push to `main`, or go to the repository's **Actions** tab.
2. Select **Render and publish Quarto site** in the left sidebar.
3. Click **Run workflow → Run workflow**.
4. Wait for both `build` and `deploy` jobs to turn green.
5. Click the published URL shown under the `deploy` job (typically `https://<owner>.github.io/<repo>/`).

### Optional: Add the Published URL to `README.md`

Once the site is live, update the project's `README.md` with the published link and an optional badge:

```markdown
[![Website](https://img.shields.io/badge/Website-Project_Report-blue.svg)](https://<owner>.github.io/<repo>/)
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `Error: Get Pages site failed` or `HttpError: Not Found` during `configure-pages` / `deploy-pages` | GitHub Pages is not enabled, or Source is not set to **GitHub Actions** | Enable Pages with `build_type=workflow` (`gh api -X POST repos/{owner}/{repo}/pages -f build_type=workflow`) or in **Settings → Pages → Source: GitHub Actions**. |
| `403` / `Resource not accessible by integration` on a private repo | Private repo on GitHub Free plan, or Actions workflow permissions restricted | Make the repo public (or upgrade to GitHub Pro/Team/Enterprise), and verify `pages: write` + `id-token: write` are present on the `deploy` job. |
| Deployment blocked by environment rules | The `github-pages` environment restricts which branches can deploy | Check **Settings → Environments → github-pages → Deployment branches and tags** and ensure `main` is allowed. |
| Images or PDFs in `Attachments/` are broken on the live site | `actions/checkout` did not pull Git LFS objects, or files weren't pushed via LFS | Confirm `lfs: true` is in `.github/workflows/publish.yml`, run `git lfs ls-files` locally, and ensure attachments were committed with Git LFS installed. |
| `quarto render` succeeds locally but fails in CI | Quarto version mismatch or missing runtime for executable code cells | Align `version` in `publish.yml` with local `quarto --version`; if using code cells, either enable `execute: freeze: auto` or install the required language runtime in `publish.yml`. |
| `gh api` fails with `403` / missing scope | `gh` token lacks `repo` or `workflow` scope | Run `gh auth refresh -s repo,workflow` and retry. |
