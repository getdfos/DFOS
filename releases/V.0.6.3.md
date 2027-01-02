DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.6.3

_Built 2 Jan 2027._

- **Recorded moves now show themselves.** When you move a fader or knob while the sequence records, DFOS says Recorded with the new value, or Move recorded. Before, it was easy to record a level change without knowing it, and the pads then went louder and softer on playback.
- **STOP counts the moves too.** After a take you read, for example, Kept 7 notes, 67 moves.
- **Main shows where moves are.** 67 MOVES at the top means the current track has recorded moves in this sequence. T2 MOVES means they are on track 2. This takes the place of AUTO.
- **Remove only the moves.** Press ERASE on Main with the track in focus, then B2 MOVES ONLY. Your notes stay. 1 UNDO brings the moves back.
- **Bright pads.** The pads light at full strength instead of dimmed. A pad you press or that plays turns white, a muted pad is red. Settings > Pads and Buttons > PAD BRIGHTNESS, Dim, brings the old light back.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
