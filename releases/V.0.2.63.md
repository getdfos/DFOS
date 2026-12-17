DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.63

_Built 3 Dec 2026._

- **LV2 plugins, first part:** an LV2 bundle (a folder named `X.lv2`) in the card's plugins folder is now listed with the other plugins and plays in the same places: instruments on plugin tracks, effects on returns, Main, a track or an insert slot. A bundle of several plugins shows them in a second list, sorted into kinds when there are many. Their controls are on K1-K3 and the encoder rows, with their units and named steps.
- **Limits:** a plugin that needs a worker thread, the song's position or its own saved state is refused by name when chosen. No LV2 plugin has been tried on the MPC yet.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
