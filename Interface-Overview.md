# Interface Overview

![The IW8 Radiant window](images/overview.png)

## The main areas

| Area | Location | Purpose |
|---|---|---|
| **Menu bar and toolbar** | Top | Commands, the current material, and buttons for the most common tools |
| **Camera** | Centre | The 3D view of your map |
| **Grid** | Right of the camera | The 2D view: top (XY), front (XZ) or side (YZ) |
| **Inspectors** | Right | Entity, Surface, Layers, Outliner and Links |
| **Side bar** | Left edge | Icons that open the asset browsers and panels |
| **Bottom panel** | Below the camera | Console, Compile, game log, Build Budget, Script and Live Link |
| **Status bar** | Bottom | Grid size, selection size and messages |

### The toolbar

![The main toolbar](images/toolbar.png)

The toolbar holds New, Open, Save, Undo and Redo, the gizmo mode, the Textured and Lit views, Build, Play Game, the
walkthrough preview and the web server. The **Material** field above it shows the current material, which new brushes
receive. **View > Customize Toolbar** lets you choose and order the buttons.

### The side bar

The narrow strip of icons on the left opens panels in the side section next to the views. Click an icon to open its
panel and click it again to close it. One panel is open at a time, and the side section keeps the width you give it.

The first group of icons opens the [[Asset Browsers|Asset-Browsers]]: Materials, Models, Prefabs, Effects, Sounds,
Images and Spawns, as well as the Undo History and the Map Check panel.

The second group brings a tab of the bottom panel to the front. Clicking the icon of the tab that is already in front
folds the bottom panel away.

![The side bar with the Materials browser open](images/side_panel.png)

### The bottom panel

| Tab | Contents |
|---|---|
| **Console** | Every message of the editor, with filters by level and text |
| **Compile** | The progress and result of builds, and Map Info |
| **Replay Log** | The game's own log files |
| **Build Budget** | Your map compared with the game's limits |
| **Script** | The map script editor |
| **Live Link** | The connection to the running game |

**Ctrl+J** shows or hides the bottom panel. Building with F7 brings the Compile tab to the front automatically.

### The inspectors

- **Entity**: the keys of the selected entity, with help for each key. See [[Entities]].
- **Surface**: texture alignment for the selected faces. See [[Materials and Textures|Materials-and-Textures]].
- **Layers**: show, hide and lock groups of objects.
- **Outliner**: every entity of the map by class, with a filter and map statistics.
- **Links**: the connections between entities. See [[Entities]].

## Arranging the window

Every panel can be dragged to another place, docked as a tab, or floated as a separate window. Every panel can also
be shown or hidden from the **View** menu.

- **View > Reset Panel Layout** restores the default layout.
- **View > Four-View Layout** shows the camera with top, front and side views at the same time.
- **View > Workspaces** saves the current layout under a name. **Alt+Shift+1** to **9** switch between saved
  workspaces.

![The four-view layout](images/four_view.png)

## Appearance

**View > Theme** offers Dark, Light and Midnight (high contrast) themes, and an accent colour. Short notifications
for warnings and errors appear in the corner of the window; **View > Toggle Toasts** turns them off.

## Getting help

| Command | Shortcut | What it does |
|---|---|---|
| **Help > Keyboard Shortcuts** | F1 | Lists every shortcut, with search |
| **Help > Search Help** | Shift+F1 | Searches the user guide, the tutorial and the entity reference |
| **Help > Command Palette** | Ctrl+Shift+P | Runs any menu command by typing its name |
| **Help > Entity Class Reference** | | Describes every entity class and its keys |
| **Help > First Map Guide** | | Guides you through your first map |

![The Command Palette](images/command_palette.png)
