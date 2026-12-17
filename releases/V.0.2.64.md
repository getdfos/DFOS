DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.64

_Built 3 Dec 2026._

- **More LV2 plugins work:** plugins that do work in the background and plugins that follow the song's tempo and position are now taken. Among those tried on a computer: the Dragonfly reverbs, the setBfree organ and its rotary speaker. Error messages a plugin gives go into the plugin host's report.
- **LV2 state and presets:** a plugin's own settings are saved with the project and come back when it is opened, and the presets in a plugin's bundle are its presets on its page (the setBfree organ's state and the presets of ZamComp and the MDA DX10, among others, read on a computer).
- **Limits:** no LV2 plugin has been tried on the MPC yet.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
