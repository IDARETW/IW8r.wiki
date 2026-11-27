# Lighting

IW8 Radiant lights your map with the sun, your light entities, the sky and baked lighting, and shows the result in the
editor before you build.

## Lights

Place a `light` entity for a light that shines in all directions, or a `light_spot` (or a `light` with a `target`) for
a spot light; `angles` or the target sets the direction of a spot. In the Entity inspector, set:

| Key | Effect |
|---|---|
| `_color` | Colour of the light |
| `intensity` | Brightness |
| `radius` | How far the light reaches |
| `fov_inner`, `fov_outer` | The inner and outer cone angles of a spot light |
| `iw8r_shadows` | `1` gives a spot light shadows |
| `iw8r_falloff` | How quickly the light fades with distance |
| `iw8r_bulb_radius` | The size of the light source, for softer light |
| `iw8r_bulb_length` *(branch `feat/full-map-capability-pass`)* | Tube/area light bulb axis half-vector (`x y z`) |
| `iw8r_dynamic_shadows`, `iw8r_shadow_softness`, `iw8r_shadow_area`, `iw8r_shadow_near_bias`, `iw8r_up` *(branch `feat/full-map-capability-pass`)* | Dynamic shadow enable, shadow penumbra softness/area/near bias, and explicit light up vector |
| `iw8r_volumetric` | `1` makes the light glow in fog and volumetric air |

A spot light with a cone of 150 degrees or more is built as an omni light.

### IES profiles

Real-world lights spread their light unevenly. An IES profile describes that pattern. **Tools > IES Profile Browser**
lists the profiles in a folder with a polar plot of each, and applies the chosen profile to the selected lights. You
can also set the `iw8r_ies` key to an `.ies` file yourself.

![The IES Profile Browser](images/ies_browser.png)

### Light budget

The game can only draw a limited number of overlapping lights. **Tools > Check Map** reports when the budget is
exceeded, and **View > Heat Map > Light Overlap** colours the top view where too many lights reach the same spot.

## Previewing light

### Lit preview

Press **Ctrl+L** for the lit preview: the sun with shadows and every light entity, per pixel, with its radius and cone.
A yellow arrow shows the direction of the sun. **View > Lit Preview Brightness** adjusts the ambient light, the sun,
the lights and the exposure of the preview.

![The lit preview](images/lit_preview.png)

### Game Lighting

Press **Ctrl+Alt+L** for **Game Lighting**, which shades the view the way the game will:

- For your own map, it shows the baked lighting (when lightmap baking is on), the sky light, the sun and your lights,
  with the game's exposure and tone curve. Placed models take their light from the spot where they stand.
- For a stock map, it shows the map's own lightmaps and reflections, its lamps with shadows, the sun with shadows,
  fog, colour grading, bloom, white balance, screen-space reflections and ambient occlusion.

![Game Lighting on a stock map](images/stock_panel_sun_before.png)

**View > Game Lighting Options** turns individual parts on and off, including ambient occlusion, screen-space
reflections, stock map lamps and their shadows, bloom and vignette, film grain, white balance and the quality of sun
shadows. **Exposure Override** sets a fixed exposure, which helps when you compare screenshots. Your choices are
remembered.

## Baked lighting

Turn on **Bake lightmaps** in the Compile panel to bake the light of the sky, the light bounced between surfaces, and
the areas the sun reaches into lightmaps. The sun and your lights are drawn live on top in the game.

- **Bake Settings** sets the colour and strength of the sky light, the lightmap resolution (world units per lightmap
  pixel) and the number of sky rays per pixel. Smaller pixels and more rays look better but take longer.
- Bounced light takes on the colour of the surfaces it bounces from, so a red wall tints its surroundings.
- To get sharper shadows on particular surfaces, select them and lower **Lightmap scale** in the Surface inspector.
  Raise it on large plain surfaces to save memory.
- Game Lighting bakes a preview with the same settings in the background while you work.

Without baking, the game lights every surface with the same soft sky light, plus the sun and your lights.

## Reflection probes

Glossy surfaces reflect their surroundings using reflection probes. Place `reflection_probe` entities: each is a box
with a priority and a soft edge. Reflections are captured automatically before every build, and
**Compile > Capture Reflection Probes** captures them on request.

## The light grid

Every build also creates a light grid, which lights players, weapons and models as they move through the map. On branch `feat/full-map-capability-pass`, local map lights also contribute to light-grid baking (supporting up to 32 vertical floor levels per column), and the `$outdoor` heightfield is rasterized from actual roof/solid geometry.

## Materials that glow

Emissive materials, such as screens, lamps and signs, glow on top of the lighting. You can make your own with the
**Emissive** preset of the [Material Editor](Custom-Materials).

## Occlusion

**Occlusion bake** in the Compile panel splits the map's open space into cells along solid walls, so that the game
can skip drawing what is hidden behind them. It helps maps with rooms, corridors and enclosed streets. Only opaque,
structural brushes hide anything; build thick walls from simple box brushes, and mark small objects as detail.

## See also

- [Sky, Fog and Atmosphere](Sky-Fog-and-Atmosphere) for the sun, sky, fog and colour grading.
- [Custom Shaders](Custom-Shaders) for giving your map a completely different look.
