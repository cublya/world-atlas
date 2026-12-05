# Measurement scripts

Reproduce the figures in `docs/guides/*/index.html` from the committed artifacts.
Read-only; no dev server.

```sh
npm ci
node scripts/measure/resolution-metrics.mjs   # size, geometry, SVG, coverage
node scripts/measure/degenerate-rings.mjs     # zero-area and reversed rings
# not repository dependencies, needed by the two scripts below
npm install --no-save topojson-simplify@3 polygon-clipping@0.15
node scripts/measure/boundary-checks.mjs      # point-in-country, Western Sahara
node scripts/measure/simplify-coverage.mjs    # 10m simplified to 50m budget
```

Figures in the guides were measured on 3.0.0 with Node.js 26.
