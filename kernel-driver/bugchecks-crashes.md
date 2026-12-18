### IRQL_NOT_LESS_OR_EQUAL
**Meaning:** Bug check 0xA: kernel code accessed paged or invalid memory at DISPATCH_LEVEL or above.
**Usage:** Often caused by a driver touching paged pool while holding a spinlock.
**Related:** PAGE_FAULT_IN_NONPAGED_AREA, Driver Verifier, Spinlock

### PAGE_FAULT_IN_NONPAGED_AREA
**Meaning:** Bug check 0x50: kernel code referenced invalid system memory, such as a freed or never-mapped address.
**Usage:** Often caused by a driver using freed memory or a corrupted pointer.
**Related:** IRQL_NOT_LESS_OR_EQUAL, KMODE_EXCEPTION_NOT_HANDLED, System Crash

### KMODE_EXCEPTION_NOT_HANDLED
**Meaning:** A bugcheck that occurs when a kernel-mode routine raises an exception that is not handled.
**Usage:** Often caused by an access violation, a breakpoint left in released code, or a division by zero.
**Related:** SYSTEM_SERVICE_EXCEPTION, Access Violation, 0x11f

### SYSTEM_SERVICE_EXCEPTION
**Meaning:** Bug check 0x3B: an exception happened while the kernel was handling a system call from user mode.
**Usage:** Often caused by a driver that trusts a bad pointer passed in from user mode.
**Related:** KMODE_EXCEPTION_NOT_HANDLED, Invalid Function Pointer, 0x3b

### DRIVER_VERIFIER_DETECTED_VIOLATION
**Meaning:** A bugcheck triggered by Driver Verifier when it detects a driver violation; includes many sub-violations.
**Usage:** Verifier detects violations like improper freed pool, incorrect IRQL, and resource leaks.
**Related:** Bugcheck Code 0x100, Pool Tracking, Resource Leak

### DPC_WATCHDOG_VIOLATION
**Meaning:** Bug check 0x133: a single DPC ran too long, or a processor stayed at DISPATCH_LEVEL or above for too long in total.
**Usage:** Often caused by DPCs that run too long or excessive interrupt latency.
**Related:** Bugcheck Code 0x133, Interrupt Latency, DPC Timeout

### WHEA (Windows Hardware Error Architecture)
**Meaning:** A framework for reporting hardware errors; WHEA errors appear as corrected or uncorrected errors in the event log.
**Usage:** WHEA errors can cause system shutdowns or appear in the reliability monitor.
**Related:** Hardware Error, Corrected Error, Uncorrected Error, 0x124

### Bugcheck Code
**Meaning:** The numeric code that identifies a specific bugcheck; e.g., 0x0000000A for IRQL_NOT_LESS_OR_EQUAL.
**Usage:** The debugger displays the bugcheck code when the system crashes; e.g., KMODE_EXCEPTION_NOT_HANDLED has code 0x1E.
**Related:** Numeric Code, Crash Identification, Analysis Start

### Bugcheck Parameters
**Meaning:** The set of up to four parameters that accompany a bugcheck code; provide context for the failure.
**Usage:** For IRQL_NOT_LESS_OR_EQUAL: 1 = address referenced, 2 = IRQL, 3 = read, write or execute, 4 = address of the instruction.
**Related:** Parameter Set, Context, Failure Details

### Kernel Dump
**Meaning:** A copy of kernel memory saved at the time of a crash; can be analyzed in WinDbg to determine the cause.
**Usage:** A small memory dump (256 KB on 64-bit) or a kernel memory dump is chosen under Startup and Recovery.
**Related:** Crash Analysis, WinDbg, Symbol Files

### Mini Dump
**Meaning:** A small dump with the bugcheck code, parameters, the faulting thread's stack and the list of loaded drivers.
**Usage:** Small dumps are written to %SystemRoot%\Minidump; the dump type is set under the CrashControl registry key.
**Related:** Small Dump, Quick Analysis, CrashControl

### Full Kernel Dump
**Meaning:** A dump of all kernel-mode memory at the time of the crash; a complete memory dump also includes user-mode memory.
**Usage:** Full dumps are larger but provide the most information for crash analysis.
**Related:** Complete Dump, Driver Images, Comprehensive Analysis

### Live Kernel Debugging
**Meaning:** Debugging a running kernel using WinDbg or KD; allows real-time inspection of registers and memory.
**Usage:** kd -kl or LiveKD inspect the running machine itself; KDNET debugs a second machine over the network.
**Related:** Real-time Debug, KDNET, WinDbg

### WinDbg
**Meaning:** The primary debugger for kernel-mode crash analysis; can read dump files and live kernels.
**Usage:** WinDbg extensions like !analyze -v provide detailed bugcheck analysis.
**Related:** Kernel Debugger, !analyze -v, Crash Analysis

### Symbol Files
**Meaning:** PDB and SYM files that map addresses to function names and line numbers; essential for crash analysis.
**Usage:** Symbols must match the exact build of the driver; use .sympath to set the symbol path.
**Related:** PDB, SYM, .sympath, Symbol Resolution

### Symbol Path
**Meaning:** The search path WinDbg uses to locate symbol files.
**Usage:** .sympath srv*C:\Symbols*https://msdl.microsoft.com/download/symbols uses the Microsoft symbol server with a local cache.
**Related:** Symbol Files, Debugging, Address Resolution

### !analyze -v
**Meaning:** A WinDbg extension command that provides verbose analysis of the last bugcheck; includes cause, parameters, and suggestions.
**Usage:** The output includes the bugcheck code, probable cause, and recommendation for further investigation.
**Related:** Bugcheck Analysis, Stack Trace, Probable Cause

### Bugcheck Analysis
**Meaning:** The process of examining a kernel dump to determine the root cause of the crash.
**Usage:** Start with !analyze -v, then check the stack trace for the offending driver.
**Related:** !analyze -v, Stack Trace, Driver Identification

### Stack Trace
**Meaning:** The ordered list of function calls leading up to the bugcheck; shows the call chain at the time of the crash.
**Usage:** The stack trace identifies the driver and function that triggered the bugcheck.
**Related:** Call Chain, Driver Frame, Function Identification

### Driver Frame
**Meaning:** A frame in the stack trace belonging to a driver; indicates the driver code that was executing.
**Usage:** The driver frame shows the routine and offset where the bugcheck originated.
**Related:** Stack Trace, Routine Offset, Code Position

### Context Record
**Meaning:** A structure saved during exception handling; contains the processor register state at the time of the exception.
**Usage:** The context record is used by !analyze -v to determine the CPU state.
**Related:** Exception Handling, Register State, CPU Context

### Exception Code
**Meaning:** The numeric code that identifies the exception; e.g., 0xC0000005 for access violation.
**Usage:** Exception codes are displayed in the bugcheck parameters and stack trace.
**Related:** Bugcheck Parameters, Access Violation, 0xC0000005

### Exception Record
**Meaning:** A kernel structure that describes the exception; includes exception code, address, and flags.
**Usage:** The .exr command shows an exception record in WinDbg.
**Related:** Trap Frame, Exception Code, Kernel Structure

### Trap Frame
**Meaning:** A structure that saves the processor state (registers, IRQL, etc.) at the time of a trap or exception.
**Usage:** The trap frame is saved by the kernel when an exception occurs; used by debuggers.
**Related:** Exception Handling, Processor State, Debugger

### Bugcheck 0x19
**Meaning:** BAD_POOL_HEADER; a pool header is corrupt.
**Usage:** Often caused by a driver writing past the end of its pool allocation.
**Related:** Parameter 1, Memory Address, Illegal Access

### Bugcheck 0x50
**Meaning:** PAGE_FAULT_IN_NONPAGED_AREA; kernel code referenced invalid system memory.
**Usage:** Parameter 1 typically indicates the memory address that caused the fault.
**Related:** Parameter 1, Memory Address, Faulting Address

### Bugcheck 0x1e
**Meaning:** KMODE_EXCEPTION_NOT_HANDLED; a kernel-mode exception that was not caught.
**Usage:** Often caused by integer division by zero or invalid function pointers.
**Related:** Exception Type, Division By Zero, Function Pointer

### Bugcheck 0xC4
**Meaning:** DRIVER_VERIFIER_DETECTED_VIOLATION; triggered when Driver Verifier detects a rule violation.
**Usage:** The specific violation is identified in the bugcheck parameters.
**Related:** Rule Violation, Driver Verifier, Specific Violation

### Bugcheck 0x133
**Meaning:** DPC_WATCHDOG_VIOLATION; the watchdog detected a DPC that ran too long on a specific processor.
**Usage:** Often caused by excessive interrupt latency or a DPC with infinite loop.
**Related:** Interrupt Latency, DPC Timeout, 0x133

### Bugcheck 0x124
**Meaning:** WHEA_UNCORRECTABLE_ERROR; a hardware error that could not be corrected by the WHEA framework.
**Usage:** Parameter 2 points to the WHEA error record, which names the failing hardware component.
**Related:** Error Type, CPU Number, 0x124

### Bugcheck 0xF4
**Meaning:** CRITICAL_OBJECT_TERMINATION; a process or thread the system cannot run without has exited or been terminated.
**Usage:** Seen when csrss.exe or wininit.exe is killed, or when a failing disk stops their code from being paged in.
**Related:** System Structure, Driver Write, 0xF4

### Bugcheck 0xA
**Meaning:** IRQL_NOT_LESS_OR_EQUAL; kernel code accessed paged or invalid memory at too high an IRQL.
**Usage:** Parameter 1 is the address referenced and parameter 2 the IRQL at that time.
**Related:** Parameter Semantics, IRQL, 0xA

### Bugcheck 0x1A
**Meaning:** MEMORY_MANAGEMENT; the memory manager found corrupted or inconsistent memory structures.
**Usage:** Read the first parameter to see which check failed, then suspect a driver that corrupts memory or faulty RAM.
**Related:** Pool Corruption, Driver Verifier, PTE, 0x50

### Bugcheck 0xC2
**Meaning:** BAD_POOL_CALLER; a thread made an invalid pool request, such as freeing memory twice or at the wrong IRQL.
**Usage:** Parameter 1 names the kind of misuse, for example 0x7 for freeing memory that was already freed.
**Related:** Pool Metadata, Overwritten, 0xC2

### Bugcheck 0x24
**Meaning:** NTFS_FILE_SYSTEM; a problem with the NTFS file system driver.
**Usage:** Often related to disk I/O errors or corrupt file system metadata.
**Related:** File System, Disk I/O, 0x24

### Bugcheck 0x27
**Meaning:** RDR_FILE_SYSTEM; a problem in the SMB redirector file system.
**Usage:** Often caused by running out of nonpaged pool.
**Related:** File System, Driver Operations, 0x27

### Bugcheck 0x3B
**Meaning:** SYSTEM_SERVICE_EXCEPTION; an exception occurred while executing a system service.
**Usage:** Often caused by calling a system service with invalid parameters.
**Related:** System Service, Invalid Parameters, 0x3B

### Bugcheck 0x13A
**Meaning:** KERNEL_MODE_HEAP_CORRUPTION; corruption in the kernel-mode heap.
**Usage:** Indicates that the heap metadata has been overwritten.
**Related:** Heap Metadata, Overwritten, 0x77

### Bugcheck 0x116
**Meaning:** VIDEO_TDR_FAILURE; the display driver stopped responding and could not be reset.
**Usage:** Common in GPU driver crashes after timeout detection and recovery (TDR) fails.
**Related:** GPU Driver, TDR, 0xC9

### Bugcheck 0x117
**Meaning:** VIDEO_TDR_TIMEOUT_DETECTED; the display driver did not respond in time.
**Usage:** Windows usually recovers the display driver and writes a live dump instead of crashing.
**Related:** GPU Driver, TDR, Different Timing, 0x116

### Bugcheck 0xC
**Meaning:** MAXIMUM_WAIT_OBJECTS_EXCEEDED; more wait objects than the system supports.
**Usage:** Caused by passing more objects to KeWaitForMultipleObjects than its wait blocks allow.
**Related:** Wait Objects, Synchronization, 0x131

### Bugcheck 0xEA
**Meaning:** THREAD_STUCK_IN_DEVICE_DRIVER; a device driver is spinning in an endless loop, usually waiting for hardware to become idle.
**Usage:** Most often a display driver waiting for a hung GPU.
**Related:** GPU/Storage, TDR/Watchdog, 0x150

### Bugcheck 0x4E
**Meaning:** PFN_LIST_CORRUPT; the page frame list has been corrupted.
**Usage:** Often caused by driver writes to page frame database.
**Related:** Page Frame, Database, Driver Write, 0x19E
