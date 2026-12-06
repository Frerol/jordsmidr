# ADR-0014: Permissive authoring: nothing blocks editing

- **Status:** Accepted (severity levels amended by ADR-0015; author locks added by ADR-0016)
- **Date:** 2026-12-04

## Context

The conceptual model defines many consistency rules: intervals within an entity's existence, relation cardinality, sub-events within their parent, ordering without contradictions, anchors without cycles. Authors, however, build a world gradually, thinking of characteristics and relations a little at a time. If those rules were enforced by refusing edits, the program would become hard to use exactly when the author is creating.

## Decision

- **Nothing blocks editing.** Saving is never refused because content is incomplete, contradictory or breaks a rule.
- Rules are split into:
  - **structural guarantees**, ensured by the system itself (unique generated identifiers, alias resolution, valid files), which never fail because of an author's action;
  - **content checks**, which produce warnings in an issues panel with a severity (error, warning, info; renamed review, suggestion and note by ADR-0015).
- Values that cannot be computed (an anchor cycle, for example) are shown as **unresolved**; everything else keeps working.
- Creating an entity requires only a type and a name.
- Generic forms (`related_to` relations, generic types, stubs created from text mentions) can be refined later.
- Restructuring operations (change type, promote relation to entity, merge, split, anchor, unanchor) are first-class, and every edit can be undone.
- The interface shows simple fields first and advanced ones on demand.

## Consequences

- The data model must tolerate inconsistent states: every computation (dates, borders, ages) must handle missing, contradictory or unresolved inputs gracefully.
- Validation is a separate, always-available process that reports issues; it is never a gate on writes.
- Tests must cover inconsistent projects, not only valid ones.
- The application needs an undo history and an issues panel from its first milestones with entities.

## Alternatives considered

- **Strict validation on save**: guarantees consistency, but blocks the gradual creative process.
- **No validation at all**: maximally permissive, but leaves the author without help to find problems.
