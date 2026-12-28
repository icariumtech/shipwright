# Plan

Written 2026-12-27, from a discussion on 2026-12-16. Sections marked **Proposed** are Claude's suggestions and have not been agreed.

## Goal (agreed)

- A set of skills for generating ships and ship deckplans with Claude.
- They live in their own repo, independent of JANUS.
- They fix the known problem: deckplans Claude generates today are very basic and the layout doesn't make sense.
- They try hull generation again, now that Blender is available.

Editing ships that already exist in JANUS is **not** part of this repo. That is `/janus-edit-ship`, janus-console Phase 46.

## Why the deckplans come out badly

- Rooms are placed in one pass, without working out what the ship has to do.
- Corridors aren't planned, so rooms don't connect sensibly.
- Nothing checks the plan against the hull or the decks above and below.
- Claude never looks at the result, so it can't critique it.

A better prompt won't fix this; a better process should.

## Design process (proposed)

1. **Brief:** purpose, crew size, size class, tech level.
2. **Program:** list of spaces, rough areas, and which must or mustn't be adjacent (reactor away from crew quarters, airlock near cargo).
3. **Envelope:** hull shape, and the deck outline at each deck height.
4. **Circulation first:** main corridor, stairs and lifts aligned across decks, airlocks.
5. **Rooms:** fill the zones that leaves.
6. **Validate with a script:** every room reachable, doors on corridors, nothing outside the hull, vertical shafts aligned, sensible sizes.
7. **Render and critique:** render an image, look at it, revise, then show the user.

This needs an intermediate layout format, proposed as grid-based JSON, that both the validator and the renderer read. It turns "doesn't make sense" into specific failures that can be fixed.

## Hulls (proposed)

- Parametric, not freeform: loft cross-sections along the ship's length, then add parts such as engines, fins and masts.
- Slice the hull at each deck height to get the deck outlines, so plans fit the hull by construction. This link between hull and decks is the core of the project.

## Order of work (proposed)

1. **Reference study.** The user supplies deckplans they like and some they think are bad; web references are extras. Output: a principles doc on zoning, corridor ratios, room sizes, and airlock and stair placement.
2. **One ship by hand.** Take it through the whole process, building the layout format, validator and renderer along the way.
3. **Hull spike.** Build that ship's hull in Blender and slice it into deck outlines that feed back into step 2.
4. **Skills.** Only once a run produces something worth using. Candidates: `/ship-brief`, `/ship-hull`, `/ship-deckplan`, `/ship-review`.

## Open questions

- **Scale:** Traveller's 1.5 m squares, metric, or system-neutral?
- **Output:** a neutral layout format with a JANUS converter (Claude's recommendation), or `deckplan.yaml` directly? Are images alone ever enough?
- **Name:** `shipwright` was Claude's suggestion.

## Handing ships to JANUS later

Checked against janus-console on 2026-12-27:

- `deckplan.yaml` holds decks, rooms, doors and hull polygons. It decides which rooms and doors exist, even when a ship has a 3D model.
- `model.yaml` can hold a `hull_profile` (side-profile stations along the length) and `engines`. They are used only to build the starter hull when `ship.blend` is first created.
- A `hull_profile` must already contain every room floor plus its margin, or the import is refused. Hulls designed around the decks avoid this.
- `/janus-edit-ship` could later take a deckplan and hull profile from here.

Read before designing the hull side, so the two don't diverge (paths in janus-console):

- `docs/schemas/schema-ships.md` and `docs/schemas/schema-encounters.md`
- `tools/blender/README.md`, `hull_profile.py`, `hull_from_profile.py`, `starter_hull.py`
