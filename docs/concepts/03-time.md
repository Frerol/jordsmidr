# 1.3 Time

- **Status:** Decided
- **Date:** 2026-12-04

This topic builds on ADR-0008 (internal time scale in seconds, configurable day length, several calendars per world) and refines how dates are represented.

## 1. Dates

### A date is stored as written
The **source of truth** for a date is the date **as the author wrote it**: the calendar, the fields (year, month, day, …) and the precision. Example: "the 20th of the 3rd month of 820, Caill calendar, precision `day`".

From it, the system **computes an uncertainty interval** on the internal scale: the earliest and latest instants the date can refer to. "Year 820" becomes "from the start to the end of year 820 in that calendar".

**Explicit uncertainty** is also accepted and becomes the same kind of interval:
- a range: "between 280 and 320";
- an approximation: "around 300 ± 5 years".

**Invariants**
- Sorting, comparing and filtering dates always use the computed interval.
- If a calendar definition changes, dates keep saying what the author wrote and are recomputed.
- Every date can be displayed in any calendar, including the absolute calendar.

### Intervals
A **time interval** (an entity's existence, a value's validity, an event's duration) has a start date and an end date. Either end can be open. Each end is a date as above, with its own uncertainty.

This refines ADR-0008, which stored dates directly on the internal scale. ADR-0008 will be updated when the architecture is revised.

## 2. Astronomy and calendars

There is a difference between:
- **astronomy**: physical facts of a space, the same for every culture: length of the day, length of the year (one orbit), moons and their periods, the start of the day (midnight, sunset);
- **calendars**: cultural conventions defined on top of astronomy, which can be imprecise, be reformed, or drift relative to the seasons.

**Invariants**
- Astronomy is defined per space. One space is the world's **reference space**.
- Seasons are tied to astronomy, not to calendars.

## 3. The absolute calendar

Every world has a built-in **absolute calendar**:
- it counts only **years** (astronomical years since the world epoch) and **day of the year**;
- it derives from the astronomy of the reference space and cannot be edited;
- every date, written in any calendar, also shows its absolute equivalent ("20th of the 3rd month of 820, Caill calendar → day 64 of year 12503");
- the author can write dates directly in it, for example before deciding which cultural calendar to use.

## 4. Calendars

A calendar can define:
- **weeks** of any length, with named days, or no weeks at all;
- **months** of irregular lengths;
- **intercalary days** that belong to no month (year-end festivals, for example);
- **leap rules** expressed as cycles ("every 4 years, except every 100, except every 400");
- **lunar and lunisolar** schemes through arithmetic cycle rules (alternating 29- and 30-day months, an extra month every N years);
- **year numbering**: starting year, whether a year zero exists, a label for years before the start ("before the Founding");
- **eras** (section 5).

Calendars that require real astronomical simulation (months that begin on the observation of the new moon, for example) are out of scope for now.

Conversions between calendars are always **proleptic**: a calendar can express dates before it was adopted.

## 5. Eras and periods

Two different concepts share the word "era":

- A **calendar era** is a year-counting system within a calendar: "year 12 of Aldric's reign", "year 300 after the Founding". It can start on a fixed date or at an **event** (Aldric's coronation), and counting can restart with each new reign.
- A **historical period** is a named interval used to organize history: "Age of Dragons", "Dark Age". It can be regional and can overlap other periods. A historical period is an **entity** of base type `period`, with a name, an interval, text and an optional area.

The `era` precision of a date means "at some point within this period" and points to the corresponding period entity.

## 6. Anchored dates

A date can be defined as an **offset from another date** (of an event or of an entity property): "10 years after the fall of Kell".
- The anchor is stored, and the date is recomputed when the anchor changes.
- The offset is expressed in a calendar ("10 years of the Kings' calendar").
- The author can **unanchor** a date at any time, freezing its current value.

### Dates from ages
Stating an age at an event is an anchored date in reverse. "Halvard was 40 at the Battle of Orm" defines his birth as the battle date minus 40 years. Since an integer age of 40 means "between 40 and 41", the computed birth date carries one year of uncertainty automatically.

**Invariants**
- Anchors cannot form cycles (A depends on B, which depends on A).
- Broken anchors (to deleted entities or removed properties) are flagged by validation, like broken references.
- When an entity has both an explicit date and a date derived from an age, and they contradict each other, validation warns.

Ordering constraints without dates ("the battle was before the treaty") are relations between events and belong to topic 1.4.

## 7. Durations and ages

- Durations and ages are **computed, never stored**.
- Uncertainty propagates: if a birth is "around 270" and a battle is "312", the age shows as "41–43 years".
- Display uses the units of the calendar in focus.

## 8. The present and narratives

A **narrative** is an entity of base type `narrative`: a campaign, a book, a short story, a chronicle. Each narrative has its own **present**, which can move (a campaign advances with each session).

- The application has an **active narrative**, which sets the default present for every view (political map, current ages, who rules).
- Without an active narrative, the world's **default present** applies.
- A time slider lets the user look at any other moment.
- Entities with no end of existence are treated as existing at the present.

Whether narratives can contradict each other or the world's canon is part of topic 1.5.

## Impact on the architecture

To be revised at the end of the core topics:
- ADR-0008: dates stored as written (calendar, fields, precision, explicit uncertainty), with a computed interval on the internal scale; cached in the index, never the source of truth.
- Astronomy definition per space (day, year, moons, start of day) and a reference space.
- Built-in absolute calendar.
- Calendar definition format covering weeks, irregular months, intercalary days, leap cycles, lunisolar cycles, year numbering and eras anchored to events.
- `period` and `narrative` base types; active narrative in the application; default present in the world.
- Anchored dates, age statements and their validation.
