# Triggers and Behaviours

IW8 Radiant can add many common gameplay behaviours to a map without any scripting: you set a key on an entity, and
the build writes the script for you.

## Triggers

A trigger is an invisible volume that reacts to players. **Primitives > Triggers** creates one around the selection,
or a 128-unit box if nothing is selected:

| Trigger | Fires when |
|---|---|
| **Multiple** | A player enters the volume, as often as it happens |
| **Hurt** | A player is inside; damages the player |
| **Use** | A player inside presses the Use key |
| **Use touch** | A player touches it and presses the Use key |
| **Radius** | A player comes within a radius and height of a point |

### Use triggers with a hint

Add the key `hint` to a `trigger_use` with the text players should see, for example
`Press ^3[{+activate}]^7 to open the gate`. The text is shown while a player stands in the trigger.

## Behaviour keys

| Key | Set it on | Behaviour | Example value |
|---|---|---|---|
| `iw8r_spin` | A model or brush model | Spins once every N seconds | `4` |
| `iw8r_bob` | A model or brush model | Moves up and down: distance and period | `16 2` |
| `iw8r_teleport` | A trigger | Teleports players to the `script_origin` with this name | `tp_exit` |
| `iw8r_jump` | A trigger | Launches players with this velocity | `0 0 700` |
| `iw8r_damage` | A trigger | Damages players inside: amount and interval | `10 1` |
| `iw8r_lift` | A brush model | Moves up, waits and returns: height, time and wait | `128 2 2` |
| `iw8r_door` | A brush model | Opens as a door | `rotate 90 1 3` |
| `iw8r_anim` | A `script_model` | Plays one of the game's animations | |
| `iw8r_vision` | A trigger | Changes the vision of players inside | |

Brush models that move need a `targetname`.

### Doors

1. Select the door brush and turn it into a `script_brushmodel` with a `targetname`.
2. Set `iw8r_door`:
   - `rotate <angle> [time] [hold]` swings the door open and closes it after `hold` seconds;
   - `slide <x> <y> <z> [time] [hold]` slides it;
   - `hinge <angle> [time]` swings it open and keeps it open.
3. Add a `trigger_use` or `trigger_multiple` with its own `targetname` whose `target` is the door.

For the most natural door, select the door brush and choose **Primitives > Scripted Objects > Make Hinged Door**. The
door swings on a hinge at one end, away from the player who uses it, and stays open until it is used again. It needs no
trigger. The key `iw8r_hinge` moves the hinge: `far` uses the other end and `x y z` sets an exact point.

### Lifts

Turn the lift platform into a `script_brushmodel` with a `targetname` and set `iw8r_lift` to the height, the travel
time and the waiting time, for example `128 2 2`.

## Scripted objects

**Primitives > Scripted Objects** creates special objects from the selection:

| Command | Result |
|---|---|
| **Make Hinged Door** | A door that swings away from the player |
| **Make Glass Pane** | Breakable glass from thin brushes |
| **Make Ladder** | A climbable ladder with a ladder model |
| **Make Destructible** | A model that breaks after taking damage |
| **Make Scripted** | An object your own script can control |

## The game's own interactive objects

A `scriptable` entity places one of the game's own interactive objects, such as doors, traffic cones, cars, tyres,
fences or radios. Set its `scriptable` key to the name of the object. The build copies the object with its models,
collision and materials into your map. **Tools > Check Map** lists objects that cannot be used, with the reason.

## Previewing behaviours

**View > Behaviour Preview** moves spinning and bobbing models, lifts and doors in the editor, so you can check their
motion before you build. In the walkthrough preview (**P**), doors open with the Use key (**F**), lifts carry you, and
teleporters and jump pads work as they will in the game. See [[Previewing Your Map|Previewing-Your-Map]].

## Damage on effects

The key `iw8r_damage` on an `fx_origin` makes the effect hurt players near it: `<amount> [radius] [interval]`, for
example `5 64 0.5` for a fire. See [[Effects]].
