# MC10 for FM3 — firmware 6.23.2-font-beta1 (beta)

> **The firmware and the editor in this folder belong together.**
> Use editor **v1.39m-font-beta1** or the new **v2.0m-font-beta3** with firmware **6.23.2-font-beta1**.
> For firmware 6.22.0-beta2 use editor **v1.36m** (in `beta/6.22.0-beta2`).

**This is a beta.** It has been tested on the author's own pedal (13 December 2026). No other players
have tested it yet. If you try it, please report what you find under **Issues**.

Compared with 6.22.0-beta2, this build has a **new look for the display** and more display settings.
The switches, MIDI, the FM3 sync and the looper work as in 6.22.0-beta2.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.23.2-font-beta1.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v1.39m-font-beta1.html` | The editor for this firmware, tested on the pedal. Open it in Chrome or Edge. |
| `mc10_konfig_editor_v2.0m-font-beta3.html` | The new editor with a simpler screen (below). Same configs; not fully tested on a pedal yet. |

The setup guide is still v3.2-beta4 (in `beta/6.22.0-beta2`). It does not describe the new display
settings yet; they are listed below.

## New editor: v2.0m-font-beta3 (for testing)

`mc10_konfig_editor_v2.0m-font-beta3.html` is a new version of the editor with a **new, simpler
screen**. It works with the same firmware (6.23.2-font-beta1). The configs it makes are the same as
v1.39m makes: a config saved or sent by one can be opened by the other, byte for byte the same.

**Status:** tested in a browser and on the author's pedal (LED colours). Not all of it has been tried on a
pedal yet: please test it and report under **Issues**. If something does not work, use v1.39m from this
folder; it is still here and unchanged.

What is new:
- **Panels fold up.** Only the switches and the display are open at start; each closed panel shows a
  one-line summary. A panel with a problem turns red and opens.
- **Two groups at the top:** *Pedal* (Connect, Read, Configs on pedal, Send, Restart, Back up all) and
  *File* (Open, Save, Undo, Redo, Cheat sheet). A status line shows whether you are connected, what you
  are editing, and whether your changes are sent to the pedal and saved to a file. A badge next to Send
  shows the checks: red = problems, amber = notes, green = OK; click it to see them.
- **Undo / Redo** (Ctrl+Z / Ctrl+Y), up to 50 steps.
- **Pick the effect first.** In the switch editor, *Effect* is at the top. When the colour differs from
  the one suggested for that effect, a **Use …** button appears next to the LED colour (e.g. *Use
  PURPLE* for Reverb). It changes the colour only when you click it. The CC number is never changed for
  you.
- **LED colours as the LED looks.** The colour boxes show how the LED looks on the pedal, not the raw
  screen colour (e.g. 50,0,255 shows as light purple, as on the pedal). The value sent is what you pick.
- **The same CC on two functions is a warning, not an error.** You can send and save; the check says
  which functions share it. CC 0, values outside 0–127 and an on/off switch without a CC are still
  errors.
- **Pedal drawing:** the labels are the ones on the pedal (1–4, UP, A–D, DOWN). Click the top half of a
  switch for the short press, the bottom half (with the LED ring) for the long press. Drag one switch
  onto another to swap them; the *⋯* menu on a card copies, swaps short/long or clears. Click a row of
  the display preview to edit it.
- **Try mode:** press the switches on the drawing and watch the LEDs and the display preview change.
  Nothing is sent.
- **Before Send:** if the config is already on the pedal, the editor reads it first and lists what will
  change.
- **Back up all:** saves every config on the pedal into one ZIP file.
- **Cheat sheet:** a printable page of what each switch does (print, or save as a picture).
- **Help:** a short intro at first start, *?* marks next to the settings, and a dark mode.

The FACTORY config, the file format and the USB connection are unchanged.

## What is new since 6.22.0-beta2

**New display font.** Every label on the display is drawn in FreeSans Bold, with a new layout.

**The editor preview is the real display.** The preview is drawn with the same font, in the same places,
pixel for pixel. Width checks use the real font widths:
- a grid label that is too wide is shown smaller (marked in amber); if it does not fit even at 7 pt, it is
  cut and ends in dots (marked in red);
- the scene row hint shows how wide a name is and where the pedal would cut it;
- **Try a name** in *Display rows*: type a preset or scene name and see how the pedal would show it
  (not saved).

**Font sizes.** In the *Display* panel you can choose the size of five parts: grid labels, preset name,
scene name, info-row text and info-row numbers (preset number, BPM). Each one can be 7, 8, 9, 10, 12 or
14 pt. The defaults are 10, 10, 12, 8 and 10 pt.
- When you press an effect switch, its name is shown in the scene row, in the scene font.
- The longer status texts in the scene row (brightness mode, config mode) stay at 9 pt.

**Row positions.** In *Display rows* you can move the four text rows (info row 1, info row 2, preset
name, scene name). Next to each value the editor shows which pixel rows the line covers.

**Hide the bottom parts.** Three switches in *Display rows*: *EXP1 / EXP2 rows*, *BATT* and *Volume
row*. All three are on by default. A hidden part is switched off, not just invisible:
- EXP hidden: the expression pedals send no CC and are not calibrated;
- BATT hidden: the battery is not read;
- Volume hidden: turning the encoder in volume mode sends no CC, and a short press does not switch
  between Vol1 and Vol2. The encoder's brightness mode still works.

The parts that are shown sit at the bottom of the screen. If the EXP rows are hidden, BATT is shown in
one line on the right: `BATT 2.84V`.

**Fit rows.** The text rows must stay between the grid and the first part shown below them (or the
bottom of the screen). The **Fit rows** button puts the scene name in the middle of the free space. With
the default fonts: everything shown 158, volume hidden 167, EXP and BATT hidden 173, only BATT shown
174, BATT and volume shown 165, all hidden 180. With a 14 pt scene name and everything shown: 157.

**Rows that do not fit do not block.** The editor shows the problem in red under *Checks*, but you can
still send and save. The pedal runs the config with the default row positions and font sizes, and shows a
red **LAYOUT ERROR** at start-up in place of the config name. Switches, colours and labels work as set.

**Old configs are fixed when opened.** If the rows of an opened config do not fit the new font, the
editor moves them to the default positions and tells you which values changed. Nothing is saved: send or
save the config to keep the change.

## Firmware check

When you connect a pedal, the editor checks its firmware:
- **6.23.2-font-beta1:** everything works.
- **6.22 or older:** a red note at the top suggests editor v1.36m. A config with font sizes or hidden
  parts is not sent, because that firmware would reject the whole config.

The factory config (FACTORY, and *Reset to factory*) has none of the new settings and can be sent to any
of these firmware versions.

## Configs from older editors

A config made with editor v1.36m still loads. It has no font-size or hide settings, so the defaults are
used and all parts are shown. If you had moved the rows in 6.22 and they no longer fit, the editor fixes
them when you open the config (see above).

## Going back

Load `FM3_MC10Std_C6.22.0-beta2.uf2` from `beta/6.22.0-beta2` and use editor v1.36m from that folder.
Before you do, send the factory config or a config made with editor v1.36m: firmware 6.22 rejects a
config with font sizes or hidden parts and starts with its built-in settings.

## SHA-256

```
e6cb613332b7a1316d4231d286eda970df0f1c93d8f95aa063cb0b4fb720d500  FM3_MC10Std_C6.23.2-font-beta1.uf2
ba19cdf2fd470c45d9aec62a9df3b807885a0e873b4996d7b250212bf1bfd9de  mc10_konfig_editor_v1.39m-font-beta1.html
e41de4736a4ebd04f392529fe6cfd3a63331078d96dc8bfb8cb76dac39f51a58  mc10_konfig_editor_v2.0m-font-beta3.html
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
