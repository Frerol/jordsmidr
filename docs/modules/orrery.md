# Module sketch: orrery (star systems)

- **Status:** Decided
- **Date:** 2026-12-06

The concepts used here are defined in [topic 1.7](../concepts/07-celestial-bodies.md).

An intermediate sketch of an **optional** tool for defining a fictional star system (stars, planets, moons) and deriving the physical quantities of its bodies. Algorithms and exact formulas are left to the full design document.

## Goal

Let authors who want it ground their world in a plausible star system: choose a star, place planets and moons on orbits, and get the consequences (year length, gravity, habitable zone, how big the sun and moons look in the sky, how much light each latitude receives through the year).

Authors who do not care keep using the **simple mode** of astronomy (topic 1.3: "24 h day, 365.25-day year"), usually filled from an **astronomy preset** such as Earth, the default for new worlds (topic 1.8). The orrery never becomes a requirement for any other tool. A preset at the full level creates a star system the orrery can then work on.

The tool is inspired by the *Worldbuilding Spreadsheet* by Nikolai Hersfeldt, a companion to the "An Apple Pie from Scratch" series on [Worldbuilding Pasta](https://worldbuildingpasta.blogspot.com/). See [Sources and credits](#sources-and-credits).

## Place in the tool chain

```
 orrery ──► bodies (star, planet, moons) ──► astronomy of a space (physical mode, topic 1.3)
                                                 │
                         ┌───────────────────────┼──────────────────────┐
                         ▼                       ▼                      ▼
              time and calendars        insolation by latitude      sky (apparent size,
              (day, year, synodic       and day of the year         phases, brightness)
               months, seasons)                  │
                                                 ▼
                                              climate
```

The orrery is upstream of the time model and of climate, but neither depends on it: both read the astronomy of a space, whether it was typed by hand or derived from the orrery.

## Principles

- **Optional by construction.** A space without a linked body works exactly as today.
- **Permissive** (ADR-0014). Every derived value can be **overridden**. Physically implausible configurations are never refused: they produce notes in the issues panel. An author can keep an impossible moon for the sake of the story.
- **Validity ranges are explicit.** Most stellar and planetary formulas are empirical fits, reliable only within certain bounds (for example, stars of 0.18 to 1.2 solar masses). Each formula documents its range; values computed outside it are marked as **approximate** and produce a note.
- **Pure functions.** All computations are pure and deterministic. There is no randomness in the core of the tool; a random system generator is a future idea and would take a seed like any other tool.
- **Realistic enough, not extreme.** Kepler's laws and published fits, not n-body simulation.

## Inputs and outputs

### What the author enters

| Body | Inputs | Optional |
|---|---|---|
| **Star** | Mass, age | Overrides for luminosity, radius, temperature |
| **Planet** | Mass, orbit (parent, semimajor axis, eccentricity), rotation (sidereal period, obliquity) | Radius (or composition: core and water mass fractions), inclination, argument of periapsis, precession period, albedo |
| **Moon** | Same as a planet, orbiting a planet | Same as a planet |

A retrograde rotation is expressed as an obliquity above 90°, as in astronomy.

### What the tool derives

Grouped in tiers, from the most useful to the most specialized.

**Tier 1 (initial scope)**

| Body | Derived quantities |
|---|---|
| Star | Luminosity, radius, effective temperature, color (peak wavelength), habitable zone limits (conservative and optimistic), rough frost line |
| Planet | Orbital period (Kepler), radius from mass and composition, density, surface gravity, escape velocity, received flux relative to Earth, equilibrium temperature, Hill radius |
| Moon | Orbital period, Roche limits and stability limits around the planet (prograde, retrograde) |
| Sky | Apparent diameter and brightness of the star and of each moon seen from a body's surface |
| Time | The fundamental quantities that physical-mode astronomy needs: sidereal rotation, orbital period, precession, moon periods |

**Tier 2 (later)**
- Binary star systems (circumbinary and per-star orbits, stability, combined habitable zone).
- Evolution of luminosity and habitable zone with the star's age, as temporal properties.
- Tidal locking time and tidal heights.
- Simplified heat model: approximate window of tectonic activity.
- Apparent magnitude of other planets in the night sky.
- Eclipses (needs full orbital elements).

**Out of scope**
- Surface temperature from greenhouse gases (the source itself marks it as very rough; that belongs to climate, if anywhere).
- N-body orbital stability, transfer orbits, co-orbital configurations.

## Checks (notes, never blocks)

Following the calm interface (ADR-0015), these appear as notes or suggestions, in context, on the body's page:
- An input outside the validity range of a formula.
- A planet inside its star's Roche limit, or a moon inside its planet's.
- A moon beyond the stable fraction of its planet's Hill radius.
- Orbits that cross or are too close to each other (in mutual Hill radii).
- A planet linked to a space with life, outside the habitable zone (suggestion only).
- A moon more massive than its planet, or a star older than its main-sequence lifetime.

## Decisions

1. **Celestial bodies as entities.** Base type `celestial_body`, with a `class` field (star, planet, dwarf planet, moon, asteroid, comet) and the **orbit** and **physical body** facets; optional base type `star_system`, which circumbinary planets orbit. Bodies have names, appear in myths and can be the subject of claims, like any entity; legendary bodies are ignored by computations. See topic 1.7, sections 1–2.
2. **Space linked to a body.** A space can reference a celestial body, and its physical-mode astronomy is then read from the body, with per-value overrides. The inputs that feed the main space's reference astronomy are **far-reaching values**: editing them explains in place that the absolute units will change, and the author can **lock** them (ADR-0016). See topic 1.7, section 3.
3. **Shared astronomy math in the core.** Kepler's equation, solar declination, insolation by latitude and day of the year, and the derivation of solar day, tropical year and synodic months live in `jordsmidr-core`, so climate works without the orrery. The orrery keeps only stellar and planetary physics.
4. **Computed values are not persisted.** Files store inputs and overrides only; computed values are calculated on demand and cached in the index. Overrides always win; a strong divergence produces a note (ADR-0018).
5. **Quantities stored as written.** `{ value: 1.0, unit: solar_mass }`; SI only inside computations (ADR-0017).
6. **Presets.** Astronomy presets (topic 1.8, ADR-0019) give the orrery ready-made systems: Earth, Mars, well-studied exoplanets, Earth in other epochs and original archetypes. Their values and sources are listed in the full design document.
7. **Implement from the primary sources.** Each formula is implemented from the paper the spreadsheet cites, with its source and validity range recorded in the full design document. The spreadsheet serves as a **test oracle** (same inputs, same outputs within a tolerance), together with sanity tests (the Sun and the Earth must give 365.25 days, 1 g and a habitable zone around 0.95–1.67 AU). The spreadsheet and the blog are credited explicitly.

## Core needs found

To be included in the architecture revision, together with the needs of the physical geography sketch:
1. Base types `celestial_body` and `star_system`, with the **orbit** and **physical body** facets (decision 1), defined in topic 1.7.
2. Optional reference from a space to a celestial body, with far-reaching values and author locks (decision 2).
3. Extended astronomy of a space: obliquity, eccentricity and argument of periapsis (season length and asymmetry), in addition to the quantities of topic 1.3. This overlaps with item 1 of the physical geography core needs.
4. Shared astronomy math in the core (decision 3).
5. Quantity type and unit table (decision 5).
6. A check category for **values outside a formula's validity range**, reusable by other tools built on empirical fits.

## Interface ideas

- A **system view**: orbits drawn around the star, at a linear or logarithmic scale, with the habitable zone shaded.
- A **body panel**: inputs first, computed values below, each with a discreet override control, its validity mark and a lock control.
- Later, a **sky view** from a point on a space: sun and moons at their apparent sizes, moon phases on a given date.

## Roadmap placement

The computations are small and cheap, but nothing in orography or the hydrology bridge needs them. Core astronomy math (decision 3) comes with M5 (Chronicle), since calendars use it; the orrery tool itself is milestone M8, before M9 (Climate), which consumes insolation.

## Sources and credits

- Nikolai Hersfeldt, *Worldbuilding Spreadsheet* (2019, version 1.0.7), companion to the "An Apple Pie from Scratch" series on [Worldbuilding Pasta](https://worldbuildingpasta.blogspot.com/). Released with permission to modify and redistribute, keeping the links to the original source.
- Kopparapu et al. (2013), "Habitable Zones around Main-sequence Stars: New Estimates", *The Astrophysical Journal* 777:166. Habitable zone limits.
- The remaining papers cited by the spreadsheet (mass–luminosity and mass–radius fits, radiogenic heating, tidal heating, eccentricity decay) will be listed with each formula in the full design document.
