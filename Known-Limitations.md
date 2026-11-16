# Known Limitations

IW8 Radiant is under active development. These are the current limitations.

## Editor

- The camera is close to the game's look but not identical. **View > Game Lighting** is the closest match; additive
  and multiply blending are not shown in the camera.
- The material preview has no shadows, reflections, fog or colour grading.
- Very large Warzone maps load their detailed world only around the camera.

## Building

- Stock models placed in your map are copied into the map's zone rather than referenced from the game's files, which
  makes the map larger.
- A custom material's gloss scale is not supported yet.
- Moving brush models (doors, lifts) are drawn in the game by a generated model linked to the brush.

## Game modes

- The game's lobby offers only Team Deathmatch for custom maps. Use **Live Link > Quick match** or F5 with a game mode
  preset to play other modes.
- A small Warzone map has no circle, no Gulag and no plane.

## Stock maps

- New props on a stock map are added as `script_model` entities, and new brushes as models with collision.
- An edited stock map replaces the original in the game while it is installed.
- The first-person look (weapon and hands) applies to every map while it is installed.

## In the game

- Bullet impacts may look the same on every surface.
- Some features are verified offline and may behave differently in the game. If something does not work as described,
  please report it; see [[Troubleshooting]].
