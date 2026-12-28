---
paths:
  - "**/src/pages/**"
  - "**/src/components/**"
  - "**/src/layouts/**"
  - "**/src/content/**"
  - "**/src/i18n/**"
  - "**/src/config/**"
  - "**/src/styles/**"
---

# Astro pages and copy

- Never add an `is:inline` or `define:vars` script below the CSP meta; pass data to a script through `data-` attributes, because only the pre-paint theme script above the meta escapes the CSP.
- State only what is true today. Never invent numbers, customers, testimonials, client logos, prices or benchmarks, use no emoji in site copy, and label what is decided but not built as planned instead of a "coming soon" placeholder.
- Take business and release facts (contact details, prices, profile URLs, the current release) only from `src/config/site.ts`. A `null` there renders nothing or an honest pre-launch state; never hardcode the value in a page.
- Give every locale the same keys and add a key to all of them in one change: the locales are typed against each other, so a missing translation is a compile error, not a runtime fallback.
- The dark palette exists twice in `src/styles/tokens.css`, under `prefers-color-scheme: dark` and under `[data-theme='dark']`; change both blocks, because the system setting and the theme toggle each read only one.
