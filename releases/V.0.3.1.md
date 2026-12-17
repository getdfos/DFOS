DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.1

_Built 7 Dec 2026._

- **A plugin in one of Main's insert slots:** on Main's Inserts page, PUSH on a slot, then PLUGIN and a plugin effect such as DFOS Hall: the plugin now sits in that slot and is heard there in Main's chain, and the slot's row shows its name. PUSH on the row opens its page, B2 CLEAR takes it out, and one undo brings back the slot as it was. Main has one plugin: PLUGIN on another slot moves it there. The slot is kept with the project. A project saved before V.0.3.1 keeps its plugin after the eight slots, and INSERT MAIN still says "MAIN + PLUGIN" for it. From the Mixer (SHIFT + PUSH on Main's strip), a new plugin goes in the first empty slot.
- **The FX PLUGIN list shows only effects:** the six waveform instruments (Saw Lead, Square Bass, Organ, Bell Keys, Strings and Sub Bass, marked "(wave)") no longer appear above the plugin files when you choose a plugin for an effect place, and inside a file that holds several plugins its instruments are no longer listed there. A plugin file from another maker whose kind DFOS cannot tell before loading it may still appear, and is turned away with a message if it is an instrument.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
