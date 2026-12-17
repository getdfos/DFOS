DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.2

_Built 30 Nov 2026._

- **Late pad hits, finding the cause:** when DFOS is held up for half a second or more, its log (dfos-last-run.log) now says what it was busy with, for example auto-save, the Last Session copy, a settings save or loading a file. While DFOS is held up, the pads are not read, which is why hits can come late. If this happens to you, please send the log: it shows what to fix.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
