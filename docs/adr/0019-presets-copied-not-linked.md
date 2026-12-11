# ADR-0019: Presets are copied into the world, not linked

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Defining astronomy (topic 1.3) or a star system (topic 1.7) is more than many authors want to do. They need sensible values ("Earth") so that calendars, seasons and climate work. Calendars have the same problem: many authors want the Gregorian calendar as a starting point or for an Earth-like setting. Presets solve this, but how they relate to the world after being applied matters: many of the values involved are far-reaching (ADR-0016).

## Decision

- A **preset** is a named, versioned bundle of values of one kind (astronomy and calendars first), stored as a data file with a `schema_version`.
- Presets are **built-in** (shipped with the core) or **user** presets (saved from a world into the user configuration folder).
- Applying a preset **copies** its values into the world. The world keeps only an informative origin record (identifier and version).
- Entities created by a preset get **imported** provenance with external identifiers, so re-applying follows the import rules: update instead of duplicate, ask on edited elements, skip locked ones.
- Astronomy presets have a **simple level** (values only, no entities) and an optional **full level** (the star system as entities).
- **Earth** at the simple level is the default astronomy of a new world.
- Built-in fictional presets are **original archetypes** only, never worlds from other authors' works.

## Consequences

- Updating a built-in preset never changes existing worlds; authors who want the new values re-apply the preset.
- The import machinery of topic 1.6 is reused for presets instead of a separate mechanism.
- Built-in preset data needs sources and, for estimated values, stated assumptions.
- The `new` command and the world creation screen offer a preset choice.

## Alternatives considered

- **Live link to the preset**: the world would follow corrections to the preset, but far-reaching values (and every recorded date's conversion) could change on a program update without any author action.
- **Templates as whole example worlds**: richer, but heavier to maintain and harder to combine (Earth's astronomy with a custom calendar).
- **Presets based on fictional worlds from known works**: attractive, but they reproduce other authors' intellectual property.
