# Building from Source

## Requirements

- Windows 10 or 11, 64-bit
- Visual Studio 2022 with the **Desktop development with C++** workload
- [xmake](https://xmake.io) 2.8 or later
- Qt 6.8.3 for MSVC 2022, 64-bit
- Git
- Optional: Inno Setup 6, to build the installer

## Getting the source

The repository uses submodules, so clone it with `--recursive`:

```bash
git clone --recursive https://github.com/IDARETW/IW8r.git
```

If you cloned without it, fetch the submodules afterwards:

```bash
git submodule update --init --recursive
```

## Building

From the repository folder, configure the build with the path of your Qt installation, then build:

```bash
xmake f -m release --qt=C:\Qt\6.8.3\msvc2022_64 -y
```

```bash
xmake build -y IW8Radiant
```

The editor, the `iw8r` tool and the three helper tools (`iw8r-acts.exe`, `iw8r-zt.exe`, `iw8r-gsc.exe`) are written to
`bin\release`. The Qt libraries the editor needs are copied there too.

## Running the tests

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File tools\run_all_tests.ps1
```

This runs the core tests, the interface tests and a start-up check of the editor. Some tests need the game's files
and are skipped when the game is not set up.

## Building a release

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build_installer.ps1
```

This builds the installer with Inno Setup. `tools\package_release.ps1` builds a zip package instead.

## Repository layout

| Folder | Contents |
|---|---|
| `src\core` | Map format, geometry, the build and the game data readers |
| `src\viewport` | The renderer |
| `src\qtapp` | The editor's interface |
| `src\cli` | The `iw8r` command-line tool |
| `src\tools` | The helper tools: the game file reader, the zone writer and the script compiler |
| `data` | Entity definitions, templates and other data used by the editor |
| `tests` | Tests and test data |
| `tools` | Build, test and packaging scripts |
| `third_party` | Libraries |

## Updating documentation with commits

Every source commit needs a corresponding wiki update. Update the affected workflow, UI, setup or limitation
pages and add the source commit to [Development History](Development-History). For internal-only changes, record
the impact and validation there. Label unmerged features with their branch and PR. Keep `docs/USER_GUIDE.md` in sync.

The wiki is a separate Git repository at `https://github.com/IDARETW/IW8r.wiki.git`. Fetch its current state, prepare
the documentation alongside the source change, publish the wiki update after the source commit exists, and verify
the remote revision. Keep a local wiki checkout under ignored workspace output. The source repository records
this requirement in `AGENTS.md`.

## License

IW8 Radiant is released under the GNU General Public License v3.0. The libraries and tools it includes are listed with
their licenses in `THIRD_PARTY.md`.
