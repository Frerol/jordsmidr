# Module sketch: physical geography

- **Status:** Decided
- **Date:** 2026-12-06 (proposed 2026-12-04)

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
                features (islands, lakes,                   climate (temperature,
                rivers, peaks, ranges)                      precipitation, Köppen, biomes)
```

Upstream of this flow, the optional [orrery](orrery.md) derives a space's astronomy (day, year, obliquity, eccentricity, moons) from a star system. Climate reads that astronomy whether it came from the orrery or was typed by hand.

Every tool is **optional and independent**: any layer can be painted by hand, imported or generated, and each tool only reads layers, without knowing where they came from.

| Tool | Reads | Produces |
|---|---|---|
| **Orrery** (optional, [own sketch](orrery.md)) | Author-defined stars, planets and moons | Derived body quantities that feed the astronomy of a space (topic 1.3) and, through it, insolation for climate |
| **Tectonics** | Author-drawn plates (geometry, crust type, age, motion) | Boundary types, orogeny masks with type, ridge direction and age, crust type, base bathymetry |
| **Orography** | Terrain sketch, mountain masks (optionally with direction and age) | Terrain |
| **Hydrology bridge** | Effective terrain on a date | Export package; on return: eroded terrain, river and lake masks, flow accumulation |
| **Features** (new) | River, lake, terrain and mountain mask layers, sea level | **Suggested** entities: islands and continents, lakes, rivers, peaks, mountain ranges |
| **Climate** | Terrain, sea level, insolation (computed or painted) | Temperature and precipitation per climate month, Köppen classification, biomes |

Future ideas: lithology (rock types influencing erosion) and full tectonic simulation.

All of these tools are written for **physical spaces**. Spaces in **free** mode (topic 1.2) are not offered them by default, though the author can still run them (see [Physical and free spaces](#physical-and-free-spaces)).

## Decisions

### 1. Features tool
Bridges layers and entities (topic 1.1). It analyzes layers and **suggests** entities, which the author accepts, names, edits or dismisses. Accepted geometries get **derived** provenance.

| Feature | Detection | Suggested |
|---|---|---|
| Islands and continents | Connected regions above sea level | Yes |
| Lakes | Connected regions of the lake mask | Yes |
| Rivers | The vector river layer produced by the hydrology bridge from the river mask | Yes |
| Peaks | Topographic prominence above a threshold | Yes |
| Mountain ranges | Connected regions of the mountain mask | Yes, as approximate areas |
| Coastlines | The outline of islands and continents, not entities of their own | No |
| Seas, gulfs, bays | Boundaries too subjective | No, drawn by hand |

- **Identity across regenerations**: a new detection is matched to an existing entity by geometric overlap. A match updates the geometry following the edited-flag rules (topic 1.6); no match produces a new suggestion. River Kell stays River Kell when the terrain is regenerated.
- **Suggestions are not persisted**: they are recomputable and live in the cache (`.jordsmidr/`). Only **dismissals** are stored in the project, so they are not suggested again and are shared with collaborators.
- Thresholds (minimum island area, minimum peak prominence, minimum river length) live in `world.toml`.
- Following the calm interface, suggestions are a list the author opens when they want; nothing announces them.

### 2. Layer roles and role bindings
Each layer can fill a semantic **role**, and each space **binds** roles to layers (topic 1.2, ADR-0020). Tools ask for roles, not file names.

- When a tool produces a layer for a role **that has no binding yet**, it binds it automatically. When the role is already bound, the tool writes the new layer and **offers** the switch in context; it never rebinds on its own.
- Changing a binding is a **far-reaching value** (ADR-0016): the field explains what depends on it and the author can lock it.
- Each role declares the layer kind it expects; binding a layer of another kind produces a note, never a refusal.
- Authors can create their own roles; tools only know the built-in ones.
- Provenance and staleness keep pointing to the actual layers read, not to roles.
- Bindings can later gain validity intervals, which is how paleogeography (decision 4) fits without a new concept.

### 3. Tectonics on both grid kinds
Tectonics does not wait for the spherical grid.
- On the flat grid, each plate has a **velocity** (a vector, in cm/year) and an optional **rotation** about a point with an angular rate: the planar analog of an Euler pole. Boundaries can then change type along their length.
- On the spherical grid, each plate has an Euler pole and an angular rate.
- Ignoring curvature on a very large flat map distorts motion; that is accepted as "realistic enough".
- The roadmap splits tectonics (on the flat grid) from the spherical grid.

### 4. Present-state tectonics first
The author draws plates as they are now, with motion, age and crust type; the tool derives boundaries, orogeny masks and base bathymetry.
- **Relict orogenies**: old, eroded mountain belts away from current boundaries are painted as regions with an **age**. Orography uses the age to soften and lower relief: young ranges are high and sharp, old ones rounded.
- **Plates are entities** (base type `tectonic_plate`) with geometry and **lineage** (split, merger; topic 1.1), so plate history fits the model when paleogeography arrives.
- **Paleogeography** comes later, as layers bound to roles with validity intervals.

### 5. Climate months
Climate samples the **tropical year in N equal parts**, the **climate months** (default 12, set in `world.toml`), unrelated to calendars, whose months are cultural (topic 1.3).
- Köppen thresholds expressed in months ("4 months above 10 °C") become **fractions of the year** (4/12), valid for any N and any year length.
- The N maps of each quantity form a **layer set** (ADR-0021).
- A world without seasons (tidally locked, or by the author's choice) can use N = 1.

### 6. Insolation as a role
Climate reads the `insolation` role instead of always computing insolation itself.
- In a **physical** space, the role is filled by the core's astronomy math (topic 1.7) from the space's astronomy and latitude.
- In a **free** space, the author can **paint** it (a disc world cold at the hub and warm at the rim) and climate does the rest: temperature, rain shadow, biomes.

### 7. Latitude of a flat grid
A flat grid is a **regional map** of a world, not the world's shape (ADR-0022). In a physical space, its latitude is set by **one parameter**: the latitude of the map's center. The latitude span follows from the grid size in meters and the planet's radius (from the space's astronomy, Earth's by default).
- Without the parameter, climate assumes 45°N and shows a note stating the assumption.
- Treating east–west distances as constant across latitudes is an accepted approximation.

## Physical and free spaces

Each space has a **physics mode** (topic 1.2, ADR-0022):
- **physical** (default): the tools above are offered, physical plausibility checks run, latitude and insolation are computed;
- **free**: for astral planes, fae realms, disc worlds and any space where the laws of physics do not hold. Physical checks are silent, physical tools are not offered by default (the author can still run them), insolation can be painted, and astronomy is optional.

Magical exceptions **inside** a physical space (a valley of eternal winter) need no mode change: a manual patch on the temperature or biome layer, possibly with a validity interval, does it.

## Underground spaces

A physical world can have underground realms: spaces **stacked below** a host space, sharing its grid and coordinates, with their own cave floor, cave ceiling and cave mask layers (topic 1.2, ADR-0023). Orography supports them from its first version (see [orography.md](orography.md#underground-spaces)). Underground spaces are physical by default (their mode can be changed like any space's): they inherit the host's body, astronomy and time flow, but not insolation; their temperature and biomes are painted. Cave rivers are drawn by hand, as hydrology stays out of scope.

## Core needs found

To be included in the architecture revision:
1. **Extended astronomy** (obliquity, eccentricity): settled by topics 1.7 and 1.8.
2. **Latitude of a flat grid**: one parameter per physical space (decision 7).
3. **Layer roles and role bindings** per space (decision 2, ADR-0020).
4. **New layer kinds**: `direction` and `orientation`, stored as two bands (u, v); `categorical`, stored as integer TIFF with a class table (ADR-0021, amending ADR-0006).
5. **Layer sets**: ordered groups of layers such as the climate months (ADR-0021).
6. **Tectonic plates as entities** with lineage (decision 4).
7. **Several spaces from the first milestone**, including stacked spaces, and **passages** between spaces (ADR-0023).
8. **Physics mode per space** (ADR-0022).
