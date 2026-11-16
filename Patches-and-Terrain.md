# Patches and Terrain

Patches are curved or freely shaped surfaces made of a grid of control points. Use them for terrain, arches, pipes,
cloth and any surface that a brush cannot describe.

## Creating and editing patches

- **Shift+P** creates a simple 3x3 patch.
- In vertex mode (**V**), drag control points to shape the patch.
- The **Patch** menu inserts and deletes rows and columns (**Ctrl+=**, **Ctrl+Shift+=**, **Ctrl+-**,
  **Ctrl+Shift+-**), adds caps, welds patches together, inverts the facing (**Ctrl+I**), transposes, thickens, and
  splits or redistributes rows.
- **Patch > Lock Border Vertices** and **Lock Corner Vertices** protect points from being moved; locked points are
  drawn red. **Unlock Vertices** frees them again.
- **Patch > Patch Inspector** lists every control point with its position and texture coordinates for exact editing.
- **Patch > Natural Texture** (**Ctrl+Shift+N**) lays the texture evenly over the patch.

Patches are drawn from both sides by default. Set the worldspawn key `iw8r_patch_one_sided` to 1 to draw them from
the front only.

## Terrain

**Patch > Create Terrain** creates a terrain mesh over the selected area. **Patch > Convert to Terrain Mesh** turns an
existing patch into terrain.

### Sculpting

**Patch > Terrain Brush** sculpts the terrain in the top view:

| Mode | Effect |
|---|---|
| **Raise** | Raises the ground; hold Shift to lower it |
| **Smooth** | Evens out bumps |
| **Flatten** | Levels the ground to one height |
| **Noise** | Adds random variation |

**Radius Larger** and **Radius Smaller** change the brush size. **Terrain Noise** and **Terrain Smooth** apply noise
or smoothing to the whole terrain at once.

### Height maps

**Patch > Height Map** imports a height map (PNG, TGA, JPG or 8- or 16-bit PGM) onto a terrain and exports a terrain
as a 16-bit PGM. It also applies **thermal** and **hydraulic erosion** for natural-looking slopes and valleys.

**Blend By Slope** writes the steepness of the terrain into its blend values, so that a layered material shows its
second layer on the steep parts, such as rock on cliffs and grass on flat ground. Colours you painted yourself are
kept.

### Roads

Place point entities along a route, select them in order, and choose **Patch > Road Through Selected Points**. A road
patch is laid over the terrain along the route, and the terrain under it can be flattened.

## Vertex painting

**Patch > Vertex Paint Mode** paints colour and blend values onto patches in the camera. Set the colour, the blend
value, the radius and the strength, then click and drag on the surface.

To paint on a brush, select its faces (Ctrl+Shift+click) or the whole brush and choose **Brush > Paint Mesh on
Faces**. A paintable mesh with the same material and texture placement is laid over each face, and the face under it
becomes caulk, so the brush keeps its shape and collision. Vertex Paint Mode starts right away.
