# Linux scheduling and memory

How the Linux kernel shares out CPU time and memory.

### CFS and EEVDF (fair scheduler)
**Meaning:** The algorithms behind Linux's scheduling of normal tasks. CFS picked the task that had received the least weighted CPU time. EEVDF, which replaced its selection logic in newer kernels, picks among eligible tasks the one with the earliest virtual deadline.
**Usage:** "Our polling thread is just a normal task under EEVDF, so don't expect it to wake with tight timing."
**Related:** runqueue, nice value, real-time scheduling class (SCHED_FIFO, SCHED_DEADLINE), time slice
**Plain:** The part of the system that shares processor time fairly among programs.
**Simple:** A parent giving turns on one swing, keeping track of who has had less time and who is due next.

### real-time scheduling class (SCHED_FIFO, SCHED_DEADLINE)
**Meaning:** Scheduling policies whose tasks run ahead of all normal tasks. SCHED_FIFO runs the highest priority task until it blocks, yields or is preempted by a higher one. SCHED_DEADLINE reserves a runtime within a period. A busy real-time task can starve the rest of its CPU.
**Usage:** "The threaded IRQ handler runs as SCHED_FIFO, so a long loop there will stall everything else on that core."
**Related:** CFS and EEVDF (fair scheduler), priority inversion, PREEMPT_RT, threaded IRQ
**Plain:** Special priority levels for work that must not wait, such as motor control or audio.
**Simple:** An ambulance gets the road before ordinary cars, no matter how long they have been waiting.

### runqueue
**Meaning:** The per-CPU structure holding the tasks that are ready to run there. The scheduler picks the next task from it, and load balancing moves tasks between CPUs. Waking a thread in a driver means putting it back on a runqueue.
**Usage:** "The wakeup is fast but the thread sits on a busy runqueue for milliseconds."
**Related:** context switch, CFS and EEVDF (fair scheduler), load balancing, wake_up
**Plain:** Each processor core has its own waiting line of work that is ready to go.
**Simple:** Each supermarket checkout has its own queue, and a shopper sometimes gets moved to a shorter one.

### context switch
**Meaning:** The kernel saving one thread's registers and stack pointer and restoring another's, switching address space too when they belong to different processes. It costs time and cache warmth. Code in atomic context must never cause one by sleeping.
**Usage:** "You can't call that under a spinlock, it may sleep and force a context switch."
**Related:** atomic context, runqueue, preemption, TLB flush
**Plain:** The system pausing one piece of work, noting exactly where it was, and continuing another.
**Simple:** Putting a bookmark in one book before picking up a second, so you can return to the same line.

### preempt_disable
**Meaning:** A kernel call that stops the scheduler from preempting the current task, so it stays on its CPU until preempt_enable. It protects per-CPU data from other tasks but not from interrupts, and the code in between must not sleep.
**Usage:** "get_cpu_var already does preempt_disable, just don't sleep before the matching put."
**Related:** per-CPU variable, local_irq_save (disabling interrupts), atomic context, preemption
**Plain:** A short "don't interrupt me with other tasks" sign while the code finishes a delicate step.
**Simple:** Holding your chair while you finish counting coins, so no colleague takes your desk halfway through.

### local_irq_save (disabling interrupts)
**Meaning:** Disables interrupts on the current CPU and remembers the previous state, which local_irq_restore brings back. It protects against handlers on the same CPU only, so data shared between CPUs also needs a spinlock. Keep the section very short.
**Usage:** "local_irq_save alone won't help here, the other core can still touch the list."
**Related:** spin_lock_irqsave, interrupt handler, preempt_disable
**Plain:** It briefly tells one processor core to ignore hardware signals while data is being changed.
**Simple:** Switching your own phone to silent while you sign a contract. Your colleague's phone can still ring.

### spin_lock_irqsave
**Meaning:** Takes a spinlock and disables local interrupts, saving the previous interrupt state for spin_unlock_irqrestore. Use it when the same data is touched by an interrupt handler, to avoid the handler spinning forever on a lock its own CPU holds.
**Usage:** "The IRQ handler takes this lock too, so process context has to use spin_lock_irqsave."
**Related:** spinlock, local_irq_save (disabling interrupts), spin_lock_bh, deadlock
**Plain:** A lock that also holds off hardware signals on that core, so nothing can sneak in and wait for the same lock.
**Simple:** Locking the office door and unplugging your doorbell, because whoever rings would wait for you while blocking your way.

### spin_lock_bh
**Meaning:** Takes a spinlock while disabling bottom halves, meaning softirqs and tasklets, on the local CPU. Use it for data shared between process context and softirq code such as network receive or timers, when hard interrupt handlers don't touch it.
**Usage:** "The timer callback and the ioctl share that queue, so spin_lock_bh is enough."
**Related:** softirq, spin_lock_irqsave, tasklet, spinlock
**Plain:** A lock that also holds back the system's own follow-up jobs on that core, while letting urgent hardware signals through.
**Simple:** You ask for no paperwork deliveries while sorting a drawer, but the fire alarm still works.

### seqlock (sequence counter)
**Meaning:** A lock for data read often and written rarely. Writers increment a counter before and after updating. Readers take no lock, and retry if the counter was odd or changed. It doesn't suit data with pointers that a writer might free.
**Usage:** "Use a seqlock for the timestamp pair, readers just loop if they hit an update."
**Related:** RCU (Read-Copy-Update), spinlock, read_seqbegin, memory barrier
**Plain:** Readers don't block anyone. They check a version number and read again if something changed while they looked.
**Simple:** Copying a departure board, then checking whether its update light blinked. If it did, you copy it again.

### rt_mutex (priority inheritance mutex)
**Meaning:** A kernel mutex with priority inheritance: when a high priority task waits, the current owner temporarily gets that priority so it can finish and release the lock. This prevents unbounded priority inversion. PREEMPT_RT builds its sleeping spinlocks on it.
**Usage:** "The RT thread was stuck behind a low priority owner, an rt_mutex would have boosted it."
**Related:** priority inversion, PREEMPT_RT, mutex, futex
**Plain:** A lock where the one holding it gets hurried along if someone more urgent is waiting.
**Simple:** A slow colleague holds the only projector, so the boss's urgency moves them to the front of every other queue.

### rwsem (mmap_lock, read-write semaphore)
**Meaning:** A sleeping lock that allows many readers or one writer, used with down_read and down_write. A prominent example is mmap_lock, which protects a process's memory mappings and matters to drivers that walk or change user memory.
**Usage:** "You need mmap_lock held for reading before you look up the VMA."
**Related:** mmap_lock, mutex, VMA (virtual memory area), lockdep
**Plain:** A lock that lets many look at something together, but gives one person sole access when it must change.
**Simple:** A museum exhibit: many visitors view it at once, but everyone leaves while the curator rearranges it.

### refcount_t (kref)
**Meaning:** A reference counter type that saturates and warns instead of overflowing or being revived from zero. kref wraps it with a release callback that runs when the last reference is dropped, which drivers use to free objects that may outlive a disconnect.
**Usage:** "Take a kref in open and drop it in release, then unplug can't free the struct under you."
**Related:** reference counting, use-after-free, kref_put, atomic_t
**Plain:** A safe tally of how many parts still use something, so it is thrown away only when the count reaches zero.
**Simple:** The last person to leave a room switches off the light, and a counter at the door tells who is last.

### local lock (local_lock_t)
**Meaning:** A named lock for per-CPU data. On normal kernels it maps to disabling preemption or interrupts, while on PREEMPT_RT it becomes a real per-CPU sleeping lock. It documents what is being protected and lets lockdep check it.
**Usage:** "Replace the bare local_irq_disable with a local_lock_t, otherwise it breaks on PREEMPT_RT."
**Related:** PREEMPT_RT, per-CPU variable, preempt_disable, lockdep
**Plain:** A clearly labeled protection for data that belongs to one processor core, which also works on real-time systems.
**Simple:** Instead of just shutting the door, you hang a sign saying which cabinet you are working on.

### grace period (synchronize_rcu)
**Meaning:** In RCU, the interval after which every reader that was already in a read-side section has left it. synchronize_rcu waits for one, and call_rcu runs a callback after one. Only then may a removed object be freed.
**Usage:** "Unlink the entry, call synchronize_rcu, then kfree it."
**Related:** RCU (Read-Copy-Update), call_rcu, rcu_read_lock, use-after-free
**Plain:** A waiting time that ensures nobody is still looking at old data before it is thrown away.
**Simple:** After taking a notice off the board, you wait until everyone already reading it has walked away before shredding it.

### uninterruptible sleep (D state)
**Meaning:** A task state in which a thread waits inside the kernel and doesn't respond to signals, so even SIGKILL is held until the wait ends. It shows as D in ps. A driver waiting forever on hardware leaves processes stuck this way, and the hung task detector reports it.
**Usage:** "The process is in D state, check its kernel stack, the driver is waiting for an interrupt that never came."
**Related:** wait_event_interruptible, hung task detector, completion, signal
**Plain:** A program stuck waiting on the system so deeply that you can't even force it to quit.
**Simple:** Someone in an elevator between floors: you can shout for them to leave, but they can't until it moves.

### wait_event_interruptible
**Meaning:** A macro that puts the calling thread to sleep on a wait queue until a condition becomes true or a signal arrives. It returns nonzero when interrupted by a signal, and drivers normally pass -ERESTARTSYS back. Whoever changes the condition calls wake_up.
**Usage:** "The read blocks in wait_event_interruptible until the IRQ handler sets the flag and wakes the queue."
**Related:** wait queue, wake_up, completion, uninterruptible sleep (D state)
**Plain:** A driver's way of napping until something happens, while still letting the user cancel.
**Simple:** Dozing in a waiting room until your number is called, but getting up at once if a friend says you must leave.

### epoll in drivers (poll callback, poll_wait)
**Meaning:** To work with poll, select and epoll, a driver implements the poll file operation. It registers its wait queues with poll_wait, which doesn't sleep itself, and returns a mask of ready events. Calling wake_up later makes waiters check again.
**Usage:** "epoll never fires because the driver wakes a different queue than the one passed to poll_wait."
**Related:** file_operations, wait queue, epoll, EPOLLIN
**Plain:** The driver's way of telling programs when there is something to read or room to write, so they needn't keep asking.
**Simple:** A restaurant buzzer: you sit down, it vibrates when your order is ready, then you check the counter.

### fasync (SIGIO notification)
**Meaning:** A driver mechanism for signal-based asynchronous notification. A process enables it on the file descriptor, the driver tracks subscribers with fasync_helper and sends SIGIO with kill_fasync when data arrives. Most new code prefers poll or epoll.
**Usage:** "The legacy app expects SIGIO, so keep the fasync handler and call kill_fasync from the read path."
**Related:** SIGIO, epoll in drivers (poll callback, poll_wait), file_operations
**Plain:** The driver taps a program on the shoulder with a signal when data is ready.
**Simple:** Asking the shop to text you when the parcel arrives, so you don't drop by every hour.

### io_uring
**Meaning:** A Linux asynchronous I/O interface built on submission and completion rings shared between program and kernel, which allows many operations with few system calls. Drivers and filesystems can support custom commands through the uring_cmd file operation.
**Usage:** "We pass the vendor command through uring_cmd so it doesn't need a blocking ioctl per request."
**Related:** submission queue, uring_cmd, epoll in drivers (poll callback, poll_wait), block layer
**Plain:** A fast way for programs to hand the system a batch of reading and writing jobs and collect the results later.
**Simple:** Dropping many order slips into a tray and picking up finished orders from another, without queuing each time.

### zero-copy I/O (splice, sendfile)
**Meaning:** Moving data between files, pipes and sockets inside the kernel without copying it into a user buffer. splice works through a pipe, and sendfile streams from a file to a descriptor. Support depends on the filesystem, driver and network features involved.
**Usage:** "Serve the static files with sendfile, the CPU stops shuffling bytes in and out of user space."
**Related:** page cache, DMA, splice, scatter-gather
**Plain:** Passing data from one place to another without first carrying it through the program.
**Simple:** Forwarding a sealed parcel straight from the truck to the next truck, without unpacking it in your office.

### mmap fault handler (vm_operations)
**Meaning:** The fault callback in vm_operations_struct that a driver sets on a mapping. When a process touches a page that isn't mapped yet, the kernel calls it and the driver supplies the page or inserts the frame. It enables mapping on demand.
**Usage:** "Don't remap the whole buffer up front, install a fault handler and map pages as they're touched."
**Related:** remap_pfn_range, mmap, page fault, VMA (virtual memory area)
**Plain:** The driver hands over pieces of memory only at the moment a program actually reaches for them.
**Simple:** A library archive that fetches a box from storage only when you ask to open it.

### get_user_pages (GUP, pinned pages)
**Meaning:** Kernel functions that fault in a user buffer and take references on its physical pages so the driver or device can use them. For DMA the pin_user_pages family is the right choice, paired with unpin calls. Forgetting to release leaks pinned memory.
**Usage:** "Pin the buffer with pin_user_pages before starting DMA and unpin it in the completion path."
**Related:** DMA, pin_user_pages, IOMMU, locked pages
**Plain:** Holding a program's memory in place so hardware can safely read or write it.
**Simple:** Taping a sheet of paper to the table while a plotter draws on it, so it can't be moved away.

### access_ok
**Meaning:** A check that an address range given by a program lies within user space. It doesn't verify that the memory is mapped or accessible. The copy_from_user family already performs it, so it mainly matters with the unchecked accessor variants.
**Usage:** "access_ok passing doesn't mean the copy will work, you still have to check the return value."
**Related:** copy_from_user, get_user, __user annotation
**Plain:** A quick test that a program isn't handing the system an address that points into the system's own memory.
**Simple:** Checking that a delivery address is outside the company vault. It doesn't tell you whether anyone lives there.

### SLUB allocator
**Meaning:** The kernel's slab allocator implementation behind kmalloc and kmem_cache, which carves pages into equal-sized objects and keeps per-CPU fast paths. Its debug options add red zones, poisoning and owner tracking, which help to find driver heap bugs.
**Usage:** "Boot with slub_debug and the overflow will be reported with the allocation stack."
**Related:** kmalloc, kmem_cache_create, KASAN, page allocator
**Plain:** The part of the system core that hands out small pieces of memory quickly.
**Simple:** Egg cartons in different sizes: each holds items of one size, so finding a free slot is instant.

### kmem_cache_create
**Meaning:** A function that creates a dedicated slab cache for objects of one size, with optional alignment, flags and constructor. Objects come from kmem_cache_alloc and the cache must be destroyed on module unload after all objects are freed.
**Usage:** "We allocate thousands of these request structs, give them their own cache."
**Related:** SLUB allocator, kmem_cache_alloc, mempool (reserved elements), kmalloc
**Plain:** Setting up a private supply of same-sized memory blocks for something a driver creates over and over.
**Simple:** A bakery keeps one tray shaped just for croissants, because it bakes them all day.

### devm_kzalloc
**Meaning:** The device-managed version of kzalloc: zeroed memory tied to a device, freed automatically when the driver detaches or probe fails. It removes cleanup code, but is wrong for objects that must outlive the binding, such as ones open files still use.
**Usage:** "Allocate the private struct with devm_kzalloc in probe and drop the kfree from remove."
**Related:** devres (managed resources), probe, kzalloc, use-after-free
**Plain:** Memory that cleans itself up when the driver lets go of the device.
**Simple:** A hotel towel: you use it during your stay, and housekeeping collects it when you check out.

### mempool (reserved elements)
**Meaning:** A kernel object that keeps a minimum number of preallocated elements in reserve. mempool_alloc falls back to them when normal allocation fails, so I/O paths can keep making progress under memory pressure, provided elements are returned promptly.
**Usage:** "The writeback path needs a mempool, otherwise we deadlock: freeing memory requires allocating memory."
**Related:** kmem_cache_create, GFP flags, page reclaim (kswapd), bio
**Plain:** A small emergency stock of memory so essential work continues even when memory is nearly full.
**Simple:** The spare cash kept under the counter so the till can still give change when the bank is closed.

### CMA (Contiguous Memory Allocator)
**Meaning:** A mechanism that sets aside a region at boot from which large physically contiguous buffers can be allocated for devices without an IOMMU. Movable pages may use the region meanwhile and are migrated out when a device needs it.
**Usage:** "The camera buffer allocation fails, raise the CMA size on the kernel command line."
**Related:** DMA API, IOMMU, dma_alloc_coherent, memory fragmentation
**Plain:** Memory kept ready so a device that needs one big unbroken block can get it.
**Simple:** A parking strip others may use briefly, but must clear when the long bus arrives.

### OOM killer (out-of-memory killer)
**Meaning:** The kernel's last resort when memory can't be reclaimed: it scores processes, mainly by memory use and their oom_score_adj, and kills one. A driver leaking kernel memory can make it kill innocent programs, because that memory isn't charged to them.
**Usage:** "The OOM killer keeps shooting the database, but the leak is in the module, watch slabinfo."
**Related:** page reclaim (kswapd), cgroups (control groups), oom_score_adj, memory leak
**Plain:** When memory runs out completely, the system shuts down a program to keep the rest alive.
**Simple:** An overloaded boat where the heaviest bag goes overboard so that the boat stays afloat.

### page reclaim (kswapd)
**Meaning:** The kernel's process of freeing memory by dropping clean cache pages, writing back dirty ones and swapping anonymous pages. kswapd does it in the background, and allocations can reclaim directly. Drivers with caches can register a shrinker to take part.
**Usage:** "Allocating with GFP_KERNEL here can recurse into reclaim and call back into our own writeback."
**Related:** page cache, shrinker, swap, GFP flags
**Plain:** The system tidies memory in the background so there is free space when a program needs it.
**Simple:** A waiter clearing finished tables before the next guests arrive, not waiting until the room is full.

### memory zones (ZONE_DMA, ZONE_NORMAL)
**Meaning:** Divisions of physical memory by what can address or use them. ZONE_DMA and ZONE_DMA32 serve devices with limited address width, ZONE_NORMAL is ordinary memory. Which zones exist depends on the architecture, and drivers should set a DMA mask rather than pick zones.
**Usage:** "Don't slap GFP_DMA on it, set the DMA mask to 32 bits and use the DMA API."
**Related:** DMA mask, GFP flags, page allocator, DMA API
**Plain:** Memory is split into areas because some older or simpler devices can only reach part of it.
**Simple:** Shelves at different heights: a short helper can only use the lower ones.

### transparent huge pages (THP)
**Meaning:** A kernel feature that backs memory with large pages automatically, without program changes, to reduce TLB misses. Drivers walking user memory must be prepared for large mappings, and compaction to create them can add latency spikes.
**Usage:** "Latency spikes line up with compaction, try THP in madvise mode."
**Related:** hugetlbfs (huge pages), TLB, memory compaction, madvise
**Plain:** The system quietly uses bigger chunks of memory to save bookkeeping and gain speed.
**Simple:** Carrying one large box instead of many small bags, though sometimes you must first clear space for it.

### hugetlbfs (huge pages)
**Meaning:** The interface for explicitly reserved huge pages, set aside in a pool and mapped through hugetlbfs or mmap with MAP_HUGETLB. They aren't swapped, which suits databases and user-space packet processing such as DPDK.
**Usage:** "DPDK won't start until you reserve huge pages and mount hugetlbfs."
**Related:** transparent huge pages (THP), DPDK, TLB, MAP_HUGETLB
**Plain:** Large memory blocks that are reserved in advance for programs that ask for them.
**Simple:** Booking a long banquet table ahead of time, which stays yours and can't be split among walk-ins.
