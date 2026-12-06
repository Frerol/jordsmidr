# ADR-0015: Calm interface: issues are pulled, never pushed

- **Status:** Accepted
- **Date:** 2026-12-04

## Context

ADR-0014 introduced an issues panel with severities "error, warning, info". The maintainer considers the ubiquity of notifications in modern software a source of anxiety and wants this part of Jordsmidr to be as friendly and uncluttered as possible. A world under construction is permanently "incomplete", so an alarm-driven interface would nag constantly.

## Decision

- **No notifications**: no pop-ups, toasts, sounds or flashing counters. Issues are pulled by the user, never pushed.
- **Neutral language and severities**: **review**, **suggestion** and **note** replace "error, warning, info" for content checks. This amends ADR-0014.
- **Context over alarms**: issues show as discreet marks where they belong (on the affected entity's page), not as global alerts.
- **Never interrupt writing**: checks run in the background and do not surface while the author types.
- **Work in progress is not an issue**: stubs, drafts and stale data are listed separately and never counted as problems.
- **User control**: each category can be turned off; accepted issues leave the default view.
- **Single exception, data at risk**: unreadable files, git conflicts and pending migrations are reported once, clearly, without blocking the screen.

## Consequences

- The application has no notification system at all; any future feature that seems to need one must justify an exception in a new ADR.
- Issue presentation must be designed together with each view (entity page, map, timeline), not as a global layer.
- Validation results must carry enough context (affected element, location in the file) to be shown in place.

## Alternatives considered

- **Conventional notifications and error badges**: familiar, but generate constant pressure in a creative tool where incompleteness is the normal state.
- **No issue reporting**: calm, but leaves the author without help.
