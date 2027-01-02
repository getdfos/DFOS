DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.6.2

_Built 2 Jan 2027._

- **SEND TO MPC puts the kit on your pads.** A kit made on bank C lands on bank C of the track you are on, with its layers, levels and choke groups. Kits with several banks land on the same banks, and all other banks stay as they are.
- **It asks before sounds are replaced.** The window says which bank and track, and how many sounds are there now. REPLACE changes the whole bank, CANCEL changes nothing. Your notes stay, and 1 UNDO brings the old pads back.
- **The kit is on the SD card too.** You find it in the folder Programs, so you can load it into other projects. EXPORT can still put a kit only on the card.
- **Send again as often as you like.** Sounds that did not change are not loaded into your project a second time.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
