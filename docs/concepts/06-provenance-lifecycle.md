# 1.6 Provenance and data lifecycle

- **Status:** Decided
- **Date:** 2026-12-04

This topic defines where each piece of data comes from and what happens to it over time: editing, regeneration, import, export, format changes, validation and edits made outside the program.

All rules below follow the [permissive authoring](README.md#permissive-authoring) and [calm interface](README.md#calm-interface) principles.

## 1. Provenance

Any entity, geometry or value can have **provenance**, one of:
- **manual**: written or drawn by the author;
- **generated**: produced by a tool (tool, version, parameters, seed, inputs);
- **imported**: brought from another program (program, source file, external identifier);
- **derived**: computed from other data (which data and how), such as a river traced from a layer.

Rules:
- **Manual is the default and is not recorded**, to keep files clean. Provenance is recorded only when the origin is something other than the author.
- **No creation or modification timestamps in files**: they would change on every save and pollute diffs. History comes from git and the application's undo history.

Layers already record provenance in their metadata (ARCHITECTURE.md).

## 2. Manual edits on generated data

### Layers
**Generated layers are never edited in place.** Every manual edit on a generated layer goes to a **manual patch** (the patch concept from topic 1.2, storing a difference). When the tool runs again, the layer is replaced and the patch keeps applying on top. Manual touch-ups survive regeneration with no questions asked.

### Entities and geometries
A generated, imported or derived element that the author edits is marked as **edited**. When regenerating, re-deriving or re-importing, the system never silently overwrites it: for each edited element, it asks whether to keep the edit, replace it, or show the difference to decide.

## 3. Import

- **Importers are tools** like any other: each one converts external data (World Anvil, Obsidian, spreadsheets, QGIS layers, map generators) into project entities and layers.
- Every imported item keeps its **external identifier**. **Re-importing updates** existing items instead of duplicating them, respecting manual edits (section 2).
- Import shows a **preview** before writing, and the author can bring everything in as **drafts** (topic 1.5) to review at leisure.
- Import is one-way, with no continuous synchronization with the source program.
- Which importers come first is a roadmap decision.

## 4. Export

Exports (a package for Wilbur, a player version, a static site, GeoJSON for QGIS) are **derived products**:
- they are never a source of truth and can be rebuilt at any time;
- they stay out of git;
- they record their provenance: which state of the world, which filters, which narrative and date.

## 5. Format migration

- Every file has a `schema_version`.
- When opening an older project, the program **offers** a migration and **never migrates silently**. It makes a backup copy first.
- Migration is deterministic and records what changed. In a git project, the diff shows everything.
- A program **older** than the project opens it **read-only**, with a notice, instead of risking damage to the data.

## 6. Validation and project health

### Issue categories
- **Data at risk**: unreadable files, git merge conflicts, pending migrations.
- **Broken references**: to deleted or nonexistent entities, broken anchors.
- **Content checks**: contradictions, cardinality, intervals outside existence, sub-events outside their parent, ordering conflicts.
- **Unresolved values**: values that cannot be computed.

### Work in progress
Stubs, drafts and stale layers or geometries are **normal states of a world under construction**, not problems. They appear in a separate **work in progress** list and never count as issues.

### Accepted issues
The author can mark an issue as **intentional** ("yes, these two dates contradict each other on purpose: it's a mystery"). It stops showing in the default view but remains available under its own filter.

### Health overview
A neutral overview shows counts per category, so the author has a sense of the world's state when they choose to look.

How all of this is presented follows the calm interface principle: issues are pulled by the user, never pushed.

## 7. Edits made outside the program

A world is a folder: the author can edit entities in Obsidian or a text editor, and git can merge changes from two people.

- The program **detects external changes** and updates the index.
- **Unknown fields are preserved**: if the author or another program adds a field Jordsmidr does not know, it stays in the file after saving. Nothing is discarded.
- A file that cannot be read (broken syntax, git conflict markers) is **never deleted or overwritten**. It shows as an unreadable file, pointing to the line of the problem, until fixed.
- Git merge conflicts are detected and presented as such.

## Impact on the architecture

To be revised at the end of the module sketches:
- Provenance records on entities, geometries and values (absent means manual); no timestamps in files.
- Manual patch layers created automatically when editing a generated layer.
- "Edited" flag on generated, imported and derived elements; keep/replace/compare on regeneration.
- Importer tools with external identifiers, preview and draft import.
- Export provenance.
- Migration framework with backups; read-only mode for newer projects.
- Issue categories, work-in-progress list, accepted issues, health overview.
- File watcher, preservation of unknown fields, tolerant reading of broken files.
