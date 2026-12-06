# Module sketch: physical geography

- **Status:** Proposed (awaiting decisions)
- **Date:** 2026-12-04

An intermediate sketch: for each tool, what it reads, what it produces and what it needs from the core. Algorithms are left to each tool's design document (`orography.md`, `hydrobridge.md`, …).

## Tools and data flow

```
 painted sketch ──┐
                  ├──► orography ──► terrain ──► bridge (export) ──► Wilbur/Gaea
 tectonics ───────┘        ▲                                          │
   (orogeny masks,         │                                          ▼
    crust, bathymetry)     └── patches      eroded terrain, rivers, ◄── bridge (import)
                                            lakes, flow
                                                 │
                         ┌───────────────────────┼─────────────────┐
                         ▼                                         ▼
                features (rivers, lakes,                    climate (temperature,
                ranges, coastlines)                         precipitation, Köppen, biomes)
```

Upstream of this flow, the optional [orrery](orrery.md) derives a space's astronomy (day, year, obliquity, eccentricity, moons) from a star system. Climate reads that astronomy whether it came from the orrery or was typed by hand.

Every tool is **optional and independent**: any layer can be painted by hand, imported or generated, and each tool only reads layers, without knowing where they came from.

| Tool | Reads | Produces |
|---|---|---|
| **Orrery** (optional, [own sketch](orrery.md)) | Author-defined stars, planets and moons | Derived body quantities that feed the astronomy of a space (topic 1.3) and, through it, insolation for climate |
| **Tectonics** | Author-drawn plates (geometry, crust type, age, motion) | Boundary types, orogeny masks with type, ridge direction and age, crust type, base bathymetry |
| **Orography** | Terrain sketch, mountain masks (optionally with direction and age) | Terrain |
| **Hydrology bridge** | Effective terrain on a date | Export package; on return: eroded terrain, river and lake masks, flow accumulation |
| **Features** (new) | River, lake, terrain layers, sea level | **Suggested** entities: rivers, lakes, islands, coastlines, mountain ranges, peaks |
| **Climate** | Terrain, sea level, astronomy, latitude | Temperature and precipitation per month, Köppen classification, biomes |

Future ideas: lithology (rock types influencing erosion) and full tectonic simulation.

## Proposals awaiting decision

1. **Features tool.** Bridges layers and entities (topic 1.2). It analyzes layers and **suggests** entities. Following the calm interface principle, suggestions sit in a list the author consults when they want; the author accepts, names, ignores or edits them. Accepted geometries get "derived" provenance.
2. **Layer roles and role bindings.** Each layer has a semantic **role** (terrain, mountain mask, ridge direction, crust type, river mask, temperature, biome…). The project has **role bindings** ("the world's terrain is layer `wilbur_eroded`"). Tools ask for a role; the binding says which layer to use. Switching the active terrain means changing a binding, not renaming files.
3. **Tectonics on both grid kinds.** On the flat grid, plate motion is approximated with 2D vectors ("realistic enough"); on the sphere, Euler poles. Tectonics does not have to wait for the spherical grid.
4. **Present-state tectonics first.** The author draws plates as they are today, with motion and age, and the tool derives current features. Paleogeography (maps of past epochs as layers with validity intervals) is a later evolution, already supported by the model.
5. **Monthly climate.** Temperature and precipitation per month (as many as the astronomical year has), plus annual means, Köppen and biomes, since Köppen needs monthly data.

## Core needs found

To be included in the architecture revision:
1. **Extended astronomy**: axial tilt (which creates seasons) and orbital eccentricity. Shared with the [orrery](orrery.md) sketch, which also proposes keeping insolation math in the core.
2. **Latitude on flat worlds**: optional geographic placement of a flat grid ("the southern edge is at 30°N, the northern edge at 50°N"); without it, climate cannot run on a flat grid.
3. **Layer roles and role bindings** (proposal 2).
4. **New layer kinds**: `direction` (angles, for ridge or wind direction); categorical layers with class tables (crust type, Köppen, biome).
5. **Layer sets**: grouping the monthly layers as one set instead of separate layers.
6. **Tectonic plates as entities** (base type `tectonic_plate`): a plate has a name, geometry and history.
