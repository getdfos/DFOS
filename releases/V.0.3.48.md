DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.48

_Built 12 Dec 2026._

- **Chop: Through and Free.** STOP + B2 on Chop steps Chained, Through and Free. Through: every slice plays to the end of the sample. Free: each slice has its own end (K2 OWN END or the encoder), moved without moving the next slice's start. The slice count reads THRU or FREE; the mode is saved with the project.
- **USB check from the card.** An empty file named dfos-usb-check beside the launcher makes DFOS write a read-only report of the unit's USB and network drivers, and a copy of its kernel settings, to the card at start. It only reads; nothing is loaded or mounted.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
