# Firmware & RTOS

### RTOS (real-time operating system)
**Meaning:** An operating system built to meet timing deadlines, using a priority-based preemptive scheduler and bounded-kernel services. Determinism matters more than raw throughput.
**Usage:** "We moved to an RTOS because the control loop has to finish within 200 microseconds every cycle."
**Related:** scheduler, task, hard real time
**Plain:** An operating system built to finish work by fixed deadlines, letting urgent tasks interrupt less urgent ones and keeping its own steps within known time limits. Predictable timing matters more than speed.
**Simple:** A drum machine must hit every beat exactly on time, even if it plays fewer sounds.

### Task (thread)
**Meaning:** An independent unit of execution with its own stack, priority and saved context. The RTOS scheduler decides which task owns the CPU.
**Usage:** "Create one task for the sensor polling and another for the network stack."
**Related:** context switch, priority, stack
**Plain:** A separate piece of work running on its own, with its own memory area, importance level and saved progress. The scheduler decides which task uses the processor.
**Simple:** In a kitchen, one cook makes salad and another grills, each with their own station and order list.

### Idle task
**Meaning:** The lowest-priority task that runs when nothing else is ready, often used to place the CPU in a low-power sleep or to reclaim deleted-task memory.
**Usage:** "Put the sleep instruction in the idle task hook so we nap between interrupts."
**Related:** tickless idle, power management, scheduler
**Plain:** The least important task, which runs only when nothing else needs the processor. It often puts the chip into low-power sleep or cleans up memory.
**Simple:** When no customers are in the shop, the clerk dims the lights and tidies the shelves.

### Scheduler
**Meaning:** The kernel component that picks the next task to run, usually highest-priority-first with round-robin among equals. A preemptive scheduler can interrupt a running task at any tick or interrupt exit.
**Usage:** "The preemptive scheduler lets the high-priority control task preempt the logger mid-write."
**Related:** preemption, priority, time slicing
**Plain:** The part of the operating system that picks which task runs next, usually the most important ready one, taking turns among equals. It can interrupt a running task to switch.
**Simple:** A teacher picks the student with the most urgent question first and rotates among students with equal questions.

### Preemption
**Meaning:** Suspension of a running task by the scheduler when a higher-priority task becomes ready. It is the main source of shared-data races between tasks.
**Usage:** "That counter needs a critical section because preemption can split the read-modify-write."
**Related:** critical section, race condition, scheduler
**Plain:** The scheduler pauses a running task because a more important one became ready. This is the main cause of tasks accidentally clashing over shared data.
**Simple:** You're mid-sentence on a call when your boss walks in, so you pause and help them first.

### Time slicing (round robin)
**Meaning:** Sharing the CPU among equal-priority ready tasks by giving each a fixed quantum before rotating. It applies only when no higher-priority task is waiting.
**Usage:** "Two equal-priority workers finish more evenly with time slicing enabled."
**Related:** scheduler, tick, quantum
**Plain:** Equally important tasks share the processor by each getting a fixed short turn before passing it on. This only happens when no more important task is waiting.
**Simple:** Kids share one game controller, each getting five minutes before passing it on.

### Tick (system tick)
**Meaning:** The periodic interrupt, often from a dedicated timer, that drives RTOS timekeeping, delays and time slicing. Its frequency sets the granularity of task delays.
**Usage:** "A 1 kHz tick gives one-millisecond delay resolution but costs more wakeups."
**Related:** tickless idle, delay, timer
**Plain:** A regular timed signal, like a heartbeat, that the operating system uses to keep time, run delays and rotate tasks. Its speed sets how precise delays can be.
**Simple:** A metronome clicks steadily, and you can only start or stop playing on a click.

### Tickless idle
**Meaning:** A low-power mode that suppresses the periodic tick while sleeping and programs a single wake-up timer for the next deadline. The kernel then corrects its time base on wake.
**Usage:** "Enable tickless idle so the MCU can stay in stop mode for whole seconds."
**Related:** tick, low power, sleep
**Plain:** A power-saving mode that stops the regular timing signal while the chip sleeps, setting one alarm for the next thing due. The system corrects its clock when it wakes.
**Simple:** Instead of checking the clock every minute overnight, you set one alarm for morning and adjust your watch then.

### Priority inversion
**Meaning:** A high-priority task blocks on a resource held by a low-priority task that cannot run because medium-priority tasks keep preempting it. The high task effectively waits at the medium tasks' pace.
**Usage:** "Our motor task missed deadlines from priority inversion on the logging mutex."
**Related:** priority inheritance, mutex, blocking
**Plain:** An important task waits for something a low-importance task holds, but medium-importance tasks keep that low task from running. The important task ends up waiting on the medium ones.
**Simple:** An ambulance waits behind a delivery van, which can't move because a stream of cars keeps cutting in.

### Priority inheritance
**Meaning:** A mutex protocol that temporarily raises the priority of the lock holder to that of the highest waiting task. It bounds the chain of preemptions causing priority inversion.
**Usage:** "Use a mutex, not a binary semaphore, so priority inheritance protects the control loop."
**Related:** priority inversion, mutex, priority ceiling
**Plain:** A lock rule that temporarily raises the holder's importance to match the most important task waiting for it. This lets it finish quickly and limits priority inversion.
**Simple:** A slow car blocking an ambulance gets a police escort through traffic so it can move aside sooner.

### Priority ceiling protocol
**Meaning:** A locking scheme where each resource has a ceiling priority and a task may lock only resources with ceilings at or above its own boosted priority. It can prevent deadlocks and bounds blocking to one critical section.
**Usage:** "The immediate ceiling protocol avoids nested blocking on our two shared buses."
**Related:** priority inheritance, deadlock, mutex
**Plain:** Each shared resource gets a ceiling: the highest priority of any task that uses it. A task holding it runs at that ceiling, preventing deadlocks and limiting each wait to one locked section.
**Simple:** A shared meeting room has a rank, and whoever books it is treated as that rank until done, so nobody can cut in.

### Binary semaphore
**Meaning:** A synchronization primitive with two states, taken or given, typically used for signaling between an ISR and a task. It carries no ownership or inheritance by default.
**Usage:** "Give the binary semaphore from the DMA ISR so the processing task wakes on completion."
**Related:** counting semaphore, mutex, ISR
**Plain:** A simple signal with two states, taken or given, often used by a hardware interrupt to wake a waiting task. It doesn't track who holds it.
**Simple:** A doorbell rings when the delivery arrives, and the person inside gets up to collect it.

### Counting semaphore
**Meaning:** A semaphore with a numeric count used to track a pool of resources or queued events. Each take decrements and each give increments, blocking at zero.
**Usage:** "A counting semaphore tracks how many free buffers remain in the pool."
**Related:** binary semaphore, resource pool, queue
**Plain:** A signal that keeps a number, tracking how many items or events are available. Taking one lowers the number, giving one raises it, and takers wait at zero.
**Simple:** A parking lot sign shows free spaces; each car entering lowers it, and at zero new cars wait.

### Mutex (mutual exclusion)
**Meaning:** A locking primitive with ownership, so only the task that locked it may unlock it. RTOS mutexes usually support priority inheritance to limit inversion.
**Usage:** "Guard the I2C bus with a mutex so two sensors cannot interleave transactions."
**Related:** binary semaphore, priority inheritance, ownership
**Plain:** A lock that only the task holding it can release, so one task at a time uses something shared. Timing-focused systems usually let it temporarily boost the holder's importance so urgent tasks aren't stuck waiting.
**Simple:** A bathroom key on a stick: only the person who took it can return it, and nobody else gets in meanwhile.

### Recursive mutex
**Meaning:** A mutex the same task may take multiple times before releasing, with a matching count of gives. It simplifies nested driver calls at the cost of extra bookkeeping.
**Usage:** "The display driver needs a recursive mutex because its public calls lock again internally."
**Related:** mutex, reentrancy, deadlock
**Plain:** A lock the same task can take several times in a row, releasing it the same number of times. It makes nested calls easier at the cost of extra counting.
**Simple:** You lock your diary, open its inner lock box too, and must undo both before your sister can use it.

### Queue (message queue)
**Meaning:** A kernel object that copies fixed-size items between tasks or from an ISR to a task, blocking senders when full and receivers when empty. It is the standard way to decouple producers and consumers.
**Usage:** "Post the sample to the queue instead of doing string formatting in the ISR."
**Related:** ISR deferral, producer-consumer, stream buffer
**Plain:** A holding line that copies fixed-size items from one task, or from a hardware interrupt, to another. Senders wait when it's full and receivers wait when it's empty.
**Simple:** A mailbox slot: you drop letters in, someone else collects them later, and when it's stuffed you wait.

### Queue set
**Meaning:** A mechanism that lets one task block on several queues or semaphores at once and learn which became ready. It replaces polling across multiple inputs.
**Usage:** "A queue set lets the comms task wait on both the UART and the network queue."
**Related:** queue, event group, blocking
**Plain:** Lets one task wait on several queues or signals at once and find out which one is ready. It avoids checking each one repeatedly.
**Simple:** A receptionist watches the phone, the door and the email together, responding to whichever needs attention first.

### Stream buffer
**Meaning:** A lightweight single-reader single-writer byte stream primitive, cheaper than a queue of one-byte items. Message boundaries are not preserved.
**Usage:** "Push the UART bytes into a stream buffer and let the parser drain it."
**Related:** message buffer, queue, ring buffer
**Plain:** A light, one-way flow of bytes from a single writer to a single reader, cheaper than a queue of single bytes. Where one message ends and the next begins isn't kept.
**Simple:** Water poured from one jug into a funnel: it all flows through, but you can't tell which pour was which.

### Message buffer
**Meaning:** A stream-buffer variant that stores variable-length messages with their lengths preserved. It suits packet-like data between one sender and one receiver.
**Usage:** "Use a message buffer so each datagram arrives intact rather than as loose bytes."
**Related:** stream buffer, queue, framing
**Plain:** A version of a stream buffer that keeps each message's length, so variable-sized messages arrive whole. It suits packet-like data between one sender and one receiver.
**Simple:** Sending notes in separate envelopes instead of pouring loose words into a tube, so each note arrives complete.

### Event group (event flags)
**Meaning:** A set of bits tasks can set, clear and wait on, with options to wait for any or all bits. It coordinates state across tasks without passing data payloads.
**Usage:** "Wait for the network and time-sync bits in the event group before starting OTA."
**Related:** synchronization, task notification, queue set
**Plain:** A set of on/off flags that tasks can set, clear and wait on, waiting for any one or all of them. It coordinates progress without passing data.
**Simple:** A rocket launch waits until the fuel, weather and crew lights all turn green.

### Task notification
**Meaning:** A per-task lightweight signaling slot that can act as a fast binary or counting semaphore or event bits. It avoids allocating a separate kernel object.
**Usage:** "Use a direct-to-task notification from the ISR; it is faster than a separate semaphore."
**Related:** event group, binary semaphore, ISR
**Plain:** A lightweight signal built into each task that can act as a simple or counting signal, or a set of flags. It avoids creating a separate shared object.
**Simple:** Instead of using a shared bulletin board, you tap a coworker on the shoulder directly.

### Critical section
**Meaning:** A region where interrupts or scheduling are restricted so shared data cannot change mid-update. It must be short because it adds interrupt latency.
**Usage:** "Wrap the 32-bit counter copy in a critical section on the 16-bit MCU."
**Related:** preemption, atomicity, interrupt masking
**Plain:** A short stretch of code where interrupts or task switching are paused so shared data can't change halfway through an update. It must stay short to avoid delaying urgent events.
**Simple:** Holding a "do not disturb" sign up briefly while counting cash so nobody grabs bills mid-count.

### Race condition
**Meaning:** A defect where correctness depends on the unpredictable interleaving of concurrent accesses. It often hides until timing changes with load or optimization.
**Usage:** "The corrupt packets were a race condition between the DMA ISR and the parser."
**Related:** critical section, atomicity, reentrancy
**Plain:** A bug where the result depends on the unpredictable order in which parts running at the same time touch shared data. It often hides until timing changes.
**Simple:** Two people edit the same shared document line at once, and one person's change silently disappears.

### Atomic operation
**Meaning:** An operation that completes without observable interruption by other contexts, by hardware instruction or by disabling interrupts. Multi-field updates are not atomic by default.
**Usage:** "The flag write is atomic, but the struct update still needs a lock."
**Related:** critical section, volatile, memory barrier
**Plain:** An action that finishes completely without anything else seeing it half-done, through a special processor instruction or by pausing interrupts. Updating several fields together isn't automatically like this.
**Simple:** Flipping a light switch happens all at once, but rearranging a whole shelf can be interrupted midway.

### Reentrancy
**Meaning:** The property that a function can be safely entered again before a previous invocation finishes, by tasks or interrupt nesting. It usually requires no unprotected shared static state.
**Usage:** "That parser is not reentrant because it keeps its cursor in a static variable."
**Related:** thread safety, race condition, static state
**Plain:** A function can safely be started again before an earlier run of it has finished, for example by another task or an interrupt. This usually requires it to avoid unprotected shared stored values.
**Simple:** Two people use the same recipe at once, each with their own bowl; sharing one bowl would ruin both.

### ISR (interrupt service routine)
**Meaning:** The function run in interrupt context when hardware raises an interrupt. It should be short and must use only ISR-safe kernel calls.
**Usage:** "Keep the ISR to clearing the flag and notifying the task; format logs elsewhere."
**Related:** interrupt vector, deferred processing, FromISR
**Plain:** The function the processor runs immediately when hardware signals that something happened. It should be short and use only operating-system calls marked safe for that moment.
**Simple:** When the doorbell rings, you just sign for the package and set it aside, unpacking it later.

### FromISR API
**Meaning:** The restricted subset of RTOS calls allowed in interrupt context, typically nonblocking in the task sense and ending with a yield request. Calling the blocking variants from an ISR is a common fault.
**Usage:** "Use the FromISR variant and pass the wake flag for the context switch."
**Related:** ISR, deferred processing, context switch
**Plain:** When hardware interrupts normal work, the code responding to it must avoid waiting. FreeRTOS provides special FromISR functions that can notify a task and request that it run when the interruption ends.
**Simple:** A button press interrupts a display update. The handler queues the press without waiting and asks the system to run the input task next.

### Deferred interrupt processing (bottom half)
**Meaning:** Moving work out of the ISR into a task so interrupt latency stays low. The ISR captures or signals and the task does parsing, allocation and logging.
**Usage:** "Defer the packet handling to a worker task; the ISR only queues the descriptor."
**Related:** ISR, daemon task, top half
**Plain:** Moving slow work out of the hardware interrupt function and into a regular task, so urgent events aren't delayed. The interrupt just records or signals; the task does the heavy work.
**Simple:** A waiter quickly jots down your order and hands it to the kitchen, rather than cooking at your table.

### Daemon task (RTOS service task)
**Meaning:** A built-in service task that executes deferred functions such as software-timer callbacks and queued work. Callbacks must not block indefinitely or all timers stall.
**Usage:** "Do not block inside the timer callback; it runs on the daemon task."
**Related:** software timer, deferred processing, task
**Plain:** A built-in background task that runs postponed jobs, such as timer actions. If one of those jobs waits forever, all timers stop.
**Simple:** One assistant handles every reminder for the office; if they get stuck on one call, no reminders go out.

### Software timer
**Meaning:** A kernel timer whose callback runs in task context after a period, one-shot or auto-reloading. Its resolution and jitter inherit the tick and service-task load.
**Usage:** "A software timer retries provisioning every ten seconds without a dedicated task."
**Related:** daemon task, tick, watchdog
**Plain:** A timer managed by the operating system that runs a chosen action after a set time, once or repeatedly. Its precision depends on the system's tick and how busy the background task is.
**Simple:** A kitchen timer that rings every ten minutes to remind you to stir the soup.

### Watchdog timer (WDT)
**Meaning:** A hardware timer that resets or interrupts the system unless firmware services it within a window. It recovers systems from hangs and runaway loops.
**Usage:** "Kick the watchdog only after every critical task has checked in."
**Related:** window watchdog, watchdog reset, hang
**Plain:** A hardware timer counts down while the program runs. If the program doesn't check in with it in time, the timer restarts or interrupts the device, freeing it from a freeze or endless loop.
**Simple:** A night guard must press a button every hour. If nobody presses it, an alarm rings and someone comes to restart things.

### Window watchdog
**Meaning:** A watchdog that also requires servicing not too early, detecting loops that spin and feed continuously. Feeding outside the window itself causes a reset.
**Usage:** "The window watchdog caught a stuck loop that kept refreshing a plain watchdog."
**Related:** watchdog timer, reset, fault detection
**Plain:** A watchdog timer that must be checked in with neither too late nor too early. A check-in outside the allowed time window also restarts the device, catching loops stuck repeating the check-in.
**Simple:** A pet feeder alarm rings if food comes too late, and also if someone pours food nonstop, because that means something is broken.

### Watchdog reset
**Meaning:** A system reset caused by watchdog expiry, usually recorded in a reset-cause register for diagnosis. It should be distinguished from power and pin resets on boot.
**Usage:** "Log the watchdog reset cause and the last task checkpoint before formatting the log."
**Related:** reset cause, watchdog timer, brownout
**Plain:** A restart caused by a watchdog timer running out. The device usually records this cause so engineers can tell it apart from restarts caused by power loss or a reset button.
**Simple:** Your phone restarts, and a note says it restarted because it froze, not because the battery died or you held the button.

### Bare metal
**Meaning:** Firmware running directly on the hardware without a general-purpose OS, typically with a reset handler, vector table and main loop. Drivers and startup code are part of the application.
**Usage:** "This sensor node is bare metal, just an interrupt-driven loop and a sleep call."
**Related:** superloop, firmware, RTOS
**Plain:** The program runs directly on the chip with no operating system underneath. The program itself must include the startup steps and the code that talks to each piece of hardware.
**Simple:** A music box plays its tune straight from its own gears, with no phone or computer in between.

### Superloop (foreground-background)
**Meaning:** A bare-metal architecture where a main loop does background work and ISRs handle urgent events. Timing degrades as background work grows unless carefully sliced.
**Usage:** "The superloop was fine until the flash erase stalled the foreground for 40 milliseconds."
**Related:** bare metal, cooperative scheduling, ISR
**Plain:** A program design with one main loop doing routine work over and over, while short urgent handlers jump in when events happen. As the loop's work grows, its timing gets worse unless the work is split up.
**Simple:** A cook keeps stirring pots in a circle but drops everything when the doorbell rings. More pots mean each pot waits longer.

### Cooperative scheduling
**Meaning:** A model where a task runs until it voluntarily yields or blocks, so switches happen only at known points. A stuck task can starve the whole system.
**Usage:** "With cooperative scheduling, one blocking flash call delays every other task."
**Related:** preemption, superloop, yield
**Plain:** Several tasks share the processor, and each keeps running until it chooses to step aside or has to wait. Switching happens only at those points, so one stuck task can freeze all the others.
**Simple:** Kids share one swing, and each gets off only when they decide to. One kid who never gets off keeps everyone waiting.

### State machine (FSM)
**Meaning:** A design that makes behavior explicit as states, events and transitions rather than implicit flags. It keeps protocol and fault handling testable.
**Usage:** "Rewrite the connection logic as a state machine; the boolean flags keep contradicting each other."
**Related:** superloop, event group, protocol handling
**Plain:** A design that lists every situation (state) something can be in, the events that can happen, and which state each event leads to, instead of tracking behavior with scattered yes/no flags.
**Simple:** A traffic light goes green, then yellow, then red, then green again. Each change happens only when its signal says so.

### Firmware image
**Meaning:** The complete binary programmed into a device, including startup code, application, configuration and sometimes a bootloader. Its layout must match linker regions and boot expectations.
**Usage:** "The firmware image grew past the slot size after we enabled logging."
**Related:** binary, hex file, linker script
**Plain:** The complete set of bytes written into a device's memory: startup code, the main program, settings and sometimes a bootloader (the program that starts first). Its layout must match where the device expects each part.
**Simple:** A game cartridge holds the title screen, the game and saved settings, each packed exactly where the console looks for them.

### Binary image (.bin)
**Meaning:** A flat memory image with no addressing metadata, so the flashing address must be supplied separately. Offsets and padding matter as much as the bytes.
**Usage:** "Flash the .bin at the application offset, not at the reset-vector base."
**Related:** hex file, ELF, firmware image
**Plain:** A raw copy of memory bytes with no information about where they belong. Whoever writes it to the device must supply the starting location, and any gaps or padding must be exactly right.
**Simple:** A box of puzzle pieces with no picture on the lid. You must already know where on the table to start laying them.

### Intel HEX
**Meaning:** A text format encoding addressed data records plus checksums, convenient for discontinuous images and tool interchange. It is larger and slower than a raw binary.
**Usage:** "Production wants Intel HEX because it carries the addresses and record checksums."
**Related:** binary image, S-record, flashing
**Plain:** A text file format for firmware where each line holds some data, the memory location it belongs at, and a checksum (a small number for spotting errors). It handles gaps well but is bigger than raw bytes.
**Simple:** A moving list says: books go on shelf 3, lamp in room 5, with a tally beside each line to catch copying mistakes.

### S-record (Motorola SREC)
**Meaning:** An addressed text firmware format using S-record lines with checksums, serving the same role as Intel HEX with different record types.
**Usage:** "The legacy programmer accepts S-records only, so export both formats."
**Related:** Intel HEX, binary image, flashing
**Plain:** A text file format for firmware where each line carries data, its memory location and a checksum (a small number for spotting errors). It does the same job as Intel HEX but uses different kinds of lines.
**Simple:** Two delivery companies label parcels with address and contents, each in its own label layout, yet both reach the right door.

### ELF
**Meaning:** An object/executable format carrying sections, symbols and debug information in addition to loadable bytes. Debuggers use it to map addresses back to source.
**Usage:** "Keep the ELF with the release; the stripped binary alone cannot decode the fault log."
**Related:** symbol table, map file, debug symbols
**Plain:** A program file format that carries the bytes to load plus extra details: named parts, function names and debugging notes. Debugging tools use these notes to match a memory location back to the original source code.
**Simple:** A book with an index at the back: given a page number, you can find which chapter and topic it belongs to.

### Map file
**Meaning:** The linker report of section placement, symbol addresses and sizes. It is the first stop when investigating overflow, overlap or unexpected memory use.
**Usage:** "The map file shows the logging buffer landed in the retention region by mistake."
**Related:** linker script, section, ELF
**Plain:** A report from the build tools listing where each piece of code and data was placed in memory and how big it is. It is the first place to look when memory overflows or parts overlap.
**Simple:** A seating chart after a wedding shows exactly who sat where, so you can spot why two guests ended up sharing one chair.

### Linker script
**Meaning:** The description of memory regions and section placement used to build an image. It encodes flash, RAM, retention and bootloader-shared areas.
**Usage:** "Add a no-init section in the linker script for the crash record."
**Related:** memory region, section, map file
**Plain:** A file describing a device's memory areas and telling the build tools which pieces of the program go where, such as permanent storage, working memory, memory kept across restarts and areas shared with the bootloader.
**Simple:** A packing plan says: shoes in the bottom drawer, shirts in the middle, passport in the locked pocket.

### Section (.text, .data, .bss)
**Meaning:** A named class of linker content: code, initialized data and zero-initialized data respectively. Startup code must arrange each section's runtime state before C assumptions hold.
**Usage:** "The .bss zeroing was skipped, so static counters started with random values."
**Related:** startup code, linker script, initialization
**Plain:** Named groups the build tools sort a program into: .text holds code, .data holds variables with starting values, and .bss holds variables that start at zero. Startup code must prepare each group before the program runs.
**Simple:** Before school, books go on shelves, labeled jars get filled, and empty boxes get wiped clean so nothing old is left inside.

### Startup code (C runtime startup)
**Meaning:** Code that establishes stack, vectors, initialized data, zeroed BSS and clocks before main. Board bring-up bugs often live here rather than in application logic.
**Usage:** "The board crashes before main, so check startup copy tables and clock setup."
**Related:** bootloader, .data, .bss
**Plain:** Code that runs before the main program, setting up working memory for function calls, copying starting values, zeroing variables and starting the clocks. Problems when first bringing up a new board often hide here.
**Simple:** Before a play, the crew sets the stage, places props and turns on lights. Skip a step, and actors stumble immediately.

### Bootloader
**Meaning:** The first-stage firmware that initializes minimal hardware, selects or validates an image and transfers control to it. It may also own update and recovery paths.
**Usage:** "The bootloader stays untouched during OTA so a bad app cannot kill recovery."
**Related:** secure boot, OTA, image validation
**Plain:** The first small program that runs when a device powers on: it sets up the bare minimum, picks or checks the main program, then hands control to it. It may also handle updates and recovery.
**Simple:** A theater usher checks your ticket, then leads you to the right seat before the show begins.

### First-stage / second-stage bootloader
**Meaning:** A split boot design where a small immutable or ROM stage loads a richer updatable stage. Each stage validates the next to preserve recovery.
**Usage:** "Only the second-stage bootloader changes in the field; the ROM loader is fixed."
**Related:** boot ROM, chain of trust, bootloader
**Plain:** A boot design in two steps: a tiny unchangeable first program loads a larger second program that can be updated. Each step checks the next before running it, so recovery stays possible.
**Simple:** A phone has a sealed starter chip that never changes. It loads the updatable system, and only trusts it after checking it.

### Application entry (jump to app)
**Meaning:** The controlled handoff from bootloader to application, including vector-base relocation, stack setup and interrupt state cleanup. A naive jump often leaves peripheral interrupts active.
**Usage:** "Before jumping to the app, move the vector table and disable the bootloader's UART interrupt."
**Related:** vector table offset, bootloader, startup code
**Plain:** The careful handoff from the bootloader to the main program: pointing interrupt handling at the new program, setting up its working memory and turning off leftover hardware alerts. A careless jump leaves old alerts active.
**Simple:** A babysitter leaving switches off the oven timer they set, so it doesn't ring later when the parents aren't expecting it.

### OTA (over-the-air update)
**Meaning:** Delivering and installing new firmware without physical access, with download, verification, activation and rollback handling. A power cut mid-update must not strand the fleet.
**Usage:** "Stage the OTA image, verify its signature and only then mark it pending."
**Related:** A/B update, bootloader, anti-rollback
**Plain:** Sending new firmware to devices over a network and installing it without touching them. It covers downloading, checking, switching over and undoing it if needed, so a power cut mid-update must not leave devices stuck.
**Simple:** Your phone downloads an update overnight, checks it, and only then switches over. If power dies halfway, the old version still works.

### A/B update (dual bank)
**Meaning:** An update scheme with two application slots so the new image is written to the inactive bank while the old one remains bootable. Boot selection flips only after verification.
**Usage:** "With A/B slots, a corrupt download never overwrites the last good firmware."
**Related:** OTA, rollback, swap
**Plain:** A device keeps two program slots. The new version is written into the unused slot while the old one stays ready to start, and the device switches only after the new version is checked.
**Simple:** You write a new essay draft on a fresh page, keeping the old page, and hand in the new one only after rereading it.

### Delta update
**Meaning:** An update containing only differences against a known base version, reducing bandwidth and storage. The exact base image must be present or reconstruction fails.
**Usage:** "Delta updates save radio time, but devices on older bases need the full image first."
**Related:** OTA, image version, bandwidth
**Plain:** An update that sends only the differences from one specific earlier version, saving download size and storage. The device must have that exact earlier version, or the new one can't be rebuilt.
**Simple:** A friend texts only 'change line 3 to blue' instead of the whole recipe. If your copy is older, the instruction makes no sense.

### Rollback
**Meaning:** Returning to a known-good image when a new one fails validation or health checks. It needs an intact previous slot and boot attempt accounting.
**Usage:** "After three failed boot attempts, the bootloader rolls back to the previous slot."
**Related:** A/B update, anti-rollback, self test
**Plain:** Going back to the last known working program when a new one fails its checks or keeps failing to start. This needs the previous version still intact and a count of failed start attempts.
**Simple:** A new game version crashes three times at launch, so the console switches back to yesterday's version that worked.

### Image header (firmware metadata)
**Meaning:** Structured metadata describing size, version, load address and integrity information for an image. Boot code relies on it before executing application bytes.
**Usage:** "Reject the slot if the image header length runs past the partition end."
**Related:** image validation, manifest, TLV
**Plain:** A small block of information describing a firmware file's size, version, where it loads and how to check it's intact. Startup code reads it before running the program.
**Simple:** A shipping label lists a box's weight, contents and destination, and gets checked before anyone opens the box.

### TLV (type-length-value)
**Meaning:** An extensible encoding of typed fields with lengths, often used for trailing image metadata. It lets boot code skip fields it does not understand.
**Usage:** "Add the key ID as a TLV so old bootloaders can ignore it safely."
**Related:** image header, manifest, parsing
**Plain:** A way to store information as a list of fields, each tagged with its kind and its length. A reader can skip any field it doesn't recognize, so new fields can be added later.
**Simple:** Each envelope in a pile is marked with its type and thickness. You open the kinds you know and easily skip the rest.

### Memory-mapped IO (MMIO)
**Meaning:** Accessing peripheral registers through CPU load/store addresses rather than special port instructions. Register semantics, not normal RAM semantics, apply.
**Usage:** "That MMIO status bit clears on read, so logging it twice changes the state."
**Related:** peripheral register, volatile, register access
**Plain:** Hardware controls appear at ordinary-looking memory addresses, so the processor talks to devices by reading and writing those addresses. Unlike normal memory, reading or writing them can trigger hardware actions.
**Simple:** A mailbox where lifting the lid also rings a bell inside the house.

### Peripheral register
**Meaning:** A hardware control or status location whose reads and writes trigger device behavior. Bits may be read-only, write-one-to-clear or self-clearing.
**Usage:** "Read the manual before writing the whole peripheral register; some bits clear on write."
**Related:** MMIO, W1C, bitfield
**Plain:** A spot in hardware that controls or reports a device's behavior; reading or writing it makes the device act. Some bits can only be read, some clear when written, and some clear on their own.
**Simple:** A vending machine panel: pressing a button drops a snack, a light shows sold out, and some lights switch off by themselves.

### W1C (write one to clear)
**Meaning:** A status-bit convention where writing a one clears the bit and writing zero leaves it unchanged. It lets software clear flags without read-modify-write races.
**Usage:** "The interrupt flags are W1C, so write the mask directly instead of OR-ing the register."
**Related:** peripheral register, ISR, read-modify-write
**Plain:** A rule for status bits (on/off markers): writing a 1 turns that bit off, and writing a 0 leaves it alone. Software can clear one marker without reading the rest first, avoiding clashes with other changes.
**Simple:** A board of glowing lights: pressing one light's button turns just that light off, and the others stay exactly as they were.

### Read-modify-write hazard
**Meaning:** Losing updates when a read-modify-write sequence is interrupted by hardware or another context changing the same register. Hardware-side set/clear registers avoid many of these cases.
**Usage:** "The pin toggles dropped because the ISR did a read-modify-write while the task set another bit."
**Related:** W1C, critical section, atomic operation
**Plain:** Code reads a value, changes part of it and writes it back. If something else changes the same value in between, that other change gets overwritten and lost.
**Simple:** You copy a shared shopping list, add milk, and paste it back, erasing the eggs your roommate added meanwhile.

### Volatile
**Meaning:** A C qualifier requiring actual accesses for each source-level read or write rather than caching values across statements. It does not by itself guarantee atomicity or ordering between cores.
**Usage:** "Volatile keeps the MMIO polls in the loop, but the flag still needs a barrier."
**Related:** memory barrier, MMIO, atomic operation
**Plain:** A marker in the C language telling the compiler to really read or write a variable every time the code says so, instead of reusing a remembered copy. It doesn't guarantee safe ordering or sharing between processors.
**Simple:** You check the real thermometer every time someone asks the temperature, instead of repeating the number you read this morning.

### Memory barrier
**Meaning:** An instruction or compiler construct constraining reordering of memory operations, and sometimes completion of peripheral accesses. DMA and descriptor publishing commonly need one.
**Usage:** "Put a data synchronization barrier after writing the descriptor before ringing the doorbell."
**Related:** volatile, DMA, cache coherence
**Plain:** An instruction that stops the processor or compiler from reordering memory reads and writes across it, and sometimes waits for hardware writes to finish. It's needed, for example, before telling hardware that prepared data is ready.
**Simple:** You finish the letter and seal the envelope before calling the courier, never calling first and sealing after.

### Interrupt vector table
**Meaning:** The table of handler addresses indexed by exception or interrupt source, beginning with reset and initial stack information on many MCUs. Its base must match the executing image.
**Usage:** "The application crashed because its vector table was still pointing into the bootloader."
**Related:** vector table offset, ISR, reset handler
**Plain:** A list of addresses telling the processor which handler code to run for each kind of interrupt (urgent hardware signal), often starting with startup information. It must belong to the program actually running.
**Simple:** A phone's speed-dial list: button 1 calls Mom, button 2 calls the doctor. An old list from another phone dials the wrong people.

### Vector table offset (VTOR)
**Meaning:** A programmable base address allowing the vector table to be relocated, essential when an application does not start at the boot base. It must be set before relying on interrupts.
**Usage:** "Set the vector offset to the application base before enabling its interrupts."
**Related:** interrupt vector table, bootloader, application entry
**Plain:** A setting that tells the processor where the interrupt handler list lives, so the list can be moved. It's needed when the main program doesn't start at the default location, and must be set before interrupts are used.
**Simple:** After moving house, you give the post office your new address before any letters get sent there.

### Interrupt latency
**Meaning:** The delay from an interrupt request to useful handler execution, including masking, priority and critical sections. Long disabled-interrupt windows dominate worst-case latency.
**Usage:** "The flash driver raises interrupt latency by disabling interrupts across a whole erase."
**Related:** ISR, critical section, real time
**Plain:** The delay between hardware asking for attention and its handler doing useful work. Priorities and times when interrupts are switched off add to it; long switched-off stretches cause the worst delays.
**Simple:** The doorbell rings while you're showering with headphones on. The visitor waits until you finish and finally hear it.

### Nested interrupts
**Meaning:** Allowing higher-priority interrupts to preempt an active ISR. It improves urgent response but makes shared ISR state and stack sizing harder.
**Usage:** "With nesting enabled, the low-priority handler must protect its buffer from the high-priority ISR."
**Related:** interrupt priority, ISR, reentrancy
**Plain:** A more urgent interrupt may pause a less urgent handler that is already running. Urgent events get faster responses, but shared data and memory needs become harder to manage.
**Simple:** You're answering a text when the smoke alarm goes off. You drop the text, deal with the alarm, then go back.

### Interrupt priority
**Meaning:** Hardware arbitration that decides preemption and service order among pending sources. Numerically lower values often mean higher urgency, which is a frequent configuration trap.
**Usage:** "The kernel's syscall interrupt must be the lowest so its critical sections work."
**Related:** nested interrupts, ISR, RTOS kernel interrupt
**Plain:** Hardware ranks waiting interrupts to decide which runs first and which can pause another. On many chips a lower number means more urgent, which is easy to get backwards.
**Simple:** At a clinic, ticket 1 is called before ticket 5, even though five sounds bigger.

### DMA (direct memory access)
**Meaning:** Data movement between peripherals and memory without per-byte CPU work, using descriptors and completion interrupts. Buffers must remain valid and cache handling must be correct for the whole transfer.
**Usage:** "The UART overruns stopped after moving reception to circular DMA."
**Related:** cache coherence, descriptor, ring buffer
**Plain:** Hardware that moves data between devices and memory by itself, without the processor handling each byte, and signals when done. The memory used must stay valid and correctly handled for the whole transfer.
**Simple:** A conveyor belt carries boxes from the truck to the shelf while you do paperwork. Just don't move the shelf mid-delivery.

### Ring buffer (circular buffer)
**Meaning:** A fixed-size buffer whose read and write indices wrap, ideal for streaming data without allocation. Full and empty states and overflow policy must be explicit.
**Usage:** "Drop oldest samples in the ring buffer so the control task never blocks."
**Related:** stream buffer, DMA, producer-consumer
**Plain:** A fixed-size storage area whose writing and reading positions wrap back to the start at the end. It handles streams of data without asking for more memory, but needs clear rules for when it's full or empty.
**Simple:** A sushi belt has ten plate spots looping around. The chef fills empty spots; when all are full, the chef waits or replaces the oldest.

### Heap (dynamic allocation)
**Meaning:** Runtime-allocated memory used by tasks and drivers, bringing fragmentation and failure paths that static designs avoid. Long-running devices often preallocate pools instead.
**Usage:** "Stop allocating in the reconnect loop; the heap fragments after weeks of uptime."
**Related:** memory pool, fragmentation, static allocation
**Plain:** Memory handed out while a program runs, whenever code asks for it. Over time free space breaks into scattered small gaps and requests can fail, so long-running devices often reserve memory upfront instead.
**Simple:** Cars come and go in a parking lot, leaving scattered single gaps, until a bus can't find room to park.

### Memory pool (block pool)
**Meaning:** A fixed set of equal-size blocks with deterministic allocate and free costs. It avoids general-heap fragmentation at the price of fixed capacity.
**Usage:** "Allocate network packets from a pool so the worst-case latency is bounded."
**Related:** heap, queue, static allocation
**Plain:** A fixed set of same-size memory blocks handed out and returned in predictable time. Because all blocks match, free space never breaks into odd gaps, but the total number is fixed.
**Simple:** A coat check has exactly fifty identical hooks. Hanging or collecting a coat is quick, but the fifty-first coat has nowhere to go.

### Stack overflow
**Meaning:** Exceeding a task's allocated stack, corrupting adjacent memory or triggering a hook. Interrupt nesting and formatted logging are classic hidden consumers.
**Usage:** "The high-water mark says the logging task needs another 512 bytes of stack."
**Related:** stack watermark, context switch, hard fault
**Plain:** A task uses more than its reserved scratch memory for function calls and spills into neighboring memory, corrupting it or triggering a warning. Nested interrupts and formatted log messages often use more than expected.
**Simple:** You stack plates on a small shelf, and the top ones spill onto your neighbor's shelf, knocking over their cups.

### Stack watermark (high-water mark)
**Meaning:** Measuring unused stack by filling it with a pattern and checking how much remains after exercise. It guides sizing but is only as good as the test coverage.
**Usage:** "Check stack watermarks during the worst-case fault path, not just idle operation."
**Related:** stack overflow, reliability testing, task
**Plain:** Filling a task's reserved memory with a known pattern, running the device, then checking how much pattern is untouched shows how much was used. It's only reliable if testing covered the heaviest situations.
**Simple:** Draw lines inside a cup, then see how high the coffee stain reaches after a busy day of refills.

### RTC (real-time clock)
**Meaning:** A low-power clock/calendar peripheral that keeps time across sleep and often across reset. It may drift and still need synchronization from the network.
**Usage:** "Restore the timestamp from the RTC after deep sleep before writing the log."
**Related:** time sync, low power, retention
**Plain:** A low-power clock and calendar part that keeps time while the device sleeps and often through restarts. It can slowly drift, so it may still need correcting from the network.
**Simple:** A wall clock with its own battery keeps ticking during a power cut, but slowly runs a little fast.

### Low-power sleep modes
**Meaning:** Hardware states trading wake-up latency and retained state for lower consumption. Drivers must restore clocks and peripheral state after wake.
**Usage:** "The I2C pins need reconfiguration after stop mode; they do not come back automatically."
**Related:** tickless idle, retention, wake source
**Plain:** Hardware states that save power by switching things off. Deeper sleep saves more but takes longer to wake and keeps less, so code must restart clocks and set devices up again after waking.
**Simple:** A laptop in light sleep wakes instantly, but after a deep sleep you must reconnect your headphones yourself.

### Retention RAM (no-init region)
**Meaning:** Memory preserved across a warm reset or sleep so state can survive restart. It must be excluded from startup zeroing and validated before use.
**Usage:** "Keep the boot counter in retention RAM with a magic word and checksum."
**Related:** no-init, reset cause, linker script
**Plain:** Memory that keeps its contents through a soft restart or sleep, so information survives. Startup code must skip clearing it, and the program should check the saved data is still valid before trusting it.
**Simple:** A note on the fridge survives cleaning day because the cleaner was told not to wipe it, and you check it's still readable.

### hard real-time vs soft real-time
**Meaning:** In hard real-time systems a missed deadline counts as a failure, as in airbag or motor control; in soft real-time systems a missed deadline only degrades quality, as in audio or video playback. Firm real-time discards late results without failing.
**Usage:** "The motor loop is hard real-time, but the display refresh is soft real-time and can skip a frame."
**Related:** RTOS, deadline, worst-case execution time, jitter
**Plain:** Hard real-time means being late is a failure, like a car's airbag. Soft real-time means being late just makes things worse, like a stutter in a video.
**Simple:** An airbag one second late is useless; a video frame one second late is just annoying.

### static memory allocation (no malloc)
**Meaning:** Allocating all memory at compile time or during initialization rather than with a heap at runtime, so memory use is known, fragmentation is impossible and allocation cannot fail mid-operation. Common in safety-critical and long-running firmware.
**Usage:** "No malloc after init; size the buffers and pools statically."
**Related:** heap fragmentation (fragmentation handling), Memory pool (block pool), MISRA C, functional safety (FuSa)
**Plain:** Setting aside all the memory a program will need up front, so it never runs out or gets messy while it is running.
**Simple:** Like assigning every guest a seat before the party instead of finding chairs as they arrive.

### SysTick timer
**Meaning:** A simple 24-bit down-counting timer built into ARM Cortex-M cores, typically configured to interrupt at a fixed rate. It commonly provides the RTOS tick or a millisecond time base.
**Usage:** "The RTOS tick comes from SysTick at 1 kHz, so delays are rounded to milliseconds."
**Related:** RTOS (real-time operating system), prescaler (clock divider), CMSIS (Common Microcontroller Software Interface Standard)
**Plain:** A small built-in timer on many chips that ticks at a steady rate, used to keep track of time in the software.
**Simple:** Like a metronome clicking steadily so a musician keeps time.

### wake-up source (wake on interrupt)
**Meaning:** An event configured to bring an MCU out of a low-power mode, such as a pin edge, RTC alarm, comparator or radio interrupt. The deepest sleep modes allow only a few sources, so the choice affects hardware design.
**Usage:** "Deep sleep only wakes on the RTC or pin PA0, so wire the button there."
**Related:** Low-power sleep modes, interrupt (embedded sense), RTC (real-time clock)
**Plain:** The specific signal, like a button press or an alarm, that is allowed to wake a sleeping device.
**Simple:** Like an alarm clock or a doorbell, the only things that wake you from deep sleep.

### WCET (worst-case execution time)
**Meaning:** The longest time a task or code path can take on specific hardware, found by measurement or static analysis that accounts for caches and pipelines. Real-time schedulability analysis requires WCET bounds.
**Usage:** "The control loop has a 1 ms deadline but its WCET is 1.2 ms with a cold cache."
**Related:** RTOS (real-time operating system), Interrupt latency, hard real-time vs soft real-time
**Plain:** The longest a piece of software could ever take to run, which matters when it must always finish on time.
**Simple:** Like planning your commute for the worst traffic day, not the average one, when you must never be late.

### CMSIS (Common Microcontroller Software Interface Standard)
**Meaning:** ARM's vendor-independent standard for Cortex-M devices: core register headers, startup code, DSP and neural network libraries, an RTOS API and debug interface definitions. It gives firmware a common base across chip vendors.
**Usage:** "Use the CMSIS NVIC functions instead of poking interrupt registers directly."
**Related:** SysTick timer, ST-Link / J-Link / CMSIS-DAP, MCU (microcontroller unit)
**Plain:** A shared set of basic software building blocks for a popular family of chips, so code works the same across different manufacturers.
**Simple:** Like standard screw sizes: tools from any brand fit any brand's screws.

### embedded Rust (no_std, embedded-hal)
**Meaning:** Writing firmware in Rust without the standard library (no_std), using the core library, peripheral access crates and the embedded-hal traits so drivers work across chips. It brings memory safety and ownership checks to bare-metal code.
**Usage:** "The sensor driver is generic over embedded-hal, so it runs on both MCU families unchanged."
**Related:** Rust, MCU (microcontroller unit), static memory allocation (no malloc)
**Plain:** Using the Rust programming language, known for preventing memory mistakes, to write software for tiny devices without an operating system.
**Simple:** Like building a house with tools that physically refuse to cut where a pipe runs.

### task stack size (RTOS stack sizing)
**Meaning:** The fixed stack memory assigned to each RTOS task at creation, which must fit its deepest call chain, local variables and interrupt context. Too small causes silent corruption; too large wastes scarce RAM, so teams measure high-water marks.
**Usage:** "The logging task overflowed its 512-byte stack; check the high-water mark after a stress run."
**Related:** RTOS (real-time operating system), stack overflow (embedded sense), Stack watermark (high-water mark)
**Plain:** The fixed amount of scratch memory each task on a small device gets. Too little crashes it; too much wastes memory.
**Simple:** Like giving each cook a fixed-size workbench: too small and things fall off, too big and the kitchen fills up.

### FreeRTOS
**Meaning:** A small open-source real-time operating system kernel, very widely used on microcontrollers. It provides tasks with priorities, queues, semaphores, mutexes and software timers, and ships inside several vendor SDKs, including Espressif's ESP-IDF.
**Usage:** "Give the display its own FreeRTOS task, so a slow refresh doesn't delay the sensor reads."
**Related:** task priority, Zephyr RTOS, context switch, xTaskCreate (xTaskCreatePinnedToCore)
**Plain:** A tiny operating system for small chips that lets one program handle several jobs in an organized way. RTOS means real-time operating system.
**Simple:** A stage manager for one actor playing several roles, deciding which role is on stage at each moment.

### Zephyr RTOS
**Meaning:** An open-source real-time operating system hosted by the Linux Foundation, with built-in drivers, networking and Bluetooth stacks. Hardware is described with devicetree and features are selected with Kconfig, so one application can be built for many boards.
**Usage:** "Moving to the new board in Zephyr was mostly a devicetree overlay, the application code didn't change."
**Related:** west (Zephyr meta-tool), Kconfig (menuconfig), device tree, FreeRTOS
**Plain:** A free operating system for small devices that comes with many ready parts, such as support for radios and sensors.
**Simple:** A furnished apartment instead of an empty one: wiring, kitchen and furniture are there, you bring your own things.

### west (Zephyr meta-tool)
**Meaning:** Zephyr's command-line tool. It fetches and updates the multiple repositories listed in a manifest file and wraps common steps such as building, flashing and debugging.
**Usage:** "Run west update after pulling, the manifest moved to a new version of the HAL."
**Related:** Zephyr RTOS, CMake, bootloader mode (download mode)
**Plain:** The one command Zephyr developers use to download the code, turn it into a program and load it onto the board.
**Simple:** A moving company that collects boxes from several addresses, assembles the furniture and carries it into the flat.

### Kconfig (menuconfig)
**Meaning:** The configuration system, borrowed from the Linux kernel and used by Zephyr and ESP-IDF, that decides which features and settings are compiled into firmware. Menuconfig is its interactive menu, and options can depend on or enable one another.
**Usage:** "Bluetooth is still enabled in menuconfig, that's why the image is so big."
**Related:** Zephyr RTOS, firmware size (flash usage report), release build vs debug build (firmware)
**Plain:** A menu of switches that decides which features get built into the device's software. Unused ones are left out to save space.
**Simple:** Ordering a car with an options list: skip the sunroof and it is never installed, so it adds no weight.

### board support package (BSP)
**Meaning:** The code and configuration that adapt an operating system or SDK to one specific board, such as startup and clock setup, pin assignments, drivers and memory layout. With it, application code can stay mostly the same across hardware revisions.
**Usage:** "The new revision moved the LED to another pin, so only the BSP needs a change."
**Related:** vendor HAL (hardware abstraction layer, LL drivers), device tree, linker script
**Plain:** The part of the software that knows the wiring of one particular circuit board, so the rest doesn't have to.
**Simple:** A travel plug adapter: the charger stays the same, and one small piece fits it to the local socket.

### multitasking (multithreading on an MCU)
**Meaning:** Running several tasks, each with its own stack, on a microcontroller. On a single core only one runs at any instant, and an RTOS scheduler switches between them quickly by priority, so slow jobs such as networking don't hold up time-critical ones.
**Usage:** "Put the Wi-Fi upload in a low-priority task, then the button still responds while it's sending."
**Related:** context switch, task priority, FreeRTOS, concurrency (tasks and interrupts)
**Plain:** One small processor handles several jobs by switching between them so fast that they seem to happen at once. An MCU is a microcontroller, a tiny computer on one chip.
**Simple:** A lone parent stirs the soup, answers the door and goes back to stirring: one pair of hands, several jobs in progress.

### concurrency (tasks and interrupts)
**Meaning:** The situation where tasks and interrupt handlers can preempt each other at almost any instruction and share data. Firmware protects that data with critical sections, queues or atomic operations, because volatile alone does not make updates safe.
**Usage:** "The ISR updates the counter while the task reads it, so wrap the read in a critical section."
**Related:** multitasking (multithreading on an MCU), race condition, spinlock (dual-core critical section), volatile
**Plain:** Several pieces of the program can cut into each other at any moment, so shared information must be handled with care.
**Simple:** You are halfway through copying a phone number when someone rewrites it on the board, and you end up with a mix of both.

### context switch
**Meaning:** The step where the RTOS saves the running task's processor registers on its stack and restores another task's, so that one continues exactly where it stopped. It costs a small amount of time and needs stack space in every task.
**Usage:** "Waking a task for every single byte means thousands of context switches a second, buffer them instead."
**Related:** task state (running, ready, blocked, suspended), task handle (TCB, task control block), multitasking (multithreading on an MCU)
**Plain:** The moment the chip puts one job aside, remembering exactly where it was, and picks up another.
**Simple:** Putting a bookmark in one book before opening another, so you can later continue at the very same line.

### blocking call (blocking vs non-blocking)
**Meaning:** A function that does not return until its work or wait is finished. In a superloop it stalls everything else, while under an RTOS it can suspend just that task. A non-blocking version returns immediately and reports completion later.
**Usage:** "That delay(1000) is blocking, which is why button presses get lost."
**Related:** yield (taskYIELD), event-driven firmware, timeout (peripheral timeout), vTaskDelay (vTaskDelayUntil)
**Plain:** An instruction that makes the program stand and wait until something is done. A non-blocking one lets it do other things meanwhile.
**Simple:** Standing at the microwave until it beeps is blocking. Setting the timer and folding laundry until the beep is non-blocking.

### yield (taskYIELD)
**Meaning:** A task voluntarily giving up the processor so the scheduler can run another ready task, in FreeRTOS with taskYIELD. It only helps tasks of equal or higher priority, so lower-priority work still needs the caller to block or delay.
**Usage:** "taskYIELD won't help the idle task here, use vTaskDelay instead."
**Related:** context switch, task priority, task starvation, coroutines and protothreads
**Plain:** A job saying "someone else can go now" instead of keeping the processor until it is forced to stop.
**Simple:** Letting the person with one item go ahead at the checkout, then continuing with your own shopping right after.

### task priority
**Meaning:** A number assigned to each RTOS task that the scheduler uses to choose which ready task runs. In FreeRTOS a higher number means higher priority, and a ready high-priority task preempts lower ones when preemption is enabled.
**Usage:** "Give the motor control a higher priority than logging."
**Related:** task starvation, priority inversion, deadline (missed deadline)
**Plain:** A rank that tells the chip which job is most urgent when several are waiting.
**Simple:** In an emergency room the person who can't breathe is treated before the sprained ankle, even if the ankle arrived first.

### task state (running, ready, blocked, suspended)
**Meaning:** What an RTOS task is currently doing. Running means it has the processor, ready means it waits for its turn, blocked means it waits for time or an event, and suspended means it is set aside until explicitly resumed.
**Usage:** "The task shows as blocked forever, nothing ever puts data into that queue."
**Related:** context switch, task priority, blocking call (blocking vs non-blocking)
**Plain:** A label for where each job stands: working now, waiting in line, waiting for something to happen or put on hold.
**Simple:** At a hairdresser: one client in the chair, some waiting their turn, one waiting for dye to set and one who left until called back.

### task starvation
**Meaning:** A situation where a task never or rarely gets processor time because higher-priority tasks are almost always ready. It is usually fixed by making the greedy tasks block or delay, or by revisiting priorities.
**Usage:** "The logger is starved because the sensor task polls in a loop without ever sleeping."
**Related:** task priority, yield (taskYIELD), watchdog timer
**Plain:** One job waits forever because more important jobs never leave the processor free.
**Simple:** On a busy road with no traffic light, a car on the side street can wait indefinitely for a gap.

### task handle (TCB, task control block)
**Meaning:** The RTOS keeps a task control block, or TCB, for each task with its stack pointer, priority and state. A task handle is the reference to that record, used to notify, suspend, inspect or delete the task.
**Usage:** "Save the handle when you create the task, the ISR needs it to send the notification."
**Related:** xTaskCreate (xTaskCreatePinnedToCore), context switch, task state (running, ready, blocked, suspended)
**Plain:** The operating system keeps a card of notes on every job. The handle is the ticket that lets your code point to one particular card.
**Simple:** A coat check: the cloakroom holds your coat and its details, and your numbered token is how you refer to it.

### vTaskDelay (vTaskDelayUntil)
**Meaning:** FreeRTOS calls that block the current task for a number of ticks, leaving the processor to others. vTaskDelay counts from the moment of the call, while vTaskDelayUntil counts from the previous wake time and so keeps a fixed period without drifting.
**Usage:** "Use vTaskDelayUntil for the 10 ms loop, with vTaskDelay the period grows by however long the work takes."
**Related:** FreeRTOS, period jitter (task timing variation), blocking call (blocking vs non-blocking)
**Plain:** A way to tell one job to sleep for a while. One version sleeps for a length of time, the other until the next scheduled moment.
**Simple:** "Nap ten minutes from now" versus "wake up on every full hour": only the second stays on schedule however long chores take.

### xTaskCreate (xTaskCreatePinnedToCore)
**Meaning:** The FreeRTOS function that creates a task from a function, name, stack size, parameter and priority. On multicore ESP32 chips, ESP-IDF adds xTaskCreatePinnedToCore to bind the task to one core.
**Usage:** "Check the return value of xTaskCreate, it fails quietly when there isn't enough heap for the stack."
**Related:** task handle (TCB, task control block), task priority, dual-core microcontroller (ESP32 cores), stack overflow
**Plain:** The command that starts a new job in the small operating system, with its own name, importance and working memory.
**Simple:** Hiring a helper: you give them a task, a desk of a certain size and a rank, and optionally a fixed office.

### mailbox (single-item queue)
**Meaning:** A queue that holds just one item, used to pass the latest value between tasks. The writer overwrites the old value and readers can peek at it without removing it, which suits data where only the newest reading matters.
**Usage:** "Put the temperature in a mailbox with xQueueOverwrite, the display only cares about the current value."
**Related:** producer-consumer pattern, FreeRTOS, double buffering (ping-pong buffer)
**Plain:** A single slot where one job leaves the newest value and others look it up whenever they need it.
**Simple:** A whiteboard showing today's temperature: a new number replaces the old one, and anyone can read it without wiping it.

### producer-consumer pattern
**Meaning:** A design where one task or interrupt delivers data and another processes it, connected by a queue or ring buffer. It decouples fast arrival from slower processing, and the firmware must decide what happens when the buffer is full.
**Usage:** "The ADC interrupt only pushes samples, and the processing task consumes them at its own pace."
**Related:** ring buffer, mailbox (single-item queue), event-driven firmware
**Plain:** One part collects information and another works through it, with a waiting line between them.
**Simple:** Someone washes plates and stacks them while another dries. The stack lets each work at their own speed until it gets too high.

### deadline (missed deadline)
**Meaning:** The latest moment by which a task must deliver its result to be useful. Missing it counts as a failure in hard real-time work, such as firing an airbag, and as reduced quality in soft real-time work, such as refreshing a display.
**Usage:** "The control loop missed its deadline whenever the flash write kicked in."
**Related:** determinism (predictable timing), period jitter (task timing variation), task priority
**Plain:** The latest time something must be done. A correct answer that comes too late can be as bad as a wrong one.
**Simple:** Catching a train: arriving one minute after it leaves is no better than not coming at all.

### determinism (predictable timing)
**Meaning:** The property that firmware takes a known, bounded time to react and do its work every time. Caches, interrupts, dynamic memory and shared buses make timing vary, so time-critical designs limit or account for them.
**Usage:** "We keep the motor ISR in RAM so its timing stays deterministic during flash writes."
**Related:** deadline (missed deadline), period jitter (task timing variation), real-time Linux (PREEMPT_RT)
**Plain:** You can rely on how long the device takes to respond. It is not necessarily fast, but never surprisingly slow.
**Simple:** A metronome is not in a hurry, but every tick arrives exactly when you expect it.

### period jitter (task timing variation)
**Meaning:** Small differences between when a periodic task or interrupt should start and when it actually does, caused by other interrupts, critical sections or tick resolution. It distorts sampling and control, so timing-critical signals are driven by hardware timers.
**Usage:** "The sample period jitters by half a millisecond, trigger the ADC from a timer instead."
**Related:** determinism (predictable timing), vTaskDelay (vTaskDelayUntil), hardware timer
**Plain:** Something meant to happen at even intervals comes a little early or late each time.
**Simple:** A bus due every ten minutes that shows up after nine, then eleven, then ten: right on average, never quite exact.

### spinlock (dual-core critical section)
**Meaning:** A lock on which a core waits by looping until it is free, used for very short critical sections shared between cores. In ESP-IDF, taskENTER_CRITICAL takes a spinlock and disables interrupts on the calling core, because disabling interrupts alone does not stop the other core.
**Usage:** "Keep the spinlock section to a few lines, the other core burns cycles while it waits."
**Related:** dual-core microcontroller (ESP32 cores), concurrency (tasks and interrupts), mutex
**Plain:** A lock where the second processor keeps checking again and again until it may enter, so it must only be held for an instant.
**Simple:** Rattling the handle of an occupied changing booth until it opens: fine for a few seconds, wasteful for ten minutes.

### dual-core microcontroller (ESP32 cores)
**Meaning:** A microcontroller with two processor cores that can run code truly at the same time. On dual-core ESP32 chips the radio stacks typically run on one core and application tasks often on the other, though both share memory and need proper locking.
**Usage:** "Pin the audio task to core 1 so Wi-Fi activity on core 0 doesn't cause dropouts."
**Related:** xTaskCreate (xTaskCreatePinnedToCore), spinlock (dual-core critical section), heterogeneous multicore (Cortex-A plus Cortex-M)
**Plain:** A small chip with two processors inside, so it can really do two things at once, such as handling the radio and running your program.
**Simple:** Two clerks sharing one filing cabinet: twice the hands, but they must not grab the same folder together.

### interrupt flag (pending bit)
**Meaning:** A status bit that records that an interrupt event has happened. The handler usually has to clear it, often by writing to a specific register, or the processor enters the same handler again immediately after leaving it.
**Usage:** "The ISR runs nonstop because nobody clears the timer's interrupt flag."
**Related:** interrupt storm (interrupt flood), NVIC (nested vectored interrupt controller), status register
**Plain:** A small marker the hardware raises to say "something happened". The program must lower it again after dealing with it.
**Simple:** A doorbell lamp that stays lit until you press reset. Forget it and you keep walking to an empty doorstep.

### interrupt storm (interrupt flood)
**Meaning:** A fault where interrupts fire so often that the processor spends nearly all its time in handlers and the rest of the firmware barely runs. Typical causes are an uncleared flag, a noisy or floating input pin or a level-triggered source that stays active.
**Usage:** "The floating input caused an interrupt storm and the watchdog kept resetting us."
**Related:** interrupt flag (pending bit), edge-triggered vs level-triggered interrupt, task starvation
**Plain:** The chip gets interrupted so constantly that it never gets around to its normal work.
**Simple:** A phone that rings again the moment you hang up leaves no time to cook dinner.

### edge-triggered vs level-triggered interrupt
**Meaning:** An edge-triggered interrupt fires once when a signal changes, rising or falling. A level-triggered one stays requested as long as the signal is at the active level, so the handler must remove the cause. Edges can be missed or doubled by noise.
**Usage:** "The sensor holds its INT line low until you read it, so configure it as level-triggered."
**Related:** external interrupt (EXTI, attachInterrupt), interrupt flag (pending bit), debounce
**Plain:** One kind reacts to the moment something changes. The other keeps reacting for as long as the condition lasts.
**Simple:** A doorbell chimes once when pressed, while a car's seatbelt warning keeps beeping until you buckle up.

### external interrupt (EXTI, attachInterrupt)
**Meaning:** An interrupt triggered by a change or level on a pin, so the processor reacts to a button or sensor without polling. STM32 chips call the block EXTI, and Arduino offers it through attachInterrupt.
**Usage:** "Use attachInterrupt on the encoder pin, polling in loop misses pulses."
**Related:** edge-triggered vs level-triggered interrupt, GPIO, debounce, ISR
**Plain:** A signal on one of the chip's legs makes it drop what it is doing and run a short piece of code.
**Simple:** Instead of checking the front door every minute, you wait for the knock and then go.

### NVIC (nested vectored interrupt controller)
**Meaning:** The block in Arm Cortex-M processors that enables interrupts, ranks their priorities and jumps to the matching handler from the vector table. A more urgent interrupt can preempt a running handler, and on these chips a lower number means higher priority.
**Usage:** "The UART priority is above the limit for FreeRTOS calls, lower its urgency in the NVIC."
**Related:** interrupt flag (pending bit), vector table, interrupt controller (GIC, PLIC)
**Plain:** The traffic officer inside many small chips that decides which urgent signal gets handled first.
**Simple:** A receptionist with a ranked list: the fire alarm may cut into a sales call, but a sales call never cuts into the fire alarm.

### timeout (peripheral timeout)
**Meaning:** A limit on how long firmware waits for hardware, for example for a sensor to answer or a status flag to change. Without one, a disconnected or stuck device can freeze the program in an endless loop.
**Usage:** "The I2C read has no timeout, so one loose wire hangs the whole board."
**Related:** watchdog timer, blocking call (blocking vs non-blocking), retry with backoff (device reconnect), I2C
**Plain:** The device only waits so long for a part to answer, then gives up and deals with the problem.
**Simple:** You ring a friend's bell, wait a minute and leave a note instead of standing on the step all night.

### retry with backoff (device reconnect)
**Meaning:** Trying a failed connection again after a delay that grows with each failure, usually up to a maximum and with some randomness. It saves battery and keeps thousands of devices from hitting a server at the same instant after an outage.
**Usage:** "Add jitter to the reconnect backoff, or every unit will hammer the broker when it comes back."
**Related:** timeout (peripheral timeout), MQTT broker (Mosquitto), deep sleep with Wi-Fi (wake, send, sleep)
**Plain:** If connecting fails, the device waits a bit longer each time before trying again instead of trying nonstop.
**Simple:** When a friend doesn't answer, you call again after a minute, then ten, then an hour, not every two seconds.

### event-driven firmware
**Meaning:** A structure where the program waits, often in a low-power sleep, until an interrupt, timer or message arrives, then handles it briefly and goes back to waiting. It replaces constant polling and makes the flow of reactions explicit.
**Usage:** "We rewrote the polling loop as event-driven and the average current dropped a lot."
**Related:** active object (QP framework), producer-consumer pattern, deep sleep, finite state machine table (state transition table)
**Plain:** The device does nothing until something happens, reacts to it and then rests again.
**Simple:** A firefighter rests at the station and moves when the alarm sounds, instead of driving around looking for smoke.

### active object (QP framework)
**Meaning:** A design where each component has its own event queue and execution context, and communicates only by posting events, never by sharing data or blocking. The QP framework implements this pattern with hierarchical state machines for embedded systems.
**Usage:** "Each active object handles one event at a time, so there's no mutex inside them."
**Related:** event-driven firmware, finite state machine table (state transition table), producer-consumer pattern
**Plain:** The program is split into independent workers that only talk by sending each other messages, each handling one at a time.
**Simple:** Office staff with their own inboxes: nobody rummages through another's desk, they drop a note and carry on.

### finite state machine table (state transition table)
**Meaning:** A state machine written as data: each row names a current state, an event, the action to run and the next state. A small engine looks up the row, which makes missing cases easier to spot than in deeply nested if statements.
**Usage:** "Add a row for a button press during charging, the table shows we never handled it."
**Related:** event-driven firmware, active object (QP framework), function pointer (callback in firmware)
**Plain:** A chart saying: if the device is in this mode and this happens, do that and switch to that mode.
**Simple:** A turnstile chart: locked plus coin gives unlocked, unlocked plus push gives locked. Every case has its own line.

### function pointer (callback in firmware)
**Meaning:** A variable holding the address of a function. Firmware passes one to a driver as a callback, so the driver can call application code on events such as a finished transfer, often from interrupt context, without knowing the application.
**Usage:** "Register a callback for DMA complete, and keep it short because it runs in the ISR."
**Related:** weak symbol (__weak handler), ISR, vendor HAL (hardware abstraction layer, LL drivers)
**Plain:** You hand a piece of code to another part of the program and say "run this when it happens".
**Simple:** Leaving your phone number at the repair shop: they don't need to know you, just whom to call when it is ready.

### weak symbol (__weak handler)
**Meaning:** A default definition that the linker replaces if another non-weak function with the same name exists. Vendor libraries and startup files use weak handlers and callbacks, so you override one just by defining it.
**Usage:** "Your handler never runs because of a typo in the name, so the weak default is still linked."
**Related:** function pointer (callback in firmware), vector table, linker script
**Plain:** A stand-in function that does little or nothing, which your own version with the same name automatically replaces.
**Simple:** A "reserved" sign on a seat: it stays until the real guest arrives and takes the place.

### packed struct (__attribute__((packed)))
**Meaning:** A C struct told to have no padding between fields, so its bytes match a protocol frame or file layout. It can cause slow or faulting unaligned access on some processors, and it does not solve byte order differences.
**Usage:** "Pack the header struct, otherwise there are two extra bytes after the type field."
**Related:** padding (struct padding), memory alignment (unaligned access), endianness
**Plain:** Telling the compiler to store pieces of data right next to each other with no gaps, matching an agreed layout.
**Simple:** Filling a suitcase with no spaces between items: compact and exactly as listed, but some things are awkward to pull out.

### memory alignment (unaligned access)
**Meaning:** Processors prefer a value to sit at an address divisible by its size, such as a 4-byte word at a multiple of four. An unaligned access may be slower or raise a fault, depending on the core, the instruction and the memory region.
**Usage:** "Casting that byte pointer to uint32_t faults on the M0, copy it with memcpy."
**Related:** packed struct (__attribute__((packed))), padding (struct padding), HardFault
**Plain:** Chips like data to start at tidy positions in memory. Reading from an awkward position can be slow or crash the program.
**Simple:** A car parked across two bays: some lots merely frown, others tow it away.

### padding (struct padding)
**Meaning:** Unused bytes the compiler inserts between or after struct fields to keep each one aligned. It increases RAM use and can break layouts sent over a wire or stored in flash, and reordering fields often reduces it.
**Usage:** "Put the uint32_t first and the struct shrinks from 12 bytes to 8."
**Related:** memory alignment (unaligned access), packed struct (__attribute__((packed))), configuration struct (settings with version)
**Plain:** Hidden empty space added inside a group of values so each one starts at a convenient spot.
**Simple:** Egg cartons leave gaps so every egg sits properly, even though the box gets bigger than the eggs need.

### shadow register (register cache)
**Meaning:** A copy in RAM of a hardware register's value, kept by firmware when the register is write-only or slow to read, as on many external chips. Changes are made to the copy and then written out, and the two must stay in sync.
**Usage:** "The LED driver is write-only, so keep a shadow register and change single bits there."
**Related:** register, SPI, volatile, bit manipulation
**Plain:** The software keeps its own note of how a piece of hardware is set, because asking the hardware is slow or impossible.
**Simple:** A sticky note saying what you set the hidden heating timer to, since you can't read the dial from outside the cupboard.

### buffer overflow in firmware
**Meaning:** Writing past the end of an array, which on a microcontroller silently overwrites neighboring variables or stack data because there is often no memory protection. Symptoms can appear far from the cause, and bounds checks on all received lengths prevent it.
**Usage:** "A long serial command overran the buffer and changed the motor setpoint next to it."
**Related:** stack overflow, static analysis for firmware (cppcheck, PC-lint), HardFault, memory protection unit
**Plain:** More data is written than there is room for, and the extra spills into whatever is stored next door.
**Simple:** Writing a long name into a short box on a paper form, so the letters run over the birth date beside it.

### heap fragmentation (malloc failure)
**Meaning:** Free heap memory split into scattered small pieces after many allocations and releases of different sizes, so a larger request fails although enough bytes are free in total. Firmware avoids it with static allocation, fixed-size pools or allocating only at startup.
**Usage:** "Free heap shows 40 KB, but the largest block is 3 KB, so that TLS buffer will never fit."
**Related:** memory leak (slow device crash), static allocation, memory pool
**Plain:** The device has enough free memory in total, but only in small scraps, so a big piece can't be found.
**Simple:** A parking lot with many gaps, each too short for a bus, although together there would be plenty of room.

### memory leak (slow device crash)
**Meaning:** Memory that is allocated and never released. On a device that runs for weeks without restarting, even a few bytes per event eventually exhaust the heap and cause failures or a reset, so long-run tests track free memory.
**Usage:** "Free heap drops by 48 bytes on every reconnect, there's our leak."
**Related:** heap fragmentation (malloc failure), watchdog timer, logging over serial (ESP_LOG, log levels)
**Plain:** The program keeps borrowing memory and forgets to give it back, until after days or weeks nothing is left.
**Simple:** Taking a mug from the office cupboard for every coffee and never returning one: fine on Monday, no mugs by Friday.

### double buffering (ping-pong buffer)
**Meaning:** Using two buffers alternately: hardware such as DMA fills one while the firmware processes the other, then they swap. It allows continuous sampling or streaming, provided processing finishes before the next buffer is full.
**Usage:** "Process the half that just finished while DMA fills the other one."
**Related:** DMA circular mode, producer-consumer pattern, ring buffer
**Plain:** Two containers that trade places, so new data can keep arriving while the previous batch is being worked on.
**Simple:** Two baskets when picking apples: one is being filled while the other is carried off and emptied.

### UART receive interrupt (RX buffer)
**Meaning:** An interrupt raised when a serial byte arrives. The handler moves it into a software ring buffer before the next byte overwrites the small hardware register or FIFO, and the main code parses the buffer later.
**Usage:** "We're dropping characters at high baud rates, move the parsing out of the RX interrupt."
**Related:** UART, ring buffer, idle line detection, overrun error
**Plain:** Each time a character arrives over the serial wire, the chip pauses briefly to put it safely aside for later.
**Simple:** Someone drops letters through your door one by one, and you put each in a tray right away to read when you have time.

### idle line detection
**Meaning:** A UART feature that raises a flag or interrupt when the receive line stays quiet for about one frame after data. Combined with DMA, it marks the end of messages whose length is not known in advance.
**Usage:** "Use the idle line interrupt with DMA, then we don't care how long each packet is."
**Related:** UART, DMA circular mode, UART receive interrupt (RX buffer)
**Plain:** The chip notices that the sender has stopped talking and treats the pause as the end of the message.
**Simple:** On the phone, a short silence tells you the other person has finished their sentence and you can respond.

### DMA circular mode
**Meaning:** A DMA setting where the controller wraps to the start of the buffer after reaching the end and continues without being restarted. Half-transfer and full-transfer interrupts tell firmware which part is safe to process.
**Usage:** "Run the ADC with circular DMA and handle the half and full callbacks."
**Related:** DMA, double buffering (ping-pong buffer), ring buffer, idle line detection
**Plain:** The hardware keeps filling the same storage area round and round by itself. DMA, direct memory access, moves data without the processor doing it.
**Simple:** A sushi conveyor belt: plates keep coming around the same loop, and you must take yours before it is replaced.

### bootloader mode (download mode)
**Meaning:** A state in which the chip runs a loader that accepts new firmware over an interface such as UART or USB instead of starting the application. It is entered with boot pins, a button combination, a reset sequence or a software request.
**Usage:** "Hold BOOT while pressing reset to get the ESP32 into download mode."
**Related:** bootloader, option bytes (fuse bits), golden image (fallback firmware), reset circuit (reset button, EN pin)
**Plain:** A special mode where the device stops doing its job and waits to receive new software.
**Simple:** A shop closes its front door to customers and opens the back one for a delivery of new stock.

### partition table (flash layout)
**Meaning:** A map that divides a device's flash into areas for one or more application images, update status, settings and files. ESP32 firmware stores it in flash, and updates depend on it matching what the software expects.
**Usage:** "The app no longer fits in its slot, we need a new partition table before the next release."
**Related:** bootloader, non-volatile storage (NVS, Preferences), firmware size (flash usage report), over-the-air update
**Plain:** A floor plan of the device's storage that says which area holds the program, which holds settings and so on.
**Simple:** Dividers in a toolbox: screws, drill bits and tape each have a compartment, and the label on the lid lists them.

### non-volatile storage (NVS, Preferences)
**Meaning:** Keeping small values such as settings and counters in flash so they survive power loss. ESP-IDF's NVS library stores key-value pairs with wear leveling, and Arduino on ESP32 wraps it in the Preferences class.
**Usage:** "Store the Wi-Fi credentials in NVS, not in a global variable."
**Related:** flash wear, factory reset, configuration struct (settings with version), EEPROM
**Plain:** A small memory on the device that keeps its notes even when the power is off.
**Simple:** Your coffee machine still knows your preferred cup size after being unplugged for a week.

### SPIFFS
**Meaning:** SPI Flash File System, a small file system for serial NOR flash, long used on ESP boards to hold web pages and configuration files. It has no real directories, and LittleFS is generally preferred for new projects.
**Usage:** "Switch from SPIFFS to LittleFS before we add more files, it copes better with power cuts."
**Related:** LittleFS, partition table (flash layout), web server on a device
**Plain:** An older way to save files in the memory chip of a small board.
**Simple:** One big drawer with no folders: every paper goes in, and you find it only by its full label.

### configuration struct (settings with version)
**Meaning:** A single structure holding all saved settings, stored with a version number, length and checksum. After a firmware update, the version tells the code how to read or convert old data instead of misinterpreting it.
**Usage:** "You added a field, so bump the settings version and write a migration."
**Related:** checksum over settings (config CRC), non-volatile storage (NVS, Preferences), padding (struct padding)
**Plain:** All the device's settings kept in one labeled bundle, with a number saying which layout it uses.
**Simple:** A form with "edition 3" printed in the corner, so the clerk knows which box means what on an old copy.

### firmware version (git hash in build)
**Meaning:** An identifier built into the firmware that a device can report, often a release number plus the Git commit hash and a marker for uncommitted changes. It lets support and developers match a unit to its exact source code.
**Usage:** "Print the version string at boot, so the next bug report tells us which build it is."
**Related:** firmware CI (automated firmware build), command-line shell over UART (device console), release build vs debug build (firmware)
**Plain:** A label inside the device's software that says exactly which edition it is running.
**Simple:** The batch number on a medicine box lets the maker trace precisely what went into that pack.

### firmware size (flash usage report)
**Meaning:** How much flash and RAM a build needs, reported by the toolchain from the section sizes in the linked image. Code and constants use flash, while variables, stacks and heap use RAM, and updates may need room for a second image.
**Usage:** "The size report jumped by 20 KB, someone pulled in printf with float support."
**Related:** linker script, map file, partition table (flash layout), Kconfig (menuconfig)
**Plain:** A summary after building that shows how much of the chip's limited storage and working memory the program takes.
**Simple:** Weighing your suitcase before the airport, so you know whether it fits the limit and what to take out.

### release build vs debug build (firmware)
**Meaning:** A debug build keeps optimization low and adds assertions and verbose logs to ease stepping through code. A release build is optimized for size or speed and trimmed for shipping, and its different timing can expose hidden bugs, so it needs testing too.
**Usage:** "It only crashes in release, probably a missing volatile that the debug build hid."
**Related:** volatile, logging over serial (ESP_LOG, log levels), firmware size (flash usage report)
**Plain:** One version of the software is for finding mistakes, the other is the lean one that customers get.
**Simple:** A dress rehearsal with notes and pauses, versus the show itself. Problems can still appear when the pace changes.

### logging over serial (ESP_LOG, log levels)
**Meaning:** Printing text messages over a UART or USB serial port to show what firmware is doing. Levels such as error, warning, info and debug, as in ESP-IDF's ESP_LOG macros, let you filter the output. Printing takes time and can change timing.
**Usage:** "Set the Wi-Fi tag to debug level and send me the serial log."
**Related:** UART, command-line shell over UART (device console), release build vs debug build (firmware)
**Plain:** The device writes a running diary that you can read on a computer connected by cable.
**Simple:** A hiker who texts "passed the bridge, now at the hut", so you know where things went wrong if the messages stop.

### command-line shell over UART (device console)
**Meaning:** A small text interface in the firmware where you type commands over a serial link to read values, change settings or trigger actions on a running device. It helps bring-up and testing, and must be locked or removed in products.
**Usage:** "Type sensor read in the console to check the value without reflashing."
**Related:** UART, logging over serial (ESP_LOG, log levels), open UART console (exposed debug port)
**Plain:** A way to type instructions to the device and get answers back, through a cable.
**Simple:** Like chatting with the gadget: you ask "what's your temperature?" and it types back a number.

### unit test (host-based firmware test)
**Meaning:** A test of firmware logic, such as a parser or state machine, compiled and run on the development PC with hardware calls replaced by fakes. It is fast and easy to automate, but cannot reveal timing or electrical problems.
**Usage:** "Test the protocol parser on the host, we don't need a board to feed it bad frames."
**Related:** mock hardware (fake HAL), Unity test framework (Ceedling, CMock), hardware-in-the-loop (HIL)
**Plain:** Checking small pieces of the device's program on a normal computer, without the device itself.
**Simple:** Practicing a recipe's math, like doubling the quantities, on paper before you ever turn on the oven.

### Unity test framework (Ceedling, CMock)
**Meaning:** Unity is a small unit testing framework written in C that runs on PCs and microcontrollers. CMock generates mock functions from header files, and Ceedling ties both together with a build and test runner. It is unrelated to the Unity game engine.
**Usage:** "Ceedling generates the I2C mocks from the header, we only write the expectations."
**Related:** unit test (host-based firmware test), mock hardware (fake HAL), firmware CI (automated firmware build)
**Plain:** A set of free tools for automatically checking that pieces of C code for devices behave as expected.
**Simple:** A checklist robot: you write "2 plus 2 must give 4", and it ticks or flags every line after each change.

### hardware-in-the-loop (HIL)
**Meaning:** Testing the real device or controller while a test system simulates its sensors, loads and communication partners and checks the outputs. It allows repeatable automated tests, including fault cases that would be risky or hard to create physically.
**Usage:** "The HIL rig fakes an overheating battery every night and checks that the charger stops."
**Related:** unit test (host-based firmware test), firmware CI (automated firmware build), plausibility check (sensor range check)
**Plain:** The real electronics are tested while a computer plays the part of the world around them.
**Simple:** A pilot in a cockpit with fake windows: the controls are real, and the computer invents the storm.

### mock hardware (fake HAL)
**Meaning:** Replacement drivers that imitate peripherals, so application logic can run and be tested without the board. A fake can return chosen sensor values or simulate errors, and it is only as accurate as the behavior it was written to copy.
**Usage:** "Let the fake HAL return an I2C timeout and see whether the app recovers."
**Related:** unit test (host-based firmware test), vendor HAL (hardware abstraction layer, LL drivers), Unity test framework (Ceedling, CMock)
**Plain:** Pretend parts that stand in for real hardware during testing.
**Simple:** A training dummy in a first aid class: it isn't a person, but you can practice the emergency on it.

### firmware CI (automated firmware build)
**Meaning:** A continuous integration pipeline that builds firmware for every supported board on each change, runs host tests and static analysis and archives the binaries. A pinned toolchain version keeps results reproducible, and some teams also flash real hardware.
**Usage:** "CI caught that the change breaks the build for the older board variant."
**Related:** unit test (host-based firmware test), static analysis for firmware (cppcheck, PC-lint), hardware-in-the-loop (HIL), cross-compilation
**Plain:** A server automatically builds and checks the device's software every time someone changes it. CI means continuous integration.
**Simple:** A spot check at the end of an assembly line that looks at every single item, not just the ones someone remembers to inspect.

### coroutines and protothreads
**Meaning:** Cooperative functions that can pause at chosen points and resume later without each needing its own stack. Protothreads do this in plain C with macros, which saves RAM but means local variables do not keep their values across a pause.
**Usage:** "On this tiny chip an RTOS won't fit, write the blink and read routines as protothreads."
**Related:** yield (taskYIELD), multitasking (multithreading on an MCU), event-driven firmware
**Plain:** Routines that can stop partway, let others run and later carry on, using very little memory.
**Simple:** Several recipes cooked by one person, each paused at a marked step while something simmers.

### profiling firmware (GPIO toggle timing)
**Meaning:** Measuring how long code takes on the device. A common method is to set a spare pin high before a section and low after it, then read the pulse width and frequency on an oscilloscope or logic analyzer.
**Usage:** "Toggle a pin around the filter and see on the scope whether it fits in the sample period."
**Related:** DWT cycle counter, oscilloscope, logic analyzer, SEGGER SystemView (Tracealyzer)
**Plain:** Finding out how fast parts of the program are by having the chip send a signal when each part starts and ends.
**Simple:** A runner's helper raises a flag at the start and lowers it at the finish, and you time how long it was up.

### DWT cycle counter
**Meaning:** A counter in the Data Watchpoint and Trace unit of many Cortex-M processors that increments with every core clock cycle. Reading it before and after code gives very precise timing, though Cortex-M0 and M0+ do not have it.
**Usage:** "Enable DWT->CYCCNT and print how many cycles the checksum takes."
**Related:** profiling firmware (GPIO toggle timing), CPU core, SEGGER SystemView (Tracealyzer)
**Plain:** A built-in stopwatch that counts the individual heartbeats of the processor.
**Simple:** Counting your steps between two lampposts tells you the distance far more exactly than glancing at your watch.

### SEGGER SystemView (Tracealyzer)
**Meaning:** Two tools that record what an RTOS application does at run time and show it as a timeline: which task or interrupt ran when, for how long and what woke it. SystemView is from SEGGER and Tracealyzer is from Percepio.
**Usage:** "The SystemView trace shows the logging task holding off the control loop for 4 ms."
**Related:** task priority, context switch, period jitter (task timing variation), DWT cycle counter
**Plain:** Programs that draw a picture over time of which job the chip was working on at each moment.
**Simple:** A time sheet drawn as colored bars, showing who worked when and who kept everyone waiting.
