# Installation

## Requirements

| Requirement | Details |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Graphics | A graphics card with Direct3D 11 support |
| Game | Call of Duty: Modern Warfare (2019), game build Replay 1.20.4.7623265 |
| Runtime | Microsoft Visual C++ 2015-2022 Redistributable (x64) |
| Disk space | About 150 MB for the editor, plus space for the asset cache (see below) |

IW8 Radiant works with one specific build of the game. The executable it expects is `game_dx12_ship_replay.exe`
with the MD5 checksum `1c238fe327f2ecc3b0db924c5b425439`. Other builds of the game use different file formats and are
not supported.

IW8 Radiant does not include any game files. It reads the textures, models, sounds and maps of the game you own, and
writes the maps you build into that game's folders.

## Installing with the installer

1. Download `IW8Radiant-Setup-<version>.exe`.
2. Run it. It installs for your user account and does not need administrator rights.
3. Choose whether to create a desktop shortcut, and finish the setup.
4. Start IW8 Radiant from the Start menu. The [[First-Run Setup|First-Run-Setup]] opens on the first start.

Updating works the same way: run the installer of the new version. Your settings and caches are kept. Uninstalling
also keeps them, in case you install again later; see [[Files and Folders|Files-and-Folders]] if you want to remove
them as well.

## Installing from a zip file

If you have the zip package instead of the installer, extract it to a folder of your choice and start
`IW8Radiant.exe`. Keep all files of the package together: the editor needs the files next to it, including
`iw8r-acts.exe`, `iw8r-zt.exe`, `iw8r-gsc.exe`, the Qt libraries and the `data` folder.

## Building it yourself

You can also build IW8 Radiant from its source code. See [[Building from Source|Building-from-Source]].

## Disk space for the asset cache

The first time you use a stock texture, model, effect or sound, IW8 Radiant reads it from the game and keeps a copy
in its cache, so the next time it appears instantly. The cache grows as you use more of the game's assets; working on
a few maps typically needs a few gigabytes. **Tools > Cache Manager** shows the size of each cache, lets you set a
size limit, purge caches and move them to another drive.

Shortly after the first start, IW8 Radiant also offers to build its menu cache: the thumbnails and information shown
in the asset browsers. This is a one-time job that runs in the background, and it makes the browsers fast from then on.
You can start it at any time from **Tools > Build Full Menu Cache**.

## What's next

Continue with the [[First-Run Setup|First-Run-Setup]].
