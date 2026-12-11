# 1.2 Space

- **Status:** Decided
- **Date:** 2026-12-04

This topic defines how things occupy the world. Spaces, fields and entities are defined in [01-world-entity-identity.md](01-world-entity-identity.md).

## 1. Geometry

**Geometry** is an optional facet of an entity. Its kinds are:
- **point** (a tower);
- **line** (a road, a river);
- **area** (a lake, a forest);
- **multi-part** compositions of the above (an archipelago, a kingdom with exclaves).

Entities without their own geometry (a religion, a language) can have a **derived presence**: an area computed from their relations. "Religion X is practiced in territorial units A, B and C" produces a presence area on the map without anyone drawing it.

**Invariants**
- Geometries use the world coordinates of their space, never pixels.
- A derived presence is never stored as the source of truth; it is recomputed from the relations.

## 2. Location

An entity's **location** says where it is. It can be:
- **explicit**: coordinates or a drawn geometry;
- **by reference**: "inside" another entity ("the tavern is in Kell").

A location by reference inherits an approximate position from the referenced entity: the tavern appears over Kell on the map until someone positions it precisely.

**Invariants**
- A location always states its space, explicitly or through the referenced entity.
- Reference chains cannot form cycles (A inside B inside A).

## 3. Spatial precision

A location has a **precision**, symmetric to the precision of dates:

| Precision | Meaning | Map representation |
|---|---|---|
| `exact` | The position is known | Point or geometry |
| `approximate` | Known within an uncertainty radius | Fuzzy circle |
| `within` | Only the containing region is known ("somewhere in the northern mountains") | Highlighted region |
| `unknown` | Not known (a lost city) | Not shown on the map; listed elsewhere |

## 4. Spatial containment vs. administrative membership

Two different things:
- **Spatial containment**: the city is physically inside the Vale of Orm. It is **computed** from geometries and is never stored.
- **Administrative membership**: the city belongs to the Province of Hald. It is a **relation**, changes over time and does not have to match geography.

Areas can overlap freely: a forest can cross two kingdoms, and a desert has no administrative border.

## 5. Moving things

Location is a **temporal property** like any other: a sequence of places, each with its interval ("in Kell from 300 to 305, in Orm from 306 on"). Characters, armies, nomadic peoples and ships use the same mechanism. In the future this allows drawing **trajectories** on the map (a military campaign's route) without a new mechanism.

## 6. Geometry sources

Each geographic feature chooses where its geometry comes from:

| Source | Example |
|---|---|
| **Drawn** by the author | A forest outlined by hand |
| **Derived** from a layer, with provenance | River Kell traced from the river mask imported from Wilbur |
| **Derived, then edited** by hand | The same river, with one stretch corrected |
| **None**, just a label point | A sea named on the map with no boundary |

- When the source layer changes, a derived geometry is flagged as **stale**, with the same warning as layers (ADR-0012). The author decides whether to re-derive.
- When re-deriving a geometry that has manual edits, the system asks whether to discard or keep the edits.
- Features with **vague limits** (a mountain range, a sea, a desert) can have an approximate area or just a label point with an indicative extent. A precise boundary is never required.

## 7. Change over time

### Entity geometries
An entity's geometry can have **versions over time** (a river before and after changing course), through the same mechanism as temporal properties.

### Layers
A layer can optionally declare a **validity interval**. Without one, it applies to all time. Most worlds will have a single terrain, but the model allows, for example, an "ice age terrain" alongside the present one.

### Patches
To change only part of a layer over time, the author uses **patches**:
- A patch is a layer that covers only a region, with a soft-edged mask and a validity interval ("Hald volcano, from the year 500 on").
- A patch stores a **difference** relative to the layer it modifies ("+800 m here"), not absolute values, so it still fits if the base layer is regenerated.
- The **effective layer** on a date is the base layer plus the patches valid on that date, applied in a defined order.
- Patches follow the same provenance and staleness rules as other layers.

### World-wide physical values
Values that apply to the whole space, such as **sea level**, are temporal properties of the space, not rasters. An ice age is "sea level −120 m from year X to year Y".

### Consequences for tools
- Tools that read a layer can ask for its effective version on a given date.
- Export for hydrology accepts a date ("export the terrain of the year 450").

## 8. Physics mode

Each space has a **physics mode**:
- **physical** (default): the laws of physics apply. Physical tools (tectonics, orrery, computed insolation) are offered, physical plausibility checks run, and a flat grid has a latitude (see below).
- **free**: the laws of physics do not have to hold: an astral plane, a fae realm, a disc world. Physical checks are silent, physical tools are not offered by default (the author can still run them), insolation can be painted, and **astronomy is optional**: a space without astronomy has no days or seasons of its own, but its time still flows (topic 1.3).

Everything else (entities, time, maps, political geography) works the same in both modes. A magical exception inside a physical space (a valley of eternal winter) needs no mode change: a manual patch on the relevant layer does it, possibly with a validity interval.

### The flat grid is a map, not a shape
The `flat` grid (ADR-0004) is a **regional map** of a world, in meters, like a map of one continent. It says nothing about the shape of the world. In a **physical** space, the world is still round and the map has a latitude: one parameter, the latitude of the map's center, from which the latitude span follows using the grid size and the planet's radius. A disc world is a **free** space that happens to use a flat grid.

## 9. Stacked spaces

A space can be declared **below** another, its **host**: an underground realm beneath the surface, possibly in several levels, each stacked below the previous one.

- A stacked space **shares the host's grid**: the same coordinates, the same detail areas. The point (x, y) underground lies exactly beneath the point (x, y) on the surface. It declares no grid of its own.
- It has an approximate **depth range** and its own layers: cave floor, cave ceiling, cave mask (where there is open space) and any others, such as painted temperature and biomes.
- It **inherits** from its host the celestial body, the astronomy and the time flow: time passes the same way and the host's calendars apply. It does **not** inherit insolation.
- It has its own physics mode, physical by default.

**Invariants**
- The chain of hosts never loops, and the root host is not itself stacked. This is a structural guarantee: the interface only offers valid hosts.
- A cave ceiling below its floor, or above the host's terrain, is a content check. The second may be intentional: an opening to the sky.

## 10. Passages

A **passage** is an entity of base type `passage` that connects two locations, usually in different spaces: the mouth of a cave and the tunnel it leads to, a shaft between two underground levels, a portal to an astral plane.

- Each end is a location (section 2) and states its space.
- A passage can be two-way or one-way, and has existence (a collapsed entrance), visibility (a secret entrance known only to the game master) and everything else entities have.

## 11. Layer roles and bindings

A layer can fill a **role**: the meaning tools rely on, such as `terrain_sketch`, `terrain`, `mountain_mask`, `ridge_orientation`, `crust_type`, `river_mask`, `lake_mask`, `flow_accumulation`, `insolation`, `temperature`, `biome`, `cave_floor_sketch`, `cave_floor`, `cave_ceiling`, `cave_mask`, `cave_height`.

- Each space has **role bindings**: which layer fills each role ("the terrain of this space is `wilbur_eroded`"). Tools ask for roles; switching the active terrain is changing a binding, not renaming files.
- Each role declares the layer kind it expects. Binding a layer of another kind produces a note.
- Authors can create their own roles; tools only know the built-in ones.
- Changing a binding is a **far-reaching value** (topic 1.6, section 8).
- Running a tool again on its own output replaces that layer (patches keep applying); producing a different layer for a bound role only offers the switch; a tool producing a layer for an unbound role binds it (ADR-0020).
- Provenance records the role and the concrete layer read. An output is stale when an input changed or its role now points to another layer.
- Bindings may later gain validity intervals (paleogeography).

## 12. Layer kinds

| Kind | Content | Storage |
|---|---|---|
| `height` | Elevation or depth in meters, signed | float32 TIFF |
| `mask` | Values from 0 to 1 | float32 TIFF |
| `scalar` | Any other quantity with a unit (temperature, precipitation, insolation) | float32 TIFF |
| `direction` | A direction with a sense (wind): 0° and 180° differ | float32 TIFF, two bands (u, v) |
| `orientation` | A direction without a sense (a ridge): 0° and 180° are the same | float32 TIFF, two bands (u, v) of the doubled angle |
| `categorical` | Classes (crust type, Köppen, biome) | integer TIFF with a class table (id, key, name, color) in the metadata |

- Directions and orientations are stored as vector components so that resampling and averaging work across 0°/360°; the interface shows them as azimuths.
- Categorical layers are resampled by nearest neighbor or mode, never interpolated.
- A **layer set** is an ordered group of layers of the same kind treated as one, such as the climate months.

## Impact on the architecture

To be revised at the end of the core topics:
- Location model with explicit/reference kinds and precision.
- Geometry facet with versions over time and a source (drawn, derived, derived-then-edited, none).
- Layer metadata gains an optional validity interval and optional patch metadata (target layer, order, mask), applicable to layers of any kind; a patch is not a layer kind.
- Sea level becomes a temporal property of the space instead of a single value in `world.toml`.
- Effective-layer computation in the core; `date` parameter on tools and exports.
- Physics mode per space; latitude of the map center for flat grids in physical spaces.
- Stacked spaces sharing their host's grid; `passage` base type.
- Layer roles and per-space bindings; layer kinds `scalar`, `direction`, `orientation`, `categorical`; layer sets.
