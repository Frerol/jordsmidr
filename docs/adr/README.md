# Architecture Decision Records (ADRs)

Each structural decision is recorded in a short file with context, decision, consequences and alternatives. A decision is never deleted: when it changes, a new ADR supersedes it and the old one is marked "Superseded by ADR-XXXX".

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-suite-of-decoupled-tools.md) | Suite of decoupled tools with a shared core | Accepted |
| [0002](0002-rust-tauri-python-lab.md) | Rust core, Tauri desktop, Python as a lab | Accepted |
| [0003](0003-entities-as-markdown.md) | Entities as Markdown with frontmatter + SQLite index | Accepted |
| [0004](0004-abstract-grid.md) | Abstract grid: flat first, equirectangular later | Accepted (clarified by ADR-0022) |
| [0005](0005-heights-in-meters.md) | Elevations in meters, float32 | Accepted (amended by ADR-0025) |
| [0006](0006-tiff-float32-rasters.md) | Internal rasters as float32 TIFF | Accepted (amended by ADR-0021) |
| [0007](0007-sharing-via-sync-and-git.md) | Sharing through folder sync and git | Accepted |
| [0008](0008-time-scale-and-calendars.md) | Single time scale with several calendars | Accepted (amended by ADR-0024) |
| [0009](0009-text-generation-deferred.md) | Name and text generation deferred | Accepted |
| [0010](0010-base-grid-and-detail-areas.md) | Base grid, detail areas and zoom generalization | Accepted |
| [0011](0011-political-geography-territorial-units.md) | Political geography through territorial units | Accepted |
| [0012](0012-staleness-is-a-warning.md) | Stale layers only produce warnings | Accepted (refined by ADR-0015) |
| [0013](0013-language-policy.md) | American English as the primary language | Accepted |
| [0014](0014-permissive-authoring.md) | Permissive authoring: nothing blocks editing | Accepted (amended by ADR-0015 and ADR-0016) |
| [0015](0015-calm-interface.md) | Calm interface: issues are pulled, never pushed | Accepted |
| [0016](0016-author-locks.md) | Author locks and far-reaching values | Accepted |
| [0017](0017-quantities-stored-as-written.md) | Physical quantities stored as written, with units | Accepted |
| [0018](0018-cheap-computed-values-not-persisted.md) | Cheap computed values are not persisted | Accepted |
| [0019](0019-presets-copied-not-linked.md) | Presets are copied into the world, not linked | Accepted |
| [0020](0020-layer-roles-and-bindings.md) | Layer roles and per-space bindings | Accepted |
| [0021](0021-layer-kinds-and-sets.md) | Layer kinds, integer rasters and layer sets | Accepted |
| [0022](0022-physics-mode-per-space.md) | Physics mode per space | Accepted |
| [0023](0023-stacked-spaces-and-passages.md) | Stacked spaces and passages | Accepted |
| [0024](0024-dates-stored-as-written.md) | Dates stored as written, with a computed interval | Accepted |
| [0025](0025-sea-level-per-space.md) | Sea level as a temporal property of each space | Accepted |
| [0026](0026-user-types-in-toml.md) | User types defined in TOML, with inheritance, and type changes that never delete data | Accepted |
| [0027](0027-visibility-below-the-entity.md) | Visibility blocks and visibility below the entity | Accepted |
| [0028](0028-mentions-store-ids.md) | Mentions in text store entity ids | Accepted |

## Template

```markdown
# ADR-XXXX: title

- **Status:** Proposed | Accepted | Superseded by ADR-YYYY
- **Date:** YYYY-MM-DD

## Context
## Decision
## Consequences
## Alternatives considered
```
