# aSumoranda [![License: CC-BY-SA-4.0](https://img.shields.io/badge/License-CC--BY--SA--4.0-green.svg)](/LICENSE.md)

**ｱｽﾓﾗﾝﾀﾞ**

**See: https://blog.asumo.dev/**

---

[![VitePress](https://img.shields.io/badge/Generated_with-VitePress-5C73E7?logo=vitepress&logoColor=white)](https://vitepress.dev/)
[![Netlify Status](https://api.netlify.com/api/v1/badges/9d1423c0-2e0e-4276-a46a-4c97bb3683c4/deploy-status)](https://app.netlify.com/projects/asumoranda/deploys)

## Deploy

The `Deploy` GitHub Actions workflow generates the font subsets, builds the site,
and deploys it to Netlify. The generated subsets under
`docs/.vitepress/theme/fonts/` are not committed.

Configure these repository secrets for Netlify deployment:

- `NETLIFY_AUTH_TOKEN`
- `NETLIFY_SITE_ID`

Disable Netlify's automatic builds for the repository so that only this workflow
publishes production deployments. To preview the site locally, run
`uv run python scripts/subset_fonts.py` before `yarn docs:dev` or
`yarn docs:build`.
