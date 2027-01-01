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

### bus (communication bus)
**Meaning:** A set of shared signal lines that several chips or devices use to exchange data, with rules for who may transmit and when. I2C, SPI, CAN and RS-485 are common examples in embedded work.
**Usage:** "Three sensors hang on the same bus, so one bad wire takes all of them down."
**Related:** I2C, SPI, CAN bus, bus contention
**Plain:** Wires that several electronic parts share to pass information to each other, taking turns.
**Simple:** Like one hallway connecting many rooms: everyone uses it, so you need manners about who walks when.

### serial communication
**Meaning:** Sending data one bit after another over a single line or a pair, instead of many bits side by side. On microcontrollers "serial" often means the UART link used for logging and talking to a PC.
**Usage:** "Print the sensor values over serial so we can see what the board reads."
**Related:** UART, baud rate, serial vs parallel interface, SPI
**Plain:** Passing information along a wire one tiny piece at a time, very quickly.
**Simple:** Like people going through a narrow door in single file: one after another, but the line moves fast.

### serial vs parallel interface
**Meaning:** A serial interface moves bits in sequence over few wires, while a parallel one sends several bits at once over many lines. Serial saves pins and routing, and parallel can reach high throughput at lower clock rates, as on some displays and memories.
**Usage:** "The parallel display is faster, but it eats twelve pins we don't have."
**Related:** SPI, parallel RGB interface (8080 display bus), serial communication, length matching (trace tuning)
**Plain:** The choice between sending information through a few wires in turn or through many wires side by side. Fewer wires are simpler.
**Simple:** One checkout lane needs one cashier. Eight lanes move more shoppers at once but take much more room.

### synchronous vs asynchronous communication
**Meaning:** Synchronous links such as SPI and I2C carry a clock line that tells the receiver when to read each bit. Asynchronous links such as UART have no clock, so both ends must agree on the speed and resynchronize at every start bit.
**Usage:** "UART is asynchronous, so a sloppy internal oscillator can corrupt bytes, while SPI wouldn't care."
**Related:** baud rate, UART, SPI, clock skew (sampling edge error)
**Plain:** Either one side sends a ticking signal so the other knows when to look, or both agree on a speed beforehand.
**Simple:** Rowers can follow a drummer's beat, or agree on a tempo before starting and each count for themselves.

### TX and RX (crossed wires)
**Meaning:** TX is a device's transmit pin and RX its receive pin. In a UART link one side's TX goes to the other's RX and back, with a shared ground, although some modules label pins from the host's point of view.
**Usage:** "No data at all? Swap TX and RX, it's the first thing to try."
**Related:** UART, serial communication, ground reference, level shifter
**Plain:** One pin talks and one listens. The talking pin of one device must connect to the listening pin of the other.
**Simple:** Two people on tin-can phones: your mouth cup leads to their ear cup, never mouth to mouth.

### master and slave (controller and target, peripheral)
**Meaning:** Roles on a bus: one side starts transfers and usually provides the clock, and the other responds when addressed or selected. Newer documents use controller and target or peripheral, but older datasheets and pin names still say master and slave.
**Usage:** "The microcontroller is the controller here, the sensor only answers when asked."
**Related:** I2C, SPI, chip select, I2C address (7-bit address)
**Plain:** One device leads the conversation and asks, and the other waits and answers.
**Simple:** A teacher calls on a student by name, and only that student replies while the others stay quiet.

### MOSI, MISO and SCK (SPI pins)
**Meaning:** The shared SPI lines: MOSI carries data from controller to peripheral, MISO carries it back and SCK is the clock. Each peripheral also needs a chip select line, and newer names such as COPI and CIPO or SDO and SDI appear too.
**Usage:** "Reads come back as all ones, so check that MISO is actually connected."
**Related:** SPI, chip select, master and slave (controller and target, peripheral), logic analyzer
**Plain:** Names for three wires: one sends data out, one brings data back and one keeps both sides in step.
**Simple:** Like a two-lane road with a traffic light: one lane goes out, one comes back, and the light sets the pace.

### I2C address (7-bit address)
**Meaning:** The number a controller sends first to pick one device on an I2C bus, usually 7 bits followed by a read or write bit. Some datasheets quote the shifted 8-bit form, which libraries such as Arduino Wire don't expect.
**Usage:** "The datasheet says 0xD0, but in the Wire library that's address 0x68."
**Related:** I2C, I2C multiplexer (TCA9548A), I2C scanner, ACK and NACK
**Plain:** A house number for each chip on a shared pair of wires, so a message reaches only the right one.
**Simple:** Two flats with the same door number confuse the mail carrier, just as two identical sensor addresses collide on the wires.

### I2C speed modes (100 kHz, 400 kHz)
**Meaning:** Standard mode clocks I2C at up to 100 kHz and fast mode at up to 400 kHz, with faster modes on some parts. Every device on the bus and the pull-ups and wiring must cope with the chosen rate.
**Usage:** "Drop back to 100 kHz and see if the errors stop with that long cable."
**Related:** pull-up strength (I2C pull-up value), clock stretching, rise time and fall time, I2C
**Plain:** The set speeds at which chips can chat over this two-wire link. Faster only works if all parts and wires can keep up.
**Simple:** When you read a list aloud to a group, you can only go as fast as the slowest person writing it down.

### I2C repeated start
**Meaning:** A new start condition sent without a stop first, so the controller keeps the bus while changing from writing to reading. It is typically used to write a register number and then read its value in one unbroken transaction.
**Usage:** "This sensor needs a repeated start, so call endTransmission(false) before the read."
**Related:** I2C, peripheral register, ACK and NACK, master and slave (controller and target, peripheral)
**Plain:** A way to ask a question and get the answer without hanging up in between.
**Simple:** On a phone call you say "one more thing" and keep talking, so nobody else can grab the line meanwhile.

### stuck bus (SDA held low)
**Meaning:** An I2C fault where a device keeps the data line low, often because the controller reset in the middle of a read. A common recovery is to pulse SCL up to nine times and then send a stop condition, or to power cycle the device.
**Usage:** "After a watchdog reset the bus hangs, so clock SCL nine times during startup."
**Related:** I2C, bus contention, watchdog timer, clock stretching
**Plain:** One chip is caught halfway through a sentence and blocks the shared wire, so nothing else can talk.
**Simple:** Like a revolving door with someone stopped halfway: a few gentle pushes let them finish stepping out.

### garbage characters in serial monitor
**Meaning:** Unreadable symbols in the serial output, usually because the monitor's baud rate differs from the firmware's or the chip's clock is configured wrong. Bad ground, wrong voltage levels or mismatched data format settings can also cause it.
**Usage:** "All I get is squiggles, set the monitor to 115200."
**Related:** baud rate, UART, COM port (/dev/ttyUSB0, ttyACM0), system clock
**Plain:** The screen shows nonsense instead of text, mostly because the two sides are talking at different speeds.
**Simple:** A record played at the wrong speed: the song is there, but you cannot make out the words.

### protocol (communication protocol)
**Meaning:** The agreed rules for the bytes a device exchanges: message layout, order of fields and bytes, commands, replies, timing and error handling. It sits on top of a wire-level link such as UART or CAN.
**Usage:** "Write the protocol down before both teams start coding, including what happens on a timeout."
**Related:** packet framing (start byte, length, COBS), checksum, payload (message payload), endianness
**Plain:** The shared rules that tell two devices how to read each other's messages.
**Simple:** Two friends agree that one knock means yes and two mean no. Without that agreement the knocking is just noise.

### packet framing (start byte, length, COBS)
**Meaning:** Marking where each message starts and ends in a raw byte stream, for example with a start byte plus length field, or with COBS, which removes zero bytes from the data so zero can serve as the delimiter. It lets a receiver resynchronize after lost bytes.
**Usage:** "Without framing, one dropped byte shifts everything and we never recover."
**Related:** protocol (communication protocol), checksum, UART, ring buffer
**Plain:** Putting clear start and end marks around each message, so the receiver knows which bytes belong together.
**Simple:** Like capital letters and periods in a long text: miss a word, and you can still find where the next sentence starts.

### payload (message payload)
**Meaning:** The part of a frame or packet that carries the actual data, such as a sensor reading or command arguments, as opposed to headers, addresses and checksums. Its size limit matters on small links, since classic CAN allows only 8 data bytes.
**Usage:** "That struct won't fit in one CAN frame, the payload is limited to eight bytes."
**Related:** packet framing (start byte, length, COBS), checksum, CAN ID (standard and extended frame), protocol (communication protocol)
**Plain:** The useful content of a message, without the extra bits around it that help it arrive.
**Simple:** In a parcel, the payload is the gift. The box, label and tape only get it there.

### checksum
**Meaning:** A small value calculated from a message or memory block and sent or stored with it, so the receiver can recalculate it and detect corruption. Firmware uses simple sums or stronger CRCs for serial frames, settings and update images.
**Usage:** "Reject the frame if the checksum doesn't match, don't act on a garbled motor command."
**Related:** CRC, packet framing (start byte, length, COBS), parity bit, firmware update
**Plain:** An extra number that shows whether data arrived unchanged. If the numbers disagree, something got damaged.
**Simple:** You send a friend a list and add "12 items". If they count eleven, they know to ask again.

### timing diagram
**Meaning:** A drawing in a datasheet showing how signals change over time, with arrows marking minimum and maximum delays between edges. It is the reference when writing a bit-banged driver or comparing against a logic analyzer capture.
**Usage:** "Look at the timing diagram, chip select has to go low before the first clock edge."
**Related:** datasheet, setup time and hold time, logic analyzer, bit banging
**Plain:** A chart showing which wire switches on or off, in what order and how quickly.
**Simple:** Like a dance chart that shows which foot moves on which beat, for each dancer on its own line.

### setup time and hold time
**Meaning:** Setup time is how long data must be stable before a sampling clock edge, and hold time how long it must stay stable after it. Violating either can make a chip capture the wrong bit or behave unpredictably.
**Usage:** "At this SPI speed we miss the sensor's setup time, slow the clock down."
**Related:** timing diagram, clock skew (sampling edge error), metastability, datasheet
**Plain:** Data has to be ready a moment before it is read and stay put a moment after.
**Simple:** For a group photo you must stand still just before the click and not walk off during it.

### clock skew (sampling edge error)
**Meaning:** A timing mismatch between the clock and the data where they are sampled, caused by different path delays, so a bit is read as it is changing. On fast links it shows up as corrupted bytes that vanish at lower speed.
**Usage:** "The long ribbon cable adds skew, try the other sampling edge or a slower clock."
**Related:** setup time and hold time, SPI mode, length matching (trace tuning), synchronous vs asynchronous communication
**Plain:** The signal that says "read now" arrives slightly early or late compared with the data, so the wrong value gets picked up.
**Simple:** A conductor seen late from the back row makes those players come in off the beat.

### bus load (bus utilization)
**Meaning:** The share of a bus's time that is taken up by traffic. On CAN, high load delays low-priority messages first, so designers calculate it from frame sizes and send rates and leave headroom.
**Usage:** "Bus load jumps to ninety percent when diagnostics run, cut the update rate of the temperature frames."
**Related:** CAN ID (standard and extended frame), CAN bus, arbitration, CAN bus analyzer (PCAN, CANable)
**Plain:** How busy the shared wire is. When it is nearly full, less urgent messages have to wait.
**Simple:** A single-lane bridge crossed by ambulances first: if traffic is heavy, the delivery vans queue for a long time.

### bus contention
**Meaning:** Two outputs driving the same line to different levels at once, for instance when two SPI peripherals are selected together. It produces garbled data and excess current that can damage pins.
**Usage:** "Both chip selects float at boot, so the flash and the display fight over MISO."
**Related:** tri-state (three-state output), chip select, open drain, short to ground
**Plain:** Two parts push the same wire in opposite directions. The message gets scrambled and parts can heat up.
**Simple:** Two people tug one light switch, one up and one down: the light is unclear and the switch suffers.

### differential bus transceiver (CAN transceiver, MAX485)
**Meaning:** A chip that converts a microcontroller's logic signals into a voltage difference on a wire pair, and back, for CAN or RS-485. Differential signaling resists noise over long cables, and the controller logic itself is separate from the transceiver.
**Usage:** "The chip has a CAN controller, but you still need a transceiver to reach the cable."
**Related:** CAN bus, RS-485, termination resistor, twisted pair
**Plain:** A small adapter chip that turns a board's weak signals into ones that can travel far along a cable without getting muddled.
**Simple:** Like a megaphone and hearing aid in one, between a quiet speaker and a noisy factory floor.

### CAN ID (standard and extended frame)
**Meaning:** The identifier at the start of a CAN frame that says what the message is and sets its priority, with lower values winning arbitration. Standard frames use 11 bits and extended frames 29 bits.
**Usage:** "Give the brake message a low CAN ID so it always gets through first."
**Related:** CAN bus, arbitration, DBC file, bus load (bus utilization)
**Plain:** A number on each message telling everyone what it is about. Smaller numbers go first when two devices talk at once.
**Simple:** In a clinic waiting room with numbered tickets, the lowest number is called first, whoever stood up at the same moment.

### CAN bus analyzer (PCAN, CANable)
**Meaning:** A USB adapter with software that lets a PC listen to, log, decode and send CAN frames. PCAN is PEAK-System's product line and CANable is an open-hardware design. The adapter's bit rate must match the bus.
**Usage:** "Hook up the CANable in listen-only mode first, so we don't disturb the vehicle."
**Related:** SocketCAN (candump), CAN ID (standard and extended frame), DBC file, logic analyzer
**Plain:** A plug that lets a computer eavesdrop on the messages inside a car or machine network, and send its own.
**Simple:** Like a headset plugged into a crew's radio channel, so you hear every call and can speak up.

### SocketCAN (candump)
**Meaning:** The Linux kernel's CAN support, which presents adapters as network interfaces that programs use through sockets. The can-utils package adds tools such as candump to log frames and cansend to transmit them.
**Usage:** "Bring up can0 at 500 kbit and run candump to see if anything arrives."
**Related:** CAN bus analyzer (PCAN, CANable), CAN bus, network interface, cansend
**Plain:** Linux treats the car-style network like any other network connection, with small commands to watch and send messages.
**Simple:** Like getting a radio channel onto your ordinary phone, so the apps you know can listen and talk.

### FlexRay and Automotive Ethernet
**Meaning:** Vehicle networks built for more data or stricter timing than classic CAN. FlexRay uses scheduled time slots for predictable control traffic, and Automotive Ethernet carries high-bandwidth data such as camera streams over a single twisted pair in common variants.
**Usage:** "Camera data goes over Automotive Ethernet, the door modules stay on CAN and LIN."
**Related:** CAN bus, LIN bus, CAN FD, electronic control unit
**Plain:** Faster ways for the computers inside a car to talk, used where the older wiring cannot keep up.
**Simple:** A town keeps its side streets but adds a train with a fixed timetable and a wide highway for heavy loads.

### SPI display wiring (DC pin, reset pin)
**Meaning:** Besides clock, data and chip select, most small SPI screens need a DC (data or command) pin that tells the controller how to read each byte, plus a reset pin. A backlight pin is often present too.
**Usage:** "Screen stays white, you probably swapped the DC and reset pins."
**Related:** ILI9341 (ST7789), SSD1306 (0.96 inch OLED), chip select, MOSI, MISO and SCK (SPI pins)
**Plain:** A small screen needs a couple of extra wires: one says whether you are sending an instruction or picture data, one restarts it.
**Simple:** Telling a painter something, you flag "this is an order" or "this is a color", or "blue" gets taken the wrong way.

### parallel RGB interface (8080 display bus)
**Meaning:** Two many-wire ways to feed a display. An 8080-style bus writes commands and pixels into the panel controller over 8 or 16 data lines, while an RGB interface streams pixels continuously with sync signals, so the host must keep refreshing the screen.
**Usage:** "An RGB panel needs a framebuffer in external RAM, an 8080 one can hold the image itself."
**Related:** serial vs parallel interface, framebuffer, ILI9341 (ST7789), LCD controller
**Plain:** Ways of sending picture data to a screen over many wires at once, for quicker drawing than a few wires allow.
**Simple:** You can hand a wall painter a finished sketch to keep, or keep calling out every color again and again.

### USB mass storage (MSC)
**Meaning:** A USB device class that makes a device appear to the computer as a removable drive. Bootloaders use it for drag-and-drop firmware updates, but the computer and the firmware must not write the same filesystem at once.
**Usage:** "Hold BOOTSEL, the Pico shows up as a drive and you drop the UF2 file onto it."
**Related:** UF2, USB HID, USB CDC, bootloader
**Plain:** A way for a gadget to show up on your computer like a USB stick, so you can copy files onto it. MSC means mass storage class.
**Simple:** The board wears a USB stick costume: you drag a file in, and inside it installs the new program.

### USB transfer types (bulk, interrupt, isochronous)
**Meaning:** USB's delivery styles, alongside control transfers for setup. Bulk moves large data reliably when there is spare bandwidth, interrupt polls small data at a guaranteed interval, and isochronous reserves bandwidth for audio or video without retrying lost packets.
**Usage:** "Use an interrupt endpoint for button events and bulk for downloading the log."
**Related:** USB endpoint, USB HID, USB mass storage (MSC), USB descriptor
**Plain:** Different delivery services over the same cable: careful bulk shipping, regular small check-ins, or a steady live stream.
**Simple:** Freight moves when trucks are free, a guard makes rounds at set times, and live radio never repeats a missed word.

### USB device not recognized (descriptor request failed)
**Meaning:** A host error meaning the device did not answer enumeration correctly. Typical causes are firmware that crashes or starts too late, a wrong USB clock, faulty descriptors, swapped data lines, or a bad cable or supply.
**Usage:** "Descriptor request failed right after my change, check the 48 MHz USB clock."
**Related:** USB descriptor, enumeration, charge-only USB cable, USB transfer types (bulk, interrupt, isochronous)
**Plain:** The computer noticed something was plugged in, but the gadget could not properly introduce itself.
**Simple:** Someone rings your doorbell and only mumbles when you ask who they are, so you do not let them in.

### USB power limit (500 mA)
**Meaning:** A classic USB 2.0 port supplies up to 500 mA to a configured device, and only 100 mA before that. USB 3 ports and USB-C can offer more, but a board should not draw extra current without being allowed to.
**Usage:** "The motors pull way over 500 mA, power them separately or the port shuts off."
**Related:** power budget (current budget), CC resistors (USB-C 5.1k resistors), brownout, USB Power Delivery
**Plain:** A computer's USB socket can only feed a limited amount of power. Hungry parts such as motors need their own supply.
**Simple:** A garden tap can fill a bucket but not run a fire hose, however hard you open it.

### Zadig (WinUSB, libusb driver)
**Meaning:** A Windows utility that installs generic USB drivers such as WinUSB or libusbK for a chosen device, so tools built on libusb can access debuggers, DFU bootloaders or custom hardware. Replacing the wrong device's driver can stop it from working normally.
**Usage:** "OpenOCD can't open the probe, run Zadig and give that interface WinUSB, not the serial port."
**Related:** libusb, OpenOCD, DFU, CH340 driver (CP2102 driver)
**Plain:** A small Windows program that changes which software handles a USB gadget, so development tools can talk to it directly.
**Simple:** Like changing which app opens a certain file type. Pick the wrong file type and something else stops opening.

### USB host shield (USB host mode)
**Meaning:** In host mode the microcontroller takes the computer's role and drives attached USB devices such as keyboards or flash drives, and must supply their power. Boards without host hardware can add it with a shield carrying a USB host controller chip.
**Usage:** "The Uno can't act as a host by itself, stack a USB host shield for the barcode scanner."
**Related:** USB OTG, USB HID, USB mass storage (MSC), shield
**Plain:** Normally the board plugs into a computer. This lets the board be the boss, so you can plug a keyboard into it.
**Simple:** A guest usually gets served at dinner, but with this add-on the board becomes the host who serves.

### PCI Express and M.2 (embedded PCIe)
**Meaning:** PCI Express is a fast serial link used on embedded boards for NVMe storage, network cards and AI accelerators. M.2 is a compact connector and card format that may carry PCIe, SATA or USB, so the slot's keying and wired signals must match the module.
**Usage:** "The M.2 slot on that board only wires USB, your NVMe drive won't show up."
**Related:** NVMe, M.2 key, Compute Module, device tree blob (DTB)
**Plain:** A very fast connection inside a device, with a small slot where add-on cards such as storage fit in.
**Simple:** A slot can look right and still be wrong, like a wall socket that fits your plug but has no power behind it.

### OpenOCD
**Meaning:** Open On-Chip Debugger, an open-source program that drives a debug probe over JTAG or SWD and offers a GDB server for stepping through and flashing firmware. Configuration files describe which probe and target chip are used.
**Usage:** "Start OpenOCD with the probe and target config, then connect GDB to port 3333."
**Related:** GDB (arm-none-eabi-gdb), ST-Link (CMSIS-DAP, Picoprobe), SWD, JTAG
**Plain:** A free go-between that lets the debugging software on your computer control a chip through a small adapter.
**Simple:** Like an interpreter relaying your orders, "stop", "look", "continue", to someone who speaks only the chip's language.

### GDB (arm-none-eabi-gdb)
**Meaning:** The GNU debugger, used in firmware work as a cross build that connects to a debug server such as OpenOCD. With the ELF file it loads code, sets breakpoints, steps through source and inspects memory and registers on the chip.
**Usage:** "Break in HardFault_Handler, then check the backtrace in arm-none-eabi-gdb."
**Related:** OpenOCD, debug symbols (ELF with -g), breakpoint, J-Link
**Plain:** A tool for pausing the program on a chip and looking inside to find out what went wrong.
**Simple:** Like freezing a film and examining one frame, then moving forward frame by frame until the mistake appears.

### J-Link
**Meaning:** SEGGER's family of debug probes for many microcontroller architectures, known for fast flashing and broad chip support. It comes with a GDB server and tools such as RTT for low-overhead logging.
**Usage:** "Use the J-Link and RTT, our UART pins are already taken."
**Related:** ST-Link (CMSIS-DAP, Picoprobe), SWD, GDB (arm-none-eabi-gdb), RTT
**Plain:** A small box between your computer and a chip that loads programs and lets you inspect them as they run.
**Simple:** Like a doctor's scope cable: plugged in, you can look inside the patient while everything keeps working.

### ST-Link (CMSIS-DAP, Picoprobe)
**Meaning:** Inexpensive debug probes. ST-Link is ST's probe for its chips, CMSIS-DAP is Arm's open probe protocol used by many adapters, and Picoprobe, since renamed debugprobe, is firmware that turns a Raspberry Pi Pico into such a probe.
**Usage:** "No probe handy? Flash a spare Pico as a Picoprobe and debug over SWD."
**Related:** SWD, OpenOCD, J-Link, Nucleo and Discovery boards
**Plain:** Cheap adapters for loading and debugging programs on chips through a few wires.
**Simple:** Like budget versions of a mechanic's diagnostic cable: they plug into the service port and do the everyday jobs well.

### step debugging (single stepping)
**Meaning:** Halting the processor and executing firmware one line or instruction at a time through a debug probe, watching variables and registers change. Halting can upset timing, since radios, motors or external devices keep running.
**Usage:** "Don't single step through the motor loop with the power stage on."
**Related:** breakpoint, watchpoint, GDB (arm-none-eabi-gdb), printf debugging
**Plain:** Running a program one small step at a time to see exactly where it goes wrong.
**Simple:** Following a recipe and tasting after every single step to find where the salt went in twice.

### printf debugging
**Meaning:** Finding faults by having firmware print values and markers over UART, RTT or the debug port. It is quick and needs little setup, but printing takes time and memory and can hide or create timing bugs.
**Usage:** "The bug disappears when I add the print, so it's probably a timing problem."
**Related:** serial communication, semihosting, step debugging (single stepping), logging
**Plain:** Making the program write notes about what it is doing, so you can read them and spot the mistake.
**Simple:** Like leaving sticky notes along your way through a maze to see later which turns you actually took.

### debug symbols (ELF with -g)
**Meaning:** Information the compiler adds to the ELF file with the -g option, linking machine addresses to source lines, variables and types. The debugger reads it on the PC, and it isn't written to flash as part of the program image.
**Usage:** "Keep the ELF of every release, or that crash address means nothing later."
**Related:** ELF file, GDB (arm-none-eabi-gdb), addr2line, compiler optimization (-Os, -O0)
**Plain:** A map from the chip's raw numbers back to your written code. It stays on your computer and takes no space on the device.
**Simple:** Like the key that says which seat number belongs to which guest. The seats work without it, but you need it to find someone.

### register view (SVD file)
**Meaning:** A debugger panel that shows a chip's peripheral registers and their named bit fields with current values. It is built from a System View Description file, an XML description that chip vendors publish.
**Usage:** "Open the register view and check whether the UART clock enable bit is set."
**Related:** peripheral register, Cortex-Debug (VS Code embedded extension), reference manual, bitfield (struct bitfields)
**Plain:** A screen that shows the chip's internal switches with readable names, so you can see which are on.
**Simple:** Like a labeled fuse box: instead of guessing what switch seven does, you read its name and see its position.

### semihosting
**Meaning:** A mechanism where firmware asks the attached debugger to perform input and output on the PC, such as printing or opening files. It is slow because it halts the core, and code using it can fault when no debugger is connected.
**Usage:** "It runs under the debugger but crashes standalone, someone left semihosting enabled."
**Related:** printf debugging, ST-Link (CMSIS-DAP, Picoprobe), OpenOCD, HardFault
**Plain:** The chip borrows your computer's screen and files through the debugging cable to report what it is doing.
**Simple:** A child who cannot reach the phone asks a parent to make each call. Without the parent around, nothing happens.

### cannot connect to target
**Meaning:** A debugger error meaning the probe can't talk to the chip. Check power, ground and SWD or JTAG wiring, lower the probe speed, and consider that sleep modes, reused debug pins or readout protection block access, which holding reset can often get around.
**Usage:** "Cannot connect to target since the last flash, try connect under reset."
**Related:** SWD, JTAG, ST-Link (CMSIS-DAP, Picoprobe), readout protection
**Plain:** The computer's debugging adapter gets no answer from the chip, often because of a loose wire, no power or a locked setting.
**Simple:** You knock and nobody opens: maybe wrong door, maybe the lights are out, maybe they locked it and went to sleep.

### Tag-Connect (pogo pins)
**Meaning:** A programming cable with spring-loaded pins that press onto bare pads on the board, so no connector has to be mounted. Similar pogo pin jigs are used to flash and test boards in production.
**Usage:** "Put a Tag-Connect footprint on the board and we save the header."
**Related:** test point, SWD, test fixture, pin header (header pins)
**Plain:** A cable with tiny springy pins you press against the board to load software, without soldering a plug on.
**Simple:** Like a stethoscope: held against the right spot, it connects without being fixed to the patient.

### sigrok (PulseView)
**Meaning:** sigrok is open-source software for capturing signals from logic analyzers and other instruments, and PulseView is its graphical interface. Protocol decoders turn the recorded edges into readable I2C, SPI or UART data, even with very cheap hardware.
**Usage:** "Capture it in PulseView and add the I2C decoder, then we see which address NACKs."
**Related:** logic analyzer, timing diagram, oscilloscope trigger, protocol decoder
**Plain:** Free software that records the fast on and off signals on wires and translates them into messages you can read.
**Simple:** Like recording a conversation in Morse code and getting the words printed underneath.

### oscilloscope trigger
**Meaning:** The condition that tells a scope when to capture and align the waveform, such as an edge crossing a chosen level, a pulse of a certain width or a bus message. Single-shot mode catches a rare event once and holds it.
**Usage:** "Trigger on the falling edge of reset in single mode and see what the supply does."
**Related:** oscilloscope, rise time and fall time, sigrok (PulseView), glitch
**Plain:** A rule that makes the measuring screen take its picture at exactly the interesting moment.
**Simple:** Like a wildlife camera that shoots only when something moves past, so you do not sit watching all night.

### differential probe (current probe)
**Meaning:** A differential probe measures the voltage between two points that may both sit away from ground, which an ordinary grounded scope probe can't do safely. A current probe senses the current in a wire, often by its magnetic field.
**Usage:** "Don't clip the ground lead on the high side, use a differential probe."
**Related:** oscilloscope, current clamp (power meter), shunt resistor, ground loop
**Plain:** Special measuring leads for spots where a normal one could cause a short, and for seeing how much electricity flows.
**Simple:** To compare two shelves' heights you measure between them, without assuming one of them rests on the floor.

### spectrum analyzer (near-field probe)
**Meaning:** An instrument that shows signal strength across frequencies. With a small near-field probe held over a board, engineers locate which clock, regulator or cable is emitting noise before an EMC test.
**Usage:** "Sweep the near-field probe over the board, that peak comes from the buck converter."
**Related:** EMC pre-compliance test, Faraday cage (shielding can), switching noise (ripple), harmonics
**Plain:** A device that shows which radio frequencies something is giving off, and helps find the part causing it.
**Simple:** Like walking around a room with your ear out to find which appliance is humming.
