# Dynamic Analysis

Terms for observing a program while it runs: breakpoints, tracing, stepping, API monitoring, sandboxing, taint analysis and coverage.

### breakpoint
**Meaning:** A point in a program where execution halts so a debugger can inspect state.
**Usage:** "I set a breakpoint on the entry of the validation routine and dumped the argument buffer."
**Related:** software breakpoint, hardware breakpoint, watchpoint, step

### software breakpoint
**Meaning:** A breakpoint implemented by replacing the target instruction byte with a trap instruction.
**Usage:** "Software breakpoints show up in memory as `CC`, so integrity checks can catch them."
**Related:** breakpoint, trap, patching, anti-debug

### hardware breakpoint
**Meaning:** A breakpoint implemented by the CPU's debug registers on an address or access type, without modifying code.
**Usage:** "The check sum matched because I used a hardware breakpoint instead of a software one."
**Related:** breakpoint, debug register, watchpoint, anti-debug

### memory breakpoint
**Meaning:** A breakpoint that triggers when an address range is read, written or executed.
**Usage:** "A memory breakpoint on the page caught the write to the license flag."
**Related:** hardware breakpoint, watchpoint, page guard, access breakpoint

### watchpoint
**Meaning:** A breakpoint that fires when a value or memory location is accessed, usually on write.
**Usage:** "A watchpoint on the counter showed exactly which thread incremented it."
**Related:** hardware breakpoint, access breakpoint, memory breakpoint

### single-stepping
**Meaning:** Executing one instruction or line at a time under debugger control.
**Usage:** "Single-stepping through the decryption loop made the key schedule obvious."
**Related:** trap flag, stepping, breakpoint, trace

### step over
**Meaning:** Stepping to the next line while letting a called function run to completion.
**Usage:** "Step over the sleep call, otherwise you are sitting here for a minute."
**Related:** step into, stepping, call, debugger

### step into
**Meaning:** Stepping into the next call, so execution stops at the first instruction of the callee.
**Usage:** "Step into the comparison helper to see which byte differs."
**Related:** step over, step out, stepping

### step out
**Meaning:** Running until the current function returns, stopping back in its caller.
**Usage:** "Step out and check the return value in EAX."
**Related:** step into, return value, stepping

### trap flag (TF)
**Meaning:** A CPU flag that causes a single-step exception after each instruction, used for tracing.
**Usage:** "Debuggers trace by setting the trap flag in the saved flags word."
**Related:** single-stepping, exception, tracing, anti-debug

### tracing
**Meaning:** Recording the sequence of executed code, calls, or API events during a run.
**Usage:** "The API trace showed the program opening a device before it ever touched the license file."
**Related:** execution trace, API monitoring, logging, coverage

### execution trace
**Meaning:** A chronological log of instructions, blocks or events produced by a run.
**Usage:** "The execution trace is five million blocks; we filtered it to the code after startup."
**Related:** tracing, coverage, breakpoint, logging

### trace log
**Meaning:** The saved record of a tracing session used for offline analysis.
**Usage:** "The trace log pinpoints the exact call where the argument turns negative."
**Related:** tracing, execution trace, logging

### API monitoring (API monitor)
**Meaning:** Observing calls made to operating-system or library functions, including arguments and return values.
**Usage:** "API monitoring shows the registration key is passed to the network layer, not stored locally."
**Related:** API hook, tracing, argument capture, WinAPI

### API hook
**Meaning:** An interception of an API call so a tool can log or alter its behavior.
**Usage:** "An API hook on the file open routine revealed the hidden directory."
**Related:** API monitoring, IAT hook, hooking

### argument capture
**Meaning:** Recording the arguments a function receives, typically at entry to a call.
**Usage:** "Argument capture on the `DeviceIoControl` call gave us the ioctl code and buffer layout."
**Related:** API monitoring, breakpoint, logging, lua script

### sandbox detonation
**Meaning:** Running a sample inside an isolated environment to observe its behavior safely.
**Usage:** "Sandbox detonation produced a process tree and a set of dropped files."
**Related:** sandbox, behavioral analysis, isolation, monitoring

### sandbox
**Meaning:** A controlled, isolated environment where untrusted code runs while its actions are recorded.
**Usage:** "The sandbox reports network beacons at a one-minute interval."
**Related:** sandbox detonation, isolation, virtual machine, emulation

### behavioral analysis
**Meaning:** Classifying a program from what it does at run time rather than from its code.
**Usage:** "Behavioral analysis alone calls it a dropper: it writes one file and starts a process."
**Related:** sandbox detonation, API monitoring, trace, heuristic

### taint analysis
**Meaning:** Tracking which data is derived from an untrusted source to find where it influences control flow or output.
**Usage:** "Taint analysis marked the password buffer as tainted and followed it into the comparison."
**Related:** data flow, dynamic taint, propagation, symbolic execution

### dynamic taint analysis
**Meaning:** Performing taint tracking at run time, marking inputs and observing their propagation through instructions.
**Usage:** "Dynamic taint analysis flagged the key as derived from the input file, not from code."
**Related:** taint analysis, VEX IR, instrumentation, data flow

### code coverage
**Meaning:** The measure of which basic blocks, functions or lines executed during a run.
**Usage:** "Coverage stopped at 60 percent because the rest of the code sits behind a hardware check."
**Related:** edge coverage, block coverage, fuzzing, tracing

### edge coverage
**Meaning:** A coverage measure recording which control-flow edges were traversed, used heavily by fuzzers.
**Usage:** "Edge coverage found a new path when the second byte was set to zero."
**Related:** code coverage, fuzzing, coverage map, feedback

### coverage map
**Meaning:** A shared-memory structure where an instrumented program records which coverage slots were hit.
**Usage:** "The fuzzer reads the coverage map after each run to decide whether the input is interesting."
**Related:** edge coverage, fuzzing, instrumentation, shared memory

### instrumentation
**Meaning:** Adding code or hooks to a program so its execution can be observed or measured.
**Usage:** "Binary instrumentation gave us call counts for every function without a rebuild."
**Related:** DBI, hooking, coverage, Frida

### dynamic binary instrumentation (DBI)
**Meaning:** Running a program under a tool that inserts analysis code into it on the fly.
**Usage:** "Dynamic binary instrumentation let us log every memory access of the shipped binary."
**Related:** instrumentation, taint analysis, emulation, Pintool

### emulation
**Meaning:** Running code inside a software CPU that models instructions, memory and sometimes the OS.
**Usage:** "Emulation from the entry of the unpacked region revealed the decrypted second stage."
**Related:** emulator, symbolic execution, unicorn engine, tracing

### symbolic execution
**Meaning:** Executing a program with symbolic inputs, collecting path constraints that can be solved to reach a target.
**Usage:** "Symbolic execution solved the six-byte key in seconds once we stripped the checksum branch."
**Related:** constraint solving, path exploration, SMT solver, taint

### concolic execution
**Meaning:** A mix of concrete execution and symbolic tracking that follows one real path while collecting constraints.
**Usage:** "Concolic execution walked the license check and printed the exact input that passes it."
**Related:** symbolic execution, path constraint, SMT solver

### path constraint
**Meaning:** The accumulated conditions a path requires of the input to be taken.
**Usage:** "The path constraint on the last branch was just `input[0] == 'A'`."
**Related:** symbolic execution, concolic execution, solver

### SMT solver
**Meaning:** A tool that decides satisfiability of constraints and produces a value satisfying them.
**Usage:** "The SMT solver returned a string that bypasses the whole check in one shot."
**Related:** constraint solving, symbolic execution, path constraint

### time-travel tracing
**Meaning:** Recording execution so a debugger can step backwards through the history of a run.
**Usage:** "Time-travel tracing let me go back one step and see the register that was clobbered."
**Related:** record and replay, reverse debugging, trace

### snapshot debugging
**Meaning:** Capturing a full process state so the run can be resumed, replayed or shared later.
**Usage:** "I took a snapshot right before the decryption so the next session can start there."
**Related:** core dump, crash dump, state capture, debugger

### crash dump
**Meaning:** A saved copy of process memory and registers from a crashed execution, analyzable offline.
**Usage:** "The crash dump points at an out-of-bounds read in the image loader."
**Related:** dump, memory snapshot, postmortem, symbolication

### memory snapshot
**Meaning:** A copy of a process's address space taken at a point in time for comparison or analysis.
**Usage:** "Comparing two memory snapshots located the decrypted configuration buffer."
**Related:** dump, snapshot debugging, diff, memory

### memory diff
**Meaning:** Comparing two snapshots or regions to find values that changed between states.
**Usage:** "The memory diff between before and after the click exposed the toggled flag."
**Related:** memory snapshot, heap scan, watchpoint, checksum

### heap scan
**Meaning:** Searching the process heap or memory for values, pointers or patterns.
**Usage:** "A heap scan for the known prefix found the session object."
**Related:** pattern scan, memory diff, heap, pointer scan

### pointer scan
**Meaning:** Searching memory for pointer chains that reliably lead to a known address across runs.
**Usage:** "A pointer scan gave us a stable path to the health value."
**Related:** pointer chain, heap scan, memory, cheat

### pointer chain
**Meaning:** A sequence of pointer dereferences with fixed offsets that leads from a base address to a target.
**Usage:** "The pointer chain starts at the module base plus 0x10F4 and ends at the player struct."
**Related:** pointer scan, offset, structure recovery, memory

### register dump
**Meaning:** The state of CPU registers shown at a breakpoint or stored in a dump.
**Usage:** "The register dump shows RAX holding the argument we expected from the caller."
**Related:** context, breakpoint, state, debugging

### call stack
**Meaning:** The chain of active calls at a point in time, recovered from the stack.
**Usage:** "The call stack shows the routine was reached from a background worker thread."
**Related:** stack unwinding, trace, breakpoint, frame

### backtrace
**Meaning:** A walk of the call stack from the innermost frame outwards, usually with symbol names.
**Usage:** "The backtrace ended at a JIT buffer with no symbols."
**Related:** call stack, stack unwinding, symbolication

### error injection
**Meaning:** Deliberately making a call or operation fail to observe how the program handles it.
**Usage:** "Error injection on the disk write showed the program never checks the return code."
**Related:** fault injection, API hook, robustness, testing

### fault injection
**Meaning:** Introducing faults at the register, memory or I/O level during execution to test behavior.
**Usage:** "Fault injection in the timer interrupt made the checksum routine take the fallback branch."
**Related:** error injection, anti-analysis, timing check, emulation

### hook logging
**Meaning:** Recording every invocation of a hooked function with its arguments and result.
**Usage:** "Hook logging on the crypto API dumped the plaintext before encryption."
**Related:** hooking, API monitoring, argument capture, trace

### trace filtering
**Meaning:** Narrowing a recorded run to the events or address range that matter.
**Usage:** "Trace filtering to our module's address range cut the log from 800k to 200 lines."
**Related:** tracing, execution trace, logging

### watch list
**Meaning:** A set of addresses or values a debugger or monitor continuously checks for changes.
**Usage:** "I added all three candidate addresses to the watch list and waited for the update tick."
**Related:** watchpoint, memory diff, monitoring

### replay
**Meaning:** Re-running a recorded session or input against the binary to reproduce a behavior.
**Usage:** "The replay hits the same crash every time after 2.4 seconds of audio."
**Related:** record and replay, determinism, input replay, crash

### record and replay
**Meaning:** Capturing execution events so the run can be reproduced exactly later.
**Usage:** "Record and replay made a race condition debuggable."
**Related:** time-travel tracing, determinism, trace

### live patching during debugging
**Meaning:** Changing code or data inside the running process from the debugger to test a hypothesis.
**Usage:** "I flipped the jump condition live and confirmed the next path was the success path."
**Related:** breakpoint, patch, single-stepping, state

### attach
**Meaning:** Connecting a debugger to an already running process instead of launching it fresh.
**Usage:** "Attaching to the process after startup avoids the anti-debug check on the entry point."
**Related:** launch, debugger, process

### detach
**Meaning:** Disconnecting the debugger from the process while letting it continue running.
**Usage:** "Detach before closing the debugger or the process dies with it."
**Related:** attach, debugger, process

### thread enumeration
**Meaning:** Listing the threads of a process with their stacks and states for debugging.
**Usage:** "Thread enumeration found a hidden thread polling the clipboard."
**Related:** call stack, debugger, trace, process

### race condition
**Meaning:** A bug where the outcome depends on the timing or interleaving of concurrent operations.
**Usage:** "The race condition only appears on one core; a debugger break makes it disappear."
**Related:** timing, thread enumeration, determinism, exception

### exception breakpoint
**Meaning:** A debugger setting that halts on a specific CPU or language exception before it is handled.
**Usage:** "An exception breakpoint caught the access violation at the first bad instruction."
**Related:** exception, breakpoint, fault, context

### conditional breakpoint
**Meaning:** A breakpoint that only triggers when an extra expression, such as a register comparison, is true.
**Usage:** "A conditional breakpoint on `rdx == 0x41414141` stopped on the right iteration."
**Related:** breakpoint, expression, hardware breakpoint, logging

### logging breakpoint
**Meaning:** A breakpoint that records a line and continues automatically without stopping.
**Usage:** "I set a logging breakpoint at the loop head to count iterations without pausing."
**Related:** breakpoint, trace, logging, conditional breakpoint

### context
**Meaning:** The complete register and state snapshot a debugger holds for a stopped thread.
**Usage:** "Restore the context before running the next experiment."
**Related:** register dump, breakpoint, state, thread

### run-time configuration
**Meaning:** Settings a program reads at startup that can be altered to change its behavior without rebuilding.
**Usage:** "The run-time configuration file switches on the developer console."
**Related:** config file, flag, environment, launch

### environment variable (env var)
**Meaning:** A name-value pair in the process environment that programs read for configuration.
**Usage:** "Setting the debug environment variable turned on verbose logging."
**Related:** config, launch, injection, process

### launch
**Meaning:** Starting a program under a debugger, tool or monitor from the beginning.
**Usage:** "Launch suspended so the first instruction can be examined before any code runs."
**Related:** attach, breakpoint, entry point, process

### process injection
**Meaning:** Placing code or a thread into another process so it runs with that process's privileges and memory.
**Usage:** "The injector runs the payload after the target's loader has resolved imports."
**Related:** DLL injection, shellcode, thread, hooking

### inline patching during analysis
**Meaning:** Modifying code bytes in the debugger to force a branch or skip a check for testing.
**Usage:** "I patched the branch to always be taken and confirmed the flag is written correctly."
**Related:** patch, breakpoint, condition, dynamic analysis

### trace of system calls (syscall trace)
**Meaning:** A log of kernel calls a process made, with arguments and timestamps.
**Usage:** "The syscall trace shows the process maps a new region just before it jumps to it."
**Related:** syscall, strace, API monitoring, tracing

### strace
**Meaning:** A tool that traces system calls and signals issued by a Linux process.
**Usage:** "strace showed the config file was opened twice before the failure."
**Related:** syscall trace, ltrace, tracing, Linux

### ltrace
**Meaning:** A tool that traces library calls made by a Linux process.
**Usage:** "ltrace showed the comparison returning false on the very first byte."
**Related:** strace, API monitoring, tracing, Linux

### ltrace breakpoint
**Meaning:** An entry point set on a library function to observe calls into that library.
**Usage:** "The library breakpoint nailed the first call that passes the wrong length."
**Related:** breakpoint, API monitoring, ltrace

### time-based analysis
**Meaning:** Deriving information from execution duration, such as timing leaks or sleeps between checks.
**Usage:** "Time-based analysis shows the failure path adds 40 ms, which reveals an extra check."
**Related:** timing check, side channel, tracing, measurement

### side-channel observation
**Meaning:** Extracting information from indirect effects of execution such as timing, cache, or resource use.
**Usage:** "Side-channel observation on the comparison reveals the correct key byte by byte."
**Related:** timing, taint analysis, measurement, oracle

### timing check
**Meaning:** A test of how long an operation takes, used by analyzers or used to detect debuggers and emulators.
**Usage:** "The function fails only if the elapsed time exceeds a few milliseconds; that is an anti-debug timing check."
**Related:** anti-debug, time-based analysis, fault injection, counter

### memory access logging
**Meaning:** Recording every read and write of memory during a run for later analysis.
**Usage:** "Memory access logging found the write that clears the trial flag."
**Related:** instrumentation, watchpoint, VEX IR, trace

### value recording
**Meaning:** Tracking changes to a specific value over the course of a run.
**Usage:** "Value recording showed the checksum drifting by one every time the counter rolled over."
**Related:** watchpoint, memory diff, tracing

### debugger script
**Meaning:** A script written for a debugger to automate breakpoints, dumping and analysis.
**Usage:** "A debugger script renamed the functions and dumped the decrypted buffer at the end."
**Related:** automation, breakpoint, plugin, hooking

### automation
**Meaning:** Driving analysis steps by script instead of by hand, for repeatability and scale.
**Usage:** "Automation triaged fifty samples by running the same breakpoint and dump sequence."
**Related:** debugger script, fuzzing, batch analysis, plugin

### batch analysis
**Meaning:** Running the same automated analysis over many samples and collecting the results.
**Usage:** "Batch analysis flagged the five samples that open the same virtual device."
**Related:** automation, triage, sandbox, clustering

### triage
**Meaning:** A quick first-pass assessment of a sample or binary to decide how deep to go.
**Usage:** "Triage gave us the compiler, the packer and the number of imported crypto functions in one minute."
**Related:** first look, batch analysis, sandbox detonation, identification

### VM introspection
**Meaning:** Reading the memory and state of a virtual machine from outside the guest, for analysis.
**Usage:** "VM introspection bypassed the fact that the sample refuses to run inside a debugger."
**Related:** virtual machine, snapshot, monitoring, anti-VM

### dump analysis
**Meaning:** Studying a memory or process dump to recover structures, code or configuration.
**Usage:** "Dump analysis recovered the decrypted strings from the heap of the running process."
**Related:** dump, memory snapshot, string recovery, postmortem

### event logging
**Meaning:** Capturing ordered events from a program, system or emulator for later review.
**Usage:** "Event logging from the emulator counted the reads of the serial port."
**Related:** tracing, logging, trace

### tracing with a filter
**Meaning:** Running a trace restricted to chosen addresses, ranges or event types to keep the log usable.
**Usage:** "Tracing with a filter on the module's range left only 300 relevant events."
**Related:** trace filtering, tracing, instrumentation
