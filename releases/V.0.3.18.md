DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.18

_Built 9 Dec 2026._

- **Move an effect to another slot.** On Inserts, hold SHIFT and turn the encoder: the marked effect moves one slot up or down, changing places with its neighbour, and the mark goes with it. From slot 1 to slot 3 is two turns. The effect keeps its settings and its on/off state, and a plugin keeps running with its sound as it was. It works on a track's four slots, a pad's four, Main's eight, a submix's two and the Input FX's three, and each move can be undone. Where a move cannot be made, DFOS says why: at the first or last slot, a pad's plugin (it stays in slot 1), or a slot with recorded effect moves.
- **The thirteen DF effects are taken out.** DF G Bus, DF E EQ, DF Master 102, DF Track 800, DF Oxide Tape, DF Passive EQ, DF Fat Tape, DF X Resample, DF 950 Color, DF 303 Vinyl, DF 1200 Color, DF 73 EQ and DF 609 Comp are no longer part of DFOS, and their folders are removed from the card when DFOS starts. A project that used one of them opens without it.
- **SWAP A/B takes plugins along.** SHIFT + B3 on a track's effect page swaps two inserts; a plugin in one of them now goes with it instead of staying behind.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
