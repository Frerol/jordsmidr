# CLAUDE.md

Instructions for AI agents (Claude Code, Codex, etc.) working in this repository.

## Context

Jordsmidr is a tool suite for creating and managing fantasy worlds: physical geography, political geography, history and entities (characters, organizations, cultures…), all anchored in space and time. Read `README.md`, `docs/concepts/` and `docs/ARCHITECTURE.md` before structural changes. Decisions live in `docs/adr/` and the work plan in `docs/ROADMAP.md`.

## Language

- The project's primary language is **American English**. **All** documentation, code, identifiers, comments and commit messages are written in American English.
- **Brazilian Portuguese** is the secondary language of the product: it is the second interface locale, after `en-US`. No documentation is written in Portuguese.
- Talk to the user in **Brazilian Portuguese** (their native language), but write everything that goes into the repository in English.

## Stack

- **Rust** (Cargo workspace in `crates/`) for the core, the tools and the CLI.
- **Tauri** (`app/`) for the desktop application.
- **Python** only in `lab/`, for prototyping algorithms. Nothing outside `lab/` depends on Python.

## Project rules

- **Decoupled tools**: each tool crate depends only on `jordsmidr-core`, never on another tool. Only the CLI and the app compose tools.
- **Communication through files**: tools exchange data only through layers and entities stored in the project.
- **Algorithm separate from I/O**: the algorithm is a pure function; the project adapter handles reading, writing and provenance.
- **Do not implement full hydrology.** Rivers come from external tools; here they are only exported, imported and managed.
- **Realistic enough, not extreme.** Prefer simple, fast solutions.
- **Determinism**: every random process takes a `seed`, derived from the world seed, the tool name and the space (and the grid, for detail areas).
- **Parameters in `world.toml`**, not hard-coded, with documented defaults.
- **Elevations in meters, float32, signed.** Internal rasters are float32 TIFF + `.layer.json` (two bands for directions and orientations, integer TIFF for categorical layers; ADR-0021). 16-bit PNG/RAW only for export.
- **World coordinates** (meters on the flat grid, degrees on the spherical one) in vectors and entities, never pixels. On the flat grid: x points east, y points north, origin at the bottom-left corner.
- **Entities**: one Markdown file per entity, identified by a stable UUID. The files are the source of truth; the SQLite index is a cache.
- **Dates** are stored as written (calendar, fields, precision); their interval on the internal scale (seconds since the world epoch) is computed, never stored as the truth (ADR-0024). Calendars are conversions.
- **Stale layers are only flagged** (as work in progress): never block or automatically redo anything.
- **Permissive authoring** (ADR-0014): never refuse an edit because content is incomplete or inconsistent. Only structural guarantees are enforced; every other rule is a check that reports issues. Computations must handle missing, contradictory and unresolved inputs. The only restriction on editing is an author lock, set and lifted by the author (ADR-0016).
- **Calm interface** (ADR-0015): no notifications, pop-ups, toasts, sounds or alarming counters. Issues are shown in context and in a panel the user opens; only data at risk is reported proactively, once, without blocking.
- **Deterministic writing** of text files (sorted keys, fixed formatting).
- **Versioned schemas**: a format change requires a new `schema_version` and a migration.
- Do not commit `output/`, `exports/`, `.jordsmidr/`, `target/` or large generated files.

## Workflow

- Work on one roadmap milestone at a time and check off completed items in `docs/ROADMAP.md`.
- New concepts are defined in `docs/concepts/` (and added to the glossary) before they are implemented.
- New structural decisions become an ADR in `docs/adr/` (and are added to the index in `docs/adr/README.md`).
- When adding or changing a tool, document its inputs, outputs and parameters in `docs/modules/<tool>.md`.
- Every generation function has tests with `cargo test`: shape, value range and determinism with the same seed.
- Before finishing: `cargo fmt`, `cargo clippy -- -D warnings` and `cargo test` with no errors.
- For visual changes, generate a comparison image in `output/` and show it to the user.
