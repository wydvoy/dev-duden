# Dynamic Analysis

Terms for observing a program while it runs: breakpoints, tracing, stepping, API monitoring, sandboxing, taint analysis and coverage.

### breakpoint
**Meaning:** A point in a program where execution halts so a debugger can inspect state.
**Usage:** "I set a breakpoint on the entry of the validation routine and dumped the argument buffer."
**Related:** software breakpoint, hardware breakpoint, watchpoint, step
**Plain:** A spot in a program where running stops so a debugger can look at its current state.
**Simple:** Pausing a cooking video at the exact step where the sauce goes in to check the ingredients.

### software breakpoint
**Meaning:** A breakpoint implemented by replacing the target instruction byte with a trap instruction.
**Usage:** "Software breakpoints show up in memory as `CC`, so integrity checks can catch them."
**Related:** breakpoint, trap, patching, anti-debug
**Plain:** A breakpoint made by swapping an instruction byte in the program for a special stop instruction. Because the code changes, the program could notice.
**Simple:** Replacing a page in a book with a page saying STOP; anyone counting pages notices.

### hardware breakpoint
**Meaning:** A breakpoint implemented by the CPU's debug registers on an address or access type, without modifying code.
**Usage:** "The check sum matched because I used a hardware breakpoint instead of a software one."
**Related:** breakpoint, debug register, watchpoint, anti-debug
**Plain:** A breakpoint set inside the processor's own debugging slots, watching an address or kind of access, without changing the program's code.
**Simple:** A motion sensor by the door stops the game when someone passes, without touching the door.

### memory breakpoint
**Meaning:** A breakpoint that triggers when an address range is read, written or executed.
**Usage:** "A memory breakpoint on the page caught the write to the license flag."
**Related:** hardware breakpoint, watchpoint, page guard, access breakpoint
**Plain:** A breakpoint that triggers when a chosen range of memory is read, written or run.
**Simple:** An alarm on a drawer that rings the moment anyone opens it or puts something in.

### watchpoint
**Meaning:** A breakpoint that fires when a value or memory location is accessed, usually on write.
**Usage:** "A watchpoint on the counter showed exactly which thread incremented it."
**Related:** hardware breakpoint, access breakpoint, memory breakpoint
**Plain:** A breakpoint that stops the program when a certain value or memory location is used, usually when it is changed.
**Simple:** A tripwire on your cookie jar that rings whenever someone changes how many cookies are inside.

### single-stepping
**Meaning:** Executing one instruction or line at a time under debugger control.
**Usage:** "Single-stepping through the decryption loop made the key schedule obvious."
**Related:** trap flag, stepping, breakpoint, trace
**Plain:** Running a program one instruction or line at a time under a debugger's control.
**Simple:** Watching a dance video frame by frame to learn each move.

### step over
**Meaning:** Stepping to the next line while letting a called function run to completion.
**Usage:** "Step over the sleep call, otherwise you are sitting here for a minute."
**Related:** step into, stepping, call, debugger
**Plain:** Moving to the next line while letting any function called on this line run all the way through.
**Simple:** Skipping past a song's long guitar solo straight to the next verse.

### step into
**Meaning:** Stepping into the next call, so execution stops at the first instruction of the callee.
**Usage:** "Step into the comparison helper to see which byte differs."
**Related:** step over, step out, stepping
**Plain:** Following the next function call inside, stopping at its very first instruction.
**Simple:** Opening a nested folder to look at the first file inside instead of skipping past it.

### step out
**Meaning:** Running until the current function returns, stopping back in its caller.
**Usage:** "Step out and check the return value in EAX."
**Related:** step into, return value, stepping
**Plain:** Letting the current function run until it finishes, then stopping back where it was called from.
**Simple:** Finishing a side quest quickly, then landing back where the main story left off.

### trap flag (TF)
**Meaning:** A CPU flag that causes a single-step exception after each instruction, used for tracing.
**Usage:** "Debuggers trace by setting the trap flag in the saved flags word."
**Related:** single-stepping, exception, tracing, anti-debug
**Plain:** A processor setting that triggers a pause after every single instruction, which debuggers use to trace a program step by step.
**Simple:** A toy train switch that stops the train after every single track piece.

### tracing
**Meaning:** Recording the sequence of executed code, calls, or API events during a run.
**Usage:** "The API trace showed the program opening a device before it ever touched the license file."
**Related:** execution trace, API monitoring, logging, coverage
**Plain:** Recording the order of code, function calls or system events that happen while a program runs.
**Simple:** A fitness tracker logs every street you walk on, in order, during your run.

### execution trace
**Meaning:** A chronological log of instructions, blocks or events produced by a run.
**Usage:** "The execution trace is five million blocks; we filtered it to the code after startup."
**Related:** tracing, coverage, breakpoint, logging
**Plain:** A time-ordered log of the instructions, code chunks or events from one run of a program.
**Simple:** A diary of every move in a chess game, written in order as they happen.

### trace log
**Meaning:** The saved record of a tracing session used for offline analysis.
**Usage:** "The trace log pinpoints the exact call where the argument turns negative."
**Related:** tracing, execution trace, logging
**Plain:** The saved record of a tracing session, kept for studying later.
**Simple:** Saving your run's route map so you can look it over after you're home.

### API monitoring (API monitor)
**Meaning:** Observing calls made to operating-system or library functions, including arguments and return values.
**Usage:** "API monitoring shows the registration key is passed to the network layer, not stored locally."
**Related:** API hook, tracing, argument capture, WinAPI
**Plain:** Watching the calls a program makes to the operating system or libraries, including what it sends in and what comes back.
**Simple:** Reading a receipt list: what each order asked for and what the store handed back.

### API hook
**Meaning:** An interception of an API call so a tool can log or alter its behavior.
**Usage:** "An API hook on the file open routine revealed the hidden directory."
**Related:** API monitoring, IAT hook, hooking
**Plain:** Intercepting a call to a system or library function so a tool can log it or change what it does.
**Simple:** A receptionist intercepts each call, writes down who's calling, then passes it along.

### argument capture
**Meaning:** Recording the arguments a function receives, typically at entry to a call.
**Usage:** "Argument capture on the `DeviceIoControl` call gave us the ioctl code and buffer layout."
**Related:** API monitoring, breakpoint, logging, lua script
**Plain:** Recording the values a function receives, usually at the moment it is called.
**Simple:** A cashier notes every item placed on the counter right as the customer hands them over.

### sandbox detonation
**Meaning:** Running a sample inside an isolated environment to observe its behavior safely.
**Usage:** "Sandbox detonation produced a process tree and a set of dropped files."
**Related:** sandbox, behavioral analysis, isolation, monitoring
**Plain:** Running a suspicious program inside a sealed-off environment to watch what it does without risking real systems.
**Simple:** Popping a mystery balloon inside a sealed box to see what spills out.

### sandbox
**Meaning:** A controlled, isolated environment where untrusted code runs while its actions are recorded.
**Usage:** "The sandbox reports network beacons at a one-minute interval."
**Related:** sandbox detonation, isolation, virtual machine, emulation
**Plain:** A controlled, closed-off environment where untrusted code runs while everything it does is recorded.
**Simple:** A suspicious toy is locked in a glass box where it can't touch anything, while you write down every move it makes.

### behavioral analysis
**Meaning:** Classifying a program from what it does at run time rather than from its code.
**Usage:** "Behavioral analysis alone calls it a dropper: it writes one file and starts a process."
**Related:** sandbox detonation, API monitoring, trace, heuristic
**Plain:** Judging what kind of program something is by watching what it does while running, rather than by reading its code.
**Simple:** You guess the new dog is a herder because it keeps rounding up the kids.

### taint analysis
**Meaning:** Tracking which data is derived from an untrusted source to find where it influences control flow or output.
**Usage:** "Taint analysis marked the password buffer as tainted and followed it into the comparison."
**Related:** data flow, dynamic taint, propagation, symbolic execution
**Plain:** Marking data that came from an untrusted source and tracking where it goes, to see where it affects decisions or output.
**Simple:** A drop of dye in one water bottle shows which cups end up with that water.

### dynamic taint analysis
**Meaning:** Performing taint tracking at run time, marking inputs and observing their propagation through instructions.
**Usage:** "Dynamic taint analysis flagged the key as derived from the input file, not from code."
**Related:** taint analysis, VEX IR, instrumentation, data flow
**Plain:** Doing taint tracking while the program actually runs, marking inputs and watching how they spread instruction by instruction.
**Simple:** Dye one glass of water and watch live as it flows through every pipe in the house.

### code coverage
**Meaning:** The measure of which basic blocks, functions or lines executed during a run.
**Usage:** "Coverage stopped at 60 percent because the rest of the code sits behind a hardware check."
**Related:** edge coverage, block coverage, fuzzing, tracing
**Plain:** A measure of which parts of a program, like functions or lines, actually ran during a run.
**Simple:** A map of a museum where visited rooms are colored in and skipped rooms stay blank.

### edge coverage
**Meaning:** A coverage measure recording which control-flow edges were traversed, used heavily by fuzzers.
**Usage:** "Edge coverage found a new path when the second byte was set to zero."
**Related:** code coverage, fuzzing, coverage map, feedback
**Plain:** A coverage measure that records which jumps between pieces of code happened, not just which pieces ran. Fuzzers (tools that feed random inputs) rely on it.
**Simple:** Marking which hallways you walked through between rooms, not just which rooms you visited.

### coverage map
**Meaning:** A shared-memory structure where an instrumented program records which coverage slots were hit.
**Usage:** "The fuzzer reads the coverage map after each run to decide whether the input is interesting."
**Related:** edge coverage, fuzzing, instrumentation, shared memory
**Plain:** A shared memory area where a program records which spots it reached, so another tool can read it.
**Simple:** A punch card that gets a hole for every station you visit, read later by the guide.

### instrumentation
**Meaning:** Adding code or hooks to a program so its execution can be observed or measured.
**Usage:** "Binary instrumentation gave us call counts for every function without a rebuild."
**Related:** DBI, hooking, coverage, Frida
**Plain:** Adding extra code or hooks to a program so its running can be watched or measured.
**Simple:** Fitting a bike with a speed sensor so every ride records how fast you went.

### dynamic binary instrumentation (DBI)
**Meaning:** Running a program under a tool that inserts analysis code into it on the fly.
**Usage:** "Dynamic binary instrumentation let us log every memory access of the shipped binary."
**Related:** instrumentation, taint analysis, emulation, Pintool
**Plain:** Running a program under a tool that adds analysis code to it while it runs, without rebuilding it.
**Simple:** Clipping a step counter onto a runner mid-race instead of making new shoes.

### emulation
**Meaning:** Running code inside a software CPU that models instructions, memory and sometimes the OS.
**Usage:** "Emulation from the entry of the unpacked region revealed the decrypted second stage."
**Related:** emulator, symbolic execution, unicorn engine, tracing
**Plain:** Running code on a pretend processor built in software, which copies how instructions, memory and sometimes the operating system behave.
**Simple:** Playing an old console game on your laptop with an app that pretends to be the console.

### symbolic execution
**Meaning:** Executing a program with symbolic inputs, collecting path constraints that can be solved to reach a target.
**Usage:** "Symbolic execution solved the six-byte key in seconds once we stripped the checksum branch."
**Related:** constraint solving, path exploration, SMT solver, taint
**Plain:** Running a program with placeholder inputs instead of real ones, collecting the conditions each path needs. A solver can then find inputs that reach a chosen spot.
**Simple:** A maze where you write down every turn rule to reach the treasure, then figure out which starting choices work.

### concolic execution
**Meaning:** A mix of concrete execution and symbolic tracking that follows one real path while collecting constraints.
**Usage:** "Concolic execution walked the license check and printed the exact input that passes it."
**Related:** symbolic execution, path constraint, SMT solver
**Plain:** Running one real path with actual inputs while also tracking the conditions symbolically, mixing concrete and symbolic execution.
**Simple:** You walk one route through a maze for real while noting each turn rule, then try a different turn next time.

### path constraint
**Meaning:** The accumulated conditions a path requires of the input to be taken.
**Usage:** "The path constraint on the last branch was just `input[0] == 'A'`."
**Related:** symbolic execution, concolic execution, solver
**Plain:** The combined conditions an input must meet for the program to follow a certain path.
**Simple:** To reach the castle in a game, you need the red key and more than three hearts.

### SMT solver
**Meaning:** A tool that decides satisfiability of constraints and produces a value satisfying them.
**Usage:** "The SMT solver returned a string that bypasses the whole check in one shot."
**Related:** constraint solving, symbolic execution, path constraint
**Plain:** A tool that checks whether a set of conditions can all be true together and, if so, gives values that satisfy them.
**Simple:** A puzzle helper that finds a number bigger than five, smaller than eight, and even: six.

### time-travel tracing
**Meaning:** Recording execution so a debugger can step backwards through the history of a run.
**Usage:** "Time-travel tracing let me go back one step and see the register that was clobbered."
**Related:** record and replay, reverse debugging, trace
**Plain:** Recording a program's run so a debugger can step backward through its history.
**Simple:** Rewinding a security video to see who moved the vase just before it fell.

### snapshot debugging
**Meaning:** Capturing a full process state so the run can be resumed, replayed or shared later.
**Usage:** "I took a snapshot right before the decryption so the next session can start there."
**Related:** core dump, crash dump, state capture, debugger
**Plain:** Saving the full state of a running program so the run can be resumed, replayed or shared later.
**Simple:** Saving your game right before the boss so you or a friend can load it there.

### crash dump
**Meaning:** A saved copy of process memory and registers from a crashed execution, analyzable offline.
**Usage:** "The crash dump points at an out-of-bounds read in the image loader."
**Related:** dump, memory snapshot, postmortem, symbolication
**Plain:** A saved copy of a crashed program's memory and processor state, which can be studied later.
**Simple:** A black box from a crashed plane, read later to learn what happened.

### memory snapshot
**Meaning:** A copy of a process's address space taken at a point in time for comparison or analysis.
**Usage:** "Comparing two memory snapshots located the decrypted configuration buffer."
**Related:** dump, snapshot debugging, diff, memory
**Plain:** A copy of a program's memory at one moment, saved for comparing or studying.
**Simple:** A photo of your messy room at noon, kept to compare with later.

### memory diff
**Meaning:** Comparing two snapshots or regions to find values that changed between states.
**Usage:** "The memory diff between before and after the click exposed the toggled flag."
**Related:** memory snapshot, heap scan, watchpoint, checksum
**Plain:** Comparing two snapshots or pieces of memory to find which values changed between them.
**Simple:** Spot-the-difference: two photos side by side reveal the lamp was switched on.

### heap scan
**Meaning:** Searching the process heap or memory for values, pointers or patterns.
**Usage:** "A heap scan for the known prefix found the session object."
**Related:** pattern scan, memory diff, heap, pointer scan
**Plain:** Searching a program's memory for particular values, addresses or patterns.
**Simple:** Digging through a toy bin looking for any piece with a red sticker.

### pointer scan
**Meaning:** Searching memory for pointer chains that reliably lead to a known address across runs.
**Usage:** "A pointer scan gave us a stable path to the health value."
**Related:** pointer chain, heap scan, memory, cheat
**Plain:** Searching memory for chains of addresses that reliably lead to the same target value every time the program runs.
**Simple:** Finding directions that always lead to your friend's seat, even when the theater rearranges rows each show.

### pointer chain
**Meaning:** A sequence of pointer dereferences with fixed offsets that leads from a base address to a target.
**Usage:** "The pointer chain starts at the module base plus 0x10F4 and ends at the player struct."
**Related:** pointer scan, offset, structure recovery, memory
**Plain:** A series of steps that each follow a stored address plus a fixed offset, starting from a base address and ending at a target.
**Simple:** A treasure hunt: the first clue says go three steps, which points to the next clue, until the prize.

### register dump
**Meaning:** The state of CPU registers shown at a breakpoint or stored in a dump.
**Usage:** "The register dump shows RAX holding the argument we expected from the caller."
**Related:** context, breakpoint, state, debugging
**Plain:** The values in the processor's small built-in storage slots (registers), shown at a pause point or saved in a crash record.
**Simple:** A snapshot of a calculator's display and memory buttons the moment you paused it.

### call stack
**Meaning:** The chain of active calls at a point in time, recovered from the stack.
**Usage:** "The call stack shows the routine was reached from a background worker thread."
**Related:** stack unwinding, trace, breakpoint, frame
**Plain:** The list of functions running at one moment, each called by the one before it. Analysts rebuild it from the program's memory to see how it reached a point.
**Simple:** Mom asked Dad, Dad asked you, and you asked your sister to fetch milk. Your sister knows exactly who started it.

### backtrace
**Meaning:** A walk of the call stack from the innermost frame outwards, usually with symbol names.
**Usage:** "The backtrace ended at a JIT buffer with no symbols."
**Related:** call stack, stack unwinding, symbolication
**Plain:** A list made by walking the call stack (the chain of functions currently running) from the newest call back toward the first, usually showing each function's name.
**Simple:** A game crashes, and the report says: crashed in jump, called by move, called by the main menu.

### error injection
**Meaning:** Deliberately making a call or operation fail to observe how the program handles it.
**Usage:** "Error injection on the disk write showed the program never checks the return code."
**Related:** fault injection, API hook, robustness, testing
**Plain:** Someone deliberately makes a step, such as saving a file, fail. Then they watch how the program reacts to that failure.
**Simple:** You pull the printer's paper tray mid-job to see whether the app warns you or pretends it printed.

### fault injection
**Meaning:** Introducing faults at the register, memory or I/O level during execution to test behavior.
**Usage:** "Fault injection in the timer interrupt made the checksum routine take the fallback branch."
**Related:** error injection, anti-analysis, timing check, emulation
**Plain:** Faults are introduced while a program runs, by corrupting the processor's working values, memory, or input and output, to see how the program behaves.
**Simple:** While a calculator app runs, you secretly flip one stored digit and watch whether it notices the wrong answer.

### hook logging
**Meaning:** Recording every invocation of a hooked function with its arguments and result.
**Usage:** "Hook logging on the crypto API dumped the plaintext before encryption."
**Related:** hooking, API monitoring, argument capture, trace
**Plain:** A watched function (one intercepted with a hook) has every call recorded, including what was passed in and what came back.
**Simple:** A doorbell camera notes every visitor: who rang, what they handed over, and what they took away.

### trace filtering
**Meaning:** Narrowing a recorded run to the events or address range that matter.
**Usage:** "Trace filtering to our module's address range cut the log from 800k to 200 lines."
**Related:** tracing, execution trace, logging
**Plain:** A recording of a program's run is narrowed down to only the events or memory areas that matter, so the rest is left out.
**Simple:** From a whole day of security video, you keep only the clips showing the front door.

### watch list
**Meaning:** A set of addresses or values a debugger or monitor continuously checks for changes.
**Usage:** "I added all three candidate addresses to the watch list and waited for the update tick."
**Related:** watchpoint, memory diff, monitoring
**Plain:** A set of memory locations or values that a debugger (a tool for inspecting running programs) keeps checking, showing whenever one changes.
**Simple:** You pin gold, health and score on screen and see each one the moment it changes.

### replay
**Meaning:** Re-running a recorded session or input against the binary to reproduce a behavior.
**Usage:** "The replay hits the same crash every time after 2.4 seconds of audio."
**Related:** record and replay, determinism, input replay, crash
**Plain:** A saved session or input is fed to the program again to make the same behavior happen once more.
**Simple:** You play the same saved sound clip into a music app again, and it freezes at the same spot.

### record and replay
**Meaning:** Capturing execution events so the run can be reproduced exactly later.
**Usage:** "Record and replay made a race condition debuggable."
**Related:** time-travel tracing, determinism, trace
**Plain:** Events are captured while a program runs, so the exact same run can be reproduced later, step for step.
**Simple:** A racing game saves every turn and button press, so the ghost car repeats your lap exactly.

### live patching during debugging
**Meaning:** Changing code or data inside the running process from the debugger to test a hypothesis.
**Usage:** "I flipped the jump condition live and confirmed the next path was the success path."
**Related:** breakpoint, patch, single-stepping, state
**Plain:** While a program is running under a debugger, someone changes its code or data in place to test a guess about how it works.
**Simple:** Mid-game, you switch a door from locked to open to check whether the next room holds the treasure.

### attach
**Meaning:** Connecting a debugger to an already running process instead of launching it fresh.
**Usage:** "Attaching to the process after startup avoids the anti-debug check on the entry point."
**Related:** launch, debugger, process
**Plain:** A debugger (a tool for inspecting a program) connects to a program that is already running, instead of starting it fresh.
**Simple:** Instead of restarting a movie, you join a friend's stream already halfway through.

### detach
**Meaning:** Disconnecting the debugger from the process while letting it continue running.
**Usage:** "Detach before closing the debugger or the process dies with it."
**Related:** attach, debugger, process
**Plain:** The debugger disconnects from a program but leaves the program running on its own.
**Simple:** You stop watching a friend's game stream, and they keep playing without you.

### thread enumeration
**Meaning:** Listing the threads of a process with their stacks and states for debugging.
**Usage:** "Thread enumeration found a hidden thread polling the clipboard."
**Related:** call stack, debugger, trace, process
**Plain:** Listing all the threads (separate lines of work running at once) inside a program, with what each is doing and its current state.
**Simple:** A manager walks the kitchen, listing every cook, the dish each is making, and who is waiting.

### race condition
**Meaning:** A bug where the outcome depends on the timing or interleaving of concurrent operations.
**Usage:** "The race condition only appears on one core; a debugger break makes it disappear."
**Related:** timing, thread enumeration, determinism, exception
**Plain:** A bug where the result depends on which of two things happening at the same time finishes first. Different timing gives a different outcome.
**Simple:** Two people buy the last concert ticket at the same instant, and both get a confirmation.

### exception breakpoint
**Meaning:** A debugger setting that halts on a specific CPU or language exception before it is handled.
**Usage:** "An exception breakpoint caught the access violation at the first bad instruction."
**Related:** exception, breakpoint, fault, context
**Plain:** A debugger setting that pauses the program the moment a specific error is raised, before the program gets a chance to handle it.
**Simple:** A referee freezes the match the instant a foul happens, before any player can react.

### conditional breakpoint
**Meaning:** A breakpoint that only triggers when an extra expression, such as a register comparison, is true.
**Usage:** "A conditional breakpoint on `rdx == 0x41414141` stopped on the right iteration."
**Related:** breakpoint, expression, hardware breakpoint, logging
**Plain:** A pause point in a debugger that only stops the program when an extra condition is true, such as a value equaling a certain number.
**Simple:** A photo booth only snaps a picture when the person wears a red hat.

### logging breakpoint
**Meaning:** A breakpoint that records a line and continues automatically without stopping.
**Usage:** "I set a logging breakpoint at the loop head to count iterations without pausing."
**Related:** breakpoint, trace, logging, conditional breakpoint
**Plain:** A marker in a debugger that writes a line to a log each time the program reaches it, then lets the program continue without pausing.
**Simple:** A turnstile clicks its counter each time someone walks through, but never stops anyone.

### context
**Meaning:** The complete register and state snapshot a debugger holds for a stopped thread.
**Usage:** "Restore the context before running the next experiment."
**Related:** register dump, breakpoint, state, thread
**Plain:** The full snapshot of a paused thread's state that a debugger holds, including every value in the processor's working slots (registers).
**Simple:** Pausing a board game, you photograph the whole table so every piece can go back exactly.

### run-time configuration
**Meaning:** Settings a program reads at startup that can be altered to change its behavior without rebuilding.
**Usage:** "The run-time configuration file switches on the developer console."
**Related:** config file, flag, environment, launch
**Plain:** Settings a program reads when it starts. Changing them alters how it behaves without rebuilding the program.
**Simple:** You flip one line in a game's settings file, and the next launch shows a hidden menu.

### environment variable (env var)
**Meaning:** A name-value pair in the process environment that programs read for configuration.
**Usage:** "Setting the debug environment variable turned on verbose logging."
**Related:** config, launch, injection, process
**Plain:** A name paired with a value, kept in the surroundings a program starts in. The program reads it to pick its settings.
**Simple:** A note on the fridge says "quiet mode", and everyone entering the kitchen reads it and whispers.

### launch
**Meaning:** Starting a program under a debugger, tool or monitor from the beginning.
**Usage:** "Launch suspended so the first instruction can be examined before any code runs."
**Related:** attach, breakpoint, entry point, process
**Plain:** Starting a program from its very beginning under a debugger, tool or monitor, so it is watched from the first step.
**Simple:** You press record before the runner starts, catching the race from the very first step.

### process injection
**Meaning:** Placing code or a thread into another process so it runs with that process's privileges and memory.
**Usage:** "The injector runs the payload after the target's loader has resolved imports."
**Related:** DLL injection, shellcode, thread, hooking
**Plain:** Code is placed into another running program so it runs as part of that program, with the same permissions and memory.
**Simple:** A stranger slips into the staff line wearing a borrowed badge, and every door opens for them like for staff.

### inline patching during analysis
**Meaning:** Modifying code bytes in the debugger to force a branch or skip a check for testing.
**Usage:** "I patched the branch to always be taken and confirmed the flag is written correctly."
**Related:** patch, breakpoint, condition, dynamic analysis
**Plain:** Changing a few bytes of a program's code inside a debugger to force a decision one way or skip a check, just for testing.
**Simple:** To test a maze, you tape one gate open for a moment and see where the path leads.

### trace of system calls (syscall trace)
**Meaning:** A log of kernel calls a process made, with arguments and timestamps.
**Usage:** "The syscall trace shows the process maps a new region just before it jumps to it."
**Related:** syscall, strace, API monitoring, tracing
**Plain:** A log of every request a program made to the operating system's core (the kernel), with the details passed and the time of each.
**Simple:** A hotel desk logs every guest request in order: extra towels, a taxi, late checkout, and when each came.

### strace
**Meaning:** A tool that traces system calls and signals issued by a Linux process.
**Usage:** "strace showed the config file was opened twice before the failure."
**Related:** syscall trace, ltrace, tracing, Linux
**Plain:** A Linux tool that shows every request a program makes to the operating system, and the signals (notifications) the program receives.
**Simple:** A receptionist's notebook shows a guest asked for the same room key twice before getting locked out.

### ltrace
**Meaning:** A tool that traces library calls made by a Linux process.
**Usage:** "ltrace showed the comparison returning false on the very first byte."
**Related:** strace, API monitoring, tracing, Linux
**Plain:** A Linux tool that lists every call a program makes into shared libraries (ready-made code it borrows), with what was passed.
**Simple:** A librarian notes every book a student borrows and which page they asked about.

### ltrace breakpoint
**Meaning:** An entry point set on a library function to observe calls into that library.
**Usage:** "The library breakpoint nailed the first call that passes the wrong length."
**Related:** breakpoint, API monitoring, ltrace
**Plain:** A stopping point placed at the start of a library function so each call into that library can be observed.
**Simple:** A camera at the library shelf snaps everyone who reaches for that one book.

### time-based analysis
**Meaning:** Deriving information from execution duration, such as timing leaks or sleeps between checks.
**Usage:** "Time-based analysis shows the failure path adds 40 ms, which reveals an extra check."
**Related:** timing check, side channel, tracing, measurement
**Plain:** Learning about a program by measuring how long its steps take, such as noticing a wrong input takes longer because an extra check runs.
**Simple:** A clerk takes longer with some customers, so you guess they get an extra ID check.

### side-channel observation
**Meaning:** Extracting information from indirect effects of execution such as timing, cache, or resource use.
**Usage:** "Side-channel observation on the comparison reveals the correct key byte by byte."
**Related:** timing, taint analysis, measurement, oracle
**Plain:** Learning hidden information from indirect clues a running program leaves, such as how long it takes, what it leaves in fast memory, or how much power it uses.
**Simple:** By hearing how long a safe's dial clicks on each number, someone guesses the code without seeing it.

### memory access logging
**Meaning:** Recording every read and write of memory during a run for later analysis.
**Usage:** "Memory access logging found the write that clears the trial flag."
**Related:** instrumentation, watchpoint, VEX IR, trace
**Plain:** Recording every read from and write to memory while a program runs, so the full history can be studied afterward.
**Simple:** A shared notebook logs everyone who read or erased a line, so you find who wiped the note.

### value recording
**Meaning:** Tracking changes to a specific value over the course of a run.
**Usage:** "Value recording showed the checksum drifting by one every time the counter rolled over."
**Related:** watchpoint, memory diff, tracing
**Plain:** Following one specific value through a program's run and noting each time it changes.
**Simple:** You write down your phone's battery percentage every time it changes during a trip.

### debugger script
**Meaning:** A script written for a debugger to automate breakpoints, dumping and analysis.
**Usage:** "A debugger script renamed the functions and dumped the decrypted buffer at the end."
**Related:** automation, breakpoint, plugin, hooking
**Plain:** A small program written for a debugger that automatically sets stopping points, saves memory contents and runs analysis steps.
**Simple:** Instead of pressing pause and screenshot by hand, a macro does both at every level of a game.

### automation
**Meaning:** Driving analysis steps by script instead of by hand, for repeatability and scale.
**Usage:** "Automation triaged fifty samples by running the same breakpoint and dump sequence."
**Related:** debugger script, fuzzing, batch analysis, plugin
**Plain:** Running analysis steps with a script instead of by hand, so they repeat the same way each time and can cover many files.
**Simple:** A dishwasher cleans every plate the same way, instead of you scrubbing each one.

### batch analysis
**Meaning:** Running the same automated analysis over many samples and collecting the results.
**Usage:** "Batch analysis flagged the five samples that open the same virtual device."
**Related:** automation, triage, sandbox, clustering
**Plain:** The same automated analysis is run over many samples, and the results are gathered together for comparison.
**Simple:** A teacher feeds fifty quizzes through a grading machine and gets one sheet of scores.

### triage
**Meaning:** A quick first-pass assessment of a sample or binary to decide how deep to go.
**Usage:** "Triage gave us the compiler, the packer and the number of imported crypto functions in one minute."
**Related:** first look, batch analysis, sandbox detonation, identification
**Plain:** A quick first look at an unknown program to decide how much deeper study it deserves.
**Simple:** At the emergency room, a nurse glances at each patient to decide who sees the doctor first.

### VM introspection
**Meaning:** Reading the memory and state of a virtual machine from outside the guest, for analysis.
**Usage:** "VM introspection bypassed the fact that the sample refuses to run inside a debugger."
**Related:** virtual machine, snapshot, monitoring, anti-VM
**Plain:** Reading the memory and state of a virtual machine (a computer simulated in software) from outside it, instead of running tools inside it.
**Simple:** You watch a hamster through the glass of its cage instead of climbing in with it.

### dump analysis
**Meaning:** Studying a memory or process dump to recover structures, code or configuration.
**Usage:** "Dump analysis recovered the decrypted strings from the heap of the running process."
**Related:** dump, memory snapshot, string recovery, postmortem
**Plain:** Studying a saved copy of a program's memory (a dump) to recover its data, code or settings.
**Simple:** You photograph a messy desk, then study the photo later to find the notes left lying around.

### event logging
**Meaning:** Capturing ordered events from a program, system or emulator for later review.
**Usage:** "Event logging from the emulator counted the reads of the serial port."
**Related:** tracing, logging, trace
**Plain:** Capturing events from a program, system or emulator in the order they happen, so they can be reviewed later.
**Simple:** A flight recorder notes every switch the pilot flips, in order, for review after landing.

### tracing with a filter
**Meaning:** Running a trace restricted to chosen addresses, ranges or event types to keep the log usable.
**Usage:** "Tracing with a filter on the module's range left only 300 relevant events."
**Related:** trace filtering, tracing, instrumentation
**Plain:** Recording a program's run only for chosen memory areas or event types, so the log stays short enough to read.
**Simple:** A camera records only when someone opens the fridge, not the whole kitchen all day.

### Cheat Engine
**Meaning:** A free Windows memory scanner and debugger that finds and changes values in a running process's memory by repeated scans, with pointer scanning, code-access tracking and scripting. Used for game modding and learning dynamic analysis.
**Usage:** "Scan for the health value in Cheat Engine, then find what writes to that address."
**Related:** pointer scan, memory breakpoint, heap scan, game hacking
**Plain:** A free tool that searches a running program's memory for numbers, like a game's score, and lets you change them.
**Simple:** Like finding which drawer holds your score by watching which one changes after each point.

### ptrace
**Meaning:** The Unix and Linux system call that lets one process attach to and control another: read and write its memory and registers, single-step it and intercept signals and system calls. Debuggers like GDB and tools like strace are built on it.
**Usage:** "The binary calls ptrace on itself at startup, so a second debugger can't attach."
**Related:** debugger, strace, system call, anti-debugging
**Plain:** A built-in Linux feature that lets one program pause, inspect and control another running program, which is how debuggers work.
**Simple:** Like a coach who can pause a player mid-game, check their pockets and tell them their next move.

### angr
**Meaning:** An open-source Python framework for binary analysis that lifts machine code to an intermediate representation and supports control-flow graph recovery, symbolic execution and constraint solving. It is widely used to find inputs that reach a target path.
**Usage:** "I let angr solve for the serial that reaches the 'success' branch instead of reversing the check by hand."
**Related:** symbolic execution, control-flow graph, intermediate representation (IR), SMT solver
**Plain:** A free Python toolkit that studies compiled programs and can work out which inputs make the program take a particular path.
**Simple:** Like working backwards through a maze from the exit to find which turns you must take at the start.

### break on entry (initial breakpoint, entry breakpoint)
**Meaning:** A debugger setting that pauses a newly started program at its entry point, or earlier at the loader's initial system breakpoint, so the analyst gains control before the main code runs. TLS callbacks run before the entry point, so they need their own breakpoint.
**Usage:** "Break on entry isn't enough here; the TLS callback runs first, so enable the TLS callback breakpoint too."
**Related:** entry point, breakpoint, TLS callbacks (thread-local storage callbacks), anti-debugging
**Plain:** A debugger option that freezes a program right as it starts, before its main code runs, so you can watch every step from the beginning.
**Simple:** Like pausing a film on the very first frame so you don't miss anything in the opening scene.

### DynamoRIO
**Meaning:** An open-source dynamic binary instrumentation framework that runs a program through a code cache, letting tools observe and rewrite each instruction as it executes. It powers memory checkers, profilers and coverage collectors such as drcov.
**Usage:** "Grab drcov coverage with DynamoRIO and load it into the disassembler to see which functions the input hit."
**Related:** dynamic binary instrumentation (DBI), code coverage, Intel Pin, Frida
**Plain:** A free tool that runs another program while watching or changing each instruction as it happens, used to measure which code ran or to find bugs.
**Simple:** Like a referee walking beside every player during a match, noting each move as it happens.

### FakeNet-NG / INetSim (network simulation for malware)
**Meaning:** Tools that impersonate network services such as DNS, HTTP, SMTP and TLS inside an isolated lab, so a malware sample believes it is online and reveals its command-and-control traffic without reaching the real internet.
**Usage:** "Run the sample with FakeNet-NG up so we capture the C2 domain it resolves without letting it phone home."
**Related:** sandbox (malware sandbox), command and control (C2), dynamic analysis, DNS sinkhole
**Plain:** Programs that pretend to be the internet inside a sealed test computer, so harmful software shows who it tries to contact without actually reaching anyone.
**Simple:** Like a stage set of a bank, so a suspected robber reveals their plan without touching real money.

### game hacking
**Meaning:** Reverse engineering and modifying games at runtime or on disk, typically by scanning and editing memory, hooking functions, patching code and reading game structures, to build cheats, trainers, mods or to study anti-cheat systems.
**Usage:** "Most game hacking starts with finding the player struct in memory, then working out what writes to the health field."
**Related:** Cheat Engine, trainer (game trainer), cheating / anti-cheat, API hook
**Plain:** Taking apart a video game while it runs, or its files, to change how it behaves, for example to give unlimited lives or study its anti-cheat protection.
**Simple:** Like finding the dial inside a pinball machine that sets how many balls you get, and turning it up.

### Intel Pin
**Meaning:** A dynamic binary instrumentation framework from Intel that injects analysis code, called Pintools, into a running program at instruction, basic block or function granularity using just-in-time recompilation. Used for tracing, profiling and taint analysis on x86 and x86-64.
**Usage:** "I wrote a small Pintool that logs every indirect call target so we can rebuild the dispatch table."
**Related:** dynamic binary instrumentation (DBI), DynamoRIO, instrumentation, taint analysis
**Plain:** A tool from the chip maker Intel that slips extra recording code into a running program so you can see exactly what it does, step by step.
**Simple:** Like fitting a step counter to someone's shoes so every step they take is logged automatically.

### process dumping (process memory dump)
**Meaning:** Writing a running process's memory, or a specific module image from it, to disk so it can be analysed statically. Often done after a packed program has unpacked itself, followed by fixing the dumped headers and import table.
**Usage:** "Wait until it hits the original entry point, then dump the process and rebuild the imports with Scylla."
**Related:** Memory Dumping (Runtime Unpacking), unpacking, import reconstruction, OEP (original entry point)
**Plain:** Saving a copy of what a running program has in memory to a file, often to capture code that was hidden until the program ran.
**Simple:** Like photographing a locked diary page the moment its owner opens it to write.

### iOS app decryption (FairPlay decryption, decrypting IPAs)
**Meaning:** Obtaining a readable copy of an App Store binary, whose code is encrypted with FairPlay DRM, by letting the system decrypt it into memory on a jailbroken device and dumping the decrypted pages back into the Mach-O file.
**Usage:** "The class names are garbage because the binary is still encrypted; decrypt the IPA first, then run class-dump."
**Related:** FairPlay, Mach-O, jailbreak, class-dump
**Plain:** iPhone apps from the App Store are scrambled on disk. Decrypting means letting the phone unscramble the app in memory and saving that readable copy for study.
**Simple:** Like a letter written in invisible ink: you wait until the owner warms it up, then photocopy the visible text.

### Intel PT (Intel Processor Trace)
**Meaning:** A CPU feature on modern Intel processors that records the program's control flow, such as taken branches and indirect jump targets, into a compressed hardware trace with low overhead. Used for full-path tracing, crash root-causing and fast fuzzing coverage.
**Usage:** "With Intel PT on we can reconstruct the exact path to the crash without slowing the target down tenfold."
**Related:** code coverage, branch tracing, fuzzing, instrumentation
**Plain:** A feature built into some Intel processors that quietly records which way a program turned at each decision point, with very little slowdown.
**Simple:** Like a car's built-in journey log that records every turn you took, so you can retrace the route later.

### PANDA (Platform for Architecture-Neutral Dynamic Analysis)
**Meaning:** An open-source whole-system dynamic analysis platform built on QEMU that records an execution once and replays it deterministically, so heavy analysis plugins such as taint tracking can run on the replay without disturbing the original run.
**Usage:** "We recorded the infection in PANDA and ran taint analysis on the replay overnight."
**Related:** record and replay debugging, QEMU, taint analysis, emulation
**Plain:** A free tool that records everything a whole emulated computer does, then replays it exactly, so slow, detailed analysis can be done afterwards.
**Simple:** Like filming a football match so you can rewatch one play frame by frame as often as you like.

### Qiling (Qiling Framework)
**Meaning:** An open-source binary emulation framework built on the Unicorn engine that adds operating system emulation, including loaders, system calls and file systems, so executables and firmware for Windows, Linux, macOS and others can run and be instrumented from Python.
**Usage:** "Qiling handled the syscalls, so we could run the router's CGI binary on a laptop and hook its parser."
**Related:** Unicorn engine, emulation, firmware rehosting, system call (syscall)
**Plain:** A free tool that pretends to be a whole computer system so a program made for another device can run, and be watched, on your own machine.
**Simple:** Like a flight simulator that lets a pilot fly a plane from another country without leaving the training room.

### Regshot
**Meaning:** A small Windows utility that takes a snapshot of the registry and chosen folders before and after running a program, then reports what was added, changed or deleted. A staple of basic malware behavioural analysis.
**Usage:** "Regshot shows it added a Run key under HKCU, so that's the persistence mechanism."
**Related:** Windows Registry, persistence, dynamic analysis, sandbox (malware sandbox)
**Plain:** A Windows tool that records the computer's settings before and after a program runs, then lists exactly what the program changed.
**Simple:** Like photographing a room before and after a guest visits, then comparing the photos to spot what moved.

### Triton (dynamic binary analysis library)
**Meaning:** An open-source C++ and Python library for dynamic binary analysis that provides an instruction semantics engine, taint tracking and symbolic execution with SMT solving, often used for deobfuscation and path exploration.
**Usage:** "We fed the trace into Triton and simplified the opaque predicates with its symbolic engine."
**Related:** symbolic execution, taint analysis, SMT solver, deobfuscation
**Plain:** A free programming library that follows how data moves through a running program and can work out what inputs lead where.
**Simple:** Like tracing a dye dropped in a river to see every stream it eventually reaches.

### Z3 (Z3 theorem prover)
**Meaning:** Microsoft Research's open source SMT solver, often used from Python. Reversers describe a check as equations and let Z3 find a matching input, or use it to prove that two expressions are equal, for example to simplify obfuscated code.
**Usage:** "Put the twelve conditions into Z3 and it gives you a valid serial in a second."
**Related:** SMT solver, symbolic execution, angr, MBA obfuscation
**Plain:** A program that finds values fitting a whole list of conditions at once.
**Simple:** A sudoku solver: you give it the rules and the known numbers, and it fills in the rest.

### path explosion (state explosion)
**Meaning:** The main limit of symbolic execution: every branch can double the number of paths to follow, and loops multiply them further. Tools reduce it by merging states, starting closer to the target or replacing library functions with summaries.
**Usage:** "Hook the CRC loop, otherwise angr dies of path explosion."
**Related:** symbolic execution, concolic execution, angr, Z3
**Plain:** Trying every possible route through a program quickly becomes far too much work.
**Simple:** A maze where each junction doubles the number of routes you still have to try.
