# Marketing site

Static source for [https://impressipes.pages.dev](https://impressipes.pages.dev). This is the public marketing page. The signed-in app stays in `apps/web` and is not what this folder serves.

## How it was reconstructed

The page was not in this repository. It was saved from the live site: `index.html`, the compiled stylesheet `assets/index-Dpao9OG1.css`, the font files that stylesheet requests, `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, and `og.png`.

The live CSS filename is a Vite content hash, and the fonts are Fontsource files (`Bricolage Grotesque`, `DM Sans`, `Caveat`). Rebuilding a Tailwind project from those utility classes would risk drifting from the live page, because the theme (colors, blobs, display and hand fonts, buttons) only exists in the compiled CSS. The compiled CSS is committed as-is, so the page renders with the same rules as production. There is no build step.

`_headers` and `_redirects` are inferred from live responses, not downloaded. Cloudflare Pages does not serve those files.

- Every response sends `Access-Control-Allow-Origin: *`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Content-Type-Options: nosniff`, and `X-Frame-Options: DENY`.
- Files under `/assets/` send `Cache-Control: public, max-age=31536000, immutable`. HTML sends `public, max-age=0, must-revalidate`, which is the Pages default when a path has no cache rule.
- Unknown paths such as `/robots.txt` return the homepage with status 200. That is a Pages splat rewrite to `/index.html`.

## What we cannot see about the current deploy

This repo has no Wrangler config and no Pages workflow. GitHub Actions on `main` only runs lint and tests. It does not deploy this page. The product container deploys separately, through Coolify, to [https://impressipes.bancroft.io](https://impressipes.bancroft.io) (`mise run deploy`).

The `pages.dev` hostname and the cache headers show the live site is a Cloudflare Pages project. The project name is not in the response headers. This setup uses `impressipes`, which is the name to pass to Wrangler. A push to `main` does not update [https://impressipes.pages.dev](https://impressipes.pages.dev). Deploy it manually with the command below.

## Deploy

CI does not deploy this page. From the repo root, with both variables set for that one command (do not commit them):

```bash
CLOUDFLARE_API_TOKEN=... CLOUDFLARE_ACCOUNT_ID=... mise run deploy-landing
```

That runs `pnpm nx run landing:deploy`, which is:

```bash
npx --yes wrangler@4.171.0 pages deploy landing --project-name impressipes
```

`CLOUDFLARE_API_TOKEN` needs the Cloudflare **Account / Cloudflare Pages / Edit** permission. `CLOUDFLARE_ACCOUNT_ID` is the account that owns the `impressipes` Pages project. Wrangler reads both from the environment. `.assetsignore` keeps this README and `project.json` out of the upload.

`mise run deploy` is still the Coolify deploy for the app. It does not publish this folder.
