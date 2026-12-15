### IRQL_NOT_LESS_OR_EQUAL
**Meaning:** A bugcheck that occurs when a driver attempts to access memory at an IRQL that does not have permission to access it.
**Usage:** The most common bugcheck; often caused by accessing paged pool at DISPATCH_LEVEL.
**Related:** PAGE_FAULT_IN_NONPAGED_AREA, Driver Verifier, Spinlock

### PAGE_FAULT_IN_NONPAGED_AREA
**Meaning:** A bugcheck that occurs when the system attempts to page fault while the current IRQL prevents paging.
**Usage:** Commonly caused by dereferencing a null pointer or accessing paged pool at wrong IRQL.
**Related:** IRQL_NOT_LESS_OR_EQUAL, KMODE_EXCEPTION_NOT_HANDLED, System Crash

### KMODE_EXCEPTION_NOT_HANDLED
**Meaning:** A bugcheck that occurs when a kernel-mode routine raises an exception that is not handled.
**Usage:** Often caused by a driver throwing C++ exceptions or dividing by zero.
**Related:** SYSTEM_SERVICE_EXCEPTION, Access Violation, 0x11f

### SYSTEM_SERVICE_EXCEPTION
**Meaning:** A bugcheck that occurs when a system service exception is not handled; includes driver calls to unsafe APIs.
**Usage:** Usually caused by calling an incorrect function pointer or accessing invalid memory.
**Related:** KMODE_EXCEPTION_NOT_HANDLED, Invalid Function Pointer, 0x3b

### DRIVER_VERIFIER_DETECTED_VIOLATION
**Meaning:** A bugcheck triggered by Driver Verifier when it detects a driver violation; includes many sub-violations.
**Usage:** Verifier detects violations like improper freed pool, incorrect IRQL, and resource leaks.
**Related:** Bugcheck Code 0x100, Pool Tracking, Resource Leak

### DPC_WATCHDOG_VIOLATION
**Meaning:** A bugcheck that occurs when the watchdog timer detects that a DPC for a specific processor has been queued for too long.
**Usage:** Often caused by DPCs that run too long or excessive interrupt latency.
**Related:** Bugcheck Code 0x133, Interrupt Latency, DPC Timeout

### WHEA (Windows Hardware Error Architecture)
**Meaning:** A framework for reporting hardware errors; WHEA errors appear as corrected or uncorrected errors in the event log.
**Usage:** WHEA errors can cause system shutdowns or appear in the reliability monitor.
**Related:** Hardware Error, Corrected Error, Uncorrected Error, 0x124

### Bugcheck Code
**Meaning:** The numeric code that identifies a specific bugcheck; e.g., 0x00000044 for IRQL_NOT_LESS_OR_EQUAL.
**Usage:** The debugger displays the bugcheck code when the system crashes; e.g., KMODE_EXCEPTION_NOT_HANDLED has code 0x11f.
**Related:** Numeric Code, Crash Identification, Analysis Start

### Bugcheck Parameters
**Meaning:** The set of up to four parameters that accompany a bugcheck code; provide context for the failure.
**Usage:** IRQL_NOT_LESS_OR_EQUAL has parameters: 1=address, 2=IRQL, 3=referenced, 4=previous IRQL.
**Related:** Parameter Set, Context, Failure Details

### Kernel Dump
**Meaning:** A copy of kernel memory saved at the time of a crash; can be analyzed in WinDbg to determine the cause.
**Usage:** Small memory dump (256 KB) or full kernel dump can be configured in the boot parameters.
**Related:** Crash Analysis, WinDbg, Symbol Files

### Mini Dump
**Meaning:** A small kernel dump file that contains the bugcheck code, parameters, and stack trace; useful for quick analysis.
**Usage:** Mini dump files are the default; configured via the CrashControl registry key.
**Related:** Small Dump, Quick Analysis, CrashControl

### Full Kernel Dump
**Meaning:** A complete copy of kernel memory at the time of the crash; includes all loaded driver images and data.
**Usage:** Full dumps are larger but provide the most information for crash analysis.
**Related:** Complete Dump, Driver Images, Comprehensive Analysis

### Live Kernel Debugging
**Meaning:** Debugging a running kernel using WinDbg or KD; allows real-time inspection of registers and memory.
**Usage:** Livekd -k allows debugging a local kernel; KDNET enables network debugging.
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
**Meaning:** The search path WinDbg uses to locate symbol files; often set to .sympath srve*sym*\\*path*.
**Usage:** Microsoft symbol server: .sympath srv*symhttp://msdl.microsoft.com/download/symbols.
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
**Usage:** The exception record is part of the trap frame saved during the bugcheck.
**Related:** Trap Frame, Exception Code, Kernel Structure

### Trap Frame
**Meaning:** A structure that saves the processor state (registers, IRQL, etc.) at the time of a trap or exception.
**Usage:** The trap frame is saved by the kernel when an exception occurs; used by debuggers.
**Related:** Exception Handling, Processor State, Debugger

### Bugcheck 0x19
**Meaning:** IRQL_NOT_LESS_OR_EQUAL; the most frequently seen bugcheck; often caused by driver memory errors.
**Usage:** Parameter 1 is the memory address that was accessed illegally.
**Related:** Parameter 1, Memory Address, Illegal Access

### Bugcheck 0x50
**Meaning:** PAGE_FAULT_IN_NONPAGED_AREA; indicates a memory access at an inappropriate IRQL or bad driver code.
**Usage:** Parameter 1 typically indicates the memory address that caused the fault.
**Related:** Parameter 1, Memory Address, Faulting Address

### Bugcheck 0x1e
**Meaning:** KMODE_EXCEPTION_NOT_HANDLED; a kernel-mode exception that was not caught.
**Usage:** Often caused by integer division by zero or invalid function pointers.
**Related:** Exception Type, Division By Zero, Function Pointer

### Bugcheck 0x100
**Meaning:** DRIVER_VERIFIER_DETECTED_VIOLATION; triggered when Driver Verifier detects a rule violation.
**Usage:** The specific violation is identified in the bugcheck parameters.
**Related:** Rule Violation, Driver Verifier, Specific Violation

### Bugcheck 0x133
**Meaning:** DPC_WATCHDOG_VIOLATION; the watchdog detected a DPC that ran too long on a specific processor.
**Usage:** Often caused by excessive interrupt latency or a DPC with infinite loop.
**Related:** Interrupt Latency, DPC Timeout, 0x133

### Bugcheck 0x124
**Meaning:** WHEA_UNCORRECTABLE_ERROR; a hardware error that could not be corrected by the WHEA framework.
**Usage:** Parameter 1 indicates the error type; parameter 2 indicates the CPU number.
**Related:** Error Type, CPU Number, 0x124

### Bugcheck 0xF4
**Meaning:** CRITICAL_STRUCTURE_CORRUPTION; structural corruption in a critical system component.
**Usage:** Often caused by driver writes to system structures.
**Related:** System Structure, Driver Write, 0xF4

### Bugcheck 0xA
**Meaning:** IRQL_LESS_OR_EQUAL; similar to 0x19 but with different parameter semantics.
**Usage:** Less common; often related to driver IRQL manipulation.
**Related:** Parameter Semantics, IRQL, 0xA

### Bugcheck 0xD
**Meaning:** INSTRUCTOR_MODE_EXCEPTION_NOT_HANDLED; a kernel-mode instruction exception not handled.
**Usage:** Related to illegal instructions or corrupt code sections.
**Related:** Illegal Instruction, Code Corruption, 0xD

### Bugcheck 0x1A
**Meaning:** KERNEL_MODE_EXCEPTION_NOT_HANDLED; a general exception in kernel mode.
**Usage:** Similar to 0x1e but with different parameter layout.
**Related:** Exception Type, 0x1e, Different Layout

### Bugcheck 0x12
**Meaning:** BAD_POOL_CALLER; a driver called ExAllocatePool with an incorrect pool type or tag.
**Usage:** Often caused by mixing paged and nonpaged pool allocations.
**Related:** Pool Allocation, Pool Type, Mixing Error

### Bugcheck 0xC2
**Meaning:** BAD_POOL_CALLER with parameter indicating pool corruption.
**Usage:** Indicates that the pool heap metadata has been overwritten.
**Related:** Pool Metadata, Overwritten, 0xC2

### Bugcheck 0xE
**Meaning:** DEVICE_QUEUE_NOT_LOCKED; a driver attempted to access a device queue without holding the required lock.
**Usage:** Often caused by missing a spinlock acquisition before queue operations.
**Related:** Spinlock, Device Queue, Lock Missing

### Bugcheck 0x1F
**Meaning:** MULTI_PROCESSOR_SETTINGS_CHANGED; processor settings changed unexpectedly.
**Usage:** Rare; often related to BIOS or ACPI updates.
**Related:** BIOS, ACPI, 0x1F

### Bugcheck 0x24
**Meaning:** NTFS_FILE_SYSTEM; a problem with the NTFS file system driver.
**Usage:** Often related to disk I/O errors or corrupt file system metadata.
**Related:** File System, Disk I/O, 0x24

### Bugcheck 0x27
**Meaning:** INTERNAL_FILE_SYSTEM_ERROR; a general file system error.
**Usage:** Related to file system driver operations.
**Related:** File System, Driver Operations, 0x27

### Bugcheck 0x3B
**Meaning:** SYSTEM_SERVICE_EXCEPTION; an exception occurred while executing a system service.
**Usage:** Often caused by calling a system service with invalid parameters.
**Related:** System Service, Invalid Parameters, 0x3B

### Bugcheck 0x77
**Meaning:** KERNEL_MODE_HEAP_CORRUPTION; corruption in the kernel-mode heap.
**Usage:** Indicates that the heap metadata has been overwritten.
**Related:** Heap Metadata, Overwritten, 0x77

### Bugcheck 0xC9
**Meaning:** VIDEO_TDR_ERROR; a timeout occurred while waiting for the display driver to respond.
**Usage:** Common in GPU driver crashes; TDR resets the display driver.
**Related:** GPU Driver, TDR, 0xC9

### Bugcheck 0x116
**Meaning:** VIDEO_TDR_TIMEOUT_DETECTED; the display driver took too long to reset.
**Usage:** Similar to 0xC9 but with different timing parameters.
**Related:** GPU Driver, TDR, Different Timing, 0x116

### Bugcheck 0x127
**Meaning:** SECURITY_SYSTEM_ERROR; a security-related system error.
**Usage:** Related to LSASS or security subsystem operations.
**Related:** LSASS, Security Subsystem, 0x127

### Bugcheck 0x131
**Meaning:** MAXIMUM_WAIT_OBJECTS_EXCEEDED; more wait objects than the system supports.
**Usage:** Often caused by waiting on too many synchronization objects simultaneously.
**Related:** Wait Objects, Synchronization, 0x131

### Bugcheck 0x150
**Meaning:** THREAD_STUCK_IN_DEVICE_DRIVER; a device driver took too long to complete an operation.
**Usage:** Common in GPU and storage drivers; the TDR or watchdog triggers this.
**Related:** GPU/Storage, TDR/Watchdog, 0x150

### Bugcheck 0x19E
**Meaning:** PFN_LIST_CORRUPT; the page frame list has been corrupted.
**Usage:** Often caused by driver writes to page frame database.
**Related:** Page Frame, Database, Driver Write, 0x19E

### Bugcheck 0x1A
**Meaning:** KERNEL_MODE_EXCEPTION_NOT_HANDLED; an exception in kernel mode that was not handled.
**Usage:** Similar to 0x1e with different parameter layout.
**Related:** Exception Type, 0x1e, Different Layout, 0x1A

### Bugcheck 0x1E
**Meaning:** KMODE_EXCEPTION_NOT_HANDLED; a kernel-mode exception not handled.
**Usage:** Often caused by dividing by zero or invalid function pointers in kernel mode.
**Related:** Division By Zero, Function Pointer, 0x1E