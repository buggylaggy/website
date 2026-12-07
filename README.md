# Buggy Laggy

The static website for Buggy Laggy Limited: one dark page with the studio's logo, a row per app (Errant Ant and Errant
Tools) and contact links. It is an Astro static site with its own CSS and Source Sans 3
(`@fontsource-variable/source-sans-3`, as errantant.com uses).

The app icons are copies from the ErrantAnt.Website repository: `public/errant-ant.webp` is its
`public/art/readers-edition-256.webp` and `public/errant-tools.webp` its `public/art/errant-tools-256.webp`. The
Steam and Microsoft Store links are copies of `stores` in that repository's `src/data/site.ts`; update them there first.
The logo, `public/logo.svg`, is a copy of `buggylaggy_logo_white.svg` from the ErrantAnt repository's
`Assets/BuggyLaggy/` folder, where the blue version and PNGs live, as are `favicon.ico` (`buggylaggy_favicon.ico`) and
`apple-touch-icon.png` (`buggylaggy_apple_touch_icon_180.png`).

## Local development

```bash
npm install
npm run dev
```

Build the production site with:

```bash
npm run build
```

## GitHub Pages

The included workflow deploys each push to the `main` branch. In the GitHub repository settings, select **GitHub Actions** as the Pages source and configure `buggylaggy.com` as the custom domain. The deployed site includes `public/CNAME` for that domain; DNS records still need to be configured with the domain provider.
