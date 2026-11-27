# Brushes

Brushes are the solid, convex building blocks of a map: floors, walls, ramps and buildings. Every brush has a
material on each of its faces.

## Creating brushes

- **Drag in a 2D view** to create a box brush. It receives the current material shown in the toolbar.
- Adjust its height in the front or side view.
- **Space** clones the selection, so you can quickly repeat a wall or a step.

## Shaping brushes

| Action | How |
|---|---|
| Move | Drag inside the selection |
| Resize | Drag outside the selection: the nearest faces follow |
| Move corners | Vertex mode (**V**), then drag a corner |
| Move edges | Edge mode (**E** in a 2D view), then drag an edge's midpoint |
| Move faces | Select a face with Ctrl+Shift+click and drag it |

Each drag is one undo step.

## Cutting and combining

- **Clipper** (**X**, or the Clipper button): click two points in a 2D view, or three points for a slanted cut.
  **Enter** keeps one side, **Shift+Enter** keeps both halves as separate brushes, and **Ctrl+Enter** flips which side
  is kept.
- **CSG Hollow** turns a solid brush into a hollow room surrounded by walls.
- **CSG Subtract** (**Shift+U**) cuts the selected brushes out of the brushes they overlap.
- **CSG Merge** combines brushes into one convex brush where possible.

## The Brush menu

| Command | What it does |
|---|---|
| **Extrude Selected Face** | Pulls a selected face out by one grid step, creating a new brush |
| **Chamfer All Edges** | Bevels every edge of the brush |
| **Inset Selected Face** | Adds a border and a recess to a face |
| **Bridge Two Faces** | Creates a brush that spans two selected faces, such as a beam between walls or a ramp between ledges |
| **Rotate 90**, **Flip** | Turns or mirrors the selection |
| **Arbitrary Rotation**, **Scale** | Rotates or scales by exact values |
| **Auto Caulk** | Applies caulk to solid faces hidden behind other solid brushes (on `feat/full-map-capability-pass`, glass and translucent faces are preserved and do not occlude adjacent surfaces) |
| **Make Detail** (Ctrl+M), **Make Structural** | Sets whether a brush seals the map |
| **Toggle Non-Colliding** | Makes a brush visible but not solid |
| **Tool Material** | Applies a tool material (see below) |
| **Arrange** | Array duplicate, radial duplicate, mirror copy, align and distribute |
| **Spline** | Builds walls, posts or pipes through selected points |
| **Convert** | Turns brush faces into patches, or the selection into a static model |

## Arranging copies

**Brush > Arrange** places copies and lines objects up:

- **Array Duplicate** makes a row or grid of copies at a fixed spacing.
- **Radial Duplicate** places copies around a centre point.
- **Mirror Copy** mirrors the selection across the X, Y or Z axis.
- **Align** lines objects up by their minimum, centre or maximum on an axis.
- **Distribute** spaces objects evenly.

## Splines

Place point entities along a path, select them in order, and use **Brush > Spline > Wall**, **Posts** or **Pipe** to
build a wall, a row of posts or a pipe through them.

## Detail and structural brushes

Structural brushes seal the map and split it into areas the game uses for visibility. Detail brushes (**Ctrl+M**) do
not: use them for trim, furniture, rubble and other small shapes so that the structure of the map stays simple.
Non-colliding brushes are drawn but players and bullets pass through them.

## Tool materials

Tool materials are invisible or special materials that control collision and how the map is built. Apply them with
**Brush > Tool Material**.

| Material | In the game |
|---|---|
| **caulk** | Invisible and solid. Use it on faces that are never seen. |
| **nodraw** | Invisible and solid. |
| **clip** | Invisible; blocks players and bullets. |
| **player clip** | Invisible; blocks players only. |
| **weapon clip** (`clip_weapon`) | Invisible; blocks bullets/shots only. |
| **clip_missile** *(branch `feat/full-map-capability-pass`)* | Invisible; blocks missiles and projectiles. |
| **clip_vehicle** *(branch `feat/full-map-capability-pass`)* | Invisible; blocks vehicles. |
| **clip_ai** *(branch `feat/full-map-capability-pass`)* | Invisible; blocks AI. |
| **clip_nav / nav_blocker** *(branch `feat/full-map-capability-pass`)* | Invisible; blocks AI navigation mesh generation. |
| **clip_mantle**, **clip_use**, **clip_playernosight**, **clip_item**, **clip_explosion**, **clip_sound** *(branch `feat/full-map-capability-pass`)* | Specialized IW8 physics content clip filters. |
| **AI-sight clip** | Invisible; blocks what AI can see. |
| **ladder** | Invisible and climbable. Combine it with a ladder model. |
| **water** | A water volume that players walk through (on `feat/full-map-capability-pass`, compiles with translucent animated reflective water shading). |
| **trigger** | Used for trigger volumes. |
| **hint**, **skip** | Invisible and not solid; used to guide how the map is split. |
| **sky** | Draws the sky. Put it on the outside of your map. |

## Primitives

The **Primitives** menu creates ready-made shapes from the current material:

- Stairs, arches, cylinders, cones, spheres, ramps and prisms with any number of sides.
- **Shape Models**, such as a torus.
- **Generate Stairs** fills the selected area with a staircase.
- **Generate Building** fills the selected area with a one- or two-storey building.

![Generate Building and Generate Stairs](images/generate_building.png)

Primitives are also the starting point for special objects: game mode objectives, triggers, scripted objects and
volumetric fog. These are described on their own pages.

## Ropes

Select two points and choose **Tools > Create Rope** to hang a rope between them.

## Finding problems

- **Tools > Leak Check** shows the path to a hole in the map's outer shell.
- **Tools > Check Map** lists brushes with problems, along with other issues. See
  [Compiling and Deploying](Compiling-and-Deploying).
- **View > Camera Mode > Contents** colours brushes by type: structural grey, detail green, non-colliding blue,
  weapon clip yellow, brush entities purple and patches teal.
