# Live Link

The **Live Link** panel connects IW8 Radiant to the running game, so you can move between the editor and the game
quickly.

![The Live Link panel](images/live_link.png)

## Camera and player

| Button | Effect |
|---|---|
| **Read camera** | Moves the editor camera to the player's view |
| **Move player** | Moves the player to the editor camera |
| **Follow game** | The editor camera follows the player live |

The Compile menu also offers **Select What the Player Looks At**, **Move Selection to the Player** and **Editor
Camera to the Player's View**.

## Console

The console line sends any command to the game.

## Updating the running game

Some changes are sent to the game immediately, without rebuilding the map:

- moving models placed as `script_model` and points placed as `script_origin`;
- moving an effect, which plays it again at the new position;
- moving a sound emitter, which plays its sound at the new position;
- changing the sun's direction or colour.

Other changes, such as lights, spawns and geometry, need a rebuild.

## Starting matches

- **Load map in game** loads the deployed map from a lobby you host.
- **Quick match** chooses a game mode and the number of bots, then starts a private match on your map. From a lobby
  you host, the match starts without a countdown; from the Multiplayer menu, a private match is hosted first.
- **Screenshot** saves a picture of the game window to your Pictures folder.

## Debug overlay

The **Debug overlay** row asks the game to draw information about your map while you play:

| Preset | The game shows |
|---|---|
| **Where am I** | Your position in map units, the map name, entity counts and the audio zone |
| **Entities and triggers** | A label on each entity near you and a box around each trigger |
| **Entities and crosshair** | The same, plus the surface and entity under the crosshair |
| **Everything** | A box around every entity, including players |

The filter box limits the labels to entities whose class, name, target or model contains one of the words; a word
starting with `-` hides matches. **Selected** shows only the entity selected in the editor.

**Compare with game** lists the named entities of your map that are missing in the running match, in another place,
or present a different number of times, and can move the editor camera to your position in the game.

The debug overlay needs a game client that supports it, and you must be the host of the match.
