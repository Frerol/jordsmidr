# ADR-0006: Internal rasters as float32 TIFF

- **Status:** Accepted (amended by ADR-0021: direction, orientation and categorical kinds)
- **Date:** 2026-12-04

## Context

Raster layers need floating-point precision, a sign (bathymetry) and readability outside the program, without heavy dependencies in a desktop application.

## Decision

- Internal rasters as **single-band float32 TIFF**, read and written with the `tiff` crate.
- Metadata (kind, unit, grid, provenance) in a `.layer.json` file alongside.
- **16-bit PNG/RAW** only for export to external tools.
- **GeoTIFF** as an optional export for QGIS, in a future version.

## Consequences

- No GDAL dependency in the product.
- The files open in common scientific and image tools and in the Python lab (`tifffile`).
- Very large worlds may require a chunked format (such as Zarr) in the future; that would be a new ADR.

## Alternatives considered

- **16-bit PNG**: integer, loses precision and sign.
- **NPY**: unreadable outside Python.
- **GeoTIFF through GDAL**: georeferenced, but heavy to package.
- **Zarr**: great for huge worlds, less interoperable. Kept as a future option.
