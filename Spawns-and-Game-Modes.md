# Spawns and Game Modes

## Spawn points

Players appear at spawn points. Each game mode uses its own spawn classes, and most modes also need a start spawn for
each team at the beginning of a match.

### Placing spawns

- Open the **Spawns** panel from the side bar. Spawns are grouped by game mode; select a kind and press
  **Add one here** to place one in the middle of the view.
- Spawn points are drawn as player-sized boxes (32 by 32 by 72 units) with an arrow showing the direction the player
  faces. Rotate them so that players face into the map.

### Generating spawns

**Tools > Generate Spawns** creates a complete spawn set over the walkable floors of your map. Free-for-all, team and
Domination spawns are spread evenly, and the start spawns of the two teams are placed on opposite sides.

### Checking spawns

**Tools > Check Map** warns when:

- a start spawn can see the other team's start spawns;
- two spawns are closer than 128 units;
- the two teams' start spawns are too close together;
- a spawn is inside a wall or not standing on the floor.

**View > Heat Map > Spawn Density** colours the top view by how crowded the spawns are, so you can see areas with too
many or too few.

![The spawn density heat map](images/heatmap_spawns.png)

## Game mode objectives

**Primitives > Game Modes** inserts the objects a game mode needs, ready to move into place:

| Template | Contents |
|---|---|
| **Domination** | Three flags, A, B and C |
| **Hardpoint** | Hardpoint zones |
| **Search and Destroy** | Two bomb sites and the bomb |
| **Capture the Flag** | A flag, trigger and capture zone for each team |
| **Spawn sets** | Spawns for the core modes |
| **Match Cameras** | The camera used at the end of a match |

Resize the trigger volumes to fit your map.

## Which modes your map supports

After each build, IW8 Radiant lists the game modes your map supports, so that the game offers the map in those modes.
A mode is listed when the map contains what it needs:

| Mode | Required |
|---|---|
| Team Deathmatch | Two team spawns and a start spawn for each team |
| Free-for-all | Two free-for-all spawns |
| Domination | Domination spawns, both start spawns and the three flags |
| Hardpoint (`koth`) *(branch `feat/full-map-capability-pass`)* | Hardpoint spawns and Hardpoint zone triggers |
| Search and Destroy | Attacker and defender spawns, two bomb sites, the bomb and its pickup trigger |
| Capture the Flag | Spawns, both start spawns, and a flag, trigger and zone for each team |

The build log shows the result in a line starting with `game types:`. To add other modes yourself, such as Kill
Confirmed, open **Map Info** in the Compile panel and add them to **Game modes**.

## Game mode presets

**Tools > Game Modes** offers presets that combine a game type with its settings, including the core modes and the
Warzone variants. Choose a preset to use it with F5, or store it in the map so that the map always starts in that
mode. See [[Warzone]] for details.

![Game mode presets](images/game_modes.png)

## Bots and traversals

Bots move on a navigation mesh that the build creates from your map's floors. For drops, climbs, gaps and ladders they
need a traversal: **Primitives > Traversal For Bots** places a start and end node with one of the game's traversal
animations. Move the start node to the edge where the bot begins and the end node to where it lands.

**View > Show Navigation** displays the navigation mesh of your last build.

## Callout zones

**Primitives > Triggers > Callout Zone** creates a callout volume that names an area of your map, such as "Courtyard"
or "Tower". Check Map warns about bad names, empty volumes and overlapping zones.
