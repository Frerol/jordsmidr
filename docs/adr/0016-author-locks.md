# ADR-0016: Author locks and far-reaching values

- **Status:** Accepted
- **Date:** 2026-12-06

## Context

Some values have consequences across the whole world. The clearest case appeared with celestial bodies (topic 1.7): when the main space is linked to a body, that body's rotation and orbit define the absolute units, so a casual edit to a planet's rotation period changes the conversion of every recorded date. Calendar definitions, the world epoch and grid dimensions are in the same situation. Permissive authoring (ADR-0014) forbids the system from refusing edits, but the maintainer wants authors to be able to protect such values from accidental change.

## Decision

- The system marks certain values as **far-reaching**: the main space's reference astronomy and absolute units (including the linked body inputs that feed them), the world epoch, calendar definitions, grid dimensions and cell size, and layer role bindings (ADR-0020).
- Editing an unlocked far-reaching value shows an **in-context explanation** of its consequences, with a shortcut to lock it. No dialogs, confirmations or notifications (ADR-0015).
- The author can **lock** any value, entity, calendar, or world or space setting. A locked element is read-only in the application until the author unlocks it, in place, with a single action. Locking and unlocking are undoable edits.
- Nothing is locked by default.
- **Tools never overwrite locked data**: regeneration, re-derivation and re-import skip locked elements and list them in the run summary.
- Locking a computed value pins its current value as an override (ADR-0018).
- Locks are stored in the project files, deterministically (sorted list of locked fields, or a flag for the whole element).
- Locks are protection against accidents, **not access control**. Changes made outside the program to locked values are kept and reported as a note on the element.

This amends ADR-0014: the system still never refuses an edit on its own; a lock is a restriction the author places on their own data and can always lift.

## Consequences

- Schemas need a way to mark fields as far-reaching, and each far-reaching field needs a consequence explanation the interface can show.
- Files gain an optional lock record per element.
- Every tool that writes data must check locks before writing and report what it skipped.
- The file watcher compares external changes against locks to produce the note.

## Alternatives considered

- **Confirmation dialog on far-reaching edits**: conflicts with the calm interface and trains authors to click "OK" without reading.
- **System-imposed locks on far-reaching values**: safer, but contradicts permissive authoring and frustrates authors who are still shaping the world.
- **Warnings only, no locks**: calm, but offers no protection for values the author has deliberately settled.
