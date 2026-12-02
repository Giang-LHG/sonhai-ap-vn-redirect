# sonhai.ap.vn HTTPS redirect

Static GitHub Pages site for `https://sonhai.ap.vn/`. It sends visitors to
`https://www.sonhai.ap.vn/`, preserving paths, query strings, and fragments
when JavaScript is enabled. The HTML refresh and visible link are fallbacks.

`www.sonhai.ap.vn` remains hosted on Cloudflare Pages. This repository contains
only the apex-domain redirect, not the game itself.

## Hosting and DNS

- GitHub Pages source: `main` branch, `/` (root).
- Custom domain: `sonhai.ap.vn` (`CNAME` file).
- BKNS DNS: four apex `A` records pointing to GitHub Pages:
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
- Preserve the existing `www` CNAME to `son-hai-di-luc.pages.dev`.
- Enable **Enforce HTTPS** in GitHub Pages once its certificate is issued.

GitHub Pages serves a static page, so the redirect is performed in the browser
rather than via an HTTP 301 response.
