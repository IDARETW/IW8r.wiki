# Playing in the Game

## One key: F5

Press **F5** to build your map, install it, start the game, host a private match and load your map. With the game
closed, IW8 Radiant does everything for you:

1. It builds and deploys the map.
2. It picks the game executable: the **Launch exe** from the [[First-Run Setup|First-Run-Setup]], or a client in the
   game folder that supports custom maps.
3. If the game client needs its local online services, it checks that they are running and starts them if needed.
4. It starts the game, selects Multiplayer, hosts a private match, selects your map and the game mode, and starts the
   match without a countdown.

While the game starts, a card with your map's name and a progress bar covers the game window. It closes when the
loading screen appears, and it never takes the keyboard or mouse. Each step is listed in the Compile panel.

![The F5 cover card](images/devmap_cover.png)

## Options

The F5 options are in **Edit > Preferences**:

| Option | Default | Meaning |
|---|---|---|
| Game mode | Team Deathmatch | The mode F5 starts |
| Bots | 0 | The number of bots |
| Cover card | On | Shows the cover card while the game starts |
| Host check | On | Checks the local online services before starting |

**Tools > Game Modes > Use for F5** makes F5 start the selected game mode preset, including its settings. See
[[Warzone]].

## With the game already running

- **Ctrl+F7** builds and deploys while the game runs.
- **Compile > Load Map in Game** (**Ctrl+F8**) loads the deployed map from a lobby you host.
- **Live Link > Quick match** starts a private match on your map with bots, in a mode you choose.

See [[Live Link|Live-Link]].

## Loading a map by hand

You can also load a deployed map yourself: host a private match in the game and select your map from the list of maps.

## Testing checklist

When you play your map, check:

- that you spawn where you expect, in every game mode the map supports;
- that you cannot fall out of the map or get stuck;
- that doors, lifts, teleporters and other behaviours work;
- that lighting, fog and the sky look right;
- that sounds and effects play.

**Help > Test Checklist** keeps a list of in-game checks with OK, Wrong and Not tested results and notes, if you want to
track your testing.
