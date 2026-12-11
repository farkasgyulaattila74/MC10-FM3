# MC10 for FM3 — firmware 6.22.0-beta2 (beta)

> **Use editor v1.36m-beta9 from this folder — not the editor in `beta/6.22.0-beta1`.**
> In that older editor (v1.36m-beta3), **Rename can delete a config**: if the pedal fails to send the
> config being renamed, the old editor saves whatever is open in the editor under the new name and
> deletes the original. v1.36m-beta9 stops and changes nothing.

**This is a beta.** The firmware has been tested on the author's own pedal (two hours of playing; tap
tempo and FM3 sync fine), and so has editor v1.36m-beta9. Guide v3.2-beta4 has not been checked against
the pedal yet. No other players have tested this beta yet. The beta runs until **17 December 2026**. The current stable release is 6.21.5.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.22.0-beta2.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v1.36m-beta9.html` | The configuration editor. Open it in Chrome or Edge. |
| `MC10_Setup_Guide_v3.2-beta4.pdf` | The setup guide. |

## What changed since 6.22.0-beta1

**Firmware.** Same features as beta1, built with newer build tools. Nothing should look or behave
differently — if something does, please tell us.

**Editor (v1.36m-beta3 → beta9)**
- **Accents become plain letters** as you type. The display and the FM3 cannot show them, and a config
  with accents was rejected by the pedal, which then started with its built-in settings.
- **The editor checks the config against the pedal's own rules** before Send or Save (for example
  start BPM 20–300). What the pedal would reject is not sent.
- **Grid labels follow the switch.** Change a press's block or grid box and the box shows the block's
  short name at once; a box left empty is cleared. (Before, two boxes could both show DLY.)
- **A lost USB connection should no longer get stuck** on “The device has been lost”: the next Send or
  Read should connect again, without reloading the page. This has been tested in a browser only, not
  yet by pulling a real cable.
- **A press without a name** shows *no label* and its CC instead of “not set” — it still sends its CC.
- **Rename, Edit and Use this** stop with a clear message when the pedal cannot send the file, instead
  of reporting success.
- **FACTORY and DEFAULT.** The first line of *Configs on the pedal* is FACTORY, the built-in layout:
  load it with Edit and save it under a new name. DEFAULT is your own starting point — an ordinary
  config called DEFAULT, so it counts as one of the ten; *Reset to factory* puts the factory layout
  back into it.
- **Unsaved changes are protected.** The top line shows what you are editing; before loading another
  config the editor asks whether to discard your changes.

**Guide v3.2-beta4:** the grid labels, FACTORY and DEFAULT, and accents.

## Going back

To beta1: load `FM3_MC10Std_C6.22.0-beta1.uf2` from `beta/6.22.0-beta1`. To the stable release: load
the 6.21.5 `.uf2` and use editor v1.35m. A config that puts FM3 blocks on A–D needs 6.22: firmware
6.21.5 rejects it and starts with its built-in settings.

## SHA-256

```
12d65563474cb25d954ad9f94cc594a1d8b2a931e5f6ff61b963ad307e942f20  FM3_MC10Std_C6.22.0-beta2.uf2
cbd379b8ffe3aacb993a9e1e0dbec68a0bcbbffd0f860dce145506d2a5e41368  mc10_konfig_editor_v1.36m-beta9.html
378307c6ece5059b847d3f6ddf02fde69a7d739abcf5a51bd3b6f6fa2756beaf  MC10_Setup_Guide_v3.2-beta4.pdf
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
