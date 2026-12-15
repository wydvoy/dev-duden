# Native Debugging

### crash dump (minidump)
**Meaning:** A captured snapshot of process memory, threads, and modules at crash time for post-mortem analysis.
**Usage:** "Attach the crash dump; the stack will tell us more than the log."
**Related:** minidump, full dump, symbolization

### minidump
**Meaning:** A compact dump containing threads, modules, and selected memory, optionally escalating to full memory.
**Usage:** "Minidump with heap pages is our default customer upload."
**Related:** crash dump, MiniDumpWriteDump, heap dump

### full dump
**Meaning:** A dump capturing the entire process address space, larger but maximally informative.
**Usage:** "A full dump caught the corrupted heap the minidump missed."
**Related:** minidump, heap analysis, !heap

### MiniDumpWriteDump
**Meaning:** The Win32 API producing minidump files with selectable included data types.
**Usage:** "MiniDumpWriteDump runs from the unhandled-exception filter."
**Related:** minidump, exception filter, crash handling

### unhandled exception filter
**Meaning:** The last-resort callback invoked when an exception would terminate the process, used to write dumps.
**Usage:** "Install the unhandled exception filter before creating any threads."
**Related:** MiniDumpWriteDump, SEH, crash reporting

### structured exception handling (SEH)
**Meaning:** Windows' __try/__except mechanism for handling hardware/software exceptions with filters and handlers.
**Usage:** "SEH swallowed the access violation and logged the faulting address."
**Related:** VEH, exception filter, access violation

### vectored exception handling (VEH)
**Meaning:** Windows' callback chain consulted before SEH dispatch, used by debuggers and crash handlers.
**Usage:** "VEH lets our crash handler run before the default termination path."
**Related:** SEH, first-chance exception, exception filter

### first-chance exception
**Meaning:** An exception's initial delivery to debuggers/handlers before unwinding concludes it is unhandled.
**Usage:** "Ignore the first-chance exceptions; the debugger logs every one."
**Related:** VEH, second-chance exception, debugger

### second-chance exception
**Meaning:** An exception no handler claimed, at which point the process is terminating.
**Usage:** "The second-chance exception is where the dump must be written."
**Related:** first-chance exception, unhandled exception

### access violation
**Meaning:** A fault from reading/writing invalid memory: the classic null/cuse-after-free crash signature.
**Usage:** "The access violation at 0x0 screams a null dereference."
**Related:** SEH, crash dump, fault address

### stack unwinding
**Meaning:** Walking frames via unwind metadata to build a call stack for crashes, profiles, or exceptions.
**Usage:** "Stack unwinding needs .pdata/.eh_frame or frames vanish."
**Related:** frame pointer, DWARF, RtlVirtualUnwind

### frame pointer
**Meaning:** A register (RBP) chaining stack frames, omittable under optimization in favor of unwind tables.
**Usage:** "Optimized builds omit the frame pointer; samples rely on dwarf."
**Related:** stack unwinding, sampling profiler, DWARF

### DWARF (debug info format)
**Meaning:** The standard debug-info format in ELF/Mach-O binaries consumed by debuggers and profilers.
**Usage:** "Ship split DWARF and symbolicate customer stacks privately."
**Related:** PDB, dSYM, symbolication

### PDB (Program Database)
**Meaning:** Microsoft's debug-info file mapping addresses to source lines, types, and symbols for Windows binaries.
**Usage:** "Without the matching PDB the dump is just addresses and guesses."
**Related:** symbol server, DIA SDK, CodeView

### CodeView
**Meaning:** The debug-info format inside PDBs and PE debug directories linking binaries to their PDBs.
**Usage:** "CodeView GUID and age must match the PDB exactly."
**Related:** PDB, PE debug directory, RSDS

### RSDS record
**Meaning:** The PE debug record holding the PDB path, GUID, and age used to match symbols.
**Usage:** "The RSDS record in the EXE tells the symbol server which PDB to serve."
**Related:** CodeView, PDB, symbol matching

### dSYM (macOS debug symbols)
**Meaning:** Apple's separate debug-symbol bundle pairing a UUID with DWARF symbolication data.
**Usage:** "Archive the dSYM for every release or future crashes stay anonymous."
**Related:** DWARF, UUID matching, symbolication

### symbolication
**Meaning:** Translating raw addresses in stacks/dumps into functions, files, and lines using symbol files.
**Usage:** "Symbolication turned our crash report into a one-line bug."
**Related:** PDB, dSYM, stack unwinding

### symbol server
**Meaning:** A repository (Microsoft's, internal) serving PDB/dSYM files matched by GUID/UUID to debuggers on demand.
**Usage:** "Point the debugger at the symbol server and reload the dump."
**Related:** PDB, _NT_SYMBOL_PATH, symbol store

### _NT_SYMBOL_PATH
**Meaning:** The environment variable listing symbol roots/servers debuggers search for PDBs.
**Usage:** "Set _NT_SYMBOL_PATH to our HTTPS symbol server in CI."
**Related:** symbol server, debugger configuration

### symbol store
**Meaning:** An organized, indexed collection of symbol files served over HTTP/file shares.
**Usage:** "Publish symbols to the symbol store before announcing the release."
**Related:** symstore.exe, symbol server, releases

### symstore.exe
**Meaning:** Microsoft's tool adding symbol files to a symbol store with correct indexing.
**Usage:** "symstore.exe uploads the PDBs keyed by GUID and age."
**Related:** symbol store, PDB, publishing

### stripped binary
**Meaning:** A release binary with symbol/debug info removed, requiring external symbol files for diagnosis.
**Usage:** "The stripped binary ships lean; symbols stay on the private server."
**Related:** symbolication, split debug info, release build

### split debug info
**Meaning:** Separating debug data from the shipped binary into companion files (PDB, dSYM, .debug).
**Usage:** "Split debug info keeps user downloads small and symbols private."
**Related:** stripped binary, PDB, dSYM

### Windows Error Reporting (WER)
**Meaning:** Windows' built-in crash/queuing/reporting pipeline sending dumps and feedback to Microsoft and vendors.
**Usage:** "Windows Error Reporting delivered the dump before the user emailed us."
**Related:** WER local dumps, crash reporting, telemetry

### WER local dumps
**Meaning:** Registry-configured automatic dump capture for crashing processes, per-app or global.
**Usage:** "Enable WER local dumps on support machines to catch rare crashes."
**Related:** Windows Error Reporting, DumpFolder, full dump

### LocalDumps registry key
**Meaning:** The HKLM Image File Execution Options key configuring dump type, folder, and count.
**Usage:** "The LocalDumps registry key writes full dumps to the support folder."
**Related:** WER local dumps, IFEO, registry

### Image File Execution Options (IFEO)
**Meaning:** Per-executable registry debug options (debugger attach, dumps, timing) under HKLM.
**Usage:** "IFEO options made the customer's exe dump itself on crash."
**Related:** LocalDumps registry key, debugger, silent-break

### silent process exit (IFEO monitor)
**Meaning:** IFEO-based monitoring capturing stacks/dumps when a process exits or hangs unexpectedly.
**Usage:** "Silent process exit captured the stack when the app vanished."
**Related:** IFEO, hang dumps, process monitoring

### hang analysis
**Meaning:** Diagnosing a frozen, responsive-to-OS but not-to-user process by sampling/capturing stacks.
**Usage:** "Hang analysis showed the UI thread waiting on a lock."
**Related:** hang dump, sampled stacks, deadlocks

### hang dump (not responding dump)
**Meaning:** A dump taken from a hung process preserving thread states for deadlock analysis.
**Usage:** "Grab a hang dump from Task Manager before killing the app."
**Related:** hang analysis, Task Manager, minidump

### Task Manager dump (Create dump file)
**Meaning:** Windows Task Manager's on-demand process dump used by support workflows.
**Usage:** "Task Manager dump on the Details tab is support's first move."
**Related:** hang dump, minidump, support tooling

### sampled stack (sampling profiler)
**Meaning:** Periodic instruction-pointer samples attributed to stacks to estimate hot paths statistically.
**Usage:** "A sampled stack profile found the regex hotspot in an hour."
**Related:** sampling profiler, stack unwinding, flame graph

### sampling profiler
**Meaning:** A low-overhead profiler inferring hotspots from periodic samples rather than instrumentation.
**Usage:** "The sampling profiler runs in production with negligible distortion."
**Related:** sampled stack, instrumentation profiler, perf

### instrumentation profiler
**Meaning:** A profiler inserting probes/counters around functions for exact call counts and timings.
**Usage:** "The instrumentation profiler distorted timing enough to lie to us."
**Related:** sampling profiler, ETW, call counts

### flame graph
**Meaning:** A visualization of sampled stacks showing width proportional to time on each path.
**Usage:** "The flame graph made the JSON parser an unmissable red tower."
**Related:** sampled stack, stack collapse, Brendan Gregg profiles

### stack collapse (folded stacks)
**Meaning:** Text format listing stacks with sample counts, input to flame-graph generators.
**Usage:** "Export stack collapse from the profiler and render flames in CI."
**Related:** flame graph, sampling profiler

### ETW (Event Tracing for Windows)
**Meaning:** Windows' high-performance tracing infrastructure (providers, sessions, buffers) underpinning WPA/WPR.
**Usage:** "ETW captured kernel and app events in one timeline."
**Related:** WPA, WPR, providers

### WPA (Windows Performance Analyzer)
**Meaning:** Microsoft's ETW trace viewer analyzing CPU, disk, GPU, and app events on timelines.
**Usage:** "WPA showed the disk queue saturating during save."
**Related:** ETW, WPR, performance analysis

### WPR (Windows Performance Recorder)
**Meaning:** Microsoft's one-click ETW recorder producing WPA-viewable traces.
**Usage:** "WPR with CPU+IO is support's standard first capture."
**Related:** WPA, ETW, tracing profiles

### PerfView
**Meaning:** Microsoft's .NET-focused ETW viewer diagnosing GC, JIT, and threadpool behavior.
**Usage:** "PerfView proved the pause was GC, not native code."
**Related:** ETW, GC heap, .NET diagnostics

### dotnet-trace / dotnet-dump
**Meaning:** .NET CLI tools capturing traces and heap dumps for managed desktop apps.
**Usage:** "dotnet-dump collect grabbed the heap before the OOM kill."
**Related:** PerfView, GC heap dump, SOS

### SOS debugger extension (.NET)
**Meaning:** The managed-debugging extension (!dumpheap, !threads) inside WinDbg/dotnet-dump.
**Usage:** "SOS !dumpheap -type pinned the leak to one event handler."
**Related:** dotnet-dump, PerfView, managed heap

### managed heap dump
**Meaning:** A dump enriched with GC heap objects/types for .NET leak analysis.
**Usage:** "The managed heap dump showed ten thousand undisposed clients."
**Related:** SOS, dotnet-dump, GC roots

### GC roots
**Meaning:** Objects keeping the managed heap reachable (statics, stacks, handles) preventing collection.
**Usage:** "Follow the GC roots to find who anchors the leaked graph."
**Related:** SOS, managed heap dump, memory leak

### native heap profiling
**Meaning:** Tracking native allocations by stack/site (UJA/UMDH, heaptrack, Instruments) to find leaks/growth.
**Usage:** "Native heap profiling attributed growth to the image cache."
**Related:** UMDH, heaptrack, leaks

### UMDH (User-Mode Dump Heap)
**Meaning:** Windows tool comparing heap snapshots over time to surface allocation growth by stack.
**Usage:** "UMDH diffs proved the leak was per-document, not per-session."
**Related:** native heap profiling, heap snapshots, !heap

### heaptrack (Linux)
**Meaning:** Allocation profiler recording malloc/free with backtraces for native Linux apps.
**Usage:** "heaptrack's flame graph indicted the string interning cache."
**Related:** native heap profiling, flame graph, valgrind

### Valgrind (Memcheck/Massif/Callgrind)
**Meaning:** Linux dynamic-analysis suite for memory errors, heap profiles, and call graphs.
**Usage:** "Valgrind found the use-after-free that only shipped on Linux."
**Related:** AddressSanitizer, memory errors, heaptrack

### AddressSanitizer (ASan)
**Meaning:** Compiler-instrumented runtime detecting buffer overflows and use-after-free with shadow memory.
**Usage:** "AddressSanitizer turned a heisenbug into a precise report."
**Related:** UBSan, TSan, memory safety

### UBSan (UndefinedBehaviorSanitizer)
**Meaning:** Runtime checks for undefined behavior: signed overflow, misaligned access, bad casts.
**Usage:** "UBSan halted the shift overflow in the codec before release."
**Related:** AddressSanitizer, sanitizers, UB

### ThreadSanitizer (TSan)
**Meaning:** Data-race detector instrumenting accesses to report unsynchronized concurrent use.
**Usage:** "ThreadSanitizer caught the race on the shared cache map."
**Related:** AddressSanitizer, data race, concurrency

### Instruments (macOS profiling)
**Meaning:** Apple's time-trace/allocation/leaks profiler suite for macOS and iOS apps.
**Usage:** "Instruments Time Profiler proved the hang was on the main thread."
**Related:** Time Profiler, Allocations, Leaks instrument

### Allocations instrument
**Meaning:** Instruments view tracking live/heap objects and growth by responsible category.
**Usage:** "The Allocations instrument spiked every time a tab opened."
**Related:** Instruments, leaks, heap growth

### Leaks instrument
**Meaning:** Instruments analysis finding unreachable-but-unfreed (leaked) allocations over time.
**Usage:** "Leaks flagged the per-window controller retained by a notification."
**Related:** Allocations instrument, retain cycles, MRR/ARC

### retain cycle (memory leak, Apple)
**Meaning:** A reference loop (often closure capturing self strongly) keeping objects alive forever under ARC.
**Usage:** "The retain cycle was the closure capturing self in the callback."
**Related:** ARC, Leaks instrument, object graph

### ARC (Automatic Reference Counting)
**Meaning:** Objective-C/Swift compile-time inserting retain/release calls managing object lifetimes.
**Usage:** "ARC freed the pattern but retain cycles still leak politely."
**Related:** retain cycle, strong/weak references

### lldb (macOS/Linux debugger)
**Meaning:** The LLVM debugger standard on Apple platforms and cross-platform native debugging.
**Usage:** "lldb's backtrace on crash re-runs the exact customer failure."
**Related:** gdb, DWARF, breakpoint

### gdb (GNU Debugger)
**Meaning:** The classic open-source debugger for native Linux/C/C++ applications.
**Usage:** "gdb batch mode extracts the core stack in CI overnight."
**Related:** lldb, core dump, backtrace

### WinDbg
**Meaning:** Microsoft's kernel/user-mode debugger and primary consumer of Windows dumps.
**Usage:** "Open the minidump in WinDbg and !analyze -v does the first pass."
**Related:** !analyze, symbol server, SOS

### !analyze -v (WinDbg)
**Meaning:** WinDbg's automated crash-summary command classifying faults, stacks, and probable causes.
**Usage:** "!analyze -v pointed straight at the freed-list corruption."
**Related:** WinDbg, crash dump, heap corruption

### !heap (WinDbg heap analysis)
**Meaning:** WinDbg extension inspection of NT heap segments, allocations, and corruption.
**Usage:** "!heap -p -a on the faulting address showed the overwritten header."
**Related:** heap corruption, full dump, UMDH

### heap corruption
**Meaning:** Metadata/user data overwriting allocator structures, crashing later at a distance from the bug.
**Usage:** "Heap corruption surfaced three calls after the actual overflow."
**Related:** !heap, AddressSanitizer, page heap

### page heap (Windows diagnostics)
**Meaning:** A debug heap placing guard pages around allocations to fault immediately on overflow.
**Usage:** "Page heap turned a delayed corruption into an instant fault."
**Related:** heap corruption, gflags, application verifier

### Application Verifier
**Meaning:** Microsoft's runtime verifier enabling heap/security/code checks per application.
**Usage:** "Application Verifier with page heap reproduced the crash in minutes."
**Related:** page heap, gflags, reliable debugging

### gflags (Global Flags)
**Meaning:** Windows tool enabling debug settings (page heap, show loader snaps) per image/system.
**Usage:** "gflags +hpa enabled page heap for the support repro."
**Related:** Application Verifier, page heap, loader snaps

### loader snaps
**Meaning:** Verbose dynamic-linker logging (gflags +sls) tracing DLL load/search behavior.
**Usage:** "Loader snaps revealed the side-by-side DLL shadowing."
**Related:** gflags, DLL search, load failures

### core dump (Linux/Unix)
**Meaning:** A post-crash image of process memory written by the kernel for debugger analysis.
**Usage:** "The core dump opened in gdb with full symbols attached."
**Related:** gdb, coredumpctl, ulimit -c

### coredumpctl
**Meaning:** systemd's tool listing, retrieving, and inspecting stored core dumps on Linux.
**Usage:** "coredumpctl info shows the truncated stack instantly."
**Related:** core dump, systemd-coredump, backtrace

### systemd-coredump
**Meaning:** The systemd service capturing and storing core dumps centrally for inspection.
**Usage:** "systemd-coredump limits kept a runaway app from filling the disk."
**Related:** coredumpctl, core dump, limits

### apport / whoopsie (Ubuntu crash reporting)
**Meaning:** Ubuntu's automatic crash detection/reporting stack forwarding dumps to vendors/Launchpad.
**Usage:** "Apport filed the crash with the binary package version attached."
**Related:** core dump, crash reporting, vendor intake

### crashpad (Chromium crash handler)
**Meaning:** Chromium's cross-platform crash-collection handler writing minidumps and uploading reports.
**Usage:** "Crashpad captured the GPU process death Electron couldn't see."
**Related:** minidump, Breakpad, exception handler

### Breakpad (legacy Chromium crash reporting)
**Meaning:** Google's predecessor to Crashpad for cross-platform minidump capture and symbolication.
**Usage:** "Breakpad's symbol format still feeds some legacy pipelines."
**Related:** Crashpad, minidump, symbolication

### Sentry / crash reporting SDK (desktop)
**Meaning:** Third-party in-app crash capture/upload/symbolication services integrated into desktop apps.
**Usage:** "Sentry grouping collapsed ten thousand dupes into one ticket."
**Related:** crashpad, minidump, symbolication

### symbol upload (crash pipeline)
**Meaning:** Publishing per-release PDB/dSYM/sym files so incoming dumps symbolicate server-side.
**Usage:** "Symbol upload runs before the release is announced, always."
**Related:** symbol server, symbolication, dSYM

### stack symbolication pipeline
**Meaning:** The automated server flow indexing symbols and resolving raw crash stacks to source.
**Usage:** "The stack symbolication pipeline tags releases by version automatically."
**Related:** symbol upload, crash reporting, grouping

### crash grouping / fingerprinting
**Meaning:** Clustering dumps by normalized stack/hash so one bug becomes one issue.
**Usage:** "Crash grouping fingerprinted by top non-framework frames."
**Related:** deduplication, symbolication, issue tracking

### regression detection (crash rates)
**Meaning:** Statistical alerting when a version's crash-free rate degrades versus baseline.
**Usage:** "Regression detection halted rollout before the weekend spike."
**Related:** staged rollout, telemetry, crash-free users

### crash-free users rate
**Meaning:** The headline release metric: proportion of active users with zero crashes in a window.
**Usage:** "Crash-free users dipped after the GPU driver update, not ours."
**Related:** regression detection, metrics, staged rollout

### hang rate (not-responding rate)
**Meaning:** Sessions scoring as hung/not-responding, tracked alongside crashes for desktop quality.
**Usage:** "Hang rate spiked on the low-end VMs with software rendering."
**Related:** hang analysis, not responding, WER

### not responding (Windows hung window)
**Meaning:** Windows' ghosted-title state after a UI thread ignores input beyond the timeout.
**Usage:** "Not responding in Task Manager means the message pump is starved."
**Related:** message loop, hang analysis, ghost window

### ghost window
**Meaning:** Windows' frozen placeholder window drawn for a hung GUI thread.
**Usage:** "The ghost window is Windows admitting the UI thread is wedged."
**Related:** not responding, hang dump, message loop

### deadlock detection (native)
**Meaning:** Finding lock-order cycles keeping threads blocked forever, via dumps, TSan, or lock tracing.
**Usage:** "Deadlock detection in the dump showed AB-BA ordering instantly."
**Related:** TSan, hang analysis, lock ordering

### lock ordering (deadlock prevention)
**Meaning:** A global acquisition order ruling out circular waits between locks.
**Usage:** "Documented lock ordering ended our two famous deadlocks."
**Related:** deadlock detection, mutex discipline, concurrency

### spin lock / busy wait diagnosis
**Meaning:** Recognizing threads burning CPU waiting instead of sleeping, via samples and perf counters.
**Usage:** "Busy-wait diagnosis traced the 100% core to a spin-down bug."
**Related:** sampling profiler, CPU profiling, ETW

### CPU profiling (native)
**Meaning:** Attributing execution time to functions/threads via sampling, instrumentation, or ETW counters.
**Usage:** "CPU profiling proved idle threads, not the kernel, ate the battery."
**Related:** sampling profiler, ETW, WPA

### I/O profiling (native)
**Meaning:** Tracing reads/writes, queues, and latency to locate disk-bound stalls (ETW/WPA, iostat, Instruments IO).
**Usage:** "I/O profiling blamed antivirus scanning, repeatedly."
**Related:** WPA, ETW, Instruments

### GPU profiling (desktop)
**Meaning:** Measuring draw calls, shader time, and present stalls for rendered UI/games.
**Usage:** "GPU profiling showed the compositor waiting on a fence."
**Related:** rendering, ETW GPU, overdraw

### memory profiler (native, general)
**Meaning:** Tools measuring allocation, retention, and native/managed heap growth over time.
**Usage:** "The memory profiler screenshot went straight into the bug."
**Related:** native heap profiling, managed heap dump, leaks

### allocation profiling
**Meaning:** Sampling/recording allocation sites and sizes to find churn and growth drivers.
**Usage:** "Allocation profiling cut per-keystroke garbage by ninety percent."
**Related:** native heap profiling, GC profiling, sampling

### GC profiling (.NET desktop)
**Meaning:** ETW/dotnet counters for allocation rates, collections, pause times, and large-object heap.
**Usage:** "GC profiling exposed the LOH churn from image decoding."
**Related:** PerfView, dotnet-trace, managed heap

### large object heap (LOH)
**Meaning:** The .NET GC region for big objects, prone to fragmentation and expensive compaction.
**Usage:** "LOH fragmentation grew RSS while live data stayed flat."
**Related:** GC profiling, fragmentation, heap dump

### fragmentation (memory)
**Meaning:** Free memory scattered into unusable gaps, inflating footprint despite low live data.
**Usage:** "Fragmentation, not leaks, explained the steady RSS climb."
**Related:** heap analysis, LOH, allocator behavior

### memory leak (native desktop)
**Meaning:** Allocations becoming unreachable yet never unreclaimed, growing footprint over uptime.
**Usage:** "The memory leak was one forgotten free per document import."
**Related:** native heap profiling, UMDH, Leaks instrument

### double free
**Meaning:** Freeing the same allocation twice, corrupting allocator metadata and crashing unpredictably.
**Usage:** "Double free under ASan named the second free site exactly."
**Related:** heap corruption, AddressSanitizer, ownership

### use-after-free
**Meaning:** Accessing memory after release: a stale pointer dereference or callback into dead objects.
**Usage:** "Use-after-free on the cancelled download explained the flaky crash."
**Related:** AddressSanitizer, lifetime bugs, dangling pointers

### dangling pointer
**Meaning:** A pointer to freed/repurposed memory retained past the object's lifetime.
**Usage:** "The dangling pointer in the timer callback bit only under load."
**Related:** use-after-free, object lifetime, weak references

### null dereference
**Meaning:** Dereferencing a null pointer, typically misunderstanding optional/empty states.
**Usage:** "Null dereference at 0x8 is the empty-selection path."
**Related:** access violation, crash analysis

### stack overflow (crash)
**Meaning:** Exhausting the call stack via deep/unbounded recursion, guarded by guard pages.
**Usage:** "Stack overflow from recursive-descent on crafted input was the fuzz find."
**Related:** recursion depth, guard page, crash dump

### guard page (stack protection)
**Meaning:** A no-access page at the stack limit converting overflow into a catchable fault.
**Usage:** "The guard page fired before corruption could spread."
**Related:** stack overflow, SEH, memory protection

### stack smashing / canaries
**Meaning:** Compiler-inserted stack cookies detecting buffer overwrites before return addresses are used.
**Usage:** "Stack canaries killed the exploit and left a clean abort."
**Related:** buffer overflow, fortify, security mitigations

### buffer overflow (native)
**Meaning:** Writing past an allocation corrupting adjacent data, metadata, or return addresses.
**Usage:** "Buffer overflow fuzzing hardened the image decoder for good."
**Related:** ASan, stack canaries, exploitation

### integer overflow (native crash/security)
**Meaning:** Arithmetic exceeding range, wrapping sizes into undersized allocations.
**Usage:** "Integer overflow in the size calc caused the tiny allocation."
**Related:** buffer overflow, UBSan, validation

### fuzzing (desktop native parsers)
**Meaning:** Mutational testing of file/network parsers hunting crashes before attackers do.
**Usage:** "Fuzzing the project loader for a week found three crashes."
**Related:** libFuzzer, corpus, AddressSanitizer

### libFuzzer
**Meaning:** LLVM's coverage-guided fuzzer harnessing in-process parsers with sanitizers.
**Usage:** "libFuzzer grew the corpus until the decoder confessed."
**Related:** fuzzing, coverage-guided, ASan

### coverage-guided fuzzing
**Meaning:** Fuzzing steered by new-code-coverage feedback to reach deeper paths.
**Usage:** "Coverage-guided fuzzing beat random mutation by orders."
**Related:** libFuzzer, corpus minimization

### minimizer (fuzz corpus)
**Meaning:** Reducing crashing inputs to the smallest reproducer preserving the fault.
**Usage:** "The minimizer shrank the crash file to eleven bytes."
**Related:** fuzzing, reproducers, triage

### hang reproduction (deterministic replay)
**Meaning:** Dedicated capture/replay of thread schedules to reproduce intermittent hangs/races.
**Usage:** "Deterministic replay finally reproduces the Monday-morning hang."
**Related:** race reproduction, recordings, debugging

### deterministic replay debugging
**Meaning:** Record-and-replay execution (rr, TTD) letting debuggers run backward and repeat flakes.
**Usage:** "Deterministic replay debugging watched the race happen frame by frame."
**Related:** Time Travel Debugging (TTD), rr, WinDbg

### Time Travel Debugging (TTD)
**Meaning:** Microsoft's WinDbg record/replay extension for reverse native debugging of traces.
**Usage:** "TTD stepped backward from the corrupted write to its origin."
**Related:** deterministic replay debugging, WinDbg

### rr (reverse record-replay debugger)
**Meaning:** The Linux record/replay tool enabling reversible debugging of native processes.
**Usage:** "rr replayed the flaky race identically, ten times in a row."
**Related:** deterministic replay debugging, gdb scripting

### core file size limits (ulimit -c)
**Meaning:** Kernel/user limits deciding whether and how completely dumps are written.
**Usage:** "ulimit -c 0 silently explained our missing Linux cores."
**Related:** core dump, coredumpctl, disk space

### apport limits / dump throttling
**Meaning:** System crash collectors throttling frequency/size to prevent disk exhaustion by crash loops.
**Usage:** "Crash throttling hid the loop until we raised the limit locally."
**Related:** systemd-coredump, core limits, crash loops

### crash loop (startup crash loop)
**Meaning:** A failure at launch repeating every start, often from corrupted persisted state.
**Usage:** "The crash loop was bad state, so clearing the profile fixed it."
**Related:** corrupted state, safe mode, recovery

### corrupted local state recovery
**Meaning:** Detecting and quarantining invalid preferences/caches after crash-looping updates.
**Usage:** "Corrupted local state recovery renames the bad profile and boots clean."
**Related:** crash loop, safe mode, data migration

### safe mode (app troubleshooting)
**Meaning:** A degraded launch skipping extensions/caches/hardware paths to isolate faults.
**Usage:** "Safe mode proved the crash was a broken plugin, not core code."
**Related:** crash loop, plugin isolation, diagnostics

### launch diagnostics (verbose startup logging)
**Meaning:** Structured early-startup logs identifying slow/failing init steps before UI appears.
**Usage:** "Launch diagnostics blamed the font cache rebuild, not the network."
**Related:** startup profiling, ETW, logging

### startup profiling
**Meaning:** Timing each initialization stage to attack cold-start latency systematically.
**Usage:** "Startup profiling moved three seconds of imports off the hot path."
**Related:** launch diagnostics, ETW, lazy loading

### lazy loading (startup)
**Meaning:** Deferring heavy modules/plugins until first real use to speed launch.
**Usage:** "Lazy loading made cold start feel instant."
**Related:** startup profiling, plugin loading, initialization order

### delayed initialization (hang pattern)
**Meaning:** Blocking the UI thread on initialization that belongs on a background worker with progress.
**Usage:** "Delayed initialization belonged behind the splash screen async."
**Related:** hang analysis, main-thread blocking, async init

### main-thread blocking (UI freeze)
**Meaning:** Long synchronous work on the UI/message thread freezing input and repaint.
**Usage:** "Main-thread blocking showed up as the five-second beachball."
**Related:** hang analysis, message loop, async work

### beachball (macOS spinning wait cursor)
**Meaning:** macOS's spinning-pinwheel indicating a busy/not-responding main thread.
**Usage:** "The beachball means sample the main thread before force-quitting."
**Related:** hang analysis, Instruments, main-thread blocking

### wait chain analysis (Windows)
**Meaning:** Tracing which thread/resource a hung thread waits on (WCT) to find deadlock owners.
**Usage:** "Wait chain analysis named the RPC thread holding our lock."
**Related:** deadlock detection, hang dump, WCT

### WCT (Wait Chain Traversal)
**Meaning:** The Windows API reconstructing cross-process wait chains for hung-thread diagnosis.
**Usage:** "WCT walked from our UI thread to the stuck service call."
**Related:** wait chain analysis, hang analysis

### thread dump (native)
**Meaning:** All thread stacks at an instant for hang/deadlock/live-lock diagnosis without crashing.
**Usage:** "A thread dump while hung is worth a thousand guesses."
**Related:** hang dump, sampled stacks, jstack equivalent

### live lock
**Meaning:** Threads continuously retrying/reacting without progress, burning CPU unlike a deadlock.
**Usage:** "Live lock between two sync engines pegged both cores."
**Related:** deadlock detection, spin diagnosis, contention

### lock contention profiling
**Meaning:** Measuring wait time/callsites per lock to find hot synchronization bottlenecks.
**Usage:** "Lock contention profiling moved the cache lock off the hot path."
**Related:** deadlock detection, ETW, sampling

### futex / wait profiling (Linux)
**Meaning:** Kernel wait-queue analysis (perf/futex) exposing contended synchronization primitives.
**Usage:** "Futex wait profiling found the allocator lock convoy."
**Related:** perf, lock contention, Linux debugging

### perf (Linux profiling)
**Meaning:** Linux kernel perf tool recording cycles, caches, branches, and tracepoints for native apps.
**Usage:** "perf record -g made the hotspot undeniable in minutes."
**Related:** sampled stack, flame graph, futex

### perf top / perf stat
**Meaning:** Live/perfstat views of hotspots and counters (IPC, cache misses, context switches).
**Usage:** "perf stat showed cache-miss-bound code needing layout work."
**Related:** perf, hardware counters

### hardware counters (PMU)
**Meaning:** CPU performance-monitoring units counting cycles, misses, and stalls per instruction stream.
**Usage:** "Hardware counters proved the loop was memory-bound, not branch-bound."
**Related:** perf, VTune, WPA counters

### VTune (Intel profiler)
**Meaning:** Intel's deep CPU/GPU hotspot and threading profiler for native Windows/Linux code.
**Usage:** "VTune's memory-access analysis guided our struct reordering."
**Related:** hardware counters, sampling profiler

### Instruments Time Profiler (macOS)
**Meaning:** Sample-based CPU attribution in Instruments for AppKit/SwiftUI main-thread hangs.
**Usage:** "Time Profiler stacks sorted the beachball in one capture."
**Related:** Instruments, sampled stack, hang analysis

### signposts (Instruments/OSSignposter)
**Meaning:** Lightweight developer-emitted interval/event markers visualized in Instruments timelines.
**Usage:** "Signposts outlined decode, layout, and present phases cleanly."
**Related:** Instruments, os_log, timeline analysis

### os_signpost (Apple logging points)
**Meaning:** Code instrumentation emitting signpost intervals for macOS profiling tools.
**Usage:** "os_signpost intervals bracketed the image decode precisely."
**Related:** signposts, OSSignposter, Instruments

### ETW providers (custom app)
**Meaning:** App-defined ETW event providers/SDKs emitting structured markers for WPA tracing.
**Usage:** "Custom ETW providers put our phases beside kernel events."
**Related:** ETW, WPA, manifest-based tracing

### manifest-based ETW provider
**Meaning:** An XML-manifest-declared ETW provider registered with the OS for tooling discovery.
**Usage:** "The manifest-based ETW provider made events show up in WPR."
**Related:** ETW providers, wevtutil, mc.exe

### mc.exe (manifest compiler)
**Meaning:** Microsoft's tool compiling ETW manifests into provider registration/resource binaries.
**Usage:** "mc.exe runs in the build before linking the provider code."
**Related:** manifest-based ETW provider, ETW

### user-mode tracing (ETW session)
**Meaning:** A configured ETW session collecting provider events into an .etl file for analysis.
**Usage:** "Start the user-mode tracing session before reproducing locally."
**Related:** ETW, .etl, WPA

### .etl file (trace file)
**Meaning:** Event Tracing for Windows binary log analyzed by WPA/PerfView.
**Usage:** "Ship the .etl with the bug; timelines beat descriptions."
**Related:** ETW session, WPA, PerfView

### diagnostic switches (desktop logging levels)
**Meaning:** Runtime settings raising logging verbosity for support reproductions without rebuilds.
**Usage:** "Flip the diagnostic switches and relaunch to capture the missing trace."
**Related:** logging levels, verbose logging, support bundles

### support bundle (diagnostic package)
**Meaning:** A one-click collected zip of logs, dumps, system info, and versions for support.
**Usage:** "The support bundle had the exact crash dump support needed."
**Related:** crash reporting privacy, telemetry, diagnostics

### system information capture (dxdiag/msinfo style)
**Meaning:** Automated collection of OS, drivers, GPU, and runtime versions attached to bug reports.
**Usage:** "System information capture showed the ancient GPU driver instantly."
**Related:** dxdiag, support bundle, environment fingerprint

### dxdiag (DirectX Diagnostic)
**Meaning:** Windows' built-in DirectX/driver diagnostic report tool.
**Usage:** "dxdiag output identified the broken overlay driver."
**Related:** system information capture, GPU drivers, drivers

### driver conflict diagnosis (desktop rendering)
**Meaning:** Isolating GPU/display driver faults causing hangs/crashes via safe modes and blocklists.
**Usage:** "Driver conflict diagnosis fell back to software rendering to confirm."
**Related:** GPU profiling, blocklist, safe mode

### GPU blocklist (rendering fallback)
**Meaning:** Maintained lists of buggy driver/device combos forcing software or safer GPU paths.
**Usage:** "The GPU blocklist saved users from a known shader compiler crash."
**Related:** driver conflict diagnosis, Chromium blocklist, fallback rendering

### software rendering fallback
**Meaning:** CPU rasterization path used when GPU acceleration is unsafe/unavailable.
**Usage:** "Software rendering fallback kept the app alive on broken drivers."
**Related:** GPU blocklist, SwiftShader, ANGLE

### ANGLE (graphics abstraction layer)
**Meaning:** Translating OpenGL ES/Vulkan to Direct3D for consistent portable rendering.
**Usage:** "ANGLE crashes were driver crashes wearing a translation layer."
**Related:** GPU drivers, rendering backends, translation layers

### SwiftShader (software Vulkan/GL)
**Meaning:** Google's CPU Vulkan/OpenGL implementation used as renderer fallback in Chromium apps.
**Usage:** "SwiftShader fallback proved our shaders fine and drivers guilty."
**Related:** software rendering fallback, ANGLE

### heap snapshot (JS/native hybrid apps)
**Meaning:** Point-in-time heap graphs for Electron/JS layers diagnosing retained DOM/JS objects.
**Usage:** "A heap snapshot showed detached DOM nodes retained by listeners."
**Related:** managed heap dump, DevTools heap profiler, leaks

### DevTools heap profiler (Electron)
**Meaning:** Chromium DevTools allocation/retention analysis for renderer JS heap growth.
**Usage:** "The DevTools heap profiler caught the listener leak in minutes."
**Related:** heap snapshot, memory profiler, Electron

### retained size (heap analysis)
**Meaning:** Memory freed if an object were collected, attributing leak ownership in heap graphs.
**Usage:** "Retained size indicted the single global cache entry."
**Related:** heap snapshot, GC roots, dominator tree

### dominator tree (heap graph)
**Meaning:** Ownership hierarchy showing which retainer keeps objects alive in heap snapshots.
**Usage:** "The dominator tree walked straight to the leaked editor."
**Related:** retained size, GC roots, heap snapshot

### detached DOM node leak
**Meaning:** Removed DOM elements retained by JS references, growing renderer memory invisibly.
**Usage:** "Detached DOM node leak survived every tab close until we cleared listeners."
**Related:** DevTools heap profiler, listener leaks, Electron

### event listener leak (desktop webview)
**Meaning:** Forgotten listeners/intervals retaining windows/documents past their UI lifetime.
**Usage:** "The event listener leak pinned every closed settings window."
**Related:** detached DOM node leak, heap snapshot

### timer leak (desktop)
**Meaning:** Intervals/timeouts retaining dead windows/contexts indefinitely.
**Usage:** "A five-second timer leak held the whole document graph alive."
**Related:** event listener leak, retain cycles, heap snapshot

### subscription leak (desktop apps)
**Meaning:** Unremoved event bus/OS notifications subscriptions retaining disposed components.
**Usage:** "Subscription leak duplicated handlers on every reopen."
**Related:** event listener leak, retain cycles, disposal patterns

### disposal pattern (desktop components)
**Meaning:** Deterministic teardown (unsubscribe, cancel timers, release native handles) on close.
**Usage:** "A written disposal pattern ended the flaky teardown crashes."
**Related:** subscription leak, RAII, destructors

### RAII (native resource cleanup)
**Meaning:** C++-style binding resource lifetime to object scope for exception-safe cleanup.
**Usage:** "RAII guards closed the handle on every early-return path."
**Related:** disposal pattern, smart pointers, destructors

### smart pointer (lifetime management)
**Meaning:** Ownership wrappers (unique/shared/weak_ptr) encoding lifetime and cycles in native code.
**Usage:** "Weak_ptr broke the cycle the shared_ptr pair created."
**Related:** RAII, retain cycle, ownership

### weak reference (cycle breaking)
**Meaning:** A non-owning back-reference allowing owners to die without dangling access risk.
**Usage:** "Weak references in delegates are the desktop default now."
**Related:** smart pointer, strong/weak, observer patterns

### finalizer / destructor
**Meaning:** Last-chance cleanup hooks whose timing/order native and managed runtimes guarantee unevenly.
**Usage:** "A finalizer-dependent destructor delayed file release by minutes."
**Related:** disposal pattern, RAII, GC finalization

### handle leak (kernel object leak)
**Meaning:** Lost handles (files, GDI, sockets) exhausting quotas: visible in Task Manager/dumps.
**Usage:** "Handle leak count in the dump climbed every export."
**Related:** Resource leaks, !handle, Task Manager columns

### GDI handle leak
**Meaning:** Leaked brushes/bitmaps/fonts exhausting the per-process GDI quota, blanking UI.
**Usage:** "GDI handle leak turned window borders black after an hour."
**Related:** handle leak, USER objects, rendering leaks

### USER object quota
**Meaning:** Windows' per-process limit on window/menu/icon handles causing mysterious UI failures.
**Usage:** "Hitting the USER object quota silently broke new windows."
**Related:** GDI handle leak, handle counts, limits

### file descriptor leak (Linux/macOS)
**Meaning:** Unclosed sockets/files exhausting RLIMIT_NOFILE and failing opens mysteriously.
**Usage:** "File descriptor leak showed up as EMFILE in every log line."
**Related:** handle leak, lsof, resource limits

### lsof (open file diagnosis)
**Meaning:** The Unix tool listing open files/sockets per process for leak/resource diagnosis.
**Usage:** "lsof -p proved we held two thousand sockets open."
**Related:** file descriptor leak, resource diagnosis

### !handle (WinDbg handle enumeration)
**Meaning:** WinDbg command enumerating process handles/types for leak and type analysis.
**Usage:** "!handle counts fingerprinted the duplicated font handles."
**Related:** handle leak, GDI handle leak, WinDbg

### resource leak (general desktop)
**Meaning:** Any finite OS resource (handles, sockets, GPU textures) acquired without release.
**Usage:** "Add resource leak telemetry to the support bundle counters."
**Related:** handle leak, file descriptor leak, GPU memory

### GPU memory leak
**Meaning:** Unreleased textures/buffers accumulating in driver-visible graphics memory.
**Usage:** "GPU memory leak shrank after we disposed the render targets."
**Related:** resource leak, rendering resources, disposal

### texture leak (graphics)
**Meaning:** Retained GPU images/bitmaps from unclosed previews/thumbnails.
**Usage:** "The texture leak followed the thumbnail cache bug."
**Related:** GPU memory leak, disposal pattern, thumbnails

### shader compile stall
**Meaning:** Synchronous shader compilation hitches perceived as UI freezes in GPU-accelerated apps.
**Usage:** "Shader compile stall tracked to first-use effects; prewarm fixed it."
**Related:** GPU profiling, jank, warming caches

### jank (UI frame drops)
**Meaning:** Missed frame deadlines causing visible stutter in animated/scrolling desktop UI.
**Usage:** "Jank analysis showed layout thrashing on every keystroke."
**Related:** frame time, main-thread blocking, rendering pipeline

### frame time (rendering budget)
**Meaning:** Per-frame duration budget (16.7ms at 60Hz) whose overruns produce jank.
**Usage:** "Frame time histograms replaced average FPS in our reviews."
**Related:** jank, vsync, rendering

### vsync (vertical sync behavior)
**Meaning:** Synchronizing presents to display refresh, preventing tearing at a latency cost.
**Usage:** "Vsync off restored pen latency but tore during pans."
**Related:** frame time, present timing, tearing

### tearing (screen tearing)
**Meaning:** Visible seam artifacts when presents misalign with display refresh.
**Usage:** "Tearing on the external monitor pointed at composition timing."
**Related:** vsync, compositor, present

### compositor stall
**Meaning:** Desktop window compositor (DWM/CoreGraphics) delays causing frames to queue/drop.
**Usage:** "Compositor stall in the trace explained the global micro-freezes."
**Related:** DWM, frame time, ETW graphics
