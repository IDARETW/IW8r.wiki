# Command Line

## The editor

`IW8Radiant.exe` accepts these options:

| Option | Effect |
|---|---|
| `<map file>` | Opens the map |
| `--compile <map> --out <folder>` | Builds the map without opening the window. Writes `compile-log.txt` and `compile-result.txt` into the folder. |
| `--compile <map> --out <folder> --deploy` | Builds the map and installs it into the game |
| `--install-stock <folder>` | Installs an edited stock map from a rebuilt stock zone folder |
| `--restore-stock <zone>` | Restores the original files of a stock zone |
| `--viewmodel-look <shader file> --out <folder>` | Builds the first-person look (weapon and hands) from a custom shader |
| `--set-web-credentials <user>` | Sets the web interface login; the password is read from the standard input |
| `--safe-mode` | Starts with default settings and saves nothing back. Holding Shift while the editor starts does the same. |

Examples:

```bash
IW8Radiant.exe maps\mp_mymap.map
```

```bash
IW8Radiant.exe --compile maps\mp_mymap.map --out build\mp_mymap
```

`compile-result.txt` holds `ok` or `FAIL`, the map id and the output folder, so you can use it in scripts.

## The iw8r tool

`iw8r.exe`, installed beside the editor, works on map files without the editor:

| Command | Effect |
|---|---|
| `iw8r info <map>` | Prints a summary of a map: entities, brushes, patches and classes |
| `iw8r diff <a.map> <b.map>` | Lists the differences between two maps |
| `iw8r roundtrip <map> [-o out.map]` | Reads a map and writes it back |
| `iw8r generate-spawns <in.map> -o <out.map> [--ffa N] [--starts N] [--spacing U] [--replace]` | Places spawn points in a map |
| `iw8r edit <in.map> -o <out.map> ...` | Selects, moves and changes objects; run `iw8r` without arguments for the options |
| `iw8r preflight <extracted folder> <map id>` | Runs the build checks on a compiled map |
| `iw8r report <extracted folder> <map id> [--save file.json] [--diff old.json]` | Reports the contents of a compiled map, and compares it with an earlier report |
| `iw8r sky-panorama <panorama> <out.dds> [--yaw deg] [--ev stops]` | Turns a panorama picture into a sky cube |

Run `iw8r` without arguments for the full list.

## The helper tools

The editor uses three tools that are installed beside it. You do not need to run them yourself:

| Tool | Purpose |
|---|---|
| `iw8r-acts.exe` | Reads the game's files: maps, models, materials, images and sounds |
| `iw8r-zt.exe` | Writes the game's zone files and converts maps |
| `iw8r-gsc.exe` | Compiles map scripts |

Their locations can be changed in **Tools > Tool Paths**, for example to use your own builds.
