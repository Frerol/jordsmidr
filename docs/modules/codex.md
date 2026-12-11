# Module sketch: codex

- **Status:** Decided
- **Date:** 2026-12-10 (proposed 2026-12-06)

An intermediate sketch of the codex: the author-written entities (characters, cultures, species, religions, languages, organizations, artifacts…) and how they connect. It closes the list of base types left open in topic 1.1 and answers the open question on religion and myth from topic 1.5.

The codex is mostly **core**, not a tool: entity types, relations and their checks live in `jordsmidr-core`, and the application provides the editor. Tools may later read codex entities (a name generator reading a language's phonology, ADR-0009).

## Decisions

### 1. Final list of base types

Base types are the types whose meaning the core and the tools know (topic 1.1). Everything else is a **user type** extending one of them ("Duchy" extends `polity`, "Dragon" extends `species`).

| Group | Base type | What it is | Defined in |
|---|---|---|---|
| **Places** | `place` | Any location without a more specific type (a crossroads, a battlefield, a ruin) | 1.1 |
| | `geographic_feature` | A natural feature with a `class` field (river, lake, mountain range, peak, island, sea, forest, desert…) | 1.1, physical geography |
| | `settlement` | A city, town, village, camp, with size class per period | 1.1, ADR-0011 |
| | `structure` | A building or construction with a `class` field (castle, temple, bridge, wall, mine, road) | **new** |
| | `territorial_unit` | A stable political subdivision (ADR-0011) | 1.1 |
| | `passage` | A connection between two locations, usually in different spaces | 1.2 |
| | `route` | A named way used for a purpose, with a `class` field (trade, pilgrimage, migration, shipping, military) | **new** |
| **Physical world** | `celestial_body`, `star_system` | Stars, planets, moons; star systems | 1.7 |
| | `tectonic_plate` | A plate with geometry and lineage | physical geography |
| **Beings** | `character` | An individual: person, animal, spirit, deity, monster with a name | 1.1 |
| | `species` | A kind of being, biologically: peoples, creatures, plants | **new** |
| **Groups** | `polity` | A political entity that controls territory (kingdom, empire, city-state, tribe) | 1.1 |
| | `organization` | Any other group: order, guild, church, company, army, family house | 1.1 |
| | `culture` | A people's shared way of life: customs, values, aesthetics | **new** |
| **Belief and knowledge** | `religion` | A system of belief and practice | **new** |
| | `language` | A language or dialect | **new** |
| | `source` | A chronicle, inscription, song, oral tradition, letter, myth | 1.5 |
| **Things** | `artifact` | A specific, unique object (a named sword, a crown, a book as an object) | **new** |
| | `object_kind` | A kind of made or harvested thing (longsword, wine, silk cloth, waybread), of which artifacts are instances | **new** |
| | `material` | A substance with a `class` field (mineral, metal, gem, plant, animal, magical) | **new** |
| | `disease` | An affliction with a `class` field (disease, curse, blight) | **new** |
| **Time** | `event`, `period`, `narrative` | Events, historical periods, campaigns and stories | 1.3, 1.4 |
| | `observance` | A recurring day or season with a `class` field (festival, holy day, fast, civic holiday, remembrance) | **new** |
| **Anything else** | `concept` | Anything without a better type: a magic system, a technology, a law, an idea | **new** |

Notes:
- `concept` is the generic starting point required by permissive authoring ("start generic, refine later"): an author can create anything as a concept and change its type later.
- **There is no `faction` type.** A group that controls territory is a polity; any other group is an organization. A rebel faction becomes a polity when it holds land, through succession or a type change.
- **Species and culture are separate.** A species is biology ("elves"); a culture is a way of life ("the forest elves of Orm") linked to its species by `of_species`. Peoples and ethnic groups are cultures.
- **Individual creatures are characters**, whatever their species.
- **Deities are characters** (proposal 3): a god that acts in the world is an individual. Whether it exists is its reality status (topic 1.5), not its type.
- **A church is an organization**; the **religion** is the belief system. A religion can have several churches, and a church can change religion.
- **Dynasties and noble houses** are organizations (user type "House"); kinship itself is expressed by family relations between characters.
- **Roads and routes are separate.** A road is physical infrastructure (a `structure` of class `road`); a route is a use of ways over time ("the Salt Road, active from 300 to 650"). A route's geometry is either drawn or derived from an ordered list of segments (roads, sea lanes, passages), so it survives the replacement of a road.
- **Observances** are observed by cultures, religions, polities and organizations (`observes`, temporal) and fall on dates given by a **recurrence rule** in a calendar: for now a fixed calendar date or an intercalary day; rules tied to astronomy ("the first full moon after the equinox") come with the orrery. A specific celebration ("the Harvest Festival of 812") is an event linked by `occurrence_of`.
- **Diseases** affect species (`affects`) and carry optional transmission, lethality and symptoms. An outbreak is an event linked by `outbreak_of` ("the Plague of 812" is an event; the plague itself is a disease).
- **Materials, object kinds and artifacts are separate.** A material is a substance (iron, silk, salt); an object kind is a kind of made or harvested thing (longsword, wine), as a species is a kind of being; an artifact is a unique object ("Halvard's sword", `instance_of` longsword, `made_of` star iron). Object kinds let settlements produce and routes carry goods, not only raw materials.
- **Materials** are used by artifacts (`made_of`), produced by settlements and territorial units (`produces`, temporal) and found in places (`found_in`); their presence on the map is drawn deposits or derived from those relations.
- Artifacts and structures have a temporal **`condition`** field (`intact`, `damaged`, `broken`, `ruined`; proposal 5).
- Kinds of `geographic_feature`, `structure`, `route`, `material`, `disease` and `observance` use a `class` field, as celestial bodies do, so that reclassifying is a field change.

### 2. Relation base types introduced by the codex

| Area | Relations |
|---|---|
| Family | `parent_of` (inverse `child_of`) with `kind` (biological by default, adoptive, foster, step); `spouse_of` (symmetric, temporal) with `kind` (marriage by default, betrothal, concubinage, union), with no limit on simultaneous spouses; `sibling_of` (symmetric) with `kind` (`full`, `half`, `unspecified` by default) and an optional `through` (the shared parent, when known) |
| Membership and office | `member_of` (temporal, with an optional rank); `holds_office` (temporal): a title as text plus a reference to the polity or organization ("King" of Hald from 812 to 840), with `head: true` marking the office that leads it |
| Species and culture | `of_species` (several allowed, for hybrids), `of_culture` (temporal, several allowed; also for settlements, territorial units and polities, with `share`, proposal 4) |
| Language | `speaks` (with fluency for characters: native, fluent, partial; with `share` and `official` for places and polities, proposal 4), `dialect_of`, `written_in` (a language written in a script, temporal); language families through lineage (`split_from`) |
| Religion | `practices` (a culture, settlement, polity or character practices a religion, temporal), `venerates` (see proposal 3) |
| Things | `owns` (temporal), `created_by`, `made_of` (an artifact or object kind made of a material), `instance_of` (an artifact is an instance of an object kind) |
| Origin | `originates_from` (a species, culture, material or artifact from a place) |
| Observances | `observes` (a culture, religion, polity or organization observes an observance, temporal), `occurrence_of` (an event is one occurrence of an observance) |
| Diseases | `affects` (a disease affects a species), `outbreak_of` (an event is an outbreak of a disease), `suffers_from` (a character suffers from a disease, temporal) |
| Materials and goods | `produces` (a settlement or territorial unit produces a material or object kind, temporal), `found_in` (a material occurs in a place, temporal) |
| Routes | `connects` (a route connects settlements and places, in order, temporal), `carries` (a route carries a material or object kind, temporal), `operates` (an organization operates a route, temporal) |
| Generic | `related_to` (already in topic 1.4) |

Family rules:
- **Siblings are derived** from shared parents: both parents shared and known gives full siblings; one shared parent and the others known and different gives half siblings through the shared one; one shared parent with an unknown parent on either side gives siblings of unspecified kind; shared adoptive or foster parents give adoptive or foster siblings. Grandparents and cousins are derived the same way, and step-siblings come from `spouse_of` combined with `parent_of`.
- **A stored `sibling_of`** covers siblings whose parents are unknown ("half siblings; nobody knows through whom") without inventing placeholder parents. When the derived kind is incomplete, the stored one completes it; when they contradict each other, a content check produces a note.

Leadership and possession:
- **There is no `leads` relation.** Who led a group at a given date comes from the office marked `head: true`, so there is a single source of truth.
- **There is no `wields` relation.** Who carries an artifact is its location by reference (topic 1.2: "the sword is with Halvard from 812 to 830"), which differs from ownership (the sword belongs to the crown).

Derived presence (topic 1.2) gives cultures, religions, languages and species an area on the map from these relations: "practiced in these territorial units" draws the area of a religion without anyone drawing it. Species can also have a drawn **range**.

### 3. Religion and myth (answer to the open question of topic 1.5)

The model needs no new mechanism; it combines claims, sources, reality status and lineage.

- **Veneration is a relation, not a type.** `venerates` links a religion, culture, organization or character to any entity, with a **role** and a validity interval. Roles come from a fixed list (deity, saint, spirit, ancestor, hero, demon) plus `other` with free text. A god is a character, but a religion can just as well venerate the sun (a celestial body), a river (a geographic feature), an emperor (a character) or an abstraction (a concept); fishermen can venerate a reef without any formal religion, and a character can have a personal devotion.
- **Pantheons** are, by default, the set of entities a religion venerates, grouped by role. A pantheon that needs a name and a history of its own ("the Aesir", at war with the Vanir) is an organization of the built-in user type "Pantheon", and its gods are members through `member_of` (temporal, with rank), so a god can join, fall or be cast out.
- **Syncretism** is a **belief**: "religion X holds that Thor and Taranis are the same god" is a **claim** (topic 1.5) of a `same_as` relation, attributed to the religion, with a validity interval. Canon can say they are distinct, or the author can leave it undecided. `same_as` never merges data: merging (topic 1.1) is an authoring operation, while `same_as` is a statement made inside the world.
- **Schisms, heresies and reforms** are **lineage** (topic 1.1): a heresy `split_from` its parent religion; a syncretic religion is `formed_from` two others; a reform `succeeds` the old faith. The same applies to churches.
- **A myth is a source**, not a narrative: a narrative is an author's tool (a campaign, a story, a what-if scenario with divergences from canon), while a myth exists inside the world and is told by someone. Its **content** is a set of claims and legendary events attributed to it, its **holders** are the cultures and religions that tell it, and its **versions** are sources linked by `version_of` ("the northern version of the flood myth"). A built-in user type "Myth" extends `source`.
- **Creation myths and canonical history** coexist through reality status:
  - if the author decides the myth is **false** or symbolic, its events are **legendary**, and `mythologizes` can link them to what really happened;
  - if the myth is **true** (the gods really shaped the world), its events are **canonical** and placed on the timeline like any other, even before the epoch (negative dates);
  - if the author has **not decided**, the events are **undecided canon**, a legitimate state for a world's deepest mystery.
- **Divine realms** are spaces, usually free (topic 1.2), connected by passages; **holy days** are observances of class `holy day` (proposal 1); **sacred texts** are sources.

### 4. Species, culture and language

- **Species** carry optional biological facts that other parts of the system can use: habitat, a drawn or derived **range**, an **age of adulthood** and a **lifespan**, which feeds an age check.
  - Lifespan is a duration stored as written (ADR-0017); the unit `year` means the world's **absolute year** (topic 1.3). It has a **typical range** ("70 to 90 years") and an optional **maximum** ("120 years"), or the value `unbounded` for species that do not die of old age.
  - The check compares a character's **lived time** (topic 1.3), not calendar time, with the maximum: a 300-year-old human produces a note; a 300-year-old elf does not; going past the typical range is only unusual and produces nothing. For hybrids, the largest maximum among their species applies.
- **Cultures** are **belief holders** (topic 1.5) and carry customs, values, naming conventions (plain text until a name generator uses them, ADR-0009) and preferred calendars.
- **Presence of cultures and languages.** `of_culture` and `speaks` also link settlements, territorial units and polities (temporal: "Kell was of Hald culture until 700, then of Orm culture"), with an optional `share`: `majority` or `minority`. No percentages, to avoid false precision. A city where five languages are spoken has five `speaks` relations, one of them `majority`; two simultaneous majorities produce a note. On polities and territorial units, `speaks` also takes `official: true`, independent of share (an official language may be spoken only by the elite). These relations give cultures and languages a derived presence on the map (topic 1.2), as `practices` does for religions.
- **Languages** carry their family (lineage) and, optionally, phonology and naming rules, kept as plain fields until a name generator uses them (ADR-0009). Entity **names** (topic 1.1) already record their language or culture, so an entity's name in each language is available wherever it appears.
- **Scripts** are entities of the built-in user type "Script", which extends `concept`: a script has its own origin, inventor and history, and several languages can share it. A language links to its scripts with `written_in` (temporal, since a language can change scripts). Authors who do not care about scripts simply never create one.

### 5. Characters and artifacts

**Characters** use what already exists: existence (birth, death), location over time (topic 1.2, section 5), ages computed with uncertainty (topic 1.3), lived time in other spaces. Alive or dead and the age are always computed, and a cause of death is an event. The codex adds family, office and species relations, and **built-in fields, all optional**, in groups that stay folded until used (complexity on demand); a new character shows only name, species and dates.

| Group | Fields | What the system does with them |
|---|---|---|
| **Identity** | gender | Filters; generated text and gendered interface languages (pt-BR) |
| **Physical** | height and weight (quantities, ADR-0017); traits such as hair, eyes and skin as temporal tags; distinguishing marks as a temporal list ("scar on the left cheek, from 812") | Filters; a check against the species' typical height range, when the species has one |
| **Social** | occupation and social class, both temporal | Filters, timeline; titles come from `holds_office` |
| **Health** | temporal conditions, and `suffers_from` a disease | "Who had the plague in 812?"; blindness, curses |
| **Abilities** | skills and powers as tags or links to concepts (a magic system) | Filters |
| **Personality** | traits as tags; goals, fears and values as text | Simple filters; the rest is prose |

Prose stays in the body, with sections suggested by the type's template ("Appearance", "Personality", "History").

**Gender** is a choice from a list defined by the character's **species**: by default `male` and `female`; a species can define its own list, each gender with a name and a description (three or more genders, or none). A character without a species uses the default list; a hybrid chooses from the union of its species' lists. Gender is temporal when the author wants it (species that change gender over a lifetime, magic, transition). A value outside the list (after a species change, for example) produces a note; "not given" is always valid. Gender is a field of characters only; cultures do not add genders.

**Artifacts** behave like characters in space and time: they move, change owner (`owns`, temporal), are created and destroyed (existence). An artifact that is lost has location precision `unknown`.
- **Sentient artifacts** stay artifacts, with `sentient: true`. The character relations that make sense for them (`speaks`, `member_of`, `of_culture`, event participation, holding beliefs) also accept sentient artifacts. Ownership (`owns`) never targets characters.
- **Breaking and reforging** keep a single entity: the temporal `condition` field (`intact`, `damaged`, `broken`, `ruined`) records the broken state for as long as it lasts, even millennia, while ownership, location and relations go on; the name is temporal (topic 1.1); the breaking and the reforging are events the artifact takes part in. Lineage is only for an object that becomes **something else** (a sword melted down into a crown: the crown is `formed_from` the sword, which ends). Structures use the same `condition` field (a castle `ruined` from 950 on is still the same castle).
- **Kinds of objects** ("longsword", "elven cloak") are not artifacts but `object_kind` entities (proposal 1), linked by `instance_of`.

### 6. User types and fields

- **User entity types** are defined per world in `types/<name>.toml`: name, parent type, extra fields and a **body template** (suggested headings for a new entity of that type: "Appearance", "History", "Customs"). Templates only suggest structure and are never enforced; built-in base types ship with sensible templates.
- **Inheritance.** A user type extends a base type or another user type, and inherits its fields ("Duchy", "County" and "Barony" extend "Fief", which extends `polity`). Tools only see the base type at the end of the chain (topic 1.1). Chains deeper than four levels produce a note; a cycle, possible only through edits made outside the program, leaves the types involved unresolved, treated as their base type, with a note.
- **User relation types** (topic 1.4) are defined in `types/relations/<name>.toml` in the same format: source and target types, symmetry, temporal flag, display names in both directions and fields.
- **Field kinds:** text, number, quantity with unit (ADR-0017), date (topic 1.3), entity reference (restricted to a base type), choice from a list, flag and tags. Any field can be **temporal** and any field can be **multiple** (a list of values: distinguishing marks).
- **Built-in user types** ("Myth", "Pantheon", "Script", "House") are presets (ADR-0019): copied into `types/` when a world is created, then the author's to edit, rename or delete. Nothing in the core depends on them.
- **Changing a type never deletes data** (ADR-0014):
  - removing a field keeps its values in the entities, shown and editable as "fields outside the type", listed as work in progress, not as issues;
  - renaming a field is an explicit, undoable operation that rewrites the entities;
  - changing a field's kind converts what it can; values that cannot be converted stay as written and produce a note.

### 7. Mentions and links in text

Writing in the body is free Markdown. A **mention** is a link to another entity inside that text.
- **A mention stores the entity's id** (structural guarantee), never only its name, so renaming or duplicate names never break it (topic 1.1).
- **Label.** By default a mention shows the entity's **current name**; since the file must stay readable outside the program, the program rewrites that text when the entity is renamed (deterministic writing). A mention can also carry the **author's own label** ("the old king" pointing to Halvard), which is never changed automatically.
- **A mention is not a relation.** It creates no typed relation; the index records "mentioned in" for backlinks, shown on the mentioned entity's page. The author can turn a mention into a relation later ("start generic, refine later").
- **Writing a mention.** Autocompletion lists every matching entity with its type and dates, which settles ambiguous names (two Halvards). An unknown name offers "create stub" as one of the completion items, with no dialog and no interruption (permissive authoring, principle 4; calm interface).
- **Deleted entities.** A mention of an entity in the trash shows a discreet "in trash" mark, and restoring the entity restores the link. After permanent deletion the mention becomes a broken link, which produces a note; its label stays in the text.
- **Syntax** is decided in the architecture revision, with three criteria: it stores the id, it reads well in the raw file, and it works as a link in Obsidian (ADR-0003). One candidate: a short id suffix in file names (`halvard--3f9a2c.md`) with Obsidian's native links (`[[halvard--3f9a2c|Halvard]]`), so Obsidian navigates them and the program resolves them by id even when the rest of the file name is stale.

### 8. Secrets inside a page

Visibility (public, game master, private; topic 1.1) applied to whole entities. Game masters also need secrets inside a public page ("the innkeeper is friendly." followed by a game-master paragraph: "he spies for the Empire."), and a secret must not leak through anything else.

- **Visibility blocks.** An entity's body can contain blocks, at paragraph level, marked in the Markdown with a visibility level. There are no inline secrets: a secret in the middle of a sentence can be rewritten as its own paragraph. The syntax is decided in the architecture revision; Obsidian callouts (`> [!gm]`) are the candidate, since they render as highlighted boxes outside the program.
- **Blocks only restrict.** A block's effective visibility is the most restrictive of its own and its page's. A block less restrictive than its page has no effect and produces a note.
- **Visibility below the entity.** Individual relations, claims and field values also carry a visibility ("occupation: spy" for the game master only, "occupation: innkeeper" public). A relation touching an entity is never more visible than that entity: a relation to a game-master entity is game-master only, automatically.
- **Mentions of hidden entities.** In a filtered view or export, a mention of an entity the audience cannot see becomes plain text. Since the label itself can give a secret away ("the Shadow Council"), a content check produces a note when visible text mentions a less visible entity.
- **Visibility is a filter, not security.** World files are plain text: anyone with the folder reads everything. Visibility controls exports and the "view as" modes of the application; to keep something from players, share an export, never the world folder.
- Author notes (topic 1.5) remain different: they are outside the world, not hidden parts of it. Drafts stay out of views and exports regardless of visibility.

## Core needs found

To be included in the architecture revision:
1. The base type list of proposal 1, with schemas, `class` fields and templates; `condition` on artifacts and structures.
2. Codex relation base types of proposal 2, with siblings derived from `parent_of` and stored `sibling_of` reconciled by a check; `venerates` with roles; `same_as` usable in claims; `version_of` between sources; `instance_of`, `written_in`, `suffers_from`.
3. Built-in user type presets: "Myth", "Pantheon", "Script", "House".
4. Species lifespan (typical range, maximum, `unbounded`) feeding an age check on lived time; species gender lists; optional species height range.
5. Character built-in field groups (identity, physical, social, health, abilities, personality), all optional and folded by default.
6. User entity and relation type definitions in `types/*.toml` and `types/relations/*.toml` with inheritance, typed fields (temporal, multiple), body templates, and type changes that never delete data (ADR-0026).
7. Mention links by id, with automatic or author labels, backlinks, stub creation from unknown mentions, Obsidian-compatible syntax (ADR-0028).
8. Visibility blocks in bodies and visibility on relations, claims and field values, honored by views and exports (ADR-0027).
