# RPG Toolkit

Vocabulary for a web app where a private table plays tabletop RPG campaigns together: persistent campaign data, live table essentials, and configurable rulesets.

## Language

**Campanha**:
A persistent play continuity for one table across many meetings — sheets, maps, and progress that survive between sessions.
_Avoid_: Game, world, save

**Sessão**:
One live play meeting within a Campanha, when the table is actively connected.
_Avoid_: Match, room (unless meaning the join URL)

**Mesa**:
The group of people playing together (DM + players) in a Campanha.
_Avoid_: Party (party is in-world characters), group (too vague)

**DM**:
The person who runs the Sessão — controls the shared map, media display, and can hide dice rolls.
_Avoid_: GM (unless the Sistema uses that term in UI copy), narrator

**Jogador**:
A person at the Mesa who is not the DM for that Sessão.
_Avoid_: User (prefer Conta for login identity), player-character

**Conta**:
A login identity that lets a person join the VPS-hosted app.
_Avoid_: Profile, user account (as the everyday word)

**Sistema**:
A configurable ruleset definition the app can load (stats, sheet structure, dice conventions) — first preconfigured target is D&D 5e.
_Avoid_: Game system, rules engine (implementation), module

**Builder de Sistema**:
The data-oriented way to define or adapt a Sistema (fields, resources, simple formulas) without writing code.
_Avoid_: rules editor, script engine, sheet designer (alone)

**Ficha**:
A character sheet built inside the app under a Sistema, belonging to play in a Campanha. Not part of the live-sync essentials (map, media, dice).
_Avoid_: Character (the in-world being), sheet template (that's Sistema)

**Mapa de grid**:
The shared interactive battle/position map: a grid plus position tokens. First-cut scope excludes fog of war and heavy drawing tools.
_Avoid_: Board, VTT (product category), map (alone — ambiguous with wayfinder maps)

**Token**:
A piece on the Mapa de grid that marks a position (usually a creature or object).
_Avoid_: Marker, pawn, sprite

**Exibição do DM**:
The shared surface where the DM shows images (and similar media) to the Mesa during a Sessão.
_Avoid_: Gallery, handout board, screen share

**Rolagem**:
A dice roll in the shared table log — visible to everyone by default; the DM may hide a roll.
_Avoid_: Check, throw
