# ADR-0017: Physical quantities stored as written, with units

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Celestial bodies (topic 1.7) introduce many physical quantities with very different natural units: solar masses, Earth radii, astronomical units, hours. Storing them in SI base units would make entity files unreadable outside the program (`1.98847e30`), lose the author's intent, and expose authors to floating-point round trips (typing `1` and seeing `0.9999999`).

## Decision

- Physical quantities in entities are stored **as written**, with an explicit unit: `{ value: 1.0, unit: solar_mass }`.
- Computations convert to SI internally. The stored value is never rewritten in another unit.
- The core keeps a fixed, documented table of supported units and their conversions.
- Fields whose unit is fixed by project rules keep their fixed unit: elevations in meters (ADR-0005), dates on the internal scale (ADR-0008).

This follows the same principle as dates, which are stored as written with a precision.

## Consequences

- The core needs a quantity type and a unit table; adding a unit is a schema-compatible change, removing one requires a migration.
- Every computation must convert explicitly at its boundary; tests cover conversions.
- Files remain readable and diffs remain meaningful.

## Alternatives considered

- **SI everywhere**: simple for computation, hostile to reading and to the author's intent.
- **One fixed "astronomical" unit per field** (always solar masses for stars, Earth masses for planets): readable, but awkward for edge cases (a brown dwarf, a tiny moon) and still loses what the author typed.
