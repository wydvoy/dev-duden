# Graphics, Audio, Input and Network Drivers

Windows frameworks and terms for drivers of specific device types.

### WDDM (Windows Display Driver Model)
**Meaning:** The driver architecture for graphics cards on Windows. A vendor supplies a user-mode driver that prepares commands and a kernel-mode miniport driver, while Windows schedules the GPU and manages video memory. Its version decides which graphics features are available.
**Usage:** "The feature needs a newer WDDM version, so older drivers have to take the fallback path."
**Related:** GPU crash, port / miniport driver model, user-mode display driver, IddCx
**Plain:** The set of rules by which graphics card drivers work with Windows.
**Simple:** Traffic rules shared by all car makers, so any car can use the same roads.

### user-mode display driver (UMD, KMD split)
**Meaning:** The part of a graphics driver that loads as a DLL into each application and turns API calls into GPU commands, while the kernel-mode driver (KMD) submits work and manages the hardware. A UMD crash usually takes down only one application.
**Usage:** "The stack ends in the vendor's UMD, so it's the game process that crashed, not the kernel."
**Related:** WDDM, GPU crash, UMDF
**Plain:** The half of a graphics driver that runs inside each program. If it fails, usually only that program closes.
**Simple:** A waiter at your table: if they drop a tray, the kitchen keeps cooking.

### IddCx (indirect display driver, IDD, virtual display driver)
**Meaning:** The Windows class extension for user-mode drivers whose monitors are not attached to a graphics card output, such as USB, wireless or virtual displays. Windows renders the desktop and the driver receives finished frames to send or store.
**Usage:** "For the headless streaming box we install an indirect display driver, so the GPU has a monitor to render to."
**Related:** WDDM, UMDF, class driver
**Plain:** A way to give Windows extra screens that are not plugged into the graphics card, even screens that do not really exist.
**Simple:** Handing finished paintings to a courier, who decides which wall they end up on.

### PortCls and WaveRT (Port Class audio driver)
**Meaning:** The classic Windows audio driver model. The system's PortCls library supplies the common logic and the vendor writes a miniport. With WaveRT the audio engine shares a buffer directly with the hardware, which allows low latency.
**Usage:** "Our PortCls miniport reports the wrong position in the WaveRT buffer, so playback crackles."
**Related:** APO, port / miniport driver model, ALSA, DMA Buffer
**Plain:** The usual building blocks for sound card drivers on Windows, including a shared buffer that keeps delays short.
**Simple:** A shared conveyor belt: one person loads sound on it while the speaker takes it off the other end.

### APO (Audio Processing Object, audio effects driver)
**Meaning:** A user-mode component that Windows loads into its audio engine to apply effects such as equalizers, noise reduction or volume limiting to a device's sound. Faulty vendor APOs are a common cause of distorted sound or audio service crashes.
**Usage:** "Turn off audio enhancements first, that bypasses the vendor's APO."
**Related:** PortCls and WaveRT, UMDF, driver package isolation
**Plain:** A small sound effect add-on from the device maker that Windows runs on everything you hear.
**Simple:** A pair of tinted glasses that changes how everything looks, without changing the world.

### WinUSB (Zadig)
**Meaning:** A Microsoft generic USB driver that lets a user-mode program talk to a device's endpoints without a custom kernel driver. Devices can request it through descriptors, and developers often assign it by hand with the tool Zadig so that libusb can open the device.
**Usage:** "Skip the kernel driver, bind the board to WinUSB and do the transfers from the app."
**Related:** USB endpoint, user-space driver, URB, INF
**Plain:** A ready-made Windows driver that lets an ordinary program talk to a USB device directly.
**Simple:** A universal remote: no special one from the maker is needed.

### HID report descriptor (HID usage page)
**Meaning:** A compact byte description in which a keyboard, mouse, gamepad or similar device tells the host what its reports contain: which bits are buttons, axes or keys, and their ranges. The system reads it, so standard input devices need no custom driver.
**Usage:** "The report descriptor says the trigger is 8 bits, but the firmware sends 10, so every axis after it is wrong."
**Related:** USB descriptor, HID minidriver, input subsystem, USB endpoint
**Plain:** A short self-description that tells the computer which data bits mean which button or stick.
**Simple:** The legend on a map: without it the symbols are just marks.

### VHF (Virtual HID Framework)
**Meaning:** A Windows framework that lets a driver create a virtual keyboard, mouse, gamepad or other input device and feed it reports. Windows treats it like real hardware, which is useful for converting inputs that do not arrive as HID.
**Usage:** "The sensor speaks I2C only, so our driver publishes a virtual HID device through VHF."
**Related:** HID report descriptor, HID minidriver, KMDF
**Plain:** A toolkit for drivers to create pretend input devices that Windows treats as real ones.
**Simple:** A ventriloquist's puppet: the audience hears the puppet talk, but someone else supplies the words.

### DDU (Display Driver Uninstaller, clean driver install)
**Meaning:** A third-party Windows tool that removes graphics driver files, registry entries and driver store packages that a normal uninstall leaves behind. It is usually run in safe mode when a driver update fails or after changing the GPU vendor.
**Usage:** "If the crash survives a DDU run and a clean install, it's probably not a leftover driver file."
**Related:** DriverStore, WDDM, pnputil / devcon, GPU crash
**Plain:** A cleaning program that removes every trace of an old graphics driver before a new one is installed.
**Simple:** Scraping off all the old wallpaper before putting up the new one.

### RSS (Receive Side Scaling)
**Meaning:** A network card feature that hashes each packet's addresses and ports to spread incoming traffic over several receive queues and CPU cores. Packets of one connection stay on one core in order, so a single heavy connection does not benefit.
**Usage:** "All interrupts land on core 0 because RSS is disabled in the virtual NIC."
**Related:** interrupt affinity, NAPI, MSI-X
**Plain:** The network card shares incoming data among several processor cores instead of overloading one.
**Simple:** Opening more checkout lanes and sending each family to one lane together.

### USB device driver
**Meaning:** A kernel or user space driver that operates one USB device or interface. It does not touch the bus hardware itself. It finds the endpoints in the descriptors and submits transfer requests to the USB core, and it must handle unplugging at any moment.
**Usage:** "Our USB driver must survive someone pulling the cable halfway through a bulk transfer."
**Related:** USB descriptor, USB endpoint, URB, USB host controller (xHCI)
**Plain:** The software that knows how to talk to one particular gadget plugged into a USB port.
**Simple:** An interpreter for one guest, who passes messages through the hotel's phone operator rather than wiring phones.

### USB descriptor
**Meaning:** A structured block of data a device returns to describe itself: vendor and product IDs, class, configurations, interfaces and endpoints. The operating system uses it to choose a driver, and drivers must validate it because a faulty or hostile device can send nonsense.
**Usage:** "The descriptor claims a longer length than it sends, so check that before parsing."
**Related:** USB enumeration, USB composite device, HID (Human Interface Device)
**Plain:** A short self-introduction each USB gadget gives, saying what it is and what it can do.
**Simple:** A new patient's form decides which doctor they see, and staff double-check it because people sometimes write nonsense.

### USB enumeration
**Meaning:** The process after a device is plugged in: the host detects it, resets the port, assigns an address, reads the descriptors, selects a configuration and binds drivers. A failure here shows up as an unknown device, long before any device driver runs.
**Usage:** "It never gets past enumeration, so look at the cable and the device firmware, not our driver."
**Related:** USB descriptor, USB host controller (xHCI), hot plug
**Plain:** The greeting that happens when you plug something in, where the computer finds out what it is.
**Simple:** A newcomer at a club gets a membership number, says what they play, and is sent to the right team.

### USB host controller (xHCI)
**Meaning:** The hardware that runs the USB bus on the host side and moves transfers to and from memory. xHCI is the standard controller interface for USB 3 and also serves slower devices. Its driver works with rings of descriptors and sits below all USB device drivers.
**Usage:** "All ports died at once, so the problem is the xHCI controller and not one device."
**Related:** USB device driver, USB enumeration, DMA, command ring
**Plain:** The chip in a computer that runs its USB ports and carries data to and from plugged-in gadgets.
**Simple:** The traffic controller of a small airfield: every plane, fast or slow, takes off only when it says so.

### USB composite device
**Meaning:** A single physical USB device that exposes several interfaces, such as a headset with audio and buttons or a webcam with a microphone. The system binds a separate driver to each function, so one part can work while another fails.
**Usage:** "It's a composite device, so match only our vendor interface and leave HID to the inbox driver."
**Related:** USB descriptor, HID (Human Interface Device), camera driver (AVStream, UVC)
**Plain:** One gadget on one plug that behaves like several devices at once.
**Simple:** A multi-tool: one object in your pocket, but the knife and the screwdriver are each used separately.

### USB device, host and OTG roles
**Meaning:** In USB the host controls the bus and starts all transfers, and the device answers. Linux calls device-side drivers gadget drivers. On-The-Go and USB-C dual role hardware let one port switch between host and device, which the driver must handle.
**Usage:** "Put the port in device mode and load a gadget driver so the board shows up as a serial port."
**Related:** USB host controller (xHCI), USB gadget, USB-C
**Plain:** One side of a USB connection is in charge and one follows. Some devices, like phones, can play either part.
**Simple:** In ballroom dancing one leads and one follows, and some dancers know both parts.

### CDC ACM (USB serial, virtual COM port)
**Meaning:** A standard USB communications class that makes a device appear as a serial port, as COM on Windows or /dev/ttyACM on Linux. Because operating systems ship a class driver, firmware developers can offer a serial link without writing their own.
**Usage:** "Make the firmware enumerate as CDC ACM and nobody has to install a driver."
**Related:** serial port driver (UART driver), USB descriptor, class driver
**Plain:** A standard way for a USB gadget to pretend to be an old-style serial port, so common tools can talk to it.
**Simple:** A modern player with an adapter that lets the old stereo think it is playing a cassette.

### HID (Human Interface Device)
**Meaning:** A device class, used over USB, Bluetooth and I2C, for keyboards, mice, controllers and similar. Each device publishes a report descriptor describing its data layout, so a generic driver can handle most of them and special features go through HID reports.
**Usage:** "Expose the knob as a HID device and we need no kernel driver at all."
**Related:** USB descriptor, report descriptor, class driver, input subsystem
**Plain:** A shared standard for things you use with your hands, such as keyboards and mice, so they work when plugged in.
**Simple:** A universal remote's instruction sheet: each device lists its buttons, and one reader understands them all.

### NDIS (Network Driver Interface Specification)
**Meaning:** The Windows framework that sits between network protocols and network card drivers. Vendors write miniport drivers against it, and filter and protocol drivers plug into the same model. It defines how packets, configuration requests and power changes are passed.
**Usage:** "The card vendor ships an NDIS miniport, and our capture tool is a lightweight filter above it."
**Related:** NIC driver (network adapter driver), net buffer list (NET_BUFFER_LIST, NBL), miniport driver
**Plain:** The set of rules Windows network drivers follow so that any network card can work with the system.
**Simple:** A standard wall socket: any appliance maker who follows the shape can plug into the house.

### NIC driver (network adapter driver)
**Meaning:** The driver for a network interface card. It sets up transmit and receive rings for DMA, hands outgoing packets to the card, passes incoming ones to the network stack and reports link state. Interrupt and polling design largely decides its performance.
**Usage:** "Packets drop under load because the NIC driver refills the receive ring too slowly."
**Related:** multi-queue NIC, NDIS (Network Driver Interface Specification), checksum offload and TSO
**Plain:** The software that lets the system send and receive data through its network card.
**Simple:** A dock worker moving parcels between the trucks outside and the shelves inside, fast enough that no truck waits.

### checksum offload and TSO
**Meaning:** Network card features that take work from the CPU. With checksum offload the card computes or verifies packet checksums, and with TCP segmentation offload the stack hands over a large buffer that the card cuts into packets. Captures on the sender can then look wrong.
**Usage:** "Those bad checksums in the capture are just offload, the card fills them in later."
**Related:** NIC driver (network adapter driver), net buffer list (NET_BUFFER_LIST, NBL), scatter-gather
**Plain:** The network card does some of the packet bookkeeping itself so the main processor has less to do.
**Simple:** You hand the shop one big roll of fabric and they cut and label the pieces for you.

### multi-queue NIC
**Meaning:** A network card with several transmit and receive queues, each able to have its own interrupt and CPU. Incoming flows are spread by hashing, known as receive side scaling, so traffic can be processed in parallel while one connection stays in order.
**Usage:** "All interrupts land on core 0, so set the queue affinity on this multi-queue card."
**Related:** interrupt affinity, MSI-X, receive side scaling, NUMA node
**Plain:** A network card with several lanes for data, so several processor cores can handle traffic at the same time.
**Simple:** A toll station with several booths, where cars from one convoy always use the same booth to stay in order.

### storage stack
**Meaning:** The chain of layers an I/O request passes through to reach a disk: file system, filters, volume manager, partition and block layer, then the device driver. Each layer may split, change or queue the request, so latency and bugs can come from any of them.
**Usage:** "Trace the request through the storage stack and see which layer holds it for two seconds."
**Related:** file system driver, volume manager, disk filter driver (volume filter), NVMe driver
**Plain:** The series of software steps that a request to save or open a file goes through before reaching the disk.
**Simple:** A parcel passing sorting desk, depot and van before reaching the house: a delay can hide at any stop.

### NVMe driver
**Meaning:** The driver for solid state drives that use NVM Express over PCIe or a network. It places commands in submission queues and reads results from completion queues, typically one pair per CPU, which allows very high parallelism with little locking.
**Usage:** "The NVMe driver gives each core its own queue pair, so don't add a global lock above it."
**Related:** storage stack, MSI-X, AHCI (SATA controller driver), multi-queue block layer
**Plain:** The software that talks to modern fast solid state drives, handling many requests at once.
**Simple:** A coffee bar where each barista has their own order slip rail and pickup shelf, so nobody queues behind others.

### AHCI (SATA controller driver)
**Meaning:** A standard register interface for SATA host controllers, so one driver works with most of them. It offers each port a single command list of up to 32 entries, which is enough for spinning disks and SATA SSDs but far narrower than NVMe.
**Usage:** "The firmware is still in legacy mode, switch it to AHCI so the standard driver binds."
**Related:** NVMe driver, storage stack, class driver
**Plain:** A common standard for the part that connects ordinary SATA disks, so the system needs only one driver for them.
**Simple:** One ticket window per platform with a short line, fine for local trains but not for a huge crowd.

### file system driver
**Meaning:** A kernel component that implements a file system such as NTFS or ext4 on top of blocks or a network. It handles names, permissions, allocation and caching, and it is harder to write than most device drivers because mistakes destroy user data.
**Usage:** "That corruption survives reboots, so suspect the file system driver before the disk."
**Related:** storage stack, virtual file system (VFS), volume manager, page cache
**Plain:** The software that organizes the raw space on a disk into the files and folders you see.
**Simple:** A librarian's catalog that turns a wall of numbered slots into titles you can ask for by name.

### volume manager
**Meaning:** A storage layer that presents logical volumes built from disks or partitions. It can join, split, mirror or stripe them and resize or snapshot volumes, as LVM and device mapper do on Linux. File systems sit on the volume, unaware of the physical disks.
**Usage:** "The file system sits on an LVM volume, so one slow disk in the stripe drags everything."
**Related:** storage stack, device mapper, disk filter driver (volume filter)
**Plain:** Software that can combine several disks into one, or cut one disk into flexible pieces.
**Simple:** Knocking down walls so three small storerooms act as one big one, or putting up partitions again.

### disk filter driver (volume filter)
**Meaning:** A driver layered in the storage stack below the file system that sees block reads and writes rather than files. It is used for full disk encryption, backup change tracking and caching. A bug in it can make the system unbootable.
**Usage:** "The encryption product is a volume filter, so our backup reads see plaintext only above it."
**Related:** storage stack, file system filter vs minifilter, volume manager
**Plain:** An add-on between the file system and the disk that can watch or change the raw data passing through.
**Simple:** A translator at the warehouse door who scrambles every box going in and unscrambles every box coming out.

### framebuffer (fbdev, simpledrm)
**Meaning:** A region of memory whose contents appear on screen. Early in boot, kernels draw into the framebuffer the firmware set up, through simpledrm or older fbdev drivers, until the real graphics driver takes over. It offers no acceleration.
**Usage:** "The console works on simpledrm and goes black when the GPU driver takes over."
**Related:** DRM (Direct Rendering Manager), early boot debugging (early printk), display driver
**Plain:** A plain block of memory that holds the picture: whatever is written there shows up on the screen.
**Simple:** A whiteboard the audience can see: write on it directly, with no projector effects.

### printer driver (Type 4, IPP class driver)
**Meaning:** Software that turns documents into data a printer accepts and exposes its options. On Windows, vendor drivers follow the older Type 3 or the more restricted Type 4 model. Microsoft is phasing them out in favor of its class driver for the Internet Printing Protocol, which needs no vendor code.
**Usage:** "Use the IPP class driver and stop shipping a driver for every model."
**Related:** class driver, vendor driver vs inbox driver
**Plain:** The software that translates your document into something the printer understands. Many new printers work with one built-in version.
**Simple:** A translator who turns your letter into the printer's language, or a printer that already speaks a common one.

### camera driver (AVStream, UVC)
**Meaning:** A driver that configures a camera and delivers frame buffers to the system. Many webcams follow the USB Video Class and use the built-in driver. Others on Windows use AVStream based drivers, and Linux exposes cameras through Video4Linux.
**Usage:** "If the webcam is UVC compliant we don't write a driver, just handle the controls."
**Related:** USB composite device, isochronous transfer, Video4Linux, class driver
**Plain:** The software that gets pictures from a camera into your video calls and recording apps.
**Simple:** A conveyor belt operator handing empty trays to the camera and passing filled ones on to the app.

### audio driver
**Meaning:** A driver that configures sound hardware and keeps a ring buffer flowing between it and memory by DMA. Data must arrive before the hardware needs it, so smaller buffers lower latency but leave less room for delays elsewhere in the kernel.
**Usage:** "Double the period size in the audio driver and see if the crackling stops."
**Related:** audio glitch (buffer underrun, xrun), DPC latency (audio dropouts), ring buffer
**Plain:** The software that feeds your sound card a steady stream of audio, on time, so speakers play without gaps.
**Simple:** Feeding a player piano's paper roll: if the paper runs out for a moment, the music stutters.

### audio glitch (buffer underrun, xrun)
**Meaning:** An audible click or gap that occurs when the audio ring buffer is not refilled in time during playback, or not emptied in time during recording. Causes include late scheduling, long interrupt or DPC work by unrelated drivers and power saving states.
**Usage:** "We log an xrun every time the Wi-Fi driver scans, so that's our latency spike."
**Related:** audio driver, DPC latency (audio dropouts), interrupt latency
**Plain:** A crackle or skip in sound, because the computer did not deliver the next bit of audio quickly enough.
**Simple:** A relay runner arrives late at the handover, and for a moment nobody carries the baton.

### virtual device driver (software device)
**Meaning:** A driver that presents a device to the system with no physical hardware behind it, such as a virtual disk, audio cable or camera. It produces and consumes the data in software, yet follows the same interfaces and crash rules as any driver.
**Usage:** "The virtual camera is just a software device that feeds frames from our app."
**Related:** virtual network adapter (Wintun, TAP-Windows), paravirtualized driver (virtio), user mode driver
**Plain:** Software that makes the computer believe a device exists when there is none.
**Simple:** A stage phone that no line connects to: the actor speaks into it, and a person backstage answers.

### Bluetooth stack (HCI)
**Meaning:** The layered software that drives Bluetooth: applications and profiles sit above protocols such as L2CAP, which sit above the Host Controller Interface. HCI is the command and event protocol to the radio chip, usually carried over USB or a serial line.
**Usage:** "Grab an HCI log and check whether the chip ever answered that command."
**Related:** L2CAP, serial port driver (UART driver), HID (Human Interface Device), firmware
**Plain:** The set of software layers between the wireless chip and things like headphones or mice.
**Simple:** A company chain of command: the radio chip only takes written orders at one desk, and everyone else goes through it.

### serial port driver (UART driver)
**Meaning:** A driver for a universal asynchronous receiver transmitter, which sends and receives bytes bit by bit over a line. It sets the speed and framing, services FIFO interrupts and often provides the first console when bringing up new hardware.
**Usage:** "Get the UART driver up first, then we can see what the rest of boot is doing."
**Related:** early boot debugging (early printk), kfifo (kernel FIFO queue), CDC ACM (USB serial, virtual COM port)
**Plain:** The software for a very simple cable connection that sends text one character at a time, often used to debug new devices.
**Simple:** A telegraph operator tapping out one letter after another, slow but nearly always working.

### GPIO controller driver
**Meaning:** A driver for the hardware block that owns a set of general purpose pins. It exposes them as lines with direction and value, often as interrupt sources too, so other drivers request a line instead of writing the controller's registers.
**Usage:** "The reset pin belongs to the GPIO controller, so get it through the GPIO API."
**Related:** GPIO pin, device tree, pinctrl, interrupt masking (interrupt enable bit)
**Plain:** The software that manages a chip's spare wires and hands them out to other drivers to switch or watch.
**Simple:** A caretaker holding all the light switches, who lends a specific one to whoever asks.

### I2C bus driver (adapter)
**Meaning:** The driver for an I2C controller, called an adapter in Linux. It performs the transfers on the bus, while separate client drivers for sensors and other chips ask it to send and receive messages, so a chip driver works on any board.
**Usage:** "The sensor driver is fine, the I2C adapter driver is timing out on every transfer."
**Related:** I2C (Inter-Integrated Circuit), sensor driver, device tree
**Plain:** The software that runs a small two-wire connection inside a device, so other software can reach the chips on it.
**Simple:** A mail carrier for one street: each household writes its own letters, and the carrier does the delivering.

### SPI controller driver
**Meaning:** The driver for the hardware that clocks data over SPI as bus master. It handles speed, mode, chip select and often DMA, while device drivers for displays, flash or radios queue messages through the SPI core.
**Usage:** "Garbage from the flash usually means the SPI controller is set to the wrong mode."
**Related:** SPI (Serial Peripheral Interface), DMA, device tree
**Plain:** The software that moves data over a fast short connection between the main chip and parts like screens or memory chips.
**Simple:** An auctioneer who sets the pace and points at one bidder at a time, who may then speak.

### watchdog driver (/dev/watchdog)
**Meaning:** A driver for a hardware timer that resets the machine unless it is refreshed in time. On Linux a user space daemon writes to /dev/watchdog regularly, so a hung system stops refreshing and reboots by itself.
**Usage:** "Enable the watchdog on the field units so a hang doesn't need a site visit."
**Related:** freeze without dump (hard hang), soft lockup, device timeout (hung device)
**Plain:** A countdown that restarts the computer if software stops checking in, which rescues frozen devices.
**Simple:** A train driver must press a button every so often, or the brakes apply on their own.

### RTC driver (real-time clock)
**Meaning:** A driver for the battery-backed clock that keeps time while the system is off. The kernel reads it at boot to set the system time, writes it back when synchronized and can program its alarm to wake the machine from sleep.
**Usage:** "The board boots with a date decades off, so the RTC driver didn't probe or the battery is dead."
**Related:** clocksource (clockevents), I2C (Inter-Integrated Circuit), suspend and resume
**Plain:** The software for the little clock that keeps running when the computer is switched off.
**Simple:** A wristwatch you check on waking, to set all the other clocks in the house.

### touchscreen driver (multi-touch)
**Meaning:** A driver that reads contact data from a touch controller, often over I2C or USB, and reports each finger's position and tracking ID to the input layer. It usually leaves gesture recognition to user space and must restore the controller after sleep.
**Usage:** "Two fingers swap IDs when they cross, check what the touchscreen driver reports."
**Related:** HID (Human Interface Device), I2C bus driver (adapter), input subsystem
**Plain:** The software that tells the system where your fingers are on the screen.
**Simple:** A spotter calling out "finger one is here, finger two is there", leaving others to decide it was a pinch.

### sensor driver
**Meaning:** A driver for a chip that measures something such as temperature, acceleration or light, usually over I2C or SPI. It converts register readings into standard units or scale factors and publishes them through a subsystem such as hwmon or IIO on Linux.
**Usage:** "The sensor driver reports millidegrees, so divide before showing it."
**Related:** I2C bus driver (adapter), SPI controller driver, IIO, hwmon
**Plain:** The software that reads measurements from small measuring chips and passes them to the system in a common form.
**Simple:** Someone who reads many different gauges and writes every value into one logbook using the same units.

### battery and charger driver (power supply class)
**Meaning:** Drivers for fuel gauge and charger chips that report charge level, voltage, health and charging state through the Linux power supply class and set charging limits. Wrong limits can damage a battery, so values come from the hardware description and datasheet.
**Usage:** "The percentage jumps around because the fuel gauge driver reads it before the chip has settled."
**Related:** device tree, I2C (Inter-Integrated Circuit), sensor driver
**Plain:** The software that tells you how full the battery is and controls how it charges.
**Simple:** A fuel gauge and a pump nozzle in one job: show how full the tank is and stop before it overflows.

### virtual network adapter (Wintun, TAP-Windows)
**Meaning:** A network interface implemented in software, whose packets go to a program instead of a wire. VPN clients use it: Wintun carries IP packets, and TAP-Windows can carry Ethernet frames. The operating system routes traffic to it like any card.
**Usage:** "The VPN installs a Wintun adapter, so check the route metric if traffic bypasses it."
**Related:** virtual device driver (software device), NDIS (Network Driver Interface Specification), VPN
**Plain:** A pretend network card that hands your traffic to a program, which is how many VPNs work.
**Simple:** A mail slot that leads not outside but to a clerk who puts every letter in a sealed envelope first.

### smart card reader driver (CCID)
**Meaning:** A driver for smart card readers. CCID is the USB device class most readers follow, so one class driver handles them and passes commands between applications and the card, which does the cryptography itself.
**Usage:** "If the reader is CCID compliant, the built-in driver is enough."
**Related:** class driver, USB descriptor, vendor driver vs inbox driver
**Plain:** The software for devices that read chip cards such as ID cards, mostly following one shared standard.
**Simple:** A slot that carries questions to the card and answers back, while the secret never leaves the card.
