DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.21

_Built 1 Dec 2026._

- **Layer overlay on L PART:** the pad's own sample is now drawn as an outline under the layer, with its START lined up to the layer's START at the same time scale. When the two attacks sit on top of each other, the hits line up. It follows the zoom too. A pad sample streamed from the card shows no outline.
- **Fix: a layer's START with no END set:** the layer now plays from its START to the end of its sample. Before, it played from the very beginning unless an END was set too, so SKIP SILENCE could not be heard. The L PART waveform also marks that part correctly now.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
