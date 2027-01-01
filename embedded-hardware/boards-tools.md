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

### Arduino Uno
**Meaning:** The classic Arduino beginner board, with USB, a power jack, digital pins and analog inputs on sturdy female headers. The well-known R3 version uses an 8-bit ATmega328P with 5 V logic, and many add-on shields are designed around its pin layout.
**Usage:** "Try it on an Uno first, then we'll see if we need a faster board."
**Related:** Arduino Nano, Arduino Mega, Arduino IDE, ATmega328P
**Plain:** A small circuit board that beginners program from a computer to control lights, motors and sensors. Its pins work at 5 volts.
**Simple:** It is like a bicycle with training wheels: forgiving, well known, and almost every tutorial assumes you have one.

### Arduino Nano
**Meaning:** A narrow Arduino board that plugs straight into a breadboard. The classic version has the same ATmega328P and 5 V logic as the Uno, so most sketches move over unchanged, while newer Nano variants use other chips.
**Usage:** "The prototype works on the Uno, so I'll put a Nano in the case to save space."
**Related:** Arduino Uno, breadboard, pin header, Arduino Mega
**Plain:** A finger-sized version of the beginner board. It does much the same job but fits into tight projects.
**Simple:** Think of a travel-size toothbrush: the same job as the full one, made to fit in a small bag.

### Arduino Mega
**Meaning:** A larger Arduino board built around the ATmega2560, with far more digital pins, analog inputs, serial ports, flash and RAM than the Uno. It is picked when a project runs out of pins or memory.
**Usage:** "We need three serial ports and a pile of relays, so just use a Mega."
**Related:** Arduino Uno, I/O expander, UART, shield
**Plain:** A bigger beginner board with many more connection points, for projects with lots of parts attached.
**Simple:** Like swapping a four-outlet power strip for a long one with dozens of sockets because you keep running out.

### Arduino CLI
**Meaning:** The official command-line tool for installing board packages and libraries, compiling sketches and uploading them to boards. It lets scripts and build servers do what is otherwise clicked in the Arduino IDE, with the target chosen by a board identifier called the FQBN.
**Usage:** "The pipeline runs arduino-cli compile for every board we support, so broken builds show up early."
**Related:** Arduino IDE, sketch, Board Manager (board package URL), continuous integration
**Plain:** A way to build and upload Arduino programs by typing commands instead of clicking buttons. CLI means command-line interface.
**Simple:** Like a coffee machine on a timer: you write the steps down once, and it runs them without anyone pressing buttons.

### Library Manager (Arduino)
**Meaning:** The panel in the Arduino IDE that searches the official library index and installs or updates libraries for sensors, displays and other modules. It can also pull in other libraries that the chosen one depends on.
**Usage:** "Open the Library Manager, search for the sensor name and install it with its dependencies."
**Related:** library (Arduino library, driver library), Arduino IDE, Board Manager (board package URL), Arduino CLI
**Plain:** A built-in shop inside the programming software where you get free ready-made code for the parts you plug in.
**Simple:** You buy a new display, search its name, click install, and the code that knows how to draw on it is there.

### Board Manager (board package URL)
**Meaning:** The Arduino IDE tool that installs support for a board family, including its compiler, core code and upload tools. Third-party chips are added by pasting the maker's package index URL into the preferences first.
**Usage:** "Add the ESP32 package URL in preferences, then install it from the Board Manager."
**Related:** Arduino core, toolchain (embedded toolchain), Library Manager (Arduino), Arduino IDE
**Plain:** The place where you teach the Arduino software about other kinds of boards. The web address tells it where to download that support.
**Simple:** Like adding a new language pack to a phone keyboard before you can type in that language.

### Adafruit and SparkFun
**Meaning:** Two well-known makers of breakout boards, development boards and electronics parts. Their boards usually come with schematics, Arduino or Python libraries and step-by-step guides, which is why hobbyists and prototype builders often start there.
**Usage:** "Grab the Adafruit or SparkFun breakout for that sensor, the wiring guide saves an evening."
**Related:** breakout board, Feather (Adafruit Feather), Qwiic, STEMMA QT
**Plain:** Two companies that sell electronics pieces for hobbyists, with clear instructions showing how to connect and program them.
**Simple:** Like a recipe box that arrives with the ingredients and a photo card for every step.

### Seeed Studio XIAO
**Meaning:** A family of thumb-sized development boards from Seeed Studio that share a similar pinout but use different chips, such as ESP32, RP2040 or nRF52840. Their edges allow soldering them flat onto a custom board.
**Usage:** "Swap the XIAO with the Bluetooth chip into the same footprint and rebuild."
**Related:** castellated holes, development board, Arduino Nano, Grove (Seeed connector system)
**Plain:** Very small programmable boards that look alike but have different processors inside, for tiny gadgets.
**Simple:** Like phone batteries of one shape with different capacities: you pick what is inside, and it still fits the same slot.

### M5Stack
**Meaning:** A line of ESP32-based devices that come in a finished case, often with a screen, buttons and battery, and grow by stacking or plugging in modules. It is used for quick demos, dashboards and field prototypes without soldering.
**Usage:** "Show the readings on an M5Stack so the customer sees a device and not loose wires."
**Related:** ESP32, Grove (Seeed connector system), proof of concept (hardware prototype), enclosure (case, housing)
**Plain:** Small ready-made gadgets with a screen that you can program, with extra pieces that click on to add features.
**Simple:** Like building blocks with electronics inside: click a sensor block onto the screen block and you have a working gadget.

### LilyGO and Heltec
**Meaning:** Two separate board makers known for ESP32 boards with a display, LoRa radio, cellular modem or GPS already soldered on. Pin assignments differ between models and revisions, so the matching pinout and library settings matter.
**Usage:** "That LilyGO board wires the screen differently, check the pin definitions for your exact revision."
**Related:** ESP32, LoRa, pinout, TFT_eSPI (U8g2, Adafruit GFX)
**Plain:** Brands of small programmable boards that already have a screen or a long-range radio built in.
**Simple:** Like buying a desk with the lamp already mounted: less to wire up, but you must learn where its switch sits.

### NodeMCU (Wemos D1 mini)
**Meaning:** Two common low-cost boards built around the ESP8266 Wi-Fi chip, with USB and a voltage regulator included. Their printed D-labels don't match the chip's GPIO numbers, which is a frequent source of wiring mistakes.
**Usage:** "On a D1 mini the pin marked D1 is GPIO5, so don't type 1 in the code."
**Related:** ESP8266, ESP32, GPIO, Tasmota
**Plain:** Cheap little boards with Wi-Fi, popular for home gadgets. The names printed on them differ from the numbers the code uses.
**Simple:** Like a building where the door signs say one number and the mail uses another, so you check the list first.

### ESP32-CAM
**Meaning:** An inexpensive ESP32 board with a camera connector and microSD slot but, in its common form, no USB port. Flashing needs a USB-to-serial adapter with GPIO0 held low, and a weak power supply often causes resets.
**Usage:** "The ESP32-CAM keeps rebooting when Wi-Fi starts, give it a proper 5 V supply."
**Related:** ESP32, camera module (OV2640), brownout reset, USB-to-serial adapter
**Plain:** A very cheap board with a tiny camera and Wi-Fi. You need an extra adapter to load programs onto it.
**Simple:** Like a toy that ships without its charging plug: it works well once you find the right adapter.

### Nucleo and Discovery boards
**Meaning:** ST's official evaluation boards for STM32 microcontrollers, most with an ST-Link debugger built in. Nucleo boards are plain and expose the pins, while Discovery boards add parts such as displays, sensors or audio to show off a chip.
**Usage:** "Bring up the driver on a Nucleo before our own board arrives."
**Related:** STM32, ST-Link (CMSIS-DAP, Picoprobe), STM32CubeIDE, evaluation board
**Plain:** Test boards from a chip maker, so engineers can try a processor before designing their own circuit around it.
**Simple:** Like a test drive: you try the engine in the dealer's car before building your own around it.

### Feather (Adafruit Feather)
**Meaning:** Adafruit's standard shape for small boards with a common pinout, USB and usually a connector and charger for a LiPo battery. Add-on boards called FeatherWings stack on any Feather that shares the needed pins.
**Usage:** "Use a Feather, then the battery charging is already handled."
**Related:** FeatherWing, Adafruit and SparkFun, LiPo battery safety (protection circuit), battery charger IC (TP4056)
**Plain:** A small board design that runs from a rechargeable battery and accepts matching add-on boards on top.
**Simple:** Like a camera body with a standard mount: different lenses clip on, and the battery slot is already there.

### Grove (Seeed connector system)
**Meaning:** Seeed's system of sensor and output modules joined with a uniform four-pin cable, usually through a shield on the main board. A port may carry I2C, UART, digital or analog signals, so the module must go into the matching type.
**Usage:** "Plug the light sensor into an analog Grove port, not the I2C one."
**Related:** Qwiic, STEMMA QT, Seeed Studio XIAO, jumper wire (Dupont wire)
**Plain:** Parts that connect with one simple plug instead of soldering. The plugs look the same, so check which socket each part needs.
**Simple:** Every lamp has the same plug shape, but you still pick the socket that is on the right switch.

### idf.py
**Meaning:** The command-line front end of Espressif's ESP-IDF framework. It sets the target chip, opens the configuration menu, builds with CMake and Ninja, flashes the board and starts a serial monitor.
**Usage:** "Run idf.py set-target first, then idf.py flash monitor and watch the log."
**Related:** ESP-IDF, sdkconfig, CMake for firmware (Ninja build), esptool
**Plain:** The typed command used to turn code into a program for ESP32 chips, load it onto the board and read its messages.
**Simple:** Like a washing machine's program dial: one control runs washing, rinsing and spinning in the right order.

### sdkconfig
**Meaning:** The generated file in an ESP-IDF project that records every build option, such as flash size, log level and enabled components. It is normally changed through idf.py menuconfig, while chosen defaults are kept in sdkconfig.defaults.
**Usage:** "Don't commit your whole sdkconfig, put the settings we need into sdkconfig.defaults."
**Related:** menuconfig, idf.py, ESP-IDF, Kconfig
**Plain:** A settings file that decides which features go into the program for the chip and how they behave.
**Simple:** It is like the order slip for a custom pizza, listing every topping chosen before the oven gets it.

### ESP component registry (managed component)
**Meaning:** Espressif's online catalog of reusable ESP-IDF libraries. A project lists what it needs in an idf_component.yml file, and the build downloads those versions into the managed_components folder.
**Usage:** "Add the LED strip driver as a managed component instead of copying its folder into the repo."
**Related:** ESP-IDF, idf.py, package manager, idf_component.yml
**Plain:** An online collection of ready-made code for ESP chips. You write down what you want and it is fetched automatically.
**Simple:** Like a shopping list that a delivery service reads: write "milk, one liter" and exactly that shows up.

### STM32CubeProgrammer
**Meaning:** ST's tool for erasing, writing and reading back STM32 memory through ST-Link, UART or USB DFU, with both a window and a command line. It also edits option bytes, which control things like readout protection and boot behavior.
**Usage:** "The board won't boot from flash, check the option bytes in CubeProgrammer."
**Related:** ST-Link (CMSIS-DAP, Picoprobe), option bytes, DFU, readout protection
**Plain:** A program that loads software onto ST's chips and changes their built-in startup and protection settings.
**Simple:** Like the service tool a mechanic plugs into a car to load new software and change factory settings.

### Keil MDK
**Meaning:** Arm's commercial development suite for Cortex-M and related microcontrollers, with the µVision editor, Arm's compiler, a debugger and packs that add support for specific chips. It is common in industrial and safety-related firmware.
**Usage:** "The old product is still a Keil project, so the build server needs a license."
**Related:** IAR Embedded Workbench, embedded IDE (STM32CubeIDE, Keil, IAR), Arm GNU Toolchain, CMSIS
**Plain:** A professional program for writing, building and fixing software that runs on small Arm processors.
**Simple:** Like a professional workshop bench where the saw, clamps and measuring tools are all fitted and tested together.

### IAR Embedded Workbench
**Meaning:** A commercial development environment with IAR's own optimizing compiler and debugger, available for Arm, RISC-V and several other architectures. Teams choose it for compact code, long-term vendor support and editions certified for safety work.
**Usage:** "The safety audit wants a certified compiler, that's why we stay on IAR."
**Related:** Keil MDK, functional safety, compiler optimization (-Os, -O0), J-Link
**Plain:** A paid program for building software for small chips, often used where mistakes could hurt people.
**Simple:** Like buying a measuring scale with a calibration certificate instead of a kitchen one, because someone will check your numbers.

### MPLAB X IDE
**Meaning:** Microchip's development environment for its PIC, AVR and SAM microcontrollers, used together with the XC compilers. It programs and debugs through tools such as PICkit and ICD probes.
**Usage:** "Open it in MPLAB X, pick the XC8 compiler and program it with the PICkit."
**Related:** PIC microcontroller, AVR, XC compiler, PICkit
**Plain:** The program from the chip maker Microchip for writing software and loading it onto their processors. IDE means an all-in-one programming app.
**Simple:** Like the companion app for one brand of appliances: it knows every model that brand makes and nothing else.

### Cortex-Debug (VS Code embedded extension)
**Meaning:** A Visual Studio Code extension for debugging Arm Cortex-M firmware through GDB servers such as OpenOCD or J-Link. It adds breakpoints, peripheral register views from an SVD file and live output to the editor.
**Usage:** "Point Cortex-Debug at your ELF file and SVD, then you can watch the timer registers."
**Related:** OpenOCD, register view (SVD file), launch.json, GDB (arm-none-eabi-gdb)
**Plain:** An add-on that lets you pause a chip's program from your code editor and look at what it is doing.
**Simple:** Like a pause button with an x-ray view: stop the machine mid-motion and see where every gear is.

### Arm GNU Toolchain
**Meaning:** Arm's official packaged release of GCC, binutils, GDB and libraries for Arm targets. Firmware projects use its arm-none-eabi variant for bare-metal chips and pin a release so that every machine builds the same way.
**Usage:** "Install the same Arm GNU Toolchain release as the build server before you chase that size difference."
**Related:** cross-compiling (arm-none-eabi-gcc), toolchain (embedded toolchain), GDB (arm-none-eabi-gdb), newlib
**Plain:** A free set of tools that turns code written on your computer into a program for Arm processors.
**Simple:** Like a free, complete set of kitchen tools from the oven maker, so recipes come out the same in every house.

### CMake for firmware (Ninja build)
**Meaning:** Using CMake to describe a firmware project, with a toolchain file naming the cross compiler and chip flags, and Ninja running the compile steps. Many vendor kits such as ESP-IDF, the Pico SDK and Zephyr build this way.
**Usage:** "The build picked up the PC compiler, you forgot to pass the CMake toolchain file."
**Related:** toolchain file, idf.py, Makefile, cross-compiling (arm-none-eabi-gcc)
**Plain:** A written plan of which files make up the program and how to build them for the chip. Another tool then carries out the plan quickly.
**Simple:** One person writes the cooking schedule, and a very fast helper follows it, redoing only the dishes whose ingredients changed.

### Fritzing
**Meaning:** A design program that draws wiring as a realistic picture of boards, breadboards and jumper wires, and can switch to schematic and PCB views. It is mostly used to document hobby projects for beginners.
**Usage:** "Add a Fritzing picture to the readme so people can copy the breadboard wiring."
**Related:** breadboard, schematic, PCB layout, KiCad
**Plain:** Software for drawing how to wire a small electronics project, looking almost like a photo of the real thing.
**Simple:** Like the picture instructions in a furniture box, showing which peg goes into which hole.

### Tinkercad Circuits
**Meaning:** A browser-based tool where you place parts on a virtual breadboard, write Arduino code and simulate the result. It suits lessons and early experiments, but only covers a limited set of parts and ignores many real electrical effects.
**Usage:** "Try the traffic light in Tinkercad first, no hardware needed."
**Related:** circuit simulator, Arduino Uno, breadboard, Wokwi
**Plain:** A website where you build pretend electronics and run them on screen, so nothing can burn out.
**Simple:** Like a flight simulator: you can practice and crash as often as you want without breaking anything.

### TFT_eSPI (U8g2, Adafruit GFX)
**Meaning:** Popular Arduino graphics libraries for drawing text and shapes on small screens. TFT_eSPI targets color TFT displays on chips such as the ESP32, U8g2 focuses on monochrome screens, and Adafruit GFX is a shared drawing layer under many display drivers.
**Usage:** "TFT_eSPI shows a white screen until you set the right driver and pins in its config."
**Related:** SSD1306 (0.96 inch OLED), ILI9341 (ST7789), embedded GUI (touchscreen interface), framebuffer
**Plain:** Ready-made code that lets a small board write words and draw pictures on a tiny screen.
**Simple:** Instead of coloring a screen dot by dot, you say "circle here" and the library fills in the dots.

### SSD1306 (0.96 inch OLED)
**Meaning:** A controller chip for small monochrome OLED panels, commonly 128 by 64 pixels, connected over I2C or SPI. The popular 0.96 inch modules often sit at I2C address 0x3C, and a full-screen buffer takes 1 KB of RAM.
**Usage:** "Blank OLED? Scan the bus and check whether it answers at 0x3C."
**Related:** I2C address (7-bit address), ILI9341 (ST7789), TFT_eSPI (U8g2, Adafruit GFX), OLED
**Plain:** The chip behind the tiny glowing screen often seen in hobby projects. It shows simple text and icons in one color.
**Simple:** Like a miniature scoreboard of little lamps, where a helper chip remembers which ones should stay lit.

### ILI9341 (ST7789)
**Meaning:** Two widely used controller chips for small color TFT displays, usually driven over SPI or a parallel bus. Modules look alike but differ in setup commands, resolution offsets and color order, so the driver must match the chip.
**Usage:** "Red and blue are swapped and the image is shifted, I think this panel is an ST7789."
**Related:** SSD1306 (0.96 inch OLED), SPI display wiring (DC pin, reset pin), TFT_eSPI (U8g2, Adafruit GFX), parallel RGB interface (8080 display bus)
**Plain:** The chips that run many little color screens. The program has to know which one it is talking to, or the picture looks wrong.
**Simple:** Two TV remotes look the same, but only the one made for your set changes the channels correctly.

### FastLED (Adafruit NeoPixel library)
**Meaning:** Arduino libraries for driving addressable LED strips such as WS2812, where one data line sets each pixel's color. NeoPixel offers a small, simple interface, while FastLED adds many chip types, color math and animation helpers.
**Usage:** "Use FastLED for the fades, its HSV functions save you the color math."
**Related:** WS2812 addressable LED, WLED, HSV color, level shifter
**Plain:** Ready-made code for lighting each lamp on an LED strip in its own color and making animations.
**Simple:** Like a choir director pointing at each singer in turn and telling them which note, so the whole row makes a pattern.

### WLED
**Meaning:** Open-source firmware for ESP32 and ESP8266 that turns them into Wi-Fi controllers for addressable LED strips. Effects, segments and schedules are set from a web page or app, and it connects to home automation systems without writing code.
**Usage:** "Flash WLED, tell it there are 60 pixels on that pin and you're done."
**Related:** FastLED (Adafruit NeoPixel library), Tasmota, ESP32, MQTT
**Plain:** Free ready-made software that lets you control colorful light strips from your phone.
**Simple:** You stick lights under a shelf, load the software once, and choose a sunset effect from your sofa.

### Tasmota
**Meaning:** Open-source replacement firmware for ESP-based smart plugs, switches and lights that offers local control through a web page, MQTT and rules. It lets a device work without the maker's cloud, if its chip can be reflashed.
**Usage:** "These plugs run Tasmota and report power over MQTT, nothing leaves the network."
**Related:** WLED, MQTT, smart home device, ESPHome
**Plain:** Free software you can put on some smart plugs and lamps, so they work from your own home network without the maker's servers.
**Simple:** Like rekeying a rented-out lock so that only your own keys open it, not the company's master key.

### CH340 driver (CP2102 driver)
**Meaning:** The operating system software for two common USB-to-serial chips found on cheap development boards. Without it the board may show up as an unknown device and no serial port appears for uploading.
**Usage:** "No COM port on Windows? Look at the chip next to the USB plug and install the CH340 driver."
**Related:** COM port (/dev/ttyUSB0, ttyACM0), USB-to-serial adapter, upload failed (board not detected), charge-only USB cable
**Plain:** A small piece of software your computer needs to talk to many boards through the USB cable.
**Simple:** Like an interpreter at a meeting: the board and the computer are both ready to talk but need someone between them.

### minicom and screen (picocom)
**Meaning:** Terminal programs on Linux and macOS for opening a serial port and talking to a board's console. You give the device path and baud rate, and each has its own key sequence for quitting.
**Usage:** "Open it with picocom -b 115200 /dev/ttyUSB0 and reset the board to catch the boot messages."
**Related:** serial console, baud rate, COM port (/dev/ttyUSB0, ttyACM0), PuTTY
**Plain:** Programs for typing to a device over a cable and reading what it says back, as plain text.
**Simple:** Like a walkie-talkie with a screen: tune both sides to the same speed, and you can chat with the board.

### Thonny
**Meaning:** A beginner-friendly Python editor that can connect to MicroPython boards, run code on them, manage files on the device and install MicroPython firmware. It is a common first tool for the Raspberry Pi Pico.
**Usage:** "In Thonny, pick the Pico as interpreter and save the script as main.py on the board."
**Related:** MicroPython, mpremote, REPL, Raspberry Pi Pico
**Plain:** A simple app for writing Python programs and sending them to a small board.
**Simple:** Like a child's first drawing app: few buttons, and what you make shows up right away.

### mpremote
**Meaning:** The official command-line tool for MicroPython boards. It opens the REPL over serial, copies files, runs a local script on the device, installs packages and mounts a folder from the PC.
**Usage:** "Use mpremote cp main.py :main.py, then reset the board."
**Related:** MicroPython, Thonny, REPL, mip
**Plain:** A tool you type commands into to move files and run code on a board that understands Python.
**Simple:** Like a remote control for the board: send a file, press run and read the reply without leaving your desk.

### Flipper Zero
**Meaning:** A pocket device for inspecting and emulating short-range radio, NFC, RFID and infrared signals, with GPIO pins that double as a serial bridge or debug tool. Hardware developers use it to study protocols and test their own devices, within local radio and access laws.
**Usage:** "Capture our remote with the Flipper and check that a replayed signal gets rejected."
**Related:** RFID, NFC, sub-GHz radio, logic analyzer
**Plain:** A handheld gadget that can read and send several kinds of wireless signals, used for learning and for testing your own devices.
**Simple:** Like a universal remote with a notebook: it listens to your garage or TV signal and shows you what was sent.

### binwalk
**Meaning:** A tool that scans a firmware image for known file signatures and can carve out the bootloader, kernel, filesystems and compressed data inside. High entropy in its analysis hints that a region is compressed or encrypted.
**Usage:** "Binwalk the update file and see whether there's a SquashFS inside."
**Related:** SquashFS firmware image, firmware image, entropy analysis, hex dump
**Plain:** A program that looks inside a device's software package and finds the separate files packed into it.
**Simple:** Like a baggage scanner that shows what is packed in a suitcase before anyone unzips it.

### TinyGo
**Meaning:** A Go compiler based on LLVM that produces small binaries for microcontrollers and WebAssembly. It supports much of the language but not the whole standard library, and provides a machine package for pins and buses.
**Usage:** "Check that the board is supported before you plan the firmware in TinyGo."
**Related:** Go, LLVM, MicroPython, embedded C
**Plain:** A tool that lets you write programs in the Go language for very small chips.
**Simple:** Like a camping version of a familiar stove: you cook the same way, but some large pots do not fit.

### .NET nanoFramework and Meadow
**Meaning:** Two separate platforms for writing C# on embedded hardware. .NET nanoFramework runs a small managed runtime on microcontrollers such as the ESP32 and STM32, while Meadow is Wilderness Labs' .NET platform for its own hardware and Linux boards.
**Usage:** "The team knows C#, so try nanoFramework on an ESP32 before learning C."
**Related:** managed code, .NET, TinyGo, MicroPython
**Plain:** Ways to program small devices in C#, a language usually used for computer and web apps.
**Simple:** A baker who knows one oven gets a tiny version of it for the camper, so no new way of baking is needed.

### Johnny-Five (Firmata)
**Meaning:** Johnny-Five is a JavaScript robotics library that controls a board from a program on the computer. The board usually runs Firmata, a protocol and sketch that relays pin commands and readings over serial, so the logic stays on the PC.
**Usage:** "Upload StandardFirmata once, then script the LEDs from Node with Johnny-Five."
**Related:** Firmata, Arduino Uno, Node.js, serial communication
**Plain:** A way to steer an Arduino from a program on your computer. The board simply carries out the orders it receives.
**Simple:** Like a marionette: the board moves its limbs, while the person holding the strings does the thinking.

### Zephyr shield
**Meaning:** In the Zephyr RTOS, a description of an add-on board: a devicetree overlay and configuration that tell the build which parts the add-on carries and which connector pins they use. It is selected when building for a compatible base board.
**Usage:** "Build with --shield for that display module and the driver gets configured for you."
**Related:** Zephyr, devicetree, Kconfig, west
**Plain:** A small set of files telling the system what extra board is plugged on top and how it is wired.
**Simple:** Like telling a car's computer that a trailer is attached, so it knows which extra lights to control.

### 3D printer firmware (Marlin, Klipper)
**Meaning:** The software that reads G-code and drives a printer's steppers and heaters with safety checks. Marlin runs entirely on the printer's control board, while Klipper does motion planning on a host computer and leaves precise timing to the microcontroller.
**Usage:** "With Klipper you edit a config file and restart, no recompiling Marlin for every tweak."
**Related:** G-code, stepper motor, PID controller (PID tuning), thermal runaway protection
**Plain:** The program inside a 3D printer that turns a printing plan into motor moves and keeps the hot parts at the right temperature.
**Simple:** It is like the musician reading sheet music: the file lists the notes, and the firmware plays them on motors and heaters.

### QMK (custom keyboard firmware)
**Meaning:** Open-source firmware for keyboards with microcontrollers, defining the key matrix, layers, macros and lighting. A keymap is written in C or edited with a graphical configurator, then flashed to the board.
**Usage:** "I added a layer in QMK so Caps Lock held down gives me arrow keys."
**Related:** key matrix, debouncing, USB HID, bootloader
**Plain:** Free software inside a homemade keyboard that decides what each key does.
**Simple:** Like relabeling every switch on a wall panel so that each one controls whatever lamp you like.

### starter kit (electronics kit)
**Meaning:** A bundle with a development board, breadboard, wires, common sensors and output parts, usually with lesson examples. It lets beginners try many circuits before knowing which parts to buy on their own.
**Usage:** "Get a starter kit, you'll have resistors and jumpers for the first month."
**Related:** Arduino Uno, breadboard, jumper wire (Dupont wire), maker project (DIY electronics)
**Plain:** A box with everything needed to start learning electronics, including instructions.
**Simple:** Like a beginner's paint set: a few brushes and colors let you find out what you enjoy before buying more.
