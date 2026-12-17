### Driver Verifier
**Meaning:** A Windows tool that monitors driver behavior and verifies compliance with kernel-mode rules; can expose bugs.
**Usage:** Enable Driver Verifier with verifier /standard to detect illegal pool access and IRQL violations.
**Related:** Application Verifier, Checked Build, Pool Tracking

### Application Verifier
**Meaning:** A user-mode counterpart to Driver Verifier; monitors Win32 application behavior for API misuse.
**Usage:** Application Verifier can detect GDI leaks and handle misuse in graphics drivers.
**Related:** Driver Verifier, User-Mode, GDI Leaks

### Checked Build
**Meaning:** A Windows build flag that enables additional kernel checks and assertions; used for driver development.
**Usage:** Checked builds include extra validation; the kernel is slower but catches more bugs.
**Related:** Driver Development, Extra Validation, Kernel Assertions

### KDNET
**Meaning:** A network-based kernel debugging mechanism; allows KD to run over Ethernet instead of a serial cable.
**Usage:** KDNET -k <IP> allows remote kernel debugging over TCP/IP.
**Related:** Live Kd, Network Debugging, TCP/IP

### Live Kd
**Meaning:** Live kernel debugging session; allows real-time inspection of a running kernel.
**Usage:** Useful for observing driver behavior and capturing bugchecks as they happen.
**Related:** KDNET, Real-time Debug, Running Kernel

### Pool Tracking
**Meaning:** A Driver Verifier option that tracks every pool allocation of a driver and stops the system if any are still allocated when the driver unloads.
**Usage:** Pool tracking shows that the driver leaks memory as soon as it unloads.
**Related:** Driver Verifier, Memory Leak, Bugcheck 0xC4

### DMA Verification
**Meaning:** A Driver Verifier extension that validates DMA operations; ensures devices do not access unauthorized memory.
**Usage:** DMA verification can detect devices that write beyond their allocated buffers.
**Related:** DMA, Device Access, Unauthorized Memory

### Driver Verifier Violations
**Meaning:** Specific rule violations detected by Driver Verifier; include DPC watchdog, pool tracking, and forced irreproducible crashes.
**Usage:** Each violation has a bugcheck code and parameters that identify the rule that was broken.
**Related:** Bugcheck Code, Specific Violation, Forced Reboot

### Forced Reboot
**Meaning:** A Driver Verifier action that intentionally causes a bugcheck to expose a hidden bug.
**Usage:** Forced reboots can expose race conditions and timing-dependent bugs.
**Related:** Bugcheck, Race Condition, Timing-Dependent

### IRQL Violation
**Meaning:** A Driver Verifier violation that occurs when a driver accesses memory at an incorrect IRQL.
**Usage:** Commonly detected when a driver accesses paged pool at DISPATCH_LEVEL.
**Related:** DISPATCH_LEVEL, Paged Pool, Incorrect IRQL

### Pool Corruption Violation
**Meaning:** A Driver Verifier violation that detects buffer overflows or underflows in pool allocations.
**Usage:** Special pool and pool tracking work together to detect these violations.
**Related:** Special Pool, Buffer Overflow, Underflow

### Watchdog Violation
**Meaning:** A Driver Verifier violation that detects DPCs that run too long or interrupt latency that is too high.
**Usage:** DPC_WATCHDOG_VIOLATION is the resulting bugcheck code.
**Related:** DPC, Interrupt Latency, Bugcheck Code

### Driver Signature Enforcement
**Meaning:** A verifier check that ensures only signed drivers are loaded; can detect unsigned or tampered drivers.
**Usage:** Violations result in a bugcheck or driver unload.
**Related:** Signed Driver, Unsigned Driver, Blocklist

### Forced Delay
**Meaning:** A Driver Verifier action that introduces artificial delays to expose race conditions.
**Usage:** Forced delay can reveal bugs that only manifest under specific timing conditions.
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
**Usage:** Can detect both stack and pool buffer overflows.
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
**Usage:** Each violation type has a associated stop code; e.g., 0xC4 for pool tagging violations.
**Related:** Bugcheck Code, Stop Code, Violation Type

### Verifier Settings
**Meaning:** The configuration options for Driver Verifier; can be standard, custom, or minimum.
**Usage:** Use verifier /query to see current settings; verifier /standard enables common checks.
**Related:** /query, /standard, Custom Configuration

### Verifier Timeout
**Meaning:** The maximum time a verifier check can run before it is considered hung; triggers a bugcheck.
**Usage:** Timeouts can help expose deadlocks and infinite loops.
**Related:** Deadlock, Infinite Loop, Bugcheck Trigger

### Verifier Flags
**Meaning:** Bitmask flags that enable specific Driver Verifier checks; can be combined for comprehensive testing.
**Usage:** Common flags include iaStall, iaPoolCorruption, and iaIRQL.
**Related:** Bitmask, iaStall, iaPoolCorruption, iaIRQL

### Kernel Debugging Session
**Meaning:** A debugging session using WinDbg, KD, or KDS; essential for analyzing Driver Verifier violations.
**Usage:** Capture the bugcheck, then use !verifier 0x<code> to see the violation details.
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
**Usage:** !verifier 0x<code> displays the violation details and suggested fix.
**Related:** !verifier, Violation Details, Suggested Fix
