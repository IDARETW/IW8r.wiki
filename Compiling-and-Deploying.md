# Compiling and Deploying

Compiling turns your map into the game's own zone files. Deploying installs those files into the game's custom map
folder, so the game can load the map.

## Commands

| Command | Shortcut | What it does |
|---|---|---|
| **Compile > Compile Map** | F7 | Builds the map and checks every zone it writes |
| **Compile > Compile IW8 Extraction Only** | Shift+F7 | Runs only the first step of the build |
| **Compile > Compile Map and Deploy** | Ctrl+F7 | Builds the map and installs it into the game |
| **Compile > Build, Deploy and Play in Game** | F5 | Builds, installs, starts the game and loads the map |
| **Compile > Revert Last Deploy** | | Restores the previously installed version of the map |

## What happens during a build

1. **Extraction**: the editor compiles your map's brushes, patches, models, lights and entities.
2. **Preflight**: the build checks for problems that would stop the map from working in the game, such as missing
   materials or models, script errors and missing spawns.
3. **Zones**: the map is written as the game's zone files, together with its materials, images, models, sounds,
   effects, collision, lighting and script.
4. **Validation**: every zone is loaded with the game's own loaders to make sure the game can read it.

The **Compile** panel shows each step. Warnings are listed but do not stop the build; errors do. When the build
finishes, the panel shows a report of what the map contains, by type and size, and what changed since the last build.

![The Compile panel](images/bottom_compile.png)

If nothing changed since the last successful build, the zones are reused and the build finishes in seconds.
**Compile > Force Full Rebuild** builds everything again.

## Map Info

**Map Info** in the Compile panel sets what the game shows about your map:

- title and description;
- the minimap scale and, if needed, the compass rotation;
- the distance between ladder rungs;
- the exposure;
- the game modes the map supports (see [[Spawns and Game Modes|Spawns-and-Game-Modes]]).

![Map Info](images/map_info.png)

**Compile > Set Loadscreen From Camera** creates the loading screen picture from the current view.

## Build options

The Compile panel also holds the build options:

| Option | Effect |
|---|---|
| **Bake lightmaps** | Bakes sky and bounced light (see [[Lighting]]) |
| **Occlusion bake** | Lets the game skip drawing what is hidden behind walls |
| **Stock textures** | Builds stock materials from the game's own images |

**Edit > Preferences > Build: collision** chooses how collision is stored: automatically, in one piece, or as the game's
streamed tiles. Large maps (wider than 20,000 units) use streamed tiles automatically, like the game's own large maps.
The worldspawn key `iw8r_collision` sets it for one map.

## Checking your map

### Check Map and Map Doctor

**Tools > Check Map** lists problems before you build: spawns inside walls, missing models, links to entities that do
not exist, missing required keys, light budget problems, spawn placement issues and more. The **Map Doctor** fixes many
of them: select findings and press **Fix Selected**, or **Fix All**. Fixes are never applied without your
confirmation.

The **Map Check** panel in the side bar shows the same findings grouped by kind, with **Go to** for each one.

![Check Map](images/check_map.png)

### Leak Check

**Tools > Leak Check** draws the path from inside your map to the void when the map is not sealed. Close the gap and
check again.

### Build Budget

The **Build Budget** panel compares your last build with the game's limits: image memory, the largest image, world
triangles, static models, entities, lights and script size. Each limit is shown as a bar in green, amber or red.

![The Build Budget](images/build_budget.png)

### Zone Dependencies

**Compile > Zone Dependencies** lists the game files your map relies on.

## Deploying

**Ctrl+F7** builds the map and installs it into the game's custom map folder. You can deploy while the game is
running, except while the game has this map loaded. Every deploy keeps the previous version, and
**Compile > Revert Last Deploy** restores it.

## Sharing your map

**File > Export > Export Map Package** saves a zip file with the map, its prefabs, your own materials and models, and its
other files, such as the loading screen and camera paths. **File > Import Map Package** opens such a package.

## Building from the command line

`IW8Radiant.exe --compile <map> --out <folder>` builds a map without opening the window. See
[[Command Line|Command-Line]].
