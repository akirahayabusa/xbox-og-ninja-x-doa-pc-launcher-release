[简体中文](README.md) | **English**

# XBOX OG NINJA×DOA PC Launcher

An unofficial native Windows port of seven original-Xbox games of three series, Ninja Gaiden, Dead or Alive and Tenchu:
one launcher, one package, installing from your own game images.

| Series | Games |
|---|---|
| Ninja Gaiden | Ninja Gaiden Black (US, Japan / Korea and European retail, basic va-zh-x2, Hurricane vb-zh-x2.1 / vb-jp-x2.1); Ninja Gaiden (2004) (US and European discs with their online updates, the Japanese shop demo, the Hurricane Packs) |
| Dead or Alive | Dead or Alive 1 Ultimate, Dead or Alive 2 Ultimate, Dead or Alive 3 (US, European, Japanese, Asian), Dead or Alive Xtreme Beach Volleyball |
| Tenchu | Tenchu: Return from Darkness (Japanese, US, European English / French; from 1.1.0) |

**Download**: [latest release](https://github.com/akirahayabusa/xbox-og-ninja-x-doa-pc-launcher-release/releases/latest).
This repository only holds the releases; the source (GPL-2.0) is in
[xbox-og-ninja-x-doa-pc-native-port](https://github.com/akirahayabusa/xbox-og-ninja-x-doa-pc-native-port).

The two ports released separately until now are this one: the
[Ninja Gaiden port](https://github.com/akirahayabusa/ngb-pc-native-port-release) (last released as 3.0.0) and the
[Dead or Alive port](https://github.com/akirahayabusa/DOA123x-xbox-collection-pc-native-port) (last released as 1.1.0).
Version numbers start again at 1.0.0.

## Getting started

1. Unzip into a new folder and run `XBOX OG NINJA x DOA PC Launcher.exe`.
2. Pick the series and the game at the top left and install from your own game image on the Install page.
3. Played an earlier port? Under "Move in from an older folder" on the Install page, choose your old folder: the
   settings, saves, backups and online console move in, the games installed there are used where they are, and the old
   folder is not changed.

No game data is included. The full guides are `README.md` (with a Tenchu section), `README-Ninja-Gaiden.md` and `README-DOA.md` in the package
(each with an English version).

## Screenshots

<p>
<img src="screenshots/black_title.jpg" alt="Ninja Gaiden Black" width="32.3%">
<img src="screenshots/ng04_title.jpg" alt="Ninja Gaiden (2004)" width="32.3%">
<img src="screenshots/black_ruins.jpg" alt="Ninja Gaiden Black in play" width="32.3%">
</p>
<p>
<img src="screenshots/doa1_arcade.jpg" alt="Dead or Alive 1 Ultimate" width="24%">
<img src="screenshots/doa2_story.jpg" alt="Dead or Alive 2 Ultimate" width="24%">
<img src="screenshots/doa3_stage.jpg" alt="Dead or Alive 3" width="24%">
<img src="screenshots/doax_vacation.jpg" alt="Dead or Alive Xtreme Beach Volleyball" width="24%">
</p>

## Legal

This project is not affiliated with or endorsed by Koei Tecmo, Team NINJA, FromSoftware, Activision or Microsoft. Ninja
Gaiden and Dead or Alive are trademarks of Koei Tecmo; Tenchu is a trademark of FromSoftware; Xbox is a trademark of
Microsoft. The package contains no game code or data; please use
your own legally obtained copies of the games.

The program is licensed under the GNU General Public License, version 2 or (at your option) any later version; see `LICENSE`.

## Thanks

- [black-pc](https://github.com/Spark198rus/black-pc) (Spark198rus): the loader this project is built on, first a
  native port of BLACK (2006 shooter, not Ninja Gaiden Black).
- [ngbrecomp](https://github.com/gamboozino/ngbrecomp) (GPL-2.0): the D3D symbol table of the Ninja Gaiden main program, and the model for a few techniques (reimplemented in this project's structure, no code copied). Each is listed in the source README's Thanks.
- [xemu](https://xemu.app), [Cxbx-Reloaded](https://github.com/Cxbx-Reloaded/Cxbx-Reloaded), [XbSymbolDatabase](https://github.com/Cxbx-Reloaded/XbSymbolDatabase), [genma-pc](https://github.com/w1284603830/genma-pc), [SDL3](https://libsdl.org).

Developed by 哈雅布撒 (Bilibili).
