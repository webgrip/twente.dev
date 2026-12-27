---
paths:
  - "**/eslint.config.*"
  - "**/tsconfig.json"
  - "**/.prettierrc*"
---

# Shared @webgrip configs

The configs come from [webgrip/frontend-toolkit](https://forgejo.webgrip.dev/webgrip/frontend-toolkit/src/branch/main/README.md).

- Spread `@webgrip/eslint-config-astro` and append the repository's own entries after it; never copy or fork the base, because the packages exist so the sites' copies can never fork again.
- Extend `@webgrip/tsconfig/astro-static.json` and keep only `include` and `exclude` locally, because TypeScript resolves those relative to the file that declares them.
- Set `"prettier": "@webgrip/prettier-config"` in `package.json` and keep no `.prettierrc.json`; to change an option, spread the shared config in a `.prettierrc.cjs`.
- Keep per-site decisions (lint globals, budgets, banned copy) in the site, and propose a change to frontend-toolkit only for what is identical across the sites.
