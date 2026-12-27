# How the Super SLIC works

One module runs one phone line, the same job as a Silvertel Ag1171. The difference is the other side: sound arrives digitally on a shared bus, so 16 modules can use the same wires. One RP2350 can run four such groups, or 64 modules.

A module on its own can use fewer wires instead: a single serial wire, USB or I2C. [Connection modes](#connection-modes) compares all four ways.

The analog parts work in simulation. The bus timing is calculated from datasheets, and no hardware or firmware exists yet.

**Schematic:** the full circuit is drawn in KiCad 10, one sheet per block, in both [`hardware/single-sided`](../hardware/single-sided) and [`hardware/double-sided`](../hardware/double-sided). A PDF of it is beside the KiCad files. Simulating the drawing itself gives the same sound levels, ringing and lamp current as the results below.

**Boards:** there are two, with the same circuit and four layers each. The single-sided board is 66 × 49 mm, with every surface-mount part on the top. The double-sided board is 66 × 25 mm, with parts on both faces, and it stands on its pin edge. Each carries only its own high-voltage supply. Both pass KiCad’s checks, but nothing has been built. Their READMEs cover what this page leaves out: [protection against wrong voltages](../hardware/single-sided/README.md#protection-against-wrong-voltages) and [sleep mode](../hardware/single-sided/README.md#sleep-mode).

![Block diagram of one module. The numbers match the sections below.](images/module-blocks.svg)

## Pins

| Pin | Name | Job |
| --- | --- | --- |
| 1 | **5V** | Power: 80 mA idle, 220 mA talking, 255 mA ringing one phone |
| 2 | **GND** | Ground |
| 3 | **BCLK** | 12.288 MHz bit clock, from the master |
| 4 | **FS** | Frame pulse, 48,000 a second, marks slot 0 |
| 5 | **DIN** | Sound to the module |
| 6 | **DOUT** | Sound from the module |
| 7 | **CMD** | Two-way serial wire for commands |
| 8 | **RESET** | Low resets the module and turns the high voltage off. A diode keeps one module’s own restart from resetting the others |
| 9 to 12 | **A0 to A3** | Slot number, 0 to 15 |
| 13 | **TIP** | Phone line |
| 14 | **RING** | Phone line |

All 14 pins are in one row along a long edge of the board, 2.54 mm apart. One position is left empty between pin 12 and TIP, because TIP and RING carry up to about 114 V. The holes take straight pins, so the board lies flat, or right-angle pins, so it stands up.

The jobs above are for the sound bus, where everything except the address and phone pins connects in parallel across modules. Several modules can also share one circuit board, but each is still a complete line.

## Connection modes

There are four ways to connect a module. The sound bus carries up to 16 lines on one set of wires. The other three carry one line and need fewer wires. The same board does all four, and only one solder jumper differs. All four still need firmware.

|  | Sound bus | CMD wire mode | USB | I2C |
| --- | --- | --- | --- | --- |
| **Best for** | Several lines | One line, fewest wires | One line on a computer | One line, when the host has no spare serial port |
| **Lines** | Up to 16 | 1 | 1 | 1 |
| **Wires to the host, with power** | 6, or 7 with CMD | 3, or 4 with BCLK | 4 | 4 |
| **Pins used** | 5V, GND, BCLK, FS, DIN, DOUT, and CMD if wanted | 5V, GND, CMD, and BCLK if wanted | 5V, GND, and pads TP101 (D+) and TP102 (D−) | 5V, GND, BCLK as SCL, DOUT as SDA |
| **Sound** | 48 kHz, full quality | 48 kHz, full quality | 48 kHz, full quality | 16 kHz HD voice |
| **Commands travel** | On CMD, inside the sound, or both | On CMD, between blocks of sound | On the USB cable, beside the sound | On the I2C wires, between blocks of sound |
| **Audio clock** | BCLK, from the master | Y501, on the module, or BCLK from the host | Y501, on the module | Y501, on the module |
| **Jumper JP501** | As built, pads 1 and 2 | Moved to pads 2 and 3, or as built with BCLK | Moved to pads 2 and 3 | Moved to pads 2 and 3 |

RESET is an optional extra wire in every mode. A0 to A3 set the slot number on the sound bus and the last four bits of the address in I2C mode. The unused pins have pull resistors on the module, so they can be left open.

The phone side is the same in every mode. Idle, talking, ringing and lamp pulses are states of the line, described under [High-voltage supply](#2-high-voltage-supply).

### Sound bus

The sound bus uses time slots (TDM). All modules hear the same clock and count ticks from the frame pulse on FS. Each one reads and drives only its own slot, which A0 to A3 select.

![Each module owns one slot in every frame. Bus timing for 16 modules, with module 3 highlighted.](images/bus-timing.svg)

**The bus clock is also the audio clock.** The ES8311 wants exactly 256 clock ticks per sample, which is what BCLK provides. Every module samples at the same instant, so no line drifts against another and nothing needs resampling.

Commands can use the CMD wire, one bit borrowed from each sound sample, or both. [Commands on the sound bus](#commands-on-the-sound-bus) compares them. A single module can use this mode too, if its host has a time-slot audio port.

### CMD wire mode

This is the best choice for one line, because sound and commands share a single wire. Every millisecond the host sends 48 samples, then the module sends 48 back. With commands and serial start and stop bits, that is about 2.1 Mb/s, or half of a 4 Mb/s link. CMD starts at 1 Mb/s, the same speed as on the sound bus, and a command switches it to 4 Mb/s. The wire should be short, within one board or a few inches of cable.

**With BCLK as a fourth wire,** the board works as built. JP501 already connects BCLK to the audio chip, so Y501 and the soldering aren’t needed. The audio chip divides the host’s 12.288 MHz by 256 to get 48,000 samples a second. One millisecond is then always 12,288 clock ticks and exactly 48 samples, so nothing drifts. Sound still travels on CMD, because the sound bus starts only when the module sees frame pulses on FS.

The host has to time its milliseconds from the same clock it sends, and keep BCLK running without gaps during a call. The BCLK wire should be as short as the CMD wire.

### USB

The controller has a USB port, so the module can appear to a computer as a sound card. The two data wires are soldered to test pads TP101 and TP102, because they aren’t among the 14 pins. The phone line isn’t isolated from the computer. Ringing three phones takes 520 mA, slightly more than a basic USB port supplies.

### I2C

I2C is too slow for full quality, so it carries 16 kHz HD voice. Full quality needs 1.54 Mb/s for both directions, and I2C stops at 1 Mb/s here. At 1 Mb/s the HD voice goes uncompressed. At 400 kb/s it has to be [compressed with G.722](#compressing-sound-in-the-module). BCLK becomes SCL, DOUT becomes SDA, and the host adds pull-up resistors to 3.3 V.

### The audio clock: JP501 and Y501

The audio chip needs a 12.288 MHz clock, and JP501 chooses where it comes from. JP501 is a solder jumper with three pads. The middle pad goes to the audio chip, pad 1 to BCLK, and pad 3 to Y501, an oscillator on the module.

- **Sound bus, or CMD wire mode with BCLK:** leave JP501 as built, with pads 1 and 2 joined. BCLK then runs the audio chip. Y501 has no job here, so it doesn’t have to be fitted.
- **CMD wire mode without BCLK, USB and I2C:** cut the link between pads 1 and 2, and join pads 2 and 3 with solder. These have no audio clock from the host, so Y501 runs the audio chip. I2C mode can’t take one, because its SCL uses the BCLK pin.

With Y501, the module and the host each keep their own time. Two clocks that are each off by 50 parts per million can drift apart by almost 5 samples a second. So the module sets the pace:

1. The module stores a few milliseconds of sound in each direction.
2. Each time the host asks, the module sends the samples it has. That is usually 48 for each millisecond, or 16 in I2C mode, but sometimes one more or one fewer.
3. The host sends back the same number, so the stores never run empty or overflow.

If the host passes the sound to something with its own clock, such as a network call, it has to stretch or shrink the sound slightly there. Any phone system that crosses a network has to do that.

### How the module picks its mode

JP501 is set once, by hand. The firmware works out the rest from what it hears:

- **Frame pulses on FS** mean the sound bus. They win even if they start later. BCLK on its own doesn’t select it.
- **No frame pulses:** the module waits for the first host to speak, with a command on CMD, its address on I2C, or a computer on the USB pads.
- **Sound on CMD** starts only when a command switches the wire to 4 Mb/s. Until then, CMD carries commands and nothing else.

## Commands on the sound bus

On the sound bus, the master can send commands over the CMD wire or over one bit borrowed from each sound sample. The module supports both at once, with no extra parts. A third way, giving up a whole slot, is not used.

|  | CMD wire | Borrowed bit | A whole slot (not used) |
| --- | --- | --- | --- |
| **Voices per group** | 16 | 16 | 15 |
| **Command speed** | 1 Mb/s, shared | 48 kb/s each way, per module | 768 kb/s each way, shared |
| **20 bytes to or from all modules** | 3.2 ms | 3.3 ms | About 3.1 ms |
| **Extra parts per module** | None | None | Buffer chip |
| **Cost in sound** | None | About 2 dB more noise | One line |
| **Works with the sound bus stopped** | Yes | No | No |

### The CMD wire

**CMD is a bus too.** It is one wire shared by all 16 modules in a group, and messages go both ways on it, one at a time. A pull-up resistor holds it high when nobody is talking. The master sends a slot number and a command at 1 Mb/s, every module hears it, and only the module with that number answers. Modules never speak first, so they can’t collide. With 20 bytes per exchange, a full round of 16 takes 3.2 ms, quick enough for handset, dialing and ringing events.

### The borrowed bit

Each module owns a slot in both directions, so its 16 bits can be split into 15 for sound and 1 for commands. That gives every module a private 48 kb/s channel each way, with no turns to take. Digital phone trunks (T1) have long used a similar trick, called robbed-bit signaling.

The noise cost is small because 15 bits still puts digital noise about 92 dB below full volume, level with the amplifiers’ own noise.

The module has to tell a command from sound, because the lowest bit is normally just part of the audio. Each message therefore starts with a fixed 32-bit pattern and ends with a 16-bit checksum. Random sound would pass both by chance about once in 190 years of listening.

### Using both

Both paths carry the same messages, so the firmware has one command handler with two ways in.

- **Starting up:** the module uses all 16 bits for sound and listens on both paths. It says nothing until the master calls it.
- **Choosing a path:** the module replies on whichever path the master used. Until it is called through the borrowed bit, it keeps all 16 bits for sound.
- **Avoiding conflicts:** commands name a state, such as “ring” or “idle,” instead of a change. Getting the same one twice does no harm. If the two paths disagree, the latest command wins, and RESET overrides both.

A pull-up on the module lets CMD be left unconnected. That gives two ways to wire a system:

|  | CMD connected | CMD left off |
| --- | --- | --- |
| **Master pins for 16 modules** | 6 | 5 |
| **Master pins for 64 modules** | 15 | 11 |
| **Sound** | 16 bits, or 15 if the borrowed bit is on | 15 bits |
| **If the sound bus stops** | CMD still works | Only RESET works |
| **Firmware updates** | Over CMD, any time | Over the borrowed bit, about 25 s for 128 KB |

With both connected, the borrowed bit suits quick events such as handset and dialing, because no module waits its turn. CMD suits setup, debugging and recovering a module whose sound port has stopped.

### Why not a whole slot

Giving up one slot would leave 15 voices and a 768 kb/s command channel. Toward the modules it is easy: only the master drives DIN, and every module can listen to slot 15. Coming back is the problem, because 15 modules would take turns driving slot 15 on DOUT. The STM32G431 only allows its active slots to be changed while its audio port is stopped, which would interrupt the call. Each module would need an extra buffer chip, switched on for its turn.

## How many modules fit on a bus

One sound bus carries 16 modules. The count is the bit rate divided by what one line needs: 12,288,000 ÷ (48,000 samples × 16 bits) = 16.

### Why 16 and not more

- **The controller’s audio port stops there.** It handles at most 16 slots and 256 bits per frame. 16 slots of 16 bits use both limits exactly.
- **A faster clock runs out of time.** A module may take 11 ns after a clock edge to put its bit on DOUT. Allow about 7 ns for the wire’s capacitance with 16 modules attached, and 7 ns for clock buffers and travel. That is 25 ns, and the master samples half a tick later. Half a tick is 40.7 ns at 12.288 MHz, but only 20.3 ns at double the speed.

That sum leaves out the pin protection added later, which slows DOUT as more modules share it. With 16 modules the master should sample DOUT one clock edge later: see [the bus limits](../hardware/single-sided/README.md#protection-against-wrong-voltages).

### Going past 16

**Add another group.** BCLK, FS and RESET are shared through buffer chips. Each group of 16 gets its own DIN, DOUT and CMD, so the slot numbers can repeat.

| Groups | Modules | Master pins |
| --- | --- | --- |
| **1** | 16 | 6 |
| **2** | 32 | 9 |
| **4** | 64 | 15 |
| **5** | 80 | 18 |

On an RP2350, the limit is its 12 programmable I/O state machines. One makes the clock and frame, and each group uses two: one for sound and one for commands. That allows five groups on paper. Four is a safer plan, which leaves room for other work.

Moving the sound is easy by comparison. Connecting 64 lines to each other took 17 million instructions a second on an emulated processor, out of roughly 300 million cycles.

### Trading quality for more lines

| Sound format | Bits per second, each way | Lines per group |
| --- | --- | --- |
| **48 kHz, 24-bit in a 32-bit slot** | 1,536,000 | 8 |
| **48 kHz, 16-bit** | 768,000 | 16 |
| **16 kHz, 16-bit** (HD voice) | 256,000 | 48 in theory |
| **G.722 compressed** (HD voice) | 64,000 | 192 in theory |

The last two need several modules to take turns in one slot, for example using every third frame. The audio port can’t release the wire on that pattern by itself, so each module would need a timer-driven buffer chip. Adding a group is simpler.

16 bits is enough here. Its noise sits about 98 dB below full volume, and the line amplifiers’ noise sits about 92 dB below.

## 1. Controller

**STM32G431CBU6:** 170 MHz, 128 KB of flash, 32 KB of memory. It has the unusual combination this needs: a time-slot audio port, two buffered analog outputs, fast voltage readings and hardware for echo math.

| Job | Pins |
| --- | --- |
| **Bus** (SAI port) | PA8 BCLK, PA9 FS, PA10 DIN, PB5 DOUT |
| **CMD** (USART3, single-wire) | PB10 |
| **I2C mode** (I2C3) | PA8 SCL, PB5 SDA |
| **USB** | PA12 D+, PA11 D− |
| **Y501 on or off** | PB2 |
| **Slot number** | PB12 to PB15 |
| **Audio chip sound** (SPI1) | PB3 clock, PA15 frame, PB4 out, PA7 in |
| **Audio chip setup** (I2C2) | PC4, PF0 |
| **Line voltage outputs** (DAC) | PA4 for TIP, PA5 for RING |
| **Voltage readings** (ADC) | PA0 to PA3, PB0 |

**The sound path:** a sample arrives in the module’s slot, goes to the audio chip, and is remembered. When sound comes back from the phone, the controller subtracts its prediction of the echo and sends the result out in the same slot. Working in blocks of 16 samples adds about 1 ms.

**The awkward part:** the one audio port is used by the bus, so the audio chip connects through SPI with its frame signal acting as chip select. Prove this on the bench first.

## 2. High-voltage supply

The line needs a different voltage in each state. Using only as much as needed keeps the amplifiers cool:

| State | Supply | TIP and RING | Power from 5 V, whole module |
| --- | --- | --- | --- |
| **Idle** | 48 V | About 41 V apart | 0.4 W |
| **Talking** | 28 V | 20 V driving 600 Ω plus the phone, about 25 mA | 1.1 W |
| **Ringing one phone** | 95 V | 20 Hz sine, 77 V peak, plus 10 V steady | 1.3 W |
| **Lamp pulse** | 118 V | About 111 V, 0.7 s on and 1.2 s off | 0.7 W |

**Converter:** an LM5155 at 220 kHz switches a DMN10H220L transistor and a 10 µH inductor. That makes half the output voltage. A capacitor and diode doubler makes the rest, so nothing in the switching section sees more than about 60 V. A 0.05 Ω sense resistor limits the current to 2 A. A 47 Ω and 0.22 µF filter cleans the output.

**Setting the voltage:** the LM5155 holds its feedback pin at 1.0 V. Three resistors meet there: 1 MΩ from the output, 47 kΩ to ground and 9.9 kΩ from a control voltage, which is a smoothed pulse signal from the controller. The result is:

output = 124 V − 101 × control voltage

So 0.95 V gives 28 V, and 0.06 V gives 118 V. A control voltage can’t go below zero, so the resistors set the 124 V ceiling, not the firmware.

## 3. Line amplifiers

There is one amplifier per wire. Each turns a controller voltage of 0 to 3.3 V into a line voltage of up to about 114 V.

| Part, per wire | Value | Job |
| --- | --- | --- |
| **Op amp** | Half of a TLV9062, on 5 V | Compares feedback with a 2.5 V reference (CJ431) |
| **Gain stage** | MMBTA42, 470 Ω emitter, 10 kΩ base | Turns about 1 V of swing into over 100 V |
| **Current source** | MMBTA92, 470 Ω, 1.2 mA | Pulls the output up |
| **Output pair** | PZTA42 and PZTA92 | Supply the line current |
| **Current limit** | 15 Ω and a small transistor on each side | Stops at about 45 mA |
| **Feedback** | 220 kΩ, with an empty space for 1 pF | Sets the gain |
| **Line resistor** | 300 Ω | Two of them make the 600 Ω line |

**Gain:** the input resistors are 470 Ω and 3.9 kΩ in series, so the gain is 220 kΩ ÷ 4.37 kΩ, or about 50. One step of the 12-bit output moves the line 41 mV.

**Ringing:** the two wires swing in opposite directions, so the phone sees twice what either wire does. Each swings 38.5 V, for 77 V peak between them.

**Quiet mode:** in a call, a MOSFET connects 47 µF between the 470 Ω and 3.9 kΩ resistors. That filters out noise from the controller above about 7 Hz. It switches out for ringing, which would otherwise be filtered too.

## 4. Sound to the phone

The ES8311’s two outputs move in opposite directions, so each one feeds one amplifier through 1 µF and 100 kΩ. It joins the same input as the line voltage, so one amplifier carries both. The voice gain is 220 ÷ 100, or 2.2, and half is lost across the 600 Ω line resistors. Full volume (0.9 V) becomes 0.99 V on the phone, about +2.1 dBm.

The controller’s own 12-bit outputs couldn’t do this job well. They would add far more noise than the amplifiers do.

## 5. Sound from the phone

Both directions share two wires, so the module hears itself as well as the phone. Two steps separate them:

1. **Resistors remove the predictable part.** Half of a second TLV9062 takes the difference between TIP and RING through 220 nF and 220 kΩ per wire, with 200 kΩ feedback. Another 200 kΩ from each ES8311 output subtracts what our voice would be on a perfect 600 Ω phone. 1N4148 diodes protect the inputs during ringing.
2. **Firmware removes the rest.** Real phones aren’t 600 Ω. The controller learns how this phone responds and subtracts it, using an adaptive filter.

|  | Echo removed |
| --- | --- |
| **Resistors, ideal 600 Ω phone** | At least 30 dB, 300 to 3,400 Hz |
| **Resistors, more typical phone** | 10 to 15 dB |
| **Firmware on top, 4 ms filter** | 27 dB more, using about a third of the controller |
| **Firmware on top, 8 ms filter** | 34 dB more, using about two-thirds |

The firmware figures assume a perfectly trained filter, and the controller load is an estimate.

## 6. Line sensing

Five dividers (2.2 MΩ and 47 kΩ, with 10 nF) scale both amplifier outputs, TIP, RING and the supply down for the controller. Full scale is 158 V, in 39 mV steps. The voltage across a 300 Ω line resistor gives the current, in 0.13 mA steps.

| Event | How it is detected |
| --- | --- |
| **Handset lifted, idle** | Current rises above about 8 mA |
| **Handset lifted, ringing** | Average over one 50 ms cycle: 3.6 mA lifted, 0.04 mA not. Only a lifted handset passes the steady 10 V |
| **Handset lifted, lamp pulse** | The line collapses below 1 V |
| **Lamp lit** | The line sags to between 73 and 89 V |

## 7. Lamp safety gate

A neon lamp needs about 90 V to strike, which is enough to hurt. The gate limits what that voltage can deliver:

- **During a lamp pulse,** current must pass 60 kΩ (two 30 kΩ in series). Even a short draws only about 1.9 mA, under the usual 2 mA safety limit.
- **At other times,** a TLP172GM solid-state relay bypasses the 60 kΩ. It is open unless held closed.
- **Above about 102 V,** an LMV331 comparator forces the relay open without any firmware.
- **Before each pulse,** the controller opens the relay at 48 V. The sensing dividers should pull the line down 1.4 V. If they don’t, the relay is stuck and the pulse is canceled.

The remaining risk is a relay that sticks during a pulse, which could allow about 40 mA.

## 8. Line protection

A P6SMB130A clamp sits behind a diode bridge across TIP and RING. It ignores normal voltages up to 111 V and holds a surge to 179 V, below the transistors’ 300 V. Each wire also has 1 nF to ground. This suits wiring inside one building. The line is not isolated from the 5 V supply, so that supply must be isolated from the mains.

## Message lights, caller ID and screens

Other phone features use three things the module already has: control of the line voltage in either direction, sound sent while the handset is down, and sound read back from the phone. They need firmware but no new parts.

| Feature | What happens on the line |
| --- | --- |
| **Neon message light** | High-voltage pulses, as described above |
| **Data message light (VMWI)** | A short burst of modem tones (FSK) while the handset is down tells the phone to turn its light on or off |
| **Polarity-reversal message light** | TIP and RING swap voltages, which some phone systems use as the signal |
| **Stutter dial tone** | The dial tone is broken up when the handset is lifted, so any phone can use it |
| **Caller ID, number and name** | The same 1,200 bits-per-second tones, usually sent between the first and second rings |
| **Caller ID during a call** | An alert tone, a touch-tone reply from the phone, then the data |
| **Caller ID outside North America** | European tones (V.23), touch-tones, or a polarity reversal before the data |
| **Screen phones (ADSI)** | The same kind of data loads menus and button labels onto the phone’s screen |

**Who makes the tones:** the master sends the module text, such as a name and number. The module generates the tones and handles the timing between rings. The master could also send the tones as sound, because the bus carries them unchanged.

**What was checked:** The caller ID tones were simulated at 1,200 and 2,200 Hz with the handset down, on a 48 V supply. Both came through cleanly, and so did 1,200 Hz with TIP and RING reversed. No real phone has been tested.

**Where the name comes from:** in the US, the caller’s name usually isn’t sent with the call. The receiving phone company looks up the number in a central database (called CNAM, stored in a LIDB) and sends the result to the phone. The master would do that lookup, from your own list or a paid service.

Digital office phones, such as those made for one brand of phone system, use their own signaling and won’t work on this module.

## Compressing sound in the module

The controller could also compress its line, which is most useful when calls leave over a network. Real codecs were run on an emulated version of its processor, encoding and decoding together:

| Codec | Sound up to | Bit rate | Controller load | Memory |
| --- | --- | --- | --- | --- |
| **G.722** | 7 kHz | 64 kb/s | 11% | 1 KB |
| **LC3** | 20 kHz | 96 kb/s | 28% | 18 KB |
| **Opus** | 20 kHz | 64 kb/s | 25 to 50% | 64 KB, too big for this chip |

The load assumes 1.5 clock cycles per instruction, on top of echo removal.

## Sharing one high-voltage supply

Modules can’t share an adjustable supply, because one may be ringing while another is talking. A shared version needs fixed 28, 48, 95 and 118 V supplies on extra pins. Each module would then drop its converter and pick a voltage with two high-voltage switches and three diodes.

This also makes the lamp safer. The 118 V would go straight to TIP through its own 60 kΩ and relay, never through the amplifiers. In simulation it stayed under 2 mA even with the main relay stuck closed. The costs are more pins, wider spacing, and one supply failure stopping every module that shares it.

### What a shared-supply board would change

A shared-supply module would be a board of its own. Both supplies feed the same point, the line amplifiers’ supply rail, so only the parts around it would change.

| Part of the board | Own supply | Shared supply |
| --- | --- | --- |
| **LM5155 converter, doubler and filter** | Fitted | Left off |
| **Three diodes and two high-voltage switches** | Left off | Fitted |
| **Five-pin high-voltage connector** | Left off | Fitted |
| **Second lamp relay** | Left off | Fitted |
| **Jumper on the 60 kΩ resistors** | To the TIP amplifier | To the 118 V pin, through the second relay |
| **Setup resistor** | Tells the firmware which build it is | Same |

**How the shared rail works:** 28 V is always connected through its diode. Turning on the 48 V or 95 V switch raises the rail, and the diodes block current from flowing back into the lower supplies. If the controller resets, both switches turn off and the rail falls to 28 V.

| High-voltage pin | Voltage | Most one module draws in normal use |
| --- | --- | --- |
| **H1** | Ground | Return for all four |
| **H2** | 28 V | 27 mA, talking |
| **H3** | 48 V | 3 mA, idle |
| **H4** | 95 V | About 20 mA, ringing three phones |
| **H5** | 118 V | 2 mA, lamp |

The main 14 pins would stay the same, so both boards would fit the same socket.

## Simulated performance

|  | This module | Ag1171 datasheet |
| --- | --- | --- |
| **Background noise** | 1 dBrnC | 5 typical, 18 maximum |
| **Distortion at +3 dBm** | 0.05% | 0.5% typical, 1% maximum |
| **Range of pitch** | 20 Hz to 20 kHz, within 1 dB | Specified for 300 to 3,400 Hz |
| **Ringing, one phone** | 50 V | About 60 V |
| **Ringing, three phones** | 43 V | More than 40 V |
| **Neon lamp current** | 0.3 to 0.6 mA | Can’t light one |

The simulation uses generic transistor models. It leaves out noise from the audio chip and the switching supply.

## Still unproven

- **Firmware:** the bus, sound path and echo filter all have to run without ever delaying the safety checks.
- **Single-line modes:** the speeds for CMD wire mode, USB and I2C are calculated, and none has been tried.
- **Bus timing:** the 7 ns allowances are estimates and depend on the layout.
- **High-voltage supply:** its feedback loop has calculated values that settle in a simple model, but need checking on the bench. The firmware has to raise the voltage gradually, over about 20 ms.
- **Line voltage accuracy:** 10 mV of error at an amplifier’s input moves the line by half a volt, so the controller has to trim both outputs using its own readings.
- **The board itself:** the layout has not been simulated or measured, so its heat and its noise in the audio are unknown.

## Sources

- [STM32G431 datasheet](https://www.st.com/resource/en/datasheet/stm32g431cb.pdf) and [reference manual](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf): audio port limits, timing and pins
- [LM5155](https://www.ti.com/lit/ds/symlink/lm5155.pdf), [TLV9062](https://www.ti.com/lit/ds/symlink/tlv9062.pdf), [LMV331](https://www.ti.com/lit/ds/symlink/lmv331.pdf), [MMBTA42](https://www.onsemi.com/download/data-sheet/pdf/mmbta42lt1-d.pdf) and [Ag1171](https://silvertel.com/images/datasheets/Ag1171-datasheet-Low-cost-ringing-SLIC-with-single-supply.pdf) datasheets
- [ITU-T K.50](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-K.50-201801-I!!PDF-E&type=items): the 2 mA limit
- Caller ID and message lights: [Cisco adapter manual](https://manualslib.com/manual/1003932/Cisco-Spa2102.html?page=154), [message-waiting indicators](https://en.wikipedia.org/wiki/Message-waiting_indicator), [name lookup](https://en.wikipedia.org/wiki/Calling_Name_Presentation) and [ADSI](https://en.wikipedia.org/wiki/Analog_Display_Services_Interface)

The TLP172GM, P6SMB130A and neon strike figures came from search results, not the original documents.
