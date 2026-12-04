# ADR-0013: American English as the primary language

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

The maintainer's native language is Brazilian Portuguese, and the project's first documents were written in it. The project is meant to be used and possibly contributed to by people anywhere, and its code, ecosystem and tooling are in English.

## Decision

- The project's primary language is **American English**: all documentation, code, identifiers, comments, commit messages and the application's default interface language (`en-US`).
- **Brazilian Portuguese** (`pt-BR`) is the second interface locale.
- No documentation is maintained in Portuguese.

## Consequences

- Existing documentation was translated to English.
- The application must support localization from its first milestone (M3), with `en-US` as the reference locale and `pt-BR` as the first translation.
- User-facing strings never live hard-coded in code; they go through the localization system.

## Alternatives considered

- **Portuguese as the primary language**: limits the audience and clashes with the language of code and tooling.
- **Bilingual documentation**: doubles the maintenance cost and the two versions drift apart.
