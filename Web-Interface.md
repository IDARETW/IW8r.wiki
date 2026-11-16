# Web Interface

IW8 Radiant can serve the editor to a web browser. The browser works on the same live map as the editor window: both
share one undo history, and each side sees the other's edits immediately.

## Starting the server

Choose **Tools > Web Server**, then open `http://127.0.0.1:8780` in a browser on the same computer.

**Tools > Web Server Settings** sets:

- the port (8780 by default);
- whether other computers on your network may connect;
- a user name and password, required for connections from other computers;
- HTTPS, with your own certificate.

Connections from other computers are off by default. Allow them only on a network you trust, and always set a
password first. Repeated failed sign-ins lock the account for a while.

## The page

### Menu bar

The page shows the editor's own menus, with their check marks and shortcuts. **Find a command** searches every
command; press Enter to run the first match. Commands that would open a dialog on the editor's screen are greyed out,
with the reason.

These dialogs open as forms in the page instead:

| Menu | Forms |
|---|---|
| Compile | Sun and Sky, Atmosphere, Lightmap Bake Settings, Map Info, Vision Editor, Compile Options and Build Budget |
| Tools | Game Modes, Check Map (with the automatic fixes) |
| Edit | Preferences (editing, build and F5 settings), Surface, Undo History |
| View | Layers |

Change what you want, then press **OK** or **Apply**. Only the changed fields are written, as one undo step.

### Views

| View | Description |
|---|---|
| **Top, Front, Side** | Drawn in the browser. Drag to pan or move the selection, use the wheel to zoom, click to select. |
| **3D** | A simple 3D view drawn in the browser |
| **Editor view (live)** | The editor's own camera, drawn by the editor for your browser |

In the live editor view, drag to look around, use W, A, S, D, Q and E to fly (hold Shift to go faster), the wheel to
move forward and back and the right button to slide. Click to select; Ctrl+click selects a face, and Ctrl+Shift+click
adds another face. The View menu's camera modes, Lit Preview and Game Lighting apply to this view.

On Warzone maps, the detailed world loads around the browser's camera while you fly in the live view.

### Building

- **Draw brush**, then drag a rectangle in the Top, Front or Side view: this creates a brush with the current material,
  64 units deep.
- A selected brush has a handle on each side of its box. Drag one to resize the brush.
- Clone, delete, copy, paste and rotate are in the page's **Edit** and **Brush** menus.
- With the **Vertices** or **Edges** tool, the selected brushes show a handle on every corner or edge in the 2D views.
  Drag a handle to move it; faces always stay flat, and a move the brush cannot take is refused with the reason.
  Selected patches show their control points with the Vertices tool.

### Entities and assets

- Type a class name under the entity list and press **Place** to create a point entity. It is placed on the surface at
  the centre of the live view, or at the centre of the 2D view.
- The **Inspector** edits, adds and removes keys. It shows what the class is, the help for each key, which keys are
  required, and what Check Map reports about the entity.
- The **Assets** panel applies a material when you click it, and places a model, effect, sound or prefab. The **i**
  button shows the information of a material, model or effect.
- The **Log** panel shows the editor's console.

## Setting a password from the command line

```bash
IW8Radiant.exe --set-web-credentials <user name>
```

The password is read from the standard input and must have at least 8 characters. It is stored as a salted hash.
