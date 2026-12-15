# Firmware & RTOS

### RTOS (real-time operating system)
**Meaning:** An operating system built to meet timing deadlines, using a priority-based preemptive scheduler and bounded-kernel services. Determinism matters more than raw throughput.
**Usage:** "We moved to an RTOS because the control loop has to finish within 200 microseconds every cycle."
**Related:** scheduler, task, hard real time

### Task (thread)
**Meaning:** An independent unit of execution with its own stack, priority and saved context. The RTOS scheduler decides which task owns the CPU.
**Usage:** "Create one task for the sensor polling and another for the network stack."
**Related:** context switch, priority, stack

### Idle task
**Meaning:** The lowest-priority task that runs when nothing else is ready, often used to place the CPU in a low-power sleep or to reclaim deleted-task memory.
**Usage:** "Put the sleep instruction in the idle task hook so we nap between interrupts."
**Related:** tickless idle, power management, scheduler

### Scheduler
**Meaning:** The kernel component that picks the next task to run, usually highest-priority-first with round-robin among equals. A preemptive scheduler can interrupt a running task at any tick or interrupt exit.
**Usage:** "The preemptive scheduler lets the high-priority control task preempt the logger mid-write."
**Related:** preemption, priority, time slicing

### Preemption
**Meaning:** Suspension of a running task by the scheduler when a higher-priority task becomes ready. It is the main source of shared-data races between tasks.
**Usage:** "That counter needs a critical section because preemption can split the read-modify-write."
**Related:** critical section, race condition, scheduler

### Time slicing (round robin)
**Meaning:** Sharing the CPU among equal-priority ready tasks by giving each a fixed quantum before rotating. It applies only when no higher-priority task is waiting.
**Usage:** "Two equal-priority workers finish more evenly with time slicing enabled."
**Related:** scheduler, tick, quantum

### Tick (system tick)
**Meaning:** The periodic interrupt, often from a dedicated timer, that drives RTOS timekeeping, delays and time slicing. Its frequency sets the granularity of task delays.
**Usage:** "A 1 kHz tick gives one-millisecond delay resolution but costs more wakeups."
**Related:** tickless idle, delay, timer

### Tickless idle
**Meaning:** A low-power mode that suppresses the periodic tick while sleeping and programs a single wake-up timer for the next deadline. The kernel then corrects its time base on wake.
**Usage:** "Enable tickless idle so the MCU can stay in stop mode for whole seconds."
**Related:** tick, low power, sleep

### Priority inversion
**Meaning:** A high-priority task blocks on a resource held by a low-priority task that cannot run because medium-priority tasks keep preempting it. The high task effectively waits at the medium tasks' pace.
**Usage:** "Our motor task missed deadlines from priority inversion on the logging mutex."
**Related:** priority inheritance, mutex, blocking

### Priority inheritance
**Meaning:** A mutex protocol that temporarily raises the priority of the lock holder to that of the highest waiting task. It bounds the chain of preemptions causing priority inversion.
**Usage:** "Use a mutex, not a binary semaphore, so priority inheritance protects the control loop."
**Related:** priority inversion, mutex, priority ceiling

### Priority ceiling protocol
**Meaning:** A locking scheme where each resource has a ceiling priority and a task may lock only resources with ceilings at or above its own boosted priority. It can prevent deadlocks and bounds blocking to one critical section.
**Usage:** "The immediate ceiling protocol avoids nested blocking on our two shared buses."
**Related:** priority inheritance, deadlock, mutex

### Binary semaphore
**Meaning:** A synchronization primitive with two states, taken or given, typically used for signaling between an ISR and a task. It carries no ownership or inheritance by default.
**Usage:** "Give the binary semaphore from the DMA ISR so the processing task wakes on completion."
**Related:** counting semaphore, mutex, ISR

### Counting semaphore
**Meaning:** A semaphore with a numeric count used to track a pool of resources or queued events. Each take decrements and each give increments, blocking at zero.
**Usage:** "A counting semaphore tracks how many free buffers remain in the pool."
**Related:** binary semaphore, resource pool, queue

### Mutex (mutual exclusion)
**Meaning:** A locking primitive with ownership, so only the task that locked it may unlock it. RTOS mutexes usually support priority inheritance to limit inversion.
**Usage:** "Guard the I2C bus with a mutex so two sensors cannot interleave transactions."
**Related:** binary semaphore, priority inheritance, ownership

### Recursive mutex
**Meaning:** A mutex the same task may take multiple times before releasing, with a matching count of gives. It simplifies nested driver calls at the cost of extra bookkeeping.
**Usage:** "The display driver needs a recursive mutex because its public calls lock again internally."
**Related:** mutex, reentrancy, deadlock

### Queue (message queue)
**Meaning:** A kernel object that copies fixed-size items between tasks or from an ISR to a task, blocking senders when full and receivers when empty. It is the standard way to decouple producers and consumers.
**Usage:** "Post the sample to the queue instead of doing string formatting in the ISR."
**Related:** ISR deferral, producer-consumer, stream buffer

### Queue set
**Meaning:** A mechanism that lets one task block on several queues or semaphores at once and learn which became ready. It replaces polling across multiple inputs.
**Usage:** "A queue set lets the comms task wait on both the UART and the network queue."
**Related:** queue, event group, blocking

### Stream buffer
**Meaning:** A lightweight single-reader single-writer byte stream primitive, cheaper than a queue of one-byte items. Message boundaries are not preserved.
**Usage:** "Push the UART bytes into a stream buffer and let the parser drain it."
**Related:** message buffer, queue, ring buffer

### Message buffer
**Meaning:** A stream-buffer variant that stores variable-length messages with their lengths preserved. It suits packet-like data between one sender and one receiver.
**Usage:** "Use a message buffer so each datagram arrives intact rather than as loose bytes."
**Related:** stream buffer, queue, framing

### Event group (event flags)
**Meaning:** A set of bits tasks can set, clear and wait on, with options to wait for any or all bits. It coordinates state across tasks without passing data payloads.
**Usage:** "Wait for the network and time-sync bits in the event group before starting OTA."
**Related:** synchronization, task notification, queue set

### Task notification
**Meaning:** A per-task lightweight signaling slot that can act as a fast binary or counting semaphore or event bits. It avoids allocating a separate kernel object.
**Usage:** "Use a direct-to-task notification from the ISR; it is faster than a separate semaphore."
**Related:** event group, binary semaphore, ISR

### Critical section
**Meaning:** A region where interrupts or scheduling are restricted so shared data cannot change mid-update. It must be short because it adds interrupt latency.
**Usage:** "Wrap the 32-bit counter copy in a critical section on the 16-bit MCU."
**Related:** preemption, atomicity, interrupt masking

### Race condition
**Meaning:** A defect where correctness depends on the unpredictable interleaving of concurrent accesses. It often hides until timing changes with load or optimization.
**Usage:** "The corrupt packets were a race condition between the DMA ISR and the parser."
**Related:** critical section, atomicity, reentrancy

### Atomic operation
**Meaning:** An operation that completes without observable interruption by other contexts, by hardware instruction or by disabling interrupts. Multi-field updates are not atomic by default.
**Usage:** "The flag write is atomic, but the struct update still needs a lock."
**Related:** critical section, volatile, memory barrier

### Reentrancy
**Meaning:** The property that a function can be safely entered again before a previous invocation finishes, by tasks or interrupt nesting. It usually requires no unprotected shared static state.
**Usage:** "That parser is not reentrant because it keeps its cursor in a static variable."
**Related:** thread safety, race condition, static state

### ISR (interrupt service routine)
**Meaning:** The function run in interrupt context when hardware raises an interrupt. It should be short and must use only ISR-safe kernel calls.
**Usage:** "Keep the ISR to clearing the flag and notifying the task; format logs elsewhere."
**Related:** interrupt vector, deferred processing, FromISR

### FromISR API
**Meaning:** The restricted subset of RTOS calls allowed in interrupt context, typically nonblocking in the task sense and ending with a yield request. Calling the blocking variants from an ISR is a common fault.
**Usage:** "Use the FromISR variant and pass the wake flag for the context switch."
**Related:** ISR, deferred processing, context switch

### Deferred interrupt processing (bottom half)
**Meaning:** Moving work out of the ISR into a task so interrupt latency stays low. The ISR captures or signals and the task does parsing, allocation and logging.
**Usage:** "Defer the packet handling to a worker task; the ISR only queues the descriptor."
**Related:** ISR, daemon task, top half

### Daemon task (RTOS service task)
**Meaning:** A built-in service task that executes deferred functions such as software-timer callbacks and queued work. Callbacks must not block indefinitely or all timers stall.
**Usage:** "Do not block inside the timer callback; it runs on the daemon task."
**Related:** software timer, deferred processing, task

### Software timer
**Meaning:** A kernel timer whose callback runs in task context after a period, one-shot or auto-reloading. Its resolution and jitter inherit the tick and service-task load.
**Usage:** "A software timer retries provisioning every ten seconds without a dedicated task."
**Related:** daemon task, tick, watchdog

### Watchdog timer (WDT)
**Meaning:** A hardware timer that resets or interrupts the system unless firmware services it within a window. It recovers systems from hangs and runaway loops.
**Usage:** "Kick the watchdog only after every critical task has checked in."
**Related:** window watchdog, watchdog reset, hang

### Window watchdog
**Meaning:** A watchdog that also requires servicing not too early, detecting loops that spin and feed continuously. Feeding outside the window itself causes a reset.
**Usage:** "The window watchdog caught a stuck loop that kept refreshing a plain watchdog."
**Related:** watchdog timer, reset, fault detection

### Watchdog reset
**Meaning:** A system reset caused by watchdog expiry, usually recorded in a reset-cause register for diagnosis. It should be distinguished from power and pin resets on boot.
**Usage:** "Log the watchdog reset cause and the last task checkpoint before formatting the log."
**Related:** reset cause, watchdog timer, brownout

### Bare metal
**Meaning:** Firmware running directly on the hardware without a general-purpose OS, typically with a reset handler, vector table and main loop. Drivers and startup code are part of the application.
**Usage:** "This sensor node is bare metal, just an interrupt-driven loop and a sleep call."
**Related:** superloop, firmware, RTOS

### Superloop (foreground-background)
**Meaning:** A bare-metal architecture where a main loop does background work and ISRs handle urgent events. Timing degrades as background work grows unless carefully sliced.
**Usage:** "The superloop was fine until the flash erase stalled the foreground for 40 milliseconds."
**Related:** bare metal, cooperative scheduling, ISR

### Cooperative scheduling
**Meaning:** A model where a task runs until it voluntarily yields or blocks, so switches happen only at known points. A stuck task can starve the whole system.
**Usage:** "With cooperative scheduling, one blocking flash call delays every other task."
**Related:** preemption, superloop, yield

### State machine (FSM)
**Meaning:** A design that makes behavior explicit as states, events and transitions rather than implicit flags. It keeps protocol and fault handling testable.
**Usage:** "Rewrite the connection logic as a state machine; the boolean flags keep contradicting each other."
**Related:** superloop, event group, protocol handling

### Firmware image
**Meaning:** The complete binary programmed into a device, including startup code, application, configuration and sometimes a bootloader. Its layout must match linker regions and boot expectations.
**Usage:** "The firmware image grew past the slot size after we enabled logging."
**Related:** binary, hex file, linker script

### Binary image (.bin)
**Meaning:** A flat memory image with no addressing metadata, so the flashing address must be supplied separately. Offsets and padding matter as much as the bytes.
**Usage:** "Flash the .bin at the application offset, not at the reset-vector base."
**Related:** hex file, ELF, firmware image

### Intel HEX
**Meaning:** A text format encoding addressed data records plus checksums, convenient for discontinuous images and tool interchange. It is larger and slower than a raw binary.
**Usage:** "Production wants Intel HEX because it carries the addresses and record checksums."
**Related:** binary image, S-record, flashing

### S-record (Motorola SREC)
**Meaning:** An addressed text firmware format using S-record lines with checksums, serving the same role as Intel HEX with different record types.
**Usage:** "The legacy programmer accepts S-records only, so export both formats."
**Related:** Intel HEX, binary image, flashing

### ELF
**Meaning:** An object/executable format carrying sections, symbols and debug information in addition to loadable bytes. Debuggers use it to map addresses back to source.
**Usage:** "Keep the ELF with the release; the stripped binary alone cannot decode the fault log."
**Related:** symbol table, map file, debug symbols

### Map file
**Meaning:** The linker report of section placement, symbol addresses and sizes. It is the first stop when investigating overflow, overlap or unexpected memory use.
**Usage:** "The map file shows the logging buffer landed in the retention region by mistake."
**Related:** linker script, section, ELF

### Linker script
**Meaning:** The description of memory regions and section placement used to build an image. It encodes flash, RAM, retention and bootloader-shared areas.
**Usage:** "Add a no-init section in the linker script for the crash record."
**Related:** memory region, section, map file

### Section (.text, .data, .bss)
**Meaning:** A named class of linker content: code, initialized data and zero-initialized data respectively. Startup code must arrange each section's runtime state before C assumptions hold.
**Usage:** "The .bss zeroing was skipped, so static counters started with random values."
**Related:** startup code, linker script, initialization

### Startup code (C runtime startup)
**Meaning:** Code that establishes stack, vectors, initialized data, zeroed BSS and clocks before main. Board bring-up bugs often live here rather than in application logic.
**Usage:** "The board crashes before main, so check startup copy tables and clock setup."
**Related:** bootloader, .data, .bss

### Bootloader
**Meaning:** The first-stage firmware that initializes minimal hardware, selects or validates an image and transfers control to it. It may also own update and recovery paths.
**Usage:** "The bootloader stays untouched during OTA so a bad app cannot kill recovery."
**Related:** secure boot, OTA, image validation

### First-stage / second-stage bootloader
**Meaning:** A split boot design where a small immutable or ROM stage loads a richer updatable stage. Each stage validates the next to preserve recovery.
**Usage:** "Only the second-stage bootloader changes in the field; the ROM loader is fixed."
**Related:** boot ROM, chain of trust, bootloader

### Application entry (jump to app)
**Meaning:** The controlled handoff from bootloader to application, including vector-base relocation, stack setup and interrupt state cleanup. A naive jump often leaves peripheral interrupts active.
**Usage:** "Before jumping to the app, move the vector table and disable the bootloader's UART interrupt."
**Related:** vector table offset, bootloader, startup code

### OTA (over-the-air update)
**Meaning:** Delivering and installing new firmware without physical access, with download, verification, activation and rollback handling. A power cut mid-update must not strand the fleet.
**Usage:** "Stage the OTA image, verify its signature and only then mark it pending."
**Related:** A/B update, bootloader, anti-rollback

### A/B update (dual bank)
**Meaning:** An update scheme with two application slots so the new image is written to the inactive bank while the old one remains bootable. Boot selection flips only after verification.
**Usage:** "With A/B slots, a corrupt download never overwrites the last good firmware."
**Related:** OTA, rollback, swap

### Delta update
**Meaning:** An update containing only differences against a known base version, reducing bandwidth and storage. The exact base image must be present or reconstruction fails.
**Usage:** "Delta updates save radio time, but devices on older bases need the full image first."
**Related:** OTA, image version, bandwidth

### Rollback
**Meaning:** Returning to a known-good image when a new one fails validation or health checks. It needs an intact previous slot and boot attempt accounting.
**Usage:** "After three failed boot attempts, the bootloader rolls back to the previous slot."
**Related:** A/B update, anti-rollback, self test

### Image header (firmware metadata)
**Meaning:** Structured metadata describing size, version, load address and integrity information for an image. Boot code relies on it before executing application bytes.
**Usage:** "Reject the slot if the image header length runs past the partition end."
**Related:** image validation, manifest, TLV

### TLV (type-length-value)
**Meaning:** An extensible encoding of typed fields with lengths, often used for trailing image metadata. It lets boot code skip fields it does not understand.
**Usage:** "Add the key ID as a TLV so old bootloaders can ignore it safely."
**Related:** image header, manifest, parsing

### Memory-mapped IO (MMIO)
**Meaning:** Accessing peripheral registers through CPU load/store addresses rather than special port instructions. Register semantics, not normal RAM semantics, apply.
**Usage:** "That MMIO status bit clears on read, so logging it twice changes the state."
**Related:** peripheral register, volatile, register access

### Peripheral register
**Meaning:** A hardware control or status location whose reads and writes trigger device behavior. Bits may be read-only, write-one-to-clear or self-clearing.
**Usage:** "Read the manual before writing the whole peripheral register; some bits clear on write."
**Related:** MMIO, W1C, bitfield

### W1C (write one to clear)
**Meaning:** A status-bit convention where writing a one clears the bit and writing zero leaves it unchanged. It lets software clear flags without read-modify-write races.
**Usage:** "The interrupt flags are W1C, so write the mask directly instead of OR-ing the register."
**Related:** peripheral register, ISR, read-modify-write

### Read-modify-write hazard
**Meaning:** Losing updates when a read-modify-write sequence is interrupted by hardware or another context changing the same register. Hardware-side set/clear registers avoid many of these cases.
**Usage:** "The pin toggles dropped because the ISR did a read-modify-write while the task set another bit."
**Related:** W1C, critical section, atomic operation

### Volatile
**Meaning:** A C qualifier requiring actual accesses for each source-level read or write rather than caching values across statements. It does not by itself guarantee atomicity or ordering between cores.
**Usage:** "Volatile keeps the MMIO polls in the loop, but the flag still needs a barrier."
**Related:** memory barrier, MMIO, atomic operation

### Memory barrier
**Meaning:** An instruction or compiler construct constraining reordering of memory operations, and sometimes completion of peripheral accesses. DMA and descriptor publishing commonly need one.
**Usage:** "Put a data synchronization barrier after writing the descriptor before ringing the doorbell."
**Related:** volatile, DMA, cache coherence

### Interrupt vector table
**Meaning:** The table of handler addresses indexed by exception or interrupt source, beginning with reset and initial stack information on many MCUs. Its base must match the executing image.
**Usage:** "The application crashed because its vector table was still pointing into the bootloader."
**Related:** vector table offset, ISR, reset handler

### Vector table offset (VTOR)
**Meaning:** A programmable base address allowing the vector table to be relocated, essential when an application does not start at the boot base. It must be set before relying on interrupts.
**Usage:** "Set the vector offset to the application base before enabling its interrupts."
**Related:** interrupt vector table, bootloader, application entry

### Interrupt latency
**Meaning:** The delay from an interrupt request to useful handler execution, including masking, priority and critical sections. Long disabled-interrupt windows dominate worst-case latency.
**Usage:** "The flash driver raises interrupt latency by disabling interrupts across a whole erase."
**Related:** ISR, critical section, real time

### Nested interrupts
**Meaning:** Allowing higher-priority interrupts to preempt an active ISR. It improves urgent response but makes shared ISR state and stack sizing harder.
**Usage:** "With nesting enabled, the low-priority handler must protect its buffer from the high-priority ISR."
**Related:** interrupt priority, ISR, reentrancy

### Interrupt priority
**Meaning:** Hardware arbitration that decides preemption and service order among pending sources. Numerically lower values often mean higher urgency, which is a frequent configuration trap.
**Usage:** "The kernel's syscall interrupt must be the lowest so its critical sections work."
**Related:** nested interrupts, ISR, RTOS kernel interrupt

### DMA (direct memory access)
**Meaning:** Data movement between peripherals and memory without per-byte CPU work, using descriptors and completion interrupts. Buffers must remain valid and cache handling must be correct for the whole transfer.
**Usage:** "The UART overruns stopped after moving reception to circular DMA."
**Related:** cache coherence, descriptor, ring buffer

### Ring buffer (circular buffer)
**Meaning:** A fixed-size buffer whose read and write indices wrap, ideal for streaming data without allocation. Full and empty states and overflow policy must be explicit.
**Usage:** "Drop oldest samples in the ring buffer so the control task never blocks."
**Related:** stream buffer, DMA, producer-consumer

### Heap (dynamic allocation)
**Meaning:** Runtime-allocated memory used by tasks and drivers, bringing fragmentation and failure paths that static designs avoid. Long-running devices often preallocate pools instead.
**Usage:** "Stop allocating in the reconnect loop; the heap fragments after weeks of uptime."
**Related:** memory pool, fragmentation, static allocation

### Memory pool (block pool)
**Meaning:** A fixed set of equal-size blocks with deterministic allocate and free costs. It avoids general-heap fragmentation at the price of fixed capacity.
**Usage:** "Allocate network packets from a pool so the worst-case latency is bounded."
**Related:** heap, queue, static allocation

### Stack overflow
**Meaning:** Exceeding a task's allocated stack, corrupting adjacent memory or triggering a hook. Interrupt nesting and formatted logging are classic hidden consumers.
**Usage:** "The high-water mark says the logging task needs another 512 bytes of stack."
**Related:** stack watermark, context switch, hard fault

### Stack watermark (high-water mark)
**Meaning:** Measuring unused stack by filling it with a pattern and checking how much remains after exercise. It guides sizing but is only as good as the test coverage.
**Usage:** "Check stack watermarks during the worst-case fault path, not just idle operation."
**Related:** stack overflow, reliability testing, task

### RTC (real-time clock)
**Meaning:** A low-power clock/calendar peripheral that keeps time across sleep and often across reset. It may drift and still need synchronization from the network.
**Usage:** "Restore the timestamp from the RTC after deep sleep before writing the log."
**Related:** time sync, low power, retention

### Low-power sleep modes
**Meaning:** Hardware states trading wake-up latency and retained state for lower consumption. Drivers must restore clocks and peripheral state after wake.
**Usage:** "The I2C pins need reconfiguration after stop mode; they do not come back automatically."
**Related:** tickless idle, retention, wake source

### Retention RAM (no-init region)
**Meaning:** Memory preserved across a warm reset or sleep so state can survive restart. It must be excluded from startup zeroing and validated before use.
**Usage:** "Keep the boot counter in retention RAM with a magic word and checksum."
**Related:** no-init, reset cause, linker script
