# Super SLIC, double-sided

The same circuit as `../single-sided`, on a 66 x 25 mm board with parts on both faces. It stands on its long edge. The first
place it was laid out to fit is the Polycase PM2414 case of [slic-wart](https://github.com/lennyitb/slic-wart), so "case wall"
and "inside" below mean that case. How and why the circuit works is on the
[design page](https://claude.ai/artifact/ALH5fXVC8Du8qeYUicxkG1).

Open `super-slic-double-sided.kicad_pro` in KiCad 10. Without KiCad, read `super-slic-double-sided-schematic.pdf` and
`super-slic-double-sided-assembly.pdf`, which has one page for each face.

## How the board is arranged

The layout starts from the pins. All 14 are in one row along the bottom edge, and the parts on both faces are placed so
that each block ends at its own pins.

- Face toward the case wall: everything with high voltage. Left to right: the 5 V to 118 V converter, the RING amplifier,
  the TIP amplifier, and the lamp gate and surge parts above the TIP and RING pins.
- Face toward the middle of the case: the controller above the bus pins, the audio chip beside it, the op amps, the
  low-voltage supplies, the voltage-reading resistors and the pin headers. The programming pads (J102, TP101 to TP201) are
  on this face, so program the module before it goes in the case.
- J101 (pins 1 to 12), one empty position, then J601 (TIP and RING), 2.54 mm apart, right-angle. Same order as the
  single-sided board.
- Four layers: wall face, ground, power and signals, inside face.
- `super-slic-double-sided.kicad_dru` holds the high-voltage rules: nets that can reach 124 V keep 0.6 mm from everything else
  on the outer layers and 0.3 mm on the inner layers. Keep this file beside the board, and refill zones only when it is
  there.
- Tracks are at least 0.15 mm wide and 0.14 mm apart, and vias are 0.5 mm with 0.3 mm holes. U201 and U301 have vias in their center
  pads: ask the board maker to plug or tent them.
- The board has reference designators only where there is room. The assembly drawing has all of them.

## Parts that differ from the single-sided board

| Part | Single-sided | Double-sided | Why |
|---|---|---|---|
| L301 | 10 uH, 4.5 mm tall | Coilcraft LPS6235-103MRC, 3.5 mm tall | It has to clear the case wall |
| D101, D401 to D404, D431 to D434, D501 to D504 | 1N4148W (SOD-123) | 1N4148WS (SOD-323) | Half the area |
| U401, U502 | TLV9062IDR (SOIC-8) | TLV9062IDGKR (VSSOP-8) | Half the area |
| Q402, Q403, Q405, Q407, Q432, Q433, Q435, Q437, Q603 to Q605 | KiCad's SOT-23 pads | onsemi's recommended SOT-23 pads | Leaves 1 mm for a track under the part |
| R603, R604 | 30 k in 0805 | 30 k in 1206 | Tracks pass under them |
| C602, C603 | KiCad's 1206 footprint | The same pads without the white outline | Leaves room for the TIP and RING names |
| Q101 to Q103 | KiCad's SOT-563 | The same pads with the pin 1 mark beside the pad | They sit at the board edge |
| J101, J601 | Straight headers | Right-angle headers | The board stands up |

Both faces carry surface-mount parts, so assembly costs more than for the single-sided board.

## Protection against wrong voltages

The same as on the single-sided board: see [its README](../single-sided/README.md#protection-against-wrong-voltages) for what each
pin survives and what the bus has to allow for. On this board the parts are on the wall face, in the strip below the pin row.

## Sleep mode

The same circuit as on the single-sided board: see [its README](../single-sided/README.md#sleep-mode) for how it works and what the
firmware has to do. On this board OFFHOOK, SLEEP_5V and about a dozen other slow signals run partly on the ground layer, because
the other layers are full. The longest of these tracks is QUIET, at about 38 mm in two pieces. The 2.5 V reference of the
line amplifiers is one of them, and it passes close to the converter's rectifiers.
What they do to the sound was not simulated, so listen for hum and controller noise on the first board.

## Ordering from JLCPCB

The parts were chosen from JLCPCB's basic and "preferred extended" lists wherever one does the job. Every part that is
machine-placed has its LCSC number, maker and maker's part number in the schematic and on the board, so a plugin such as
Fabrication Toolkit can write the parts list and position file.

`jlcpcb/` holds a ready set of files made from this version of the board: the zip for the board, `bom.csv` and
`positions.csv`. Always upload all three together. After any change to the board, make all three again.

- 60 different parts to place: 26 basic, 10 preferred extended, 23 extended, and one whose list was not checked (R633, 470k).
  Of the 216 pieces, at least 180 are basic or preferred.
- C404 and C434 are left empty on purpose, and J101 and J601 are ordinary 2.54 mm headers to solder by hand. All four are
  left out of the parts list and position file.
- Parts on both faces need JLCPCB's Standard assembly, which charges a loading fee for every part type, basic or not.
- Standard assembly needs boards of at least 70 x 70 mm. Leave "Edge Rails/Fiducials" on "Added by JLCPCB": it adds rails
  that make this board 76 x 71 mm, and they snap off afterwards.
- L301 is the part most likely to run out: JLCPCB had 92 on 2026-12-25.
- Fabrication Toolkit turns some parts the wrong way. Its corrections for U201, U301, U401, U501, U502, D601 and K601 are stored on
  the board as "FT Rotation Offset". They need the plugin's automatic translations option left on. Checked in JLCPCB's
  placement preview on 2026-12-25, before the protection and sleep parts were added. The other parts with a direction kept it. The new
  files in `jlcpcb/` have not been in the preview yet, so look there before ordering, at U103, Q101 to Q104 and Q603 to Q605 above all.
- The rotations of U103 and Q101 to Q103 in `positions.csv` were set by laying JLCPCB's own footprints over the board. They have no
  stored correction, so if you make the files again with the plugin, compare those four lines with the ones here.
- JLCPCB has no picture for U401 and U502 (TLV9062IDGKR) and draws a small checkerboard instead. That is not an error. Their
  direction was checked with a stand-in part (OPA2333AIDGKR, same package).
- Keep one footprint for each part number. JLCPCB skips a part number that is on two lines of the parts list.
- Prices and stock change. Check both before ordering.

### Panel of three

`panel/` holds the same board three times in an 80 x 93 mm frame, for a larger order. It has its own rails, tooling holes and
alignment marks, and each board is held by two break-off tabs on each short edge.

JLCPCB's quotes on 2026-12-25, boards, parts and assembly, before shipping, tax and coupons. They are from before the
protection and sleep parts were added, which should cost roughly $2 to $3 more per module plus loading fees for eight more part types:

| Assembled modules | Single boards | Panels of three |
|---|---|---|
| 2 | $200.73 | |
| 5 | $246.56 | |
| 6 | | $284.50 (2 panels) |
| 15 | $413.93 | $408.52 (5 panels) |

The panel saves very little, because about $149 of each quote (setup, stencil and part loading) is charged once per order
however the boards are arranged. Up to five modules, order single boards. Their price of $8 for five bare boards does not
apply to a panel, which costs $29.60 for five.

To order the panel:

- Upload the three files in `panel/jlcpcb/`, not the ones in `jlcpcb/`.
- Delivery Format: "Panel by Customer", 1 column, 3 rows. Assembly: Standard, both sides. Edge Rails/Fiducials: "Added by
  Customer".
- File provided as: "Complete File". JLCPCB sets this back to "Single Piece" whenever the board settings change, and then
  counts every part three times. For five panels, the 22u10V line should show 83 pieces.
- Break the boards apart before soldering J101 and J601. Their pins reach over the next board.
- The tabs are on the short edges because parts sit about 0.6 mm from the long ones. Do not change them to V-cuts: snapping
  a V-cut that close can crack the ceramic capacitors.

After any change to the board, make the files in `jlcpcb/` again first, then run `panel/make_panel.py` with KiCad's Python (plus the shapely package). It
rebuilds the panel and its order files, so do not edit the panel by hand.

## Fit in the PM2414

Measured in Polycase's STEP file with 3D models of the parts, main board top at the height of the case's four board bosses.
Best position: the module's inside face 19.05 mm from the main board's long center line.

| From | To | Gap |
|---|---|---|
| L301 | Case wall | 0.8 mm |
| Top edge of the board | Case front | 1.0 mm |
| Pin headers | HLK-10M05 | 1.3 mm |
| Pin headers | RJ11 jack | 0.8 mm |
| Module | Nearest mains metal (fuse clip) | 7.1 mm |
| Pins cut 2 mm below the main board | Case back | 1.0 mm |

Cut the pins to 2 mm or less below the main board. At their full length they hit the case back.

The slic-wart main board does not take this module yet. It needs a new row of holes in place of the Ag1171's, with new
tracks, and a few small parts on its back moved out of the pin row. In the main board's KiCad coordinates the pin row is
at y = 82.22, 5V is at x = 154.54, and the others follow to the left every 2.54 mm, ending with TIP at 121.52 and RING at
118.98. The TIP pad of C602 and the RING pad of C603 are 0.4 mm above the module's bottom edge, so keep the main board's top
copper clear below them.

## Status

Nothing has been built and there is no firmware.

- The protection parts (U103, Q101 to Q103 and the resistors around them) were added on 2026-12-26, after the last look at
  JLCPCB's placement preview.
- The sleep parts (Q104, Q603 to Q605, R127, R128 and R630 to R633) were added on 2026-12-27.
- KiCad's checks: 0 electrical errors, 0 design-rule errors, 0 unconnected pins, and the board matches the schematic.
- The high-voltage spacing was also measured from the filled copper with a separate script: 0.6 mm outside, 0.3 mm inside.
- Before the sleep parts were added, the copper between the 5V pin and the converter was about 4 milliohm, plus about 28 in U103.
- Heat inside the closed case and electrical noise were not simulated.
- The bench checks listed in `../single-sided/README.md` (R304, C305, C306, R312, C314, C404, C434, amplifier trim) apply here too.
