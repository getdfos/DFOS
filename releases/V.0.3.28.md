DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.28

_Built 9 Dec 2026._

- **Plugins in time.** When a plugin says its sound comes out late (in any format: VST2, VST3, CLAP or LV2), DFOS now holds the other tracks back by the same amount, up to about 93 ms, so everything plays together. The metronome waits with them.
- **CLAP presets.** A CLAP plugin's own presets are listed under PRESETS, as for the other formats.
- **Own pictures for every format.** CLAP and LV2 plugins can now draw their own page too, like VST2 and VST3.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
