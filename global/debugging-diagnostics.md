### crash dump (core dump, minidump)
**Meaning:** A snapshot of a process's memory, registers and loaded modules captured when it terminates abnormally. A full core dump includes the entire address space; a minidump includes only the stacks and a selected memory region.
**Usage:** "Send me the dump from the crash folder, I'll open it in the debugger and look at the faulting thread."
**Related:** symbol file, stack walk, post-mortem debugging, faulting address
**Plain:** A snapshot of a program's memory and state saved when it stops unexpectedly. A full one saves everything; a mini one saves only the record of active steps and a chosen part of memory.
**Simple:** A game freezes, and a photo of the whole board, every card and every hand is taken before it's cleared.

### symbol file (PDB, .debug)
**Meaning:** A separate file mapping addresses in a binary to function names, source lines and local variable locations. Without it a crash dump shows only raw addresses.
**Usage:** "The dump is useless until we get the matching symbol file for build 42; the frames are all unresolved."
**Related:** symbol server, demangling, stack walk, debug information
**Plain:** A separate file that matches memory locations in a built program to function names, code lines and variable spots. Without it, a crash report shows only meaningless numbers.
**Simple:** A map legend turns "grid B7" into "Main Street bakery." Without it, you just see coordinates.

### symbol server
**Meaning:** A file store that serves binaries and symbol files keyed by a build identifier, so a debugger can resolve any stack automatically. Public servers cover OS and runtime binaries; teams run their own for products.
**Usage:** "Point the debugger at our symbol server and the OS server, then all frames resolve without hunting for binaries."
**Related:** symbol file, build ID, source indexing, debugger
**Plain:** A file store that hands out programs and their matching name-lookup files by build label, so debugging tools can automatically turn raw crash details into readable names.
**Simple:** A library desk looks up any book edition by its ID and hands over its matching index, without you searching.

### source indexing
**Meaning:** A recorded link inside a symbol file that lets a debugger fetch the exact source revision for a frame. It turns a stack trace into navigable source code.
**Usage:** "Enable source indexing in the build so support can step through the release stack without a rebuild."
**Related:** symbol file, reproducible build, stack walk
**Plain:** A link saved inside a program's lookup file that lets a debugging tool fetch the exact version of the source code used. A crash trace becomes code you can click through.
**Simple:** A recipe card's stain leads you back to the exact old cookbook edition and page it was copied from.

### stack trace (backtrace, callstack)
**Meaning:** The ordered list of active call frames at a point in execution, innermost first. It answers "how did execution get here".
**Usage:** "Attach the full stack trace to the issue, not just the top frame."
**Related:** stack walk, frame pointer, symbol resolution, unwind
**Plain:** The list of function calls in progress at one moment, newest first. It shows how the program got to that point.
**Simple:** Breadcrumbs: you're in the pantry, reached from the kitchen, reached from the hallway, reached from the front door.

### stack walk (unwinding)
**Meaning:** Reconstructing a stack trace from a suspended thread by following return addresses and unwind tables. Modern compilers omit frame pointers, so unwinding relies on metadata rather than a simple pointer chain.
**Usage:** "The stack walk stops after three frames because the binary was built without unwind tables."
**Related:** frame pointer, unwind table, tail call, debugger
**Plain:** Rebuilding the list of function calls in progress from a paused program, by following saved notes about where each call came from, since fast builds no longer keep a simple chain.
**Simple:** Retracing your walk home after losing your keys, using receipts and photos because you left no chalk marks.

### trampoline frame (thunk frame)
**Meaning:** A frame that exists only to redirect a call, such as a lazy binding stub, a compatibility shim or an interposer. It adds noise to every stack trace.
**Usage:** "Ignore the first two frames, they're just a thunk from the default calling convention."
**Related:** stack trace, vtable, dynamic linker, tail call
**Plain:** A step in a call chain that exists only to forward a call somewhere else, such as a stand-in or adapter. It clutters every list of calls.
**Simple:** Your call goes to the receptionist, who just transfers it. The receptionist shows up on every phone log anyway.

### tail call
**Meaning:** A call in final position whose frame can be replaced rather than stacked, so it disappears from the trace. Optimized builds omit tail-call frames, which makes a stack look shorter than in debug builds.
**Usage:** "The missing frame is a tail call; the compiler turned it into a jump."
**Related:** stack trace, frame pointer, optimization
**Plain:** A call made as a function's very last action can reuse that function's slot instead of adding a new one, so it vanishes from the call list. Optimized builds do this, so traces look shorter.
**Simple:** A relay runner hands off the baton and leaves the track. The race log shows only who's running now.

### frame pointer (FP, bp)
**Meaning:** A register that points to the current call frame, creating a linked list of frames. Omitting it frees a register for optimization but makes unassisted stack walking impossible.
**Usage:** "Rebuild with frame pointers in the profiling build so the profiler gets complete stacks."
**Related:** unwind table, stack walk, profiler
**Plain:** A processor slot (register) that points to the current function call's record, chaining the records together. Leaving it out frees the slot for speed, but then walking back through calls needs extra information.
**Simple:** Each hiker ties a rope to the one behind. Untie them for speed, and you need a map to retrace the group.

### faulting address
**Meaning:** The memory address whose access caused the exception, recorded in the crash context. It separates a bad pointer from a bad value.
**Usage:** "The faulting address is near zero, so something dereferenced a null-ish pointer with an offset."
**Related:** access violation, null pointer, crash dump
**Plain:** The memory location whose access caused the crash, saved in the crash details. It helps tell a wrong location apart from a wrong value.
**Simple:** A delivery fails; the slip shows the address tried was "0 Nowhere Road," so the address was wrong, not the parcel.

### access violation (segfault, SIGSEGV)
**Meaning:** A CPU exception raised when a process accesses memory it does not have mapped with the required permissions. On Windows it is an access violation; on POSIX systems the process receives SIGSEGV.
**Usage:** "It dies with a segfault about a minute into the run, always in the same worker thread."
**Related:** null pointer dereference, page fault, crash dump, assertion
**Plain:** The processor stops a program when it touches memory it isn't allowed to use in that way. Windows calls it an access violation; Linux and Mac programs receive a signal named SIGSEGV.
**Simple:** A hotel key card opens only your room. Try another door and the lock flashes red and alarms.

### null pointer dereference
**Meaning:** Reading or writing through a pointer that contains zero, or a small offset from zero. Usually an unchecked allocation or an uninitialized field.
**Usage:** "The crash is a null pointer dereference in the response handler because we never set the client on the mock."
**Related:** access violation, undefined behavior, assertion
**Plain:** A program tries to read or write through a reference that points to nothing (zero) or right near it. Usually something was never created or never filled in.
**Simple:** You follow a treasure map whose X was never drawn, and end up digging in an empty spot.

### assertion failure (assert)
**Meaning:** A runtime check that aborts the process when an invariant is violated. Assertions document what the author believed and are the fastest way to catch a broken assumption.
**Usage:** "The assertion fires only in release because the check was compiled out of debug."
**Related:** invariant, abort, contract, panic
**Plain:** A built-in check stops the program when something the author assumed must be true turns out false. These checks record assumptions and catch broken ones quickly.
**Simple:** A vending machine shuts down the moment it counts more cans sold than it ever held.

### panic
**Meaning:** An unrecoverable runtime error that terminates or unwinds the current unit of work. Many runtimes attach a message and a stack trace to a panic.
**Usage:** "The job panics with index out of range because we iterate over the buffer before it's filled."
**Related:** recover, abort, exception, stack trace
**Plain:** An error the program can't recover from that stops or backs out of the current piece of work. Many languages attach a message and the list of active calls.
**Simple:** A cook drops the only pot of sauce, so that dish is cancelled and the order slip says why.

### abort (SIGABRT)
**Meaning:** Deliberate termination after a fatal error or a failed internal check. On POSIX systems it raises SIGABRT, which can be caught to produce a core dump.
**Usage:** "The process aborts on startup when the license check fails; there's no graceful exit path."
**Related:** assertion, panic, core dump, exit code
**Plain:** A program deliberately ends itself after a serious error or a failed self-check. On Linux and Mac this sends a signal called SIGABRT, which can be used to save a crash snapshot.
**Simple:** A pilot sees a warning light and stops takeoff on purpose, and the flight recorder saves everything.

### first-chance exception
**Meaning:** An exception notification delivered to a debugger before the program's own handlers see it. It reveals exceptions that are caught silently.
**Usage:** "Enable first-chance exceptions and you'll see a thousand of them in the first second."
**Related:** exception, debugger, second-chance exception
**Plain:** A notice that reaches a debugging tool before the program's own error handling sees the problem. It reveals errors the program quietly catches and hides.
**Simple:** A teacher spots a student's mistake before the student quietly erases it and moves on.

### unhandled exception (second-chance)
**Meaning:** An exception that reaches the top of the thread and terminates the process. The second-chance notification is the debugger's last chance to see it before termination.
**Usage:** "The crash reporter hooks the unhandled exception filter so we get a dump instead of a silent exit."
**Related:** crash reporter, exception filter, panic
**Plain:** An error that nothing in the program catches, so it rises all the way up and ends the program. A debugging tool gets one last notice just before that happens.
**Simple:** A juggler drops a ball, nobody catches it, and the show stops; the stage manager sees it right before the curtain falls.

### exception filter
**Meaning:** A callback that receives unhandled exceptions before the runtime terminates the process. Applications use it to write a minidump and exit cleanly.
**Usage:** "Our exception filter captures the dump and then re-raises so the process still dies with a non-zero code."
**Related:** minidump, crash reporter, exit code
**Plain:** A function that receives errors nobody else caught, just before the program would be stopped. Apps use it to save a small crash snapshot and then close neatly.
**Simple:** A security guard at the last door catches a worker leaving with a broken tool, writes down what happened, then lets them go.

### crash reporter
**Meaning:** The subsystem that catches a fatal fault, writes a dump or stack signature, and uploads it for later analysis. Good reporters group crashes by signature and exclude known failures.
**Usage:** "The crash reporter is sending 400 reports a minute; we set up a suppression for that signature."
**Related:** crash signature, minidump, symbol file, deduplication
**Plain:** The part of a program that catches a fatal crash, saves a snapshot or summary, and sends it off for later study. Good ones group matching crashes and skip known ones.
**Simple:** A car's black box saves the moment of a crash and sends it to the maker, filed with similar ones.

### crash signature
**Meaning:** A stable fingerprint of a crash, usually the faulting module, the top few frames and the exception code. Reports with the same signature group into one issue.
**Usage:** "This signature is new in 3.4.1 and only appears on one OS build."
**Related:** crash reporter, deduplication, stack trace
**Plain:** A stable fingerprint for a crash, usually the program part where it happened, the last few function calls and the error code. Reports with the same fingerprint are grouped together.
**Simple:** A mechanic hears "clunk when turning left" from ten drivers and files them all as one problem.

### hang (freeze)
**Meaning:** A process that stops making observable progress but has not exited. A soft hang leaves the UI responsive but the work stalled; a hard hang blocks the event loop entirely.
**Usage:** "Users report a hang after logging out; it only clears when we force-quit."
**Related:** deadlock, livelock, watchdog, stack trace
**Plain:** A program stops making visible progress but hasn't closed. In a soft hang the screen still responds but the work is stuck; in a hard hang nothing responds at all.
**Simple:** A video player still lets you click buttons, but the progress bar stays frozen at halfway.

### watchdog
**Meaning:** An independent component that observes progress and restarts or dumps a process that stops responding. Also a hardware timer that resets an embedded system on lockup.
**Usage:** "The watchdog fires at 30 seconds and restarts the container, so we never see the hang in logs."
**Related:** keepalive, liveness probe, deadlock, timeout
**Plain:** A separate checker that watches whether something is still making progress, and restarts it or saves its state if it stops responding. In hardware, a timer that resets a stuck device.
**Simple:** A lifeguard watches swimmers; if one stops moving, the lifeguard jumps in. A router reboots itself when frozen.

### heisenbug
**Meaning:** A defect that disappears when observed, because timing, logging or debugger pauses change the conditions that trigger it. The strongest signal is that adding instrumentation hides it.
**Usage:** "It's a heisenbug: attach the debugger and it never reproduces."
**Related:** race condition, timing-dependent, repro steps, observer effect
**Plain:** A bug that vanishes when you try to watch it, because pausing, logging or debugging tools change the timing that caused it. If adding checks makes it disappear, that is the giveaway.
**Simple:** Your game freezes every evening. You sit beside your friend to watch, and it never freezes while you're looking.

### race condition
**Meaning:** A defect whose outcome depends on the order of unsynchronized events across threads, processes or requests. Not every race condition is a data race; some are logical conflicts.
**Usage:** "The session gets cleared before the second request returns, so there's a race between the two calls."
**Related:** data race, deadlock, atomic operation, critical section
**Plain:** A bug where the result depends on which of several things happening at once finishes first. Because the order isn't controlled, the same steps can give different results.
**Simple:** Two people grab the last concert ticket at the same moment. Whoever's tap arrives first wins, and sometimes both are told they got it.

### data race
**Meaning:** Two threads accessing the same memory location, at least one writing, without synchronization. Undefined behavior in most systems languages even when the value looks correct.
**Usage:** "The sanitizer flagged a data race on the cache size; the update is not atomic."
**Related:** atomic operation, memory ordering, mutex, thread sanitizer
**Plain:** Two parts of a program running at the same time touch the same stored value, at least one changes it, and nothing makes them take turns. Results become unpredictable even if they look right.
**Simple:** Two people edit the same number on one whiteboard at once. One erases while the other writes, leaving a scrambled number.

### deadlock
**Meaning:** A state where two or more parties each wait for a resource the other holds, so neither can advance. Classic causes are lock ordering inversion and a full channel waiting for a reader.
**Usage:** "We have a deadlock: the writer takes the session lock then the cache lock, and another path does the reverse."
**Related:** livelock, lock ordering, mutex, semaphore
**Plain:** Two or more parts of a program each wait for something the other is holding, so none of them can continue. Everything stops for good.
**Simple:** Two cars meet on a one-lane bridge. Each driver waits for the other to back up, so neither ever moves.

### livelock
**Meaning:** Threads keep running and keep reacting to each other, but make no useful progress. Unlike deadlock, no one is blocked.
**Usage:** "The two workers keep retrying around each other in a livelock and never finish the batch."
**Related:** deadlock, starvation, spinlock, retry storm
**Plain:** Parts of a program keep running and reacting to each other, yet nothing useful gets done. Unlike a deadlock, nobody is stuck waiting; they just keep getting in each other's way.
**Simple:** Two people in a hallway both step left, then both step right, again and again, never getting past each other.

### starvation
**Meaning:** A thread or request that never gets the resource it needs because other parties keep taking it. Common with unfair locks, priority scheduling and unbounded queues.
**Usage:** "Under load the low-priority queue starves because the high-priority queue is never empty."
**Related:** fairness, priority inversion, livelock
**Plain:** A task or request never gets the thing it needs because others keep taking it first. It can wait forever even though the system keeps working.
**Simple:** At a buffet, bigger kids keep cutting in line. The smallest kid waits all night and never reaches the cake.

### priority inversion
**Meaning:** A low-priority task holds a lock that a high-priority task needs, and medium-priority work delays the low-priority task indefinitely. Priority inheritance is the standard fix.
**Usage:** "The telemetry thread's priority inversion is why the real-time loop occasionally misses its deadline."
**Related:** mutex, priority inheritance, scheduling
**Plain:** An urgent task waits for a lock (a claim on something only one task may use at a time) held by an unimportant task, while medium tasks keep running ahead of the unimportant one.
**Simple:** The boss needs the meeting room, but an intern is inside and keeps getting pulled away by other chores, so the boss waits.

### repro steps (reproduction steps)
**Meaning:** The exact sequence of actions and conditions needed to trigger a defect. Complete steps include data state, environment and timing, not just clicks.
**Usage:** "Please add the seed, the browser and the account state to the repro steps."
**Related:** minimal reproducer, deterministic repro, intermittent, bug report
**Plain:** The exact list of actions and conditions that makes a bug appear. Good steps also say what data existed, which device or setup was used and the timing, not just what was clicked.
**Simple:** "Log in as a new user, add three items, switch to dark mode, then tap Pay" — and the app crashes every time.

### minimal reproducer (minimal repro)
**Meaning:** The smallest case that still exhibits the defect. Reducing a reproducer is the fastest way to isolate the cause.
**Usage:** "Reduce it to a minimal repro: I bet a five-line program shows the same thing."
**Related:** repro steps, bisection, test case
**Plain:** The smallest possible example that still shows the bug. Cutting away everything unrelated makes it much easier to find the cause.
**Simple:** A recipe keeps failing. You test with just flour and water, and it still fails, so the eggs and sugar weren't the problem.

### deterministic reproduction
**Meaning:** A trigger that always produces the defect, removing the noise of timing and environment. Turning an intermittent bug into a deterministic one is half the fix.
**Usage:** "I forced the clock to return the same value and got a deterministic reproduction out of it."
**Related:** heisenbug, repro steps, mocking
**Plain:** A way to trigger a bug that works every single time, with timing and setup luck removed. Once a random bug happens on demand, finding its cause becomes much easier.
**Simple:** A toy only beeps wrong sometimes. You find that pressing two buttons together always does it, so now you can study it.

### intermittent failure
**Meaning:** A failure that occurs on some attempts and not others under nominally identical conditions. The first job is to measure the failure rate, not guess at a cause.
**Usage:** "The intermittent failure is about one in two hundred runs, so one passing run proves nothing."
**Related:** flaky test, heisenbug, failure rate, sampling
**Plain:** A failure that happens on some tries but not others, even when everything seems the same. The first step is to measure how often it fails rather than guess why.
**Simple:** Your bike chain slips once every few rides. One smooth ride doesn't prove it's fixed.

### log forensics
**Meaning:** Reconstructing a timeline of events from logs, metrics and traces after an event. It relies on consistent timestamps, correlation identifiers and stable field names.
**Usage:** "Log forensics puts the first timeout eleven seconds before the first user-facing error."
**Related:** correlation ID, structured logging, timeline reconstruction
**Plain:** Piecing together what happened after a problem by reading saved records of events. It works best when records have matching times, shared tracking labels and consistent field names.
**Simple:** After a party, you check everyone's phone photos and their timestamps to work out exactly when the cake fell.

### correlation ID (request ID, trace ID)
**Meaning:** A value attached to every log line and message belonging to one logical operation, letting you stitch a request together across services. It must be propagated, never regenerated downstream.
**Usage:** "Search the correlation ID from the customer's error and you'll see all four hops."
**Related:** distributed tracing, span, structured logging, context propagation
**Plain:** A label attached to every record and message that belongs to one request, so you can follow it across many separate services. Each service passes the same label on instead of making a new one.
**Simple:** A parcel gets one tracking number at the start, and every depot it passes through records that same number.

### structured logging
**Meaning:** Emitting log records as machine-parsable key-value fields rather than free text. Makes filtering, aggregation and comparison across builds possible.
**Usage:** "Log structured fields: I can't grep for 'user 8821' in prose."
**Related:** correlation ID, log level, sink, log rotation
**Plain:** Writing log records (a program's notes about what it did) as named fields, like user=8821 and action=login, instead of free sentences. Computers can then filter, count and compare them easily.
**Simple:** Instead of a diary saying "Sam bought two apples", you fill a table with columns for name, item and amount.

### log level
**Meaning:** The severity of a log record, typically debug, info, warn, error and fatal. Levels let operators raise detail without changing code.
**Usage:** "Don't emit the payload at info; put it at debug and turn debug on per-component."
**Related:** structured logging, verbosity, sampling, noise
**Plain:** A label on each log record saying how serious it is, such as debug, info, warning, error or fatal. People can turn up the detail they see without changing the program.
**Simple:** A smoke alarm has settings: chirp for low battery, loud siren for fire. You choose which ones wake you up.

### sampling (log sampling)
**Meaning:** Recording only a fraction of repetitive events so volume stays manageable. Rates are usually configured per operation rather than globally.
**Usage:** "We sample successful health checks at one percent and keep every error."
**Related:** cardinality, log level, tracing sampler
**Plain:** Keeping only a share of repeated, routine events in the logs so their amount stays manageable. How much to keep is usually set separately for each kind of event.
**Simple:** A shop counter notes only one in every hundred normal sales but writes down every single refund.

### log rotation
**Meaning:** Retiring and deleting old log files according to size or age rules. Without it, logs fill the disk and take the service down.
**Usage:** "Set log rotation to ten files of fifty megabytes so the disk never fills."
**Related:** retention, disk pressure, sink
**Plain:** Retiring and deleting old log files once they reach a size or age limit. Without it, logs keep growing until the disk is full and the service stops.
**Simple:** A notebook fills up, so you start a new one and throw away the oldest, keeping only the last five on the shelf.

### sink (log sink)
**Meaning:** The destination a log stream is written to, such as a file, a collector endpoint or a queue. Multiple sinks can receive the same record with different filters.
**Usage:** "Errors go to the alerting sink and everything goes to the archive sink."
**Related:** log level, collector, pipeline
**Plain:** The place where a stream of log records ends up, such as a file, a collecting service or a queue. One record can go to several of these, each with its own filter.
**Simple:** Your mail is copied: every letter goes to a filing box, and only bills also go to the fridge door.

### tracer bullet
**Meaning:** A thin end-to-end implementation of one path through the whole system, done first to prove the path works. It is a debugging and design technique, not a prototype throwaway.
**Usage:** "Fire one tracer bullet for a single item through ingest, storage and display before we scale out."
**Related:** vertical slice, smoke test, walking skeleton
**Plain:** Building one thin, working path through every part of a system first, to prove the whole route works. It is kept and built on, not thrown away like a quick mockup.
**Simple:** Before building a whole railway, you lay one track from start to finish and run a single train along it.

### debugger
**Meaning:** A tool that attaches to a process and lets you stop, step, inspect and modify its state. Its value is controlled observation; over-reliance makes some defects vanish.
**Usage:** "Break in the debugger at the mutation and watch which thread touches it."
**Related:** breakpoint, watchpoint, conditional breakpoint, attach
**Plain:** A tool that connects to a running program and lets you pause it, move through it bit by bit, look inside and change values. Watching this closely can sometimes make timing bugs hide.
**Simple:** Like pausing a movie, rewinding one frame at a time, and zooming in on a character's pocket to see what's inside.

### breakpoint
**Meaning:** A user-set address or condition at which the debugger suspends execution. Hardware breakpoints are limited in number; software breakpoints patch the instruction stream.
**Usage:** "Set a breakpoint where the buffer is freed so we can see who still holds the pointer."
**Related:** watchpoint, conditional breakpoint, step over
**Plain:** A spot or condition you mark in a program where the debugger (a tool for pausing and inspecting programs) stops running it, so you can look around.
**Simple:** You put a bookmark on page 50 of a story; reading pauses right there so you can check who's in the room.

### conditional breakpoint
**Meaning:** A breakpoint that stops only when an expression evaluates true, such as an ID matching the failing request. Essential when the code path runs millions of times.
**Usage:** "Use a conditional breakpoint on the order ID instead of stepping through every order."
**Related:** breakpoint, watchpoint, filter
**Plain:** A stopping point that only pauses the program when a condition is true, such as when an ID matches the failing request. Useful when code runs countless times.
**Simple:** A security camera that only records when a red car drives by, not every car on the street.

### watchpoint (data breakpoint)
**Meaning:** A debugger trigger on a memory location changing, used to find who writes a variable. It answers "who modified this value".
**Usage:** "Set a watchpoint on the flag and the write in the interrupt handler shows up immediately."
**Related:** breakpoint, memory inspection, race condition
**Plain:** A debugger trigger that pauses the program whenever a particular stored value changes, revealing exactly which code changed it.
**Simple:** You put a bell on the cookie jar lid. The moment someone opens it, the bell rings and you see who.

### attach (attach to process)
**Meaning:** Connecting a debugger to a running process without restarting it. Standard for reproducing defects in a live environment.
**Usage:** "Attach to the running worker and take two thread dumps twenty seconds apart."
**Related:** debugger, thread dump, symbol file
**Plain:** Connecting a debugger (a tool for pausing and inspecting programs) to a program that is already running, without restarting it. Useful for studying problems that happen in a live setup.
**Simple:** A mechanic plugs a scanner into your car while the engine is still running, instead of turning it off first.

### post-mortem debugging
**Meaning:** Analysis performed on a dump after the process is dead. Requires an exact match between the dump's modules and the debugger's symbol set.
**Usage:** "Post-mortem debugging on the minidump shows the faulting frame in the third-party library."
**Related:** crash dump, symbol server, faulting address
**Plain:** Studying a saved snapshot of a program's memory after it has crashed. The snapshot and the helper files used to read it must come from exactly the same build.
**Simple:** After a vase breaks, you study a photo taken at the moment it fell to work out what knocked it.

### stepping (step over / step into / step out)
**Meaning:** Debugger commands to advance execution by one statement, into the call at the cursor, or until the current call returns. Choosing the right step keeps a session short.
**Usage:** "Step out of this helper, the bug is not in there."
**Related:** breakpoint, debugger, call stack
**Plain:** Debugger commands that move a paused program forward: one line at a time, into the function being called, or out until the current function finishes.
**Simple:** Reading a recipe: read the next line, open the sub-recipe for the sauce, or skip to the end of the sauce part.

### memory inspection (Watch window)
**Meaning:** Viewing a process's memory, variables and object graphs while it is paused. Reading a raw buffer at an offset is often the only way to see corruption.
**Usage:** "Open the memory window at the buffer base, the header bytes are clearly overwritten."
**Related:** watchpoint, memory corruption, debugger
**Plain:** Looking at a paused program's stored values and data while it is stopped. Reading the raw bytes is often the only way to spot damaged data.
**Simple:** You freeze a board game mid-turn and look under every card to check which ones were swapped.

### memory corruption
**Meaning:** Damage to data from an invalid write, such as an out-of-bounds store or a use-after-free. The damage appears far from the write, which makes these the hardest crashes to localize.
**Usage:** "Random fields change values a minute after allocation: that's memory corruption, not a logic bug."
**Related:** buffer overflow, use-after-free, sanitizer, heap corruption
**Plain:** Data gets damaged by a write to the wrong place in memory. The damage often shows up much later and elsewhere, making the original cause very hard to find.
**Simple:** Someone scribbles on the wrong page of a shared notebook. Weeks later, a different person finds their notes wrong.

### heap corruption
**Meaning:** Metadata inside the allocator's free lists is overwritten, usually by a write past the end of an allocation. Often detected only at the next allocation or free.
**Usage:** "The allocator aborts on exit because the heap corruption happened an hour earlier."
**Related:** buffer overflow, allocator, guard page, memory corruption
**Plain:** The bookkeeping that tracks which memory is free or in use gets overwritten, usually by writing past the end of a reserved block. It's often noticed only when memory is next reserved or released.
**Simple:** Someone writes over a library's checkout list. Nobody notices until the next person tries to borrow a book and the list makes no sense.

### buffer overflow (overrun)
**Meaning:** Writing past the declared boundary of a buffer. Stack overruns can corrupt return addresses; heap overruns corrupt neighbouring allocations.
**Usage:** "The name field accepts more bytes than the destination holds: classic buffer overflow."
**Related:** bounds check, memory corruption, guard page, canary
**Plain:** Writing more data than a reserved block of memory can hold, so it spills into whatever sits next to it. This can damage other data or where the program returns to next.
**Simple:** Pouring a big jug of juice into a small cup: it overflows and soaks the sandwich next to it.

### stack canary (security cookie)
**Meaning:** A randomized value placed before the return address so an overrun is detected on function exit. It converts silent corruption into a clean abort.
**Usage:** "It aborts with a canary mismatch, so something writes past a local array."
**Related:** buffer overflow, bounds check, stack protector
**Plain:** A random value placed in memory next to where a function's return spot is stored. If an overflow changes it, the program notices when the function finishes and stops cleanly instead of silently misbehaving.
**Simple:** You put a hair across a door before leaving. If it's moved when you return, you know someone opened it.

### use-after-free (dangling pointer)
**Meaning:** Accessing memory after it has been released, so the pointer may now hold another object. Symptoms range from crashes to silently wrong data.
**Usage:** "The cache returns an object that was freed when the session closed: a use-after-free."
**Related:** double free, ownership, smart pointer, sanitizer
**Plain:** Using a piece of memory after it has been given back, when it may now hold something else. Results range from crashes to quietly wrong data.
**Simple:** You return a hotel room key but keep a copy. Later you walk in and find someone else's suitcase.

### double free
**Meaning:** Releasing the same allocation twice, corrupting the allocator's state. Common when ownership is ambiguous or cleanup runs twice on an error path.
**Usage:** "The error path frees the packet and the caller frees it again, giving us a double free."
**Related:** use-after-free, ownership, cleanup path, allocator
**Plain:** Giving back the same piece of memory twice, which confuses the record of what is free. It often happens when it's unclear who should clean up, or cleanup runs twice after an error.
**Simple:** Two roommates both return the same library book. The library's records now show a book returned that wasn't even borrowed.

### memory leak
**Meaning:** Allocations that are never released, causing resident memory to grow over time. Only a leak in the steady path matters; one-time allocations are not a leak.
**Usage:** "Resident memory climbs 40 MB per hour: a leak in the reconnect path."
**Related:** leak detection, resident set size, allocator, heap profile
**Plain:** A program keeps reserving memory but never gives it back, so its memory use grows over time. Only steady, repeated growth matters; something reserved once is not a leak.
**Simple:** A tap that drips constantly slowly fills the sink, even though each drip is tiny.

### leak detection
**Meaning:** Tooling that reports allocations still live at exit or growing across runs. Useful only when it distinguishes expected caches from unbounded growth.
**Usage:** "Run the leak detector on the shutdown path; every allocation must be accounted for."
**Related:** memory leak, heap profile, reference cycle
**Plain:** Tools that report memory still in use when a program ends, or memory that keeps growing across runs. They're useful only if they can tell intended stored data apart from endless growth.
**Simple:** A parking attendant counts cars still in the lot at closing time and asks whose each one is.

### sanitizer (ASan, TSan, UBSan)
**Meaning:** A compile-time instrumentation mode that checks memory, threading and undefined behaviour at runtime. It catches errors long before they show symptoms.
**Usage:** "Turn on the address sanitizer in the test job; it finds the overflow on the first run."
**Related:** memory corruption, data race, bounds check
**Plain:** A special build of a program with extra checks added, so while it runs it catches memory mistakes and clashes between tasks running at once, early, before they cause visible problems.
**Simple:** Training wheels with a buzzer that sounds the moment you lean too far, before you actually fall.

### profiler
**Meaning:** A tool that samples or instruments execution to attribute cost to functions, lines or callers. Sampling profilers give overviews; instrumentation gives exact counts.
**Usage:** "Run the profiler on a representative workload, not a warm cache."
**Related:** flame graph, hot path, call stack sampling, wall clock
**Plain:** A tool that measures where a program spends its time or resources, per function or line. Some check at regular moments for an overview; others count every call exactly.
**Simple:** A fitness tracker showing you spent most of your morning commute waiting at one traffic light.

### tracing tool (strace, ltrace, dtrace, eBPF)
**Meaning:** System-level tracers that record system calls, library calls or kernel probes. They reveal what a process actually does without source access.
**Usage:** "The trace shows it opening the config file 300 times per request."
**Related:** system call, probe, perf, profiling
**Plain:** Tools that record what a running program asks the operating system or shared code to do. They show what it really does without needing its source code.
**Simple:** Like checking a delivery driver's GPS log to see every stop they really made, not what they said.

### syscall trace
**Meaning:** A record of system call entry, arguments, duration and result for a process. The first place to look when a process hangs without logging anything.
**Usage:** "The syscall trace stops on a read, so it's waiting for a reply that never comes."
**Related:** blocking call, strace, kernel probe
**Plain:** A record of every request a program makes to the operating system, with its details, duration and result. It's the first thing to check when a program hangs silently.
**Simple:** A phone bill lists every call: who you called, how long it lasted, and the last call that never ended.

### probe
**Meaning:** An observational point inserted into running code or kernel paths, such as a dynamic tracing probe. Cheap and removable, unlike added logging in the source.
**Usage:** "Place a probe on the allocation function and count calls per request."
**Related:** tracing tool, interval timer, observability
**Plain:** An observation point added to running code to watch what happens there. Unlike adding notes in the source, it's cheap to add and easy to remove.
**Simple:** A clip-on counter attached to a door that counts each opening, removed easily when you're done.

### debug log (diagnostic log)
**Meaning:** Verbose output enabled for diagnosis, normally off in production. Its value depends on being safe to enable at runtime without restarting.
**Usage:** "Turn on the debug log for just this tenant and send me the file."
**Related:** log level, verbosity, structured logging
**Plain:** Very detailed notes a program writes to help find problems, normally switched off for real users. It's most useful when you can switch it on without restarting the program.
**Simple:** A car's dashboard has a hidden mode a mechanic can switch on to show every sensor reading.

### exit code
**Meaning:** The integer a process returns on termination, where zero means success by convention. Scripts and orchestrators route on it, so its meaning must be documented.
**Usage:** "The job returns exit code 137, which means the kernel killed it for memory."
**Related:** signal, abort, process exit, retry policy
**Plain:** A whole number a program hands back when it ends; zero usually means success. Other programs act on this number, so what each value means must be written down.
**Simple:** A delivery note says 0 for "delivered", 3 for "nobody home", 7 for "wrong address".

### signal
**Meaning:** An asynchronous notification delivered to a process, such as a termination request or a fault notification. Most signals have default behaviour that terminates the process.
**Usage:** "It receives a term signal during deploy and never finishes the in-flight request."
**Related:** exit code, handler, graceful shutdown, kill
**Plain:** A notice sent to a running program from outside, such as a request to stop or a warning about a fault. If the program doesn't handle it, most notices simply end it.
**Simple:** A teacher tapping on a student's shoulder: "Time's up, put your pen down."

### graceful shutdown (drain)
**Meaning:** Handling a termination request by finishing in-flight work, refusing new work and releasing resources before exiting. Correctness here is what prevents errors during routine deploys.
**Usage:** "The process drains for ten seconds before exit; without that the queue drops in-flight items."
**Related:** shutdown hook, readiness probe, timeout, in-flight request
**Plain:** When told to stop, a program finishes the work it's already doing, refuses new work, tidies up, then exits. Doing this right prevents errors during routine updates.
**Simple:** A shop at closing time locks the door to new shoppers but lets people already inside finish paying.

### timeout
**Meaning:** A limit on how long an operation may wait before giving up. Every blocking call needs one; unbounded waits turn a slow dependency into an outage.
**Usage:** "Add a timeout to that client call: it currently waits forever."
**Related:** retry, circuit breaker, deadline, backoff
**Plain:** A limit on how long something may wait for an answer before giving up. Without one, a slow helper can keep things waiting forever and take everything down with it.
**Simple:** You wait at the café for a friend; if they haven't shown up by the time the movie starts, you go in alone.

### deadline propagation
**Meaning:** Passing the remaining time budget from caller to callee so downstream work is cancelled when the caller has already given up. Prevents wasted work past the point of usefulness.
**Usage:** "Propagate the deadline so the storage layer stops when the request is already dead."
**Related:** timeout, context cancellation, trace context
**Plain:** Passing the remaining time allowance down from one part of a system to the next, so later steps stop once the original asker has already given up.
**Simple:** You tell the pizza shop you're leaving soon; once you've left, they stop baking your pizza.

### thread dump (stack dump)
**Meaning:** A snapshot of every thread's stack in a running process, taken to diagnose hangs, blocking and deadlocks. Two dumps taken apart show what is moving.
**Usage:** "Take two thread dumps ten seconds apart and diff them; the stuck threads are identical."
**Related:** stack trace, deadlock, attach, profiling
**Plain:** A snapshot of what every running task in a program is doing at one moment. Comparing two taken a little apart shows which tasks are moving and which are stuck.
**Simple:** Two photos of a traffic jam taken a minute apart: the cars that haven't moved show where it's stuck.

### dump analysis (dump triage)
**Meaning:** Working a set of dumps down to a small number of root causes, grouping by signature and separating regressions from noise.
**Usage:** "Dump triage this week is four signatures and one of them is 90 percent of the volume."
**Related:** crash signature, crash dump, symbol file
**Plain:** A crash dump captures a program’s state when it fails. Engineers group dumps with matching clues to find common causes and check whether an update brought back an old problem.
**Simple:** You compare 30 crash snapshots. Most stopped in the same image reader, where a recent update undid an earlier fix.

### bisection (git bisect)
**Meaning:** Finding the change that introduced a defect by repeatedly testing the midpoint of a commit range. Requires a reliable automated pass/fail test.
**Usage:** "Bisect the release branch with the failing test as the oracle; it pins the commit in eight steps."
**Related:** regression, minimal reproducer, deterministic reproduction
**Plain:** Finding which change introduced a bug by testing the version halfway between a known good one and a known bad one, then halving again. It needs a reliable automatic pass-or-fail test.
**Simple:** A light bulb in a string of 100 is dead. Test the first half, then half of that, until you find it.

### bisect oracle
**Meaning:** The scripted check that decides whether a build is good or bad during bisection. A flaky oracle gives a wrong answer, so it must be run several times.
**Usage:** "The bisect oracle has to fail on the old build too or it isn't testing the right thing."
**Related:** bisection, flaky test, deterministic reproduction
**Plain:** The automatic check that decides whether each version is good or bad while searching for a bug's origin. If the check itself is unreliable, the search gives the wrong answer.
**Simple:** A taste tester judges each batch as good or spoiled. If their tongue is off, they point to the wrong batch.

### regression test
**Meaning:** A test written so a fixed defect can never silently return. It should fail on the code before the fix.
**Usage:** "Add a regression test that fails on the previous commit, then we know it protects the fix."
**Related:** regression, test case, coverage
**Plain:** A test written so that a bug that was fixed can't quietly come back. It should fail on the code from before the fix.
**Simple:** After fixing a leaky roof, you check that same spot every time it rains.

### observer effect
**Meaning:** The change in behaviour caused by measuring it, most familiar as a bug vanishing under a debugger. Mitigate with low-overhead sampling or logging at fixed rate.
**Usage:** "Adding a print changes the timing enough to hide the race: observer effect."
**Related:** heisenbug, race condition, sampling
**Plain:** The way measuring something can change how it behaves, like a bug vanishing when you watch it. Low-cost measuring at a steady rate helps reduce this.
**Simple:** Kids behave perfectly when the teacher watches, so the teacher never sees the trouble.

### fault injection
**Meaning:** Deliberately introducing errors such as latency, exceptions or resource exhaustion to test how a system handles them. The discipline of testing the failure paths, not the happy path.
**Usage:** "Fault injection on the payment client proved the order path retries twice too often."
**Related:** chaos engineering, failure mode, retry storm, timeout
**Plain:** Deliberately causing errors, such as slow replies, failures or running out of resources, to check how a system copes. It tests what happens when things go wrong, not only when they go right.
**Simple:** A fire drill: you pretend the main exit is blocked to see whether everyone finds the back door.

### chaos engineering
**Meaning:** Running controlled experiments that break parts of a live system to verify its resilience. Each experiment needs a steady-state hypothesis and a blast radius limit.
**Usage:** "The chaos experiment killed one availability zone and the failover held."
**Related:** fault injection, blast radius, steady state, failover
**Plain:** Running planned experiments that break parts of a real, live system to check it keeps working. Each one states what normal looks like and limits how much can be affected.
**Simple:** A restaurant secretly sends one cook home mid-shift to check the kitchen still serves every table.

### steady-state hypothesis
**Meaning:** A measurable claim about normal system behaviour used to decide whether a chaos experiment passed. It turns resilience into a testable expectation.
**Usage:** "The steady-state hypothesis is that the error rate stays under half a percent during the experiment."
**Related:** chaos engineering, baseline, SLO
**Plain:** A measurable statement of what normal behaviour looks like, used to judge whether a break-it-on-purpose experiment passed. It turns "is it robust?" into something you can check.
**Simple:** Before the fire drill: "Everyone should be outside before the bell stops." Afterwards, you check whether that happened.

### flaky test (intermittent test)
**Meaning:** A test that passes and fails without a code change. It must be quarantined and fixed, because every flaky failure destroys trust in the whole suite.
**Usage:** "Quarantine that flaky test and open a ticket, it's failing one run in five."
**Related:** intermittent failure, test quarantine, test isolation
**Plain:** A test that sometimes passes and sometimes fails without any code changing. It must be set aside and fixed, because random failures make people stop trusting all the tests.
**Simple:** A doorbell that rings only some of the time. Soon nobody trusts it and everyone ignores it.

### test quarantine
**Meaning:** Separating flaky or unreliable tests from the gate so they do not block pipelines while they are being fixed. Quarantine without an owner and a deadline becomes permanent.
**Usage:** "This test has been in quarantine for three weeks: it either gets fixed or deleted."
**Related:** flaky test, retry policy, test suite health
**Plain:** Moving unreliable tests aside so they don't block work while being fixed. Without someone responsible and a deadline, they tend to stay aside forever.
**Simple:** A wobbly chair goes in the corner with a "fix me" note, so nobody sits on it while it waits for repair.

### log aggregation
**Meaning:** Collecting logs from many instances into one searchable store. The operational questions it answers are "what changed" and "which instances are affected".
**Usage:** "In the aggregator filter by version 4.2.0 and the last fifteen minutes."
**Related:** structured logging, correlation ID, retention
**Plain:** Gathering logs from many copies of a program into one searchable place. It helps answer "what changed?" and "which copies are affected?"
**Simple:** Every shop branch sends its daily notes to head office, where one search finds problems across all branches.

### timeline reconstruction
**Meaning:** Ordering events from many sources to explain what happened. Beware clock skew between hosts; rely on monotonic intervals where possible.
**Usage:** "Reconstruct the timeline from the deploy marker forward, not from the alert backward."
**Related:** log forensics, clock skew, correlation ID
**Plain:** Putting events from many sources in order to explain what happened. Watch out for computers' clocks disagreeing; measured time gaps are safer than clock times.
**Simple:** After a car crash, police line up witness stories and camera footage to work out who moved first.

### clock skew
**Meaning:** Differences in wall-clock time between hosts, which reorder events across logs. A single synchronised source is not enough during a large incident.
**Usage:** "The two services disagree by eleven seconds, so ignore the timestamps and use the durations."
**Related:** timeline reconstruction, monotonic clock, NTP
**Plain:** Different computers' clocks showing slightly different times, which can put events from their logs in the wrong order.
**Simple:** Your watch is two minutes fast. Your friend's photo seems taken before yours, though you snapped first.


### crash dump
**Meaning:** A snapshot of a process's memory, registers and loaded modules captured when it terminates abnormally. A full core dump includes the entire address space; a minidump includes only the stacks and a selected memory region.
**Usage:** "Send me the dump from the crash folder, I'll open it in the debugger and look at the faulting thread."
**Related:** symbol file, stack walk, post-mortem debugging, faulting address
**Plain:** A snapshot of a crashed program's memory and state, saved the moment it failed unexpectedly. A full one saves everything; a smaller one saves only key parts.
**Simple:** A dashcam saves the last seconds of footage the instant a car crashes.

### symbol file
**Meaning:** A separate file mapping addresses in a binary to function names, source lines and local variable locations. Without it a crash dump shows only raw addresses.
**Usage:** "The dump is useless until we get the matching symbol file for build 42; the frames are all unresolved."
**Related:** symbol server, demangling, stack walk, debug information
**Plain:** A separate file that translates raw memory addresses in a program into function names and code lines. Without it, a crash snapshot shows only meaningless numbers.
**Simple:** A map key that tells you the blue squiggle means "river"; without it, the map is just shapes.

### stack trace
**Meaning:** The ordered list of active call frames at a point in execution, innermost first. It answers "how did execution get here".
**Usage:** "Attach the full stack trace to the issue, not just the top frame."
**Related:** stack walk, frame pointer, symbol resolution, unwind
**Plain:** The list of functions that were in progress at one moment, most recent first. It shows how the program got to that point.
**Simple:** A trail of breadcrumbs from the kitchen back to the front door, showing every room you walked through.

### stack walk
**Meaning:** Reconstructing a stack trace from a suspended thread by following return addresses and unwind tables. Modern compilers omit frame pointers, so unwinding relies on metadata rather than a simple pointer chain.
**Usage:** "The stack walk stops after three frames because the binary was built without unwind tables."
**Related:** frame pointer, unwind table, tail call, debugger
**Plain:** Rebuilding the list of in-progress functions for a paused task by following saved return spots and extra tracking data that compilers include.
**Simple:** Retracing your steps through a maze by following arrows chalked at each turn back to the entrance.

### trampoline frame
**Meaning:** A frame that exists only to redirect a call, such as a lazy binding stub, a compatibility shim or an interposer. It adds noise to every stack trace.
**Usage:** "Ignore the first two frames, they're just a thunk from the default calling convention."
**Related:** stack trace, vtable, dynamic linker, tail call
**Plain:** A short function call that exists only to pass a call along somewhere else. It adds extra, unhelpful entries to lists of in-progress function calls.
**Simple:** A receptionist who just transfers your call; their name appears in the call log but did nothing else.

### frame pointer
**Meaning:** A register that points to the current call frame, creating a linked list of frames. Omitting it frees a register for optimization but makes unassisted stack walking impossible.
**Usage:** "Rebuild with frame pointers in the profiling build so the profiler gets complete stacks."
**Related:** unwind table, stack walk, profiler
**Plain:** A spot in the processor that points to the current function's saved data, linking each function's data to the previous one. Leaving it out gives speed but makes tracing calls harder.
**Simple:** Each train carriage has a coupling to the one before it, so you can walk back to the engine.

### access violation
**Meaning:** A CPU exception raised when a process accesses memory it does not have mapped with the required permissions. On Windows it is an access violation; on POSIX systems the process receives SIGSEGV.
**Usage:** "It dies with a segfault about a minute into the run, always in the same worker thread."
**Related:** null pointer dereference, page fault, crash dump, assertion
**Plain:** The processor stops a program that tries to use memory it isn't allowed to touch. Windows calls it an access violation; Linux and Mac call it a segmentation fault.
**Simple:** You swipe your key card at a door you don't have access to, and the alarm stops you.

### assertion failure
**Meaning:** A runtime check that aborts the process when an invariant is violated. Assertions document what the author believed and are the fastest way to catch a broken assumption.
**Usage:** "The assertion fires only in release because the check was compiled out of debug."
**Related:** invariant, abort, contract, panic
**Plain:** A built-in check that stops the program when something the author believed must always be true turns out false. It quickly catches broken assumptions.
**Simple:** A vending machine that stops if the coin count goes negative, since that should never be possible.

### abort
**Meaning:** Deliberate termination after a fatal error or a failed internal check. On POSIX systems it raises SIGABRT, which can be caught to produce a core dump.
**Usage:** "The process aborts on startup when the license check fails; there's no graceful exit path."
**Related:** assertion, panic, core dump, exit code
**Plain:** Deliberately ending a program right away after a serious error or failed internal check. On Linux and Mac this sends a signal that can trigger a saved memory snapshot.
**Simple:** A pilot aborts a takeoff when a warning light flashes, stopping right on the runway.

### repro steps
**Meaning:** The exact sequence of actions and conditions needed to trigger a defect. Complete steps include data state, environment and timing, not just clicks.
**Usage:** "Please add the seed, the browser and the account state to the repro steps."
**Related:** minimal reproducer, deterministic repro, intermittent, bug report
**Plain:** The exact list of actions and conditions that makes a bug appear. Good steps also say what data existed, which device or setup was used and the timing, not just what was clicked.
**Simple:** "Open the app offline, tap Settings, then rotate the phone" — and the screen goes blank every time.

### minimal reproducer
**Meaning:** The smallest case that still exhibits the defect. Reducing a reproducer is the fastest way to isolate the cause.
**Usage:** "Reduce it to a minimal repro: I bet a five-line program shows the same thing."
**Related:** repro steps, bisection, test case
**Plain:** The smallest possible example that still shows the bug. Removing everything unrelated makes it much easier to find the cause.
**Simple:** A whole song plays a crackle. You cut it down to one second that still crackles, and the cause becomes obvious.

### correlation ID
**Meaning:** A value attached to every log line and message belonging to one logical operation, letting you stitch a request together across services. It must be propagated, never regenerated downstream.
**Usage:** "Search the correlation ID from the customer's error and you'll see all four hops."
**Related:** distributed tracing, span, structured logging, context propagation
**Plain:** A label attached to every record and message that belongs to one request, so you can follow it across many separate services. Each service passes the same label on instead of making a new one.
**Simple:** A coat check ticket number stays on your coat as it passes from desk to rack to returning attendant.

### stepping
**Meaning:** Debugger commands to advance execution by one statement, into the call at the cursor, or until the current call returns. Choosing the right step keeps a session short.
**Usage:** "Step out of this helper, the bug is not in there."
**Related:** breakpoint, debugger, call stack
**Plain:** Debugger commands that move a paused program forward: one line at a time, into the function being called, or out until the current function finishes.
**Simple:** Watching a video frame by frame, jumping into a flashback scene, or skipping ahead to where the flashback ends.

### software bug (bug, defect)
**Meaning:** A flaw in software that makes it behave differently from what was intended or specified, from a crash to a subtly wrong result. Bugs are reported, reproduced, fixed and ideally covered by a regression test.
**Usage:** "It's a bug in the date parsing; it treats midnight as the previous day."
**Related:** bug report, repro steps, regression test, debugger
**Plain:** A mistake in a program that makes it do the wrong thing, like crashing or giving a wrong answer.
**Simple:** A calculator that says 2 plus 2 is 5 has a bug.

### debug build vs release build (debug configuration, release configuration)
**Meaning:** A debug build disables optimisation and keeps symbols and assertions so code is easy to step through; a release build enables optimisation and strips checks for speed and size. Bugs can appear in only one of them.
**Usage:** "It only crashes in the release build, so the optimiser is probably exposing undefined behaviour."
**Related:** symbol file, assertion failure, compiler optimization, build variant
**Plain:** Programs are built in two styles: a slower one full of checks to help find mistakes, and a fast, slimmed-down one for real users.
**Simple:** A practice car with dual controls and sensors versus the same model sold to customers.

### infinite loop (endless loop)
**Meaning:** A loop whose exit condition is never met, so it runs forever, typically burning CPU or hanging the program. Some are intentional, like event loops and server main loops, but accidental ones are a classic bug.
**Usage:** "The worker is pegged at 100% CPU; looks like an infinite loop when the retry counter never increments."
**Related:** loop, hang, event loop, halting problem
**Plain:** A set of repeated steps that never stops because its stopping condition is never reached, often freezing the program.
**Simple:** A shampoo bottle saying "lather, rinse, repeat" with no limit: followed literally, you'd never leave the shower.

### printf debugging (print debugging, log debugging)
**Meaning:** Debugging by inserting temporary print or log statements to show values and execution order, instead of using an interactive debugger. It is quick and works where debuggers are awkward, such as remote, concurrent or production-like environments.
**Usage:** "I gave up on attaching the debugger and went printf debugging; the value is already null on the second call."
**Related:** debugger, logging, breakpoint, tracing
**Plain:** Finding mistakes in a program by making it print messages about what it is doing as it runs.
**Simple:** Leaving sticky notes at each step of a recipe to see where the cake went wrong.

### rubber duck debugging (rubber ducking)
**Meaning:** Explaining code line by line, out loud or in writing, to someone or something that need not understand it, such as a rubber duck. Articulating each step forces you to notice where your assumptions differ from what the code really does.
**Usage:** "Halfway through rubber ducking the bug to you I spotted it; the index starts at one."
**Related:** debugging, pair programming, code review, printf debugging (print debugging, log debugging)
**Plain:** Finding a mistake by explaining your work step by step to someone, or even a toy, until you notice the problem yourself.
**Simple:** Reading your essay aloud to your cat and suddenly hearing the sentence that makes no sense.
