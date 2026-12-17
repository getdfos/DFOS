DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.21

_Built 9 Dec 2026._

- **DFOS ASR10 and DFOS SP1200 are back,** with new coloured fronts and new controls: Width and Duck on the ASR10, Mix, Decay and Sens on the SP1200. Projects that used them, or their old ASR10-X and SP1200-X names, find them again.
- **Four rebuilt DF effects:** DFOS G Bus, DFOS E EQ, DFOS Passive EQ and DFOS 609 Comp, each with its own coloured front and 16 presets.
- **Grid order.** Settings > Sequencer > GRID ORDER: A1 at top (as before) or A1 at bottom, like the pads.
- **Looper pan.** On the Looper, SHIFT + encoder pans the selected loop.
- **A track to USB and to a submix at once.** Choosing a submix on the Track page's OUTPUT row now keeps the track's USB output, shown as "Sub 1 + USB".
- **Delete Track takes the track out of every sequence,** as one undo step.
- **Keygroup programs load better:** keygroup tracks in MPC 2 and MPC 3 projects play their notes across the keys, the program's type is read however it is written, and the number of keygroups is read where the MPC puts it.
- **A plugin DFOS took out says so:** a project that names one of the old prebuilt DF effects shows "<name>: removed from DFOS".
- **CustomLogo folder.** On a new card DFOS makes a CustomLogo folder with a README that says how to add your own startup logo.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
