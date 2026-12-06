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

## Impact on the architecture

To be revised at the end of the core topics:
- Location model with explicit/reference kinds and precision.
- Geometry facet with versions over time and a source (drawn, derived, derived-then-edited, none).
- Layer metadata gains an optional validity interval and a `patch` kind with a target layer and an order.
- Sea level becomes a temporal property of the space instead of a single value in `world.toml`.
- Effective-layer computation in the core; `date` parameter on tools and exports.
