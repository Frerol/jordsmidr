# ADR-0007: Sharing through folder sync and git

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

Users may want to share a world or edit it as a group. Real-time collaboration requires a server, accounts and special data structures (CRDTs), a cost out of proportion with the project's current stage.

## Decision

Sharing is designed for **folder sync** (Dropbox, Drive, Syncthing) and **git**. Real-time collaboration is out of scope. `.zip` world packages and read-only publishing filtered by visibility are also planned.

Rules that follow from this:
- one file per entity;
- stable IDs (UUIDs);
- deterministic text writing;
- cache, index and exports out of version control;
- a `visibility` field on every entity from the start.

## Consequences

- No server and no accounts.
- Simultaneous edits to the same file produce conflicts that the user resolves, as in any synced folder.
- The application may later offer simple versioning and sync buttons on top of git.

## Alternatives considered

- **Multi-user service with real-time collaboration**: rejected because of the cost.
