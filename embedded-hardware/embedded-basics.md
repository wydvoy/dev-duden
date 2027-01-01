# Embedded Basics

Everyday electronics and microcontroller terms for embedded developers.

### embedded system
**Meaning:** A computer built into a larger device to perform a dedicated function, usually with a microcontroller or SoC, limited memory and power, and firmware that interacts directly with sensors and actuators, often under timing constraints.
**Usage:** "It's an embedded system with 64 KB of RAM, so there's no room for a general-purpose OS."
**Related:** microcontroller, firmware, RTOS, SoC
**Plain:** A small computer hidden inside a device to do one specific job, like running a washing machine or a car's brakes.
**Simple:** The little computer in a microwave that reads the buttons, counts down the time and switches the heater on and off.

### flash memory (sector, page, erase)
**Meaning:** Non-volatile memory that keeps data without power. Bits can only be programmed from 1 to 0, so a whole sector or block must be erased before rewriting, and each block survives a limited number of erase cycles.
**Usage:** "You can't update one byte in place; read the sector, erase it, and write the page back."
**Related:** EEPROM, wear leveling, flashing, bootloader
**Plain:** Memory chips that keep their data when the power is off. To change stored data, a whole block must be wiped first, and blocks wear out after many wipes.
**Simple:** Like a whiteboard where you must wipe a whole panel before writing, and the panel slowly wears out from wiping.

### flashing (programming firmware)
**Meaning:** Writing a firmware image into a device's non-volatile memory, through a debug probe (SWD, JTAG), a serial or USB bootloader, or over-the-air update. The new program then runs from flash after reset.
**Usage:** "Flash the new build over SWD and reset the board."
**Related:** firmware, bootloader, JTAG, flash memory
**Plain:** Copying a new program onto a device's built-in memory so the device runs that program from then on.
**Simple:** Like loading a new recipe card into a bread machine so it bakes differently next time you switch it on.

### GPIO (general-purpose input/output)
**Meaning:** Microcontroller pins that software can configure as digital inputs or outputs, with options like pull-up or pull-down resistors, open-drain mode and interrupts. Used for buttons, LEDs, chip selects and simple signalling.
**Usage:** "Set the GPIO as input with a pull-up and trigger an interrupt on the falling edge when the button is pressed."
**Related:** pull-up resistor, interrupt, microcontroller, register
**Plain:** GPIO (general-purpose input/output) pins are the chip's connection points a program can switch on or off, or read to see if something is on or off.
**Simple:** Like light switches the program can flip, and doorbells it can listen to, wired to the outside world.

### hardware timer (timer/counter peripheral)
**Meaning:** A microcontroller peripheral that counts clock ticks independently of the CPU, used for precise delays, periodic interrupts, PWM generation, input capture and timestamps. Prescalers and reload values set its rate.
**Usage:** "Use a hardware timer interrupt at 1 kHz instead of a busy-wait delay loop."
**Related:** PWM, interrupt, prescaler, microcontroller
**Plain:** A built-in counter inside a chip that ticks on its own, so the program can do exact timing without having to count by itself.
**Simple:** Like a kitchen timer that rings on its own while you keep cooking, instead of you counting seconds out loud.

### Arduino
**Meaning:** An open-source hardware and software ecosystem of microcontroller boards, a simplified C++ framework and an IDE with a large library collection. It is the default starting point for hobbyist and rapid hardware prototypes, though production firmware usually outgrows its abstractions.
**Usage:** "Prove the sensor works on an Arduino first, then port the driver to the real firmware."
**Related:** MCU (microcontroller unit), GPIO (general-purpose input/output), ESP32, breadboard
**Plain:** A family of small, cheap programmable boards with easy software, used to build gadgets and prototypes quickly, from blinking lights to simple robots.
**Simple:** Like a beginner's electronics kit where you plug in parts, write a few lines, and the light blinks.

### board bring-up (hardware bring-up)
**Meaning:** The first power-on and step-by-step validation of a new circuit board: checking rails and clocks, connecting a debugger, then bringing up memory, buses and peripherals one by one. Faults found here are often hardware errata, wiring mistakes or missing initialization.
**Usage:** "Bring-up stalled because the debug probe can't see the core until we fix the reset line."
**Related:** JTAG, bench power supply (current limit), Bootloader, Brownout
**Plain:** The first time a newly built electronic board is switched on and tested piece by piece to make sure it works before real software runs on it.
**Simple:** Like the first time a new house gets power: you check each circuit before moving any furniture in.

### display module (LCD, OLED, e-paper)
**Meaning:** A small screen plus its driver chip, controlled from firmware over SPI, I2C or a parallel/RGB interface. LCDs need a backlight, OLEDs emit their own light, and e-paper holds an image without power but refreshes slowly.
**Usage:** "Switch the status screen to e-paper; it only updates twice an hour and costs nothing to keep showing."
**Related:** SPI (serial peripheral interface), I2C (inter-integrated circuit), MIPI CSI / DSI, framebuffer
**Plain:** A small screen built into a device, controlled by its chip. Different kinds trade brightness, power use and refresh speed.
**Simple:** An e-reader page stays visible with the battery off; a phone screen goes dark the moment power stops.

### EEPROM (electrically erasable programmable ROM)
**Meaning:** Non-volatile memory that can be erased and rewritten a byte at a time, typically with limited write endurance. Used for small persistent data like calibration and settings; many MCUs emulate it in flash.
**Usage:** "Store the calibration in EEPROM, but only write when the value changes so we don't wear it out."
**Related:** flash memory (sector, page, erase), Flash wear / endurance, MCU (microcontroller unit), I2C (inter-integrated circuit)
**Plain:** A small memory chip that keeps its data with the power off and can be updated one tiny piece at a time, but only so many times.
**Simple:** Like a notepad that keeps your settings when the device is unplugged, but each page can only be rubbed out so often.

### ESP32
**Meaning:** A low-cost microcontroller family, most variants with built-in Wi-Fi and Bluetooth, programmed with the vendor's ESP-IDF framework, Arduino or MicroPython. Its price and connectivity make it a common choice for hobby and commercial connected devices.
**Usage:** "Use an ESP32 for the sensor node so we get Wi-Fi without a separate radio module."
**Related:** MCU (microcontroller unit), Bluetooth / BLE, Arduino, MicroPython / CircuitPython
**Plain:** A cheap, popular chip that runs small programs and can connect to Wi-Fi and Bluetooth, used in many smart gadgets.
**Simple:** The kind of tiny chip inside a cheap smart plug that lets your phone switch it on over Wi-Fi.

### microprocessor vs microcontroller (MPU vs MCU)
**Meaning:** A microprocessor is a CPU that relies on external RAM, storage and support chips and typically runs a full OS; a microcontroller integrates CPU, memory and peripherals on one chip to run dedicated firmware. The choice trades capability against cost, power and boot time.
**Usage:** "We need Linux and a GUI, so it's an MPU board, not an MCU."
**Related:** MCU (microcontroller unit), SoC (system on chip), single-board computer (SBC), RTOS (real-time operating system)
**Plain:** A microprocessor is a computer brain that needs extra chips around it; a microcontroller is a whole small computer packed into one chip for a single job.
**Simple:** A laptop needs many parts to work; a microwave's controller is one tiny chip that just runs the microwave.

### pin multiplexing (pin mux, alternate function)
**Meaning:** Configuring which internal peripheral, such as UART, SPI or a timer, drives a physical pin, since each pin can serve several functions. Mux settings come from register writes, a configuration tool or the device tree.
**Usage:** "The UART is silent because PA9 is still muxed as GPIO, not alternate function 7."
**Related:** GPIO (general-purpose input/output), pinout, Device Tree, UART (universal asynchronous receiver-transmitter)
**Plain:** Choosing which job each pin on a chip does, because one pin can do several things but only one at a time.
**Simple:** Like a wall socket switch that decides whether it powers the lamp or the TV, but never both at once.

### pinout (pin assignment)
**Meaning:** The documented map of which signal or function sits on each pin of a chip, connector or board. Engineers use it to wire circuits, design PCBs and choose pins that support the needed alternate functions.
**Usage:** "Check the pinout again; the connector is mirrored, so TX landed on pin 3."
**Related:** pin multiplexing (pin mux, alternate function), GPIO (general-purpose input/output), PCB (printed circuit board)
**Plain:** A diagram showing what each little metal leg or contact on a chip or connector is for.
**Simple:** Like a seating chart that shows which guest sits in which chair.

### prescaler (clock divider)
**Meaning:** A configurable divider that reduces an input clock before it reaches a timer or peripheral, letting a counter cover longer periods or run at a required rate. Prescaler and reload values together set timer frequency.
**Usage:** "Set the prescaler to 7999 so the timer ticks at 10 kHz from the 80 MHz clock."
**Related:** SysTick timer, PWM (pulse-width modulation), crystal oscillator (HSE, LSE)
**Plain:** A setting that slows down a chip's fast internal clock so a timer counts at a useful speed.
**Simple:** Like counting only every tenth step you take so you can track a long walk without huge numbers.

### capacitive touch sensing
**Meaning:** Detecting a finger by measuring the change in capacitance a body causes on an electrode, either self-capacitance or mutual between two electrodes. Firmware filters, baselines and thresholds the readings to reject noise, moisture and drift.
**Usage:** "The capacitive buttons trigger when it rains, so raise the threshold and add water rejection."
**Related:** Capacitor, ADC (analog-to-digital converter), Debounce
**Plain:** Sensing a touch by noticing the small electrical change a finger causes, with no moving button. Software filters out false touches.
**Simple:** Like a lift button that lights up when you just touch it, without pressing anything down.

### timer capture/compare (input capture, output compare)
**Meaning:** Two hardware timer modes: input capture latches the counter value when a pin edge arrives, timing pulses precisely; output compare acts when the counter matches a value, toggling a pin or raising an interrupt. Both avoid software timing jitter.
**Usage:** "Measure the encoder pulses with input capture instead of polling the pin in a loop."
**Related:** PWM (pulse-width modulation), prescaler (clock divider), Interrupt latency
**Plain:** Timer features that record the exact moment a signal changes, or act at an exact planned moment, without relying on slower software.
**Simple:** Like a race clock that stamps the exact time a runner crosses the line, and a starting gun set to fire at a set time.

### keypad matrix scanning
**Meaning:** Reading a grid of buttons by driving one row at a time and sensing which columns respond, so N rows plus M columns of GPIO read N×M keys. Diodes prevent ghosting when several keys are pressed together.
**Usage:** "Scan the keypad matrix every 5 ms and debounce in software."
**Related:** GPIO (general-purpose input/output), Debounce, Pull-up resistor
**Plain:** A way to read many buttons with few wires by arranging them in rows and columns and checking one row at a time.
**Simple:** Like finding a seat in a cinema by row and column, instead of giving every seat its own phone line.

### MicroPython / CircuitPython
**Meaning:** Lean Python 3 implementations that run directly on microcontrollers, offering an interactive prompt and hardware modules for pins and buses. They speed prototyping and teaching at the cost of speed, memory use and timing determinism compared with C.
**Usage:** "Prototype the sensor logic in MicroPython, then rewrite the hot loop in C if it's too slow."
**Related:** ESP32, Arduino, MCU (microcontroller unit)
**Plain:** Versions of the Python programming language small enough to run on tiny chips, so gadgets can be programmed quickly and easily.
**Simple:** Like writing quick notes in plain words instead of a formal letter: faster to write, a bit slower to process.

### thermistor (NTC, PTC)
**Meaning:** A resistor whose resistance changes strongly with temperature, negative (NTC) or positive (PTC). Used in a voltage divider read by an ADC and converted to temperature with the Steinhart-Hart or Beta equation.
**Usage:** "Use the Beta equation for the NTC; a linear fit is off by three degrees at the extremes."
**Related:** ADC (analog-to-digital converter), voltage divider, calibration data
**Plain:** A small part whose electrical resistance changes with heat, so a device can work out the temperature from it.
**Simple:** Like a tap that opens wider as it warms, so the amount of water flowing through tells you the temperature.

### TinyML (on-device ML on microcontrollers)
**Meaning:** Running small, usually quantized machine learning models on microcontrollers with kilobytes of RAM, for tasks such as keyword spotting or anomaly detection. It avoids sending raw data off-device, saving power and bandwidth.
**Usage:** "The wake-word model is a 20 KB int8 TinyML network running on the MCU."
**Related:** quantization, MCU (microcontroller unit), edge inference
**Plain:** Running small learning-based software directly on tiny chips, so a gadget can recognise sounds or patterns without sending data to the internet.
**Simple:** Like a doorbell that recognises a knock pattern by itself instead of phoning someone to ask.

### firmware
**Meaning:** The program stored in a device's nonvolatile memory that runs its microcontroller and drives the hardware, from startup to shutdown. It is built on a PC and flashed to the chip, often with a way to update it in the field.
**Usage:** "Flash the new firmware and check that the version string changes."
**Related:** bootloader, flash memory, OTA update, hardware vs software vs firmware
**Plain:** The built-in program that makes a gadget do its job, such as the one running inside a microwave.
**Simple:** A music box's pinned cylinder: it lives inside the device and decides what it plays.

### hardware vs software vs firmware
**Meaning:** Hardware is the physical parts, software is programs in general, and firmware is software tied closely to particular hardware and stored on the device. Telling them apart helps when deciding whether a fault needs a new board or just an update.
**Usage:** "If the LED pin is wired wrong, that's hardware, but we can patch around it in firmware."
**Related:** firmware, embedded Linux, board revision, OTA update
**Plain:** The things you can touch, the programs you run, and the built-in program that makes a specific device work.
**Simple:** A piano is hardware, sheet music is software, and a player piano's built-in roll is firmware.

### peripheral (on-chip peripheral)
**Meaning:** A dedicated hardware block inside a microcontroller, such as a UART, timer, ADC or SPI unit, configured through registers. It works alongside the processor and usually needs its clock enabled and pins assigned first.
**Usage:** "The timer does nothing until you enable its peripheral clock."
**Related:** peripheral register, interrupt, DMA, clock (system clock, MHz)
**Plain:** A built-in helper inside a chip that handles one job, such as counting time or sending messages.
**Simple:** A kitchen timer keeps counting on its own while you cook, and rings when you are needed.

### digital input (button input)
**Meaning:** A pin configured to read a voltage as high or low, such as from a button or switch. It needs a defined idle level through a pull-up or pull-down, and mechanical contacts need debouncing.
**Usage:** "Enable the internal pull-up, then the button reads low when pressed."
**Related:** pull-up resistor, debouncing, floating pin, interrupt
**Plain:** A connection the chip checks to see whether something is on or off, like whether a button is pressed.
**Simple:** A doorbell wire: the house only needs to know whether someone is pressing, yes or no.

### digital output (blinking an LED)
**Meaning:** A pin that firmware drives high or low to control something, such as an LED with a series resistor. Larger loads like relays or motors are switched through a transistor or driver.
**Usage:** "Toggle the debug pin at the start of the interrupt so we can see it on the scope."
**Related:** GPIO, source and sink current, PWM, blink sketch (hello world of hardware)
**Plain:** A connection the program can switch on or off, for example to light a small lamp.
**Simple:** A wall switch operated by code: up lights the lamp, down turns it off.

### analog input (analogRead)
**Meaning:** A pin connected to the ADC that turns a voltage into a number relative to a reference. In Arduino code analogRead returns it, and only certain pins support this.
**Usage:** "analogRead gives noisy values on that floating pin, is the sensor ground connected?"
**Related:** ADC resolution (10-bit, 12-bit), reference voltage, analog vs digital signal, joystick and potentiometer
**Plain:** A connection that measures how much voltage is there, not only whether it is on or off.
**Simple:** Instead of asking whether the glass is full, you read the level marked on its side.

### analog vs digital signal
**Meaning:** An analog signal can take any voltage within a range, while a digital one is interpreted as one of two levels, high or low. Microcontrollers work digitally, so analog sensors go through an ADC.
**Usage:** "Is that sensor output analog or a digital protocol? It changes which pin we use."
**Related:** analog input (analogRead), logic level, ADC resolution (10-bit, 12-bit), PWM
**Plain:** One kind of signal changes smoothly, the other is simply on or off.
**Simple:** A ramp lets you stand at any height, while stairs offer only fixed steps, here just two.

### sensor
**Meaning:** A part that turns a physical quantity such as temperature, light, motion or pressure into an electrical signal or digital reading. Firmware has to read it, convert raw values to units and handle noise, drift and failures.
**Usage:** "The sensor returns minus 127 when it's unplugged, treat that as an error."
**Related:** actuator, sensor calibration, datasheet, I2C
**Plain:** A part that notices something in the world, like heat or movement, and reports it to the device.
**Simple:** Your skin feels heat and sends a message to your brain. A temperature part does that for a chip.

### actuator
**Meaning:** A part that turns an electrical signal into physical action, such as a motor, solenoid, relay, valve or heater. It usually draws more current than a pin can give and needs a driver plus a safe state on reset.
**Usage:** "Make sure every actuator is off while the board boots."
**Related:** sensor, motor driver (H-bridge, L298N), servo motor (hobby servo), relay
**Plain:** A part that does something in the real world when told, like turning, pushing or heating.
**Simple:** Your brain decides, your hand grabs the cup. Here the chip decides and the motor is the hand.

### blink sketch (hello world of hardware)
**Meaning:** The first test program that switches an LED on and off at a steady pace. It proves that the toolchain, upload path, board power, clock and at least one pin work before anything more complex is tried.
**Usage:** "New board arrived, flash blink first so we know the upload works."
**Related:** digital output (blinking an LED), Arduino IDE, delay() vs millis(), upload failed (board not detected)
**Plain:** A tiny first program that makes a little light flash, showing that everything is set up correctly.
**Simple:** Saying "testing, one, two" into a microphone before the speech starts.

### pinMode, digitalWrite and digitalRead
**Meaning:** The basic Arduino functions for pins: pinMode sets a pin as input, input with pull-up or output, digitalWrite drives it HIGH or LOW, and digitalRead returns its current level.
**Usage:** "You forgot pinMode in setup, so the LED barely glows."
**Related:** digital input (button input), digital output (blinking an LED), Arduino IDE, direct port manipulation
**Plain:** Three commands in Arduino code: choose what a connection does, switch it, and check it.
**Simple:** Decide whether a door is an entrance or exit, then open or close it, or peek whether it is open.

### delay() vs millis()
**Meaning:** delay() stops the sketch for a set time, so buttons and messages go unnoticed except in interrupts. millis() returns milliseconds since start, letting the loop check whether enough time has passed and keep doing other work.
**Usage:** "Replace the delays with millis checks or the button will feel dead."
**Related:** polling, interrupt, integer overflow (timer rollover), state machine
**Plain:** One way waits by doing nothing at all. The other glances at a clock and carries on with other things meanwhile.
**Simple:** Staring at the oven for ten minutes, or setting its time in mind and washing dishes while glancing over.

### polling
**Meaning:** Repeatedly checking a pin, flag or status register to see whether something has happened. It is simple and predictable but wastes processor time and power, and short events can be missed if the loop is slow.
**Usage:** "Polling the button every 10 ms is fine, but use an interrupt for the encoder."
**Related:** interrupt, delay() vs millis(), peripheral register, DMA
**Plain:** The program keeps asking "anything yet?" instead of waiting to be told.
**Simple:** Opening the mailbox every few minutes to see whether the letter has come.

### interrupt
**Meaning:** A hardware signal from a pin or peripheral that makes the processor pause the running code, execute a handler and then resume. Handlers are kept short, and data shared with the main code needs volatile and protection.
**Usage:** "Just set a flag in the interrupt and do the printing in the main loop."
**Related:** interrupt service routine, polling, volatile, critical section
**Plain:** A tap on the chip's shoulder: it drops what it is doing, handles the urgent thing and goes back.
**Simple:** You are reading, the doorbell rings, you answer it and then return to the same line.

### event (embedded event)
**Meaning:** Something firmware has to react to, such as a button press, timer expiry or arrived byte. Typically an interrupt records it as a flag or queue entry, and the main loop or a task processes it later.
**Usage:** "Push a button event into the queue from the interrupt and let the state machine handle it."
**Related:** interrupt, event loop, state machine, message queue
**Plain:** Anything that happens and needs a response from the device.
**Simple:** Order slips pinned up in a snack bar: each notes something that happened, and the cook works through them.

### clock (system clock, MHz)
**Meaning:** The periodic signal that paces the processor and peripherals, with its rate given in hertz. It comes from an internal oscillator or external crystal, often multiplied by a PLL, and a wrong setup breaks timing and baud rates.
**Usage:** "The delays run eight times too slow, the system clock never switched to the PLL."
**Related:** crystal oscillator, PLL, timer prescaler, frequency and period
**Plain:** A very fast steady beat inside the chip that sets the pace of its work. MHz means millions of beats per second.
**Simple:** A metronome for the chip: every step happens on a tick.

### bit, byte and word
**Meaning:** A bit is a single 0 or 1, a byte is eight bits, and a word is the processor's natural unit, often 32 bits on Arm microcontrollers. Some manuals use "word" for 16 bits, so check the definition.
**Usage:** "The length field is two bytes, not a 32-bit word."
**Related:** fixed-width integers (uint8_t, uint32_t), hexadecimal and binary notation, endianness, peripheral register
**Plain:** Sizes of data: the smallest yes or no, a group of eight, and the chunk the chip handles at once.
**Simple:** A single egg, a carton of eight, and the tray a particular shop carries in one go.

### bit mask (bit manipulation, shifting)
**Meaning:** A value that selects particular bits, built with shifts such as 1 shifted left by 5. Firmware uses OR to set, AND with the inverted mask to clear and XOR to toggle without disturbing other bits.
**Usage:** "Don't assign the register outright, mask in just the two mode bits."
**Related:** peripheral register, bitfield (struct bitfields), hexadecimal and binary notation, read-modify-write
**Plain:** A trick for changing or checking one tiny switch in a group while leaving the others alone.
**Simple:** Painting through a stencil: only the spot under the cutout changes color.

### bitfield (struct bitfields)
**Meaning:** C struct members declared with a width in bits, used to name groups of bits in a value. Bit order and padding depend on the compiler, so they are risky for protocols and register layouts that must be portable.
**Usage:** "That bitfield struct reads backwards on the other compiler, use masks for the wire format."
**Related:** bit mask (bit manipulation, shifting), peripheral register, embedded C, endianness
**Plain:** A way in code to give names to small slices of a number, such as "these three bits are the speed".
**Simple:** A pill organizer with labeled compartments of different sizes inside one box.

### hexadecimal and binary notation
**Meaning:** Binary writes values with 0 and 1, matching the bits in a register, and hexadecimal packs four bits into one digit from 0 to F. In C they are written with 0b (widely supported) and 0x prefixes.
**Usage:** "0x24 is bits two and five, write it in binary if that's clearer."
**Related:** bit mask (bit manipulation, shifting), bit, byte and word, datasheet, peripheral register
**Plain:** Two other ways of writing numbers that make it easier to see which tiny switches are on.
**Simple:** The same dozen eggs can be written as 12, as tally marks or as one full carton.

### RAM vs flash
**Meaning:** RAM is fast working memory for variables and the stack and loses its content without power. Flash keeps the program and constants permanently, is usually much larger, erases in blocks and wears out after many writes.
**Usage:** "We have plenty of flash left, it's RAM we're running out of."
**Related:** static and const in firmware, memory-constrained device (kilobytes of RAM), stack overflow, EEPROM
**Plain:** One memory is a quick scratchpad that empties when power is off. The other remembers the program even when unplugged.
**Simple:** A whiteboard for today's sums and a printed book for the instructions.

### memory-constrained device (kilobytes of RAM)
**Meaning:** A device with so little RAM and flash that every buffer, library and string counts. Firmware often uses static allocation, small buffers and streaming processing, and checks the map file and stack usage.
**Usage:** "We can't buffer the whole image on this chip, draw it in strips."
**Related:** RAM vs flash, static and const in firmware, map file, heap fragmentation
**Plain:** A chip with very little memory, thousands of times less than a phone, so programs must be thrifty.
**Simple:** Cooking in a camper kitchen: one pot, washed between courses, because there is no room for more.

### embedded C
**Meaning:** C as used for firmware: direct register access, volatile, fixed-width types, interrupts and careful memory use, often without an operating system. Chip-specific headers and compiler extensions are part of daily work.
**Usage:** "In embedded C, mark that flag volatile or the compiler may never reread it."
**Related:** volatile, fixed-width integers (uint8_t, uint32_t), embedded C++, cross-compiling (arm-none-eabi-gcc)
**Plain:** The programming language C used to control chips directly, where memory and speed are limited.
**Simple:** Driving a manual car on a mountain road: you control each gear yourself, and careless moves show at once.

### embedded C++
**Meaning:** C++ on microcontrollers with a chosen subset: classes, templates and constexpr for safer, zero-cost abstractions, while exceptions, RTTI and unplanned heap use are often disabled. It is a team convention rather than a separate language.
**Usage:** "We build with -fno-exceptions, so return a status code."
**Related:** embedded C, constexpr, heap fragmentation, Arduino IDE
**Plain:** The language C++ used on small chips, leaving out features that cost too much memory or unpredictable time.
**Simple:** Packing for a hike: you take the useful tools from home and leave the heavy appliances.

### static and const in firmware
**Meaning:** static gives a variable a fixed place for the whole run and limits its visibility to a file or function. const marks data as unchangeable, which lets many toolchains keep it in flash instead of copying it to RAM, though classic AVR needs PROGMEM.
**Usage:** "Make the font table const so it stays in flash."
**Related:** RAM vs flash, PROGMEM, embedded C, memory-constrained device (kilobytes of RAM)
**Plain:** Two code words that control how data is kept: permanently reserved, or never changing and stored with the program.
**Simple:** A reserved parking spot stays yours all day, and a sign carved in stone never needs a notepad copy.

### integer overflow (timer rollover)
**Meaning:** A fixed-size counter wraps to zero after its maximum, for example a 32-bit millisecond count after about 49.7 days. Comparing unsigned elapsed time as now minus start stays correct, while comparing against a computed end time breaks.
**Usage:** "The device froze after seven weeks, the timeout code doesn't survive millis rollover."
**Related:** delay() vs millis(), fixed-width integers (uint8_t, uint32_t), unsigned arithmetic, watchdog timer
**Plain:** A counter that runs out of room starts again at zero, which can confuse a program that did not expect it.
**Simple:** A car's mileage display rolls from 999999 to 000000, though the car did not become new.

### fixed-width integers (uint8_t, uint32_t)
**Meaning:** Types from stdint.h with an exact number of bits, signed or unsigned. Firmware uses them for registers, protocol fields and counters because the size of int varies, for instance 16 bits on AVR and 32 on Arm.
**Usage:** "Use uint16_t in the packet struct, int has a different size on the other board."
**Related:** integer overflow (timer rollover), bit, byte and word, embedded C, endianness
**Plain:** Number types whose size is spelled out in the name, so they behave the same on every chip.
**Simple:** Ordering a "250 ml cup" instead of "a cup", since cups differ from house to house.

### floating point on microcontrollers
**Meaning:** Without a floating-point unit, decimal math runs in software, costing time and code size. Even chips with one may support only single precision, so firmware uses float constants with an f suffix, or integer and fixed-point math.
**Usage:** "That constant is a double, add the f or it drags in the software routines."
**Related:** FPU, fixed-point arithmetic, compiler optimization (-Os, -O0), embedded C
**Plain:** Calculating with decimal numbers can be slow on small chips that lack special circuitry for it.
**Simple:** Doing long division by hand works, but a calculator with that button is far quicker.

### cross-compiling (arm-none-eabi-gcc)
**Meaning:** Building on one kind of computer a program that runs on another, here turning source on a PC into machine code for an Arm microcontroller. The prefix arm-none-eabi means Arm, no operating system and the embedded calling convention.
**Usage:** "You compiled with plain gcc, use arm-none-eabi-gcc or it won't run on the board."
**Related:** toolchain (embedded toolchain), Arm GNU Toolchain, target vs host, linker script
**Plain:** Making a program on your computer that is meant for a different kind of processor.
**Simple:** Writing a letter in a language you do not speak at home, because the reader only understands that one.

### toolchain (embedded toolchain)
**Meaning:** The matched set of cross compiler, assembler, linker, libraries and utilities that produce firmware for a target chip, usually with a debugger and flashing tool. Its version affects code size and behavior, so teams pin it.
**Usage:** "It builds on my laptop but not in CI, the toolchain versions differ."
**Related:** cross-compiling (arm-none-eabi-gcc), linker script, Arm GNU Toolchain, map file
**Plain:** All the tools together that turn written code into a program a particular chip can run.
**Simple:** A baker's line of mixer, mold and oven: each does one stage, and they have to fit each other.

### compiler optimization (-Os, -O0)
**Meaning:** Compiler settings that change the generated code: -Os favors small size and -O0 turns optimization off for easier debugging. Optimized builds can expose bugs such as a missing volatile or delay loops being removed.
**Usage:** "It only works at -O0, which usually means we're missing a volatile somewhere."
**Related:** volatile, debug symbols (ELF with -g), toolchain (embedded toolchain), memory-constrained device (kilobytes of RAM)
**Plain:** Options that tell the tool to shrink or speed up the program, or to leave it as written for easier bug hunting.
**Simple:** An editor trimming a story: shorter and quicker to read, but your favorite pause may be gone.

### embedded IDE (STM32CubeIDE, Keil, IAR)
**Meaning:** An integrated environment for firmware that combines editor, cross compiler, debugger, flashing and chip support, often paired with a pin and clock configuration tool. Vendor IDEs target their own chips, while commercial ones cover many.
**Usage:** "Change the pins in the configurator, but keep your code inside the user sections or it gets overwritten."
**Related:** Keil MDK, IAR Embedded Workbench, MPLAB X IDE, toolchain (embedded toolchain)
**Plain:** One program with everything for writing, building and testing software on a chip. IDE means integrated development environment.
**Simple:** A sewing machine cabinet with thread, scissors and lamp built in, instead of tools scattered around the house.

### Arduino IDE
**Meaning:** The free Arduino editor for writing sketches, installing board support and libraries, compiling, uploading and watching serial output. It hides most build details, which helps beginners and limits larger projects.
**Usage:** "Select the right board and port in the Arduino IDE before you hit upload."
**Related:** Arduino CLI, Board Manager (board package URL), Library Manager (Arduino), blink sketch (hello world of hardware)
**Plain:** A simple program where you write code for a small board and send it over with one button.
**Simple:** Like an instant camera: point, press and see the result without learning the darkroom.

### library (Arduino library, driver library)
**Meaning:** Reusable code for a sensor, display, radio or protocol that you include instead of writing it yourself. Check that it supports your chip, does not block too long, fits in memory and has a usable license.
**Usage:** "There's a library for that sensor, but it blocks for two seconds per read."
**Related:** Library Manager (Arduino), device driver (sensor driver), example code (reference code), SDK (vendor SDK)
**Plain:** Ready-made code someone else wrote so you can use a part with a few simple commands.
**Simple:** A boxed cake mix: the hard measuring is done, but check it suits your pan.

### device driver (sensor driver)
**Meaning:** A firmware module that hides one chip's registers, bus commands and timing behind functions such as init and read. Good ones take the bus access as a parameter, so they port to other boards and can be tested.
**Usage:** "Put the register addresses in the driver, the application should just ask for a temperature."
**Related:** peripheral register, library (Arduino library, driver library), hardware abstraction layer, datasheet
**Plain:** The piece of code that knows how to talk to one particular part, so the rest of the program need not.
**Simple:** A travel agent handles the airline's forms, and you only say where you want to go.

### SDK (vendor SDK)
**Meaning:** The chip maker's software package with peripheral drivers, startup code, radio stacks, examples and build tools. Using it saves work but ties code to that vendor and its version, so wrappers and pinned releases help.
**Usage:** "Upgrading the vendor SDK changed the Bluetooth API, stay pinned until after the release."
**Related:** hardware abstraction layer, example code (reference code), toolchain (embedded toolchain), application note (app note)
**Plain:** A starter bundle from the chip company with code and tools for using their chip. SDK means software development kit.
**Simple:** A furniture maker's own set of fittings and hex keys: handy, but made for their pieces.

### application note (app note)
**Meaning:** A vendor document that explains how to use a chip for a particular purpose, with circuits, layout advice, calculations and sometimes code. It complements the datasheet with practical guidance.
**Usage:** "The app note shows the exact filter for that ADC, copy it before inventing your own."
**Related:** datasheet, reference design, errata sheet, reference manual
**Plain:** A how-to guide from the maker of a part, showing a proven way to use it.
**Simple:** The recipe printed on the back of a flour bag, written by people who know that flour.

### example code (reference code)
**Meaning:** Sample firmware from a vendor or community that shows how to use a peripheral or part. It proves the hardware path works but often skips error handling, power saving and licensing concerns needed in a product.
**Usage:** "Start from the SPI example, then add timeouts, it waits forever if the chip is missing."
**Related:** SDK (vendor SDK), library (Arduino library, driver library), application note (app note), blink sketch (hello world of hardware)
**Plain:** Sample programs you can copy and change to get started. They are rarely ready for real products as they are.
**Simple:** A sample letter helps you begin, but you still change the names and fill in what it left out.

### target vs host
**Meaning:** The target is the device the firmware runs on, and the host is the computer that builds, flashes and debugs it. Tests of pure logic can run on the host, while hardware behavior needs the target.
**Usage:** "Run the parser tests on the host, they don't need the target."
**Related:** cross-compiling (arm-none-eabi-gcc), cannot connect to target, unit testing, hardware-in-the-loop
**Plain:** The small device you are programming versus the computer you are sitting at.
**Simple:** A director sits in the control room while the actor performs on stage.

### upload failed (board not detected)
**Meaning:** The tool could not reach the board to program it. Usual causes are a wrong port or board selection, a charge-only cable, a missing driver, another program holding the port or a chip that has to be put into bootloader mode by hand.
**Usage:** "Upload failed again, close the serial monitor and hold BOOT while it connects."
**Related:** COM port (/dev/ttyUSB0, ttyACM0), charge-only USB cable, CH340 driver (CP2102 driver), bootloader
**Plain:** The computer could not send your program to the board, often because of the cable, the chosen connection or a button not held.
**Simple:** A letter comes back: wrong address, no mail slot or nobody home. Check each in turn.

### charge-only USB cable
**Meaning:** A USB cable with power wires but no data lines. The board's LED lights up, yet the computer sees no device and no port appears, which easily looks like a driver or firmware fault.
**Usage:** "No port at all? Swap the cable first, half the ones in that drawer only charge."
**Related:** upload failed (board not detected), COM port (/dev/ttyUSB0, ttyACM0), CH340 driver (CP2102 driver), USB connector types (USB-C, Micro-USB)
**Plain:** A cable that can power a gadget but cannot carry information, although it looks like any other.
**Simple:** A hose that looks like a phone line: something comes through, but you cannot talk over it.

### COM port (/dev/ttyUSB0, ttyACM0)
**Meaning:** The operating system's name for a serial connection to the board: COM plus a number on Windows, and device files such as /dev/ttyUSB0 for adapter chips or /dev/ttyACM0 for native USB serial on Linux. The number can change.
**Usage:** "Permission denied on /dev/ttyUSB0, add yourself to the dialout group."
**Related:** CH340 driver (CP2102 driver), /dev device files, upload failed (board not detected), minicom and screen (picocom)
**Plain:** The label your computer gives the connection to your board, which you pick before sending a program.
**Simple:** The numbered socket on a switchboard where your board happens to be plugged in today.

### jumper wire (Dupont wire)
**Meaning:** A short wire with pins or sockets on its ends for connecting breadboards, headers and modules without soldering. Contacts wear and work loose, so they suit prototypes more than finished products.
**Usage:** "Wiggle the jumper on SDA, I bet that's the flaky one."
**Related:** breadboard, pin header (header pins), JST vs Dupont vs screw terminal, intermittent fault (loose connection)
**Plain:** A little cable you simply push onto pins to connect parts while experimenting.
**Simple:** Like clothes pegs for wiring: quick to attach and move, not meant to hold forever.

### pin header (header pins)
**Meaning:** A row of metal pins, or the matching sockets, mounted on a board, commonly at 2.54 mm pitch. Headers let modules plug into breadboards, accept jumper wires and stack, and many boards ship with them unsoldered.
**Usage:** "Solder the headers on with the board seated in a breadboard so they stay straight."
**Related:** jumper wire (Dupont wire), breadboard, JST vs Dupont vs screw terminal, Tag-Connect (pogo pins)
**Plain:** A neat row of small metal posts on a board where wires or other boards plug in.
**Simple:** The studs on a toy building brick, there so other pieces can be pressed on and taken off.

### servo motor (hobby servo)
**Meaning:** A small geared motor with position feedback and control electronics that turns to an angle set by pulse width, typically about 1 to 2 ms repeated around every 20 ms. It needs its own adequate power supply.
**Usage:** "The servo twitches and resets the board, power it separately and share ground."
**Related:** PWM, stepper motor, DC motor, motor noise (flyback spike)
**Plain:** A little motor you can tell to turn to a certain position and stay there.
**Simple:** A steering helper you tell "point at two o'clock", and it moves there and holds.

### stepper motor
**Meaning:** A motor that moves in fixed steps as its coils are energized in sequence, so position can be counted without a sensor. Under too much load or acceleration it misses steps unnoticed, and it draws current even when holding still.
**Usage:** "The print shifted sideways, the stepper skipped steps, reduce acceleration."
**Related:** servo motor (hobby servo), microstepping, stepper driver, 3D printer firmware (Marlin, Klipper)
**Plain:** A motor that turns in small exact clicks, so a program can count how far it has gone.
**Simple:** A clock's second hand jumps tick by tick, and counting ticks tells you where it is.

### DC motor
**Meaning:** A motor that spins when given direct current, with speed roughly following voltage and torque following current. Firmware controls speed with PWM through a driver, and direction by swapping polarity.
**Usage:** "The DC motor stalls below thirty percent duty, set that as the minimum."
**Related:** motor driver (H-bridge, L298N), PWM, encoder, brushless motor (BLDC, ESC)
**Plain:** The simple spinning motor in many toys. More power makes it turn faster. DC means direct current.
**Simple:** A desk fan from a toy kit: connect the battery and it whirls, flip the battery and it spins backwards.

### motor driver (H-bridge, L298N)
**Meaning:** A circuit that lets logic signals switch motor current from a separate supply. An H-bridge uses four switches to run a motor in either direction, and the L298N is an old dual bridge that loses noticeable voltage as heat.
**Usage:** "Newer MOSFET drivers waste far less than the L298N on a battery robot."
**Related:** DC motor, PWM, motor noise (flyback spike), Darlington array (ULN2003)
**Plain:** A go-between that lets a small chip control a motor that needs much more power.
**Simple:** A rider's gentle tug on the reins steers a horse that does the actual pulling.

### ultrasonic sensor (HC-SR04)
**Meaning:** A distance sensor that emits a burst of high-pitched sound and reports the echo's travel time. On the HC-SR04 a short trigger pulse starts it, and the echo pin's pulse width gives the distance. Its 5 V echo needs level shifting for 3.3 V boards.
**Usage:** "Divide the echo signal down before it hits the ESP32 pin."
**Related:** time-of-flight sensor (VL53L0X), voltage divider, level shifter, sensor fusion (embedded)
**Plain:** A sensor that finds distance by making a sound too high to hear and timing its echo.
**Simple:** A bat squeaks and listens: the sooner the echo returns, the closer the wall.

### temperature and humidity sensor (DHT22, BME280)
**Meaning:** Sensors for room climate. The DHT22 uses its own single-wire timing protocol and updates slowly, while the BME280 talks I2C or SPI and also measures air pressure. Nearby heat sources skew both.
**Usage:** "The BMP280 looks like a BME280 but has no humidity, check which one you got."
**Related:** barometric pressure sensor, I2C, power dissipation (self-heating), sensor calibration
**Plain:** Small parts that tell a gadget how warm and how damp the air is.
**Simple:** The little weather station on a windowsill, shrunk to the size of a fingernail.

### accelerometer and gyroscope (IMU, MPU-6050)
**Meaning:** An accelerometer measures acceleration including gravity, which reveals tilt, and a gyroscope measures rotation rate. An IMU combines them, and the MPU-6050 is a familiar six-axis I2C part found in many hobby projects.
**Usage:** "The gyro angle creeps while the board sits still, subtract the bias at startup."
**Related:** sensor fusion (embedded), magnetometer (digital compass), I2C, sensor calibration
**Plain:** Sensors that feel movement, tilting and turning, like the ones that rotate a phone screen. IMU means inertial measurement unit.
**Simple:** Your inner ear tells you, with eyes closed, that you are leaning or spinning.

### Hall effect sensor
**Meaning:** A sensor that responds to a magnetic field, as an on-off switch or an analog output. Firmware uses it with a magnet to count wheel turns, find a home position, detect a closed lid or track a brushless rotor.
**Usage:** "Count the Hall pulses per revolution to get the wheel speed."
**Related:** interrupt, magnetometer (digital compass), brushless motor (BLDC, ESC), current clamp (power meter)
**Plain:** A part that notices when a magnet is near, without touching it.
**Simple:** A fridge-door light trick: a magnet in the door tells the sensor whether it is shut.

### magnetometer (digital compass)
**Meaning:** A sensor measuring magnetic field strength along usually three axes, used to estimate heading from the Earth's field. Nearby magnets, steel and motor currents distort it, so it needs calibration in the finished device.
**Usage:** "Heading jumps when the motors run, move the magnetometer away from the power wires."
**Related:** sensor fusion (embedded), accelerometer and gyroscope (IMU, MPU-6050), sensor calibration, Hall effect sensor
**Plain:** An electronic compass that helps a gadget know which way it is pointing.
**Simple:** A compass needle swings wrong near a speaker, and this chip is fooled in the same way.

### load cell (HX711)
**Meaning:** A metal element with strain gauges that changes resistance very slightly under weight. The HX711 is a 24-bit ADC with amplifier made for such bridges, and the scale needs taring and calibration with a known weight.
**Usage:** "Tare on startup, then calibrate the HX711 factor with a one kilo weight."
**Related:** Wheatstone bridge, amplifier (audio amplifier, instrumentation amplifier), sensor calibration, moving average (smoothing readings)
**Plain:** The part inside an electronic scale that feels weight, with a helper chip that reads its tiny signal.
**Simple:** A diving board bends a little more under a heavier person, and here that tiny bend is measured.

### barometric pressure sensor
**Meaning:** A sensor that measures air pressure, used for weather trends and for estimating altitude changes. Weather shifts the reading, so absolute altitude needs a current reference pressure, and its vent must not be sealed or blasted by airflow.
**Usage:** "The altitude drifted overnight, that's the weather, set the reference pressure again."
**Related:** temperature and humidity sensor (DHT22, BME280), sensor calibration, sensor fusion (embedded), I2C
**Plain:** A part that feels the weight of the air, which helps forecast weather and guess height.
**Simple:** Your ears notice the pressure change on a mountain road, and this chip puts a number on it.

### soil moisture sensor
**Meaning:** A probe that estimates how wet soil is, by resistance or by capacitance. Resistive ones corrode quickly, capacitive ones last longer, and readings depend on the soil, so thresholds are set per pot.
**Usage:** "Power the probe only while reading, or the electrodes corrode away."
**Related:** analog input (analogRead), sensor calibration, maker project (DIY electronics), lookup table (LUT)
**Plain:** A stick in the soil that tells a gadget when a plant might need water.
**Simple:** Like poking a finger into the pot, but the gadget does it every hour.

### joystick and potentiometer
**Meaning:** A potentiometer is a variable resistor whose wiper gives a voltage matching its position. A thumb joystick is typically two of them plus a button, read with analog inputs and given a dead zone around center.
**Usage:** "The stick drifts at rest, widen the dead zone."
**Related:** analog input (analogRead), voltage divider, moving average (smoothing readings), digital input (button input)
**Plain:** A turning knob or thumb stick whose position the chip reads as a changing voltage.
**Simple:** A dimmer knob: where you turn it decides the level, and the chip reads that level.

### sensor calibration
**Meaning:** Correcting raw sensor readings by comparing them with known references and storing values such as offset and scale. Each unit can differ, and some need recalibration after mounting, aging or temperature changes.
**Usage:** "Store the calibration per device, don't hardcode the numbers from your prototype."
**Related:** ADC calibration (offset and gain error), lookup table (LUT), EEPROM, sensor
**Plain:** Adjusting a sensor so its numbers match reality.
**Simple:** Setting a new wall clock by a time you trust before relying on it.

### sensor fusion (embedded)
**Meaning:** Combining several sensors so one covers another's weakness, such as a gyroscope for quick changes and an accelerometer to correct its drift. Microcontrollers often use a complementary or Kalman filter for this.
**Usage:** "A complementary filter is enough for tilt, we don't need a full Kalman here."
**Related:** accelerometer and gyroscope (IMU, MPU-6050), magnetometer (digital compass), Kalman filter, moving average (smoothing readings)
**Plain:** Mixing information from several sensors to get a steadier, more trustworthy answer.
**Simple:** You walk in the dark by counting steps and touching the wall now and then to correct yourself.

### moving average (smoothing readings)
**Meaning:** Averaging the latest few samples to reduce random noise, often kept in a small ring buffer with a running sum. A longer window is smoother but reacts later.
**Usage:** "Average the last eight ADC readings, the display won't flicker anymore."
**Related:** low-pass and high-pass filter, ring buffer, signal-to-noise ratio (SNR), median filter
**Plain:** Taking the average of recent measurements so the number stops jumping around.
**Simple:** One windy moment does not set your idea of the day's weather, the last hour does.

### lookup table (LUT)
**Meaning:** An array of precomputed results, stored in flash, that firmware indexes instead of calculating at run time, for example sine values or a thermistor curve. It trades memory for speed and predictable timing.
**Usage:** "Put the thermistor curve in a lookup table and interpolate between entries."
**Related:** static and const in firmware, floating point on microcontrollers, interpolation, sensor calibration
**Plain:** A prepared list of answers the chip can read instead of working them out each time.
**Simple:** A times table on the wall: look up seven times eight instead of adding it up.

### embedded GUI (touchscreen interface)
**Meaning:** Menus, widgets and graphics drawn by the device itself, often with a library such as LVGL. Limited RAM and processing power shape the design, with partial redraws and drawing kept out of time-critical code.
**Usage:** "Only redraw the changed label, a full refresh makes the touch feel laggy."
**Related:** LVGL, framebuffer, ILI9341 (ST7789), TFT_eSPI (U8g2, Adafruit GFX)
**Plain:** The buttons and pictures on a small device's screen that you tap or scroll. GUI means graphical user interface.
**Simple:** The menu on a washing machine's screen: a tiny version of phone apps, on far weaker hardware.

### prototype to production
**Meaning:** The path from a breadboard or dev board to a manufactured product: custom board, enclosure, certification, test fixtures, sourcing, firmware updates and repeated hardware revisions. Things that worked once must work across thousands of units.
**Usage:** "The demo runs, but prototype to production is still certification, testing and a second board spin."
**Related:** proof of concept (hardware prototype), EMC pre-compliance test, Tag-Connect (pogo pins), second source (drop-in replacement part)
**Plain:** All the work between a working experiment and a gadget that can be sold in large numbers.
**Simple:** Cooking a dish once at home is a long way from serving it identically in a hundred restaurants.

### proof of concept (hardware prototype)
**Meaning:** A rough first build, often from dev boards and jumper wires, that answers whether the key idea works, such as sensor accuracy or battery life. It is not meant to be durable or ready to manufacture.
**Usage:** "Wire it up on a breadboard as a proof of concept before anyone draws a PCB."
**Related:** prototype to production, breakout board, starter kit (electronics kit), perfboard (stripboard, protoboard)
**Plain:** A quick, messy first version built only to see whether the idea can work.
**Simple:** You tape a chair together from cardboard to see whether the shape is comfortable, before anyone buys the good wood.

### maker project (DIY electronics)
**Meaning:** A hobby or learning build that combines development boards, ready modules, simple wiring and often a 3D-printed case. The goal is usually one working item and learning, not mass production or certification.
**Usage:** "My weekend maker project is a plant monitor that texts me when the soil is dry."
**Related:** starter kit (electronics kit), Arduino Uno, enclosure (case, housing), soil moisture sensor
**Plain:** A homemade electronic gadget built for fun or learning. DIY means do it yourself.
**Simple:** Knitting your own scarf: one of a kind, made with ready yarn, and fitted to exactly what you wanted.

### smart home device
**Meaning:** A connected sensor, switch, plug or appliance whose firmware reports and accepts commands over Wi-Fi, Zigbee, Thread or Bluetooth. Developers have to plan for pairing, secure updates and behavior when the network is down.
**Usage:** "The wall switch must still switch the light when the router is off."
**Related:** OTA update, MQTT, Matter, Tasmota
**Plain:** A household gadget that you can check or control from your phone or by voice.
**Simple:** A lamp that obeys both its own switch and a message from your phone.

### wearable device
**Meaning:** Electronics worn on the body, such as watches, bands and patches. Tight size and battery limits push designs toward low-power radios, long sleep periods, small flexible boards and safe charging and skin contact.
**Usage:** "The wearable has to last a week, so the sensor can only wake once a minute."
**Related:** battery life calculation, deep sleep, Bluetooth Low Energy, flex PCB (rigid-flex)
**Plain:** A small electronic gadget you wear, like a fitness band.
**Simple:** A wristwatch that also counts your steps, with room for only a very small battery.
