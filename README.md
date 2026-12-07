# TvC Ember

Online rollback netplay for **Tatsunoko vs. Capcom: Ultimate All-Stars** on Windows PCs, in Ember rooms.

TvC Ember runs the game through [TvC Stars](https://github.com/kensaiken/TvC-Stars), a native PC port made by static
recompilation, and adds **Ember**: the in-game menu, rooms and rollback netplay of the Ember games. The game is built on
**your** PC from **your own** disc.

> **Beta.** Expect rough edges and please report problems.

> **No game files are included or downloaded.** You need your own European (PAL) disc of the game, `STKP08`, as a disc
> image (ISO, RVZ, WIA, WBFS, GCZ or CISO; not NKit) or its extracted data. Never accept a ready-made `tvc.exe` from
> anyone: it is made from the game.

## Quick start

1. Download **`TvC_Ember_Setup.exe`** from the newest release on [Releases](https://github.com/FRaccie/TvC-Ember/releases)
   (the betas are marked Pre-release) and run it. It is not code-signed yet: if Windows SmartScreen warns, click **More info**,
   then **Run anyway**.
2. **Install** (for your Windows user, no administrator rights; default `%LOCALAPPDATA%\Programs\TvC Ember`).
3. **Set up the game:** pick your disc image, extracted disc or TvC Stars install. The disc is checked first; then the
   release is downloaded and checked, and the game is built on your PC (a few minutes). If your PC lacks the Microsoft
   Visual C++ runtime, setup installs Microsoft's own and Windows asks for your permission.
4. On the very first start, the game offers to create your save: **press Up, then A**.
5. **PLAY.** TvC Ember Setup keeps the game and itself up to date (it shows each release's notes first).

The build takes about 3 minutes on a recent PC; setup shows its progress, the elapsed time and about how many minutes are
left.

### Disc formats

| Accepted | Not accepted |
|---|---|
| ISO, RVZ, WIA, WBFS, GCZ, CISO (a GCZ is checked when the build starts), the extracted disc (the folder with `sys` and `files`), a TvC Stars install (its game data and save are only read) | NKit images (they can miss parts of the disc: dump it again as RVZ or ISO), split WBFS (`.wbfs` with `.wbf1` parts: join them or convert to RVZ) |

The disc must be the European (PAL) version, `STKP08`.

## Portable copy

**Create portable copy** in TvC Ember Setup packs your install into one zip that runs from any folder, to move the game to
another PC: the small version cuts the six movies to one second (**Restore movies** puts them back from your disc) and
brings the Microsoft Visual C++ runtime DLLs with it. Your Ember ID is never in it.

> **For your own use only. Don't share a portable copy: it contains game data** (the `tvc.exe` built from your disc and
> your disc's data). It is never a release asset.

## Other ways to install

- **Ember Games Launcher:** pick **Tatsunoko vs. Capcom**, then **Set up from your disc**. The launcher downloads the
  latest release from this page, builds the game on your PC and keeps it up to date.
- **By hand:** download the `package` and `tools` zips of the latest release from
  [Releases](https://github.com/FRaccie/TvC-Ember/releases), extract the package and run `Install-TvCEmber.bat`.

The full guide (requirements, installing, playing online, privacy, troubleshooting, known issues) is the `README.md` in
the package zip of each release.

## Release assets

| Asset | What |
|---|---|
| `TvC_Ember_Setup.exe` | TvC Ember Setup: install, set up from your disc, update and play (start here) |
| `TvC_Ember_<version>_package.zip` | the installer, the source `tvc.exe` is built from, Ember's overlay and network helper, docs |
| `TvC_Ember_<version>_tools.zip` | the build tools (llvm-mingw, CMake, Ninja, Python, DolphinTool) and the Microsoft Visual C++ runtime installer, which setup runs only when the runtime is missing |
| `dolphin-<version>-source.tar.xz` | the source code of the DolphinTool in the build tools (GPL); players do not need it |
| `SHA256SUMS` | checksums of the assets |

## Reporting a problem

Open an issue on this repository. Say which release you use, what you did, and attach `install.log` (build problems) or
the logs in `TvC_Stars` and `TvC_Stars\TvCEmber` (game problems). Never attach your disc image, game data, saves or
`tvc.exe`.

## Credits and licenses

- [TvC Stars](https://github.com/kensaiken/TvC-Stars) (MIT, TvC Stars contributors): the native PC port TvC Ember is
  built on.
- The Ember library of [SF4 Ember Netplay](https://github.com/Confetti3/SF4-Ember-Netplay) (MIT, SF4 Ember Netplay
  contributors; based on [sf4e](https://codeberg.org/adanducci/sf4e) by Anthony Danducci and contributors). Used from it
  in TvC Ember: the in-game shell, rooms, Ember ID, the network helper and the rollback core. SF4 Ember Netplay and sf4e
  are not affiliated with this project.
- [Dolphin](https://dolphin-emu.org/) (GPL): DolphinTool, which reads your disc image during the build, from Dolphin's
  official release. Its source is attached to every release that carries it.

TvC Ember is MIT licensed ([LICENSE](LICENSE)). The libraries, fonts and tools it uses and their licenses are in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and [TOOLS_NOTICES.txt](TOOLS_NOTICES.txt) (also inside the zips).

TvC Ember is an unofficial fan project. It is not affiliated with or endorsed by CAPCOM, Tatsunoko Production or
Nintendo. Tatsunoko vs. Capcom: Ultimate All-Stars is © CAPCOM CO., LTD. and © Tatsunoko Production Co., Ltd.
