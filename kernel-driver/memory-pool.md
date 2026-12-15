### Paged Pool
**Meaning:** Pool memory that can be paged out to disk when not in use; requires IRQL at PASSIVE_LEVEL to access.
**Usage:** The driver allocates the Irp stack from paged pool to avoid raising IRQL.
**Related:** NonPaged Pool, Lookaside List, MDL

### NonPaged Pool
**Meaning:** Pool memory that must remain in physical memory at all times; accessible at any IRQL.
**Usage:** Critical data structures like the driver's device extension are allocated from nonpaged pool.
**Related:** Paged Pool, Pool Tag, Executive Resource

### Pool Tag
**Meaning:** A four-character ASCII code that identifies the creator of a pool allocation; useful for debugging.
**Usage:** The driver tags allocations with 'MyDr' to track memory ownership.
**Related:** Pool Corruption, Special Pool, ExAllocatePoolWithTag

### Pool Corruption
**Meaning:** Damage to the pool heap metadata; commonly caused by buffer overflows or writing past the allocated end.
**Usage:** Special pool detects pool corruption by filling freed pages with 0xFEEEFEEE.
**Related:** Special Pool, Use-After-Free, Kernel Bugcheck (0xC4)

### Special Pool
**Meaning:** A pool tracking mechanism that places allocations at high addresses and detects buffer overflows/underflows.
**Usage:** Drivers with use-after-free bugs are encouraged to run with special pool enabled.
**Related:** Pool Tagging, Use-After-Free, Pool Tracking

### Lookaside List
**Meaning:** A per-processor cache of frequently allocated kernel objects; reduces pool allocation overhead and fragmentation.
**Usage:** The driver creates a lookaside list for device extensions in DriverEntry.
**Related:** Pool Allocation, Device Extension, DriverEntry

### MDL (Memory Descriptor List)
**Meaning:** A data structure that describes a physical memory region; used for scatter-gather I/O and DMA operations.
**Usage:** The driver builds an MDL for the user buffer before calling MmBuildMdlForNonPagedPool.
**Related:** User Buffer, I/O Operations, Mapped User Buffer

### Mapped User Buffer
**Meaning:** A user-mode buffer that has been mapped into kernel space using MmMapLockedPagesSpecifyFlags.
**Usage:** The driver maps the user buffer to access data via virtual addresses.
**Related:** User Space, Kernel Space, MDL

### Pool Allocation
**Meaning:** The act of requesting memory from the kernel pool; can be paged or nonpaged depending on the type.
**Usage:** ExAllocatePoolWithTag allocates from paged pool with a four-character tag.
**Related:** Pool Type, Pool Tag, ExFreePoolWithTag

### Pool Quota
**Meaning:** The per-process limit on pool allocation; enforced by the executive to prevent exhaustion.
**Usage:** Drivers that allocate excessively from nonpaged pool can exceed their quota.
**Related:** Pool Type, NonPaged Pool, System Stability

### Pool Tracker
**Meaning:** A kernel component that tracks pool allocations and detects leaks; enabled via special pool or pool tracking.
**Usage:** The pool tracker records the call stack of each allocation for later analysis.
**Related:** Pool Tag Violation, Memory Leak, Kernel Debugging

### Pool Tag Violation
**Meaning:** A bug check (0xC4) that occurs when pool tag checking detects an invalid or duplicate tag.
**Usage:** The system crashes with POOL_TAGGING_IN_CORRUPTION_IN_FILE_IF a tag is misused.
**Related:** Pool Tagging, ExAllocatePoolWithTag, Double Free

### Use-After-Free
**Meaning:** A memory bug where code continues to access a pointer after the memory has been freed; often caught by special pool.
**Usage:** The kernel may corrupt heap metadata or crash with MEMORY_CORRUPTION if use-after-free occurs.
**Related:** Pool Corruption, Special Pool, Driver Verifier

### Double Free
**Meaning:** A bug where the same pool allocation is freed twice; detected by special pool and pool tracking.
**Usage:** The system bugchecks with POOL_VIOLATION when a double free is detected.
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
**Usage:** PVOID ExAllocatePoolWithTag(PPOOL_TYPE PoolType, SIZE_T NumberOfBytes, ULONG Tag).
**Related:** Pool Allocation, Pool Type, Memory Management

### ExFreePoolWithTag
**Meaning:** The kernel function to free pool memory previously allocated with ExAllocatePoolWithTag.
**Usage:** The tag must match the original allocation tag exactly.
**Related:** Pool Allocation, ExAllocatePoolWithTag, Memory Teardown

### ExReAllocatePoolWithTag
**Meaning:** The kernel function to resize a previous pool allocation; may move the memory.
**Usage:** The reallocation preserves the original tag if the memory is moved.
**Related:** Pool Allocation, Memory Resizing, Tag Preservation

### Pool Nx
**Meaning:** A security feature that marks pool pages as non-executable; prevents code from running in pool memory.
**Usage:** Pool Nx reduces the risk of shellcode execution in pooled allocations.
**Related:** Pool Type Nx, HVCI, Kernel Security

### Pool Tracking
**Meaning:** A kernel feature that records the call stack of each pool allocation; enabled via _ENABLE_POOL_TRACKING.
**Usage:** Pool tracking helps identify the source of leaks and invalid frees.
**Related:** Pool Tag Violation, Memory Leak, Driver Debugging

### Force Inline
**Meaning:** A pool tagging convention where the tag indicates the allocation should be inlined; used for small objects.
**Usage:** Force inline tags reduce the overhead of lookaside list lookups.
**Related:** Lookaside List, Pool Tag, Allocation Overhead

### NonPaged Pool Entry
**Meaning:** The header structure for a nonpaged pool allocation; contains size and tag information.
**Usage:** The pool header is not visible to the driver; accessed via ExQueryPoolBlock.
**Related:** Pool Block, ExQueryPoolBlock, Memory Header

### Paged Pool Header
**Meaning:** The header structure for a paged pool allocation; may be freed and reallocated elsewhere.
**Usage:** The paged pool header is freed when the allocation is released.
**Related:** Pool Block, Pool Allocation, Memory Recycling

### Pool Block
**Meaning:** The internal data structure that describes a pool allocation; contains size, tag, and debug info.
**Usage:** The pool block is used by the kernel to track allocation metadata.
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
**Meaning:** Techniques that special pool uses to detect bugs; including filling freed pages with fill bytes.
**Usage:** Special pool fills freed pages with 0xFEEEFEEE and 0xAA to detect use-after-free.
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
**Usage:** Drivers that need executable code allocations should use NonPagedPoolNx if available.
**Related:** Pool Nx, Kernel Security, Executable Memory

### MmAllocateMappingAddress
**Meaning:** A function that maps a range of bytes for DMA or device registers; returns a virtual address.
**Usage:** The driver maps the device register range with MmAllocateMappingAddress.
**Related:** DMA, MMIO, Device Registers

### MmProbeAndLockPages
**Meaning:** A function that locks a MDL into memory and maps it into the caller's address space.
**Usage:** The driver probes and locks the user buffer pages before transferring data.
**Related:** User Buffer, Data Transfer, MDL

### MmUnlockPages
**Meaning:** A function that unlocks previously locked pages and decrements the reference count.
**Usage:** The driver must unlock pages when done to allow the system to page them out.
**Related:** MmProbeAndLockPages, Reference Count, Page Out

### MmGetSystemAddressForMdlSafe
**Meaning:** A function that returns the virtual address associated with an MDL; safe for use at any IRQL.
**Usage:** The driver uses this to get the kernel virtual address for the MDL.
**Related:** MDL, Kernel Virtual Address, Safe Access

### Pool Tag String
**Meaning:** The four-character ASCII tag stored in the pool block; must be a valid registry string.
**Usage:** The tag is stored as four bytes; e.g., 'NETI' for the network interrupt handler.
**Related:** Pool Tag, ExAllocatePoolWithTag, Registry

### ExQueryPoolBlock
**Meaning:** A function that returns a pointer to the pool block for a given allocation; used for debugging.
**Usage:** ExQueryPoolBlock(pool allocation) returns the POOL_HEADER and pool block information.
**Related:** Pool Block, Debugging, Memory Analysis

### Pool Tag Comparison
**Meaning:** Comparing pool tags during debugging; helps identify which module allocated a given block.
**Usage:** When two modules use the same tag, pool tracking can identify the source by call stack.
**Related:** Pool Tag, Pool Tracking, Source Identification

### Lookaside List Builder
**Meaning:** The initialization routine that creates a lookaside list; called from DriverEntry.
**Usage:** ExInitializeLookaside allocates the lookaside list from nonpaged pool.
**Related:** DriverEntry, Lookaside List, Pool Allocation

### Lookaside List Destructor
**Meaning:** The cleanup routine that destroys a lookaside list; called from DriverUnload.
**Usage:** ExDeleteLookaside frees the lookaside list and its cached allocations.
**Related:** DriverUnload, Lookaside List, Memory Cleanup

### Lookaside List Allocation
**Meaning:** The act of retrieving a cached object from a lookaside list; faster than ExAllocatePool.
**Usage:** The driver retrieves the device extension from the lookaside list if available.
**Related:** Device Extension, Lookaside List, Fast Allocation

### Lookaside List Free
**Meaning:** The act of returning an object to a lookaside list; the object is cached for future reuse.
**Usage:** The driver returns the device extension to the lookaside list in DriverUnload.
**Related:** DriverUnload, Lookaside List, Object Reuse