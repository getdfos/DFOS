DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.69

_Built 3 Dec 2026._

- **Random project names:** on Projects, B2 RANDOM picks a one-word name for the open project from a list of 2,210, always one that is free on the card and never the same twice running. A project not saved yet takes it at once, and its first save uses it. A saved project asks "Rename to ...? B1 YES": B1 renames it, B2 picks another, anything else keeps the name. NEW is now SHIFT + B2 and EXPORT is SHIFT + B3. The template is saved from SAVE AS's name page, with SHIFT + B3 TEMPLATE pressed twice.
- **Browser B3 is INTERNAL:** in SAMPLE SELECT, B3 switches to the unit's internal storage, and EXTERNAL switches back to the card. The expansions open from their folder.
- **Tape Machine:** in the LCD looks the counter now stays clear of the reels, and a switch that is off reads as off instead of looking disabled.
- **Power look:** a file named `dfos-look-power` in `autorun` makes DFOS write `dfos-power-look.txt` at its start, a read-only list of how the unit is powered and charged. It is for the USB-C charging noise.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
