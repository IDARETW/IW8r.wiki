# Custom Shaders

A custom shader gives your map its own look, such as a cel-shaded toon style, by replacing how the game lights its
surfaces. Custom shaders are an advanced feature: they are written in HLSL, the shading language of Direct3D.

For the editor-only technique-set, vertex/pixel HLSL and node workspace on `codex/live-techset-editor`, see
[Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs). It uses a dedicated Game Lighting preview and
reversible map overrides; the map-shader workflow described below remains the route that participates in game builds.

## The Shader Editor

**Tools > Shader Editor** lists your map's shaders, stored in its `shaders` folder, and the included templates:

- **Stock lighting**: the game's own lighting of a map's surfaces, as an editable starting point.
- **Toon**: a cel-shaded look with ink outlines.

To work with a shader:

1. Press **New** to copy a template into your map under a new name.
2. Edit the shader and press **Check**. Errors are shown with their line numbers.
3. Press **Save**. View > Game Lighting shows the result immediately.
4. Press **Use for This Map** to apply the shader to every surface of the map, including models, in the editor and in
   the built map. **No Map Shader** returns to the game's lighting.

A single material can also use its own shader: add `"shader": "<file>.iw8shader.hlsl"` to its material file.

## Writing a shader

A shader is one HLSL function:

```hlsl
float3 iw8rSurface(IW8RSurface s)
{
    // return the lit colour of the surface
}
```

It receives the surface colour, normal, view direction, position, texture coordinates, the sun's direction, colour and
shadow, the baked light and the gloss, and returns the final colour. It cannot read textures.

### Edge and screen information

| Input | Meaning |
|---|---|
| `s.edgePixels` | Distance to the nearest edge of the brush face, in screen pixels |
| `s.edgeUnits` | The same distance in world units, up to 12 |
| `s.edgeNormal` | The normal of the neighbouring face across that edge |
| `s.faceNormal` | The surface's own normal, without the normal map |
| `s.pixel` | The pixel's position on the screen |
| `s.viewDepth` | The pixel's depth along the view |
| `s.eye` | The camera position |
| `iw8rSceneDepth(pixel)` | The depth of what is drawn at any pixel |

With these inputs a shader can draw outlines of constant width and find creases and silhouettes from the image itself.
Models have no edge data.

### The toon shader

The included toon shader, `toon.iw8shader.hlsl`, has its settings as constants at the top of the file: the line width
near the camera and at a distance, the share of inner lines, how sharp a fold must be to get a line, the colour
strength, the tones and the shade level. Copy it with **New** to change them for your map.

## Stock maps

The surfaces of a stock map keep the game's own lighting, so a shader changes them through a second function:

```hlsl
float3 iw8rFilter(float3 colour)
{
    // return the new colour of the finished pixel
}
```

A shader can also provide `iw8rFilterScreen(float3 colour, float2 pixel, float viewDepth, float pixelSize)` to add ink
lines on a stock map. Open the stock map, choose the shader in the Shader Editor, and use **Rebuild Stock Zone** and
**Install Edited Stock Map Into Game** as for any stock map edit (see [Editing Stock Maps](Editing-Stock-Maps)). The
filter does not reach characters, weapons or effects. Thermal sights look wrong on a map with ink lines.

## Weapons and hands

The weapons and hands a player holds are shared by every map. **File > Stock Map > First-Person Look (weapon and
hands) > Build From Shader** applies your shader to them. **Install Into Game** and **Restore In Game** add and remove
it. While it is installed, weapons and hands have the look on every map. Close the game before installing or
restoring.
