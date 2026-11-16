# First-Run Setup

The first time you start IW8 Radiant, the **First-Run Setup** window opens so you can point the editor at your
game. You can open it again at any time from **Help > First-Run Setup**.

## Finding the game

Press **Detect**. IW8 Radiant searches your drives for a folder that contains the game and fills in the fields below.
If the game is not found, use **Browse** next to **Replay game folder** and choose the folder that contains
`game_dx12_ship_replay.exe`.

## The fields

| Field | What to choose |
|---|---|
| **Replay game folder** | The folder that contains the game's executable and its `zone` folder. |
| **Replay exe** | The executable IW8 Radiant reads the game's data from. The stock `game_dx12_ship_replay.exe` is recommended. |
| **Launch exe** | The executable used to play your maps (F5). Leave it empty to let IW8 Radiant choose. |
| **Oodle** | The game's compression library, `oo2core_7_win64.dll`. It is found in the game folder automatically. |
| **Replay reader** and **Zone writer** | The build tools that come with IW8 Radiant. Leave them as they are. |

The window shows a status next to each field, so you can see at a glance whether a file was found.

Press **Save** when everything is filled in.

## About the game client

The stock game executable cannot load custom maps. To play your own maps, the game has to be started with a client
that supports custom maps. If the game folder contains such a client, IW8 Radiant finds it and uses it for F5 when
**Launch exe** is empty. If you use a client with a different name, choose it as the **Launch exe**.

Editing, previewing and building maps do not need the game to be running.

## Changing the paths later

**Tools > Tool Paths** shows the same paths. An empty path means the default: the tools installed next to the editor.
A status next to each path shows whether the file was found.

## What's next

Open the tutorial map and follow [[Your First Map|Your-First-Map]], or read the
[[Interface Overview|Interface-Overview]] first.
