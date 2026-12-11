# ADR-0026: User types defined in TOML, with inheritance, and type changes that never delete data

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

Authors extend the base types with their own (topic 1.1: "Duchy" extends `polity`) and define their own relation types (topic 1.4: "vassal of", "rival of"). Neither topic said where these definitions live, which field kinds they offer, or what happens to existing entities when a definition changes. The codex sketch (`docs/modules/codex.md`, proposal 6) also introduced user types that ship with the program ("Myth", "Pantheon", "Script", "House").

## Decision

- **User entity types** are defined per world in `types/<name>.toml`: name, parent type, extra fields and a body template (suggested headings, never enforced).
- **User relation types** are defined in `types/relations/<name>.toml` in the same format: source and target types, symmetry, temporal flag, display names in both directions and fields.
- A user type extends a base type **or another user type** and inherits its fields. Tools only see the base type at the end of the chain. Chains deeper than four levels produce a note; a cycle (possible only through edits made outside the program) leaves the types involved unresolved, treated as their base type, with a note.
- **Field kinds:** text, number, quantity with unit (ADR-0017), date (ADR-0024), entity reference restricted to a base type, choice from a list, flag and tags. Any field can be **temporal** and any field can be **multiple**.
- **Built-in user types are presets** (ADR-0019): copied into `types/` when a world is created, then editable, renamable and deletable. Nothing in the core depends on them.
- **Changing a type never deletes data** (ADR-0014): values of a removed field stay in the entities as "fields outside the type", listed as work in progress; renaming a field is an explicit, undoable operation that rewrites the entities; changing a field's kind converts what it can and leaves the rest as written, with a note.
- Type files are written deterministically (sorted keys, fixed formatting) and carry a `schema_version`.

## Consequences

- The core needs a type registry that loads `types/`, resolves inheritance chains and validates entities against the effective field list, reporting mismatches as checks, never as errors.
- The entity editor builds its forms from the resolved type, including fields outside the type.
- The world creation flow copies the built-in type presets.
- Type definitions are versioned in git with the rest of the world.

## Alternatives considered

- **User types in `world.toml`**: one file to read, but it grows quickly and makes merges of concurrent type edits harder.
- **No inheritance**: simpler, but feudal and similar worlds would repeat the same fields across many types.
- **Built-in user types fixed in the program**: always available, but not editable, which contradicts the presets model and gives the core types it does not need.
- **Deleting values when a field is removed**: keeps entities tidy, but loses the author's data on a casual edit.
