# Roadmap

Milestones follow the order of interest: first orography and the round trip with hydrology, then the application, and then world management (entities, time, politics). Tectonics, the optional star system tool (orrery) and climate come later, together with the spherical grid.

Before any code, the core concepts are defined in [`concepts/`](concepts/).

## M0 — Foundation
- [ ] Cargo workspace with `jordsmidr-core` and `jordsmidr-cli`
- [ ] CI on GitHub Actions (`fmt`, `clippy`, `test`)
- [ ] `world.toml` manifest with `schema_version` (reading, validation, deterministic writing)
- [ ] Abstract grid interface + `flat` implementation (x east, y north, bottom-left origin)
- [ ] Layers reference their grid (base or detail area), even though only the base exists for now
- [ ] Raster layers: reading and writing float32 TIFF + `.layer.json`
- [ ] Provenance with input hashes and stale-layer warnings (blocking nothing)
- [ ] Per-tool seed derived from the world seed
- [ ] CLI: `new`, `layer import` (8/16-bit PNG → meters), `layer export`, `status`
- [ ] Sample project in `examples/` with a rough heightmap
- [ ] `lab/` structure (Python environment, reading and writing project formats)

## M1 — Orography
- [ ] Prototype in `lab/` and tuning of default parameters
- [ ] `jordsmidr-orography` crate: mask (given or derived), ridged multifractal noise, blending
- [ ] Parallelized thermal erosion
- [ ] Light hydraulic erosion (optional)
- [ ] `orography run` CLI command
- [ ] Before/after comparison image (hillshade) for visual validation
- [ ] Shape, range, determinism and talus angle tests

## M2 — Hydrology bridge
- [ ] 16-bit PNG/RAW export + `export.json`, with optional cropping
- [ ] Import of terrain, masks and flow accumulation back in meters
- [ ] `hydro diff` between the terrain sent and the terrain received
- [ ] Guide for at least one external tool (Gaea or Wilbur) in `docs/guides/`
- [ ] (Optional) vectorize rivers into GeoJSON

## M3 — Desktop application (shell)
- [ ] ADR for the interface framework (plain JS or a framework with a build step)
- [ ] Tauri project in `app/` calling the crates
- [ ] Interface localization: `en-US` by default, `pt-BR` as the second locale
- [ ] Open and create projects
- [ ] Viewing raster (shaded relief, masks) and vector layers, with zoom and pan
- [ ] Inspection tools: elevation under the cursor, elevation profile, distance, area, hypsometry
- [ ] Running tools in the background with progress and cancellation
- [ ] Stale-layer indication

## M4 — Entities (codex)
- [ ] Entity type schemas in the core (place, character, faction, culture, religion…)
- [ ] Reading and writing Markdown entities with frontmatter, byte-exact round trip
- [ ] Typed relations and validation (broken links, duplicate IDs)
- [ ] Rebuildable SQLite index with text search and inverse relations
- [ ] Detection of changes made outside the program
- [ ] Entity editor in the application
- [ ] Entities with a location shown on the map
- [ ] Zoom generalization with `min_scale`
- [ ] Visibility field and filters

## M5 — Chronicle
- [ ] Internal time scale in seconds, configurable day length, dates with precision (from `hour` and `day_part` to `era`)
- [ ] Custom calendars in TOML, several per world
- [ ] Events linked to places and entities
- [ ] Timeline in the application with filters by region, entity and era
- [ ] Validity intervals on entities and relations
- [ ] Core astronomy math: Kepler's equation, derivation of solar day, tropical year and synodic months, solar declination and insolation by latitude
- [ ] Author locks and in-context explanation of far-reaching values (ADR-0016)
- [ ] Presets (ADR-0019): file format, built-in and user presets, application as a copy with origin record
- [ ] Earth astronomy preset (simple level) as the default for new worlds; Gregorian and Julian calendar presets

## M6 — Political geography
- [ ] Territorial units (stable polygons) and editing in the application
- [ ] Control history per unit and borders derived by date
- [ ] Events that transfer units
- [ ] Exception geometries (disputed zones, vague territories)
- [ ] Settlements with size class per period and urban footprint versions
- [ ] Roads
- [ ] Time slider on the map
- [ ] Subdividing units with versioning of the division

## M7 — Tectonics and spherical grid
- [ ] `equirectangular` grid implementation
- [ ] User-drawn plates with crust type, age and motion (Euler pole)
- [ ] Boundary classification (convergent, divergent, transform) and relative velocities
- [ ] Orogeny masks with type, ridge orientation and age, consumable by orography
- [ ] Export of projected flat crops for hydrology
- [ ] Bathymetry: shelf, slope, ridges and trenches

## M8 — Orrery (optional)
- [ ] Quantities with units and unit table in the core (ADR-0017)
- [ ] `celestial_body` and `star_system` entities; space linked to a body
- [ ] `jordsmidr-orrery` crate, tier 1: star luminosity, radius, temperature and habitable zone; planet period, radius, gravity, flux; moon Roche and stability limits; apparent size and brightness in the sky
- [ ] Computed values with overrides, cached in the index (ADR-0018); validity-range notes
- [ ] Tests against the Worldbuilding Spreadsheet as an oracle, plus Sun–Earth sanity tests
- [ ] Astronomy presets at the full level: Earth, Mars, selected exoplanets, Earth in other epochs, original archetypes
- [ ] System view and body panel in the application

## M9 — Climate
- [ ] Temperature by latitude and elevation
- [ ] Prevailing winds and orographic precipitation with rain shadow
- [ ] Simplified ocean currents
- [ ] Köppen classification and biome mask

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
