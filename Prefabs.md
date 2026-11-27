# Prefabs

A prefab is a saved group of objects that a map places as a single object. Edit the prefab once and every placement
updates. IW8 Radiant supports two kinds of prefabs:

- **Prefab bundles**: a folder that holds the prefab's brushes and entities with all their keys, an optional script,
  its own materials, models, sounds and effects, a title, a description, tags and parameters. Behaviour such as a door,
  a jump pad, an effect or a sound travels with the prefab.
- **Plain prefabs**: a single `.map` file with brushes and entities.

## The Prefabs browser

Open the **Prefabs** browser from the side bar. Bundles are listed first, then plain prefabs, each with a picture.
Hover over a bundle to read its description, tags and parameters, and use the search box to find prefabs by title,
tag or category.

![The Prefabs browser](images/prefab_browser.png)

Badges on a picture point out problems:

| Badge | Meaning |
|---|---|
| **FALLBACK** | The bundle will be built with its alternative contents |
| **LIMITED** | The bundle needs a feature that is not available and has no alternative contents |
| **MISSING** | The bundle uses a game asset that is not available |
| **CANNOT PLACE** | The bundle cannot be read; the tooltip explains why |

## Placing prefabs

Drag a prefab from the browser into the camera or a 2D view, or double-click it to place it in the middle of the
camera view. While you drag over the camera, the prefab follows the cursor.

A placed prefab is a single `misc_prefab` entity: one click selects it and the gizmo moves and rotates it. Each
placement of a bundle has its own placement id, so that the names inside two placements never clash; for example, two
doors placed from the same bundle never open each other.

A bundle made for walls turns to face out of the wall it is placed on, and **File > Prefabs > Rotate Selected Prefab**
turns a placement by the bundle's rotation step. On branch `feat/full-map-capability-pass`, rotating or scaling a prefab placement also transforms internal `iw8r_hinge`, `iw8r_door` slide vectors, `iw8r_jump` launch vectors, `iw8r_lift`/`iw8r_bob` offsets, `trigger_radius` radius/height, and `fx_origin` damage radii.

## Parameters

Select a placed bundle and open the **Entity** inspector. Above the keys it shows the bundle's title, description and
one field for each parameter, with its range and default. A value you set applies to this placement only; **Default**
removes it again.

![Parameters of a placed jump pad](images/bundle_panel.png)

## Editing a prefab

- **Edit > Enter Prefab** (Ctrl+Shift+E) opens the selected prefab for editing.
- **Edit > Leave Prefab** (Ctrl+Shift+Q) returns to your map, and every placement shows the change.
- **Explode Selected Prefab** replaces a placement with its loose contents.
- **Make Selected Prefab Unique** copies the prefab for this placement only, so you can change it without affecting
  the others. Save the map first.
- **Open Bundle Folder of Selected Prefab** shows the bundle's folder in Explorer.

## Creating prefabs

Select the brushes and entities and choose **File > Save Selection As Prefab**. Enter a title, description, category
and tags. The dialog lists everything that will travel with the prefab: the brushes and entities, your own material,
model, sound and effect files, the game assets it needs, and linked objects outside the selection that you can add.

![Save Selection As Prefab](images/prefab_save_dialog.png)

The bundle is saved in your prefab folder (**Edit > Preferences**) or in a `prefabs` folder next to your map, and
the selection is replaced by one placement of the new prefab.

**File > Convert Plain .map Prefab To Bundle** turns an existing plain prefab into a bundle.

## Sharing prefabs

- **File > Export Prefab Bundle As Zip** saves a bundle as a zip file.
- **File > Import Prefab Bundles From Zip** adds the bundles in a zip file to your prefab folder. Existing bundles are
  never replaced.

## Included bundles

| Bundle | Contents |
|---|---|
| **Jump pad** | A manhole cover, a trigger that launches players, a pulse effect and a hum. Parameter: launch speed. |
| **Stock door, painted wood, single** | The game's own wooden door, which opens and closes when used. |

## Authoring bundles by hand

A bundle is a folder named `<name>.iw8prefab`:

```
<name>.iw8prefab/
  prefab.json      the description of the bundle (required)
  prefab.map       the contents (required)
  thumb.png        a picture for the browser (optional)
  script.gsc       a script (optional)
  fallback.map     alternative contents (optional)
  materials/       your own materials and their images
  models/          your own models
  sounds/          your own sounds
  effects/         your own effects
```

The most useful fields of `prefab.json`:

| Field | Meaning |
|---|---|
| `format` | Always `"iw8r-prefab-1"` (required) |
| `id` | A unique name of lower-case letters, digits and underscores (required) |
| `title`, `description`, `category`, `tags` | What the browser shows |
| `placement.surface` | `floor`, `wall`, `ceiling` or `free` |
| `placement.yaw_step` | The rotation step in degrees |
| `parameters` | The fields shown in the inspector (see below) |
| `script.entry` | The function started for each placement; `prefab_main` by default |

A parameter has a `name`, a `label`, a `type` (`number`, `choice`, `material` or `text`), a `default`, and for numbers
a `min` and `max`. Its `apply` field says what it changes: `{"selector": "<entity>", "key": "<key>", "template":
"... {<name>} ..."}` sets a key on an entity inside the prefab, and `{"material": "<material>"}` replaces a material.

### Prefab scripts

A bundle's script is written once and runs for every placement:

- Every function name starts with `prefab_`.
- `prefab_main(inst)` is started once per placement. `inst.origin` and `inst.angles` give the placement's position.
- `iw8r_pname(inst, "door")` returns the name that the prefab's entity `door` has in this placement.
- `iw8r_trigger(name)` returns an object you can wait on for a trigger (see [[Scripting]]).

```
prefab_main(inst)
{
    wait 0.05;
    lamp = getent(iw8r_pname(inst, "lamp"), "targetname");
    // ...
}
```
