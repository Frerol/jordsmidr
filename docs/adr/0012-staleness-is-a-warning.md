# ADR-0012: Stale layers only produce warnings

- **Status:** Accepted (presentation refined by ADR-0015: stale data is work in progress, not an issue)
- **Date:** 2026-12-04

## Context

Each generated layer stores the hashes of its input layers in its provenance. When an input changes, the generated layer may be stale. We had to decide whether the system regenerates layers automatically, blocks their use or only warns.

## Decision

Stale layers produce **only a warning** (in `jordsmidr status` and in the interface). Nothing is blocked or regenerated automatically. Tools always run on the current inputs and work normally even with inconsistencies.

## Consequences

- The user stays in control of when to redo heavy operations.
- There is no need to maintain a dependency graph between tools or automatic re-execution.
- It is possible to work with inconsistent combinations of layers; the interface must make that visible.

## Alternatives considered

- **Build system** with automatic re-execution of dependencies: heavier, and takes control away from the user.
- **Blocking** tools with stale inputs: gets in the way of experimentation.
