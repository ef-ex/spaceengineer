# spaceengineer — project instructions

The global rules and `D:/godotGames/GAME_RULES.md` (imported below) apply. This file holds only the rules of this game.

@D:/godotGames/GAME_RULES.md

> Working title: **Rigger's Hullworks** (diegetic — named after the player's in-game ship workshop).
> The `spaceengineer` folder/config id is a legacy placeholder. Design is the source of truth in `documentation/`.

## Game-dev disciplines

- System logic (state machines, save/load, spawning, validation, the ship-network precalc, the
  mission generator) gets **gdUnit4** tests, and they are run.
- Deterministic parts: the seeded mission generator and the precalc network solve.

## Testing (required)

- Use **gdUnit4** (`godot/addons/gdUnit4`) for system-logic tests. Test behavior through public
  interfaces, not internals. Run the smallest slice covering the change first, then broaden.
- **Reproduce first**, then fix; add a regression test for every bug (fails on old behavior, passes
  after).

## Project layout

- **`documentation/`** — design docs, the source of truth. Read before building: `game_vision.md`,
  `prototype_scope.md`, `ship_designer_spec.md`, `mission_generator.md`, `ships_and_stations_design.md`,
  `open_questions.md`. Match documented scope; don't present deferred features as done.
- **`godot/`** — the Godot 4.7 project (GDScript). Engine-ready code, scenes, assets.
- **`source/`** — authoring source files (Houdini `.hip`, Blender, source textures/audio); not
  imported directly by the engine.
- **`godot/addons/`** — gdUnit4 (tests), godot_mcp (AI bridge).
