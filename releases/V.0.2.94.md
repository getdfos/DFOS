DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.94

_Built 5 Dec 2026._

- **Plugins from other makers:** a plugin folder made with the MPC plugin kit now also works in DFOS's own plugins folder, not only in "VST2 Plugins" at the root of the card. It doesn't matter whether its plugin file is in a VST folder or at the top; DFOS uses only the 64-bit file.
- **Longer plugin lists:** the instrument list and the effect list each hold 48 plugins, counted separately, so effects no longer take room from instruments. When a list is full, DFOS says how many plugins it couldn't show.
- **Plugin log:** dfos-last-run.log, beside DFOS on the card, now lists every plugin found and every one left out, with the reason.
- **Renamed plugins:** the eight GPL plugins now carry their original names and their maker, Schwung: 303, Tape Echo 2, Dexed, OB-Xd, Chiptune, NAM, Performance FX and CHOWTape. Projects that use them still load. Once the new GPL plugins zip is on your card, you can delete the old folders named "DFOS - VST - DFOS ..." for these eight.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
