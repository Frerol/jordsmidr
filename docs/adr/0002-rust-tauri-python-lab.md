# ADR-0002: Rust core, Tauri desktop, Python as a lab

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

The product is a desktop application for other users, with heavy numerical processing (noise, erosion, tectonics) and a rich interface (editable map, timeline, relation graph). The original design assumed Python with numpy and numba.

## Decision

- **Rust** for the core, the tools and the CLI, in a Cargo workspace.
- **Tauri** for the desktop application: an interface built on web technologies, drawn locally by the operating system's webview, calling the Rust crates directly.
- **Python** only as a lab (`lab/`) for prototyping and tuning algorithms, outside the shipped product.

## Consequences

- Distribution as a single binary, without bundling a Python runtime with numpy and numba.
- The interface calls the core with no helper process or communication protocol.
- Strong types in the data contracts (`serde`), checked by the compiler.
- Native performance; parallelism with `rayon`.
- Slower algorithm iteration in Rust, offset by the Python lab.
- A smaller scientific ecosystem than Python's: some routines will be written by hand.
- The maintainer needs to learn Rust.

## Alternatives considered

- **Tauri + Python as a helper process**: three languages, and the problem of bundling Python remains. Rejected.
- **Electron + Python**: the same problems, with a heavier installer.
- **Python + PySide6 (Qt)**: a single language, but map and timeline interfaces are harder to build and packaging is still problematic.
- **Pure Rust interface (egui, Iced, Slint)**: a single language, but the interactive map, timeline and text editor would have to be built almost from scratch.
