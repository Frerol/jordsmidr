# ADR-0005: Elevations in meters, float32

- **Status:** Accepted (sea level amended by ADR-0025: a temporal property of each space)
- **Date:** 2026-12-04

## Context

The original design stored elevations normalized between 0 and 1. Tectonics, climate (temperature lapse rate with elevation), measurements and the bridge to external tools need physical values.

## Decision

Elevations and depths are stored in **meters, float32, signed**. Sea level is configurable in the manifest (`sea_level_m`). Normalization to 0–1 or 0–65535 happens only on export.

## Consequences

- Tools use the values directly in physical computations.
- Tool parameters are in physical units (`ridge_amplitude_m`, `talus_angle_deg`), which is more intuitive.
- Importing a PNG requires stating the elevation range it represents.

## Alternatives considered

- **Normalized 0–1 with a scale in the manifest**: compatible with PNG, but forces every tool to convert.
