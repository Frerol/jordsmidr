# Architecture

This document describes the core, the data contracts and the code organization. The concepts it implements are defined in [`concepts/`](concepts/), and the decisions behind it are in [`adr/`](adr/).

> **Pending revision.** This document predates the conceptual model (topics 1.1–1.8), the module sketches and ADRs 0016–0028, and will be rewritten at the end of the module sketches. Where they disagree (several spaces, sea level per space, dates stored as written, layer roles and kinds, among others), the concepts and the ADRs prevail.

## Principles

- **A world is a folder.** All the state of a world lives in open files inside a project folder. The program is never the only way to read the data.
- **Decoupled tools.** Each tool depends only on the core and talks to the others exclusively through layers and entities stored in the project.
- **Versioned contracts.** The manifest, layer metadata and entities carry a `schema_version`. Format changes come with an explicit migration.
- **Space and time as pillars.** Anything that exists in the world can have a location and a validity interval.
- **Determinism.** The same input, parameters and `seed` produce the same output, bit for bit.
- **Parameters in files.** Settings live in `world.toml`, not in code.
- **Clean diffs.** Text files are written deterministically (sorted keys, fixed formatting), so git and sync tools show only what changed.

## Code organization

```
jordsmidr/
├── Cargo.toml                  # workspace
├── crates/
│   ├── jordsmidr-core/         # project, space, time, entities, provenance
│   ├── jordsmidr-orography/    # terrain relief
│   ├── jordsmidr-hydrobridge/  # export/import for external hydrology tools
│   ├── jordsmidr-tectonics/    # (future) plates and orogenies
│   ├── jordsmidr-climate/      # (future) climate and biomes
│   └── jordsmidr-cli/          # `jordsmidr` binary
├── app/                        # Tauri application
│   ├── src-tauri/              # Rust side: commands that call the crates
│   └── ui/                     # interface (HTML/CSS/JS)
├── lab/                        # Python lab (outside the product)
├── examples/                   # sample worlds and heightmaps
└── docs/
```

### Dependency rules

```
            jordsmidr-core
           ▲      ▲       ▲
           │      │       │
   orography  hydrobridge  tectonics  …   (tools)
           ▲      ▲       ▲
           └──────┼───────┘
              cli / app                    (composition)
```

- Tools depend on `jordsmidr-core` and on external crates. **Never** on each other.
- `jordsmidr-cli` and `app/src-tauri` are the only layers that know about several tools and compose them.
- `lab/` is nobody's dependency. It reads and writes the same file formats, but the product does not depend on it.

### Internal structure of a tool

Each tool crate separates:
1. **Pure algorithm**: functions over in-memory arrays and structures, with no I/O. This is where the shape, range and determinism tests live.
2. **Project adapter**: reads the input layers, calls the algorithm, writes the output layers with metadata and provenance.
3. **Parameters**: a `serde` struct matching the tool's section in `world.toml`, with documented defaults.

That way each algorithm can be used both inside a project and standalone (input file → output file).

## World project

```
my-world/
├── world.toml                  # manifest
├── calendars/
│   └── <calendar>.toml
├── layers/
│   ├── <layer>.tif             # float32 raster
│   ├── <layer>.geojson         # vector
│   └── <layer>.layer.json      # metadata for each layer
├── entities/
│   └── <type>/<slug>.md        # one entity per file
├── exports/                    # packages generated for external tools (not in git)
└── .jordsmidr/                 # rebuildable cache and index (not in git)
    └── index.sqlite
```

### Manifest (`world.toml`)

```toml
schema_version = 1
name = "My World"
seed = 42

[grid]
kind = "flat"            # "flat" or "equirectangular"
width = 4096             # cells
height = 4096
cell_size_m = 250.0      # "flat" only
# planet_radius_m = 6.371e6   # "equirectangular" only

[[detail_areas]]         # optional, zero or more
id = "kell-city"
origin_m = [512000.0, 230000.0]   # bottom-left corner, in world coordinates
width = 4000
height = 3000
cell_size_m = 2.0

[elevation]
sea_level_m = 0.0

[time]
seconds_per_day = 86400  # length of a day in the world
default_calendar = "reckoning-of-kings"

[tools.orography]
# tool parameters (see docs/modules/orography.md)
```

## Pillar 1: space

### Grid

The core defines an **abstract grid** that converts between world coordinates and cells and knows how to compute distances and areas. There are two implementations:

| Kind | World coordinates | Use |
|---|---|---|
| `flat` | meters (x east, y north, origin at the bottom-left corner, as in QGIS) | regional worlds; implemented first |
| `equirectangular` | longitude/latitude in degrees | whole planets; implemented together with tectonics |

Raster rows start at the top (north). That inversion relative to the y axis is hidden inside the grid: tools and entities only deal with world coordinates.

### Resolution: base grid and detail areas

The world can be precise down to the building level, but that works differently for each kind of data:

- **Vectors and entities** use `f64` world coordinates, with no grid. A house can be a point or polygon with centimeter precision anywhere.
- **Rasters** cannot have that resolution across the whole world (a 4,000 km continent at 10 m per cell would need hundreds of GB per layer). So a project has:
  - a **base grid**, covering the whole world at a moderate resolution;
  - zero or more **detail areas**, higher-resolution rectangles (for example, a city at 2 m per cell), declared in the manifest.

Everything lives in the **same project** and the same coordinate system. Each raster layer declares which grid it belongs to (`"grid": "base"` or the detail area's `id`). Tools work on one grid at a time.

### Zoom generalization

The viewer abstracts the world according to zoom, as any map does:
- each entity has a **minimum scale** (`min_scale`) from which it appears: a kingdom at any zoom, a city from a certain level, a house only up close;
- a city appears as a point when zoomed out, and as districts and buildings when zoomed in;
- rasters automatically use the base grid or a detail area, depending on zoom.

External hydrology tools work on a plane. In a spherical world, export always produces projected flat crops.

### Raster layers

- Format: single-band **float32 TIFF**, read and written with the `tiff` crate.
- Elevations and depths in **meters**, signed (negative bathymetry).
- Masks in float32 from 0 to 1. Categorical layers as integers with a class table in the metadata.
- `nodata` declared in the metadata when applicable.

### Vector layers

- Format: **GeoJSON**, with coordinates in the grid's world coordinate system (meters or degrees), never pixels. That way vector layers survive resolution changes.

### Layer metadata (`<layer>.layer.json`)

```json
{
  "schema_version": 1,
  "name": "orography",
  "kind": "height",
  "dtype": "float32",
  "unit": "m",
  "nodata": null,
  "grid": "base",
  "provenance": {
    "tool": "jordsmidr-orography",
    "tool_version": "0.1.0",
    "seed": 42,
    "params": { "ridge_octaves": 8 },
    "inputs": [
      { "layer": "sketch", "sha256": "…" },
      { "layer": "mountain_mask", "sha256": "…" }
    ]
  }
}
```

`kind` can be `height`, `mask`, `scalar`, `categorical` or `vector`. The origin can be a tool, manual painting (`"tool": "manual"`) or an import (`"tool": "import"`, naming the external tool).

Provenance makes it possible to detect **stale** layers: if an input's hash no longer matches the current layer, the output probably needs to be regenerated. This is **only a warning** (in `status` and in the interface): nothing is blocked or regenerated automatically, and tools always run on the current inputs, working normally even with stale layers.

## Pillar 2: time

### Internal scale

All dates are stored on a single scale: **integer seconds (`i64`) since the world epoch**, which can be negative. The epoch is an arbitrary point chosen by the user. An `i64` in seconds covers hundreds of billions of years.

The length of a day is configurable (`seconds_per_day` in the manifest), since a fantasy world may have a day other than 24 hours.

Historical dates are often imprecise, so a date also stores its precision:

```toml
date = { t = 9467280000, precision = "year" }     # "around the year 300"
```

Precisions: `hour`, `day_part` (quarter-day blocks: night, morning, afternoon, evening), `day`, `month`, `year`, `decade`, `century`, `era`, `unknown`.

Validity intervals (`valid_from`, `valid_to`) use the same format, and either end can be open.

### Calendars

A world can have **several simultaneous calendars**. Each one is a conversion to and from the internal scale, defined in `calendars/<name>.toml`: days per week, months and their lengths, leap year rule, eras and the point on the internal scale that corresponds to the start of the calendar. The interface shows any date in any calendar.

## Pillar 3: entities

### Entity file

Each entity is a **Markdown file with frontmatter**, one file per entity, in `entities/<type>/<slug>.md`:

```markdown
---
schema_version: 1
id: 6f1c2a9e-3b7d-4c1e-9a52-8d0f4e7b1c33
type: character
name: Halvard Ironside
visibility: public          # public | gm | private
valid_from: { t: 8485344000, precision: year }
valid_to:   { t: 10500192000, precision: year }
location: { entity: 1a7e… }    # or world coordinates
min_scale: 4                   # zoom level from which it appears
relations:
  - { type: member_of, target: 0b44…, valid_from: { t: 9521280000, precision: year } }
  - { type: born_in,   target: 1a7e… }
---

Free text written by the author.
```

- **`id` is the identity**: a stable UUID. All links use the `id`, so renaming the file or the entity breaks nothing.
- **Relations** are stored on the source entity and can have a validity interval. Inverse relations are derived by the index, not duplicated in files.
- **`visibility`** allows exporting versions for players without the game master's content.
- **Entity types** and their fields are defined by schemas in the core, with free extra fields for the user.

This example predates the conceptual model in [`concepts/01-world-entity-identity.md`](concepts/01-world-entity-identity.md) (name lists, temporal properties, aliases, spaces) and will be revised once the core concepts are complete.

### Political geography

Borders are not drawn per kingdom and per date. They are **derived** (ADR-0011):

1. **Territorial units**: the author divides the map once into small, stable units (provinces, counties, valleys), stored as polygons.
2. **Control history**: each unit has a list of "who controls it, from when to when".
3. **Derived borders**: a polity's border on a given date is the union of the units it controls on that date.
4. **Events**: an event (a treaty, a conquest) can record unit transfers, so political history grows out of events.
5. **Exceptions**: disputed zones, nomadic territories and vague frontiers can have hand-drawn geometry with a validity interval.

Settlements are entities with a founding and an abandonment, a **size class** that varies by period and, optionally, **versions of the urban footprint** drawn at key moments. Between two versions the most recent one applies, with no interpolation.

The author records only what matters to them. Periods without information stay blank. The details are left to the political geography milestone.

### Index

`.jordsmidr/index.sqlite` is a **cache rebuildable** from the files: text search, inverse relations, queries by region and by time interval. It is never the source of truth and stays out of git. If deleted, it is recreated.

## Sharing

The sharing model is **folder sync and git**. Real-time collaboration is out of scope. For this to work well:
- one file per entity, never huge files;
- stable IDs;
- deterministic text writing;
- cache and exports out of version control;
- large rasters in Git LFS when the world lives in a repository.

Planned ways to share: synced folder, git repository, `.zip` world package and read-only publishing (static site filtered by visibility).

## Application (Tauri)

- In Tauri, the window is drawn with HTML, CSS and JavaScript by a component of the operating system itself. The application runs offline, with no browser and no server. This allows using existing libraries for maps (MapLibre, Leaflet), timelines and graphs.
- The Rust side (`app/src-tauri`) exposes commands that call the crates directly, with no helper process.
- The interface shows the map (raster and vector layers), the timeline, the entity editor and the relation graph.
- Heavy operations (generating terrain, for example) run in the background with progress and cancellation.
- The interface language is `en-US` by default, with `pt-BR` as the second locale.
- The interface framework (plain JS or a framework with a build step, such as Svelte or React) will be decided in the application milestone and recorded in an ADR.

## CLI

Every tool is reachable from the command line, which allows automation and testing without the interface:

```bash
jordsmidr new <folder>                     # create a project
jordsmidr layer import <file> --as sketch
jordsmidr orography run                    # generate the terrain layer
jordsmidr hydro export --tool gaea
jordsmidr hydro import <file> --as rivers
jordsmidr status                           # stale layers, validation
jordsmidr index rebuild
```

## Python lab (`lab/`)

- Notebooks and scripts for prototyping and tuning algorithms (noise, erosion, tectonics) with fast iteration.
- Reads and writes the same formats (float32 TIFF + `.layer.json`), so prototype output can be compared with the Rust crate's.
- An algorithm validated in the lab is ported to Rust with the same parameter names.
- May use numpy, numba, scipy and anything useful. Nothing in the product depends on it.

## Testing

- **Unit** (`cargo test`): every generation function has shape, value range and determinism tests with the same seed.
- **Contract**: each tool reads and writes layers that are valid according to the schema.
- **Integration**: a minimal pipeline on a small project in `examples/`.
- **Round trip**: reading and writing entities and manifests without changing bytes.
- CI on GitHub Actions: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test`.
