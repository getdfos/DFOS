DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.7

_Built 17 Dec 2026._

- **Updating from the web console always takes a release.** An older version can be installed: the page asks DOWNGRADE or CANCEL (before, every older version was refused). The version already running can be put on again: the page asks OVERWRITE or CANCEL. The release's own start entry is installed with it, as a copy from a computer does, so a card set up by an earlier install no longer refuses. The unit still asks for PUSH before anything is installed.
- **A console page left open over a restart keeps working.** DFOS makes a new key each time it starts; the page now takes it by itself, so it no longer says it needs Full control when it already has it.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
