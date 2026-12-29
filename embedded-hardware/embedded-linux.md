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
