# 1.8 Presets

- **Status:** Decided
- **Date:** 2026-12-06

Many authors do not want to define astronomy, calendars or other technical settings from scratch: they want "Earth" and to get on with the world. A **preset** is a ready-made bundle of values the author applies to their world. This topic defines presets in general and the first two kinds: astronomy and calendars.

All rules below follow the [permissive authoring](README.md#permissive-authoring) and [calm interface](README.md#calm-interface) principles.

## 1. Preset

A **preset** is a named, versioned bundle of values of one **kind** (astronomy, calendar, and in the future others such as climate parameters).

- Each preset has an identifier, a version, a name, a description and its sources.
- Presets are **data files** (TOML with a `schema_version`), not code.
- Three origins:
  - **built-in** presets, distributed with the program;
  - **user** presets, saved by the author from a world ("save as preset") in their user configuration folder, reusable across worlds and shareable as files;
  - presets shared by others, which are just user presets copied into that folder.

## 2. Applying a preset: copy, not link

Applying a preset **copies** its values into the world. There is no live link.

- If a built-in preset is corrected in a later version of the program, worlds that applied it do not change. This keeps far-reaching values (topic 1.6) from changing behind the author's back.
- The world keeps an **informative origin record** (preset identifier and version). It has no effect on any computation.
- Once copied, the values belong to the author and can be edited freely.
- Entities created by a preset (see section 3) get **imported** provenance (topic 1.6), with the preset and the item as external identifier. Applying the same preset again therefore **updates instead of duplicating**, and follows the import rules: edited elements ask keep, replace or compare; **locked** elements are skipped (ADR-0016).
- Applying a preset to an existing world touches far-reaching values, so the affected fields show their in-context explanation (topic 1.6, section 8). Nothing asks for confirmation.

## 3. Astronomy presets

An astronomy preset describes a space's astronomy at two levels:

- **Simple level** (always present): solar day, year, moons with their synodic months, obliquity, eccentricity, radius and surface gravity. It fills the space's astronomy in simple mode (topic 1.3) plus the extended values needed by climate. No entity is created. This is enough for calendars, seasons and climate.
- **Full level** (optional): the whole star system as entities (topic 1.7): star, planet, moons, with their orbits and physical bodies, and the space linked to the planet. This is the starting point for authors who want to begin from a known system and change it in the orrery ("Earth, but with two moons").

The author chooses the level when applying. The simple level can be upgraded to the full level later by applying the same preset again at the full level.

### Built-in astronomy presets
- **Earth**, the **default for new worlds**: a new world starts with Earth's simple level, which the author can change or replace at any time.
- **Real bodies and systems**, from published data: Mars and a few well-studied exoplanets (such as Proxima Centauri b or TRAPPIST-1 e). Values that are not measured (the rotation of most exoplanets, for example) are filled with stated assumptions and marked as **estimated**.
- **Earth in other epochs**, where the data allows (a shorter day in the deep past, for example).
- **Original archetypes** that show what each parameter does: a tidally locked world around a red dwarf (which has no solar day, so applying it to the main space detaches the absolute units and keeps their current values; topic 1.3), a fast-spinning world, a high-obliquity world with extreme seasons, a world with two moons, a long-year world whose seasons last a generation.

Built-in presets never reproduce worlds from other authors' works or franchises. Fictional presets are original archetypes only.

The final list, with values and sources, belongs to the orrery's full design document.

## 4. Calendar presets

A calendar preset is a ready-made calendar definition (topic 1.3, section 4), such as the **Gregorian** and **Julian** calendars. Applying one adds a calendar to a space, as a copy, with the same rules as section 2.

A calendar preset declares the astronomy it was designed for (a Gregorian calendar assumes Earth's year). Applying it to a space with a different astronomy is allowed; the resulting drift is reported as a note, never refused.

## Impact on the architecture

To be revised at the end of the module sketches:
- Preset file format with `schema_version`, kind, identifier, version, sources and per-level content.
- Built-in presets shipped as data with the core; user presets in the user configuration folder.
- Preset application as an import: copy, origin record, imported provenance with external identifiers, respect for edited flags and locks.
- `new` creates a world with Earth's simple-level astronomy by default and accepts another preset.
- Interface: preset choice when creating a world and when editing a space's astronomy or calendars; "save as preset".
