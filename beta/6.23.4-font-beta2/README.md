# MC10 for FM3 — firmware 6.23.4-font-beta2 (beta)

> **The firmware and the editor in this folder belong together.**
> Use editor **v2.3m-font-beta2** with firmware **6.23.4-font-beta2**.
> For firmware 6.22.0-beta2 use editor **v1.36m** (in `beta/6.22.0-beta2`).

**This is a beta. It has not been tested on a pedal yet.** Do not use it on stage.

**Fixed in beta2:** with **Off on preset change** ticked, the Metronome no longer switches on and off at every
preset change. The pedal now sends the off value only when the switch is on. The FM3 switches the metronome on
every message, whatever the value, so the Metronome is no longer set to 0/127 — it uses 127/0 like everything else.

Compared with 6.23.3-font-beta1: TAP blinks in its own colour, Tuner and Metronome can turn off when the
preset changes, and the editor fills in colours and on/off values for you. The factory layout is unchanged.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.23.4-font-beta2.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v2.3m-font-beta2.html` | The editor for this firmware. Open it in Chrome or Edge. |

## What is new

**TAP blinks in its own colour.** Each TAP switch blinks in the left (on) colour of its TAP press. Black blinks
orange, as before. Between beats the switch shows its normal LED: the short press's standby (right) colour, or
the scene or on/off state if the switch has one. The factory switch 4 looks the same as before.

**Tuner and Metronome off on preset change.** On an On/off toggle switch with the Tuner or Metronome CC, the
editor offers **Off on preset change**. When it is ticked and the switch is on:
- pressing Preset + or Preset − on the pedal sends the switch's off value and turns its LED off — also when the
  pedal shows NOT SYNC;
- changing the preset on the FM3 does the same.

Nothing else turns it off: scene changes leave it on. It does not work in looper mode.

The pedal cannot see a metronome you switch on at the FM3 itself. If the switch LED and the metronome get out of
step, switch the metronome once on the FM3: pressing the pedal switch changes both, so they stay out of step.

**Colours and values follow the type.** When you change what a press does, the editor sets the left colour and
the on/off values for the new type:
- red for on/off;
- blue for a scene;
- orange for TAP;
- grey for Preset ±;
- white for single send.

A colour or value you set yourself is never changed.

The on and off fields also have a short list:
- scene 1–8 on a scene switch;
- on/off for the other types;
- channel A–D on an Amp or Delay channel combo.

**Colour picker.** In the colour picker drag the circle in the square, or type R G B. The hue bar alone does not
change black, white or grey.

## Firmware check

When you connect a pedal, the editor checks its firmware. It does not send a config with **Off on preset change**
ticked to a pedal older than 6.23.4-font-beta1 — the older firmware would reject the whole config. On an older
pedal TAP still blinks orange; that does no harm, so it is not blocked.

## Going back

Load `FM3_MC10Std_C6.23.3-font-beta1.uf2` (or older) and its editor. Before you do, untick **Off on preset change**
on every switch and send the config again.

## SHA-256

```
18c490fb30981040b40ecb43b9597a8309a79de9084b83b953564a521ac1cdc7  FM3_MC10Std_C6.23.4-font-beta2.uf2
09b51b26ea66b49e473585199030847871235605fd98c60610e0b899d6e21be3  mc10_konfig_editor_v2.3m-font-beta2.html
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
