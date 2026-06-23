# EpochStages Wiki

Documentation site for the **EpochStages** mod, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
and published to GitHub Pages.

Pages live in [`docs/`](docs/) as Markdown — edit them and push; the GitHub Action rebuilds and deploys.

## Preview locally

```bash
pip install -r requirements.txt
mkdocs serve            # then open http://127.0.0.1:8000
```

## Deploy

Pushing to `main` runs [`.github/workflows/docs.yml`](.github/workflows/docs.yml), which builds the site
and publishes it to GitHub Pages. One-time setup: **Settings → Pages → Source → GitHub Actions**.

## First-time checklist

1. Create a GitHub repo named `epochstages-wiki` (or anything — update `mkdocs.yml` to match).
2. In `mkdocs.yml`, replace `YOURNAME` with your GitHub username.
3. `git push`, then set Pages source to **GitHub Actions**.
