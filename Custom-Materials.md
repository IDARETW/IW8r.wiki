# Custom Materials

Besides the game's own materials, your map can use materials made from your own images.

## Importing a texture

**File > Import Texture** creates a material from a PNG, TGA, JPG or BMP image in one step. The material is saved in
the `materials` folder next to your map, and the build converts the image to the game's format with mipmaps.

## The Material Editor

**File > New Custom Material** creates a new material and **File > Edit Custom Material** opens an existing one. The
Material Editor shows a live preview on a sphere, a plane or a cube; drag the preview to turn it, move the sun with
the sliders, or let it spin.

![The Material Editor](images/material_editor.png)

### Images

| Image | Purpose |
|---|---|
| **Colour** (required) | The surface colour. Its alpha channel can be a cut-out mask or transparency. |
| **Normal** | Surface detail that reacts to light. |
| **Specular** | How strongly the surface reflects; its alpha channel sets the gloss. |
| **Detail / Mask** *(branch `feat/full-map-capability-pass`)* | Optional detail normal map (`detail`, `detailScale`) and blend/opacity mask (`mask`). |

Start with a dark specular image (about 40 to 80 out of 255) and make it brighter only where the surface should shine.
A bright specular image makes the whole surface reflect its surroundings.

### Shader presets

Pick a preset to set a common look in one step, then adjust the settings:

| Preset | Use it for |
|---|---|
| **Opaque** | Ordinary solid surfaces |
| **Cut-out** | Fences, foliage and grates, using the colour alpha as a mask |
| **Blended** | Glass and see-through surfaces |
| **Additive glow** | Light shafts, glows and holograms |
| **Multiply** | Stains and dirt that darken what is beneath |
| **Decal** | Markings laid on top of other surfaces |
| **Unlit sign** | Signs and screens that ignore the map's lighting |
| **Emissive** | Surfaces that glow, such as lamps and screens |

### Settings

| Setting | Effect |
|---|---|
| **Surface type** | Footstep sounds and bullet impacts |
| **Alpha test** | Uses the colour alpha as a cut-out mask |
| **Blend mode** | Alpha (transparency), additive (adds light) or multiply (darkens) |
| **Two-sided** | Draws the surface from both sides |
| **Unlit** | Ignores the map's lighting |
| **Emission** | Glow strength, from 0 to 64 |
| **Tint** | Multiplies the colour, separately for red, green and blue (0 to 4) |
| **Decal sort order** | Which decal layer draws on top |
| **Depth offset** | Lifts a decal off the surface beneath it |
| **Size** | The default texture size in world units |
| **UV animation, transmission, emissive colour, water** *(branch `feat/full-map-capability-pass`)* | `uvAnim`, `maskUvAnim`, `transmission`, `emissiveColor`, and `water` (plus upgraded built-in animated reflective `water`). |

The preview is drawn by the editor and is close to, but not identical with, the game: it has no shadows,
reflections, fog or colour grading.

## Editing a stock material

**Tools > Make Editable Copy of the Current Material** copies a stock material's images into your map's `materials`
folder and opens the copy in the Material Editor, so you can change its look without affecting the original.

## Adjusting images

**Tools > Adjust Image** changes an image's brightness, contrast, saturation, hue, gamma and tint, inverts it, swaps
channels and resizes it. It can also create a normal map from a height image. A preview shows the result before you
save it as a new PNG file.

## The material file

Each custom material is a small `.iw8mat.json` file. The Material Editor writes it for you, but you can also edit it
by hand; the fields are listed in [Entity Keys](Entity-Keys) under "Custom material files".

## Sharing

Custom materials travel with your map when you export it as a map package (**File > Export > Export Map Package**) and with
prefab bundles that use them. See [[Prefabs]].
