# Frequently Asked Questions

### Which game does IW8 Radiant work with?

The PC version of Call of Duty: Modern Warfare (2019), game build Replay 1.20 (`game_dx12_ship_replay.exe`). IW8 Radiant reads the game's assets from your own
installation; no game files are included with the editor.

### Do I need the game to use the editor?

The editor needs the game's files to show stock materials, models, effects and sounds and to build maps. The game does
not have to be running while you edit or build.

### Can the stock game load my maps?

No. The stock executable cannot load custom maps. To play your maps, start the game with a client that supports
custom maps. See [[First-Run Setup|First-Run-Setup]].

### Can I open maps from other Radiant editors?

IW8 Radiant reads and writes Radiant `.map` files, so brushes, patches and entities from other Radiant-based editors
open. Entity classes, materials and models must exist in this game; **Tools > Check Map** lists anything that does not.

### Can I edit the game's own maps?

Yes. Open them with **File > Open IW8 Stock Map**, change them, rebuild them and install them into the game. The
original files are kept, and **Restore Stock Map In Game** puts them back. See
[[Editing Stock Maps|Editing-Stock-Maps]].

### Can I make a Warzone map?

Yes. A small Warzone map with loot, buy stations and vehicles can be built from your own map, and the stock Warzone
maps can be edited. See [[Warzone]].

### Do I need to write scripts?

No. Doors, lifts, teleporters, jump pads, damage zones, spinning and bobbing objects, audio zones and many other
behaviours are set with entity keys. You can add your own script for anything else. See
[[Triggers and Behaviours|Triggers-and-Behaviours]] and [[Scripting]].

### Can I use my own textures, models and sounds?

Yes. Create materials from your own images, import models in OBJ, glTF or GLB format, and use your own sounds. They are built
into your map. See [[Custom Materials|Custom-Materials]], [[Models]] and [[Sound]].

### How do I share a map?

Use **File > Export > Export Map Package** to save the map with everything it needs as a zip file. Other mappers open
it with **File > Import Map Package**. To share the built map with players, share its deployed folder from the game's
custom map folder; see [[Files and Folders|Files-and-Folders]].

### Can I use the editor from another computer?

Yes, with the web interface. See [[Web Interface|Web-Interface]].

### Where are my settings stored?

In `IW8Radiant.ini`, next to the editor. Other data is kept in `%LOCALAPPDATA%\IW8 Radiant\IW8 Radiant`. See
[[Files and Folders|Files-and-Folders]].

### The editor uses a lot of disk space. What can I delete?

The cache folders in `%LOCALAPPDATA%\IW8 Radiant\IW8 Radiant` can be deleted while the editor is closed. They are
filled again when needed, which makes the next start slower. Keep `stock_backup` while an edited stock map is
installed.

### Is IW8 Radiant affiliated with Activision or Infinity Ward?

No. IW8 Radiant is a community project and is not affiliated with or endorsed by Activision or Infinity Ward.
