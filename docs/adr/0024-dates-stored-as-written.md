# ADR-0024: Dates stored as written, with a computed interval

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

ADR-0008 stores every date directly on the internal scale (seconds since the world epoch) with a precision. Topic 1.3 refined this: authors write dates in a calendar, often imprecisely, and calendars and astronomy may change after a date is written. Storing only seconds would freeze a conversion that may later become wrong, and lose what the author actually wrote.

## Decision

- The **source of truth** for a date is the date **as written**: calendar, fields (year, month, day…), precision and any explicit uncertainty (range, "± N").
- The system **computes** an uncertainty interval on the internal scale (`i64` seconds since the world epoch). The interval is used for sorting, comparing and filtering, and is cached in the index, never stored as the truth.
- When a calendar or the absolute units change, dates keep saying what the author wrote and their intervals are recomputed.
- The length of the day is no longer a manifest setting: it comes from the astronomy of each space and from the absolute units (topic 1.3).

This amends ADR-0008, whose internal scale, precisions, multiple calendars and open-ended intervals remain valid.

## Consequences

- Date fields in entities store the written form; examples in the architecture document must be revised.
- Changing a calendar definition or the absolute units is a far-reaching edit (ADR-0016).
- Comparing dates requires the computed interval, which the index provides.

## Alternatives considered

- **Seconds only, as in ADR-0008**: compact, but freezes conversions and loses the author's wording and precision.
- **Both stored in the file**: readable, but two sources of truth that can disagree.
