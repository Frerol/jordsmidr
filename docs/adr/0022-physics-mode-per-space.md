# ADR-0022: Physics mode per space

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Physical tools (tectonics, the orrery, computed insolation) and their plausibility checks assume the laws of physics. Fantasy worlds include spaces where they do not hold: astral planes, fae realms, disc worlds. In those spaces, notes such as "orbit unstable" or "no latitude set" would only nag the author (ADR-0015). The documents also used "flat" ambiguously, for the grid and for the shape of a world.

## Decision

- Each space has a **physics mode**: `physical` (default) or `free`.
- In a **free** space, physical plausibility checks are silent, physical tools are not offered by default (they can still be run), insolation can be painted, and astronomy is optional.
- In a **physical** space, a `flat` grid is a **regional map of a round world** and has a latitude, given by the latitude of the map's center. A disc world is a free space that uses a flat grid.
- Magical exceptions inside a physical space are handled with patches, not with a mode change.

This clarifies ADR-0004: the `flat` grid describes the map, not the shape of the world.

## Consequences

- Each check and each tool declares whether it is physical.
- Climate reads insolation as a role (ADR-0020), computed in physical spaces and painted in free ones.
- The time model accepts spaces without astronomy.

## Alternatives considered

- **No mode, all checks always on**: simple, but nags authors of non-physical spaces.
- **Per-domain switches** (geology, astronomy, climate separately): precise, but complex; optional tools plus a single switch cover the intermediate cases.
