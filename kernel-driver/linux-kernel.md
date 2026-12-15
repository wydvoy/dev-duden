### LKM (Loadable Kernel Module)
**Meaning:** A kernel object that can be loaded and unloaded at runtime; extends kernel functionality without rebooting.
**Usage:** LKMs are typically built as .ko files and inserted with insmod or modprobe.
**Related:** Module Parameters, Init Function, Exit Function

### Syscall (System Call)
**Meaning:** A programmatic way for user-mode code to request a service from the kernel; entry point via interrupt or syscall instruction.
**Usage:** The read syscall invokes kernel functions to read from a file descriptor.
**Related:** User-Mode, Kernel Entry, File Descriptor

### Procfs (/proc)
**Meaning:** A pseudo-filesystem that provides an interface to kernel data structures; read-only for most users.
**Usage:** The /proc/stat file provides system-wide statistics; /proc/meminfo shows memory info.
**Related:** System Statistics, /proc/stat, /proc/meminfo

### Sysfs (/sys)
**Meaning:** A pseudo-filesystem that exports kernel devices and drivers; allows dynamic modification of device attributes.
**Usage:** The /sys/class/net/eth0/address file shows the MAC address of the network interface.
**Related:** Device Attributes, /sys/class, MAC Address

### Debugfs (/debugfs)
**Meaning:** A simple pseudo-filesystem used for debugging; typically mounted by developers for ad-hoc debugging.
**Usage:** The /debugfs directory can be used to read register values or trigger kernel functions.
**Related:** Debugging, Ad-Hoc, Developer Mount

### Netlink Socket
**Meaning:** A socket-based IPC mechanism that provides communication user space and kernel space; used for routing and network configuration.
**Usage:** Netlink is used by tools like ip route and ethtool to communicate with the kernel.
**Related:** User-Space, Routing, ethtool

### Ioctl (Input/Output Control)
**Meaning:** A system call used to send device-specific commands to a device driver; often with struct arguments.
**Usage:** The FIODETACH ioctl detaches a device from the kernel.
**Related:** Device Driver, Struct Arguments, FIODETACH

### Workqueue
**Meaning:** A kernel mechanism for deferring work to a kernel thread; similar to work items in Windows.
**Usage:** Workqueues are used to process network packets or filesystem operations outside of interrupt context.
**Related:** Bottom Half, Interrupt Context, System Worker

### Kprobes (Kernel Probes)
**Meaning:** A dynamic kernel debugging mechanism that allows breaking into any kernel routine and collecting debugging information.
**Usage:** Kprobes can replace the first bytes of a function with a trap; execution continues after the probe.
**Related:** Dynamic Debugging, Trap, Function Entry

### jprobe
**Meaning:** A type of kprobe that specifically probes the entry point of a function; captures registers at entry.
**Usage:** jprobe saves the caller's registers and executes a handler; restores state and returns.
**Related:** Kprobes, Function Entry, Register Capture

### Kretprobe
**Meaning:** A type of kprobe that probes the return point of a function; captures return value and registers.
**Usage:** kretprobe runs when the function returns; can modify the return value.
**Related:** Kprobes, Function Return, Return Value

### eBPF (Extended Berkeley Packet Filter)
**Meaning:** A sandboxed virtual machine in the kernel that allows running sandboxed programs; used for tracing, networking, and security.
**Usage:** eBPF programs can hook into kernel functions without modifying kernel code.
**Related:** Sandbox, Tracing, Networking, Security

### bpf_trace_printk
**Meaning:** An eBPF helper that prints to the kernel log; used for debugging eBPF programs.
**Usage:** bpf_trace_printk outputs formatted text to dmesg for analysis.
**Related:** eBPF, dmesg, Debug Output

### Oops
**Meaning:** A kernel error message that indicates a bug; the kernel continues running but may be in an inconsistent state.
**Usage:** An oops often includes a register dump and call trace; similar to a user-mode exception.
**Related:** Bug, Register Dump, Call Trace

### Kernel Panic
**Meaning:** A fatal kernel error that stops all processing; equivalent to a BSOD on Windows.
**Usage:** Kernel panic includes an error message and a register dump; requires reboot to recover.
**Related:** Fatal Error, Register Dump, Reboot Required

### KGDB (Kernel GNU Debugger)
**Meaning:** A kernel debugging tool that allows debugging a running kernel via a serial connection or network.
**Usage:** KGDB can set breakpoints, single-step, and inspect memory in a live kernel.
**Related:** Debugging, Live Kernel, Serial/Network

### Module Parameters
**Meaning:** Parameters that can be passed to an LKM at load time; defined with module_param in the source.
**Usage:** Module parameters are readable via /sys/module/<module>/parameters.
**Related:** Load Time, /sys/module, Parameter Value

### Init Function
**Meaning:** The function called when an LKM is loaded; equivalent to DriverEntry in Windows.
**Usage:** The init function registers device drivers, allocates resources, and creates sysfs entries.
**Related:** DriverEntry, Resource Allocation, Sysfs Entries

### Exit Function
**Meaning:** The function called when an LKM is unloaded; equivalent to DriverUnload in Windows.
**Usage:** The exit function frees resources, removes sysfs entries, and deregisters drivers.
**Related:** DriverUnload, Resource Free, Sysfs Removal

### Reference Count
**Meaning:** The count of references to a kernel object; when it reaches zero, the object is freed.
**Usage:** The module reference count prevents the module from being unloaded while in use.
**Related:** Module Loading, Unloading, Object Free

### Atomic Operation
**Meaning:** An operation that completes without interruption; used for reference counting and lock-free data structures.
**Usage:** Atomic operations are provided by the kernel's atomic API; include atomic_inc and atomic_dec.
**Related:** Reference Count, Lock-Free, atomic_inc

### Spinlock (Linux)
**Meaning:** A synchronization primitive that busy-waits; similar to Windows spinlocks; IRQL must be considered.
**Usage:** Spinlocks are acquired with spin_lock_irqsave and released with spin_unlock_irqrestore.
**Related:** IRQL, Interrupt Context, spin_lock_irqsave

### Mutex (Linux)
**Meaning:** A sleeping mutual exclusion lock; can block and schedule; similar to Windows mutexes.
**Usage:** Mutexes should be used at PASSIVE_IRQ; cannot be used in interrupt context.
**Related:** PASSIVE_LEVEL, Block, Schedule

### Semaphore
**Meaning:** A synchronization primitive that can limit the number of concurrent users; similar to mutexes but with a count.
**Usage:** Semaphores are used for resource pooling and producer-consumer patterns.
**Related:** Resource Pooling, Producer-Consumer, Count

### RW Lock (Read-Write Lock)
**Meaning:** A lock that allows multiple readers or one writer; optimizes read-heavy workloads.
**Usage:** RW locks are used for data structures that are frequently read but infrequently written.
**Related:** Read-Heavy, Write-Light, Data Structure

### Completion Wait
**Meaning:** A mechanism that waits for a completion event; similar to I/O completion routines in Windows.
**Usage:** Completion waits are used for async I/O operations; wait_queue_head and completion structures.
**Related:** Async I/O, wait_queue_head, completion

### Wait Queue
**Meaning:** A kernel wait queue; processes can add themselves to the queue and be woken up later.
**Usage:** Wake up processes using wake_up_interruptible or wake_up.
**Related:** Process, Wake Up, Interruptible

### Task Structure
**Meaning:** The kernel data structure that represents a process; equivalent to EPROCESS in Windows.
**Usage:** The task structure includes process state, credentials, and file descriptors.
**Related:** Process, EPROCESS, Credentials

### File System Superblock
**Meaning:** The kernel data structure that represents a mounted file system; similar to the device object in Windows.
**Usage:** The superblock contains metadata about the file system; operations are performed via superblock pointers.
**Related:** Mounted File System, Metadata, Superblock Pointers

### Inode
**Meaning:** The kernel data structure that represents a file or directory; contains metadata and pointers to data blocks.
**Usage:** Each file has a unique inode number; operations are performed via the inode.
**Related:** File, Unique Number, Metadata

### File Operations
**Meaning:** A structure of function pointers that implement file operations (open, read, write, release).
**Usage:** The file_operations structure is registered with the file system; called when a user opens the file.
**Related:** open, read, write, release, Registration

### IOCTL in Linux
**Meaning:** An interface for device-specific input/output control; similar to Windows IOCTL.
**Usage:** The unprotected ioctl uses the file_operations.unlocked_ioctl handler.
**Related:** Windows IOCTL, unlocked_ioctl, Device Control

### Poll Select
**Meaning:** A mechanism that allows a process to wait for events on a file descriptor; similar to WaitForMultipleObjects.
**Usage:** The poll and select system calls check file descriptor readiness.
**Related:** File Descriptor, Readiness, poll/select

### Skb (Socket Buffer)
**Meaning:** The kernel data structure that represents a network packet; similar to MDLs in Windows networking.
**Usage:** Skb contains the packet data, metadata, and pointers to network headers.
**Related:** Packet Data, Metadata, Network Headers

### Net Device
**Meaning:** The kernel structure that represents a network interface card; equivalent to the device object for networking.
**Usage:** The net_device structure includes the device name, address, and driver operations.
**Related:** Device Name, Address, Driver Operations

### NDO (Net Device Operations)
**Meaning:** A structure of function pointers for network device operations (open, stop, hard start xmit).
**Usage:** The net_operations structure is registered with the net_device; called by the networking subsystem.
**Related:** net_device, Networking, Function Pointers

### Timer List
**Meaning:** A kernel timer mechanism; similar to DPCs and timer objects in Windows.
**Usage:** Timer lists are used for scheduled work; add_timer and mod_timer functions.
**Related:** Scheduled Work, add_timer, mod_timer

### Tasklet
**Meaning:** A deferred function that runs at softirq level; similar to DPCs in Windows.
**Usage:** Tasklets are scheduled with tasklet_schedule and run in interrupt context.
**Related:** Softirq, Interrupt Context, Scheduled

### Softirq
**Meaning:** A software interrupt that is deferred from the hard IRQ handler; similar to DPCs in Windows.
**Usage:** Softirqs are used for bottom-half processing; include NET softirq for network processing.
**Related:** Bottom Half, NET softirq, Network Processing

### Hard IRQ
**Meaning:** The physical interrupt line driven by hardware; handler runs at the device's interrupt level.
**Usage:** Hard IRQ handlers typically defer work to softirqs or tasklets.
**Related:** Interrupt Line, Device Level, Top Half

### Work Queue
**Meaning:** A kernel mechanism for deferring work to a kernel thread; similar to work items in Windows.
**Usage:** Workqueues are used to process network packets or filesystem operations outside of interrupt context.
**Related:** Bottom Half, Interrupt Context, System Worker

### RCU (Read-Copy-Update)
**Meaning:** A synchronization pattern that allows readers to proceed without locks; writers copy data before replacing it.
**Usage:** RCU is used extensively in the Linux kernel for linked list traversal without locking.
**Related:** Read Lock, Writer, Grace Period

### Kmemleak
**Meaning:** A kernel memory leak detector; tracks allocations and reports leaks at boot or on demand.
**Usage:** Kmemleak helps identify memory leaks in LKMs and the kernel itself.
**Related:** Memory Leak, Detection, Boot/On-Demand

### Slab Allocator
**Meaning:** A kernel memory allocator that caches frequently allocated objects; similar to lookaside lists in Windows.
**Usage:** The slab allocator reduces fragmentation and improves allocation speed for common objects.
**Related:** Fragmentation, Allocation Speed, Common Objects

### DMA Buffer
**Meaning:** A buffer allocated for DMA operations; similar to MDLs in Windows.
**Usage:** DMA buffers are allocated with dma_alloc_coherent or get_dma_buf.
**Related:** DMA, Memory Allocation, dma_alloc_coherent

### IOMMU
**Meaning:** A hardware unit that provides isolation for DMA devices; similar to Windows IOMMU.
**Usage:** The IOMMU protects against device DMA attacks; manages DMA mapping and unmapping.
**Related:** Device Isolation, DMA Mapping, VT-d

### PCI Driver
**Meaning:** A driver that manages PCI devices; similar to Windows PCI bus drivers.
**Usage:** PCI drivers probe for devices, assign resources, and configure the device.
**Related:** Device Enumeration, Resource Assignment, Configure

### Module Initstate
**Meaning:** The initial state of a loaded module; used to track whether the module is initialized.
**Usage:** The module initstate is tracked in the module structure; prevents double init.
**Related:** Module Structure, Initialization, Double Init Prevention**