### IRQL_NOT_LESS_OR_EQUAL
**Meaning:** Bug check 0xA: kernel code accessed paged or invalid memory at DISPATCH_LEVEL or above.
**Usage:** Often caused by a driver touching paged pool while holding a spinlock.
**Related:** PAGE_FAULT_IN_NONPAGED_AREA, Driver Verifier, Spinlock
**Plain:** A Windows blue-screen crash, code 0xA. Core system code touched memory that was invalid or might be stored on disk, while running at a high priority level where it may not wait.
**Simple:** A chef mid-flambé reaches for an ingredient kept in the basement. They can't leave the flame, so the whole kitchen shuts down.

### PAGE_FAULT_IN_NONPAGED_AREA
**Meaning:** Bug check 0x50: kernel code referenced invalid system memory, such as a freed or never-mapped address.
**Usage:** Often caused by a driver using freed memory or a corrupted pointer.
**Related:** IRQL_NOT_LESS_OR_EQUAL, KMODE_EXCEPTION_NOT_HANDLED, System Crash
**Plain:** A Windows blue-screen crash, code 0x50. Core system code tried to use memory that was invalid, such as memory already given back or never set up.
**Simple:** A mail carrier drives to house number 47, but that house was torn down last month, so the whole route stops.

### KMODE_EXCEPTION_NOT_HANDLED
**Meaning:** A bugcheck that occurs when a kernel-mode routine raises an exception that is not handled.
**Usage:** Often caused by an access violation, a breakpoint left in released code, or a division by zero.
**Related:** SYSTEM_SERVICE_EXCEPTION, Access Violation, 0x11f
**Plain:** A Windows blue-screen crash that happens when code in the core of the system raises an error (an exception) and nothing catches and handles it.
**Simple:** A juggler drops a ball and nobody is ready to catch it, so the whole show stops.

### SYSTEM_SERVICE_EXCEPTION
**Meaning:** Bug check 0x3B: an exception happened while the kernel was handling a system call from user mode.
**Usage:** Often caused by a driver that trusts a bad pointer passed in from user mode.
**Related:** KMODE_EXCEPTION_NOT_HANDLED, Invalid Function Pointer, 0x3b
**Plain:** A Windows blue-screen crash, code 0x3B. An error happened while the core of the system was carrying out a request made by an ordinary program.
**Simple:** A customer hands a bank teller a form with a nonsense account number, the teller's work jams on it, and the bank closes.

### DRIVER_VERIFIER_DETECTED_VIOLATION
**Meaning:** A bugcheck triggered by Driver Verifier when it detects a driver violation; includes many sub-violations.
**Usage:** Verifier detects violations like improper freed pool, incorrect IRQL, and resource leaks.
**Related:** Bugcheck Code 0x100, Pool Tracking, Resource Leak
**Plain:** A Windows blue-screen crash triggered on purpose by Driver Verifier, a checking tool, when it catches a driver (a program that controls hardware) breaking a rule. Many different rule breaks fall under it.
**Simple:** A driving examiner riding along stops the car the moment the learner runs a red light.

### DPC_WATCHDOG_VIOLATION
**Meaning:** Bug check 0x133: a single DPC ran too long, or a processor stayed at DISPATCH_LEVEL or above for too long in total.
**Usage:** Often caused by DPCs that run too long or excessive interrupt latency.
**Related:** Bugcheck Code 0x133, Interrupt Latency, DPC Timeout
**Plain:** A Windows blue-screen crash, code 0x133. One piece of urgent queued work ran too long, or a processor stayed at high priority too long in total.
**Simple:** A timer at karaoke night cuts the music when one singer hogs the microphone far past their turn.

### WHEA (Windows Hardware Error Architecture)
**Meaning:** A framework for reporting hardware errors; WHEA errors appear as corrected or uncorrected errors in the event log.
**Usage:** WHEA errors can cause system shutdowns or appear in the reliability monitor.
**Related:** Hardware Error, Corrected Error, Uncorrected Error, 0x124
**Plain:** Windows' built-in framework for reporting hardware errors. The errors it reports appear in the event log as corrected (fixed automatically) or uncorrected (not fixed).
**Simple:** A car dashboard quietly logs small engine hiccups it smoothed over, and flashes red when something breaks that it can't fix.

### Bugcheck Code
**Meaning:** The numeric code that identifies a specific bugcheck; e.g., 0x0000000A for IRQL_NOT_LESS_OR_EQUAL.
**Usage:** The debugger displays the bugcheck code when the system crashes; e.g., KMODE_EXCEPTION_NOT_HANDLED has code 0x1E.
**Related:** Numeric Code, Crash Identification, Analysis Start
**Plain:** The number that identifies which kind of Windows blue-screen crash happened, for example 0xA for one kind of bad memory access.
**Simple:** A car dashboard shows error number 12. The manual says 12 means low oil, so the number tells you which problem happened.

### Bugcheck Parameters
**Meaning:** The set of up to four parameters that accompany a bugcheck code; provide context for the failure.
**Usage:** For IRQL_NOT_LESS_OR_EQUAL: 1 = address referenced, 2 = IRQL, 3 = read, write or execute, 4 = address of the instruction.
**Related:** Parameter Set, Context, Failure Details
**Plain:** Up to four extra values shown alongside a crash code. They give context, such as which memory address was involved or what was happening.
**Simple:** A smoke alarm also shows which room, how much smoke and the time, so you know where to look first.

### Kernel Dump
**Meaning:** A copy of kernel memory saved at the time of a crash; can be analyzed in WinDbg to determine the cause.
**Usage:** A small memory dump (256 KB on 64-bit) or a kernel memory dump is chosen under Startup and Recovery.
**Related:** Crash Analysis, WinDbg, Symbol Files
**Plain:** A copy of the system's core memory saved when Windows crashes. Developers can open it later in a debugger (a bug-finding tool) to find the cause.
**Simple:** When a board game gets knocked over, a photo was already taken of every piece, so you can study later what happened.

### Mini Dump
**Meaning:** A small dump with the bugcheck code, parameters, the faulting thread's stack and the list of loaded drivers.
**Usage:** Small dumps are written to %SystemRoot%\Minidump; the dump type is set under the CrashControl registry key.
**Related:** Small Dump, Quick Analysis, CrashControl
**Plain:** A small crash file holding the crash code, its extra values, the chain of function calls that failed, and the list of loaded drivers.
**Simple:** Instead of filming the whole fender bender, you jot down the time, the road and which cars were there.

### Full Kernel Dump
**Meaning:** A dump of all kernel-mode memory at the time of the crash; a complete memory dump also includes user-mode memory.
**Usage:** Full dumps are larger but provide the most information for crash analysis.
**Related:** Complete Dump, Driver Images, Comprehensive Analysis
**Plain:** A crash file containing all memory used by the system's core at the moment of the crash. A complete memory dump also includes the memory of ordinary programs.
**Simple:** After a messy party, you photograph every room in the house, not just the kitchen.

### Live Kernel Debugging
**Meaning:** Debugging a running kernel using WinDbg or KD; allows real-time inspection of registers and memory.
**Usage:** kd -kl or LiveKD inspect the running machine itself; KDNET debugs a second machine over the network.
**Related:** Real-time Debug, KDNET, WinDbg
**Plain:** Examining the core of a system while it is still running, using a debugger to look at its memory and processor values in real time.
**Simple:** A mechanic watches the engine run with the hood open, instead of inspecting it after it breaks down.

### WinDbg
**Meaning:** The primary debugger for kernel-mode crash analysis; can read dump files and live kernels.
**Usage:** WinDbg extensions like !analyze -v provide detailed bugcheck analysis.
**Related:** Kernel Debugger, !analyze -v, Crash Analysis
**Plain:** The main debugger (bug-finding tool) for studying crashes in the core of Windows. It can open saved crash files or connect to a running system.
**Simple:** A detective's magnifying glass that works on both crime-scene photos and a scene still happening.

### Symbol Files
**Meaning:** PDB and SYM files that map addresses to function names and line numbers; essential for crash analysis.
**Usage:** Symbols must match the exact build of the driver; use .sympath to set the symbol path.
**Related:** PDB, SYM, .sympath, Symbol Resolution
**Plain:** Files that translate raw memory addresses into function names and line numbers, so crash reports point to readable places in the code.
**Simple:** A map legend turns numbered spots like '47' into names like 'Lighthouse', so the treasure map finally makes sense.

### Symbol Path
**Meaning:** The search path WinDbg uses to locate symbol files.
**Usage:** .sympath srv*C:\Symbols*https://msdl.microsoft.com/download/symbols uses the Microsoft symbol server with a local cache.
**Related:** Symbol Files, Debugging, Address Resolution
**Plain:** The list of places the WinDbg debugger searches to find symbol files (files that turn addresses into function names).
**Simple:** A note says: look for the instruction booklet in the kitchen drawer first, then the garage.

### !analyze -v
**Meaning:** A WinDbg extension command that provides verbose analysis of the last bugcheck; includes cause, parameters, and suggestions.
**Usage:** The output includes the bugcheck code, probable cause, and recommendation for further investigation.
**Related:** Bugcheck Analysis, Stack Trace, Probable Cause
**Plain:** A WinDbg command that prints a detailed report on the most recent crash, including the likely cause, the extra crash values and suggestions for what to check next.
**Simple:** You press one button on a car scanner and it prints what broke, the readings and what to check next.

### Bugcheck Analysis
**Meaning:** The process of examining a kernel dump to determine the root cause of the crash.
**Usage:** Start with !analyze -v, then check the stack trace for the offending driver.
**Related:** !analyze -v, Stack Trace, Driver Identification
**Plain:** Examining a saved crash file to work out the root cause of a Windows system crash.
**Simple:** After a vase falls, you study photos of the room and learn it was the cat, not the wind.

### Stack Trace
**Meaning:** The ordered list of function calls leading up to the bugcheck; shows the call chain at the time of the crash.
**Usage:** The stack trace identifies the driver and function that triggered the bugcheck.
**Related:** Call Chain, Driver Frame, Function Identification
**Plain:** The ordered list of function calls that led up to a crash, showing which piece of code called which at that moment.
**Simple:** Grandma asked Mom, who asked Dad, who asked you to fetch milk, and you dropped it. The chain shows how it got to you.

### Driver Frame
**Meaning:** A frame in the stack trace belonging to a driver; indicates the driver code that was executing.
**Usage:** The driver frame shows the routine and offset where the bugcheck originated.
**Related:** Stack Trace, Routine Offset, Code Position
**Plain:** One entry in a crash's list of calls that belongs to a driver (a program that controls hardware). It shows which driver code was running.
**Simple:** In a relay race replay, you spot the exact runner who was holding the baton when it dropped.

### Context Record
**Meaning:** A structure saved during exception handling; contains the processor register state at the time of the exception.
**Usage:** The context record is used by !analyze -v to determine the CPU state.
**Related:** Exception Handling, Register State, CPU Context
**Plain:** A snapshot, saved while an error is being handled, of the processor's working values (registers) at the moment the error happened.
**Simple:** When the referee blows the whistle, a photo captures exactly where every player was standing.

### Exception Code
**Meaning:** The numeric code that identifies the exception; e.g., 0xC0000005 for access violation.
**Usage:** Exception codes are displayed in the bugcheck parameters and stack trace.
**Related:** Bugcheck Parameters, Access Violation, 0xC0000005
**Plain:** A number that names which kind of error happened, such as 0xC0000005 for trying to reach memory that is off limits.
**Simple:** On a parking ticket, the number 12 always means you parked in a no-parking zone.

### Exception Record
**Meaning:** A kernel structure that describes the exception; includes exception code, address, and flags.
**Usage:** The .exr command shows an exception record in WinDbg.
**Related:** Trap Frame, Exception Code, Kernel Structure
**Plain:** A structure the core of Windows fills in to describe an error: its code, the address where it happened, and some flags.
**Simple:** An accident report form with boxes for what happened, the street address and a few check marks.

### Trap Frame
**Meaning:** A structure that saves the processor state (registers, IRQL, etc.) at the time of a trap or exception.
**Usage:** The trap frame is saved by the kernel when an exception occurs; used by debuggers.
**Related:** Exception Handling, Processor State, Debugger
**Plain:** A structure where the system saves the processor's state, such as its working values and priority level, when an error or interruption happens.
**Simple:** When the phone rings mid-puzzle, you snap a photo of the table so you know exactly where every piece was.

### Bugcheck 0x19
**Meaning:** BAD_POOL_HEADER; a pool header is corrupt.
**Usage:** Often caused by a driver writing past the end of its pool allocation.
**Related:** Parameter 1, Memory Address, Illegal Access
**Plain:** BAD_POOL_HEADER: a Windows crash where the small label at the start of a block of shared system memory is found damaged.
**Simple:** Someone scribbled over the label on a storage box, so the warehouse can't trust its shelves and shuts down.

### Bugcheck 0x50
**Meaning:** PAGE_FAULT_IN_NONPAGED_AREA; kernel code referenced invalid system memory.
**Usage:** Parameter 1 typically indicates the memory address that caused the fault.
**Related:** Parameter 1, Memory Address, Faulting Address
**Plain:** PAGE_FAULT_IN_NONPAGED_AREA: Windows crashes because code in the core of the system tried to use invalid memory.
**Simple:** You follow directions to a friend's house, but the address doesn't exist, and you're stuck in the road.

### Bugcheck 0x1e
**Meaning:** KMODE_EXCEPTION_NOT_HANDLED; a kernel-mode exception that was not caught.
**Usage:** Often caused by integer division by zero or invalid function pointers.
**Related:** Exception Type, Division By Zero, Function Pointer
**Plain:** KMODE_EXCEPTION_NOT_HANDLED: Windows crashes because code in the core of the system raised an error and nothing caught it.
**Simple:** A waiter drops a tray, nobody is assigned to clean it up, and the restaurant stops serving.

### Bugcheck 0xC4
**Meaning:** DRIVER_VERIFIER_DETECTED_VIOLATION; triggered when Driver Verifier detects a rule violation.
**Usage:** The specific violation is identified in the bugcheck parameters.
**Related:** Rule Violation, Driver Verifier, Specific Violation
**Plain:** DRIVER_VERIFIER_DETECTED_VIOLATION: Windows crashes on purpose because the Driver Verifier checking tool caught a driver breaking a rule. The crash values say which rule.
**Simple:** A referee stops the match the moment a player breaks a rule, and writes down which rule it was.

### Bugcheck 0x133
**Meaning:** DPC_WATCHDOG_VIOLATION; the watchdog detected a DPC that ran too long on a specific processor.
**Usage:** Often caused by excessive interrupt latency or a DPC with infinite loop.
**Related:** Interrupt Latency, DPC Timeout, 0x133
**Plain:** DPC_WATCHDOG_VIOLATION: a watchdog timer saw one piece of urgent queued work run too long on a processor, so Windows crashes.
**Simple:** A lifeguard whistles everyone out when one swimmer stays on the only diving board far too long.

### Bugcheck 0x124
**Meaning:** WHEA_UNCORRECTABLE_ERROR; a hardware error that could not be corrected by the WHEA framework.
**Usage:** Parameter 2 points to the WHEA error record, which names the failing hardware component.
**Related:** Error Type, CPU Number, 0x124
**Plain:** WHEA_UNCORRECTABLE_ERROR: the hardware reported an error that Windows' hardware error framework could not correct, so the system crashes.
**Simple:** A tire bursts, the self-sealing system can't patch it, and the car has to stop.

### Bugcheck 0xF4
**Meaning:** CRITICAL_OBJECT_TERMINATION; a process or thread the system cannot run without has exited or been terminated.
**Usage:** Seen when csrss.exe or wininit.exe is killed, or when a failing disk stops their code from being paged in.
**Related:** System Structure, Driver Write, 0xF4
**Plain:** CRITICAL_OBJECT_TERMINATION: a program or thread (single line of work) that Windows cannot run without has ended or been stopped, so the system crashes.
**Simple:** The pilot leaves the cockpit mid-flight, and the plane can't continue without them.

### Bugcheck 0xA
**Meaning:** IRQL_NOT_LESS_OR_EQUAL; kernel code accessed paged or invalid memory at too high an IRQL.
**Usage:** Parameter 1 is the address referenced and parameter 2 the IRQL at that time.
**Related:** Parameter Semantics, IRQL, 0xA
**Plain:** IRQL_NOT_LESS_OR_EQUAL: code in the core of the system reached for invalid memory, or memory that may be on disk, while running at too high a priority level to wait.
**Simple:** A surgeon mid-operation can't leave the table to fetch a tool from another building, so the operation is called off.

### Bugcheck 0x1A
**Meaning:** MEMORY_MANAGEMENT; the memory manager found corrupted or inconsistent memory structures.
**Usage:** Read the first parameter to see which check failed, then suspect a driver that corrupts memory or faulty RAM.
**Related:** Pool Corruption, Driver Verifier, PTE, 0x50
**Plain:** MEMORY_MANAGEMENT: the part of Windows that manages memory found its own records damaged or contradicting each other, so the system crashes.
**Simple:** A librarian finds the catalog lists one book on two shelves at once, and closes the library to sort it out.

### Bugcheck 0xC2
**Meaning:** BAD_POOL_CALLER; a thread made an invalid pool request, such as freeing memory twice or at the wrong IRQL.
**Usage:** Parameter 1 names the kind of misuse, for example 0x7 for freeing memory that was already freed.
**Related:** Pool Metadata, Overwritten, 0xC2
**Plain:** BAD_POOL_CALLER: code asked for system memory in an invalid way, such as giving back the same memory twice or at the wrong priority level.
**Simple:** You return a library book, then try to return the same book again, and the librarian stops everything.

### Bugcheck 0x24
**Meaning:** NTFS_FILE_SYSTEM; a problem with the NTFS file system driver.
**Usage:** Often related to disk I/O errors or corrupt file system metadata.
**Related:** File System, Disk I/O, 0x24
**Plain:** NTFS_FILE_SYSTEM: Windows crashes because of a problem in the driver for NTFS, Windows' main way of organizing files on a disk.
**Simple:** A filing clerk finds the cabinet's index cards torn and mixed up, and the whole office stops working.

### Bugcheck 0x27
**Meaning:** RDR_FILE_SYSTEM; a problem in the SMB redirector file system.
**Usage:** Often caused by running out of nonpaged pool.
**Related:** File System, Driver Operations, 0x27
**Plain:** RDR_FILE_SYSTEM: Windows crashes because of a problem in the part that opens files stored on other computers over a network.
**Simple:** A courier fetching folders from another office breaks down, and the office waiting for them grinds to a halt.

### Bugcheck 0x3B
**Meaning:** SYSTEM_SERVICE_EXCEPTION; an exception occurred while executing a system service.
**Usage:** Often caused by calling a system service with invalid parameters.
**Related:** System Service, Invalid Parameters, 0x3B
**Plain:** SYSTEM_SERVICE_EXCEPTION: an error happened while the core of Windows was carrying out a service requested by a program, so the system crashes.
**Simple:** A vending machine jams so badly on a bent coin that it shuts off completely.

### Bugcheck 0x13A
**Meaning:** KERNEL_MODE_HEAP_CORRUPTION; corruption in the kernel-mode heap.
**Usage:** Indicates that the heap metadata has been overwritten.
**Related:** Heap Metadata, Overwritten, 0x77
**Plain:** KERNEL_MODE_HEAP_CORRUPTION: Windows crashes because the shared memory area used by its core code has been damaged.
**Simple:** Someone scribbles over a restaurant's seating chart, so nobody knows which tables are free and seating stops.

### Bugcheck 0x116
**Meaning:** VIDEO_TDR_FAILURE; the display driver stopped responding and could not be reset.
**Usage:** Common in GPU driver crashes after timeout detection and recovery (TDR) fails.
**Related:** GPU Driver, TDR, 0xC9
**Plain:** VIDEO_TDR_FAILURE: the display driver (the program that runs the graphics hardware) stopped responding and Windows could not reset it, so the system crashes.
**Simple:** The TV freezes. You turn it off and on, it still won't wake, and movie night is over.

### Bugcheck 0x117
**Meaning:** VIDEO_TDR_TIMEOUT_DETECTED; the display driver did not respond in time.
**Usage:** Windows usually recovers the display driver and writes a live dump instead of crashing.
**Related:** GPU Driver, TDR, Different Timing, 0x116
**Plain:** VIDEO_TDR_TIMEOUT_DETECTED: Windows noticed that the display driver (the program that runs the graphics hardware) did not respond in time.
**Simple:** A waiter takes so long to answer that the manager notices and steps in.

### Bugcheck 0xC
**Meaning:** MAXIMUM_WAIT_OBJECTS_EXCEEDED; more wait objects than the system supports.
**Usage:** Caused by passing more objects to KeWaitForMultipleObjects than its wait blocks allow.
**Related:** Wait Objects, Synchronization, 0x131
**Plain:** MAXIMUM_WAIT_OBJECTS_EXCEEDED: code asked to wait on more things at once than Windows supports, so the system crashes.
**Simple:** A dog walker tries to hold twenty leashes with two hands, and everything tangles.

### Bugcheck 0xEA
**Meaning:** THREAD_STUCK_IN_DEVICE_DRIVER; a device driver is spinning in an endless loop, usually waiting for hardware to become idle.
**Usage:** Most often a display driver waiting for a hung GPU.
**Related:** GPU/Storage, TDR/Watchdog, 0x150
**Plain:** THREAD_STUCK_IN_DEVICE_DRIVER: a device driver keeps looping without end, usually waiting for hardware to finish its work and go idle.
**Simple:** Someone keeps knocking, waiting for an answer, but the person inside fell asleep, so they knock forever.

### Bugcheck 0x4E
**Meaning:** PFN_LIST_CORRUPT; the page frame list has been corrupted.
**Usage:** Often caused by driver writes to page frame database.
**Related:** Page Frame, Database, Driver Write, 0x19E
**Plain:** PFN_LIST_CORRUPT: the list Windows uses to track every page (fixed-size block) of physical memory has been damaged.
**Simple:** The hotel's room list gets scrambled, so staff no longer know which rooms are empty or taken.

### Bugcheck 0xD1 (DRIVER_IRQL_NOT_LESS_OR_EQUAL)
**Meaning:** A Windows stop error raised when a kernel-mode driver accesses pageable or invalid memory while running at DISPATCH_LEVEL or higher IRQL. Common causes are touching paged-out data, freed memory or a bad pointer in a DPC or ISR.
**Usage:** "The dump shows 0xD1 in our DPC; it's reading a buffer from paged pool at dispatch level."
**Related:** IRQL, BSOD (blue screen of death), DPC, paged pool
**Plain:** A Windows crash caused by a hardware driver reading memory it wasn't allowed to touch at that moment.
**Simple:** Like a surgeon reaching for a tool that was put away in another room mid-operation.
