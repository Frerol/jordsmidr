# ADR-0027: Visibility blocks and visibility below the entity

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

Visibility (public, game master, private; topic 1.1) applied to whole entities. Game masters also need secrets inside a public page: the innkeeper is public, but the fact that he spies for the Empire is not. Hiding a paragraph is not enough, because the same secret can leak through a relation ("member of the Imperial spies"), a claim or a field value ("occupation: spy").

## Decision

- An entity's body can contain **visibility blocks**, at paragraph level, each with a visibility level. There are no inline secrets. The syntax is decided in the architecture revision; Obsidian callouts are the candidate.
- **Blocks only restrict**: a block's effective visibility is the most restrictive of its own and its page's. A block less restrictive than its page has no effect and produces a note.
- Individual **relations, claims and field values** also carry a visibility. A relation is never more visible than the entities it touches: a relation to a game-master entity is game-master only, automatically.
- In filtered views and exports, a mention of an entity the audience cannot see becomes plain text, and a content check produces a note when visible text mentions a less visible entity.
- Visibility is a **filter for views and exports, not security**: world files are plain text, and anyone with the world folder reads everything.

## Consequences

- Every filtered view and export applies visibility to blocks, relations, claims and field values, not only to whole entities.
- Relation and claim records, and temporal field values, gain an optional visibility.
- The Markdown parser recognizes visibility blocks and keeps them byte-exact on round trips.
- Documentation and the export interface state that sharing the world folder shares everything.

## Alternatives considered

- **Whole-entity visibility only**: simple, but forces authors to split one character into a public and a secret entity.
- **Inline secrets inside sentences**: more flexible, but has no Obsidian equivalent and is easier to get wrong; a secret can almost always be its own paragraph.
- **Encrypting secret content**: real protection, but heavy, hostile to git diffs and to reading the world without the program.
