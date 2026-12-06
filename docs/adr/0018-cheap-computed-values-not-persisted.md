# ADR-0018: Cheap computed values are not persisted

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Topic 1.6 gives derived data a provenance and handles staleness with warnings (ADR-0012). That fits expensive results such as layers and derived geometries. Celestial bodies (topic 1.7) introduce many values computed in microseconds from a few inputs: surface gravity, luminosity, orbital period. Persisting them would create two sources of truth for the same fact, stale copies after any input change and noisy diffs.

## Decision

- Values that are **cheap to compute** are not written to project files. Files store only the **inputs** and the author's **overrides**.
- Computed values are calculated on demand and may be cached in the SQLite index, which is already a rebuildable cache (ADR-0003).
- An **override** always wins over the computed value. When it differs strongly from the computed one, a note shows both.
- Values that are **expensive to compute** (layers, derived geometries) keep being persisted with provenance and staleness warnings, as before.

## Consequences

- Schemas must distinguish input fields, computed fields (with their computation) and overrides.
- Programs reading the Markdown files directly (Obsidian, scripts) do not see computed values; exports can include them when needed.
- Computed values are never stale, so they never appear in the work-in-progress list.

## Alternatives considered

- **Persist everything with provenance**: uniform, but creates stale copies and diff noise for trivially recomputable data.
- **Persist computed values as a read-only block**: readable outside the program, but still duplicates the truth and churns diffs.
