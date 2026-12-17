DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.58

_Built 13 Dec 2026._

- **Sample EQ: four bands.** A low shelf, two bells and a high shelf, drawn as the curve you hear over the sample's spectrum. The encoder picks the band; K1 FREQ, K2 GAIN, K3 Q; SHIFT + K1 the band's shape, SHIFT + K2 the band on or off. Earlier projects load their three bands onto bands 1, 2 and 4 and sound exactly as before.
- **Move a track.** COPY TO on the track overview has a fourth choice, MOVE: the track goes to the place chosen with everything that belongs to it (notes and automation in every sequence, mutes, clips, snapshots, macros, song steps, its plugins); the tracks between shift by one. One undo.
- **Track name presets.** On the track's name page B2 PRESET steps through 21 short names (Kick, Snare, Hats, Bass, 808, Keys, Vox, FX ...), SHIFT + B2 back.
- **Plugin effects: MIX.** SHIFT + B1 / B2 on a plugin effect's page set its MIX, 0 to 100 % (100 % as first loaded), the dry sound lined up with the plugin's own delay. Saved, undoable, heard in mixdowns.
- **Recall waiting.** The SEQ RECORD light pulses while played notes are waiting to be recalled (SHIFT + SEQ RECORD).
- **Chop from Trim.** CHOP pressed on TRIM opens Chop with the chop type on the encoder. Settings > Sampling > CHOP STARTS IN: the chop type a sample never cut opens with (Manual as first installed).

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
