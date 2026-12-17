DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.19

_Built 9 Dec 2026._

- **Unroll a track.** Sequence Edit > BARS > Unroll This Track to the Sequence: a track shorter than its sequence (say 1 bar in 4) gets its notes copied into every repeat and takes the sequence's length, so you can change bar 3 on its own. One undo.
- **Loop Off.** Sequence Edit > SEQUENCES > Loop: Off (Plays Once) plays the sequence once and stops at its end. A queued next sequence still takes over. Projects from earlier builds keep looping.
- **The Grid's cursor while playing.** While the sequence plays, the cursor is drawn where the encoder puts it, and copy, paste, erase and the select box work there, not at the playhead.
- **A deleted track leaves the overview at once.** If it still has notes in other sequences, DFOS says so and it stays listed.
- **Stem splits that stop say why.** "Stems stopped at N%" with the reason stays on screen until you press a key, whatever MESSAGES is set to, and the run's log notes how and where the splitter ended and how much memory it had.
- **How long a split will take.** The stems sheet shows about how long the split will take before you start, learnt from your last split with that model, with Spleeter's time beside Demucs'.
- **DEMUCS OVERLAP.** Settings > Sampling and Recording: 25% (as before) or Off. Off works fewer segments and is faster; listen for joins about every 8 seconds.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
