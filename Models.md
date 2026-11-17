# Models

Models are the detailed props of a map: furniture, vehicles, barrels, rocks and foliage. IW8 Radiant can place any of
the game's own models and import your own.

## Placing stock models

Open the **Models** browser from the side bar, find a model, and either double-click it to place it in the middle of
the camera view or drag it into the camera.

![The Models browser](images/model_browser.png)

The browser shows a shaded 3D preview of the selected model with its triangle count, size and the game file it comes
from. **Preview in 3D** opens the model in its own window, where you can orbit around it and switch between lighting
modes, show its collision and step through its levels of detail.

A placed model is a `misc_model` entity (a static prop) or a `script_model` entity (a model that scripts can move). Its
`model` key names the model.

![Stock models, a shape model and custom crates in the camera](images/models_camera.png)

## Models in the Techsets workspace (branch preview)

On `codex/live-techset-editor`, **Techsets > Browse models** opens a dedicated selector with search, category, kit,
stock/project and usage filters above a large thumbnail grid. Double-click or choose **Use model** to load a model
into the Game Lighting shader preview. This does not place it in the map. See
[Live Techsets and Shader Graphs](Live-Techsets-and-Shader-Graphs).

## Importing your own models

**File > Import Model** imports an OBJ, glTF or GLB file. The model is copied into your map's folder so it travels with
the map. Imported models can have:

- several levels of detail;
- a separate collision mesh;
- their own materials, which you can also replace in the editor.

## Collision

Placed models are solid for players and bullets automatically: the build gives each model collision that follows its
shape, using up to four convex pieces. Models that scripts move (a `script_model` with a `targetname`) get no automatic
collision. **View > Show Compiled Collision** shows the collision of your last build.

## Model keys

| Key | Effect |
|---|---|
| `lod_scale` | Changes the distance at which the model switches to its simpler versions |
| `no_shadow` | `1` stops the model from casting shadows |
| `ground_lighting` | Lights the model from the ground with a flat colour |
| `iw8r_material` | Replaces every material of the model |
| `iw8r_mat:<material>` | Replaces one material of the model |
| `iw8r_spin`, `iw8r_bob` | Make the model spin or bob (see [Triggers and Behaviours](Triggers-and-Behaviours)) |
| `iw8r_anim` | Plays one of the game's animations on a `script_model` |

See [Entity Keys](Entity-Keys) for the complete list.

## Changing a model's materials

- Drag a material from the Materials browser onto a model in the camera. The model shows the material while you
  drag; drop it to keep it. This sets `iw8r_material`, which replaces every material of the model.
- **Tools > Replace One Material of the Selected Model** replaces a single material slot. **Model Info** lists the
  slots, each with a Replace button.

## Model Info

Press **Ctrl+Alt+I**, or right-click a model in the browser, to open **Model Info**. It lists where the model is used,
its size and bounds, its surfaces with their materials and triangle counts, every level of detail with the distance
at which it is drawn, and its bones and attachment points.

![Model Info](images/model_info.png)

## Placing many models

- **Tools > Scatter Models** places a number of models in a radius around a point.
- **Model Paint Mode** places models where you click, with random rotation and scale.
- **Tools > Scatter** places models by rules: by slope and material, with a density, a minimum spacing, tilt to the
  surface and a random seed. Rules can be saved as presets.
- **Tools > Drop Selection To Floor** sets selected objects onto the surface below them.

## Physics props

A `dynamic_prop` entity is a physics object: it rests until a player pushes or shoots it, then moves and falls. Use it
for traffic cones, bottles and other clutter.

## Destructible objects

**Primitives > Scripted Objects > Make Destructible** turns a model into an object that breaks after taking damage.

## Converting brushes to a model

**Brush > Convert Selection to Static Model** turns the selected brushes into one model with their materials, which is
useful for detailed shapes that should not affect the map's structure.
