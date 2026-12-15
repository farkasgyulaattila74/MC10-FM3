# MC10-FM3

Custom firmware for the **PaintAudio MIDI Captain 10** (MC10), made to control a **Fractal Audio FM3**, with a browser-based config editor. No compiling needed.

> Unofficial project. It is not made by, or affiliated with, PaintAudio or Fractal Audio Systems.

![MIDI Captain 10 running the firmware in normal mode](docs/images/pedal-normal-mode.jpg)

## What it is

A foot controller layout built for playing live, treating the MC10 like a small pedalboard:

- **Presets and scenes** on dedicated switches. The display and LEDs follow what the FM3 actually does: preset, scene, effect on/off, channels, tempo.
- **Six dedicated "stomp-box" effects** on switches 1–3: a short press is one effect, a long press another. Each has its own place and LED, so you step on it without reading the display.
- **Combos** (two switches at once) for amp and delay channels, looper on/off and looper mode.
- **Live looper mode**: REC, PLAY, STOP, ONCE, REVERSE, HALF and ERASE on their own switches. The LEDs and display follow the FM3 looper, whether you press on the pedal or on the FM3.
- **Change the layout without compiling**: the config editor is a single HTML file that talks to the pedal over USB. You can keep several configs on the pedal and pick one at start-up with the encoder.

## Photos

| Normal mode, following the FM3 preset and scene | Looper mode, following the FM3 looper |
|---|---|
| ![Pedal and FM3 showing the same preset and scene](docs/images/pedal-with-fm3-preset-sync.jpg) | ![Pedal in looper mode next to the FM3 looper screen](docs/images/pedal-looper-with-fm3.jpg) |

![Looper mode close-up](docs/images/pedal-looper-mode.jpg)

## Downloads

| What | Where |
|---|---|
| Firmware (`.uf2`) | [Latest release](https://github.com/farkasgyulaattila74/MC10-FM3/releases/latest) |
| Setup guide (PDF, 9 pages) | [docs/MC10_Setup_Guide_v3.1.pdf](docs/MC10_Setup_Guide_v3.1.pdf) |
| Config editor (HTML) | [editor/mc10_konfig_editor_v1.35m.html](editor/mc10_konfig_editor_v1.35m.html) |

**Read the setup guide first.** It covers the FM3 settings, assigning the effects, loading the firmware, the editor, and troubleshooting.

## Beta: firmware 6.23.5-font-beta1 (16 and 18 pt)

The newest beta: [beta/6.23.5-font-beta1](beta/6.23.5-font-beta1). It contains the firmware, editor **v2.4m-font-beta1** and setup guide **v3.3-beta2** ([PDF](beta/6.23.5-font-beta1/MC10_Setup_Guide_v3.3-beta2.pdf)). **Use the editor from that folder with this firmware.** It is 6.23.4-font-beta2 plus two larger font sizes; everything else is unchanged.

- **16 and 18 pt** for every font size in the editor (grid labels, preset name, scene name, info rows, numbers). A 16 or 18 pt scene name fits even with all bottom rows shown — press **Fit rows**. Hiding the EXP, BATT and volume rows gives it more room.
- The display is 240 pixels wide, so at 16 and 18 pt fewer letters fit: a long name ends in dots. The editor's drawing shows exactly what the pedal will show.
- The editor sends a config with 16 or 18 pt only to a pedal with firmware 6.23.5-font-beta1 or newer.

To go back to 6.23.4-font-beta2, first set every font size to 14 pt or smaller and send the config again, then load the older firmware and use its editor.

The author tested it for a full day on the pedal and uses it live; no other players have tested it yet. Try it at home before you take it on stage. If you try it, please report what you find under **Issues**.

## Beta: firmware 6.23.4-font-beta2 (any job on any switch, TAP colour, Tuner/Metronome off on preset change)

The previous beta: [beta/6.23.4-font-beta2](beta/6.23.4-font-beta2). It contains the firmware, editor **v2.3m-font-beta2** and setup guide **v3.3-beta1** ([PDF](beta/6.23.4-font-beta2/MC10_Setup_Guide_v3.3-beta1.pdf)). **Use the editor from that folder with this firmware.** It builds on 6.23.2-font-beta1 (same display font and layout settings).

- **Any job on any switch:** on all ten switches, short and long press can each be an effect on/off (following an FM3 block and lighting a grid box), a scene, TAP, Preset + / Preset −, a single send or looper control. One rule: scene and on/off do not share a switch.
- **TAP blinks in its own colour** (the left colour of the TAP press; black blinks orange), in time with the FM3.
- **Tuner and Metronome can switch off when the preset changes** (tick **Off on preset change** in the editor): on Preset + / Preset − on the pedal and on a preset change on the FM3.
- **The editor fills in colours and on/off values** for the type you pick, and offers short value lists (scene 1–8, on/off, amp/delay channel A–D). Tuner, Metronome and Input 1/2 Volume are in the CC list.

To go back to 6.23.2-font-beta1, first send the FACTORY config from the new editor, then load the older firmware and use its editor.

It has been tested on the author's pedal (TAP colours, Tuner and Metronome off on preset change, scene changes, NOT SYNC); no other players have tested it yet. If you try it, please report what you find under **Issues**. Setup guide v3.3-beta1 describes the new editor, the display layout settings and the new switch functions.

## Beta: firmware 6.23.2-font-beta1 (new display font)

A beta with a new look for the display: [beta/6.23.2-font-beta1](beta/6.23.2-font-beta1). It contains the firmware, editor v1.39m-font-beta1 and the new editor **v2.0m-font-beta3** (a simpler screen: folding panels, undo, Try mode, LED colour suggestions, backup of all configs; same configs as v1.39m, please test it). **Use an editor from that folder with this firmware.** The folder's README lists everything that changed since 6.22.0-beta2 and how to go back.

- **FreeSans Bold font** on the whole display, and an editor preview that matches the pedal pixel for pixel.
- **Font sizes** (7–14 pt) for the grid labels, preset name, scene name and info rows, and movable text rows, with a **Fit rows** button.
- **Hide the EXP, BATT or volume parts** of the display; a hidden part is also switched off.
- A config whose rows do not fit still works: the pedal uses the default layout and shows **LAYOUT ERROR**.

It has been tested on the author's pedal; no other players have tested it yet. If you try it, please report what you find under **Issues**. The setup guide does not describe the new display settings yet.

## Beta: firmware 6.22.0-beta2 (until 17 December 2026)

A beta of the next version is available for testing: [beta/6.22.0-beta2](beta/6.22.0-beta2). It contains the firmware, editor v1.36m-beta9, editor v1.36m-beta10 and setup guide v3.2-beta4. The folder's README lists what changed since beta1 and how to go back.

**If you try the beta, use an editor from that folder (v1.36m-beta9 or beta10).** The older editor in [beta/6.22.0-beta1](beta/6.22.0-beta1) (v1.36m-beta3) can delete a config when Rename fails to read it from the pedal.

- **Switches A–D (6–9): scene or on/off.** Each one can stay a scene switch or become an on/off switch that follows an FM3 block, like switches 1–3.
- **The effect grid can be arranged in the editor**, including boxes for the on/off presses on A–D.
- **FACTORY and DEFAULT** in the editor's list of configs, and unsaved changes in the editor are protected.
- **Axe-Fx II CCs** (editor v1.36m-beta10): one button sets the Axe-Fx II default CC numbers in the config you are editing.

The firmware, editor v1.36m-beta9 and guide v3.2-beta4 have been tested on the author's pedal (editor v1.36m-beta10 only in a browser so far); no other players have tested this beta yet. If you try it, please report what you find under **Issues**. The stable version is still the [latest release](https://github.com/farkasgyulaattila74/MC10-FM3/releases/latest) (6.21.5) with the files above.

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

In the editor you can change which effect and FM3 block sits on switches 1–3, the CC numbers and MIDI channel, the channel combos, the display, the colours and the start-up preset. The roles of switches 4–10 are fixed. (This is the released firmware 6.21.5. From the 6.23.3 beta on, any switch can do any job — see the beta sections above.)

## Config editor

![The config editor](docs/images/editor.png)

Download the HTML file and open it in Chrome or Edge. Nothing to install, it works offline and uploads nothing. Hold switch 1 while powering the pedal on to enter config mode, then press **Connect pedal**. Full walkthrough in the guide, section 6.

## License

Free for personal, non-commercial use. You may not sell it, bundle it into a paid product, or use it to earn money.

Source code is not published. Support and collaboration are at my discretion.

Third-party components (such as the arduino-pico core) keep their own licenses.

## Feedback

Questions and bug reports: use **Issues** on this page.
