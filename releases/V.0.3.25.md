DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.25

_Built 9 Dec 2026._

- **The CustomLogo folder is always there.** When the card has no CustomLogo folder at its root, DFOS makes it after starting up, with a README that says what a logo needs. A folder that is there is never touched.
- **Plugins can draw their own page.** A VST2 plugin that supports it can draw its own picture in the front's place. A plugin with a DFOS front shows that first and its own picture behind SHIFT + B3. If its drawing stops for five seconds, DFOS shows its usual page and says so. Drawing never touches the sound.
- **Names.** DFOS Tape Echo's front now reads TAPE ECHO DECK; DFOS Spark's preset Texture/Space Echo is now Texture/Tape Space.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
