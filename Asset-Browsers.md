# Asset Browsers

The side bar on the left of the window opens a browser for each kind of asset in the game. All browsers share the
same layout:

- a **header** with the number of items, a favourites star and a menu of extra commands;
- a **search** box;
- a **filter** menu with categories and their counts, plus Recent, Loops and In this map where they apply;
- the **list** of assets;
- a **details** strip with information and actions for the selected item.

Thumbnails and details come from a menu cache that IW8 Radiant builds once on your computer (see
[[Installation]]), so the browsers open instantly.

## Materials

Every material of the game as a thumbnail grid. Filter by type and kit, apply a material to the selection, apply it
to selected faces, replace it throughout the map, or open its information. See
[[Materials and Textures|Materials-and-Textures]].

![The Materials browser](images/panel_materials.png)

## Models

More than 6,000 models with a category filter and a shaded preview. **Place** puts the model in the map, **3D** opens a
preview window, and **Info** opens Model Info. See [[Models]].

![The Models browser with a model selected](images/panel_models_selected.png)

## Prefabs

Your prefab bundles and plain prefabs with pictures, a category filter and the recently used ones. **Place**, **3D**,
**Open** and **Folder** act on the selected prefab. See [[Prefabs]].

![The Prefabs browser](images/panel_prefabs.png)

## Effects

More than 1,000 effects in a folder tree, with their kind, whether they loop and how long they last. The selected
effect plays in a preview, and **Place fx_origin** adds it to the map. See [[Effects]].

![The Effects browser](images/panel_effects.png)

## Sounds

More than 11,000 sound aliases. Every row can be played, loops are marked, and the details strip shows the length,
the number of variants and a waveform. **Place speaker** adds a sound emitter. See [[Sound]].

![The Sounds browser playing a sound](images/panel_sounds_selected.png)

## Images

The game's images as a thumbnail grid with a type filter, their format and size.

![The Images browser](images/panel_images.png)

## Spawns

The spawn points of your map grouped by game mode. **Add one here** places a spawn of the selected kind, and
**Select all** selects every spawn of that kind. See [[Spawns and Game Modes|Spawns-and-Game-Modes]].

![The Spawns panel](images/panel_iw8_spawns.png)

## Undo History

Every step of your edit history with what it changed. Click a step to go back or forward to it, search the history,
or select the objects a step touched.

![The Undo History panel](images/panel_undo_history.png)

## Map Check

The findings of **Check Map** grouped by kind, with **Fix** for the problems that can be fixed automatically and
**Go to** to jump to the object. See [[Compiling and Deploying|Compiling-and-Deploying]].

![The Map Check panel](images/panel_map_check.png)

## Information windows

| Window | Opens with | Shows |
|---|---|---|
| **Material Info** | Ctrl+Alt+M, or right-click a material | Kind, surface type, images and where it is used |
| **Model Info** | Ctrl+Alt+I, or right-click a model | Size, materials, levels of detail and where it is used |
| **Effect Info** | Right-click an effect | Emitters, run time, materials, sounds and a particle preview |

![Effect Info](images/effect_info.png)

## Asset tools

- **Tools > Asset Usage** lists everything your map uses, by kind, and the files in your map folder that nothing uses.
- **Tools > Asset Availability Audit** checks which game assets can be used in builds and refreshes the browsers.
- **Tools > Cache Manager** shows the cache sizes and lets you purge them, limit their size or move them.

![Asset Usage](images/asset_usage.png)
