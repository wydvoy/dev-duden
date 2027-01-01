# Linux subsystems and tools

Linux kernel subsystems and the tools for looking inside.

### perf (perf_events)
**Meaning:** The kernel's performance event subsystem and its perf tool. It samples CPU stacks using hardware counters and counts events such as cache misses and tracepoints. It shows where kernel and driver time goes, including interrupt paths.
**Usage:** "perf top shows half the CPU spinning on one lock in our transmit path."
**Related:** flame graph, tracepoint, bpftrace, ftrace
**Plain:** A measuring tool that shows which parts of the code the processor spends its time in.
**Simple:** Taking a snapshot of an office every few seconds to learn which desk is busiest.

### bpftrace
**Meaning:** A high-level tracing language and tool that compiles short scripts into eBPF programs attached to kprobes, tracepoints and other events. It can count, filter and build histograms inside the kernel, so you can study a driver without rebuilding it.
**Usage:** "One bpftrace line gave me a latency histogram for the driver's ioctl."
**Related:** eBPF, kprobe, tracepoint, perf (perf_events)
**Plain:** A tool for writing tiny scripts that watch what the system core is doing right now.
**Simple:** Clipping a temporary counter onto a door to see how often it opens, without rebuilding the house.

### trace-cmd and KernelShark
**Meaning:** trace-cmd is a command line front end to ftrace that records events and function traces to a file. KernelShark displays that file as a timeline per CPU and task, which helps to see ordering and delays between interrupts, wakeups and driver work.
**Usage:** "Record with trace-cmd and open it in KernelShark, we need to see the gap between IRQ and wakeup."
**Related:** ftrace, tracepoint, dynamic ftrace function graph
**Plain:** One tool records what happens inside the system, the other draws it as a timeline you can zoom into.
**Simple:** Like a security camera recording and the player that lets you scrub back and forth through it.

### strace
**Meaning:** A tool that prints the system calls a process makes, with arguments and results. For driver work it shows exactly which open, ioctl, read or mmap calls reach the device node and which error code the driver returned.
**Usage:** "strace says the ioctl returns ENOTTY, so the command number doesn't match the header."
**Related:** system call, errno, unlocked_ioctl, ltrace
**Plain:** A tool that lists every request a program sends to the system core and what it got back.
**Simple:** Reading the order slips passed through the kitchen hatch, including the ones sent back.

### unable to mount root fs (VFS boot panic)
**Meaning:** A kernel panic during boot meaning the kernel couldn't mount the root filesystem. Typical causes are a missing storage or filesystem driver in the kernel or initramfs, a wrong root= parameter or a damaged filesystem. The lines above list what was found.
**Usage:** "Unable to mount root fs on unknown-block(0,0), you built the NVMe driver as a module and shipped no initramfs."
**Related:** initramfs (initrd), kernel command line (boot parameters), kernel panic
**Plain:** The system starts but can't open the disk that holds everything else, so it stops.
**Simple:** You arrive at work and can't open the door to your office, so nothing else can happen.

### serial console (earlycon, ttyS0)
**Meaning:** Kernel messages and login over a serial port, set with console=ttyS0 and a baud rate. earlycon prints even before the normal serial driver starts. It is often the only way to see why a board or a new driver dies early.
**Usage:** "Hook up the UART and add earlycon, the screen stays black before the display driver loads."
**Related:** UART, kernel command line (boot parameters), dmesg, netconsole
**Plain:** A simple cable connection that shows the system's startup messages on another computer.
**Simple:** A walkie-talkie from inside a dark building that keeps reporting even when all the screens are off.

### dynamic ftrace function graph
**Meaning:** The function_graph tracer of ftrace, which records entry and exit of kernel functions and prints nested calls with durations. Dynamic ftrace patches tracing calls in only for selected functions, so overhead stays low when you filter on one driver.
**Usage:** "Set function_graph with a module filter and you'll see which callee eats the two milliseconds."
**Related:** ftrace, trace-cmd and KernelShark, kprobe, tracefs
**Plain:** A live view of which functions call which inside the system core, with how long each took.
**Simple:** An itemized receipt for a car service, showing each job, its sub-steps and the time spent.

### KMSAN (Kernel Memory Sanitizer)
**Meaning:** A kernel debugging tool, built with Clang instrumentation, that reports use of uninitialized memory, including cases where it leaks to user space or to a device. It slows the system heavily, so it is used in testing and fuzzing only.
**Usage:** "KMSAN flagged an infoleak, the ioctl copies a struct with uninitialized padding."
**Related:** KASAN, UBSAN (kernel undefined behavior check), information leak, syzkaller
**Plain:** A test tool that catches code using memory before anything meaningful was put into it.
**Simple:** A checker who stops you from reading a form field that nobody ever filled in.

### UBSAN (kernel undefined behavior check)
**Meaning:** Compiler instrumentation that reports undefined behavior at run time, such as out-of-range shifts, array indexes beyond known bounds and certain overflows. Enabled through kernel config, it prints a warning with the source location when the faulty path runs.
**Usage:** "UBSAN says shift exponent 32 is too large, your register mask macro is wrong."
**Related:** KASAN, KMSAN (Kernel Memory Sanitizer), kselftest
**Plain:** A checker that warns when code does something the programming language gives no defined meaning to.
**Simple:** A spell checker for actions: it flags steps like dividing a pizza into zero slices as they happen.

### kselftest
**Meaning:** The collection of tests in tools/testing/selftests that run from user space against the running kernel, organized by subsystem. It complements KUnit, which tests kernel functions from inside. Run it with make kselftest or per target.
**Usage:** "Run the net kselftests before and after your change and compare the failures."
**Related:** KUnit, syzkaller, regression rule (never break user space)
**Plain:** A set of ready-made tests that check whether the system core still behaves as expected.
**Simple:** A checklist a mechanic runs through from the driver's seat after working on the engine.

### sparse and smatch (static checkers)
**Meaning:** Static analysis tools used on kernel C. sparse checks annotations such as __user, __iomem and endianness types, plus some locking annotations. smatch follows code paths to find bugs such as missing error handling or null dereferences.
**Usage:** "Build with C=1, sparse will complain that you dereference a __user pointer directly."
**Related:** checkpatch.pl, Coccinelle, __user annotation, __iomem
**Plain:** Tools that read the code without running it and point out likely mistakes.
**Simple:** A proofreader who marks errors in the script before anyone performs the play.

### device mapper (dm-crypt, LVM)
**Meaning:** A kernel framework that creates virtual block devices by mapping their sectors onto other devices through targets. dm-crypt encrypts, LVM builds flexible volumes on it, and other targets mirror, snapshot or verify data.
**Usage:** "The root is LVM on dm-crypt, so the initramfs needs both before it can mount anything."
**Related:** block layer, LVM, dm-verity, initramfs (initrd)
**Plain:** A layer that builds virtual disks out of real ones, for example to encrypt them or to combine them.
**Simple:** A clear overlay on a map that redirects each spot to a real place underneath.

### loop device
**Meaning:** A kernel block driver that presents a regular file as a block device, such as /dev/loop0. A filesystem image can then be partitioned, formatted or mounted without a physical disk, which is handy for testing filesystem and block code.
**Usage:** "Attach the image to a loop device and run the filesystem test against that."
**Related:** mount (mounting a file system), losetup, block layer, disk image
**Plain:** It lets an ordinary file act like a disk.
**Simple:** A model house that behaves like a real one, so you can practice fitting doors without a building site.

### I/O scheduler (mq-deadline, BFQ)
**Meaning:** The part of the block layer's multi-queue design that can reorder and merge requests before a driver gets them. mq-deadline limits waiting time, BFQ shares bandwidth between processes, and none passes requests through, which often suits fast NVMe drives.
**Usage:** "Check the scheduler file in sysfs, for NVMe we usually leave it at none."
**Related:** block layer, blk-mq, latency, sysfs
**Plain:** It decides in which order waiting disk requests are served.
**Simple:** An elevator controller that collects calls and picks a sensible order, so nobody waits forever.

### TUN/TAP device
**Meaning:** A kernel driver providing virtual network interfaces whose packets are read and written by a user-space program. TUN carries IP packets, TAP carries Ethernet frames. VPN clients and virtual machine monitors are typical users.
**Usage:** "The VPN creates a tun0 interface and encrypts whatever the kernel routes into it."
**Related:** network namespace and veth, netfilter (nftables hooks), VPN, virtio-net
**Plain:** A pretend network card where a program, not a cable, is on the other end.
**Simple:** A mail slot that looks like it leads outside but drops letters onto an assistant's desk for handling.

### netfilter (nftables hooks)
**Meaning:** The kernel framework of hook points along the packet path, such as prerouting, input, forward and output, where packets can be filtered, translated or marked. nftables is its current rule interface, and modules can register their own hook functions.
**Usage:** "Packets vanish after the driver delivers them, check the netfilter input hook before blaming hardware."
**Related:** nftables, conntrack, NAT, sk_buff
**Plain:** Checkpoints inside the system where network data can be inspected, changed or turned away.
**Simple:** Security gates along an airport route: each one can wave you through, redirect you or stop you.

### network namespace and veth
**Meaning:** A network namespace is a separate copy of the network stack with its own interfaces, routes and firewall rules. A veth pair is two virtual interfaces joined like a cable, often used to connect a namespace to the host.
**Usage:** "Put one veth end in the namespace and you can test the protocol without any real hardware."
**Related:** namespaces (Linux namespaces), TUN/TAP device, bridge
**Plain:** A private network world inside one computer, linked to the rest by a virtual cable.
**Simple:** A separate room with its own phone system, connected to the hallway by a single intercom line.

### phylib and MDIO (Ethernet PHY driver)
**Meaning:** MDIO is the management bus used to access the registers of an Ethernet PHY, the chip that drives the physical link. phylib is the kernel layer that holds PHY drivers, handles negotiation and reports link changes to the network driver.
**Usage:** "No link because the PHY isn't found on the MDIO bus, check its address in the device tree."
**Related:** Ethernet MAC, auto-negotiation, phylink, device tree source (DTS, DTB)
**Plain:** Software that manages the chip which turns data into signals on the network cable.
**Simple:** The technician who checks the plug and agrees a speed with the other end before anyone starts talking.

### cfg80211 and mac80211 (Wi-Fi stack)
**Meaning:** cfg80211 is the kernel's wireless configuration layer, used through nl80211. mac80211 implements much of the 802.11 protocol in software for chips that leave it to the host. Chips with that logic in firmware use cfg80211 directly.
**Usage:** "It's a fullMAC chip, so the driver sits on cfg80211 and skips mac80211."
**Related:** nl80211, firmware, softMAC, regulatory domain
**Plain:** The shared Wi-Fi building blocks that individual wireless drivers plug into.
**Simple:** A kit where every radio uses the same control panel, and simpler radios also borrow the built-in brain.

### IIO subsystem (Industrial I/O)
**Meaning:** The kernel framework for sensors and analog or digital converters, such as accelerometers, light sensors and ADCs. A driver describes channels, and IIO exposes them through sysfs and buffered reads from a character device, with triggers for sampling.
**Usage:** "Write it as an IIO driver and you get scaling, buffers and triggers instead of a custom ioctl."
**Related:** hwmon (hardware monitoring), ADC, sysfs, input subsystem
**Plain:** A common way for the system to read measurements from many kinds of sensors.
**Simple:** One standard meter board where every sensor plugs in and shows its readings the same way.

### hwmon (hardware monitoring)
**Meaning:** The kernel subsystem for health sensors such as temperatures, voltages, fan speeds and power. Drivers register channels and the values appear in /sys/class/hwmon with standard names and units, which tools like lm-sensors read.
**Usage:** "Register the chip's temperature as hwmon so sensors picks it up automatically."
**Related:** thermal framework (cooling device), IIO subsystem (Industrial I/O), lm-sensors, sysfs
**Plain:** The system's way of reporting how hot components are and how fast fans spin.
**Simple:** The gauges on a car dashboard, laid out the same way whichever engine is underneath.

### LED, PWM and backlight subsystems
**Meaning:** Small kernel frameworks for lights and dimming. The LED class exposes brightness and triggers, the PWM framework drives pulse-width modulated outputs, and the backlight class controls display brightness, often using a PWM underneath.
**Usage:** "Don't toggle the GPIO yourself, register it with the LED class and you get triggers for free."
**Related:** GPIO, device tree source (DTS, DTB), LED trigger, pulse-width modulation
**Plain:** Standard ways for the system to switch small lights on and dim screens.
**Simple:** A dimmer blinks a lamp very fast, longer on for brighter, and the framework sets that rhythm for you.

### tty layer (serial core)
**Meaning:** The kernel layers behind terminals and serial ports. The tty core handles devices and line disciplines that process input such as echo and line editing, and serial core gives UART drivers a common framework.
**Usage:** "Your UART driver only needs uart_ops, serial core handles the tty side."
**Related:** line discipline, UART, serial console (earlycon, ttyS0), pseudoterminal
**Plain:** The part of the system that deals with text terminals and old-style serial connections.
**Simple:** A typist's assistant who handles backspace and echoes letters back before passing on a finished line.

### MTD and UBI (raw flash)
**Meaning:** MTD is the kernel layer for raw flash chips, which must be erased in blocks before writing. UBI sits on top, spreading wear and managing bad blocks across logical volumes, typically with the UBIFS filesystem above it.
**Usage:** "Don't put ext4 on raw NAND, use UBI with UBIFS so wear leveling is handled."
**Related:** NAND flash, UBIFS, wear leveling, bad block management
**Plain:** Software for memory chips that wear out and need careful handling, as found in many small devices.
**Simple:** Rotating the tires so they wear evenly, and setting aside any that are already damaged.

### remoteproc and rpmsg
**Meaning:** remoteproc is the kernel framework that loads firmware onto a secondary processor in a system on chip, and starts, stops and recovers it. rpmsg is a message channel over shared memory for talking to the software running there.
**Usage:** "Load the microcontroller firmware through remoteproc, then open an rpmsg channel for commands."
**Related:** firmware, system on chip, mailbox, virtio
**Plain:** A way for the main processor to start a small helper processor and exchange messages with it.
**Simple:** A manager hires a night assistant, hands over instructions, and they leave notes for each other in a shared tray.

### thermal framework (cooling device)
**Meaning:** The kernel framework that connects temperature sensors grouped in thermal zones with cooling devices such as fans or CPU frequency limits. When trip points are crossed, a governor decides how strongly to cool or throttle, and critical temperatures can force shutdown.
**Usage:** "The board throttles because the passive trip point is set too low in the device tree."
**Related:** hwmon (hardware monitoring), trip point, cpufreq, throttling
**Plain:** The system watches temperatures and slows things down or spins fans up before anything overheats.
**Simple:** A thermostat that opens a window when warm, slows the oven when hotter and cuts power in an emergency.

### ASoC (ALSA System on Chip)
**Meaning:** The part of ALSA for embedded audio, which splits support into a codec driver for the audio chip, a platform driver for the SoC's audio hardware and DMA, and a machine description that wires them together for a particular board.
**Usage:** "The codec driver is upstream, you only need the machine part, probably just a device tree sound card."
**Related:** ALSA, codec, I2S, device tree source (DTS, DTB)
**Plain:** A way to build sound support for small devices from reusable parts.
**Simple:** A hi-fi set: the amplifier and speakers are reused, and only the cabling differs from room to room.

### CONFIG_IKCONFIG (/proc/config.gz)
**Meaning:** A kernel option that stores the build configuration inside the kernel image. With CONFIG_IKCONFIG_PROC also set, the running system offers it as /proc/config.gz, so you can check which features were enabled.
**Usage:** "zcat /proc/config.gz and grep for the option, no need to guess how this kernel was built."
**Related:** CONFIG_ option (kernel config symbol), defconfig, built-in vs module (=y, =m)
**Plain:** The system core can carry a copy of the settings it was built with, so you can look them up later.
**Simple:** A cake box with the recipe printed inside the lid, so you know exactly what went in.
