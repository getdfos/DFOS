DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.16

_Built 8 Dec 2026._

- **DFOS as an effects processor for your other gear.** On Sample Record, hold SHIFT: K1 TO SUBMIX switches the audio input into a submix, K2 picks which one (1-8) and K3 sets its level. The input goes through that submix's effects and on to Main, so you can play a synth or a drum machine through DFOS's effects live, and resample the result. While it is on, B1 reads VIA SUB and the submix number, the Mixer marks that submix IN, and a dashed line runs under the top row of every page. It is off at every start and when a project opens. It does not work with Resample as the input (that would feed back), and it is live only, so it is not part of exports.
- **New names for five effects.** The effects added in V.0.3.13 are now called DFOS ASR10, DFOS SP303, DFOS SP1200, DFOS 1073 and DFOS 33609. Projects saved with their old names (ASR10-X and the others) still find them.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
