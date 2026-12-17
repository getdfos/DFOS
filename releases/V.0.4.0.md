DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.0

_Built 13 Dec 2026._

- **PAD BANK held + pad 1-8 on every page.** The pads now choose the bank on every page, as the encoder already did. On PAD FX, Flex Beat, KNOB FX, Track Mutes, Next Sequence, the Menu and other pages whose pads have jobs of their own, the page took the press and the bank stayed. PERFORM keeps its beats' banks.
- **Shortcut Map and STOP chords.** STOP held with the encoder (zooming on Chop) or with another press no longer opens the Shortcut Map, and the map opening or closing no longer leaves the page under it: Chop kept going back to slice 1.
- **Projects: projects, folders and MIDI files only.** Kits, keygroups and the files of older MPCs are no longer listed there; SAMPLE SELECT lists and loads them as before. A MIDI file's notes are now added to the open sequence: nothing on those tracks is erased. One undo takes the import back.
- **PERFORM: twelve effects of its own.** DIVE, FREEZE, SHARDS, GHOST, MELT, WOBBLE, BLOOM, RISER, SPIRAL, RESO, DROPS and THROW, chosen for an FX pad with PUSH or SHIFT + pad on PERFORM (not on PAD FX). K1-K3 shape each; DIVE, FREEZE, MELT and THROW are held, the others latched, as first chosen. Recorded into the sequence like the other effects, saved with the project, heard in mixdowns.
- **Web console on any screen.** On a computer it grows to fill the window; on a phone the screen, pads and buttons stand in one column (side by side when the phone is turned). Settings > WEB CONSOLE is Full control on a new install; a setting already chosen is kept.
- **Web console: Update.** With Full control the page has an Update tab: choose the release zip from getdfos.com (the one without the stem models); it is sent to the card and checked, and only PUSH on the MPC installs it (not while playing or recording). The version before is kept (Go back), and Restart the MPC asks on the unit first. Restarting the unit from DFOS has not been tried on an MPC yet.
- **Chop: EXTRACT to the pad you choose.** B1 EXTRACT, then press the pad the slice should go to (PAD BANK held + pad 1-8 for another bank); a pad that holds a sound asks first; B1 again sends it to the next empty pad. The next slice is then selected, so B1, pad, B1, pad lays out a kit.
- **Poly / Mono for a whole kit.** On Sample's PLAY tab, PAD BANK held + K2 sets Poly or Mono for every pad of the bank that holds a sample, + K3 for the whole track. One undo.
- **Flatten.** END is set where the sound is last heard, with the ring-out kept in the file past it; a looping pad keeps its loop point. Extract says the original is kept in the Pool.
- **Projects: when each was saved.** The date a project was last saved stands to the right of its name ("07 Nov"; "07 Nov 25" for another year).
- **A Submix's compressor shows its gain reduction.** Its page showed no reduction (and said MAIN INSERT) although it compressed; it now reads the Submix's own meter, as on tracks and Main.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
