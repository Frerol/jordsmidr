# Conceptual model

This folder defines the concepts of Jordsmidr's domain: what each thing **is**, which properties it has, what is always true about it (invariants) and how it relates to the others. It is independent of file formats and programming languages. The architecture (`../ARCHITECTURE.md`) and the ADRs (`../adr/`) implement what is defined here.

Each topic is discussed, decided and recorded before the corresponding code is written.

| Topic | Document | Status |
|---|---|---|
| 1.1 World, entity and identity | [01-world-entity-identity.md](01-world-entity-identity.md) | Decided |
| 1.2 Space: places, geometries, layers | [02-space.md](02-space.md) | Decided |
| 1.3 Time: dates, intervals, calendars, eras, relative dates | [03-time.md](03-time.md) | Decided |
| 1.4 Relations and events | — | Pending |
| 1.5 Truth, sources and versions | — | Pending |
| 1.6 Provenance and data lifecycle | — | Pending |

After the core topics come an intermediate sketch of each module and the full design of orography and the hydrology bridge. Finally, the architecture and the ADRs are revised with whatever changed.

## Glossary

Terms defined so far. Each one points to the document that defines it.

| Term | Short definition | Document |
|---|---|---|
| World | Container of everything that is shared: entities, spaces, calendars, timeline | 01 |
| Space | A surface with its own geometry (grid, layers) within a world | 01 |
| Field | A value defined at every point of a space (elevation, temperature); becomes a layer | 01 |
| Entity | An identifiable thing in the world, which can have a name, be referenced and have a history | 01 |
| Base type | An entity type whose meaning is known to the core and the tools | 01 |
| User type | A type created by the author that extends a base type | 01 |
| Facet | A set of properties that a type adds to the common base | 01 |
| Name | A designation of an entity, with period, culture and kind | 01 |
| Existence | The interval during which an entity exists in the world | 01 |
| Temporal property | A property whose value changes over time, as a list of values with intervals | 01 |
| Lineage | Relations of historical continuity between entities: succession, split, merger | 01 |
| Alias | The identifier of an entity absorbed when merging duplicates, which keeps resolving to the surviving entity | 01 |
| Broken reference | A reference to a deleted or nonexistent entity | 01 |
| Stub | An entity created with only a name and type, so it can be referenced before it is written | 01 |
| Geometry | Optional facet with the shape an entity occupies: point, line, area or multi-part | 02 |
| Derived presence | An area computed from an entity's relations, for entities without their own geometry | 02 |
| Location | Where an entity is: explicit (coordinates, geometry) or by reference to another entity | 02 |
| Spatial precision | How precisely a location is known: exact, approximate, within, unknown | 02 |
| Spatial containment | Physical inclusion computed from geometries; distinct from administrative membership | 02 |
| Administrative membership | A temporal relation of belonging, independent of geography | 02 |
| Patch | A layer covering part of another layer, storing a difference, with a validity interval | 02 |
| Effective layer | A layer plus the patches valid on a given date | 02 |
| Date | A point in time as written by the author (calendar, fields, precision), with a computed uncertainty interval | 03 |
| Time interval | A start and an end date, either of which can be open | 03 |
| Absolute time | World-level time scale that governs every space; the supreme reference on which every event is placed | 03 |
| Main space | The space whose reference astronomy provides the default absolute units | 03 |
| Reference astronomy | The canonical day and year lengths of a space; the main space's provides the default absolute units | 03 |
| Local time | The time of a space, related to absolute time by its time flow | 03 |
| Astronomy | Physical time facts of a space: day, year, moons, start of the day, seasons | 03 |
| Physical mode | Astronomy described by fundamental quantities (rotation, orbit, precession), from which solar day, tropical year and synodic months are derived | 03 |
| Simple mode | Astronomy described directly by solar day and year length | 03 |
| Time flow | The monotonic, possibly piecewise mapping between a space's local time and absolute time | 03 |
| Absolute calendar | Built-in calendar counting absolute years and day of the year, in absolute units | 03 |
| Calendar | A cultural convention for naming dates, belonging to a space and defined on top of its astronomy | 03 |
| Calendar era | A year-counting system within a calendar, possibly starting at an event | 03 |
| Historical period | An entity naming an interval of history, possibly regional | 03 |
| Anchored date | A date defined as an offset from another date, recomputed when the anchor changes | 03 |
| Narrative | An entity representing a campaign, book or story, with its own present | 03 |
| Present | The current moment of a narrative, or the world's default, used by views | 03 |
