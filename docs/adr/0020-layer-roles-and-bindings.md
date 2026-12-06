# ADR-0020: Layer roles and per-space bindings

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Tools exchange data only through layers (ADR-0001). A world often has several candidate layers for the same purpose: the terrain produced by orography, the eroded terrain returned by Wilbur, a hand-painted one. If tools referred to layers by name, switching the active terrain would mean renaming files or editing every tool's configuration.

## Decision

- A layer can fill a semantic **role** (`terrain`, `mountain_mask`, `river_mask`, `insolation`, `cave_floor`…). Each role declares the layer kind it expects.
- Each space has **role bindings** that say which layer fills each role. Tools read and write by role.
- Writing outputs:
  - running a tool **again on its own output layer** replaces that layer in place; manual patches keep applying and the binding does not change;
  - producing a **different** layer for a role that is already bound (an import from Wilbur while the terrain comes from orography) writes a new layer and offers the switch in context, never rebinding on its own;
  - a tool producing a layer for an **unbound** role binds it;
  - **re-importing** the same package updates the layer created by the previous import;
  - **locked** layers are never replaced (ADR-0016).
- Changing a binding is a far-reaching value (ADR-0016).
- Binding a layer of an unexpected kind produces a note, not a refusal (ADR-0014).
- Authors can define their own roles; tools only use the built-in ones.
- Provenance records, for each input, **the role and the concrete layer read**, with its hash. An output is stale when an input's hash changed **or** the role is now bound to another layer.
- Bindings may later gain validity intervals, for paleogeography.

## Consequences

- `world.toml` gains a bindings table per space.
- Tool documentation lists inputs and outputs by role.
- The interface shows, for each role, the bound layer and the alternatives.
- Switching terrain makes everything that depends on it stale, which is only a warning (ADR-0012).

## Alternatives considered

- **Fixed layer names per tool**: simple, but forces renaming files to switch sources.
- **Per-tool input configuration**: flexible, but scatters the same choice ("which terrain?") across every tool.
