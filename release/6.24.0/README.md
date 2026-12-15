# MC10 for FM3 — firmware 6.24.0

> **The firmware and the editor in this folder belong together.**
> Use editor **v2.4m** with firmware **6.24.0**.

This is the stable release that follows 6.21.5. It is the 6.23.5 beta, renamed: the code is the same.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.24.0.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v2.4m.html` | The editor for this firmware. Open it in Chrome or Edge. |
| `MC10_Setup_Guide_v3.3.pdf` | The setup guide for this firmware and editor. |

## What is new since 6.21.5

### A new display

**New font.** Every label is drawn in FreeSans Bold, with a new layout. Grid, preset name, scene name, info
rows and the EXP, BATT and volume rows all have a clean 3-pixel margin at the top and the bottom.

**Font sizes.** In the editor's *Display* panel you choose the size of five parts:
- grid labels;
- preset name;
- scene name;
- info-row text;
- info-row numbers (preset number, BPM).

The sizes are 7, 8, 9, 10, 12, 14, 16 and 18 pt. The defaults are 10, 10, 12, 8 and 10 pt.
- A grid label that does not fit at its size is shown smaller, down to 7 pt. If it still does not fit, it ends
  in dots.
- A 16 or 18 pt scene name fits on the display. The limit is the width: 240 pixels. “CHORUS CLEAN” fits at
  14 pt, not at 16 pt.
- When you press an effect switch, its name is shown in the scene row, in the scene font.

**Row positions.** In *Display rows* you can move the four text rows: info row 1, info row 2, preset name and
scene name. **Fit rows** puts the scene name in the middle of the free space.

**Hide the bottom parts.** Three switches: *EXP1 / EXP2 rows*, *BATT* and *Volume row*. A hidden part is
switched off, not just invisible:
- EXP hidden: the expression pedals send no CC and are not calibrated.
- BATT hidden: the battery is not read.
- Volume hidden: turning the encoder in volume mode sends no CC. A short press does not switch between Vol1
  and Vol2. The brightness mode still works.

The parts you keep sit at the bottom of the screen. With the EXP rows hidden, BATT is shown in one line:
`BATT 2.84V`. The more you hide, the more room the text rows get.

**Rows that do not fit do not stop the pedal.** The editor shows the problem under *Checks*. If such a config
reaches the pedal, the pedal runs it with the default row positions and font sizes. At start-up it shows a red
**LAYOUT ERROR** in place of the config name. Switches, colours and labels work as set.

### Any job on any switch

**On all ten switches,** the short press and the long press can each be:
- an effect on/off switch that follows an FM3 block and lights a grid box;
- a scene select;
- TAP;
- Preset + or Preset −;
- a single send;
- looper control.

The factory layout is unchanged: 1–3 effects, 4 TAP, UP/DOWN preset, A–D scenes.

**Switches A–D** can stay scene switches or become on/off switches, one by one. Like switches 1–3, an on/off
switch can follow an FM3 block. The LED shows the block's state and flashes red if the block is not in the
preset.

**The effect grid is yours to arrange.** Any on/off press can have any of the six grid boxes.

**What a switch does decides how it behaves.** It does not matter which switch it is:
- an effect switch's LED follows the FM3 wherever you put it;
- TAP blinks the tempo on every switch that has TAP.

**One rule: scene and on/off do not share a switch.** One LED cannot show both. Everything else can share a
switch, for example Preset + on the short press and an effect on the long press.

**TAP blinks in its own colour:** the left (on) colour of its TAP press. Black blinks orange, as before.
Between beats the switch shows its normal LED.

**Tuner and Metronome off on preset change.** On an on/off Tuner or Metronome switch, tick
**Off on preset change**. When the switch is on, it is switched off by:
- Preset + or Preset − on the pedal (also when the pedal shows NOT SYNC);
- a preset change on the FM3.

The pedal sends the off value and the LED goes off. Nothing else switches it off, scene changes neither. It does
not work in looper mode.

**Small fixes:**
- Holding a long press through a scene resync no longer sends it twice.
- The grid box of a long momentary press turns off when you let go.

### Fixes

- **MIDI clock.** With MIDI clock on, the FM3's clock messages could slip into the pedal's status read and
  mix up the LEDs and the grid. The pedal now skips them.
- **Lower-row LEDs.** On A–D and DOWN with both presses on, the long press colour was on the wrong LED.
- **An on/off switch without an FM3 block** keeps its state when the pedal reads the preset again.
- **A failed preset read** now always goes to NOT SYNC cleanly. Switch presses made meanwhile are dropped.
- **Looper:** the ONCE light is cleared when the FM3 does not answer.
- **Scene LEDs** are always redrawn.

### The editor (v1.35m → v2.4m)

**A new look.**
- **Layout:** panels that fold away, Undo / Redo, a dark mode.
- **The switch row is a drawing** with the labels of the pedal: 1–4, UP, A–D, DOWN. The top half of a switch
  is its short press, the bottom half with the ring is its long press.
- **Drag to swap or copy** a switch.
- **Try mode** shows what the pedal would do.
- **Before Send,** a list of what will change on the pedal.
- **Back up all** saves every config of the pedal into one ZIP file.
- **Help:** a short introduction, help marks and a printable overview of the switches.
- **LED colours look as they do on the LEDs.**

**The editor fills in for you.**
- **A CC list (▾)** next to every CC field: effect blocks, Scene/Tap/Preset, MIDI panel. Tuner (CC 15),
  Metronome (CC 122) and Input 1/2 Volume are in it too.
- **Picking a function suggests its CC.** It fills only an empty field; otherwise it offers “Suggested … Use”.
- **Picking a type sets the label** (`TAP`, `PRESET+`, `PRESET-`, `SCENE 5`), **the colour and the on/off
  values.** A label, colour or value you set yourself is never changed.
- **The on and off fields have a short list:** scene 1–8, on/off, or channel A–D on a channel combo.
- **TAP on a combo switch or next to a long press** fires on release; the editor sets this and tells you why.

**Configs on the pedal.**
- **FACTORY** is the first line: the built-in layout. Load it and save it under a new name.
- **DEFAULT** is your own starting point. *Reset to factory* puts the factory layout back into it.
- **Unsaved changes are protected:** the editor asks before it loads anything else.
- **A lost USB connection** reconnects at the next Send or Read.
- **A config the pedal cannot read** is reported at once.
- **Rename, Edit and Use this** stop with a clear message when something goes wrong.

**Checks before Send.**
- **Accents become plain letters** as you type. The pedal cannot show them.
- **What the pedal would reject is not sent,** for example a start BPM outside 20–300.
- **The same CC on two functions** is a warning, not an error.
- **Grid labels follow the switch:** change a block or a box and the label follows.

**Axe-Fx II CCs.** A button in the MIDI panel sets the Axe-Fx II default CC numbers. It asks first; the result
is an unsaved change.

**Preview.** The display preview is drawn with the pedal's own fonts, pixel for pixel. **Try a name** shows how
a preset or scene name would look.

## Coming from 6.21.5

- **Your configs still load.** A 6.21.5 config has none of the new settings, so the defaults are used: all
  bottom rows are shown and every font is at its default size.
- **Moved rows.** If you had moved the display rows and they no longer fit the new font, the editor moves them
  back when you open the config, and tells you what changed. Send or save the config to keep that.
- **Use editor v2.4m from now on.** Editor v1.35m does not know the new settings.

## Firmware check

When you connect a pedal, the editor reads its firmware version. It does not send a config that the pedal would
reject. For example, it does not send one that uses 16 or 18 pt to an older firmware. When you save such a config
as a file, it warns you.

## Going back to 6.21.5

1. Send the FACTORY layout, or a config made with editor v1.35m.

   Firmware 6.21.5 rejects any config that uses the new settings, and then starts with its built-in settings.
2. Load the 6.21.5 `.uf2`.
3. Use editor v1.35m.

## SHA-256

```
a4af5f1dfb4f996e64e5f25c2856903f0bc7aa32c89beb8cbc23fab0723b07d7  FM3_MC10Std_C6.24.0.uf2
def6c5bcd7a6464c84ad89beabaaf0d4a62b7f8d03349c75142c65275224af36  mc10_konfig_editor_v2.4m.html
290ae4082acef5c194a733df72467e2333a7614b83eac58b4938474cf855e002  MC10_Setup_Guide_v3.3.pdf
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
