<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cublya/world-atlas/master/docs/brand/logo-white.svg">
    <img src="https://raw.githubusercontent.com/cublya/world-atlas/master/docs/brand/logo-black.svg" alt="World Atlas" width="180">
  </picture>
</p>

# @cublya/world-atlas

[![npm](https://img.shields.io/npm/v/@cublya/world-atlas)](https://www.npmjs.com/package/@cublya/world-atlas)
[![CI](https://github.com/cublya/world-atlas/actions/workflows/ci.yml/badge.svg)](https://github.com/cublya/world-atlas/actions/workflows/ci.yml)
[![Data: public domain](https://img.shields.io/badge/data-public%20domain-green)](DATA_LICENSE.md)
[![Code: ISC](https://img.shields.io/badge/code-ISC-blue)](LICENSE)

World country and land boundaries as TopoJSON, built from
[Natural Earth](https://www.naturalearthdata.com/) at 10m, 50m and 110m, in a UN-style or independent boundary view. Builds use pinned, checksummed
sources; CI checks boundary policy and that 10m files hold all 193 UN member
states by ID. Some tiny 10m polygons collapse in quantization and
[do not draw](https://cublya.github.io/world-atlas/guides/choosing-a-resolution/#ten-m-islands).

A maintained fork of the archived
[`topojson/world-atlas`](https://github.com/topojson/world-atlas), keeping its
six artifact names and object structure and adding boundary-view variants.

Natural Earth data is [public
domain](https://www.naturalearthdata.com/about/terms-of-use/): commercial use,
modification, and redistribution are permitted without permission or required
attribution. The build code remains ISC-licensed.

**[Project site](https://cublya.github.io/world-atlas/)** ·
**[Choosing a resolution](https://cublya.github.io/world-atlas/guides/choosing-a-resolution/)** ·
**[Licensing boundary data](https://cublya.github.io/world-atlas/guides/boundary-data-licensing/)**

## Quick start

A data package: no dev server, no environment variables.

| Item | Value |
| --- | --- |
| Rebuild | `npm run build` |
| Validate | `npm run validate` |
| Site deploy | push `docs/` to `master` |
| Live URL | https://cublya.github.io/world-atlas/ |

## Install

```sh
npm install @cublya/world-atlas
```

```js
import world from "@cublya/world-atlas/countries-10m.json" with { type: "json" };
```

## Boundary views

Default `countries-*.json` files use a UN-style view:

| Area | Default view |
| --- | --- |
| Crimea | Assigned to Ukraine |
| Kosovo | Dissolved into Serbia |
| Northern Cyprus, U.N. Buffer Zone | Dissolved into Cyprus |
| Somaliland | Dissolved into Somalia |
| Baikonur | Dissolved into Kazakhstan |
| Western Sahara | `W. Sahara` (`EH`/`ESH`/`732`) |

The `W. Sahara` feature does not cover the whole territory: Natural Earth's de
facto depiction puts much of it inside the Morocco feature.

`countries-independent-*.json` keeps Natural Earth's map units (Kosovo, Northern
Cyprus, Somaliland and others) separate:

```js
import world from "@cublya/world-atlas/countries-independent-10m.json" with { type: "json" };
```

## Coverage

10m and 50m hold all UN member states and both observer states by ID; 110m omits
microstates. `npm run validate` prints the counts; names and sizes are in
[Choosing a resolution](https://cublya.github.io/world-atlas/guides/choosing-a-resolution/).

## Rebuilding

```sh
npm ci
npm run build
npm run validate
```

Sources, quantization and output names are fixed in
[`scripts/build.mjs`](scripts/build.mjs); downloads cache in the ignored
`build/` directory. [`source.json`](source.json) records the Natural Earth
version and checksums. CI fails if output drifts.

## Usage examples

In a browser, using [d3-geo](https://github.com/d3/d3-geo) and Canvas:<br>
https://observablehq.com/@d3/world-map

In a browser, using [d3-geo](https://github.com/d3/d3-geo) and SVG:<br>
https://observablehq.com/@d3/world-map-svg

In Node, using [d3-geo](https://github.com/d3/d3-geo) and [node-canvas](https://github.com/Automattic/node-canvas):<br>
https://bl.ocks.org/mbostock/885fffe88d72b2a25c090e0bbbef382f

## Project site

`pages.yml` deploys `docs/` on push to `master`; the pages are hand-written HTML
with no build step, by decision.

- No blog: guides on the site serve the real questions better.
- After a material page change, update `<lastmod>` in `docs/sitemap.xml` and the
  guide's JSON-LD `dateModified` by hand.
- Dataset JSON-LD licence points at Natural Earth's terms (public domain, not
  CC0), following
  [dataset structured data](https://developers.google.com/search/docs/appearance/structured-data/dataset).
- After a data release, rerun [`scripts/measure`](scripts/measure/README.md) and
  update the guides.
- `/world-atlas/robots.txt` is never read; submit the sitemap by hand.

## File reference

Unprojected, quantized [TopoJSON](https://github.com/topojson/topojson-specification)
in decimal degrees. Country files hold `countries` and `land` (land is
[merged](https://github.com/topojson/topojson-client/blob/master/README.md#merge)
from countries); land files hold `land`.

| File (download) | Natural Earth source |
| --- | --- |
| <a name="countries-110m.json"></a>[`countries-110m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/countries-110m.json) | [Admin 0, 110m](http://www.naturalearthdata.com/downloads/110m-cultural-vectors/) |
| <a name="countries-50m.json"></a>[`countries-50m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/countries-50m.json) | [Admin 0, 50m](http://www.naturalearthdata.com/downloads/50m-cultural-vectors/) |
| <a name="countries-10m.json"></a>[`countries-10m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/countries-10m.json) | [Admin 0, 10m](http://www.naturalearthdata.com/downloads/10m-cultural-vectors/) |
| <a name="land-110m.json"></a>[`land-110m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/land-110m.json) | [Land, 110m](http://www.naturalearthdata.com/downloads/110m-physical-vectors/) |
| <a name="land-50m.json"></a>[`land-50m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/land-50m.json) | [Land, 50m](http://www.naturalearthdata.com/downloads/50m-physical-vectors/) |
| <a name="land-10m.json"></a>[`land-10m.json`](https://cdn.jsdelivr.net/npm/@cublya/world-atlas@3.0.0/land-10m.json) | [Land, 10m](http://www.naturalearthdata.com/downloads/10m-physical-vectors/) |

<a name="countries-independent"></a>`countries-independent-{10m,50m,110m}.json` have the same structure.

<a name="countries"></a>

### *world*.objects.countries

<img src="https://raw.githubusercontent.com/cublya/world-atlas/master/img/countries.png" width="480" height="300">

| Field | Value |
| --- | --- |
| `id` | [ISO 3166-1 numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric) |
| `properties.name` | e.g. `"Netherlands"` |
| `properties.boundaryView` | `"un"` or `"independent"` |

`id` is a string such as `"528"`; features without an ISO code (such as Bir
Tawil at 10m) have none. Other
properties may include `nameLong`, `adm0A3`, `isoA2`, `isoA3`, `isoN3`, `type`,
`sovereignty`, `fclassIso`, `fclassTlc`, `note` and `policyMergedMapUnits`
(marks merged features in default files).

<a name="land"></a>

### *world*.objects.land

<img src="https://raw.githubusercontent.com/cublya/world-atlas/master/img/land.png" width="480" height="300">
