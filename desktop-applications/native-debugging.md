# Native Debugging

### crash dump (minidump)
**Meaning:** A captured snapshot of process memory, threads, and modules at crash time for post-mortem analysis.
**Usage:** "Attach the crash dump; the stack will tell us more than the log."
**Related:** minidump, full dump, symbolization
**Plain:** A snapshot taken when a program crashes, capturing its memory, running tasks and loaded code. Developers study it later to find out why it crashed.
**Simple:** A game freezes and closes. It leaves behind a photo of its insides at that moment, which developers examine to find the cause.

### minidump
**Meaning:** A compact dump containing threads, modules, and selected memory, optionally escalating to full memory.
**Usage:** "Minidump with heap pages is our default customer upload."
**Related:** crash dump, MiniDumpWriteDump, heap dump
**Plain:** A small crash snapshot holding the running tasks, loaded code pieces and chosen parts of memory. It can optionally be expanded to include all memory.
**Simple:** Instead of filming the whole room after an accident, you take a few key photos: who was there and what was on the table.

### full dump
**Meaning:** A dump capturing the entire process address space, larger but maximally informative.
**Usage:** "A full dump caught the corrupted heap the minidump missed."
**Related:** minidump, heap analysis, !heap
**Plain:** A crash snapshot of a program's entire memory. It is much larger than a small snapshot but contains everything that might help explain the problem.
**Simple:** You film every corner of the room, not just a few photos. It takes ages to watch, but nothing is missed.

### MiniDumpWriteDump
**Meaning:** The Win32 API producing minidump files with selectable included data types.
**Usage:** "MiniDumpWriteDump runs from the unhandled-exception filter."
**Related:** minidump, exception filter, crash handling
**Plain:** A Windows function that saves a crash snapshot file. The developer chooses which kinds of information go into it.
**Simple:** A game is about to crash and calls a built-in Windows helper that saves a snapshot file for later study.

### unhandled exception filter
**Meaning:** The last-resort callback invoked when an exception would terminate the process, used to write dumps.
**Usage:** "Install the unhandled exception filter before creating any threads."
**Related:** MiniDumpWriteDump, SEH, crash reporting
**Plain:** A last-chance function a program sets up. It runs when an error is about to shut the program down, often to save a crash snapshot.
**Simple:** Right before a game closes from an error, a last-minute helper grabs a snapshot so developers can see what went wrong.

### structured exception handling (SEH)
**Meaning:** Windows' __try/__except mechanism for handling hardware/software exceptions with filters and handlers.
**Usage:** "SEH swallowed the access violation and logged the faulting address."
**Related:** VEH, exception filter, access violation
**Plain:** A Windows mechanism letting code mark a risky section and give handlers to catch errors there, including hardware faults, with a check deciding which handler responds.
**Simple:** A safety net hangs under one tricky trapeze move. When the performer slips there, the net catches them and the show goes on.

### vectored exception handling (VEH)
**Meaning:** Windows' callback chain consulted before SEH dispatch, used by debuggers and crash handlers.
**Usage:** "VEH lets our crash handler run before the default termination path."
**Related:** SEH, first-chance exception, exception filter
**Plain:** A Windows list of error-catching functions that get to look at an error before the usual error handlers do. Debugging tools and crash reporters use it.
**Simple:** Before the usual referee rules on a foul, a review official sees it first and can record it.

### first-chance exception
**Meaning:** An exception's initial delivery to debuggers/handlers before unwinding concludes it is unhandled.
**Usage:** "Ignore the first-chance exceptions; the debugger logs every one."
**Related:** VEH, second-chance exception, debugger
**Plain:** The first moment an error is reported, when debugging tools and handlers get to see it before it's known whether anything will handle it.
**Simple:** A ball rolls toward the goal. The goalkeeper sees it first and may still catch it; nothing is lost yet.

### second-chance exception
**Meaning:** An exception no handler claimed, at which point the process is terminating.
**Usage:** "The second-chance exception is where the dump must be written."
**Related:** first-chance exception, unhandled exception
**Plain:** An error that no handler caught. At this point the program is shutting down because of it.
**Simple:** No one caught the falling glass, and it's about to shatter. All that's left is taking a photo of what happened.

### access violation
**Meaning:** A fault from reading/writing invalid memory: the classic null/cuse-after-free crash signature.
**Usage:** "The access violation at 0x0 screams a null dereference."
**Related:** SEH, crash dump, fault address
**Plain:** A crash caused when a program tries to read or write memory it isn't allowed to use, such as an empty or already freed spot.
**Simple:** A game reaches for a save slot that was already deleted. Windows stops it immediately, and the game closes.

### stack unwinding
**Meaning:** Walking frames via unwind metadata to build a call stack for crashes, profiles, or exceptions.
**Usage:** "Stack unwinding needs .pdata/.eh_frame or frames vanish."
**Related:** frame pointer, DWARF, RtlVirtualUnwind
**Plain:** Working back through the chain of function calls in progress, using stored layout notes, to list how the program got to a crash, an error or a measurement point.
**Simple:** You retrace your steps after losing your keys: kitchen, then hall, then car, until you see the full path.

### frame pointer
**Meaning:** A register (RBP) chaining stack frames, omittable under optimization in favor of unwind tables.
**Usage:** "Optimized builds omit the frame pointer; samples rely on dwarf."
**Related:** stack unwinding, sampling profiler, DWARF
**Plain:** A processor storage spot that links each function call's workspace to the one before it. Optimized programs often drop it and rely on separate layout tables instead.
**Simple:** Each train car holds a hook to the car before it, so you can walk back to the engine car by car.

### DWARF (debug info format)
**Meaning:** The standard debug-info format in ELF/Mach-O binaries consumed by debuggers and profilers.
**Usage:** "Ship split DWARF and symbolicate customer stacks privately."
**Related:** PDB, dSYM, symbolication
**Plain:** A standard format for debugging information stored with programs on Linux and macOS. Debuggers and performance tools read it to link machine code back to the source code.
**Simple:** A crashed program says "failed at spot 4021." A hidden guide turns that into "line 12 of the save screen code."

### PDB (Program Database)
**Meaning:** Microsoft's debug-info file mapping addresses to source lines, types, and symbols for Windows binaries.
**Usage:** "Without the matching PDB the dump is just addresses and guesses."
**Related:** symbol server, DIA SDK, CodeView
**Plain:** Microsoft's separate debugging file for Windows programs. It translates raw memory addresses into source code lines, data types and function names.
**Simple:** A crash says "address 5F3A." With the matching guide file, it becomes "in the jump function, line 88."

### CodeView
**Meaning:** The debug-info format inside PDBs and PE debug directories linking binaries to their PDBs.
**Usage:** "CodeView GUID and age must match the PDB exactly."
**Related:** PDB, PE debug directory, RSDS
**Plain:** A Microsoft debugging-information format, used inside debug files and in a program's debug section, where it links each program to its matching debug file.
**Simple:** A program carries a tag pointing to the one guidebook written for it, so the right book is always found.

### RSDS record
**Meaning:** The PE debug record holding the PDB path, GUID, and age used to match symbols.
**Usage:** "The RSDS record in the EXE tells the symbol server which PDB to serve."
**Related:** CodeView, PDB, symbol matching
**Plain:** An entry inside a Windows program that names its matching debug file and stores a unique code and version count, used to find exactly the right debug file.
**Simple:** A coat-check stub lists the coat's number and a matching code, so the attendant returns your coat and no one else's.

### dSYM (macOS debug symbols)
**Meaning:** Apple's separate debug-symbol bundle pairing a UUID with DWARF symbolication data.
**Usage:** "Archive the dSYM for every release or future crashes stay anonymous."
**Related:** DWARF, UUID matching, symbolication
**Plain:** Apple's separate bundle of debugging information for an app. A unique ID ties it to one exact build, so crash addresses can be turned into readable code locations.
**Simple:** Each app release gets its own decoder booklet with a matching serial number. Lose the booklet, and crash reports stay unreadable.

### symbolication
**Meaning:** Translating raw addresses in stacks/dumps into functions, files, and lines using symbol files.
**Usage:** "Symbolication turned our crash report into a one-line bug."
**Related:** PDB, dSYM, stack unwinding
**Plain:** Turning the raw memory addresses in a crash report into function names, file names and line numbers, using the program's debugging files.
**Simple:** A crash report lists only number codes. After translating, it reads "crashed in loadSave, line 40," and the bug is clear.

### symbol server
**Meaning:** A repository (Microsoft's, internal) serving PDB/dSYM files matched by GUID/UUID to debuggers on demand.
**Usage:** "Point the debugger at the symbol server and reload the dump."
**Related:** PDB, _NT_SYMBOL_PATH, symbol store
**Plain:** A storage place, run by Microsoft or within a company, that hands debugging tools the exact matching debug files when asked, found by each file's unique ID.
**Simple:** A developer opens a crash report, and the debugging tool fetches the exact matching guide file from a shared library automatically.

### _NT_SYMBOL_PATH
**Meaning:** The environment variable listing symbol roots/servers debuggers search for PDBs.
**Usage:** "Set _NT_SYMBOL_PATH to our HTTPS symbol server in CI."
**Related:** symbol server, debugger configuration
**Plain:** A Windows setting, stored as an environment variable (a named value the system shares with programs), that lists the folders and servers debuggers search for debug files.
**Simple:** You give the debugging tool a list of places to look for guide files, and it checks each one in order.

### symbol store
**Meaning:** An organized, indexed collection of symbol files served over HTTP/file shares.
**Usage:** "Publish symbols to the symbol store before announcing the release."
**Related:** symstore.exe, symbol server, releases
**Plain:** An organized, indexed collection of debug files, shared over the web or a network folder, so tools can find the right file for each program version.
**Simple:** A library shelves every guidebook by edition code, so a librarian finds the exact one for your copy in seconds.

### symstore.exe
**Meaning:** Microsoft's tool adding symbol files to a symbol store with correct indexing.
**Usage:** "symstore.exe uploads the PDBs keyed by GUID and age."
**Related:** symbol store, PDB, publishing
**Plain:** Microsoft's tool for adding debug files to a symbol store, filing each one under the correct index so it can be found later.
**Simple:** After each release, a clerk files every guidebook on the library shelf under its exact edition code.

### stripped binary
**Meaning:** A release binary with symbol/debug info removed, requiring external symbol files for diagnosis.
**Usage:** "The stripped binary ships lean; symbols stay on the private server."
**Related:** symbolication, split debug info, release build
**Plain:** A released program with its debugging information removed. It is smaller, but separate debug files are needed to make sense of its crashes.
**Simple:** A game ships without its decoder notes to keep the download small. The developers keep the notes to read crash reports.

### split debug info
**Meaning:** Separating debug data from the shipped binary into companion files (PDB, dSYM, .debug).
**Usage:** "Split debug info keeps user downloads small and symbols private."
**Related:** stripped binary, PDB, dSYM
**Plain:** Keeping debugging information in separate companion files instead of inside the shipped program, such as Windows PDB files or Mac dSYM bundles.
**Simple:** The movie comes without the director's notes. The studio keeps those notes on its own shelf to explain any problems later.

### Windows Error Reporting (WER)
**Meaning:** Windows' built-in crash/queuing/reporting pipeline sending dumps and feedback to Microsoft and vendors.
**Usage:** "Windows Error Reporting delivered the dump before the user emailed us."
**Related:** WER local dumps, crash reporting, telemetry
**Plain:** Windows' built-in system that collects crash information, queues it, and sends crash snapshots and feedback to Microsoft and the app's makers.
**Simple:** A drawing app crashes. Windows quietly sends the crash snapshot to the app's makers, who see it before you complain.

### WER local dumps
**Meaning:** Registry-configured automatic dump capture for crashing processes, per-app or global.
**Usage:** "Enable WER local dumps on support machines to catch rare crashes."
**Related:** Windows Error Reporting, DumpFolder, full dump
**Plain:** A Windows setting, stored in the system's settings database, that automatically saves a crash snapshot on the computer whenever a program crashes, for one app or all.
**Simple:** A support laptop is set up so any crashing app leaves a snapshot file in a folder, ready for the help desk.

### LocalDumps registry key
**Meaning:** The HKLM Image File Execution Options key configuring dump type, folder, and count.
**Usage:** "The LocalDumps registry key writes full dumps to the support folder."
**Related:** WER local dumps, IFEO, registry
**Plain:** The entry in Windows' settings database that controls automatic crash snapshots: what kind to save, which folder to use and how many to keep.
**Simple:** A settings card says: "save full snapshots, put them in the Support folder, keep the last ten."

### Image File Execution Options (IFEO)
**Meaning:** Per-executable registry debug options (debugger attach, dumps, timing) under HKLM.
**Usage:** "IFEO options made the customer's exe dump itself on crash."
**Related:** LocalDumps registry key, debugger, silent-break
**Plain:** A place in Windows' settings database holding debugging options for one specific program, such as attaching a debugger, saving snapshots or timing behavior.
**Simple:** You set a note for one game only: "whenever this crashes, save a snapshot." Other programs are unaffected.

### silent process exit (IFEO monitor)
**Meaning:** IFEO-based monitoring capturing stacks/dumps when a process exits or hangs unexpectedly.
**Usage:** "Silent process exit captured the stack when the app vanished."
**Related:** IFEO, hang dumps, process monitoring
**Plain:** A Windows option that watches a program and saves its state or a snapshot when it suddenly closes without warning.
**Simple:** A music app keeps vanishing with no error. A watcher catches the moment it disappears and saves what it was doing.

### hang analysis
**Meaning:** Diagnosing a frozen, responsive-to-OS but not-to-user process by sampling/capturing stacks.
**Usage:** "Hang analysis showed the UI thread waiting on a lock."
**Related:** hang dump, sampled stacks, deadlocks
**Plain:** Investigating a program that is frozen to the user but still running, by capturing what each of its tasks is doing to find where it's stuck.
**Simple:** The app window won't respond. Peeking inside shows the main task waiting forever for a door another task is holding shut.

### hang dump (not responding dump)
**Meaning:** A dump taken from a hung process preserving thread states for deadlock analysis.
**Usage:** "Grab a hang dump from Task Manager before killing the app."
**Related:** hang analysis, Task Manager, minidump
**Plain:** A snapshot of a frozen program that records what each of its tasks was doing, so developers can find tasks stuck waiting on each other.
**Simple:** Before force-closing a frozen app, you take a snapshot. Later it shows two tasks each waiting for the other to move first.

### Task Manager dump (Create dump file)
**Meaning:** Windows Task Manager's on-demand process dump used by support workflows.
**Usage:** "Task Manager dump on the Details tab is support's first move."
**Related:** hang dump, minidump, support tooling
**Plain:** A Windows Task Manager option that saves a snapshot of a running program on request. Support teams often ask users for one.
**Simple:** A help desk asks you to right-click the frozen app in Task Manager and save a snapshot file to send them.

### sampled stack (sampling profiler)
**Meaning:** Periodic instruction-pointer samples attributed to stacks to estimate hot paths statistically.
**Usage:** "A sampled stack profile found the regex hotspot in an hour."
**Related:** sampling profiler, stack unwinding, flame graph
**Plain:** Recording, at regular intervals, which code a program is running and the chain of calls that led there. Counting these samples estimates where time is spent.
**Simple:** You check what a cook is doing every minute. Most checks find them chopping onions, so chopping takes the most time.

### sampling profiler
**Meaning:** A low-overhead profiler inferring hotspots from periodic samples rather than instrumentation.
**Usage:** "The sampling profiler runs in production with negligible distortion."
**Related:** sampled stack, instrumentation profiler, perf
**Plain:** A tool that finds which code uses the most time by checking the running program at regular intervals, instead of adding measuring code to it. It slows the program very little.
**Simple:** A coach glances at practice every few minutes and notices most glances catch players tying shoes, without stopping the practice.

### instrumentation profiler
**Meaning:** A profiler inserting probes/counters around functions for exact call counts and timings.
**Usage:** "The instrumentation profiler distorted timing enough to lie to us."
**Related:** sampling profiler, ETW, call counts
**Plain:** A tool that adds measuring code around functions to record exact call counts and times. The added code can itself slow the program and skew results.
**Simple:** A coach makes each player press a stopwatch at every drill. The counts are exact, but the pressing slows everyone down.

### flame graph
**Meaning:** A visualization of sampled stacks showing width proportional to time on each path.
**Usage:** "The flame graph made the JSON parser an unmissable red tower."
**Related:** sampled stack, stack collapse, Brendan Gregg profiles
**Plain:** A chart built from many quick snapshots of what a program was doing. Each bar's width shows how much time was spent in that chain of steps, so the slowest parts look widest.
**Simple:** A chart of your morning shows a huge wide block labeled "finding car keys". You instantly see where the time went.

### stack collapse (folded stacks)
**Meaning:** Text format listing stacks with sample counts, input to flame-graph generators.
**Usage:** "Export stack collapse from the profiler and render flames in CI."
**Related:** flame graph, sampling profiler
**Plain:** A plain text file listing each chain of program steps on one line with how many times it was seen. Chart tools read it to draw a flame graph (a time-width chart).
**Simple:** A tally sheet: "woke up, made coffee, spilled it: 12 times". Someone turns the tally into a picture later.

### ETW (Event Tracing for Windows)
**Meaning:** Windows' high-performance tracing infrastructure (providers, sessions, buffers) underpinning WPA/WPR.
**Usage:** "ETW captured kernel and app events in one timeline."
**Related:** WPA, WPR, providers
**Plain:** Built-in Windows machinery that records events from the system and from apps into fast memory buffers. Other Windows tools read these recordings to show what happened and when.
**Simple:** Every part of a house logs what it does in one shared diary: door opened, kettle on, lights off, each with a time.

### WPA (Windows Performance Analyzer)
**Meaning:** Microsoft's ETW trace viewer analyzing CPU, disk, GPU, and app events on timelines.
**Usage:** "WPA showed the disk queue saturating during save."
**Related:** ETW, WPR, performance analysis
**Plain:** A Microsoft program that opens Windows event recordings and lays them out on timelines, showing what the processor, disk, graphics chip and apps were doing at each moment.
**Simple:** You replay a security camera recording and see the hallway jammed with people exactly when the door got stuck.

### WPR (Windows Performance Recorder)
**Meaning:** Microsoft's one-click ETW recorder producing WPA-viewable traces.
**Usage:** "WPR with CPU+IO is support's standard first capture."
**Related:** WPA, ETW, tracing profiles
**Plain:** A Microsoft program that starts and stops a Windows event recording with one click. The saved recording can then be opened in Windows Performance Analyzer to study.
**Simple:** Press one big record button while the app acts slow, press stop, and send the recording to the helper.

### PerfView
**Meaning:** Microsoft's .NET-focused ETW viewer diagnosing GC, JIT, and threadpool behavior.
**Usage:** "PerfView proved the pause was GC, not native code."
**Related:** ETW, GC heap, .NET diagnostics
**Plain:** A Microsoft tool that reads Windows event recordings with a focus on .NET apps. It shows memory cleanup pauses, on-the-fly code preparation and background worker behavior.
**Simple:** A game stutters, and a replay tool shows the stutter happened exactly when the game paused to tidy up its memory.

### dotnet-trace / dotnet-dump
**Meaning:** .NET CLI tools capturing traces and heap dumps for managed desktop apps.
**Usage:** "dotnet-dump collect grabbed the heap before the OOM kill."
**Related:** PerfView, GC heap dump, SOS
**Plain:** Command-line tools for .NET apps. One records what the app does over time; the other saves a full snapshot of everything in the app's memory at a moment you choose.
**Simple:** One tool films the app while it runs; the other takes a photo of everything in its memory whenever you press the button.

### SOS debugger extension (.NET)
**Meaning:** The managed-debugging extension (!dumpheap, !threads) inside WinDbg/dotnet-dump.
**Usage:** "SOS !dumpheap -type pinned the leak to one event handler."
**Related:** dotnet-dump, PerfView, managed heap
**Plain:** An add-on for .NET debuggers that understands the app's automatically managed memory. It lists stored objects and running threads (parallel paths of work) so you can inspect them.
**Simple:** A magnifying lens for a messy toy box: it sorts and counts every toy so you spot the thousand identical blocks.

### managed heap dump
**Meaning:** A dump enriched with GC heap objects/types for .NET leak analysis.
**Usage:** "The managed heap dump showed ten thousand undisposed clients."
**Related:** SOS, dotnet-dump, GC roots
**Plain:** A memory snapshot of a .NET app that also records every stored object and its type. Developers use it to find objects that pile up and never go away.
**Simple:** A photo of your fridge with labels on every item reveals forty forgotten jars of the same pickles.

### GC roots
**Meaning:** Objects keeping the managed heap reachable (statics, stacks, handles) preventing collection.
**Usage:** "Follow the GC roots to find who anchors the leaked graph."
**Related:** SOS, managed heap dump, memory leak
**Plain:** The starting points, such as global values, running code and handles, that keep stored objects reachable. Anything reachable from them can't be cleaned up by the automatic memory cleaner.
**Simple:** A balloon stays in the room because a kid is still holding its string. Find the kid, and you know why it stays.

### native heap profiling
**Meaning:** Tracking native allocations by stack/site (UJA/UMDH, heaptrack, Instruments) to find leaks/growth.
**Usage:** "Native heap profiling attributed growth to the image cache."
**Related:** UMDH, heaptrack, leaks
**Plain:** Tracking memory a program requests directly, grouped by which code asked for it. This shows which part is leaking or keeps growing.
**Simple:** A shared kitchen logs who takes each container. The log shows one roommate grabbed fifty and never returned any.

### UMDH (User-Mode Dump Heap)
**Meaning:** Windows tool comparing heap snapshots over time to surface allocation growth by stack.
**Usage:** "UMDH diffs proved the leak was per-document, not per-session."
**Related:** native heap profiling, heap snapshots, !heap
**Plain:** A Windows tool that takes memory snapshots at different times and compares them. It shows which code paths requested memory that kept growing between snapshots.
**Simple:** Photograph your desk Monday and Friday. Comparing photos shows the mail pile grew, and whose mail it is.

### heaptrack (Linux)
**Meaning:** Allocation profiler recording malloc/free with backtraces for native Linux apps.
**Usage:** "heaptrack's flame graph indicted the string interning cache."
**Related:** native heap profiling, flame graph, valgrind
**Plain:** A Linux tool that records every time a program requests or releases memory, plus the chain of code that asked. It helps find leaks and growth.
**Simple:** A library logs every book borrowed and returned with the borrower's name, so missing books point straight to someone.

### Valgrind (Memcheck/Massif/Callgrind)
**Meaning:** Linux dynamic-analysis suite for memory errors, heap profiles, and call graphs.
**Usage:** "Valgrind found the use-after-free that only shipped on Linux."
**Related:** AddressSanitizer, memory errors, heaptrack
**Plain:** A set of Linux tools that run a program under close watch. They catch memory mistakes, measure how memory use grows, and map which parts of the code call which.
**Simple:** A driving instructor rides along and notes every rule broken, how much fuel was used, and which turns you took.

### AddressSanitizer (ASan)
**Meaning:** Compiler-instrumented runtime detecting buffer overflows and use-after-free with shadow memory.
**Usage:** "AddressSanitizer turned a heisenbug into a precise report."
**Related:** UBSan, TSan, memory safety
**Plain:** A compiler feature that adds checks to a program so it stops and reports when code writes past the end of a memory area or uses memory already released.
**Simple:** A shelf alarm beeps the moment someone puts a book past the shelf's end or grabs from a shelf already removed.

### UBSan (UndefinedBehaviorSanitizer)
**Meaning:** Runtime checks for undefined behavior: signed overflow, misaligned access, bad casts.
**Usage:** "UBSan halted the shift overflow in the codec before release."
**Related:** AddressSanitizer, sanitizers, UB
**Plain:** Checks added to a program that catch operations the language leaves undefined, such as numbers overflowing their range, misaligned memory reads or wrong type conversions, while it runs.
**Simple:** A calculator that stops and warns you when a number gets too big to fit, instead of quietly showing nonsense.

### ThreadSanitizer (TSan)
**Meaning:** Data-race detector instrumenting accesses to report unsynchronized concurrent use.
**Usage:** "ThreadSanitizer caught the race on the shared cache map."
**Related:** AddressSanitizer, data race, concurrency
**Plain:** A tool that adds checks to every memory access so it can report when two threads (parallel paths of work) touch the same data at once without coordinating.
**Simple:** Two people edit the same shopping list at once without talking. A referee shouts the moment both write on the same line.

### Instruments (macOS profiling)
**Meaning:** Apple's time-trace/allocation/leaks profiler suite for macOS and iOS apps.
**Usage:** "Instruments Time Profiler proved the hang was on the main thread."
**Related:** Time Profiler, Allocations, Leaks instrument
**Plain:** Apple's set of profiling tools for Mac and iPhone apps. They track where processing time goes, how memory is used and what memory leaks.
**Simple:** Like a stopwatch and a scale for an app: one shows which task took longest, the other shows how much it holds.

### Allocations instrument
**Meaning:** Instruments view tracking live/heap objects and growth by responsible category.
**Usage:** "The Allocations instrument spiked every time a tab opened."
**Related:** Instruments, leaks, heap growth
**Plain:** A view in Apple's Instruments that tracks objects currently in memory and how memory use grows, grouped by what kind of thing requested it.
**Simple:** Every time you open a new browser tab, a counter shows which feature asked for more memory and how many items it holds now.

### Leaks instrument
**Meaning:** Instruments analysis finding unreachable-but-unfreed (leaked) allocations over time.
**Usage:** "Leaks flagged the per-window controller retained by a notification."
**Related:** Allocations instrument, retain cycles, MRR/ARC
**Plain:** A check in Apple's Instruments that finds memory a program still holds but can no longer reach, so it can never be released.
**Simple:** Balloons with no strings drift to the ceiling. Nobody can grab them, so they just keep piling up.

### retain cycle (memory leak, Apple)
**Meaning:** A reference loop (often closure capturing self strongly) keeping objects alive forever under ARC.
**Usage:** "The retain cycle was the closure capturing self in the callback."
**Related:** ARC, Leaks instrument, object graph
**Plain:** Two or more objects hold strong references to each other, often through a saved block of code that references its owner. Apple's automatic counting then never frees them.
**Simple:** Two friends each refuse to leave the party until the other leaves first. Both stay forever.

### ARC (Automatic Reference Counting)
**Meaning:** Objective-C/Swift compile-time inserting retain/release calls managing object lifetimes.
**Usage:** "ARC freed the pattern but retain cycles still leak politely."
**Related:** retain cycle, strong/weak references
**Plain:** A Swift and Objective-C feature where the compiler adds code that counts how many things use each object. When the count reaches zero, the object is freed.
**Simple:** A library book counts its borrowers. When the last borrower returns it, the book goes back to storage.

### lldb (macOS/Linux debugger)
**Meaning:** The LLVM debugger standard on Apple platforms and cross-platform native debugging.
**Usage:** "lldb's backtrace on crash re-runs the exact customer failure."
**Related:** gdb, DWARF, breakpoint
**Plain:** A debugger (a tool for pausing and inspecting running programs) from the LLVM project. It is the standard on Apple platforms and also works for native programs elsewhere.
**Simple:** You pause a game mid-crash, freeze time, and look at exactly which steps led to the character falling through the floor.

### gdb (GNU Debugger)
**Meaning:** The classic open-source debugger for native Linux/C/C++ applications.
**Usage:** "gdb batch mode extracts the core stack in CI overnight."
**Related:** lldb, core dump, backtrace
**Plain:** A long-standing free debugger (a tool for pausing and inspecting running programs) for programs written in C or C++ that run directly on Linux.
**Simple:** Like pausing a video frame by frame to see exactly when the magic trick goes wrong.

### WinDbg
**Meaning:** Microsoft's kernel/user-mode debugger and primary consumer of Windows dumps.
**Usage:** "Open the minidump in WinDbg and !analyze -v does the first pass."
**Related:** !analyze, symbol server, SOS
**Plain:** Microsoft's debugger for both Windows apps and the core of Windows itself. It is the main tool for opening Windows crash snapshots.
**Simple:** A detective opens the box of photos taken right as the crash happened and walks through every clue.

### !analyze -v (WinDbg)
**Meaning:** WinDbg's automated crash-summary command classifying faults, stacks, and probable causes.
**Usage:** "!analyze -v pointed straight at the freed-list corruption."
**Related:** WinDbg, crash dump, heap corruption
**Plain:** A WinDbg command that automatically reads a crash snapshot and writes a summary: what kind of failure it was, the chain of code involved, and the likely cause.
**Simple:** A mechanic plugs a scanner into a broken car and gets a printed note: "probably the fuel pump".

### !heap (WinDbg heap analysis)
**Meaning:** WinDbg extension inspection of NT heap segments, allocations, and corruption.
**Usage:** "!heap -p -a on the faulting address showed the overwritten header."
**Related:** heap corruption, full dump, UMDH
**Plain:** A WinDbg command for inspecting Windows memory pools: the regions, individual memory requests, and signs that their bookkeeping has been damaged.
**Simple:** A warehouse inspector checks every shelf and label, spotting the box whose label was scribbled over.

### heap corruption
**Meaning:** Metadata/user data overwriting allocator structures, crashing later at a distance from the bug.
**Usage:** "Heap corruption surfaced three calls after the actual overflow."
**Related:** !heap, AddressSanitizer, page heap
**Plain:** A bug writes over the bookkeeping the memory manager keeps, so the program crashes later, far from the code that caused the damage.
**Simple:** Someone smudges a page number in a book. Readers get lost chapters later, nowhere near the smudge.

### page heap (Windows diagnostics)
**Meaning:** A debug heap placing guard pages around allocations to fault immediately on overflow.
**Usage:** "Page heap turned a delayed corruption into an instant fault."
**Related:** heap corruption, gflags, application verifier
**Plain:** A Windows debugging mode that places blocked memory pages around each memory request. Writing past the end hits the blocked page and crashes immediately, right at the bug.
**Simple:** Putting an electric fence right behind each parking spot: a car that rolls too far trips it immediately.

### Application Verifier
**Meaning:** Microsoft's runtime verifier enabling heap/security/code checks per application.
**Usage:** "Application Verifier with page heap reproduced the crash in minutes."
**Related:** page heap, gflags, reliable debugging
**Plain:** A Microsoft tool that turns on extra runtime checks for one chosen program, such as memory checks and security checks, to catch hidden mistakes.
**Simple:** A strict inspector follows one chef around the kitchen all day, calling out every unsafe move instantly.

### gflags (Global Flags)
**Meaning:** Windows tool enabling debug settings (page heap, show loader snaps) per image/system.
**Usage:** "gflags +hpa enabled page heap for the support repro."
**Related:** Application Verifier, page heap, loader snaps
**Plain:** A Windows tool that turns on debugging settings for one program or the whole system, such as extra memory checks or detailed logs of loading shared code.
**Simple:** A settings panel with secret switches: flip one, and only your chosen app starts showing extra warnings.

### loader snaps
**Meaning:** Verbose dynamic-linker logging (gflags +sls) tracing DLL load/search behavior.
**Usage:** "Loader snaps revealed the side-by-side DLL shadowing."
**Related:** gflags, DLL search, load failures
**Plain:** Detailed logging from Windows' program loader showing where it searches for shared code libraries and which one it actually loads.
**Simple:** A delivery driver writes down every address tried before finding the house, revealing they went to the wrong street first.

### core dump (Linux/Unix)
**Meaning:** A post-crash image of process memory written by the kernel for debugger analysis.
**Usage:** "The core dump opened in gdb with full symbols attached."
**Related:** gdb, coredumpctl, ulimit -c
**Plain:** A file the operating system writes when a program crashes, containing a copy of its memory at that moment so a debugger can examine it later.
**Simple:** A snapshot of a desk at the exact moment the coffee spilled, kept so you can study what caused it.

### coredumpctl
**Meaning:** systemd's tool listing, retrieving, and inspecting stored core dumps on Linux.
**Usage:** "coredumpctl info shows the truncated stack instantly."
**Related:** core dump, systemd-coredump, backtrace
**Plain:** A Linux command, part of systemd (the system that starts and manages services), that lists saved crash snapshots and lets you fetch or inspect them.
**Simple:** A lost-and-found clerk: ask for yesterday's crashed app, and they hand you its saved snapshot.

### systemd-coredump
**Meaning:** The systemd service capturing and storing core dumps centrally for inspection.
**Usage:** "systemd-coredump limits kept a runaway app from filling the disk."
**Related:** coredumpctl, core dump, limits
**Plain:** A Linux service that catches crash snapshots from crashing programs and stores them in one central place for later inspection.
**Simple:** A city tow lot collects every broken-down car in one place so mechanics can check them later.

### apport / whoopsie (Ubuntu crash reporting)
**Meaning:** Ubuntu's automatic crash detection/reporting stack forwarding dumps to vendors/Launchpad.
**Usage:** "Apport filed the crash with the binary package version attached."
**Related:** core dump, crash reporting, vendor intake
**Plain:** Ubuntu's built-in crash handling: it notices when a program crashes and sends the crash details to the software's makers or Ubuntu's bug tracker.
**Simple:** Your app crashes, and a small window asks, "Send a report to the makers?" You click yes.

### crashpad (Chromium crash handler)
**Meaning:** Chromium's cross-platform crash-collection handler writing minidumps and uploading reports.
**Usage:** "Crashpad captured the GPU process death Electron couldn't see."
**Related:** minidump, Breakpad, exception handler
**Plain:** Chromium's crash handler. When a program crashes, it writes a small crash snapshot and uploads a report, on several operating systems.
**Simple:** A flight recorder in a browser: when one part crashes, it saves what happened and mails it home.

### Breakpad (legacy Chromium crash reporting)
**Meaning:** Google's predecessor to Crashpad for cross-platform minidump capture and symbolication.
**Usage:** "Breakpad's symbol format still feeds some legacy pipelines."
**Related:** Crashpad, minidump, symbolication
**Plain:** Google's older crash-reporting tool that came before Crashpad. It captured small crash snapshots across platforms and turned raw addresses back into readable code names.
**Simple:** A game crashes and a small note of where it stopped is saved; later a lookup list turns its number codes into readable names.

### Sentry / crash reporting SDK (desktop)
**Meaning:** Third-party in-app crash capture/upload/symbolication services integrated into desktop apps.
**Usage:** "Sentry grouping collapsed ten thousand dupes into one ticket."
**Related:** crashpad, minidump, symbolication
**Plain:** Outside services added to desktop apps that catch crashes, upload them, and turn raw crash data into readable code names and locations.
**Simple:** A smoke detector that, when your toast burns, also texts the landlord exactly which kitchen and which toaster.

### symbol upload (crash pipeline)
**Meaning:** Publishing per-release PDB/dSYM/sym files so incoming dumps symbolicate server-side.
**Usage:** "Symbol upload runs before the release is announced, always."
**Related:** symbol server, symbolication, dSYM
**Plain:** For each release, publishing the files that map raw memory addresses back to function names, so crash reports arriving at a server become readable.
**Simple:** Before sending out a cipher message, you leave the decoder key at headquarters so incoming notes can be read.

### stack symbolication pipeline
**Meaning:** The automated server flow indexing symbols and resolving raw crash stacks to source.
**Usage:** "The stack symbolication pipeline tags releases by version automatically."
**Related:** symbol upload, crash reporting, grouping
**Plain:** An automated server process that stores symbol files (address-to-name maps) and uses them to turn raw crash data into readable lines of source code.
**Simple:** A mailroom automatically translates every foreign-language letter using its stored dictionaries before handing it over.

### crash grouping / fingerprinting
**Meaning:** Clustering dumps by normalized stack/hash so one bug becomes one issue.
**Usage:** "Crash grouping fingerprinted by top non-framework frames."
**Related:** deduplication, symbolication, issue tracking
**Plain:** Grouping crash reports by a cleaned-up summary of their code path, so many reports caused by the same bug show up as one issue.
**Simple:** A teacher stacks ten thousand identical complaint notes into one pile labeled "broken water fountain".

### regression detection (crash rates)
**Meaning:** Statistical alerting when a version's crash-free rate degrades versus baseline.
**Usage:** "Regression detection halted rollout before the weekend spike."
**Related:** staged rollout, telemetry, crash-free users
**Plain:** Automatic alerts that fire when a new version's share of crash-free sessions drops noticeably compared with earlier versions.
**Simple:** A shop notices far more returns this week than usual and pauses selling the new toaster model.

### crash-free users rate
**Meaning:** The headline release metric: proportion of active users with zero crashes in a window.
**Usage:** "Crash-free users dipped after the GPU driver update, not ours."
**Related:** regression detection, metrics, staged rollout
**Plain:** The share of active users who had no crashes during a given time period. It is the main number teams watch for a release's stability.
**Simple:** Out of every hundred players this week, how many played without the game ever closing on them?

### hang rate (not-responding rate)
**Meaning:** Sessions scoring as hung/not-responding, tracked alongside crashes for desktop quality.
**Usage:** "Hang rate spiked on the low-end VMs with software rendering."
**Related:** hang analysis, not responding, WER
**Plain:** How often app sessions freeze and stop responding, tracked next to crash counts as a measure of a desktop app's quality.
**Simple:** Counting how often a game freezes for players, not just how often it closes.

### not responding (Windows hung window)
**Meaning:** Windows' ghosted-title state after a UI thread ignores input beyond the timeout.
**Usage:** "Not responding in Task Manager means the message pump is starved."
**Related:** message loop, hang analysis, ghost window
**Plain:** The Windows state where a window's title bar shows "Not Responding" and dims because the app stopped handling clicks and keys for too long.
**Simple:** You click a frozen app and its window turns pale, with "Not Responding" added to its title.

### ghost window
**Meaning:** Windows' frozen placeholder window drawn for a hung GUI thread.
**Usage:** "The ghost window is Windows admitting the UI thread is wedged."
**Related:** not responding, hang dump, message loop
**Plain:** A frozen stand-in window Windows draws in place of an app that stopped responding, so you can still move or close it.
**Simple:** A cardboard cutout of a shopkeeper stands at the counter while the real one is stuck in the back.

### deadlock detection (native)
**Meaning:** Finding lock-order cycles keeping threads blocked forever, via dumps, TSan, or lock tracing.
**Usage:** "Deadlock detection in the dump showed AB-BA ordering instantly."
**Related:** TSan, hang analysis, lock ordering
**Plain:** Finding threads (parallel paths of work) stuck forever because each waits for a lock another holds, in a circle. Crash snapshots, special checkers or lock logs reveal it.
**Simple:** Two cars meet on a one-lane bridge, each waiting for the other to back up. Someone looks down and spots the standoff.

### lock ordering (deadlock prevention)
**Meaning:** A global acquisition order ruling out circular waits between locks.
**Usage:** "Documented lock ordering ended our two famous deadlocks."
**Related:** deadlock detection, mutex discipline, concurrency
**Plain:** A rule that every part of a program must grab shared locks in the same fixed order. This makes circular waiting, and so deadlock, impossible.
**Simple:** Everyone agrees to pick up the fork before the knife. Nobody ends up holding one while waiting for the other.

### spin lock / busy wait diagnosis
**Meaning:** Recognizing threads burning CPU waiting instead of sleeping, via samples and perf counters.
**Usage:** "Busy-wait diagnosis traced the 100% core to a spin-down bug."
**Related:** sampling profiler, CPU profiling, ETW
**Plain:** Spotting threads (parallel paths of work) that keep the processor busy while just waiting, instead of resting until needed, using samples and hardware counters.
**Simple:** A kid asks "are we there yet?" every second of the trip instead of napping until arrival.

### CPU profiling (native)
**Meaning:** Attributing execution time to functions/threads via sampling, instrumentation, or ETW counters.
**Usage:** "CPU profiling proved idle threads, not the kernel, ate the battery."
**Related:** sampling profiler, ETW, WPA
**Plain:** Measuring which functions and threads (parallel paths of work) use processor time, by taking frequent samples, adding timers to code, or reading system counters.
**Simple:** Checking a phone's battery screen to see which app ate most of the charge today.

### I/O profiling (native)
**Meaning:** Tracing reads/writes, queues, and latency to locate disk-bound stalls (ETW/WPA, iostat, Instruments IO).
**Usage:** "I/O profiling blamed antivirus scanning, repeatedly."
**Related:** WPA, ETW, Instruments
**Plain:** Recording disk reads and writes, waiting lines and delays to find where a program stalls because it is waiting on storage.
**Simple:** Watching a checkout line shows the store is slow because everyone waits at one scanner, not because of the cashiers.

### GPU profiling (desktop)
**Meaning:** Measuring draw calls, shader time, and present stalls for rendered UI/games.
**Usage:** "GPU profiling showed the compositor waiting on a fence."
**Related:** rendering, ETW GPU, overdraw
**Plain:** Measuring how a graphics-heavy app or game uses the graphics chip: how many drawing requests it sends, how long effects take, and when showing frames stalls.
**Simple:** Timing each step of painting a mural to see that the slow part is waiting for paint to dry.

### memory profiler (native, general)
**Meaning:** Tools measuring allocation, retention, and native/managed heap growth over time.
**Usage:** "The memory profiler screenshot went straight into the bug."
**Related:** native heap profiling, managed heap dump, leaks
**Plain:** Tools that measure how much memory a program asks for, how much it keeps, and how its memory use grows over time.
**Simple:** A bathroom scale for an app, weighed every hour, showing it gets heavier the longer it runs.

### allocation profiling
**Meaning:** Sampling/recording allocation sites and sizes to find churn and growth drivers.
**Usage:** "Allocation profiling cut per-keystroke garbage by ninety percent."
**Related:** native heap profiling, GC profiling, sampling
**Plain:** Recording where in the code memory is requested and how much, to find parts that create lots of short-lived data or keep growing.
**Simple:** Counting how many paper cups the office uses, and finding one coffee machine burns through a cup per sip.

### GC profiling (.NET desktop)
**Meaning:** ETW/dotnet counters for allocation rates, collections, pause times, and large-object heap.
**Usage:** "GC profiling exposed the LOH churn from image decoding."
**Related:** PerfView, dotnet-trace, managed heap
**Plain:** Measuring a .NET app's automatic memory cleanup: how fast it creates objects, how often cleanup runs, how long it pauses the app, and use of the big-object area.
**Simple:** Tracking how often a janitor stops the whole office to clean, and how long everyone waits each time.

### large object heap (LOH)
**Meaning:** The .NET GC region for big objects, prone to fragmentation and expensive compaction.
**Usage:** "LOH fragmentation grew RSS while live data stayed flat."
**Related:** GC profiling, fragmentation, heap dump
**Plain:** A separate memory area in .NET for very big objects. It tends to fill with unusable gaps, and tidying it is slow.
**Simple:** A parking lot just for buses: when buses leave unevenly, awkward gaps appear, and rearranging them takes forever.

### fragmentation (memory)
**Meaning:** Free memory scattered into unusable gaps, inflating footprint despite low live data.
**Usage:** "Fragmentation, not leaks, explained the steady RSS climb."
**Related:** heap analysis, LOH, allocator behavior
**Plain:** Free memory is split into many small scattered gaps that are too small to use, so a program takes up more memory than its actual data needs.
**Simple:** A bookshelf with small gaps everywhere: lots of empty space in total, but no spot wide enough for a new big book.

### memory leak (native desktop)
**Meaning:** Allocations becoming unreachable yet never unreclaimed, growing footprint over uptime.
**Usage:** "The memory leak was one forgotten free per document import."
**Related:** native heap profiling, UMDH, Leaks instrument
**Plain:** A program requests memory, loses track of it and never releases it. The program's memory use keeps growing the longer it runs.
**Simple:** Every time you open a letter you drop the envelope on the floor. After a month, you can't see the floor.

### double free
**Meaning:** Freeing the same allocation twice, corrupting allocator metadata and crashing unpredictably.
**Usage:** "Double free under ASan named the second free site exactly."
**Related:** heap corruption, AddressSanitizer, ownership
**Plain:** Releasing the same piece of memory twice. This damages the memory manager's bookkeeping and can make the program crash in unpredictable ways.
**Simple:** Returning the same library book twice confuses the records, so later someone else's checkout goes wrong.

### use-after-free
**Meaning:** Accessing memory after release: a stale pointer dereference or callback into dead objects.
**Usage:** "Use-after-free on the cancelled download explained the flaky crash."
**Related:** AddressSanitizer, lifetime bugs, dangling pointers
**Plain:** Code keeps using memory after it was released, through an outdated pointer (a saved memory address) or a callback into an object that no longer exists.
**Simple:** You mail a letter to a friend's old apartment after they moved out. A stranger living there now opens it.

### dangling pointer
**Meaning:** A pointer to freed/repurposed memory retained past the object's lifetime.
**Usage:** "The dangling pointer in the timer callback bit only under load."
**Related:** use-after-free, object lifetime, weak references
**Plain:** A pointer (a saved memory address) that is still kept after the thing it pointed to was released or reused for something else.
**Simple:** Keeping a hotel room key after checkout. The door now opens onto another guest's room.

### null dereference
**Meaning:** Dereferencing a null pointer, typically misunderstanding optional/empty states.
**Usage:** "Null dereference at 0x8 is the empty-selection path."
**Related:** access violation, crash analysis
**Plain:** A program follows a pointer (a saved memory address) that points to nothing, usually because the code forgot a value could be empty.
**Simple:** Following directions to "the house on no street". You arrive nowhere and the trip ends in a crash.

### stack overflow (crash)
**Meaning:** Exhausting the call stack via deep/unbounded recursion, guarded by guard pages.
**Usage:** "Stack overflow from recursive-descent on crafted input was the fuzz find."
**Related:** recursion depth, guard page, crash dump
**Plain:** A program crashes because function calls nest too deep, often from a function calling itself without end, until the space for tracking calls runs out.
**Simple:** Stacking plates one on another forever. Eventually the stack hits the ceiling and the whole pile falls.

### guard page (stack protection)
**Meaning:** A no-access page at the stack limit converting overflow into a catchable fault.
**Usage:** "The guard page fired before corruption could spread."
**Related:** stack overflow, SEH, memory protection
**Plain:** A blocked page of memory placed at the edge of the call-tracking area. Going past it causes an immediate, catchable error instead of silent damage.
**Simple:** A tripwire at the cliff edge rings a bell before anyone actually falls off.

### stack smashing / canaries
**Meaning:** Compiler-inserted stack cookies detecting buffer overwrites before return addresses are used.
**Usage:** "Stack canaries killed the exploit and left a clean abort."
**Related:** buffer overflow, fortify, security mitigations
**Plain:** The compiler places a secret value (a canary) next to each function's return information. If code writing past a memory area changes it, the program stops before using that damaged information.
**Simple:** A thin paper seal on a jar lid. If it's torn when you check, you don't trust what's inside.

### buffer overflow (native)
**Meaning:** Writing past an allocation corrupting adjacent data, metadata, or return addresses.
**Usage:** "Buffer overflow fuzzing hardened the image decoder for good."
**Related:** ASan, stack canaries, exploitation
**Plain:** Code writes past the end of a reserved memory area, damaging neighboring data, bookkeeping, or the addresses a function will return to.
**Simple:** Pouring a big drink into a small cup: it spills over and soaks the papers next to it.

### integer overflow (native crash/security)
**Meaning:** Arithmetic exceeding range, wrapping sizes into undersized allocations.
**Usage:** "Integer overflow in the size calc caused the tiny allocation."
**Related:** buffer overflow, UBSan, validation
**Plain:** A calculation gets too big for its number type and wraps around to a small value. A size computed this way can reserve far too little memory.
**Simple:** A car's odometer rolls from 999999 to 000000, so a long trip looks like no distance at all.

### fuzzing (desktop native parsers)
**Meaning:** Mutational testing of file/network parsers hunting crashes before attackers do.
**Usage:** "Fuzzing the project loader for a week found three crashes."
**Related:** libFuzzer, corpus, AddressSanitizer
**Plain:** Automatically feeding a program's file or network readers huge numbers of slightly altered inputs to find crashes before attackers do.
**Simple:** Testing a vending machine by inserting thousands of bent, sticky and odd coins to see which ones jam it.

### libFuzzer
**Meaning:** LLVM's coverage-guided fuzzer harnessing in-process parsers with sanitizers.
**Usage:** "libFuzzer grew the corpus until the decoder confessed."
**Related:** fuzzing, coverage-guided, ASan
**Plain:** A fuzzer from the LLVM project that runs inside the same program as the code it tests. It tracks which code each input reaches and pairs with crash-catching checks.
**Simple:** A robot tries endless odd coins on a vending machine, keeping any coin that reaches a new part of the machine.

### coverage-guided fuzzing
**Meaning:** Fuzzing steered by new-code-coverage feedback to reach deeper paths.
**Usage:** "Coverage-guided fuzzing beat random mutation by orders."
**Related:** libFuzzer, corpus minimization
**Plain:** Fuzzing that keeps and builds on inputs that reach code not reached before, so testing works its way deeper into the program.
**Simple:** Exploring a maze by remembering each path that reached a new room, then branching out from there.

### minimizer (fuzz corpus)
**Meaning:** Reducing crashing inputs to the smallest reproducer preserving the fault.
**Usage:** "The minimizer shrank the crash file to eleven bytes."
**Related:** fuzzing, reproducers, triage
**Plain:** A tool that shrinks an input that causes a crash down to the smallest version that still causes the same crash.
**Simple:** A long recipe ruins the cake. You remove steps one by one until only the single bad step remains.

### hang reproduction (deterministic replay)
**Meaning:** Dedicated capture/replay of thread schedules to reproduce intermittent hangs/races.
**Usage:** "Deterministic replay finally reproduces the Monday-morning hang."
**Related:** race reproduction, recordings, debugging
**Plain:** Recording the exact order in which parallel threads ran, then replaying it so a hang or timing bug that happens only rarely appears every time.
**Simple:** Recording every player's moves in a board game so you can replay the exact game where pieces got stuck.

### deterministic replay debugging
**Meaning:** Record-and-replay execution (rr, TTD) letting debuggers run backward and repeat flakes.
**Usage:** "Deterministic replay debugging watched the race happen frame by frame."
**Related:** Time Travel Debugging (TTD), rr, WinDbg
**Plain:** Recording a program's run so a debugger can replay it exactly, step backward in time, and repeat bugs that only sometimes show up.
**Simple:** Rewinding a sports replay to watch the exact moment the ball went wrong, as many times as you like.

### Time Travel Debugging (TTD)
**Meaning:** Microsoft's WinDbg record/replay extension for reverse native debugging of traces.
**Usage:** "TTD stepped backward from the corrupted write to its origin."
**Related:** deterministic replay debugging, WinDbg
**Plain:** Microsoft's record-and-replay feature for WinDbg. It records a program's run so you can step backward through it to find where things went wrong.
**Simple:** Rewinding a cooking video from the burnt cake back to the moment the oven was set too hot.

### rr (reverse record-replay debugger)
**Meaning:** The Linux record/replay tool enabling reversible debugging of native processes.
**Usage:** "rr replayed the flaky race identically, ten times in a row."
**Related:** deterministic replay debugging, gdb scripting
**Plain:** A Linux tool that records a native program's run so it can be replayed exactly, including stepping backward while debugging.
**Simple:** Recording a dice game so the same rolls happen in the same order every time you rewatch it.

### core file size limits (ulimit -c)
**Meaning:** Kernel/user limits deciding whether and how completely dumps are written.
**Usage:** "ulimit -c 0 silently explained our missing Linux cores."
**Related:** core dump, coredumpctl, disk space
**Plain:** System and user settings that decide whether a crash snapshot gets written at all, and how large it can be.
**Simple:** A camera set to zero storage takes no photos, so after the accident there's nothing to look at.

### apport limits / dump throttling
**Meaning:** System crash collectors throttling frequency/size to prevent disk exhaustion by crash loops.
**Usage:** "Crash throttling hid the loop until we raised the limit locally."
**Related:** systemd-coredump, core limits, crash loops
**Plain:** Crash-collecting services limiting how often and how large crash snapshots are saved, so a program crashing over and over can't fill up the disk.
**Simple:** A mailbox takes only a few complaint letters a day, so one angry neighbor can't bury it.

### crash loop (startup crash loop)
**Meaning:** A failure at launch repeating every start, often from corrupted persisted state.
**Usage:** "The crash loop was bad state, so clearing the profile fixed it."
**Related:** corrupted state, safe mode, recovery
**Plain:** A program crashes right at launch every time it starts, often because saved data such as settings or a cache got damaged.
**Simple:** A music app opens, chokes on a damaged playlist file, and closes. Every reopen does exactly the same.

### corrupted local state recovery
**Meaning:** Detecting and quarantining invalid preferences/caches after crash-looping updates.
**Usage:** "Corrupted local state recovery renames the bad profile and boots clean."
**Related:** crash loop, safe mode, data migration
**Plain:** An app notices its saved settings or cached data are damaged after repeated crashes, sets them aside, and starts again with clean ones.
**Simple:** A game sees its save file keeps crashing it, moves the file aside, and starts with fresh settings.

### safe mode (app troubleshooting)
**Meaning:** A degraded launch skipping extensions/caches/hardware paths to isolate faults.
**Usage:** "Safe mode proved the crash was a broken plugin, not core code."
**Related:** crash loop, plugin isolation, diagnostics
**Plain:** Starting an app in a reduced mode that skips add-ons, cached data and special hardware use, to find which part causes a problem.
**Simple:** A browser starts with all extensions turned off. If it stops crashing, one extension is to blame.

### launch diagnostics (verbose startup logging)
**Meaning:** Structured early-startup logs identifying slow/failing init steps before UI appears.
**Usage:** "Launch diagnostics blamed the font cache rebuild, not the network."
**Related:** startup profiling, ETW, logging
**Plain:** Detailed, organized logs written during an app's earliest startup steps, before any window appears, showing which setup step is slow or fails.
**Simple:** A pilot's checklist with times written next to each step reveals the plane waits ages on the fuel check.

### startup profiling
**Meaning:** Timing each initialization stage to attack cold-start latency systematically.
**Usage:** "Startup profiling moved three seconds of imports off the hot path."
**Related:** launch diagnostics, ETW, lazy loading
**Plain:** Timing each setup step that runs when an app starts so you can find and shrink the slowest ones.
**Simple:** Timing your morning routine shows breakfast takes longer than showering, so you prep breakfast the night before.

### lazy loading (startup)
**Meaning:** Deferring heavy modules/plugins until first real use to speed launch.
**Usage:** "Lazy loading made cold start feel instant."
**Related:** startup profiling, plugin loading, initialization order
**Plain:** Holding off on loading big parts of an app, such as add-ons, until they are actually needed, so the app starts faster.
**Simple:** A camper packs the tent first and unpacks the fishing gear only when reaching the lake.

### delayed initialization (hang pattern)
**Meaning:** Blocking the UI thread on initialization that belongs on a background worker with progress.
**Usage:** "Delayed initialization belonged behind the splash screen async."
**Related:** hang analysis, main-thread blocking, async init
**Plain:** A cause of freezes: setup work runs on the main thread that handles the screen, when it belongs in a background worker that shows progress.
**Simple:** A shop owner closes the front door to count stock, instead of asking a helper to count in the back.

### main-thread blocking (UI freeze)
**Meaning:** Long synchronous work on the UI/message thread freezing input and repaint.
**Usage:** "Main-thread blocking showed up as the five-second beachball."
**Related:** hang analysis, message loop, async work
**Plain:** Long work done on the thread that handles clicks and screen drawing, so the window can't react or redraw until that work finishes.
**Simple:** The only waiter stops to wash every dish. Nobody gets served or seated until the sink is empty.

### beachball (macOS spinning wait cursor)
**Meaning:** macOS's spinning-pinwheel indicating a busy/not-responding main thread.
**Usage:** "The beachball means sample the main thread before force-quitting."
**Related:** hang analysis, Instruments, main-thread blocking
**Plain:** The spinning rainbow cursor on a Mac, shown when an app's main thread is busy and not responding.
**Simple:** You click a frozen Mac app and the arrow turns into a spinning rainbow wheel.

### wait chain analysis (Windows)
**Meaning:** Tracing which thread/resource a hung thread waits on (WCT) to find deadlock owners.
**Usage:** "Wait chain analysis named the RPC thread holding our lock."
**Related:** deadlock detection, hang dump, WCT
**Plain:** Following which thread or resource a frozen thread is waiting on, then what that one waits on, to find who holds things up in a deadlock.
**Simple:** Tracing a traffic jam car by car until you find the stalled truck at the front.

### WCT (Wait Chain Traversal)
**Meaning:** The Windows API reconstructing cross-process wait chains for hung-thread diagnosis.
**Usage:** "WCT walked from our UI thread to the stuck service call."
**Related:** wait chain analysis, hang analysis
**Plain:** A Windows feature that rebuilds the chain of what each stuck thread is waiting on, even across different programs, to help diagnose freezes.
**Simple:** Asking each person in a stuck queue who they are waiting for, until you reach the one holding everything up.

### thread dump (native)
**Meaning:** All thread stacks at an instant for hang/deadlock/live-lock diagnosis without crashing.
**Usage:** "A thread dump while hung is worth a thousand guesses."
**Related:** hang dump, sampled stacks, jstack equivalent
**Plain:** A snapshot of every thread's current chain of function calls at one moment, used to diagnose freezes and lockups without crashing the program.
**Simple:** Taking a group photo of everyone in an office at noon shows who is stuck at which desk.

### live lock
**Meaning:** Threads continuously retrying/reacting without progress, burning CPU unlike a deadlock.
**Usage:** "Live lock between two sync engines pegged both cores."
**Related:** deadlock detection, spin diagnosis, contention
**Plain:** Threads keep reacting to each other and retrying without making progress. Unlike a deadlock, they stay busy and use processing power.
**Simple:** Two people in a hallway keep stepping aside the same way at the same time, forever, never passing.

### lock contention profiling
**Meaning:** Measuring wait time/callsites per lock to find hot synchronization bottlenecks.
**Usage:** "Lock contention profiling moved the cache lock off the hot path."
**Related:** deadlock detection, ETW, sampling
**Plain:** Measuring how long threads wait for each lock and where in the code they wait, to find the shared locks slowing the program most.
**Simple:** Timing the line for each bathroom at a party to see which one everyone is stuck waiting at.

### futex / wait profiling (Linux)
**Meaning:** Kernel wait-queue analysis (perf/futex) exposing contended synchronization primitives.
**Usage:** "Futex wait profiling found the allocator lock convoy."
**Related:** perf, lock contention, Linux debugging
**Plain:** Studying the Linux kernel's waiting lines for threads, using tools like perf, to find shared locks that many threads compete for.
**Simple:** Watching the queue at each ticket booth shows one booth has everyone waiting while others sit empty.

### perf (Linux profiling)
**Meaning:** Linux kernel perf tool recording cycles, caches, branches, and tracepoints for native apps.
**Usage:** "perf record -g made the hotspot undeniable in minutes."
**Related:** sampled stack, flame graph, futex
**Plain:** A Linux tool that records how a program uses the processor: time spent, memory cache use, how often it guesses wrong at forks in the code, and marked system events.
**Simple:** A sports tracker logs a runner's every stride, breath and stumble during a race.

### perf top / perf stat
**Meaning:** Live/perfstat views of hotspots and counters (IPC, cache misses, context switches).
**Usage:** "perf stat showed cache-miss-bound code needing layout work."
**Related:** perf, hardware counters
**Plain:** Two perf commands: one shows a live, updating list of the busiest functions; the other prints totals of hardware counts such as cache misses and switches between tasks.
**Simple:** One screen shows which shop is busiest right now; another prints the day's total customers and missed sales.

### hardware counters (PMU)
**Meaning:** CPU performance-monitoring units counting cycles, misses, and stalls per instruction stream.
**Usage:** "Hardware counters proved the loop was memory-bound, not branch-bound."
**Related:** perf, VTune, WPA counters
**Plain:** Counters built into the processor that track events like clock ticks, memory cache misses and stalls as code runs.
**Simple:** A car's dashboard counts engine turns and every time the engine hiccups, without anyone writing it down.

### VTune (Intel profiler)
**Meaning:** Intel's deep CPU/GPU hotspot and threading profiler for native Windows/Linux code.
**Usage:** "VTune's memory-access analysis guided our struct reordering."
**Related:** hardware counters, sampling profiler
**Plain:** Intel's detailed profiler for native Windows and Linux programs, showing where processor and graphics time goes and how threads work together.
**Simple:** A coach's video system breaks down every player's movement to show who slows the team's play.

### Instruments Time Profiler (macOS)
**Meaning:** Sample-based CPU attribution in Instruments for AppKit/SwiftUI main-thread hangs.
**Usage:** "Time Profiler stacks sorted the beachball in one capture."
**Related:** Instruments, sampled stack, hang analysis
**Plain:** The part of Apple's Instruments that takes frequent samples of what the processor is doing, to find code that freezes a Mac app's main thread.
**Simple:** Snapping a photo of the kitchen every second shows the cook spent the whole freeze peeling one potato.

### signposts (Instruments/OSSignposter)
**Meaning:** Lightweight developer-emitted interval/event markers visualized in Instruments timelines.
**Usage:** "Signposts outlined decode, layout, and present phases cleanly."
**Related:** Instruments, os_log, timeline analysis
**Plain:** Markers developers add to their code to flag a moment or the start and end of a task. Apple's Instruments shows them on its timeline.
**Simple:** Sticking notes labeled "start loading" and "done loading" on a video timeline so you see how long it took.

### os_signpost (Apple logging points)
**Meaning:** Code instrumentation emitting signpost intervals for macOS profiling tools.
**Usage:** "os_signpost intervals bracketed the image decode precisely."
**Related:** signposts, OSSignposter, Instruments
**Plain:** Apple's way to add signpost markers to code, recording timed intervals that Mac profiling tools display.
**Simple:** Pressing a stopwatch at "start baking" and again at "cake out", so the timing appears on your kitchen chart.

### ETW providers (custom app)
**Meaning:** App-defined ETW event providers/SDKs emitting structured markers for WPA tracing.
**Usage:** "Custom ETW providers put our phases beside kernel events."
**Related:** ETW, WPA, manifest-based tracing
**Plain:** A Windows app defines its own event sources that write labeled markers, like start and end of a task, into the system's trace recording. A timeline viewer then shows these markers next to the system's own events.
**Simple:** A game writes "level loading" and "level ready" notes into a shared diary, so you can see them right beside notes from the computer itself.

### manifest-based ETW provider
**Meaning:** An XML-manifest-declared ETW provider registered with the OS for tooling discovery.
**Usage:** "The manifest-based ETW provider made events show up in WPR."
**Related:** ETW providers, wevtutil, mc.exe
**Plain:** A Windows event source described in an XML file (a structured text file) and registered with the operating system. Recording and viewing tools can then find it and understand its events.
**Simple:** A new radio station registers its name and channel list, so every radio in town can find it and show what it plays.

### mc.exe (manifest compiler)
**Meaning:** Microsoft's tool compiling ETW manifests into provider registration/resource binaries.
**Usage:** "mc.exe runs in the build before linking the provider code."
**Related:** manifest-based ETW provider, ETW
**Plain:** Microsoft's build tool that reads a file listing an app's event sources and turns it into files the app includes, so Windows can register those sources and understand their events.
**Simple:** You type your band's song list on a form, and a machine prints ready-made labels so the record store can shelve each song.

### user-mode tracing (ETW session)
**Meaning:** A configured ETW session collecting provider events into an .etl file for analysis.
**Usage:** "Start the user-mode tracing session before reproducing locally."
**Related:** ETW, .etl, WPA
**Plain:** A recording set up in Windows that gathers events from chosen app sources into a saved trace file, which can be studied afterward.
**Simple:** You press record on a dashcam before driving the tricky road, then watch the footage at home.

### .etl file (trace file)
**Meaning:** Event Tracing for Windows binary log analyzed by WPA/PerfView.
**Usage:** "Ship the .etl with the bug; timelines beat descriptions."
**Related:** ETW session, WPA, PerfView
**Plain:** A file holding a binary recording of Windows trace events (stored in a computer format, not plain text). Analysis tools open it to show what happened over time.
**Simple:** A flight recorder box is pulled from a plane and played back on a special machine to show every moment of the trip.

### diagnostic switches (desktop logging levels)
**Meaning:** Runtime settings raising logging verbosity for support reproductions without rebuilds.
**Usage:** "Flip the diagnostic switches and relaunch to capture the missing trace."
**Related:** logging levels, verbose logging, support bundles
**Plain:** Settings changed while an app runs that make it write more detailed logs, so support can capture a problem without needing a new version of the app.
**Simple:** A support agent asks you to flip a setting and restart; now the app keeps a much more detailed diary of everything it does.

### support bundle (diagnostic package)
**Meaning:** A one-click collected zip of logs, dumps, system info, and versions for support.
**Usage:** "The support bundle had the exact crash dump support needed."
**Related:** crash reporting privacy, telemetry, diagnostics
**Plain:** A single zip file an app gathers with one click, holding logs, crash records, system details and version numbers, so support staff can study a problem.
**Simple:** You tap "Send report" and the app packs its diary, crash notes and your computer's details into one envelope for the helpdesk.

### system information capture (dxdiag/msinfo style)
**Meaning:** Automated collection of OS, drivers, GPU, and runtime versions attached to bug reports.
**Usage:** "System information capture showed the ancient GPU driver instantly."
**Related:** dxdiag, support bundle, environment fingerprint
**Plain:** An app automatically collects details about the computer, such as the operating system, drivers, graphics card and installed versions, and attaches them to bug reports.
**Simple:** A bug report arrives already listing your laptop model, graphics card and its very old driver.

### dxdiag (DirectX Diagnostic)
**Meaning:** Windows' built-in DirectX/driver diagnostic report tool.
**Usage:** "dxdiag output identified the broken overlay driver."
**Related:** system information capture, GPU drivers, drivers
**Plain:** A tool built into Windows that produces a report about the computer's graphics and sound setup and its drivers (the small programs that run hardware).
**Simple:** You open a Windows tool and it prints a page listing your graphics card and its driver version for the helpdesk.

### driver conflict diagnosis (desktop rendering)
**Meaning:** Isolating GPU/display driver faults causing hangs/crashes via safe modes and blocklists.
**Usage:** "Driver conflict diagnosis fell back to software rendering to confirm."
**Related:** GPU profiling, blocklist, safe mode
**Plain:** Tracking down whether a graphics or display driver is causing hangs or crashes, for example by switching to safer drawing modes or blocking known bad drivers.
**Simple:** The app keeps freezing; you turn off graphics-card drawing, it stops freezing, so the graphics driver is to blame.

### GPU blocklist (rendering fallback)
**Meaning:** Maintained lists of buggy driver/device combos forcing software or safer GPU paths.
**Usage:** "The GPU blocklist saved users from a known shader compiler crash."
**Related:** driver conflict diagnosis, Chromium blocklist, fallback rendering
**Plain:** A list an app keeps of driver and graphics-card combinations known to be buggy. On those machines, the app switches to slower but safer drawing methods.
**Simple:** The app sees your graphics card is on its "known trouble" list and quietly uses the slower, safe way to draw.

### software rendering fallback
**Meaning:** CPU rasterization path used when GPU acceleration is unsafe/unavailable.
**Usage:** "Software rendering fallback kept the app alive on broken drivers."
**Related:** GPU blocklist, SwiftShader, ANGLE
**Plain:** When drawing with the graphics card is unsafe or unavailable, the app draws its pictures using the main processor instead. This is slower but keeps the app working.
**Simple:** Your graphics card acts up, so the app draws everything with the main chip instead. Scrolling feels slower, but nothing crashes.

### ANGLE (graphics abstraction layer)
**Meaning:** Translating OpenGL ES/Vulkan to Direct3D for consistent portable rendering.
**Usage:** "ANGLE crashes were driver crashes wearing a translation layer."
**Related:** GPU drivers, rendering backends, translation layers
**Plain:** A translation layer that turns drawing commands written for one graphics system into Direct3D, the system Windows prefers, so apps draw the same way across machines.
**Simple:** A game speaks one drawing language, and an interpreter repeats every instruction in the language Windows understands best.

### SwiftShader (software Vulkan/GL)
**Meaning:** Google's CPU Vulkan/OpenGL implementation used as renderer fallback in Chromium apps.
**Usage:** "SwiftShader fallback proved our shaders fine and drivers guilty."
**Related:** software rendering fallback, ANGLE
**Plain:** Google's software that performs graphics-card drawing work on the main processor instead. Chromium-based apps use it as a backup when the graphics card can't be used.
**Simple:** Your browser's graphics card fails, so a stand-in helper draws the page using the main chip, slower but still correct.

### heap snapshot (JS/native hybrid apps)
**Meaning:** Point-in-time heap graphs for Electron/JS layers diagnosing retained DOM/JS objects.
**Usage:** "A heap snapshot showed detached DOM nodes retained by listeners."
**Related:** managed heap dump, DevTools heap profiler, leaks
**Plain:** A saved picture of everything stored in a web-based desktop app's memory at one moment. It helps find objects that stay around when they should have been thrown away.
**Simple:** You photograph your messy room at noon, then spot old boxes that should have gone out with the trash.

### DevTools heap profiler (Electron)
**Meaning:** Chromium DevTools allocation/retention analysis for renderer JS heap growth.
**Usage:** "The DevTools heap profiler caught the listener leak in minutes."
**Related:** heap snapshot, memory profiler, Electron
**Plain:** A browser developer tool inside Electron apps that shows what is filling the app's memory and why it isn't released, helping find memory that keeps growing.
**Simple:** A tool shows a list of everything piling up in an app's memory, and one list of old messages keeps growing.

### retained size (heap analysis)
**Meaning:** Memory freed if an object were collected, attributing leak ownership in heap graphs.
**Usage:** "Retained size indicted the single global cache entry."
**Related:** heap snapshot, GC roots, dominator tree
**Plain:** The amount of memory that would be freed if one object were removed, including everything only it keeps alive. This shows which object is responsible for a leak.
**Simple:** Unplug one power strip and five devices go dark; that strip was responsible for all five.

### dominator tree (heap graph)
**Meaning:** Ownership hierarchy showing which retainer keeps objects alive in heap snapshots.
**Usage:** "The dominator tree walked straight to the leaked editor."
**Related:** retained size, GC roots, heap snapshot
**Plain:** A family-tree view of memory showing which object is the one keeping each other object alive, so you can follow a leak back to its holder.
**Simple:** You trace a pile of balloons down their strings to the one hand holding them all.

### detached DOM node leak
**Meaning:** Removed DOM elements retained by JS references, growing renderer memory invisibly.
**Usage:** "Detached DOM node leak survived every tab close until we cleared listeners."
**Related:** DevTools heap profiler, listener leaks, Electron
**Plain:** Page elements removed from the screen still stay in memory because code still points to them, so the app's memory quietly grows over time.
**Simple:** You close a chat panel, but a forgotten note still mentions it, so the panel stays stored in memory forever.

### event listener leak (desktop webview)
**Meaning:** Forgotten listeners/intervals retaining windows/documents past their UI lifetime.
**Usage:** "The event listener leak pinned every closed settings window."
**Related:** detached DOM node leak, heap snapshot
**Plain:** Code that listens for events or runs on a repeating timer is never removed, so it keeps closed windows or pages stored in memory long after they're gone.
**Simple:** Every settings window you close stays in memory because a forgotten button-listener is still waiting for clicks.

### timer leak (desktop)
**Meaning:** Intervals/timeouts retaining dead windows/contexts indefinitely.
**Usage:** "A five-second timer leak held the whole document graph alive."
**Related:** event listener leak, retain cycles, heap snapshot
**Plain:** A repeating or delayed timer is never canceled, so it keeps a closed window and its data stored in memory indefinitely.
**Simple:** You close a chat window, but its forgotten repeating alarm keeps going off, so the window's data stays stored.

### subscription leak (desktop apps)
**Meaning:** Unremoved event bus/OS notifications subscriptions retaining disposed components.
**Usage:** "Subscription leak duplicated handlers on every reopen."
**Related:** event listener leak, retain cycles, disposal patterns
**Plain:** A component signs up for app or system notifications but never cancels, so it stays alive after closing and may react twice when reopened.
**Simple:** You join a group's alerts, leave without unsubscribing, then rejoin, and now every message alert arrives twice.

### disposal pattern (desktop components)
**Meaning:** Deterministic teardown (unsubscribe, cancel timers, release native handles) on close.
**Usage:** "A written disposal pattern ended the flaky teardown crashes."
**Related:** subscription leak, RAII, destructors
**Plain:** A planned, reliable cleanup step when something closes: stop listening for events, cancel timers and release system resources, in a set order.
**Simple:** Leaving a hotel room, you turn off lights, return the key and close the door, every time, in the same order.

### RAII (native resource cleanup)
**Meaning:** C++-style binding resource lifetime to object scope for exception-safe cleanup.
**Usage:** "RAII guards closed the handle on every early-return path."
**Related:** disposal pattern, smart pointers, destructors
**Plain:** A C++ habit where an object grabs a resource when created and releases it automatically when the object goes out of use, even if an error happens.
**Simple:** A library book returns itself the moment you leave the reading room, no matter which door you use.

### smart pointer (lifetime management)
**Meaning:** Ownership wrappers (unique/shared/weak_ptr) encoding lifetime and cycles in native code.
**Usage:** "Weak_ptr broke the cycle the shared_ptr pair created."
**Related:** RAII, retain cycle, ownership
**Plain:** A wrapper around a memory address that tracks who owns the object and frees it at the right time. Different kinds express sole, shared or non-owning access.
**Simple:** Shared toys go back on the shelf only when the last kid who borrowed them is done playing.

### weak reference (cycle breaking)
**Meaning:** A non-owning back-reference allowing owners to die without dangling access risk.
**Usage:** "Weak references in delegates are the desktop default now."
**Related:** smart pointer, strong/weak, observer patterns
**Plain:** A link to an object that doesn't keep it alive. The owner can be removed safely, and the link then reports it's gone instead of pointing at nothing.
**Simple:** You keep a friend's address, but if they move away, the note just says "moved" instead of sending you to an empty house.

### finalizer / destructor
**Meaning:** Last-chance cleanup hooks whose timing/order native and managed runtimes guarantee unevenly.
**Usage:** "A finalizer-dependent destructor delayed file release by minutes."
**Related:** disposal pattern, RAII, GC finalization
**Plain:** A cleanup step that runs when an object is destroyed. Some languages run it right away; others run it later at an unpredictable time.
**Simple:** Guests promise to wash their cup before leaving, but some only do it whenever the cleaner happens to come by.

### handle leak (kernel object leak)
**Meaning:** Lost handles (files, GDI, sockets) exhausting quotas: visible in Task Manager/dumps.
**Usage:** "Handle leak count in the dump climbed every export."
**Related:** Resource leaks, !handle, Task Manager columns
**Plain:** An app opens system resources, like files or network connections, and never closes them, so the count grows until the system's limit is reached.
**Simple:** Every time you export a photo, the app leaves another door open; after hundreds, no new doors can open.

### GDI handle leak
**Meaning:** Leaked brushes/bitmaps/fonts exhausting the per-process GDI quota, blanking UI.
**Usage:** "GDI handle leak turned window borders black after an hour."
**Related:** handle leak, USER objects, rendering leaks
**Plain:** A Windows app creates drawing objects like brushes, pictures and fonts without releasing them. Once its limit is reached, parts of the window stop drawing.
**Simple:** After an hour of use, menus and window edges turn black because the app ran out of paintbrushes.

### USER object quota
**Meaning:** Windows' per-process limit on window/menu/icon handles causing mysterious UI failures.
**Usage:** "Hitting the USER object quota silently broke new windows."
**Related:** GDI handle leak, handle counts, limits
**Plain:** Windows limits how many windows, menus and icons one app can create. Reaching the limit makes new windows or menus fail in confusing ways.
**Simple:** You open window after window, and suddenly new ones just don't appear, with no error at all.

### file descriptor leak (Linux/macOS)
**Meaning:** Unclosed sockets/files exhausting RLIMIT_NOFILE and failing opens mysteriously.
**Usage:** "File descriptor leak showed up as EMFILE in every log line."
**Related:** handle leak, lsof, resource limits
**Plain:** On Linux and macOS, an app opens files or network connections without closing them, hits the system's per-app limit, and then fails to open anything new.
**Simple:** An app keeps grabbing library cards without returning them, until the library refuses to issue any more.

### lsof (open file diagnosis)
**Meaning:** The Unix tool listing open files/sockets per process for leak/resource diagnosis.
**Usage:** "lsof -p proved we held two thousand sockets open."
**Related:** file descriptor leak, resource diagnosis
**Plain:** A Unix tool that lists every file and network connection each running program has open, helping find programs that never close them.
**Simple:** You ask "what's this app holding?" and get a list showing two thousand connections it forgot to close.

### !handle (WinDbg handle enumeration)
**Meaning:** WinDbg command enumerating process handles/types for leak and type analysis.
**Usage:** "!handle counts fingerprinted the duplicated font handles."
**Related:** handle leak, GDI handle leak, WinDbg
**Plain:** A command in WinDbg, a Windows debugging tool, that lists every system resource a program has open, grouped by kind, to help spot leaks.
**Simple:** A checklist shows the app holding a thousand copies of the same font, a clear sign something forgot to let go.

### resource leak (general desktop)
**Meaning:** Any finite OS resource (handles, sockets, GPU textures) acquired without release.
**Usage:** "Add resource leak telemetry to the support bundle counters."
**Related:** handle leak, file descriptor leak, GPU memory
**Plain:** Any limited system resource, like open files, network connections or graphics memory, that an app takes but never gives back.
**Simple:** An app borrows chairs from a hall for each meeting but never returns them, until none are left.

### GPU memory leak
**Meaning:** Unreleased textures/buffers accumulating in driver-visible graphics memory.
**Usage:** "GPU memory leak shrank after we disposed the render targets."
**Related:** resource leak, rendering resources, disposal
**Plain:** Pictures and other data placed in the graphics card's memory are never released, so that memory fills up over time.
**Simple:** Each time you open a level, more scenery piles up in the graphics card's memory, and none of it ever leaves.

### texture leak (graphics)
**Meaning:** Retained GPU images/bitmaps from unclosed previews/thumbnails.
**Usage:** "The texture leak followed the thumbnail cache bug."
**Related:** GPU memory leak, disposal pattern, thumbnails
**Plain:** Images stored on the graphics card, often from previews or thumbnails, stay held after they're no longer shown, wasting graphics memory.
**Simple:** You scroll past photo previews, but every tiny image stays stored long after it leaves the screen.

### shader compile stall
**Meaning:** Synchronous shader compilation hitches perceived as UI freezes in GPU-accelerated apps.
**Usage:** "Shader compile stall tracked to first-use effects; prewarm fixed it."
**Related:** GPU profiling, jank, warming caches
**Plain:** An app prepares a small drawing program (a shader) for the graphics card the first time it's needed, and the screen freezes briefly while it waits.
**Simple:** The first time you open a fancy menu, the screen pauses briefly; the second time, it opens smoothly.

### jank (UI frame drops)
**Meaning:** Missed frame deadlines causing visible stutter in animated/scrolling desktop UI.
**Usage:** "Jank analysis showed layout thrashing on every keystroke."
**Related:** frame time, main-thread blocking, rendering pipeline
**Plain:** Stutter in scrolling or animations, caused when the app misses the deadline to draw the next frame on time.
**Simple:** Scrolling a long list mostly glides, then jerks and skips for a moment.

### frame time (rendering budget)
**Meaning:** Per-frame duration budget (16.7ms at 60Hz) whose overruns produce jank.
**Usage:** "Frame time histograms replaced average FPS in our reviews."
**Related:** jank, vsync, rendering
**Plain:** The time an app has to draw each frame. At 60 frames per second it's about 16.7 milliseconds, and going over it causes visible stutter.
**Simple:** A flipbook artist must finish each page before the next flip; one slow page makes the animation stutter.

### vsync (vertical sync behavior)
**Meaning:** Synchronizing presents to display refresh, preventing tearing at a latency cost.
**Usage:** "Vsync off restored pen latency but tore during pans."
**Related:** frame time, present timing, tearing
**Plain:** An app waits to show each new frame until the screen is ready to refresh, which prevents tearing but adds a small delay.
**Simple:** You draw with a pen, and the line waits a hair for the screen's next refresh, but nothing ever looks split.

### tearing (screen tearing)
**Meaning:** Visible seam artifacts when presents misalign with display refresh.
**Usage:** "Tearing on the external monitor pointed at composition timing."
**Related:** vsync, compositor, present
**Plain:** A visible split line across the screen, appearing when a new frame is shown partway through the screen's refresh, so parts of two frames appear at once.
**Simple:** A video pans sideways and the top half of a building slides out of line with the bottom half for a moment.

### compositor stall
**Meaning:** Desktop window compositor (DWM/CoreGraphics) delays causing frames to queue/drop.
**Usage:** "Compositor stall in the trace explained the global micro-freezes."
**Related:** DWM, frame time, ETW graphics
**Plain:** The part of the operating system that combines all windows into the final screen image gets delayed, so frames pile up or get skipped.
**Simple:** Every app on your computer freezes for a split second at the same time, then catches up.

### Visual Studio debugger
**Meaning:** The debugger built into the Microsoft Visual Studio IDE for native C++ and .NET code, offering breakpoints, stepping, watch windows, call stacks, memory and thread views, crash-dump analysis and attaching to running processes.
**Usage:** "Open the dump in the Visual Studio debugger and it lands right on the faulting line."
**Related:** breakpoint, PDB (program database), WinDbg, crash dump
**Plain:** A tool inside Microsoft's Visual Studio programming software that lets developers pause a program, look inside it and step through it line by line to find bugs.
**Simple:** Like a pause-and-replay remote for a program, with a magnifying glass to inspect every value.

### ldd (otool -L)
**Meaning:** Commands that list a binary's shared library dependencies: ldd on Linux shows each library and the path it resolves to, while otool -L on macOS prints the install names a Mach-O file links against.
**Usage:** "Run ldd on the binary; libssl resolves to not found on the build box."
**Related:** shared library, dynamic linker, rpath, dumpbin
**Plain:** Commands that show which shared helper files a program needs to run, and whether the computer can find them.
**Simple:** Like checking a recipe's ingredient list against your cupboard before cooking.

### Sysinternals Suite
**Meaning:** Microsoft's free collection of advanced Windows diagnostic utilities, including Process Explorer, Procmon, Autoruns, PsExec and Sigcheck, used for troubleshooting, performance analysis and incident investigation.
**Usage:** "Grab Autoruns from Sysinternals and see what's launching at startup."
**Related:** Process Explorer, Procmon (Process Monitor), Autoruns, PsExec
**Plain:** A free toolbox of programs from Microsoft for looking deep inside Windows: what is running, what starts up, and what files programs touch.
**Simple:** Like a mechanic's diagnostic kit that plugs into the car and shows what each part is doing.

### Event Viewer (eventvwr.msc)
**Meaning:** The built-in Windows console for browsing, filtering and exporting the Windows event logs, such as Application, System, Security and per-app channels, often the first stop when an app crashes or a service fails.
**Usage:** "Check Event Viewer under Application; the crash logged a faulting module there."
**Related:** Windows Event Logs, event logging, ETW, crash dump
**Plain:** The Windows program that shows the system's diary of events, such as errors, crashes and sign-ins, so you can see what went wrong and when.
**Simple:** Like a ship's logbook you read after a storm to see exactly what happened.

### Accessibility Insights (Inspect.exe)
**Meaning:** Windows tools for examining the UI Automation tree of a running app, showing each element's name, role, properties and patterns, and running automated accessibility checks; Inspect.exe ships with the Windows SDK.
**Usage:** "Accessibility Insights shows the button has no name, so screen readers say just button."
**Related:** UI Automation (UIA), screen reader, accessibility, automation ID
**Plain:** Tools that show how a Windows app describes itself to screen readers and other assistive software, and flag missing labels or problems.
**Simple:** Like checking a building with the eyes of a visitor who uses a wheelchair, spotting every missing ramp.

### Console.app (unified logging)
**Meaning:** The macOS app for viewing the unified logging system, live device logs and crash reports, with filtering by process, subsystem and category; the log command offers the same from the terminal.
**Usage:** "Filter Console by our subsystem and you'll see the helper failing to launch."
**Related:** os_log (unified logging), crash report, log levels, macOS
**Plain:** The Mac's built-in log viewer, where you can watch messages from apps and the system and read crash reports.
**Simple:** Like a security camera recording you rewind to see what happened just before something broke.

### Spy++
**Meaning:** A Visual Studio utility that shows the Win32 window hierarchy, window classes, styles, processes and threads, and can log the messages a window receives, useful for debugging native UI behaviour.
**Usage:** "Spy++ shows the dialog is getting WM_CLOSE twice."
**Related:** window procedure (WndProc), message loop, window class (RegisterClassEx), Win32 API (Windows API)
**Plain:** A Windows developer tool that shows how windows on screen are built and what signals they receive, like clicks and key presses.
**Simple:** Like a wiretap on a switchboard that lists every call each phone line receives.

### debugger
**Meaning:** A tool that runs or attaches to a desktop program, pauses it at breakpoints and shows variables, threads and the call stack. Examples are Visual Studio's debugger, WinDbg, LLDB and GDB. Symbol files let it map machine code back to your source.
**Usage:** "Start it under the debugger and break when the settings window throws."
**Related:** breakpoint, debug symbols, stack trace, attach to process
**Plain:** A tool that lets you freeze a running program and look inside to find out what's going wrong.
**Simple:** Pausing a video and going frame by frame to see the exact moment the glass falls.

### stack trace (call stack, backtrace)
**Meaning:** The list of function calls that were in progress at a given moment, newest first. In desktop crash reports it shows where the app failed, and needs symbol files to show readable names instead of addresses.
**Usage:** "The stack trace is all hex addresses, upload the symbols for that release."
**Related:** debug symbols, symbolication, crash report, debugger
**Plain:** A trail showing which steps the program was in the middle of when something went wrong.
**Simple:** Like retracing: I was making dinner, which meant cooking sauce, which meant opening the jar that broke.

### unhandled exception
**Meaning:** An error that no code in the app catches, so the runtime or operating system ends the process. Desktop apps add a last-chance handler to log it and save what they can, not to carry on as if nothing happened.
**Usage:** "The app just vanished, the event log shows an unhandled exception from the export thread."
**Related:** crash report, stack trace, crash reporter
**Plain:** A problem the program had no plan for, so it closed.
**Simple:** A dropped plate that nobody catches hits the floor, and dinner is over.

### segmentation fault (SIGSEGV)
**Meaning:** A crash on Linux and macOS when a program accesses memory it may not, typically through a null or dangling pointer or past a buffer's end. In desktop apps it often comes from native libraries, even under managed or scripting code.
**Usage:** "It segfaults only with that graphics driver, grab a core dump and look at the top frames."
**Related:** null pointer dereference, core dump, SIGABRT, use-after-free
**Plain:** The program reached into a part of memory it wasn't allowed to touch, and the system stopped it.
**Simple:** Opening a door to a room that isn't yours sets off the alarm, and you're escorted out.

### abort (SIGABRT, assertion failure)
**Meaning:** A deliberate crash where the program or a library detects an impossible state and stops, raising SIGABRT on Unix-like systems. Failed assertions, detected heap corruption and uncaught C++ exceptions commonly end this way.
**Usage:** "It's a SIGABRT, so something checked a condition and gave up; read the message just above it."
**Related:** assertion, segmentation fault, stack trace
**Plain:** The program noticed something was badly wrong and shut itself down on purpose.
**Simple:** An elevator that detects a fault and stops itself, rather than carrying on and making it worse.

### crash report (.ips file, crash log)
**Meaning:** A file written when an app crashes, recording the exception, threads, stack traces and loaded libraries. macOS saves .ips reports viewable in Console; Windows and Linux use error reports and core dumps for the same purpose.
**Usage:** "Ask them to send the .ips file from Console, not a screenshot of the dialog."
**Related:** stack trace, symbolication, core dump, crash reporter
**Plain:** A record the computer makes when an app dies, so developers can work out why.
**Simple:** A flight recorder: after the crash, it tells you what was happening in the final moments.

### Process Monitor (Procmon)
**Meaning:** A Windows Sysinternals tool that records file, registry, process and network activity live, with results such as NAME NOT FOUND or ACCESS DENIED. Filtering by process shows what an app tried to do before it failed.
**Usage:** "Run Procmon, filter on our exe and look for ACCESS DENIED during startup."
**Related:** Process Explorer, Windows Registry, Sysinternals
**Plain:** A Windows tool that notes every file and setting a program touches, so you can see where it got stuck.
**Simple:** A diary of every drawer a program opened, including the ones that turned out to be locked.

### Process Explorer
**Meaning:** A Sysinternals tool that shows running processes as a parent and child tree, with their loaded DLLs, open handles, threads and resource use. Often used to find which process holds a file or how many helpers an app started.
**Usage:** "Use Process Explorer's handle search to find what's still locking the DLL."
**Related:** Process Monitor, Task Manager, handle
**Plain:** A more detailed version of the Windows Task Manager.
**Simple:** "This file is in use": here you can search for the file and see who is holding it.

### Activity Monitor (macOS)
**Meaning:** The macOS utility showing CPU, memory, energy, disk and network use for each process. Developers use it to spot runaway helpers or rising memory and can sample a hung process to see what it is doing.
**Usage:** "Open Activity Monitor and take a sample while the app shows the spinning wheel."
**Related:** Instruments, memory footprint, spinning beach ball
**Plain:** The Mac's built-in window that shows which programs are using how much of the computer.
**Simple:** The fan is loud, you open it and see one app using nearly all the processor.

### log level (debug, info, warning, error)
**Meaning:** A label on each log message giving its importance, and a setting for which ones are written. Desktop apps usually log less by default and let users turn on debug output to reproduce a problem.
**Usage:** "Ask the customer to set the log level to debug, reproduce it and send the file."
**Related:** log file, diagnostics, log rotation
**Plain:** How chatty an app is in its diary: only serious problems, or every little step.
**Simple:** Normally a nurse notes only important changes; when something's wrong, every reading gets written down.

### OutputDebugString (DebugView)
**Meaning:** A Windows function that sends a text message to an attached debugger. The Sysinternals viewer DebugView can also capture these messages when no debugger is attached, which helps with apps that have no console.
**Usage:** "The service has no console, so watch its OutputDebugString lines in DebugView."
**Related:** debugger, log file, Process Monitor
**Plain:** A way for a Windows program to mutter notes that developers can listen in on.
**Simple:** A walkie-talkie: the program talks, and only someone with a receiver switched on hears it.

### strace (ltrace)
**Meaning:** Linux tracing tools: strace shows the system calls a program makes with their results, and ltrace shows calls into shared libraries. Useful when a desktop app fails silently over a missing file or permission.
**Usage:** "strace shows it looking for the config in the wrong folder and getting ENOENT."
**Related:** system call, ldd, Process Monitor
**Plain:** Tools that list what a program asks the system to do, so you can see which request failed.
**Simple:** Listening to every order a customer places at a counter, and noting which came back "sold out".

### works on my machine
**Meaning:** The situation where a desktop app runs fine for the developer but fails for users, usually because their machine lacks a runtime or library, or differs in permissions, settings, language, hardware or leftover files.
**Usage:** "Works on my machine, but I have the SDK installed; test on a clean virtual machine."
**Related:** clean install, missing runtime, dependency, virtual machine
**Plain:** The program works for its maker but not for you, because your computer is set up differently.
**Simple:** A recipe that works in your kitchen fails at a friend's, who has no oven thermometer and different flour.

### WPF Snoop (Live Visual Tree)
**Meaning:** Tools for inspecting a running WPF window: the element tree, property values and where they come from, and binding problems. Snoop is an open-source utility, and Live Visual Tree is built into Visual Studio.
**Usage:** "Open Live Visual Tree and see why that button's margin is coming from a style."
**Related:** visual tree, XAML, binding error, DataContext
**Plain:** Tools that let you click a part of a Windows app and see how it is built and why it looks that way.
**Simple:** Like an X-ray of a window: every hidden box and its measurements become visible.

### GTK Inspector (GammaRay for Qt)
**Meaning:** Live inspectors for desktop interfaces. GTK Inspector is built into GTK and shows widgets, styles and properties; GammaRay, from KDAB, does similar for Qt apps, including objects and signal connections.
**Usage:** "Open the GTK Inspector and try the CSS live before changing the file."
**Related:** widget tree, GTK CSS, signals and slots
**Plain:** Tools for peeking at and tweaking the parts of a running app window.
**Simple:** Trying a new wall color with a preview that changes the room instantly, before buying paint.

### attach to process
**Meaning:** Connecting a debugger to a program that is already running instead of starting it from the debugger. Useful for hangs, services, helper processes and installers, and it may require matching or higher privileges.
**Usage:** "The bug only shows after an hour, just attach to the process once it freezes."
**Related:** debugger, process ID, debug symbols
**Plain:** Plugging your inspection tool into a program that is already running.
**Simple:** A doctor examines the patient mid-symptom instead of asking them to come back and start over.

### release-only bug (heisenbug)
**Meaning:** A fault that appears in the shipped, optimized build but vanishes in debug builds or when observed. Typical causes are timing, uninitialized memory, code removed by trimming or different file locations in the installed app.
**Usage:** "It's a release-only bug, trimming removed a class we only load by name."
**Related:** compiler optimization, race condition, debug symbols, trimming
**Plain:** A bug that happens in the finished product but hides when you try to examine it.
**Simple:** A car noise that stops the moment you drive into the repair shop.
