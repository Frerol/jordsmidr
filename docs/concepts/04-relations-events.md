# 1.4 Relations and events

- **Status:** Decided
- **Date:** 2026-12-04

Relations are stored on their source entity, can have a validity interval, and their inverses are computed by the index (ADR-0003). This topic defines what a relation is, what an event is, and how they connect.

All rules below follow the [permissive authoring](README.md#permissive-authoring) principle: unless marked as a structural guarantee, they are checks that report issues to review (ADR-0015) and never block editing.

## 1. Relations

A **relation** is a fact linking two entities: "Halvard is a member of the Order of the Raven". A relation has:
- a **type**;
- a **source** and a **target**;
- an optional **validity interval**;
- optional **attributes** (Halvard's rank in the Order);
- an optional short **note**;
- its **own identifier**, so it can be cited by sources (topic 1.5) and referenced by events ("the alliance ended with the Betrayal of Orm").

When a relation outgrows itself (it needs a name, several participants, its own history), it should become an entity. A simple marriage is a relation; a marriage that sealed an alliance between kingdoms, with a ceremony and consequences, is an event. The system offers a **promote to entity** operation that preserves every link.

**Structural guarantees**
- A relation identifier is unique and never reused.
- Promoting a relation keeps every reference to it resolvable.

## 2. Relation types

Relations have types, like entities: **base types** defined by the core and **user types**. Each type defines:
- which entity types it accepts as source and target (`born_in`: character → place);
- **cardinality**: a character is born in one place but can be a member of several organizations;
- **symmetry**: "ally of" applies both ways; "parent of" has "child of" as its inverse;
- the **display name** in each direction ("rules" / "is ruled by");
- whether it is **temporal**.

A relation can be created with the generic type **`related_to`** and given a precise type later.

Base types include those introduced so far: lineage (`succeeds`, `split_from`, `formed_from`, `absorbed`), administrative membership, location by reference, event participation, territorial control, ordering (section 6) and causality (section 7).

**Checks:** source/target types and cardinality violations are reported as issues.

## 3. Situations with several participants

Situations with several participants (a battle with armies and commanders on each side, a treaty with several signatories) are modeled as **events** or other entities, not as n-ary relations. Each participant takes part through a **participation** relation with a **role** and, optionally, a **side**:

- Battle of Marador: Halvard (commander, side A), Northern Army (force, side A), Aldric (commander, side B), Kell (site).

## 4. Events

An **event** is an entity of base type `event`, with:
- a **time interval** (possibly an instant, with the uncertainty of topic 1.3);
- an optional **location** (topic 1.2);
- **participants** with roles;
- a **subtype**: battle, treaty, coronation, founding, natural disaster… (user types extend the base type).

### Implicit events
Birth, death, founding and destruction are already the bounds of entities' existence. They appear on the timeline automatically as **implicit events**, without the author creating an entity for each one. If the author wants to give one of them substance ("Aldric's coronation", with text and participants), they create an explicit event, and the existence bound or reign start is **anchored** to it (topic 1.3). Nothing is duplicated.

## 5. Composite events

- Events can have **sub-events** ("part of" relation), to any depth: a war made of campaigns, made of battles and sieges.
- A parent event's interval can be **computed** from its sub-events when the author does not state one.

**Checks:** a sub-event outside its parent's interval is reported as an issue.

## 6. Ordering without dates

**Ordering relations** between events express what is known without dates: `before`, `after`, `during`, `simultaneous_with`.

- The timeline places undated events according to these constraints.
- A dated event constrains the undated events around it: if the treaty is from 312 and the battle was before it, the battle shows as "by 312".

**Checks:** cycles (A before B before A) and conflicts with known dates are reported as issues; the affected positions show as unresolved.

## 7. Effects and causality

### Effects
When an event changes the world (a treaty transfers territorial units, a king's death changes the ruler, a disaster destroys a city), the change is stored **on the affected entity**:
- the new value of the temporal property has its start date **anchored** to the event;
- the value records the event as its **cause**.

Consequences:
- each property's source of truth stays in one place, the entity;
- the event shows all its **effects**, found through the index;
- if the event's date changes, every change anchored to it follows;
- in the application, the author can **record effects from the event** ("this treaty transfers these units to Kingdom B"), and the system writes each change to the corresponding entity.

### Causality
Causality between events ("the assassination caused the war") is an ordinary relation between events (`caused`, `led_to`).

## Impact on the architecture

To be revised at the end of the core topics:
- Relation records with their own identifier, attributes and note; promote-to-entity operation.
- Relation type schemas (source/target types, cardinality, symmetry, display names, temporal flag) and the generic `related_to` type.
- Participation relations with role and side.
- `event` base type, implicit events derived from existence bounds.
- Ordering relations and timeline placement of undated events.
- Effects as anchored temporal values with a cause; effect listing per event in the index.
