# Known Limitations

IW8 Radiant is early in development. This page lists what is missing, what does not work fully yet, and what has not
been confirmed in the game. It is updated as work continues.

If you find a problem that is not listed here, please report it; see [[Troubleshooting]].

## Not working correctly

| Area | Limitation |
|---|---|
| Bullet impacts | Bullet impacts on custom maps may look the same on every surface, regardless of the material. |
| Game modes in the lobby | The game's lobby may offer only Team Deathmatch for a custom map. Other modes can be started with F5 and a game mode preset, or with **Live Link > Quick match**. |
| Wide spot lights | A spot light with a cone of 150 degrees or more is built as an omni light. |
| Thermal sights | With a custom shader that draws outlines, or with the first-person look installed, thermal sights look wrong. |

## Built, but not yet confirmed in the game

These features are built and checked with the editor's own tools, but have not been confirmed in the game yet. They
may not work, or may look different from the editor.

| Area | Feature |
|---|---|
| Lighting | Baked lightmaps (sky and bounced light), reflection probes, volumetric fog and lamp glow, vision volumes |
| Visibility | The occlusion bake (off by default) |
| Gameplay | Damage from hurt triggers, damage zones and effects; hinged doors; the visible part of moving doors and lifts |
| Movement | Weapon mounting on cover; the reworked ladders |
| Sound | Looping sounds played from effects; reverb zones |
| Killstreaks | Aircraft and players seen from aircraft (Chopper Gunner, radar aircraft) |
| Materials | Normal and specular images of custom materials |
| Plants | Foliage moving in the wind and when players walk through it |
| Prefabs | Prefabs made of models |

## Not available yet

### Editing

- Filtering the view by brush contents or by material (filtering by entity class and by layer works).
- Vertex colour painting on brushes; it works on patches only.
- A spline editor, and fog splines.

### Building

- Stock models placed in your map are copied into the map's own files instead of being referenced from the game, which
  makes the map larger.
- The gloss scale of custom materials.
- Occluders other than boxes in the occlusion bake.

### Map and mode creation

- New game types; maps use the game's existing game types.
- Infiltration sequences at the start of a match.
- Water and swimming volumes.
- Navigation blockers for bots.
- PA speakers and music states.
- Custom fonts and menus.

### Stock maps

- New props are added as `script_model` entities, and new brushes as models with collision; they are not merged into
  the stock world.
- Removing world geometry that is held in the streamed tiles of the large Warzone maps is limited.
- An edited stock map replaces the original in the game while it is installed.
- The first-person look (weapon and hands) applies to every map while it is installed.

### Warzone

- A small Warzone map has no circle, no Gulag and no plane.
- Vehicles and buy stations on your own maps are in progress.

### Live Link

- The editor can move the player to the camera's position, but not set the direction the player looks.

### Web interface

- Some dialogs are available only in the editor window; they are greyed out in the browser.

## Live Techsets (branch preview)

The [Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs) workspace is on `codex/live-techset-editor`,
in unmerged PR #1. It supports editor vertex/pixel preview authoring. Hull/domain stages and unsupported variants
are preserved for inspection; tessellation, VRS, velocity and incompatible bindings are not silently executed.
Game export and running-game shader replacement are outside this feature. Imported HLSL is only available when
source was supplied; bytecode inspection does not reconstruct the original source.

## Editor preview

The camera is close to the game's look but not identical:

- **View > Game Lighting** is the closest match to the game. Screen-space reflections, the shadows of local lights
  and some of the game's material details are not drawn yet.
- Additive and multiply blending are not shown in the camera.
- On stock maps, grass and small plants do not fade out with distance as they do in the game, so a field of grass
  looks denser and darker than in the game.
- Glass on some stock models and world surfaces is drawn solid.
- The game's volumetric haze is off by default (**View > Game Lighting Options**): with it on, the sky comes out too
  dark. Without it, distant trees and deep shadows are a little crisper and darker than in the game.
- The material preview has no shadows, reflections, fog or colour grading.
- Very large Warzone maps load their detailed world only around the camera, and use a lot of memory.
