DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.103

_Built 5 Dec 2026._

- **Chop, Snap to hits:** hold STOP and press B1 on Chop. Each marker moves to the nearest hit within 30 ms, found the way Transient finds them, at the sample's sensitivity (60 % unless you changed it). It works on any markers, your own included. A marker with no hit nearby stays put, and no marker passes its neighbour. DFOS says how many moved, and SHIFT + − undoes it. While STOP is held, B1 reads SNAP HITS. The sample's type becomes Manual so the moved markers are kept when you save.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
