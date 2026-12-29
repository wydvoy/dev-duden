# Boards, Frameworks and Firmware Tools

Maker boards, vendor frameworks, RTOS platforms, flashing tools, simulators and libraries used to build firmware.

### development board (dev board, evaluation board, eval kit)
**Meaning:** A ready-made board that carries a chip together with power, a USB connection, often a debugger, and broken-out pins. Teams write firmware on it before their own hardware exists, but its pin choices and power draw rarely match the final product.
**Usage:** "Start on the dev board this week, our own PCB won't be back until March."
**Related:** board bring-up, pinout, Arduino, STM32
**Plain:** A practice board with the chip already wired up and easy to plug in. You can start programming before the real product is built.
**Simple:** Learning to drive in the school's car while your own is still at the factory.

### Arduino sketch (setup() and loop())
**Meaning:** An Arduino program. It has a setup() function that runs once after reset and a loop() function that is called again and again; the Arduino build adds the hidden main() and function prototypes.
**Usage:** "Move the sensor init into setup(), your sketch re-creates it on every loop."
**Related:** Arduino, Superloop, serial monitor, flashing
**Plain:** A small program for an Arduino board. One part runs once at the start, the other part repeats for as long as the board has power.
**Simple:** A shopkeeper unlocks the door once in the morning, then serves customer after customer all day.

### expansion board (shield, HAT, wing)
**Meaning:** An add-on board that stacks onto a main board's headers to add a function such as motor control, networking or a display. Arduino calls them shields and Raspberry Pi calls them HATs; two stacked boards can clash over the same pins or bus address.
**Usage:** "The motor shield already uses pin 10, so move chip select somewhere else."
**Related:** Arduino, Raspberry Pi, pinout, I2C address conflict
**Plain:** An extra board that plugs on top of the main one and gives it a new ability, such as driving motors.
**Simple:** Clipping a flash onto the top of a camera.

### breakout board (sensor module)
**Meaning:** A small board that brings the pins of a tiny chip out to widely spaced holes, usually with the regulator, capacitors and pull-ups the chip needs. It makes surface-mount parts usable on a breadboard.
**Usage:** "Grab the breakout for that accelerometer, nobody is hand-wiring an LGA package."
**Related:** breadboard, through-hole vs SMD, Pull-up resistor, Qwiic
**Plain:** A chip too small to handle is mounted on a bigger board with easy connection points.
**Simple:** A travel adapter that turns an awkward plug into one that fits your socket.

### Qwiic / STEMMA QT
**Meaning:** Compatible connector systems from SparkFun and Adafruit that carry power, ground and I2C over a small 4-pin JST cable. Boards can be chained without soldering, as long as every device on the bus has its own address.
**Usage:** "Use the Qwiic port, then we can daisy-chain the display and the sensor without soldering."
**Related:** I2C, breakout board, JST connector, I2C address conflict
**Plain:** A standard small plug for connecting sensors and displays to hobby boards. No soldering is needed.
**Simple:** Linking fairy light strings by plugging the end of one into the start of the next.

### Arduino UNO Q
**Meaning:** An Arduino board that pairs a Qualcomm application processor running Debian Linux with an STM32 microcontroller for real-time I/O. Programs on the two sides call each other through a remote procedure call layer named Bridge.
**Usage:** "Run the camera model on the Linux side of the UNO Q and keep the motor loop on the microcontroller."
**Related:** Arduino, microprocessor vs microcontroller, STM32, Zephyr
**Plain:** A board with two brains. One handles heavy work like a small computer, the other controls pins with exact timing.
**Simple:** A restaurant with a manager planning the evening and a line cook who never takes their eyes off the pan.

### ESP8266
**Meaning:** An older low-cost Wi-Fi microcontroller from Espressif that made cheap connected gadgets popular. It has a single core, no Bluetooth and few usable pins, so new designs usually pick an ESP32 variant.
**Usage:** "Those smart plugs still run on an ESP8266, so don't expect Bluetooth setup."
**Related:** ESP32, ESPHome, Arduino, MCU
**Plain:** A cheap, older chip that lets small gadgets join Wi-Fi. Newer chips from the same maker can do more.
**Simple:** The basic prepaid phone that got everyone calling, long before smartphones took over.

### ESP-IDF (Espressif IoT Development Framework)
**Meaning:** Espressif's official C framework for ESP32 chips. It bundles FreeRTOS, drivers, networking, OTA support and a CMake build run through the idf.py tool, and it exposes features that the Arduino layer hides.
**Usage:** "We need fine control over light sleep, so port this from Arduino to ESP-IDF."
**Related:** ESP32, FreeRTOS, Kconfig, OTA
**Plain:** The chip maker's own toolkit for programming ESP32 chips. It takes more effort than the beginner tools but gives full control.
**Simple:** Driving a manual gearbox instead of an automatic.

### Raspberry Pi Pico (RP2040, RP2350)
**Meaning:** A low-cost microcontroller board built on Raspberry Pi's own chips: the RP2040 on the first Pico and the RP2350 on the Pico 2. It runs bare-metal C, MicroPython or an RTOS rather than Linux, and is known for its programmable I/O blocks.
**Usage:** "A Pico is enough here, it just reads two encoders and talks USB."
**Related:** PIO, UF2, Raspberry Pi, MicroPython
**Plain:** A tiny, cheap board for controlling electronics. Despite the name, it is not a small desktop computer like the other Raspberry Pi boards.
**Simple:** A kitchen timer next to a laptop: far less capable, but perfect for one job.

### PIO (programmable I/O, PIO state machine)
**Meaning:** Small state machines inside Raspberry Pi's RP2040 and RP2350 chips that run short programs to drive or sample pins with cycle-exact timing. They can implement unusual interfaces without loading the CPU, which replaces much bit banging.
**Usage:** "Do the LED protocol in PIO, then interrupts can't break the timing."
**Related:** bit banging, Raspberry Pi Pico, addressable LED, DMA
**Plain:** Tiny helpers inside the chip that switch pins at exact moments. The main processor is free to do other work.
**Simple:** A drummer keeping the beat so the singer can concentrate on the song.

### Teensy
**Meaning:** A family of small, fast USB microcontroller boards from PJRC that work with the Arduino IDE. The Teensy 4.x boards use a 600 MHz Cortex-M7, which makes them popular for audio, MIDI and custom USB devices.
**Usage:** "The Uno can't do that FFT in time, try a Teensy 4.1."
**Related:** Arduino, Cortex-M, HID, DSP
**Plain:** A very small and unusually fast hobby board, often used for music gear and custom keyboards.
**Simple:** A go-kart with a racing engine.

### micro:bit
**Meaning:** A pocket-size educational board created for schools, with buttons, an LED grid, motion sensing and radio built in. Pupils program it with blocks, MicroPython or C++.
**Usage:** "For the workshop use micro:bits, the kids can have something blinking in ten minutes."
**Related:** MicroPython / CircuitPython, Arduino, development board
**Plain:** A small board made for teaching children to code. Lights, buttons and a motion sensor are already on it.
**Simple:** A beginner's paint set with brushes, colors and paper all in one box.

### Jetson (NVIDIA Jetson)
**Meaning:** NVIDIA's family of embedded computer modules that combine Arm CPU cores with a CUDA-capable GPU and run Linux. They are common in robots and smart cameras that must run neural networks locally, within a chosen power mode.
**Usage:** "The detector drops to 8 fps on the Jetson once it falls back to the low power mode."
**Related:** SoM, SBC, Isaac ROS, Thermal throttling
**Plain:** A small computer with a strong graphics chip. Robots and cameras use it to run AI on the spot.
**Simple:** A food truck with a full restaurant stove inside.

### BeagleBone (BeagleBoard)
**Meaning:** A family of open-hardware Linux single-board computers with many I/O pins. Several models include PRUs, small real-time cores that toggle pins with predictable timing next to Linux.
**Usage:** "Put the stepper pulses on the BeagleBone's PRU, Linux alone will jitter."
**Related:** SBC, Raspberry Pi, real-time Linux, Jitter
**Plain:** A small Linux computer with lots of connection points for electronics. Some models have extra mini processors for exact timing.
**Simple:** An office worker with a dedicated assistant who does nothing but stamp letters on the second.

### nRF52 (Nordic nRF series)
**Meaning:** Nordic Semiconductor's popular Bluetooth Low Energy microcontrollers, Cortex-M4 chips with an integrated 2.4 GHz radio. They are common in wearables and beacons because of their low power use; Nordic's current SDK is based on Zephyr.
**Usage:** "Pick an nRF52, it has to run for a year on a coin cell."
**Related:** Zephyr, Bluetooth / BLE, battery, duty cycling
**Plain:** A family of chips with built-in Bluetooth that use very little power. They sit in many fitness bands and trackers.
**Simple:** A hibernating animal that wakes for a moment, calls out, and goes straight back to sleep.

### STM32CubeMX (.ioc file)
**Meaning:** ST's graphical configuration tool for STM32 chips. It assigns pins, sets up the clock tree and generates initialization code from an .ioc project file; hand edits outside the marked user sections are lost when code is generated again.
**Usage:** "Your fix vanished because it wasn't between the USER CODE markers when CubeMX regenerated."
**Related:** STM32, vendor HAL, pin multiplexing, clock tree
**Plain:** A tool where you click together how a chip's pins and clocks should work. It then writes the setup code for you.
**Simple:** A kitchen planner: you drag the cabinets into place and it prints the assembly plan.

### vendor HAL (hardware abstraction layer, LL drivers)
**Meaning:** A chip maker's library of functions that configure peripherals without direct register writes. It speeds up development and porting within a chip family, but adds code size and overhead, so hot paths may use a thinner low-layer API or registers.
**Usage:** "The HAL call takes too long inside this interrupt, write the register directly."
**Related:** Peripheral register, STM32CubeMX, CMSIS, BSP
**Plain:** Ready-made functions from the chip maker, so you don't have to know every internal switch of the chip.
**Simple:** Pressing "espresso" on a machine instead of setting pressure and temperature by hand.

### PlatformIO (platformio.ini)
**Meaning:** A cross-platform build system, library manager and VS Code extension for embedded projects. Board, framework and pinned library versions live in platformio.ini, so a project builds the same way on every machine and in CI.
**Usage:** "Pin the library version in platformio.ini so CI and your laptop build the same firmware."
**Related:** Arduino, ESP-IDF, flashing, serial monitor
**Plain:** One tool that builds programs for many kinds of boards. A small settings file remembers exactly what each project needs.
**Simple:** A recipe card that lists the exact brand of every ingredient, so the cake turns out the same anywhere.

### devicetree (.dts, overlay)
**Meaning:** A data file that describes hardware, such as which peripherals exist, their addresses, pins and interrupts, separately from driver code. Linux loads a compiled version at boot, while Zephyr turns it into C macros at build time; overlays change parts of it.
**Usage:** "The driver never probes because the sensor node is still status disabled in the devicetree."
**Related:** Zephyr, U-Boot, Kconfig, pin multiplexing
**Plain:** A description of what hardware is on the board and how it is connected. The software reads it instead of guessing.
**Simple:** The seating plan a waiter checks to know who sits at which table.

### Eclipse ThreadX (formerly Azure RTOS)
**Meaning:** A small, mature real-time operating system with companion file system, network, USB and GUI components. Microsoft sold it as Azure RTOS and then moved it to the Eclipse Foundation as open source under the MIT license.
**Usage:** "The old Azure RTOS docs still apply, it's just called Eclipse ThreadX now."
**Related:** RTOS, FreeRTOS, Zephyr, Preemption
**Plain:** A small operating system for devices that must react on time. It changed owner and name, and is now open source.
**Simple:** A corner shop that keeps the same shelves and staff after a new sign goes up.

### Apache NuttX
**Meaning:** An open-source real-time operating system that follows POSIX and offers Unix-like features such as a shell, file systems and device files on microcontrollers. Drone autopilot software PX4 runs on it.
**Usage:** "On the flight controller you get a NuttX shell, so just run top to see the tasks."
**Related:** RTOS, flight controller, Zephyr, POSIX
**Plain:** A small operating system for tiny chips that feels like a mini Linux. Many drones use it.
**Simple:** A camper van kitchen: tiny, but the stove, sink and fridge are where you expect them.

### Mbed OS (Arm Mbed)
**Meaning:** Arm's former IoT operating system and online compiler for Cortex-M boards. It reached end of life in July 2026, and Arm's online build tools were due to close with it, so existing projects should move to an alternative such as Zephyr.
**Usage:** "Don't start anything new on Mbed, it's end of life."
**Related:** Zephyr, RTOS, Cortex-M, end of life
**Plain:** A system for programming small Arm chips that its maker has stopped supporting. New projects should use something else.
**Simple:** A train line that has closed: the old tickets are nice souvenirs, but you need another route.

### Embassy (async embedded Rust)
**Meaning:** A Rust framework for microcontrollers that runs async tasks cooperatively on an executor. Waiting tasks let the CPU sleep until an interrupt arrives; a task that never awaits blocks the others at the same priority.
**Usage:** "With Embassy the button and the radio are just two async tasks, no RTOS needed."
**Related:** embedded Rust, probe-rs, Cooperative scheduling, RTIC
**Plain:** A toolkit for writing small-device programs that juggle several jobs. While all of them wait, the chip sleeps.
**Simple:** One waiter serving many tables: takes an order, moves on, and returns when the kitchen bell rings.

### RTIC (Real-Time Interrupt-driven Concurrency)
**Meaning:** A Rust concurrency framework for microcontrollers that maps tasks to hardware interrupt priorities. Shared data is checked at compile time and guarded by raising priority briefly, which rules out deadlocks and data races.
**Usage:** "RTIC won't even compile if two tasks touch that buffer without a lock."
**Related:** embedded Rust, Embassy, Priority ceiling protocol, Interrupt priority
**Plain:** A Rust toolkit in which the chip's own priority system decides which job runs. Unsafe sharing is caught before the program runs.
**Simple:** An emergency room where the triage color, not the queue, decides who is treated next.

### probe-rs (cargo-embed, cargo-flash)
**Meaning:** A Rust-based toolkit that flashes and debugs Arm and RISC-V microcontrollers through common debug probes. It can stream logs and serve as a VS Code debugger, often replacing a separate OpenOCD and GDB setup.
**Usage:** "Set probe-rs as the cargo runner, then cargo run flashes the board and shows the logs."
**Related:** embedded Rust, OpenOCD, SWD, RTT
**Plain:** A tool that loads your program onto a chip and lets you watch what it does, all with one command.
**Simple:** A coffee machine that grinds, brews and pours after a single button press.

### RTT (Real-Time Transfer)
**Meaning:** A SEGGER technique for logging through a debug probe: firmware writes to a ring buffer in RAM and the probe reads it while the CPU keeps running. It is much faster than UART or semihosting, but needs a probe attached.
**Usage:** "Switch the logs to RTT, the UART prints are what breaks your timing."
**Related:** SWO, semihosting, Ring buffer, Debug probe
**Plain:** The device drops log messages into its memory and the debugger picks them up. The program is hardly slowed down.
**Simple:** Dropping notes in a tray that a colleague empties quietly, without interrupting your work.

### defmt (deferred formatting)
**Meaning:** A Rust logging framework for microcontrollers that sends compact IDs and raw values, and leaves text formatting to the host computer. This keeps strings out of flash and logging fast, but the host needs the matching ELF file to decode it.
**Usage:** "The log is gibberish because you're decoding defmt with yesterday's ELF."
**Related:** embedded Rust, RTT, ELF, probe-rs
**Plain:** The device sends short codes instead of full sentences. The computer translates them back into readable messages.
**Simple:** Ordering "number 14" at a takeaway; the menu on the wall says what it means.

### MCUboot
**Meaning:** An open-source secure bootloader for 32-bit microcontrollers. It checks the signature of a firmware image before starting it, installs updates from a second slot and can revert if the new image is never confirmed.
**Usage:** "The update rolled back because the app never marked its image as confirmed in MCUboot."
**Related:** Bootloader, Image signing, A/B update, Rollback
**Plain:** A small starter program that only runs trusted software. If an update fails, it can return to the previous version.
**Simple:** A doorman who checks the new tenant's papers and keeps the old tenant's key, just in case.

### UF2 (USB Flashing Format)
**Meaning:** A firmware file format, created by Microsoft, for drag-and-drop flashing. A board in bootloader mode appears as a USB drive and programs itself from the UF2 file copied onto it.
**Usage:** "Hold BOOTSEL, plug it in, and drop the UF2 onto the drive."
**Related:** flashing, Bootloader, Raspberry Pi Pico, Binary image
**Plain:** A file type that lets you update a board by copying a file onto it, like onto a USB stick.
**Simple:** Sliding a new cartridge into a game console: put it in, and it plays the new game.

### esptool (esptool.py)
**Meaning:** Espressif's command-line tool that talks to the ROM bootloader of ESP chips over serial or USB. It writes, reads and erases flash and reports chip details; ESP-IDF and other build tools use it behind the scenes.
**Usage:** "Run esptool erase-flash first, there's an old config stuck in there."
**Related:** ESP32, flashing, Boot ROM, ESP-IDF
**Plain:** A tool for putting programs onto ESP chips, or wiping them clean, through a cable.
**Simple:** A tape deck that can record, play back or erase the cassette.

### AVRDUDE
**Meaning:** A command-line programmer for AVR microcontrollers that writes flash, EEPROM and fuse bits through many kinds of programmers. The Arduino IDE uses it to upload to classic AVR boards, which is why its sync errors are so familiar to beginners.
**Usage:** "avrdude says not in sync, so check the port and the selected board first."
**Related:** AVR / PIC microcontrollers, Arduino, flashing, Bootloader
**Plain:** The tool that copies your program onto many Arduino boards. Its error messages often just mean the wrong port was chosen.
**Simple:** A courier who reports "nobody home" when you gave the wrong house number.

### serial monitor (serial terminal, PuTTY)
**Meaning:** A program that shows text arriving over a serial port and lets you type back, used as the first debugging tool for most boards. If the baud rate on both sides differs, the output is garbage characters.
**Usage:** "Open the serial monitor at 115200 and tell me the last line before it resets."
**Related:** UART, Baud rate, USB-to-serial adapter, Arduino
**Plain:** A window on your computer that shows the messages a small device sends over the cable.
**Simple:** A baby monitor: you hear what is going on in the other room.

### USB-to-serial adapter (USB-UART bridge, FTDI cable)
**Meaning:** A chip or cable that converts USB to logic-level UART so a computer can talk to a board. Common pitfalls are missing drivers, swapped TX and RX lines, and choosing 5 V on a 3.3 V board.
**Usage:** "No output at all? Swap TX and RX on the USB-to-serial adapter."
**Related:** UART, TTL serial, logic level, serial monitor
**Plain:** A small adapter that lets a modern computer talk to a device through its simple serial pins.
**Simple:** An interpreter sitting between two people who don't share a language.

### Renode
**Meaning:** An open-source simulator from Antmicro that runs unmodified firmware on virtual boards, including several devices networked together. It lets CI test embedded software without physical hardware, as far as the peripherals are modeled.
**Usage:** "Run the firmware in Renode on every pull request and keep the real boards for nightly tests."
**Related:** QEMU, Hardware-in-the-Loop, on-target unit testing, Zephyr
**Plain:** Software that pretends to be a circuit board. You can test device programs without owning the device.
**Simple:** A flight simulator for firmware: crash as often as you like, nothing gets broken.

### Wokwi
**Meaning:** A browser-based simulator for Arduino, ESP32, Pico and similar boards with virtual LEDs, displays and sensors. It is handy for learning, sharing a reproducible example and quick CI checks, but does not reproduce real electrical problems.
**Usage:** "Share a Wokwi link so we can see your wiring and code together."
**Related:** Arduino, ESP32, Renode, breadboard
**Plain:** A website where you can wire up and program pretend electronics without buying anything.
**Simple:** A dollhouse where you try out the furniture before moving the real sofa.

### LVGL (Light and Versatile Graphics Library)
**Meaning:** An open-source C graphics library that draws buttons, charts and animations on small displays of microcontrollers and embedded Linux devices. Memory for draw buffers and the speed of the display bus usually limit smoothness.
**Usage:** "LVGL stutters because the draw buffer is only ten lines high."
**Related:** display module, DMA, SPI, capacitive touch sensing
**Plain:** A toolkit for making menus and buttons on the small screens of gadgets.
**Simple:** A box of ready-made stickers for buttons and dials that you arrange on a tiny screen.

### lwIP (lightweight IP)
**Meaning:** A compact open-source TCP/IP stack for devices with tens of kilobytes of RAM, used in many vendor SDKs. Its buffer pools and threading rules need care: raw API calls from the wrong task are a classic source of random crashes.
**Usage:** "You're calling the raw lwIP API from two tasks, that's why it corrupts."
**Related:** Ethernet MAC / PHY, RTOS, Memory pool, ESP-IDF
**Plain:** Software that gives very small devices the ability to use the internet with little memory.
**Simple:** A folding bike: not the fastest, but it gets you there and fits under the desk.

### TinyUSB
**Meaning:** An open-source USB host and device stack for microcontrollers with support for serial, HID, storage, MIDI and other classes. It avoids dynamic allocation and works across many chip families.
**Usage:** "Add a HID interface with TinyUSB so the board also shows up as a keyboard."
**Related:** USB CDC, HID, USB descriptor, Raspberry Pi Pico
**Plain:** Ready-made code that lets a small board act as a keyboard, a drive or another USB gadget.
**Simple:** A costume box: the same board can turn up as a keyboard today and a USB stick tomorrow.

### LittleFS
**Meaning:** A small file system for microcontroller flash that survives power loss and spreads wear across blocks, while using a bounded amount of RAM. It suits configuration and logs on raw NOR flash; PCs cannot read it without extra tools.
**Usage:** "Move the settings from SPIFFS to LittleFS, we keep losing files on power cuts."
**Related:** Wear leveling, Power-loss safety, FatFs, flash memory
**Plain:** A way of storing files on a tiny chip so they are not ruined when the power suddenly goes out.
**Simple:** Writing the new page fully before tearing out the old one.

### FatFs
**Meaning:** A widely used generic FAT and exFAT file system module in C for small embedded systems. It makes SD cards readable on any computer, but FAT itself can be corrupted if power fails during a write.
**Usage:** "Sync the file after each log block, FatFs won't save you if the battery dies."
**Related:** LittleFS, SDIO / SD card interface, Power-loss safety
**Plain:** Code that lets small devices read and write memory cards that also work in a normal computer.
**Simple:** Writing in a common language so anyone who finds the notebook can read it.

### newlib (newlib-nano, picolibc)
**Meaning:** A C standard library for embedded systems without a full operating system. The newlib-nano build is smaller but leaves out features such as float printing by default; picolibc is a related, newer alternative.
**Usage:** "printf prints nothing for floats because we link newlib-nano without float support."
**Related:** printf retargeting, Linker script, Heap, Bare metal
**Plain:** The basic toolbox of C functions, slimmed down for tiny devices.
**Simple:** A pocket knife instead of the full tool chest: fewer blades, but it fits in the pocket.

### ESPHome
**Meaning:** An open-source system that builds firmware for ESP and similar boards from a YAML configuration and integrates with Home Assistant. Many smart-home sensors need no hand-written C++, and later updates go over Wi-Fi.
**Usage:** "Ten lines of ESPHome YAML and the soil sensor shows up in Home Assistant."
**Related:** ESP32, ESP8266, OTA, YAML
**Plain:** A tool for making your own smart-home gadgets by filling in a settings file instead of writing a program.
**Simple:** Ordering a sandwich by ticking boxes on a form instead of cooking.
