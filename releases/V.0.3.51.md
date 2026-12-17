DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.51

_Built 12 Dec 2026._

- **Granular pad mode.** Any pad can play its own sample as a cloud of grains, with no track or plugin slot. Two Sample pages after PLAY: GRAIN (K1 GRAIN Off/On, K2 SIZE 10-500 ms, K3 DENSITY 1-100 a second) and CLOUD (K1 SPEED -200 % to +200 %, 0 holds one spot; K2 SPRAY; K3 SCATTER 0-12 semitones). Grains are read between START and END, so a Chop slice works as it is; on Chop, SHIFT + B2 steps TUNE, PLAY, GRAIN, CLOUD. Off on every pad as first loaded, so earlier projects sound as before. At most 64 grains at once.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
