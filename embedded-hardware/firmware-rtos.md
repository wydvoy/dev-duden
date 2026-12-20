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
