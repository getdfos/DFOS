DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.82

_Built 3 Dec 2026._

- **One card for firmware 1.3 and 1.4:** the file dfos-stock-size is gone from the autorun folder. It kept the 1.3 start to the one firmware DFOS was first tried with; DFOS's firmware check now decides for every start, on 1.3 and 1.4 alike. A dfos-stock-size left on a card from an earlier build is ignored and can be deleted.
- **Only one start at a time:** if two ways of starting DFOS run at once, the second one now stops before it touches anything.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
