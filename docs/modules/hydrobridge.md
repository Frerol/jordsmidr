# Tool: hydrology bridge

Crate: `jordsmidr-hydrobridge`.

## Goal

Jordsmidr does not simulate hydrology. This tool handles both ends of the round trip with specialized software (Gaea, World Machine, Wilbur and others):

1. **Export** an elevation layer in the format and scale the external tool expects.
2. **Import** back what it produced (eroded terrain, flow accumulation, river and lake masks) as project layers, without overwriting the original.

## Export

- Formats: 16-bit PNG and 16-bit RAW (little-endian), with the elevation range mapped to 0–65535.
- An `export.json` file accompanies the package with the elevation range, cell size and sea level, so that import can reverse the mapping.
- Crops: export only a region, with an optional margin to avoid edge artifacts.
- In spherical worlds, export always produces projected flat crops.
- Per-tool profiles (`--tool gaea`, `--tool wilbur`…) adjust resolution, format and orientation to what each tool handles best.

## Import

- Elevations back in meters, using the `export.json` of the matching package.
- River and lake masks as `mask` layers.
- Flow accumulation as a `scalar` layer.
- Provenance records `"tool": "import"`, the external tool and the originating export package.
- Optional utility: vectorize a river mask into GeoJSON.

## Comparison

`jordsmidr hydro diff` produces a layer with the difference between the terrain sent and what came back, to show how much the external tool changed the terrain.

## To do

- An export and import guide for each supported external tool, in `docs/guides/`.
