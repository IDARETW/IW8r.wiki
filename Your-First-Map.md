# Your First Map

This walkthrough uses the tutorial map that comes with IW8 Radiant, `samples/tutorial/iw8r_tutorial.map`: a small
arena with a building, a ramp, cover, prefabs, a light, a sound, an effect, spawns and Domination flags. You will open
it, look at how each part is made, change a few things and play it in the game.

**Help > First Map Guide** follows the same steps inside the editor and ticks them off as you complete them.

## Step 1: Open the map

1. Choose **File > Open** (Ctrl+O) and open `samples/tutorial/iw8r_tutorial.map` from the folder where IW8 Radiant
   is installed.
2. The 3D camera shows the arena and the 2D view shows it from above.

## Step 2: Look around

- Hold the **right mouse button** in the camera and use **W**, **A**, **S** and **D** to fly. **Q** and **E** move
  down and up, and the mouse wheel changes the speed while you fly.
- In the 2D view, drag with the right or middle mouse button to pan and use the mouse wheel to zoom.
  **Ctrl+Tab** switches between the top, front and side views.
- Choose **View > Entity Display > Names** to show the name of every entity.
- Press **Ctrl+L** to turn on the lit preview. The yellow arrow shows the direction of the sun, which matches the sun
  painted in the map's sky.

![The lit preview](images/lit_preview.png)

## Step 3: See what the map is made of

| Part of the map | Made with | Where to edit it |
|---|---|---|
| Floor, walls, building and ramp | Brushes with stock materials | **Brush** menu, Surface inspector, Materials browser |
| Sky | A brush with the `sky` tool material | **Compile > Sun & Sky** |
| Crates, lamp posts and cover walls | Prefabs | Prefabs browser, **Edit > Enter Prefab** |
| Barrels, pallet and table | Static models | Models browser |
| Light and reflections | `light` and `reflection_probe` entities | Entity inspector |
| Lamp hum and smoke | `sound_emitter` and `fx_origin` entities | Sounds and Effects browsers |
| Spawns | Team Deathmatch, Free-for-all and Domination spawns | Spawns browser |
| Domination flags A, B and C | Domination objectives | **Primitives > Game Modes** |

Click any object to select it. Its keys appear in the **Entity** inspector on the right.

## Step 4: Make some changes

1. **Move a wall.** Click a cover wall in the camera and press **G** to show the gizmo. Drag one of its arrows: the
   wall moves in grid steps. Press **R** to switch to rotation and **T** to switch to scaling.
2. **Edit a prefab.** Select a stack of crates and choose **Edit > Enter Prefab** (Ctrl+Shift+E). Move one of the
   crates, save with **File > Save**, then choose **Edit > Leave Prefab** (Ctrl+Shift+Q). Every crate stack in the
   arena now shows your change.
3. **Add a shape.** Choose **Primitives > Shape Models > Torus**. A torus appears with the current material. Scale it
   with the gizmo (**T**).
4. **Clean up hidden faces.** Select everything with **Ctrl+A** and choose **Brush > Auto Caulk**. Faces that touch
   other brushes, and can never be seen, get the caulk material, which saves memory in the game.

## Step 5: Build the map

Press **F7**. The **Compile** panel opens under the camera and shows each step. Warnings, such as a spawn inside a wall
or a missing texture, are listed but do not stop the build. When the build finishes, the panel shows where the map was
written and what it contains.

## Step 6: Play it

Press **F5**. IW8 Radiant builds the map, installs it into the game, starts the game, hosts a private match and loads
your map. A card with the map's name covers the game window while it starts.

In the game, check that:

- you spawn on the west or east side of the arena;
- the doorways and the ramp can be walked through and climbed;
- the three Domination flags are in place, with B inside the building;
- the lamp posts light the corners.

## Where to go from here

- Start a new map with **File > New Map** and build a room with [[Brushes]].
- Learn the editor's layout in the [[Interface Overview|Interface-Overview]].
- Add players and objectives with [[Spawns and Game Modes|Spawns-and-Game-Modes]].
- Make the map look its best with [[Lighting]] and [[Sky, Fog and Atmosphere|Sky-Fog-and-Atmosphere]].
