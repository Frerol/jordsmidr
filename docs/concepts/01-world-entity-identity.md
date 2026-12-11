# 1.1 World, entity and identity

- **Status:** Decided
- **Date:** 2026-12-04

## 1. World and spaces

The **world** is the container of everything that is shared: entities, calendars, the timeline, the seed and the reference epoch. A Jordsmidr project contains exactly one world.

A **space** is a surface with its own geometry (base grid, detail areas, layers): a planet, a moon, a plane of existence, an underworld. A world has **one or more** spaces. Most worlds will have just one.

**Invariants**
- Every layer belongs to exactly one space.
- Every entity location states which space it is in.
- The timeline is single for the whole world, regardless of space.

**Implementation:** the model supports several spaces from the start, and so does the first implementation, including spaces stacked below a host (topic 1.2, section 9).

## 2. Fields and entities

| | Field | Entity |
|---|---|---|
| What it is | A value defined at every point of a space | An identifiable thing |
| Examples | Elevation, temperature, river mask | Character, city, kingdom, battle, River Kell, Orm Mountains |
| Representation | Layer | Record with an identity |
| Has a name and history? | No | Yes |

Geographic features are entities. Their geometry can be **derived** from a layer (River Kell from the river mask imported from Wilbur), but the entity exists independently of the layer: if the layer is regenerated, the entity keeps its name, history and text.

## 3. Entity

An **entity** is anything in the world that can have a name, be referenced and have a history.

### Common base

Every entity has:
- an **identifier** (`id`): unique and permanent;
- a **type**;
- **names** (section 5);
- **existence**: the interval during which it exists in the world, possibly with open ends;
- **visibility**: public, game master or private; relations, claims, field values and blocks of the body can be more restricted than the entity (ADR-0027);
- free **tags**;
- **free text** written by the author.

### Facets

Each type adds **facets**: sets of properties with their own meaning, such as geometry, settlement size, territorial control or biographical data.

## 4. Types

- **Base types** are defined by the core and have a meaning known to the tools. The final list, decided in the [codex sketch](../modules/codex.md#1-final-list-of-base-types), is:
  - places: `place`, `geographic_feature`, `settlement`, `structure`, `territorial_unit`, `passage`, `route`;
  - physical world: `celestial_body`, `star_system`, `tectonic_plate`;
  - beings: `character`, `species`;
  - groups: `polity`, `organization`, `culture`;
  - belief and knowledge: `religion`, `language`, `source`;
  - things: `artifact`, `object_kind`, `material`, `disease`;
  - time: `event`, `period`, `narrative`, `observance`;
  - anything else: `concept`, the generic starting point.
- **User types** extend one base type, directly or through another user type, and can add their own fields. "Duchy" extends polity; "Order of knighthood" extends organization. They are defined in the world's `types/` folder (ADR-0026).

**Invariants**
- Tools treat an entity of a user type as its base type.
- Changing an entity's type is an explicit operation that preserves the `id`. Category changes within the same concept (village → city) are temporal properties, not type changes.

## 5. Names

An entity has a **list of names**. Each name has:
- the text;
- a validity interval (optional);
- a culture or language (optional);
- a kind: official, native (endonym), foreign (exonym), nickname, epithet.

One of the names is the **primary** one, used when no context selects another. The displayed name is chosen by the date and culture in focus.

**Invariants**
- Names are **not unique**: two cities can both be called Kell. Identity is always the `id`.
- Renaming never changes identity.

### Disambiguation

Since names repeat, every interface that lists or references entities shows enough context to tell them apart: type, location and period (for example, "Kell — settlement, Vale of Orm, 120–812"). When writing links, autocomplete shows that context, and the link always stores the `id`, never the name.

## 6. Identity over time

**Principle:** whether two historical phases are "the same thing" is the author's decision, not the system's. The system offers explicit operations:

| Situation | Operation | Result |
|---|---|---|
| Change of name, government, size | Property change | Same entity, new value in a temporal property |
| "Became something else" | Succession | New entity with a `succeeds` relation |
| Division | Split | New entities with `split_from`; the original ends or continues, as the author decides |
| Union | Historical merger | New entity with `formed_from`, or one entity absorbs the others |

**Invariants**
- An `id` is never shared between entities nor reused.
- Historical continuity is expressed by **lineage relations** (`succeeds`, `split_from`, `formed_from`, `absorbed`).
- Historical queries ("the history of this territory") can follow lineage relations.

A historical merger (two kingdoms uniting in the world) is different from merging duplicates (section 8), which fixes an author's mistake.

## 7. Existence and temporal properties

- **Existence** is the interval during which the entity exists in the world. Either end can be open (a mountain range "has always existed").
- A property can be:
  - **static**: a single value (a character's species, a display color);
  - **temporal**: a list of values, each with a validity interval (size: village from 100 to 280, city from 280 on).
- Names, size, ruler, capital and control of territorial units (ADR-0011) are all cases of the same temporal property mechanism.

**Invariants**
- The intervals of a temporal property lie within the entity's existence.
- In a single-valued temporal property, intervals do not overlap. Gaps are allowed and mean "unknown".
- Properties that allow several simultaneous values (such as names) can have overlapping intervals.

## 8. End, deletion, broken references and duplicates

Three distinct operations:

### End in the world
The entity ceases to exist in the world (the city was destroyed in 812). The existence interval is closed. The entity stays in the project with its whole history, and references to it remain valid.

### Deletion from the project
The author gives up on the entity. It goes to the **trash**, from which it can be restored.

- Before deleting, the system shows **who references** the entity.
- References to deleted entities become **broken references**, flagged by validation.

### Resolving broken references
For each broken reference, individually or in bulk, the system offers to:
- **restore** the entity from the trash;
- **redirect** the reference to another entity;
- **convert to a stub**: create an entity with the expected name and type, to be written later;
- **remove** the reference.

The same applies to references to entities that never existed (for example, a hand-written link with a wrong `id`).

### Stubs
The author can create an entity with only a name and a type, so it can be referenced before it is written ("King Aldric, Halvard's father", with no article yet). Stubs are marked as such until they get content.

### Duplicates
Since names legitimately repeat, the system **never merges anything automatically** and never treats identical names as an error. It offers **reconciliation**:

1. **Detection of possible duplicates**: entities of the same base type with identical or similar names and nearby location or period are suggested for review.
2. **The author's decision**, for each suggested pair:
   - **merge**: pick the surviving entity, combine names, properties, relations and text (reviewing conflicts), and record the absorbed `id` as an **alias** of the survivor;
   - **mark as distinct**: the pair is no longer suggested;
   - **postpone**.

**Invariants**
- An alias always resolves to exactly one existing entity (or one in the trash).
- Links that use an absorbed `id` keep working.
- An absorbed `id` is never reused by another entity.

## Impact on the architecture

To be revised at the end of the core topics:
- `world.toml`: the grid becomes declared per space.
- Layers and locations gain a reference to their space.
- Entities: list of names with metadata, generic temporal properties, aliases, stub state.
- Trash and reference validation in the core; resolution tools in the CLI and the application.
- A new ADR for the identity and lineage model.
