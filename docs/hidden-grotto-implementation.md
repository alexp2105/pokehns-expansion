# Hidden Grotto System — Implementation Specification

Target: Pokémon Heart & Soul 2.0.6
Working branch: `custom/hidden-grotto-system`
Base commit: `167aa6d537b109bb229c231ddce4616974c4da71`

## Design goals

Implement interactable, fixed grotto locations across Johto. Each grotto offers a one-time or refreshed encounter with a curated Pokémon that is either rare/exclusive or a familiar species supplied with a deliberately competitive build. Grotto encounters are separate from ordinary grass/water encounters.

### Progression bands

| Progression | Suggested level range | Approximate spacing |
|---|---:|---|
| Early Johto | 5–12 | Every 1–2 routes |
| Early-mid Johto | 10–20 | About every 2 routes |
| Mid Johto | 18–30 | Every 2–3 routes |
| Late Johto | 30–45 | Every 3–4 routes |
| Post-game | 40–60+ | Special locations |

The grotto distribution should be denser early so players can raise first-stage Pokémon through the main story.

## Encounter build rules

Every grotto encounter is generated from a build definition rather than the ordinary wild encounter generator:

- Six 31 IVs.
- Legal EV total no greater than 510 (normally 252 / 252 / 4 = 508).
- A nature and ability selected for the intended role.
- Four legal moves, including compatible egg/TM moves where supported by the game's learnset data.
- A held item only where supported and suitable for the encounter's stage and role.
- A persistent grotto-origin marker, implemented using a save-safe mechanism.
- Evolution must preserve EVs. Branching evolutions need distinct build profiles or an in-game reconfiguration mechanism.

The game source must be treated as authoritative for species, abilities, moves, items, and evolution legality. Do not add unsupported species or assume all modern items/moves are present.

## Candidate distribution (to validate against source data)

| Area / route cluster | Level band | Encounter role |
|---|---:|---|
| Route 29 / Route 30 | 5–12 | Early-stage setup and utility Pokémon |
| Route 31 / Dark Cave entrance | 8–14 | Early-stage defensive / support options |
| Route 32 / Union Cave | 10–18 | Early-mid physical and special options |
| Route 33 / Slowpoke Well area | 12–20 | Early-mid rare species |
| Route 34 / Ilex Forest | 15–22 | Grass / bug / support lines |
| Route 35 / National Park | 18–25 | Speed / utility lines |
| Route 36 / Route 37 | 20–28 | Mid-game mixed pool |
| Route 38 / Route 39 | 22–30 | Mid-game mixed pool |
| Route 42 / Mt. Mortar | 28–36 | Stronger evolved lines / rare species |
| Route 43 / Lake of Rage | 30–40 | Late-game offensive and defensive options |
| Route 44 / Ice Path approach | 34–42 | Late-game pool |
| Route 45 / Dark Cave lower access | 38–45 | Late-game pool |
| Post-game caves / remote areas | 40–60+ | High-tier and special encounters |

Exact map placements and species remain subject to map layout, progression flags, and game data validation.

## Technical findings from source audit

1. The project is a pokeemerald-expansion-derived decompilation and uses JSON map definitions plus `scripts.inc` map scripts.
2. Johto route maps such as `Route29_hns` and `Route30_hns` already contain object events and script entry points, so grotto interactions can be integrated at the map/script layer.
3. Ordinary wild encounters are driven by `src/data/wild_encounters.json`, compiled into `data/wild_encounters.h`, and handled by `src/wild_encounter.c`.
4. `include/wild_encounter.h` defines `WILD_AREA_HIDDEN`, but the inspected wild generation switch routes `WILD_AREA_HIDDEN` through the default no-index path. It should not be assumed to provide a ready-made Hidden Grotto encounter mechanic.
5. A dedicated grotto encounter path is therefore preferred over trying to repurpose the normal hidden encounter area. It should explicitly create a Pokémon, apply the curated build, start the wild battle, and record whether the grotto has been claimed/refreshed.

## Implementation sequence

1. Add a dedicated grotto data table and stable grotto identifiers.
2. Add a grotto interaction script/native entry point that validates the grotto, progression, and refresh state.
3. Add curated Pokémon generation that applies IVs, EVs, nature, ability, moves, item, and origin marker before battle.
4. Add map object events / interaction points at validated locations, without replacing existing NPCs, items, or access paths.
5. Add save flags or a compact save structure for one-time/refresh state. Avoid repurposing unrelated flags.
6. Add tests for build legality, save persistence, encounter repeat prevention/refresh, evolution EV retention, and successful ROM compilation.
7. Build and test the ROM before distributing a patch or binary.

## Current status

This document records the agreed design and confirmed source architecture. It is not itself a playable implementation and does not claim that a modified ROM has been built. Code changes should only be considered complete after the build and emulator tests pass.
