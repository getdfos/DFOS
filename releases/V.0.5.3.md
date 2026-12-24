DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.5.3

_Built 24 Dec 2026._

**Known issue:** switching off a built-in effect on a pad silences that pad. Leave the effect on or remove it. This is fixed in the next version.

- **Effects switch off and on everywhere.** EQ, COMP, COLOR, STEREO, LIMIT and every other built-in effect can now be bypassed on a pad (each of its 4 slots), on a submix (both slots) and on a return, as they already could on a track and on Main. It is the same switch in each place: MUTE or B3 on the effect's page, B2 on a mastering page, SHIFT + B3 in the Inserts list. The effect keeps its values, 1 undo takes the switch back, and it is saved with the project, silent in exports too, and kept by FX snapshots (returns) and chain templates (returns).
- **A newly chosen effect is always heard.** When a bypassed effect was taken out of a slot, the slot stayed bypassed and the next effect put there made no sound. An empty slot has no bypass any more.
- **The Inserts list shows a bypassed plugin.** It says (off) behind the plugin's name, as it does for an effect. A return's plugin has its name in that list too.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
