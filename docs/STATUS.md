# Milestones and unit sessions

What is built, what has been checked on a Tracker and what still needs a check. The short version is in the [README](../README.md#status),
and what changes for a player is in the [changelog](CHANGELOG.md).

## Milestones

| Milestone | What | State |
|---|---|---|
| M3 | o3-303 on the kit: the voice and distortion ported from Replicant 303 (the voice since rewritten on Open303, `docs/VOICE-303.md`), the delay, the sequencer (8 to 64 steps, accent, slide, tie, swing, gate, motion, p-locks, chains, undo), the GEN vault, the 303 screens | built and verified on the host, image statically gated; its unit check (M3-PLAN item 4) has no page in `docs/hw/` (`docs/M3-PLAN.md`) |
| M3b | The performance round: pad filter ladders, snapshots and morph, momentary FILL, ratchets, trig conditions, beat freeze, tempo nudge, scale-locked keyboard, assignable performance buttons | built 2026-10-25 and 2026-10-26; the beat freeze and the snapshot morph checked on the unit, the rest owed (`docs/M3B-PLAN.md`) |
| M3c | The bass-music round: growl, wobble, rolls, tape stop and reverse (crush, trance gate, pump, dive, riser and OTT are backlog) | built and unit-checked for growl, wobble and rolls (2026-10-26); by-ear checks owed (`docs/M3C-PLAN.md`) |
| UX | The new way the app is used: PERFORM, the HOME map, PATTERN SETUP, INSTRUMENT, MASTER, FILE, RECORD, the Config pages, the project with autosave, HELP | waves 1 to 6 built (2026-10-30 and 2026-10-31), checked on the unit by console only; SONG built and host-verified, unit check owed (`docs/UX-PLAN.md`) |
| SKIN | The obsidian skin, OBSIDIAN by default since SK8: the assets (SK1), the core, header and F row on HOME and SETUP (SK2, SK3), SONG (with SG2) and PERFORM (SK4) committed; INSTRUMENT (SK5), MASTER and RECORD (SK6), MODDED, GROWL and WOBBLE (MODS S3), FILE PROJECTS with its name keyboard and LIBRARY's classic fallback in the obsidian colours (SK7) built and host-verified; OBSIDIAN by default (SK8) built | in v0.5.0; read on the unit by console, the draw peak 5,685 µs against a budget of 6,000 (`docs/hw/2026-11-06-v050.md`); SU2, the rows by eye, owed (`docs/SKIN-PLAN.md`) |
| M4 | The HOOKS screen (sample launcher, synced sampling) | cancelled 2026-11-01: o3-303 is only a 303. The three Sample buttons open MODDED, GROWL and WOBBLE instead (`docs/MODS-PLAN.md`) |
| MODS | The 303 mods on MODDED (eleven controls, and MODS to turn them off), GROWL and WOBBLE on the Sample buttons: slices S0 to S4, the kit's strip area (KS1) | in v0.5.0; read in part on the unit by console (`docs/hw/2026-11-06-v050.md`); the rest of the unit gate, by hand and by ear, owed (`docs/MODS-PLAN.md` section 11) |
| PADS-TRACT | The pads-and-TRACT round (`docs/PADS-TRACT-PLAN.md`): project format 2.0, GAIN on TRACT and GROWL, WOBBLE's learnable knobs, one colour button per sound with chips, TRACT's STEPS layer and strip, PERFORM as an effects surface (rates, OCT-, the punches DIST, CUT LO, CUT HI, RESO); H3 (GATE, PUMP, DIVE) not built | built, host-verified, unit checks owed (by ear and by eye; the punch values, the CPU on TRACT); older projects are refused by design |

## On the Tracker

The unit sessions are in `docs/hw/`.

| Session | Image (commit) | What it showed |
|---|---|---|
| 2026-10-26, M3b-a | `f3c08e6` | The beat freeze: exact loop lengths, no clicks, a 10-minute soak clean; playback as before. Render CPU about 37 % of a block playing, peak 44.4 % |
| 2026-10-26, M3b ui and M3c | `78109ff`, then `2bf2944` | The growl costs +2.4 % of a block after the optimisation (it was +7 %); everything on peaks at 49.9 %, 0 over-budget; a 10-minute soak clean; the snapshot morph clean |
| 2026-10-30, FT812 fill rate | o3-sdk `apps/fillrate` | The display's sprite limit per line (about 216 at cell 100); the input to the skin's design |
| 2026-10-30, U3 | `93382bf` | SETUP and INSTRUMENT on the screen; autosave with 0 underruns; the project back after a reboot |
| 2026-10-30, U5 | `0f95cc5` | Waves 4 and 5: MASTER, FILE, the Shift row's labels, PERFORM SETUP; a 1-bar and a 30 s take written to the card, CPU 33 to 35 % while recording |
| 2026-10-31, U6a | `767f33e` | Wave 6 (C1): the Config pages 303 and DEEP and their values after a reboot; a DEEP value no longer drops the project at boot |
| 2026-11-01, SU1p | `c2e050c` | The skin's console rows: every main screen skinned, boot no slower, render max 49.4 % recording; the skin's draw peak 2.6 to 5.1 ms against its 2 ms budget, with 0 dropped frames. The rows by eye are owed |
| 2026-11-01, MIDI | `c2e050c` | USB MIDI from a computer: notes on pitch, clock follow exact from 60 to 300 BPM, no drift in 10 minutes, clock out within 0.001 %, learn after a restart, a 20-minute soak clean; a cold Start is about 25 ms late (fix MC1) |
| 2026-11-06, B1 to B3 | `9f3e1a2` | Ten backlog items: the ROOT and the key LEDs, FILE LIBRARY's slots, Left and Right with an F key held, MIDI accent at velocity 96 (about 2.3 times louder in a USB capture); render max 50.1 %, 0 underruns |
| 2026-11-06, B4 to B6 | `51dd939` | The ladder rows on HOME, the held repeat, the encoder's curve, a learned CC moving CUTOFF; render max 53.2 %, 0 underruns; the skin's draw over the 2,000 µs budget it had then, so the budget became 6,000 µs |
| 2026-11-06, v0.5.0 | `4df5c20`, `d39ce44`, then the tag `108f63f` | OBSIDIAN by default, INSTRUMENT's new layout, GROWL's and WOBBLE's F8, MODS; the skin's draw peak 5,685 µs; render max 58.5 % on HOME and 64.8 % once across the round, 0 underruns; the tagged image started. One hang after a console `reset`, until a power cycle, cause unknown |
| 2026-11-06, the new voice | `0bdac3c` | Render max 39.7 % at stock and 49.8 % with the mods, growl, wobble, distortion and delay on, 0 underruns; a project saved by v0.5.0 loads (`docs/hw/2026-11-06-v051.md`) |
| 2026-11-07, the voice measured against a TB-303 recording | `cf682d4` | Render max 49.5 % over ten rows (mods_all), 0 underruns over 792,491 blocks, no crash (`docs/hw/2026-11-07-cf682d4.md`) |
| 2026-11-12, TRACT and the knobs | `964cdbd` | The TRACT page on the unit; render 44.8 % running and 53.0 % max with the tract off, 53.2 % and 62.2 % with it on at 50 %, 0 underruns; the skin's draw peak 5,726 µs (`docs/hw/2026-11-12-964cdbd.md`) |

U1 and U2 have no results recorded (their pages say `to fill`); U4 was superseded by U5 before it was installed.

Needs more testing on the unit: the pads, the knobs and the LEDs by hand; the encoder rows, tap tempo, NameEntry, LOAD and REVERT; DIN MIDI and
MIDI learn with a real controller; the SONG screen (a song with repeats by ear); HELP by eye; the growl's vowels and the wobble's rates by
ear; SU1's rows by eye; the MODDED, GROWL and WOBBLE pages and their mods by hand and by ear (MODS-PLAN section 11); and the list under "Not shown on a unit yet" in [CHANGELOG.md](CHANGELOG.md). The card cases of U2 (a card pulled during a save, no card, write-protect, a card swap) were dropped by the
maintainer and are not planned.

USB audio out, saving to the card and MIDI come from o3-sdk's M2b and are used here: the project autosaves to the card, and MIDI notes
play the voice.
