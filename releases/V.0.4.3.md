DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.3

_Built 16 Dec 2026._

- **Time Stretch: source to target tempo.** On a sample's Options, TEMPO > Stretch: Source to Target. K1 is the sample's own tempo, K2 the tempo to reach (the project's when it opens), 1 BPM a step, 0.1 with SHIFT. DO IT makes a new sample on the pad at the same pitch, one undo. Outside 1/4 to 4 times as long, or a result over five minutes, is refused on screen.
- **MPC chords.** The Chords page's set sheet can import MPC .progression files from the Progressions folder at the card's root, and export a set as one. More than 16 chords or 6 notes a chord are cut, and the message says so. Chords now get names for doubled, spread and inverted voicings too ("Am", "E7/G#").
- **MPC files read as Akai specifies.** A WAV's root note and tempo come from the MPC's own chunks, 64-bit float WAVs load, slices are read by their real layout, one-shot pads stay one-shot, older keygroup programs open with their layers, sounds in sub-folders are found, and uncompressed MPC projects open.
- **STOP + pad without stopping the music.** Settings > Pads and Buttons > STOP STOPS: On press (as before) or On release. On release, STOP stops when let go, and only when it was not held for a shortcut, so STOP + pad 14 opens PERFORM while the beat plays on.
- **MPC projects and programs, more faithfully.** Projects in 6/8, 7/8 and other eighth-note meters open with the right bar lengths and no notes lost. Sounds in sub-folders, in FLAC, AIFF, MP3 or Ogg, and sounds MPC renamed now load. Zlib-packed and unpacked project files open. An MPC 3 project's submix and output strips no longer take DFOS tracks, and clips from different clip rows are no longer piled into one sequence.
- **Projects DFOS saves for MPC.** Sounds without a tempo are no longer marked 120 BPM, keys are written in sharps and root notes are the real ones, note-off pads stay note-off, and saving over an MPC 3 project lists every sound so none opens silent.
- **Recording during Grid nudges.** A hit played exactly where a just-nudged note stood is no longer taken for that nudge.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
