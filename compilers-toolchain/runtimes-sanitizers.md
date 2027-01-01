### sanitizer
**Meaning:** A compiler-instrumented runtime checker that detects memory, type, threading, and undefined-behavior errors during execution.
**Usage:** "enable the sanitizer build in CI to catch memory bugs."
**Related:** ASan, UBSan, TSan
**Plain:** A sanitizer checks a program's memory and other operations while it runs, finding errors like leaks or invalid access.
**Simple:** You run a game, and it crashes when you touch a hidden wall. The sanitizer shows you tried to use memory that wasn't allowed.

### AddressSanitizer (ASan)
**Meaning:** A fast memory error detector that catches out-of-bounds accesses, use-after-free, and leak bugs using shadow memory and redzones.
**Usage:** "ASan caught the heap buffer overflow in the parser."
**Related:** shadow memory, redzone, MSan
**Plain:** AddressSanitizer checks for memory problems like accessing invalid areas or using freed memory. It uses extra memory to track these issues as your program runs.
**Simple:** You write a game where characters move on a grid. ASan spots when a character steps off the grid or tries to move after being removed.

### UndefinedBehaviorSanitizer (UBSan)
**Meaning:** A checker for undefined behavior such as signed overflow, invalid shifts, null dereferences, and out-of-bounds array indexing.
**Usage:** "UBSan flagged the signed overflow in the loop counter."
**Related:** undefined behavior, sanitizer, integer overflow
**Plain:** UBSan watches a running program for actions the language leaves undefined, such as signed-number overflow or invalid shifts. It reports each one, because the results are unpredictable.
**Simple:** A game adds points to a signed whole-number score until it exceeds its largest value. UBSan prints a report naming that exact line.

### MemorySanitizer (MSan)
**Meaning:** A detector for reads of uninitialized memory, tracking initializedness byte by byte through the program.
**Usage:** "MSan reported the uninitialized read before the branch."
**Related:** uninitialized memory, shadow memory, sanitizer
**Plain:** MemorySanitizer checks if a program reads data that hasn't been set yet. It tracks each byte of memory to find where this happens.
**Simple:** You read a number from a box that was never filled. MemorySanitizer points out that the box was empty when you tried to use it.

### ThreadSanitizer (TSan)
**Meaning:** A data race detector that instruments memory accesses and synchronization to find conflicting accesses without ordering.
**Usage:** "TSan reported the race between the worker thread and the cleanup thread."
**Related:** data race, happens-before, sanitizer
**Plain:** ThreadSanitizer adds checks to a program. It flags cases where separate parts of the program use the same memory without an agreed order and at least one writes to it.
**Simple:** One task reads your score while another can change it. ThreadSanitizer points to both lines because nothing sets their order.

### LeakSanitizer (LSan)
**Meaning:** A leak detector that identifies heap blocks unreachable at program exit.
**Usage:** "LSan listed the allocations that leaked after shutdown."
**Related:** leak, ASan, heap
**Plain:** LeakSanitizer checks, when a program ends, for memory blocks that were never freed and that the program can no longer reach. It lists where each was allocated.
**Simple:** You borrow a locker, lose its key, and never return it. At closing, the checker finds the locker nobody can open and lists it.

### HWASan (hardware-assisted ASan)
**Meaning:** A memory error detector using hardware tag bits on pointers rather than shadow memory, lowering overhead on supporting architectures.
**Usage:** "HWASan is cheap enough to run on device builds."
**Related:** ASan, tagged pointers, shadow memory
**Plain:** HWASan finds memory errors by putting a small tag in each pointer and matching it to a tag on the memory it points to. A mismatch means a bad access, with lower overhead than ASan.
**Simple:** Each hotel key card has a color, and each room has a color. If you try a room with a different color, the door flags it.

### Scudo (allocator sanitizer)
**Meaning:** A hardened allocator used with sanitizers that detects overflow, use-after-free, and double-free with quarantine and guard pages.
**Usage:** "Scudo stopped the double free at the second delete."
**Related:** allocator, ASan, heap
**Plain:** Scudo is a memory manager that finds errors like using freed memory or freeing it twice. It uses special memory areas and checks to catch these issues early.
**Simple:** You delete a block of memory, then try to delete it again. Scudo stops you and shows the mistake.

### shadow memory
**Meaning:** A parallel region mapping application memory to metadata about its state, the core mechanism behind ASan and MSan.
**Usage:** "the shadow memory marks the freed bytes as poisoned."
**Related:** ASan, poisoning, metadata
**Plain:** Shadow memory is a second block of memory that holds a note about each piece of the program's real memory, such as whether it is usable. Tools check these notes before each access.
**Simple:** Each journal page has a matching sticky note saying 'erased' or 'usable'. Before reading a page, you check its note and see it's erased.

### redzone (guard area)
**Meaning:** Padding placed around allocations so out-of-bounds accesses land in marked regions and are detected.
**Usage:** "the access fell into the redzone after the array."
**Related:** ASan, padding, out-of-bounds
**Plain:** Redzones are extra padding placed around memory blocks and marked as off-limits. If a program reads or writes just past a block, it lands in the padding, and the access is detected.
**Simple:** A shelf has a taped-off gap beside each box. If you reach past a box, your hand lands in the gap and an alarm sounds.

### poisoning (shadow poisoning)
**Meaning:** Marking memory or a register as unaddressable or uninitialized in the shadow map to catch invalid use.
**Usage:** "ASan poisons the freed region during quarantine."
**Related:** shadow memory, ASan, free
**Plain:** Poisoning marks memory as off-limits in a tool's side records, such as freed or uninitialized bytes. If the program later touches marked memory, the tool reports the error.
**Simple:** A clerk marks a returned book's card 'do not use'. Later someone grabs that book anyway, the scanner reads the card, and it warns.

### quarantine (ASan)
**Meaning:** A delay before reusing freed memory so use-after-free accesses are more reliably caught.
**Usage:** "the quarantine kept the freed block addressable for a while."
**Related:** ASan, use-after-free, memory reuse
**Plain:** When memory is freed, the system waits a short time before reusing it. This makes it easier to find errors where the memory is used after being freed.
**Simple:** After you delete a note, the app waits a moment before clearing its space. This helps catch if you try to read it again by mistake.

### use-after-free
**Meaning:** Accessing memory after it was released, the classic memory bug ASan is designed to detect.
**Usage:** "ASan pinpointed the use-after-free read in the cache."
**Related:** dangling pointer, ASan, heap
**Plain:** A program tries to use memory that was already freed, which can cause crashes or data leaks. This is a common bug that tools like ASan help find.
**Simple:** You take a photo, then delete it. If you try to view it again, the app might crash or show old, broken data.

### heap buffer overflow
**Meaning:** Writing beyond the end of a heap allocation, caught by ASan as an out-of-bounds access.
**Usage:** "the heap buffer overflow corrupted the next object's header."
**Related:** ASan, redzone, bounds
**Plain:** A program writes data past the end of a memory block, damaging nearby data. ASan detects this by checking memory access limits.
**Simple:** You fill a bucket with sand, but spill some over the edge. The sand covers the ground next to the bucket.

### stack buffer overflow
**Meaning:** Writing past the end of a stack array, caught by ASan stack instrumentation.
**Usage:** "the stack buffer overflow was one byte past the local array."
**Related:** ASan, stack, bounds
**Plain:** A program writes data beyond the end of a temporary memory area. This can cause unpredictable behavior or crashes, but tools like ASan can detect it.
**Simple:** You fill a cup to the brim, then try to pour more water in. The extra water spills over, making a mess.

### use-after-scope
**Meaning:** Accessing a variable after its lexical scope ended, caught by ASan with scope-lifecycle instrumentation.
**Usage:** "ASan's use-after-scope check caught the stale pointer."
**Related:** ASan, scope, lifetime
**Plain:** A program tries to use a variable after it should no longer exist. A tool called ASan detects this mistake by tracking when variables are no longer needed.
**Simple:** You pick up a toy after it's been put away. A helper notices and says, 'That toy isn't yours anymore.'

### double free
**Meaning:** Freeing the same allocation twice, a heap corruption bug caught by allocators and sanitizers.
**Usage:** "the double free crashed before main even returned."
**Related:** allocator, ASan, heap
**Plain:** A program frees the same memory block twice. This can corrupt the memory manager's records, causing unpredictable behavior and crashes.
**Simple:** A clerk puts a returned locker on the 'available' list twice. Two customers are then given the same locker and overwrite each other's things.

### runtime check (instrumented)
**Meaning:** A check inserted by the compiler that validates an operation's precondition at execution time.
**Usage:** "the runtime check verifies the index is in bounds."
**Related:** instrumentation, bounds check, sanitizer
**Plain:** The compiler adds checks to ensure conditions are met when a program runs. These checks stop the program if something is wrong, like using an invalid list index.
**Simple:** You try to pick the fifth item from a list of three. The program stops you before it crashes.

### bounds check
**Meaning:** A runtime verification that an index or pointer lies within a valid allocation's extent.
**Usage:** "the bounds check fired on the last iteration."
**Related:** runtime check, array, buffer
**Plain:** A bounds check tests whether an index or pointer lies inside the memory block it is allowed to use. If it doesn't, the program reports the error instead of continuing.
**Simple:** A row of five lockers is numbered one to five. You ask for locker six, and the attendant sees it's past the last one and refuses.

### integer overflow check
**Meaning:** A sanitizer check for arithmetic overflow, with options for unsigned or signed overflow detection.
**Usage:** "UBSan's integer overflow check found the wrap in the sizing math."
**Related:** UBSan, overflow, arithmetic
**Plain:** An integer overflow check reports when math produces a whole number too large to fit its fixed size. It can watch signed numbers, unsigned numbers, or both.
**Simple:** An odometer reads 999999 and adds one mile, rolling to 000000. The check reports that rollover the moment it happens.

### null pointer check (sanitizer)
**Meaning:** A check for dereferencing null or misaligned pointers during execution.
**Usage:** "the null check sanitizer caught the dereference before the crash."
**Related:** UBSan, null dereference, memory
**Plain:** A null pointer check reports when a program follows a pointer that points to nothing. It runs just before the access, so the bug is named instead of a vague crash.
**Simple:** A sticky note should name a locker, but the number is blank. Before you walk to the locker, a check flags the blank.

### alignment check (sanitizer)
**Meaning:** A check verifying that pointers and references meet the target's alignment requirements.
**Usage:** "the misaligned access check flagged the packed struct access."
**Related:** UBSan, alignment, ABI
**Plain:** An alignment check confirms a piece of data starts at a memory address that fits its size. If not, the tool reports it, since misaligned access can crash or slow some processors.
**Simple:** Boxes must start at a tick mark on a shelf ruler. You start one between marks, and the check flags it as misaligned.

### object-size check (sanitizer)
**Meaning:** A check that an access does not exceed the known size of the object being accessed.
**Usage:** "the object-size check caught the memcpy past the buffer end."
**Related:** UBSan, object, bounds
**Plain:** An object-size check compares how much data an operation touches with the known size of the memory object. If the access is larger, it reports the overflow.
**Simple:** A box holds 10 pencils. You try to copy 12 in, and the check notices 12 won't fit and reports it.

### return check (function return)
**Meaning:** A check inspecting function return values for flow-sensitive or value-property violations such as uninitialized returns.
**Usage:** "the return check found a path that returned an uninitialized value."
**Related:** MSan, return, uninitialized
**Plain:** A return check looks at what a function sends back to make sure it's properly set up. It finds problems like using a value before it's ready.
**Simple:** You write a function to get a score. If you forget to set the score before returning, the check catches it.

### uninitialized memory
**Meaning:** Memory whose bytes were never written but are read by the program, a classic source of nondeterminism.
**Usage:** "the bug came from uninitialized memory in the header struct."
**Related:** MSan, shadow memory, initialization
**Plain:** Memory a program reads before anything has been written to it. It can hold leftover bytes from earlier use, so results may change from run to run.
**Simple:** You read a reused whiteboard without wiping it. Old scribbles from someone else may show up, so your answer can change each time.

### calibration (MSan origin tracking)
**Meaning:** Tracking which store wrote each uninitialized byte so a report can name the origin of the bad value.
**Usage:** "MSan's origin tracking points at the allocation that left the field unset."
**Related:** MSan, origin, uninitialized
**Plain:** A memory checking tool records which write left each value unset. When the program later uses that unset value, the report points to where the problem started.
**Simple:** A muddy footprint shows up on the carpet, and a note beside it says which boots made it and in which room.

### data race
**Meaning:** Two threads accessing the same memory with at least one write and no synchronization between them.
**Usage:** "the data race only appeared under high contention."
**Related:** TSan, happens-before, concurrency
**Plain:** A data race happens when two threads use the same memory at once, at least one is changing it, and nothing makes them take turns. The result can vary from run to run.
**Simple:** Two cashiers read the till total 10, each add 5, and write 15. One sale is lost because neither waited.

### happens-before
**Meaning:** The partial order of events established by synchronization such that one event is guaranteed to occur before another.
**Usage:** "the lock establishes happens-before between the two writes."
**Related:** TSan, synchronization, memory model
**Plain:** Synchronization ensures certain events happen in a specific order. One event is guaranteed to occur before another, even if they are in different parts of a program.
**Simple:** Two people writing on separate boards. When one finishes, they signal the other to start, ensuring their work is in order.

### lock-order inversion
**Meaning:** A TSan check for lock acquisition order conflicts that can deadlock, reported as a lock-order warning.
**Usage:** "TSan reported the lock-order inversion between the two mutexes."
**Related:** TSan, deadlock, mutex
**Plain:** Lock-order inversion is when one thread takes lock A then B while another takes B then A. A checker such as TSan flags it because each could end up waiting forever for the other.
**Simple:** Ana holds the fork and waits for the knife. Ben holds the knife and waits for the fork. Neither can eat, so both wait forever.

### sanitizer runtime library
**Meaning:** The support library linked with instrumented code that maintains shadow state, reports errors, and intercepts allocators.
**Usage:** "the sanitizer runtime library handles the report and shadow map setup."
**Related:** sanitizer, shadow memory, interceptors
**Plain:** A helper library linked into a program built with sanitizer checks. It keeps hidden notes about each memory byte, wraps memory-giving functions, and prints a report when a check fails.
**Simple:** The shop keeps a ledger of which shelf slots hold goods. When a customer grabs from an empty slot, the clerk writes it in a report.

### interceptor (sanitizer)
**Meaning:** A function wrapper that replaces a library function such as memcpy or malloc to add checks before and after the call.
**Usage:** "the memcpy interceptor checks that the ranges are valid."
**Related:** sanitizer, runtime library, malloc
**Plain:** An interceptor replaces a library function, such as the one that copies memory, with a wrapper. The wrapper checks the call before and after it runs, for example that the copy stays in bounds.
**Simple:** A mail clerk stands in for the usual courier. Before sending your box, the clerk checks the address exists and reports a problem if not.

### sanitizer suppression file
**Meaning:** A file listing known false positives by function or source pattern so the sanitizer stays quiet.
**Usage:** "add the known benign warning to the suppression file."
**Related:** sanitizer, false positive, report
**Plain:** A suppression file is a list of functions or source patterns whose sanitizer reports are known false alarms. The sanitizer stays quiet about reports that match the list.
**Simple:** Your smoke alarm beeps whenever you toast bread. You add toast to its ignore list, so it stays quiet for that harmless case.

### sanitizer_common
**Meaning:** The shared runtime layer used by multiple sanitizers to implement reporting, symbolization, and options parsing.
**Usage:** "the option is parsed by the shared sanitizer_common layer."
**Related:** sanitizer runtime, options, reporting
**Plain:** sanitizer_common is a shared code layer used by several sanitizers. It reads their settings, prints error reports, and turns raw memory addresses into readable function names.
**Simple:** Three shops share one front desk. Each shop's rules go to the desk, which writes every complaint in one readable format.

### sanitizer options (options file)
**Meaning:** Runtime settings controlling sanitizer behavior, passed via environment variables or an options file.
**Usage:** "enable tracking in the sanitizer options."
**Related:** sanitizer, runtime library, configuration
**Plain:** Sanitizer options are settings that change how a sanitizer behaves when a program runs. You give them through an environment variable (a named setting outside the program) or an options file.
**Simple:** You tick 'show where bad values came from' in a settings file. Next run, the checker adds that detail to every error it prints.

### error report (sanitizer)
**Meaning:** The diagnostic output describing the fault type, bytes involved, addresses, and call stack.
**Usage:** "the error report includes the shadow bytes around the fault."
**Related:** sanitizer, report, stack trace
**Plain:** A sanitizer finds a mistake in code and explains where it happened, what data was involved, and which steps led to it.
**Simple:** You run a program and it crashes. The report shows which line of code caused the crash and what data was wrong there.

### error deduplication (sanitizer)
**Meaning:** Collapsing repeated identical sanitizer reports so one bug produces one diagnostic.
**Usage:** "error deduplication kept the test log readable."
**Related:** sanitizer, reporting, CI
**Plain:** When the same bug triggers the same error report many times, the sanitizer shows it only once. One bug then gives one message, which keeps the log short and readable.
**Simple:** A loop hits the same bad line again and again. The tool prints one warning, so you read one message and fix one bug.

### error exit code (sanitizer)
**Meaning:** The process exit code set when a sanitizer finds an error, used to fail automated tests.
**Usage:** "the sanitizer exit code failed the test job."
**Related:** sanitizer, CI, testing
**Plain:** When a sanitizer finds an error, the program ends with an error number instead of the usual success number. Automated tests read that number and mark the run as failed.
**Simple:** After the sanitizer spots a bug, your test program ends with a nonzero number, not zero. The test server sees it and marks the job failed.

### runtime hardening (stack protector)
**Meaning:** Compiler-inserted checks that protect sensitive runtime state, such as stack canaries and safe stack.
**Usage:** "the build enables the stack protector runtime hardening options."
**Related:** runtime check, security, canary
**Plain:** The compiler adds extra checks that run while a program executes. They guard sensitive data; for example, a stack canary is a hidden marker that reveals when an overflow overwrote nearby memory.
**Simple:** A clerk seals a box before storing it. Before handing it out, the clerk checks the seal; if torn, the box is flagged.

### stack canary
**Meaning:** A random value on the stack checked before return to detect stack buffer overflow overwrite.
**Usage:** "the stack canary tripped and aborted the process."
**Related:** stack protector, runtime check, security
**Plain:** A stack canary is a random value placed in a function's stack memory (the area for running functions). Before returning, the program checks it; if changed, an overflow likely overwrote it and the program aborts.
**Simple:** A clerk writes a secret code on a note beside the till. If the code changed by closing time, something overwrote it, so the clerk halts.

### garbage collection (GC)
**Meaning:** Automatic reclamation of unreachable heap objects instead of explicit frees.
**Usage:** "the runtime's garbage collection pauses briefly during the collection cycle."
**Related:** tracing, reference counting, heap
**Plain:** Garbage collection automatically frees heap memory used by objects the program can no longer reach, so programmers don't have to free it by hand.
**Simple:** Nothing links to an old draft anymore, so the app frees its space by itself. You never press a clean-up button.

### reference counting
**Meaning:** A GC scheme maintaining a count of references per object and freeing when the count reaches zero.
**Usage:** "reference counting frees the object as soon as the last handle drops."
**Related:** GC, cycle, object lifetime
**Plain:** Each object keeps a count of how many references point to it. When the count drops to zero, nothing uses it, so the system frees it immediately.
**Simple:** A shared document shows how many people have it open. When the last person closes it, the count hits zero and the server frees the space.

### tracing collector
**Meaning:** A GC approach that starts from roots and marks reachable objects then sweeps the rest.
**Usage:** "the tracing collector walks the stack for roots."
**Related:** mark-and-sweep, roots, GC
**Plain:** A tracing collector starts from known starting points, called roots, and follows references to mark every reachable object. It then reclaims the objects left unmarked.
**Simple:** Starting at the front door, you chalk-mark every room you can walk to. Rooms with no chalk can't be reached, so you clear them out.

### mark-and-sweep
**Meaning:** A GC algorithm that marks reachable objects and reclaims the unmarked ones.
**Usage:** "mark-and-sweep reclaimed the garbage after the pause."
**Related:** tracing collector, roots, sweep
**Plain:** Mark-and-sweep first marks every object the program can still reach. It then sweeps through memory and reclaims every object left unmarked.
**Simple:** You tag every file your project still opens, then delete each untagged file. Tagging comes first, so nothing in use is lost.

### copying collector
**Meaning:** A GC algorithm that copies live objects into a fresh space and discards the old space, making allocation bump-pointer fast.
**Usage:** "the copying collector moved the survivors to the new space."
**Related:** semispace, GC, compaction
**Plain:** A copying collector copies the objects still in use into a fresh memory area, then discards the whole old area. New objects can then be placed one after another quickly.
**Simple:** You move only the books you still read to a new shelf, then clear the old shelf. New books go in the next free spot.

### generational GC
**Meaning:** A collector strategy exploiting young-object death rates by collecting young generations more often.
**Usage:** "generational GC scans only the nursery most of the time."
**Related:** nursery, minor collection, GC
**Plain:** A garbage collector focuses on areas with short-lived objects, cleaning them more frequently to reduce work.
**Simple:** The app deletes temporary drawings often, but keeps the main picture until it's done.

### write barrier (GC)
**Meaning:** A small check inserted on reference stores so the collector notices cross-generation pointers.
**Usage:** "the write barrier records the old-to-new reference."
**Related:** generational GC, card table, barrier
**Plain:** A write barrier is a small check run whenever a program stores a reference in an object. It records references from older objects to newer ones, so the collector can find them.
**Simple:** An old notebook gets a sticky note pointing to a new page. The clerk logs that note, so the cleaner won't throw the page away.

### safepoint
**Meaning:** A point where the runtime can pause threads and inspect their stacks to find object references. JIT compilers insert the checks for it, for example on loop backedges.
**Usage:** "threads park at a safepoint before the collection."
**Related:** GC, stack map, pause
**Plain:** A safepoint is a spot in running code where the runtime can safely pause its threads (parallel tasks) to see which objects they reference. Compilers insert checks for it, such as at loop ends.
**Simple:** Runners on a track check for a flag at each lap end. When the referee raises it, they stop there, so the referee can count them.

### stop-the-world pause
**Meaning:** A pause of all mutator threads while the collector performs a phase of work.
**Usage:** "the stop-the-world pause lasted a few milliseconds."
**Related:** GC, latency, safepoint
**Plain:** A stop-the-world pause halts all the program's own threads while the garbage collector does a phase of its work. The program resumes when that phase ends.
**Simple:** Your game freezes while the memory cleaner works. Nothing on screen moves until that work ends, then play continues.

### concurrent collector
**Meaning:** A collector that does most of its work concurrently with the program, trading barriers for shorter pauses.
**Usage:** "the concurrent collector keeps pause times low."
**Related:** GC, write barrier, latency
**Plain:** A garbage collector frees memory a program no longer uses. A concurrent one does most of that work while the program keeps running, so pauses are short, at the cost of extra bookkeeping.
**Simple:** A cook clears used plates while guests keep eating, so nobody waits for one big cleanup, but the cook must note every plate moved.

### low-pause GC (ZGC style)
**Meaning:** Collectors designed to keep maximum pause time very low even at large heap sizes.
**Usage:** "the low-pause collector handles multi-terabyte heaps."
**Related:** GC, pause, latency
**Plain:** A low-pause collector frees memory a program no longer uses, and is built to keep every stop in the program very short, even when the program holds a very large amount of memory.
**Simple:** A huge warehouse is tidied while shoppers browse. Cleaners work in small steps, so shoppers wait only briefly, even though the warehouse is enormous.

### exceptional control flow
**Meaning:** The transfer of control caused by exceptions, signals, or unwinding, modeled as edges in the CFG.
**Usage:** "the CFG models exceptional control flow to the landing pads."
**Related:** exception handling, CFG, unwinding
**Plain:** When an error happens, the program jumps to a special place to handle it, changing the usual path of steps.
**Simple:** You drop a glass. It breaks, and you jump to clean up instead of finishing your meal.

### exception handling runtime
**Meaning:** The runtime component implementing throw, catch, finally, and cleanup semantics.
**Usage:** "the exception handling runtime finds the nearest landing pad."
**Related:** unwind, personality routine, exception
**Plain:** The runtime part that carries out throw and catch. When an error is thrown, it searches for the nearest handler, runs cleanup code on the way, and then passes control to that handler.
**Simple:** A cook drops a glass and shouts. The shout passes station by station to the nearest spill handler, and each station tidies up as it passes.

### zero-cost exception handling
**Meaning:** A table-driven exception scheme with no runtime cost when no exception is thrown, used by itanium and SEH ABIs.
**Usage:** "zero-cost exception handling means try blocks cost nothing on the happy path."
**Related:** table-driven, unwind tables, exceptions
**Plain:** An error-handling design where try blocks add no work while nothing goes wrong. Instead, the compiler builds tables in advance, and the runtime reads them only when an exception is thrown.
**Simple:** A shop keeps a printed map of fire exits but nobody checks it on normal days. Only when an alarm rings does someone read the map.

### setjmp/longjmp unwinding
**Meaning:** An older exception mechanism that saves and restores the machine context to jump back to a point.
**Usage:** "the C code used setjmp/longjmp unwinding for its error path."
**Related:** exception, context, unwinding
**Plain:** An older error-handling technique. Code first saves its place (setjmp), and when an error occurs, a later call (longjmp) restores that saved place and continues from there.
**Simple:** A player reaches a checkpoint, and the game saves it. Later the player falls, so the game restores the checkpoint and play resumes there.

### SjLj exception model
**Meaning:** A setjmp/longjmp-based exception implementation where every function maintains an exception frame.
**Usage:** "the sysligh exception model adds overhead to every call."
**Related:** setjmp, exceptions, unwinding
**Plain:** An exception design built on setjmp/longjmp. Each function records a frame saying where to jump if an exception occurs, so every call does extra bookkeeping even when nothing goes wrong.
**Simple:** Before entering each room, a guard writes on a card where to run if an alarm sounds. This adds work to every room entry, even quiet ones.

### unwind info table (Win64 SEH)
**Meaning:** The Windows x64 table describing how each function unwinds its stack and handles exceptions.
**Usage:** "the unwinder read the unwind info table for the exception."
**Related:** SEH, unwinding, table-driven
**Plain:** On 64-bit Windows, a table recording how to undo each function's stack changes and which handlers it has. When an exception occurs, the system reads it to step back out of calls one by one.
**Simple:** Each room has a card saying how to retrace your steps out of it. In an emergency, a guard reads each card to walk back out.

### structured exception handling (SEH)
**Meaning:** Windows' table-driven exception mechanism for hardware faults and software exceptions.
**Usage:** "the SEH handler caught the access violation."
**Related:** exceptions, unwinding, Windows
**Plain:** Windows' way of handling faults such as a bad memory access, or exceptions raised by software. When one happens, Windows looks up in a table which code, if any, should handle it.
**Simple:** A shop worker opens a locked door. The alarm system checks its list for who handles that alarm and calls that person.

### exception object
**Meaning:** The heap-allocated object carrying the thrown value and type during exception propagation.
**Usage:** "the exception object was rethrown by reference."
**Related:** exception, unwinding, runtime
**Plain:** When code signals an error by throwing, a value is created in memory that carries what went wrong and its type. It travels up through the calling functions until something catches it.
**Simple:** A note saying kitchen fire is passed from room to room until it reaches someone who knows what to do.

### cleanup landing pad
**Meaning:** The code region that runs destructors and cleanup while an exception propagates.
**Usage:** "the cleanup landing pad closes the resources before rethrow."
**Related:** landing pad, unwinding, destructor
**Plain:** A spot in compiled code where control lands while an exception is passing through a function. It runs cleanup, like closing open files, and then lets the exception continue.
**Simple:** A cook hears a fire alarm mid-recipe. Before running out, the cook turns off the stove, then keeps going outside.

### rethrow
**Meaning:** Propagating an exception from a handler onward to the next outer handler.
**Usage:** "the catch block rethrows after logging."
**Related:** exception, propagation, unwinding
**Plain:** When an error is caught, it can be passed along to the next level of handling. This lets higher levels decide how to handle it.
**Simple:** You catch a mistake in a game, write it down, then let the next level know about it so they can fix it too.

### exception table (Java/.NET)
**Meaning:** The per-method table of try ranges and handler targets used by managed runtimes.
**Usage:** "the runtime looks up the exception table for the handler."
**Related:** runtime, exception, table-driven
**Plain:** Each method has a table listing which stretches of code are guarded and which handler covers each. When an exception occurs, the runtime finds the entry covering the current position and jumps to that handler.
**Simple:** A recipe lists which helper covers each step. When the cake burns at step four, the chef finds the helper listed for step four.

### foreign exception
**Meaning:** An exception propagating across language boundaries and needing conversion between runtime representations.
**Usage:** "the foreign exception conversion failed on the C++ side."
**Related:** unwinding, ABI, exception
**Plain:** An exception that crosses from code in one language into code in another. The two runtimes represent exceptions differently, so it must be converted before the other side can handle it.
**Simple:** A message written in French reaches an English-only office. A translator must rewrite it first, or nobody there can act on it.

### panic (runtime)
**Meaning:** A language runtime abort or longjmp triggered by an unrecoverable error, distinct from recovered exceptions.
**Usage:** "the panic aborted the thread instead of unwinding."
**Related:** abort, exception, runtime
**Plain:** A runtime panic stops a program immediately when it can't fix a serious error, unlike exceptions that can be handled and recovered from.
**Simple:** Your game crashes when it can't find a needed file, instead of showing an error message and letting you try again.

### runtime library (libgcc/libc)
**Meaning:** The support library linked into programs for operations the compiler emits, such as division helpers and unwinding.
**Usage:** "the compiler emitted a call to the runtime library helper for 128-bit division."
**Related:** compiler-rt, lowering, exception runtime
**Plain:** A library linked into a program that holds helper routines the compiler's code calls, such as for dividing very large numbers or handling exceptions.
**Simple:** A recipe needs a rare technique, so it says "see the shared cookbook" instead of repeating the steps, and the baker follows that page.

### compiler-rt
**Meaning:** The LLVM runtime library set providing helper functions and sanitizer runtimes for generated code.
**Usage:** "compiler-rt provides the 128-bit division helpers."
**Related:** runtime library, sanitizer, lowering
**Plain:** LLVM's bundle of runtime code that programs compiled with it can call. It supplies helper routines, such as for dividing very large numbers, and the runtime parts of sanitizers, which are bug-detecting tools.
**Simple:** Your program divides two huge numbers the chip can't handle alone, so it calls a ready-made compiler-rt helper to finish the job.

### libunwind
**Meaning:** A portable library implementing stack unwinding from unwind tables for exceptions and profilers.
**Usage:** "libunwind walked the stack for the profiler."
**Related:** unwinding, unwind tables, profiler
**Plain:** A library that walks backward through the chain of function calls a program is in. It reads unwind tables, saved data describing each function, for exceptions and for profilers, tools that show where time is spent.
**Simple:** To see how you reached a room, you follow the sticky notes each room has, back through every earlier room to the entrance.

### backtrace library
**Meaning:** A runtime facility that captures the current call stack as addresses for logging and crash handling.
**Usage:** "the crash handler used the backtrace library to record the stack."
**Related:** stack walking, unwinding, crash report
**Plain:** A backtrace library records the sequence of function calls leading up to a problem. It helps identify where the issue happened.
**Simple:** When a game freezes, the library writes down the order of actions that led to the freeze, like a list of steps before a crash.

### runtime assert
**Meaning:** A runtime check that aborts or logs when a programmer condition fails, compiled in or out by build mode.
**Usage:** "the assert caught the impossible branch in debug builds."
**Related:** runtime check, assert, debug
**Plain:** A runtime assert checks if a condition is true during program execution. If it fails, the program stops or logs an error, depending on the build mode.
**Simple:** You write a game where a character can't have negative health. In debug mode, if health drops below zero, the game crashes to show the mistake.

### coverage instrumentation (gcov, llvm-cov)
**Meaning:** Compiler-inserted counters that record which lines, branches or regions execute during a run, then tools like gcov or llvm-cov turn the counters into coverage reports. Instrumented builds run slower and are kept separate from release builds.
**Usage:** "Build with coverage instrumentation in CI and publish the llvm-cov report on each pull request."
**Related:** code coverage, instrumentation, unit test, SanitizerCoverage (coverage-guided fuzzing instrumentation)
**Plain:** Extra counters a compiler adds to a program to note which parts ran during testing, so a report can show what was never tried.
**Simple:** Putting a tally counter at every door of a building during a fire drill to see which exits nobody used.

### GC tuning (heap size, pause targets)
**Meaning:** Adjusting garbage collector settings such as heap and generation sizes, collector choice, pause-time goals and thread counts to balance throughput, latency and memory footprint for a workload, usually guided by GC logs.
**Usage:** "After GC tuning, raising the young generation size cut p99 pauses in half."
**Related:** garbage collection (GC), generational GC, stop-the-world pause, heap
**Plain:** Changing the settings of automatic memory clean-up so a program pauses less or runs faster, depending on what matters most.
**Simple:** Deciding how big the bin is and how often to empty it, so cleaning doesn't interrupt dinner but the kitchen stays tidy.

### incremental garbage collection (incremental GC)
**Meaning:** A garbage collection approach that splits marking and sweeping into small steps interleaved with program execution, keeping each pause short. It relies on barriers to track pointer changes the program makes between steps.
**Usage:** "Turning on incremental GC spread the collection over frames, so we stopped seeing 30 ms hitches."
**Related:** garbage collection (GC), write barrier, tri-color marking, stop-the-world pause
**Plain:** Automatic memory clean-up done in many small bits while the program keeps running, instead of one long stop.
**Simple:** Tidying the house for five minutes each evening instead of stopping everything for a whole Saturday clean.

### mark-compact garbage collector
**Meaning:** A garbage collector that marks all reachable objects, then slides them together into one contiguous region and updates references, eliminating fragmentation without needing a second copy space as a copying collector does.
**Usage:** "The old generation uses mark-compact, so long-lived objects don't end up fragmenting the heap."
**Related:** garbage collection (GC), fragmentation (memory fragmentation), copying collector, generational GC
**Plain:** A memory clean-up method that first finds everything still in use, then moves it all together to close the gaps left by what was thrown away.
**Simple:** Clearing old books off a shelf, then pushing the remaining books to one end so the free space is in one block.

### read barrier (GC read barrier, load barrier)
**Meaning:** A small piece of code the runtime runs whenever the program loads a reference, letting a concurrent or compacting collector check or fix pointers to objects that are being moved. It enables very short pauses at some throughput cost.
**Usage:** "The load barrier heals the pointer on first access, so the collector can relocate objects while threads keep running."
**Related:** write barrier, concurrent garbage collection, mark-compact garbage collector, garbage collection (GC)
**Plain:** A tiny check the system runs every time a program reads a link to stored data, so the memory cleaner can move data safely while the program runs.
**Simple:** Before you open a locker, a note tells you if its contents were moved and where, so you never open an empty one.

### cycle collector (reference cycle collection)
**Meaning:** A supplementary collector used alongside reference counting that periodically finds groups of objects referring only to each other, which never reach a zero count, and frees them. CPython's gc module is a common example.
**Usage:** "Those parent-child objects leak under pure refcounting; only the cycle collector frees them."
**Related:** reference counting, garbage collection (GC), weak reference, memory leak
**Plain:** An extra clean-up pass that finds groups of stored items that only point to each other and nothing else uses, and removes them.
**Simple:** Two friends each keep the other's spare key, so neither key ever gets returned; someone has to notice both are unused.

### SanitizerCoverage (coverage-guided fuzzing instrumentation)
**Meaning:** A Clang/LLVM instrumentation feature that inserts callbacks or counters at edges, blocks or comparisons so fuzzers like libFuzzer and AFL++ can see which code each input reaches and keep inputs that find new paths.
**Usage:** "Build the fuzz target with -fsanitize=fuzzer so SanitizerCoverage feeds edge coverage to libFuzzer."
**Related:** fuzzing, coverage-guided fuzzing, AddressSanitizer (ASan), coverage instrumentation (gcov, llvm-cov)
**Plain:** A compiler feature that adds tiny markers into a program so a random-input testing tool can see which parts each test reached and aim for new ones.
**Simple:** Like a treasure hunt where each room lights up when visited, so the hunter keeps trying doors that open unlit rooms.

### tri-color marking
**Meaning:** A garbage collection marking scheme that sorts objects into white (not yet seen), gray (seen, children not scanned) and black (fully scanned). Its invariant that black never points to white lets marking run incrementally or concurrently with barriers.
**Usage:** "The write barrier shades the target gray so we never break the tri-color invariant."
**Related:** incremental garbage collection (incremental GC), write barrier, mark and sweep, concurrent garbage collection
**Plain:** A way for automatic memory clean-up to keep track of its progress by sorting items into three groups: not checked, being checked and done.
**Simple:** Sorting mail into three trays: unopened, opened but not answered, and fully handled, so you can stop and resume any time.

### GWP-ASan (sampling heap checker)
**Meaning:** A sampling allocator feature that places a small random share of heap allocations next to guard pages, to catch use-after-free and overflows in production at very low cost. A single machine rarely hits a bug, but a large fleet does; despite the name, it is not AddressSanitizer.
**Usage:** "GWP-ASan reported a use-after-free from the field that our tests never triggered."
**Related:** AddressSanitizer, heap buffer overflow, use-after-free, guard page
**Plain:** A safety check that watches only a few random spots, so it's cheap enough to run for real users.
**Simple:** Random ticket inspections: most rides go unchecked, but across a whole city cheaters get caught.

### TypeSanitizer (TySan)
**Meaning:** A Clang sanitizer that detects violations of C and C++ strict aliasing rules at runtime by tracking the type of each memory location in shadow memory. It finds bugs that otherwise appear only as strange behavior at high optimization levels.
**Usage:** "Run the codec under TypeSanitizer before we remove -fno-strict-aliasing."
**Related:** strict aliasing rule, type-based alias analysis, sanitizer, shadow memory
**Plain:** A checker that notices when a program treats stored data as a different kind than it is.
**Simple:** A cloakroom attendant who objects when you hand in an umbrella ticket and ask for a coat.

### RealtimeSanitizer (RTSan)
**Meaning:** A Clang sanitizer that reports calls with unpredictable duration, such as memory allocation, locks or system calls, inside functions marked nonblocking. It is aimed at audio and other real-time code.
**Usage:** "RealtimeSanitizer caught a hidden malloc in the audio callback."
**Related:** sanitizer, audio callback, allocator, real-time operating system
**Plain:** A checker that finds actions that might take too long in code that must never be late.
**Simple:** A referee on a relay team who blows the whistle if anyone stops to tie their shoes.

### Clang Static Analyzer (scan-build)
**Meaning:** A tool that explores possible paths through C, C++ and Objective-C code without running it, to find bugs such as null dereferences and leaks. It reports the path that leads to each bug; it is slower than normal warnings and can raise false alarms.
**Usage:** "The Clang Static Analyzer shows a path where the buffer is freed twice after an early return."
**Related:** clang-tidy, symbolic execution, abstract interpretation, warning flags
**Plain:** A tool that thinks through what a program could do and points out where it might go wrong.
**Simple:** A chess player who sees the losing move several turns ahead without playing the game.

### memory leak
**Meaning:** Memory a program allocated but never releases although it is no longer needed, so usage grows over time. Toolchains find leaks with tools such as LeakSanitizer or Valgrind, and garbage-collected runtimes leak through references that are kept.
**Usage:** "LeakSanitizer says the AST nodes from the error path are never freed."
**Related:** LeakSanitizer, Valgrind, garbage collector, RAII
**Plain:** The program keeps reserving memory and forgets to give it back, until the computer runs short.
**Simple:** Borrowing a new cup for every drink and never returning any, until the cupboard is empty.

### dangling pointer
**Meaning:** A pointer or reference that still refers to memory that has been freed or gone out of scope. Using it is undefined behavior, which sanitizers can detect at runtime and borrow checking prevents at compile time.
**Usage:** "You return the address of a local, so the caller gets a dangling pointer."
**Related:** use-after-free, AddressSanitizer, lifetime, undefined behavior
**Plain:** The program still holds the location of something that is no longer there and might now hold something else.
**Simple:** An old address in your contacts: someone else lives there now, and your letter goes to them.

### buffer overflow
**Meaning:** Writing or reading past the bounds of a block of memory. It can corrupt nearby data or be exploited, and compilers and runtimes counter it with bounds checks, stack protectors and sanitizers.
**Usage:** "AddressSanitizer reports a heap buffer overflow one byte past the token buffer."
**Related:** bounds checking, AddressSanitizer, stack canary, memory safety
**Plain:** More data is put into a space than it can hold, and it spills over into whatever sits next to it.
**Simple:** Writing past the end of a form field and scribbling over the answers in the next box.

### memory safety
**Meaning:** The guarantee that a program never accesses memory it shouldn't, such as out of bounds or after freeing. Languages enforce it with compile-time rules, runtime checks or garbage collection, and unsafe languages rely on tools and discipline.
**Usage:** "We're rewriting the parser in a language with memory safety, it handles untrusted files."
**Related:** borrow checker, garbage collection, buffer overflow, dangling pointer
**Plain:** The language or tools make sure a program only touches memory that really belongs to what it is working on.
**Simple:** Hotel key cards open only your own room, so you can't wander into someone else's by mistake.

### memory corruption
**Meaning:** Data in memory changed by a write that shouldn't have happened, for example through an overflow or a dangling pointer. Symptoms often appear far from the cause, so sanitizers and watchpoints are used to catch the first bad write.
**Usage:** "The crash is in the allocator, but that's memory corruption from earlier, run it under ASan."
**Related:** buffer overflow, use-after-free, AddressSanitizer, watchpoint
**Plain:** Part of the program scribbles over data it doesn't own, and something unrelated misbehaves later.
**Simple:** Someone changes a number on the wrong line of a spreadsheet, and the error only shows up in next month's totals.

### null pointer dereference
**Meaning:** Reading or writing through a pointer that points to nothing. It typically crashes, but in C and C++ it is undefined behavior, so the optimizer may assume it never happens and remove later null checks.
**Usage:** "The compiler deleted your check because you dereferenced the pointer one line above it."
**Related:** undefined behavior, null safety, segmentation fault, static analysis
**Plain:** The program tries to use something through a link that leads nowhere.
**Simple:** Dialing an empty entry in your contacts: there is no number, so the call can't happen.

### heap (heap allocation)
**Meaning:** The memory region from which a program requests blocks at runtime whose lifetime isn't tied to one function call. An allocator or garbage collector manages it, and compilers use escape analysis to move some allocations to the stack.
**Usage:** "Escape analysis keeps that object off the heap, so the loop allocates nothing."
**Related:** stack, memory allocator, escape analysis, garbage collector
**Plain:** A large pool of memory a program can ask for pieces of while it runs and keep as long as needed.
**Simple:** A storage room where you rent shelf space when needed, unlike your desk, which is cleared after each task.

### memory allocator (malloc, jemalloc, mimalloc)
**Meaning:** The library code that hands out heap blocks and recycles freed ones, such as the system malloc, jemalloc or mimalloc. Designs differ in speed, fragmentation and multithreaded scaling, so swapping one can change performance noticeably.
**Usage:** "Linking mimalloc cut the compiler's run time with no code changes."
**Related:** heap, memory fragmentation, arena allocation, thread-local cache
**Plain:** The part of a program that hands out pieces of memory on request and takes them back for reuse.
**Simple:** A parking attendant decides which free spot each car gets, and a good one keeps the lot from getting messy.

### deadlock detection
**Meaning:** Finding threads or tasks that wait on each other in a cycle and can't proceed. Some runtimes and tools report it, for example by building a wait-for graph or flagging inconsistent lock order before it hangs.
**Usage:** "ThreadSanitizer warns about a lock order inversion even though the test didn't hang."
**Related:** deadlock, lock ordering, ThreadSanitizer, wait-for graph
**Plain:** A tool or system notices that parts of a program are stuck waiting for one another and reports it.
**Simple:** Two people each hold one half of a pair of chopsticks and wait. An onlooker spots the stalemate and says so.

### Valgrind (Memcheck)
**Meaning:** A framework that runs an unmodified program on a synthetic CPU to analyze it. Its default tool, Memcheck, detects invalid accesses, use of uninitialized values and leaks, at a large slowdown.
**Usage:** "We can't rebuild that binary with sanitizers, so run it under Valgrind."
**Related:** AddressSanitizer, memory leak, dynamic binary instrumentation, debug symbols
**Plain:** A checking tool that watches a program run very closely and reports memory mistakes. The program runs much slower under it.
**Simple:** A slow-motion replay referee who catches fouls that happen too fast to see live.

### fuzzing (fuzz testing)
**Meaning:** Automatically feeding a program large numbers of generated or mutated inputs to trigger crashes, hangs or wrong results. Compilers are fuzzed with random programs, and coverage feedback guides the search toward new code paths.
**Usage:** "An hour of fuzzing the parser turned up a crash on an unclosed comment."
**Related:** fuzz target, seed corpus, sanitizers, differential testing
**Plain:** A computer throws huge amounts of odd input at a program to see what makes it break.
**Simple:** A toddler pressing every button in random order finds the combination the designers never tried.

### libFuzzer and AFL++
**Meaning:** Coverage-guided fuzzing engines for native code. libFuzzer runs in the same process and calls your fuzz target repeatedly, while AFL++ drives an instrumented program with its own mutation and scheduling strategies.
**Usage:** "Write one fuzz target and run it with both libFuzzer and AFL++, they find different bugs."
**Related:** fuzzing, fuzz target, code coverage, AddressSanitizer
**Plain:** Two tools that invent test inputs for programs and keep the ones that reach new parts of the code.
**Simple:** Two explorers mapping a cave: each remembers which turns led somewhere new and pushes further from there.

### fuzz target (fuzz harness)
**Meaning:** A small function that takes a buffer of bytes from a fuzzer and passes it into the code under test. It should be fast, deterministic and keep no state between calls.
**Usage:** "The fuzz target writes to a temp file on every run, feed the parser from memory instead."
**Related:** fuzzing, libFuzzer, seed corpus, test harness
**Plain:** The adapter that connects the random-input machine to the piece of software you want to test.
**Simple:** A funnel that directs whatever the machine throws into exactly the opening you want to stress.

### seed corpus
**Meaning:** The initial set of sample inputs a fuzzer starts mutating, ideally small and varied valid examples. Good seeds help reach deep code such as the type checker instead of failing at the first syntax error.
**Usage:** "Add the test suite's source files as a seed corpus so the fuzzer gets past the parser."
**Related:** fuzzing, fuzz target, mutation, code coverage
**Plain:** A starter collection of example inputs that the testing tool changes in many ways.
**Simple:** A cook inventing variations starts from a few working recipes, not from random ingredients.

### test case reduction (creduce, delta debugging)
**Meaning:** Automatically shrinking a failing input while it still triggers the same failure. Delta debugging removes chunks systematically, and C-Reduce (creduce) applies language-aware transformations to C and C++ programs.
**Usage:** "Run creduce on it, nobody wants a bug report with eight thousand lines."
**Related:** delta debugging, miscompilation, minimal reproducible example, fuzzing
**Plain:** A tool cuts away everything that isn't needed to make a bug happen, leaving a tiny example.
**Simple:** Removing ingredients one at a time until you find the smallest dish that still upsets your stomach.

### compiler test suite (regression tests, lit)
**Meaning:** The collection of programs and IR snippets with expected outputs that a compiler is checked against after changes. Each fixed bug usually adds a regression test, and LLVM runs its tests with the lit tool.
**Usage:** "Add a regression test for that crash and run lit before sending the patch."
**Related:** FileCheck, regression testing, conformance test, continuous integration
**Plain:** A big set of examples that confirms the compiler still behaves correctly after someone changes it.
**Simple:** After repairing one leak, a plumber opens every tap again to make sure nothing else started dripping.

### FileCheck
**Meaning:** An LLVM testing tool that verifies a program's textual output against patterns written as CHECK comments in the test file. It matches lines in order and supports variables and negative checks.
**Usage:** "Loosen the FileCheck pattern, the register number shouldn't matter to this test."
**Related:** compiler test suite, lit, LLVM IR, regression testing
**Plain:** A tool that checks whether the expected lines appear in the output, in the expected order.
**Simple:** Ticking off landmarks on a route list as you pass them, without caring what else you see along the way.

### git bisect for miscompiles (opt-bisect-limit)
**Meaning:** Two binary searches for the cause of broken output. git bisect finds the compiler commit that introduced it, and LLVM's -opt-bisect-limit option stops optimization passes after a chosen number to find the faulty pass execution.
**Usage:** "Bisect with opt-bisect-limit first, that tells us which pass breaks it without rebuilding the compiler."
**Related:** miscompilation, optimization pass, git bisect, test case reduction
**Plain:** By repeatedly halving the list of suspects, you find which change or which step ruined the program.
**Simple:** One bulb in a string is bad, so you test half the string at a time until only that bulb remains.

### code coverage
**Meaning:** A measure of which lines, branches or regions ran during tests. Compilers collect it by inserting counters, and the same instrumentation feedback can guide fuzzers. Covered code isn't necessarily tested well.
**Usage:** "Coverage shows the error recovery branch of the parser never runs in our tests."
**Related:** instrumentation, gcov, fuzzing, regression testing
**Plain:** A report showing which parts of a program were actually exercised by the tests.
**Simple:** A floor plan marked with the rooms the cleaner visited. A mark doesn't say how well the room was cleaned.

### GC roots
**Meaning:** The references a garbage collector starts tracing from, such as local variables on thread stacks, global fields and runtime handles. Anything reachable from a root stays alive, and compilers emit stack maps so the roots can be found.
**Usage:** "The objects survive because a static list is a GC root and still holds them."
**Related:** garbage collector, reachability, stack map, memory leak
**Plain:** The starting points the cleanup system follows. Whatever can be reached from them is kept, and the rest is thrown away.
**Simple:** Balloons tied to a post stay, including those tied to other balloons. Any balloon with no string back to the post floats off.

### weak reference
**Meaning:** A reference that lets you reach an object without keeping it alive. Once no strong references remain, the runtime may reclaim the object and the weak reference reads as empty.
**Usage:** "Hold the parent with a weak reference so the tree doesn't keep itself alive."
**Related:** reference counting, garbage collector, reference cycle, finalizer
**Plain:** A way to keep track of something without insisting that it stays around.
**Simple:** Knowing a café's name doesn't keep it in business. When you go back, it may have closed.

### finalizer
**Meaning:** Code the runtime may run around the time an object is garbage collected, to release outside resources. Its timing and even execution aren't reliably guaranteed, so explicit closing is preferred.
**Usage:** "Don't rely on the finalizer to close the socket, we'll run out of file handles first."
**Related:** garbage collector, destructor, RAII, weak reference
**Plain:** A last-minute cleanup step that may happen when the system gets rid of an unused object, at a time you can't predict.
**Simple:** Returning a key only when someone eventually clears out your old desk. It could be tomorrow or never.

### memory fragmentation
**Meaning:** Free memory split into scattered pieces so that a large request fails or wastes space although the total would suffice. Compacting collectors move objects to fix it, and native allocators limit it with size classes.
**Usage:** "The heap isn't full, fragmentation just left no gap big enough for that array."
**Related:** heap, memory allocator, compacting garbage collector, arena allocation
**Plain:** There is enough free memory in total, but it is in small separate gaps that are hard to use.
**Simple:** A cinema with single empty seats everywhere can't seat a group of six together.

### Boehm GC (conservative garbage collector)
**Meaning:** A garbage collector library for C and C++ that treats any word looking like a heap address as a possible pointer. It needs no type information from the compiler, but may keep some dead objects alive and doesn't move objects.
**Usage:** "Our toy compiler just links the Boehm GC, so we don't have to emit stack maps yet."
**Related:** garbage collector, GC roots, stack map, mark and sweep
**Plain:** A cleanup system that, when unsure whether a number points to something, keeps that thing to be safe.
**Simple:** Clearing out a house, you keep every box whose number appears on any scrap of paper, just in case.

### automatic reference counting (ARC)
**Meaning:** A memory management scheme where the compiler inserts retain and release operations and an object is freed when its count drops to zero. Swift and Objective-C use it, and reference cycles must be broken with weak or unowned references.
**Usage:** "ARC won't free these two, they hold strong references to each other."
**Related:** reference counting, weak reference, reference cycle, garbage collection
**Plain:** The compiler adds bookkeeping that counts how many users an item has and removes it when nobody is left.
**Simple:** The last person to leave a room turns off the light, and everyone is counted automatically at the door.

### card table (remembered set)
**Meaning:** A generational garbage collector's record of places in the old generation that may point to young objects. A compiler-inserted write barrier marks them, so a young collection need not scan the whole old generation.
**Usage:** "All those reference writes dirty the card table and make young collections slower."
**Related:** write barrier, generational garbage collection, GC roots, minor collection
**Plain:** A small list of spots the cleanup system needs to check, so it doesn't have to search everything.
**Simple:** A gardener puts flags by old beds where new seedlings appeared, and only checks the flagged ones.

### bump-pointer allocation (TLAB)
**Meaning:** Allocating by advancing a pointer through a free region, which costs only a few instructions. With thread-local allocation buffers (TLABs), each thread has its own region and rarely needs synchronization.
**Usage:** "Allocation is cheap here, it's a bump pointer in the TLAB until the buffer runs out."
**Related:** arena allocation, heap, garbage collector, memory allocator
**Plain:** New items are simply placed one after another in a reserved stretch of memory, which is very fast. Each thread gets its own stretch.
**Simple:** Each writer has their own notepad and writes on the next empty line, without searching for space or asking others.

### FORTIFY_SOURCE
**Meaning:** A macro, _FORTIFY_SOURCE, that makes the C library and compiler use checked versions of functions such as memcpy and strcpy where buffer sizes can be determined. It needs optimization enabled and catches some overflows.
**Usage:** "Build releases with _FORTIFY_SOURCE defined so that copy aborts instead of smashing the stack."
**Related:** buffer overflow, stack canary, compiler hardening, glibc
**Plain:** A safety setting that adds size checks to some risky copying operations and stops the program if one would overflow.
**Simple:** A kettle that cuts out when overfilled, wherever the kettle knows how much it can hold.

### memory tagging (MTE)
**Meaning:** A hardware feature, Arm's Memory Tagging Extension, that gives memory blocks and pointers small tags and faults or reports when they don't match. It catches many use-after-free and overflow errors with lower overhead than software sanitizers.
**Usage:** "On hardware with MTE we can leave tag checking on in test builds."
**Related:** HWAddressSanitizer, use-after-free, buffer overflow, memory safety
**Plain:** The processor puts matching labels on memory and on the references to it, and complains when the labels differ.
**Simple:** A locker and its key share a color. A key of another color is refused, even if it fits the hole.

### abort (std::terminate)
**Meaning:** Ending a program immediately when it can't continue safely. abort raises a signal that usually produces a core dump, and C++ calls std::terminate, which by default aborts, for cases such as an uncaught exception.
**Usage:** "An exception escaped a noexcept function, so we went straight to std::terminate."
**Related:** noexcept, core dump, panic, assertion
**Plain:** The program stops on the spot because carrying on could do more harm. It usually leaves evidence for finding the cause.
**Simple:** Pulling the emergency stop on a machine instead of letting it finish the cycle with something jammed inside.

### noexcept (exception specification)
**Meaning:** A C++ declaration that a function won't let exceptions escape, with std::terminate as the consequence if one does. It lets the compiler and library drop unwinding paths and choose moves over copies.
**Usage:** "Mark the move constructor noexcept or the vector will copy on reallocation."
**Related:** exception handling, move semantics, stack unwinding, std::terminate
**Plain:** A promise in the code that a function never passes an error upward this way. Breaking the promise ends the program.
**Simple:** A courier who promises never to return a parcel lets you skip preparing a shelf for returns.

### unwinding vs abort on panic
**Meaning:** Two strategies for a fatal error such as a Rust panic. Unwinding walks back up the stack running destructors and can be caught at a boundary, while aborting ends the process at once and yields smaller binaries.
**Usage:** "We set panic to abort for the embedded target, there's no room for unwind tables."
**Related:** stack unwinding, RAII, panic, code size
**Plain:** When something goes badly wrong, the program can either tidy up step by step on the way out or just stop immediately.
**Simple:** Leaving a burning kitchen by switching things off one by one, or hitting the main breaker and walking out.
