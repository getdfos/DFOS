DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.57

_Built 12 Dec 2026._

- **Sample Record: LENGTH Sync.** K3 LENGTH has a third value, Sync: the take waits for the sequence and records it from its start, exactly as long, then Keep Sample. Stopped, it starts with PLAY (after the count-in, if on); while playing, at the next bar 1. Record Latency Trim is applied. Seq and Sync work on an empty sequence too.
- **Pad FX recorded with PAD FX Several and on PERFORM.** Every effect's on and off and its K1-K3 and fader moves are written into the sequence and played back, in mixdowns too. Before, only One at a time was recorded.
- **Time Correct: the pads chosen.** B1 steps ONE PAD, n PADS and ALL PADS; with n PADS, pads pressed on the page are chosen (lit green) and only their notes are corrected, one undo.
- **Auto Sampler.** It no longer takes Sample Record's LENGTH Seq as its length.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
