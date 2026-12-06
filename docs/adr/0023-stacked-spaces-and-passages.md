# ADR-0023: Stacked spaces and passages

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

The maintainer wants physical worlds with underground realms beneath the surface, possibly in several levels, developed together with the orography tool. A heightmap stores a single elevation per point, so overlapping caverns cannot live in the surface's layers. Underground places must still match the surface geographically ("what lies beneath the capital?").

## Decision

- A space can be declared **below** a host space. It shares the host's grid, coordinates and detail areas, declares an approximate depth range, and has its own layers (cave floor, cave ceiling, cave mask, and any others).
- A stacked space inherits the host's celestial body, astronomy and time flow, but not insolation.
- Several levels are several stacked spaces, each below the previous one.
- A new base type, **passage**, connects two locations, usually in different spaces: cave mouths, shafts between levels, portals to other planes.
- Several spaces are supported **from the first milestone** (M0), and orography supports underground spaces from its first version (M1).

## Consequences

- `world.toml` declares spaces as a list; a stacked space has a `below` reference and no grid of its own.
- Every layer, binding and location states its space; the CLI takes a space argument.
- The viewer needs level switching, with the host's outline as an overlay (M3).
- Tools operate on one space at a time and need no knowledge of stacking, except orography's optional check against the host's terrain.

## Alternatives considered

- **Underground layers inside the surface space**: impossible with heightmaps when levels overlap.
- **Voxels**: true 3D, but costly and beyond "realistic enough".
- **Independent free spaces**: simple, but lose the geographic correspondence with the surface.
- **Deferring the implementation**: cheaper at first, but the maintainer wants underground realms together with orography, and retrofitting several spaces into a single-space core would cost more.
