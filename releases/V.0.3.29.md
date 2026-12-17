DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.29

_Built 9 Dec 2026._

- **Smooth nudging on the Grid.** K1 moves the selected notes one grid step per click with Timing Correct on (a note off the grid keeps its distance from it), or one tick per click with it off, faster when turned quickly. With notes selected, − and + nudge them too, one step a press, repeating when held, anywhere in the sequence; with nothing selected they still change lanes. Each move says where the note is now (bar.beat.tick and its distance from the grid), and a whole turn or run of presses is one undo. List Edit has a TICKS field: SHIFT + encoder moves an event by ticks.
- **Effect pages in colour.** Every built-in insert effect has a coloured front in its group's colour, and Choose Effect shows each group's colour.
- **Plugins and sample tracks together.** Plugin instruments now play exactly with sample tracks: while one is in the project, the other tracks wait the plugin's 9 ms. A plugin that keeps changing the delay it reports no longer causes gaps.
- **Plugin pages with their own controls.** A plugin made in the MPC Sample screen format can draw its own page with controls; the encoder, PUSH and − / + go to it, K1-K3 turn the values it names.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
