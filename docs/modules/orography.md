# Tool: orography

Crate: `jordsmidr-orography`. The first tool to be implemented.

## Goal

Turn a rough hand-drawn heightmap into terrain with minimally realistic mountains (ridges, peaks, plausible slopes), ready to be sent to an external hydrology tool. Extreme realism is not a goal.

## Inputs and outputs

Inputs and outputs are **roles** (topic 1.2, section 11; ADR-0020), resolved through the space's bindings. The default layer names are only what the tool writes when it creates a layer.

| Role | Direction | Kind | Required | Default layer written |
|---|---|---|---|---|
| `terrain_sketch` | input | `height` (m) | yes | — |
| `mountain_mask` | input | `mask` (0–1) | no; derived from elevation if unbound | `mountain_mask_derived` (only when derived) |
| `terrain` | output | `height` (m) | — | `orography` |

Running orography again replaces its own `orography` layer (manual patches keep applying). If `terrain` is bound to another layer (an eroded terrain imported from Wilbur, for example), the new output is written and the switch is only offered (ADR-0020).

The sketch usually comes from a grayscale PNG imported with `jordsmidr layer import`, which converts it to meters from a given range (for example, black = −4000 m, white = 3000 m).

In the future, the mountain mask may come from the tectonics tool, together with ridge orientation and the age of each orogeny (including painted relict orogenies), which orography will use to orient ridges and soften old ranges (M7). Orography does not depend on tectonics: it only reads the layer, wherever it comes from.

## Algorithm

1. **Resample** the `sketch` to the grid resolution (bicubic interpolation).
2. **Get the mountain mask**: use `mountain_mask` or derive it from an elevation threshold, with a smooth transition (smoothstep) to avoid hard edges.
3. **Generate ridged multifractal noise**: several octaves of `1 - |noise|`, with a gain that dampens high octaves in low areas. This is what forms ridges and peaks.
4. **Blend**: `h = base + mask * amplitude * ridged`.
5. **Thermal erosion**: N iterations in which material slides to neighbors when the slope exceeds the angle of repose (talus). Smooths impossible slopes.
6. **Light hydraulic erosion (optional)**: a few droplets, just to carve gullies. This is not the world's hydrology.
7. **Write** the `orography` layer with metadata and provenance.

Steps 3, 5 and 6 are the heaviest and should be parallelized (for example, with `rayon`).

## Parameters (`[tools.orography]` in `world.toml`)

```toml
[tools.orography]
mountain_threshold_m = 800.0   # elevation above which terrain becomes mountain (without a mask)
mask_transition_m = 300.0      # width of the mask's smooth transition
ridge_octaves = 8
ridge_amplitude_m = 2500.0     # maximum height added by ridges
ridge_wavelength_m = 40000.0   # wavelength of the coarsest octave
thermal_iterations = 50
talus_angle_deg = 35.0         # angle of repose
hydraulic_droplets = 0         # 0 disables light hydraulic erosion
```

The seed comes from the manifest's `seed`, combined with the tool name and the space (and the grid, for detail areas), so different tools, spaces and grids don't share the same random sequence. The surface and an underground level never get correlated noise.

The defaults will be tuned in the lab (`lab/`) before the Rust implementation.

## Underground spaces

- **Status:** Proposed; the algorithm is to be prototyped in the lab.

Orography also works on spaces stacked below a host (topic 1.2, section 9), producing the cave floor and ceiling of an underground realm.

| Role | Direction | Kind | Required |
|---|---|---|---|
| `cave_floor_sketch` | input | `height` (m) | yes |
| `cave_mask` | input | `mask` (0–1) | yes: where there is open space |
| `cave_height` | input | `height` (m) | no; constant `cave_height_m` if unbound |
| host space's `terrain` | input (read-only) | `height` (m) | no; used only for the check against the surface |
| `cave_floor` | output | `height` (m) | — |
| `cave_ceiling` | output | `height` (m) | — |

Outline:
1. Detail the floor sketch with the same ridged noise, at a smaller amplitude and wavelength (rubble, ledges).
2. Build the ceiling as floor plus cave height, with its own noise, inverted (hanging formations).
3. Keep the ceiling at least `min_cave_height_m` above the floor inside the mask, by raising the ceiling.
4. Fade floor and ceiling together at the mask edges, so caverns close smoothly into rock.
5. Report, as notes, places where the ceiling rises above the host's terrain (possible openings).

```toml
[tools.orography.underground]
cave_height_m = 80.0
min_cave_height_m = 3.0
floor_amplitude_m = 40.0
ceiling_amplitude_m = 30.0
wavelength_m = 2000.0
```

Open questions for the full design: how caverns connect into tunnel networks, whether thermal erosion applies to cave floors, and how the cave mask can be drafted (painted by hand, or generated from a few seed shapes).

## Minimum tests

- The output has the grid's shape and contains no NaN.
- Outside the mask, the terrain differs from the `sketch` only by erosion.
- The same input with the same seed produces exactly the same output; different seeds produce different outputs.
- Thermal erosion leaves no slopes above the angle of repose (within a tolerance).
- Underground: inside the cave mask, the ceiling is at least `min_cave_height_m` above the floor; outside it, floor and ceiling meet.
