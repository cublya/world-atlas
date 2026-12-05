# SEO and content pass, October 2026

Scope: developer discoverability for the data package and its static Pages site
(`docs/`). Decision: two guides on the site, no blog.

## Completed

- Guides `choosing-a-resolution` and `boundary-data-licensing`, linked and in
  the sitemap.
- JSON-LD licence now Natural Earth's terms (public domain, not CC0); README,
  `package.json` metadata; `source.json` and `id` claims corrected.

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
   Maldives and `land-10m.json`. Source shapefile is clean. Fix in
   `scripts/build.mjs`, check in `scripts/validate.mjs`, update the guide.
2. **Holy See draws nothing at 10m** (zero area) but counts in coverage.
3. **Western Sahara:** default view has `W. Sahara` (about 91,000 km²), while
   about 179,000 km² south of 27°40'N is inside Morocco. Landing page still says
   "not part of Morocco": fix the build or reword.
4. **Original package naming:** confirm the landing "used by world-atlas 2.x"
   and archived-original links fall under the attribution exception.

## Rename checklist ("World Atlas")

`docs/index.html` (8), `docs/guides/*/index.html` (8 each), README logo alt,
`docs/brand/logo-*.svg` (3), `docs/og-image.png`. CHANGELOG stays.

## Release checklist

- Material page change: update `<lastmod>` in `docs/sitemap.xml` and the guide's
  JSON-LD `dateModified` (hand-maintained).
- After a data release, rerun `scripts/measure/` and update the guides.

## Checks (2026-10-18)

Guide figures recomputed ([method](../../.references/seo/sources.md)); cited URLs
loaded; pages checked at 1280 and 390 px. Not run: `build`, `validate`, Rich
Results Test.

## Next steps

1. Submit `https://cublya.github.io/world-atlas/sitemap.xml` in Search Console
   (`/world-atlas/robots.txt` is not read).
2. Fix findings 1 to 3.
3. Guide candidate: using boundary views.
4. Check search data on 2027-01-18.
