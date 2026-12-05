# SEO and content pass, October 2026

Scope: developer discoverability for the data package and its static Pages site
(`docs/`, deployed by `pages.yml` on `docs/` pushes to `master`). Decision: two
guides on the site, no blog.

## Completed

Two site guides, corrected licence JSON-LD, README and package metadata.

## Proposed GitHub settings

- Description: "World country and land boundaries as TopoJSON from Natural
  Earth, at 10m, 50m and 110m, with UN-style and independent boundary views."
- Topics: `topojson`, `geojson`, `natural-earth`, `world-map`, `countries`,
  `boundaries`, `cartography`, `gis`, `d3`, `choropleth`, `open-data`,
  `public-domain`.

## Findings for the owner (data)

1. **10m degenerate rings** (quantization 1e5). `countries-10m.json`: 3 reversed
   rings (Maldives) and zero-area rings in the Bahamas, Japan, Maldives, Mexico,
   Seychelles, Spain, U.S. Minor Outlying Islands and Holy See. `land-10m.json`:
   7 reversed, 173 zero-area. Plain d3-geo then fills the whole sphere for the
   Maldives and `land-10m.json`. Source shapefile is clean. The resolution guide
   documents a workaround. Fix in
   `scripts/build.mjs`, check in `scripts/validate.mjs`, update the guide.
2. **Holy See draws nothing at 10m** (zero area) but counts in coverage.
3. **Western Sahara:** default view has `W. Sahara` (about 91,000 km²), while
   about 179,000 km² south of 27°40'N is inside Morocco. Landing page still says
   "not part of Morocco": fix the build or reword. The licensing guide states what
   the data does.
4. **Original package naming:** confirm the landing "used by world-atlas 2.x"
   and archived-original links fall under the attribution exception.

## Product name

The site is hand-written static HTML with no build step, so there is no
single constant to route "World Atlas" through. Adding a build only for that
would cost more than it saves. Rename checklist: `docs/index.html` (8),
`docs/guides/*/index.html` (8 each: title suffix, `og:site_name`, header,
breadcrumbs, JSON-LD, footer), `README.md` logo alt, `CHANGELOG.md` (history,
leave), `docs/brand/logo-*.svg` wordmarks (3), and `docs/og-image.png`.

## Release checklist

- Material page change: update `<lastmod>` in `docs/sitemap.xml` and the guide's
  JSON-LD `dateModified` (hand-maintained).
- After a data release, rerun `scripts/measure/` and update the guides.

## Checks (2026-10-18)

- Run: every guide figure recomputed from the committed files (method in
  [sources.md](../../.references/seo/sources.md)); all cited URLs loaded on 2026-10-18; pages
  served locally and checked in Chromium at 1280 and 390 px: no console
  errors, no failed requests, no horizontal overflow, one H1, JSON-LD parses.
- Not run: `npm run build` / `npm run validate` (no data or script changes),
  Rich Results Test on the deployed pages.

## Next steps

1. Submit `https://cublya.github.io/world-atlas/sitemap.xml` in Search Console
   (`/world-atlas/robots.txt` is not read; only the host root's is) and inspect
   the live guide pages after deploy.
2. Fix findings 1 to 3, then update the resolution guide.
3. Guide candidate: boundary views (switching, `boundaryView`,
   `policyMergedMapUnits`) with worked examples.
4. Check search data on 2027-01-18.
