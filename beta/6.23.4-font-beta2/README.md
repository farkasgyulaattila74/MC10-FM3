# MC10 for FM3 — firmware 6.23.4-font-beta2 (beta)

> **The firmware and the editor in this folder belong together.**
> Use editor **v2.3m-font-beta2** with firmware **6.23.4-font-beta2**.
> For firmware 6.22.0-beta2 use editor **v1.36m** (in `beta/6.22.0-beta2`).

**This is a beta. It has not been tested on a pedal yet.** Do not use it on stage.

**Fixed in beta2:** with **Off on preset change** ticked, the Metronome no longer switches on and off at every
preset change. The pedal now sends the off value only when the switch is on. The FM3 switches the metronome on
every message, whatever the value, so the Metronome is no longer set to 0/127 — it uses 127/0 like everything else.

Compared with 6.23.2-font-beta1 (the previous public beta): **every switch can now do every job** (from
6.23.3-font-beta1), TAP blinks in its own colour, Tuner and Metronome can turn off when the preset changes, and the
editor fills in colours and on/off values for you. The factory layout is unchanged: 1–3 effects, 4 TAP, UP/DOWN
preset step, A–D scenes. The display font and layout settings are the same as in 6.23.2-font-beta1.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.23.4-font-beta2.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v2.3m-font-beta2.html` | The editor for this firmware. Open it in Chrome or Edge. |
| `MC10_Setup_Guide_v3.3-beta1.pdf` | The setup guide for this firmware and editor (beta). |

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

## Also new since 6.23.2-font-beta1 (from 6.23.3-font-beta1)

**Any job on any switch.** On all ten switches, short press and long press can each be:
- an effect on/off switch, which can follow an FM3 block and light a grid box;
- a scene select;
- TAP;
- Preset + or Preset −;
- a single send;
- looper control.

**What a switch does decides how it behaves.** It does not matter which switch it is:
- an effect switch's LED follows the FM3 on whichever switch you put it;
- TAP blinks the tempo on every switch that has TAP, and on no other switch.

**One rule: scene and on/off do not share a switch.** One LED cannot show the active scene and an effect's
on/off state at the same time. Everything else can share a switch: for example Preset + on the short press and
an effect on the long press. TAP next to a scene gets a warning only — the tempo blink covers the scene colour.

**TAP on a combo switch or with a long press fires on release.** The editor sets this for you and tells you
why. Elsewhere you choose; a new TAP fires on press, like the factory switch 4.

**More FM3 functions in the CC list.** The CC list (▾) has Tuner (CC 15), Metronome (CC 122) and Input 1 Volume
(CC 10) — the Axe-Fx II defaults — and Input 2 Volume (no default: type the number you set on the FM3 under
Setup > MIDI/Remote > Other). For such a switch use On/off toggle with no effect block, or Single send.

**The editor helps with labels.** Picking TAP, Preset +, Preset − or Scene fills in the label (`TAP`,
`PRESET+`, `PRESET-`, `SCENE 5`). A label you typed yourself is never changed.

**An empty long press opens as “Does nothing”.** Saving it unchanged no longer creates a long press.

**Small fixes:**
- holding a long press through a scene resync no longer sends it twice;
- the grid box of a long momentary press turns off when the hold ends.

## Firmware check

When you connect a pedal, the editor checks its firmware. It does not send a config with **Off on preset change**
ticked to a pedal older than 6.23.4-font-beta1 — the older firmware would reject the whole config. On an older
pedal TAP still blinks orange; that does no harm, so it is not blocked.

To a pedal older than 6.23.3-font-beta1 the editor also does not send a config that:
- has an effect block on switch 4, UP or DOWN — the older firmware would reject the whole config;
- has TAP anywhere other than the short press of switch 4 — the older firmware always blinks the tempo on
  switch 4.

## Going back

To go back to 6.23.2-font-beta1 (in `beta/6.23.2-font-beta1`), first send a config the older firmware accepts —
the simplest is FACTORY. If you send your own: TAP only on the short press of switch 4, no effect blocks on 4, UP or
DOWN, and **Off on preset change** unticked everywhere. Then load `FM3_MC10Std_C6.23.2-font-beta1.uf2` and use the
editor from that folder.

## SHA-256

```
18c490fb30981040b40ecb43b9597a8309a79de9084b83b953564a521ac1cdc7  FM3_MC10Std_C6.23.4-font-beta2.uf2
09b51b26ea66b49e473585199030847871235605fd98c60610e0b899d6e21be3  mc10_konfig_editor_v2.3m-font-beta2.html
09a0197ba0380c4ed5ea21e62a897edbb7a732347e5c51696b4df173264e6621  MC10_Setup_Guide_v3.3-beta1.pdf
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
