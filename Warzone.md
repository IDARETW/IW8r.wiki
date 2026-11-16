# Warzone

IW8 Radiant supports the Warzone game type on your own maps and edits the stock Warzone maps.

## Game mode presets

**Tools > Game Modes** lists game mode presets. A preset combines a game type with its settings. The list includes the
six core game types, the Warzone variants Trios, Quads, Stimulus Solos and Blood Money, and two presets for small maps.

![Game mode presets](images/game_modes.png)

| Action | Effect |
|---|---|
| **Use for F5** | F5 starts this game mode and applies its settings |
| **Carry in this map** | The map applies the mode's settings itself every time it starts |
| **Save as my preset** | Saves your own preset |
| **Delete** | Deletes one of your own presets |

### Mode rules

A preset can change how its mode plays for every player: maximum health, movement speed, a single weapon instead of
the loadout, and infinite ammunition. For example:

```
health=50; speed=1.2; weapon=iw8_pi_golf21_mp; ammo=infinite
```

Rules take effect when the preset is carried in the map.

## Warzone on your own map

1. In **Tools > Game Modes**, pick **Warzone on a small map** and press **Carry in this map**.
2. Choose **Insert Warzone start entities**. Eight starting spawns and a pre-match area are placed in the middle of the
   top view. Move the spawns onto the floor.
3. Add loot, buy stations and vehicles as described below.
4. Build the map. It is listed for the Warzone game type.

A small Warzone map has no circle, no Gulag and no plane.

### Loot

Place `iw8r_loot_point` entities where loot should appear. Set `loot_cluster` to `cache` for a supply box. The loot
points of your map form a loot zone; the worldspawn key `iw8r_loot_zone` names the zone (`map_quarry` by default),
which decides which items appear. To create several loot areas, draw `iw8r_loot_cluster` and `iw8r_loot_zone` brush
entities around groups of points. The worldspawn key `iw8r_no_loot 1` removes all loot.

### Buy stations

Place a `scriptable` entity and set its `scriptable` key to `br_plunder_box`.

### Vehicles

Place vehicle spawn entities: `script_struct_mp_atv`, `script_struct_mp_tacrover`, `script_struct_mp_jeep`,
`script_struct_mp_cargotruck` or `script_struct_mp_littlebird`. The build copies the vehicle into your map.

## Editing stock Warzone maps

The stock Warzone maps open and rebuild like any other stock map (see [[Editing Stock Maps|Editing-Stock-Maps]]). In
addition:

- **File > Stock Map > Edit Loot Points** turns the map's loot points into entities you can move, copy and delete.
  Verdansk has more than 23,000 of them. A point moved out of its area joins the area it is moved into.
- **File > Stock Map > Edit Placed Objects** turns the buy stations into entities. Move one, copy one to add another
  station, or delete one to remove it. Signs, fences and other placed objects can be moved too.
- Vehicle spawns are ordinary entities that you can copy, move and delete.
- New `iw8r_loot_cluster` and `iw8r_loot_zone` brush entities add loot areas to the map.

![Loot points on a Warzone map](images/loot_points.png)

![A buy station selected](images/buy_stations.png)

For large maps such as Verdansk, use **File > Stock Map > Load Streamed World Around Camera** to load the detailed
world around the area you are working on.
