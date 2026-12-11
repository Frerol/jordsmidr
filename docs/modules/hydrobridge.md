# Tool: hydrology bridge

Crate: `jordsmidr-hydrobridge`.

## Goal

Jordsmidr does not simulate hydrology. This tool handles both ends of the round trip with specialized software (Gaea, World Machine, Wilbur and others):

1. **Export** the space's `terrain` role, in the format and scale the external tool expects.
2. **Import** back what it produced (eroded terrain, flow accumulation, river and lake masks) as new project layers, never overwriting the exported terrain.

Inputs and outputs are roles (topic 1.2, section 11; ADR-0020).

## Export

- Formats: 16-bit PNG and 16-bit RAW (little-endian), with the elevation range mapped to 0–65535.
- An `export.json` file accompanies the package with the space, the date, the elevation range, cell size and the sea level of the space on that date (ADR-0025), so that import can reverse the mapping.
- Export accepts a date and uses the **effective** terrain on it (base layer plus valid patches; topic 1.2, section 7). Without a date, it uses the present.
- Crops: export only a region, with an optional margin to avoid edge artifacts.
- On the spherical grid, export always produces projected flat crops.
- Per-tool profiles (`--tool gaea`, `--tool wilbur`…) adjust resolution, format and orientation to what each tool handles best.

## Import

- Elevations back in meters, using the `export.json` of the matching package, as a candidate for the `terrain` role: since the role is already bound, the switch is offered, never made automatically (ADR-0020).
- River and lake masks as `mask` layers, bound to `river_mask` and `lake_mask` when those roles are unbound.
- Flow accumulation as a `scalar` layer (`flow_accumulation`).
- **Re-importing** the same package updates the layers of the previous import instead of creating new ones; locked layers are skipped.
- Provenance records `"tool": "import"`, the external tool and the originating export package.
- Optional utility: vectorize a river mask into a **vector layer** (GeoJSON). Turning rivers into entities is the features tool's job, not this tool's.

## Comparison

`jordsmidr hydro diff` produces a layer with the difference between the terrain sent and what came back, to show how much the external tool changed the terrain.

## To do

- An export and import guide for each supported external tool, in `docs/guides/`.
