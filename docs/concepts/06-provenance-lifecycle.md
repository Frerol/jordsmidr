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

**Exception: cheap computed values.** Values that are cheap to compute from other data (a planet's gravity, an orbital period) are not persisted at all, so they carry no provenance: files keep only their inputs and the author's overrides (topic 1.7, ADR-0018). Provenance applies to persisted data, such as layers and derived geometries.

## 2. Manual edits on generated data

### Layers
**Generated layers are never edited in place.** Every manual edit on a generated layer goes to a **manual patch** (the patch concept from topic 1.2, storing a difference). When the tool runs again, the layer is replaced and the patch keeps applying on top. Manual touch-ups survive regeneration with no questions asked.

How tool outputs relate to layer roles (replacing a tool's own output, offering a switch when a different layer is produced for a bound role, updating a re-imported layer) is defined in topic 1.2, section 11, and ADR-0020. Locked layers are never replaced.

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

## 8. Author locks

Some values have consequences far beyond the element that holds them. The author can protect any value against accidental change with a **lock**.

### Far-reaching values
The system marks certain values as **far-reaching**, because changing them affects the whole world:
- the main space's reference astronomy and the absolute units (topic 1.3), including the inputs of a linked celestial body that feed them (topic 1.7);
- the world epoch;
- the definition of a calendar (changing it changes the absolute moment of every date written in it);
- the dimensions and cell size of a grid;
- the layer bound to a role (topic 1.2, section 11; ADR-0020), since everything that reads the role depends on it.

When the author edits an **unlocked** far-reaching value, the field shows an in-context explanation of the consequences ("this changes the length of the absolute day; dates in 3 calendars will move"), with a shortcut to lock it. No dialog, no confirmation, no notification.

### Locks
- A lock is set **by the author**, on any value, on a whole entity, on a calendar, or on a world or space setting. Far-reaching values are suggested candidates, but nothing is locked by default.
- A locked value is **read-only in the application** until the author unlocks it. Unlocking is a single deliberate action in place, and locking and unlocking can be undone like any edit.
- **Tools never overwrite locked data.** Regeneration, re-derivation and re-import skip locked elements and list them in the run summary.
- Locking a **computed** value (topic 1.7) pins it: its current value becomes an override.
- Locks are stored in the files (as a sorted list of locked fields, or a flag for the whole element), so they travel with the world through sync and git.
- A lock is **a protection against accidents, not access control**. Anyone can edit the files outside the program. If a locked value changes outside the program, the change is kept and a note on the element says so.

Locks are consistent with permissive authoring: the system itself still never refuses an edit; only the author restricts their own data, and only the author lifts that restriction (ADR-0016).

## Impact on the architecture

To be revised at the end of the module sketches:
- Far-reaching value marks, in-context consequence explanations, author locks stored in files, tools skipping locked data.
- Provenance records on entities, geometries and values (absent means manual); no timestamps in files.
- Manual patch layers created automatically when editing a generated layer.
- "Edited" flag on generated, imported and derived elements; keep/replace/compare on regeneration.
- Importer tools with external identifiers, preview and draft import.
- Export provenance.
- Migration framework with backups; read-only mode for newer projects.
- Issue categories, work-in-progress list, accepted issues, health overview.
- File watcher, preservation of unknown fields, tolerant reading of broken files.
