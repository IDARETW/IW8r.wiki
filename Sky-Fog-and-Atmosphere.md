# Sky, Fog and Atmosphere

## Sun and sky

**Compile > Sun & Sky** sets:

- the sun's direction (pitch and yaw) and colour;
- the sky, chosen from the game's skies;
- the sky's brightness: 1 keeps the brightest clouds just below white, and 2 or 3 gives a bright daytime sky.

![Sun & Sky](images/sun_sky.png)

With **Compile > Aim the Sun When the Sky Changes** turned on, choosing a sky also points the sun at the sun painted in
that sky, so the shadows match the sky. **Sun From Sky** does the same on request.

### Time of day

**Compile > Time of Day** applies a preset, Clear Day, Overcast, Dusk, Night or Interior, which sets the sun, sky, fog,
colour grading and exposure together in one step.

### Custom skies

**Compile > Sky From Panorama** creates a sky from a panoramic image (PNG, JPG, TGA or HDR), with rotation and
exposure controls. It can also aim the sun at the brightest spot of the image.

### Compass and minimap

North on the compass is the top of the top view. The build draws the minimap from your map's brushes. The **Map Info**
settings in the Compile panel adjust the minimap's scale and, if needed, the compass rotation.

## Fog and haze

**Compile > Atmosphere** controls the air of your map.

![Atmosphere](images/atmosphere.png)

### Haze presets

Pick a haze preset and an amount, and the game fogs your map by distance and close to the ground, with a glow towards
the sun, blended into the low sky, and with volumetric air that the sun lights, so that light shafts appear through
gaps. The presets are **Desert haze**, **Clear day**, **Overcast mist**, **Golden dusk** and **Dense fog**. An amount
of 1 uses the preset as designed, 0.5 makes it half as thick, and 2 twice as thick.

Give a light the key `iw8r_volumetric 1` to make it glow in the haze.

### How far the haze reaches into the sky

The haze also covers the lower part of the sky. Two vision settings, as angles measured from straight up, set how far:

| Setting | Meaning |
|---|---|
| `fogSkyMinAngle` | Above this angle the sky is clear |
| `fogSkyMaxAngle` | Below this angle only the haze shows |

Between the two, the sky fades into the haze. The haze presets use values such as 30 and 82, which keep the upper
sky clear and hide the horizon. Small values let the haze cover most of the sky, so the sky looks like a flat sheet of
the haze colour in the game. When less than a fifth of the sky shows through 30 degrees above the horizon, the build
and **Tools > Check Map** warn about it.

To change the values, open **Compile > Vision Editor**, or add them to the worldspawn key `iw8r_vision`, for example
`fogSkyMinAngle=36; fogSkyMaxAngle=84`. Remove them to use the preset's values. **View > Game Lighting** shows the
result in the camera.

### Exponential fog

The same dialog also offers simple exponential fog with a start distance, a halfway distance and a colour.
**View > Fog Preview** shows it in the camera. A haze preset replaces it.

## Volumetric boxes

**Primitives > Volumetric Box** fills a box with fog, for a misty corner or a dusty room:

| Key | Effect |
|---|---|
| `density` | How thick the fog is: 0.0002 is light, 0.001 the default, 0.005 thick |
| `falloff` | The width of the soft border, in units |
| `height_half` | The height at which the fog is half as thick, for ground mist |
| `mask` to `mask4` | Pictures that break the fog into drifting patches |

A mask such as `clouds_soft 800 800 50 0` lays a cloud pattern over the box, repeating every 800 units and moving 50
units per second. Two masks of different sizes and speeds look like rolling mist. You can use the included
`clouds_soft` and `clouds_hard` patterns or your own grey images in a `volume_masks` folder next to the map. Game
Lighting shows the fog moving.

## Colour grading

The **Atmosphere** dialog sets a film grade: contrast, brightness, desaturation, and tints for light and dark areas.
A colour lookup table in `.cube` format can be applied as the last step. **View > Colour Grade Preview** shows the
grade in the camera.

## Vision settings

**Compile > Vision Editor** lists every vision setting of the game with its type and default value, and lets you set
your own values. Filter the list by text or by group.

![The Vision Editor](images/vision_editor.png)

A trigger with the key `iw8r_vision` gives players inside it their own vision settings, for example a darker, colder
look inside a building.

## Exposure

The map's exposure is set in **Map Info** in the Compile panel.
