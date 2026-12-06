# ADR-0009: Name and text generation deferred

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

Worldbuilding tools often offer generators for names, stories and mythologies. Jordsmidr's initial focus is giving the user control over their own world: the lore is written by them, and the suite organizes, relates and locates that content.

## Decision

Name and text generation is **not ruled out**, but it is outside the initial scope. When it comes, it will be a tool like the others: it reads project data (for example, cultures and phonologies defined by the user) and writes suggestions, without changing what the user wrote.

## Consequences

- The core does not need to plan for text generation now.
- The entity model should allow storing definitions used by generators (such as a culture's phonology) as ordinary fields in the future.
