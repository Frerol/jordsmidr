# ADR-0011: Political geography through territorial units

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

In a minimally realistic political geography, borders change all the time and cities grow or vanish. Drawing every polity's border at every moment is unmanageable.

## Decision

- The author divides the map once into small, stable **territorial units** (provinces, counties, valleys).
- Each unit has a **control history**: who controls it, from when to when.
- **Borders are derived**: on a given date, a polity's border is the union of the units it controls.
- **Events** can record unit transfers, linking political history to the chronicle.
- **Exceptions** (disputed zones, nomadic territories, vague frontiers) can have hand-drawn geometry with a validity interval.
- **Settlements** have a founding, an abandonment, a size class per period and, optionally, urban footprint versions at key moments, with no interpolation.
- The author records only what matters to them; periods without information stay blank.

## Consequences

- Political changes become small edits ("in 312, the Vale of Orm passes to Kingdom B"), not redrawings.
- Border precision depends on unit granularity. Units can be subdivided later, which requires versioning the division itself.
- Computing borders (union of polygons per date) has to be fast for the time slider; the index can store precomputed borders.

## Alternatives considered

- **Geometry per polity with versions over time**: flexible, but requires redrawing borders at every change and produces inconsistencies between neighbors (overlaps and gaps).
