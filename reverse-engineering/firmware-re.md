# Firmware Reverse Engineering

Extracting, identifying and debugging code that runs on embedded devices, bootloaders and RTOS targets.

### firmware
**Meaning:** The persistent software stored in flash/ROM that runs a device from power-on.
**Usage:** "The firmware version string is inside the update package, not the header."
**Related:** flash image, bootloader, image extraction, binwalk

### firmware image
**Meaning:** A complete binary image of a device's flash contents (or one partition of it).
**Usage:** "The firmware image starts with a vector table, not a file header."
**Related:** flash dump, partition, raw binary

### flash dump
**Meaning:** A byte-for-byte read of a device's non-volatile memory (NAND/NOR/eMMC/SPI flash).
**Usage:** "A flash dump over SPI gave us the whole filesystem image."
**Related:** firmware image, chip-off, in-system programming

### chip-off (chip-off reading)
**Meaning:** Removing a flash chip to read it in an external programmer.
**Usage:** "Chip-off was the last resort after the debug port stayed locked."
**Related:** flash dump, SPI programmer, desoldering

### in-system programming (ISP)
**Meaning:** Reading/writing flash while the chip remains soldered, via its pins/protocol.
**Usage:** "ISP over the test pads avoided desoldering the eMMC."
**Related:** flash dump, test pads, programmer

### binwalk
**Meaning:** A tool that scans firmware for embedded filesystems, signatures and compressed blobs.
**Usage:** "binwalk carved a SquashFS image out of the vendor update."
**Related:** extraction, signature scan, entropy

### extraction (firmware extraction)
**Meaning:** Pulling nested files/filesystems out of a firmware container, recursively.
**Usage:** "Extraction revealed three layers: package, SquashFS, then a tarball."
**Related:** binwalk, carving, nested archive

### carving (data carving)
**Meaning:** Recovering files/structures by scanning for signatures without filesystem metadata.
**Usage:** "Carving found the kernel image even though the partition table was encrypted."
**Related:** extraction, signature, forensic

### embedded filesystem
**Meaning:** Filesystems inside firmware (SquashFS, UBIFS, CramFS, JFFS2, littlefs, FAT).
**Usage:** "The embedded filesystem mounts read-only; the config lives in a writable partition."
**Related:** SquashFS, UBIFS, littlefs, extraction

### SquashFS
**Meaning:** A compressed read-only Linux filesystem common in router/IoT firmware.
**Usage:** "Mount the SquashFS image and the web UI is plain files."
**Related:** embedded filesystem, extraction, compression

### UBIFS / UBI
**Meaning:** NAND-oriented flash filesystem/volume layer used on embedded Linux.
**Usage:** "UBI volumes hide the actual partitions inside the MTD dump."
**Related:** MTD, NAND, embedded filesystem

### MTD (memory technology device)
**Meaning:** Linux's abstraction for flash devices and their partitions.
**Usage:** "MTD partitions `kernel`, `rootfs` and `config` split the dump cleanly."
**Related:** UBI, partition table, flash

### partition table (firmware)
**Meaning:** End/map describing where kernels, filesystems and calibration live in flash.
**Usage:** "The partition table entry named `factory` holds the calibration data."
**Related:** MTD, image layout, offset

### bootloader
**Meaning:** The first code after reset that initializes hardware and loads the next stage.
**Usage:** "The bootloader refuses unsigned kernels, so we patched its verifier."
**Related:** secure boot, stage1/stage2, ROM loader

### ROM bootloader (first-stage loader)
**Meaning:** Immutable code in mask ROM that loads a second stage from flash, often with signature checks.
**Usage:** "The ROM bootloader only accepts a header with a valid signature field."
**Related:** bootloader, secure boot, load address

### SPL (secondary program loader)
**Meaning:** A small second-stage loader (U-Boot SPL sense) initializing RAM before the main bootloader.
**Usage:** "SPL brings up DRAM; U-Boot proper never runs if SPL fails."
**Related:** bootloader, DDR init, U-Boot

### U-Boot
**Meaning:** A widely used open-source bootloader for embedded Linux with shell, env and image loading.
**Usage:** "U-Boot's `bootm` loads the kernel at the address in the header."
**Related:** bootloader, environment, kernel load

### fastboot
**Meaning:** An Android bootloader protocol (host tool + device side) for flashing partitions.
**Usage:** "fastboot flashed the `boot` partition without a recovery menu."
**Related:** bootloader, Android, flashing

### recovery image
**Meaning:** A bootable image environment used to update/repair the main system.
**Usage:** "The recovery image carries its own updater and signature check."
**Related:** bootloader, update package, verified boot

### update package (OTA package sense)
**Meaning:** The vendor file delivering new firmware, often signed containers of partition images.
**Usage:** "The update package is a signed zip of partition payloads."
**Related:** signature, extraction, OTA

### header (firmware header)
**Meaning:** Metadata prepended to an image: magic, load address, entry, size, checksum/signature.
**Usage:** "The firmware header's load address is where the image relocates itself."
**Related:** load address, checksum, signature

### load address
**Meaning:** The memory address an image expects to run from (or be copied to).
**Usage:** "Set the load address from the header so the vector table matches."
**Related:** flat binary, relocation, entry point

### entry point (firmware)
**Meaning:** The first executed address: reset handler in a vector table, or the header's entry field.
**Usage:** "The entry point is the second vector, not the start of flash."
**Related:** vector table, reset handler, header

### vector table
**Meaning:** The Cortex-M (ARM) array of initial stack pointer and exception/reset handler addresses.
**Usage:** "A valid vector table's first word is a RAM address ending in `1`."
**Related:** Cortex-M, reset handler, identification

### reset handler
**Meaning:** The handler executed after reset; typically copies data, zeroes BSS, then calls `main`.
**Usage:** "The reset handler's copy loop defines both `.data` sections at once."
**Related:** vector table, startup code, CRT

### startup code
**Meaning:** Assembly/CRT before `main`: stacks, data copy, BSS zeroing, constructors, then C entry.
**Usage:** "Startup code zeroes BSS before any C runs: inputs there are not garbage."
**Related:** reset handler, CRT, .data/.bss

### RTOS
**Meaning:** A real-time operating system (FreeRTOS, Zephyr, ThreadX) scheduling tasks with deadlines.
**Usage:** "The RTOS tick drives every task; the main loop sense is meaningless here."
**Related:** task, scheduler, FreeRTOS, Zephyr

### FreeRTOS
**Meaning:** A popular small RTOS kernel for microcontrollers.
**Usage:** "FreeRTOS task stacks sit in one heap; overflow corrupts the next task."
**Related:** RTOS, task stack, heap

### Zephyr
**Meaning:** A scalable open-source RTOS with device-tree configuration.
**Usage:** "Zephyr's devicetree in the image names every peripheral address."
**Related:** RTOS, device tree, driver

### task (RTOS task/thread)
**Meaning:** An independent execution context with its own stack, scheduled by priority/blocking.
**Usage:** "The comms task blocks on a queue the sensor task fills."
**Related:** RTOS, scheduler, stack

### scheduler (RTOS scheduler)
**Meaning:** The component choosing which ready task runs based on priority and blocking.
**Usage:** "The scheduler switches on a semaphore from the interrupt."
**Related:** RTOS, task, context switch

### context switch
**Meaning:** Saving one task/interrupt context and restoring another.
**Usage:** "A context switch on every tick makes the trace look like noise."
**Related:** scheduler, exception, stack

### ISR (interrupt service routine)
**Meaning:** The handler run on hardware interrupt, doing minimal urgent work then deferring.
**Usage:** "The ISR only timestamps and queues; the real work is in the task."
**Related:** interrupt, vector table, deferred work

### interrupt (embedded sense)
**Meaning:** Hardware signalling demanding immediate handler execution, preempting tasks.
**Usage:** "That interrupt fires 1,000 times a second; the handler must stay tiny."
**Related:** ISR, NVIC, vector

### NVIC (nested vectored interrupt controller)
**Meaning:** ARM Cortex-M hardware managing interrupt priorities and pending/enabled state.
**Usage:** "NVIC priority registers are the first thing a fault corrupts."
**Related:** interrupt, Cortex-M, priority

### peripheral (memory-mapped peripheral)
**Meaning:** Hardware registers mapped into the address space, read/written like memory.
**Usage:** "Write the peripheral's control register and the timer starts."
**Related:** MMIO, register map, driver

### MMIO (memory-mapped I/O)
**Meaning:** Treating device registers as memory locations for CPU access.
**Usage:** "MMIO offsets in the struct match the datasheet's register map."
**Related:** peripheral, register, driver

### register map
**Meaning:** The documented layout of a peripheral's registers and bit fields.
**Usage:** "Diff the code's constants against the register map to name functions."
**Related:** MMIO, datasheet, driver

### datasheet
**Meaning:** The vendor document specifying a chip's registers, timings and electrical limits.
**Usage:** "The datasheet's errata sheet explains the double-read workaround."
**Related:** register map, vendor docs, hardware

### JTAG
**Meaning:** The IEEE 1149.1 debug/test interface giving boundary scan and CPU halt/step/memory access.
**Usage:** "JTAG halted the CPU mid-boot before any firmware ran."
**Related:** SWD, boundary scan, OpenOCD, embedded debugging

### SWD (serial wire debug)
**Meaning:** ARM's two-wire (SWDIO/SWCLK) debug protocol, JTAG's smaller sibling.
**Usage:** "SWD needs only two pins, which is why the board exposes just pads."
**Related:** JTAG, Cortex-M, OpenOCD

### SWO (serial wire output)
**Meaning:** ARM debug trace output pin carrying ITM messages to a host probe.
**Usage:** "SWO trace printed the fault address without a halt."
**Related:** ITM, trace, debugging

### OpenOCD
**Meaning:** Open-source on-chip debugger talking to JTAG/SWD probes for many targets.
**Usage:** "OpenOCD scripted the flash erase and load in one command."
**Related:** GDB, JTAG, SWD, probe

### probe (debug probe)
**Meaning:** The USB host-side adapter (ST-Link, J-Link, CMSIS-DAP) bridging PC tools to the target debug port.
**Usage:** "The probe's firmware version limits the supported chips."
**Related:** OpenOCD, JTAG, SWD

### ST-Link / J-Link / CMSIS-DAP
**Meaning:** Common commercial/open debug probes speaking to ARM targets.
**Usage:** "A CMSIS-DAP probe works with OpenOCD out of the box."
**Related:** probe, OpenOCD, SWD

### boundary scan
**Meaning:** JTAG's ability to test board interconnects pin-by-pin without running the CPU.
**Usage:** "Boundary scan proved the solder joint, not the firmware, was at fault."
**Related:** JTAG, board test, hardware debug

### UART console
**Meaning:** A serial console (often 115200 8N1) showing boot logs and an interactive shell.
**Usage:** "The UART console pauses at a bootloader prompt we can type into."
**Related:** serial, boot log, console shell

### serial console (boot log)
**Meaning:** Text output from early boot on UART, the first window into a device.
**Usage:** "The serial console dies after the kernel starts: the driver muxes it away."
**Related:** UART, boot log, bootloader

### baud rate
**Meaning:** Serial signalling speed (bits/sec); mismatch garbles the console.
**Usage:** "Wrong baud rate turns the boot log into confetti."
**Related:** UART, serial, framing

### logic analyzer
**Meaning:** A tool capturing digital signals (SPI/I2C/UART lines) timing-by-timing.
**Usage:** "A logic analyzer showed the chip selects twice per transfer."
**Related:** SPI, I2C, protocol RE, oscilloscope

### oscilloscope (scope)
**Meaning:** An instrument measuring analogue voltage over time, used for signals/power.
**Usage:** "The scope showed clock ringing at the top of every edge."
**Related:** logic analyzer, signal integrity, hardware

### SPI (serial peripheral interface, bus sense)
**Meaning:** A synchronous serial bus (MOSI/MISO/SCLK/CS) connecting flash and peripherals.
**Usage:** "SPI flash reads use opcode `0x03` then a 24-bit address."
**Related:** flash, logic analyzer, bus

### I2C
**Meaning:** A two-wire (SCL/SDA) multi-device bus with 7/10-bit addresses and ACK/NACK.
**Usage:** "I2C scans found the EEPROM at 0x50 before we read it."
**Related:** bus, EEPROM, logic analyzer

### CAN bus (embedded sense)
**Meaning:** A differential multi-master bus common in automotive/industrial systems.
**Usage:** "CAN frames at 500 kbit/s carry the motor commands."
**Related:** protocol RE, arbitration, transceiver

### DMA (direct memory access)
**Meaning:** Hardware moving data between peripherals and memory without the CPU per byte.
**Usage:** "DMA fills the ring buffer; the CPU only sees complete frames."
**Related:** peripheral, interrupt, buffer

### watchdog timer
**Meaning:** Hardware that resets the device unless software periodically refreshes ("kicks") it.
**Usage:** "The watchdog resets in 2 s if the main loop starves too long."
**Related:** timer, reset, reliability

### brown-out / power-on reset (POR)
**Meaning:** Hardware reset behaviour when supply ramps/dips; affects what memory holds at boot.
**Usage:** "A brown-out left RAM half-initialized; only POR gave a clean start."
**Related:** reset, voltage, boot

### secure boot
**Meaning:** A chain where ROM verifies each stage's signature before executing it.
**Usage:** "Secure boot rejects our patched stage2 until the hash chain is rebuilt."
**Related:** bootloader, signature chain, trust anchor

### trust anchor / root of trust
**Meaning:** The immutable key/hash in ROM anchoring all later signature verification.
**Usage:** "The root of trust is a public-key hash burned into e-fuses."
**Related:** secure boot, e-fuse, signature

### e-fuse (one-time programmable)
**Meaning:** Fuses blown once to set keys, debug lock state and permanent configuration.
**Usage:** "Blowing the security e-fuse permanently disabled JTAG."
**Related:** secure boot, debug lock, OTP

### debug lock (readout protection)
**Meaning:** Chip protection disabling debug/memory readout (e.g. RDP levels on STM32).
**Usage:** "Debug lock at level 2 erases flash if you try to downgrade it."
**Related:** RDP, JTAG, readout protection

### readout protection (RDP)
**Meaning:** Vendor mechanisms preventing debug access to internal flash/memory.
**Usage:** "Readout protection is why the SWD port answers but refuses memory reads."
**Related:** debug lock, SWD, flash

### fault injection (hardware sense)
**Meaning:** Disturbing power/clock/EM/laser to make a chip misbehave or skip checks.
**Usage:** "Fault injection skipped the signature compare: one glitch, one boot."
**Related:** glitching, voltage, secure boot bypass

### voltage glitching
**Meaning:** Briefly dropping/changing supply voltage to induce faults in execution.
**Usage:** "Voltage glitching at the compare instruction flipped the branch outcome."
**Related:** fault injection, clock glitching, bypass

### clock glitching
**Meaning:** Disturbing the clock (extra/altered edges) to corrupt an instruction's execution.
**Usage:** "Clock glitching made the double-fetch compare read stale data."
**Related:** fault injection, timing, hardware

### side-channel (hardware sense)
**Meaning:** Information leaked via power, EM, or timing observable outside the chip.
**Usage:** "A side-channel power trace recovered the key byte by byte."
**Related:** power analysis, EM, DPA

### power analysis (DPA/CPA)
**Meaning:** Inferring secrets from a chip's power consumption correlations (differential/correlation PA).
**Usage:** "Power analysis averaged out the noise and the key emerged."
**Related:** side-channel, trace, statistics

### hardware trojan / backdoor (firmware sense)
**Meaning:** Hidden functionality deliberately embedded in hardware/firmware beyond spec.
**Usage:** "The undocumented command is effectively a firmware backdoor."
**Related:** hidden command, undocumented feature, trust

### hidden command (undocumented command)
**Meaning:** A capability present but absent from documentation (AT commands, debug shell verbs).
**Usage:** "A hidden factory command dumped the calibration partition."
**Related:** enumeration, UART console, backdoor

### factory mode / service mode
**Meaning:** A restricted test/calibration mode reached via codes, pins or commands.
**Usage:** "Factory mode exposes the radio test commands the manual omits."
**Related:** hidden command, calibration, service menu

### calibration data
**Meaning:** Per-unit measured adjustments (radio, sensors, display) stored in a dedicated area.
**Usage:** "Calibration data is per-device; flashing another unit's copy breaks the radio."
**Related:** factory partition, NVRAM, per-device

### NVRAM / preserved settings area
**Meaning:** Non-volatile storage for settings/keys surviving updates, separate from code partitions.
**Usage:** "NVRAM survives the OTA; the keys never leave that partition."
**Related:** calibration data, settings, partition

### device tree (DTB sense)
**Meaning:** A structured hardware description (often flattened blob) the kernel parses at boot.
**Usage:** "The device tree blob names the UART address the driver then uses."
**Related:** Zephyr, kernel, hardware description

### kernel (embedded Linux sense)
**Meaning:** The OS kernel image loaded by the bootloader, configured for the board.
**Usage:** "The kernel config inside the image lists every driver built in."
**Related:** bootloader, device tree, rootfs

### rootfs (root filesystem)
**Meaning:** The filesystem mounted as `/` after boot, holding userland binaries and config.
**Usage:** "The rootfs is SquashFS mounted read-only; `/etc` comes from an overlay."
**Related:** embedded filesystem, overlayfs, SquashFS

### init (init system sense)
**Meaning:** The first user process (PID 1) starting services on embedded Linux.
**Usage:** "init bind-mounts the writable overlay before any service starts."
**Related:** rootfs, services, boot

### userspace binary (embedded sense)
**Meaning:** Programs/filesystem binaries run under the embedded OS, often statically linked.
**Usage:** "The userspace binaries are musl-static, so no library extraction is needed."
**Related:** static linking, rootfs, ELF

### statically linked binary (firmware sense)
**Meaning:** A binary with libraries built in: portable across rootfs versions, larger.
**Usage:** "Static linking made the extracted binary run on the host directly."
**Related:** dynamic linker, ELF, extraction

### musl / uClibc (embedded libc)
**Meaning:** Small C libraries for embedded Linux replacing glibc in many firmwares.
**Usage:** "musl's `printf` differs from glibc's in one edge case the parser hits."
**Related:** statically linked, libc, ELF

### MCU (microcontroller unit)
**Meaning:** A single chip with CPU, flash, RAM and peripherals (Cortex-M class parts).
**Usage:** "The MCU has 512 KB flash and no MMU: everything is flat."
**Related:** Cortex-M, SoC, bare metal

### SoC (system on chip)
**Meaning:** A chip integrating application CPU, peripherals and often radios/accelerators.
**Usage:** "The SoC boots a hardened ROM loader before any Linux code."
**Related:** MCU, bootloader, secure boot

### bare metal
**Meaning:** Software running directly on hardware with no OS beneath it.
**Usage:** "Bare metal startup jumps from reset handler straight to `main`."
**Related:** startup code, RTOS, vector table

### memory map (embedded sense)
**Meaning:** The fixed address layout: flash, RAM, peripherals, aliases and stack placement.
**Usage:** "The memory map puts the stack at the top of SRAM, growing down."
**Related:** linker script, load address, peripheral

### linker script
**Meaning:** The build file placing sections at addresses and defining symbols like stack top.
**Usage:** "The linker script overlaps `.data` into RAM: copy the map from it."
**Related:** memory map, sections, load address

### sections (.data/.bss in embedded)
**Meaning:** In flash, `.data` holds initial values; in RAM it holds live copies, with `.bss` zeroed.
**Usage:** "Sections in the image: `.text` in flash, `.data` copied, `.bss` cleared."
**Related:** startup code, reset handler, linker script

### heap (embedded sense)
**Meaning:** A small fixed RAM pool for dynamic allocation, sized at link/configuration time.
**Usage:** "The heap is 16 KB inside a 96 KB RAM: fragmentation is a real bug class."
**Related:** RTOS, malloc, stack vs heap

### stack (embedded sense)
**Meaning:** A fixed region per task/thread/interrupt growing down from a configured top.
**Usage:** "The stack watermark shows the sensor task peaks at 80 percent."
**Related:** RTOS task, overflow, watermark

### stack watermark
**Meaning:** The deepest stack usage observed, used to size task stacks safely.
**Usage:** "A stack watermark at 95 percent means the next feature crashes."
**Related:** stack, RTOS, sizing

### stack overflow (embedded sense)
**Meaning:** A task/interrupt writing past its stack into adjacent memory, often silently corrupting.
**Usage:** "A stack overflow corrupted the neighbouring task's control block."
**Related:** stack, guard, MPU

### MPU (memory protection unit)
**Meaning:** Cortex-M hardware enforcing per-region permissions for tasks/stacks.
**Usage:** "The MPU faults the moment a task writes outside its stack."
**Related:** MMU, protection, fault handler

### MMU (memory management unit)
**Meaning:** Hardware translating virtual to physical addresses for protected/virtual-memory systems.
**Usage:** "The MMU lets Linux map the same RAM twice with different permissions."
**Related:** MPU, paging, virtual memory

### fault handler (HardFault sense)
**Meaning:** The Cortex-M handler for serious faults; its frame is gold for debugging.
**Usage:** "The HardFault frame shows the stacked PC at the bad instruction."
**Related:** Cortex-M, exception frame, debugging

### exception frame (stacked registers)
**Meaning:** Registers saved on the stack when an exception/interrupt is taken.
**Usage:** "Read the exception frame to recover the registers at fault time."
**Related:** fault handler, context switch, ISR

### semihosting
**Meaning:** ARM debug I/O letting target code call host file/console functions through the debug probe.
**Usage:** "Semihosting printed logs before the UART driver existed."
**Related:** probe, debugging, BSP

### BSP (board support package)
**Meaning:** Vendor code initializing a specific board: clocks, pins, drivers, boot config.
**Usage:** "The BSP sets the pin mux before the UART driver can run."
**Related:** startup code, driver, board init

### driver (hardware driver)
**Meaning:** Code operating a peripheral via its registers/known protocol.
**Usage:** "The driver polls a status bit instead of taking the interrupt."
**Related:** MMIO, register map, peripheral

### polling vs. interrupt-driven
**Meaning:** Looping on a status bit vs. being notified by an interrupt; a core embedded trade-off.
**Usage:** "Polling burns the idle loop here; the interrupt version sleeps."
**Related:** ISR, idle task, scheduler

### idle task
**Meaning:** The lowest-priority task run when nothing else is ready; may sleep the CPU.
**Usage:** "The idle task kicks the watchdog and enters sleep mode."
**Related:** scheduler, watchdog, low power

### low-power mode (sleep/stop/standby)
**Meaning:** Chip states trading responsiveness for power savings, with different wake sources.
**Usage:** "Stop mode keeps RAM but loses the RTC domain on this part."
**Related:** clock, wakeup, PMU

### clock tree (clock configuration)
**Meaning:** The PLL/prescaler network deriving every peripheral clock from a source.
**Usage:** "The clock tree multiplies 8 MHz to 168 MHz for the core."
**Related:** PLL, peripheral, startup

### PLL (phase-locked loop)
**Meaning:** Circuitry multiplying a reference clock to a higher, stable frequency.
**Usage:** "The PLL locks during startup; code before lock must run slow."
**Related:** clock tree, startup code

### OTA update (over-the-air update sense)
**Meaning:** Delivering firmware remotely, with verification and rollback mechanisms.
**Usage:** "The OTA update is A/B slotted so a bad image rolls back."
**Related:** update package, rollback, verified boot

### A/B slots (seamless update)
**Meaning:** Two copies of system partitions; update writes the inactive slot, then switches.
**Usage:** "A/B slots let the phone reboot into the new build atomically."
**Related:** OTA, rollback, partition

### rollback (anti-rollback sense)
**Meaning:** Preventing installation of older (possibly vulnerable) firmware via version counters.
**Usage:** "Rollback counters in e-fuses block the downgrade attack."
**Related:** e-fuse, secure boot, version

### verified boot (Android sense)
**Meaning:** dm-verity-style hashing of partitions against a signed root before mounting.
**Usage:** "Verified boot refused the tampered rootfs at mount time."
**Related:** secure boot, dm-verity, hash tree

### dm-verity
**Meaning:** Linux device-mapper integrity: block hashes in a tree verified on read against a signed root hash.
**Usage:** "dm-verity turned one flipped byte into a failed mount."
**Related:** verified boot, hash tree, rootfs

### hash tree (Merkle tree sense)
**Meaning:** A tree of hashes letting large images be verified block-by-block.
**Usage:** "The hash tree root is signed; leaf hashes verify each block on demand."
**Related:** dm-verity, verified boot, integrity

### recovery partition
**Meaning:** A separate bootable partition carrying update/repair tooling independent of the main system.
**Usage:** "The recovery partition applies the update because the main slot is read-only."
**Related:** A/B, OTA, bootloader

### factory reset partition / misc partition
**Meaning:** Small partitions holding boot-mode flags, update commands and reset state.
**Usage:** "The misc partition's `boot-recovery` flag tells the bootloader what to load."
**Related:** partition, bootloader, recovery

### boot control (bootctrl / slot metadata)
**Meaning:** Metadata marking which A/B slot is active, tried, and successful.
**Usage:** "Boot control flips to the new slot only after userspace marks it good."
**Related:** A/B slots, rollback, bootloader

### firmware downgrade attack
**Meaning:** Installing an older signed firmware to regain patched vulnerabilities.
**Usage:** "A firmware downgrade attack reopened the old bootloader bug."
**Related:** rollback, anti-rollback, secure boot

### unsigned firmware / custom firmware
**Meaning:** Firmware lacking the vendor signature, loadable only with unlocked/weakened verification.
**Usage:** "Custom firmware needs the signature check patched or disabled."
**Related:** secure boot, unlocking, patching

### bootloader unlock
**Meaning:** A vendor-sanctioned (or forced) state allowing unsigned images to boot.
**Usage:** "Bootloader unlock voids the warranty and wipes userdata for safety."
**Related:** verified boot, custom firmware, fastboot

### chip ID / device ID registers
**Meaning:** Read-only registers identifying silicon revision/part, used to select code paths.
**Usage:** "The chip ID distinguishes rev B silicon, whose errata needs the workaround."
**Related:** register map, revision, errata

### errata (silicon errata)
**Meaning:** Documented hardware bugs in a chip revision and their workarounds.
**Usage:** "The errata forces a dummy read before the second conversion."
**Related:** chip ID, workaround, datasheet

### workaround (hardware workaround)
**Meaning:** A software sequence avoiding a silicon erratum or quirk.
**Usage:** "The workaround stalls two cycles; without it the flag reads stale."
**Related:** errata, startup code, driver

### emulator (embedded sense, e.g. QEMU)
**Meaning:** A host program running firmware images for other architectures, with virtual hardware.
**Usage:** "QEMU emulation booted the kernel with a synthetic device tree."
**Related:** QEMU, virtual board, debugging

### QEMU
**Meaning:** The standard emulator for running foreign-architecture firmware and kernels on a host.
**Usage:** "QEMU's `-kernel`/`-dtb` flags stood in for the whole board."
**Related:** emulator, kernel, device tree

### Unicorn engine
**Meaning:** A lightweight CPU emulator library for single functions/snippets inside analysis tools.
**Usage:** "Unicorn emulation ran the decompress function without the whole OS."
**Related:** emulation, lifting, snippet execution
