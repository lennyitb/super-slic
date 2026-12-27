<img src="docs/images/banner.svg" alt="Super SLIC" width="100%">

# Super SLIC

The Super SLIC is a small module that connects one ordinary analog telephone to a microcontroller. The phone's two wires go
on one side and a few digital pins on the other. The module does the job of the phone company's end of the line:

- powers the phone and notices when someone lifts the handset
- rings it
- carries sound in both directions as 48 kHz digital audio, and removes the echo
- sends caller ID
- lights message lamps, including the neon ones on older phones

It runs from 5 V and makes its own high voltage for the line, 28 to 118 V. Up to 16 modules can share one set of bus wires,
each with its own phone. A SLIC (subscriber line interface circuit) is the part that does this job in a phone system. Unlike
an analog SLIC module such as the Silvertel Ag1171, this one has the audio converter and its own controller on board.

> [!IMPORTANT]
> This is a design, not a tested product. **Nothing has been built yet, and there is no firmware.** The list above is what the
> hardware is designed to do. The analog parts have been simulated.

[How it works](docs/how-it-works.md) explains the pins, the ways to connect it and each part of the circuit.

## Pins

| Pin | Name | Job |
|---|---|---|
| 1, 2 | 5V, GND | Power |
| 3, 4 | BCLK, FS | Audio clock and frame pulse, from the host |
| 5, 6 | DIN, DOUT | Sound to and from the module |
| 7 | CMD | Commands, both ways on one wire |
| 8 | RESET | Low resets the module |
| 9 to 12 | A0 to A3 | The module's number on the bus, 0 to 15 |
| 13, 14 | TIP, RING | The phone |

A single module can use fewer wires: see [connection modes](docs/how-it-works.md#connection-modes).

> [!WARNING]
> TIP and RING carry up to about 114 V. They are not isolated from the 5 V supply, so that supply must be isolated from the
> mains.

## Boards

There are two boards with the same circuit and the same 14 pins in the same order:

| | [Single-sided](hardware/single-sided) | [Double-sided](hardware/double-sided) |
|---|---|---|
| Surface-mount parts | all on the top | on both faces |
| Size | 66 x 49 mm | 66 x 25 mm |
| Pins | straight headers: lies flat | right-angle headers: stands on its long edge |
| JLCPCB assembly | Economic | Standard, which costs more |
| Panel | none | [panel of three](hardware/double-sided/panel) |

Both have the same extras:

- **[Protection](hardware/single-sided/README.md#protection-against-wrong-voltages):** the 5 V pin and the bus pins are designed
  to survive wrong voltages up to about 20 V, with some limits.
- **[Sleep mode](hardware/single-sided/README.md#sleep-mode):** the firmware can put a module to sleep at roughly 0.7 mA. It
  wakes on a command or when someone lifts the phone.

## Files

Each board's folder is a complete KiCad 10 project with its own README, schematic and assembly PDFs, and order files in
`jlcpcb/`. Keep each `.kicad_dru` file beside its board under the same name: it holds the high-voltage spacing rules.
`hardware/double-sided/assembly-quotes/` has a parts list and position file for makers other than JLCPCB.

`hardware/line-module/` is a separate design for the other end of the line: a [phone-line module](hardware/line-module) that
gives a display power and data. It is a schematic only.

The super-slic started inside [slic-wart](https://github.com/lennyitb/slic-wart), where the two boards were called `phone-module`
(single-sided) and `phone-module-upright` (double-sided). Their history came along. slic-wart's rev B uses the same circuit,
spread over its own three boards.
