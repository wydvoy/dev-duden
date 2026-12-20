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
