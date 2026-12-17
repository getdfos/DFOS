DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.87

_Built 4 Dec 2026._

- **Saved samples in the right folder:** on the MPC, V.0.2.86 saved SAVE WAV, SAVE PAD and SLICES WAV files into a folder named Saved at the top of the card instead of MPC-SAMPLE/Samples/Saved. They now go to MPC-SAMPLE/Samples/Saved as promised. Files already saved at the top of the card stay where they are; you can find them in the Browser at the card's top folder.
- **DFOS Sub: Attack, and no click when you play again in a long Release:** a new Attack value (0.5 to 100 ms; 1 ms in every preset, so presets and saved projects sound as before) sets how fast a note comes in. A note played while the last one is still ringing now lets that one fade out under it, over the Attack time and at least 5 ms, instead of cutting it off. On the Sub's page, ATTACK is the bar beside SHAPE.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
