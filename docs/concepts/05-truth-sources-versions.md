# 1.5 Truth, sources and versions

- **Status:** Decided
- **Date:** 2026-12-04

In worldbuilding, the history told inside the world is often not the history that happened, sources contradict each other, and the author may not have decided certain things yet. This topic separates what is true in the world from what is believed, and defines drafts and alternative versions.

All rules below follow the [permissive authoring](README.md#permissive-authoring) principle.

## 1. Canon and claims

- **Canon** is what actually happened in the world: the author's truth. Everything recorded so far (properties, relations, events) is canon by default.
- A **claim** is a statement attributed to someone inside the world, which may agree or disagree with canon: "according to the Chronicle of Hald, Aldric was poisoned", while in canon he died of natural causes.

A claim can assert an alternative value for anything: an event's date, a relation ("Halvard was Aldric's son"), a cause, an entity's existence.

### Undecided canon
Canon can stay **undecided**: the author records several claims and has not chosen which one is true, or decides never to choose. This serves mysteries, secrets to be revealed in a campaign, or ideas still taking shape.

## 2. Sources and attribution

- **Source** is a base entity type: a chronicle, an inscription, a song, an oral tradition, a letter. It can have an author (a character), a writing date, a language and an optional reliability (section 7).
- A claim can be attributed to **a source or any entity that can hold beliefs**: a character, a culture, an organization, a polity, a religion.
- A claim can also be **unattributed** ("it is said that…"). This is a legitimate way to record a rumor and produces no warning.

This makes it possible to ask "what do the dwarves believe about the War of Orm?" or "where does the Chronicle of Hald contradict canon?".

## 3. Reality status

Every entity has a **reality status**:
- **canonical**: it actually exists in the world (the default);
- **legendary**: it exists only in someone's claims; canon does not confirm it;
- **undecided**: the author has not decided yet.

The timeline and the map can show canon only, or include legendary and undecided content, with filters and a distinct visual representation for each status.

### Real figures with legends
Reality status applies **per entity**, while claims apply **per statement**. That allows mixing real and legendary material around the same figure:

- **Halvard is canonical**: he existed, and his true history is recorded normally.
- **Legends about him are claims** attributed to whoever tells them: "according to the Saga of Halvard, he was three meters tall" (a claim about a property); "according to the northern bards, he was the son of a god" (a claim about a relation).
- **Invented episodes are legendary events** in which the canonical Halvard participates: "Halvard slays the dragon of Orm" is an event with status *legendary*. With the canon-only filter, the event disappears and Halvard remains.
- **Linking a legend to the fact behind it**: a `mythologizes` relation links a legendary entity or event to the canonical one it distorts ("the slaying of the dragon of Orm mythologizes the end of the Plague of 812, which Halvard helped contain"). It also works the other way, for a legendary figure inspired by several real people.

An entity's page can then show side by side "what actually happened" and "what is told".

## 4. Author notes

**Author notes** are content **outside the world**: reminders ("revise this date"), rationale ("inspired by the siege of Constantinople"), real-world references, loose ideas. They can be attached to any entity, property, relation or claim.

They differ from `private` visibility:
- `private` is content **of the world** that only the author sees (a plot secret);
- an author note is **not part of the world**.

Author notes never appear in player exports or in queries about the world.

## 5. Narrative divergences

A narrative (topic 1.3) can have **divergences**: replacements of canonical facts that apply **only within it**. In a campaign, the players killed the king in 810; in canon, he still dies in 820.

- When the narrative is active, views show the world with its divergences applied.
- A divergence can be **promoted to canon** when the author decides that what happened in the narrative becomes the world's truth.
- The system lists each narrative's divergences.

## 6. Drafts and alternative worlds

- A **draft** is a state of any entity, relation, value or claim, independent of visibility. Drafts do not count yet: they stay out of the map, the timeline, exports and world queries unless the author asks to see them.
- **Limited variations** ("what if the Empire had won the war?") use narrative divergences: the author creates a narrative for the scenario.
- **Whole alternative worlds** use a copy of the world folder or a git branch. The model has **no** branching system of its own.

Edit history and undo are covered by ADR-0014 and by git.

## 7. Reliability

Sources and claims can have an optional **reliability**: a simple scale (high, medium, low, unknown) plus free text ("written by the victor; inflates the enemy's numbers"). It is information for the author and for filters only. The system does not compute a "probable truth" from it.

## Religion and myth

Decided in the [codex sketch](../modules/codex.md#3-religion-and-myth-answer-to-the-open-question-of-topic-15), with no new mechanism:
- **Veneration is a relation**: `venerates` links a religion, culture, organization or character to any entity (a god who is a character, the sun, a river, an emperor), with a role (deity, saint, spirit, ancestor, hero, demon or other) and a validity interval. Whether a deity exists is its reality status.
- **Pantheons** are what a religion venerates, grouped by role; a named pantheon with its own history is an organization of the built-in user type "Pantheon".
- **Syncretism** is a claim of `same_as` attributed to a religion; `same_as` never merges data.
- **Schisms, heresies and reforms** are lineage: `split_from`, `formed_from`, `succeeds`.
- **A myth is a source** (built-in user type "Myth"), not a narrative: its content is claims and legendary events, its holders are the cultures and religions that tell it, and its versions are linked by `version_of`.
- **Creation myths and canonical history** coexist through reality status: legendary events linked by `mythologizes` when the myth is false, canonical events (possibly before the epoch) when it is true, undecided canon when the author has not chosen.
- Divine realms are spaces, usually free; sacred texts are sources; holy days and festivals are **observances**, falling on dates given by a recurrence rule in a calendar.

## Impact on the architecture

To be revised at the end of the core topics:
- Claim records: target (entity, property, relation, existence), asserted value, optional attribution, optional reliability, its own identifier.
- `source` base type; any entity can be a claim holder.
- Reality status on every entity; `mythologizes` relation type; `venerates`, `same_as` and `version_of` (codex sketch).
- Author notes attachable to any element, excluded from world queries and exports.
- Narrative divergences applied on top of canon when a narrative is active; promote-to-canon operation.
- Draft state on any element, excluded from views by default.
