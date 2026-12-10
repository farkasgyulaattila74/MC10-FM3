# MC10 for FM3 — firmware 6.22.0-beta1 (beta)

**This is a beta.** It has been tested on the author's own pedal, but not yet by other players.
The beta runs for one week, until **17 December 2026**. If nothing turns up, the same code is
released as 6.22 (editor v1.36, guide v3.2). The current stable release is 6.21.5.

## What's in this folder

| File | What it is |
|---|---|
| `FM3_MC10Std_C6.22.0-beta1.uf2` | The firmware. Load it the same way as before (guide, section 4). |
| `mc10_konfig_editor_v1.36m-beta3.html` | The configuration editor. Open it in Chrome or Edge. |
| `MC10_Setup_Guide_v3.2-beta1.pdf` | The setup guide. The new parts are in section 8. |

## What's new

- **Switches A–D: scene or on/off.** Each of A, B, C and D can stay a scene switch or become an
  on/off switch, one by one. An on/off switch can follow an FM3 block just like switches 1–3: the LED
  shows the block's state, and it flashes red if the block isn't in the preset.
- **The effect grid is yours to arrange.** In the editor, each on/off press can be given any of the
  six grid boxes, including the presses on A–D. If a box is taken, the editor asks before it moves it.
- **The editor tells you at once** when a config on the pedal can't be read (for example one that
  was deleted on the USB drive), instead of waiting and failing.

## Going back to 6.21.5

Load the 6.21.5 `.uf2` from the stable release and use editor v1.35m. A config that puts FM3 blocks
on A–D needs 6.22: firmware 6.21.5 rejects it and starts with its built-in settings.

## SHA-256

```
2bab582430842bdbaa419c9936a381472bce1b478dce855cec6c2abeeb619ce6  FM3_MC10Std_C6.22.0-beta1.uf2
2067b184983af0144b816595509cfe4e29560f95fbb1cd456169343e496557c8  mc10_konfig_editor_v1.36m-beta3.html
309db80afbed84f64854af40ac00e803c3962dae056dee2f95a023ed06bf9f1a  MC10_Setup_Guide_v3.2-beta1.pdf
```

Independent firmware project · not affiliated with Fractal Audio Systems or PaintAudio
