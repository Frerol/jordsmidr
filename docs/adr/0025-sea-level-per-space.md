# ADR-0025: Sea level as a temporal property of each space

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

ADR-0005 makes sea level a single value in the manifest (`sea_level_m`). Topic 1.2 made it a temporal property of a space (an ice age is "sea level −120 m from year X to year Y"), and worlds now have several spaces from the start (ADR-0023), some without any sea.

## Decision

- Sea level is a **temporal property of each space**, not a manifest-wide value.
- A space without a declared sea level has no sea.
- Tools that need sea level read it for the date they work on (the present by default).

This amends ADR-0005, whose rule on elevations in meters, float32 and signed remains valid.

## Consequences

- The manifest example in the architecture document must be revised.
- The hydrology bridge and the features tool read the sea level of the space for the export or analysis date.

## Alternatives considered

- **A single global value**: simple, but cannot express ice ages or spaces without a sea.
