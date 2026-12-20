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
