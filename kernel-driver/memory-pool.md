### Paged Pool
**Meaning:** Pool memory that can be paged out to disk; it may only be touched below DISPATCH_LEVEL.
**Usage:** The driver keeps its configuration data in paged pool because it only reads it at PASSIVE_LEVEL.
**Related:** NonPaged Pool, Lookaside List, MDL

### NonPaged Pool
**Meaning:** Pool memory that must remain in physical memory at all times; accessible at any IRQL.
**Usage:** Critical data structures like the driver's device extension are allocated from nonpaged pool.
**Related:** Paged Pool, Pool Tag, Executive Resource

### Pool Tag
**Meaning:** A four-character ASCII code that identifies the creator of a pool allocation; useful for debugging.
**Usage:** The driver tags allocations with 'MyDr' to track memory ownership.
**Related:** Pool Corruption, Special Pool, ExAllocatePoolWithTag

### MDL (Memory Descriptor List)
**Meaning:** A data structure that lists the physical pages behind a virtual memory buffer; used for scatter-gather I/O and DMA.
**Usage:** The driver allocates an MDL for the user buffer and locks its pages with MmProbeAndLockPages.
**Related:** User Buffer, I/O Operations, Mapped User Buffer

### Pool Allocation
**Meaning:** The act of requesting memory from the kernel pool; can be paged or nonpaged depending on the type.
**Usage:** ExAllocatePool2 allocates zeroed memory from the pool given in its flags; ExAllocatePoolWithTag is deprecated.
**Related:** Pool Type, Pool Tag, ExFreePoolWithTag

### Pool Quota
**Meaning:** The pool memory charged to a process when a driver allocates on its behalf, for example with ExAllocatePoolWithQuotaTag.
**Usage:** A process that exceeds its quota gets an error instead of draining pool for everyone.
**Related:** Pool Type, NonPaged Pool, System Stability

### Pool Tracker
**Meaning:** The kernel's per-tag counters of pool allocations, shown by PoolMon and the !poolused debugger command.
**Usage:** PoolMon shows which tag keeps growing, which points to the leaking driver.
**Related:** Pool Tag Violation, Memory Leak, Kernel Debugging

### Double Free
**Meaning:** A bug where the same pool allocation is freed twice; detected by special pool and pool tracking.
**Usage:** The system stops with BAD_POOL_CALLER (0xC2) when it detects a double free.
**Related:** Pool Tag Violation, Pool Tracking, Kernel Panic

### Buffer Overflow
**Meaning:** Writing past the end of an allocated buffer; commonly overflows a stack or heap allocation.
**Usage:** Buffer overflows into pool metadata can corrupt the heap and cause crashes.
**Related:** Pool Overflow, Pool Underflow, Memory Leak

### Pool Tagging Best Practices
**Meaning:** Guidelines for choosing unique, descriptive pool tags; avoid reuse across modules.
**Usage:** Use the driver name abbreviation as the tag; e.g., 'NETL' for the network driver.
**Related:** Pool Tag, Pool Allocation, Code Review

### Pool Tagging Errors
**Meaning:** Common mistakes in pool tagging; wrong tag length, non-ASCII characters, or duplicate tags.
**Usage:** Duplicate pool tags make it impossible to identify the source of allocation.
**Related:** Pool Tag, ExAllocatePoolWithTag, Debugging Difficulty

### ExAllocatePoolWithTag
**Meaning:** The kernel function to allocate pool memory with a tag; works for both paged and nonpaged pool.
**Usage:** PVOID ExAllocatePoolWithTag(POOL_TYPE PoolType, SIZE_T NumberOfBytes, ULONG Tag); deprecated in favour of ExAllocatePool2.
**Related:** Pool Allocation, Pool Type, Memory Management

### ExFreePoolWithTag
**Meaning:** The kernel function to free pool memory previously allocated with ExAllocatePoolWithTag.
**Usage:** The tag must match the original allocation tag exactly.
**Related:** Pool Allocation, ExAllocatePoolWithTag, Memory Teardown

### Pool Nx
**Meaning:** A security feature that marks pool pages as non-executable; prevents code from running in pool memory.
**Usage:** Pool Nx reduces the risk of shellcode execution in pooled allocations.
**Related:** Pool Type Nx, HVCI, Kernel Security

### Pool Header (POOL_HEADER)
**Meaning:** The header in front of each small pool allocation, holding its size, pool type and tag.
**Usage:** The !pool debugger command shows the header of the block that contains an address.
**Related:** ExAllocatePoolWithTag, Pool Overflow, Pool Underflow

### Pool Overflow
**Meaning:** Writing past the end of a pool allocation; overwrites the pool block metadata.
**Usage:** Pool overflow can corrupt the neighboring allocation's block.
**Related:** Pool Block, Buffer Overflow, Memory Corruption

### Pool Underflow
**Meaning:** Writing before the start of a pool allocation; overwrites the preceding pool block.
**Usage:** Pool underflow corrupts the header of the previous allocation.
**Related:** Pool Block, Buffer Overflow, Memory Corruption

### Special Pool Mitigation
**Meaning:** How special pool finds bugs: each allocation gets its own page next to inaccessible pages, and the unused bytes of that page are checked when the block is freed.
**Usage:** An overrun into the inaccessible page crashes at once; a small overrun inside the page is found when the block is freed.
**Related:** Use-After-Free, Pool Tag, Debugging Aids

### Pool Tag Audit
**Meaning:** A manual or automated review of all pool tags in a driver; ensures consistency and correctness.
**Usage:** Code review should verify that every ExAllocatePoolWithTag has a matching tag string.
**Related:** Pool Tag, Code Review, Memory Ownership

### Memory Leak
**Meaning:** A situation where pool memory is allocated but never freed; detected via pool tracking and pool tags.
**Usage:** Driver memory leaks gradually consume nonpaged pool and cause system slowdowns.
**Related:** Pool Exhaustion, System Stability, Kernel Diagnostics

### Pool Exhaustion
**Meaning:** A condition where no pool memory is available for allocation; can cause driver failure and system instability.
**Usage:** The driver should handle insufficient pool gracefully and retry later.
**Related:** Memory Leak, Driver Failure, System Crash

### Pool Type
**Meaning:** The category of pool memory; PagedPool, NonPagedPool, NonPagedPoolNx, etc.
**Usage:** The choice of pool type depends on whether the memory can be paged out at any IRQL.
**Related:** Pool Type Nx, Memory Management, IRQL Considerations

### Pool Type Nx
**Meaning:** NonPagedPool with execute-disable protection; combines nonpaged pool with Pool Nx.
**Usage:** Drivers should use NonPagedPoolNx for their data, because nothing in it needs to execute.
**Related:** Pool Nx, Kernel Security, Executable Memory

### MmAllocateMappingAddress
**Meaning:** Reserves a range of system virtual address space that MmMapLockedPagesWithReservedMapping can map pages into later.
**Usage:** The driver reserves the range at start so that mapping cannot fail under memory pressure.
**Related:** DMA, MMIO, Device Registers

### MmProbeAndLockPages
**Meaning:** Checks that the pages of an MDL's buffer are accessible, makes them resident and locks them in memory.
**Usage:** The driver probes and locks the user buffer pages before transferring data.
**Related:** User Buffer, Data Transfer, MDL

### MmUnlockPages
**Meaning:** A function that unlocks previously locked pages and decrements the reference count.
**Usage:** The driver must unlock pages when done to allow the system to page them out.
**Related:** MmProbeAndLockPages, Reference Count, Page Out

### MmGetSystemAddressForMdlSafe
**Meaning:** Returns a system-space virtual address for the pages an MDL describes, mapping them if needed; callable at DISPATCH_LEVEL or below.
**Usage:** The driver uses this to get the kernel virtual address for the MDL.
**Related:** MDL, Kernel Virtual Address, Safe Access

### Pool Tag String
**Meaning:** The four ASCII characters of a pool tag, stored as a ULONG; in C they are written in reverse order so that the debugger shows them correctly.
**Usage:** The tag is stored as four bytes; e.g., 'NETI' for the network interrupt handler.
**Related:** Pool Tag, ExAllocatePoolWithTag, Registry

### Pool Tag Comparison
**Meaning:** Comparing pool tags during debugging; helps identify which module allocated a given block.
**Usage:** When two modules use the same tag, the tag alone cannot tell them apart, so give each module its own.
**Related:** Pool Tag, Pool Tracking, Source Identification

### Lookaside List Builder
**Meaning:** The initialization routine that creates a lookaside list; called from DriverEntry.
**Usage:** ExInitializeLookasideListEx sets up a list in storage the driver provides, usually in DriverEntry or AddDevice.
**Related:** DriverEntry, Lookaside List, Pool Allocation

### Lookaside List Destructor
**Meaning:** The cleanup routine that destroys a lookaside list; called from DriverUnload.
**Usage:** ExDeleteLookasideListEx frees the cached blocks; the driver calls it before it unloads.
**Related:** DriverUnload, Lookaside List, Memory Cleanup

### Lookaside List Allocation
**Meaning:** The act of retrieving a cached object from a lookaside list; faster than ExAllocatePool.
**Usage:** ExAllocateFromLookasideListEx returns a cached block, or allocates a new one when the list is empty.
**Related:** Device Extension, Lookaside List, Fast Allocation

### Lookaside List Free
**Meaning:** The act of returning an object to a lookaside list; the object is cached for future reuse.
**Usage:** ExFreeToLookasideListEx returns the block to the list, or frees it when the list is full.
**Related:** DriverUnload, Lookaside List, Object Reuse
