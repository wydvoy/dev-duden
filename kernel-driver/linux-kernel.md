### LKM (Loadable Kernel Module)
**Meaning:** A kernel object that can be loaded and unloaded at runtime; extends kernel functionality without rebooting.
**Usage:** LKMs are typically built as .ko files and inserted with insmod or modprobe.
**Related:** Module Parameters, Init Function, Exit Function
**Plain:** A piece of kernel code that can be added to or removed from a running system, adding features without restarting the computer.
**Simple:** Snapping a new lens onto a camera while it stays switched on.

### Syscall (System Call)
**Meaning:** A programmatic way for user-mode code to request a service from the kernel; entry point via interrupt or syscall instruction.
**Usage:** The read syscall invokes kernel functions to read from a file descriptor.
**Related:** User-Mode, Kernel Entry, File Descriptor
**Plain:** A program asks the operating system's core to do something it isn't allowed to do directly, such as reading a file, using a special processor instruction.
**Simple:** At a bank, you hand a slip to the teller, who goes into the vault for you.

### Procfs (/proc)
**Meaning:** A pseudo-filesystem that provides an interface to kernel data structures; read-only for most users.
**Usage:** The /proc/stat file provides system-wide statistics; /proc/meminfo shows memory info.
**Related:** System Statistics, /proc/stat, /proc/meminfo
**Plain:** A pretend folder of files that the system creates on the fly, showing the kernel's internal information as readable text. Most users can only read it.
**Simple:** A car dashboard showing speed, fuel and temperature: you can look, but not change them.

### Sysfs (/sys)
**Meaning:** A pseudo-filesystem that exports kernel devices and drivers; allows dynamic modification of device attributes.
**Usage:** The /sys/class/net/eth0/address file shows the MAC address of the network interface.
**Related:** Device Attributes, /sys/class, MAC Address
**Plain:** A pretend folder of files that lists the computer's devices and drivers, letting you read device settings and change some of them while running.
**Simple:** A thermostat display shows the room temperature, and you can turn the dial to change it.

### Debugfs (/sys/kernel/debug)
**Meaning:** A simple pseudo-filesystem used for debugging; typically mounted by developers for ad-hoc debugging.
**Usage:** Drivers expose debug files under /sys/kernel/debug, for example to dump register values.
**Related:** Debugging, Ad-Hoc, Developer Mount
**Plain:** A simple pretend folder that developers use to peek inside drivers while fixing problems, with no fixed rules about what files it contains.
**Simple:** A mechanic plugs a tablet under the hood and reads raw engine numbers while hunting a fault.

### Netlink Socket
**Meaning:** A socket-based IPC mechanism that provides communication user space and kernel space; used for routing and network configuration.
**Usage:** Netlink is used by tools like ip route and ethtool to communicate with the kernel.
**Related:** User-Space, Routing, ethtool
**Plain:** A message channel between regular programs and the operating system's core, used for tasks like setting up network routes and settings.
**Simple:** A walkie-talkie between a pilot and the control tower, used to ask for and confirm flight paths.

### Workqueue
**Meaning:** A kernel mechanism for deferring work to a kernel thread; similar to work items in Windows.
**Usage:** Workqueues run deferred work that may sleep, such as loading firmware after an interrupt.
**Related:** Bottom Half, Interrupt Context, System Worker
**Plain:** A Linux tool that hands postponed work to a kernel helper thread, where it can wait or sleep if needed. Windows work items play a similar role.
**Simple:** You leave a job on the to-do board, and a helper picks it up later, even if it takes hours.

### Kprobes (Kernel Probes)
**Meaning:** A dynamic kernel debugging mechanism that allows breaking into any kernel routine and collecting debugging information.
**Usage:** Kprobes can replace the first bytes of a function with a trap; execution continues after the probe.
**Related:** Dynamic Debugging, Trap, Function Entry
**Plain:** A Linux debugging tool that can stop at almost any kernel function while it runs, collect information, then let the function continue.
**Simple:** A traffic officer briefly flags each car at a checkpoint, notes its plate, then waves it on.

### jprobe
**Meaning:** A kprobe variant for function entry that was removed in Linux 4.15; use fprobe, ftrace or eBPF instead.
**Usage:** Old tutorials use jprobes, but current kernels no longer have them.
**Related:** Kprobes, Function Entry, Register Capture
**Plain:** An older kind of kernel probe that triggered on entering a function. It was removed from Linux, and newer tracing tools replace it.
**Simple:** An old recipe calls for a gadget the store stopped selling, so you use the newer one instead.

### Kretprobe
**Meaning:** A type of kprobe that probes the return point of a function; captures return value and registers.
**Usage:** kretprobe runs when the function returns; can modify the return value.
**Related:** Kprobes, Function Return, Return Value
**Plain:** A kretprobe is a hook the operating system's core (the kernel) runs when a chosen function finishes. It records the value the function hands back and the processor's working values at that moment.
**Simple:** Every time a vending machine drops a snack, a camera snaps what came out. You see each result without opening the machine.

### eBPF (Extended Berkeley Packet Filter)
**Meaning:** A sandboxed virtual machine in the kernel that allows running sandboxed programs; used for tracing, networking, and security.
**Usage:** eBPF programs can hook into kernel functions without modifying kernel code.
**Related:** Sandbox, Tracing, Networking, Security
**Plain:** eBPF lets small, checked programs run inside the operating system's core (the kernel) in a walled-off space. They are used to watch activity, handle network traffic and enforce security rules.
**Simple:** A museum lets visitors attach approved sensors to exhibits. The sensors report what happens, but a guard checks each one first so nothing gets damaged.

### bpf_trace_printk
**Meaning:** An eBPF helper that prints to the kernel log; used for debugging eBPF programs.
**Usage:** bpf_trace_printk writes to /sys/kernel/debug/tracing/trace_pipe, not to dmesg.
**Related:** eBPF, dmesg, Debug Output
**Plain:** bpf_trace_printk is a helper that lets an eBPF program (a small program running inside the operating system's core) write text messages to a kernel log, so developers can follow what it is doing while fixing bugs.
**Simple:** A robot inside a sealed factory can't talk to you, so it scribbles notes on a whiteboard you can read through the window.

### Oops
**Meaning:** A kernel error message that indicates a bug; the kernel continues running but may be in an inconsistent state.
**Usage:** An oops often includes a register dump and call trace; similar to a user-mode exception.
**Related:** Bug, Register Dump, Call Trace
**Plain:** An oops is an error message the operating system's core (the kernel) prints when it hits a bug. The kernel keeps running afterward, but some of its data may now be inconsistent.
**Simple:** A cashier drops a stack of receipts, notes the mistake, and keeps serving customers, though some totals might now be wrong.

### Kernel Panic
**Meaning:** A fatal kernel error that stops all processing; equivalent to a BSOD on Windows.
**Usage:** Kernel panic includes an error message and a register dump; requires reboot to recover.
**Related:** Fatal Error, Register Dump, Reboot Required
**Plain:** A kernel panic is a fatal error in the operating system's core (the kernel). All processing stops and the computer must restart; it is Linux's version of Windows' blue screen.
**Simple:** The game freezes completely with an error screen. Nothing responds until you switch the console off and on again.

### KGDB (Kernel GNU Debugger)
**Meaning:** A kernel debugging tool that lets gdb debug a running kernel, usually over a serial connection (kgdboc).
**Usage:** KGDB can set breakpoints, single-step, and inspect memory in a live kernel.
**Related:** Debugging, Live Kernel, Serial/Network
**Plain:** KGDB lets the gdb debugger examine and control a running operating system core (the kernel) from another computer, usually connected by a serial cable.
**Simple:** A mechanic plugs a laptop into a car while it drives, pausing it, checking each part, then letting it move one step at a time.

### Module Parameters
**Meaning:** Parameters that can be passed to an LKM at load time; defined with module_param in the source.
**Usage:** Module parameters are readable via /sys/module/<module>/parameters.
**Related:** Load Time, /sys/module, Parameter Value
**Plain:** Module parameters are settings you hand to a loadable kernel module (an add-on to the operating system's core) when it is loaded. The module's code declares them with module_param.
**Simple:** When you install a new printer add-on, you pick the paper size right then, and it uses that choice from the start.

### Init Function
**Meaning:** The function called when an LKM is loaded; equivalent to DriverEntry in Windows.
**Usage:** The init function registers device drivers, allocates resources, and creates sysfs entries.
**Related:** DriverEntry, Resource Allocation, Sysfs Entries
**Plain:** The init function is the code that runs when a loadable kernel module (an add-on to the operating system's core) is loaded. It plays the same role as DriverEntry on Windows.
**Simple:** When a new employee arrives, they first set up their desk, log in and introduce themselves before doing any real work.

### Exit Function
**Meaning:** The function called when an LKM is unloaded; equivalent to DriverUnload in Windows.
**Usage:** The exit function frees resources, removes sysfs entries, and deregisters drivers.
**Related:** DriverUnload, Resource Free, Sysfs Removal
**Plain:** The exit function is the code that runs when a loadable kernel module (an add-on to the operating system's core) is removed. It plays the same role as DriverUnload on Windows.
**Simple:** Before leaving a rented apartment, you take your belongings, return the keys and cancel the mail.

### Reference Count
**Meaning:** The count of references to a kernel object; when it reaches zero, the object is freed.
**Usage:** The module reference count prevents the module from being unloaded while in use.
**Related:** Module Loading, Unloading, Object Free
**Plain:** A reference count tracks how many parts of the operating system's core are using an object. Each user raises the count and lowers it when done; at zero, the object is freed.
**Simple:** A library book has a sign-out sheet. When the last borrower returns it and no names remain, the book goes back on the shelf.

### Atomic Operation
**Meaning:** An operation that completes without interruption; used for reference counting and lock-free data structures.
**Usage:** Atomic operations are provided by the kernel's atomic API; include atomic_inc and atomic_dec.
**Related:** Reference Count, Lock-Free, atomic_inc
**Plain:** An atomic operation finishes as one step that nothing else can interrupt halfway. The kernel uses them for counting references and for shared data that is changed without locks.
**Simple:** Two people tap the same counter clicker at once. Each click is counted fully, so no tap gets lost between them.

### Semaphore
**Meaning:** A synchronization primitive that can limit the number of concurrent users; similar to mutexes but with a count.
**Usage:** Semaphores are used for resource pooling and producer-consumer patterns.
**Related:** Resource Pooling, Producer-Consumer, Count
**Plain:** A semaphore is a coordination tool that holds a count, letting up to that many threads use a resource at the same time. A mutex is like a semaphore that allows only one.
**Simple:** A parking garage shows five free spaces. Each car entering drops the sign by one; at zero, the next car waits at the gate.

### RW Lock (Read-Write Lock)
**Meaning:** A lock that allows multiple readers or one writer; optimizes read-heavy workloads.
**Usage:** RW locks are used for data structures that are frequently read but infrequently written.
**Related:** Read-Heavy, Write-Light, Data Structure
**Plain:** A read-write lock lets many threads read shared data at once, but gives a writer sole access. This speeds up data that is read often and changed rarely.
**Simple:** Many people can read a shop's posted menu together, but when staff rewrite it, everyone waits until the new menu is up.

### Completion Wait
**Meaning:** struct completion: a one-shot event that lets a thread wait until another context signals that work is done; similar to a KEVENT in Windows.
**Usage:** wait_for_completion() sleeps until another context calls complete().
**Related:** Async I/O, wait_queue_head, completion
**Plain:** A completion is a one-time signal in the kernel. One thread sleeps waiting on it, and another part of the code marks it done, which wakes the waiting thread.
**Simple:** You wait by the oven until the timer dings. Once it rings, you know the bread is ready and get up.

### Wait Queue
**Meaning:** A kernel wait queue; processes can add themselves to the queue and be woken up later.
**Usage:** Wake up processes using wake_up_interruptible or wake_up.
**Related:** Process, Wake Up, Interruptible
**Plain:** A wait queue is a list where processes put themselves to sleep while waiting for something. When that thing happens, the kernel wakes the processes on the list.
**Simple:** Diners leave their names on a restaurant waitlist and sit down. When a table frees up, the host calls them.

### Task Structure
**Meaning:** task_struct: the kernel structure for a task, which is one thread; Windows splits this into ETHREAD and EPROCESS.
**Usage:** The task structure includes process state, credentials, and file descriptors.
**Related:** Process, EPROCESS, Credentials
**Plain:** task_struct is the record the Linux kernel keeps for each task, meaning one thread, holding details like its state, permissions and open files. Windows splits this into two records.
**Simple:** A school keeps one file card per student, listing their class, permissions and borrowed books, so staff can check everything in one place.

### File System Superblock
**Meaning:** The kernel data structure that represents a mounted file system; similar to the device object in Windows.
**Usage:** The superblock contains metadata about the file system; operations are performed via superblock pointers.
**Related:** Mounted File System, Metadata, Superblock Pointers
**Plain:** The superblock is the kernel's record for a mounted file system (a storage area the computer has attached). It holds facts about that file system and links to its operations.
**Simple:** Each bookshelf has a label card saying how big it is, what's on it and the rules for adding books.

### Inode
**Meaning:** The kernel data structure that represents a file or directory; contains metadata and pointers to data blocks.
**Usage:** Each file has a unique inode number; operations are performed via the inode.
**Related:** File, Unique Number, Metadata
**Plain:** An inode is the kernel's record for one file or folder. It stores facts like size, owner and permissions, plus pointers to where the file's actual contents are kept.
**Simple:** A library catalog card lists a book's author, size and exact shelf spot, but the story itself sits on that shelf.

### File Operations
**Meaning:** A structure of function pointers that implement file operations (open, read, write, release).
**Usage:** The file_operations structure is registered with the file system; called when a user opens the file.
**Related:** open, read, release, Registration
**Plain:** File operations is a table of functions a driver fills in to say what happens when a program opens, reads, writes or closes its file.
**Simple:** A coffee machine has four buttons: start, pour, refill, stop. Each machine model wires its own action behind each button.

### IOCTL in Linux
**Meaning:** An interface for device-specific input/output control; similar to Windows IOCTL.
**Usage:** Drivers implement it in file_operations.unlocked_ioctl, plus compat_ioctl for 32-bit callers.
**Related:** Windows IOCTL, unlocked_ioctl, Device Control
**Plain:** ioctl is a channel programs use to send device-specific commands to a driver, beyond plain reading and writing. Linux's version works much like Windows' IOCTL.
**Simple:** Besides play and pause, a TV remote has a special button that only this TV understands, like switching to its own picture mode.

### Poll Select
**Meaning:** A mechanism that allows a process to wait for events on a file descriptor; similar to WaitForMultipleObjects.
**Usage:** The poll and select system calls check file descriptor readiness.
**Related:** File Descriptor, Readiness, poll/select
**Plain:** Poll and select let a program wait on several files or connections at once and learn which one is ready. They are similar to WaitForMultipleObjects on Windows.
**Simple:** A waiter watches several tables at once and walks over only to the one where someone raises a hand.

### Skb (Socket Buffer)
**Meaning:** The kernel data structure that represents a network packet; similar to NET_BUFFER in Windows NDIS.
**Usage:** Skb contains the packet data, metadata, and pointers to network headers.
**Related:** Packet Data, Metadata, Network Headers
**Plain:** An skb is the Linux kernel's record for one network packet (a small chunk of data sent over a network). It holds the data, details about it, and markers for its address sections.
**Simple:** A parcel at the post office has the item inside, a shipping label, and tags showing where each address section starts.

### Net Device
**Meaning:** The kernel structure that represents a network interface card; equivalent to the device object for networking.
**Usage:** The net_device structure includes the device name, address, and driver operations.
**Related:** Device Name, Address, Driver Operations
**Plain:** net_device is the kernel's record for one network interface, such as a network card. It holds the device's name, its address and the driver's functions.
**Simple:** Each mailbox on a street has a name plate, an address, and instructions for how mail goes in and out.

### NDO (Net Device Operations)
**Meaning:** A structure of function pointers for network device operations such as ndo_open, ndo_stop and ndo_start_xmit.
**Usage:** The driver sets net_device->netdev_ops to its net_device_ops structure.
**Related:** net_device, Networking, Function Pointers
**Plain:** net_device_ops is a table of functions a network driver fills in, such as what to do to open the device, stop it, or send a packet.
**Simple:** A radio has buttons for on, off and transmit. Each radio maker decides what happens inside when you press each one.

### Timer List
**Meaning:** A kernel timer mechanism; similar to DPCs and timer objects in Windows.
**Usage:** Timer lists are used for scheduled work; add_timer and mod_timer functions.
**Related:** Scheduled Work, add_timer, mod_timer
**Plain:** A timer list is the Linux kernel's way of running a function at a later time. Windows offers similar timer tools.
**Simple:** You set a kitchen timer for later. When it rings, you take the cake out, while doing other things meanwhile.

### Tasklet
**Meaning:** A deferred function that runs at softirq level; similar to DPCs in Windows.
**Usage:** Tasklets are scheduled with tasklet_schedule and run in interrupt context.
**Related:** Softirq, Interrupt Context, Scheduled
**Plain:** A tasklet is a function the kernel puts off running until shortly after an interrupt (an urgent hardware signal) is handled. It runs in a quick, deferred stage similar to Windows DPCs.
**Simple:** A receptionist quickly jots a caller's message, then files and sends it out a few minutes later when free.

### Softirq
**Meaning:** A software interrupt that is deferred from the hard IRQ handler; similar to DPCs in Windows.
**Usage:** Softirqs are used for bottom-half processing; include NET softirq for network processing.
**Related:** Bottom Half, NET softirq, Network Processing
**Plain:** A softirq is work the kernel postpones from the urgent part of handling a hardware signal and runs soon after. Processing incoming network data is a common use.
**Simple:** A doorbell rings; you grab the package fast and close the door. Unpacking it happens a moment later.

### Hard IRQ
**Meaning:** The Linux term for an interrupt raised by hardware and its immediate handler, which runs with local interrupts disabled and must not sleep.
**Usage:** Hard IRQ handlers typically defer work to softirqs or tasklets.
**Related:** Interrupt Line, Device Level, Top Half
**Plain:** A hard IRQ is a signal raised by hardware plus the code that answers it right away. That code runs with other signals blocked on its processor and must never pause to wait.
**Simple:** A smoke alarm goes off. You must silence it immediately and cannot stop for a coffee in between.

### RCU (Read-Copy-Update)
**Meaning:** A synchronization pattern that allows readers to proceed without locks; writers copy data before replacing it. The old copy is freed only after a grace period, when no reader can still use it.
**Usage:** RCU is used extensively in the Linux kernel for linked list traversal without locking.
**Related:** Read Lock, Writer, Grace Period
**Plain:** RCU lets readers access shared data without locking. A writer makes a copy, changes it and swaps it in; the old copy is freed only once no reader can still be using it.
**Simple:** A café prints a new menu and swaps it in. Old menus are collected only after every diner reading one has finished.

### Kmemleak
**Meaning:** A kernel memory leak detector; it scans memory every few minutes or on demand and reports suspected leaks in /sys/kernel/debug/kmemleak.
**Usage:** Kmemleak helps identify memory leaks in LKMs and the kernel itself.
**Related:** Memory Leak, Detection, Boot/On-Demand
**Plain:** Kmemleak is a detector in the Linux kernel that scans memory, on a schedule or on request, and reports blocks that look allocated but forgotten (memory leaks).
**Simple:** A hotel manager checks rooms periodically and flags ones still booked although no guest has a key anymore.

### Slab Allocator
**Meaning:** A kernel memory allocator that caches frequently allocated objects; similar to lookaside lists in Windows.
**Usage:** The slab allocator reduces fragmentation and improves allocation speed for common objects.
**Related:** Fragmentation, Allocation Speed, Common Objects
**Plain:** The slab allocator keeps ready-made blocks of memory for object types the kernel creates often, so each request is faster. Windows lookaside lists work similarly.
**Simple:** A sandwich shop pre-cuts bread slices in the size it uses most, so each order is made faster.

### DMA Buffer
**Meaning:** A buffer allocated for DMA operations; similar to MDLs in Windows.
**Usage:** Drivers allocate them with dma_alloc_coherent or map existing memory with dma_map_single.
**Related:** DMA, Memory Allocation, dma_alloc_coherent
**Plain:** A DMA buffer is memory set aside so a device can read or write it directly, without the processor copying each byte. Drivers allocate it or map existing memory for it.
**Simple:** A delivery driver drops boxes straight into a garage bay instead of handing each item to the homeowner.

### PCI Driver
**Meaning:** A driver for a PCI device, registered with pci_register_driver; similar to a Windows function driver for a PCI device.
**Usage:** Its probe function enables the device, requests its BARs and sets up interrupts.
**Related:** Device Enumeration, Resource Assignment, Configure
**Plain:** A PCI driver controls a device plugged into a computer's PCI slot (a common connector for expansion cards). It registers with the kernel and sets the device up when found.
**Simple:** When you plug a new graphics card in, its helper program wakes, recognizes the card, and gets it ready to use.

### block device
**Meaning:** A device, such as a disk or SSD, that the kernel accesses in fixed-size blocks through a buffered, randomly addressable interface, usually via the page cache and an I/O scheduler. File systems are mounted on block devices.
**Usage:** "The NVMe drive shows up as a block device, /dev/nvme0n1, before you partition it."
**Related:** character device, Inode, File System Superblock, device driver
**Plain:** A storage device, like a hard drive, that the system reads and writes in fixed-size chunks at any position.
**Simple:** A book where you can open any page directly, instead of reading from the start.

### character device (char device)
**Meaning:** A device the kernel exposes as a stream of bytes through a /dev node, implementing file operations like open, read, write and ioctl without block-level caching. Serial ports, terminals and many custom drivers are char devices.
**Usage:** "Register a character device so user space can talk to the sensor through /dev/sensor0 and ioctl."
**Related:** block device, File Operations, IOCTL in Linux, device driver
**Plain:** A device that programs talk to as a simple flow of bytes, like a keyboard or serial cable, through a special file.
**Simple:** A conveyor belt delivering letters one at a time, rather than a filing cabinet you can open anywhere.

### copy_to_user / copy_from_user
**Meaning:** Linux kernel helpers that safely copy data between kernel memory and a user-space pointer, checking that the address is valid and handling page faults. They return the number of bytes that could not be copied.
**Usage:** "Never dereference the user pointer directly in the ioctl; use copy_from_user and check the return."
**Related:** kernel space vs user space, IOCTL in Linux, Syscall (System Call), access violation
**Plain:** Special kernel functions for safely passing data between a running program and the core of the operating system.
**Simple:** A bank teller checking a slip is genuine before passing cash through the window.

### device driver
**Meaning:** Software that lets an operating system control a specific hardware device, translating generic OS requests into device-specific register accesses, interrupts and DMA. Drivers usually run in kernel mode, so bugs can crash the whole system.
**Usage:** "The new webcam needs a device driver before the OS will list it."
**Related:** LKM (Loadable Kernel Module), WDM (Windows Driver Model), hardware register, kernel mode
**Plain:** A small program that teaches the computer how to talk to a specific piece of hardware, such as a printer or graphics card.
**Simple:** An interpreter who translates between a tourist and a local shopkeeper.

### ftrace (function tracer)
**Meaning:** The Linux kernel's built-in tracing framework, controlled through tracefs, that can record function calls, function graphs, latencies and tracepoint events with low overhead. Tools like trace-cmd and perf build on it.
**Usage:** "Turn on the function_graph tracer in ftrace to see where the driver spends time on resume."
**Related:** Kprobes (Kernel Probes), eBPF (Extended Berkeley Packet Filter), tracing tool, profiler
**Plain:** A tool built into Linux that records which internal functions run and how long they take, to diagnose slow or odd behaviour.
**Simple:** A flight recorder logging every action the pilot takes during a trip.

### insmod / modprobe / rmmod / lsmod
**Meaning:** Linux commands for kernel modules: insmod loads a .ko file, modprobe loads a module by name and resolves its dependencies, rmmod unloads one, and lsmod lists what is loaded.
**Usage:** "Use modprobe, not insmod, so it pulls in the crypto module our driver depends on."
**Related:** LKM (Loadable Kernel Module), Module Parameters, device driver, Init Function
**Plain:** Commands for adding, removing and listing optional add-on pieces of the Linux core while the system keeps running.
**Simple:** Like plugging in, unplugging and listing the attachments on a food processor.

### KASAN (Kernel Address Sanitizer)
**Meaning:** A Linux kernel debugging feature that instruments memory accesses to detect out-of-bounds reads and writes and use-after-free bugs at runtime, printing a detailed report with stack traces. It adds notable memory and CPU overhead, so it is used in test builds.
**Usage:** "Enable KASAN in the test kernel; it'll catch the use-after-free in the driver's close path."
**Related:** sanitizer, use-after-free, Kmemleak, memory corruption
**Plain:** KASAN (Kernel Address Sanitizer) is a checking mode for Linux that catches the system core touching memory it shouldn't, and reports exactly where it happened.
**Simple:** A shop alarm that beeps the moment someone reaches into a shelf they shouldn't.

### Kconfig / menuconfig (.config)
**Meaning:** The Linux kernel's build configuration system: Kconfig files declare options and dependencies, tools like menuconfig present them, and the chosen values are saved in .config to decide what is built in, built as modules or left out.
**Usage:** "Enable the driver as a module in menuconfig, then check CONFIG_FOO=m landed in .config."
**Related:** LKM (Loadable Kernel Module), build configuration, operating system kernel, software build
**Plain:** The menu of options used to decide which features are included when building the Linux core, saved in a settings file.
**Simple:** Ticking options on a new car order form before the factory builds it.

### operating system kernel (OS kernel)
**Meaning:** The core of an operating system that runs in privileged mode and manages CPU scheduling, memory, devices, file systems and security, exposing these to programs through system calls. Designs range from monolithic to microkernel.
**Usage:** "That's not our bug; the kernel is killing the process because the box is out of memory."
**Related:** kernel mode, Syscall (System Call), device driver, context switch
**Plain:** The central part of an operating system that controls the computer's hardware and decides which programs get to use it and when.
**Simple:** An air traffic controller deciding which plane uses which runway and when.

### kernel mode (ring 0, supervisor mode, privileged mode)
**Meaning:** The CPU privilege level at which the kernel and most drivers run, with unrestricted access to memory, hardware and privileged instructions. User programs run in a lower-privilege mode and enter kernel mode only through system calls, interrupts or exceptions.
**Usage:** "The fault happened in kernel mode, so it's a driver bug, not the app."
**Related:** kernel space vs user space, Syscall (System Call), device driver, operating system kernel
**Plain:** A special setting of the processor that gives the core of the operating system full control. Ordinary apps run with fewer powers.
**Simple:** Staff-only areas of a hospital: doctors go anywhere, visitors stay in public corridors.

### kernel space vs user space (userland)
**Meaning:** The split between memory and execution reserved for the kernel and drivers, and the unprivileged region where applications run. User code cannot touch kernel memory directly and must cross the boundary via system calls, which costs a mode switch.
**Usage:** "Move the parsing to user space; doing it in kernel space means one bad packet panics the box."
**Related:** kernel mode, Syscall (System Call), copy_to_user / copy_from_user, operating system kernel
**Plain:** Computer memory is split into a protected area for the operating system's core and a separate area where everyday apps run. Apps must ask to cross over.
**Simple:** A bank's vault area versus the public lobby; customers ask the teller, never walk in.

### kernel stack
**Meaning:** A small, fixed-size stack (often 8–16 KB) given to each thread for use while it runs kernel code, such as during system calls and interrupts. Large local variables or deep recursion in kernel code can overflow it and crash the system.
**Usage:** "Don't put a 4 KB buffer on the kernel stack; kmalloc it instead."
**Related:** kernel mode, kmalloc / kfree, stack overflow, Task Structure
**Plain:** A small scratch area each running task uses while the operating system's core works on its behalf. Because it is tiny, overfilling it crashes the machine.
**Simple:** A tiny notepad clipped to a waiter's belt: fine for orders, useless for a novel.

### kmalloc / kfree
**Meaning:** The Linux kernel's general-purpose allocator for small, physically contiguous memory, backed by slab caches. Callers pass GFP flags such as GFP_KERNEL, which may sleep, or GFP_ATOMIC for contexts that must not sleep.
**Usage:** "Use GFP_ATOMIC for that kmalloc; we're in an interrupt handler and can't sleep."
**Related:** Slab Allocator, process context vs interrupt context, memory leak, Kmemleak
**Plain:** The functions the Linux core uses to borrow a chunk of memory and give it back when done.
**Simple:** Taking a numbered locker at the gym and handing the key back when you leave.

### platform device / platform driver
**Meaning:** Linux's model for devices that cannot be discovered by probing a bus, typically on-chip peripherals in a system-on-chip. They are described by the device tree or ACPI, and a platform driver binds to them by matching a compatible string or name.
**Usage:** "The UART isn't enumerable, so add a device tree node and it binds as a platform device."
**Related:** Device Tree, probe and remove callbacks, device driver, ACPI (Advanced Configuration and Power Interface)
**Plain:** A way for Linux to handle built-in chip parts that can't announce themselves, using a written description of the board to find and set them up.
**Simple:** A house plan listing the built-in oven, since the oven can't introduce itself.

### probe and remove callbacks (probe(), remove())
**Meaning:** Driver functions the kernel calls when a device is bound to the driver (probe) and when it is unbound or removed (remove). Probe claims resources and initialises hardware; remove releases them in reverse.
**Usage:** "Probe fails with -EPROBE_DEFER because the regulator isn't ready yet; it'll retry later."
**Related:** platform device / platform driver, device driver, Init Function, PCI Driver
**Plain:** Setup and cleanup steps a hardware driver runs when a device is connected and when it is disconnected.
**Simple:** A hotel checking a guest in, handing over keys, and taking them back at check-out.

### process context vs interrupt context (atomic context)
**Meaning:** Kernel code runs in process context on behalf of a task and may sleep, or in interrupt context (hardirq, softirq) where it must not sleep, block on mutexes or allocate with GFP_KERNEL. Getting this wrong causes "scheduling while atomic" bugs.
**Usage:** "You can't take a mutex there; that callback runs in interrupt context."
**Related:** Hard IRQ, Softirq, kmalloc / kfree, Workqueue
**Plain:** Some core system code runs on behalf of a program and may pause; other code runs to answer an urgent hardware signal and must never pause.
**Simple:** A cashier can take a break between customers, but not while catching a falling glass.
