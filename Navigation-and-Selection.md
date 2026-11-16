# Navigation and Selection

## Moving the camera

| Action | Input |
|---|---|
| Look around | Hold the right mouse button and move the mouse |
| Fly | Hold the right mouse button and use W, A, S, D; Q and E move down and up |
| Change the flying speed | Mouse wheel while flying |
| Frame the selection | End |
| Camera menu | Right-click without moving the mouse |

The camera menu offers commands for the spot under the cursor: select it, move the selection there, drop the
selection to the floor, add a shape model, enter a prefab, copy the position, and set the camera speed and field of
view.

### Camera bookmarks

**Ctrl+Shift+1** to **9** saves the camera position in a bookmark, and **Ctrl+1** to **9** returns to it. Bookmarks are
saved with each map.

## Working in the 2D views

| Action | Input |
|---|---|
| Pan | Drag with the right or middle mouse button |
| Zoom | Mouse wheel; zooming keeps the point under the cursor in place |
| Switch between top, front and side | Ctrl+Tab |
| Fit the view to the map | Home |

The 2D views show the grid with coordinates along the edges. Entities are drawn as boxes with an arrow for their
facing, and connections between entities are drawn as lines.

## The grid

| Action | Input |
|---|---|
| Set the grid size | `~` and 1 to 9 (0.5 to 256 units) |
| Larger or smaller grid | `]` and `[` |
| Turn grid snapping on or off | Ctrl+Alt+G |
| Snap the selection to the grid | Ctrl+Shift+G |
| Nudge the selection by one grid step | Alt+arrow keys |

The grid size and snapping are remembered between sessions.

## Selecting

| Action | Input |
|---|---|
| Select | Left click in the camera or a 2D view |
| Add to or remove from the selection | Shift+click |
| Select the object behind | Click the same spot again |
| Select a brush face | Ctrl+Shift+click |
| Select all | Ctrl+A |
| Select all of the same type | Shift+A |
| Invert the selection | I |
| Deselect | Esc |
| Select connected entities | Ctrl+E |
| Select a whole chain of linked entities | Ctrl+Shift+L |

When several objects overlap under the cursor, clicking the same spot again selects the next object behind; the
status bar shows, for example, "2 of 3 overlapping objects". Select All and Invert only affect visible objects.

**Edit > Select By Volume** uses a selected brush as a template: **Select Complete Tall** selects objects that lie
completely within the brush as seen from above, at any height; **Select Partial Tall** also selects objects that lie
partly within it; **Select Touching** selects objects that touch the brush; and **Select Inside** selects objects that
are completely inside it. Selection sets save a selection and restore it later.

## Moving, rotating and scaling

- Drag inside the selection in a 2D view to move it on the grid.
- Press **G** to show the gizmo in the camera, then drag its handles. **R** switches between moving and rotating,
  **T** switches to scaling, and **Shift+R** aligns the gizmo with the selected entity's own angles.
- While dragging the scale handle, an outline shows the size the selection will have when you let go.
- Press **Esc** during a gizmo drag to put the selection back.

![Scaling with the gizmo](images/scale_preview.png)

**Brush > Rotate 90**, **Flip**, **Arbitrary Rotation** and **Scale** transform the selection numerically. Texture
lock (**Shift+T**) keeps textures in place when brushes move, rotate or flip.

Number fields in dialogs and inspectors can be dragged with the mouse to change their value.

## Hiding objects

| Action | Input |
|---|---|
| Hide the selection | H |
| Hide everything else | Ctrl+H |
| Show everything | Shift+H |

**View > Region** limits the views to the selection or to the visible area of the top view, which helps on large
maps. Layers offer another way to hide and lock groups of objects.

## Clone, copy and delete

| Action | Input |
|---|---|
| Clone | Space |
| Delete | Backspace |
| Copy, cut, paste | Ctrl+C, Ctrl+X, Ctrl+V |
| Undo, redo | Ctrl+Z, Ctrl+Y |

Copy and paste work between maps: **File > Open in New Window** opens another map in its own window.

## Undo history

Undo is exact and remembers up to 1,024 steps. A whole drag is one step. The **Undo History** panel in the side bar
lists every step and what it changed; click a step to go back or forward to it.

## Measuring

Press **Alt+M** and drag in a 2D view to measure a distance. The length and the distance along each axis are shown.

## Custom shortcuts

**Edit > Hotkey Presets** switches between the IW8 Radiant defaults, the stock CoD Radiant layout and the
iw3xo-radiant layout. **Edit > Keyboard Shortcuts** changes individual keys. See [[Keyboard Shortcuts|Keyboard-Shortcuts]]
for the defaults.
