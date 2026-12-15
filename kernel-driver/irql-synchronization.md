### IRQL (Interrupt Request Level)
**Meaning:** A priority level that determines interrupt handling capability and synchronization scope.
**Usage:** Raising IRQL to DISPATCH_LEVEL disables level-sensitive interrupts.
**Related:** Spinlock, DISPATCH_LEVEL, IRQL Lowering

### PASSIVE_LEVEL
**Meaning:** The lowest IRQL; code at this level can be preempted and may page fault.
**Usage:** Most driver initialization runs at PASSIVE_LEVEL.
**Related:** APC_LEVEL, DISPATCH_LEVEL, Page Fault

### APC_LEVEL
**Meaning:** Asynchronous Procedure Call level; code at this level runs in the context of a thread.
**Usage:** Deferred Procedure Calls at APC_LEVEL execute when the thread reaches a wait state.
**Related:** DISPATCH_LEVEL, Work Item, Thread Context

### DISPATCH_LEVEL
**Meaning:** An IRQL at which code cannot page fault and kernel APCs are disabled.
**Usage:** Spinlocks are typically acquired at DISPATCH_LEVEL.
**Related:** Spinlock, HIGH_LEVEL, IRQL Raising

### DEVICE_LEVEL
**Meaning:** Device-specific IRQL; often equal to the device's interrupt vector level.
**Usage:** The driver raises IRQL to the device's level to synchronize access to device registers.
**Related:** Interrupt Handler, Device Register Access, Chipset

### HIGH_LEVEL
**Meaning:** The highest IRQL; typically reserved for hardware interrupt handling.
**Usage:** At HIGH_LEVEL, no kernel code other than the interrupt handler should run.
**Related:** DISPATCH_LEVEL, Hard IRQ, ISR

### Spinlock
**Meaning:** A synchronization primitive that busy-waits until the lock is available; IRQL must be raised.
**Usage:** The driver acquires the spinlock at DISPATCH_LEVEL and releases at its original IRQL.
**Related:** DISPATCH_LEVEL, IRQL Raising, Lock Ordering

### Mutex (Mutual Exclusion Object)
**Meaning:** A synchronization object that allows only one thread to own it at a time; can be waited on.
**Usage:** The driver creates a mutex to serialize access to the device registry state.
**Related:** Executive Resource, Priority Inversion, Wait Queue

### Executive Resource
**Meaning:** A kernel synchronization object that provides shared/exclusive access; can be recursive.
**Usage:** The executive resource allows multiple readers or a single writer.
**Related:** Mutex, Lock Ordering, Shared/Exclusive

### Rundown Protection
**Meaning:** A mechanism that ensures a caller cannot access an object after it has been torn down.
**Usage:** The driver uses ExRundownProtectionAcquire to prevent use-after-free.
**Related:** Use-After-Free, Reference Count, RCU

### DPC (Deferred Procedure Call)
**Meaning:** A deferred function that runs at DISPATCH_LEVEL; used for deferred processing.
**Usage:** The network driver queues a DPC to process received packets after the interrupt handler.
**Related:** Interrupt Handler, Bottom Half, Soft IRQ

### Work Item
**Meaning:** A kernel work item that runs in the system worker thread context at PASSIVE_LEVEL.
**Usage:** The driver queues a work item to update device statistics after processing an interrupt.
**Related:** Worker Thread, PASSIVE_LEVEL, System Power

### APC (Asynchronous Procedure Call)
**Meaning:** A function that executes in the context of a specific thread; can run at PASSIVE_LEVEL or APC_LEVEL.
**Usage:** The driver queues an APC to the thread that opened the handle.
**Related:** Thread Context, Kernel Timer, DPC

### Timer Object
**Meaning:** A kernel timer that DPCs and worker threads can use to schedule periodic execution.
**Usage:** The timer object fires at DISPATCH_LEVEL if the due time has passed.
**Related:** DPC, Kernel Timer, Due Time

### Soft IRQ
**Meaning:** A software interrupt that is deferred from the hardware handler; runs at a lower IRQL.
**Usage:** The system schedules a soft IRQ to process protocol layers after the MAC layer interrupt.
**Related:** Hard IRQ, Bottom Half, Tasklet

### Hard IRQ
**Meaning:** The physical interrupt line driven by hardware; handler runs at the device's interrupt level.
**Usage:** The hard IRQ handler typically acquires a spinlock and queues a DPC.
**Related:** ISR, Device Interrupt, CPU Affinity

### IRQL Raising
**Meaning:** The act of raising the current IRQL; often paired with lowering it in a finally block.
**Usage:** KeRaiseIrql(DISPATCH_LEVEL, &oldIrql) followed by KeLowerIrql in the cleanup.
**Related:** IRQL Lowering, KeRaiseIrql, KeLowerIrql

### IRQL Lowering
**Meaning:** The act of restoring the IRQL to its previous value; must match the raising call.
**Usage:** The finally block always calls KeLowerIrql(oldIrql) to restore the previous level.
**Related:** IRQL Raising, KeLowerIrql, Finally Block

### Synchronization Primitive
**Meaning:** A general category including spinlocks, mutexes, events, and resources.
**Usage:** Choosing the right synchronization primitive depends on the IRQL context.
**Related:** Spinlock, Mutex, Executive Resource

### Critical Section
**Meaning:** A code region that must be executed atomically; often protected by a spinlock at DISPATCH_LEVEL.
**Usage:** The InterlockedEnterCriticalSection ensures only one thread executes the section.
**Related:** Spinlock, Interlocked, Thread Safety

### Lock-Free
**Meaning:** A programming pattern that avoids locks by using atomic operations; can reduce IRQL pressure.
**Usage:** The ring buffer uses lock-free indexing with interlocked compare-exchange.
**Related:** Atomic Operation, Compare-Exchange, Ring Buffer

### Deadlock
**Meaning:** A situation where two or more threads each hold a resource and wait for another.
**Usage:** Acquiring two mutexes in different orders across threads can lead to deadlock.
**Related:** Lock Ordering, Priority Inversion, Circular Wait

### Lock Ordering
**Meaning:** A discipline where locks are always acquired in a consistent order to prevent deadlock.
**Usage:** The driver always acquires the device mutex before the registry mutex.
**Related:** Deadlock, Lock Dependency, Consistent Order

### Priority Inversion
**Meaning:** A situation where a lower-priority thread holds a lock needed by a higher-priority thread.
**Usage:** The kernel uses priority inheritance to mitigate mutex priority inversion.
**Related:** Mutex, Thread Priority, Inheritance

### Spinlock Duration
**Meaning:** The maximum time a spinlock should be held; holding too long can starve other CPUs.
**Usage:** The driver releases the spinlock immediately after updating the ring buffer head.
**Related:** DISPATCH_LEVEL, CPU Starvation, Contention

### SMP (Symmetric Multi-Processing)
**Meaning:** A system configuration where multiple processors share the same running kernel.
**Usage:** Spinlock behavior differs between uniprocessor and SMP configurations.
**Related:** Interprocessor IPI, CPU Affinity, Multi-Core

### CPU Affinity
**Meaning:** The practice of binding a thread or interrupt to a specific CPU core.
**Usage:** The driver sets CPU affinity to keep DPC processing on the same core.
**Related:** SMP, Interprocessor IPI, Processor Binding

### Interprocessor IPI
**Meaning:** Inter-Processor Interrupt; sends an interrupt to another CPU core from the current core.
**Usage:** The sender IPIs the other core to flush its TLB.
**Related:** TLB Shootdown, Multi-Core, Cache Coherency

### Cache Coherency
**Meaning:** The property that ensures all CPUs see a consistent view of memory.
**Usage:** SMP systems rely on hardware cache coherency protocols.
**Related:** MESI, Snooping, DMA Coherency

### Memory Barrier
**Meaning:** A compiler and CPU directive that prevents reordering of memory operations; often paired with spinlocks.
**Usage:** The write barrier ensures the data is visible before the lock is released.
**Related:** Write Combine, Cache Coherency, CPU Reordering

### Write Combine
**Meaning:** A memory type that allows writes to be combined for better performance; used for framebuffer access.
**Usage:** The driver sets the memory type to write-combine for the video RAM.
**Related:** MTRR, Framebuffer, Graphics Driver

### MTRR (Memory Type Range Registers)
**Meaning:** x86 control registers that specify the memory type for address ranges.
**Usage:** MTRR settings affect write combining and cacheability for DMA buffers.
**Related:** Memory Type, Write Combine, DMA

### Page Table Isolation
**Meaning:** A technique to isolate user-mode page tables from the kernel; reduces side-channel risks.
**Usage:** PTI is enabled by default on systems with HVCI.
**Related:** HVCI, Spectre, Kernel Address Space

### Retpoline
**Meaning:** A compiler-generated indirect branch target that mitigates speculative execution side effects.
**Usage:** Retpoline is used to protect against bounds-check bypass spectre variants.
**Related:** Speculative Execution, Spectre, Indirect Branch

### L1TF (L1 Terminal Fault)
**Meaning:** A speculative execution vulnerability that allows reading another VM's memory.
**Usage:** L1TF mitigations require changes to page table structures.
**Related:** Page Table, Speculative Execution, VM Escape

### Speculative Store Bypass
**Meaning:** A speculative execution vulnerability that can bypass stores to cause data leakage.
**Usage:** The kernel inserts speculation barriers to protect sensitive data.
**Related:** Speculative Execution, Store Forwarding, Microarchitectural

### Per-CPU Variable
**Meaning:** A variable that has a separate instance per CPU core; reduces cache line contention.
**Usage:** The per-CPU refcount eliminates the need for spinlocks in the common case.
**Related:** SMP, Cache Line, Atomic Operation

### RCU (Read-Copy-Update)
**Meaning:** A synchronization pattern that allows readers to proceed without locks; writers copy data before replacing it.
**Usage:** The RCU read lock/disable pair protects the device list traversal.
**Related:** Read Lock, Writer, Grace Period

### Synchronization Debugging
**Meaning:** Techniques for detecting lock violations, deadlocks, and IRQL bugs; often uses _VERIFIER_ENABLED flags.
**Usage:** Driver Verifier tracks illegal lock acquisition across IRQL changes.
**Related:** Driver Verifier, Lock Analysis, Bugcheck

### Cache Aliasing
**Meaning:** A situation where multiple virtual addresses map to the same physical cache line; can cause coherence issues.
**Usage:** Cache aliasing is relevant for SMP systems and DMA operations.
**Related:** Virtual Address, Physical Cache, Coherency

### L1 Data Cache
**Meaning:** The level 1 data cache on a CPU core; affects performance of spinlock operations.
**Usage:** Cache line size of 64 bytes is typical for x86_64 spinlocks.
**Related:** Cache Coherency, MESI, Spinlock Performance

### Per-CPU Lock
**Meaning:** A spinlock that has a separate instance per CPU; reduces contention on SMP systems.
**Usage:** This per-CPU lock eliminates the need for global spinlocks in the hot path.
**Related:** SMP, Spinlock, Contention Reduction

### Lock Dependency
**Meaning:** A compile-time checked dependency between lock acquisitions; prevents reverse lock ordering.
**Usage:** The lockdep annotation tracks lock dependencies during kernel development.
**Related:** Lockdep, Lock Ordering, Reverse Order

### Soft Lockup
**Meaning:** A CPU stuck for too long in interrupt context; detected by the watchdog.
**Usage:** Soft lockups often occur when a DPC runs too long at DISPATCH_LEVEL.
**Related:** Watchdog Timer, DPC, CPU Stuck

### Hard Lockup
**Meaning:** A CPU stuck for too long; detected by the boot CPU watchdog.
**Usage:** Hard lockups can be caused by infinite loops in the interrupt handler.
**Related:** Soft Lockup, Boot CPU, Watchdog Timer

### Watchdog Timer
**Meaning:** A timer that detects when the system or a CPU is unresponsive.
**Usage:** The kernel watchdog triggers a system reset if a CPU is stuck.
**Related:** Soft Lockup, Hard Lockup, System Reset

### Lock Statistics
**Meaning:** Runtime statistics collected by the kernel about lock usage and contention.
**Usage:** Lock statistics help developers identify lock contention and optimization opportunities.
**Related:** Contention, Performance, Lock Analysis