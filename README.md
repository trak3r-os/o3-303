<p align="center">
  <img src="logo/logo.png" alt="A drawing of a groovebox, above the words 303 ENGINE" width="560">
</p>

<h1 align="center">o3-303</h1>

<p align="center"><b>Turn the Tracker into an acid bass machine: a 303-style voice, a step sequencer you play on the 48 pads, and a performance screen.</b></p>

<p align="center">
  <a href="https://github.com/trak3r-os/o3-303/releases"><img src="https://img.shields.io/github/v/release/trak3r-os/o3-303?include_prereleases" alt="Latest release"></a>
  <a href="docs/MANUAL.md"><img src="https://img.shields.io/badge/manual-read%20it-e5533d.svg" alt="Player's manual"></a>
  <a href="docs/CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-what%27s%20new-e5533d.svg" alt="Changelog"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg" alt="License: GPL-3.0-or-later"></a>
  <a href="https://github.com/trak3r-os/o3-sdk"><img src="https://img.shields.io/badge/built%20on-o3--sdk-555555.svg" alt="Built on o3-sdk"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C.svg" alt="C++17">
  <img src="https://img.shields.io/badge/target-MK66%20Cortex--M4F-lightgrey.svg" alt="Target: MK66 Cortex-M4F">
</p>

<p align="center">
  <a href="https://o3chords.com/o3-303/"><b>Play it in your browser</b></a> ·
  <a href="https://github.com/trak3r-os/o3-303/releases"><b>Download</b></a> ·
  <a href="docs/MANUAL.md"><b>Manual</b></a> ·
  <a href="docs/MANUAL.md#4-the-first-five-minutes"><b>First five minutes</b></a> ·
  <a href="docs/CHANGELOG.md"><b>What's new</b></a> ·
  <a href="#build"><b>Build it</b></a>
</p>

<p align="center">
  <a href="https://o3chords.com/o3-303/"><img src="docs/img/home.png" alt="HOME while a line plays: sixteen steps with accents and slides, over the eight sound knobs" width="720"></a>
</p>

<p align="center"><a href="https://o3chords.com/o3-303/">o3chords.com/o3-303</a> runs this firmware in a web page: the same screens, pads and sound, with nothing to install.</p>

> **Unofficial.** o3-303 is not affiliated with or endorsed by Polyend. "Tracker" is used only to describe the hardware it runs on.
> o3-303 is a whole firmware: it replaces the unit's own software while it is installed, so back up your card first.

## What is it?

One instrument: a monophonic bass line in the spirit of the TB-303, with a sequencer built around accent, slide and the filter. You keep
the hardware you know, the pads, the buttons, the encoder and the screen, and they all become the 303.

- **The voice.** Saw or square wave, cutoff, resonance, envelope, accent and thirteen Devil Fish-style mods. One switch, MODS, turns the mods
  off to hear the plain 303.
- **Growl and wobble.** A vowel filter and an LFO synced to the tempo, with a five-model distortion and a delay.
- **The sequencer.** 48 patterns of 1 to 64 steps, with accent, slide, tie and rest. A step can ratchet, play only now and then, or
  hold its own value of a knob, and knob moves can be recorded as motion.
- **PERFORM.** The 48 pads become live actions (mute, fills, rolls, freeze, tape stop, wobble), eight sound snapshots with a morph, a pad
  ladder for the filter, and a keyboard.
- **SONG.** Rows of patterns played in order, with repeats and transposes.
- **512 ready-made lines and sounds** in eight banks, to start from.
- **Projects that save themselves** to the card while you play, and RECORD to keep what you play as a WAV.
- **MIDI.** Play it from a keyboard, follow a clock, teach it a controller.

## Watch it

<p align="center">
  <a href="https://www.youtube.com/watch?v=bUtB6O8NINg"><img src="docs/img/video.jpg" alt="The o3-303 tutorial on YouTube: the steps of a line, the pads and the keys to press" width="720"></a>
</p>

<p align="center">The tutorial, from the first note to a song.</p>

## The screens

<table>
  <tr>
    <td><a href="docs/MANUAL.md#perform"><img src="docs/img/perform.png" alt="PERFORM: four rows of actions for the pads" width="400"></a></td>
    <td><a href="docs/MANUAL.md#tract"><img src="docs/img/tract.png" alt="TRACT: the profile of a mouth that shapes the sound" width="400"></a></td>
  </tr>
  <tr>
    <td align="center"><b>PERFORM</b>: the pads as live actions</td>
    <td align="center"><b>TRACT</b>: the bass line through a mouth</td>
  </tr>
  <tr>
    <td><a href="docs/MANUAL.md#song"><img src="docs/img/song.png" alt="SONG: five rows with pattern, repeats and transpose" width="400"></a></td>
    <td><a href="docs/MANUAL.md#modded"><img src="docs/img/modded.png" alt="MODDED: soft attack, decay, accent decay, slide and sweep" width="400"></a></td>
  </tr>
  <tr>
    <td align="center"><b>SONG</b>: patterns in order, with repeats</td>
    <td align="center"><b>MODDED</b>: the mods of the 303, one by one</td>
  </tr>
</table>

The pictures come from the o3-303 simulator, which draws the same screens as the unit. Click one for the manual.

## Get it on your Tracker

1. **Download** `o3-303-<version>.ptf` and `SHA256SUMS` from the [releases](https://github.com/trak3r-os/o3-303/releases) page, and check the
   download with `sha256sum -c SHA256SUMS`.
2. **Back up** the whole SD card, and keep the firmware you run now on your computer: that is your way back.
3. **Install** it from the card with the unit's hidden reset button, or over USB from a firmware with the console.
   [Section 2 of the manual](docs/MANUAL.md#2-install-it-and-go-back-to-the-stock-firmware) has every step, and how to go back.

Then read [the first five minutes](docs/MANUAL.md#4-the-first-five-minutes). After that you can stop reading and play.

## Learn it

- [The player's manual](docs/MANUAL.md): everything, with a picture of every screen
- [The panel at a glance](docs/MANUAL.md#3-the-panel-at-a-glance) and [the pads](docs/MANUAL.md#6-the-pads)
- [The screens, one by one](docs/MANUAL.md#5-the-screens-one-by-one)
- [Experiment without fear](docs/MANUAL.md#7-experiment-without-fear): snapshots, undo and how to get back
- [MIDI](docs/MANUAL.md#10-midi), [recording a take](docs/MANUAL.md#11-recording-a-take) and [the two looks](docs/MANUAL.md#13-two-looks-classic-and-obsidian)
- [When something goes wrong](docs/MANUAL.md#14-when-something-goes-wrong)
- [The changelog](docs/CHANGELOG.md): what changes in each release

## Status

o3-303 is a pre-release, and it needs more testing. Each [release](https://github.com/trak3r-os/o3-303/releases)'s notes list what has been
checked and any known problem.

What is built and what each session on a Tracker showed is in [docs/STATUS.md](docs/STATUS.md).

## Build

No unit needed for the first part: the simulator runs the app on a computer, and writes the screens as PNG and the sound as WAV.

The two repositories side by side (o3-sdk next to this directory, `-DO3SDK_DIR=<path>` otherwise):

```sh
git clone https://github.com/trak3r-os/o3-sdk.git
git clone https://github.com/trak3r-os/o3-303.git
cd o3-303
```

The host build needs CMake 3.24 or newer and a C++17 compiler; the image needs the ARM GNU toolchain 15.3.rel1.

```sh
cmake -S . -B build-host
cmake --build build-host -j4
ctest --test-dir build-host --output-on-failure

# the app in the simulator: PNG snapshots of the screen and the pads, and the audio as a WAV
mkdir -p /tmp/o3_303
build-host/app/o3_303_sim --scenario app/scenarios/boot.txt --out /tmp/o3_303

# the firmware image: build-mk66/app/o3_303.ptf
cmake -S . -B build-mk66 -DO3SDK_PLATFORM=mk66 -DARM_GNU_ROOT=<arm-gnu-toolchain-15.3.rel1 dir>
cmake --build build-mk66 -j4
```

## Layout

`app/` the app, its screens and its scenarios · `app/seq/` the sequencer, the pattern operations and the preset generator ·
`units/` its DSP units (`acid_voice`, the voice; `distortion`; `freeze`, the beat freeze and its modes; `growl`) · `tests/` host tests · `third_party/replicant303/` the pinned Replicant 303
sources (MIT) the ports are tested against · `docs/` the design and the plans · `.claude/` the agent harness, from o3-sdk. Start with
[CLAUDE.md](CLAUDE.md).

## Documents

<details>
<summary><b>The design, the plans and the unit sessions</b></summary>

| Document | What it is | Read it when |
|---|---|---|
| [docs/MANUAL.md](docs/MANUAL.md) | The player's manual: install, the panel, the first five minutes, every screen with its picture, projects, settings, MIDI, troubleshooting | to play the instrument |
| [docs/CHANGELOG.md](docs/CHANGELOG.md) | What changes for a player in each release, and what the unit has shown of it | before installing a release |
| [docs/STATUS.md](docs/STATUS.md) | The milestones, the sessions on the unit and the checks still owed | to know how far each part is |
| [CLAUDE.md](CLAUDE.md) | The rules for agents and contributors: the framework, the hard rules, the build and the tests | before changing anything |
| [docs/DESIGN-303.md](docs/DESIGN-303.md) | The design: the sound, the sequencer's data and the open decisions (section 8); HOOKS (section 7) is cancelled. Its status block says which controls have moved on | for what the app is and why |
| [docs/UX-303.md](docs/UX-303.md) | The specification of the screens, buttons, pads, Config, HELP and the project | before touching a screen, a button or a pad |
| [docs/UX-PLAN.md](docs/UX-PLAN.md) | The slice plan for the UX waves, with each slice's state and the unit checks owed | to see what is built and what the unit still has to show |
| [docs/SKIN-PLAN.md](docs/SKIN-PLAN.md) | The obsidian skin: the look, the budgets, the o3-sdk contracts and slices SK1 to SK8 | before working on the skin |
| [docs/M3-PLAN.md](docs/M3-PLAN.md) | M3, the first playable 303: the voice, the distortion, the sequencer and the vault | for the voice, the distortion and the sequencer's first form |
| [docs/M3B-PLAN.md](docs/M3B-PLAN.md) | M3b, the performance round: ladders, snapshots, FILL, ratchets, the freeze | for the performance features |
| [docs/M3C-PLAN.md](docs/M3C-PLAN.md) | M3c, the bass-music round: growl, wobble, rolls; the cut items as backlog | for the growl, the wobble, the rolls |
| [docs/MODS-PLAN.md](docs/MODS-PLAN.md) | The 303 mods on MODDED, GROWL and WOBBLE on the Sample buttons, HOOKS cancelled: the slices S0 to S4, the unit gate and the decisions | for the mods, the Sample buttons and what the unit still has to show |
| [docs/hw/](docs/hw/) | The unit sessions: one page per session with its image, checklist, results and what was left | before a unit run, and to know what the unit has shown |
| [o3-sdk `docs/FRAMEWORK.md`](https://github.com/trak3r-os/o3-sdk/blob/main/docs/FRAMEWORK.md) | The kit's guide: layers, units, the engine, the controls convention, HELP, the file API and the rules | before writing a unit or a screen |

</details>

<!-- o3chords: the nine notes -->
## One note of a chord

Every project at [o3chords.com](https://o3chords.com/) is a note, and three notes make a chord. o3-303 is the A of F major.

| Chord | | | |
|---|---|---|---|
| **C major** | **C** · [o3Chords](https://o3chords.com/)<br>a chord instrument you build | **E** · [rpi-audio](https://o3chords.com/rpi-audio/)<br>a USB audio box on a Raspberry Pi 5 | **G** · [zero-synth](https://o3chords.com/zero-synth/)<br>a synth on a Raspberry Pi Zero |
| **F major** | **F** · [track3r-os](https://o3chords.com/track3r-os/)<br>firmware for the Polyend Tracker | **A** · **o3-303**<br>the Tracker as an acid bass machine | **C** · [o3-voc03er](https://o3chords.com/o3-voc03er/)<br>the Tracker as a vocoder |
| **G major** | **B** · [o3-sdk](https://o3chords.com/o3-sdk/)<br>the kit to write your own | **D** · [ScratchTJ](https://o3chords.com/scratchtj/)<br>a scratch deck you can print | **G** · [KuboShow](https://o3chords.com/kuboshow/)<br>live visuals and projection mapping |

## Credits and licence

The voice's filter, envelope law and amplifier are ported from [Open303](https://github.com/RobinSchmidt/Open303) by Robin Schmidt (MIT), with the
numbers it measured on a TB-303. The accent's sweep and the mods follow [Robin Whittle's published Devil Fish notes](https://www.firstpr.com.au/rwi/dfish/).
The oscillator's method, the distortion, the step model and the preset generator are ports of [Replicant 303](https://github.com/DanimanX/Replicant303)
by Daniel Rojas Grasset (MIT). [THIRD_PARTY.md](THIRD_PARTY.md) has the full list.

o3-303 is GPL-3.0-or-later ([LICENSE](LICENSE)).
