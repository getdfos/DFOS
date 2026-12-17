DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.26

_Built 9 Dec 2026._

- **VST3 plugins.** DFOS now loads VST3 plugins (Linux aarch64 builds) beside VST2, CLAP and LV2: instruments and effects, their values and units, presets, notes, controllers, pitch bend and aftertouch, and their state saved with the project. They play on DFOS's own pages, like every other plugin. Not yet: delay compensation, MIDI out from a plugin, note expression.
- **LCD looks: whole titles over plugin fronts.** In LCD and LCD Dark a plugin's front sits 2 pixels lower, so letters like g, p and y in the title above it are no longer cut.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
