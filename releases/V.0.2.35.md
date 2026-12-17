DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.35

_Built 2 Dec 2026._

- **Late pad hits, measured:** for finding the cause of late pad hits, the input log on the card (dfos.log) now says how long pad presses waited: after a moment when DFOS was busy for 20 ms or more, the next presses are marked with how long that was, and where the panel gives each press a time of its own, how long ago that was when DFOS read it. Nothing changes in how DFOS plays.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
