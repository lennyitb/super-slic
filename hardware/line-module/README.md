# Phone-line module (reference design)

A small circuit that sits between a phone line driven by the super-slic and an ordinary phone. It gives the rest of a
design two things: 3.3 V and a serial port, both from the phone line. The phone keeps working through it. The first use
is a caller-ID style display that does no thinking of its own.

**This is a schematic only.** There is no board layout, no firmware, and nothing has been built. The numbers below are
simulations with generic part models.

- [Schematic as a PDF](line-module-schematic.pdf)
- KiCad 10 project: `line-module.kicad_pro`

## Not isolated

The module's ground is the ring wire of the phone line. A display that runs from the line and touches nothing else is
fine. Never connect it to a computer, a USB charger or anything else tied to earth ground without an isolator between
them.

## Pins

| J101 | | J402 | |
|---|---|---|---|
| 1, 2 | phone line in | 1 | 3.3 V out |
| 3, 4 | to the phone | 2 | serial, module to host |
| | | 3 | serial, host to module |
| | | 4 | READY, high when the module is listening |
| | | 5 | WAKE |
| | | 6 | VKEY: put a key between this and WAKE |
| | | 7 | ground |

TIP must be the positive wire. Two jumper caps on J102 swap the wires if they arrive crossed. The wrong way around does
no harm, but the module stays off.

## How it works

**Power on a quiet line.** The line sits near 40 V. The module takes at most about 3.6 mA, less than half of what the
super-slic reads as a lifted handset, and a converter turns it into 3.55 V.

**Power in a call.** The line drops to about 5 V, too low for that. The phone's own current flows through the module on
its way back, and the module keeps 4.2 V of it. Two resistor and capacitor steps keep the display's current pulses out
of the handset.

**Data.** Tones between 11 and 19 kHz, above voice: 16-QAM at 6,000 symbols a second around 15 kHz, 24 kb/s before
error correction. Four coils and seven capacitors keep them out of the phone. Sound up to about 7 kHz still gets through.

**Waking a sleeping super-slic.** Asleep, the line carries only 4.3 V and the module is off. A key between VKEY and WAKE
draws about 0.3 mA from the line for half a second, which is what the super-slic watches for.

## Simulated results

The netlist KiCad exports was run on the super-slic's simulated line circuit. The converter, regulator and shunt
reference are simple behavioral models, and the controller is replaced by a plain load.

| | Result |
|---|---|
| Total 3.3 V load, its own controller included (5 to 8 mA, an estimate) | 15 mA in a call or on a quiet line, 5 mA through a 2 s ring |
| Noise added to a call, 300 to 3,400 Hz | 28 uV with 40 mA pulses at 500 Hz, 14 uV at 20 Hz (the super-slic's own noise is about 46 uV) |
| Noise added to a call, 100 to 7,000 Hz | 165 uV with 40 mA pulses at 20 Hz |
| Voice level at the phone | 0.6 dB lower at 1 kHz, 1.3 dB at 5 kHz, 2.4 dB at 7 kHz |
| Voice distortion at 1 kHz | no higher than without the module |
| Phone current in a call | 17.6 mA instead of 25 mA (200 ohm phone, talk voltage unchanged) |
| Data errors, line to module | 0 in 1,200 bits on a quiet line and in a call, 16 in 1,200 during a ring burst |
| Current taken while asleep | about 1 uA (50 uA would wake the super-slic) |
| Current taken while the neon lamp is lit | about 45 uA |

## What firmware needs to know

- Send data between ring bursts, not during them.
- Drive WAKE_GATE (PB5) low once running, so a key press does not load the line. Driving it high draws about 10 mA.
- LINE_SNS (PA6) is the line voltage divided by 46.5. VSYS_SNS (PA5) is the internal supply divided by 2.
- RX is PA0, TX is PA4 (DAC), serial is USART2 on PA2 and PA3. The crystal is 16 MHz.

## Still open

- Whether to isolate it.
- Real converter noise. The model does not switch, so its ripple has to be measured on a bench.
- The super-slic has no modem or sleep firmware yet.
- Sound above 7 kHz does not reach a phone behind this module.
