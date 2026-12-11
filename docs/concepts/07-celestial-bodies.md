# 1.7 Celestial bodies and star systems

- **Status:** Decided
- **Date:** 2026-12-06

This topic defines stars, planets and moons as entities, how a space relates to the body whose surface it represents, and two general rules that came out of this topic: quantities with units, and computed values. The tool that works on these concepts is sketched in [`../modules/orrery.md`](../modules/orrery.md).

All rules below follow the [permissive authoring](README.md#permissive-authoring) and [calm interface](README.md#calm-interface) principles. Everything here is **optional**: a world that never defines a celestial body keeps typing its astronomy by hand (simple mode, or physical mode without a body; topic 1.3), or has none in free spaces, and loses nothing. Authors who want a known starting point can apply an astronomy preset (topic 1.8), at the simple level (values only) or the full level (the star system as entities).

## 1. Celestial body

A **celestial body** is an entity of base type `celestial_body`: a star, a planet, a moon, an asteroid, a comet.

- Its **class** is a field, not a separate base type: `star`, `planet`, `dwarf_planet`, `moon`, `asteroid`, `comet`. Whether a body is a planet or a moon depends only on what it orbits, and reclassifying a body is a field change, not a type change. Authors can still create user types ("gas giant" extending `celestial_body`).
- It has two optional facets:
  - **orbit**: the parent (a body or a star system) and the orbital elements: semimajor axis, eccentricity, inclination, argument of periapsis, longitude of the ascending node, mean anomaly at the epoch;
  - **physical body**: mass, radius or composition (core and water mass fractions), albedo, sidereal rotation period, obliquity, precession period; for stars, age and optional overrides of luminosity, radius and temperature.
- A retrograde rotation is an obliquity above 90°.

As entities, bodies have everything entities have: names per culture, claims ("the priests say the red moon is an eye"), relations to religions and myths, reality status. A **legendary** body (a sun chariot in a myth) is an ordinary entity with reality status `legendary`, which physical computations ignore.

**Invariants**
- The orbit's parent chain never loops. This is a content check: a loop makes the affected values **unresolved**, as with anchor cycles (topic 1.3).
- Stability, plausibility and validity-range rules (a moon beyond its planet's stable region, crossing orbits, a star outside the range of a formula) are content checks reported as notes.

## 2. Star system

A **star system** is an entity of base type `star_system` that groups bodies and gives the system a name and an age.

- It is optional: a single star with its planets needs no system entity.
- In a binary system, circumbinary planets orbit the **system**, not one of the stars.

## 3. Space linked to a body

A space (topic 1.1) can optionally reference a celestial body: the body whose surface the space represents.

- When it does, the space's **physical-mode astronomy** (topic 1.3) is read from the body: sidereal rotation, orbital period, obliquity, eccentricity, precession, and the moons (bodies whose parent is that body).
- The space can override any inherited value ("our calendar-makers' year is 360 days, whatever the orbit says").
- A space without a body (an astral plane, an underworld) keeps its own astronomy as before.
- A body can exist without a space: most bodies of a system will never have a mapped surface.

A space **is not** a body: the space is a surface with a grid and layers; the body is a thing in the world.

### Far-reaching values
Some values have consequences across the whole world. When the main space is linked to a body, that body's rotation and orbit (and the mass of its star, which sets the orbital period) feed the main space's reference astronomy, which by default defines the **absolute units** (topic 1.3). Changing them changes the length of the absolute day and year, and therefore the conversion of every recorded date.

Such values are marked as **far-reaching** (see [topic 1.6](06-provenance-lifecycle.md#8-author-locks)): editing one shows an in-context explanation of its consequences, and the author can **lock** it to prevent accidental changes.

## 4. Quantities with units

A physical quantity in an entity is **stored as written**, with an explicit unit:

```yaml
mass: { value: 1.0, unit: solar_mass }
semimajor_axis: { value: 1.08, unit: au }
```

- Computations convert to SI internally; the stored value is never rewritten in another unit.
- The core keeps a fixed, documented table of units and conversions: masses (solar, Jupiter, Earth, lunar, kg), lengths (solar, Jupiter and Earth radii, AU, km, m), times (year, day, hour, s), temperatures (K).
- This is the same principle as dates, which are stored as written (topic 1.3): the author's intent is preserved, files stay readable outside the program, and no floating-point round trip changes what the author typed.

Fields whose unit is fixed by the project rules (elevations in meters, dates on the internal scale) are not affected.

## 5. Computed values

Some values are **computed** from others: a planet's surface gravity from its mass and radius, a star's luminosity from its mass, the orbital period from the semimajor axis and the parent's mass.

- Values that are **cheap to compute** are **not persisted**: the files store only the inputs and the author's overrides; computed values are calculated on demand and may be cached in the index.
- An **override** is a value the author writes in place of a computed one. It always wins. When it differs strongly from the computed value, a note shows both.
- Values that are **expensive to compute** (layers, derived geometries) keep being persisted with provenance, as defined in topic 1.6.

This avoids two sources of truth for the same fact, stale copies of trivially recomputable values and noisy diffs.

## Impact on the architecture

To be revised at the end of the module sketches:
- Base types `celestial_body` and `star_system`; orbit and physical body facets.
- Optional reference from a space to a celestial body; inherited astronomy with per-value overrides.
- Shared astronomy math in `jordsmidr-core`: Kepler's equation, solar declination, insolation by latitude and day of the year, derivation of the solar day, tropical year and synodic months.
- Unit table and quantity type with conversions.
- Computed values with overrides, calculated on demand and cached in the index.
- Far-reaching value marks feeding the in-context explanations and locks of topic 1.6.
