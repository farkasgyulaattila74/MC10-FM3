# MC10 for FM3 — firmware 6.23.5-font-beta1 (beta)

> **The firmware and the editor in this folder belong together.**
> Use editor **v2.4m-font-beta1** with firmware **6.23.5-font-beta1**.
> For firmware 6.22.0-beta2 use editor **v1.36m** (in `beta/6.22.0-beta2`).

**This is a beta.** The author tested it for a full day on the pedal and uses it live; no other players have tested
it yet. Try it at home before you take it on stage.

This is 6.23.4-font-beta2 plus two larger font sizes. Everything else is unchanged.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.23.5-font-beta1.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v2.4m-font-beta1.html` | The editor for this firmware. Open it in Chrome or Edge. |
| `MC10_Setup_Guide_v3.3-beta2.pdf` | The setup guide for this firmware and editor (beta). |

## What is new

**16 and 18 pt.** Every font size in the editor (panel **Display**) now also offers 16 and 18 pt: grid labels,
preset name, scene name, info rows and the numbers in info row 1.

- A 16 or 18 pt scene name fits even with all bottom rows shown. Press **Fit rows** after changing the size.
  Hiding the EXP, BATT and volume rows gives it more room.
- The display is 240 pixels wide. At 16 and 18 pt fewer letters fit, so a long name ends in dots. For example
  “CHORUS CLEAN” fits at 14 pt but not at 16 pt. The editor's drawing shows exactly what the pedal will show.
- A grid label that does not fit at 18 pt is shown at 16, 14, 12 pt … down to 7 pt.

Configs without 16 or 18 pt work exactly as before.

## Firmware check

When you connect a pedal, the editor checks its firmware. It does not send a config that uses 16 or 18 pt to a
pedal older than 6.23.5-font-beta1 — the older firmware would reject the whole config and start with its factory
settings. When you save such a config as a file, the editor warns you.

The earlier checks are unchanged (see the README of `beta/6.23.4-font-beta2`).

## Going back

To go back to 6.23.4-font-beta2 (in `beta/6.23.4-font-beta2`), first set every font size to 14 pt or smaller and
send the config again. Then load `FM3_MC10Std_C6.23.4-font-beta2.uf2` and use the editor from that folder.

## SHA-256

```
d541e16e1cbd41dff0ee2a17ede5fe6951dc2bdbdaf6f9806cac85838845149d  FM3_MC10Std_C6.23.5-font-beta1.uf2
e7a0b5c6ce2327b9ebe23f2c119637cdf43449e11f382a5b1854ea28d217f75c  mc10_konfig_editor_v2.4m-font-beta1.html
d24e1995b092efdb6fa6871db20e9023d5f26f14ddee8b2746ae35f24c3bfda6  MC10_Setup_Guide_v3.3-beta2.pdf
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
