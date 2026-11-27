# Previewing Your Map

IW8 Radiant lets you check how your map looks and plays before you build it.

## Walking the map

Press **P** in the camera to walk through your map as a player:

| Action | Key |
|---|---|
| Move | W, A, S, D |
| Jump; mantle at a ledge | Space |
| Sprint | Shift |
| Crouch; slide while sprinting | C |
| Prone | Z |
| Use (doors and switches) | F |
| Noclip | N |
| Leave | Esc |

Movement uses the game's values. Collision follows the same rules as the built map: clips block you, triggers and
weapon clips do not, and you bump into placed models and prefabs. Walk into a ladder to climb it, and look down to
climb down. Doors open when you use them, lifts carry you, and teleporters and jump pads work.

## Camera modes

**View > Camera Mode** changes how the camera draws the map:

| Mode | Shows |
|---|---|
| **Textured** | Materials as they look |
| **Flat** | Plain colours, for judging shapes |
| **Wireframe** | Edges only |
| **Fullbright** | Textures without lighting |
| **Normals** | The direction surfaces face |
| **Contents** | Brush types: structural, detail, non-colliding, clips, brush entities and patches |
| **Texel Density** | Texture resolution per face |
| **Collision Only** | What players collide with |

![Four camera modes](images/camera_modes.png)

## Previews

| Command | Shows |
|---|---|
| **Lit preview** (Ctrl+L) | The sun, lights and shadows |
| **Game Lighting** (Ctrl+Alt+L) | The map as the game will light it; see [[Lighting]] |
| **View > Fog Preview** | The map's fog |
| **View > Colour Grade Preview** | The map's colour grading |
| **View > Wind Preview** | Plants swaying in the wind |
| **View > Behaviour Preview** | Moving doors, lifts and spinning or bobbing objects |
| **View > Effect Preview in Camera** | Every effect of the map, playing |
| **View > LOD Preview** | Stock models at the level of detail their distance selects |
| **View > Show Exploder Pieces** *(branch `feat/full-map-capability-pass`)* | Toggles visibility of exploder geometry in the camera |
| **View > Heat Map** | Light overlap or spawn density in the top view |

## What the build created

After a build, these views show what the build produced:

- **View > Show Compiled Collision** draws the collision of the built map: solid in cyan, player clips in orange,
  ladders in green, and the edges where players can mount weapons in yellow.
- **View > Show Compiled World** draws the triangles of the built world.
- **View > Show Navigation** draws the navigation mesh that bots use.

## Previewing assets

The **Preview in 3D** button in the Models browser, and the right-click menu of the Prefabs browser, open a model or
prefab in a window of its own. Drag to orbit, use the middle button or Shift+drag to pan and the mouse wheel to zoom;
**F** frames the asset and **R** resets the view. The side panel switches the lighting mode, the floor, the collision
and the level of detail, and lists the size, triangle count and materials.

## Screenshots and videos

- **File > Export > Export Camera Image** saves the camera view at up to 8K resolution. The clean option hides selection
  outlines, markers and tool surfaces.
- **File > Export > Export Overview Image** saves a top-down picture of the map.
- **File > Export > Export Turntable of Selection** saves pictures from all around the selection.
- **View > Camera Path** records a camera flight: add keys at the camera (**Ctrl+Alt+K**), play it back
  (**Ctrl+Alt+P**), and export it as a sequence of 1920x1080 images.
- **Compile > Set Loadscreen From Camera** uses the current view as your map's loading screen.
