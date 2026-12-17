DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.45

_Built 2 Dec 2026._

- **Erase while playing:** with the sequence playing or recording, hold ERASE and a pad: that pad's notes are taken out as the playhead reaches them, for as long as you hold the pad, round the loop too. Hold several pads to erase several at once. The notes are not heard while you hold, the pad does not sound, and nothing is asked. Notes the playhead did not reach stay, and one undo brings back everything erased in that hold. Stopped, ERASE + pad erases all of the pad's notes as before.
- **Erase the Selected Pad's Notes:** a new job in Sequence Edit under ERASE > NOTES erases every note of the selected pad on the track, in the whole sequence, also while playing. It asks once, and one undo brings the notes back. It can be a favourite like the other jobs.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
