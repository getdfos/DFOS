DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.31

_Built 1 Dec 2026._

- **One card for firmware 1.3 and 1.4:** the download now holds a file autorun.sh beside the folder autorun. Copy both to the root of the card. On firmware 1.4, switch on Developer Mode once (MIDI Config > Dev Enhancements (Beta)) and tap Yes when the MPC asks to run the card's script; on 1.3 DFOS starts as before. This build has not yet been tried on a 1.4 unit.
- **Plugins from the VST2 Plugins folder:** plugins made with the unit's plugin kit, in the folder "VST2 Plugins" on the root of the card (where firmware 1.4 keeps them), now show in DFOS's plugin lists beside DFOS's own, as instruments or effects as each plugin says. The lists hold up to 48 plugins. Nothing on the card is changed.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
