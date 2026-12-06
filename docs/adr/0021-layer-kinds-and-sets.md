# ADR-0021: Layer kinds, integer rasters and layer sets

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

ADR-0006 stores every raster as single-band float32 TIFF. The physical geography tools need data that does not fit that well: directions (wind) and orientations (mountain ridges), whose angles break when resampled or averaged across 0°/360°; categories (crust type, Köppen, biome), which must never be interpolated; and groups of related layers (twelve climate months).

## Decision

- Layer kinds: `height`, `mask`, `scalar`, `direction`, `orientation`, `categorical`.
- `direction` and `orientation` are stored as **two-band float32 TIFF** with the vector components (u, v). Orientations, which have no sense (0° equals 180°), store the doubled angle. The interface shows azimuths.
- `categorical` layers are stored as **integer TIFF** (uint8 or uint16), with a class table (id, key, name, color) in the `.layer.json` metadata. They are resampled by nearest neighbor or mode.
- A **layer set** is an ordered group of layers of the same kind, handled as one (the climate months).

This amends ADR-0006, which remains valid for every other kind: single-band float32 TIFF.

## Consequences

- The raster reader and writer support two-band float32 and single-band integer TIFF.
- Resampling is chosen by kind.
- Layer metadata gains the class table and set membership.

## Alternatives considered

- **Angles in degrees in a single band**: readable, but averaging 359° and 1° gives 180°.
- **Categories as float32**: works, but invites interpolation and wastes space.
- **One file per month without a set**: works, but every tool and view must rediscover the grouping.
