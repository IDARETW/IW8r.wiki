# Materials and Textures

A material defines how a surface looks: its colour image, its normal and gloss images, and how it reacts to light.
IW8 Radiant gives you access to every material of the game, and lets you create your own (see
[Custom Materials](Custom-Materials)).

## Browsing materials

Open the **Materials** browser from the side bar.

![The Materials browser](images/material_browser.png)

- Type in the search box to find materials by name.
- The filter menu narrows the list by material type, by kit (families such as containers, foliage, urban props and
  interiors), to your favourites, to recently used materials, or to the materials used in the current map.
- **Buildable only** hides the few materials that cannot be used in a build.
- Hover over a material to see its details. Click the star to mark a favourite.

## Applying materials

| Method | How |
|---|---|
| Click | Select brushes, patches or models, then click a material in the browser |
| Drag and drop | Drag a material onto a surface in the camera; the surface shows it while you drag |
| Selected faces | Select faces with Ctrl+Shift+click, then click a material or press **Shift+M** |
| Current material | Type a material name in the toolbar's Material field; new brushes use it |
| Pick from the map | **Ctrl+Shift+M** makes the material of the selection the current material |

Each of these is a single undo step.

The first time a stock material is used, its images are read from the game, which can take a few seconds. After that
the material appears instantly.

## Replacing materials

- **Ctrl+F** opens **Find / Replace Materials** for the whole map or the selection.
- Right-click a material in the browser and choose **Replace Everywhere With** to swap it on every face that uses it.
- **Tools > Replace a Material in the Whole Map** gives every face and patch that uses one material the current
  material.

## Texture alignment

The **Surface** inspector adjusts the texture on the selected faces:

- **Fit**, **Natural** and **Justify** place the texture automatically.
- **Shift**, **Scale** and **Rotate** set exact values.
- **Lightmap scale** sets the lightmap resolution of the face (see [[Lighting]]).

**Shift+T** turns texture lock on or off. With texture lock on, textures stay attached to brushes when you move,
rotate or flip them.

### UV Editor

**Brush > UV Editor** shows the faces of the selected brushes unfolded as a net over the texture, with a handle at
each corner. Shared corners move together. **Unwrap** lays brushes out automatically. Patches show their control grid
with a handle per point. Apply your changes as one undo step.

![The UV Editor](images/uv_editor.png)

## Material Info

Press **Ctrl+Alt+M**, or right-click a material in the browser, to open **Material Info**. It shows:

- the material's kind, surface type and the game file it comes from;
- where the material is used in your map;
- its colour, normal and mask images with their sizes;
- a table of every texture it uses, by slot.

![Material Info](images/material_info.png)

**Tools > Techset Info** lists the shaders the game uses to draw the current material.

On `codex/live-techset-editor`, **Open in Techset Editor** opens the material in the editor-only
[Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs) workspace. Use its material-slot selector to
limit preview overrides without changing the map material assignment.

## Surface types

Each material has a surface type, such as concrete, metal, wood or grass. The surface type decides the footstep
sounds and bullet impact effects. Stock materials use the type the game gives them, and you choose the type for your
own materials.

## Texture density

**View > Camera Mode > Texel Density** colours each face by how many texture pixels it shows per unit, with green
meaning the recommended density. Use it to spot stretched or overly detailed textures.

## Materials on models

Drag a material onto a model in the camera to replace all of the model's materials, or use
**Tools > Replace One Material of the Selected Model** to change a single material slot. See [[Models]].
