# ADR-0028: Mentions in text store entity ids

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

Entity bodies are free Markdown (ADR-0003), and authors link to other entities while writing. Names are not unique and change over time (topic 1.1), so a link by name breaks on renames and is ambiguous between two entities with the same name. The world must also stay usable in Obsidian.

## Decision

- A **mention** stores the mentioned entity's **id** (structural guarantee).
- By default a mention shows the entity's **current name**, and the program rewrites that text in the file when the entity is renamed. A mention can instead carry the **author's own label**, which is never changed automatically.
- A mention is **not a relation**: the index records it for backlinks ("mentioned in"), and the author can turn it into a typed relation later.
- An unknown name offers stub creation from autocompletion, without dialogs; ambiguous names are settled in autocompletion by type and dates.
- A mention of an entity in the trash shows a discreet mark; after permanent deletion it becomes a broken link with a note, and its label stays in the text.
- The syntax is decided in the architecture revision, with three criteria: it stores the id, it reads well in the raw file, and it works as a link in Obsidian. Candidate: a short id suffix in file names with Obsidian's native links.

## Consequences

- Renaming an entity rewrites the automatic labels of every mention, deterministically, as one undoable edit.
- The index keeps a mention table for backlinks and broken-link checks.
- File naming may change to include an id suffix, depending on the chosen syntax.

## Alternatives considered

- **Links by name**: readable and native to Obsidian, but break on renames and are ambiguous.
- **Mentions as relations**: richer data, but every passing mention would clutter the relation graph with untyped links.
- **Labels always automatic**: consistent, but prevents prose such as "the old king" linking to Halvard.
