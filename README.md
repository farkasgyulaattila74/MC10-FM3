# MC10-FM3

Custom firmware for the **PaintAudio MIDI Captain 10** (MC10), made to control a **Fractal Audio FM3**, with a browser-based config editor. No compiling needed.

> Unofficial project. It is not made by, or affiliated with, PaintAudio or Fractal Audio Systems.

![MIDI Captain 10 running the firmware in normal mode](docs/images/pedal-normal-mode.jpg)

## What it is

A foot controller layout built for playing live, treating the MC10 like a small pedalboard:

- **Presets and scenes** on dedicated switches. The display and LEDs follow what the FM3 actually does: preset, scene, effect on/off, channels, tempo.
- **Six dedicated "stomp-box" effects** on switches 1–3 (factory layout; in the editor any switch can do any job): a short press is one effect, a long press another. Each has its own place and LED, so you step on it without reading the display.
- **Combos** (two switches at once) for amp and delay channels, looper on/off and looper mode.
- **Live looper mode**: REC, PLAY, STOP, ONCE, REVERSE, HALF and ERASE on their own switches. The LEDs and display follow the FM3 looper, whether you press on the pedal or on the FM3.
- **Change the layout without compiling**: the config editor is a single HTML file that talks to the pedal over USB. You can keep several configs on the pedal and pick one at start-up with the encoder.

## Photos

| Normal mode, following the FM3 preset and scene | Looper mode, following the FM3 looper |
|---|---|
| ![Pedal and FM3 showing the same preset and scene](docs/images/pedal-with-fm3-preset-sync.jpg) | ![Pedal in looper mode next to the FM3 looper screen](docs/images/pedal-looper-with-fm3.jpg) |

![Looper mode close-up](docs/images/pedal-looper-mode.jpg)

## Downloads

Current version: **firmware 6.24.0**, editor **v2.4m**, setup guide **v3.3**. They belong together.

| What | Where |
|---|---|
| Firmware (`.uf2`) | [release/6.24.0/FM3_MC10Std_C6.24.0.uf2](release/6.24.0/FM3_MC10Std_C6.24.0.uf2) |
| Setup guide (PDF, 10 pages) | [release/6.24.0/MC10_Setup_Guide_v3.3.pdf](release/6.24.0/MC10_Setup_Guide_v3.3.pdf) |
| Config editor (HTML) | [release/6.24.0/mc10_konfig_editor_v2.4m.html](release/6.24.0/mc10_konfig_editor_v2.4m.html) |
| Everything that is new, and how to go back | [release/6.24.0/README.md](release/6.24.0/README.md) |

**Read the setup guide first.** It covers the FM3 settings, assigning the effects, loading the firmware, the editor, and troubleshooting.

The previous version, 6.21.5, is still here: firmware in [Releases](https://github.com/farkasgyulaattila74/MC10-FM3/releases),
guide [docs/MC10_Setup_Guide_v3.1.pdf](docs/MC10_Setup_Guide_v3.1.pdf), editor [editor/mc10_konfig_editor_v1.35m.html](editor/mc10_konfig_editor_v1.35m.html).

## What's new in 6.24.0 (since 6.21.5)

The full list is in [release/6.24.0/README.md](release/6.24.0/README.md). In short:

**A new display.**
- Every label is drawn in FreeSans Bold, with a new layout.
- Choose the font size of the grid labels, preset name, scene name and info rows: 7 to 18 pt.
- Move the text rows; **Fit rows** centres the scene name in the free space.
- Hide the EXP, BATT or volume rows. A hidden part is switched off, not just invisible.
- A config whose rows do not fit still runs, with the default layout and a red **LAYOUT ERROR** at start-up.

**Any job on any switch.**
- On all ten switches, the short and the long press can each be: effect on/off (following an FM3 block and
  lighting a grid box), scene, TAP, Preset + / Preset −, single send or looper control.
- A–D can be scene or on/off switches; the six grid boxes can go to any on/off press.
- One rule: scene and on/off do not share a switch.
- TAP blinks in its own colour.
- Tuner and Metronome can switch off when the preset changes (**Off on preset change**).
- The factory layout is unchanged.

**Fixes.**
- With MIDI clock on, the pedal no longer misreads the FM3's state.
- The lower-row LEDs show the long press on the right LED.
- Several smaller fixes for NOT SYNC, the looper and the scene LEDs.

**A new editor (v2.4m).**
- New look: folding panels, Undo/Redo, a drawing of the switches, Try mode, a list of changes before Send,
  backup of all configs into one ZIP, dark mode.
- A CC list next to every CC field, with suggestions.
- Picking a type fills in the label, the colour and the on/off values.
- FACTORY and DEFAULT in the list of configs; unsaved changes are protected.
- Accents become plain letters; the editor never sends what the pedal would reject.
- A display preview that matches the pedal pixel for pixel.
- An **Axe-Fx II CCs** button.

**Your 6.21.5 configs still load.** Use editor v2.4m from now on.

## Earlier betas

Everything in these betas is in 6.24.0. The folders stay for reference:
[6.23.5-font-beta1](beta/6.23.5-font-beta1), [6.23.4-font-beta2](beta/6.23.4-font-beta2),
[6.23.2-font-beta1](beta/6.23.2-font-beta1), [6.22.0-beta2](beta/6.22.0-beta2), [6.22.0-beta1](beta/6.22.0-beta1).

## What you need

- PaintAudio MIDI Captain 10
- Fractal FM3
- **Two** 5-pin MIDI cables: pedal OUT → FM3 IN **and** FM3 OUT → pedal IN. The pedal needs both directions to follow the FM3; with only one cable the display shows `NOT SYNC`.
- A USB cable that carries data (many are charge-only)
- Chrome or Edge on a computer, for the editor

## Quick start

1. **FM3 settings** (Setup → MIDI/Remote): MIDI channel 1, Program Change on, Ignore Redundant PC off. Guide, section 2.
2. **Assign the effects** on the FM3 to the CCs the pedal sends. Guide, section 3.
3. **Load the firmware**: the same procedure as PaintAudio's own firmware updates, using this `.uf2`. Guide, section 4.
4. Connect both MIDI cables and power up. The display shows the FM3 preset name and scene.

## Default layout

Switches are numbered 1–5 on the top row and 6–10 on the bottom row.

| Switch | Short press | Long press |
|---|---|---|
| 1 | Drive | Compressor |
| 2 | Chorus | Flanger |
| 3 | Delay | Reverb |
| 4 | Tap tempo | — |
| 5 | Preset + | — |
| 6 | Scene 1 | Scene 5 |
| 7 | Scene 2 | Scene 6 |
| 8 | Scene 3 | Scene 7 |
| 9 | Scene 4 | Scene 8 |
| 10 | Preset − | — |

| Two switches together | What it does |
|---|---|
| 5 + 10 | Looper block on / off |
| 1 + 6 | Enter or leave looper mode |
| 6 + 7 | Amp channel A ↔ B |
| 7 + 8 | Amp channel C ↔ D |
| 8 + 9 | Delay channel A ↔ B |
| 9 + 10 | Delay channel C ↔ D |

In the editor you can change what every switch does (short and long press), the CC numbers and MIDI channel, the channel combos, the display, the colours and the start-up preset.

## Config editor

![The config editor](docs/images/editor.png)

Download the HTML file and open it in Chrome or Edge. Nothing to install, it works offline and uploads nothing. Hold switch 1 while powering the pedal on to enter config mode, then press **Connect pedal**. Full walkthrough in the guide, section 6.

## License

Free for personal, non-commercial use. You may not sell it, bundle it into a paid product, or use it to earn money.

Source code is not published. Support and collaboration are at my discretion.

Third-party components (such as the arduino-pico core) keep their own licenses.

## Feedback

Questions and bug reports: use **Issues** on this page.
