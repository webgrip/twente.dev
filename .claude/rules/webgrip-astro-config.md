---
paths:
  - "**/astro.config.*"
---

# Astro config

- Build `output: 'static'`: the site is served as static assets from Cloudflare's edge, with at most a small Worker beside it.
- Keep `compressHTML: false` together with the shared Prettier config's `astroCompressHTML: 'none'`: the compressor drops the line break Prettier puts between text and the element after it, so `Mail\n<a>` ships as `Mail<a>`.
- Keep `build.format: 'file'`, `trailingSlash: 'never'` and wrangler's `html_handling = "auto-trailing-slash"` together; change one alone and clean URLs break.
- Keep `vite.build.assetsInlineLimit: 0`, because an asset Vite inlines as a `data:` URI (a font subset, for one) is blocked by `font-src 'self'`.
- Keep the CSP in `security.csp` without `'unsafe-inline'`, and `webgrip-validate-csp` in the `build` script, which fails the build when an inline script or style is not authorised by its page's CSP.
- Keep Shiki off (`syntaxHighlight: false` or `'prism'`), because its inline styles cannot be authorised by the hash-based meta CSP.
- Exclude every `noindex` page, the 404 at least, in the sitemap filter: a sitemap entry asks to be indexed and contradicts the `noindex`.
- Keep `ASTRO_TELEMETRY_DISABLED = "1"` in `mise.toml` and in the workflows' `env`, because Astro otherwise phones home on first run, in CI too.
