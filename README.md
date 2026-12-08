# Humphrey Yusuf — Portfolio

A responsive, single-page portfolio presenting selected software, AI, automation and Android work.

## Live site

- Cloudflare Workers: https://humphrey-yusuf-portfolio.humphrey-yusuf.workers.dev
- GitHub source: https://github.com/Nexora-Apparel/humphrey-yusuf-portfolio

## Structure

- `index.html` — page markup, responsive styling, particle canvas and navigation interactions
- `assets/humphrey-yusuf.jpg` — owner-provided profile photograph
- `assets/favicon.svg` — HY site icon
- `wrangler.jsonc` — Cloudflare Workers Static Assets configuration
- `.assetsignore` — excludes repository metadata and documentation from public assets
- `.github/workflows/deploy-cloudflare.yml` — GitHub Actions deployment workflow

## Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts: Inter, Space Grotesk and DM Mono
- Cloudflare Workers Static Assets
- GitHub Actions + Wrangler

No application build step or package installation is required. The repository root is the static asset directory.

## Deployment

The production Worker is `humphrey-yusuf-portfolio`, deployed to:

https://humphrey-yusuf-portfolio.humphrey-yusuf.workers.dev

The GitHub Actions workflow is configured to deploy on pushes to `main`. To activate automated deployments, add a repository Actions secret:

1. Create a Cloudflare API token with permission to edit Workers Scripts for the account hosting this Worker.
2. In GitHub, open **Settings → Secrets and variables → Actions**.
3. Create a repository secret named `CLOUDFLARE_API_TOKEN` and paste the token value.

The Cloudflare account ID is already configured in the workflow. The workflow safely skips deployment until the token secret exists.

## Contact

humphrery87@gmail.com
