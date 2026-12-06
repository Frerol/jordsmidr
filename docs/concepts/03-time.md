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

## 2. Absolute time and local time

### Absolute time
The world defines **absolute time**: the internal scale, the world epoch and the units of the absolute calendar (the length of an "absolute day" and of an "absolute year"). Absolute time is the **supreme reference**: every event, in every space, has its place on it. That is what puts something that happened on the astral plane and something that happened in the material world on the same timeline.

Absolute time **governs every space**, including the main one:
- One space is the world's **main space** (typically the main planet). Its only role in the time model is to provide **default values**.
- By default, the absolute units **follow** the main space's **reference astronomy**: the day and year lengths the author chooses as canonical for it (typically the planet's "present" values, such as 1 day = 86,400 s and 1 year = 365.2422 days). While this link is on, changing the main space's reference year also changes the absolute year.
- The author can **detach** the absolute units from the main space and define them independently.
- Every space, the main one included, declares its astronomy and its time flow **relative to absolute time**. The main space starts with a 1:1 flow, but that is only the default.
- The **epoch** is chosen by the author. It can be any moment, including the formation of the main planet.

The units are constants even if the main space's actual astronomy changes over deep time (a day that lengthens over billions of years, for example). That actual astronomy can be modeled as temporal properties of the space, for climate or seasons, without affecting absolute time. This mirrors how geology counts "4.5 billion years ago" in present-day years.

Since dates are stored as written, the author can start with an approximate year length (365.25 days) and refine it later without breaking recorded dates.

### Local time
Each space has:
- its own **astronomy**: physical facts that are the same for every culture in that space: length of the day, length of the year (one orbit), moons and their periods, the start of the day (midnight, sunset), seasons;
- its own **time flow** relative to absolute time ("on the astral plane, 1 local day equals 10 absolute days").

The time flow can change over history, piecewise ("from absolute year 12000 on, time in the fae realm runs twice as fast"). A space with no declared time flow runs at the same rate as absolute time.

### Astronomical quantities
"Day", "year" and "month" each have more than one meaning, measured against different references:

| Quantity | Reference | Earth |
|---|---|---|
| Sidereal day | One full rotation relative to the stars | 23 h 56 min 4 s |
| Mean solar day | From one noon to the next | 24 h |
| Sidereal year | One full orbit relative to the stars | 365.2564 solar days = 366.2564 sidereal days |
| Tropical year | From one equinox to the next (cycle of seasons) | 365.2422 solar days |
| Sidereal month | One full orbit of a moon relative to the stars | 27.32 days |
| Synodic month | From one new moon to the next | 29.53 days |

A planet makes one more rotation relative to the stars than relative to its sun during each orbit, which explains the one-day difference in the sidereal year. The difference between the sidereal and tropical years comes from axial **precession**.

A space's astronomy can be described in two modes:
- **Physical mode**: the author enters the fundamental quantities (rotation period, orbital period, direction of rotation, precession period, and each moon's orbital period), and the system **derives** the mean solar day, the tropical year, the number of solar days per year and each moon's synodic month.
- **Simple mode**: the author enters the solar day and the year in solar days directly ("24 h day, 365.25-day year"). Physical mode is optional and can be adopted later.

A space's astronomy can also be filled from an **astronomy preset** (topic 1.8); new worlds start with Earth's values.

A space in **free** physics mode (topic 1.2) may have **no astronomy** at all: it has no days or seasons of its own, its time still flows relative to absolute time, and dates in it are written in the absolute calendar or in another space's calendar. A **stacked** space inherits its host's astronomy and time flow.

In physical mode, the fundamental quantities can be typed by hand or read from a **linked celestial body** (topic 1.7), with per-value overrides.

By default, **absolute units use the mean solar day and the tropical year** of the main space, since those follow daily life and the seasons. The sidereal year can be chosen instead. Lunar calendars use synodic months.

Edge cases the model accepts:
- **retrograde rotation** (like Venus): the solar day is shorter than the sidereal day, and the derivation changes sign;
- **tidally locked rotation** (always the same face to the sun): there is no solar day; the absolute day must then be defined independently, by detaching the absolute units from the main space.

The internal scale stays in seconds; all of these are conversions.

### Calendars
**Calendars** are cultural conventions defined on top of a space's astronomy, which can be imprecise, be reformed, or drift relative to the seasons. Each calendar belongs to a space and counts that space's local time. A date written in a calendar of the astral plane is converted to the plane's local time and then to absolute time.

**Invariants**
- Absolute time governs every space: each space's local time is defined relative to it, never the other way around.
- Absolute units are constants. By default they follow the main space's reference astronomy; they can be detached and defined independently.
- Local time never runs backwards relative to absolute time: the mapping between them is monotonic, so every local date corresponds to exactly one absolute moment.
- Seasons are tied to a space's astronomy, not to calendars.

### Consequences
- A character who spends one local year on the astral plane returns to the material world ten absolute years later.
- Durations and ages can be computed both in absolute time and in the time lived by the character (section 7).

### Out of scope
Real time travel (going back in absolute time) would require an entity to exist twice at the same moment and breaks the monotonic invariant. If ever needed, it will be a feature of its own, with a dedicated ADR.

## 3. The absolute calendar

Every world has a built-in **absolute calendar**:
- it counts only **years** and **day of the year**, in the absolute units defined by the world;
- it is the calendar of absolute time, using the absolute units (by default, the main space's reference year and day);
- when the absolute year is not a whole number of days (365.2422, for example), the fraction is distributed automatically: most years have 365 days and some have 366, with no leap rule to define;
- every date, written in any calendar of any space, also shows its absolute equivalent ("20th of the 3rd month of 820, Caill calendar → day 64 of year 12503");
- the author can write dates directly in it, for example before deciding which cultural calendar to use.

### Deep time
With the epoch at the formation of the main planet, recorded history may fall around absolute year 4,500,000,000. To keep that practical:
- the internal scale (`i64` seconds) covers about 292 billion years;
- deep dates use explicit uncertainty ("4.5 billion years ago ± 50 million");
- geological eras are historical periods (section 5), which are entities;
- every date can also be displayed **relative to the present** ("66 million years ago"), which is how deep time is usually read; cultural calendars handle recorded history.

## 4. Calendars

A calendar can define:
- **weeks** of any length, with named days, or no weeks at all;
- **months** of irregular lengths;
- **intercalary days** that belong to no month (year-end festivals, for example);
- **leap rules** expressed as cycles ("every 4 years, except every 100, except every 400");
- **lunar and lunisolar** schemes through arithmetic cycle rules (alternating 29- and 30-day months, an extra month every N years);
- **year numbering**: starting year, whether a year zero exists, a label for years before the start ("before the Founding");
- **eras** (section 5).

Ready-made calendars such as the Gregorian and Julian ones are available as **calendar presets** (topic 1.8).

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
- They can be computed in absolute time or in the local time actually lived by an entity, which differs when it spent time in spaces with a different time flow.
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
- Absolute units as world-level constants, following the main space's reference astronomy by default (detachable); author-chosen epoch; every space's time flow defined relative to absolute time.
- Astronomy (day, year, moons, start of day, seasons) in physical or simple mode, with derived quantities, and piecewise monotonic time flow per space.
- Built-in absolute calendar; cultural calendars belong to a space.
- Calendar definition format covering weeks, irregular months, intercalary days, leap cycles, lunisolar cycles, year numbering and eras anchored to events.
- `period` and `narrative` base types; active narrative in the application; default present in the world.
- Anchored dates, age statements and their validation.
