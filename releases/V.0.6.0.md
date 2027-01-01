DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.6.0

_Built 1 Jan 2027._

- **5 [MASTER] effects for the whole mix.** EQ, COMP, COLOR, STEREO and LIMIT, by DFONIC, each with 8 presets and a live display. New projects have them on Main, switched off. Your older projects keep their own effects and their sound.
- **PAD FX for every pad.** 10 effects: Stutter, Tape Stop, Reverse, Crush, Ring, Tremolo, Gate, Auto-Pan, Spin Up and Scramble. Choose 1 for a pad and every hit starts it again, without using an insert slot. It is on SAMPLE, under B3 right after DRUM FX.
- **Machine modes.** Give all your outputs the sound of an early sampler: 9 machines, or your own rate and bits. Open Settings, Sound. Clean is the default and changes nothing.
- **A front panel for every insert effect.** All 63 built-in effects have their own face, with live meters and knobs that turn with K1 to K3. Tape Machine is out of the list, and projects that use it sound the same.
- **Presets for every insert effect.** Each effect has Default and at least 5 more presets, and the [MASTER] effects and Patina have 8. B2 PRESETS on an effect's page opens them as a list: turn the encoder to hear each one, press PUSH to keep it, or B3 CANCEL to go back to your own setting.
- **TO MIDI turns a sample into notes.** DFOS finds the melody and the chords in up to 60 seconds of sound. Listen first, then ADD puts them on a new track that plays your own sample or a piano. It is under B2 on SAMPLE and in OPTIONS on CHOP. Very low bass in a full mix, noise and drums work less well.
- **Copy several pads at once.** Press SHIFT + ERASE, then PUSH. Tap the pads, press PUSH again and choose a drum track. Copy the sounds alone, or the notes too, for this sequence or for all of them.
- **The Grid is a raster.** Every step is a cell, the steps have numbers, and each row has its pad's colour. The step that plays lights up.
- **NUDGE on the Grid is finer.** K1 moves notes in ticks, also with Timing Correct on. - and + move them by a Q step.
- **Hold NOTE REPEAT to see every rate.** A window shows all 15, and the encoder goes through them. 1/4T is new.
- **Hold 16 LEVELS to see every option.** A window shows them all, and the encoder goes through them. SHIFT + the encoder moves SEMITONES by octaves. The window stays open until you press the button again.
- **AMP ENV has a decay.** On SAMPLE, choose AD with a decay from the start or towards the end of the sound, or AHDS with hold and sustain. SHIFT + K3 switches between them. RELEASE is on the SHAPE page now. Your projects sound the same.
- **The TAP TEMPO screen is new.** The tempo stands large at the top, with a cell for every beat of the bar under it. You see your taps, the beat you hear and the swing.
- **Arrange starts with the song's steps.** Every step is a block with its number, name and repeats. Turn the encoder to choose one, hold SHIFT and turn to move it. K1 is its sequence, K2 its repeats and PUSH its name. B1 EDIT adds or deletes a step.
- **EDIT BARS on Arrange.** For work on single bars: PUSH puts a brace over them, and CUT, COPY, PASTE and DUP are on pads 1 to 4. You can edit the song while it plays. The blocks show their notes, or the waveform on an audio track.
- **SHIFT shows more on plugin pages.** Hold SHIFT to see the names and values that SHIFT + K1 to K3 set.
- **The data encoder is quiet where it has no function.** No message appears any more when you turn or press it there.
- **SAMPLE's pages open in a window.** Press B1, B2 or B3 once, turn to a page and press PUSH. OPTIONS on CHOP works the same way.
- **A small corner shows where SHIFT has more.** A filled corner on a button name or a knob means that SHIFT gives it another job. It takes the place of the BUTTON HINTS setting, which is gone.
- **Resample a performance.** Hold SAMPLE RECORD on Main or PERFORM and DFOS records what it plays, mutes and knob moves included. RESAMPLE START on Next bar makes takes that loop.
- **32 rhythm patterns for Flex Beat.** Hold a pad and the whole mix is repeated, swapped, gated, rolled or reversed in time with the song. Record the pads and knobs into the sequence and they play back where you heard them. Press SHIFT + PAD FX, then turn the encoder right.
- **Record by a tap on an empty pad.** On Sample Record, tap an empty pad and it records to that pad at once. B3 stops. ARM works as before. TAP EMPTY PAD RECORDS in Settings, Sampling, switches it off.
- **A launch time and Toggle for each clip.** On the Clip Matrix K1 sets when a clip starts: at the loop end, at the next bar or at once. On Toggle the same pad gives the track its own part back.
- **Timing grid for swing.** Choose 960, 480, 192, 96, 48 or 24 PPQ for the project with SHIFT + K3 on Main. At 960 swing sounds as before.
- **Stop the loops from any page.** SHIFT + STOP stops the Looper's loops while the sequence plays on. Press it again to start them together.
- **A loop on the pad you choose.** On the Looper, hold a pad and press PUSH.
- **Knob takeover on more pages.** PARAMETER TAKEOVER now works on plugins, the master effects, the Pad Mixer, the Looper's level and more. Values no longer jump when you come back to a page.
- **Play a pad and it is in focus.** Hit a pad on Main and the fader sets that pad's level at once.
- **PUSH on an empty pad opens SAMPLE SELECT.** Press the encoder on SAMPLE to choose a sound for it.
- **Swap 2 pads.** Trade the sounds only, or the sounds with their notes, so you can rearrange a kit without changing the beat.
- **Pad Copy asks first** when the pad already holds a sound, and takes a plugin along.
- **A kit asks before it replaces your sounds,** and lets you choose another bank.
- **ERASE clears a track's events.** Press ERASE on Main, or hold SAMPLE and press ERASE and a track's pad. Sounds and mix stay.
- **1 warning window for everything.** It opens in the middle of the screen, over the page you were on. B1 is always NO, B3 is always YES. It says what goes, what stays, and whether Undo brings it back.
- **Loops and snapshots too.** Do you clear loops while you perform? Turn off ASK BEFORE CLEAR in Settings, Pads and Buttons.
- **SD CARD ACCESS asks first** and says what happens to your unsaved work.
- **A new Power sheet.** 3 cards, and 1 line that says whether your project is saved.
- **The companion app.** Your unit's screen with every button, pad and knob, in the browser of a computer, tablet or phone connected by USB. Open 192.168.155.1:8321/app.
- **A page of its own.** The app can show the Mixer or another page while the unit shows something else.
- **A new HOME in the web console.** Your version, the audio load, the card, the open project and your 5 recent projects. Click a project to open it on the unit. HOME takes the place of SYSTEM, and the companion app that of SCREEN.
- **Updates from the web console.** It tells you when a new version is out, downloads it and sends it to the unit. You choose when to restart.
- **The look of your unit.** Both pages follow the look you chose, your own looks too: colours, letters, corners and shadows.
- **Sharp plugin pages.** The DFONIC plugins and the insert effects are drawn at the full sharpness of your screen.
- **SAMPLE SELECT shows the sample you stand on.** Its whole name, waveform, key, length and sample rate are beside the list, and scrolling is as fast as before. Stay on a long name for 1 second and it scrolls. The Browser opens where you left it, with the same file, and the tempo is read from names like "holdon92bpm".
- **Your own folders in the Browser.** Press SHIFT + B3 on SAMPLE SELECT and open FOLDERS. SET HERE keeps new projects in a folder you choose, anywhere on the card, or opens SAMPLE SELECT in your own sample folder every time.
- **1 folder for DFOS on the card.** Settings, logos, themes, chains, patches and logs are together in the folder DFOS AppData. Your old files are copied there and stay where they are. Projects and samples stay in MPC-SAMPLE.
- **Stems that do not sound twice.** In the .als beside your track stems, the submix and return tracks start muted.
- **Pads that felt late.** Pads no longer wait while DFOS writes to the card or updates the screen, and 2 fast hits on 1 pad both play.
- **Recorded track mutes** follow Settings, Track Mute. On Event they let sounds ring out. Mutes you recorded before sound the same.
- **Slow knob turns count.** A knob turned slowly now moves its value at once on Scaled takeover.
- **An effect you only tried stays out of the next project.** Opening another project from the web console while you were still choosing an effect or a preset could put that effect on its first track.
- **Kit Maker** shows pad A01 at the bottom left, as on the unit.
- **Your older projects sound the same.** A DFOS older than V.0.6.0 opens projects made with this version, but leaves out what it does not know.
- **Buttons that changed.** In an open insert the encoder no longer goes to another effect. PUSH opens the list of effects. On the older Master EQ, Compressor, Color, Stereo and Limiter pages, SHIFT + B2 switches the effect on and off. On Patina, B1 switches a section on and off. SAMPLE RECORD on Main and PERFORM opens Sample Record when you let go of it. On PERFORM's FX and BOTH the encoder does nothing, so you cannot change an effect by accident. On Flex Beat, B2 goes to the next Flex Beat set. On the Browser's OPTIONS page, Play File is on pad 8.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
