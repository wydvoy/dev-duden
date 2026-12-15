# Buses & Debug

### UART (universal asynchronous receiver-transmitter)
**Meaning:** An asynchronous serial peripheral driving TX/RX lines with agreed baud rate, framing and no shared clock. Both ends must agree on settings or received bytes become garbage.
**Usage:** "The UART prints garbage because the board is at 115200 and the terminal is at 9600."
**Related:** baud rate, framing, RS-232

### Baud rate
**Meaning:** The symbol rate of an asynchronous serial link, setting one bit period for common UART framing. Clock tolerance and divider rounding limit achievable accuracy.
**Usage:** "The high baud rate failed because the peripheral clock divider error exceeded the receiver tolerance."
**Related:** UART, oversampling, bit time

### Framing (start/stop bits, parity)
**Meaning:** The bit-level envelope around serial data: start bit, data bits, optional parity and stop bits. A mismatch looks like noise rather than a clean error.
**Usage:** "The sensor expects eight data bits, no parity and one stop bit, so change the UART framing."
**Related:** UART, parity, baud rate

### RS-232
**Meaning:** A single-ended point-to-point serial electrical standard using voltage levels that differ from bare logic UART signals. A transceiver is needed between MCU pins and the connector.
**Usage:** "Do not wire the logic UART straight to RS-232; the levels and polarity differ."
**Related:** UART, transceiver, level shifting

### RS-485
**Meaning:** A differential half- or full-duplex multidrop serial physical layer suited to long industrial runs. Node addressing and collision control belong to higher layers.
**Usage:** "The RS-485 bus reaches the far cabinet, but we still need termination and a driver-enable pin."
**Related:** Modbus RTU, termination, differential signaling

### TTL serial (logic-level UART)
**Meaning:** UART at logic supply levels without an RS-232 or RS-485 transceiver. It is not directly safe to connect to inverted or higher-voltage interfaces.
**Usage:** "This header is 3.3 V TTL serial, so a classic RS-232 cable needs conversion."
**Related:** UART, level shifting, RS-232

### Flow control (RTS/CTS)
**Meaning:** Hardware handshaking lines that pause a transmitter when the receiver cannot accept more bytes. Without it, received data can be lost during processing stalls.
**Usage:** "Enable RTS/CTS because the modem overruns the UART whenever flash erase blocks the reader."
**Related:** UART, overrun, XON/XOFF

### XON/XOFF (software flow control)
**Meaning:** In-band control characters used to pause and resume a serial stream. Binary payloads must escape or tolerate the reserved codes.
**Usage:** "Disable XON/XOFF on the binary link; a data byte stopped transmission as if it were a pause command."
**Related:** flow control, UART, escape sequence

### Overrun
**Meaning:** Loss of received serial data because new bytes arrive before old ones are consumed. It points to latency or buffering problems rather than bad cabling alone.
**Usage:** "The UART overrun counter rises during logging, so the consumer is too slow."
**Related:** flow control, DMA, ring buffer

### Break condition
**Meaning:** Holding an asynchronous line in the active state longer than a full frame, used for reset or attention signaling. Receivers often expose it as a special event.
**Usage:** "Hold the line low for the break condition so the bootloader enters recovery."
**Related:** UART, framing, recovery mode

### SPI (serial peripheral interface)
**Meaning:** A synchronous full-duplex master-peripheral bus using clock, data lines and per-device chip selects. It is fast and simple but has no universal higher-level protocol.
**Usage:** "The flash sits on SPI, so check the mode and chip-select timing before suspecting the driver."
**Related:** chip select, SPI mode, full duplex

### SPI mode (CPOL/CPHA)
**Meaning:** The clock polarity and sampling-phase combination a peripheral expects. A wrong mode can yield plausible but shifted data.
**Usage:** "The ADC reads shifted samples because we selected the wrong SPI mode."
**Related:** SPI, setup time, timing diagram

### Chip select (CS, NSS)
**Meaning:** The per-device select line that frames an SPI transaction and often resets the peripheral's shift state. Sharing one select across devices silently merges their traffic.
**Usage:** "Keep chip select asserted for the whole multi-byte transfer or the sensor restarts its command."
**Related:** SPI, transaction, daisy chain

### Full duplex
**Meaning:** Simultaneous independent transfer in both directions, as on SPI where every transmitted clock also receives a bit. Read operations still often require dummy transmitted bytes.
**Usage:** "SPI is full duplex, so discard the bytes shifted in while sending the command."
**Related:** half duplex, SPI, dummy cycles

### Half duplex
**Meaning:** A link where both directions share capacity and cannot transmit independently at the same instant. Transmitter turnaround becomes part of the protocol.
**Usage:** "The RS-485 link is half duplex, so wait for the last stop bit before releasing driver enable."
**Related:** full duplex, RS-485, turnaround

### Daisy chain
**Meaning:** Chaining devices so data shifts through one into the next, common for SPI converters and JTAG scans. Total chain length affects update timing and debug topology.
**Usage:** "The last DAC in the daisy chain needs the most clocks before the latch pulse."
**Related:** SPI, JTAG scan chain, chip select

### I2C (inter-integrated circuit)
**Meaning:** A two-wire open-drain synchronous bus with addressing, acknowledgment and multi-device sharing. Pull-ups and bus capacitance set rise time and therefore usable speed.
**Usage:** "The I2C scan finds nothing until the SDA pull-ups are populated."
**Related:** SDA/SCL, pull-up, ACK/NACK

### SDA/SCL
**Meaning:** I2C's data and clock lines, released high and pulled low by any participant. Their wired-AND nature enables arbitration and clock stretching.
**Usage:** "SCL is stuck low because a peripheral is holding the bus through clock stretching."
**Related:** open drain, clock stretching, I2C

### ACK/NACK
**Meaning:** The addressed receiver's acknowledgment bit or lack of it, indicating whether a byte was accepted. A NACK often means wrong address, busy device or lost power.
**Usage:** "Every transaction NACKs, so verify the seven-bit address before changing timing."
**Related:** I2C, addressing, bus recovery

### Clock stretching
**Meaning:** A peripheral holding SCL low to pause the master until it is ready. Masters without support can misread or corrupt the transaction.
**Usage:** "The driver must tolerate clock stretching because the sensor is slow after conversion."
**Related:** SDA/SCL, I2C, timeout

### Bus arbitration (multi-master)
**Meaning:** Resolving simultaneous transmitters on I2C by wired-AND behavior without corrupting the winning transfer. Losing masters must back off cleanly.
**Usage:** "The multi-master arbitration works, but the retry logic treats loss as a fatal error."
**Related:** I2C, CAN arbitration, open drain

### Bus recovery (nine-clock unlock)
**Meaning:** Clocking a stuck I2C bus until a peripheral releases SDA, often followed by a generated stop condition. It recovers interrupted transactions without a full reset.
**Usage:** "On boot, toggle SCL for bus recovery before initializing the I2C driver."
**Related:** I2C, NACK, stuck bus

### CAN (controller area network)
**Meaning:** A differential multi-master bus with message arbitration, error handling and automatic retransmission, built for noisy distributed control. Identifier priority and bus load need engineering.
**Usage:** "The high-priority CAN frame still waits behind a lower-priority frame already transmitting."
**Related:** CAN arbitration, CAN FD, error frames

### CAN arbitration
**Meaning:** Bitwise priority resolution where dominant identifier bits win without destroying the frame. Lower numeric identifiers generally win on classic CAN.
**Usage:** "The status frames lose arbitration too often because their identifiers are numerically high."
**Related:** CAN, dominant/recessive, bus load

### CAN FD (flexible data-rate)
**Meaning:** A CAN extension allowing larger payloads and a faster data phase while retaining arbitration behavior. All nodes must tolerate the selected mode.
**Usage:** "CAN FD shortens the firmware download, but the old nodes must stay quiet during it."
**Related:** CAN, bit rate switch, payload

### Dominant/recessive bits
**Meaning:** Bus states where a dominant driven level overrides a recessive one, enabling nondestructive arbitration and ACK behavior. Physical transceivers implement the wiring logic.
**Usage:** "A stuck dominant line prevents every other node from winning arbitration."
**Related:** CAN arbitration, open drain, transceiver

### CAN error states (active/passive/bus-off)
**Meaning:** Fault confinement states based on transmit and receive error counters, ending in bus-off when a node is too disruptive. Recovery policy must be deliberate.
**Usage:** "The node goes bus-off after a harness fault and never rejoins because recovery is disabled."
**Related:** CAN, error counter, fault confinement

### 120-ohm termination
**Meaning:** End-of-line resistors matching a differential bus's characteristic impedance to limit reflections. They belong at the physical ends, not at every node.
**Usage:** "Two 120-ohm terminators measure about 60 ohms across the unpowered CAN pair."
**Related:** RS-485, CAN, signal integrity

### USB device/host/OTG
**Meaning:** Roles in USB where a host schedules transfers and a device responds; dual-role ports can switch with the right negotiation. A peripheral-only controller cannot arbitrarily act as a host.
**Usage:** "The port works in device mode, but host mode needs VBUS power and role support."
**Related:** USB descriptor, enumeration, OTG

### USB enumeration
**Meaning:** The host process that resets, addresses, reads descriptors and configures a device before class traffic works. Failures often show only as repeated connects and disconnects.
**Usage:** "Enumeration stops at the configuration request, so check the descriptor lengths."
**Related:** USB descriptor, endpoint, CDC

### USB descriptor
**Meaning:** Structured device, configuration, interface, endpoint and string data describing capabilities to the host. Declared sizes and endpoint limits must match the implementation.
**Usage:** "The host rejects the device because the descriptor total length disagrees with the bytes sent."
**Related:** enumeration, endpoint, VID/PID

### Endpoint
**Meaning:** An addressable USB transfer channel with direction, type and packet-size limits. Protocol drivers depend on the expected control, bulk or interrupt endpoints.
**Usage:** "The bulk IN endpoint NAKs forever because the firmware never re-arms its buffer."
**Related:** USB enumeration, transfer type, CDC

### USB CDC (communications device class)
**Meaning:** A standard USB class exposing serial-like ports, often with control-line and line-coding requests. The virtual COM port says little about actual throughput guarantees.
**Usage:** "Use USB CDC for the debug console so no custom host driver is needed."
**Related:** endpoint, UART, descriptor

### HID (human interface device)
**Meaning:** A USB class exchanging report-structured input and output, suitable for controls and small vendor-specific channels. Report descriptors define what each field means.
**Usage:** "A HID report channel avoids admin-only driver signing headaches on the host."
**Related:** USB descriptor, report descriptor, endpoint

### VID/PID (vendor/product ID)
**Meaning:** Identifiers hosts use to match devices and choose drivers or apply quirks. Development IDs should not collide with unrelated production devices.
**Usage:** "The host binds the wrong driver because the VID/PID pair is shared with another board."
**Related:** USB descriptor, enumeration, driver binding

### JTAG (Joint Test Action Group)
**Meaning:** A boundary-scan and debug interface using a TAP state machine and instruction/data registers. It can chain multiple devices on shared signals.
**Usage:** "The debugger sees the wrong core because the JTAG chain order is misconfigured."
**Related:** TAP, scan chain, SWD

### TAP (test access port)
**Meaning:** The JTAG state machine and pins controlling instruction and data scan operations. Debug and boundary-scan commands pass through it.
**Usage:** "Reset the TAP before connecting; the target was left in a shifted state."
**Related:** JTAG, scan chain, debug probe

### Scan chain
**Meaning:** The ordered set of devices whose JTAG data registers are shifted through one serial path. Tools need each device's instruction-register length to address it.
**Usage:** "The scan chain configuration is missing the second device's IR length."
**Related:** JTAG, TAP, boundary scan

### SWD (serial wire debug)
**Meaning:** ARM's two-wire debug alternative to full JTAG, carrying debug access over clock and bidirectional data. It reduces pin count while retaining on-chip debug access.
**Usage:** "Use SWD on this board; the full JTAG pins are consumed by the display."
**Related:** JTAG, SWO, debug probe

### SWO (serial wire output)
**Meaning:** A trace output pin used for asynchronous debug messages and instrumentation alongside SWD. It shares bandwidth limitations and needs clock configuration.
**Usage:** "The printf traces vanish when SWO is configured for the wrong core clock."
**Related:** SWD, ITM, trace

### ITM (instrumentation trace macrocell)
**Meaning:** A debug block allowing software stimulus writes that appear on the trace stream. It gives low-overhead instrumentation without a UART driver.
**Usage:** "Send the event IDs through ITM instead of formatting strings in the ISR."
**Related:** SWO, trace, instrumentation

### DAP (debug access port)
**Meaning:** The on-chip access point connecting an external probe to debug and memory resources. Secure states and power domains can restrict what it may reach.
**Usage:** "The DAP is alive, but the secure firmware has locked the application debug path."
**Related:** SWD, debug authentication, memory access

### Debug probe (debugger hardware)
**Meaning:** The adapter between host tools and target debug signals, also often supplying power sensing and a serial port. Voltage reference and ground wiring still matter.
**Usage:** "The probe connects only after the target reference voltage is wired to its sense pin."
**Related:** JTAG, SWD, target voltage

### Halt on reset
**Meaning:** Stopping the core during reset connection before application code can reconfigure pins or enter sleep. It is essential when firmware disables its own debug port.
**Usage:** "Connect under reset because the firmware remaps the SWD pins after 100 milliseconds."
**Related:** debug probe, reset, low power

### Breakpoint (hardware/software)
**Meaning:** A debug stop at an address, implemented in limited comparators or by patching code memory. Flash-resident code cannot rely on unlimited software-patch breakpoints.
**Usage:** "We ran out of hardware breakpoints because every conditional stop used another comparator."
**Related:** watchpoint, debug probe, flash patching

### Watchpoint
**Meaning:** A debug trigger on data accesses rather than instruction fetch, using limited hardware comparators. It is the right tool for finding who corrupts a variable.
**Usage:** "Set a write watchpoint on the state variable; breakpoints on functions found nothing."
**Related:** breakpoint, DWT, data corruption

### Core dump / postmortem debug
**Meaning:** Captured CPU and memory state used to diagnose a failure after it happened. It needs matching symbols and enough saved context to be useful.
**Usage:** "The field core dump is useless without the exact ELF from that firmware build."
**Related:** ELF, fault registers, crash log

### Logic analyzer
**Meaning:** A multi-channel digital capture tool sampling logic states and decoding protocols. It shows line activity, not analog margins or rise-time quality.
**Usage:** "The logic analyzer proves the bytes left the MCU, so the fault is downstream."
**Related:** protocol decode, oscilloscope, timing

### Protocol decode
**Meaning:** Turning captured transitions into bus frames, addresses and values using a chosen decoder and thresholds. Decoded success does not prove electrical compliance.
**Usage:** "The protocol decode looks clean even though the scope shows the edges violate setup time."
**Related:** logic analyzer, timing diagram, signal integrity

### Oscilloscope
**Meaning:** An instrument displaying voltage against time to inspect analog shape, timing, noise and transients. Probe loading and grounding are part of the measurement.
**Usage:** "Put the scope on the reset line; the logic analyzer missed the brownout glitch."
**Related:** probe, bandwidth, eye diagram

### Bandwidth and sample rate
**Meaning:** Analog bandwidth limits visible edge fidelity, while sample rate limits time resolution and aliasing behavior. Fast logic can look deceptively slow or clean with inadequate settings.
**Usage:** "The scope bandwidth is too low to judge the ringing on that clock edge."
**Related:** oscilloscope, rise time, aliasing

### Probe compensation
**Meaning:** Adjusting an oscilloscope probe's capacitance match so a square-wave reference displays flat edges. An uncompensated probe distorts the signal being judged.
**Usage:** "Compensate the probe before blaming the driver for the rounded clock."
**Related:** oscilloscope, ground lead, signal integrity

### Ground lead inductance
**Meaning:** The loop inductance of scope probe grounding that creates apparent ringing and noise on fast edges. Short ground springs often give a truer picture.
**Usage:** "That overshoot mostly disappeared when the long ground lead was replaced with a spring tip."
**Related:** oscilloscope, signal integrity, probe compensation

### Eye diagram
**Meaning:** Overlaid signal unit intervals used to judge timing and voltage margin of a serial link. Closure points to jitter, noise or channel loss.
**Usage:** "The eye closes at the far connector, so check the channel before changing firmware retries."
**Related:** signal integrity, jitter, oscilloscope

### In-circuit emulator (ICE)
**Meaning:** Debug hardware that substitutes or deeply controls a processor to expose execution and state, historically beyond simple halt-and-step probes. The term is also used loosely for advanced debug setups.
**Usage:** "The old target needs an ICE because its package hides the normal debug pins."
**Related:** debug probe, trace, JTAG

### Trace (instruction trace)
**Meaning:** A record of execution flow captured from on-chip trace hardware, sparing manual reconstruction from logs. Buffer limits and bandwidth determine how much history survives.
**Usage:** "Instruction trace shows the fault came from an unexpected interrupt return, not the last log line."
**Related:** ITM, ETM, postmortem debug

### Chip-off reading
**Meaning:** Removing a memory package and reading it in a programmer or reader to recover contents independent of the board firmware. It can defeat software lockout but risks part damage.
**Usage:** "The debug port is locked, so chip-off reading is the only way to recover the calibration sector."
**Related:** NAND, eMMC, firmware extraction

### NAND vs NOR flash
**Meaning:** NOR offers convenient random read and execute-in-place behavior, while NAND trades denser storage for page access and more involved bad-block management. Their drivers and filesystems differ accordingly.
**Usage:** "Do not treat the NAND like NOR; you need bad-block handling and page-based writes."
**Related:** chip-off reading, wear leveling, XIP

### eMMC
**Meaning:** Managed NAND storage exposing block-style access through a standard interface and internal controller. Raw flash concerns still surface through health and partitioning features.
**Usage:** "The eMMC is removable in-circuit only if the boot pins and bus are isolated properly."
**Related:** NAND, chip-off reading, partition

### Bus pirate / universal bus tool
**Meaning:** A general-purpose interface tool for speaking and inspecting low-speed buses during bring-up and reverse engineering. It complements, but does not replace, electrical measurement.
**Usage:** "Use the bus tool to reproduce the sensor command before debugging the production driver."
**Related:** I2C, SPI, logic analyzer

### Loopback test
**Meaning:** Routing output back to input to isolate link and driver behavior from the remote device. Passing loopback does not prove the external phy or cabling.
**Usage:** "Internal loopback passes, so the UART driver is fine and the transceiver is suspect."
**Related:** UART, self test, transceiver
