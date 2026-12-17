DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.93

_Built 5 Dec 2026._

- **Developer settings:** Settings has a new Developer group. DEVELOPER MODE is on every time DFOS starts; SCREENSHOTS turns STOP + ERASE screenshots on or off.
- **Developer Info:** a new row under VERSION in Settings shows the voices in use, the audio load, free memory and card space, running plugin hosts, the MPC's USB address, whether SSH is listening (the stock firmware's own Developer Mode; DFOS doesn't add one) and the build. It updates once a second.
- **Fix:** an empty sample layer now reads "L2 empty" to "L8 empty", so layers 2 to 8 all show at the same text size.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
