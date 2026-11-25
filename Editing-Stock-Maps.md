# Editing Stock Maps

IW8 Radiant can open the game's own multiplayer maps, change them, rebuild them and install the result into the
game. The original files are kept, so you can restore a map at any time.

## Opening a stock map

Choose **File > Open IW8 Stock Map** (**Ctrl+Shift+O**) and pick a map. The map's entities become your document, and
its world and props are drawn as a textured reference that you cannot change directly.

![A stock map open in Game Lighting with the Stock Map panel](images/stock_panel_window.png)

- Props load over the first moments after opening; props that are still loading are drawn as amber boxes.
- **View > Game Lighting** (Ctrl+Alt+L) shows the map as the game draws it.
- Large Warzone maps keep most of their world in streamed tiles. Fly to the area you want to work on and use
  **File > Stock Map > Load Streamed World Around Camera** to load the detailed world there.

The first time you open a map, IW8 Radiant reads its data from the game, which can take a moment. Later it opens
quickly.

## What you can change

All of these edits show in the editor immediately. They reach the game when you rebuild and install the map.

### Entities and spawns

- Change, move, add and delete entities as in your own maps.
- **File > Stock Map > Edit Compiled Spawns** turns the map's spawn points into entities you can move, add and
  delete.

### Adding objects

- Place any stock model as a `script_model`, even one from another map: it is copied into the map when you rebuild.
- Draw new brushes and patches. They are built into a model with collision when you rebuild.

### Hiding props

Draw a brush around the props, select it and choose **File > Stock Map > Hide Stock Props In Selection**. The props
disappear from the view and from the rebuilt map. **Show All Stock Props** brings them back. The helper brush is not
built into the map; delete it when you are done.

A single prop can also be turned into an editable model: it keeps its place, its size and the distance up to which
the game draws it.

### Removing world geometry

Draw a brush around walls or floors and make it an `iw8r_remove_world` entity. The world geometry inside it disappears
from the drawing and the collision. Set `render` to `0` to keep it visible (an invisible passage), or `collision` to
`0` to keep it solid (an invisible wall).

### The Stock Map panel

The **Stock Map** panel in the side bar edits the map's look while you watch:

- **Sun**: colour, intensity and direction;
- **Sky**: use the sky of another stock map;
- **Retexture**: replace world materials with other materials of the same kind;
- **Remove World Geometry**: manage removal boxes.

![Editing the sun of a stock map](images/stock_panel_sun_red.png)

The same changes are available from **File > Stock Map > Relight Stock Map Sun**, **Relight Stock Map Sky** and
**Relight Stock Map (Fog / Vision)**, and through worldspawn keys (see [Entity Keys](Entity-Keys)).

## Rebuilding and installing

1. **File > Stock Map > Rebuild Stock Zone** writes the changed map. This takes a few seconds, and the result is
   checked with the game's own loaders. The Console shows the result.
2. Close the game.
3. **File > Stock Map > Install Edited Stock Map Into Game** shows the files it will replace and installs the edited
   map. The original files are kept in a backup folder (see [Files and Folders](Files-and-Folders)).
4. Start the game and play the map as usual.

**File > Stock Map > Restore Stock Map In Game** removes the edit and puts the original files back.

Always install and restore with these commands. Do not copy, rename or delete the files in the game folder by hand:
a stray file can stop the game from loading the map at all.

## Comparing and patching

**File > Compare With Map** shows what differs between the open map and another map: entities added, removed or
moved, changed keys and changed brushes. **Save Patch** saves the differences, and **File > Apply Map Patch** applies
them to another copy. This works with any map.

## Turning the reference into editable objects

- **View > Stock Reference to Model** turns the stock geometry inside the selection into a model of your own.
- **View > Stock Reference to Brushes** turns it into brushes.

## Limitations

- New props are added as `script_model` entities, and new brushes as models with collision.
- An edited stock map keeps its name and replaces the original in the game while it is installed.

See also [[Warzone]] for loot, buy stations and vehicles on Warzone maps.
