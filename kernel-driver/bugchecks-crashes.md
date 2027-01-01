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

### WinDbg core triage commands (!process, !thread, lm, k)
**Meaning:** Basic WinDbg commands used in crash and hang triage: k shows the current thread's call stack, lm lists loaded modules (lmv adds version and timestamp details), !process inspects processes and their threads, and !thread shows a thread's state, IRP list and stack.
**Usage:** "After !analyze -v, run lmvm on the suspect driver to get its timestamp, then !thread to see what it was waiting on."
**Related:** WinDbg, !analyze -v (WinDbg), crash dump (dump file), call stack
**Plain:** A handful of basic commands in Microsoft's debugger for looking inside a crashed Windows system: what was running, which drivers were loaded and the steps leading up.
**Simple:** A detective's first questions at a scene: who was here, what were they doing, and what happened just before.

### active memory dump (automatic memory dump)
**Meaning:** Windows crash dump settings: an automatic memory dump records kernel memory like a kernel dump while letting Windows size the page file automatically; an active memory dump captures physical memory in use, excluding free pages and, on hosts, most guest VM memory.
**Usage:** "Set the server to an active memory dump; a full dump of 512 GB is impractical, but we need user-mode pages too."
**Related:** crash dump (dump file), minidump, page file, WinDbg
**Plain:** Two Windows settings for what gets saved when the system crashes: one saves the core system memory, the other saves all memory actually in use.
**Simple:** After a car accident, saving the dashcam plus the engine log, rather than every second of footage ever recorded.

### Bugcheck 0x101 (CLOCK_WATCHDOG_TIMEOUT)
**Meaning:** A Windows stop error raised when a secondary processor fails to respond to an expected clock interrupt within the allotted time, meaning that CPU is hung. Causes include firmware or hardware faults, overclocking and drivers spinning with interrupts disabled.
**Usage:** "It's a 0x101 on the hypervisor host; check which processor stopped responding and update the BIOS microcode."
**Related:** Bugcheck 0x124, interrupt, deadlock, crash dump (dump file)
**Plain:** A Windows blue-screen crash that happens when one of the computer's processors freezes and stops answering the system's regular check-ins.
**Simple:** A relay team member who stops responding to the walkie-talkie check, so the coach halts the race.

### Bugcheck 0x139 (KERNEL_SECURITY_CHECK_FAILURE)
**Meaning:** A Windows stop error raised when the kernel detects corruption of a critical data structure, often via a failed security check such as a corrupted list entry or stack buffer overrun. It is typically caused by a driver writing out of bounds.
**Usage:** "The 0x139 parameter says a LIST_ENTRY was corrupted; turn on Driver Verifier special pool to catch the culprit."
**Related:** Driver Verifier, buffer overflow, memory corruption, crash dump (dump file)
**Plain:** A Windows blue-screen crash triggered when the core of the system notices that important internal data has been damaged, usually by a faulty driver.
**Simple:** A bank vault alarm going off because a seal on an important ledger is broken.

### Bugcheck 0x7B (INACCESSIBLE_BOOT_DEVICE)
**Meaning:** A Windows stop error during startup meaning the system lost access to the boot volume, commonly due to a missing or wrong storage controller driver, changed disk controller mode, or a corrupted file system or boot configuration.
**Usage:** "Switching the controller from AHCI to RAID in firmware gave us a 0x7B on the next boot."
**Related:** boot process, storage driver, UEFI (Unified Extensible Firmware Interface), boot loader
**Plain:** A Windows blue-screen crash at startup that means the system can't reach the disk it starts from, often because of a missing disk driver.
**Simple:** Arriving home to find your key no longer fits the front door lock.

### Bugcheck 0x7E (SYSTEM_THREAD_EXCEPTION_NOT_HANDLED)
**Meaning:** A Windows stop error raised when a kernel system thread causes an exception, such as an access violation, that no handler catches. The parameters give the exception code and faulting address, which usually point to the responsible driver.
**Usage:** "The 0x7E faults inside the storage filter driver; load the dump and set the context with .cxr from parameter 4."
**Related:** exception handling, access violation, WinDbg, crash dump (dump file)
**Plain:** A Windows blue-screen crash that happens when a core background task hits an error that nothing was prepared to handle.
**Simple:** A factory machine jams and no one on shift knows how to clear it, so the whole line stops.

### Bugcheck 0x7F (UNEXPECTED_KERNEL_MODE_TRAP)
**Meaning:** A Windows stop error raised when the CPU generates a trap the kernel cannot handle, most often a double fault caused by kernel stack overflow, or a divide-by-zero or hardware fault in kernel mode. The first parameter identifies the trap type.
**Usage:** "First parameter 8 on the 0x7F means double fault; check for a kernel stack overflow from deep filter recursion."
**Related:** double fault, kernel stack overflow, Exception model (faults and system calls), crash dump (dump file)
**Plain:** A Windows blue-screen crash that happens when the processor reports a serious error the system's core cannot recover from, often running out of working space.
**Simple:** A fire alarm going off while the fire crew is already busy with another fire they can't leave.

### Bugcheck 0x9F (DRIVER_POWER_STATE_FAILURE)
**Meaning:** A Windows stop error raised when a driver handles a power transition inconsistently or holds a power IRP too long, such as during sleep, hibernate or device power-down. The dump identifies the blocked IRP and the device stack holding it.
**Usage:** "The laptop bluescreens with 0x9F on sleep; !irp on parameter 4 shows the Wi-Fi driver never completed the power IRP."
**Related:** Power IRP, IRP (I/O Request Packet), power management, crash dump (dump file)
**Plain:** A Windows blue-screen crash that happens when a driver doesn't finish its part in time while the computer goes to sleep, wakes or turns a device off.
**Simple:** Everyone leaves the office for the night, but one person never hands back the keys, so the building can't be locked.

### Bugcheck 0xEF (CRITICAL_PROCESS_DIED)
**Meaning:** A Windows stop error raised when a process the system marks as critical, such as csrss.exe, wininit.exe or smss.exe, terminates unexpectedly. Windows cannot continue without it, so it halts deliberately.
**Usage:** "The 0xEF shows csrss exited; check whether security software or disk corruption killed it."
**Related:** process, crash dump (dump file), system service, WinDbg
**Plain:** A Windows blue-screen crash that happens when one of the essential background programs Windows needs to run suddenly stops.
**Simple:** If the pilot leaves the cockpit mid-flight, the plane's autopilot ends the flight.

### Bugcheck 0xFC / 0xBE (ATTEMPTED_EXECUTE_OF_NOEXECUTE_MEMORY, ATTEMPTED_WRITE_TO_READONLY_MEMORY)
**Meaning:** Windows stop errors raised when kernel code tries to execute memory marked non-executable (0xFC) or write to read-only memory (0xBE). They usually indicate a corrupted pointer, a buggy driver, or code patching blocked by memory protections.
**Usage:** "It's a 0xBE in our driver; we're writing into a read-only section after the image loaded."
**Related:** DEP (Data Execution Prevention, NX bit), memory protection, page table, crash dump (dump file)
**Plain:** Windows blue-screen crashes caused by system code trying to run data that isn't allowed to run, or changing memory that is locked against changes.
**Simple:** Trying to write on a museum display case's glass, or following a shopping list as if it were driving directions.

### crash utility (crash tool, Linux vmcore analysis)
**Meaning:** An interactive tool for analysing Linux kernel crash dumps (vmcore files from kdump) or live systems, using the kernel's debug symbols. Commands like bt, log, ps and kmem show backtraces, the kernel log, tasks and memory state at crash time.
**Usage:** "Open the vmcore with crash and run bt to see which task panicked and the kernel log just before."
**Related:** kdump, kernel panic, crash dump (dump file), debug symbols
**Plain:** A Linux tool for looking inside the saved memory from a crashed system to find out what went wrong.
**Simple:** An accident investigator reading the black box flight recorder after a crash.

### double fault
**Meaning:** A CPU exception raised when a second exception occurs while the processor is trying to deliver a first one, for example when a kernel stack overflow prevents pushing the exception frame. On Windows it usually surfaces as bugcheck 0x7F with parameter 8.
**Usage:** "It's a double fault: the stack overflowed, so the page fault handler itself faulted."
**Related:** Bugcheck 0x7F (UNEXPECTED_KERNEL_MODE_TRAP), kernel stack overflow, Exception model (faults and system calls), triple fault
**Plain:** An error that happens while the processor is already trying to handle another error. It usually means the system must stop.
**Simple:** Tripping while running to pick yourself up from an earlier fall.

### crash dump (memory dump, .dmp)
**Meaning:** A file in which Windows saves kernel memory and processor state at the moment of a bugcheck. A debugger such as WinDbg opens it later to show the stop code, the call stack and the loaded drivers, so the crash can be studied away from the broken machine.
**Usage:** "Send me the dump file, not a photo of the blue screen, so I can see which call stack led there."
**Related:** minidump folder (C:\Windows\Minidump), WinDbg, bugcheck, symbols
**Plain:** When Windows crashes, it saves a snapshot of what was in memory. Experts open that file afterwards to find out what went wrong.
**Simple:** Like the flight recorder of a plane: after the crash, investigators read what was happening in the last moment.

### minidump folder (C:\Windows\Minidump)
**Meaning:** The default place where Windows writes small memory dumps, one file per crash with the date in its name. Each holds the stop code, its parameters, the crashing stack and the driver list, but very little of the rest of memory.
**Usage:** "Zip up whatever is in the Minidump folder and attach it to the bug report."
**Related:** crash dump (memory dump, .dmp), bugcheck, WinDbg
**Plain:** A folder where Windows keeps a short report for each time the whole computer crashed. The files are small and easy to send to someone.
**Simple:** A drawer with one short accident note per crash. You see what broke, but not everything that was in the room.

### probably caused by (module guess)
**Meaning:** The line in WinDbg's automatic crash analysis that names the driver or module the debugger suspects, based mostly on the crashing call stack. It is a heuristic: a driver that damaged memory earlier may not appear at all, and the named one may only be the victim.
**Usage:** "It says probably caused by the Windows kernel, which almost certainly means someone else corrupted memory."
**Related:** !analyze -v, call stack, pool corruption, Driver Verifier
**Plain:** The crash analysis tool guesses which piece of software is to blame. The guess is a starting point, not proof.
**Simple:** The person standing next to a broken vase gets blamed first, even if someone else bumped the table a minute earlier.

### TDR (Timeout Detection and Recovery)
**Meaning:** A Windows mechanism that notices when the GPU has not finished or yielded work within a time limit, then resets the graphics driver and card. Programs using the GPU get a device-removed or device-lost error, while the rest of the system keeps running.
**Usage:** "That compute shader runs so long that TDR kicks in, so split the dispatch into smaller chunks."
**Related:** Bugcheck 0x116, WDDM, display driver, LiveKernelEvent
**Plain:** Windows watches the graphics card. If it stops answering for too long, Windows restarts just that part, and the screen may flicker or go black briefly.
**Simple:** A referee who sees a player lying still too long stops play, gets them up and restarts, without cancelling the whole match.

### LiveKernelEvent
**Meaning:** A kind of entry in Windows Error Reporting for a serious kernel or device problem that the system survived, without a blue screen. The event code says what kind of fault occurred, and a live dump is often saved. Graphics hangs that were recovered are a common example.
**Usage:** "Reliability Monitor shows a LiveKernelEvent at the exact time the screen went black."
**Related:** TDR (Timeout Detection and Recovery), Windows Error Reporting, crash dump
**Plain:** A note Windows writes when something deep inside went badly wrong but the computer managed to keep running.
**Simple:** Like a car's warning being stored in its memory: you kept driving, but the mechanic can still read that something failed.

### Bugcheck 0x10D (WDF_VIOLATION)
**Meaning:** A stop raised by the Windows Driver Frameworks when it detects that a framework-based driver broke its rules, such as using a handle of the wrong type or completing a request twice. The first parameter tells which kind of violation it was.
**Usage:** "The 0x10D parameters point to a request that we completed and then touched again."
**Related:** KMDF, Driver Verifier, IRP, bugcheck
**Plain:** A blue screen saying that a driver used Microsoft's building kit for drivers in a forbidden way.
**Simple:** A referee blows the whistle the moment a player breaks a rule of the game, before anything worse happens.

### Bugcheck 0xC5 (DRIVER_CORRUPTED_EXPOOL)
**Meaning:** A stop raised when code touches invalid memory at DISPATCH_LEVEL or above because the pool, the kernel's heap, has been damaged. The driver on the stack is often innocent, since some other code overwrote pool structures earlier. Driver Verifier's special pool helps catch the culprit.
**Usage:** "A 0xC5 means the pool is already trashed, so turn on special pool and reproduce it."
**Related:** pool corruption, special pool, IRQL, Driver Verifier
**Plain:** The shared store of kernel memory got scribbled on, and Windows noticed at a moment when it could not recover.
**Simple:** You find a page torn in a shared binder. Whoever reads it now discovers the damage, though somebody earlier did it.

### Bugcheck 0xC9 (DRIVER_VERIFIER_IOMANAGER_VIOLATION)
**Meaning:** A stop raised when Driver Verifier's I/O checks catch a driver handling I/O request packets wrongly, such as completing an IRP while its cancel routine is still set or with a pending status. The parameters identify the broken rule.
**Usage:** "With I/O verification on we hit 0xC9, we complete the IRP without clearing its cancel routine first."
**Related:** Driver Verifier, IRP, IoCompleteRequest
**Plain:** A testing tool built into Windows caught a driver mishandling the slips that describe read and write jobs, and stopped the computer on purpose.
**Simple:** A driving examiner ends the test as soon as you make a dangerous mistake, even though nobody got hurt yet.

### Bugcheck 0xCE (DRIVER_UNLOADED_WITHOUT_CANCELLING_PENDING_OPERATIONS)
**Meaning:** A stop that happens when code of an already unloaded driver is about to run, because a timer, DPC, work item or thread was still pending at unload. The unload routine has to cancel or wait for all of them first.
**Usage:** "We got 0xCE right after disabling the device, so one of our timers is still armed when unload returns."
**Related:** driver unload routine, draining (flush_work, KeFlushQueuedDpcs), DPC, work item
**Plain:** A driver was removed while it still had a task scheduled. When the task came due, its instructions were gone.
**Simple:** You move out but leave an alarm clock that rings someone to come to your flat, and the flat no longer exists.

### Bugcheck 0xFE (BUGCODE_USB_DRIVER)
**Meaning:** A stop raised by the Windows USB driver stack after a serious internal error in it. It can be caused by a faulty client driver, a misbehaving device or a problem with the host controller. The parameters describe which failure was detected.
**Usage:** "Every time we unplug the dongle mid-transfer we get 0xFE, so look at how we cancel our URBs."
**Related:** USB host controller (xHCI), URB, USB device driver
**Plain:** A blue screen saying something went badly wrong in the software that runs the computer's USB ports.
**Simple:** The switchboard that connects all the plugged-in gadgets breaks down, and the whole building has to restart.

### Bugcheck 0x154 (UNEXPECTED_STORE_EXCEPTION)
**Meaning:** A stop raised when the Windows store component, which manages compressed memory, hits an exception it does not expect. The code alone does not name the culprit, so check the disk, the RAM and storage drivers, and compare several dumps.
**Usage:** "Before you debug our filter, check the SSD health, because 0x154 can simply be bad storage."
**Related:** page file, storage stack, memtest (RAM test)
**Plain:** Windows could not correctly get back data it had tucked away to save memory. The disk or memory hardware may be at fault.
**Simple:** You open a vacuum-packed bag you stored away and find the contents damaged, so you suspect the shelf or the bag.

### Bugcheck 0x109 (CRITICAL_STRUCTURE_CORRUPTION)
**Meaning:** A stop raised when Kernel Patch Protection finds that protected kernel code or data, such as system tables or the kernel image, has been changed. Causes include drivers that patch the kernel, rootkits and memory faults. The crash can come long after the change.
**Usage:** "A 0x109 usually means somebody is patching the kernel, so check for old hooking drivers."
**Related:** PatchGuard (Kernel Patch Protection), rootkit, memtest (RAM test)
**Plain:** Windows regularly checks that its most important parts are untouched. If something changed them, it shuts down on purpose.
**Simple:** A night guard finds a broken seal on the control cabinet and shuts the plant, even if the tampering happened hours ago.

### Bugcheck 0x3D (INTERRUPT_EXCEPTION_NOT_HANDLED)
**Meaning:** A stop that indicates an exception occurred while an interrupt was being handled and nothing dealt with it. The suspects are the interrupt service routine of a driver, the hardware behind it and damaged memory. The call stack usually shows which handler was running.
**Usage:** "The 0x3D stack ends inside our ISR, so we probably touched the device extension before it was set up."
**Related:** interrupt service routine, IRQL, call stack
**Plain:** Something failed while the computer was dealing with an urgent signal from hardware, and there was no safe way to continue.
**Simple:** A firefighter's truck breaks down on the way to an alarm and no backup exists, so everything comes to a halt.

### green screen of death (GSOD)
**Meaning:** The green version of the Windows crash screen shown by Windows Insider preview builds in place of the blue or black one on regular builds. The stop codes and dump files work the same way, and the color tells testers and developers that the crash happened on a preview build.
**Usage:** "That screenshot is a green screen, so the tester is on an Insider build."
**Related:** blue screen of death, bugcheck, Windows Insider build
**Plain:** The crash screen of early test versions of Windows. It means the same as the normal crash screen, only the color differs.
**Simple:** Like a trainee wearing a differently colored vest: same job, but you can see at a glance it's not the regular one.

### boot loop (crash on boot)
**Meaning:** A state where the machine crashes during startup, reboots and crashes again. A boot-start driver is a typical cause, since it loads before you can log in to remove it. Recovery goes through Safe Mode, WinRE or an offline edit of the installation.
**Usage:** "The new driver bluescreens during boot, and now the test machine is stuck in a loop."
**Related:** Safe Mode, Windows Recovery Environment (WinRE), boot-start driver, driver rollback
**Plain:** The computer keeps restarting and never gets as far as the desktop, because something breaks on every start.
**Simple:** A door that slams shut each time you step in, so you never reach the switch inside that would fix it.

### Safe Mode
**Meaning:** A Windows startup option that loads only a minimal set of drivers and services. A faulty third-party driver is usually left out, so the system can come up far enough for you to uninstall it, disable it or roll it back.
**Usage:** "Boot into Safe Mode, delete our service entry and reboot normally."
**Related:** boot loop (crash on boot), Windows Recovery Environment (WinRE), driver rollback
**Plain:** A stripped-down way of starting Windows with only the basics, used to remove whatever is causing trouble.
**Simple:** Starting a car with every extra gadget unplugged, to see whether one of the gadgets was draining it.

### Windows Recovery Environment (WinRE)
**Meaning:** A small Windows system stored beside the main installation that starts when Windows cannot boot. From it you can open startup settings or a command prompt, uninstall updates, and rename or disable a broken driver on the offline installation.
**Usage:** "Safe Mode crashes too, so go into WinRE and rename the driver file from the command prompt."
**Related:** Safe Mode, boot loop (crash on boot), BCD (Boot Configuration Data, bcdedit)
**Plain:** A separate emergency toolkit that starts when Windows itself will not, so you can repair it.
**Simple:** The spare tire and jack in the trunk: kept apart from the wheels, ready for when you cannot drive.

### crash telemetry (Windows Error Reporting)
**Meaning:** Crash reports sent from many machines to Microsoft and grouped by failure signature. Hardware and driver vendors can view reports for their own signed drivers in Partner Center, which shows which failures happen most often in the field and on which versions.
**Usage:** "Field reports show one bucket spiking since the last release, and our test lab never hit it."
**Related:** crash dump, minidump folder (C:\Windows\Minidump), driver regression
**Plain:** Computers that crash can report what happened, so the makers of a driver learn which problems real users have.
**Simple:** A car maker collecting repair reports from many garages and noticing that one part keeps failing.

### faulting address
**Meaning:** The memory address the CPU was trying to read, write or execute when the kernel crashed. Its value is a strong clue: near zero suggests a null pointer with a field offset, and a recognizable fill pattern suggests freed or uninitialized memory.
**Usage:** "The faulting address is 0x18, so we read a field through a null structure pointer."
**Related:** null pointer dereference (kernel NULL pointer), page fault, RIP and RSP in an oops
**Plain:** The exact spot in memory that the program tried to use when things went wrong. It hints at what kind of mistake happened.
**Simple:** A returned letter with the bad street number on it: number zero tells you nobody ever filled in the address.

### call trace (Linux oops backtrace)
**Meaning:** The list of kernel functions printed with an oops or warning, showing how execution reached the failure, most recent first. Entries marked with a question mark are unreliable leftovers found on the stack. Scripts such as decode_stacktrace.sh turn offsets into source lines.
**Usage:** "Paste the whole call trace, and run it through decode_stacktrace.sh so we get line numbers."
**Related:** kernel oops, RIP and RSP in an oops, kernel log (dmesg, kernel ring buffer)
**Plain:** A printed trail of which parts of the system called which, right up to the point where it failed.
**Simple:** Retracing your steps to find lost keys: front door, before that the car, before that the shop.

### BUG: unable to handle page fault
**Meaning:** The line x86 Linux prints when kernel code accesses an address with no valid mapping or with forbidden permissions and no recovery exists. It is followed by the address, the type of access, registers and a call trace, and the current task is usually killed.
**Usage:** "dmesg says unable to handle page fault for address, and RIP is in our read handler."
**Related:** kernel oops, faulting address, page fault, call trace (Linux oops backtrace)
**Plain:** The core of Linux tried to use a piece of memory that does not exist or is off limits, and it reports the mistake.
**Simple:** A courier is sent to a room number the building does not have, files an incident report and gives up that delivery.

### RIP and RSP in an oops
**Meaning:** The x86-64 instruction pointer and stack pointer printed in a kernel oops. RIP shows which function and offset was executing when the fault hit, and RSP shows where the kernel stack was, which helps spot stack overflow or a wild jump.
**Usage:** "RIP is zero, so we called through a function pointer nobody ever set."
**Related:** call trace (Linux oops backtrace), faulting address, stack overflow (kernel stack overflow)
**Plain:** Two notes in a crash report: which instruction was running, and where the processor kept its working notes at that moment.
**Simple:** A bookmark showing the sentence you were reading, and a finger on top of your pile of sticky notes.

### list_add corruption (list_del corruption)
**Meaning:** A message from the kernel's linked list debugging, printed when the neighbors of an entry no longer point back correctly. It usually means the same entry was added or removed twice, memory was freed while still listed, or a lock is missing.
**Usage:** "list_del corruption on the pending queue, and the completion path removes entries without holding the lock."
**Related:** use-after-free, double free, race condition (driver race), linked list
**Plain:** The kernel keeps items chained together. This message says the chain is broken, because something handled a link wrongly.
**Simple:** In a conga line, the person ahead of you no longer agrees that you are behind them, so someone cut in wrongly.

### panic_on_oops
**Meaning:** A Linux kernel setting, also a sysctl, that makes any oops escalate to a panic instead of only killing the offending task. It stops a possibly damaged system from continuing and lets kdump capture the state close to the fault.
**Usage:** "Set panic_on_oops on the test rigs so we get a vmcore from the first failure, not the tenth."
**Related:** kernel oops, kernel panic, kdump
**Plain:** A switch that tells Linux to stop completely at the first serious internal error instead of limping on.
**Simple:** A factory rule: at the first strange noise the whole line stops, so nothing more gets damaged and the evidence stays fresh.

### freeze without dump (hard hang)
**Meaning:** A failure where the machine stops responding but writes no dump or log, for example when CPUs spin with interrupts disabled or the bus or hardware locks up. Hardware watchdogs, a non-maskable interrupt or a kernel debugger are needed to get information out.
**Usage:** "It's a hard hang with nothing in the log, so enable the NMI watchdog and hook up a serial console."
**Related:** NMI (non-maskable interrupt), watchdog driver (/dev/watchdog), deadlock, kernel debugger
**Plain:** The computer just freezes and leaves no report. You need special tools that can still reach it from outside.
**Simple:** Someone faints without a word. To learn anything you need a monitor that was already attached, not their own account.

### corrected vs uncorrected hardware error
**Meaning:** Hardware reports errors in two broad classes. A corrected error was repaired by the hardware, for example by ECC, and is only logged. An uncorrected one lost data or state, so the kernel must recover the affected part, kill a process or stop the system.
**Usage:** "One corrected error is noise, but a steady stream from the same DIMM means replace it."
**Related:** ECC memory, machine check exception, WHEA, PCIe AER
**Plain:** Some hardware mistakes are fixed automatically and just noted down. Others cannot be fixed and damage something.
**Simple:** A typo autocorrect fixes on the fly, compared with a coffee spill that makes half the page unreadable.

### memtest (RAM test)
**Meaning:** A program that writes patterns across memory and reads them back to find faulty cells, ideally run from boot so almost all RAM can be tested. Driver developers use it to rule out bad hardware when crashes look random. A pass lowers the suspicion but proves nothing.
**Usage:** "The crashes are all in different modules, so run memtest overnight before we chase ghosts."
**Related:** pool corruption, corrected vs uncorrected hardware error, ECC memory
**Plain:** A test that checks whether the computer's working memory stores things correctly, so software is not blamed for broken hardware.
**Simple:** Before accusing your friend of changing your notes, you check whether your pen has simply been skipping letters.
