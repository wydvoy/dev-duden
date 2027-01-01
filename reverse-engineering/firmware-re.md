# Firmware Reverse Engineering

Extracting, identifying and debugging code that runs on embedded devices, bootloaders and RTOS targets.

### firmware
**Meaning:** The persistent software stored in flash/ROM that runs a device from power-on.
**Usage:** "The firmware version string is inside the update package, not the header."
**Related:** flash image, bootloader, image extraction, binwalk
**Plain:** Software stored permanently on a device's memory chip that runs from the moment power comes on, controlling the hardware even before any other software starts.
**Simple:** When you plug in a microwave, it lights up and shows the clock straight away, using instructions built into it.

### firmware image
**Meaning:** A complete binary image of a device's flash contents (or one partition of it).
**Usage:** "The firmware image starts with a vector table, not a file header."
**Related:** flash dump, partition, raw binary
**Plain:** A firmware image is a file containing an exact copy of everything in a device’s permanent flash memory or in one section of it.
**Simple:** You copy the section of a camera’s memory that holds its startup program. The image includes that whole section and leaves out your photos.

### flash dump
**Meaning:** A byte-for-byte read of a device's non-volatile memory (NAND/NOR/eMMC/SPI flash).
**Usage:** "A flash dump over SPI gave us the whole filesystem image."
**Related:** firmware image, chip-off, in-system programming
**Plain:** A complete, byte-by-byte copy of everything stored on a device's permanent memory chip, read out so it can be studied on a computer.
**Simple:** Photocopying every page of a notebook, including blank ones and scribbles, so you can study the copy at home.

### chip-off (chip-off reading)
**Meaning:** Removing a flash chip to read it in an external programmer.
**Usage:** "Chip-off was the last resort after the debug port stayed locked."
**Related:** flash dump, SPI programmer, desoldering
**Plain:** Taking a memory chip off a circuit board and putting it into a separate reader device to copy its contents directly.
**Simple:** Pulling the memory card out of a camera and sliding it into a laptop to see the photos.

### in-system programming (ISP)
**Meaning:** Reading/writing flash while the chip remains soldered, via its pins/protocol.
**Usage:** "ISP over the test pads avoided desoldering the eMMC."
**Related:** flash dump, test pads, programmer
**Plain:** Reading or rewriting a memory chip while it stays attached to the circuit board, by connecting to its pins and talking to it in its own way.
**Simple:** Refilling a car's oil through the cap under the hood instead of taking the engine out.

### binwalk
**Meaning:** A tool that scans firmware for embedded filesystems, signatures and compressed blobs.
**Usage:** "binwalk carved a SquashFS image out of the vendor update."
**Related:** extraction, signature scan, entropy
**Plain:** A tool that scans a firmware file for known patterns, finding hidden file collections, squeezed data and other pieces packed inside it.
**Simple:** A metal detector swept over a beach beeps wherever coins, keys or rings lie buried in the sand.

### extraction (firmware extraction)
**Meaning:** Pulling nested files/filesystems out of a firmware container, recursively.
**Usage:** "Extraction revealed three layers: package, SquashFS, then a tarball."
**Related:** binwalk, carving, nested archive
**Plain:** Pulling the files and file collections out of a firmware package, then opening anything nested inside those, repeating until nothing packed remains.
**Simple:** Opening a gift box to find a smaller box, then another, until you finally reach the present.

### carving (data carving)
**Meaning:** Recovering files/structures by scanning for signatures without filesystem metadata.
**Usage:** "Carving found the kernel image even though the partition table was encrypted."
**Related:** extraction, signature, forensic
**Plain:** Recovering files by scanning raw data for the telltale patterns that mark where a file starts or ends, without using any index that says where files are.
**Simple:** With a book's table of contents torn out, you still find chapters by spotting each big "Chapter" heading as you flip.

### embedded filesystem
**Meaning:** Filesystems inside firmware (SquashFS, UBIFS, CramFS, JFFS2, littlefs, FAT).
**Usage:** "The embedded filesystem mounts read-only; the config lives in a writable partition."
**Related:** SquashFS, UBIFS, littlefs, extraction
**Plain:** A way of organizing files that lives inside a device's firmware, letting the device store its programs and settings as named files and folders.
**Simple:** A music box hides a tiny drawer holding its song cards, each labeled and kept in order.

### SquashFS
**Meaning:** A compressed read-only Linux filesystem common in router/IoT firmware.
**Usage:** "Mount the SquashFS image and the web UI is plain files."
**Related:** embedded filesystem, extraction, compression
**Plain:** A compressed, read-only way of storing files on Linux, common in routers and smart devices because it saves space and the files cannot be changed in place.
**Simple:** A vacuum-sealed bag of clothes takes little room, but you can't add a sock without cutting it open.

### UBIFS / UBI
**Meaning:** NAND-oriented flash filesystem/volume layer used on embedded Linux.
**Usage:** "UBI volumes hide the actual partitions inside the MTD dump."
**Related:** MTD, NAND, embedded filesystem
**Plain:** A pair of layers for storing files on a certain kind of flash memory chip (NAND) in small Linux devices. UBI manages the chip's storage areas, and UBIFS stores files on top.
**Simple:** A warehouse manager assigns shelf space, and inside each shelf a clerk keeps labeled folders.

### MTD (memory technology device)
**Meaning:** Linux's abstraction for flash devices and their partitions.
**Usage:** "MTD partitions `kernel`, `rootfs` and `config` split the dump cleanly."
**Related:** UBI, partition table, flash
**Plain:** Linux's common way of handling flash memory chips and the separate sections (partitions) they are split into, so software can work with them uniformly.
**Simple:** A school uses one standard locker system, no matter which company built the lockers, each split into labeled shelves.

### partition table (firmware)
**Meaning:** End/map describing where kernels, filesystems and calibration live in flash.
**Usage:** "The partition table entry named `factory` holds the calibration data."
**Related:** MTD, image layout, offset
**Plain:** A map describing where each part of a device's flash memory lives, such as the main system program, the stored files, and tuning data set at the factory.
**Simple:** A parking lot sign: "Rows A to C staff, D visitors, E deliveries." Everyone knows where to go.

### bootloader
**Meaning:** The first code after reset that initializes hardware and loads the next stage.
**Usage:** "The bootloader refuses unsigned kernels, so we patched its verifier."
**Related:** secure boot, stage1/stage2, ROM loader
**Plain:** The first program that runs after a device is reset. It sets up the hardware and then loads and starts the next stage of software.
**Simple:** A stage manager turns on the lights and sound, then cues the actors to begin the show.

### ROM bootloader (first-stage loader)
**Meaning:** Immutable code in mask ROM that loads a second stage from flash, often with signature checks.
**Usage:** "The ROM bootloader only accepts a header with a valid signature field."
**Related:** bootloader, secure boot, load address
**Plain:** Code permanently built into the chip that cannot be changed. It loads the next stage from flash memory, often checking a digital signature first.
**Simple:** A night guard who can't be replaced checks everyone's badge before letting the next shift into the building.

### SPL (secondary program loader)
**Meaning:** A small second-stage loader (U-Boot SPL sense) initializing RAM before the main bootloader.
**Usage:** "SPL brings up DRAM; U-Boot proper never runs if SPL fails."
**Related:** bootloader, DDR init, U-Boot
**Plain:** A small second-stage loader that sets up the main memory (RAM) before the main bootloader runs. If it fails, the main bootloader never starts.
**Simple:** Before a big concert, a crew sets up the stage so the main band has somewhere to play.

### U-Boot
**Meaning:** A widely used open-source bootloader for embedded Linux with shell, env and image loading.
**Usage:** "U-Boot's `bootm` loads the kernel at the address in the header."
**Related:** bootloader, environment, kernel load
**Plain:** A widely used free bootloader for small Linux devices. It offers a command prompt, stored settings, and ways to load a system image.
**Simple:** A train station's main dispatcher picks which train leaves, and staff can type orders at its control desk.

### fastboot
**Meaning:** An Android bootloader protocol (host tool + device side) for flashing partitions.
**Usage:** "fastboot flashed the `boot` partition without a recovery menu."
**Related:** bootloader, Android, flashing
**Plain:** An Android method for writing new images to a phone's storage sections, made of a computer program and matching code on the phone.
**Simple:** You hold a button while plugging a phone into a laptop. The laptop then writes a fresh system onto one storage section.

### recovery image
**Meaning:** A bootable image environment used to update/repair the main system.
**Usage:** "The recovery image carries its own updater and signature check."
**Related:** bootloader, update package, verified boot
**Plain:** A separate bootable system kept on a device, used to install updates or fix the main system when it is broken.
**Simple:** A spare key hidden in the garden lets you get back inside when the front door lock jams.

### update package (OTA package sense)
**Meaning:** The vendor file delivering new firmware, often signed containers of partition images.
**Usage:** "The update package is a signed zip of partition payloads."
**Related:** signature, extraction, OTA
**Plain:** The file a device maker sends to deliver new firmware, often a signed bundle containing images for each storage section.
**Simple:** A sealed parcel with the maker's stamp holds a new part for every room. The house checks the stamp before using them.

### header (firmware header)
**Meaning:** Metadata prepended to an image: magic, load address, entry, size, checksum/signature.
**Usage:** "The firmware header's load address tells the bootloader where to copy the image."
**Related:** load address, checksum, signature
**Plain:** Information placed at the start of a firmware image: an identifying code, where to load it, where to start, its size, and a check value or signature.
**Simple:** A shipping label on a parcel shows the sender, the destination, the weight and an official stamp.

### load address
**Meaning:** The memory address an image expects to run from (or be copied to).
**Usage:** "Set the load address from the header so the vector table matches."
**Related:** flat binary, relocation, entry point
**Plain:** The memory location where an image expects to be placed and run from. If loaded elsewhere, its internal references may point to the wrong places.
**Simple:** A jigsaw puzzle piece only fits in its one spot; put it elsewhere and the picture doesn't line up.

### reset handler
**Meaning:** The handler executed after reset; typically copies data, zeroes BSS, then calls `main`.
**Usage:** "The reset handler's copy loop defines both `.data` sections at once."
**Related:** vector table, startup code, CRT
**Plain:** The code that runs right after a chip resets. It usually copies starting values into memory, clears another area to zero, and then calls the main program.
**Simple:** When a teacher walks into class, they wipe the board, hand out worksheets, then say "Begin".

### startup code
**Meaning:** Assembly/CRT before `main`: stacks, data copy, BSS zeroing, constructors, then C entry.
**Usage:** "Startup code zeroes BSS before any C runs: inputs there are not garbage."
**Related:** reset handler, CRT, .data/.bss
**Plain:** Low-level code that runs before the program's main function: it sets up memory for running, copies starting values, clears unused areas to zero, then starts the main program.
**Simple:** Before a race starts, the officials set the lanes, place the runners and clear the track, then fire the starting gun.

### RTOS
**Meaning:** A real-time operating system (FreeRTOS, Zephyr, ThreadX) scheduling tasks with deadlines.
**Usage:** "The RTOS tick drives every task; the main loop sense is meaningless here."
**Related:** task, scheduler, FreeRTOS, Zephyr
**Plain:** A real-time operating system: a small core that runs several jobs on a device and decides which runs when, so time-critical jobs can finish within their deadlines.
**Simple:** A kitchen manager makes sure the burgers flip exactly on time, even while other cooks chop vegetables.

### FreeRTOS
**Meaning:** A popular small RTOS kernel for microcontrollers.
**Usage:** "FreeRTOS task stacks sit in one heap; overflow corrupts the next task."
**Related:** RTOS, task stack, heap
**Plain:** A popular small real-time operating system core for tiny computer chips (microcontrollers), used to run several jobs on one device.
**Simple:** A widely used set of kitchen rules lets a tiny food truck juggle grilling, frying and taking orders.

### Zephyr
**Meaning:** A scalable open-source RTOS with device-tree configuration.
**Usage:** "Zephyr's devicetree in the image names every peripheral address."
**Related:** RTOS, device tree, driver
**Plain:** A free real-time operating system that works on devices of many sizes. Its hardware setup is described in a structured settings file (a device tree).
**Simple:** One set of house rules that works for a cabin or a mansion, with a floor plan listing every room.

### task (RTOS task/thread)
**Meaning:** An independent execution context with its own stack, scheduled by priority/blocking.
**Usage:** "The comms task blocks on a queue the sensor task fills."
**Related:** RTOS, scheduler, stack
**Plain:** An independent job on a device, with its own private working memory. The system decides when it runs based on its importance and whether it is waiting.
**Simple:** In a restaurant, one waiter only takes orders, and waits beside the kitchen until a dish is ready to carry.

### scheduler (RTOS scheduler)
**Meaning:** The component choosing which ready task runs based on priority and blocking.
**Usage:** "The scheduler switches on a semaphore from the interrupt."
**Related:** RTOS, task, context switch
**Plain:** The part of a real-time system that picks which ready job runs next, based on importance and which jobs are waiting for something.
**Simple:** A referee decides which player takes the next turn, always choosing the most important one who is ready.

### context switch
**Meaning:** Saving one task/interrupt context and restoring another.
**Usage:** "A context switch on every tick makes the trace look like noise."
**Related:** scheduler, exception, stack
**Plain:** Saving the exact state of one running job and restoring the saved state of another, so the processor can move between them and later continue where each left off.
**Simple:** You bookmark your book, then pick up your homework exactly where you stopped yesterday.

### ISR (interrupt service routine)
**Meaning:** The handler run on hardware interrupt, doing minimal urgent work then deferring.
**Usage:** "The ISR only timestamps and queues; the real work is in the task."
**Related:** interrupt, vector table, deferred work
**Plain:** The short piece of code that runs when hardware signals an urgent event. It does the bare minimum quickly and hands the rest of the work to a normal job.
**Simple:** When the doorbell rings, you grab the parcel and put it on the table. Opening it can wait.

### interrupt (embedded sense)
**Meaning:** Hardware signalling demanding immediate handler execution, preempting tasks.
**Usage:** "That interrupt fires 1,000 times a second; the handler must stay tiny."
**Related:** ISR, NVIC, vector
**Plain:** A hardware signal that demands immediate attention, pausing whatever job is running so a special handler can deal with the event first.
**Simple:** While you read, the kettle whistles. You stop mid-sentence, turn it off, then go back to your page.

### NVIC (nested vectored interrupt controller)
**Meaning:** ARM Cortex-M hardware managing interrupt priorities and pending/enabled state.
**Usage:** "NVIC priority registers are the first thing a fault corrupts."
**Related:** interrupt, Cortex-M, priority
**Plain:** A hardware part in many small ARM chips that tracks which urgent hardware signals are switched on, which are waiting, and how important each is.
**Simple:** A hospital receptionist keeps a list of waiting patients and sends the most urgent case in first.

### peripheral (memory-mapped peripheral)
**Meaning:** Hardware registers mapped into the address space, read/written like memory.
**Usage:** "Write the peripheral's control register and the timer starts."
**Related:** MMIO, register map, driver
**Plain:** A piece of hardware, such as a timer, whose control settings appear at memory addresses, so the processor controls it just by reading and writing those addresses.
**Simple:** Flipping a switch on a wall panel turns on the porch light. The panel looks like any other set of switches.

### MMIO (memory-mapped I/O)
**Meaning:** Treating device registers as memory locations for CPU access.
**Usage:** "MMIO offsets in the struct match the datasheet's register map."
**Related:** peripheral, register, driver
**Plain:** Treating a device's control settings as ordinary memory locations, so the processor talks to the hardware using the same reads and writes it uses for memory.
**Simple:** Leaving a note in a certain mailbox slot tells the gardener what to do, just like posting any letter.

### register map
**Meaning:** The documented layout of a peripheral's registers and bit fields.
**Usage:** "Diff the code's constants against the register map to name functions."
**Related:** MMIO, datasheet, driver
**Plain:** The official layout showing where each control setting of a hardware part lives and what each bit within it means.
**Simple:** A guide for a TV remote labels every button and says what pressing each one does.

### datasheet
**Meaning:** The vendor document specifying a chip's registers, timings and electrical limits.
**Usage:** "The datasheet's errata sheet explains the double-read workaround."
**Related:** register map, vendor docs, hardware
**Plain:** The chip maker's document listing a chip's control settings, timing rules and electrical limits.
**Simple:** The manual for a blender lists every button, how long to run it, and the most it can safely handle.

### JTAG
**Meaning:** The IEEE 1149.1 debug/test interface giving boundary scan and CPU halt/step/memory access.
**Usage:** "JTAG halted the CPU mid-boot before any firmware ran."
**Related:** SWD, boundary scan, OpenOCD, embedded debugging
**Plain:** A standard test connection on chips and boards that lets tools stop the processor, step through it one instruction at a time, read memory, and check board wiring.
**Simple:** A mechanic plugs a cable into the car's service port and can freeze the engine's computer to look inside.

### SWD (serial wire debug)
**Meaning:** ARM's two-wire (SWDIO/SWCLK) debug protocol, JTAG's smaller sibling.
**Usage:** "SWD needs only two pins, which is why the board exposes just pads."
**Related:** JTAG, Cortex-M, OpenOCD
**Plain:** ARM's smaller debug connection that needs only two wires, doing much of what the larger JTAG connection does.
**Simple:** A repair shop pauses a gadget through a tiny two-pin port, just like it would through the bigger many-pin port.

### SWO (serial wire output)
**Meaning:** ARM debug trace output pin carrying ITM messages to a host probe.
**Usage:** "SWO trace printed the fault address without a halt."
**Related:** ITM, trace, debugging
**Plain:** An ARM chip pin that sends out trace messages from the running program to a connected debugging tool, without stopping the processor.
**Simple:** A runner shouts updates to a coach on the sideline while still running, never stopping the race.

### OpenOCD
**Meaning:** Open-source on-chip debugger talking to JTAG/SWD probes for many targets.
**Usage:** "OpenOCD scripted the flash erase and load in one command."
**Related:** GDB, JTAG, SWD, probe
**Plain:** A free tool that lets a computer talk to many kinds of chips through a debug adapter, to stop, inspect and load programs onto them.
**Simple:** A universal remote that works with many TV brands once you plug in the right adapter.

### probe (debug probe)
**Meaning:** The USB host-side adapter (ST-Link, J-Link, CMSIS-DAP) bridging PC tools to the target debug port.
**Usage:** "The probe's firmware version limits the supported chips."
**Related:** OpenOCD, JTAG, SWD
**Plain:** A small USB adapter that connects debugging programs on a computer to the debug port on a chip or board.
**Simple:** A travel adapter lets your laptop plug into a wall outlet in another country.

### ST-Link / J-Link / CMSIS-DAP
**Meaning:** Common commercial/open debug probes speaking to ARM targets.
**Usage:** "A CMSIS-DAP probe works with OpenOCD out of the box."
**Related:** probe, OpenOCD, SWD
**Plain:** Common debug adapters, some commercial and one an open standard, used to connect a computer to ARM-based chips for debugging and loading programs.
**Simple:** Different brands of game controller adapters all let you plug a controller into the same console.

### boundary scan
**Meaning:** JTAG's ability to test board interconnects pin-by-pin without running the CPU.
**Usage:** "Boundary scan proved the solder joint, not the firmware, was at fault."
**Related:** JTAG, board test, hardware debug
**Plain:** A JTAG feature that tests the wiring between chips on a board one pin at a time, without running any program on the processor.
**Simple:** An electrician checks each wire in a house one at a time with a tester, without turning on any lights.

### UART console
**Meaning:** A serial console (often 115200 8N1) showing boot logs and an interactive shell.
**Usage:** "The UART console pauses at a bootloader prompt we can type into."
**Related:** serial, boot log, console shell
**Plain:** A text connection over a simple serial link, showing a device's startup messages and often a command prompt you can type into.
**Simple:** A cable to a vending machine's back panel shows its startup messages, and you can type commands to it.

### serial console (boot log)
**Meaning:** Text output from early boot on UART, the first window into a device.
**Usage:** "The serial console dies after the kernel starts: the driver muxes it away."
**Related:** UART, boot log, bootloader
**Plain:** Text messages a device prints over a serial connection while starting up, often the first view into what the device is doing.
**Simple:** When a robot toy turns on, it says "checking arms, checking wheels" before it starts playing.

### baud rate
**Meaning:** Serial signalling speed (bits/sec); mismatch garbles the console.
**Usage:** "Wrong baud rate turns the boot log into confetti."
**Related:** UART, serial, framing
**Plain:** How fast bits are sent over a serial connection, in bits per second. Both ends must use the same speed, or the received text comes out garbled.
**Simple:** One friend speaks fast and the other listens expecting slow speech, so every word sounds like nonsense.

### logic analyzer
**Meaning:** A tool capturing digital signals (SPI/I2C/UART lines) timing-by-timing.
**Usage:** "A logic analyzer showed the chip selects twice per transfer."
**Related:** SPI, I2C, protocol RE, oscilloscope
**Plain:** A tool that records the on/off signals on several wires at once with precise timing, so you can see exactly what chips sent to each other and when.
**Simple:** A slow-motion camera filming a row of blinking lights, so you can replay exactly which flashed and when.

### oscilloscope (scope)
**Meaning:** An instrument measuring analogue voltage over time, used for signals/power.
**Usage:** "The scope showed clock ringing at the top of every edge."
**Related:** logic analyzer, signal integrity, hardware
**Plain:** An instrument that measures how a voltage rises and falls over time and draws it as a wave, used to inspect signals and power.
**Simple:** A heart monitor draws a wavy line showing each heartbeat's shape and how it changes over time.

### SPI (serial peripheral interface, bus sense)
**Meaning:** A synchronous serial bus (MOSI/MISO/SCLK/CS) connecting flash and peripherals.
**Usage:** "SPI flash reads use opcode `0x03` then a 24-bit address."
**Related:** flash, logic analyzer, bus
**Plain:** A simple wiring scheme where a chip talks to memory chips and other parts using a shared clock signal, separate send and receive wires, and a line choosing which part listens.
**Simple:** A teacher points at one student, and they trade notes back and forth with every metronome click while the rest stay quiet.

### I2C
**Meaning:** A two-wire (SCL/SDA) multi-device bus with 7/10-bit addresses and ACK/NACK.
**Usage:** "I2C scans found the EEPROM at 0x50 before we read it."
**Related:** bus, EEPROM, logic analyzer
**Plain:** A two-wire connection shared by many devices. Each device has an address, and the listener answers yes or no to confirm it got each piece of data.
**Simple:** On a shared walkie-talkie channel, you say a friend's name, they reply "got it" after each message.

### CAN bus (Controller Area Network)
**Meaning:** A differential multi-master bus common in automotive/industrial systems. Frames carry an 11-bit or 29-bit ID that names the message, not an address.
**Usage:** "CAN frames at 500 kbit/s carry the motor commands."
**Related:** protocol RE, arbitration, transceiver
**Plain:** A shared wiring network in cars and factories where any device may send. Each message carries a label saying what it is about, rather than who should receive it.
**Simple:** In a car, the brake pedal announces "braking now!" on a shared line, and the brake lights, listening for that message, turn on.

### DMA (direct memory access)
**Meaning:** Hardware moving data between peripherals and memory without the CPU per byte.
**Usage:** "DMA fills the ring buffer; the CPU only sees complete frames."
**Related:** peripheral, interrupt, buffer
**Plain:** Hardware that copies data between a device and memory by itself, so the main processor does not have to move each byte.
**Simple:** A conveyor belt carries boxes from the truck to the shelf, so the store clerk is free to help customers.

### watchdog timer
**Meaning:** Hardware that resets the device unless software periodically refreshes ("kicks") it.
**Usage:** "The watchdog resets in 2 s if the main loop starves too long."
**Related:** timer, reset, reliability
**Plain:** A hardware timer that resets the device unless the software regularly refreshes it. If the software freezes and stops refreshing, the device restarts.
**Simple:** A dead man's handle on a train: if the driver stops pressing it, the train stops automatically.

### brown-out / power-on reset (POR)
**Meaning:** Hardware reset behaviour when supply ramps/dips; affects what memory holds at boot.
**Usage:** "A brown-out left RAM half-initialized; only POR gave a clean start."
**Related:** reset, voltage, boot
**Plain:** Hardware reset that happens when power first comes on or dips too low. It affects what memory holds at startup, since a dip may leave some data half-cleared.
**Simple:** Lights flicker during a storm, and the alarm clock restarts blinking 12:00, unsure what time it was.

### secure boot
**Meaning:** A chain where ROM verifies each stage's signature before executing it.
**Usage:** "Secure boot rejects our patched stage2 until the hash chain is rebuilt."
**Related:** bootloader, signature chain, trust anchor
**Plain:** A startup chain where built-in chip code checks the digital signature of each next stage before running it, so only approved software can start.
**Simple:** At each door in a building, a guard checks your badge before letting you through to the next room.

### trust anchor / root of trust
**Meaning:** The immutable key/hash in ROM anchoring all later signature verification.
**Usage:** "The root of trust is a public-key hash burned into e-fuses."
**Related:** secure boot, e-fuse, signature
**Plain:** A key or fingerprint permanently stored in the chip that cannot be changed. Every later signature check traces back to it.
**Simple:** A school's master stamp, locked in the principal's safe, is what every hall pass is checked against.

### e-fuse (one-time programmable)
**Meaning:** Fuses blown once to set keys, debug lock state and permanent configuration.
**Usage:** "Blowing the security e-fuse permanently disabled JTAG."
**Related:** secure boot, debug lock, OTP
**Plain:** Tiny switches in a chip that can be set only once, permanently. They store keys, lock debugging access, and fix other settings for good.
**Simple:** Snapping off a plastic tab on a cassette tape stops anyone recording over it again.

### debug lock (readout protection)
**Meaning:** Chip protection disabling debug/memory readout (e.g. RDP levels on STM32).
**Usage:** "Debug lock at level 2 erases flash if you try to downgrade it."
**Related:** RDP, JTAG, readout protection
**Plain:** A chip protection that turns off debugging access and stops anyone reading the chip's memory from outside. Some chips offer several strength levels.
**Simple:** A diary with a lock: you can see the cover, but nobody can read the pages without the key.

### readout protection (RDP)
**Meaning:** Vendor mechanisms preventing debug access to internal flash/memory.
**Usage:** "Readout protection is why the SWD port answers but refuses memory reads."
**Related:** debug lock, SWD, flash
**Plain:** Chip maker features that stop debugging tools from reading the chip's internal flash or memory, keeping the stored program private.
**Simple:** A shop window lets you see the safe, but the safe door stays shut when anyone asks to look inside.

### fault injection (hardware sense)
**Meaning:** Disturbing power/clock/EM/laser to make a chip misbehave or skip checks.
**Usage:** "Fault injection skipped the signature compare: one glitch, one boot."
**Related:** glitching, voltage, secure boot bypass
**Plain:** Deliberately disturbing a chip's power, timing signal, electromagnetic field or laser light so it makes mistakes, such as skipping a security check. Defenders test chips this way to find weaknesses.
**Simple:** Bumping a vending machine at just the right moment makes it skip a step. Makers test this to build sturdier machines.

### voltage glitching
**Meaning:** Briefly dropping/changing supply voltage to induce faults in execution.
**Usage:** "Voltage glitching at the compare instruction flipped the branch outcome."
**Related:** fault injection, clock glitching, bypass
**Plain:** Briefly dropping or changing a chip's power supply so it makes an error while running instructions. Designers study this to make chips resist it.
**Simple:** A lamp flickers for a blink and a calculator, mid-sum, shows a wrong answer.

### clock glitching
**Meaning:** Disturbing the clock (extra/altered edges) to corrupt an instruction's execution.
**Usage:** "Clock glitching made the double-fetch compare read stale data."
**Related:** fault injection, timing, hardware
**Plain:** Disturbing the timing signal that paces a chip, adding or bending ticks, so one instruction runs wrongly. Designers study this to make chips resist it.
**Simple:** A drummer suddenly speeds up one beat and the dancers stumble on that single step.

### side-channel (hardware sense)
**Meaning:** Information leaked via power, EM, or timing observable outside the chip.
**Usage:** "A side-channel power trace recovered the key byte by byte."
**Related:** power analysis, EM, DPA
**Plain:** Information that leaks out of a chip through things measurable from outside, such as how much power it uses, the signals it gives off, or how long it takes.
**Simple:** A safe-cracker in a movie hears tiny clicks as the dial turns, learning the code without seeing it.

### power analysis (DPA/CPA)
**Meaning:** Inferring secrets from a chip's power consumption correlations (differential/correlation PA).
**Usage:** "Power analysis averaged out the noise and the key emerged."
**Related:** side-channel, trace, statistics
**Plain:** Working out secrets from patterns in how much power a chip uses while working, by comparing many measurements to find matches with possible secret values.
**Simple:** You guess which song a neighbor plays by how their lights dim with each bass beat, over many nights.

### hardware trojan / backdoor (firmware sense)
**Meaning:** Hidden functionality deliberately embedded in hardware/firmware beyond spec.
**Usage:** "The undocumented command is effectively a firmware backdoor."
**Related:** hidden command, undocumented feature, trust
**Plain:** Hidden features deliberately built into hardware or firmware that go beyond what was officially described, often giving secret access or control.
**Simple:** A toy robot has a secret button combination, not in the manual, that unlocks every setting.

### hidden command (undocumented command)
**Meaning:** A capability present but absent from documentation (AT commands, debug shell verbs).
**Usage:** "A hidden factory command dumped the calibration partition."
**Related:** enumeration, UART console, backdoor
**Plain:** A device or program accepts a command that its manual never mentions. The feature works, but only people who discover it know it exists.
**Simple:** A TV remote has a secret button combo, not in the booklet, that opens a menu showing the screen's settings.

### factory mode / service mode
**Meaning:** A restricted test/calibration mode reached via codes, pins or commands.
**Usage:** "Factory mode exposes the radio test commands the manual omits."
**Related:** hidden command, calibration, service menu
**Plain:** A device has a locked test mode for factory or repair work. Reaching it needs a special code, a contact on the board, or a command, and it unlocks tests normal users can't run.
**Simple:** A repair shop types a secret number sequence into a phone, and a plain testing menu appears that customers never see.

### calibration data
**Meaning:** Per-unit measured adjustments (radio, sensors, display) stored in a dedicated area.
**Usage:** "Calibration data is per-device; flashing another unit's copy breaks the radio."
**Related:** factory partition, NVRAM, per-device
**Plain:** Each single device is measured at the factory, and its own small correction values are saved in a reserved storage spot. Its radio, sensors or screen use them to work accurately.
**Simple:** Two kitchen scales from one factory each store their own tiny correction, so both show exactly 100 grams for the same apple.

### NVRAM / preserved settings area
**Meaning:** Non-volatile storage for settings/keys surviving updates, separate from code partitions.
**Usage:** "NVRAM survives the OTA; the keys never leave that partition."
**Related:** calibration data, settings, partition
**Plain:** A storage area that keeps settings and secret keys even with the power off. It sits apart from the program code, so updating the software leaves it untouched.
**Simple:** Your router updates itself overnight, yet in the morning your Wi-Fi name and password are still there, kept in a separate drawer.

### device tree (DTB sense)
**Meaning:** A structured hardware description (often flattened blob) the kernel parses at boot.
**Usage:** "The device tree blob names the UART address the driver then uses."
**Related:** Zephyr, kernel, hardware description
**Plain:** A structured file that describes a board's hardware: which parts exist and where to reach them. The core of the operating system reads it at startup to know what it is running on.
**Simple:** Before setting up, a new stage crew reads a floor plan saying where each light and speaker sits and which switch controls it.

### kernel (embedded Linux sense)
**Meaning:** The OS kernel image loaded by the bootloader, configured for the board.
**Usage:** "The kernel config inside the image lists every driver built in."
**Related:** bootloader, device tree, rootfs
**Plain:** The core of the operating system, packed as one file. The startup program loads it, and it is built with settings and drivers chosen for that specific circuit board.
**Simple:** A smart doorbell powers on, and its starter program loads the main brain made just for that doorbell's parts.

### rootfs (root filesystem)
**Meaning:** The filesystem mounted as `/` after boot, holding userland binaries and config.
**Usage:** "The rootfs is SquashFS mounted read-only; `/etc` comes from an overlay."
**Related:** embedded filesystem, overlayfs, SquashFS
**Plain:** After the device starts, a filesystem is attached as the top folder "/". It holds the everyday programs and settings files the device runs.
**Simple:** A smart speaker finishes starting up and opens its main folder, holding its music app, settings file and every other program it uses.

### init (init system sense)
**Meaning:** The first user process (PID 1) starting services on embedded Linux.
**Usage:** "init bind-mounts the writable overlay before any service starts."
**Related:** rootfs, services, boot
**Plain:** The very first ordinary program the operating system starts (process number 1). It then starts all the other background services the device needs.
**Simple:** A router powers up, and one starter program wakes first, then switches on the Wi-Fi service, the web page and the clock.

### userspace binary (embedded sense)
**Meaning:** Programs/filesystem binaries run under the embedded OS, often statically linked.
**Usage:** "The userspace binaries are musl-static, so no library extraction is needed."
**Related:** static linking, rootfs, ELF
**Plain:** The ordinary programs stored on a device's filesystem and run by its operating system. On small devices they often carry all their helper code built in.
**Simple:** Inside a smart thermostat, the program that shows the temperature screen is a separate file the device runs, like an app on a phone.

### statically linked binary (firmware sense)
**Meaning:** A binary with libraries built in: portable across rootfs versions, larger.
**Usage:** "Static linking made the extracted binary run on the host directly."
**Related:** dynamic linker, ELF, extraction
**Plain:** A program with all the shared helper code it needs packed inside itself. The file gets bigger, but it runs on other systems without needing their matching helper files.
**Simple:** A camping kit packs its own stove, pot and fuel, so it works anywhere, though the bag weighs more.

### musl / uClibc (embedded libc)
**Meaning:** Small C libraries for embedded Linux replacing glibc in many firmwares.
**Usage:** "musl's `printf` differs from glibc's in one edge case the parser hits."
**Related:** statically linked, libc, ELF
**Plain:** Small versions of the basic helper library (libc) that C programs use, chosen for devices with little space instead of the larger glibc. Some small behaviors can differ.
**Simple:** A pocket dictionary replaces the big one on a small device, but a few rare words are explained a little differently.

### MCU (microcontroller unit)
**Meaning:** A single chip with CPU, flash, RAM and peripherals (Cortex-M class parts).
**Usage:** "The MCU has 512 KB flash and no MMU: everything is flat."
**Related:** Cortex-M, SoC, bare metal
**Plain:** One small chip that holds a processor, storage for its program, working memory, and connections to sensors and buttons. Microwaves, toys and remote controls run on them.
**Simple:** A microwave's single tiny chip reads the keypad, counts down the timer and switches the light on, all by itself.

### SoC (system on chip)
**Meaning:** A chip integrating application CPU, peripherals and often radios/accelerators.
**Usage:** "The SoC boots a hardened ROM loader before any Linux code."
**Related:** MCU, bootloader, secure boot
**Plain:** One chip that combines a main processor powerful enough for apps, many hardware controllers, and often radios or graphics helpers. Phones and tablets are built around one.
**Simple:** Inside a phone, one chip runs the apps, talks to Wi-Fi, handles the camera and draws the screen.

### bare metal
**Meaning:** Software running directly on hardware with no OS beneath it.
**Usage:** "Bare metal startup jumps from reset handler straight to `main`."
**Related:** startup code, RTOS, vector table
**Plain:** Software that runs directly on the hardware, with no operating system underneath managing things for it.
**Simple:** A toy robot's program starts the instant you switch it on and moves the motors itself, with nothing else running in between.

### memory map (embedded sense)
**Meaning:** The fixed address layout: flash, RAM, peripherals, aliases and stack placement.
**Usage:** "The memory map puts the stack at the top of SRAM, growing down."
**Related:** linker script, load address, peripheral
**Plain:** A fixed layout saying which address ranges belong to program storage, working memory, and hardware controls, plus where the stack (the scratch area for function calls) sits.
**Simple:** A building directory lists floor 1 as storage, floor 2 as offices, floor 3 as the control room, and never changes.

### linker script
**Meaning:** The build file placing sections at addresses and defining symbols like stack top.
**Usage:** "The linker script overlaps `.data` into RAM: copy the map from it."
**Related:** memory map, sections, load address
**Plain:** A build file that tells the build tools where in memory each part of the program goes, and defines names for key addresses such as the top of the stack.
**Simple:** A moving plan says: books go on shelf A, clothes in closet B, and the spare key hangs on hook 3.

### sections (.data/.bss in embedded)
**Meaning:** In flash, `.data` holds initial values; in RAM it holds live copies, with `.bss` zeroed.
**Usage:** "Sections in the image: `.text` in flash, `.data` copied, `.bss` cleared."
**Related:** startup code, reset handler, linker script
**Plain:** Program storage keeps the starting values of variables (.data). At startup they are copied into working memory to be used and changed, while variables with no starting value (.bss) are set to zero.
**Simple:** A teacher copies starting scores from a notebook onto the whiteboard, and every student without a score gets a zero.

### heap (embedded sense)
**Meaning:** A small fixed RAM pool for dynamic allocation, sized at link/configuration time.
**Usage:** "The heap is 16 KB inside a 96 KB RAM: fragmentation is a real bug class."
**Related:** RTOS, malloc, stack vs heap
**Plain:** A small, fixed pool of working memory that a program borrows from and returns while running. Its size is set when the program is built or configured, not grown later.
**Simple:** A lunch tray holds only twelve cups; kids take and return cups all day, and the tray never gets bigger.

### stack (embedded sense)
**Meaning:** A fixed region per task/thread/interrupt growing down from a configured top.
**Usage:** "The stack watermark shows the sensor task peaks at 80 percent."
**Related:** RTOS task, overflow, watermark
**Plain:** A fixed memory area that each task or interrupt (an urgent signal handler) gets for its short-term notes. It starts at a set top address and fills downward.
**Simple:** Each chef gets a short shelf for notes, filling from the top down; a busy chef may run out of shelf.

### stack watermark
**Meaning:** The deepest stack usage observed, used to size task stacks safely.
**Usage:** "A stack watermark at 95 percent means the next feature crashes."
**Related:** stack, RTOS, sizing
**Plain:** A record of the deepest point a task's stack has ever reached. Developers use it to choose a stack size that is big enough with room to spare.
**Simple:** A bathtub leaves a ring at the highest the water ever reached, showing how big the tub really needs to be.

### stack overflow (embedded sense)
**Meaning:** A task/interrupt writing past its stack into adjacent memory, often silently corrupting.
**Usage:** "A stack overflow corrupted the neighbouring task's control block."
**Related:** stack, guard, MPU
**Plain:** A task or interrupt uses more than its stack space and writes past the end into neighboring memory. This often damages other data without any immediate warning.
**Simple:** A shelf overflows onto the neighbor's shelf, and their recipe card gets covered with your notes without anyone noticing.

### MPU (memory protection unit)
**Meaning:** Cortex-M hardware enforcing per-region permissions for tasks/stacks.
**Usage:** "The MPU faults the moment a task writes outside its stack."
**Related:** MMU, protection, fault handler
**Plain:** A hardware part in small chips that sets rules for memory regions, such as read-only or off-limits for a task. Breaking a rule triggers a fault right away.
**Simple:** A shared office gives each person a locked drawer; an alarm sounds the moment someone opens a drawer that isn't theirs.

### MMU (memory management unit)
**Meaning:** Hardware translating virtual to physical addresses for protected/virtual-memory systems.
**Usage:** "The MMU lets Linux map the same RAM twice with different permissions."
**Related:** MPU, paging, virtual memory
**Plain:** Hardware that translates the addresses a program uses into real memory locations. This lets each program have its own protected view of memory.
**Simple:** Every hotel guest's key says "Room 1", but the front desk sends each guest to a different real room.

### fault handler (HardFault sense)
**Meaning:** The Cortex-M handler for serious faults; its frame is gold for debugging.
**Usage:** "The HardFault frame shows the stacked PC at the bad instruction."
**Related:** Cortex-M, exception frame, debugging
**Plain:** Code a small chip runs when a serious error happens. The registers (the chip's tiny working slots) it saves show what the chip was doing, which helps find the bug.
**Simple:** When a toy crashes, it freezes and saves a snapshot of exactly which step it was on, so the maker can see what broke.

### exception frame (stacked registers)
**Meaning:** Registers saved on the stack when an exception/interrupt is taken.
**Usage:** "Read the exception frame to recover the registers at fault time."
**Related:** fault handler, context switch, ISR
**Plain:** When an interrupt or error happens, the chip saves its current working values (registers) onto the stack. Reading them shows the exact state at that moment.
**Simple:** Before answering the doorbell, you jot down your page, line and pen color so you can pick up exactly where you stopped.

### semihosting
**Meaning:** ARM debug I/O letting target code call host file/console functions through the debug probe.
**Usage:** "Semihosting printed logs before the UART driver existed."
**Related:** probe, debugging, BSP
**Plain:** A debugging feature for ARM chips that lets code on the device use the connected computer's console or files, passing requests through the debugging cable.
**Simple:** A tiny gadget with no screen sends its messages through the testing cable, and they pop up on your laptop screen.

### BSP (board support package)
**Meaning:** Vendor code initializing a specific board: clocks, pins, drivers, boot config.
**Usage:** "The BSP sets the pin mux before the UART driver can run."
**Related:** startup code, driver, board init
**Plain:** Code from the board maker that sets up one specific board at startup: its clock speeds, pin roles, hardware drivers and boot settings.
**Simple:** A new tablet comes with a setup kit that tells it which button is which and how fast its parts should run.

### driver (hardware driver)
**Meaning:** Code operating a peripheral via its registers/known protocol.
**Usage:** "The driver polls a status bit instead of taking the interrupt."
**Related:** MMIO, register map, peripheral
**Plain:** Code that operates a piece of hardware by writing and reading its control settings, following the way that hardware expects to be talked to.
**Simple:** A printer program knows the printer's exact signals, so clicking Print turns your document into paper.

### polling vs. interrupt-driven
**Meaning:** Looping on a status bit vs. being notified by an interrupt; a core embedded trade-off.
**Usage:** "Polling burns the idle loop here; the interrupt version sleeps."
**Related:** ISR, idle task, scheduler
**Plain:** Polling means code keeps checking a status flag in a loop; interrupt-driven means the hardware signals when something happens, letting the processor rest. The choice trades simplicity against wasted effort.
**Simple:** You keep opening the front door to look for the mail carrier, or you sit down and wait for the doorbell.

### idle task
**Meaning:** The lowest-priority task run when nothing else is ready; may sleep the CPU.
**Usage:** "The idle task kicks the watchdog and enters sleep mode."
**Related:** scheduler, watchdog, low power
**Plain:** The idle task runs only when no higher priority work is ready. It can let the processor rest until something needs attention.
**Simple:** A sensor is waiting for its next reading. With nothing else ready, the idle task lets the processor sleep until the timer rings.

### low-power mode (sleep/stop/standby)
**Meaning:** Chip states trading responsiveness for power savings, with different wake sources.
**Usage:** "Stop mode keeps RAM but loses the RTC domain on this part."
**Related:** clock, wakeup, PMU
**Plain:** Chip states that save power by switching off more of the chip. Deeper states save more but take longer to wake up and respond to fewer wake-up signals.
**Simple:** A phone dims its screen, then locks, then shuts down; each saves more battery but takes longer to come back.

### clock tree (clock configuration)
**Meaning:** The PLL/prescaler network deriving every peripheral clock from a source.
**Usage:** "The clock tree multiplies 8 MHz to 168 MHz for the core."
**Related:** PLL, peripheral, startup
**Plain:** A network of circuits that takes one starting clock signal and speeds it up or divides it down, giving every part of the chip its own correct ticking speed.
**Simple:** One drummer sets the beat; some players play twice as fast, others half as fast, all following that single drum.

### PLL (phase-locked loop)
**Meaning:** Circuitry multiplying a reference clock to a higher, stable frequency.
**Usage:** "The PLL locks during startup; code before lock must run slow."
**Related:** clock tree, startup code
**Plain:** A circuit that takes a slower reference clock signal and produces a faster one that stays steadily in step with it.
**Simple:** A metronome clicks slowly, and a drummer plays exactly four beats per click, never drifting off the rhythm.

### OTA update (over-the-air update sense)
**Meaning:** Delivering firmware remotely, with verification and rollback mechanisms.
**Usage:** "The OTA update is A/B slotted so a bad image rolls back."
**Related:** update package, rollback, verified boot
**Plain:** New device software sent remotely over a network. The device checks that the update is genuine and can return to the old version if the new one fails.
**Simple:** Your smart speaker downloads new software overnight, checks it, and if it won't start, quietly goes back to yesterday's version.

### A/B slots (seamless update)
**Meaning:** Two copies of system partitions; update writes the inactive slot, then switches.
**Usage:** "A/B slots let the phone reboot into the new build atomically."
**Related:** OTA, rollback, partition
**Plain:** A device keeps two copies of its system. An update is written into the copy not in use, then the device switches to it, keeping the old copy as backup.
**Simple:** A restaurant has two kitchens; staff set up the new menu in the empty one, then switch over at closing time.

### rollback (anti-rollback sense)
**Meaning:** Preventing installation of older (possibly vulnerable) firmware via version counters.
**Usage:** "Rollback counters in e-fuses block the downgrade attack."
**Related:** e-fuse, secure boot, version
**Plain:** Protection that stops a device from installing older device software, which may have known security holes. A stored version counter only allows the same or newer versions.
**Simple:** A ticket machine only accepts this year's tickets; last year's tickets, though once real, get refused.

### verified boot (Android sense)
**Meaning:** dm-verity-style hashing of partitions against a signed root before mounting.
**Usage:** "Verified boot refused the tampered rootfs at mount time."
**Related:** secure boot, dm-verity, hash tree
**Plain:** Before using its storage areas, the device checks their contents against a signed record from the maker. If anything was changed, it refuses to use it.
**Simple:** Before opening, a museum guard compares each painting to a signed photo list, and won't open the room if one differs.

### dm-verity
**Meaning:** Linux device-mapper integrity: block hashes in a tree verified on read against a signed root hash.
**Usage:** "dm-verity turned one flipped byte into a failed mount."
**Related:** verified boot, hash tree, rootfs
**Plain:** A Linux feature that checks each block of storage as it is read, comparing it against a tree of fingerprints whose top fingerprint is signed by the maker.
**Simple:** Each page of a book has a fingerprint, checked when you open it; one changed letter and the book won't open.

### hash tree (Merkle tree sense)
**Meaning:** A tree of hashes letting large images be verified block-by-block.
**Usage:** "The hash tree root is signed; leaf hashes verify each block on demand."
**Related:** dm-verity, verified boot, integrity
**Plain:** A tree of fingerprints: each block of data gets one, and those are combined upward into a single top fingerprint. Any block can then be checked on its own.
**Simple:** A library checks one book against its shelf label, the shelf against the room label, up to one signed building label.

### recovery partition
**Meaning:** A separate bootable partition carrying update/repair tooling independent of the main system.
**Usage:** "The recovery partition applies the update because the main slot is read-only."
**Related:** A/B, OTA, bootloader
**Plain:** A separate storage area that can start the device on its own, holding tools to install updates or repair the main system without needing it.
**Simple:** When your laptop won't start, a separate repair mode boots instead and offers to fix or reinstall the system.

### factory reset partition / misc partition
**Meaning:** Small partitions holding boot-mode flags, update commands and reset state.
**Usage:** "The misc partition's `boot-recovery` flag tells the bootloader what to load."
**Related:** partition, bootloader, recovery
**Plain:** Small storage areas holding notes for startup, like which mode to start in, pending update steps, and whether a reset was requested.
**Simple:** Before restarting, a phone leaves a sticky note saying "start in repair mode next time", and the startup program reads it.

### boot control (bootctrl / slot metadata)
**Meaning:** Metadata marking which A/B slot is active, tried, and successful.
**Usage:** "Boot control flips to the new slot only after userspace marks it good."
**Related:** A/B slots, rollback, bootloader
**Plain:** Small records saying which of the two system copies is active, whether it has been tried, and whether it started successfully.
**Simple:** A notebook tracks two kitchens: "Kitchen B in use, tried once, worked fine", so staff know which to use next.

### firmware downgrade attack
**Meaning:** Installing an older signed firmware to regain patched vulnerabilities.
**Usage:** "A firmware downgrade attack reopened the old bootloader bug."
**Related:** rollback, anti-rollback, secure boot
**Plain:** Someone installs an older, genuinely signed version of a device's software to bring back security flaws that newer versions had fixed.
**Simple:** A broken lock was replaced, but someone reinstalls the old, original lock from the same maker, and the old weakness is back.

### unsigned firmware / custom firmware
**Meaning:** Firmware lacking the vendor signature, loadable only with unlocked/weakened verification.
**Usage:** "Custom firmware needs the signature check patched or disabled."
**Related:** secure boot, unlocking, patching
**Plain:** Device software that lacks the maker's digital signature. It only runs if the device's signature check is unlocked or weakened.
**Simple:** A game console normally runs only approved discs; a homemade disc works only after the console's checker is switched off.

### bootloader unlock
**Meaning:** A vendor-sanctioned (or forced) state allowing unsigned images to boot.
**Usage:** "Bootloader unlock voids the warranty and wipes userdata for safety."
**Related:** verified boot, custom firmware, fastboot
**Plain:** A setting, usually offered by the maker but sometimes forced, that lets a device start software the maker hasn't signed.
**Simple:** A phone owner flips an official switch, the phone wipes their data, and now it will start a homemade system.

### chip ID / device ID registers
**Meaning:** Read-only registers identifying silicon revision/part, used to select code paths.
**Usage:** "The chip ID distinguishes rev B silicon, whose errata needs the workaround."
**Related:** register map, revision, errata
**Plain:** Read-only values built into a chip that tell which part and which version it is. Software reads them to choose the right way to run.
**Simple:** An app checks which phone model it's on, and turns on a special fix only for the older model with a known glitch.

### errata (silicon errata)
**Meaning:** Documented hardware bugs in a chip revision and their workarounds.
**Usage:** "The errata forces a dummy read before the second conversion."
**Related:** chip ID, workaround, datasheet
**Plain:** A list from the chip maker of known hardware bugs in a particular chip version, along with ways software can work around them.
**Simple:** A car's manual adds a note: "In this model year, press the brake twice before starting."

### workaround (hardware workaround)
**Meaning:** A software sequence avoiding a silicon erratum or quirk.
**Usage:** "The workaround stalls two cycles; without it the flag reads stale."
**Related:** errata, startup code, driver
**Plain:** A set of software steps that avoids triggering a known bug or quirk in a chip.
**Simple:** A sticky drawer only opens if you lift it slightly first, so everyone learns to lift before pulling.

### emulator (embedded sense, e.g. QEMU)
**Meaning:** A host program running firmware images for other architectures, with virtual hardware.
**Usage:** "QEMU emulation booted the kernel with a synthetic device tree."
**Related:** QEMU, virtual board, debugging
**Plain:** A program on your computer that pretends to be a different kind of processor and its hardware, so it can run device software built for that other machine.
**Simple:** Your laptop runs a pretend smart-fridge, letting the fridge's software start up on your screen.

### QEMU
**Meaning:** The standard emulator for running foreign-architecture firmware and kernels on a host.
**Usage:** "QEMU's `-kernel`/`-dtb` flags stood in for the whole board."
**Related:** emulator, kernel, device tree
**Plain:** A widely used program that pretends to be other kinds of processors and boards, so device software and operating systems built for them can run on a regular computer.
**Simple:** A developer starts a router's software on a laptop, and the laptop pretends to be the whole router.

### Unicorn engine
**Meaning:** A lightweight CPU emulator library for single functions/snippets inside analysis tools.
**Usage:** "Unicorn emulation ran the decompress function without the whole OS."
**Related:** emulation, lifting, snippet execution
**Plain:** A small library that pretends to be a processor, used inside analysis tools to run just one piece of code instead of a whole system.
**Simple:** Instead of building a whole car, a mechanic tests just the engine on a stand to see how it runs.

### firmware base address discovery (load address recovery)
**Meaning:** Working out the memory address a raw firmware image expects to be loaded at, using clues such as absolute pointers, string references, vector tables and jump tables, so a disassembler resolves references correctly.
**Usage:** "None of the string xrefs resolve; the base address is wrong, so let's check the vector table's reset pointer."
**Related:** firmware analysis, vector table, rebasing (program rebase, image rebase), cross-reference (xref)
**Plain:** Figuring out where in memory a device's software expects to sit, so that its internal references to other parts point to the right places.
**Simple:** Like finding which street a set of house directions starts from, so "third door on the left" makes sense.

### firmware rehosting (Firmadyne, FirmAE)
**Meaning:** Running firmware extracted from a device inside an emulator instead of on the original hardware, usually by emulating or stubbing missing peripherals and NVRAM, to enable dynamic analysis and fuzzing at scale. Firmadyne and FirmAE automate this for Linux-based routers.
**Usage:** "FirmAE got the router's web server up in QEMU, so we can fuzz the login page without bricking hardware."
**Related:** emulation, QEMU, firmware analysis, fuzzing
**Plain:** Running a device's built-in software on a normal computer that pretends to be that device, so it can be tested without the real hardware.
**Simple:** Like rehearsing a play in a mock-up of the theatre instead of booking the real stage.

### SVD file (CMSIS System View Description)
**Meaning:** An XML file defined by Arm's CMSIS standard that lists a microcontroller's peripherals, registers, bit fields and addresses. Loaded into a disassembler or debugger, it labels memory-mapped I/O accesses with meaningful names.
**Usage:** "Load the vendor's SVD file into Ghidra and the writes to 0x40021018 turn into RCC_APB2ENR."
**Related:** memory-mapped I/O (MMIO), microcontroller (MCU), register, firmware analysis
**Plain:** A file describing every control setting inside a small chip and where it lives, so tools can show names instead of bare numbers.
**Simple:** Like a labelled diagram of a fuse box, so you know switch seven is the kitchen lights.

### bootrom dump (mask ROM dump)
**Meaning:** Extracting the boot ROM code that is burned into a chip at manufacture and runs first at power-on. Because it cannot be updated, a dump enables analysis of the root of trust and any flaw found is permanent.
**Usage:** "Once we had a bootrom dump, the USB recovery handler bug was obvious."
**Related:** Bootrom Exploit (checkm8), secure boot, root of trust, firmware analysis
**Plain:** Copying out the very first software a chip runs when switched on. It is fixed in the chip forever, so any weakness found there can never be patched.
**Simple:** Like copying the combination engraved inside a safe's door; it can never be changed afterwards.

### CramFS (compressed ROM file system)
**Meaning:** A simple compressed read-only Linux filesystem designed for small embedded devices, found in older firmware images and unpacked with tools such as cramfsck or binwalk.
**Usage:** "binwalk found a CramFS image at 0x40000, so extract that to get the root filesystem."
**Related:** SquashFS, JFFS2, binwalk, firmware extraction
**Plain:** A compact, squeezed, read-only way of storing files on small gadgets like older routers.
**Simple:** Like a vacuum-packed suitcase: everything fits in a tiny space, but you can't add anything once sealed.

### firmware repacking (firmware modification kit)
**Meaning:** Extracting a firmware image's filesystems, modifying files such as scripts or binaries, and rebuilding the image with correct headers, sizes and checksums so the device accepts and boots it. firmware-mod-kit is a classic toolset for this.
**Usage:** "After adding telnetd we repacked the firmware and fixed the header CRC so the updater accepts it."
**Related:** firmware extraction, binwalk, checksum, SquashFS
**Plain:** Opening up a device's built-in software, changing something inside, and packing it back so the device will still accept and run it.
**Simple:** Like unpacking a hamper, swapping one item, and re-wrapping it so neatly no one notices.

### JFFS2 (Journalling Flash File System 2)
**Meaning:** A log-structured Linux filesystem for raw NOR and NAND flash that writes nodes sequentially with wear levelling and compression, common in older embedded devices and mounted for analysis via an emulated MTD device or jefferson.
**Usage:** "The config partition is JFFS2, so use jefferson to extract it rather than trying to mount it directly."
**Related:** YAFFS2, SquashFS, NAND vs NOR flash, firmware extraction
**Plain:** A way of storing files on the memory chips inside small gadgets that spreads writes around so the chip wears out evenly.
**Simple:** Like writing in a notebook page by page instead of rubbing out the same line until it tears.

### NAND OOB / ECC stripping (spare-area removal)
**Meaning:** Processing a raw NAND flash dump by removing each page's out-of-band spare bytes, which hold error-correcting codes and bad-block markers, and applying ECC, so the remaining data forms a contiguous image that extraction tools can parse.
**Usage:** "binwalk finds nothing because the dump still has OOB interleaved every 2048 bytes; strip it first."
**Related:** NAND vs NOR flash, ECC (error-correcting code), flash dump, bad block
**Plain:** Raw copies of some memory chips mix the real data with extra checking bytes after every small chunk. You remove those extras before the data makes sense.
**Simple:** Like removing the page numbers and footnotes printed between every paragraph before reading a story straight through.

### YAFFS2 (Yet Another Flash File System 2)
**Meaning:** A log-structured filesystem designed for NAND flash that stores file data with metadata tags in the spare area of each page. It was used in older Android devices and embedded systems and needs OOB-aware tools to extract.
**Usage:** "The old Android system image is YAFFS2, so dump it with the spare area intact or unyaffs will fail."
**Related:** JFFS2, NAND OOB / ECC stripping (spare-area removal), NAND vs NOR flash, firmware extraction
**Plain:** A way of storing files on a common type of memory chip, used in older Android phones, that keeps labels for each piece in a hidden side area.
**Simple:** Like storing photos with a sticky note on the back of each one saying which album it belongs to.

### SPI flash programmer (flashrom, CH341A, SOIC clip)
**Meaning:** The usual low-cost way to read or write a board's SPI flash: a programmer such as the CH341A, a clip on the chip and software such as flashrom. Check the voltage first, because 1.8 V chips can be damaged by 3.3 V.
**Usage:** "Read the chip twice with flashrom and compare the dumps before you trust the clip."
**Related:** SPI, flash dump, in-system programming, chip-off
**Plain:** A small device and a clamp that read out a memory chip directly on the board.
**Simple:** Jumper cables for a chip: clamp on, transfer, take off again.

### ChipWhisperer
**Meaning:** An open source hardware and software platform for learning and testing power analysis and glitching attacks on microcontrollers. It combines synchronous power measurement with precise clock and voltage faults.
**Usage:** "Test our bootloader on the ChipWhisperer to see whether a glitch skips the signature check."
**Related:** power analysis, voltage glitching, clock glitching, side-channel
**Plain:** A test kit for checking how chips react to power tricks and small disturbances.
**Simple:** A driving simulator that lets you practise skids before you meet real ice.

### decapping (chip decapsulation, die imaging)
**Meaning:** Removing a chip's package, usually with acid, to look at the silicon under a microscope. It is used to identify chips, read mask ROMs optically and study circuits. It needs a lab and normally destroys the part.
**Usage:** "The ROM can't be dumped electrically, so they decapped it and read the bits from photos."
**Related:** bootrom dump, chip-off, readout protection, SoC
**Plain:** Opening a chip and photographing its inside to see how it is built.
**Simple:** Slicing a fossil open to study it: very revealing, but you can't put it back.

### unblob
**Meaning:** An open source firmware extraction tool that recognises many archive, compression and file system formats and unpacks them recursively. It checks the exact start and end of each part, which gives fewer false hits than plain signature scanning.
**Usage:** "Binwalk finds a hundred fake zlib streams, try unblob on it."
**Related:** binwalk, extraction, carving, SquashFS
**Plain:** A tool that takes a firmware file apart, layer by layer, into its files.
**Simple:** Unpacking nested gift boxes until only real gifts are left.

### EDL mode (Qualcomm Emergency Download, 9008 mode)
**Meaning:** A recovery mode in the boot ROM of Qualcomm chips that accepts a signed loader over USB to read or write storage. It is meant for repairs and unbricking, and it matters for security because it runs before the normal system.
**Usage:** "The phone shows up as 9008, so it's in EDL and we can reflash it with the vendor's loader."
**Related:** ROM bootloader, fastboot, secure boot, unsigned firmware / custom firmware
**Plain:** An emergency mode in many phones that allows repairs even when nothing else starts.
**Simple:** The small hand crank that still opens a garage door when the motor is dead.

### UEFITool (UEFI image parser)
**Meaning:** An open source viewer that shows the structure of a PC firmware image: volumes, files, drivers and variables. It lets analysts search and extract single modules, for example to study a driver or compare two BIOS versions.
**Usage:** "Extract that DXE driver with UEFITool and load it in Ghidra."
**Related:** UEFI, firmware image, option ROM, binwalk
**Plain:** A program that shows what is inside a computer's start-up software and lets you take out single parts.
**Simple:** A cutaway model of a building where you can lift out each room.

### hardware hacking
**Meaning:** Studying a device at chip and board level to understand or change it: finding debug ports, reading memory chips and watching signals. It is often the way to obtain firmware that the vendor doesn't publish. Work on devices you own or may test.
**Usage:** "No firmware download anywhere, so it's hardware hacking time: open the case and find the flash."
**Related:** printed circuit board (PCB) inspection, debug header (unpopulated header), SPI flash
**Plain:** Opening a gadget and connecting to its electronics to learn how it works.
**Simple:** Taking the back off a radio and probing the parts to see what each one does.

### embedded device
**Meaning:** A product with a built-in computer for one purpose, such as a router, camera or thermostat. Reversing it means obtaining its firmware, identifying the processor and system, and often dealing with custom hardware.
**Usage:** "Most of these embedded devices run a small Linux, so we can read the file system."
**Related:** BusyBox, vendor SDK, SPI flash
**Plain:** An everyday gadget with a small computer hidden inside.
**Simple:** A smart light bulb looks like a bulb, but a tiny computer inside decides what it does.

### printed circuit board (PCB) inspection
**Meaning:** Examining a device's board to identify the processor, memory chips, radio parts and connectors and to trace how they're linked. It is the first step in hardware analysis and shows where data can be read.
**Usage:** "Photograph both sides of the PCB before you touch anything."
**Related:** chip marking, test point (test pad), multimeter and continuity test
**Plain:** Looking closely at the green board inside a gadget to see which parts it has.
**Simple:** Opening a car's hood and naming each part before you start working on the engine.

### chip marking
**Meaning:** The text printed or etched on a chip, usually a maker's logo, part number and date code. Looking up the part number gives the datasheet with pinout and memory details, though some vendors remove or relabel markings.
**Usage:** "Read the chip marking under a magnifier and find the datasheet."
**Related:** printed circuit board (PCB) inspection, SPI flash, vendor SDK
**Plain:** The small writing on a computer chip that says which part it is, so you can look it up.
**Simple:** The model plate on a washing machine leads you to the right manual.

### test point (test pad)
**Meaning:** A small exposed metal spot on a circuit board that the factory uses for testing or programming. A reverser probes them to find serial, debug or power signals when there is no connector.
**Usage:** "One of these test pads carries the serial output during boot."
**Related:** debug header (unpopulated header), multimeter and continuity test, JTAGulator
**Plain:** A tiny metal dot on a circuit board where you can touch a wire to pick up signals.
**Simple:** A doctor's stethoscope spot: a place where you can listen in from outside.

### debug header (unpopulated header)
**Meaning:** A row of holes or pins on a board, often left without a connector, that exposes a serial console, JTAG or SWD. Soldering pins there may give boot messages, a shell or access to memory, if the vendor didn't disable it.
**Usage:** "There's an unpopulated header with four holes, probably UART."
**Related:** test point (test pad), JTAGulator, root shell on a device
**Plain:** A spare socket spot that developers used while building the gadget, sometimes still working.
**Simple:** A service hatch left in the wall after construction, which may or may not be locked.

### JTAGulator
**Meaning:** An open-source hardware tool that tries combinations of connected board pins to identify which ones are JTAG or serial lines. It saves guessing on unlabeled headers, provided the voltage is set correctly.
**Usage:** "Hook the unknown pads to the JTAGulator and let it find the pinout."
**Related:** debug header (unpopulated header), test point (test pad), multimeter and continuity test
**Plain:** A small device that figures out which pins on a circuit board are the ones used for inspection.
**Simple:** Trying every key on an unlabeled key ring automatically until the right one turns.

### multimeter and continuity test
**Meaning:** Using a multimeter to find ground and supply voltage and, in continuity mode with power off, to check which points are directly connected. It maps unknown pads to chip pins before you attach anything sensitive.
**Usage:** "Do a continuity test from the header to the chip to see which pin is which."
**Related:** test point (test pad), printed circuit board (PCB) inspection, debug header (unpopulated header)
**Plain:** A handheld meter that shows voltage and whether two spots on a board are connected by a wire.
**Simple:** It beeps when both ends of the same cable are touched, so you can tell which cable is which.

### U-Boot console
**Meaning:** The interactive prompt of the U-Boot boot loader, often reachable over a serial port by interrupting startup. It may let you print settings, read memory or flash and change how the system boots, unless the vendor locked it.
**Usage:** "Interrupt the boot, and from the U-Boot console we can dump the flash."
**Related:** debug header (unpopulated header), root shell on a device, SPI flash
**Plain:** A hidden menu that appears before a gadget's system starts, where you can type commands.
**Simple:** The startup settings screen of a PC, but typed as commands.

### root shell on a device
**Meaning:** A command prompt with full administrator rights on a device, often obtained through a serial console or boot settings on your own hardware. It lets you copy files, inspect running processes and test findings from static analysis.
**Usage:** "We have a root shell over serial, so copy the binaries off and check what's listening."
**Related:** debug header (unpopulated header), BusyBox, U-Boot console
**Plain:** Full command access to a gadget, so you can see and do almost anything on it.
**Simple:** Having every key to a building, including the control room.

### default credentials
**Meaning:** Usernames and passwords set at the factory and sometimes stored in a firmware image as hashes or plain text. Analysts look for them because they expose devices that were never reconfigured, and report them to the vendor.
**Usage:** "The firmware contains default credentials in the password file, add that to the report."
**Related:** root shell on a device, firmware encryption, embedded device
**Plain:** The factory-set login that many devices ship with, which anyone who studies the software can find.
**Simple:** A new lock that every buyer receives with the code 0000.

### firmware encryption
**Meaning:** Shipping update images encrypted so they look random until the device decrypts them. Analysts then get the key or plain code from the device itself, for instance from an older unencrypted version or the boot loader.
**Usage:** "The update is all high entropy, so there's firmware encryption, check what the previous release did."
**Related:** binary visualization (entropy graph, byte plot), firmware signature check, U-Boot console
**Plain:** The software update for a gadget is scrambled so outsiders can't read it.
**Simple:** A letter in code that only the recipient's decoder can turn back into words.

### firmware signature check
**Meaning:** The device verifying a cryptographic signature before it installs or boots an image, so only vendor-signed code is accepted. It blocks modified firmware, and analysts examine how thoroughly and at which stage it's checked.
**Usage:** "We can unpack the image, but the firmware signature check rejects our rebuilt one."
**Related:** firmware encryption, checksum recalculation (fixing the checksum), U-Boot console
**Plain:** The gadget checks that an update really comes from its maker before using it.
**Simple:** A bank only honors a check with the right signature, no matter how neat the rest looks.

### vendor SDK
**Meaning:** The development kit a chip maker supplies, with drivers, network stacks and examples that make up much of a typical firmware. Matching its functions in the binary labels large parts automatically and leaves the product's own code.
**Usage:** "Build the vendor SDK with symbols and match it against the dump."
**Related:** chip marking, symbols, STM32
**Plain:** Ready-made code from a chip's maker that many gadgets are built on.
**Simple:** If you know the standard cake mix, you only need to work out what the baker added.

### SPI flash
**Meaning:** A small serial flash memory chip that holds the boot loader, firmware and settings in many devices. With a programmer or clip, you can read its contents directly, ideally while the main processor is kept from accessing it.
**Usage:** "Clip onto the SPI flash and read it twice to make sure the dumps match."
**Related:** eMMC dump, EEPROM, NOR versus NAND flash
**Plain:** A small chip that often stores a gadget's entire software, and can be copied with simple tools.
**Simple:** The memory card of a camera, except soldered to the board.

### eMMC dump
**Meaning:** A copy of a device's eMMC chip, a managed flash storage with its own controller, read in circuit or after removal. The image holds partitions and file systems that standard tools can mount unless they're encrypted.
**Usage:** "Take an eMMC dump first, then work only on the copy."
**Related:** SPI flash, NOR versus NAND flash, firmware encryption
**Plain:** A full copy of the storage chip built into a gadget.
**Simple:** Photocopying a whole notebook so you can study it without marking the original.

### EEPROM
**Meaning:** A small rewritable memory that keeps data without power, used for settings, serial numbers, calibration and sometimes passwords. Dumping it and comparing copies after changing a setting shows which bytes store what.
**Usage:** "Change the setting, dump the EEPROM again and diff the two."
**Related:** SPI flash, checksum recalculation (fixing the checksum), unknown field (unk, reserved)
**Plain:** A tiny chip that remembers a gadget's settings even when it's unplugged.
**Simple:** The sticky note inside a device that keeps your preferences while the power is off.

### BusyBox
**Meaning:** A single program that provides many common Linux commands in a compact form, typical for routers and other small devices. In a firmware image, the command names are links to it, and its version and enabled features matter for analysis.
**Usage:** "Most commands in the root file system are just links to BusyBox."
**Related:** embedded device, root shell on a device, static versus dynamic linking
**Plain:** One small program that does the jobs of many, used in gadgets with little space.
**Simple:** A pocket knife: one object, many tools.

### NOR versus NAND flash
**Meaning:** NOR flash allows direct random reads, so code can run from it, and is usually small. NAND is cheaper and larger but read in pages with error correction and bad blocks, which a raw dump has to handle.
**Usage:** "It's NAND, so strip the spare bytes and apply error correction before unpacking."
**Related:** SPI flash, eMMC dump, firmware encryption
**Plain:** Two kinds of memory chips: one is easy to read directly, the other holds more but needs cleanup after copying.
**Simple:** A single sheet you can read anywhere, versus a fat binder with a few torn pages and corrections.

### ESP32 and ESP8266 (esptool)
**Meaning:** Popular Wi-Fi microcontrollers found in many smart home gadgets. The esptool utility talks to their boot loader over serial and can read the flash, unless flash encryption or secure download restrictions are enabled.
**Usage:** "It's an ESP32, so put it in download mode and read the flash with esptool."
**Related:** Xtensa, RISC-V, SPI flash
**Plain:** Cheap chips with built-in Wi-Fi whose software can often be copied with a free tool.
**Simple:** A smart plug with a service port: connect a cable and it hands over its software, unless locked.

### STM32
**Meaning:** A widespread family of ARM Cortex-M microcontrollers. Reversers load its firmware as Thumb code at the flash address and map peripheral registers from the reference manual. Readout protection may block dumping over the debug port.
**Usage:** "It's an STM32 with readout protection on, so SWD won't give us the flash."
**Related:** Thumb mode, interrupt vector table recovery, peripheral register identification
**Plain:** A very common small computer chip inside all sorts of devices.
**Simple:** The workhorse chip of gadgets, like a standard motor that turns up in many appliances.

### Arduino and Raspberry Pi as tools
**Meaning:** Inexpensive boards that can be programmed to act as serial adapters, flash readers, signal loggers or JTAG probes when analyzing a device. Voltage levels must match the target, or the chip may be damaged.
**Usage:** "No programmer here, but a Raspberry Pi can read that SPI chip."
**Related:** SPI flash, Bus Pirate and Flipper Zero, debug header (unpopulated header)
**Plain:** Cheap little computer boards that can be turned into tools for reading other gadgets.
**Simple:** Using a spare laptop cable and a bit of code where a special instrument would otherwise be needed.

### Bus Pirate and Flipper Zero
**Meaning:** Handheld gadgets for talking to electronics. The Bus Pirate speaks common chip protocols such as UART, SPI and I2C from a terminal, and the Flipper Zero focuses on radio and contactless tags, with some pin access too.
**Usage:** "Use the Bus Pirate to poke the I2C chip before writing any code."
**Related:** EEPROM, SPI flash, Arduino and Raspberry Pi as tools
**Plain:** Pocket-sized tools that let you communicate with chips or wireless devices.
**Simple:** A universal travel adapter for electronics: it fits many different plugs and languages.

### UEFI firmware reversing
**Meaning:** Analyzing the code that initializes a PC and starts the operating system. The image contains many PE-style modules that talk through protocols identified by GUIDs, and tools like UEFITool split it apart for a disassembler.
**Usage:** "Extract the modules with UEFITool and look for the one handling the password."
**Related:** SPI flash, GUID and age, embedded controller (EC)
**Plain:** Studying the software that runs when you press a computer's power button, before Windows or Linux starts (UEFI).
**Simple:** Watching the stage crew set up before the show, to see exactly what they do.

### baseband (modem firmware)
**Meaning:** The software on a phone's cellular modem, which handles radio protocols on its own processor. It is large, closed, timing sensitive and hard to debug, so analysis relies heavily on static work and emulation.
**Usage:** "The crash is in the baseband, so we can't just attach a debugger."
**Related:** firmware encryption, firmware signature check, vendor SDK
**Plain:** The separate software inside a phone that handles calls and mobile data.
**Simple:** A second, private worker in the phone who only deals with the radio and rarely lets anyone watch.

### embedded controller (EC)
**Meaning:** A small microcontroller in laptops that manages the keyboard, battery, charging, fans and power buttons with its own firmware. Reversing it helps explain or change low-level behavior, and a bad flash can leave the machine dead.
**Usage:** "The fan curve lives in the embedded controller, not in the BIOS."
**Related:** UEFI firmware reversing, 8051 (MCS-51), SPI flash
**Plain:** A little helper chip in a laptop that looks after things like the battery, fans and keyboard.
**Simple:** The building caretaker who handles heating and lights while everyone else does the office work.

### interrupt vector table recovery
**Meaning:** Identifying the table of handler addresses, often at the start of microcontroller firmware. Its entries give function starting points and hint at the correct load address, which makes the rest of a raw image analyzable.
**Usage:** "The vector table shows the reset handler, so the base address must be 0x08000000."
**Related:** STM32, Thumb mode, peripheral register identification
**Plain:** Finding the list at the start of a chip's software that says which code reacts to which event.
**Simple:** A list of emergency numbers by the door shows who responds to what, and where they are.

### peripheral register identification
**Meaning:** Matching the fixed memory addresses that firmware reads and writes to hardware units such as UART, timers or pins, using the datasheet or SVD files. Naming them reveals what a function does.
**Usage:** "Load the SVD file and those magic addresses turn into UART registers."
**Related:** chip marking, STM32, interrupt vector table recovery
**Plain:** Working out which special addresses in a chip control which hardware parts.
**Simple:** Labeling the switches in a fuse box, so you know which one controls the kitchen.
