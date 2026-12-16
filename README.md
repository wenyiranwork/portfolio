# Wen Yiran Portfolio — static site deploy

`index.html` is the exported site (single self-contained file, 7.1 MB, all images inlined).
No build step needed. `.nojekyll` tells GitHub Pages to serve the file as-is.

## GitHub Pages (free)
1. Push `index.html` and `.nojekyll` to the `main` branch (repo root).
2. Repo Settings -> Pages -> Source: **Deploy from a branch**, branch `main`, folder `/ (root)` -> Save.
3. Live at `https://wenyiranwork.github.io/portfolio` with automatic HTTPS. Every push to `main` redeploys.

## DigitalOcean App Platform (free tier)
1. Push this folder to a GitHub repo and use `app.yaml` (edit in your GitHub username).
2. In DigitalOcean: Create -> App Platform -> GitHub -> pick the repo + `main` branch.
3. Component type **Static Site**, build command blank, confirm the **$0 static site** tier, Create App.

## Notes
- This is a snapshot: later edits in Muse need a fresh export (`index.html`) pushed to the repo to go live.
- A custom domain can be added later (Pages: repo Settings -> Pages -> Custom domain; App Platform: Settings -> Domains).
