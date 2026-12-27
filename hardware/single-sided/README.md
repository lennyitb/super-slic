# Super SLIC, single-sided

A general-purpose module that runs one phone line from a shared digital bus: audio, ringing, caller ID and neon message
lamps. How and why it works is on the [design page](https://claude.ai/artifact/ALH5fXVC8Du8qeYUicxkG1).
All machine-placed parts are on the top, so this is the cheaper version to assemble. `../double-sided` is the same circuit on a
board half the size.

Open `super-slic-single-sided.kicad_pro` in KiCad 10. Without KiCad, read `super-slic-single-sided-schematic.pdf` and
`super-slic-single-sided-assembly.pdf`, which shows where every part goes.

## Schematic

The first page is a block diagram. Double-click a block to open its sheet:

1. Connections and power: module pins 1 to 12, 3.3 V supplies, programming
2. Controller: STM32G431
3. High-voltage supply: 28 to 118 V from 5 V
4. Line amplifiers: one for TIP, one for RING
5. Audio: ES8311 and the receive amplifier
6. Phone line: lamp safety gate, surge clamp, voltage readings, pins 13 and 14

## Board

66 x 49 mm, four layers, 216 machine-placed parts, all surface-mount parts on the top.

- All 14 pins are in one row along a long edge: J101 (pins 1 to 12), one empty position, then J601 (TIP and RING), at the
  usual 2.54 mm spacing. The empty position keeps the phone line 3.4 mm from pin 12. The holes are 1.5 mm from the board
  edge, so they take straight pins (board lies flat) or right-angle pins (board stands up).
- Layers from the top: parts and signals; ground; power; signals and ground. The power layer is split into 5 V, 3.3 V,
  3.3 V audio, 5 V audio and the high-voltage supply for the output transistors.
- The 5 V converter is at the bottom left, the controller and codec are above it, the two line amplifiers are the matching
  blocks right of center, and the parts that touch the phone line are at the right. TIP and RING run on the back, along the
  right and top edges, to their pins.
- `super-slic-single-sided.kicad_dru` holds the high-voltage rules. Nets that can reach 124 V keep 0.6 mm from everything else on the
  outer layers and 0.3 mm on the inner layers. IPC-2221B asks for 0.6 mm and 0.2 mm at 101 to 150 V. Keep this file beside
  the board, and refill zones only when it is there.
- Tracks and vias are at least 0.15 mm wide and 0.5 mm across (0.3 mm holes). U201, U301 and U501 have vias in their
  center pads: ask the board maker to plug or tent them.
- The board has reference designators only where there is room. The assembly drawing has all of them.

## Protection against wrong voltages

The module is meant for prototyping, so the pins accept some mistakes. These limits come from datasheets and simulations
with generic models. None of it has been built or tested yet.

**5 V pin.** U103 (TPS259470A) is an electronic switch between the pin and the rest of the board. It turns off above about
5.7 V (5.45 to 5.91 V with tolerances) and turns back on by itself below about 5.1 V. It also stays off when 5V and GND are
swapped, limits the current to about 2.2 A and starts the board gently. The input survives 20 V, or 15 V the wrong way round.
D102 clips short spikes above that.

**BCLK, FS, DIN, DOUT and CMD.** A small transistor (Q101 to Q103) sits in series with each pin. It passes normal signals and
stops conducting when the pin goes above about 4 V, so the controller never sees more than 4.2 V with 20 V on the pin.
R116 to R119 and R101 limit the current when something goes below ground.

**A0 to A3.** 200k and 47k divide the pin voltage by 5.3. The controller must read these pins as voltages (ADC inputs), not as
digital inputs: 3.3 V outside reads as 0.63 V, 5 V as 0.95 V, open as 0 V.

**RESET.** D101 blocks high voltages and R126 limits the current in the other direction.

What it does not cover:

- Do not hold DOUT at 12 V or more while the module is sending. If the module pulls it low at that moment, 45 to 55 mA flows
  and heats the transistor.
- Negative voltages on the signal pins are only limited, not blocked: about 19 mA at -5 V, and much more on DOUT. The part
  may survive a brief touch, no more.
- The programming pads (J102), the USB pads (TP101, TP102) and the TIP and RING pins have none of this.

What it costs on the bus: the inputs arrive about 12 ns later, and DOUT gets slower as more modules share it. With 3 to 5 modules at
12.288 MHz the host can sample as usual. With 16 it should sample DOUT one clock edge later, which is easy with an RP2350's PIO.

## Sleep mode

The firmware can put the module to sleep. It then draws roughly 0.7 mA instead of about 80 mA, and only listens for a command
on CMD or for someone lifting the phone. The number comes from datasheets and a simulation of the whole circuit with generic
transistor models. Nothing has been measured.

Sleep is optional. A module whose firmware never asks for it idles as before, with 48 V on the line. The extra parts then
use about 1 mA and stay out of the sound path: sound, ringing and lamp drive simulate the same with and without them.

**How it works.** ANALOG_ON, a controller pin, decides. While it is high, or while the controller is still starting (R128),
everything is on. When it goes low:

- Q104 switches off the 5 V supply of the op amps.
- SLEEP_5V rises to 5 V. That stops the current sources in both line amplifiers (R409, R439), which would otherwise keep
  drawing current from the 5 V that leaks through the converter.
- SLEEP_5V also feeds the off-hook sensor on sheet 6. It puts about 4.3 V on TIP through 5.7k, and Q605 holds RING near
  0 V. A phone on the hook passes no direct current. When it is lifted, the current turns on Q603, and OFFHOOK goes high.
- Q604 is a 300 V transistor used as a diode. It keeps ringing and lamp voltages out of the sensor while the module is awake.

The sensor notices a load of 30k or less (about 0.12 mA). It ignores leakage of 5 megohm, five ringers in parallel, and hum
picked up through 3 nF.

| Signal | Controller pin | Notes |
|---|---|---|
| ANALOG_ON | PC6 (pin 29) | Output. High is awake, low is asleep |
| OFFHOOK | PC11 (pin 40) | Input. High is off-hook. It is always high while awake, so ignore it then |

**Going to sleep, in this order:**

1. Set HV_EN low and wait until the high voltage has drained to about 5 V (read S_VHV).
2. Power down the codec over I2C, set OSC_EN, QUIET and TALK_EN low, and make the unused pins analog inputs.
3. Set ANALOG_ON low and wait about 50 ms for the capacitors on the line to settle. If OFFHOOK is still high, the phone is
   already off the hook: go back to awake.
4. Set wake-up interrupts on PC11 and CMD, then enter Stop 1.

**Waking up.** Set ANALOG_ON high, start the converter and the codec, and set the line voltage again. Dial tone should
be ready after about a quarter of a second. That is an estimate.

What to expect from a sleeping module:

- On a shared CMD wire, commands for other modules wake it too. It should check the address and go back to sleep.
- It cannot ring, send caller ID or light the lamp until the host wakes it.
- The line has 4.3 V on it instead of 48 V. Phones that need line power while on the hook, and some answering machines, may
  think the line is dead. Leave sleep off for those.
- More than half of the 0.7 mA is U103, the input protection.

## Ordering from JLCPCB

The parts were chosen from JLCPCB's basic and "preferred extended" lists wherever one does the job. Every part that is
machine-placed has its LCSC number, maker and maker's part number in the schematic and on the board, so a plugin such as
Fabrication Toolkit can write the parts list and position file.

`jlcpcb/` holds a ready set of files made from this version of the board: the zip for the board, `bom.csv` and
`positions.csv`. Always upload all three together. After any change to the board, make all three again.

- 60 different parts to place: 27 basic, 10 preferred extended, 22 extended, and one whose list was not checked (R633, 470k).
  Of the 216 pieces, at least 182 are basic or preferred.
- C404 and C434 are left empty on purpose, and J101 and J601 are ordinary 2.54 mm headers to solder by hand. All four are
  left out of the parts list and position file.
- All machine-placed parts are on the top, so JLCPCB's cheaper Economic assembly should fit. It charges a loading fee only for
  the extended parts.
- Fabrication Toolkit turns some parts the wrong way. Its corrections for U201, U301, U501, D601 and K601 are stored on
  the board as "FT Rotation Offset". They need the plugin's automatic translations option left on. Checked in JLCPCB's
  placement preview on 2026-12-25, before the protection and sleep parts were added. The other parts kept their directions. The new files
  in `jlcpcb/` have not been in the preview yet, so look there before ordering, at U103, Q101 to Q104 and Q603 to Q605 above all.
- The rotations of U103 and Q101 to Q103 in `positions.csv` were set by laying JLCPCB's own footprints over the board. They have no
  stored correction, so if you make the files again with the plugin, compare those four lines with the ones here.
- Prices and stock change. Check both before ordering.

## Status

Nothing has been built and there is no firmware.

- The protection parts (U103, Q101 to Q103 and the resistors around them) were added on 2026-12-26, after the last look at
  JLCPCB's placement preview.
- The sleep parts (Q104, Q603 to Q605, R127, R128 and R630 to R633) were added on 2026-12-27. R120 and R121 went from 10k to 47k at the
  same time.
- KiCad's checks: 0 electrical errors, 0 design-rule errors, 0 unconnected pins, and the board matches the schematic.
- The amplifier, audio and phone-line sheets were exported and simulated. Sound levels, ringing and lamp current match the
  design simulations. The transistor and op amp models are generic. The layout itself was not simulated.
- Check on the bench: the current while asleep, the off-hook limit with a long cable, and that hum does not wake the module.
- R304, C305 and C306 (the converter's feedback loop) are calculated values. Check them on the bench.
- R312 (33 ohm) and C314 (1 nF) filter the converter's current-sense pin, as the LM5155 datasheet suggests. The values are
  calculated. Check them on the bench too.
- Before the sleep parts were added, the copper from U103 to the converter was about 14 milliohm, and U103 itself about 28.
- C404 and C434 are empty places for 1 pF across each line amplifier's feedback. The simulated amplifier settles without
  them. Fit them only if the real one rings.
- The controller must trim both line amplifiers from its own readings: 10 mV of input error moves the line by half a volt.
