# ADR-0008: Single time scale with several calendars

- **Status:** Accepted (amended by ADR-0024: dates stored as written; day length comes from astronomy)
- **Date:** 2026-12-04

## Context

Different cultures in the same world may count time in different ways. Borders, names and relations change over history. Historical dates are often imprecise.

## Decision

- All dates are stored on a **single internal scale**: integer seconds (`i64`) since the world epoch, possibly negative.
- The **length of a day** is configurable in the manifest (`seconds_per_day`, default 86400).
- Each date also stores its **precision** (`hour`, `day_part`, `day`, `month`, `year`, `decade`, `century`, `era`, `unknown`). `day_part` means quarter-day blocks (night, morning, afternoon, evening).
- **Calendars** are conversions to and from the internal scale, defined in `calendars/<name>.toml`. A world can have several.
- Validity intervals (`valid_from`, `valid_to`) can have open ends.

## Consequences

- Comparing and sorting dates is trivial, regardless of calendar.
- Any date can be shown in any calendar.
- Events within the same day can be ordered ("the siege began in the morning, the city fell in the evening").
- An `i64` in seconds covers hundreds of billions of years, with no practical limit.

## Alternatives considered

- **Dates stored in their calendar of origin**: comparing dates across calendars would require conversions all the time.
