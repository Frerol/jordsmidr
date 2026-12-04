# ADR-0010: Base grid, detail areas and zoom generalization

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

The world should be precise down to the building level: the smallest unit in a region is an area the size of a house. When zooming out, the viewer should abstract whatever doesn't fit, without cluttering the map. A raster at that resolution for the whole world is not feasible: a 4,000 km continent at 10 m per cell would need hundreds of GB per layer.

## Decision

- **Vectors and entities** use `f64` world coordinates, with no grid, at arbitrary precision anywhere.
- **Rasters** have a **base grid** for the whole world and zero or more **detail areas** (higher-resolution rectangles), declared in the manifest and in the same coordinate system.
- Everything lives in a **single project**. Each raster layer declares which grid it belongs to.
- The viewer performs **zoom generalization**: each entity has a minimum scale (`min_scale`), and rasters use the base grid or a detail area depending on zoom.

## Consequences

- Entities of a detailed city and of the whole world coexist in the same project.
- Tools work on one grid at a time; combining the base grid with detail areas is the viewer's job.
- Very large detail areas may require tiled rasters (tiled TIFF) in the future.

## Alternatives considered

- **Subprojects** with their own grid and a reference to the parent project: would separate entities and layers from the main world, with no clear answer to "which project does this entity belong to".
- **A single high-resolution grid**: not feasible in size.
