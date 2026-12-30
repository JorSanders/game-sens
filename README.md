# 1:1 aim

Live at **https://game-sens.jor.dev/**

A static site about achieving 1:1 aim across Overwatch, CS2, Valorant, Apex Legends, and Marvel Rivals:
any weapon, any zoom. Crosshair-matched (0% monitor distance) settings up front, then the
explanation: what 1:1 actually means, which interpretation to pick, how FOV and the
flat-screen tangent stretch come into play, per-game yaw values, eDPI, and per-game zoom
value tables with sources.

- **My recommendations**: per-game base sens + scoped values, ready to copy (1600 DPI, 16:9).
- **Calculator**: enter any base game/sens/DPI (plus OW/Apex FOV and CS2 aspect ratio),
  get 0% matches for every game with a pro-eDPI range check.
- **Write-up**: what 1:1 means, which 1:1 to pick, FOV, the formulas, yaw, eDPI.
- **Chart**: the exact-1:1 curve per Overwatch scoped-FOV group (Chart.js, vendored).
- **Zoom values**: per-game tables (Overwatch heroes, CS2 zoom levels, Valorant weapons,
  Apex optics, Marvel Rivals) with community sources.

No build step. Vanilla HTML + CSS + JS with relative paths.

## Run locally

```sh
npm run dev
```

Then open http://localhost:6705.

## Files

```
index.html            the whole site (tables, calculator, chart, article, JSON-LD)
css/style.css         styles on top of the brand tokens (responsive, light/dark, WCAG AA)
js/app.js             hero data, formulas, calculator, Chart.js setup
vendor/               Chart.js 4.4.1 with its license
brand/                jor.dev brand copied by brand/scripts/install.sh: tokens.css, base.css, fonts/, logo/
favicon.svg           the jor.dev icon, from brand/logo/icon.svg
favicon.ico           32x32 icon from brand/logo/png/
apple-touch-icon.png  180x180 icon from brand/logo/png/
CNAME                 custom domain for GitHub Pages (game-sens.jor.dev)
.nojekyll             disables Jekyll processing on GitHub Pages
robots.txt            crawler policy + sitemap pointer
sitemap.xml           sitemap
LICENSE               the Unlicense
.editorconfig         editor settings shared across my projects
```

## Deployment

Hosted on GitHub Pages from the `main` branch, root folder, with the custom domain
`game-sens.jor.dev` (CNAME record pointing to `jorsanders.github.io`). Pushing to `main`
deploys automatically.

## The math

With `F1` = hipfire horizontal FOV, `F2` = scoped horizontal FOV, `p` = monitor-distance
fraction (0…1), angles in degrees:

- Linear / FOV-ratio (100% monitor distance): `sens% = F2 / F1 × 100`
- Tangent ("true 1:1", 0% monitor distance): `sens% = tan(F2/2) / tan(F1/2) × 100`
- General (exact at monitor distance `p`):
  `sens%(p) = atan(p·tan(F2/2)) / atan(p·tan(F1/2)) × 100`

## Data disclaimer

There is no official or datamined source for the scoped FOVs. All values are
community-derived (reverse-engineered from cm/360 measurements, 16:9); sources are
linked on the site. All game titles are trademarks of their respective owners; this is
an unofficial fan resource.
