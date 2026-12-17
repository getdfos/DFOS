DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.32

_Built 10 Dec 2026._

- **SFZ instruments.** DFOS SFZ plays SFZ instruments through sfizz (BSD-2-Clause). Every .sfz in the card's SFZ folder, or in Content/SFZ, is a step of Instrument; a built-in tone plays when there are none. An instrument too big for the free memory is refused with "Too big", and the one before goes on playing.
- **Save and load programs.** Track > JOBS > SAVE PROGRAM saves a Drum or Keygroup track's program as Programs/<Name>.dfprog with its sounds beside it. The Browser lists it as a kit, and PUSH loads it onto the current track as one undo.
- **Previews only from a demo.** A kit or project in the Browser or Expansions plays only the demo with its name from a Previews folder ([Previews], Previews, Preview or Demos) in its pack or the folder beside it. Without a demo it stays silent.
- **A sequence's own tempo from the Tempo page.** SHIFT + B1 OWN TEMPO switches the open sequence's own tempo, as Sequence Edit > Tempo does.
- **Fewer stalls.** Auto Save's recovery copy of a project never saved no longer rewrites every sound each half minute, only what is new; long samples no longer hold up the panel for seconds.
- **Trim while playing.** A loop whose range is moved while it plays goes on from its loop point instead of jumping back to START. Zoomed in, a small arrow at the edge shows where the playhead is.
- **No load messages.** Choosing an insert, a plugin effect or an instrument and its becoming ready no longer show a message. A track's or pad's plugin effect shows the delay it adds by its page's title.
- **Looper LED ring.** Each loop tile shows a ring of 36 lights as far as the loop has gone, a waveform, a state chip with a symbol and word, a caption and a level bar.
- **Piano view, Graphite night.** Played white keys bone, unplayed ones graphite, black keys outlined in a gap, and the root a short bar. Light looks keep grey keys with lines between them; LCD looks are unchanged.
- **Bento Pop.** The progress line at the top is 4 px, black with the played part in magenta; a pressed B button's tab is shown inverted; a pad's loop mark is yellow for a loop and magenta for ping-pong.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
