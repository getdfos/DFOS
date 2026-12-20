DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.18

_Built 20 Dec 2026._

- **Move notes up and down in pitch.** On the Grid, with notes selected on a Keys or MIDI track, SHIFT + - / + moves them a semitone. All the notes stop together at the ends of the keyboard, and it says so. Drum tracks and nothing selected keep SHIFT + - / + as before (the cursor lane).
- **MIDI OUT PATCH row.** Put a text file named MIDI Patches.txt on the card's root, one patch a line: name, bank MSB, bank LSB, program (for example Warm Pad, 0, 32, 23; a dash means not sent). On a MIDI track, MIDI OUT > PATCH: the encoder picks a name, PUSH puts its numbers on the track and sends them, and one undo takes it back. Lines starting with # are notes.
- **PLAY ON LOOPER.** Settings > Performing > PLAY ON LOOPER: Loops (as first installed) starts only the loops from their tops. Loops + sequence also starts the sequence with them when it is stopped.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
