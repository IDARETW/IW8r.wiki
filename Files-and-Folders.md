# Files and Folders

## Your map

| File | Contents |
|---|---|
| `<name>.map` | The map itself: brushes, patches and entities, in a text format |
| `<name>.map.bak` | The previous version, written each time you save |
| `<name>.gsc` | Your own map script, if the map has one |
| Prefab `.map` files | Prefabs placed in the map; see [[Prefabs]] |
| `*.iw8mat.json` | Your own materials |
| `*.iw8snd.json` | Settings for your own sounds |

Keep the files of a map together in one folder. **File > Export > Export Map Package** collects everything a map needs into one
zip file.

## The editor's folders

### Settings

Settings are stored in `IW8Radiant.ini`, next to `IW8Radiant.exe`. Start the editor with `--safe-mode` (or hold Shift
while it starts) to run with default settings without changing the file. Delete the file to reset all settings.

### Data folder

The editor keeps its other data in `%LOCALAPPDATA%\IW8 Radiant\IW8 Radiant`:

| Folder | Contents |
|---|---|
| `autosave` | Automatic snapshots of unsaved maps |
| `crashes` | Crash reports |
| `stock_backup` | The original files of stock maps you installed edits for |
| `material_cache`, `model_cache`, `world_cache`, `stock_cache`, `vfx_cache`, `techset_cache`, `shader_cache` | Data read from the game, kept so that it loads quickly the next time |
| `thumbs`, `image_browser`, `sound_preview`, `menu_packs` | Thumbnails and previews for the asset browsers |

The cache folders can be deleted safely while the editor is closed; they are filled again when needed. Do not delete
`stock_backup` while an edited stock map is installed: it holds the files that **Restore Stock Map In Game** puts
back.

## The game's folders

| Folder | Contents |
|---|---|
| `mods\mw120r\maps\<map id>` | Your deployed maps |

Deploying keeps the previous version of a map, so **Compile > Revert Last Deploy** can restore it.

Edited stock maps replace the game's own files while they are installed. Install and restore them only with the
commands in **File > Stock Map**; see [[Editing Stock Maps|Editing-Stock-Maps]].
