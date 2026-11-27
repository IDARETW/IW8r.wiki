# Decals

A decal is a picture projected onto the surfaces inside a box (brushes, and on branch `feat/full-map-capability-pass`, Bezier patches as well): a stain, a painted marking, a scorch mark or a poster.
Decals are drawn on top of the surfaces beneath them without changing their geometry.

## Placing a decal with the decal tool

- **Brush > Decal Mode**: click a surface in the camera to project the current material onto it.
- **Brush > Place Decal on Selected Face**: places a decal on the selected face (Ctrl+Shift+click).

## Placing a decal by hand

1. Place the point entity `iw8r_decal` where the picture should appear.
2. Set `angles` so that the entity's forward direction points into the surface. For a floor, use `90 0 0`.
3. Set `size` to the size of the box: depth (along the projection), width and height. The default is `8 64 64`.
4. Set `material` to one of your own materials, whose alpha channel gives the decal's shape, or to the name of one of
   the game's decal materials.

## Decal keys

| Key | Effect |
|---|---|
| `opacity` | Overall opacity, from 0 to 1 |
| `feather` | A soft fade at the front and back of the box, from 0 to 1 |
| `draw_order` | Which decal draws on top when decals overlap, from -4 to 3 |
| `uv_rotate`, `uv_scale`, `uv_shift` | Rotate, scale and move the picture inside the box |

## Tips

- Keep the box shallow so that the decal does not reach surfaces behind the one you want.
- Your own materials need no preparation: the build creates the decal version of each material automatically.
- For decals made from your own images, the **Decal** preset in the [Material Editor](Custom-Materials) sets suitable
  options.
