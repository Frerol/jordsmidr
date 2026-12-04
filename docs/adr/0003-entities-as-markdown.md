# ADR-0003: Entities as Markdown with frontmatter + SQLite index

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

Characters, events, factions and places are written by the author and need to be searched, related and filtered by place and time. The world also needs to be versionable and shareable.

## Decision

- Each entity is **one Markdown file** with YAML frontmatter (`id`, `type`, names, `visibility`, dates, location, relations) and free text in the body.
- The files are the **source of truth**.
- A **SQLite index** in `.jordsmidr/index.sqlite` is a rebuildable cache for search, inverse relations and spatial and temporal queries. It stays out of git.

## Consequences

- The world is readable without the program and compatible with Markdown editors and Obsidian.
- Git diffs are clear, and conflicts are confined to one entity.
- The program has to detect changes made outside it and update the index.
- Consistency (broken links, duplicate IDs) is checked by validation, not guaranteed by a database.

## Alternatives considered

- **SQLite as the source of truth**: simpler queries and consistency, but the world becomes locked into the program and git diffs are unreadable.
