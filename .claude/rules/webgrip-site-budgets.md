---
paths:
  - "**/lighthouserc.json"
  - "**/scripts/axe-scan.ts"
---

# Lighthouse and axe

- Keep the budget numbers and page lists in this repository; the shared `lighthouse-budgets.yml` and `axe-scan.yml` workflows and [@webgrip/astro-site-toolkit](https://forgejo.webgrip.dev/webgrip/frontend-toolkit/src/branch/main/packages/astro-site-toolkit/README.md) carry only the machinery.
- Keep accessibility and SEO at `minScore: 1` on indexable pages, and fix a regression instead of lowering a score or budget or dropping a page: production waits for both gates, so a regression must not ship.
- Add every new indexable page to `collect.url`: the axe scan reads its page list from `lighthouserc.json`, so one entry covers both gates.
- Leave `noindex` pages such as the 404 out of Lighthouse, because they fail the SEO score by design, and cover them in the axe scan through `a11yOnlyPages`.
- Serve the build with `webgrip-serve-dist` as `startServerCommand`, so the budgets measure Cloudflare's clean URLs and gzip rather than a plain file server.
- Run `validate:a11y` after a build; it needs a Chrome binary at `CHROME_PATH`.
