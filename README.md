# Jordsmidr

> *Jarðsmiðr*: "earth-smith" in Old Norse.

A tool suite for creating and managing fantasy worlds. Each tool handles one part of the world (terrain, plate tectonics, climate, political geography, history, characters), and they all talk to each other through a shared project format.

What sets it apart is that **everything has a place and a date**. Geography is real data, not a decorative image, and history is a structured timeline. That makes it possible to see the borders of any given year, know where a character was during an event, or list everything that happened in a region.

## Modules

| Module | What it does |
|---|---|
| **Physical geography** | Generates and processes data: orography from a rough heightmap (surface and underground), plate tectonics, a bridge to external hydrology tools, climate, and an optional star system builder (orrery) |
| **Political geography** | Polities, borders that change over time, settlements, roads |
| **Chronicle** | Custom calendars (several per world), eras, events, timeline |
| **Codex** | Author-written entities: characters, organizations, cultures, religions, languages, species, artifacts, linked to each other, to places and to dates |

Automatic generation of names and text is not ruled out, but it comes after the core.

## Principles

- **A world is a folder.** Open text files and rasters, readable without the program, versionable in git and syncable through Dropbox, Drive or Syncthing.
- **Independent tools, shared contract.** Each tool reads and writes the project's layers and entities. No tool depends on another.
- **A foundation, not a finished product.** The physical tools deliver data (elevations in meters, masks, vectors) for the user to take anywhere, including QGIS.
- **Realistic enough.** Plausibility, not scientific simulation.
- **Don't reinvent hydrology.** Rivers and basins come from specialized tools (Gaea, World Machine, Wilbur). Here they are exported, imported and managed.
- **Determinism.** Every random process takes a `seed`.

## Stack

- **Rust**: core and tools (Cargo workspace), CLI.
- **Tauri**: desktop application, with the interface built on web technologies.
- **Python**: only as a lab for prototyping algorithms (`lab/`), outside the shipped product.

## Languages

- The project's primary language is **American English**: documentation, code, commit messages and the application's default interface language.
- **Brazilian Portuguese** is the secondary interface language.

## Status

🚧 Scope and architecture phase. There is no code yet. See [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Documentation

- [`docs/concepts/`](docs/concepts/): conceptual domain model
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): core, data contracts and code organization
- [`docs/adr/`](docs/adr/): architecture decision records
- [`docs/modules/`](docs/modules/): documentation for each tool
- [`docs/ROADMAP.md`](docs/ROADMAP.md): development milestones
- [`CLAUDE.md`](CLAUDE.md): instructions for AI agents working in this repository
