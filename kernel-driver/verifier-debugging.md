### Driver Verifier
**Meaning:** A Windows tool that monitors driver behavior and verifies compliance with kernel-mode rules; can expose bugs.
**Usage:** verifier /standard /driver mydriver.sys enables the standard checks for one driver.
**Related:** Application Verifier, Checked Build, Pool Tracking

### Application Verifier
**Meaning:** A user-mode counterpart to Driver Verifier; monitors Win32 application behavior for API misuse.
**Usage:** Application Verifier catches heap corruption and handle misuse in a user-mode program.
**Related:** Driver Verifier, User-Mode, GDI Leaks

### Checked Build
**Meaning:** A debug build of Windows with extra kernel checks and assertions; Microsoft no longer offers it for current Windows versions.
**Usage:** Checked builds include extra validation; the kernel is slower but catches more bugs.
**Related:** Driver Development, Extra Validation, Kernel Assertions

### KDNET
**Meaning:** A network-based kernel debugging mechanism; allows KD to run over Ethernet instead of a serial cable.
**Usage:** bcdedit /dbgsettings net hostip:<IP> port:50000 sets up the target, and WinDbg connects with the key it prints.
**Related:** Live Kd, Network Debugging, TCP/IP

### Live Kd
**Meaning:** Inspecting the running kernel of the same machine with LiveKD or local kernel debugging; breakpoints are not possible.
**Usage:** Useful for looking at driver state on a machine that must keep running.
**Related:** KDNET, Real-time Debug, Running Kernel

### Pool Tracking
**Meaning:** A Driver Verifier option that tracks every pool allocation of a driver and stops the system if any are still allocated when the driver unloads.
**Usage:** Pool tracking shows that the driver leaks memory as soon as it unloads.
**Related:** Driver Verifier, Memory Leak, Bugcheck 0xC4

### DMA Verification
**Meaning:** A Driver Verifier option that checks how a driver uses the DMA APIs, for example unmapped buffers and leaked adapter channels.
**Usage:** It catches a driver that frees a common buffer while a transfer is still mapped.
**Related:** DMA, Device Access, Unauthorized Memory

### Driver Verifier Violations
**Meaning:** Rule violations detected by Driver Verifier, each reported with a bug check code and parameters.
**Usage:** Each violation has a bugcheck code and parameters that identify the rule that was broken.
**Related:** Bugcheck Code, Specific Violation, Forced Reboot

### IRQL Violation
**Meaning:** A Driver Verifier violation that occurs when a driver accesses memory at an incorrect IRQL.
**Usage:** Commonly detected when a driver accesses paged pool at DISPATCH_LEVEL.
**Related:** DISPATCH_LEVEL, Paged Pool, Incorrect IRQL

### Pool Corruption Violation
**Meaning:** A Driver Verifier violation that detects buffer overflows or underflows in pool allocations.
**Usage:** Special pool and pool tracking work together to detect these violations.
**Related:** Special Pool, Buffer Overflow, Underflow

### Watchdog Violation
**Meaning:** Not a Driver Verifier check: the kernel's DPC watchdog stops the system when a DPC runs too long.
**Usage:** DPC_WATCHDOG_VIOLATION is the resulting bugcheck code.
**Related:** DPC, Interrupt Latency, Bugcheck Code

### Driver Signature Enforcement
**Meaning:** The Windows code integrity rule that 64-bit Windows loads only properly signed kernel drivers; it is not part of Driver Verifier.
**Usage:** An unsigned driver fails to load with an error in the event log, not with a bug check.
**Related:** Signed Driver, Unsigned Driver, Blocklist

### Delay Fuzzing
**Meaning:** A Driver Verifier option that inserts random delays into thread scheduling to expose race conditions.
**Usage:** Delay fuzzing can reveal bugs that only appear with unlucky timing.
**Related:** Race Condition, Timing, Bug Exposure

### Pool Tag Violation
**Meaning:** An error where a driver allocates pool with an invalid tag or frees it with a different tag than it was allocated with.
**Usage:** The driver freed the block with the wrong tag, and the system stopped with BAD_POOL_CALLER (0xC2).
**Related:** Pool Tag, ExAllocatePoolWithTag, Tag Checking

### Double Free Detection
**Meaning:** A Driver Verifier check that detects when the same pool allocation is freed twice.
**Usage:** Results in a bugcheck or pool corruption detection.
**Related:** Pool Corruption, Double Free, Bugcheck

### Buffer Overflow Detection
**Meaning:** A Driver Verifier check that detects writes past the end of an allocated buffer.
**Usage:** Special pool catches pool overruns; stack overruns are caught by the /GS compiler checks instead.
**Related:** Stack Overflow, Pool Overflow, Write Past End

### Use-After-Free Detection
**Meaning:** A Driver Verifier check that detects code continuing to use a pointer after memory has been freed.
**Usage:** Commonly caught when special pool is enabled.
**Related:** Special Pool, Use-After-Free, Freed Memory

### Lock Violation
**Meaning:** A Driver Verifier violation that detects improper lock acquisition or release.
**Usage:** Includes spinning at an inappropriate IRQL or releasing a lock not owned.
**Related:** Spinlock, IRQL, Lock Ownership

### Resource Leak Detection
**Meaning:** A Driver Verifier check that detects kernel resources (handles, events, mutexes) that are not freed.
**Usage:** Resource leaks can lead to exhaustion and system instability.
**Related:** Handles, Exhaustion, System Stability

### Synchronization Violation
**Meaning:** A Driver Verifier check that detects improper synchronization patterns.
**Usage:** Includes deadlock detection and incorrect lock ordering.
**Related:** Deadlock, Lock Ordering, Synchronization

### Verifier Stop Code
**Meaning:** The bugcheck code generated when Driver Verifier detects a violation; varies by violation type.
**Usage:** Most violations report bug check 0xC4 with parameter 1 naming the rule; I/O verification uses 0xC9.
**Related:** Bugcheck Code, Stop Code, Violation Type

### Verifier Settings
**Meaning:** The Driver Verifier options enabled for which drivers, chosen as the standard settings or a custom set.
**Usage:** Use verifier /query to see current settings; verifier /standard enables common checks.
**Related:** /query, /standard, Custom Configuration

### Verifier Flags
**Meaning:** Bitmask flags that enable specific Driver Verifier checks; can be combined for comprehensive testing.
**Usage:** verifier /flags 0x1 /driver mydriver.sys turns on only special pool.
**Related:** Bitmask, iaStall, iaPoolCorruption, iaIRQL

### Kernel Debugging Session
**Meaning:** A debugging session using WinDbg or KD; essential for analyzing Driver Verifier violations.
**Usage:** Capture the bugcheck, then run !analyze -v and !verifier to see the violation details.
**Related:** WinDbg, !verifier, Bugcheck Analysis

### Symbol Resolution
**Meaning:** The process of mapping addresses to function names during a debugging session; requires symbol files.
**Usage:** Without symbols, the stack trace will show raw addresses and offsets.
**Related:** Symbol Files, Stack Trace, Address Mapping

### Bugcheck Context
**Meaning:** The state of the system at the time of the bugcheck; includes registers, IRQL, and stack trace.
**Usage:** Essential for understanding the circumstances of the Driver Verifier violation.
**Related:** Registers, IRQL, Stack Trace

### Post-Mortem Analysis
**Meaning:** The analysis of a crash dump after the system has rebooted; used to determine the cause of the violation.
**Usage:** Capture the complete kernel dump and analyze with WinDbg.
**Related:** Crash Dump, WinDbg, Root Cause

### Driver Verifier Manager
**Meaning:** The UI component that allows enabling/disabling Driver Verifier without using the command line.
**Usage:** Verifier.exe provides a graphical interface for common verifier tasks.
**Related:** GUI, Verifier.exe, Common Tasks

### Verifier Extensions
**Meaning:** WinDbg extensions that provide additional information about Driver Verifier violations.
**Usage:** !verifier shows the Driver Verifier settings and statistics, and !analyze -v explains the violation.
**Related:** !verifier, Violation Details, Suggested Fix
