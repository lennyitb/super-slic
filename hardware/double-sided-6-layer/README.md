# Super SLIC, double-sided, 6-layer

The same board as [`../double-sided`](../double-sided), with six copper layers instead of four. Circuit, parts, part positions,
size, pins and fit are identical, and so are the tracks and vias on both faces. Only the inner layers differ. This page covers
what is different; for everything else, read [the four-layer board's README](../double-sided/README.md).

Open `super-slic-double-sided-6-layer.kicad_pro` in KiCad 10. Without KiCad, read `super-slic-double-sided-6-layer-schematic.pdf` and
`super-slic-double-sided-6-layer-assembly.pdf`. The bare board says "Rev A 6L" in the corner below the programming pads.

## Why six layers

The four-layer board is full. About 200 mm of slow signals (OFFHOOK, QUIET, SLEEP_5V, NRST and others), part of the 5 V supply and
the line amplifiers' 2.5 V reference run through its ground layer, and the slots they leave make return currents take detours. The
reference is also on the layer next to the converter's rectifiers, with no ground between them.

| Layer | Use |
|---|---|
| 1, F.Cu | Wall face: high voltage. Same as on the four-layer board |
| 2, In1.Cu | Ground, unbroken. No tracks |
| 3, In2.Cu | Signals and high-voltage tracks, with ground between them |
| 4, In3.Cu | Supplies (5 V, 5 V audio, 3.3 V, 3.3 V audio), the 2.5 V reference and the slow signals that were on the ground layer |
| 5, In4.Cu | Ground, unbroken. No tracks |
| 6, B.Cu | Inside face: controller and audio. Same as on the four-layer board |

"Unbroken" means no tracks: both ground layers still have the holes around vias and pins. Keep tracks off them when you edit.

- **2.5 V reference:** it still has to reach R610, which sits beside the converter, so it could not be moved away sideways. Its
  inner tracks are now all on layer 4, with the ground of layer 2 between them and the rectifiers, and ground copper on both sides
  of them near the converter instead of the 5 V supply. Two pieces on the inside face are where they were, now behind two ground layers.
- **Slow signals:** the tracks that moved are 0.2 mm wide, up from 0.15 mm.
- **Supplies:** the copper between the regulators and the chips was measured from the finished board against the four-layer one. 5 V, 3.3 V,
  3.3 V audio and the reference have less resistance (for example 27 instead of 77 milliohm from the 3.3 V audio regulator to
  the audio chip). 5 V audio has about 5% more, 110 instead of 105 milliohm to U502, which does not matter at a few milliamps.

What all this does to the sound was not simulated or measured.

## Ordering from JLCPCB

Upload the three files in `jlcpcb/` together. The parts list and position file are the same as the four-layer board's, so its
[ordering notes](../double-sided/README.md#ordering-from-jlcpcb) apply, with these differences:

- Layers: 6. Thickness: 1.6 mm.
- Specify stackup: **JLC06161H-7628**. It keeps each face 0.21 mm from the ground under it. The more common JLC06161H-3313 has
  0.10 mm there, which would roughly double the stray capacitance to ground at the amplifiers and the converter.
- Layer order, if asked: F_Cu, In1_Cu, In2_Cu, In3_Cu, In4_Cu, B_Cu.
- U201 and U301 have vias in their center pads. JLCPCB says via-in-pad is free on six-layer boards; check that filled and capped
  vias are selected.
- No price has been quoted for this version.

There is no panel of three and no separate quote files here. The parts list and position file in `../double-sided/assembly-quotes/` fit
this board too.

## Status

Nothing has been built and there is no firmware.

- KiCad's checks: 0 electrical errors, 0 design-rule errors, 0 unconnected pins, and the board matches the schematic. One warning is
  left, on a short piece of 5 V track with a free end on the inside face at the bottom edge (x 126.7 to 135.6). It is on the four-layer
  board too and does no harm.
- High-voltage spacing, measured from the filled copper with a separate script: 0.6 mm outside, 0.3 mm inside, on all six layers.
- This is a copy of the four-layer board as of 2026-12-28. A later change to one board has to be made on the other by hand.
