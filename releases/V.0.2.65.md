DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.65

_Built 3 Dec 2026._

- **One firmware rule for every way of starting DFOS:** DFOS now checks the MPC's firmware itself before it takes over. It starts on 1.3.0.12 and 1.4.0.8. On another 1.3 or 1.4 version it starts with the 16 USB channels off and says once on its screen that the firmware is not tried with DFOS. On 1.5 or later it does not start and the MPC's own system carries on; an empty file named `dfos-any-firmware` in the autorun folder starts it all the same. On 1.4 the 16 USB channels stay off, however DFOS was started.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
