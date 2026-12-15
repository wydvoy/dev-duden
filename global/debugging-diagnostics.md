### crash dump (core dump, minidump)
**Meaning:** A snapshot of a process's memory, registers and loaded modules captured when it terminates abnormally. A full core dump includes the entire address space; a minidump includes only the stacks and a selected memory region.
**Usage:** "Send me the dump from the crash folder, I'll open it in the debugger and look at the faulting thread."
**Related:** symbol file, stack walk, post-mortem debugging, faulting address

### symbol file (PDB, .debug)
**Meaning:** A separate file mapping addresses in a binary to function names, source lines and local variable locations. Without it a crash dump shows only raw addresses.
**Usage:** "The dump is useless until we get the matching symbol file for build 42; the frames are all unresolved."
**Related:** symbol server, demangling, stack walk, debug information

### symbol server
**Meaning:** A file store that serves binaries and symbol files keyed by a build identifier, so a debugger can resolve any stack automatically. Public servers cover OS and runtime binaries; teams run their own for products.
**Usage:** "Point the debugger at our symbol server and the OS server, then all frames resolve without hunting for binaries."
**Related:** symbol file, build ID, source indexing, debugger

### source indexing
**Meaning:** A recorded link inside a symbol file that lets a debugger fetch the exact source revision for a frame. It turns a stack trace into navigable source code.
**Usage:** "Enable source indexing in the build so support can step through the release stack without a rebuild."
**Related:** symbol file, reproducible build, stack walk

### stack trace (backtrace, callstack)
**Meaning:** The ordered list of active call frames at a point in execution, innermost first. It answers "how did execution get here".
**Usage:** "Attach the full stack trace to the issue, not just the top frame."
**Related:** stack walk, frame pointer, symbol resolution, unwind

### stack walk (unwinding)
**Meaning:** Reconstructing a stack trace from a suspended thread by following return addresses and unwind tables. Modern compilers omit frame pointers, so unwinding relies on metadata rather than a simple pointer chain.
**Usage:** "The stack walk stops after three frames because the binary was built without unwind tables."
**Related:** frame pointer, unwind table, tail call, debugger

### trampoline frame (thunk frame)
**Meaning:** A frame that exists only to redirect a call, such as a lazy binding stub, a compatibility shim or an interposer. It adds noise to every stack trace.
**Usage:** "Ignore the first two frames, they're just a thunk from the default calling convention."
**Related:** stack trace, vtable, dynamic linker, tail call

### tail call
**Meaning:** A call in final position whose frame can be replaced rather than stacked, so it disappears from the trace. Optimized builds omit tail-call frames, which makes a stack look shorter than in debug builds.
**Usage:** "The missing frame is a tail call; the compiler turned it into a jump."
**Related:** stack trace, frame pointer, optimization

### frame pointer (FP, bp)
**Meaning:** A register that points to the current call frame, creating a linked list of frames. Omitting it frees a register for optimization but makes unassisted stack walking impossible.
**Usage:** "Rebuild with frame pointers in the profiling build so the profiler gets complete stacks."
**Related:** unwind table, stack walk, profiler

### faulting address
**Meaning:** The memory address whose access caused the exception, recorded in the crash context. It separates a bad pointer from a bad value.
**Usage:** "The faulting address is near zero, so something dereferenced a null-ish pointer with an offset."
**Related:** access violation, null pointer, crash dump

### access violation (segfault, SIGSEGV)
**Meaning:** A CPU exception raised when a process accesses memory it does not have mapped with the required permissions. On Windows it is an access violation; on POSIX systems the process receives SIGSEGV.
**Usage:** "It dies with a segfault about a minute into the run, always in the same worker thread."
**Related:** null pointer dereference, page fault, crash dump, assertion

### null pointer dereference
**Meaning:** Reading or writing through a pointer that contains zero, or a small offset from zero. Usually an unchecked allocation or an uninitialized field.
**Usage:** "The crash is a null pointer dereference in the response handler because we never set the client on the mock."
**Related:** access violation, undefined behavior, assertion

### assertion failure (assert)
**Meaning:** A runtime check that aborts the process when an invariant is violated. Assertions document what the author believed and are the fastest way to catch a broken assumption.
**Usage:** "The assertion fires only in release because the check was compiled out of debug."
**Related:** invariant, abort, contract, panic

### panic
**Meaning:** An unrecoverable runtime error that terminates or unwinds the current unit of work. Many runtimes attach a message and a stack trace to a panic.
**Usage:** "The job panics with index out of range because we iterate over the buffer before it's filled."
**Related:** recover, abort, exception, stack trace

### abort (SIGABRT)
**Meaning:** Deliberate termination after a fatal error or a failed internal check. On POSIX systems it raises SIGABRT, which can be caught to produce a core dump.
**Usage:** "The process aborts on startup when the license check fails; there's no graceful exit path."
**Related:** assertion, panic, core dump, exit code

### first-chance exception
**Meaning:** An exception notification delivered to a debugger before the program's own handlers see it. It reveals exceptions that are caught silently.
**Usage:** "Enable first-chance exceptions and you'll see a thousand of them in the first second."
**Related:** exception, debugger, second-chance exception

### unhandled exception (second-chance) 
**Meaning:** An exception that reaches the top of the thread and terminates the process. The second-chance notification is the debugger's last chance to see it before termination.
**Usage:** "The crash reporter hooks the unhandled exception filter so we get a dump instead of a silent exit."
**Related:** crash reporter, exception filter, panic

### exception filter
**Meaning:** A callback that receives unhandled exceptions before the runtime terminates the process. Applications use it to write a minidump and exit cleanly.
**Usage:** "Our exception filter captures the dump and then re-raises so the process still dies with a non-zero code."
**Related:** minidump, crash reporter, exit code

### crash reporter
**Meaning:** The subsystem that catches a fatal fault, writes a dump or stack signature, and uploads it for later analysis. Good reporters group crashes by signature and exclude known failures.
**Usage:** "The crash reporter is sending 400 reports a minute; we set up a suppression for that signature."
**Related:** crash signature, minidump, symbol file, deduplication

### crash signature
**Meaning:** A stable fingerprint of a crash, usually the faulting module, the top few frames and the exception code. Reports with the same signature group into one issue.
**Usage:** "This signature is new in 3.4.1 and only appears on one OS build."
**Related:** crash reporter, deduplication, stack trace

### hang (freeze)
**Meaning:** A process that stops making observable progress but has not exited. A soft hang leaves the UI responsive but the work stalled; a hard hang blocks the event loop entirely.
**Usage:** "Users report a hang after logging out; it only clears when we force-quit."
**Related:** deadlock, livelock, watchdog, stack trace

### watchdog
**Meaning:** An independent component that observes progress and restarts or dumps a process that stops responding. Also a hardware timer that resets an embedded system on lockup.
**Usage:** "The watchdog fires at 30 seconds and restarts the container, so we never see the hang in logs."
**Related:** keepalive, liveness probe, deadlock, timeout

### heisenbug
**Meaning:** A defect that disappears when observed, because timing, logging or debugger pauses change the conditions that trigger it. The strongest signal is that adding instrumentation hides it.
**Usage:** "It's a heisenbug: attach the debugger and it never reproduces."
**Related:** race condition, timing-dependent, repro steps, observer effect

### race condition
**Meaning:** A defect whose outcome depends on the order of unsynchronized events across threads, processes or requests. Not every race condition is a data race; some are logical conflicts.
**Usage:** "The session gets cleared before the second request returns, so there's a race between the two calls."
**Related:** data race, deadlock, atomic operation, critical section

### data race
**Meaning:** Two threads accessing the same memory location, at least one writing, without synchronization. Undefined behavior in most systems languages even when the value looks correct.
**Usage:** "The sanitizer flagged a data race on the cache size; the update is not atomic."
**Related:** atomic operation, memory ordering, mutex, thread sanitizer

### deadlock
**Meaning:** A state where two or more parties each wait for a resource the other holds, so neither can advance. Classic causes are lock ordering inversion and a full channel waiting for a reader.
**Usage:** "We have a deadlock: the writer takes the session lock then the cache lock, and another path does the reverse."
**Related:** livelock, lock ordering, mutex, semaphore

### livelock
**Meaning:** Threads keep running and keep reacting to each other, but make no useful progress. Unlike deadlock, no one is blocked.
**Usage:** "The two workers keep retrying around each other in a livelock and never finish the batch."
**Related:** deadlock, starvation, spinlock, retry storm

### starvation
**Meaning:** A thread or request that never gets the resource it needs because other parties keep taking it. Common with unfair locks, priority scheduling and unbounded queues.
**Usage:** "Under load the low-priority queue starves because the high-priority queue is never empty."
**Related:** fairness, priority inversion, livelock

### priority inversion
**Meaning:** A low-priority task holds a lock that a high-priority task needs, and medium-priority work delays the low-priority task indefinitely. Priority inheritance is the standard fix.
**Usage:** "The telemetry thread's priority inversion is why the real-time loop occasionally misses its deadline."
**Related:** mutex, priority inheritance, scheduling

### repro steps (reproduction steps)
**Meaning:** The exact sequence of actions and conditions needed to trigger a defect. Complete steps include data state, environment and timing, not just clicks.
**Usage:** "Please add the seed, the browser and the account state to the repro steps."
**Related:** minimal reproducer, deterministic repro, intermittent, bug report

### minimal reproducer (minimal repro)
**Meaning:** The smallest case that still exhibits the defect. Reducing a reproducer is the fastest way to isolate the cause.
**Usage:** "Reduce it to a minimal repro: I bet a five-line program shows the same thing."
**Related:** repro steps, bisection, test case

### deterministic reproduction
**Meaning:** A trigger that always produces the defect, removing the noise of timing and environment. Turning an intermittent bug into a deterministic one is half the fix.
**Usage:** "I forced the clock to return the same value and got a deterministic reproduction out of it."
**Related:** heisenbug, repro steps, mocking

### intermittent failure
**Meaning:** A failure that occurs on some attempts and not others under nominally identical conditions. The first job is to measure the failure rate, not guess at a cause.
**Usage:** "The intermittent failure is about one in two hundred runs, so one passing run proves nothing."
**Related:** flaky test, heisenbug, failure rate, sampling

### log forensics
**Meaning:** Reconstructing a timeline of events from logs, metrics and traces after an event. It relies on consistent timestamps, correlation identifiers and stable field names.
**Usage:** "Log forensics puts the first timeout eleven seconds before the first user-facing error."
**Related:** correlation ID, structured logging, timeline reconstruction

### correlation ID (request ID, trace ID)
**Meaning:** A value attached to every log line and message belonging to one logical operation, letting you stitch a request together across services. It must be propagated, never regenerated downstream.
**Usage:** "Search the correlation ID from the customer's error and you'll see all four hops."
**Related:** distributed tracing, span, structured logging, context propagation

### structured logging
**Meaning:** Emitting log records as machine-parsable key-value fields rather than free text. Makes filtering, aggregation and comparison across builds possible.
**Usage:** "Log structured fields: I can't grep for 'user 8821' in prose."
**Related:** correlation ID, log level, sink, log rotation

### log level
**Meaning:** The severity of a log record, typically debug, info, warn, error and fatal. Levels let operators raise detail without changing code.
**Usage:** "Don't emit the payload at info; put it at debug and turn debug on per-component."
**Related:** structured logging, verbosity, sampling, noise

### sampling (log sampling)
**Meaning:** Recording only a fraction of repetitive events so volume stays manageable. Rates are usually configured per operation rather than globally.
**Usage:** "We sample successful health checks at one percent and keep every error."
**Related:** cardinality, log level, tracing sampler

### log rotation
**Meaning:** Retiring and deleting old log files according to size or age rules. Without it, logs fill the disk and take the service down.
**Usage:** "Set log rotation to ten files of fifty megabytes so the disk never fills."
**Related:** retention, disk pressure, sink

### sink (log sink)
**Meaning:** The destination a log stream is written to, such as a file, a collector endpoint or a queue. Multiple sinks can receive the same record with different filters.
**Usage:** "Errors go to the alerting sink and everything goes to the archive sink."
**Related:** log level, collector, pipeline

### tracer bullet
**Meaning:** A thin end-to-end implementation of one path through the whole system, done first to prove the path works. It is a debugging and design technique, not a prototype throwaway.
**Usage:** "Fire one tracer bullet for a single item through ingest, storage and display before we scale out."
**Related:** vertical slice, smoke test, walking skeleton

### debugger
**Meaning:** A tool that attaches to a process and lets you stop, step, inspect and modify its state. Its value is controlled observation; over-reliance makes some defects vanish.
**Usage:** "Break in the debugger at the mutation and watch which thread touches it."
**Related:** breakpoint, watchpoint, conditional breakpoint, attach

### breakpoint
**Meaning:** A user-set address or condition at which the debugger suspends execution. Hardware breakpoints are limited in number; software breakpoints patch the instruction stream.
**Usage:** "Set a breakpoint where the buffer is freed so we can see who still holds the pointer."
**Related:** watchpoint, conditional breakpoint, step over

### conditional breakpoint
**Meaning:** A breakpoint that stops only when an expression evaluates true, such as an ID matching the failing request. Essential when the code path runs millions of times.
**Usage:** "Use a conditional breakpoint on the order ID instead of stepping through every order."
**Related:** breakpoint, watchpoint, filter

### watchpoint (data breakpoint)
**Meaning:** A debugger trigger on a memory location changing, used to find who writes a variable. It answers "who modified this value".
**Usage:** "Set a watchpoint on the flag and the write in the interrupt handler shows up immediately."
**Related:** breakpoint, memory inspection, race condition

### attach (attach to process)
**Meaning:** Connecting a debugger to a running process without restarting it. Standard for reproducing defects in a live environment.
**Usage:** "Attach to the running worker and take two thread dumps twenty seconds apart."
**Related:** debugger, thread dump, symbol file

### post-mortem debugging
**Meaning:** Analysis performed on a dump after the process is dead. Requires an exact match between the dump's modules and the debugger's symbol set.
**Usage:** "Post-mortem debugging on the minidump shows the faulting frame in the third-party library."
**Related:** crash dump, symbol server, faulting address

### stepping (step over / step into / step out)
**Meaning:** Debugger commands to advance execution by one statement, into the call at the cursor, or until the current call returns. Choosing the right step keeps a session short.
**Usage:** "Step out of this helper, the bug is not in there."
**Related:** breakpoint, debugger, call stack

### memory inspection (Watch window)
**Meaning:** Viewing a process's memory, variables and object graphs while it is paused. Reading a raw buffer at an offset is often the only way to see corruption.
**Usage:** "Open the memory window at the buffer base, the header bytes are clearly overwritten."
**Related:** watchpoint, memory corruption, debugger

### memory corruption
**Meaning:** Damage to data from an invalid write, such as an out-of-bounds store or a use-after-free. The damage appears far from the write, which makes these the hardest crashes to localize.
**Usage:** "Random fields change values a minute after allocation: that's memory corruption, not a logic bug."
**Related:** buffer overflow, use-after-free, sanitizer, heap corruption

### heap corruption
**Meaning:** Metadata inside the allocator's free lists is overwritten, usually by a write past the end of an allocation. Often detected only at the next allocation or free.
**Usage:** "The allocator aborts on exit because the heap corruption happened an hour earlier."
**Related:** buffer overflow, allocator, guard page, memory corruption

### buffer overflow (overrun)
**Meaning:** Writing past the declared boundary of a buffer. Stack overruns can corrupt return addresses; heap overruns corrupt neighbouring allocations.
**Usage:** "The name field accepts more bytes than the destination holds: classic buffer overflow."
**Related:** bounds check, memory corruption, guard page, canary

### stack canary (security cookie)
**Meaning:** A randomized value placed before the return address so an overrun is detected on function exit. It converts silent corruption into a clean abort.
**Usage:** "It aborts with a canary mismatch, so something writes past a local array."
**Related:** buffer overflow, bounds check, stack protector

### use-after-free (dangling pointer)
**Meaning:** Accessing memory after it has been released, so the pointer may now hold another object. Symptoms range from crashes to silently wrong data.
**Usage:** "The cache returns an object that was freed when the session closed: a use-after-free."
**Related:** double free, ownership, smart pointer, sanitizer

### double free
**Meaning:** Releasing the same allocation twice, corrupting the allocator's state. Common when ownership is ambiguous or cleanup runs twice on an error path.
**Usage:** "The error path frees the packet and the caller frees it again, giving us a double free."
**Related:** use-after-free, ownership, cleanup path, allocator

### memory leak
**Meaning:** Allocations that are never released, causing resident memory to grow over time. Only a leak in the steady path matters; one-time allocations are not a leak.
**Usage:** "Resident memory climbs 40 MB per hour: a leak in the reconnect path."
**Related:** leak detection, resident set size, allocator, heap profile

### leak detection
**Meaning:** Tooling that reports allocations still live at exit or growing across runs. Useful only when it distinguishes expected caches from unbounded growth.
**Usage:** "Run the leak detector on the shutdown path; every allocation must be accounted for."
**Related:** memory leak, heap profile, reference cycle

### sanitizer (ASan, TSan, UBSan)
**Meaning:** A compile-time instrumentation mode that checks memory, threading and undefined behaviour at runtime. It catches errors long before they show symptoms.
**Usage:** "Turn on the address sanitizer in the test job; it finds the overflow on the first run."
**Related:** memory corruption, data race, bounds check

### profiler
**Meaning:** A tool that samples or instruments execution to attribute cost to functions, lines or callers. Sampling profilers give overviews; instrumentation gives exact counts.
**Usage:** "Run the profiler on a representative workload, not a warm cache."
**Related:** flame graph, hot path, call stack sampling, wall clock

### tracing tool (strace, ltrace, dtrace, eBPF)
**Meaning:** System-level tracers that record system calls, library calls or kernel probes. They reveal what a process actually does without source access.
**Usage:** "The trace shows it opening the config file 300 times per request."
**Related:** system call, probe, perf, profiling

### syscall trace
**Meaning:** A record of system call entry, arguments, duration and result for a process. The first place to look when a process hangs without logging anything.
**Usage:** "The syscall trace stops on a read, so it's waiting for a reply that never comes."
**Related:** blocking call, strace, kernel probe

### probe
**Meaning:** An observational point inserted into running code or kernel paths, such as a dynamic tracing probe. Cheap and removable, unlike added logging in the source.
**Usage:** "Place a probe on the allocation function and count calls per request."
**Related:** tracing tool, interval timer, observability

### debug log (diagnostic log)
**Meaning:** Verbose output enabled for diagnosis, normally off in production. Its value depends on being safe to enable at runtime without restarting.
**Usage:** "Turn on the debug log for just this tenant and send me the file."
**Related:** log level, verbosity, structured logging

### exit code
**Meaning:** The integer a process returns on termination, where zero means success by convention. Scripts and orchestrators route on it, so its meaning must be documented.
**Usage:** "The job returns exit code 137, which means the kernel killed it for memory."
**Related:** signal, abort, process exit, retry policy

### signal
**Meaning:** An asynchronous notification delivered to a process, such as a termination request or a fault notification. Most signals have default behaviour that terminates the process.
**Usage:** "It receives a term signal during deploy and never finishes the in-flight request."
**Related:** exit code, handler, graceful shutdown, kill

### graceful shutdown (drain)
**Meaning:** Handling a termination request by finishing in-flight work, refusing new work and releasing resources before exiting. Correctness here is what prevents errors during routine deploys.
**Usage:** "The process drains for ten seconds before exit; without that the queue drops in-flight items."
**Related:** shutdown hook, readiness probe, timeout, in-flight request

### timeout
**Meaning:** A limit on how long an operation may wait before giving up. Every blocking call needs one; unbounded waits turn a slow dependency into an outage.
**Usage:** "Add a timeout to that client call: it currently waits forever."
**Related:** retry, circuit breaker, deadline, backoff

### deadline propagation
**Meaning:** Passing the remaining time budget from caller to callee so downstream work is cancelled when the caller has already given up. Prevents wasted work past the point of usefulness.
**Usage:** "Propagate the deadline so the storage layer stops when the request is already dead."
**Related:** timeout, context cancellation, trace context

### thread dump (stack dump)
**Meaning:** A snapshot of every thread's stack in a running process, taken to diagnose hangs, blocking and deadlocks. Two dumps taken apart show what is moving.
**Usage:** "Take two thread dumps ten seconds apart and diff them; the stuck threads are identical."
**Related:** stack trace, deadlock, attach, profiling

### dump analysis (dump triage)
**Meaning:** Working a set of dumps down to a small number of root causes, grouping by signature and separating regressions from noise.
**Usage:** "Dump triage this week is four signatures and one of them is 90 percent of the volume."
**Related:** crash signature, crash dump, symbol file

### bisection (git bisect)
**Meaning:** Finding the change that introduced a defect by repeatedly testing the midpoint of a commit range. Requires a reliable automated pass/fail test.
**Usage:** "Bisect the release branch with the failing test as the oracle; it pins the commit in eight steps."
**Related:** regression, minimal reproducer, deterministic reproduction

### bisect oracle
**Meaning:** The scripted check that decides whether a build is good or bad during bisection. A flaky oracle gives a wrong answer, so it must be run several times.
**Usage:** "The bisect oracle has to fail on the old build too or it isn't testing the right thing."
**Related:** bisection, flaky test, deterministic reproduction

### regression test
**Meaning:** A test written so a fixed defect can never silently return. It should fail on the code before the fix.
**Usage:** "Add a regression test that fails on the previous commit, then we know it protects the fix."
**Related:** regression, test case, coverage

### observer effect
**Meaning:** The change in behaviour caused by measuring it, most familiar as a bug vanishing under a debugger. Mitigate with low-overhead sampling or logging at fixed rate.
**Usage:** "Adding a print changes the timing enough to hide the race: observer effect."
**Related:** heisenbug, race condition, sampling

### fault injection
**Meaning:** Deliberately introducing errors such as latency, exceptions or resource exhaustion to test how a system handles them. The discipline of testing the failure paths, not the happy path.
**Usage:** "Fault injection on the payment client proved the order path retries twice too often."
**Related:** chaos engineering, failure mode, retry storm, timeout

### chaos engineering
**Meaning:** Running controlled experiments that break parts of a live system to verify its resilience. Each experiment needs a steady-state hypothesis and a blast radius limit.
**Usage:** "The chaos experiment killed one availability zone and the failover held."
**Related:** fault injection, blast radius, steady state, failover

### steady-state hypothesis
**Meaning:** A measurable claim about normal system behaviour used to decide whether a chaos experiment passed. It turns resilience into a testable expectation.
**Usage:** "The steady-state hypothesis is that the error rate stays under half a percent during the experiment."
**Related:** chaos engineering, baseline, SLO

### flaky test
**Meaning:** A test that passes and fails without a code change. It must be quarantined and fixed, because every flaky failure destroys trust in the whole suite.
**Usage:** "Quarantine that flaky test and open a ticket, it's failing one run in five."
**Related:** intermittent failure, test quarantine, test isolation

### test quarantine
**Meaning:** Separating flaky or unreliable tests from the gate so they do not block pipelines while they are being fixed. Quarantine without an owner and a deadline becomes permanent.
**Usage:** "This test has been in quarantine for three weeks: it either gets fixed or deleted."
**Related:** flaky test, retry policy, test suite health

### log aggregation
**Meaning:** Collecting logs from many instances into one searchable store. The operational questions it answers are "what changed" and "which instances are affected".
**Usage:** "In the aggregator filter by version 4.2.0 and the last fifteen minutes."
**Related:** structured logging, correlation ID, retention

### timeline reconstruction
**Meaning:** Ordering events from many sources to explain what happened. Beware clock skew between hosts; rely on monotonic intervals where possible.
**Usage:** "Reconstruct the timeline from the deploy marker forward, not from the alert backward."
**Related:** log forensics, clock skew, correlation ID

### clock skew
**Meaning:** Differences in wall-clock time between hosts, which reorder events across logs. A single synchronised source is not enough during a large incident.
**Usage:** "The two services disagree by eleven seconds, so ignore the timestamps and use the durations."
**Related:** timeline reconstruction, monotonic clock, NTP


### crash dump
**Meaning:** A snapshot of a process's memory, registers and loaded modules captured when it terminates abnormally. A full core dump includes the entire address space; a minidump includes only the stacks and a selected memory region.
**Usage:** "Send me the dump from the crash folder, I'll open it in the debugger and look at the faulting thread."
**Related:** symbol file, stack walk, post-mortem debugging, faulting address

### symbol file
**Meaning:** A separate file mapping addresses in a binary to function names, source lines and local variable locations. Without it a crash dump shows only raw addresses.
**Usage:** "The dump is useless until we get the matching symbol file for build 42; the frames are all unresolved."
**Related:** symbol server, demangling, stack walk, debug information

### symbol server
**Meaning:** A file store that serves binaries and symbol files keyed by a build identifier, so a debugger can resolve any stack automatically. Public servers cover OS and runtime binaries; teams run their own for products.
**Usage:** "Point the debugger at our symbol server and the OS server, then all frames resolve without hunting for binaries."
**Related:** symbol file, build ID, source indexing, debugger

### source indexing
**Meaning:** A recorded link inside a symbol file that lets a debugger fetch the exact source revision for a frame. It turns a stack trace into navigable source code.
**Usage:** "Enable source indexing in the build so support can step through the release stack without a rebuild."
**Related:** symbol file, reproducible build, stack walk

### stack trace
**Meaning:** The ordered list of active call frames at a point in execution, innermost first. It answers "how did execution get here".
**Usage:** "Attach the full stack trace to the issue, not just the top frame."
**Related:** stack walk, frame pointer, symbol resolution, unwind

### stack walk
**Meaning:** Reconstructing a stack trace from a suspended thread by following return addresses and unwind tables. Modern compilers omit frame pointers, so unwinding relies on metadata rather than a simple pointer chain.
**Usage:** "The stack walk stops after three frames because the binary was built without unwind tables."
**Related:** frame pointer, unwind table, tail call, debugger

### trampoline frame
**Meaning:** A frame that exists only to redirect a call, such as a lazy binding stub, a compatibility shim or an interposer. It adds noise to every stack trace.
**Usage:** "Ignore the first two frames, they're just a thunk from the default calling convention."
**Related:** stack trace, vtable, dynamic linker, tail call

### tail call
**Meaning:** A call in final position whose frame can be replaced rather than stacked, so it disappears from the trace. Optimized builds omit tail-call frames, which makes a stack look shorter than in debug builds.
**Usage:** "The missing frame is a tail call; the compiler turned it into a jump."
**Related:** stack trace, frame pointer, optimization

### frame pointer
**Meaning:** A register that points to the current call frame, creating a linked list of frames. Omitting it frees a register for optimization but makes unassisted stack walking impossible.
**Usage:** "Rebuild with frame pointers in the profiling build so the profiler gets complete stacks."
**Related:** unwind table, stack walk, profiler

### faulting address
**Meaning:** The memory address whose access caused the exception, recorded in the crash context. It separates a bad pointer from a bad value.
**Usage:** "The faulting address is near zero, so something dereferenced a null-ish pointer with an offset."
**Related:** access violation, null pointer, crash dump

### access violation
**Meaning:** A CPU exception raised when a process accesses memory it does not have mapped with the required permissions. On Windows it is an access violation; on POSIX systems the process receives SIGSEGV.
**Usage:** "It dies with a segfault about a minute into the run, always in the same worker thread."
**Related:** null pointer dereference, page fault, crash dump, assertion

### null pointer dereference
**Meaning:** Reading or writing through a pointer that contains zero, or a small offset from zero. Usually an unchecked allocation or an uninitialized field.
**Usage:** "The crash is a null pointer dereference in the response handler because we never set the client on the mock."
**Related:** access violation, undefined behavior, assertion

### assertion failure
**Meaning:** A runtime check that aborts the process when an invariant is violated. Assertions document what the author believed and are the fastest way to catch a broken assumption.
**Usage:** "The assertion fires only in release because the check was compiled out of debug."
**Related:** invariant, abort, contract, panic

### panic
**Meaning:** An unrecoverable runtime error that terminates or unwinds the current unit of work. Many runtimes attach a message and a stack trace to a panic.
**Usage:** "The job panics with index out of range because we iterate over the buffer before it's filled."
**Related:** recover, abort, exception, stack trace

### abort
**Meaning:** Deliberate termination after a fatal error or a failed internal check. On POSIX systems it raises SIGABRT, which can be caught to produce a core dump.
**Usage:** "The process aborts on startup when the license check fails; there's no graceful exit path."
**Related:** assertion, panic, core dump, exit code

### first-chance exception
**Meaning:** An exception notification delivered to a debugger before the program's own handlers see it. It reveals exceptions that are caught silently.
**Usage:** "Enable first-chance exceptions and you'll see a thousand of them in the first second."
**Related:** exception, debugger, second-chance exception

### unhandled exception (second-chance)
**Meaning:** An exception that reaches the top of the thread and terminates the process. The second-chance notification is the debugger's last chance to see it before termination.
**Usage:** "The crash reporter hooks the unhandled exception filter so we get a dump instead of a silent exit."
**Related:** crash reporter, exception filter, panic

### exception filter
**Meaning:** A callback that receives unhandled exceptions before the runtime terminates the process. Applications use it to write a minidump and exit cleanly.
**Usage:** "Our exception filter captures the dump and then re-raises so the process still dies with a non-zero code."
**Related:** minidump, crash reporter, exit code

### crash reporter
**Meaning:** The subsystem that catches a fatal fault, writes a dump or stack signature, and uploads it for later analysis. Good reporters group crashes by signature and exclude known failures.
**Usage:** "The crash reporter is sending 400 reports a minute; we set up a suppression for that signature."
**Related:** crash signature, minidump, symbol file, deduplication

### crash signature
**Meaning:** A stable fingerprint of a crash, usually the faulting module, the top few frames and the exception code. Reports with the same signature group into one issue.
**Usage:** "This signature is new in 3.4.1 and only appears on one OS build."
**Related:** crash reporter, deduplication, stack trace

### hang (freeze)
**Meaning:** A process that stops making observable progress but has not exited. A soft hang leaves the UI responsive but the work stalled; a hard hang blocks the event loop entirely.
**Usage:** "Users report a hang after logging out; it only clears when we force-quit."
**Related:** deadlock, livelock, watchdog, stack trace

### watchdog
**Meaning:** An independent component that observes progress and restarts or dumps a process that stops responding. Also a hardware timer that resets an embedded system on lockup.
**Usage:** "The watchdog fires at 30 seconds and restarts the container, so we never see the hang in logs."
**Related:** keepalive, liveness probe, deadlock, timeout

### heisenbug
**Meaning:** A defect that disappears when observed, because timing, logging or debugger pauses change the conditions that trigger it. The strongest signal is that adding instrumentation hides it.
**Usage:** "It's a heisenbug: attach the debugger and it never reproduces."
**Related:** race condition, timing-dependent, repro steps, observer effect

### race condition
**Meaning:** A defect whose outcome depends on the order of unsynchronized events across threads, processes or requests. Not every race condition is a data race; some are logical conflicts.
**Usage:** "The session gets cleared before the second request returns, so there's a race between the two calls."
**Related:** data race, deadlock, atomic operation, critical section

### data race
**Meaning:** Two threads accessing the same memory location, at least one writing, without synchronization. Undefined behavior in most systems languages even when the value looks correct.
**Usage:** "The sanitizer flagged a data race on the cache size; the update is not atomic."
**Related:** atomic operation, memory ordering, mutex, thread sanitizer

### deadlock
**Meaning:** A state where two or more parties each wait for a resource the other holds, so neither can advance. Classic causes are lock ordering inversion and a full channel waiting for a reader.
**Usage:** "We have a deadlock: the writer takes the session lock then the cache lock, and another path does the reverse."
**Related:** livelock, lock ordering, mutex, semaphore

### livelock
**Meaning:** Threads keep running and keep reacting to each other, but make no useful progress. Unlike deadlock, no one is blocked.
**Usage:** "The two workers keep retrying around each other in a livelock and never finish the batch."
**Related:** deadlock, starvation, spinlock, retry storm

### starvation
**Meaning:** A thread or request that never gets the resource it needs because other parties keep taking it. Common with unfair locks, priority scheduling and unbounded queues.
**Usage:** "Under load the low-priority queue starves because the high-priority queue is never empty."
**Related:** fairness, priority inversion, livelock

### priority inversion
**Meaning:** A low-priority task holds a lock that a high-priority task needs, and medium-priority work delays the low-priority task indefinitely. Priority inheritance is the standard fix.
**Usage:** "The telemetry thread's priority inversion is why the real-time loop occasionally misses its deadline."
**Related:** mutex, priority inheritance, scheduling

### repro steps
**Meaning:** The exact sequence of actions and conditions needed to trigger a defect. Complete steps include data state, environment and timing, not just clicks.
**Usage:** "Please add the seed, the browser and the account state to the repro steps."
**Related:** minimal reproducer, deterministic repro, intermittent, bug report

### minimal reproducer
**Meaning:** The smallest case that still exhibits the defect. Reducing a reproducer is the fastest way to isolate the cause.
**Usage:** "Reduce it to a minimal repro: I bet a five-line program shows the same thing."
**Related:** repro steps, bisection, test case

### deterministic reproduction
**Meaning:** A trigger that always produces the defect, removing the noise of timing and environment. Turning an intermittent bug into a deterministic one is half the fix.
**Usage:** "I forced the clock to return the same value and got a deterministic reproduction out of it."
**Related:** heisenbug, repro steps, mocking

### intermittent failure
**Meaning:** A failure that occurs on some attempts and not others under nominally identical conditions. The first job is to measure the failure rate, not guess at a cause.
**Usage:** "The intermittent failure is about one in two hundred runs, so one passing run proves nothing."
**Related:** flaky test, heisenbug, failure rate, sampling

### log forensics
**Meaning:** Reconstructing a timeline of events from logs, metrics and traces after an event. It relies on consistent timestamps, correlation identifiers and stable field names.
**Usage:** "Log forensics puts the first timeout eleven seconds before the first user-facing error."
**Related:** correlation ID, structured logging, timeline reconstruction

### correlation ID
**Meaning:** A value attached to every log line and message belonging to one logical operation, letting you stitch a request together across services. It must be propagated, never regenerated downstream.
**Usage:** "Search the correlation ID from the customer's error and you'll see all four hops."
**Related:** distributed tracing, span, structured logging, context propagation

### structured logging
**Meaning:** Emitting log records as machine-parsable key-value fields rather than free text. Makes filtering, aggregation and comparison across builds possible.
**Usage:** "Log structured fields: I can't grep for 'user 8821' in prose."
**Related:** correlation ID, log level, sink, log rotation

### log level
**Meaning:** The severity of a log record, typically debug, info, warn, error and fatal. Levels let operators raise detail without changing code.
**Usage:** "Don't emit the payload at info; put it at debug and turn debug on per-component."
**Related:** structured logging, verbosity, sampling, noise

### sampling (log sampling)
**Meaning:** Recording only a fraction of repetitive events so volume stays manageable. Rates are usually configured per operation rather than globally.
**Usage:** "We sample successful health checks at one percent and keep every error."
**Related:** cardinality, log level, tracing sampler

### log rotation
**Meaning:** Retiring and deleting old log files according to size or age rules. Without it, logs fill the disk and take the service down.
**Usage:** "Set log rotation to ten files of fifty megabytes so the disk never fills."
**Related:** retention, disk pressure, sink

### sink (log sink)
**Meaning:** The destination a log stream is written to, such as a file, a collector endpoint or a queue. Multiple sinks can receive the same record with different filters.
**Usage:** "Errors go to the alerting sink and everything goes to the archive sink."
**Related:** log level, collector, pipeline

### tracer bullet
**Meaning:** A thin end-to-end implementation of one path through the whole system, done first to prove the path works. It is a debugging and design technique, not a prototype throwaway.
**Usage:** "Fire one tracer bullet for a single item through ingest, storage and display before we scale out."
**Related:** vertical slice, smoke test, walking skeleton

### debugger
**Meaning:** A tool that attaches to a process and lets you stop, step, inspect and modify its state. Its value is controlled observation; over-reliance makes some defects vanish.
**Usage:** "Break in the debugger at the mutation and watch which thread touches it."
**Related:** breakpoint, watchpoint, conditional breakpoint, attach

### breakpoint
**Meaning:** A user-set address or condition at which the debugger suspends execution. Hardware breakpoints are limited in number; software breakpoints patch the instruction stream.
**Usage:** "Set a breakpoint where the buffer is freed so we can see who still holds the pointer."
**Related:** watchpoint, conditional breakpoint, step over

### conditional breakpoint
**Meaning:** A breakpoint that stops only when an expression evaluates true, such as an ID matching the failing request. Essential when the code path runs millions of times.
**Usage:** "Use a conditional breakpoint on the order ID instead of stepping through every order."
**Related:** breakpoint, watchpoint, filter

### watchpoint (data breakpoint)
**Meaning:** A debugger trigger on a memory location changing, used to find who writes a variable. It answers "who modified this value".
**Usage:** "Set a watchpoint on the flag and the write in the interrupt handler shows up immediately."
**Related:** breakpoint, memory inspection, race condition

### attach (attach to process)
**Meaning:** Connecting a debugger to a running process without restarting it. Standard for reproducing defects in a live environment.
**Usage:** "Attach to the running worker and take two thread dumps twenty seconds apart."
**Related:** debugger, thread dump, symbol file

### post-mortem debugging
**Meaning:** Analysis performed on a dump after the process is dead. Requires an exact match between the dump's modules and the debugger's symbol set.
**Usage:** "Post-mortem debugging on the minidump shows the faulting frame in the third-party library."
**Related:** crash dump, symbol server, faulting address

### stepping
**Meaning:** Debugger commands to advance execution by one statement, into the call at the cursor, or until the current call returns. Choosing the right step keeps a session short.
**Usage:** "Step out of this helper, the bug is not in there."
**Related:** breakpoint, debugger, call stack

### memory inspection (Watch window)
**Meaning:** Viewing a process's memory, variables and object graphs while it is paused. Reading a raw buffer at an offset is often the only way to see corruption.
**Usage:** "Open the memory window at the buffer base, the header bytes are clearly overwritten."
**Related:** watchpoint, memory corruption, debugger

### memory corruption
**Meaning:** Damage to data from an invalid write, such as an out-of-bounds store or a use-after-free. The damage appears far from the write, which makes these the hardest crashes to localize.
**Usage:** "Random fields change values a minute after allocation: that's memory corruption, not a logic bug."
**Related:** buffer overflow, use-after-free, sanitizer, heap corruption

### heap corruption
**Meaning:** Metadata inside the allocator's free lists is overwritten, usually by a write past the end of an allocation. Often detected only at the next allocation or free.
**Usage:** "The allocator aborts on exit because the heap corruption happened an hour earlier."
**Related:** buffer overflow, allocator, guard page, memory corruption

### buffer overflow (overrun)
**Meaning:** Writing past the declared boundary of a buffer. Stack overruns can corrupt return addresses; heap overruns corrupt neighbouring allocations.
**Usage:** "The name field accepts more bytes than the destination holds: classic buffer overflow."
**Related:** bounds check, memory corruption, guard page, canary

### stack canary (security cookie)
**Meaning:** A randomized value placed before the return address so an overrun is detected on function exit. It converts silent corruption into a clean abort.
**Usage:** "It aborts with a canary mismatch, so something writes past a local array."
**Related:** buffer overflow, bounds check, stack protector

### use-after-free (dangling pointer)
**Meaning:** Accessing memory after it has been released, so the pointer may now hold another object. Symptoms range from crashes to silently wrong data.
**Usage:** "The cache returns an object that was freed when the session closed: a use-after-free."
**Related:** double free, ownership, smart pointer, sanitizer

### double free
**Meaning:** Releasing the same allocation twice, corrupting the allocator's state. Common when ownership is ambiguous or cleanup runs twice on an error path.
**Usage:** "The error path frees the packet and the caller frees it again, giving us a double free."
**Related:** use-after-free, ownership, cleanup path, allocator

### memory leak
**Meaning:** Allocations that are never released, causing resident memory to grow over time. Only a leak in the steady path matters; one-time allocations are not a leak.
**Usage:** "Resident memory climbs 40 MB per hour: a leak in the reconnect path."
**Related:** leak detection, resident set size, allocator, heap profile

### leak detection
**Meaning:** Tooling that reports allocations still live at exit or growing across runs. Useful only when it distinguishes expected caches from unbounded growth.
**Usage:** "Run the leak detector on the shutdown path; every allocation must be accounted for."
**Related:** memory leak, heap profile, reference cycle

### sanitizer (ASan, TSan, UBSan)
**Meaning:** A compile-time instrumentation mode that checks memory, threading and undefined behaviour at runtime. It catches errors long before they show symptoms.
**Usage:** "Turn on the address sanitizer in the test job; it finds the overflow on the first run."
**Related:** memory corruption, data race, bounds check

### profiler
**Meaning:** A tool that samples or instruments execution to attribute cost to functions, lines or callers. Sampling profilers give overviews; instrumentation gives exact counts.
**Usage:** "Run the profiler on a representative workload, not a warm cache."
**Related:** flame graph, hot path, call stack sampling, wall clock

### tracing tool (strace, ltrace, dtrace, eBPF)
**Meaning:** System-level tracers that record system calls, library calls or kernel probes. They reveal what a process actually does without source access.
**Usage:** "The trace shows it opening the config file 300 times per request."
**Related:** system call, probe, perf, profiling

### syscall trace
**Meaning:** A record of system call entry, arguments, duration and result for a process. The first place to look when a process hangs without logging anything.
**Usage:** "The syscall trace stops on a read, so it's waiting for a reply that never comes."
**Related:** blocking call, strace, kernel probe

### probe
**Meaning:** An observational point inserted into running code or kernel paths, such as a dynamic tracing probe. Cheap and removable, unlike added logging in the source.
**Usage:** "Place a probe on the allocation function and count calls per request."
**Related:** tracing tool, interval timer, observability

### debug log (diagnostic log)
**Meaning:** Verbose output enabled for diagnosis, normally off in production. Its value depends on being safe to enable at runtime without restarting.
**Usage:** "Turn on the debug log for just this tenant and send me the file."
**Related:** log level, verbosity, structured logging

### exit code
**Meaning:** The integer a process returns on termination, where zero means success by convention. Scripts and orchestrators route on it, so its meaning must be documented.
**Usage:** "The job returns exit code 137, which means the kernel killed it for memory."
**Related:** signal, abort, process exit, retry policy

### signal
**Meaning:** An asynchronous notification delivered to a process, such as a termination request or a fault notification. Most signals have default behaviour that terminates the process.
**Usage:** "It receives a term signal during deploy and never finishes the in-flight request."
**Related:** exit code, handler, graceful shutdown, kill

### graceful shutdown (drain)
**Meaning:** Handling a termination request by finishing in-flight work, refusing new work and releasing resources before exiting. Correctness here is what prevents errors during routine deploys.
**Usage:** "The process drains for ten seconds before exit; without that the queue drops in-flight items."
**Related:** shutdown hook, readiness probe, timeout, in-flight request

### timeout
**Meaning:** A limit on how long an operation may wait before giving up. Every blocking call needs one; unbounded waits turn a slow dependency into an outage.
**Usage:** "Add a timeout to that client call: it currently waits forever."
**Related:** retry, circuit breaker, deadline, backoff

### deadline propagation
**Meaning:** Passing the remaining time budget from caller to callee so downstream work is cancelled when the caller has already given up. Prevents wasted work past the point of usefulness.
**Usage:** "Propagate the deadline so the storage layer stops when the request is already dead."
**Related:** timeout, context cancellation, trace context

### thread dump (stack dump)
**Meaning:** A snapshot of every thread's stack in a running process, taken to diagnose hangs, blocking and deadlocks. Two dumps taken apart show what is moving.
**Usage:** "Take two thread dumps ten seconds apart and diff them; the stuck threads are identical."
**Related:** stack trace, deadlock, attach, profiling

### dump analysis (dump triage)
**Meaning:** Working a set of dumps down to a small number of root causes, grouping by signature and separating regressions from noise.
**Usage:** "Dump triage this week is four signatures and one of them is 90 percent of the volume."
**Related:** crash signature, crash dump, symbol file

### bisection (git bisect)
**Meaning:** Finding the change that introduced a defect by repeatedly testing the midpoint of a commit range. Requires a reliable automated pass/fail test.
**Usage:** "Bisect the release branch with the failing test as the oracle; it pins the commit in eight steps."
**Related:** regression, minimal reproducer, deterministic reproduction

### bisect oracle
**Meaning:** The scripted check that decides whether a build is good or bad during bisection. A flaky oracle gives a wrong answer, so it must be run several times.
**Usage:** "The bisect oracle has to fail on the old build too or it isn't testing the right thing."
**Related:** bisection, flaky test, deterministic reproduction

### regression test
**Meaning:** A test written so a fixed defect can never silently return. It should fail on the code before the fix.
**Usage:** "Add a regression test that fails on the previous commit, then we know it protects the fix."
**Related:** regression, test case, coverage

### observer effect
**Meaning:** The change in behaviour caused by measuring it, most familiar as a bug vanishing under a debugger. Mitigate with low-overhead sampling or logging at fixed rate.
**Usage:** "Adding a print changes the timing enough to hide the race: observer effect."
**Related:** heisenbug, race condition, sampling

### fault injection
**Meaning:** Deliberately introducing errors such as latency, exceptions or resource exhaustion to test how a system handles them. The discipline of testing the failure paths, not the happy path.
**Usage:** "Fault injection on the payment client proved the order path retries twice too often."
**Related:** chaos engineering, failure mode, retry storm, timeout

### chaos engineering
**Meaning:** Running controlled experiments that break parts of a live system to verify its resilience. Each experiment needs a steady-state hypothesis and a blast radius limit.
**Usage:** "The chaos experiment killed one availability zone and the failover held."
**Related:** fault injection, blast radius, steady state, failover

### steady-state hypothesis
**Meaning:** A measurable claim about normal system behaviour used to decide whether a chaos experiment passed. It turns resilience into a testable expectation.
**Usage:** "The steady-state hypothesis is that the error rate stays under half a percent during the experiment."
**Related:** chaos engineering, baseline, SLO

### flaky test
**Meaning:** A test that passes and fails without a code change. It must be quarantined and fixed, because every flaky failure destroys trust in the whole suite.
**Usage:** "Quarantine that flaky test and open a ticket, it's failing one run in five."
**Related:** intermittent failure, test quarantine, test isolation

### test quarantine
**Meaning:** Separating flaky or unreliable tests from the gate so they do not block pipelines while they are being fixed. Quarantine without an owner and a deadline becomes permanent.
**Usage:** "This test has been in quarantine for three weeks: it either gets fixed or deleted."
**Related:** flaky test, retry policy, test suite health

### log aggregation
**Meaning:** Collecting logs from many instances into one searchable store. The operational questions it answers are "what changed" and "which instances are affected".
**Usage:** "In the aggregator filter by version 4.2.0 and the last fifteen minutes."
**Related:** structured logging, correlation ID, retention

### timeline reconstruction
**Meaning:** Ordering events from many sources to explain what happened. Beware clock skew between hosts; rely on monotonic intervals where possible.
**Usage:** "Reconstruct the timeline from the deploy marker forward, not from the alert backward."
**Related:** log forensics, clock skew, correlation ID

### clock skew
**Meaning:** Differences in wall-clock time between hosts, which reorder events across logs. A single synchronised source is not enough during a large incident.
**Usage:** "The two services disagree by eleven seconds, so ignore the timestamps and use the durations."
**Related:** timeline reconstruction, monotonic clock, NTP

