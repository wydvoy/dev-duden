# Buses & Debug

### UART (universal asynchronous receiver-transmitter)
**Meaning:** An asynchronous serial peripheral driving TX/RX lines with agreed baud rate, framing and no shared clock. Both ends must agree on settings or received bytes become garbage.
**Usage:** "The UART prints garbage because the board is at 115200 and the terminal is at 9600."
**Related:** baud rate, framing, RS-232
**Plain:** A chip part that sends and receives data one bit at a time over two wires, with no shared timing signal. Both ends must agree on speed and format or bytes arrive garbled.
**Simple:** Two friends tap messages on a wall with no shared clock; if one taps faster than the other expects, the words come out scrambled.

### Baud rate
**Meaning:** The symbol rate of an asynchronous serial link, setting one bit period for common UART framing. Clock tolerance and divider rounding limit achievable accuracy.
**Usage:** "The high baud rate failed because the peripheral clock divider error exceeded the receiver tolerance."
**Related:** UART, oversampling, bit time
**Plain:** How many signal changes per second a serial link sends, which in common setups sets how long each bit lasts. Imperfect clocks and rounding limit how exactly it can be hit.
**Simple:** Two people agree to clap once per second; if one claps a little fast, their messages drift apart.

### Framing (start/stop bits, parity)
**Meaning:** The bit-level envelope around serial data: start bit, data bits, optional parity and stop bits. A mismatch looks like noise rather than a clean error.
**Usage:** "The sensor expects eight data bits, no parity and one stop bit, so change the UART framing."
**Related:** UART, parity, baud rate
**Plain:** The wrapper around each piece of serial data: a start bit, the data bits, an optional parity (error-check) bit and stop bits. A mismatch looks like noise, not a clear error.
**Simple:** Every letter starts with Dear and ends with Love. A reader expecting Hi and Bye sees what looks like nonsense.

### RS-232
**Meaning:** A single-ended point-to-point serial electrical standard using voltage levels that differ from bare logic UART signals. A transceiver is needed between MCU pins and the connector.
**Usage:** "Do not wire the logic UART straight to RS-232; the levels and polarity differ."
**Related:** UART, transceiver, level shifting
**Plain:** A standard for connecting two devices one-to-one over serial wires, using different voltages than a chip's own pins. A converter chip must sit between those pins and the connector.
**Simple:** A European plug won't fit an American socket; you need an adapter between them, or the device gets the wrong power.

### RS-485
**Meaning:** A differential half- or full-duplex multidrop serial physical layer suited to long industrial runs. Node addressing and collision control belong to higher layers.
**Usage:** "The RS-485 bus reaches the far cabinet, but we still need termination and a driver-enable pin."
**Related:** Modbus RTU, termination, differential signaling
**Plain:** A wiring standard where each signal travels as the difference between two wires, letting many devices share one long cable in factories. Who talks when, and addressing, are left to higher-level rules.
**Simple:** Many machines along a long factory hallway share one intercom line, and a separate rulebook decides whose turn it is to talk.

### TTL serial (logic-level UART)
**Meaning:** UART at logic supply levels without an RS-232 or RS-485 transceiver. It is not directly safe to connect to inverted or higher-voltage interfaces.
**Usage:** "This header is 3.3 V TTL serial, so a classic RS-232 cable needs conversion."
**Related:** UART, level shifting, RS-232
**Plain:** Serial data sent at a chip's own low voltage, without a converter chip. Connecting it directly to higher-voltage or flipped-signal ports is not safe.
**Simple:** A small toy runs on batteries. Plugging it straight into a wall socket, which pushes far stronger power, would damage it.

### Flow control (RTS/CTS)
**Meaning:** Hardware handshaking lines that pause a transmitter when the receiver cannot accept more bytes. Without it, received data can be lost during processing stalls.
**Usage:** "Enable RTS/CTS because the modem overruns the UART whenever flash erase blocks the reader."
**Related:** UART, overrun, XON/XOFF
**Plain:** Extra wires let a receiver tell the sender to pause when it can't take more data. Without them, data can be lost when the receiver gets briefly busy.
**Simple:** A cashier flips a wait sign when the bagging area fills, and the customer stops placing groceries until it flips back.

### XON/XOFF (software flow control)
**Meaning:** In-band control characters used to pause and resume a serial stream. Binary payloads must escape or tolerate the reserved codes.
**Usage:** "Disable XON/XOFF on the binary link; a data byte stopped transmission as if it were a pause command."
**Related:** flow control, UART, escape sequence
**Plain:** Special characters sent inside the data stream itself to pause and resume sending. Data that isn't plain text must avoid or escape those reserved codes.
**Simple:** Saying stop and go aloud during dictation works until the story itself contains the word stop, and the writer pauses by mistake.

### Overrun
**Meaning:** Loss of received serial data because new bytes arrive before old ones are consumed. It points to latency or buffering problems rather than bad cabling alone.
**Usage:** "The UART overrun counter rises during logging, so the consumer is too slow."
**Related:** flow control, DMA, ring buffer
**Plain:** Received serial data is lost because new bytes arrive before the old ones were picked up. It usually points to slow handling or too little storage space, not just bad cables.
**Simple:** Letters pour into a tiny mailbox faster than you collect them, so new ones push old ones onto the ground.

### Break condition
**Meaning:** Holding an asynchronous line in the active state longer than a full frame, used for reset or attention signaling. Receivers often expose it as a special event.
**Usage:** "Hold the line low for the break condition so the bootloader enters recovery."
**Related:** UART, framing, recovery mode
**Plain:** Holding a serial line in its active state longer than one full character takes, used to signal a reset or get attention. Receivers often report it as a special event.
**Simple:** Instead of tapping short beeps, you hold the buzzer down long, and everyone knows that means stop and listen.

### SPI (serial peripheral interface)
**Meaning:** A synchronous full-duplex master-peripheral bus using clock, data lines and per-device chip selects. It is fast and simple but has no universal higher-level protocol.
**Usage:** "The flash sits on SPI, so check the mode and chip-select timing before suspecting the driver."
**Related:** chip select, SPI mode, full duplex
**Plain:** A fast, simple connection where a main chip drives a shared clock, sends and receives at once, and picks each device with its own select wire. It has no standard higher-level rules.
**Simple:** A teacher taps one student's shoulder to pick them, then both pass notes back and forth in time with the teacher's steady clapping.

### SPI mode (CPOL/CPHA)
**Meaning:** The clock polarity and sampling-phase combination a peripheral expects. A wrong mode can yield plausible but shifted data.
**Usage:** "The ADC reads shifted samples because we selected the wrong SPI mode."
**Related:** SPI, setup time, timing diagram
**Plain:** The combination of the clock's resting level and which clock edge a device reads data on. Using the wrong mode can produce believable but shifted data.
**Simple:** You start reading a message one letter late and get words that look real but are all slightly wrong.

### Chip select (CS, NSS)
**Meaning:** The per-device select line that frames an SPI transaction and often resets the peripheral's shift state. Sharing one select across devices silently merges their traffic.
**Usage:** "Keep chip select asserted for the whole multi-byte transfer or the sensor restarts its command."
**Related:** SPI, transaction, daisy chain
**Plain:** Each device on a shared SPI bus (a simple chip-to-chip wiring) gets its own select wire. Activating it marks the start and end of a conversation; devices sharing one select wire get their messages mixed up.
**Simple:** A teacher taps one student's shoulder before speaking. If two students share one tap, both answer at once and the words get jumbled.

### Full duplex
**Meaning:** Simultaneous independent transfer in both directions, as on SPI where every transmitted clock also receives a bit. Read operations still often require dummy transmitted bytes.
**Usage:** "SPI is full duplex, so discard the bytes shifted in while sending the command."
**Related:** half duplex, SPI, dummy cycles
**Plain:** Data travels both ways at the same moment, each direction independent. On SPI every bit sent also brings a bit back, so reading often means sending filler bytes.
**Simple:** Two people on a phone call can talk and listen at the same time, without waiting for each other.

### Half duplex
**Meaning:** A link where both directions share capacity and cannot transmit independently at the same instant. Transmitter turnaround becomes part of the protocol.
**Usage:** "The RS-485 link is half duplex, so wait for the last stop bit before releasing driver enable."
**Related:** full duplex, RS-485, turnaround
**Plain:** Both directions share one link, so only one side can send at a time. Switching who sends becomes part of the agreed rules.
**Simple:** On a walkie-talkie you press to talk, then let go and say "over" so the other person can answer.

### Daisy chain
**Meaning:** Chaining devices so data shifts through one into the next, common for SPI converters and JTAG scans. Total chain length affects update timing and debug topology.
**Usage:** "The last DAC in the daisy chain needs the most clocks before the latch pulse."
**Related:** SPI, JTAG scan chain, chip select
**Plain:** Devices are linked in a line so data passes through one and into the next. The longer the line, the longer each update takes to reach the end.
**Simple:** A bucket brigade passes water hand to hand; the last person in line waits longest for their bucket.

### I2C (inter-integrated circuit)
**Meaning:** A two-wire open-drain synchronous bus with addressing, acknowledgment and multi-device sharing. Pull-ups and bus capacitance set rise time and therefore usable speed.
**Usage:** "The I2C scan finds nothing until the SDA pull-ups are populated."
**Related:** SDA/SCL, pull-up, ACK/NACK
**Plain:** A two-wire connection that lets many chips share the same wires, each with its own address and a reply confirming receipt. Resistors and wire length limit how fast signals rise, which limits speed.
**Simple:** A classroom where the teacher calls a name, that student says "here," and everyone shares one blackboard.

### SDA/SCL
**Meaning:** I2C's data and clock lines, released high and pulled low by any participant. Their wired-AND nature enables arbitration and clock stretching.
**Usage:** "SCL is stuck low because a peripheral is holding the bus through clock stretching."
**Related:** open drain, clock stretching, I2C
**Plain:** The two I2C wires: SDA carries data and SCL carries the timing beat. Each wire rests high and any device can pull it low, which lets devices take turns and pause the beat.
**Simple:** Two shared ropes rest loose; anyone can yank one down, and while it's held down, nobody can lift it.

### ACK/NACK
**Meaning:** The addressed receiver's acknowledgment bit or lack of it, indicating whether a byte was accepted. A NACK often means wrong address, busy device or lost power.
**Usage:** "Every transaction NACKs, so verify the seven-bit address before changing timing."
**Related:** I2C, addressing, bus recovery
**Plain:** After each byte, the receiving device answers with one bit saying it accepted the byte (ACK) or not (NACK). A NACK often means a wrong address, a busy device or no power.
**Simple:** You call out a friend's name in a room. "Yep!" means they heard; silence means wrong name, they're busy, or they left.

### Clock stretching
**Meaning:** A peripheral holding SCL low to pause the master until it is ready. Masters without support can misread or corrupt the transaction.
**Usage:** "The driver must tolerate clock stretching because the sensor is slow after conversion."
**Related:** SDA/SCL, I2C, timeout
**Plain:** A slower device holds the I2C timing wire low to pause the controlling chip until it's ready. Controllers that don't support this pause can misread or garble the exchange.
**Simple:** A student raises a hand saying "wait, still writing," and the teacher pauses the dictation until the hand drops.

### Bus arbitration (multi-master)
**Meaning:** Resolving simultaneous transmitters on I2C by wired-AND behavior without corrupting the winning transfer. Losing masters must back off cleanly.
**Usage:** "The multi-master arbitration works, but the retry logic treats loss as a fatal error."
**Related:** I2C, CAN arbitration, open drain
**Plain:** When two controllers start sending on I2C at once, the shared wires decide a winner bit by bit without damaging its message. The loser must stop and retry cleanly.
**Simple:** Two people start talking at once; the one who notices the other's louder voice stops politely and tries again afterward.

### Bus recovery (nine-clock unlock)
**Meaning:** Clocking a stuck I2C bus until a peripheral releases SDA, often followed by a generated stop condition. It recovers interrupted transactions without a full reset.
**Usage:** "On boot, toggle SCL for bus recovery before initializing the I2C driver."
**Related:** I2C, NACK, stuck bus
**Plain:** When an I2C device gets stuck holding the data wire after an interrupted exchange, the controller sends extra timing pulses until it lets go, then signals a clean stop—no full reset needed.
**Simple:** A jammed vending machine finishes its spin when you press the button a few more times, then works normally without unplugging.

### CAN (controller area network)
**Meaning:** A differential multi-master bus with message arbitration, error handling and automatic retransmission, built for noisy distributed control. Identifier priority and bus load need engineering.
**Usage:** "The high-priority CAN frame still waits behind a lower-priority frame already transmitting."
**Related:** CAN arbitration, CAN FD, error frames
**Plain:** A two-wire network where many controllers share messages, decide priority automatically, detect errors and resend failed messages. Built for noisy settings like vehicles; message priorities and traffic load need careful planning.
**Simple:** In a car, the brake, engine and door computers all chat on one shared wire, and urgent messages get through first.

### CAN arbitration
**Meaning:** Bitwise priority resolution where dominant identifier bits win without destroying the frame. Lower numeric identifiers generally win on classic CAN.
**Usage:** "The status frames lose arbitration too often because their identifiers are numerically high."
**Related:** CAN, dominant/recessive, bus load
**Plain:** When CAN devices transmit together, each compares its message ID bit by bit; the stronger bit wins and its message continues intact. On classic CAN, lower ID numbers usually win.
**Simple:** At a deli counter, whoever holds the lowest ticket number gets served first, and nobody's order gets ruined.

### CAN FD (flexible data-rate)
**Meaning:** A CAN extension allowing larger payloads and a faster data phase while retaining arbitration behavior. All nodes must tolerate the selected mode.
**Usage:** "CAN FD shortens the firmware download, but the old nodes must stay quiet during it."
**Related:** CAN, bit rate switch, payload
**Plain:** An upgrade to CAN that allows longer messages and a faster data section while keeping the same priority rules. Every device on the network must handle this mode.
**Simple:** A road adds a fast lane for big trucks, but every older car on it must know to stay out of the way.

### Dominant/recessive bits
**Meaning:** Bus states where a dominant driven level overrides a recessive one, enabling nondestructive arbitration and ACK behavior. Physical transceivers implement the wiring logic.
**Usage:** "A stuck dominant line prevents every other node from winning arbitration."
**Related:** CAN arbitration, open drain, transceiver
**Plain:** Two wire states on a shared bus: a dominant (actively driven) level always overrides a recessive (resting) one. This lets devices decide priority and acknowledge without destroying messages.
**Simple:** In a room, one shout beats any number of whispers, so everyone instantly knows someone is shouting.

### CAN error states (active/passive/bus-off)
**Meaning:** Fault confinement states based on transmit and receive error counters, ending in bus-off when a node is too disruptive. Recovery policy must be deliberate.
**Usage:** "The node goes bus-off after a harness fault and never rejoins because recovery is disabled."
**Related:** CAN, error counter, fault confinement
**Plain:** Each CAN device counts its errors and moves through stages: normal, restricted, then cut off from the network if it disrupts too much. When it may rejoin must be decided on purpose.
**Simple:** A player gets a warning for fouls, then is limited to a quiet role, then sent off entirely, and returns only if the coach allows.

### 120-ohm termination
**Meaning:** End-of-line resistors matching a differential bus's characteristic impedance to limit reflections. They belong at the physical ends, not at every node.
**Usage:** "Two 120-ohm terminators measure about 60 ohms across the unpowered CAN pair."
**Related:** RS-485, CAN, signal integrity
**Plain:** Resistors placed at both physical ends of a two-wire bus match its electrical character so signals don't bounce back. They go only at the two ends, not at every device.
**Simple:** Foam pads at both ends of a long hallway stop echoes; you don't put them by every door.

### USB device/host/OTG
**Meaning:** Roles in USB where a host schedules transfers and a device responds; dual-role ports can switch with the right negotiation. A peripheral-only controller cannot arbitrarily act as a host.
**Usage:** "The port works in device mode, but host mode needs VBUS power and role support."
**Related:** USB descriptor, enumeration, OTG
**Plain:** USB has roles: a host decides when transfers happen and a device answers. Some ports can switch roles after negotiating; a device-only controller can't simply become a host.
**Simple:** A phone charges from a laptop as the follower, but with the right adapter it can lead and read a thumb drive.

### USB enumeration
**Meaning:** The host process that resets, addresses, reads descriptors and configures a device before class traffic works. Failures often show only as repeated connects and disconnects.
**Usage:** "Enumeration stops at the configuration request, so check the descriptor lengths."
**Related:** USB descriptor, endpoint, CDC
**Plain:** When a device is plugged in, the computer resets it, gives it an address, reads its self-description and sets it up before normal use. Failures often look like endless connect-disconnect loops.
**Simple:** A new guest arrives; the host takes their coat, gives a name tag, asks what they do, then seats them.

### USB descriptor
**Meaning:** Structured device, configuration, interface, endpoint and string data describing capabilities to the host. Declared sizes and endpoint limits must match the implementation.
**Usage:** "The host rejects the device because the descriptor total length disagrees with the bytes sent."
**Related:** enumeration, endpoint, VID/PID
**Plain:** Structured data a USB device sends to describe itself: what it is, its settings, connection points and name. The sizes it claims must match what it actually sends.
**Simple:** A shipping label says "3 boxes," but only 2 arrive, so the warehouse rejects the whole delivery.

### Endpoint
**Meaning:** An addressable USB transfer channel with direction, type and packet-size limits. Protocol drivers depend on the expected control, bulk or interrupt endpoints.
**Usage:** "The bulk IN endpoint NAKs forever because the firmware never re-arms its buffer."
**Related:** USB enumeration, transfer type, CDC
**Plain:** A numbered USB channel with a fixed direction, transfer style and size limit. Drivers expect specific kinds of channels to be present.
**Simple:** An apartment building has labeled mail slots: one only for incoming letters, one only for outgoing parcels, each a set size.

### USB CDC (communications device class)
**Meaning:** A standard USB class exposing serial-like ports, often with control-line and line-coding requests. The virtual COM port says little about actual throughput guarantees.
**Usage:** "Use USB CDC for the debug console so no custom host driver is needed."
**Related:** endpoint, UART, descriptor
**Plain:** A standard USB type that makes a device appear as a serial port (a simple text line) on the computer, so no custom driver is needed. Appearing as a port says little about real speed.
**Simple:** Plug a gadget in and it simply shows up as a chat window you can type into, no setup needed.

### HID (human interface device)
**Meaning:** A USB class exchanging report-structured input and output, suitable for controls and small vendor-specific channels. Report descriptors define what each field means.
**Usage:** "A HID report channel avoids admin-only driver signing headaches on the host."
**Related:** USB descriptor, report descriptor, endpoint
**Plain:** A USB type that exchanges data in fixed-format reports, used for keyboards, controllers and small custom channels. A report description defines what each field means.
**Simple:** A game controller sends little forms: "button A pressed, stick tilted left," and the computer knows exactly which box means what.

### VID/PID (vendor/product ID)
**Meaning:** Identifiers hosts use to match devices and choose drivers or apply quirks. Development IDs should not collide with unrelated production devices.
**Usage:** "The host binds the wrong driver because the VID/PID pair is shared with another board."
**Related:** USB descriptor, enumeration, driver binding
**Plain:** Two numbers a USB device reports so the computer can identify it and pick the right driver. Test boards should not reuse numbers that belong to other products.
**Simple:** Two different toys share the same barcode, so the store's scanner rings up the wrong price.

### JTAG (Joint Test Action Group)
**Meaning:** A boundary-scan and debug interface using a TAP state machine and instruction/data registers. It can chain multiple devices on shared signals.
**Usage:** "The debugger sees the wrong core because the JTAG chain order is misconfigured."
**Related:** TAP, scan chain, SWD
**Plain:** A standard testing and debugging connection that steps a small control sequence to read and write a chip's internal registers. Several chips can be linked on the same wires.
**Simple:** A mechanic plugs one cable into a car and can check every part, even several engines connected in a row.

### TAP (test access port)
**Meaning:** The JTAG state machine and pins controlling instruction and data scan operations. Debug and boundary-scan commands pass through it.
**Usage:** "Reset the TAP before connecting; the target was left in a shifted state."
**Related:** JTAG, scan chain, debug probe
**Plain:** The pins and small control sequence inside a JTAG chip that direct which instructions and data are being shifted in and out. Debug and test commands all pass through it.
**Simple:** A ticket gate with set steps—insert, check, open—and every passenger must go through it in order.

### Scan chain
**Meaning:** The ordered set of devices whose JTAG data registers are shifted through one serial path. Tools need each device's instruction-register length to address it.
**Usage:** "The scan chain configuration is missing the second device's IR length."
**Related:** JTAG, TAP, boundary scan
**Plain:** The ordered line of devices whose JTAG data passes through one shared serial path. Tools must know each device's instruction size to talk to the right one.
**Simple:** Kids in a line pass notes; to reach the third kid, you must know how many notes each earlier kid holds.

### SWD (serial wire debug)
**Meaning:** ARM's two-wire debug alternative to full JTAG, carrying debug access over clock and bidirectional data. It reduces pin count while retaining on-chip debug access.
**Usage:** "Use SWD on this board; the full JTAG pins are consumed by the display."
**Related:** JTAG, SWO, debug probe
**Plain:** ARM's two-wire debugging connection: one timing wire and one data wire that goes both ways. It uses fewer pins than full JTAG but keeps on-chip debug access.
**Simple:** Instead of a thick cable bundle, a mechanic uses a slim two-wire plug that still reaches all the same checks.

### SWO (serial wire output)
**Meaning:** A trace output pin used for asynchronous debug messages and instrumentation alongside SWD. It shares bandwidth limitations and needs clock configuration.
**Usage:** "The printf traces vanish when SWO is configured for the wrong core clock."
**Related:** SWD, ITM, trace
**Plain:** A pin that streams debug messages and measurements out of the chip alongside SWD. Its speed is limited, and it must be set to match the chip's timing.
**Simple:** A radio broadcasting messages that only come through clearly if your dial is tuned to exactly the right station.

### ITM (instrumentation trace macrocell)
**Meaning:** A debug block allowing software stimulus writes that appear on the trace stream. It gives low-overhead instrumentation without a UART driver.
**Usage:** "Send the event IDs through ITM instead of formatting strings in the ISR."
**Related:** SWO, trace, instrumentation
**Plain:** A debug block inside the chip: software writes small values to it and they appear on the debug stream. This logs events cheaply without setting up a serial port.
**Simple:** Instead of writing a full diary entry, you drop a numbered token in a jar each time something happens.

### DAP (debug access port)
**Meaning:** The on-chip access point connecting an external probe to debug and memory resources. Secure states and power domains can restrict what it may reach.
**Usage:** "The DAP is alive, but the secure firmware has locked the application debug path."
**Related:** SWD, debug authentication, memory access
**Plain:** The on-chip entry point that connects an external debugging tool to the chip's debug features and memory. Security settings and power states can limit what it reaches.
**Simple:** A building's front desk lets visitors in, but some floors stay locked unless security allows it.

### Debug probe (debugger hardware)
**Meaning:** The adapter between host tools and target debug signals, also often supplying power sensing and a serial port. Voltage reference and ground wiring still matter.
**Usage:** "The probe connects only after the target reference voltage is wired to its sense pin."
**Related:** JTAG, SWD, target voltage
**Plain:** An adapter between the computer's debugging software and the target board's debug pins, often also sensing voltage and offering a serial port. Correct voltage and ground wiring still matter.
**Simple:** A translator who stands between you and a visitor, but only works once both people are standing on the same floor.

### Halt on reset
**Meaning:** Stopping the core during reset connection before application code can reconfigure pins or enter sleep. It is essential when firmware disables its own debug port.
**Usage:** "Connect under reset because the firmware remaps the SWD pins after 100 milliseconds."
**Related:** debug probe, reset, low power
**Plain:** The debugger stops the chip's processor right as it restarts, before the program can change pins or go to sleep. Essential when the program turns off its own debug connection.
**Simple:** Catching a kid at the front door before they run off, because once outside they lock the gate behind them.

### Breakpoint (hardware/software)
**Meaning:** A debug stop at an address, implemented in limited comparators or by patching code memory. Flash-resident code cannot rely on unlimited software-patch breakpoints.
**Usage:** "We ran out of hardware breakpoints because every conditional stop used another comparator."
**Related:** watchpoint, debug probe, flash patching
**Plain:** A spot in the code where the debugger stops the program. Hardware breakpoints use a few built-in comparators; software ones patch the code, which is hard in flash memory, so they're limited.
**Simple:** Sticky notes in a book saying "stop reading here"—but you only have a few notes, and some pages can't be written on.

### Watchpoint
**Meaning:** A debug trigger on data accesses rather than instruction fetch, using limited hardware comparators. It is the right tool for finding who corrupts a variable.
**Usage:** "Set a write watchpoint on the state variable; breakpoints on functions found nothing."
**Related:** breakpoint, DWT, data corruption
**Plain:** A debug trigger that stops the program when certain data is read or written, not when certain code runs. Ideal for finding what changes a variable unexpectedly.
**Simple:** A motion camera on the cookie jar catches exactly who takes a cookie, instead of watching every doorway.

### Core dump / postmortem debug
**Meaning:** Captured CPU and memory state used to diagnose a failure after it happened. It needs matching symbols and enough saved context to be useful.
**Usage:** "The field core dump is useless without the exact ELF from that firmware build."
**Related:** ELF, fault registers, crash log
**Plain:** A saved snapshot of the processor's state and memory, used to figure out a crash after it happened. It only helps with the exact matching program build and enough saved detail.
**Simple:** A plane's black box records the last moments, but you need the right decoder for that model to read it.

### Logic analyzer
**Meaning:** A multi-channel digital capture tool sampling logic states and decoding protocols. It shows line activity, not analog margins or rise-time quality.
**Usage:** "The logic analyzer proves the bytes left the MCU, so the fault is downstream."
**Related:** protocol decode, oscilloscope, timing
**Plain:** A tool that records many digital wires at once as on/off states and can decode them into messages. It shows activity, not the true voltage shape of signals.
**Simple:** A scoreboard that shows which lights were on or off each second, but not how bright or dim they were.

### Protocol decode
**Meaning:** Turning captured transitions into bus frames, addresses and values using a chosen decoder and thresholds. Decoded success does not prove electrical compliance.
**Usage:** "The protocol decode looks clean even though the scope shows the edges violate setup time."
**Related:** logic analyzer, timing diagram, signal integrity
**Plain:** Software turns recorded wire changes into readable messages, addresses and values using a chosen decoder and thresholds. Clean decoded results don't prove the electrical signals are within spec.
**Simple:** A transcript of a phone call looks perfect, even though the line crackled so badly that words nearly dropped.

### Oscilloscope
**Meaning:** An instrument displaying voltage against time to inspect analog shape, timing, noise and transients. Probe loading and grounding are part of the measurement.
**Usage:** "Put the scope on the reset line; the logic analyzer missed the brownout glitch."
**Related:** probe, bandwidth, eye diagram
**Plain:** An instrument that draws voltage over time, showing signal shape, timing, noise and brief spikes. How the probe is attached and grounded affects what it shows.
**Simple:** A heart monitor drawing a wavy line, showing every tiny blip, not just whether the heart beat.

### Bandwidth and sample rate
**Meaning:** Analog bandwidth limits visible edge fidelity, while sample rate limits time resolution and aliasing behavior. Fast logic can look deceptively slow or clean with inadequate settings.
**Usage:** "The scope bandwidth is too low to judge the ringing on that clock edge."
**Related:** oscilloscope, rise time, aliasing
**Plain:** Bandwidth limits how faithfully a measuring tool shows fast edges; sample rate limits how finely it slices time and whether it shows false slow patterns. Bad settings make fast signals look slow or clean.
**Simple:** A slow camera filming a spinning wheel makes it look still or turning backward, and blurs every sharp moment.

### Probe compensation
**Meaning:** Adjusting an oscilloscope probe's capacitance match so a square-wave reference displays flat edges. An uncompensated probe distorts the signal being judged.
**Usage:** "Compensate the probe before blaming the driver for the rounded clock."
**Related:** oscilloscope, ground lead, signal integrity
**Plain:** Adjusting an oscilloscope probe so a reference square wave shows flat, sharp edges. An unadjusted probe distorts the very signal you're judging.
**Simple:** Before reading a scale, you tap it to zero; otherwise every weighing is off a little.

### Ground lead inductance
**Meaning:** The loop inductance of scope probe grounding that creates apparent ringing and noise on fast edges. Short ground springs often give a truer picture.
**Usage:** "That overshoot mostly disappeared when the long ground lead was replaced with a spring tip."
**Related:** oscilloscope, signal integrity, probe compensation
**Plain:** A long ground wire on a scope probe forms a loop that adds fake ringing and noise to fast signals. A short ground spring usually shows a truer picture.
**Simple:** A long, wobbly camera stick makes the photo shake, while holding the camera close gives a steady shot.

### Eye diagram
**Meaning:** Overlaid signal unit intervals used to judge timing and voltage margin of a serial link. Closure points to jitter, noise or channel loss.
**Usage:** "The eye closes at the far connector, so check the channel before changing firmware retries."
**Related:** signal integrity, jitter, oscilloscope
**Plain:** Many slices of a fast data signal overlaid on one screen, forming an eye shape that shows timing and voltage room. A closing eye points to timing wobble, noise or losses.
**Simple:** Stack hundreds of jump-rope swings on one photo; a wide clear gap means safe jumping, a narrow gap means trips.

### In-circuit emulator (ICE)
**Meaning:** Debug hardware that substitutes or deeply controls a processor to expose execution and state, historically beyond simple halt-and-step probes. The term is also used loosely for advanced debug setups.
**Usage:** "The old target needs an ICE because its package hides the normal debug pins."
**Related:** debug probe, trace, JTAG
**Plain:** Debug hardware that replaces or deeply controls a processor to reveal what it's doing, beyond simple stop-and-step tools. The name is also used loosely for advanced debug setups.
**Simple:** Swapping a robot's brain for a see-through one so you can watch every thought as it happens.

### Trace (instruction trace)
**Meaning:** A record of execution flow captured from on-chip trace hardware, sparing manual reconstruction from logs. Buffer limits and bandwidth determine how much history survives.
**Usage:** "Instruction trace shows the fault came from an unexpected interrupt return, not the last log line."
**Related:** ITM, ETM, postmortem debug
**Plain:** On-chip hardware records the path the program actually took, so you don't have to piece it together from logs. Buffer size and speed limit how much history is kept.
**Simple:** A GPS track shows every street a car drove, not just the last stop it reported.

### Chip-off reading
**Meaning:** Removing a memory package and reading it in a programmer or reader to recover contents independent of the board firmware. It can defeat software lockout but risks part damage.
**Usage:** "The debug port is locked, so chip-off reading is the only way to recover the calibration sector."
**Related:** NAND, eMMC, firmware extraction
**Plain:** Removing a memory chip from a board and reading it with a separate reader to recover its contents, bypassing the board's software lock. It risks damaging the chip.
**Simple:** When a diary's lock won't open, you carefully cut the pages out to read them, risking tearing them.

### NAND vs NOR flash
**Meaning:** NOR offers convenient random read and execute-in-place behavior, while NAND trades denser storage for page access and more involved bad-block management. Their drivers and filesystems differ accordingly.
**Usage:** "Do not treat the NAND like NOR; you need bad-block handling and page-based writes."
**Related:** chip-off reading, wear leveling, XIP
**Plain:** Two kinds of flash memory. NOR allows easy reading of any spot and running code directly; NAND stores more in less space but works in pages and needs handling of bad blocks.
**Simple:** NOR is a notebook you can flip to any line; NAND is a bigger binder where you swap whole pages and skip torn ones.

### eMMC
**Meaning:** Managed NAND storage exposing block-style access through a standard interface and internal controller. Raw flash concerns still surface through health and partitioning features.
**Usage:** "The eMMC is removable in-circuit only if the boot pins and bus are isolated properly."
**Related:** NAND, chip-off reading, partition
**Plain:** Flash storage with a built-in controller that presents simple block access through a standard connection. Underlying flash issues still show up through health and partition features.
**Simple:** A storage locker with an attendant: you ask for box 12, and the attendant handles which shelf, and reports worn shelves.

### Bus pirate / universal bus tool
**Meaning:** A general-purpose interface tool for speaking and inspecting low-speed buses during bring-up and reverse engineering. It complements, but does not replace, electrical measurement.
**Usage:** "Use the bus tool to reproduce the sensor command before debugging the production driver."
**Related:** I2C, SPI, logic analyzer
**Plain:** A general-purpose gadget for talking to and listening on slow chip-to-chip connections while testing new boards. It doesn't replace measuring the actual electrical signals.
**Simple:** A pocket translator lets you chat with a new device, but it can't tell you if the device's voice is hoarse.

### Loopback test
**Meaning:** Routing output back to input to isolate link and driver behavior from the remote device. Passing loopback does not prove the external phy or cabling.
**Usage:** "Internal loopback passes, so the UART driver is fine and the transceiver is suspect."
**Related:** UART, self test, transceiver
**Plain:** Sending output straight back into the input to check the connection and its software without the remote device. Passing doesn't prove the external hardware or cables work.
**Simple:** You mail a letter to yourself; it arrives, so the post office works—but your friend's mailbox might still be broken.

### bit banging
**Meaning:** Implementing a serial protocol in software by toggling and sampling GPIO pins with precise timing, instead of using a dedicated peripheral. It is flexible but uses CPU time and is sensitive to interrupts.
**Usage:** "We ran out of hardware UARTs, so the debug port is bit-banged at 9600 baud."
**Related:** GPIO (general-purpose input/output), UART (universal asynchronous receiver-transmitter), SPI (serial peripheral interface), Interrupt latency
**Plain:** Sending data by switching a pin on and off directly in software, instead of using a built-in part made for that job.
**Simple:** Like sending Morse code by flicking a light switch by hand instead of using a signal lamp.

### I2S (inter-IC sound)
**Meaning:** A synchronous serial bus for digital audio between chips, using a bit clock, a word select (left/right) line and data, often with a master clock. It connects MCUs and SoCs to audio codecs, DACs and digital microphones.
**Usage:** "The audio is pitched down because the I2S bit clock is set for 44.1 kHz while the codec expects 48 kHz."
**Related:** SPI (serial peripheral interface), DMA (direct memory access), ADC (analog-to-digital converter)
**Plain:** A wiring standard chips use to pass digital sound to each other, such as from a processor to a speaker chip.
**Simple:** Like a dedicated audio cable inside a device, just between chips instead of between boxes.

### QSPI / OSPI flash (quad/octal SPI)
**Meaning:** SPI variants that use four or eight data lines, often double data rate, to read external flash much faster than single-line SPI. Many MCUs memory-map it so code can execute directly from the flash.
**Usage:** "Put the graphics assets in QSPI flash and map them into the address space."
**Related:** SPI (serial peripheral interface), XIP (execute in place), flash memory (sector, page, erase)
**Plain:** A faster way for a chip to read an external memory chip, by sending data over four or eight wires at once instead of one.
**Simple:** Like a four-lane road instead of a single lane between two towns.

### 1-Wire
**Meaning:** A low-speed bus that carries data, and optionally power, over a single line plus ground, with each device addressed by a unique 64-bit ID. Common for temperature sensors and identification chips.
**Usage:** "All six temperature probes share one 1-Wire pin; we tell them apart by their ROM IDs."
**Related:** I2C (inter-integrated circuit), Pull-up resistor, bit banging
**Plain:** A way to connect several small sensors to a chip using just one data wire, each sensor having its own unique ID.
**Simple:** Like a party line telephone where each house has its own ring code.

### CRC-16 / CRC-32 (CRC parameters)
**Meaning:** Concrete CRC variants defined by width, polynomial, initial value, bit reflection and final XOR, such as CRC-16/MODBUS or CRC-32/ISO-HDLC. Both ends must match all parameters, and many MCUs compute them in hardware.
**Usage:** "Our CRC doesn't match the device's; it's CRC-16/MODBUS, not CCITT, so polynomial, init value and reflection all differ."
**Related:** CRC (cyclic redundancy check), parity bit, checksum (protocol checksum)
**Plain:** Specific recipes for calculating a short check number from data, so the receiver can spot corruption. Both sides must use the identical recipe.
**Simple:** Like two people agreeing on exactly how to tally a shopping list; using different rules gives different totals.

### Ethernet MAC / PHY (MII, RMII)
**Meaning:** The MAC is the digital block handling Ethernet framing and addressing, often inside the MCU or SoC; the PHY is a separate chip handling the analog line signaling. They connect over interfaces such as MII, RMII or RGMII, with MDIO for configuration.
**Usage:** "Link comes up but no packets flow; check the RMII reference clock between the MAC and PHY."
**Related:** MAC address (hardware address), SoC (system on chip), SPI (serial peripheral interface)
**Plain:** Wired network connections are split into a digital part that packages data and a separate chip that turns it into electrical signals on the cable.
**Simple:** Like a writer who composes the letter and a postal worker who physically carries it.

### function generator (signal generator)
**Meaning:** A bench instrument producing test waveforms such as sine, square, triangle and pulses, with adjustable frequency, amplitude and offset. Arbitrary waveform generators can also play back custom signals.
**Usage:** "Feed a 1 kHz sine from the function generator into the ADC input and check the FFT."
**Related:** oscilloscope, ADC (analog-to-digital converter), bench power supply (current limit)
**Plain:** A lab device that produces electrical test signals of chosen shapes and speeds to check how a circuit responds.
**Simple:** Like a tuning fork you can set to any note to test whether an instrument responds correctly.

### LIN bus (Local Interconnect Network)
**Meaning:** A low-cost, single-wire automotive serial bus where one master node schedules all frames for a small cluster of slaves, typically up to 16 nodes in total, at up to 20 kbit/s. It handles simple, non-critical functions such as mirrors and seat controls, complementing CAN.
**Usage:** "The window switch is a LIN slave behind the door module, not directly on CAN."
**Related:** CAN bus (Controller Area Network), ECU (electronic control unit), UART (universal asynchronous receiver-transmitter)
**Plain:** A simple, cheap wiring system in cars for small jobs like moving mirrors or seats, with one controller in charge.
**Simple:** Like a teacher calling on each student in turn instead of everyone shouting at once.

### MIPI CSI / DSI
**Meaning:** High-speed serial interfaces from the MIPI Alliance: CSI-2 connects camera sensors and DSI connects displays to an application processor, typically over D-PHY or C-PHY lanes. Bring-up needs matching lane counts, clocks and device tree settings.
**Usage:** "The camera probes over I2C but no frames arrive, so the CSI lane config is wrong."
**Related:** display module (LCD, OLED, e-paper), I2C (inter-integrated circuit), Device Tree
**Plain:** Standard high-speed connections between a processor and its camera or screen, like the ones inside phones.
**Simple:** Like the thin ribbon cable inside a phone that carries the picture from the camera to the brain.

### parity bit
**Meaning:** An extra bit added so the number of ones in a word is even or odd, letting the receiver detect any single-bit error. It cannot correct errors or detect an even number of flipped bits.
**Usage:** "Set the UART to 8E1; the device expects even parity."
**Related:** CRC (cyclic redundancy check), UART (universal asynchronous receiver-transmitter), ECC (error-correcting code)
**Plain:** One extra bit added to data so the receiver can tell if a single bit got flipped on the way.
**Simple:** Like agreeing every group of coins must total an even number; an odd total means one coin got lost.

### printf retargeting (stdout redirection)
**Meaning:** Hooking the C library's low-level write function on bare-metal targets so printf output goes to a UART, SWO, semihosting or RTT channel. It provides debug logging where there is no console.
**Usage:** "Retarget printf to SWO so logging doesn't eat the only UART."
**Related:** SWO (serial wire output), UART (universal asynchronous receiver-transmitter), semihosting
**Plain:** Making a tiny device's print messages go out over a wire to a computer screen, since the device has no screen of its own.
**Simple:** Like rerouting a room's intercom to your phone so you hear announcements anywhere.

### SDIO / SD card interface
**Meaning:** The bus used to access SD memory cards in native multi-bit mode and SDIO peripherals such as Wi-Fi modules, with SPI mode as a slower fallback. Drivers handle card initialization, bus width and clock negotiation.
**Usage:** "Logging drops samples in SPI mode; switch the card to 4-bit SDIO."
**Related:** SPI (serial peripheral interface), DMA (direct memory access), file system (filesystem)
**Plain:** The connection a device uses to read memory cards or to talk to add-on chips like Wi-Fi in the same way.
**Simple:** Like the card slot in a camera, plus the same plug shape reused for other small add-ons.

### I2C address conflict (address scan, i2cdetect)
**Meaning:** Two devices on one I2C bus answering to the same 7-bit address, which leads to garbled reads. Fixes are an address pin or solder jumper, a second bus, or an I2C multiplexer; a bus scan shows which addresses respond.
**Usage:** "Both sensors sit at 0x68, so pull AD0 high on one of them."
**Related:** I2C, ACK/NACK, multiplexer, pinout
**Plain:** Two devices share the same number on a common line, so both answer at once.
**Simple:** Calling "Alex" in a room with two of them.

### I3C (Improved Inter-Integrated Circuit)
**Meaning:** A MIPI two-wire bus designed as the successor to I2C for sensors, with higher speed, dynamic addresses and in-band interrupts that save extra wires. Many I2C devices can share the bus, but clock stretching is not supported.
**Usage:** "With I3C the sensor signals over the bus itself, so we save four interrupt pins."
**Related:** I2C, SPI, SDA/SCL, Clock stretching
**Plain:** A newer, faster version of a common two-wire connection for sensors.
**Simple:** Upgrading a village road to two lanes while old tractors may still use it.

### SMBus / PMBus
**Meaning:** Two protocols built on I2C for system management. SMBus adds stricter timing, timeouts and packet checks; PMBus builds on it with standard commands for power converters, such as setting a voltage or reading current.
**Usage:** "Read the rail current over PMBus instead of soldering in a shunt."
**Related:** I2C, CRC-16 / CRC-32, DC-DC converter, battery fuel gauge
**Plain:** Stricter versions of a simple two-wire connection, used to monitor batteries and power supplies.
**Simple:** Radio talk with fixed phrases and "over": the same radio, but clearer rules.

### PDM microphone (pulse-density modulation)
**Meaning:** A digital MEMS microphone that outputs a fast one-bit stream whose density of ones follows the sound pressure. The microcontroller must filter and decimate it into normal PCM samples, often in a dedicated peripheral.
**Usage:** "Use the PDM peripheral, filtering the microphone in software eats half the CPU."
**Related:** I2S, MEMS sensor, oversampling, FIR / IIR filter
**Plain:** A tiny microphone that sends sound as a very fast stream of on and off signals.
**Simple:** Shading a drawing with dots: the denser the dots, the darker the area.

### CANopen / SAE J1939
**Meaning:** Higher-layer protocols on top of CAN. CANopen structures devices around an object dictionary and is common in automation and motor drives; J1939 uses 29-bit identifiers and standard parameter groups for trucks and heavy machinery.
**Usage:** "The drive speaks CANopen, so set the target velocity through its object dictionary."
**Related:** CAN, CAN arbitration, Servo Drive, DBC file
**Plain:** CAN only carries messages. These two standards define what the messages mean, for machines or for trucks.
**Simple:** The postal service delivers letters; an agreed form decides what goes in which box.

### DBC file (CAN database)
**Meaning:** A text file that describes the messages on a CAN network: identifiers, signal positions, scaling, units and senders. Tools use it to turn raw bytes into named values, and an outdated copy silently decodes them wrong.
**Usage:** "Load the right DBC and those bytes turn into wheel speeds."
**Related:** CAN, CAN FD, Protocol decode, Scaling / engineering units
**Plain:** A dictionary that says what the raw numbers on a vehicle's internal network mean.
**Simple:** The legend on a map, without which the symbols tell you nothing.

### UDS (Unified Diagnostic Services, ISO 14229)
**Meaning:** The standard request and response protocol workshop and factory tools use to talk to vehicle control units: read fault codes, read data, run tests and flash software. Sensitive services require a diagnostic session and security access.
**Usage:** "The ECU rejects the flash request because UDS security access wasn't granted."
**Related:** ECU, CAN, OBD-II, flashing
**Plain:** The common language that garage equipment uses to question a car's computers.
**Simple:** A doctor's standard checkup questions, asked in the same order at every practice.

### OBD-II (on-board diagnostics)
**Meaning:** The legally required diagnostic interface in modern cars, with a standard 16-pin connector for reading emission-related fault codes and live values. It covers a limited common set; deeper functions use UDS or maker-specific services.
**Usage:** "Plug an OBD-II reader in and see which trouble code is behind the engine light."
**Related:** UDS, ECU, CAN, Telemetry
**Plain:** A socket in most modern cars where a reader can be plugged in to see what is wrong.
**Simple:** The little hatch where the meter reader checks your electricity use.
