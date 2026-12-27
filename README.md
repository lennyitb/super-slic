# Super SLIC

A general-purpose module that runs one phone line from a shared digital bus: audio, ringing, caller ID and neon message
lamps. It does the job of a SLIC module such as the Silvertel Ag1171, and it makes its own high voltage (28 to 118 V) from
5 V. How and why it works is on the [design page](https://claude.ai/artifact/ALH5fXVC8Du8qeYUicxkG1).

**Nothing has been built yet, and there is no firmware.**

The 5 V pin and the bus pins are protected against wrong voltages up to about 20 V, with some limits:
see [Protection](hardware/single-sided/README.md#protection-against-wrong-voltages).

The firmware can put a module to sleep at roughly 0.7 mA. It then wakes on a command or when someone lifts the phone:
see [Sleep mode](hardware/single-sided/README.md#sleep-mode).

There are two boards with the same circuit and the same 14 pins in the same order:

| | [Single-sided](hardware/single-sided) | [Double-sided](hardware/double-sided) |
|---|---|---|
| Surface-mount parts | all on the top | on both faces |
| Size | 66 x 49 mm | 66 x 25 mm |
| Pins | straight headers: lies flat | right-angle headers: stands on its long edge |
| JLCPCB assembly | Economic | Standard, which costs more |
| Panel | none | [panel of three](hardware/double-sided/panel) |

Each folder is a complete KiCad 10 project with its own README, schematic and assembly PDFs, and order files in `jlcpcb/`.
Keep each `.kicad_dru` file beside its board under the same name: it holds the high-voltage spacing rules.
`hardware/double-sided/assembly-quotes/` has a parts list and position file for makers other than JLCPCB.

`hardware/line-module/` is a separate design for the other end of the line: a [phone-line module](hardware/line-module) that
gives a display power and data. It is a schematic only.

The super-slic started inside [slic-wart](https://github.com/lennyitb/slic-wart), where the two boards were called `phone-module`
(single-sided) and `phone-module-upright` (double-sided). Their history came along. slic-wart's rev B uses the same circuit,
spread over its own three boards.
