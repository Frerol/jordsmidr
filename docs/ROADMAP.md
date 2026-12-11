# Roadmap

Milestones follow the order of interest: first orography and the round trip with hydrology, then the application, and then world management (entities, time, politics). Tectonics, the optional star system tool (orrery) and climate come later; the spherical grid comes last. Several spaces, including underground levels stacked below the surface, are supported from the start.

Before any code, the core concepts are defined in [`concepts/`](concepts/).

> **Pending revision.** This roadmap predates most of the conceptual model and will be rewritten in the architecture revision at the end of the module sketches. Decided concepts not yet assigned to a milestone include: issues panel, accepted issues and undo history (ADR-0014); absolute calendar, time flow per space and anchored dates (topic 1.3); multiple names, aliases and merging, trash and stubs (topic 1.1); claims, sources, reality status, author notes, narratives, divergences and drafts (topic 1.5); patches and effective layers, sea level as a temporal property and dated export to hydrology (topic 1.2, ADR-0025); migrations, importers and edits made outside the program (topic 1.6).

## M0 — Foundation
- [ ] Cargo workspace with `jordsmidr-core` and `jordsmidr-cli`
- [ ] CI on GitHub Actions (`fmt`, `clippy`, `test`)
- [ ] `world.toml` manifest with `schema_version` (reading, validation, deterministic writing)
- [ ] Abstract grid interface + `flat` implementation (x east, y north, bottom-left origin)
- [ ] Layers reference their grid (base or detail area), even though only the base exists for now
- [ ] Several spaces in `world.toml`, each with a physics mode (`physical` or `free`); spaces stacked below a host share its grid (ADR-0022, ADR-0023)
- [ ] Layer roles and per-space role bindings (ADR-0020)
- [ ] Raster layers: reading and writing float32 TIFF + `.layer.json`
- [ ] Provenance with input roles, layers and hashes; stale-layer flags when a hash or a binding changes (blocking nothing)
- [ ] Seed derived from the world seed, the tool name and the space (and grid)
- [ ] CLI: `new` (with Earth's astronomy values built in until presets arrive in M5), `layer import` (8/16-bit PNG → meters), `layer export`, `status`, all taking a space argument
- [ ] Sample project in `examples/` with a rough heightmap and one underground level
- [ ] `lab/` structure (Python environment, reading and writing project formats)

## M1 — Orography
- [ ] Prototype in `lab/` and tuning of default parameters
- [ ] `jordsmidr-orography` crate: mask (given or derived), ridged multifractal noise, blending
- [ ] Parallelized thermal erosion
- [ ] Light hydraulic erosion (optional)
- [ ] Underground spaces: cave floor and ceiling from a floor sketch and a cave mask, with a check against the host's terrain
- [ ] `orography run` CLI command
- [ ] Before/after comparison image (hillshade) for visual validation
- [ ] Shape, range, determinism and talus angle tests; minimum cave height tests

## M2 — Hydrology bridge
- [ ] 16-bit PNG/RAW export + `export.json`, with optional cropping
- [ ] Import of terrain, masks and flow accumulation back in meters
- [ ] `hydro diff` between the terrain sent and the terrain received
- [ ] Guide for at least one external tool (Gaea or Wilbur) in `docs/guides/`
- [ ] (Optional) vectorize the river mask into a vector layer; turning rivers into entities belongs to the features tool (M4)

## M3 — Desktop application (shell)
- [ ] ADR for the interface framework (plain JS or a framework with a build step)
- [ ] Tauri project in `app/` calling the crates
- [ ] Interface localization: `en-US` by default, `pt-BR` as the second locale
- [ ] Open and create projects
- [ ] Viewing raster (shaded relief, masks) and vector layers, with zoom and pan
- [ ] Inspection tools: elevation under the cursor, elevation profile, distance, area, hypsometry
- [ ] Running tools in the background with progress and cancellation
- [ ] Stale-layer indication
- [ ] Switching between stacked levels, with the host's outline as an overlay

## M4 — Entities (codex)
- [ ] Entity base type schemas in the core (codex sketch, proposal 1), with `class` fields and body templates
- [ ] User entity and relation types in `types/` with inheritance, typed fields and data-preserving type changes (ADR-0026); built-in user type presets ("Myth", "Pantheon", "Script", "House")
- [ ] Codex relation types (family with derived siblings, office, species, culture, language, religion, things, observances, diseases, materials, routes)
- [ ] Character field groups (identity, physical, social, health, abilities, personality), species gender lists and the lifespan check on lived time
- [ ] Mentions by id with automatic and author labels, backlinks and stub creation (ADR-0028)
- [ ] Quantities with units and unit table in the core (ADR-0017)
- [ ] Reading and writing Markdown entities with frontmatter, byte-exact round trip
- [ ] Typed relations and validation (broken links, duplicate IDs)
- [ ] Rebuildable SQLite index with text search and inverse relations
- [ ] Detection of changes made outside the program
- [ ] Entity editor in the application
- [ ] Entities with a location shown on the map
- [ ] Zoom generalization with `min_scale`
- [ ] Visibility on entities, relations, claims, field values and body blocks, with filtered views and exports (ADR-0027)
- [ ] Passages between spaces
- [ ] Features tool: suggested islands, lakes, rivers, peaks and ranges, matched by overlap across regenerations, with persisted dismissals

## M5 — Chronicle
- [ ] Dates stored as written with precision (from `hour` and `day_part` to `era`), with a computed interval on the internal scale in seconds (ADR-0024); day length from each space's astronomy
- [ ] Custom calendars in TOML, several per world
- [ ] Events linked to places and entities
- [ ] Timeline in the application with filters by region, entity and era
- [ ] Validity intervals on entities and relations
- [ ] Core astronomy math: Kepler's equation, derivation of solar day, tropical year and synodic months, solar declination and insolation by latitude
- [ ] Author locks and in-context explanation of far-reaching values (ADR-0016)
- [ ] Presets (ADR-0019): file format, built-in and user presets, application as a copy with origin record
- [ ] Earth astronomy preset (simple level) as the default for new worlds, replacing the values built into `new`; Gregorian and Julian calendar presets

## M6 — Political geography
- [ ] Territorial units (stable polygons) and editing in the application
- [ ] Control history per unit and borders derived by date
- [ ] Events that transfer units
- [ ] Exception geometries (disputed zones, vague territories)
- [ ] Settlements with size class per period and urban footprint versions
- [ ] Roads
- [ ] Time slider on the map
- [ ] Subdividing units with versioning of the division

## M7 — Tectonics (flat grid)
- [ ] `orientation` and `categorical` layer kinds (ADR-0021)
- [ ] `tectonic_plate` entities with lineage, crust type, age, velocity and optional rotation
- [ ] Boundary classification (convergent, divergent, transform) and relative velocities
- [ ] Orogeny masks with type, ridge orientation and age, consumable by orography; painted relict orogenies
- [ ] Orography reads ridge orientation and orogeny age (oriented ridges, softer old ranges)
- [ ] Bathymetry: shelf, slope, ridges and trenches

## M8 — Orrery (optional)
- [ ] `celestial_body` and `star_system` entities; space linked to a body
- [ ] `jordsmidr-orrery` crate, tier 1: star luminosity, radius, temperature and habitable zone; planet period, radius, gravity, flux; moon Roche and stability limits; apparent size and brightness in the sky
- [ ] Computed values with overrides, cached in the index (ADR-0018); validity-range notes
- [ ] Tests against the Worldbuilding Spreadsheet as an oracle, plus Sun–Earth sanity tests
- [ ] Astronomy presets at the full level: Earth, Mars, selected exoplanets, Earth in other epochs, original archetypes
- [ ] System view and body panel in the application

## M9 — Climate
- [ ] Latitude of flat grids in physical spaces (map center; 45°N assumed with a note)
- [ ] `insolation` role: computed in physical spaces, paintable in free ones
- [ ] Climate months (N equal parts of the tropical year) as layer sets; `direction` layer kind
- [ ] Temperature by insolation and elevation
- [ ] Prevailing winds and orographic precipitation with rain shadow
- [ ] Simplified ocean currents
- [ ] Köppen classification with thresholds as fractions of the year, and biome mask

## M10 — Spherical grid
- [ ] `equirectangular` grid implementation
- [ ] Plate motion with Euler poles
- [ ] Export of projected flat crops for hydrology

## Future ideas
- Orrery tier 2: binary systems, habitable zone evolution, tidal locking and tides, heat model, eclipses
- Full tectonic simulation as an optional mode
- Lithology and rock resistance feeding erosion
- High-resolution detail areas (down to the building level), with tiled rasters if needed
- Variable sea level (ice ages)
- Name and text generators driven by user definitions (ADR-0009)
- Relation graph in the application
- Read-only static site export, filtered by visibility
- `.zip` world packages
- Git integration in the application (save version, sync)
- GeoTIFF export for QGIS
- Obsidian integration
