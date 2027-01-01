# Embedded Linux

Terms for building and running Linux on embedded devices.

### Raspberry Pi
**Meaning:** A low-cost single-board computer family with an ARM SoC, GPIO header and Linux support, widely used for prototyping, education, home servers and light industrial use. The Pico line is a separate microcontroller board, not a Linux computer.
**Usage:** "Run the gateway on a Raspberry Pi and talk to the sensors over the GPIO header."
**Related:** single-board computer (SBC), GPIO (general-purpose input/output), SoC (system on chip), Arduino
**Plain:** A credit-card-sized, cheap computer that runs Linux and has pins for connecting electronics, popular for learning and home projects.
**Simple:** A whole desktop computer shrunk to the size of a deck of cards, plugged into your TV.

### single-board computer (SBC)
**Meaning:** A complete computer, with processor, memory, storage interface and I/O, built on one circuit board and usually running Linux. It sits between microcontroller boards and PCs for gateways, kiosks and prototypes.
**Usage:** "An SBC is fine for the pilot, but production needs a SoM on our own carrier board."
**Related:** Raspberry Pi, SoM (system on module) / carrier board, microprocessor vs microcontroller (MPU vs MCU)
**Plain:** A full small computer built on a single board, often running Linux, used where a tiny gadget chip is too weak but a PC is overkill.
**Simple:** Like a pocket-sized PC that is just one bare board with plugs.

### Yocto / Buildroot (embedded Linux build systems)
**Meaning:** Build systems that compile a cross-toolchain, kernel, bootloader and root filesystem from source into a custom embedded Linux image. Buildroot is simple and produces a minimal image; Yocto uses layers and recipes and scales to complex products with package management.
**Usage:** "Add the driver as a recipe in our Yocto layer instead of patching the image by hand."
**Related:** Device Tree, Bootloader, cross-compilation, rootfs (root filesystem)
**Plain:** Tools that build a custom, trimmed-down version of Linux for a specific device, including only the parts it needs.
**Simple:** Like a meal-kit service that packs exactly the ingredients for your recipe instead of the whole supermarket.

### SoM (system on module) / carrier board
**Meaning:** A SoM is a small board holding the processor, memory, power management and often storage; it plugs into a custom carrier board providing connectors and product-specific circuits. It lets teams skip the hardest high-speed layout work.
**Usage:** "We buy the SoM certified and only design the carrier board with our connectors."
**Related:** SoC (system on chip), single-board computer (SBC), PCB (printed circuit board)
**Plain:** A ready-made computer core on a small card that plugs into a simpler board designed for a specific product.
**Simple:** Like buying a car engine ready-built and designing only the body and seats around it.

### BusyBox
**Meaning:** A single small executable that provides trimmed versions of many Unix commands, such as sh, ls and mount, through links to itself. Most tiny Linux systems use it, so familiar options from desktop tools may be missing.
**Usage:** "That grep flag doesn't exist here, it's the BusyBox version."
**Related:** Yocto / Buildroot, embedded system, root filesystem, musl / uClibc
**Plain:** One small program that stands in for dozens of standard Linux commands on small devices.
**Simple:** A Swiss army knife: one handle, many simple tools.

### RAUC / SWUpdate / Mender (embedded Linux update frameworks)
**Meaning:** Three open-source frameworks for updating embedded Linux devices reliably, usually by writing a signed image to the inactive partition and switching at boot. Mender adds its own fleet server; RAUC and SWUpdate are often paired with a separate one.
**Usage:** "RAUC writes to slot B and U-Boot falls back to A if it doesn't boot."
**Related:** A/B update, OTA, U-Boot, Rollback
**Plain:** Ready-made systems that update Linux devices safely, so a failed update does not kill the device.
**Simple:** Building the new bridge beside the old one, and only then moving the traffic.

### embedded Linux
**Meaning:** A Linux kernel with a bootloader, device tree and trimmed user space built to run one product, on chips with an MMU and usually external RAM. Teams build the image themselves and handle updates and power loss.
**Usage:** "The camera needs networking and video, so we're going embedded Linux instead of a microcontroller."
**Related:** U-Boot, root filesystem (rootfs), device tree blob (DTB), Yocto layer and recipe (BitBake)
**Plain:** A slimmed-down version of the Linux operating system running inside a device such as a router or a TV.
**Simple:** A food truck kitchen: the same cooking as a restaurant, with only the equipment this menu needs.

### Linux vs RTOS vs bare metal
**Meaning:** The choice of software base. Linux offers drivers, networking and processes but needs more hardware and boot time, an RTOS gives tasks with predictable timing on microcontrollers, and bare metal runs your code with no operating system.
**Usage:** "It's two sensors and a relay, bare metal is plenty."
**Related:** embedded Linux, RTOS, superloop, Zephyr
**Plain:** Deciding whether a device needs a full operating system, a tiny one focused on timing, or none at all.
**Simple:** Running an event: a full staffed venue, a small crew with a strict schedule, or you doing everything yourself.

### Raspberry Pi OS (Raspbian)
**Meaning:** The official Debian-based system for Raspberry Pi boards, formerly called Raspbian, available with a desktop or as a Lite version without one. It includes the Pi's kernel, firmware and configuration tools.
**Usage:** "Use Raspberry Pi OS Lite on the kiosk box, we don't need the desktop."
**Related:** Raspberry Pi Imager (SD card flashing), headless setup (SSH without monitor), Debian, device tree overlay (dtoverlay, config.txt)
**Plain:** The usual operating system for the Raspberry Pi, a small cheap computer.
**Simple:** It is what Windows is to many PCs: the ready-made system most people start with.

### Raspberry Pi Imager (SD card flashing)
**Meaning:** The official tool that downloads an operating system image and writes it to an SD card or USB drive. It can preset hostname, user, Wi-Fi and SSH, and it erases the chosen drive.
**Usage:** "Set the Wi-Fi and SSH key in the Imager, then the Pi comes up without a monitor."
**Related:** Raspberry Pi OS (Raspbian), headless setup (SSH without monitor), SD card corruption, disk image
**Plain:** A program that prepares a memory card so a Raspberry Pi can start from it. Choose the card carefully, it gets wiped.
**Simple:** Like recording a fresh copy over a blank tape, after which the player starts straight from it.

### Raspberry Pi Zero
**Meaning:** A very small, low-cost Raspberry Pi board with limited memory and fewer ports, with wireless on the W models. It suits compact Linux projects where a full-size Pi is too big or power-hungry.
**Usage:** "A Zero is enough for the sensor gateway, just don't run a browser on it."
**Related:** Raspberry Pi OS (Raspbian), Compute Module, headless setup (SSH without monitor), GPIO on Linux (libgpiod, gpiozero)
**Plain:** A tiny, cheap computer on a board about the size of a stick of gum.
**Simple:** A scooter next to a car: it gets around and parks anywhere, but do not load it with furniture.

### Compute Module
**Meaning:** A Raspberry Pi processor, memory and often onboard storage on a small module without the usual ports. It plugs into a carrier board that a company designs with exactly the connectors its product needs.
**Usage:** "Prototype on a Pi, then design a carrier board for the Compute Module."
**Related:** carrier board, eMMC, PCI Express and M.2 (embedded PCIe), prototype to production
**Plain:** The brain of a Raspberry Pi as a plug-in piece, for building into products.
**Simple:** A car engine sold on its own, ready to go into whatever body a manufacturer designs.

### headless setup (SSH without monitor)
**Meaning:** Configuring and running a board with no screen or keyboard, over the network with SSH or over a serial console. Network details and login have to be prepared on the card or image in advance.
**Usage:** "It's headless, so find its address in the router list and SSH in."
**Related:** Raspberry Pi Imager (SD card flashing), SSH, boot log (dmesg, serial console), mDNS
**Plain:** Setting up a small computer from another one, without plugging a monitor into it.
**Simple:** Helping a relative by phone: you never sit at their desk, yet the job gets done.

### GPIO on Linux (libgpiod, gpiozero)
**Meaning:** Controlling pins from user space through the kernel's GPIO character devices, using libgpiod and its tools, or in Python with gpiozero. The old sysfs GPIO interface is deprecated, and Linux timing isn't hard real time.
**Usage:** "That script writes to /sys/class/gpio, port it to libgpiod."
**Related:** /dev device files, sysfs, device tree overlay (dtoverlay, config.txt), GPIO
**Plain:** Switching and reading a board's connection points from programs running on Linux. GPIO means general-purpose input and output.
**Simple:** You do not rewire the lamp yourself: you ask the building manager, Linux, to flip that switch.

### spidev and i2c-dev
**Meaning:** Kernel drivers that expose SPI and I2C buses to ordinary programs as files such as /dev/spidev0.0 and /dev/i2c-1. The interface must be enabled in the hardware description, and tools like i2cdetect help check wiring.
**Usage:** "No /dev/i2c-1? Enable I2C first, then run i2cdetect."
**Related:** /dev device files, device tree overlay (dtoverlay, config.txt), I2C address (7-bit address), SPI
**Plain:** They let a normal Linux program talk to chips wired to the board, by opening a special file.
**Simple:** A service window into the machine room: you pass notes through it instead of walking in.

### /dev device files
**Meaning:** Special files through which programs access hardware, such as /dev/ttyS0 for a serial port, /dev/gpiochip0 for pins or /dev/i2c-1 for a bus. Permissions and udev rules control who can open them.
**Usage:** "Add a udev rule so the adapter always appears under the same name."
**Related:** spidev and i2c-dev, sysfs, udev, COM port (/dev/ttyUSB0, ttyACM0)
**Plain:** Entries that look like files but are really doors to pieces of hardware.
**Simple:** Mail slots in a wall: each looks alike, but behind every one sits a different machine.

### sysfs
**Meaning:** A virtual filesystem mounted at /sys that shows the kernel's view of devices, drivers and buses as folders and small text files. Reading them gives values such as a temperature, and writing some changes settings like LED brightness.
**Usage:** "You can blink the status LED just by writing to its brightness file in sysfs."
**Related:** /dev device files, GPIO on Linux (libgpiod, gpiozero), device tree blob (DTB), udev
**Plain:** A folder tree where Linux shows what hardware it sees and lets you adjust some of it by editing values.
**Simple:** A control room with labeled dials: read one to check a value, turn another to change it.

### device tree blob (DTB)
**Meaning:** The compiled binary form of a device tree, describing which hardware a board has and at which addresses and pins. The bootloader hands it to the kernel, so one kernel can support different boards.
**Usage:** "Kernel boots but no Ethernet, are you sure U-Boot loads the DTB for this board revision?"
**Related:** device tree overlay (dtoverlay, config.txt), compatible string, U-Boot, device tree source
**Plain:** A file that tells Linux what parts are on the board, because many of them cannot announce themselves.
**Simple:** The floor plan handed to a new caretaker, showing where every pipe and switch is.

### device tree overlay (dtoverlay, config.txt)
**Meaning:** A small patch applied on top of the base device tree to enable or describe extra hardware without rebuilding it. On Raspberry Pi you request one with a dtoverlay line in config.txt.
**Usage:** "Add the dtoverlay line for the RTC in config.txt and reboot."
**Related:** device tree blob (DTB), compatible string, Raspberry Pi OS (Raspbian), spidev and i2c-dev
**Plain:** A short add-on note telling Linux about something extra you plugged in.
**Simple:** A sticky note on the floor plan saying a new heater now stands in the hallway.

### compatible string
**Meaning:** The device tree property, such as "vendor,part", that the kernel matches against drivers' supported lists. Without an exact match no driver binds to the device, even if everything else is correct.
**Usage:** "The driver never probes, check the compatible string for a typo."
**Related:** device tree blob (DTB), probe function, device tree overlay (dtoverlay, config.txt), kernel module
**Plain:** A short name tag in the hardware description that lets Linux pick the right control software.
**Simple:** A key's code stamped on a lock: the locksmith picks the key with exactly the same code.

### U-Boot
**Meaning:** A widely used open-source bootloader for embedded boards that initializes hardware, then loads the kernel and device tree from storage or network and starts Linux. Its serial prompt is the usual recovery tool.
**Usage:** "Interrupt U-Boot on the serial console and boot the old kernel from there."
**Related:** U-Boot environment (bootargs), device tree blob (DTB), boot log (dmesg, serial console), secondary program loader
**Plain:** The small program that runs first when a board powers on and then starts Linux.
**Simple:** The stagehand who switches on the lights and sets the scene before the main actor walks on.

### U-Boot environment (bootargs)
**Meaning:** Named variables saved by U-Boot, such as bootcmd for the boot steps and bootargs for the kernel command line. They can be edited at its prompt and stored with saveenv.
**Usage:** "Print the environment, I think bootargs still points at the wrong partition."
**Related:** U-Boot, kernel command line (boot arguments), root filesystem (rootfs), boot log (dmesg, serial console)
**Plain:** The saved startup settings that tell the board what to load and how.
**Simple:** A note on the dashboard listing your usual route, which you can rewrite and keep for next time.

### kernel command line (boot arguments)
**Meaning:** A text string the bootloader passes to Linux with options such as console=ttyS0,115200 and root= for the root filesystem location. The running system shows it in /proc/cmdline.
**Usage:** "No output after 'Starting kernel', you probably have the wrong console argument."
**Related:** U-Boot environment (bootargs), kernel panic (unable to mount root fs), device tree blob (DTB), boot log (dmesg, serial console)
**Plain:** A line of settings handed to Linux as it starts, saying things like where to print and where its files are.
**Simple:** Instructions on a slip given to a substitute teacher at the door: which room, which book.

### kernel panic (unable to mount root fs)
**Meaning:** The kernel stops because it cannot mount the root filesystem. On embedded boards check the root= argument, partition layout, filesystem and storage drivers built into the kernel, and whether to wait for slow devices with rootwait.
**Usage:** "Unable to mount root fs from the SD card, add rootwait to the boot arguments."
**Related:** kernel command line (boot arguments), root filesystem (rootfs), initramfs, boot log (dmesg, serial console)
**Plain:** Linux gives up during startup because it cannot find or read its own files.
**Simple:** A chef arrives and the pantry is locked or somewhere else, so no meal can even begin.

### boot log (dmesg, serial console)
**Meaning:** The messages printed by bootloader and kernel during startup. The serial console shows them from the first stages, even when networking never comes up, and dmesg reads the kernel's buffer afterwards.
**Usage:** "Send me the whole boot log from the serial console, not just the last line."
**Related:** U-Boot, kernel panic (unable to mount root fs), COM port (/dev/ttyUSB0, ttyACM0), kernel command line (boot arguments)
**Plain:** A running diary the device writes while starting up, which shows where it got stuck.
**Simple:** A checklist read aloud during takeoff: the last item heard tells you where things stopped.

### root filesystem (rootfs)
**Meaning:** The main directory tree mounted at / with the init program, shell, libraries, configuration and applications. Embedded builds generate it as an image sized for the device's storage.
**Usage:** "The library is missing from the rootfs, add the package to the image."
**Related:** initramfs, SquashFS firmware image, Yocto layer and recipe (BitBake), read-only root filesystem
**Plain:** All the folders and files the device needs to run once Linux has started.
**Simple:** The fully stocked workshop that the engine room hands over to: tools, manuals and materials in their places.

### initramfs
**Meaning:** A compressed archive the kernel unpacks into RAM as a first temporary root. On embedded devices it can load modules, unlock or check storage, run recovery or updates, and then switch to the real root filesystem.
**Usage:** "Do the update from initramfs, then nothing on the real root is in use."
**Related:** root filesystem (rootfs), U-Boot, overlayfs, kernel panic (unable to mount root fs)
**Plain:** A small temporary set of files held in memory that helps the system get started.
**Simple:** The toolbox you carry in to open the fuse cabinet before the house has power.

### read-only root filesystem
**Meaning:** Running with the system files mounted without write access, with changing data placed in RAM or a separate partition. It greatly reduces damage from sudden power cuts and accidental changes.
**Usage:** "Make root read-only and keep logs in tmpfs, users just pull the plug."
**Related:** SquashFS firmware image, overlayfs, SD card corruption, tmpfs
**Plain:** The device's system files are locked against changes, so switching it off abruptly does little harm.
**Simple:** A printed menu under glass: guests can read it all day, but nobody can scribble on it.

### overlayfs
**Meaning:** A Linux filesystem that stacks a writable upper directory over a read-only lower one and shows them as one. Devices use it to keep the base image untouched, and wiping the upper layer restores factory state.
**Usage:** "Factory reset just clears the overlay's upper directory."
**Related:** SquashFS firmware image, read-only root filesystem, OpenWrt, tmpfs
**Plain:** Changes are written on a separate layer on top, while the original files stay as they were.
**Simple:** A clear sheet over a map: draw on the sheet, wipe it, and the map is untouched.

### SD card corruption
**Meaning:** Damaged filesystem or card content, commonly after power is cut during writes, and also from worn or poor-quality cards. Reduce writes, use a read-only root, shut down cleanly or choose eMMC or industrial cards.
**Usage:** "Third corrupted card this month, someone keeps yanking the power."
**Related:** read-only root filesystem, overlayfs, eMMC, wear leveling
**Plain:** The memory card's contents get scrambled, often because power vanished while it was saving.
**Simple:** Someone pulls your notebook away mid-sentence, leaving a torn page and perhaps a ruined index.

### UBIFS (raw NAND file system, UBI)
**Meaning:** UBIFS is a Linux file system for raw NAND flash. It sits on UBI, a layer that manages erase blocks, wear leveling and bad blocks, and is not meant for SD cards or eMMC, which handle that internally.
**Usage:** "That board has raw NAND, so format it as UBI with UBIFS volumes, not ext4."
**Related:** MTD, wear leveling, SquashFS firmware image, bad block
**Plain:** A way to organize files on bare memory chips that spreads the wear and works around bad spots.
**Simple:** A librarian who rotates which shelves get used and skips the broken ones, so no shelf wears out first.

### SquashFS firmware image
**Meaning:** A compressed read-only filesystem format often used for the root of routers and other devices. It saves flash, cannot be modified in place, and is updated by replacing the whole image or adding a writable overlay.
**Usage:** "Unpack the SquashFS from the image to check which version of the library shipped."
**Related:** overlayfs, binwalk, OpenWrt, read-only root filesystem
**Plain:** The device's files packed tightly into one bundle that can be read but not edited.
**Simple:** A vacuum-packed bag of clothes: it takes little space, and to change the contents you pack a new one.

### Yocto layer and recipe (BitBake)
**Meaning:** In the Yocto Project, a recipe tells the BitBake tool how to fetch, configure, build and install one piece of software, and a layer groups related recipes and settings. Board support and product changes live in their own layers.
**Usage:** "Don't edit the vendor layer, override the recipe with a bbappend in ours."
**Related:** BitBake, board support package, root filesystem (rootfs), Buildroot
**Plain:** Instruction files for building a custom Linux system, organized into stackable folders.
**Simple:** Recipe cards sorted into binders: the base binder stays as bought, and your own changes go in yours.

### OpenWrt
**Meaning:** A Linux distribution for routers and similar devices with a writable filesystem, package management and a web interface. Firmware is device-specific, so the exact hardware model and revision must match before flashing.
**Usage:** "Check the hardware revision before flashing OpenWrt, version two uses a different chip."
**Related:** SquashFS firmware image, overlayfs, LuCI, sysupgrade
**Plain:** Free replacement software for many home routers that you can extend with extra features.
**Simple:** Like moving from a phone with fixed functions to one where you can install apps, if your model is supported.

### cross-compilation sysroot
**Meaning:** A directory on the build PC holding the target's headers and libraries, which the cross compiler and linker search instead of the host's. It must match what is on the device, or builds fail or crash there.
**Usage:** "It links against a newer C library than the board has, point the build at the right sysroot."
**Related:** toolchain (embedded toolchain), cross-compiling (arm-none-eabi-gcc), target vs host, root filesystem (rootfs)
**Plain:** A copy of the device's essential files kept on your computer, so you can build programs that fit it.
**Simple:** A tailor keeps your measurements and a dummy of your shape, so the suit fits without you there.

### board vendor kernel (vendor BSP kernel)
**Meaning:** A Linux kernel fork that a chip or board maker ships with its board support package, carrying drivers not yet upstream. It often stays on an old version, which makes security fixes and upgrades harder.
**Usage:** "The video encoder only works on the vendor kernel, so we're stuck on that version for now."
**Related:** mainline kernel support, board support package, device tree blob (DTB), kernel module
**Plain:** A customized copy of Linux from the hardware maker that works with their board but is hard to update.
**Simple:** A car that only one garage has parts for: it runs fine until you want something changed.

### mainline kernel support
**Meaning:** A board or chip works with the official Linux source, its drivers and device tree having been accepted upstream. That means easier updates, though some features may arrive later than in the vendor kernel.
**Usage:** "Pick a chip with mainline support so we can keep getting kernel fixes for years."
**Related:** board vendor kernel (vendor BSP kernel), device tree blob (DTB), upstreaming, long-term support kernel
**Plain:** The standard Linux everyone shares already knows how to run this hardware.
**Simple:** A lamp that takes standard bulbs sold everywhere, instead of one special bulb from its maker.

### kernel module (out-of-tree driver)
**Meaning:** A driver or feature built as a separate file that the device's Linux kernel loads at run time. An out-of-tree module lives outside the official kernel sources, so the team has to rebuild and often adjust it for every kernel update on the board.
**Usage:** "The Wi-Fi chip's out-of-tree module doesn't compile against the new kernel, so the image upgrade is stuck."
**Related:** device tree, Linux device driver (platform driver), cross-compilation, board support package (BSP)
**Plain:** An add-on piece for the core of the operating system, often to make one chip on the device work. If it comes from outside the official code, someone must keep it up to date by hand.
**Simple:** Like an extra part a carmaker never designed: it bolts on fine, but after a new model comes out you have to make it fit again.

### Linux device driver (platform driver)
**Meaning:** Kernel code that operates a piece of board hardware and offers it to programs through a standard interface. A platform driver handles hardware that cannot announce itself, such as blocks inside the processor, and is matched to it through the device tree.
**Usage:** "The probe function never runs, check that the compatible string in the device tree matches the platform driver."
**Related:** device tree, kernel module (out-of-tree driver), userspace driver (UIO), sysfs
**Plain:** A driver is the software that tells Linux how to talk to a part on the board. Some parts have to be listed in a description file so Linux knows they exist.
**Simple:** A guest list at the door: the built-in timer can't introduce itself, so it must be on the list before its driver comes to serve it.

### real-time Linux (PREEMPT_RT)
**Meaning:** A Linux kernel configured so that high-priority tasks can interrupt almost everything else, which limits the worst-case response delay. It makes timing on a device more predictable, but it does not make code faster and gives no guarantee by itself for badly written drivers or applications.
**Usage:** "With PREEMPT_RT the worst-case latency on the control loop dropped enough that we don't need a second microcontroller."
**Related:** determinism (predictable timing), latency, task priority, heterogeneous multicore (Cortex-A plus Cortex-M)
**Plain:** A version of Linux that reacts to urgent things within a more predictable time. It matters when a machine must not be kept waiting.
**Simple:** An ambulance gets through because other cars must pull over at once. The trip isn't driven faster, it just has fewer unpredictable holdups.

### userspace driver (UIO)
**Meaning:** A driver that runs mostly as an ordinary program and accesses the hardware registers through a small kernel helper. The UIO (Userspace I/O) framework maps device memory into the program and passes interrupts on to it, so little custom kernel code is needed.
**Usage:** "We use UIO for our FPGA block, so a bug in the driver crashes the app and not the whole system."
**Related:** Linux device driver (platform driver), memory map, kernel module (out-of-tree driver)
**Plain:** Controlling a piece of hardware from a normal program instead of from inside the core of the operating system. Mistakes are then less dangerous and easier to find.
**Simple:** Repairing a lamp on your workbench instead of inside the fuse box: if you slip, the rest of the house keeps its power.

### systemd service on a device
**Meaning:** A small unit file that tells systemd to start the product's application at boot, restart it if it crashes and collect its log output. It can also state what must be ready first, such as the network or a mounted data partition.
**Usage:** "Put Restart=on-failure in the service file, so the kiosk app comes back by itself after a crash."
**Related:** init system (BusyBox init), watchdog on Linux (/dev/watchdog), journal
**Plain:** A short set of instructions that makes the device start its main program on its own after power-on and start it again if it stops.
**Simple:** A vending machine has no one to double-click its program. The service file is the standing order: run this at power-on, and again whenever it dies.

### init system (BusyBox init)
**Meaning:** The first program the Linux kernel starts, which then launches all other services and keeps watch over the system. Small devices often use BusyBox init with a short configuration file and a few shell scripts, while larger ones typically use systemd.
**Usage:** "The image uses BusyBox init, so add the app to a startup script in /etc/init.d instead of writing a unit file."
**Related:** BusyBox, systemd service on a device, boot time optimization, root file system
**Plain:** The starter program of the system. It runs first and switches everything else on in the right order.
**Simple:** The first employee to arrive in the morning, who unlocks the doors, turns on the lights and tells the others to get going.

### watchdog on Linux (/dev/watchdog)
**Meaning:** A hardware timer exposed to programs as a device file that reboots the board unless it is written to regularly. A service feeds it only while the system and the main application are healthy, so a hang ends in an automatic restart.
**Usage:** "Don't feed /dev/watchdog from a separate cron job, otherwise it keeps getting fed even when our app is frozen."
**Related:** watchdog timer, systemd service on a device, self-test (power-on self-test, POST)
**Plain:** A countdown built into the device. The software has to keep resetting it, and if it ever stops doing so, the device restarts itself.
**Simple:** A train driver must press a button every so often. If nobody presses it, the train assumes something is wrong and stops on its own.

### boot time optimization
**Meaning:** Reducing the time from power-on until the device is usable, by measuring each stage and trimming the bootloader, kernel, drivers and startup services. Common steps are removing unused features, starting the main application early and delaying everything that can wait.
**Usage:** "The customer wants the screen up in three seconds, and right now we waste two of them waiting for the network."
**Related:** bootloader, init system (BusyBox init), Kconfig (menuconfig), kernel
**Plain:** Making the device ready sooner after you switch it on, by cutting or postponing work that isn't needed right away.
**Simple:** A shop that unlocks the door first and restocks the back shelves later serves its first customer much sooner.

### containers on edge devices (balena, Docker on Pi)
**Meaning:** Packaging the device application with its libraries into container images that run on a small Linux board in the field. New versions are pulled and swapped without reinstalling the operating system, and platforms such as balena manage this for many devices at once.
**Usage:** "We ship the sensor service as a container, so updating two hundred gateways is just a new image."
**Related:** over-the-air update, golden image (fallback firmware), Docker image
**Plain:** The app travels in a sealed box with everything it needs. To update a device out in the world, you send a new box and swap it in.
**Simple:** Like swapping a game cartridge: the console stays as it is, and the whole program is replaced in one piece.

### Armbian
**Meaning:** A community-maintained Linux distribution based on Debian or Ubuntu that provides ready images for many Arm single-board computers, especially non-Raspberry Pi ones. It adds board-specific kernels, bootloaders and setup tools, and support quality differs from board to board.
**Usage:** "The vendor image for this board is ancient, try the Armbian one."
**Related:** single-board computer, board support package (BSP), Orange Pi (Rock Pi, Radxa)
**Plain:** A ready-made Linux system you can put on many small computer boards that don't come with well-kept software of their own.
**Simple:** One tailor who makes the same suit fit many different body shapes, some better than others.

### Orange Pi (Rock Pi, Radxa)
**Meaning:** Families of single-board computers offered as alternatives to the Raspberry Pi, with Rock Pi being a product line from Radxa. They often give more hardware for the money, but software support, documentation and community help vary much more between models.
**Usage:** "The Orange Pi is cheaper and has more RAM, but check that the camera actually works on mainline Linux first."
**Related:** single-board computer, Armbian, Rockchip and NXP i.MX processors, Raspberry Pi
**Plain:** Other small, cheap computers on a single board, similar to the well-known Raspberry Pi. The hardware can be strong, while the software help may be thinner.
**Simple:** A no-name phone with great specs: a bargain, until you look for updates or someone who has solved your problem before.

### Rockchip and NXP i.MX processors
**Meaning:** Two common families of Arm application processors in Linux-based products. Rockchip chips appear widely in single-board computers, media and display devices, while NXP i.MX parts are popular in industrial and automotive designs for their long availability and documentation.
**Usage:** "For a product we have to sell for ten years, I'd take an i.MX with a longevity commitment."
**Related:** system on chip (SoC), board support package (BSP), i.MX RT (crossover MCU), device tree
**Plain:** Two popular kinds of main chip inside devices that run Linux, such as smart displays, media boxes and factory terminals.
**Simple:** Like choosing an engine for a van: one gives lots of power per euro, the other promises spare parts for many years.

### log rotation (full storage)
**Meaning:** Limiting how much space log files may use on a device by capping their size, renaming or compressing old ones and deleting the oldest. Without it, logs slowly fill the small flash storage until updates and applications start failing, and constant writing also wears the flash.
**Usage:** "The units in the field stopped saving settings because one chatty service filled the whole partition with logs."
**Related:** flash wear, systemd service on a device, logging over serial (ESP_LOG, log levels)
**Plain:** Throwing away old diary entries of the device automatically so its small memory doesn't fill up.
**Simple:** A security camera that records over the oldest footage keeps working for years. One that never deletes anything stops when the card is full.

### musl libc
**Meaning:** A small, clean implementation of the C standard library used by compact Linux systems, including Alpine and many embedded images. It is an alternative to glibc, and prebuilt binaries made for glibc usually do not run on a musl system without changes.
**Usage:** "The vendor's binary says not found on our musl image because it was built against glibc."
**Related:** glibc, static linking, BusyBox, cross-compilation
**Plain:** A slim version of the basic toolbox that almost every program written in C depends on. It saves space on small devices.
**Simple:** Two sizes of screw with the same purpose: a part made for one won't simply fit the other.

### QEMU board emulation
**Meaning:** Using the QEMU emulator to run firmware or a Linux image built for another processor on a development PC. It is handy for testing boot and application logic without hardware, but only the boards and peripherals that QEMU models will behave, and timing differs from the real device.
**Usage:** "Boot the image in QEMU in CI, then we only need the real board for the sensor tests."
**Related:** cross-compilation, firmware CI (automated firmware build), hardware-in-the-loop (HIL), emulator
**Plain:** Your PC pretends to be the small device, so you can try its software without having the device on your desk.
**Simple:** A flight simulator: great for practicing procedures, but it won't tell you how this particular plane's worn brakes feel.

### V4L2 (camera on Linux)
**Meaning:** Video4Linux2, the Linux kernel interface for cameras and video hardware. Applications open a device such as /dev/video0, choose a pixel format and resolution and receive frames through it, and on many embedded chips it also controls hardware video encoders and the camera pipeline.
**Usage:** "Run v4l2-ctl to list the formats, the sensor probably doesn't offer the resolution you're asking for."
**Related:** GStreamer, device tree, MIPI CSI, pixel format
**Plain:** The standard way programs on Linux talk to a camera: ask what it can do, pick a setting and collect the pictures.
**Simple:** A universal remote for cameras: different makes, same buttons for picking picture size and starting to record.

### framebuffer and DRM/KMS (embedded display)
**Meaning:** Two ways Linux drives a screen. The old framebuffer interface exposes the picture as a block of memory, while DRM/KMS (Direct Rendering Manager with Kernel Mode Setting) manages display modes, layers and tear-free buffer switching and is the choice for new designs.
**Usage:** "Writing straight to /dev/fb0 works for the boot logo, but for smooth animation we should use DRM/KMS."
**Related:** Qt for embedded (EGLFS), double buffering (ping-pong buffer), GPU in an SoC (embedded graphics)
**Plain:** The two roads for getting an image onto a device's screen without a normal desktop. The newer one handles smooth movement much better.
**Simple:** One way is painting on the window while people look. The newer way paints a second pane and swaps the panes in an instant.

### Qt for embedded (EGLFS)
**Meaning:** Using the Qt framework to build a device's full-screen user interface. With the EGLFS platform plugin, the application draws directly through the graphics hardware without a desktop environment or window system, which suits kiosks, instruments and control panels.
**Usage:** "Start the HMI with the eglfs platform, we don't need X11 just to show one window."
**Related:** framebuffer and DRM/KMS (embedded display), GPU in an SoC (embedded graphics), HMI, kiosk mode
**Plain:** A toolkit for making the touch screens of devices, where one app fills the whole display and there is no desktop behind it.
**Simple:** A ticket machine shows only its own screens: no taskbar, no icons, just the one program from edge to edge.
