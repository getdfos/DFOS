DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.101

_Built 5 Dec 2026._

- **Chop, Transient:** a new CHOP TYPE on K3, after Threshold. It finds hits by how sharply the level jumps rather than by a fixed level, so loud, compressed loops get cut at their hits where Threshold finds just one long slice. SHIFT + K3 sets its sensitivity (1-100 %); more sensitive gives more slices. THRESHOLD MAX SLICES limits it too, and DFOS tells you when it had to leave slices out. If it finds no hits, your slices stay as they were and DFOS says so.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
