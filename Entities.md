# Entities

Entities are the objects of a map that are not plain geometry: spawn points, lights, sounds, effects, triggers, models
and game mode objectives. Each entity has a **class**, such as `light` or `mp_tdm_spawn`, and a set of **keys** with
values.

## Placing entities

- Most entities are placed from a browser or a menu: models, prefabs, effects, sounds and spawns from the
  [[Asset Browsers|Asset-Browsers]], triggers and objectives from the **Primitives** menu.
- To place any other class, right-click in a 2D view and choose **Create entity here**, then pick the class.
- Brush entities, such as triggers and moving brushes, are made from selected brushes.

## The Entity inspector

Select an entity and press **N** (or open the **Entity** panel) to see its keys.

![The Entity inspector](images/overview.png)

- The top of the inspector describes the class and whether the build keeps it.
- Hover over a key to read its help: what it does, its value format and its default.
- Invalid values are highlighted.
- Required keys that are missing can be added with one click.
- Type a key and a value at the bottom and press **Add** to add a key; the key field suggests the keys the class
  supports.
- Lights have a dedicated group for colour, radius and cone.

Every change is a single undo step. Unknown keys are kept exactly as written.

**Help > Entity Class Reference** describes every entity class with its keys, and [[Entity Keys|Entity-Keys]] lists
the keys that IW8 Radiant adds.

## Connecting entities

Entities refer to each other with `target` and `targetname`: a trigger targets the door it opens, a teleporter
targets its destination.

- The 2D views draw a line for each connection.
- The **Links** panel shows all connections as a diagram. Broken links are shown in red. Click a node to select the
  entity; double-click to move the camera to it.
- **Ctrl+E** selects the entities connected to the selection, and **Ctrl+Shift+L** selects a whole chain.

![The Links panel](images/links.png)

## The Outliner

The **Outliner** lists every entity of the map grouped by class, with counts, a filter by class, name or key value, and
statistics about the map.

![The Outliner](images/outliner.png)

## Finding and replacing key values

**Ctrl+Shift+F** opens **Find / Replace Key Values**. Use it to find entities by a key value, to change a value on many
entities at once, or to replace one model with another throughout the map.

## Displaying entities

**View > Entity Display** shows entity names, facing arrows and model origins in the views.

## Checking entities

**Tools > Check Map** checks every entity against its class definition and reports missing required keys, invalid
values, links to entities that do not exist, spawns inside walls and more. The **Map Doctor** can fix many of these
problems for you. See [[Compiling and Deploying|Compiling-and-Deploying]].

![Check Map and Map Doctor](images/check_map.png)
