# redline9ks.github.io

Source for the redline9ks research blog, built with [Quarto](https://quarto.org).

## How it publishes

Push to `main`. The GitHub Action in `.github/workflows/publish.yml` renders the site with
Quarto in CI and pushes the built HTML to the `gh-pages` branch. **No local Quarto install
is required.**

One-time setup after the first push:
1. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
2. Select branch **`gh-pages`**, folder **`/ (root)`**. Save.
3. Wait for the Action + Pages build; the site goes live at `https://redline9ks.github.io`.

## Local preview (optional — only if Quarto is installed)

```bash
quarto preview        # live-reload dev server
quarto render         # build into _site/
```

## Structure

| path | what |
|------|------|
| `_quarto.yml` | site config (dark `darkly` theme, navbar, no analytics/comments) |
| `index.qmd` | home + post listing |
| `about.qmd` | about (pseudonym voice) |
| `research.qmd` | project index with repo links |
| `posts/` | blog posts (one folder each) |
| `styles.css` | minimal dark tweaks |
