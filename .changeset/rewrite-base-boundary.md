---
'astro': patch
---

Fixes `Astro.rewrite()` and `context.rewrite()` stripping the configured `base` from a target that only shares a prefix with it when `base` has no trailing slash (for example `base: '/docs'`, or any base with `trailingSlash: 'never'`). Rewriting to `/docsify` no longer resolves to `/ify`.
