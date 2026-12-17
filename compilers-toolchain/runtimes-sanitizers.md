### sanitizer
**Meaning:** A compiler-instrumented runtime checker that detects memory, type, threading, and undefined-behavior errors during execution.
**Usage:** "enable the sanitizer build in CI to catch memory bugs."
**Related:** ASan, UBSan, TSan

### AddressSanitizer (ASan)
**Meaning:** A fast memory error detector that catches out-of-bounds accesses, use-after-free, and leak bugs using shadow memory and redzones.
**Usage:** "ASan caught the heap buffer overflow in the parser."
**Related:** shadow memory, redzone, MSan

### UndefinedBehaviorSanitizer (UBSan)
**Meaning:** A checker for undefined behavior such as signed overflow, invalid shifts, null dereferences, and out-of-bounds array indexing.
**Usage:** "UBSan flagged the signed overflow in the loop counter."
**Related:** undefined behavior, sanitizer, integer overflow

### MemorySanitizer (MSan)
**Meaning:** A detector for reads of uninitialized memory, tracking initializedness byte by byte through the program.
**Usage:** "MSan reported the uninitialized read before the branch."
**Related:** uninitialized memory, shadow memory, sanitizer

### ThreadSanitizer (TSan)
**Meaning:** A data race detector that instruments memory accesses and synchronization to find conflicting accesses without ordering.
**Usage:** "TSan reported the race between the worker thread and the cleanup thread."
**Related:** data race, happens-before, sanitizer

### LeakSanitizer (LSan)
**Meaning:** A leak detector that identifies heap blocks unreachable at program exit.
**Usage:** "LSan listed the allocations that leaked after shutdown."
**Related:** leak, ASan, heap

### HWASan (hardware-assisted ASan)
**Meaning:** A memory error detector using hardware tag bits on pointers rather than shadow memory, lowering overhead on supporting architectures.
**Usage:** "HWASan is cheap enough to run on device builds."
**Related:** ASan, tagged pointers, shadow memory

### Scudo (allocator sanitizer)
**Meaning:** A hardened allocator used with sanitizers that detects overflow, use-after-free, and double-free with quarantine and guard pages.
**Usage:** "Scudo stopped the double free at the second delete."
**Related:** allocator, ASan, heap

### shadow memory
**Meaning:** A parallel region mapping application memory to metadata about its state, the core mechanism behind ASan and MSan.
**Usage:** "the shadow memory marks the freed bytes as poisoned."
**Related:** ASan, poisoning, metadata

### redzone (guard area)
**Meaning:** Padding placed around allocations so out-of-bounds accesses land in marked regions and are detected.
**Usage:** "the access fell into the redzone after the array."
**Related:** ASan, padding, out-of-bounds

### poisoning (shadow poisoning)
**Meaning:** Marking memory or a register as unaddressable or uninitialized in the shadow map to catch invalid use.
**Usage:** "ASan poisons the freed region during quarantine."
**Related:** shadow memory, ASan, free

### quarantine (ASan)
**Meaning:** A delay before reusing freed memory so use-after-free accesses are more reliably caught.
**Usage:** "the quarantine kept the freed block addressable for a while."
**Related:** ASan, use-after-free, memory reuse

### use-after-free
**Meaning:** Accessing memory after it was released, the classic memory bug ASan is designed to detect.
**Usage:** "ASan pinpointed the use-after-free read in the cache."
**Related:** dangling pointer, ASan, heap

### heap buffer overflow
**Meaning:** Writing beyond the end of a heap allocation, caught by ASan as an out-of-bounds access.
**Usage:** "the heap buffer overflow corrupted the next object's header."
**Related:** ASan, redzone, bounds

### stack buffer overflow
**Meaning:** Writing past the end of a stack array, caught by ASan stack instrumentation.
**Usage:** "the stack buffer overflow was one byte past the local array."
**Related:** ASan, stack, bounds

### use-after-scope
**Meaning:** Accessing a variable after its lexical scope ended, caught by ASan with scope-lifecycle instrumentation.
**Usage:** "ASan's use-after-scope check caught the stale pointer."
**Related:** ASan, scope, lifetime

### double free
**Meaning:** Freeing the same allocation twice, a heap corruption bug caught by allocators and sanitizers.
**Usage:** "the double free crashed before main even returned."
**Related:** allocator, ASan, heap

### runtime check (instrumented)
**Meaning:** A check inserted by the compiler that validates an operation's precondition at execution time.
**Usage:** "the runtime check verifies the index is in bounds."
**Related:** instrumentation, bounds check, sanitizer

### bounds check
**Meaning:** A runtime verification that an index or pointer lies within a valid allocation's extent.
**Usage:** "the bounds check fired on the last iteration."
**Related:** runtime check, array, buffer

### integer overflow check
**Meaning:** A sanitizer check for arithmetic overflow, with options for unsigned or signed overflow detection.
**Usage:** "UBSan's integer overflow check found the wrap in the sizing math."
**Related:** UBSan, overflow, arithmetic

### null pointer check (sanitizer)
**Meaning:** A check for dereferencing null or misaligned pointers during execution.
**Usage:** "the null check sanitizer caught the dereference before the crash."
**Related:** UBSan, null dereference, memory

### alignment check (sanitizer)
**Meaning:** A check verifying that pointers and references meet the target's alignment requirements.
**Usage:** "the misaligned access check flagged the packed struct access."
**Related:** UBSan, alignment, ABI

### object-size check (sanitizer)
**Meaning:** A check that an access does not exceed the known size of the object being accessed.
**Usage:** "the object-size check caught the memcpy past the buffer end."
**Related:** UBSan, object, bounds

### return check (function return)
**Meaning:** A check inspecting function return values for flow-sensitive or value-property violations such as uninitialized returns.
**Usage:** "the return check found a path that returned an uninitialized value."
**Related:** MSan, return, uninitialized

### uninitialized memory
**Meaning:** Memory whose bytes were never written but are read by the program, a classic source of nondeterminism.
**Usage:** "the bug came from uninitialized memory in the header struct."
**Related:** MSan, shadow memory, initialization

### calibration (MSan origin tracking)
**Meaning:** Tracking which store wrote each uninitialized byte so a report can name the origin of the bad value.
**Usage:** "MSan's origin tracking points at the allocation that left the field unset."
**Related:** MSan, origin, uninitialized

### data race
**Meaning:** Two threads accessing the same memory with at least one write and no synchronization between them.
**Usage:** "the data race only appeared under high contention."
**Related:** TSan, happens-before, concurrency

### happens-before
**Meaning:** The partial order of events established by synchronization such that one event is guaranteed to occur before another.
**Usage:** "the lock establishes happens-before between the two writes."
**Related:** TSan, synchronization, memory model

### lock-order inversion
**Meaning:** A TSan check for lock acquisition order conflicts that can deadlock, reported as a lock-order warning.
**Usage:** "TSan reported the lock-order inversion between the two mutexes."
**Related:** TSan, deadlock, mutex

### sanitizer runtime library
**Meaning:** The support library linked with instrumented code that maintains shadow state, reports errors, and intercepts allocators.
**Usage:** "the sanitizer runtime library handles the report and shadow map setup."
**Related:** sanitizer, shadow memory, interceptors

### interceptor (sanitizer)
**Meaning:** A function wrapper that replaces a library function such as memcpy or malloc to add checks before and after the call.
**Usage:** "the memcpy interceptor checks that the ranges are valid."
**Related:** sanitizer, runtime library, malloc

### sanitizer suppression file
**Meaning:** A file listing known false positives by function or source pattern so the sanitizer stays quiet.
**Usage:** "add the known benign warning to the suppression file."
**Related:** sanitizer, false positive, report

### sanitizer_common
**Meaning:** The shared runtime layer used by multiple sanitizers to implement reporting, symbolization, and options parsing.
**Usage:** "the option is parsed by the shared sanitizer_common layer."
**Related:** sanitizer runtime, options, reporting

### sanitizer options (options file)
**Meaning:** Runtime settings controlling sanitizer behavior, passed via environment variables or an options file.
**Usage:** "enable tracking in the sanitizer options."
**Related:** sanitizer, runtime library, configuration

### error report (sanitizer)
**Meaning:** The diagnostic output describing the fault type, bytes involved, addresses, and call stack.
**Usage:** "the error report includes the shadow bytes around the fault."
**Related:** sanitizer, report, stack trace

### error deduplication (sanitizer)
**Meaning:** Collapsing repeated identical sanitizer reports so one bug produces one diagnostic.
**Usage:** "error deduplication kept the test log readable."
**Related:** sanitizer, reporting, CI

### error exit code (sanitizer)
**Meaning:** The process exit code set when a sanitizer finds an error, used to fail automated tests.
**Usage:** "the sanitizer exit code failed the test job."
**Related:** sanitizer, CI, testing

### runtime hardening (stack protector)
**Meaning:** Compiler-inserted checks that protect sensitive runtime state, such as stack canaries and safe stack.
**Usage:** "the build enables the stack protector runtime hardening options."
**Related:** runtime check, security, canary

### stack canary
**Meaning:** A random value on the stack checked before return to detect stack buffer overflow overwrite.
**Usage:** "the stack canary tripped and aborted the process."
**Related:** stack protector, runtime check, security

### garbage collection (GC)
**Meaning:** Automatic reclamation of unreachable heap objects instead of explicit frees.
**Usage:** "the runtime's garbage collection pauses briefly during the collection cycle."
**Related:** tracing, reference counting, heap

### reference counting
**Meaning:** A GC scheme maintaining a count of references per object and freeing when the count reaches zero.
**Usage:** "reference counting frees the object as soon as the last handle drops."
**Related:** GC, cycle, object lifetime

### tracing collector
**Meaning:** A GC approach that starts from roots and marks reachable objects then sweeps the rest.
**Usage:** "the tracing collector walks the stack for roots."
**Related:** mark-and-sweep, roots, GC

### mark-and-sweep
**Meaning:** A GC algorithm that marks reachable objects and reclaims the unmarked ones.
**Usage:** "mark-and-sweep reclaimed the garbage after the pause."
**Related:** tracing collector, roots, sweep

### copying collector
**Meaning:** A GC algorithm that copies live objects into a fresh space and discards the old space, making allocation bump-pointer fast.
**Usage:** "the copying collector moved the survivors to the new space."
**Related:** semispace, GC, compaction

### generational GC
**Meaning:** A collector strategy exploiting young-object death rates by collecting young generations more often.
**Usage:** "generational GC scans only the nursery most of the time."
**Related:** nursery, minor collection, GC

### write barrier (GC)
**Meaning:** A small check inserted on reference stores so the collector notices cross-generation pointers.
**Usage:** "the write barrier records the old-to-new reference."
**Related:** generational GC, card table, barrier

### safepoint
**Meaning:** A point where the runtime can pause threads and inspect their stacks to find object references. JIT compilers insert the checks for it, for example on loop backedges.
**Usage:** "threads park at a safepoint before the collection."
**Related:** GC, stack map, pause

### stop-the-world pause
**Meaning:** A pause of all mutator threads while the collector performs a phase of work.
**Usage:** "the stop-the-world pause lasted a few milliseconds."
**Related:** GC, latency, safepoint

### concurrent collector
**Meaning:** A collector that does most of its work concurrently with the program, trading barriers for shorter pauses.
**Usage:** "the concurrent collector keeps pause times low."
**Related:** GC, write barrier, latency

### low-pause GC (ZGC style)
**Meaning:** Collectors designed to keep maximum pause time very low even at large heap sizes.
**Usage:** "the low-pause collector handles multi-terabyte heaps."
**Related:** GC, pause, latency

### exceptional control flow
**Meaning:** The transfer of control caused by exceptions, signals, or unwinding, modeled as edges in the CFG.
**Usage:** "the CFG models exceptional control flow to the landing pads."
**Related:** exception handling, CFG, unwinding

### exception handling runtime
**Meaning:** The runtime component implementing throw, catch, finally, and cleanup semantics.
**Usage:** "the exception handling runtime finds the nearest landing pad."
**Related:** unwind, personality routine, exception

### zero-cost exception handling
**Meaning:** A table-driven exception scheme with no runtime cost when no exception is thrown, used by itanium and SEH ABIs.
**Usage:** "zero-cost exception handling means try blocks cost nothing on the happy path."
**Related:** table-driven, unwind tables, exceptions

### setjmp/longjmp unwinding
**Meaning:** An older exception mechanism that saves and restores the machine context to jump back to a point.
**Usage:** "the C code used setjmp/longjmp unwinding for its error path."
**Related:** exception, context, unwinding

### SjLj exception model
**Meaning:** A setjmp/longjmp-based exception implementation where every function maintains an exception frame.
**Usage:** "the sysligh exception model adds overhead to every call."
**Related:** setjmp, exceptions, unwinding

### unwind info table (Win64 SEH)
**Meaning:** The Windows x64 table describing how each function unwinds its stack and handles exceptions.
**Usage:** "the unwinder read the unwind info table for the exception."
**Related:** SEH, unwinding, table-driven

### structured exception handling (SEH)
**Meaning:** Windows' table-driven exception mechanism for hardware faults and software exceptions.
**Usage:** "the SEH handler caught the access violation."
**Related:** exceptions, unwinding, Windows

### exception object
**Meaning:** The heap-allocated object carrying the thrown value and type during exception propagation.
**Usage:** "the exception object was rethrown by reference."
**Related:** exception, unwinding, runtime

### cleanup landing pad
**Meaning:** The code region that runs destructors and cleanup while an exception propagates.
**Usage:** "the cleanup landing pad closes the resources before rethrow."
**Related:** landing pad, unwinding, destructor

### rethrow
**Meaning:** Propagating an exception from a handler onward to the next outer handler.
**Usage:** "the catch block rethrows after logging."
**Related:** exception, propagation, unwinding

### exception table (Java/.NET)
**Meaning:** The per-method table of try ranges and handler targets used by managed runtimes.
**Usage:** "the runtime looks up the exception table for the handler."
**Related:** runtime, exception, table-driven

### foreign exception
**Meaning:** An exception propagating across language boundaries and needing conversion between runtime representations.
**Usage:** "the foreign exception conversion failed on the C++ side."
**Related:** unwinding, ABI, exception

### panic (runtime)
**Meaning:** A language runtime abort or longjmp triggered by an unrecoverable error, distinct from recovered exceptions.
**Usage:** "the panic aborted the thread instead of unwinding."
**Related:** abort, exception, runtime

### runtime library (libgcc/libc)
**Meaning:** The support library linked into programs for operations the compiler emits, such as division helpers and unwinding.
**Usage:** "the compiler emitted a call to the runtime library helper for 128-bit division."
**Related:** compiler-rt, lowering, exception runtime

### compiler-rt
**Meaning:** The LLVM runtime library set providing helper functions and sanitizer runtimes for generated code.
**Usage:** "compiler-rt provides the 128-bit division helpers."
**Related:** runtime library, sanitizer, lowering

### libunwind
**Meaning:** A portable library implementing stack unwinding from unwind tables for exceptions and profilers.
**Usage:** "libunwind walked the stack for the profiler."
**Related:** unwinding, unwind tables, profiler

### backtrace library
**Meaning:** A runtime facility that captures the current call stack as addresses for logging and crash handling.
**Usage:** "the crash handler used the backtrace library to record the stack."
**Related:** stack walking, unwinding, crash report

### runtime assert
**Meaning:** A runtime check that aborts or logs when a programmer condition fails, compiled in or out by build mode.
**Usage:** "the assert caught the impossible branch in debug builds."
**Related:** runtime check, assert, debug
