# Effects

Effects are particle systems: fire, smoke, sparks, dust, steam and glows.

## Placing stock effects

Open the **Effects** browser from the side bar, find an effect, and drag it into the camera or double-click it. This
places an `fx_origin` entity with the effect's name in its `fx` key.

![The Effects browser](images/effects_browser.png)

| Key | Effect |
|---|---|
| `fx` | The effect's name |
| `angles` | The direction the effect faces |
| `delay` | Seconds between repeats; leave it empty for an effect that plays once and stays, such as a fire |
| `soundalias` | A sound played at the effect; it loops unless `sound_loop` is `0` |
| `iw8r_damage` | Damages players near the effect: amount, radius (48 by default) and interval (1 second by default) |

Effects from the game's common files play on every map. An effect that only exists in another map's files cannot be
used.

## Previewing effects

- The Effects browser plays the selected effect in its preview.
- **View > Effect Preview in Camera** plays every effect of the map in the camera (including inside prefabs and in Play mode on `feat/full-map-capability-pass`), with each particle's image,
  animation, size, colour, spin and motion. In Game Lighting, smoke and dust are lit by the map's light, and fire and
  sparks add their own light.
- **Effect Info** (right-click an effect) lists its emitters, materials, models, sounds and child effects, and shows
  how large it becomes.

![Effect Info](images/effect_info.png)

## Making your own effects

**Tools > Effect Editor** creates effects of your own from one or more elements.

![The Effect Editor](images/effect_editor.png)

For each element you set:

- an image, or a soft default particle;
- blending: normal or additive (for glows);
- looping or one-shot;
- size and colour over the particle's life, using curves with 2 to 16 points;
- velocity, gravity and the number of particles;
- sprite-sheet atlas animation (`atlasRows`, `atlasCols`, `atlasFps`) *(branch `feat/full-map-capability-pass`)*.

Light and model elements are available as well. The editor shows an animated preview as you work. Save the effect
with the map (it is stored in the `fx` folder next to the map) and press **Place in Map** to put an `fx_origin` with it
in the middle of the view.
