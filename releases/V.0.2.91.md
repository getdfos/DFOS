DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.91

_Built 5 Dec 2026._

- **Favourites by folder, up to 512:** you can now keep up to 512 favourites (32 before). The FAVORITES screen (B2 in the Browser) groups them by folder: each folder has a heading showing how many favourites it holds, and its favourites are listed under it by name. The line above the list shows where the selected favourite lives. Press + to go to that folder with the file selected, or PUSH on a heading to open the folder. A favourite is only a bookmark: the sound is never copied or moved. If you go back to an older build, it shows only the first 32 favourites, and changing a favourite there keeps only those 32.
- **Eight more plugins, as a separate download:** the instruments Acid, Six-Op, Vintage and 8-Bit, and the effects Hysteresis, Tape Loop, Rig and Punch. Their licences (GPL and LGPL) let them be shared only with their source code, so they come in their own zip, "DFOS V.0.2.91 GPL plugins.zip", with each plugin's licence and full source. They are never on the DFOS card. To use one, copy its folder from the zip's plugins folder into autorun/plugins on your DFOS card, as the zip's README says. Not yet tried on an MPC.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
