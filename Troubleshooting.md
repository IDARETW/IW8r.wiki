# Troubleshooting

## The editor

**The editor does not start, or starts with a broken layout.**
Hold Shift while the editor starts, or start it with `--safe-mode`. It then runs with default settings and saves
nothing. If that works, delete `IW8Radiant.ini` next to `IW8Radiant.exe` to reset your settings.

**The editor crashed.**
A crash report is written to `%LOCALAPPDATA%\IW8 Radiant\IW8 Radiant\crashes`, and the status bar names it the next
time the editor starts. Please attach the `.txt` report when you report the problem.

**I lost unsaved work.**
Unsaved changes are saved every few minutes. Use **File > Autosave History / Recover** to open a snapshot. To see what
changed since your last save, use **File > Compare With Last Saved Backup (.bak)**.

**The game is not found.**
Open **Help > First-Run Setup** and press **Detect**, or choose the folder that contains `game_dx12_ship_replay.exe`
with **Browse**. See [First-Run Setup](First-Run-Setup).

**The first time I open a stock map or a browser, it takes a while.**
The editor reads the data from the game once and keeps it in its cache. Later it opens quickly.

**Textures look blurry at first.**
Textures load in the background and become sharp within a few moments.

## Building

**The build stops with an error.**
The Compile panel names the problem. Double-click a line to go to the object or script line it refers to. Run
**Tools > Check Map** before building; the **Map Doctor** fixes many problems automatically.

**The map leaks.**
Use **Tools > Leak Check** to draw the path from inside the map to the void, then close the gap.

**Some textures are grey or models are missing in the built map.**
The cache was still being filled during the build. Build again.

**Script errors.**
Double-click the error line in the Compile panel. The **Script** panel opens at the line in your own
script.

**The deploy is refused.**
The message names the file that is in use. This is usually the map the game has loaded: load another map in the game
first, or close the game.

**The map is too large for the game.**
Open the **Build Budget** panel to see which limit is exceeded, then reduce the images, models or geometry concerned.

## In the game

**F5 does not start the game.**
Check the **Launch exe** in **Help > First-Run Setup**. The stock executable cannot load custom maps; a client that
supports them is needed. The Compile panel lists each F5 step and shows where it stopped.

**The map is not in the game's map list.**
Make sure the map was deployed (Ctrl+F7) and that the game was started with a client that supports custom maps.

**I spawn in the wrong place, or the map does not load in a game mode.**
Check that the map has spawns for that mode. **Tools > Check Map** lists missing spawns, and the **IW8 Spawns** panel
shows the spawns of each mode. See [Spawns and Game Modes](Spawns-and-Game-Modes).

**An edited stock map is invisible or its minimap is blank.**
Restore the map with **File > Stock Map > Restore Stock Map In Game**, then install it again with **Install Edited
Stock Map Into Game**. Never copy, rename or delete the zone files in the game folder by hand.

**The sky is grey in the game.**
The haze covers the sky. Raise `fogSkyMinAngle` and `fogSkyMaxAngle` in **Compile > Vision Editor**, or remove them
to use the haze preset's values; see [Sky, Fog and Atmosphere](Sky-Fog-and-Atmosphere). The build and
**Tools > Check Map** warn when the haze hides most of the sky.

**The lighting in the game differs from the editor.**
Compare with **View > Game Lighting**, which draws the map the way the game does. If the map uses baked lighting,
rebuild it after changing lights. See [[Lighting]].

## Logs

- The **Console** panel shows the editor's log.
- The Compile panel shows the log of the last build.
- **Compile > Show Replay Log** shows the game's own log.

## Reporting a problem

Open an issue on the [repository](https://github.com/IDARETW/IW8r/issues) with:

- what you did and what happened;
- the crash report or the relevant part of the log;
- if possible, a small map that shows the problem.
