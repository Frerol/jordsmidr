# ADR-0004: Abstract grid: flat first, equirectangular later

- **Status:** Accepted (clarified by ADR-0022: the flat grid is a regional map, not the shape of the world; `equirectangular` is now scheduled after tectonics on the flat grid, in M10)
- **Date:** 2026-12-04

## Context

Regional worlds (a single continent) fit well on a flat grid. Plate tectonics and climate assume a sphere. External hydrology tools work on a plane.

## Decision

The core defines an **abstract grid** (conversion between world coordinates and cells, distances and areas) with two implementations:

- `flat`: coordinates in meters, with x pointing east, y pointing north and the origin at the bottom-left corner, as in QGIS. Implemented first.
- `equirectangular`: longitude and latitude. Implemented together with tectonics.

Vector layers use world coordinates, never pixels. The inversion between the y axis (pointing north) and raster row order (starting at the top) is hidden inside the grid. Besides the base grid, a project can have higher-resolution detail areas (ADR-0010). Tectonics may simulate internally on a geodesic mesh and rasterize the result onto the project grid. Export for hydrology always produces flat crops.

## Consequences

- Tools are written against the grid interface, not against a specific geometry.
- The interface must be designed carefully in the first milestone, even with a single implementation.
- Following the map convention makes data exchange with QGIS and other geography tools easier.
- The equirectangular projection distorts near the poles; tools sensitive to that must take the real cell area into account.

## Alternatives considered

- **Flat only**: simpler, but tectonics and climate become approximations without poles.
- **Sphere only**: coherent, but complicates every regional case.
- **Cubemap**: little distortion, but seams between faces complicate every tool.
