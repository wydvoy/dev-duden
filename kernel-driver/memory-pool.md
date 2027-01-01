### Paged Pool
**Meaning:** Pool memory that can be paged out to disk; it may only be touched below DISPATCH_LEVEL.
**Usage:** The driver keeps its configuration data in paged pool because it only reads it at PASSIVE_LEVEL.
**Related:** NonPaged Pool, Lookaside List, MDL
**Plain:** Paged pool is kernel memory on Windows that may be moved out to disk when space is tight. Code may only touch it when running below a high-priority level called DISPATCH_LEVEL.
**Simple:** Seasonal clothes go to a storage unit. You can fetch them when you have time, but not during a rush when you must act instantly.

### NonPaged Pool
**Meaning:** Pool memory that must remain in physical memory at all times; accessible at any IRQL.
**Usage:** Critical data structures like the driver's device extension are allocated from nonpaged pool.
**Related:** Paged Pool, Pool Tag, Executive Resource
**Plain:** Nonpaged pool is kernel memory on Windows that always stays in physical memory and is never moved to disk, so code can use it at any priority level.
**Simple:** Emergency keys always hang on the hook by the door, never put away in the attic, so they're there the instant you need them.

### Pool Tag
**Meaning:** A four-character ASCII code that identifies the creator of a pool allocation; useful for debugging.
**Usage:** The driver tags allocations with 'MyDr' to track memory ownership.
**Related:** Pool Corruption, Special Pool, ExAllocatePoolWithTag
**Plain:** A pool tag is a four-character code attached to each kernel memory allocation on Windows. It records who requested the memory, which helps when tracking down bugs.
**Simple:** Every lunch in the office fridge gets a sticker with four initials, so you know whose forgotten container is growing mold.

### MDL (Memory Descriptor List)
**Meaning:** A data structure that lists the physical pages behind a virtual memory buffer; used for scatter-gather I/O and DMA.
**Usage:** The driver allocates an MDL for the user buffer and locks its pages with MmProbeAndLockPages.
**Related:** User Buffer, I/O Operations, Mapped User Buffer
**Plain:** An MDL is a record listing the physical memory pages behind a buffer a program sees. Drivers use it so hardware can move data in and out of scattered pages directly.
**Simple:** A puzzle box says which shelves hold each of its scattered pieces, so a helper can grab them directly.

### Pool Allocation
**Meaning:** The act of requesting memory from the kernel pool; can be paged or nonpaged depending on the type.
**Usage:** ExAllocatePool2 allocates zeroed memory from the pool given in its flags; ExAllocatePoolWithTag is deprecated.
**Related:** Pool Type, Pool Tag, ExFreePoolWithTag
**Plain:** Pool allocation is a driver asking the Windows kernel for memory from its pool. The request says which kind it wants, such as memory that may move to disk or memory that must stay.
**Simple:** You ask the supply room for paper, saying whether it can be stored in the basement or must stay at your desk.

### Pool Quota
**Meaning:** The pool memory charged to a process when a driver allocates on its behalf, for example with ExAllocatePoolWithQuotaTag.
**Usage:** A process that exceeds its quota gets an error instead of draining pool for everyone.
**Related:** Pool Type, NonPaged Pool, System Stability
**Plain:** Pool quota is kernel memory counted against a process when a driver allocates memory on that process's behalf, so one process can't use up the shared supply.
**Simple:** Each roommate has a grocery limit on the shared card. Purchases for one roommate count against their limit, not everyone else's.

### Pool Tracker
**Meaning:** The kernel's per-tag counters of pool allocations, shown by PoolMon and the !poolused debugger command.
**Usage:** PoolMon shows which tag keeps growing, which points to the leaking driver.
**Related:** Pool Tag Violation, Memory Leak, Kernel Debugging
**Plain:** The pool tracker is a set of counters the Windows kernel keeps for each pool tag, showing how much memory each tag holds. Tools like PoolMon display them.
**Simple:** A coat check counts coats by owner tag. If one tag's pile keeps growing, you know who keeps leaving coats behind.

### Double Free
**Meaning:** A bug where the same pool allocation is freed twice; detected by special pool and pool tracking.
**Usage:** The system stops with BAD_POOL_CALLER (0xC2) when it detects a double free.
**Related:** Pool Tag Violation, Pool Tracking, Kernel Panic
**Plain:** A double free is a bug where code releases the same block of memory twice. Debugging features like special pool and pool tracking can detect it.
**Simple:** You return a library book, then try returning the very same book again, confusing the librarian's records.

### Buffer Overflow
**Meaning:** Writing past the end of an allocated buffer; commonly overflows a stack or heap allocation.
**Usage:** Buffer overflows into pool metadata can corrupt the heap and cause crashes.
**Related:** Pool Overflow, Pool Underflow, Memory Leak
**Plain:** A buffer overflow happens when code writes past the end of a reserved block of memory, spilling into whatever sits next to it.
**Simple:** You pour a whole bottle into a small glass; the extra spills onto your neighbor's plate and ruins their food.

### Pool Tagging Best Practices
**Meaning:** Guidelines for choosing unique, descriptive pool tags; avoid reuse across modules.
**Usage:** Use the driver name abbreviation as the tag; e.g., 'NETL' for the network driver.
**Related:** Pool Tag, Pool Allocation, Code Review
**Plain:** Pool tagging best practices are guidelines for picking pool tags: make each one unique and descriptive, and don't reuse the same tag across different modules.
**Simple:** In a shared fridge, everyone picks a distinct sticker instead of all using smiley faces, so lunches never get mixed up.

### Pool Tagging Errors
**Meaning:** Common mistakes in pool tagging; wrong tag length, non-ASCII characters, or duplicate tags.
**Usage:** Duplicate pool tags make it impossible to identify the source of allocation.
**Related:** Pool Tag, ExAllocatePoolWithTag, Debugging Difficulty
**Plain:** Pool tagging errors are common mistakes when tagging kernel memory, such as a tag of the wrong length, non-standard characters, or the same tag used by different parts.
**Simple:** Two coworkers both label lunches "BOB", so nobody can tell whose leftovers are rotting in the fridge.

### ExAllocatePoolWithTag
**Meaning:** The kernel function to allocate pool memory with a tag; works for both paged and nonpaged pool.
**Usage:** PVOID ExAllocatePoolWithTag(POOL_TYPE PoolType, SIZE_T NumberOfBytes, ULONG Tag); deprecated in favour of ExAllocatePool2.
**Related:** Pool Allocation, Pool Type, Memory Management
**Plain:** ExAllocatePoolWithTag is a Windows kernel function that reserves pool memory, either the kind that may move to disk or the kind that must stay, and labels it with a tag.
**Simple:** You request storage space at a warehouse, choose regular or always-on-hand shelving, and stick your label on the box.

### ExFreePoolWithTag
**Meaning:** The kernel function to free pool memory previously allocated with ExAllocatePoolWithTag.
**Usage:** The tag must match the original allocation tag exactly.
**Related:** Pool Allocation, ExAllocatePoolWithTag, Memory Teardown
**Plain:** ExFreePoolWithTag is a Windows kernel function that releases pool memory previously reserved with ExAllocatePoolWithTag.
**Simple:** You return a borrowed storage box to the warehouse, showing the same label you stuck on it when you took it.

### Pool Nx
**Meaning:** A security feature that marks pool pages as non-executable; prevents code from running in pool memory.
**Usage:** Pool Nx reduces the risk of shellcode execution in pooled allocations.
**Related:** Pool Type Nx, HVCI, Kernel Security
**Plain:** Pool NX marks kernel pool memory as non-executable, meaning data stored there can't be run as code. This blocks a class of attacks that try to run planted code.
**Simple:** A recipe-card drawer only holds notes; even if someone slips in fake instructions, nobody is allowed to follow them.

### Pool Header (POOL_HEADER)
**Meaning:** The header in front of each small pool allocation, holding its size, pool type and tag.
**Usage:** The !pool debugger command shows the header of the block that contains an address.
**Related:** ExAllocatePoolWithTag, Pool Overflow, Pool Underflow
**Plain:** A pool header sits just before each small kernel pool allocation and records its size, its pool type and its tag.
**Simple:** Each box in a warehouse has a label on its front saying how big it is, which section it belongs to and who owns it.

### Pool Overflow
**Meaning:** Writing past the end of a pool allocation; overwrites the pool block metadata.
**Usage:** Pool overflow can corrupt the neighboring allocation's block.
**Related:** Pool Block, Buffer Overflow, Memory Corruption
**Plain:** A pool overflow is writing past the end of a pool allocation, which damages the record of the next memory block.
**Simple:** You overfill your shelf so books spill onto the next shelf and knock its label off.

### Pool Underflow
**Meaning:** Writing before the start of a pool allocation; overwrites the preceding pool block.
**Usage:** Pool underflow corrupts the header of the previous allocation.
**Related:** Pool Block, Buffer Overflow, Memory Corruption
**Plain:** A pool underflow is writing before the start of a pool allocation, which overwrites the memory block that sits just in front of it.
**Simple:** You write a note that runs backward off the top of your page and scribbles over the page before it.

### Special Pool Mitigation
**Meaning:** How special pool finds bugs: each allocation gets its own page next to inaccessible pages, and the unused bytes of that page are checked when the block is freed.
**Usage:** An overrun into the inaccessible page crashes at once; a small overrun inside the page is found when the block is freed.
**Related:** Use-After-Free, Pool Tag, Debugging Aids
**Plain:** Special pool catches memory bugs by giving each allocation its own page beside pages nobody may touch. Overrunning into those crashes at once; leftover space on the page is checked when freed.
**Simple:** A painter's canvas sits between two alarmed walls. Brushing the wall sets off the alarm instantly; paint on the canvas margin is spotted at pickup.

### Pool Tag Audit
**Meaning:** A manual or automated review of all pool tags in a driver; ensures consistency and correctness.
**Usage:** Code review should verify that every ExAllocatePoolWithTag has a matching tag string.
**Related:** Pool Tag, Code Review, Memory Ownership
**Plain:** A pool tag audit reviews every pool tag in a driver, by hand or with tools, to make sure each one is used correctly and consistently.
**Simple:** Before moving, you check every box label in the garage to be sure each one is spelled right and nothing is mislabeled.

### Memory Leak
**Meaning:** A situation where pool memory is allocated but never freed; detected via pool tracking and pool tags.
**Usage:** Driver memory leaks gradually consume nonpaged pool and cause system slowdowns.
**Related:** Pool Exhaustion, System Stability, Kernel Diagnostics
**Plain:** A memory leak happens when memory is reserved but never released. Over time the unused memory piles up; pool tags and tracking help find which driver is responsible.
**Simple:** Someone keeps borrowing chairs from the hall but never returns them, until there's nowhere left to sit.

### Pool Exhaustion
**Meaning:** A condition where no pool memory is available for allocation; can cause driver failure and system instability.
**Usage:** The driver should handle insufficient pool gracefully and retry later.
**Related:** Memory Leak, Driver Failure, System Crash
**Plain:** Pool exhaustion means the kernel has no pool memory left to hand out. Drivers then fail their requests, and the whole system can become unstable.
**Simple:** The office supply room is empty, so nobody can get paper, and work starts grinding to a halt.

### Pool Type
**Meaning:** The category of pool memory; PagedPool, NonPagedPool, NonPagedPoolNx, etc.
**Usage:** The choice of pool type depends on whether the memory can be paged out at any IRQL.
**Related:** Pool Type Nx, Memory Management, IRQL Considerations
**Plain:** Pool type names the kind of kernel pool memory requested, such as PagedPool (may move to disk), NonPagedPool (always stays in memory) or NonPagedPoolNx.
**Simple:** When ordering storage, you pick basement shelf, desk drawer, or a locked desk drawer that only holds papers.

### Pool Type Nx
**Meaning:** NonPagedPool with execute-disable protection; combines nonpaged pool with Pool Nx.
**Usage:** Drivers should use NonPagedPoolNx for their data, because nothing in it needs to execute.
**Related:** Pool Nx, Kernel Security, Executable Memory
**Plain:** NonPagedPoolNx is kernel memory that always stays in physical memory and is also marked so that nothing stored in it can run as code.
**Simple:** A desk drawer always within reach that only holds reference papers; nobody may follow instructions found inside it.

### MmAllocateMappingAddress
**Meaning:** Reserves a range of system virtual address space that MmMapLockedPagesWithReservedMapping can map pages into later.
**Usage:** The driver reserves the range at start so that mapping cannot fail under memory pressure.
**Related:** DMA, MMIO, Device Registers
**Plain:** MmAllocateMappingAddress reserves a stretch of kernel addresses ahead of time. Later, MmMapLockedPagesWithReservedMapping can place memory pages there without needing to find new space.
**Simple:** You book a parking spot in advance; later, any car you bring can park there, even if the lot gets full.

### MmProbeAndLockPages
**Meaning:** Checks that the pages of an MDL's buffer are accessible, makes them resident and locks them in memory.
**Usage:** The driver probes and locks the user buffer pages before transferring data.
**Related:** User Buffer, Data Transfer, MDL
**Plain:** MmProbeAndLockPages checks that the memory pages behind an MDL's buffer can be accessed, brings them into physical memory, and locks them there so they can't be moved out.
**Simple:** Before a delivery, you confirm the boxes exist, bring them from storage to the front room, and tape them down so no one moves them.

### MmUnlockPages
**Meaning:** A function that unlocks previously locked pages and decrements the reference count.
**Usage:** The driver must unlock pages when done to allow the system to page them out.
**Related:** MmProbeAndLockPages, Reference Count, Page Out
**Plain:** MmUnlockPages releases memory pages that were locked in place and lowers their reference count, so the system may move them out again.
**Simple:** After the delivery, you untape the boxes so staff can put them back in storage.

### MmGetSystemAddressForMdlSafe
**Meaning:** Returns a system-space virtual address for the pages an MDL describes, mapping them if needed; callable at DISPATCH_LEVEL or below.
**Usage:** The driver uses this to get the kernel virtual address for the MDL.
**Related:** MDL, Kernel Virtual Address, Safe Access
**Plain:** MmGetSystemAddressForMdlSafe gives a driver a kernel address for the pages an MDL describes, mapping them first if needed. It can be called at DISPATCH_LEVEL or lower.
**Simple:** A courier gets a building address for scattered warehouse items, setting up a pickup point first if none exists.

### Pool Tag String
**Meaning:** The four ASCII characters of a pool tag, stored as a ULONG; in C they are written in reverse order so that the debugger shows them correctly.
**Usage:** The tag is stored as four bytes; e.g., 'NETI' for the network interrupt handler.
**Related:** Pool Tag, ExAllocatePoolWithTag, Registry
**Plain:** A pool tag string is the four characters of a pool tag, stored as one number. In C source they are written in reverse order so the debugger shows them the right way around.
**Simple:** A name stamp is carved backward so that when pressed on paper, the letters read correctly.

### Pool Tag Comparison
**Meaning:** Comparing pool tags during debugging; helps identify which module allocated a given block.
**Usage:** When two modules use the same tag, the tag alone cannot tell them apart, so give each module its own.
**Related:** Pool Tag, Pool Tracking, Source Identification
**Plain:** Pool tag comparison means checking pool tags while debugging to work out which module reserved a block of memory. It only works when each module uses its own tag.
**Simple:** Two kids both write "MAX" on their lunch bags, so the teacher can't tell which forgotten bag belongs to whom.

### Lookaside List Builder
**Meaning:** The initialization routine that creates a lookaside list; called from DriverEntry.
**Usage:** ExInitializeLookasideListEx sets up a list in storage the driver provides, usually in DriverEntry or AddDevice.
**Related:** DriverEntry, Lookaside List, Pool Allocation
**Plain:** The lookaside list builder is the routine that sets up a lookaside list (a stash of reusable memory blocks), usually when the driver starts.
**Simple:** On opening day, a café sets up a rack for clean cups so they can be grabbed quickly later.

### Lookaside List Destructor
**Meaning:** The cleanup routine that destroys a lookaside list; called from DriverUnload.
**Usage:** ExDeleteLookasideListEx frees the cached blocks; the driver calls it before it unloads.
**Related:** DriverUnload, Lookaside List, Memory Cleanup
**Plain:** The lookaside list destructor is the routine that tears down a lookaside list and frees its stored blocks, called before the driver unloads.
**Simple:** When the café closes for good, staff empty the cup rack and take it down.

### Lookaside List Allocation
**Meaning:** The act of retrieving a cached object from a lookaside list; faster than ExAllocatePool.
**Usage:** ExAllocateFromLookasideListEx returns a cached block, or allocates a new one when the list is empty.
**Related:** Device Extension, Lookaside List, Fast Allocation
**Plain:** Lookaside list allocation takes a ready-made memory block from a lookaside list. If the list is empty, a new block is allocated; this is usually faster than a fresh pool request.
**Simple:** You grab a clean cup from the rack; if the rack is empty, you take a new one from the cupboard.

### Lookaside List Free
**Meaning:** The act of returning an object to a lookaside list; the object is cached for future reuse.
**Usage:** ExFreeToLookasideListEx returns the block to the list, or frees it when the list is full.
**Related:** DriverUnload, Lookaside List, Object Reuse
**Plain:** Lookaside list free returns a memory block to the lookaside list so it can be reused later. If the list is full, the block is released instead.
**Simple:** You put your cup back on the rack for the next person; if the rack is full, it goes to the cupboard.

### poolmon / !pool / !poolused
**Meaning:** Windows tools for inspecting kernel pool usage: poolmon shows live allocations by pool tag, while the WinDbg extensions !pool and !poolused inspect a specific allocation or summarize usage per tag in a dump or live session.
**Usage:** "poolmon shows our tag growing steadily, so it's a nonpaged pool leak; confirm with !poolused in the dump."
**Related:** Pool Tag, Pool Tracking, WinDbg, Memory Leak
**Plain:** Windows tools that show how much core system memory each driver is using, labelled by a short tag, to find which one is leaking.
**Simple:** A utility meter per apartment, revealing which tenant leaves the taps running.

### commit charge (commit limit)
**Meaning:** In Windows, the total virtual memory that has been promised to processes and the system and must be backed by RAM or the paging file; when it reaches the commit limit, allocations fail even if physical RAM looks free.
**Usage:** "The box has free RAM but hit the commit limit, so grow the pagefile."
**Related:** paging file, Memory Leak, Paged Pool
**Plain:** The amount of memory Windows has promised to programs. It cannot promise more than real memory plus disk overflow space, even if not all promised memory is in use.
**Simple:** A hotel can only take as many bookings as it has rooms, even if some guests haven't arrived yet.

### contiguous memory allocation (MmAllocateContiguousMemory)
**Meaning:** A Windows kernel routine that allocates physically contiguous nonpaged memory within an address range, for devices that cannot do scatter-gather DMA; such memory gets scarce as RAM fragments.
**Usage:** "The legacy card needs one 4 MB physically contiguous buffer, so allocate it early with MmAllocateContiguousMemory."
**Related:** Scatter-Gather List, DMA (Direct Memory Access), NonPaged Pool, Coherent DMA
**Plain:** A Windows function that grabs one unbroken stretch of real memory for a device that can't handle data spread across many places.
**Simple:** Booking a whole row of seats together at a cinema rather than scattered single seats.

### ExAllocatePool2 / ExAllocatePool3
**Meaning:** Modern Windows kernel pool allocation APIs that replace ExAllocatePoolWithTag, take POOL_FLAG values and zero memory by default to prevent uninitialized-memory disclosure.
**Usage:** "Port the driver to ExAllocatePool2; the old ExAllocatePoolWithTag is deprecated and doesn't zero memory."
**Related:** ExAllocatePoolWithTag, Pool Tag, pool flags, ExFreePoolWithTag
**Plain:** Newer Windows functions drivers use to borrow memory, which wipe it clean first so old leftover data cannot leak.
**Simple:** Getting a freshly cleaned hotel room instead of one with the last guest's notes still on the desk.

### page frame number (PFN, PFN database)
**Meaning:** A PFN is the index of a physical memory page; Windows keeps a PFN database with an entry per physical page recording its state, such as free, standby, modified or active, and its owner. Linux keeps the equivalent in struct page.
**Usage:** "The bugcheck points at a corrupted PFN entry, so suspect a driver double-unlocking an MDL."
**Related:** Page Table, MDL (Memory Descriptor List), Bugcheck 0x4E
**Plain:** Every page of real memory has a number, and the system keeps a big table recording what each page is currently used for.
**Simple:** A parking lot register listing each numbered bay and whether it is free, reserved or occupied.

### paging file (pagefile.sys, page file)
**Meaning:** The Windows disk file that backs pageable memory when RAM is short and, together with RAM, sets the commit limit; it is also used to write crash dumps.
**Usage:** "Don't disable the paging file on servers; you lose crash dumps and the commit limit drops."
**Related:** commit charge, Kernel Dump, Paged Pool
**Plain:** A file on the disk that Windows uses as extra memory when real memory runs low. It also stores crash information.
**Simple:** Storing seldom-used clothes in the attic when the wardrobe is full.

### pool flags (POOL_FLAG_NON_PAGED, POOL_FLAG_UNINITIALIZED)
**Meaning:** Flags passed to ExAllocatePool2 selecting pool type and behavior, such as POOL_FLAG_NON_PAGED or POOL_FLAG_PAGED, plus modifiers like POOL_FLAG_UNINITIALIZED to skip default zeroing and POOL_FLAG_RAISE_ON_FAILURE.
**Usage:** "Pass POOL_FLAG_NON_PAGED since the buffer is touched at DISPATCH_LEVEL."
**Related:** ExAllocatePool2 / ExAllocatePool3, NonPaged Pool, Paged Pool, Pool Type
**Plain:** Options a Windows driver gives when asking for memory, such as 'must always stay in real memory' or 'skip cleaning it first'.
**Simple:** Ticking boxes on a rental form: 'keep it ready at the front' or 'no need to clean'.

### section object (mapped view)
**Meaning:** A Windows memory object representing shareable memory, either file-backed or pagefile-backed; processes or drivers map views of it into address spaces with ZwMapViewOfSection to share data.
**Usage:** "Create a named section and map a view in both the driver and the service to share the ring buffer."
**Related:** memory-mapped file, Shared Memory, MDL (Memory Descriptor List)
**Plain:** A Windows way to share one block of memory, or a file, between several programs, each seeing it through its own window.
**Simple:** One whiteboard in a shared room that several teams can see through their own windows.

### pool (kernel heap)
**Meaning:** The Windows kernel's dynamic memory, split mainly into nonpaged pool, which always stays in RAM, and paged pool, which may be paged out. Drivers allocate with ExAllocatePool2 and a four-character tag that identifies the owner in leak and crash analysis.
**Usage:** "Check poolmon, our tag keeps growing, so something in the driver isn't freeing its pool."
**Related:** ExAllocatePool2, pool tag, nonpaged pool, lookaside list
**Plain:** A shared store of memory from which drivers borrow pieces and must give them back.
**Simple:** A tool crib where each borrower signs with initials, so missing items can be traced.

### memory allocation failure (NULL check)
**Meaning:** Kernel allocation functions can return NULL at any time, and a driver must check every result, undo partial work and return an error such as STATUS_INSUFFICIENT_RESOURCES or -ENOMEM. An unchecked pointer crashes the whole system.
**Usage:** "Add the NULL check and unwind the earlier allocations, low resources simulation will hit it."
**Related:** Driver Verifier, fault injection in Linux (failslab), error path, ExAllocatePool2
**Plain:** Asking for memory can fail, and the driver must notice and back out cleanly instead of carrying on.
**Simple:** Before sitting down, you check that the chair you requested was actually brought.

### memory corruption
**Meaning:** A driver writing to memory it shouldn't, through overflow, use-after-free or a bad pointer. In the shared kernel address space the crash often happens later in unrelated code, so tools such as Driver Verifier special pool or KASAN are used to catch it at the moment of the write.
**Usage:** "The crash is in the file system, but I suspect corruption from our driver, turn on special pool."
**Related:** special pool, KASAN, use-after-free, buffer overflow
**Plain:** One part of the system scribbles over data that belongs to another, and the damage shows up later.
**Simple:** Someone writes on the wrong page of a shared notebook. The mistake is only found days later by whoever reads that page.

### segment heap in the kernel
**Meaning:** The heap design that modern Windows versions use underneath the kernel pool, adopted from the user-mode segment heap. It serves different sizes through separate sub-allocators. It changes block layout, which matters when reading pool structures in a debugger.
**Usage:** "That old blog's pool header layout doesn't apply, the kernel uses the segment heap now."
**Related:** pool (kernel heap), pool header, lookaside list, !pool
**Plain:** The newer way Windows organizes the memory it hands out inside its core.
**Simple:** A warehouse rearranged with separate aisles for small, medium and large boxes.

### secure pool
**Meaning:** A kind of Windows kernel pool whose memory the normal kernel can read but not write directly, enforced through virtualization-based security. The owning driver changes it only through ExSecurePoolUpdate, so a stray or malicious kernel write can't alter it. Not every Windows version offers it.
**Usage:** "Keep the policy table in secure pool so another driver can't just patch it."
**Related:** virtualization-based security (VBS), HVCI, pool (kernel heap)
**Plain:** A protected area of memory that can be looked at but changed only through one controlled route.
**Simple:** A display case: everyone can see the items, but only the curator's procedure can change them.

### locked pages
**Meaning:** Pages pinned in physical memory so they can't be paged out or moved while hardware or high-IRQL code uses them. In Windows, MmProbeAndLockPages locks the buffer described by an MDL, and MmUnlockPages must release it.
**Usage:** "Lock the pages before starting DMA, and don't forget to unlock them when the IRP completes."
**Related:** MDL (memory descriptor list), MmProbeAndLockPages, IRQL, DMA
**Plain:** Memory that is nailed in place so a device can use it without it being moved away.
**Simple:** Reserving a parking spot with a barrier, so the delivery truck finds it free and in the same place.

### scatter-gather from an MDL
**Meaning:** Turning the physical pages listed in an MDL into a list of address and length pairs that a DMA-capable device can walk. Windows DMA routines or WDF DMA transactions build it, respecting IOMMU mappings and the device's limits.
**Usage:** "Don't read the PFN array yourself, let the DMA transaction build the scatter-gather list from the MDL."
**Related:** MDL (memory descriptor list), scatter-gather list, WdfDmaTransaction, DMA adapter
**Plain:** A buffer is usually spread over many places in memory, and the device gets a list of where each piece is.
**Simple:** A shopping route listing each shelf to visit, because the items for one order aren't stored together.

### working set
**Meaning:** The set of a process's pages currently resident in physical memory. The Windows memory manager trims working sets under pressure, and touching a trimmed page causes a page fault. That is why pageable or user memory can't be accessed at DISPATCH_LEVEL.
**Usage:** "It only crashes under memory pressure because the page was trimmed from the working set."
**Related:** page fault, paged pool, IRQL, locked pages
**Plain:** The part of a program's memory that is actually in RAM right now.
**Simple:** The papers on your desk, not in the filing cabinet. When space is short, some go back into the cabinet.

### resume order (parent before child)
**Meaning:** The order in which the operating system powers devices back up after sleep: it walks the device hierarchy so a parent, such as a bus controller, is running before its children. One slow or hanging driver delays everything below it.
**Usage:** "Our device can't resume before the hub above it, that's just the resume order."
**Related:** power IRP, device stack, suspend and resume callbacks (dev_pm_ops), D0 state
**Plain:** When the computer wakes, devices switch on from the top down, each after the one it hangs from.
**Simple:** You restore power to the main fuse box before expecting the lamp in the bedroom to light.
