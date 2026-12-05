Site content lives in `_src/content.json`, the gallery photo list in `_src/gallery.json` and the page layout in `_src/index.html`. Do not edit the generated files by hand: `index.html`, the section folders' `index.html`, `404.html`, `gallery/previews.json`, `_redirects` (the short links like `/x`), `email.html` and `sitemap.xml`.

After every project change, run `bun scripts/generate-route-pages.js` to rebuild all generated pages and the sitemap before finishing.

Every push to `master` deploys the site to Cloudflare Workers through Workers Builds (Cloudflare's Git connection to this repo). `wrangler.jsonc` configures it, `.assetsignore` lists files that must not be published, and `_headers` sets caching.
