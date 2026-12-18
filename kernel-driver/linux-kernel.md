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

### Debugfs (/sys/kernel/debug)
**Meaning:** A simple pseudo-filesystem used for debugging; typically mounted by developers for ad-hoc debugging.
**Usage:** Drivers expose debug files under /sys/kernel/debug, for example to dump register values.
**Related:** Debugging, Ad-Hoc, Developer Mount

### Netlink Socket
**Meaning:** A socket-based IPC mechanism that provides communication user space and kernel space; used for routing and network configuration.
**Usage:** Netlink is used by tools like ip route and ethtool to communicate with the kernel.
**Related:** User-Space, Routing, ethtool

### Workqueue
**Meaning:** A kernel mechanism for deferring work to a kernel thread; similar to work items in Windows.
**Usage:** Workqueues run deferred work that may sleep, such as loading firmware after an interrupt.
**Related:** Bottom Half, Interrupt Context, System Worker

### Kprobes (Kernel Probes)
**Meaning:** A dynamic kernel debugging mechanism that allows breaking into any kernel routine and collecting debugging information.
**Usage:** Kprobes can replace the first bytes of a function with a trap; execution continues after the probe.
**Related:** Dynamic Debugging, Trap, Function Entry

### jprobe
**Meaning:** A kprobe variant for function entry that was removed in Linux 4.15; use fprobe, ftrace or eBPF instead.
**Usage:** Old tutorials use jprobes, but current kernels no longer have them.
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
**Usage:** bpf_trace_printk writes to /sys/kernel/debug/tracing/trace_pipe, not to dmesg.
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
**Meaning:** A kernel debugging tool that lets gdb debug a running kernel, usually over a serial connection (kgdboc).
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

### Semaphore
**Meaning:** A synchronization primitive that can limit the number of concurrent users; similar to mutexes but with a count.
**Usage:** Semaphores are used for resource pooling and producer-consumer patterns.
**Related:** Resource Pooling, Producer-Consumer, Count

### RW Lock (Read-Write Lock)
**Meaning:** A lock that allows multiple readers or one writer; optimizes read-heavy workloads.
**Usage:** RW locks are used for data structures that are frequently read but infrequently written.
**Related:** Read-Heavy, Write-Light, Data Structure

### Completion Wait
**Meaning:** struct completion: a one-shot event that lets a thread wait until another context signals that work is done; similar to a KEVENT in Windows.
**Usage:** wait_for_completion() sleeps until another context calls complete().
**Related:** Async I/O, wait_queue_head, completion

### Wait Queue
**Meaning:** A kernel wait queue; processes can add themselves to the queue and be woken up later.
**Usage:** Wake up processes using wake_up_interruptible or wake_up.
**Related:** Process, Wake Up, Interruptible

### Task Structure
**Meaning:** task_struct: the kernel structure for a task, which is one thread; Windows splits this into ETHREAD and EPROCESS.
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
**Usage:** Drivers implement it in file_operations.unlocked_ioctl, plus compat_ioctl for 32-bit callers.
**Related:** Windows IOCTL, unlocked_ioctl, Device Control

### Poll Select
**Meaning:** A mechanism that allows a process to wait for events on a file descriptor; similar to WaitForMultipleObjects.
**Usage:** The poll and select system calls check file descriptor readiness.
**Related:** File Descriptor, Readiness, poll/select

### Skb (Socket Buffer)
**Meaning:** The kernel data structure that represents a network packet; similar to NET_BUFFER in Windows NDIS.
**Usage:** Skb contains the packet data, metadata, and pointers to network headers.
**Related:** Packet Data, Metadata, Network Headers

### Net Device
**Meaning:** The kernel structure that represents a network interface card; equivalent to the device object for networking.
**Usage:** The net_device structure includes the device name, address, and driver operations.
**Related:** Device Name, Address, Driver Operations

### NDO (Net Device Operations)
**Meaning:** A structure of function pointers for network device operations such as ndo_open, ndo_stop and ndo_start_xmit.
**Usage:** The driver sets net_device->netdev_ops to its net_device_ops structure.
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
**Meaning:** The Linux term for an interrupt raised by hardware and its immediate handler, which runs with local interrupts disabled and must not sleep.
**Usage:** Hard IRQ handlers typically defer work to softirqs or tasklets.
**Related:** Interrupt Line, Device Level, Top Half

### RCU (Read-Copy-Update)
**Meaning:** A synchronization pattern that allows readers to proceed without locks; writers copy data before replacing it. The old copy is freed only after a grace period, when no reader can still use it.
**Usage:** RCU is used extensively in the Linux kernel for linked list traversal without locking.
**Related:** Read Lock, Writer, Grace Period

### Kmemleak
**Meaning:** A kernel memory leak detector; it scans memory every few minutes or on demand and reports suspected leaks in /sys/kernel/debug/kmemleak.
**Usage:** Kmemleak helps identify memory leaks in LKMs and the kernel itself.
**Related:** Memory Leak, Detection, Boot/On-Demand

### Slab Allocator
**Meaning:** A kernel memory allocator that caches frequently allocated objects; similar to lookaside lists in Windows.
**Usage:** The slab allocator reduces fragmentation and improves allocation speed for common objects.
**Related:** Fragmentation, Allocation Speed, Common Objects

### DMA Buffer
**Meaning:** A buffer allocated for DMA operations; similar to MDLs in Windows.
**Usage:** Drivers allocate them with dma_alloc_coherent or map existing memory with dma_map_single.
**Related:** DMA, Memory Allocation, dma_alloc_coherent

### PCI Driver
**Meaning:** A driver for a PCI device, registered with pci_register_driver; similar to a Windows function driver for a PCI device.
**Usage:** Its probe function enables the device, requests its BARs and sets up interrupts.
**Related:** Device Enumeration, Resource Assignment, Configure
