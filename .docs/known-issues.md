# Known issues and next steps

## Findings for the owner (data, not fixed)

1. Reversed and zero-area rings in the 10m files. Quantization at 1e5 collapses tiny islands.
   - `countries-10m.json` has 3 reversed rings (Maldives) and zero-area rings in the Bahamas, Japan, the Maldives, Mexico, Seychelles, Spain, U.S. Minor Outlying Islands and the Holy See.
   - `land-10m.json` has 7 reversed and 173 zero-area rings.
   - With plain d3-geo, the Maldives feature and `land-10m.json` draw as fills over the whole sphere. The source shapefile has none of these.
   - Fix in `scripts/build.mjs` (drop zero-area rings, rewind reversed ones after quantization) and add a check to `scripts/validate.mjs`. Update the resolution guide, which documents a workaround, once fixed.
2. The Holy See draws nothing at 10m. Its polygon has zero area, yet it counts toward the "2 / 2 observer states" coverage, which checks ids only.
3. Naming the original package. The landing data-model section still says "used by world-atlas 2.x", and README and footer link the archived original as attribution. Confirm these fall under the attribution exception.

## Product name

The site is hand-written static HTML with no build step, so there is no single constant to route the product name through. Rename checklist:

- `docs/index.html` (8 places)
- `docs/guides/*/index.html` (8 each: title suffix, `og:site_name`, header, breadcrumbs, JSON-LD, footer)
- `README.md` logo alt
- `CHANGELOG.md` (history, leave)
- `docs/brand/logo-*.svg` wordmarks (3)
- `docs/og-image.png`

## Next steps

1. After merge, the Pages workflow deploys `docs/`. Inspect the live guide pages and submit `https://cublya.github.io/world-atlas/sitemap.xml` in Search Console.
2. Fix findings 1 and 2, then update the resolution guide.
3. Next guide candidate: using the boundary views (switching, `boundaryView`, `policyMergedMapUnits`) with worked examples.
4. Check date for search data: 2027-01-18.
