# Blog

`serve.js` serves `dist/` on :3000 and proxies `/api/*` to `:4000`. Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds and deploys to `gh-pages`.
