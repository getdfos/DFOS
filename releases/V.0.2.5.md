DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.5

_Built 30 Nov 2026._

- **Track page, one Ducking menu:** DUCKING SOURCE and DUCKING SHAPE are now one menu, DUCKING, with two submenus, SOURCE and SHAPE. Open DUCKING with PUSH to see the two, set in under it; open either with PUSH to reach its rows. DUCKING's count is the rows in both. B1 and B2 move between the headers on screen, the submenus' included. A ducking row chosen from elsewhere opens both levels round it. Favourites are kept as they were.
- **Fix: saves in order on a slow card.** In V.0.2.4, if 64 files were still waiting to reach the card, a new save of a project could reach the card before an older save of the same project, and the older one then replaced it. Now a save waits for room, so every file ends up holding its latest save.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
