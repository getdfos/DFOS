DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.23

_Built 9 Dec 2026._

- **Eighteen more effects in colour.** DFOS Echo, Space, FET, Hall, Leveller, Shape, Converter, Motion, Squeeze, Crate, Swirl, Sweep, Program EQ, Reel, Tape Echo, SP303, 1073 and 33609 get coloured fronts.
- **Slices of a shared sample stay each pad's own.** When two pads play one sample (a pad copied, a bank or track copied, slices put on pads) and you change the slices on one of them, that pad first gets its own copy of the sample and DFOS says "Slices now this pad's own"; the other pads keep their slices. One undo takes it all back. The copy is saved as its own WAV. Pads shared on purpose through PADS FROM still change together. If there is not enough memory for the copy, DFOS says so and changes nothing.
- **Bento Pop's startup on yellow.** In the Bento Pop look the startup logo now stands on the look's yellow instead of white.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
