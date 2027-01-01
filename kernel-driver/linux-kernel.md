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
**Meaning:** An eBPF helper that writes a formatted debug message to the kernel's trace buffer. It is slow and shared by all programs, so it is meant for debugging only; the bpf_printk macro is the usual way to call it.
**Usage:** "The output of bpf_trace_printk isn't in dmesg, read trace_pipe instead."
**Related:** eBPF, trace_pipe, ftrace, ring buffer
**Plain:** A helper that lets an eBPF program (a small program running inside the operating system's core) write short messages to a shared trace log while developers look for bugs.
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
**Meaning:** A small deferred function that runs in softirq context soon after an interrupt, never on two CPUs at once. It resembles a Windows DPC. Tasklets are considered deprecated, and new code should use threaded interrupts or workqueues.
**Usage:** "Don't add another tasklet, move that work into a threaded IRQ handler."
**Related:** Softirq, workqueue, request_irq / threaded IRQ, process context vs interrupt context
**Plain:** A small job the kernel puts off until shortly after an urgent hardware signal is handled. New code should use newer methods instead.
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

### ALSA (Advanced Linux Sound Architecture)
**Meaning:** The Linux kernel sound subsystem and its user-space library, providing drivers and APIs for PCM audio, mixers, MIDI and sound card control. Sound servers such as PipeWire and PulseAudio sit on top of it.
**Usage:** "The codec works in ALSA directly, so the crackling must be coming from the sound server."
**Related:** device driver, character device (char device), Ring Buffer
**Plain:** The part of Linux that talks to sound cards, playing and recording audio. Other audio programs on the computer use it underneath.
**Simple:** Like the wiring behind a home stereo that every speaker and microphone plugs into.

### scheduling while atomic (sleeping in atomic context)
**Meaning:** A Linux kernel bug class where code that may sleep, such as mutex_lock, GFP_KERNEL allocation or copy_from_user, runs while holding a spinlock, in an interrupt handler or with preemption disabled. The kernel reports 'scheduling while atomic' or 'sleeping function called from invalid context'.
**Usage:** "The might_sleep check caught a sleeping-in-atomic bug: kmalloc(GFP_KERNEL) under the spinlock."
**Related:** process context vs interrupt context, Spinlock, GFP flags, Oops
**Plain:** A common mistake in Linux core code: telling the processor to pause and wait at a moment when it is not allowed to wait, which can freeze or crash the system.
**Simple:** Taking a nap while holding the only door open for an ambulance; everyone behind you is stuck.

### block layer (blk-mq, bio)
**Meaning:** The Linux subsystem between filesystems and storage drivers that turns I/O into bio structures, merges and schedules them, and dispatches requests through blk-mq, the multi-queue framework that maps per-CPU software queues onto hardware queues.
**Usage:** "The NVMe driver plugs into blk-mq with one hardware queue per CPU."
**Related:** block device, Inode, device driver
**Plain:** The part of Linux that collects reading and writing requests for disks, groups them sensibly and hands them to the disk drivers, using several queues to keep many processors busy.
**Simple:** A post office sorting room that bundles letters by street and sends them out through several delivery vans at once.

### BPF maps
**Meaning:** Kernel data structures such as hash tables, arrays, ring buffers and per-CPU maps that eBPF programs use to keep state and share data with user space through file descriptors and the bpf() syscall.
**Usage:** "The probe counts packets per IP in a BPF hash map and the agent reads it every second."
**Related:** eBPF (Extended Berkeley Packet Filter), Ring Buffer, Per-CPU Variable
**Plain:** Storage boxes inside the Linux core where small safe kernel programs keep counts and notes, which normal programs can also read.
**Simple:** A shared whiteboard: the night guard tallies visitors on it, and the manager reads it in the morning.

### BPF verifier
**Meaning:** The Linux kernel component that statically checks every eBPF program before loading, proving bounded execution, safe memory access and correct helper use. Programs it cannot prove safe are rejected.
**Usage:** "The verifier rejected the program because it couldn't prove the pointer stayed in bounds; add an explicit length check."
**Related:** eBPF (Extended Berkeley Packet Filter), BPF maps, static analysis
**Plain:** A checker inside Linux that inspects every small add-on program before it runs, and refuses anything that could crash the system or loop forever.
**Simple:** A bouncer who reads your whole plan for the evening and only lets you in if nothing in it could cause trouble.

### BTF / CO-RE (BPF Type Format, compile once run everywhere)
**Meaning:** BTF is compact type information describing kernel and BPF data structures. CO-RE uses it so an eBPF program compiled once can relocate field accesses at load time to match the running kernel's struct layouts.
**Usage:** "With CO-RE we ship one BPF object instead of compiling against every customer's kernel headers."
**Related:** eBPF (Extended Berkeley Packet Filter), BPF verifier, kernel headers
**Plain:** A description of the kernel's data layouts that lets one small add-on program adjust itself to work on many Linux versions without being rebuilt.
**Simple:** A universal plug adapter that reshapes itself to fit whatever socket it meets.

### buddy allocator (page allocator)
**Meaning:** The Linux allocator for physical memory pages that keeps free blocks in power-of-two sizes; it splits larger blocks on allocation and merges free neighbouring 'buddies' on release to limit fragmentation.
**Usage:** "The order-4 allocation failed because the buddy allocator had no contiguous 64K blocks left."
**Related:** Slab Allocator, kmalloc / kfree, Page Table, vmalloc
**Plain:** The part of Linux that hands out physical memory in chunks of 1, 2, 4, 8 pages and so on, splitting big chunks and joining freed neighbours back together.
**Simple:** Cutting a chocolate bar in halves until the piece fits, then sticking matching halves back together when returned.

### BUG_ON / WARN_ON
**Meaning:** Linux kernel assertion macros: WARN_ON prints a stack trace and continues when a condition is true, while BUG_ON triggers an oops that kills the task or panics. Kernel maintainers discourage new BUG_ON in favour of WARN_ON and error handling.
**Usage:** "Replace that BUG_ON with WARN_ON_ONCE and return -EINVAL; we shouldn't crash the box for this."
**Related:** Oops, Kernel Panic, Stack Trace
**Plain:** Checks in Linux core code that complain loudly when something impossible happens. One just prints a warning; the other stops the process or the whole system.
**Simple:** A smoke detector that beeps (warning) versus one that shuts off the gas for the whole building (bug).

### checkpatch.pl (kernel patch submission)
**Meaning:** The Linux kernel script that checks patches for coding-style and common mistakes before they are emailed to maintainers and mailing lists with git send-email, the kernel's standard review workflow.
**Usage:** "Run checkpatch.pl --strict and fix the warnings before you send v2 to the list."
**Related:** mainline kernel, linting, code review
**Plain:** A tool that checks changes to the Linux code for style and common errors before they are emailed to the people who review them.
**Simple:** Spell-checking an essay before handing it to a strict teacher.

### common clock framework / regulator framework
**Meaning:** Linux kernel subsystems that give drivers a uniform API to enable, rate-set and gate clocks (clk_get, clk_prepare_enable) and to switch and set voltage on power supplies (regulator_get, regulator_enable), backed by platform-specific providers.
**Usage:** "The camera stays dead until you enable its clock and regulator in probe."
**Related:** Device Tree, platform device / platform driver, pinctrl, power management
**Plain:** Shared tools in Linux that drivers use to turn on timing signals and power supplies for chips, without knowing the exact board wiring.
**Simple:** Light switches and dimmers on one panel, so any room can ask for power without touching the wiring.

### container_of
**Meaning:** A Linux kernel macro that computes a pointer to an enclosing structure from a pointer to one of its members, using offsetof. It is the basis of intrusive data structures and embedding generic objects in driver structs.
**Usage:** "In the work handler, use container_of to get back to the device struct that embeds the work_struct."
**Related:** kernel linked list (list_head), kobject, Workqueue
**Plain:** A helper in Linux code that, given a pointer to one part of a bigger record, works out where the whole record starts.
**Simple:** Knowing which seat number you hold in a theatre row lets you find where the row begins.

### device node (device file, /dev)
**Meaning:** A special file, usually under /dev, that represents a device and routes open, read, write and ioctl calls to the driver identified by its major and minor numbers. udev typically creates them automatically.
**Usage:** "The driver loads, but udev never created the device node, so /dev/mydev is missing."
**Related:** character device (char device), block device, major / minor number, File Operations
**Plain:** A special file that stands for a piece of hardware. Opening and reading it actually talks to the device through its driver.
**Simple:** A phone extension number: dialling it does not call a file, it rings the device's desk.

### devm_* managed resources (devres)
**Meaning:** Linux device-managed helpers, such as devm_kzalloc and devm_request_irq, that register cleanup with the device so resources are freed automatically when probe fails or the driver unbinds, reducing error-path leaks.
**Usage:** "Switch to devm_ioremap_resource and you can delete half the error-unwind code in probe."
**Related:** probe and remove callbacks, Resource Leak Detection, kmalloc / kfree
**Plain:** Linux helpers that remember everything a driver borrowed and give it all back automatically when the driver is removed.
**Simple:** A hotel that checks out every item from your room for you when you leave, so nothing is forgotten.

### DMA mapping API (dma_map_single, dma_alloc_coherent)
**Meaning:** Linux kernel functions that produce device-visible addresses for buffers, handling IOMMUs, bounce buffers and cache maintenance. Coherent allocations stay shared; streaming mappings transfer ownership between CPU and device.
**Usage:** "Never hand the device a virtual address; map the buffer with dma_map_single and check dma_mapping_error."
**Related:** DMA (Direct Memory Access), Coherent DMA, Non-Coherent DMA, IOMMU (Input-Output Memory Management Unit)
**Plain:** Linux functions that prepare memory so a hardware device can read or write it directly, giving the device the right address and keeping caches in sync.
**Simple:** Giving a delivery driver the loading dock address, not your desk number, so they can drop parcels directly.

### DPDK (Data Plane Development Kit, kernel bypass)
**Meaning:** A set of user-space libraries and poll-mode drivers that let applications send and receive packets directly from NIC queues, bypassing the kernel network stack for very high throughput and low latency at the cost of dedicated CPU cores.
**Usage:** "The packet broker hits line rate with DPDK, but it burns two cores spinning on the queues."
**Related:** user-space driver, XDP (eXpress Data Path), VFIO, Net Device
**Plain:** A toolkit that lets a program grab network traffic straight from the network card, skipping the operating system, so it can handle huge volumes very fast.
**Simple:** A restaurant with its own loading dock that takes deliveries directly instead of through the mall's shared entrance.

### DRM/KMS (Direct Rendering Manager, kernel mode setting)
**Meaning:** The Linux graphics subsystem: DRM manages GPU memory, command submission and access control, while KMS sets display modes, planes and outputs in the kernel. Modern GPU drivers and Wayland compositors are built on it.
**Usage:** "The panel stays black because the KMS driver never found a valid mode for the connector."
**Related:** device driver, Device Tree, framebuffer
**Plain:** The part of Linux that controls graphics cards and screens: sharing the graphics chip between programs and setting screen resolution.
**Simple:** An air-traffic controller for the graphics chip, also deciding how each screen is laid out.

### kernel error return convention (-EINVAL, ERR_PTR)
**Meaning:** Linux kernel functions return 0 on success and a negative errno value on failure; functions returning pointers encode errors with ERR_PTR and callers test with IS_ERR and PTR_ERR.
**Usage:** "devm_clk_get returns an ERR_PTR, not NULL, so check IS_ERR before using the clock."
**Related:** error code mapping, NTSTATUS (STATUS_SUCCESS), Syscall (System Call)
**Plain:** In Linux core code, functions report failure by returning a negative number that names the problem, and pointer results can secretly carry such an error code.
**Simple:** A cloakroom ticket that is either a real hook number or a red ticket saying why your coat is missing.

### EXPORT_SYMBOL / EXPORT_SYMBOL_GPL
**Meaning:** Linux kernel macros that make a function or variable available to loadable modules; EXPORT_SYMBOL_GPL restricts it to modules declaring a GPL-compatible license.
**Usage:** "The module fails to load with unknown symbol because that helper is only EXPORT_SYMBOL_GPL."
**Related:** LKM (Loadable Kernel Module), MODULE_LICENSE, kallsyms
**Plain:** Markers in Linux code that let add-on modules use a particular function. Some functions are only shared with modules released under an open license.
**Simple:** Tools on a shared workbench: some anyone may use, some only club members may borrow.

### fentry / fexit (BPF trampoline)
**Meaning:** eBPF attach types that hook the entry and exit of kernel functions through a generated BPF trampoline, giving typed access to arguments and return values with lower overhead than kprobes.
**Usage:** "Use fexit instead of a kretprobe; you get the return value and args with almost no overhead."
**Related:** eBPF (Extended Berkeley Packet Filter), Kprobes (Kernel Probes), Kretprobe, BTF / CO-RE
**Plain:** A fast way to run a small watcher program right when a kernel function starts and when it finishes, to see what went in and what came out.
**Simple:** Fitting a turnstile counter at a room's entrance and exit to record who comes in and what they carry out.

### GFP flags (GFP_KERNEL, GFP_ATOMIC)
**Meaning:** Linux memory allocation flags telling the allocator how it may behave: GFP_KERNEL may sleep and reclaim memory, while GFP_ATOMIC never sleeps and is required in interrupt or spinlock context.
**Usage:** "We're in the IRQ handler, so that kmalloc needs GFP_ATOMIC, not GFP_KERNEL."
**Related:** kmalloc / kfree, scheduling while atomic, buddy allocator
**Plain:** Settings passed when Linux code asks for memory, saying whether it is allowed to wait for memory to be freed or must get an answer immediately.
**Simple:** Ordering takeaway: 'I'll wait for it' versus 'give me whatever is ready right now'.

### gpiod (Linux GPIO descriptor API)
**Meaning:** The Linux kernel and user-space interface for general-purpose I/O lines: drivers obtain lines with gpiod_get and set or read them, while user space uses the GPIO character device and libgpiod instead of the deprecated sysfs interface.
**Usage:** "Get the reset pin with devm_gpiod_get from the device tree instead of hard-coding a GPIO number."
**Related:** GPIO (general-purpose input/output), pinctrl, Device Tree
**Plain:** The standard way Linux programs and drivers switch simple on/off pins on a chip, such as turning an LED on or reading a button.
**Simple:** A row of light switches with labels, so you flip 'reset' rather than 'switch 17'.

### hrtimer (high-resolution timer)
**Meaning:** A Linux kernel timer with nanosecond-resolution expiry backed by clock event devices, used where jiffy-based timer lists are too coarse, such as nanosleep, scheduling and precise driver timeouts.
**Usage:** "A timer_list only gets jiffy resolution; use an hrtimer for the 250-microsecond poll."
**Related:** Timer List, jiffies, Timer Object
**Plain:** A very precise timer inside Linux that can go off after tiny fractions of a second, unlike the regular timers that tick more coarsely.
**Simple:** A stopwatch measuring hundredths of a second instead of a wall clock that only shows minutes.

### I2C / SPI client driver
**Meaning:** A Linux driver for a peripheral on an I2C or SPI serial bus, such as a sensor or codec, registered with i2c_driver or spi_driver and bound to devices described in the device tree or ACPI.
**Usage:** "The temperature sensor is an I2C client driver; it probes when the device tree node matches its compatible."
**Related:** I2C (inter-integrated circuit), regmap, platform device / platform driver, Device Tree
**Plain:** A driver for a small chip, such as a temperature sensor, that talks to the main processor over a simple two- or four-wire connection.
**Simple:** A shared intercom line in an office: each small device has its own number to be called on.

### input subsystem (evdev)
**Meaning:** The Linux framework that normalizes keyboards, mice, touchscreens and game controllers into input events, exposed to user space through /dev/input/event* nodes by the evdev handler.
**Usage:** "The touchscreen driver reports ABS_MT events, and libinput reads them from evdev."
**Related:** device node, device driver, character device (char device)
**Plain:** The part of Linux that turns key presses, mouse moves and screen touches from many kinds of devices into one standard stream of events.
**Simple:** A translator turning taps, clicks and button presses from many gadgets into one common language.

### interrupt coalescing (interrupt moderation)
**Meaning:** A device feature that delays and batches interrupts, raising one after a number of events or a timeout, trading a little latency for much lower CPU overhead at high packet or I/O rates.
**Usage:** "Lower the rx-usecs coalescing on the NIC; the latency-sensitive service cares more than the CPU cost."
**Related:** IRQ (Interrupt Request), NAPI, MSI-X
**Plain:** Instead of interrupting the processor for every single packet or event, the device waits a moment and reports several together, saving effort.
**Simple:** A mail carrier who brings all of today's letters at once instead of ringing the bell for each one.

### jiffies
**Meaning:** The Linux kernel global counter incremented on each timer tick, at HZ ticks per second, used for coarse timeouts and timestamps; comparisons must use time_after() to handle wraparound.
**Usage:** "Use time_after(jiffies, timeout) instead of a plain comparison so wraparound doesn't break it."
**Related:** hrtimer (high-resolution timer), Timer List, Watchdog Timer
**Plain:** A counter inside Linux that goes up by one on every regular clock tick. Code uses it to measure rough time spans.
**Simple:** Counting the ticks of a clock to know roughly how long you have waited.

### kallsyms (System.map)
**Meaning:** The Linux kernel's symbol table mapping addresses to function and variable names, exposed at /proc/kallsyms; System.map is the equivalent file produced at build time. Used to symbolize oopses and by tracing tools.
**Usage:** "Addresses in /proc/kallsyms show as zero because kptr_restrict hides them from non-root users."
**Related:** Symbol Files, Oops, Stack Trace, ftrace (function tracer)
**Plain:** A list matching memory addresses inside the Linux core to readable function names, so crash reports and tools can say which function was running.
**Simple:** A phone book turning bare numbers into people's names.

### Kbuild (kernel Makefiles)
**Meaning:** The Linux kernel build system, based on Make and obj-y/obj-m variables, used to build the kernel and both in-tree and out-of-tree modules against a configured source or headers tree.
**Usage:** "The out-of-tree driver just needs obj-m += mydrv.o and a make -C against the kernel build dir."
**Related:** Kconfig / menuconfig (.config), out-of-tree module, kernel headers
**Plain:** The set of build rules that turns Linux source code into the kernel and its add-on modules.
**Simple:** A recipe book saying which ingredients go into which dish and in what order.

### KCSAN (Kernel Concurrency Sanitizer)
**Meaning:** A Linux kernel dynamic data-race detector that uses compiler instrumentation and watchpoints to catch unsynchronized concurrent accesses where at least one is a write and they are not marked with READ_ONCE/WRITE_ONCE or atomics.
**Usage:** "KCSAN reported a race on the stats counter; mark it with READ_ONCE or make it atomic."
**Related:** KASAN (Kernel Address Sanitizer), READ_ONCE / WRITE_ONCE, data race
**Plain:** A testing tool that watches the Linux core while it runs and reports when two processors touch the same data at once without proper coordination.
**Simple:** A referee who blows the whistle when two players grab the ball at the same time.

### kdump (crash kernel, vmcore)
**Meaning:** A Linux crash dump mechanism where a second kernel preloaded into reserved memory with kexec boots on panic and saves the crashed kernel's memory as a vmcore for later analysis.
**Usage:** "Reserve crashkernel=512M so kdump can capture a vmcore next time the box panics."
**Related:** Kernel Panic, Kernel Dump, Post-Mortem Analysis
**Plain:** When Linux crashes, a small backup system starts up and saves a copy of the crashed memory so engineers can find out what went wrong.
**Simple:** A flight recorder that keeps working after the crash so investigators can read it.

### kernel headers (linux-headers)
**Meaning:** The kernel's header files and build configuration, usually packaged per kernel release, needed to compile modules for that exact running kernel version.
**Usage:** "DKMS failed because linux-headers for the new kernel weren't installed."
**Related:** out-of-tree module, Kbuild, DKMS (Dynamic Kernel Module Support), uname -r
**Plain:** Files describing the internals of one specific Linux version, needed to build add-on modules that fit that version.
**Simple:** The exact measurements of a car model, needed to build a roof rack that fits it.

### kernel linked list (list_head)
**Meaning:** The Linux kernel's intrusive circular doubly linked list: a struct list_head is embedded in each object and macros like list_for_each_entry use container_of to walk the owning structures.
**Usage:** "Embed a list_head in the request struct and use list_for_each_entry_safe when deleting while iterating."
**Related:** container_of, linked list, RCU (Read-Copy-Update)
**Plain:** The standard way Linux code chains records together: each record carries its own links to the next and previous ones.
**Simple:** Children holding hands in a circle, each holding the neighbour on either side.

### kernel lockdown (lockdown LSM)
**Meaning:** A Linux security mode that stops even root from modifying the running kernel, blocking unsigned modules, /dev/mem access, kexec of unsigned images and similar interfaces, typically enabled with Secure Boot.
**Usage:** "The module won't load because Secure Boot turned on kernel lockdown; sign it with an enrolled key."
**Related:** Secure Boot, module signing, Kernel Patch Protection (KPP, PatchGuard)
**Plain:** A protection mode where even the all-powerful administrator account cannot change the running core of Linux, closing common back doors.
**Simple:** A museum display case that even the manager cannot open during opening hours.

### kernel preemption (PREEMPT, PREEMPT_RT)
**Meaning:** Linux build options controlling whether kernel code can be interrupted to run a higher-priority task: none, voluntary, full PREEMPT, and PREEMPT_RT, which makes most spinlocks sleepable and IRQs threaded for real-time latency.
**Usage:** "On PREEMPT_RT the spinlock becomes a sleeping lock, so code that relied on raw spinlock semantics must use raw_spinlock_t."
**Related:** Preemption, Spinlock, request_irq / threaded IRQ, Priority Inversion
**Plain:** Settings deciding whether the Linux core can pause its own work to let something more urgent run. The real-time option keeps delays short and predictable.
**Simple:** A chef who can drop chopping mid-onion to plate an urgent order.

### kernel thread (kthread)
**Meaning:** A thread that runs only in kernel space with no user address space, created with kthread_run and stopped with kthread_stop, used for background work in drivers and subsystems.
**Usage:** "Use a workqueue instead of a dedicated kthread unless you really need a long-running loop."
**Related:** Workqueue, Task Structure, kernel space vs user space
**Plain:** A background worker that lives entirely inside the Linux core, doing housekeeping jobs that no normal program asked for.
**Simple:** A building's maintenance staff working behind the scenes, never seen by visitors.

### kobject
**Meaning:** The Linux kernel base object embedded in device-model structures, providing reference counting, a parent hierarchy and a directory representation in sysfs.
**Usage:** "Don't kfree the struct directly; drop the kobject reference and free it in the release callback."
**Related:** Sysfs (/sys), Reference Count, Linux device model
**Plain:** A basic building block in Linux that keeps count of who is using an object and shows it as a folder in the system's device listing.
**Simple:** A library card that tracks who has borrowed a book and lists it in the catalogue.

### Linux device model (bus, device, driver)
**Meaning:** The Linux kernel framework that represents hardware as devices on buses, matches them to drivers, calls probe and remove, and manages power and hotplug, all reflected in sysfs.
**Usage:** "Register it as a platform driver and let the device model call probe when the matching device appears."
**Related:** probe and remove callbacks, platform device / platform driver, kobject, Sysfs (/sys)
**Plain:** The way Linux keeps track of every piece of hardware, which connection it is on, and which driver looks after it.
**Simple:** A school register listing each class, each pupil and which teacher is responsible for them.

### mainline kernel (upstream kernel)
**Meaning:** The official Linux kernel source tree that releases are cut from, into which changes flow through subsystem maintainers; 'upstreaming' means getting code accepted there instead of carrying private patches.
**Usage:** "Let's upstream the driver so we stop rebasing it on every kernel release."
**Related:** out-of-tree module, checkpatch.pl, no stable kernel ABI
**Plain:** The official shared version of Linux. Getting your changes into it means everyone gets them and you no longer have to maintain them yourself.
**Simple:** Getting your recipe into the official cookbook instead of keeping a handwritten card taped inside your copy.

### major / minor number
**Meaning:** The pair of numbers identifying a Linux device file: the major number selects the driver and the minor number selects which device instance that driver handles. Together they form a dev_t.
**Usage:** "Use alloc_chrdev_region so the kernel picks a free major number instead of hard-coding one."
**Related:** device node, character device (char device), block device
**Plain:** Two numbers attached to a device file: the first says which driver handles it, the second says which of that driver's devices it is.
**Simple:** A street number and flat number: the building, then the exact door.

### misc device (miscdevice)
**Meaning:** A Linux helper for registering a simple character device that shares the misc major number and gets an automatically assigned minor and /dev node, avoiding full cdev setup.
**Usage:** "It's one control node, so just register a miscdevice instead of allocating a whole chrdev region."
**Related:** character device (char device), major / minor number, device node
**Plain:** A shortcut in Linux for creating one simple device file without the usual setup paperwork.
**Simple:** Renting a mailbox at the post office instead of building your own mail room.

### driver mmap (remap_pfn_range)
**Meaning:** A driver implementing the mmap file operation to map device registers or kernel buffers into a process's address space, typically using remap_pfn_range, io_remap_pfn_range or vm_insert_page.
**Usage:** "Implement mmap with remap_pfn_range so user space can read the frame buffer without copying."
**Related:** memory-mapped file, File Operations, copy_to_user / copy_from_user, page frame number (PFN) database
**Plain:** A way for a driver to let a normal program see a device's memory directly, so data does not have to be copied back and forth.
**Simple:** Giving a visitor a window into the warehouse instead of carrying every box out to them.

### module signing (Linux)
**Meaning:** Linux support for cryptographically signing kernel modules and verifying the signature on load; with enforcement enabled, unsigned or wrongly signed modules are rejected.
**Usage:** "Sign the DKMS module with the MOK key or it won't load with Secure Boot enabled."
**Related:** Secure Boot, kernel lockdown, Driver Signing, tainted kernel
**Plain:** Linux can check a digital signature on each add-on module before loading it, and refuse modules that are not signed by a trusted key.
**Simple:** A sealed letter with a wax stamp: if the seal is wrong, it is not opened.

### MODULE_LICENSE (module license declaration)
**Meaning:** A macro declaring a Linux module's license; GPL-compatible values allow access to EXPORT_SYMBOL_GPL symbols, while others taint the kernel as proprietary.
**Usage:** "Without a GPL MODULE_LICENSE the module taints the kernel and can't link to GPL-only exports."
**Related:** EXPORT_SYMBOL / EXPORT_SYMBOL_GPL, tainted kernel, LKM (Loadable Kernel Module)
**Plain:** A label inside a Linux add-on module saying which license it uses. Open-licensed modules get access to more features; others mark the system as using closed code.
**Simple:** A membership card: members get into every room, guests get a visitor sticker and fewer rooms.

### monolithic kernel vs microkernel
**Meaning:** Two OS kernel designs: a monolithic kernel runs drivers, filesystems and networking in one privileged address space, while a microkernel keeps only minimal services there and runs the rest as isolated user-space servers. Hybrid kernels mix both.
**Usage:** "Linux is monolithic, so a buggy driver can take down the whole system; on a microkernel it would just restart."
**Related:** operating system kernel (OS kernel), kernel mode, user-space driver
**Plain:** Two ways to build an operating system's core: one big program that does everything with full power, or a tiny core with most jobs done by separate, safer helper programs.
**Simple:** One chef cooking everything versus a head chef directing independent stations that can be swapped out if one fails.

### NAPI (New API, network polling)
**Meaning:** The Linux network driver interface that switches from per-packet interrupts to polling under load: the IRQ schedules a poll function that processes a budget of packets with interrupts disabled.
**Usage:** "Enable NAPI in the driver; under load we were taking an interrupt per packet."
**Related:** interrupt coalescing, Net Device, Softirq, Skb (Socket Buffer)
**Plain:** A Linux technique for network cards: when traffic is heavy, the system stops reacting to every single packet and instead collects them in batches.
**Simple:** When the doorbell rings constantly, you just stand at the door and let the queue in.

### no stable kernel ABI (unstable in-kernel API)
**Meaning:** The Linux policy that internal kernel interfaces may change in any release, so out-of-tree modules must be rebuilt and adapted per kernel; only the user-space ABI, such as syscalls, is kept stable.
**Usage:** "Our binary driver broke again on the new release; that's the no-stable-ABI policy, so let's upstream it."
**Related:** mainline kernel, out-of-tree module, ABI (application binary interface)
**Plain:** Linux does not promise that its internal connection points stay the same between versions, so add-on modules must be rebuilt for each version. Only the interface for normal programs stays fixed.
**Simple:** A theatre that rearranges backstage every season, though the audience entrance never moves.

### out-of-tree module
**Meaning:** A Linux kernel module whose source lives outside the official kernel tree and is built separately against kernel headers, often via DKMS; it must track internal API changes and taints the kernel.
**Usage:** "Every kernel update breaks the out-of-tree module, so DKMS rebuilds it on install."
**Related:** DKMS (Dynamic Kernel Module Support), kernel headers, tainted kernel, mainline kernel
**Plain:** An add-on for Linux that is kept and built separately from the official code, so it must be rebuilt and fixed whenever Linux changes.
**Simple:** An aftermarket car part not made by the car maker, which may need adjusting for every new model.

### pinctrl (pin control subsystem)
**Meaning:** The Linux subsystem that configures SoC pins: multiplexing each pin to a function such as UART, I2C or GPIO and setting bias, drive strength and other electrical properties, usually from the device tree.
**Usage:** "The UART is silent because pinctrl still muxes those pads as GPIOs."
**Related:** gpiod, Device Tree, platform device / platform driver
**Plain:** The part of Linux that decides what each physical pin on a chip is used for, and how it behaves electrically.
**Simple:** A switchboard deciding whether each wall socket powers a lamp, a TV or nothing.

### printk (dev_err, pr_info)
**Meaning:** The Linux kernel logging function and its wrappers, which write leveled messages to the kernel ring buffer read with dmesg; dev_* variants prefix the device name.
**Usage:** "Use dev_err instead of printk so the log shows which device failed."
**Related:** bpf_trace_printk, Oops, logging
**Plain:** The way Linux core code writes messages to the system log, which you can read with a command called dmesg.
**Simple:** A ship's logbook where the crew notes important events with a level of urgency.

### READ_ONCE / WRITE_ONCE
**Meaning:** Linux kernel macros that force a single, untorn access to a shared variable and stop the compiler from merging, repeating or eliminating it. They do not order memory between CPUs; barriers or atomics are still needed for that.
**Usage:** "Mark the lockless flag read with READ_ONCE so the compiler doesn't hoist it out of the loop."
**Related:** Memory Barrier, Atomic Operation, KCSAN (Kernel Concurrency Sanitizer)
**Plain:** Markers in Linux code saying 'really read or write this value exactly once, right here', so the compiler cannot cleverly skip or split it.
**Simple:** Telling a helper: actually look at the clock now, don't just repeat what it said earlier.

### regmap
**Meaning:** A Linux kernel abstraction for device register access that hides whether registers sit on I2C, SPI or MMIO, adding caching, bulk access and debugfs dumps behind one API.
**Usage:** "Convert the codec to regmap and you get register caching and debugfs for free."
**Related:** I2C / SPI client driver, hardware register, MMIO (Memory-Mapped I/O)
**Plain:** A single toolkit in Linux for reading and writing a chip's settings, whatever kind of connection the chip uses.
**Simple:** A universal remote that works the same whether the TV uses infrared or Bluetooth.

### request_firmware
**Meaning:** A Linux kernel API that loads a device firmware blob from the filesystem, typically /lib/firmware, so drivers can upload it to hardware at probe or resume time.
**Usage:** "Probe fails with -ENOENT because request_firmware can't find the blob in /lib/firmware."
**Related:** firmware, probe and remove callbacks, device driver
**Plain:** A Linux function drivers use to fetch a device's own small program from a disk folder and send it to the hardware when it starts.
**Simple:** A musician fetching their sheet music from the library before the concert starts.

### request_irq / threaded IRQ
**Meaning:** Linux APIs for registering an interrupt handler; request_threaded_irq splits it into a quick hard-IRQ part and a thread function that runs in process context and may sleep.
**Usage:** "Use request_threaded_irq; the handler has to talk over I2C, which can sleep."
**Related:** ISR (Interrupt Service Routine), Hard IRQ, Bottom Half, Workqueue
**Plain:** Linux functions that tell the system which driver code to run when a device signals it. The threaded version does the slow part in a separate background task.
**Simple:** A receptionist takes the call quickly and passes the long conversation to a colleague.

### Rust for Linux
**Meaning:** The effort and infrastructure for writing Linux kernel code, mainly drivers, in Rust, using safe abstractions over kernel APIs to prevent memory-safety bugs; support has been in mainline since 6.1.
**Usage:** "The new GPU driver is written against the Rust for Linux bindings, so most of it is safe code."
**Related:** memory safety, device driver, mainline kernel
**Plain:** Work to let parts of Linux, mostly drivers, be written in the Rust language, which prevents many memory mistakes that cause crashes and security holes.
**Simple:** Building with interlocking bricks that cannot be fitted wrongly, instead of loose bricks and mortar.

### SMEP / SMAP (Supervisor Mode Execution/Access Prevention)
**Meaning:** x86 CPU features that stop kernel-mode code from executing (SMEP) or, outside explicitly allowed windows, accessing (SMAP) user-space pages, blocking exploits that redirect the kernel to attacker-controlled user memory.
**Usage:** "With SMAP on, any direct user pointer dereference faults; use copy_from_user."
**Related:** SMEP bypass, copy_to_user / copy_from_user, kernel space vs user space
**Plain:** Processor safety features that stop the powerful core of the operating system from running or reading code planted in normal program memory.
**Simple:** Security staff who refuse to follow instructions written on notes passed in from the public lobby.

### syzkaller
**Meaning:** An unsupervised, coverage-guided kernel fuzzer that generates syscall sequences from templates, runs them in VMs and reports crashes with reproducers; its public instance continuously fuzzes Linux.
**Usage:** "syzbot found a use-after-free in our driver and even attached a C reproducer."
**Related:** coverage-guided fuzzing, KASAN (Kernel Address Sanitizer), Syscall (System Call)
**Plain:** A testing tool that bombards an operating system's core with huge numbers of random but sensible requests to find crashes and security bugs.
**Simple:** A robot pressing every button combination on a vending machine all night to find one that jams it.

### tainted kernel
**Meaning:** A Linux state flag set when something compromises debugging trust, such as loading a proprietary, unsigned or out-of-tree module, a forced load or a prior oops; taint letters appear in crash reports.
**Usage:** "Upstream won't look at the oops because the kernel is tainted by the proprietary GPU module."
**Related:** MODULE_LICENSE, out-of-tree module, Oops, module signing
**Plain:** A mark Linux sets when something unofficial or broken has been loaded, warning anyone reading a crash report that it may not be Linux's fault.
**Simple:** A warranty sticker that breaks when you open the device yourself.

### tracepoint (static tracepoint)
**Meaning:** A static instrumentation hook compiled into the Linux kernel at a meaningful point with a defined set of fields; it costs almost nothing when disabled and can be consumed by ftrace, perf or eBPF.
**Usage:** "Hook the sched_switch tracepoint instead of a kprobe; its format won't break on the next kernel."
**Related:** ftrace (function tracer), Kprobes (Kernel Probes), eBPF (Extended Berkeley Packet Filter), ETW Provider
**Plain:** A built-in checkpoint in the Linux code that tracing tools can switch on to record when something happens, with almost no cost when switched off.
**Simple:** Motion-sensor cameras built into a hallway that only record when you turn them on.

### IDT (Interrupt Descriptor Table)
**Meaning:** The x86 table mapping each interrupt and exception vector, such as page fault or general protection fault, to its kernel handler; the CPU consults it on every trap and hardware interrupt.
**Usage:** "A double fault means the CPU faulted again while delivering the page fault, so check the IDT entry and the kernel stack."
**Related:** Interrupt Vector, Trap Frame, Exception Code, ISR (Interrupt Service Routine)
**Plain:** A table the processor looks at whenever something interrupts normal work, such as an error or a device signal, to find which piece of system code should handle it.
**Simple:** An emergency contact list by the phone: fire, call this number; flood, call that one.

### UIO (Userspace I/O)
**Meaning:** A minimal Linux framework where a tiny kernel stub exposes device memory and interrupts through /dev/uioN, letting the rest of the driver run in user space via mmap and read.
**Usage:** "For the FPGA we use UIO: mmap the registers and block on read() for interrupts."
**Related:** VFIO, user-space driver, device node
**Plain:** A small Linux helper that lets a normal program control a simple device directly, so most of the driver does not have to live inside the system core.
**Simple:** The landlord gives you a key to the meter cupboard so you can read it yourself.

### uname -r (kernel release)
**Meaning:** The command printing the running Linux kernel release string, used to locate the matching /lib/modules directory and headers when building or installing modules.
**Usage:** "Install linux-headers-$(uname -r) so the module builds against the running kernel."
**Related:** kernel headers, out-of-tree module, insmod / modprobe / rmmod / lsmod
**Plain:** A command that shows exactly which version of Linux is currently running, needed to pick matching add-ons.
**Simple:** Checking your car's exact model year before buying spare parts.

### URB (USB Request Block)
**Meaning:** The Linux structure a USB driver fills in to describe a transfer to an endpoint and submits asynchronously to the USB core with usb_submit_urb; a completion callback reports the result.
**Usage:** "Resubmit the interrupt URB in the completion handler or you'll stop getting key events."
**Related:** USB endpoint, IRP (I/O Request Packet), Completion Routine
**Plain:** A form a Linux USB driver fills in to ask for data to be sent to or received from a USB device, with a note to call back when done.
**Simple:** Filling in a courier slip, handing over the parcel, and getting a text when it's delivered.

### user-space driver
**Meaning:** A driver whose device logic runs in an ordinary process instead of the kernel, accessing hardware through interfaces like UIO, VFIO, libusb or UMDF, trading some performance and features for isolation and easier development.
**Usage:** "Make it a user-space driver over libusb; a crash then kills the daemon, not the machine."
**Related:** UIO (Userspace I/O), VFIO, UMDF (User-Mode Driver Framework), DPDK
**Plain:** Software that controls a device while running as a normal program, not inside the system core, so if it crashes the whole computer keeps going.
**Simple:** A contractor working from a site office instead of the control room: mistakes stay contained.

### V4L2 (Video4Linux2)
**Meaning:** The Linux kernel API and driver framework for video capture and processing devices such as cameras, tuners and codecs, using ioctls and buffer queues on /dev/videoN.
**Usage:** "The camera shows up as /dev/video0, so we stream frames with V4L2 mmap buffers."
**Related:** device node, IOCTL in Linux, DMA Buffer
**Plain:** The standard Linux system for webcams, TV tuners and video hardware, giving programs one way to capture video from them.
**Simple:** A universal camera mount that fits any brand, so the tripod works the same.

### VFIO (Virtual Function I/O)
**Meaning:** A Linux framework that safely exposes a PCI or platform device to user space, using the IOMMU to confine its DMA, so VMs can use device passthrough and user-space drivers like DPDK cannot DMA into arbitrary memory.
**Usage:** "Bind the NIC to vfio-pci and pass it through to the VM."
**Related:** IOMMU (Input-Output Memory Management Unit), SR-IOV (Single Root I/O Virtualization), user-space driver, DPDK
**Plain:** A Linux feature that hands a whole hardware device to a program or virtual machine while hardware guards keep it from touching any memory it shouldn't.
**Simple:** Lending a guest your car but with a key that only opens their own garage.

### vmalloc
**Meaning:** A Linux kernel allocator returning memory that is virtually contiguous but may be physically scattered, mapped through page tables; useful for large buffers but slower and unsuitable for DMA.
**Usage:** "The table is 8 MB, so use kvmalloc and let it fall back to vmalloc."
**Related:** kmalloc / kfree, buddy allocator, Page Table, DMA mapping API
**Plain:** A way to get a large block of memory in the Linux core that looks continuous to the program but is actually made of pieces scattered around.
**Simple:** Books in one catalogue order even though they sit on shelves all over the building.

### vmlinux / bzImage
**Meaning:** vmlinux is the uncompressed, statically linked Linux kernel ELF file with symbols, used for debugging; bzImage is the compressed, bootable x86 kernel image the bootloader loads.
**Usage:** "Load vmlinux into crash or gdb; the bzImage has no debug symbols."
**Related:** kdump, Symbol Files, kallsyms
**Plain:** Two forms of the Linux core program: a large version full of labels for debugging, and a squeezed version the computer actually starts from.
**Simple:** A full annotated script for rehearsal, and a pocket-sized copy used on stage.

### XDP (eXpress Data Path)
**Meaning:** A Linux eBPF hook that runs a program on each received packet in the network driver, before an skb is allocated, to drop, pass, redirect or transmit it at very high speed.
**Usage:** "We drop the DDoS traffic in XDP before it ever reaches the network stack."
**Related:** eBPF (Extended Berkeley Packet Filter), DPDK, NAPI, Skb (Socket Buffer)
**Plain:** A Linux feature that runs a tiny program on every incoming network packet right at the network card's driver, so bad traffic can be thrown away very early and fast.
**Simple:** A bouncer at the car park entrance, turning troublemakers away before they reach the club door.

### initcall levels (module_init ordering)
**Meaning:** The ordered stages, such as early, core, subsys, fs, device and late, in which built-in Linux kernel init functions run at boot; module_init maps to the device level when code is built in.
**Usage:** "The driver probes before its clock provider exists, so move the provider to subsys_initcall or use deferred probe."
**Related:** Init Function, LKM (Loadable Kernel Module), probe and remove callbacks
**Plain:** Linux starts its built-in parts in a set order of stages at boot, so basic services exist before the parts that depend on them.
**Simple:** Building a house: foundation, then walls, then roof, then furniture.

### sched_ext (extensible scheduler class, scx)
**Meaning:** A Linux scheduler class, added in 6.12, whose behaviour is defined by BPF programs loaded at run time. It lets people try scheduling policies for games or servers without rebuilding the kernel. If the program fails or stalls, tasks return to the default scheduler.
**Usage:** "Let's try a latency-focused sched_ext scheduler on the test servers before we touch the kernel config."
**Related:** eBPF, CFS and EEVDF, kfunc, BPF verifier
**Plain:** You can swap the rules by which Linux shares processor time while the system runs. If the new rules fail, the old ones return.
**Simple:** A substitute coach may run the training, but if things go wrong the head coach takes over at once.

### libbpf (BPF skeleton)
**Meaning:** The main C library for loading eBPF programs, creating maps and attaching to hooks. It applies CO-RE relocations so one binary runs on different kernels, and its generated skeleton header gives typed access to programs and maps.
**Usage:** "Port the tool from BCC to libbpf so we don't have to ship a compiler to every server."
**Related:** BTF / CO-RE, BPF maps, eBPF
**Plain:** The standard building block for loading small monitoring or network programs into the Linux kernel.
**Simple:** A travel adapter that makes the same plug fit the sockets of many countries.

### kfunc (BPF kernel function)
**Meaning:** A kernel function that is explicitly made callable from eBPF programs. Unlike classic BPF helpers, kfuncs are not a stable interface and may change or vanish between kernel versions.
**Usage:** "That kfunc exists only from the newer kernel on, so the program needs a fallback."
**Related:** eBPF, BPF verifier, no stable kernel ABI, sched_ext
**Plain:** A function inside the kernel that small add-on programs are allowed to call, with no promise that it stays the same.
**Simple:** Using a neighbour's garden tap: it's allowed, but it may be moved without notice.

### AF_XDP (XDP socket, XSK)
**Meaning:** A Linux socket type that passes raw packets from an XDP program straight to a user-space application through shared memory rings. It reaches high packet rates without replacing the kernel driver, unlike DPDK.
**Usage:** "We moved the capture path to AF_XDP and kept the normal driver for everything else."
**Related:** XDP, DPDK, Ring Buffer, NAPI
**Plain:** A fast lane that hands network packets directly to a program, skipping most of the usual processing.
**Simple:** A priority hatch at the post office where your parcels skip the sorting hall.

### folio (struct folio)
**Meaning:** The Linux kernel type for a group of one or more contiguous pages handled as one unit, always referring to the first page. It is replacing struct page in memory management and file systems, and allows larger units in the page cache.
**Usage:** "This out-of-tree file system won't build, the callback now takes a folio instead of a page."
**Related:** Page cache, buddy allocator, Transparent huge pages, no stable kernel ABI
**Plain:** Linux now manages memory in bundles of pages instead of only single ones.
**Simple:** Handling a stapled booklet as one item instead of counting loose sheets.

### RCU stall
**Meaning:** A kernel warning that a CPU or task has kept an RCU grace period from finishing for too long, by default 21 seconds in mainline. Typical causes are endless loops with interrupts or preemption off, starved threads or an overloaded virtual machine host.
**Usage:** "The log shows an RCU stall on CPU 3, so look at its backtrace for the loop that never yields."
**Related:** RCU, Soft Lockup, hung task, NMI
**Plain:** The system warns that one processor core has held up a clean-up job for far too long.
**Simple:** A cleaner who cannot close the pool because one swimmer never gets out.

### hung task (khungtaskd)
**Meaning:** A Linux task that stays in uninterruptible sleep longer than a limit, 120 seconds by default. The kernel then logs its stack trace. The usual cause is storage or a network file system that no longer answers, or a deadlock on a lock.
**Usage:** "The hung task report shows ten processes waiting on the same NFS mount."
**Related:** uninterruptible sleep, Soft Lockup, RCU stall, Deadlock
**Plain:** Linux reports that a program has been waiting for something for over two minutes and cannot even be stopped.
**Simple:** A customer on hold so long that the phone company itself sends a notice.

### magic SysRq key (SysRq trigger)
**Meaning:** A Linux key combination, also available through /proc/sysrq-trigger, that sends commands straight to the kernel: dump tasks, sync disks, remount read-only or reboot. It often works when nothing else responds, and can be restricted for security.
**Usage:** "The box is frozen, but SysRq-W still printed the blocked tasks on the serial console."
**Related:** Kernel Panic, kdump, hung task, serial console
**Plain:** A special key command that reaches the core of Linux even when everything else is frozen.
**Simple:** The hidden reset pin on a router that works when the menus no longer do.

### KUnit (kernel unit testing framework)
**Meaning:** The unit testing framework built into the Linux kernel. Tests are kernel code that can run in seconds under User Mode Linux or in QEMU, without real hardware.
**Usage:** "Add a KUnit test for the descriptor parser so we don't need the board to check it."
**Related:** unit test, QEMU, syzkaller
**Plain:** A tool for testing small parts of the Linux kernel on their own, quickly and without special hardware.
**Simple:** Testing a light bulb in a socket on the bench before fitting it in the ceiling.

### Coccinelle (spatch, semantic patch)
**Meaning:** A tool that finds and rewrites C code by its structure, described in a semantic patch. Kernel developers use it to change an API across thousands of files and to find known bug patterns.
**Usage:** "Write a semantic patch for the rename, nobody is going to edit 400 drivers by hand."
**Related:** checkpatch.pl, refactoring
**Plain:** A search and replace tool that understands code, so it can change the same pattern in many files correctly.
**Simple:** Telling an assistant to swap every salad side for soup, however the dish is worded on the menu.

### KFENCE (Kernel Electric Fence)
**Meaning:** A sampling memory error detector for the Linux kernel. It places a few allocations next to guard pages and reports out-of-bounds, use-after-free and invalid free errors. Its cost is low enough for production, but it catches only what it happens to sample.
**Usage:** "KFENCE caught the use-after-free on one of 5,000 machines, now reproduce it with KASAN."
**Related:** KASAN, Slab Allocator, guard page
**Plain:** A light memory check that watches only a few random spots, so it can stay on in real systems.
**Simple:** Random ticket checks on a train: cheap, and over many trips they find someone.

### syzbot
**Meaning:** The automated service that fuzzes Linux and other kernels with syzkaller, mails crash reports to the developers and tracks fixes. It often includes a small reproducer and can test a proposed patch on request.
**Usage:** "Reply to the syzbot mail with the patch and let it test the reproducer."
**Related:** syzkaller, KASAN, LKML, Fixes tag
**Plain:** A robot that constantly attacks test kernels, reports every crash it finds and checks whether a fix works.
**Simple:** A tireless toy tester who shakes every toy until it breaks and sends the maker a note.

### LTS kernel (longterm kernel, stable kernel)
**Meaning:** A Linux release that maintainers keep supplying with backported fixes for years, while ordinary stable releases end soon after the next version. Usually one release per year is chosen. Products and distributions build on them to avoid constant upgrades.
**Usage:** "Base the board support on the LTS kernel, or we'll be out of security fixes in three months."
**Related:** mainline kernel, Fixes tag, GKI, merge window
**Plain:** A Linux version that gets repairs for years instead of only a few months.
**Simple:** A car model whose maker promises spare parts for years, unlike the limited edition.

### merge window (kernel release cycle, -rc)
**Meaning:** The two weeks after a Linux release in which new features are merged. After that come weekly release candidates, usually up to rc7 or rc8, with fixes only. A feature that misses it waits for the next cycle of about nine to ten weeks.
**Usage:** "The driver isn't in the maintainer's tree yet, so it won't make this merge window."
**Related:** linux-next, mainline kernel, LTS kernel, feature freeze
**Plain:** A short period in which new features may be added to Linux. Afterwards only repairs are allowed.
**Simple:** Luggage check-in: open for a while, and whoever is late takes the next flight.

### linux-next
**Meaning:** An integration tree that merges the pending work of all Linux subsystem maintainers for the next release. It reveals conflicts and build failures before the merge window opens, and is not meant for normal use.
**Usage:** "Your patch breaks the build in linux-next because another tree changed that function."
**Related:** merge window, mainline kernel, continuous integration
**Plain:** A trial version of the next Linux where everyone's changes are combined early to find clashes.
**Simple:** A dress rehearsal where all the groups share the stage for the first time.

### LKML (Linux Kernel Mailing List, lore, b4)
**Meaning:** The main mailing list of Linux development. Patches are sent, reviewed and discussed as plain text mail there and on subsystem lists. The archive lore.kernel.org keeps everything, and the tool b4 fetches and prepares patch series.
**Usage:** "Pull the series from lore with b4 and add your Tested-by."
**Related:** Signed-off-by, checkpatch.pl, merge window
**Plain:** Linux changes are discussed by email on public lists that anyone can read.
**Simple:** A town meeting held by letter, with every letter pinned to a public board.

### Signed-off-by (Developer Certificate of Origin, DCO)
**Meaning:** A line at the end of a commit message by which the author, and everyone who passes the patch on, certifies the right to submit it under the project's licence. The Linux kernel requires it, and git commit -s adds it.
**Usage:** "The patch was bounced because the Signed-off-by line is missing."
**Related:** LKML, MODULE_LICENSE, Fixes tag, commit message
**Plain:** A line that says: I am allowed to contribute this code.
**Simple:** Signing the back of a cheque before you hand it on.

### Fixes tag (Fixes: line, Cc stable)
**Meaning:** A commit message line in the Linux kernel that names the commit which introduced the bug being fixed. Tools and maintainers use it to decide which stable kernels need the fix, often together with a Cc to the stable list.
**Usage:** "Add a Fixes tag so the backport goes to every kernel that has the bug."
**Related:** LTS kernel, git bisect, Signed-off-by, syzbot
**Plain:** A note in a repair that names the exact change that caused the fault.
**Simple:** A product recall notice that lists the batch where the fault began.

### GKI (Generic Kernel Image, Android Common Kernel)
**Meaning:** Google's single Android kernel binary per version, with chip and device code moved into separate vendor modules. The modules rely on a kernel module interface that is kept stable within that branch, so the kernel can be updated separately.
**Usage:** "You can't patch the core kernel on a GKI device, so put the change into a vendor module."
**Related:** LKM, EXPORT_SYMBOL / EXPORT_SYMBOL_GPL, LTS kernel, no stable kernel ABI
**Plain:** Android phones share one common system core, and each maker adds its own parts as separate pieces.
**Simple:** One standard engine for many cars, with each brand bolting on its own parts.

### dma-buf (DMA buffer sharing, dma-fence)
**Meaning:** The Linux framework for sharing one memory buffer between drivers and processes through a file descriptor, for example from camera to GPU to display without copying. Its companion dma-fence signals when a device has finished with the buffer.
**Usage:** "Export the camera frame as a dma-buf and import it in the GPU driver, then we save two copies."
**Related:** DRM/KMS, V4L2, GEM and TTM, Scatter-Gather List
**Plain:** Several devices use the same piece of memory instead of each making its own copy.
**Simple:** Passing one photo around the table instead of printing a copy for each guest.

### GEM and TTM (Graphics Execution Manager, DRM memory management)
**Meaning:** The two memory managers in the Linux graphics subsystem. GEM offers a simple interface for buffer objects and handles, and TTM moves buffers between video and system memory, which cards with their own memory need. Many drivers use both.
**Usage:** "The integrated GPU driver only needs GEM helpers, but the discrete one uses TTM for VRAM eviction."
**Related:** DRM/KMS, dma-buf, DMA Buffer
**Plain:** The parts of Linux that hand out and move memory for graphics cards.
**Simple:** A stage crew that decides which props wait backstage and which go back to storage.

### ioremap (__iomem, readl, writel)
**Meaning:** The Linux function that maps a device's physical register range into kernel address space. The returned __iomem pointer must be accessed with helpers such as readl and writel, not dereferenced directly, so that access size and ordering are right.
**Usage:** "Use devm_ioremap_resource and readl, a plain pointer read may be reordered or split."
**Related:** MMIO, BAR, posted write flush, devm_* managed resources
**Plain:** It makes a device's control registers reachable as memory addresses, to be used only with special read and write functions.
**Simple:** A bank counter with a hatch: you may pass things through, but not reach over it.

### MODULE_DEVICE_TABLE (modalias, module autoloading)
**Meaning:** A Linux macro that exports a driver's list of supported device IDs into the module file. When a device appears, udev uses its modalias string to load the matching module. If the macro is missing, the driver works only after loading it by hand.
**Usage:** "The module never autoloads because somebody forgot the MODULE_DEVICE_TABLE line."
**Related:** udev, insmod / modprobe / rmmod / lsmod, PCI vendor ID and device ID, compatible string
**Plain:** A driver carries a list of the devices it supports, so Linux can load it automatically when one is plugged in.
**Simple:** A plumber's advert listing which boilers they repair, so the right one gets called.

### compatible string (of_match_table)
**Meaning:** A text property in a device tree node, such as vendor,chip, that names the hardware. A Linux driver lists the strings it supports in its of_match_table, and probe is called only on a match. Listing a more general string second allows a fallback.
**Usage:** "Probe never runs because the compatible string in the device tree has a typo."
**Related:** device tree, probe and remove callbacks, platform device / platform driver, MODULE_DEVICE_TABLE
**Plain:** A name in the hardware description that lets Linux pick the right driver for a chip.
**Simple:** The model number on a printer that tells you which cartridge to buy.

### device tree overlay (DTBO)
**Meaning:** A small compiled device tree fragment that adds or changes nodes in a base device tree, applied by the bootloader or, on some systems, at run time. Boards use overlays to describe add-on modules without a separate full tree for each combination.
**Usage:** "Load the overlay for the display board instead of editing the main device tree."
**Related:** device tree, compatible string, U-Boot, pinctrl
**Plain:** An add-on sheet that changes the description of a board's hardware when an extra module is attached.
**Simple:** A sticker on a restaurant menu that adds today's special without reprinting it.

### deferred probe (-EPROBE_DEFER)
**Meaning:** A Linux mechanism for drivers that depend on something not ready yet, such as a clock or regulator. Probe returns -EPROBE_DEFER and the kernel tries again after other drivers have loaded. If the dependency never appears, the device stays unbound.
**Usage:** "The panel is stuck in deferred probe because its regulator driver isn't built."
**Related:** probe and remove callbacks, common clock framework / regulator framework, initcall levels
**Plain:** A driver says it cannot start yet, and Linux asks it again later once more parts are ready.
**Simple:** A cook who cannot start the sauce until the shopping arrives and is asked again later.

### static key (jump label, static branch)
**Meaning:** A Linux technique for rarely changed switches in very hot code. The condition is compiled as a no-op or jump and patched in the running kernel when the switch flips, so a disabled feature costs almost nothing.
**Usage:** "Hide the debug check behind a static key, it sits in the packet fast path."
**Related:** tracepoint, NOP, self-modifying code, READ_ONCE / WRITE_ONCE
**Plain:** A switch built into the code itself, so checking it takes practically no time.
**Simple:** Moving a railway switch once instead of asking every train where it wants to go.

### cpufreq governor (schedutil, performance, powersave)
**Meaning:** The Linux policy that chooses a CPU's clock speed, such as schedutil, which follows scheduler load, or performance, which favours high speed. The choice affects latency and benchmark results, and some drivers let the hardware decide within limits.
**Usage:** "Set the governor to performance before you benchmark, otherwise the numbers jump around."
**Related:** CPU P-states / C-states, CFS and EEVDF, runtime power management
**Plain:** The rule by which Linux decides how fast the processor should run at the moment.
**Simple:** A driver's style: always full throttle, or only as fast as traffic requires.

### pstore (ramoops, persistent store)
**Meaning:** A Linux mechanism that saves the last kernel messages or an oops where they survive a reboot, such as reserved RAM with ramoops or firmware storage. After restarting, they appear as files under /sys/fs/pstore. It helps on devices without a serial console.
**Usage:** "No UART on the production unit, so enable ramoops and read pstore after the reboot."
**Related:** Oops, kdump, Kernel Panic
**Plain:** Linux keeps its last messages in a safe spot, so you can read them after a crash and restart.
**Simple:** A diver's slate: the last notes are still there after coming up.

### decode_stacktrace.sh (oops decoding, faddr2line)
**Meaning:** A script in the Linux source tree that turns the function and offset entries of an oops into source files and line numbers. It needs the vmlinux with debug information from exactly the same build.
**Usage:** "Run the log through decode_stacktrace.sh with our vmlinux, then we'll see the exact line."
**Related:** Oops, addr2line, kallsyms, vmlinux / bzImage
**Plain:** A script that turns a crash report full of addresses into file names and line numbers.
**Simple:** Turning map coordinates into a street address.

### USB gadget (configfs gadget, UDC)
**Meaning:** The Linux subsystem that makes a board act as a USB device, such as a network adapter, serial port, disk or keyboard. Functions are combined through configfs, and a USB device controller (UDC) driver handles the hardware.
**Usage:** "Set up a gadget with serial and network, then one cable to the laptop is enough."
**Related:** USB CDC, USB endpoint, HID report descriptor, USB device/host/OTG
**Plain:** Linux makes a small computer look like a USB stick, keyboard or network card to another computer.
**Simple:** An actor who plays the waiter at one table and the guest at another.

### Linux kernel
**Meaning:** The core of Linux systems, managing processes, memory and hardware. Most drivers live in its source tree under one GPL license, are built with it and change with its internal interfaces, which have no stability promise for out-of-tree code.
**Usage:** "Upstream it into the Linux kernel, then API changes get fixed along with everyone else's."
**Related:** LKM (Loadable Kernel Module), mainline kernel, out-of-tree module
**Plain:** The central program of Linux that controls the hardware and shares it among all other programs.
**Simple:** The engine under the hood that many different car bodies are built around.

### kernel log (dmesg, kernel ring buffer)
**Meaning:** The in-memory ring buffer where the Linux kernel and drivers write messages with severity levels, read with dmesg or the journal. Old entries are overwritten when it fills, and rate limiting keeps a noisy driver from flooding it.
**Usage:** "Check dmesg right after plugging it in, the probe error will be there."
**Related:** call trace (Linux oops backtrace), printk, dynamic debug, kernel oops
**Plain:** The system core's running diary, where drivers note what they did and what went wrong.
**Simple:** A whiteboard of fixed size: when it's full, the oldest notes are wiped to make room.

### process descriptor lookup (current macro)
**Meaning:** In Linux, current yields a pointer to the task_struct of the task running on this CPU. Drivers use it to learn about the calling process in system call paths. In interrupt context it points at whatever was interrupted, so it means nothing there.
**Usage:** "Don't log current in the ISR, that's just whoever happened to be running."
**Related:** arbitrary thread context, task_struct, process, per-CPU data
**Plain:** A shortcut in Linux for asking which task is running on this processor right now.
**Simple:** Looking at who is sitting at the desk now, which tells you nothing about who rang the alarm.

### virtual file system (VFS)
**Meaning:** The Linux layer that gives every file system and many devices one interface. It handles paths, inodes and open files and calls the operations a file system or driver registered, which is why open, read and ioctl reach a driver.
**Usage:** "Fill in file_operations and the VFS routes the user's read to your function."
**Related:** file descriptor, dentry (directory entry cache), character device, file system driver
**Plain:** A middle layer that lets programs use all kinds of disks and devices as if they were files.
**Simple:** A universal power adapter: your plug stays the same whatever socket is behind it.

### dentry (directory entry cache)
**Meaning:** A Linux object linking a name within a directory to its inode. Dentries are cached in memory so path lookups avoid reading the disk, and file system code must keep them consistent on rename and delete and respect their reference counts.
**Usage:** "The stale dentry still resolves the old name after the server side rename."
**Related:** virtual file system (VFS), inode, page cache, file system driver
**Plain:** Linux's remembered note of which file a name points to, so it need not look it up on disk again.
**Simple:** Speed dial: after looking up a number once, the name leads there immediately.

### file descriptor
**Meaning:** A small integer a process uses to refer to an open file, device or socket. The kernel maps it to a file object, and a driver's private data hangs off that object. The driver's release runs only when the last reference is closed.
**Usage:** "The fd was duplicated across fork, so release isn't called when one side closes."
**Related:** virtual file system (VFS), handle, character device
**Plain:** A number that stands for something a program has opened, such as a file or a device.
**Simple:** Your order number at a counter: short to say, and the staff know what it refers to.

### page cache
**Meaning:** Memory in which the Linux kernel keeps file contents. Reads are served from it when possible and writes land there first, to be written back later, so a block or file system driver often sees I/O long after the program called write.
**Usage:** "The write returned fast because it only hit the page cache, fsync is what reaches our device."
**Related:** virtual file system (VFS), paging I/O vs cached I/O, writeback, demand paging
**Plain:** The system keeps recently used file data in memory, so it does not have to fetch it from disk each time.
**Simple:** Keeping the books you use often on your desk instead of walking to the shelf every time.

### writeback (dirty pages)
**Meaning:** The Linux mechanism that writes changed page cache pages, called dirty pages, to disk some time after the program's write call returned. Flusher threads do it in the background, and fsync forces it for one file. Filesystem and block driver code must handle the resulting requests.
**Usage:** "The write returns instantly because it only dirtied the page cache, the real I/O happens at writeback."
**Related:** page cache, fsync, dirty ratio, block layer
**Plain:** The system first keeps your changes in memory and saves them to the disk a bit later. This makes saving feel fast.
**Simple:** You jot changes on sticky notes all morning and copy them into the binder during a quiet moment.

### ext4
**Meaning:** The long-standing general-purpose Linux filesystem and the default of many distributions. It uses a journal to keep metadata consistent after a crash and extents to describe large files efficiently. In kernel terms it is a filesystem driver that plugs into the virtual filesystem layer.
**Usage:** "Keep the root partition on ext4, the initramfs already has everything it needs for it."
**Related:** journaling, VFS (virtual file system), fsck, Btrfs and XFS
**Plain:** ext4 is a common way Linux organizes files on a disk. It keeps a short diary of changes so a power cut doesn't leave the structure broken.
**Simple:** A mover writes down each step before doing it. After an interruption, the list shows what still needs finishing.

### Btrfs and XFS
**Meaning:** Two widely used Linux filesystem drivers. Btrfs is copy-on-write and offers snapshots, checksums and subvolumes. XFS is a journaling filesystem built for large volumes and parallel I/O, which can be grown while mounted but is not designed to be shrunk.
**Usage:** "We use XFS for the big data volume and Btrfs where we want snapshots before upgrades."
**Related:** ext4, copy-on-write, snapshot, journaling
**Plain:** These are two other ways for Linux to organize a disk. One is good at saving earlier states of your files, the other at handling very large amounts of data.
**Simple:** One is a photo album that keeps old versions of each page, the other a huge warehouse where many forklifts work at once.

### mount (mounting a file system)
**Meaning:** The operation that attaches a filesystem on a device, or a virtual one such as proc, to a directory in the single directory tree. The kernel picks the filesystem driver, reads the superblock and then routes all accesses under that directory to it.
**Usage:** "The mount fails with unknown filesystem type because the module for it isn't loaded."
**Related:** VFS (virtual file system), superblock, fstab, umount
**Plain:** Mounting makes the contents of a disk show up as a folder. Until then the files are there but you can't reach them.
**Simple:** Plugging a drawer into a cabinet. Once it slides into its slot, you can open it and take things out.

### initramfs (initrd)
**Meaning:** A small root filesystem in a compressed archive that the boot loader places in memory for the kernel. Its early programs load the modules needed to reach the real root disk, such as storage, encryption or RAID drivers, and then switch over to it.
**Usage:** "You added the driver to the system but not to the initramfs, so it can't find the root disk at boot."
**Related:** kernel module, root file system, boot loader, dracut
**Plain:** A tiny temporary system that starts first and fetches what is needed to open the real disk. Then it hands over.
**Simple:** A small toolbox left outside a locked workshop, holding just the keys and tools you need to get inside.

### DKMS (Dynamic Kernel Module Support)
**Meaning:** A framework that keeps the source of out-of-tree kernel modules on the system and rebuilds them automatically when a new kernel is installed. It matters because the kernel has no stable internal module interface, so a binary built for one kernel usually won't load on another.
**Usage:** "The GPU module disappeared after the update, check whether the DKMS build failed for missing headers."
**Related:** out-of-tree module, kernel headers, vermagic, modprobe
**Plain:** A helper that rebuilds extra hardware drivers each time the core of the system is updated, so they keep working.
**Simple:** A tailor who keeps your suit pattern and sews a new one whenever your size changes.

### invalid module format (vermagic mismatch)
**Meaning:** The error when the kernel refuses to load a module whose build information doesn't match the running kernel. The vermagic string records the kernel release and key build options. The kernel log shows the expected and the found value.
**Usage:** "insmod says invalid module format, you built against the wrong headers, compare modinfo with uname -r."
**Related:** DKMS (Dynamic Kernel Module Support), modinfo, kernel headers, insmod
**Plain:** The driver was made for a different version of the system core, so the system refuses to use it.
**Simple:** A battery pack from another drill model. It looks close, but it doesn't click into place.

### Unknown symbol in module
**Meaning:** A module load error meaning the module refers to a function or variable that the running kernel doesn't export to it. Common causes are a missing dependency module, a disabled config option, a changed kernel version or a GPL-only export used by a non-GPL module. The kernel log names the symbol.
**Usage:** "Unknown symbol usually means you used insmod, modprobe would have loaded the dependency first."
**Related:** EXPORT_SYMBOL, modprobe, depmod, MODULE_LICENSE
**Plain:** The driver asks the system for a tool it doesn't offer, so the driver can't be loaded.
**Simple:** A recipe calls for an oven attachment your kitchen doesn't have, so you can't even start cooking.

### Key was rejected by service
**Meaning:** The message modprobe or insmod prints when the kernel rejects a module's signature, typically because the module is unsigned or signed with an untrusted key while signature enforcement is on, as it often is with Secure Boot. Signing with an enrolled key, such as a machine owner key, fixes it.
**Usage:** "Key was rejected by service after the rebuild, sign the module with our MOK and enroll the certificate."
**Related:** module signing, Secure Boot, MOK (Machine Owner Key), mokutil
**Plain:** The system only accepts drivers with a trusted digital signature, and this one has none it recognizes.
**Simple:** A door guard turns you away because your badge wasn't issued by an office the guard knows.

### modprobe blacklist (module denylist)
**Meaning:** A configuration line in /etc/modprobe.d that stops a module from being loaded automatically through its hardware aliases. It doesn't block explicit loading or loading as a dependency. To apply it early, the initramfs often has to be rebuilt.
**Usage:** "Blacklist the open driver and regenerate the initramfs, otherwise it grabs the card first."
**Related:** modprobe, udev (systemd-udevd), initramfs (initrd), module alias
**Plain:** A list of drivers the system should not start on its own. It's used when the wrong driver keeps taking over a device.
**Simple:** A note at reception saying not to call this technician automatically, though you may still phone them yourself.

### udev (systemd-udevd)
**Meaning:** The user-space daemon that receives device events from the kernel, applies rules and loads matching modules, sets permissions and creates stable symlinks under /dev. The device nodes themselves usually come from devtmpfs. Driver authors rely on it for naming and autoloading.
**Usage:** "The module doesn't autoload because udev sees no matching alias, add MODULE_DEVICE_TABLE."
**Related:** uevent (kobject uevent), udev rule, devtmpfs, MODULE_DEVICE_TABLE
**Plain:** A background program that notices new hardware and gets it ready: right driver, right name, right access rights.
**Simple:** A front desk clerk who greets every new arrival, prints a name tag and calls the right colleague.

### udev rule
**Meaning:** A line in a rules file that matches device events by attributes such as subsystem, vendor ID or serial number, then sets ownership and mode, adds a symlink, or starts something. Local rules go in /etc/udev/rules.d.
**Usage:** "Add a udev rule so the debug probe is accessible without sudo and always shows up under the same name."
**Related:** udev (systemd-udevd), udevadm, uevent (kobject uevent), device node
**Plain:** A short written instruction that says what should happen when a certain device is plugged in.
**Simple:** A sorting note: any parcel from this sender goes to shelf three and gets a blue sticker.

### uevent (kobject uevent)
**Meaning:** A message the kernel sends to user space over a netlink socket when a kernel object is added, removed or changed. It carries the action, the sysfs path and variables such as the module alias. A driver can emit its own with kobject_uevent.
**Usage:** "Run udevadm monitor and see whether a uevent arrives when you plug it in."
**Related:** udev (systemd-udevd), netlink, sysfs, kobject
**Plain:** A little notice from the system core saying that a device appeared, left or changed.
**Simple:** A doorbell with a label: it rings when something arrives and tells you what it is.

### lspci, lsusb and lsblk
**Meaning:** Command line tools that list PCI devices, USB devices and block devices. For driver work, lspci -k shows which kernel driver is bound to each PCI device, and the numeric vendor and device IDs tell you what a driver's ID table must match.
**Usage:** "Run lspci -nnk and send me the IDs and the driver in use for the network card."
**Related:** sysfs, PCI device ID table, modinfo, dmesg
**Plain:** Three commands that show what hardware is in the machine: internal cards, plugged USB gadgets and drives.
**Simple:** A roll call of the building: one list for each floor, showing who is there and who is looking after them.

### ethtool
**Meaning:** The tool for reading and changing network driver and hardware settings through the kernel's ethtool interface: link speed, offloads, ring sizes, interrupt coalescing and driver statistics. A network driver supports it by implementing ethtool_ops.
**Usage:** "ethtool -S shows rx drops climbing, try a bigger receive ring."
**Related:** ethtool_ops, NAPI, ring buffer, interrupt coalescing
**Plain:** A command that shows how a network card is doing and lets you adjust its settings.
**Simple:** The dashboard and seat controls of a car, but for your network card.

### driver binding in sysfs (bind, unbind, driver_override)
**Meaning:** Files under /sys that let you attach or detach a driver by hand. Writing a device address to a driver's unbind or bind file releases or claims the device, and driver_override forces a particular driver to match it.
**Usage:** "Unbind it from the network driver, set driver_override to vfio-pci and bind it for passthrough."
**Related:** sysfs, probe, VFIO, driver model
**Plain:** A manual switch for choosing which driver is in charge of a device, without restarting the computer.
**Simple:** Taking one operator off a machine and assigning another while the factory keeps running.

### device tree source (DTS, DTB)
**Meaning:** A text description of board hardware that the kernel can't discover itself, such as addresses, interrupts and GPIOs. DTS files are compiled by dtc into a binary DTB that the boot loader hands to the kernel, and drivers match on the compatible string.
**Usage:** "The probe never runs because the compatible string in the DTS doesn't match the driver's table."
**Related:** compatible string, device tree overlay, platform driver, dtc
**Plain:** A written map of which parts are wired to a circuit board, so the system knows what is there.
**Simple:** A labeled fuse box diagram. Without it you'd have no way to know what each wire leads to.

### device tree binding (YAML schema)
**Meaning:** The documented contract for a device tree node: its compatible string and which properties are required or allowed. Bindings are written as YAML schemas in the kernel tree, and device tree files and examples are validated against them before a driver is accepted.
**Usage:** "Send the binding as a separate patch and run dt_binding_check before you post the series."
**Related:** device tree source (DTS, DTB), compatible string, dtc
**Plain:** A form that says which details must be written down for a certain chip, and in what shape.
**Simple:** An application form with required fields. A tool checks that nothing is missing or filled in wrongly.

### ioctl numbering macros (_IO, _IOR, _IOW, _IOWR)
**Meaning:** Macros that build an ioctl command number from a type letter, a sequence number, a direction and the argument size. Read and write are named from the application's point of view, so _IOW passes data into the kernel.
**Usage:** "Define it with _IOW and the struct type, don't invent a raw number."
**Related:** unlocked_ioctl, compat ioctl (32-bit compatibility), UAPI headers (include/uapi)
**Plain:** A standard way to give each special driver command its own number that also says how much data travels and which way.
**Simple:** Parcel labels that show the department, the order number, whether something is sent or returned, and the size.

### compat ioctl (32-bit compatibility)
**Meaning:** The compat_ioctl handler that a driver provides so 32-bit programs can use it on a 64-bit kernel. Structures with pointers or long fields differ in layout between the two and need translation. Designing with fixed-width types avoids most of the work.
**Usage:** "The old 32-bit client gets ENOTTY, hook up compat_ioctl or use compat_ptr_ioctl."
**Related:** unlocked_ioctl, ioctl numbering macros (_IO, _IOR, _IOW, _IOWR), struct padding
**Plain:** Extra code so that older, smaller-format programs can still talk to a driver on a newer system.
**Simple:** A clerk who accepts the old paper form and copies its fields into the new layout.

### unlocked_ioctl
**Meaning:** The file_operations callback that handles ioctl commands for a character device. The name dates from the removal of the Big Kernel Lock: the kernel takes no global lock around it, so the driver must do its own locking.
**Usage:** "Two threads can be inside unlocked_ioctl at once, protect the device state with a mutex."
**Related:** file_operations, compat ioctl (32-bit compatibility), character device, mutex
**Plain:** The part of a driver that receives special commands from programs. Nothing stops two of them arriving at the same time.
**Simple:** A service window with no queue barrier, so the person behind it must make sure customers are handled one at a time.

### seq_file
**Meaning:** A kernel helper for producing the contents of virtual files in procfs or debugfs that may be longer than one buffer. The driver supplies iterator callbacks or a single show function and prints with seq_printf, while seq_file handles offsets and partial reads.
**Usage:** "Use single_open and seq_printf for the stats file instead of juggling the read offset yourself."
**Related:** procfs, debugfs, single_open
**Plain:** A ready-made helper that lets a driver print long reports that programs can read piece by piece.
**Simple:** A ticket printer that keeps track of where it stopped, so a long receipt comes out correctly in sections.

### sysfs attribute (DEVICE_ATTR, show and store)
**Meaning:** A file in sysfs that exposes one value of a device. The driver defines it with DEVICE_ATTR and friends, implementing show for reads and store for writes. The convention is one value per file, formatted with sysfs_emit.
**Usage:** "Expose the fan mode as a sysfs attribute, not through a custom ioctl."
**Related:** sysfs, sysfs_emit, attribute group, kobject
**Plain:** A tiny file through which you can read or change one setting of a device.
**Simple:** A single labeled knob with its own small display on the side of a machine.

### sysctl (/proc/sys)
**Meaning:** The interface for reading and changing kernel parameters at run time, visible as files under /proc/sys and managed with the sysctl command. Kernel code can register its own entries with a handler. Persistent values go in /etc/sysctl.d.
**Usage:** "Set the sysctl live to test it, then add it to /etc/sysctl.d so it survives a reboot."
**Related:** procfs, vm.swappiness, module parameter, kernel command line (boot parameters)
**Plain:** Settings of the system core that you can change while the computer is running.
**Simple:** Adjusting the thermostat while the heating runs, with no need to switch the whole house off.

### kernel command line (boot parameters)
**Meaning:** A string of options the boot loader passes to the kernel, such as the root device, console settings or driver parameters in the form module.parameter=value. It is readable in /proc/cmdline and is the usual way to set things before any user space exists.
**Usage:** "Add the module parameter to the kernel command line, the driver is built in so modprobe.d won't apply."
**Related:** boot loader, module parameter, initramfs (initrd), earlycon
**Plain:** A line of settings handed to the system core at the very moment it starts.
**Simple:** Instructions shouted to a taxi driver as you get in, before the ride begins.

### cgroups (control groups)
**Meaning:** The kernel feature that organizes processes into a hierarchy and limits and accounts their CPU, memory and I/O through controllers. Version 2 uses a single unified hierarchy. Containers and service managers are built on it, and memory limits can trigger the OOM killer inside one group.
**Usage:** "The process was OOM killed by its cgroup limit, the machine still had free memory."
**Related:** namespaces (Linux namespaces), OOM killer (out-of-memory killer), scheduler, systemd
**Plain:** A way to put programs into groups and give each group a budget of processor time, memory and disk speed.
**Simple:** Household envelopes of cash: when the food envelope is empty, that spending stops even if the others are full.

### namespaces (Linux namespaces)
**Meaning:** A kernel feature that gives a set of processes its own view of a global resource, such as process IDs, mounts, network, users or hostname. Subsystem and driver code that keeps global state must decide how it behaves per namespace.
**Usage:** "The driver looks up the PID in the initial namespace, so it breaks inside containers."
**Related:** cgroups (control groups), unshare, network namespace and veth, capabilities (CAP_SYS_ADMIN, CAP_NET_ADMIN)
**Plain:** A way to make programs believe they have their own private computer, while they share one system core.
**Simple:** Apartments in one building: each has its own room numbers, yet they share the same foundation and pipes.

### seccomp (system call filter)
**Meaning:** A kernel facility that restricts which system calls a process may make. In filter mode a BPF program inspects the call number and arguments and allows, denies or traps it. Less reachable kernel code means fewer ways to attack a buggy driver.
**Usage:** "The sandbox's seccomp profile blocks that ioctl, so the library fails with EPERM inside the container."
**Related:** BPF, system call, capabilities (CAP_SYS_ADMIN, CAP_NET_ADMIN), LSM (Linux Security Modules, SELinux, AppArmor)
**Plain:** A filter that limits what a program may ask the system core to do.
**Simple:** A hotel phone that can only dial reception and emergency numbers, whatever the guest tries.

### capabilities (CAP_SYS_ADMIN, CAP_NET_ADMIN)
**Meaning:** Linux splits root's power into separate privileges that can be granted individually. Driver code checks them with capable or ns_capable before dangerous operations, for example CAP_NET_ADMIN for network configuration. CAP_SYS_ADMIN is very broad and best avoided in new checks.
**Usage:** "Gate that ioctl with capable, right now any user with access to the node can flash firmware."
**Related:** capable, user namespace, LSM (Linux Security Modules, SELinux, AppArmor), seccomp (system call filter)
**Plain:** Instead of one all-powerful administrator key, there are many small keys, each opening one kind of door.
**Simple:** The cleaner gets the office key, the technician gets the server room key, and nobody needs the whole bunch.

### LSM (Linux Security Modules, SELinux, AppArmor)
**Meaning:** The framework of hooks in the kernel where security modules can allow or deny actions such as opening a file, loading a module or creating a socket. SELinux uses labels and policy, AppArmor uses per-program path profiles. Denials appear in the logs.
**Usage:** "Permissions look fine, check the audit log, SELinux is probably denying access to the device node."
**Related:** capabilities (CAP_SYS_ADMIN, CAP_NET_ADMIN), SELinux, AppArmor, audit log
**Plain:** An extra layer of security rules inside the system core that can say no even when normal file permissions say yes.
**Simple:** Your ticket gets you into the concert, but a second guard still checks whether you may go backstage.

### KASLR (kernel address space layout randomization)
**Meaning:** Loading the kernel and its modules at randomized virtual addresses on each boot, so attackers can't rely on fixed locations. For debugging it means raw addresses must be adjusted or symbolized, and drivers must not print real kernel pointers to logs.
**Usage:** "Boot with nokaslr while you debug with GDB, otherwise the breakpoints land in the wrong place."
**Related:** kptr_restrict, GDB with vmlinux, kallsyms
**Plain:** The system core moves to a different spot in memory at every start, which makes it harder to attack.
**Simple:** Moving the cash box to a new hiding place each morning, so a thief's old map is useless.

### CONFIG_ option (kernel config symbol)
**Meaning:** A Kconfig symbol, stored in .config with the CONFIG_ prefix, that decides whether a feature or driver is compiled and how. C code tests it with IS_ENABLED or ifdef, and Makefiles use it to pick object files. Dependencies are declared in Kconfig.
**Usage:** "Your driver didn't build because CONFIG_ for its bus isn't set, check depends on in Kconfig."
**Related:** Kconfig, menuconfig, defconfig, built-in vs module (=y, =m)
**Plain:** A named on or off switch that decides which features are included when the system core is built.
**Simple:** Ticking boxes on a car order form: heated seats yes, sunroof no, and the factory builds exactly that.

### built-in vs module (=y, =m)
**Meaning:** The two ways to include a kernel feature. With =y the code is linked into the kernel image and present from boot. With =m it becomes a .ko file that is loaded when needed, which keeps the image smaller and allows reloading during development.
**Usage:** "Keep it =m while you're working on it, then you can rmmod and insmod without rebooting."
**Related:** loadable kernel module, CONFIG_ option (kernel config symbol), initramfs (initrd)
**Plain:** A feature can be fixed inside the system core, or kept as a separate piece that is added only when needed.
**Simple:** A radio built into a car dashboard versus a portable one you plug in when you want it.

### defconfig
**Meaning:** A compact file of configuration choices that differ from the Kconfig defaults, used as the starting point for an architecture or board. Running make with its name generates a full .config, and savedefconfig writes a minimal one back.
**Usage:** "Start from the board defconfig, enable your driver and run savedefconfig before committing."
**Related:** Kconfig, menuconfig, CONFIG_ option (kernel config symbol)
**Plain:** A ready-made set of build settings for a particular computer or board, which you can then adjust.
**Simple:** The preset program on a washing machine: sensible settings to begin with, changed only where needed.

### cross-compiling a kernel (ARCH, CROSS_COMPILE)
**Meaning:** Building a kernel or module on one architecture to run on another, for example an ARM board from an x86 PC. ARCH selects the target architecture and CROSS_COMPILE gives the toolchain prefix. Modules must be built against that same target kernel tree.
**Usage:** "You forgot ARCH=arm64, it just configured an x86 kernel for your board."
**Related:** toolchain, defconfig, device tree source (DTS, DTB), out-of-tree module
**Plain:** Building software on your fast PC that will run on a different kind of processor, such as a small board's.
**Simple:** Cooking in a big kitchen a meal that will be eaten elsewhere, following the guest's diet rather than your own.

### livepatch (kernel live patching)
**Meaning:** A kernel mechanism that replaces functions in a running system through a special module, redirecting calls to the new code without a reboot. It suits targeted security and bug fixes. Changes to data structure layouts are difficult and need extra care.
**Usage:** "We ship that CVE fix as a livepatch and reboot in the next maintenance window."
**Related:** ftrace, kpatch, stable kernel, kexec
**Plain:** Fixing a flaw in the system core while the computer keeps running.
**Simple:** Replacing a wheel bearing on a moving escalator without stopping the riders, possible only for certain small parts.

### kexec
**Meaning:** A system call that loads another kernel into memory and jumps to it directly from the running one, skipping firmware and boot loader. It speeds up reboots and is the basis of kdump. Drivers must shut their devices down properly, or the new kernel finds them in a bad state.
**Usage:** "The card hangs after kexec because the driver has no shutdown callback."
**Related:** kdump, shutdown callback, boot loader, crash kernel
**Plain:** Restarting into a fresh system core without going through the whole power-on routine of the machine.
**Simple:** Changing drivers while the engine keeps running, rather than switching the car off and starting over.

### backport (stable backport)
**Meaning:** Applying a fix or feature from a newer kernel to an older release. Stable maintainers pick fixes marked with Cc: stable and Fixes: tags, and vendors backport more. Changed internal APIs often mean the patch has to be adapted and tested again.
**Usage:** "It applies cleanly to mainline but the backport to the LTS branch needs the old callback signature."
**Related:** stable kernel, LTS kernel, cherry-pick, vendor kernel (downstream kernel)
**Plain:** Bringing a newer repair into an older version that people still use.
**Simple:** Fitting a newly designed safety latch to last year's cabinet, which may need a slightly different screw hole.

### kernel maintainer (subsystem maintainer, MAINTAINERS)
**Meaning:** The person or group responsible for a driver or subsystem, who reviews patches, applies them to a tree and sends them upstream. The MAINTAINERS file lists who covers which paths and which mailing list to use, and get_maintainer.pl reads it for a patch.
**Usage:** "Run get_maintainer.pl before sending, otherwise the subsystem maintainer never sees it."
**Related:** patch series (git send-email), mailing list, Reviewed-by tag, mainline
**Plain:** The person in charge of one area of the system core, who decides which changes get in.
**Simple:** A section editor at a newspaper: articles for that section pass their desk before they are printed.

### patch series (git send-email)
**Meaning:** A set of logically ordered commits sent as emails to maintainers and a mailing list, usually with a cover letter. Each patch should build and make sense on its own. Revisions are marked v2, v3 and list what changed.
**Usage:** "Split it into a three patch series: binding first, then the driver, then the device tree change."
**Related:** kernel maintainer (subsystem maintainer, MAINTAINERS), checkpatch.pl, cover letter, b4
**Plain:** A change split into small numbered steps and emailed to the people who review it.
**Simple:** Sending furniture plans as numbered pages, where each step can be checked before the next one.

### staging drivers (drivers/staging)
**Meaning:** A directory for drivers that work to some degree but don't yet meet kernel quality standards. They are meant to be cleaned up and moved to a proper subsystem, or removed if nobody does. Loading one taints the kernel.
**Usage:** "That chip only has a staging driver, don't build a product on it without budget for cleanup."
**Related:** kernel taint, checkpatch.pl, mainline
**Plain:** A waiting room for drivers that are not yet good enough to be treated as finished parts of the system.
**Simple:** A trainee with a provisional badge: allowed in the building, but expected to improve or leave.

### vendor kernel (downstream kernel)
**Meaning:** A kernel tree a chip or device maker maintains with its own patches and drivers, often based on an older release. Drivers written for it may rely on private interfaces, which makes upgrading or moving to mainline hard.
**Usage:** "The camera only works on the vendor kernel, its driver never went upstream."
**Related:** mainline, upstreaming, backport (stable backport), out-of-tree module
**Plain:** A manufacturer's own modified copy of the system core, which is often behind the official one.
**Simple:** A house extension built without plans: it works, but every later renovation has to work around it.

### regression rule (never break user space)
**Meaning:** The Linux policy that a kernel update must not break existing programs that worked before. If a change to a system call, ioctl, sysfs file or behavior breaks them, it gets fixed or reverted, even if the old behavior was arguably a bug.
**Usage:** "You can't rename that sysfs file, some tool reads it and that's a regression."
**Related:** ABI stability, UAPI headers (include/uapi), revert
**Plain:** Updating the system core must not make programs that used to work stop working.
**Simple:** A city may rebuild its roads, but your house must still be reachable at the same address.

### UAPI headers (include/uapi)
**Meaning:** Kernel headers that define the interface shared with user space: ioctl numbers, structures and constants. Anything placed there becomes a long-term commitment, so structures need fixed-width types, explicit padding and room to extend.
**Usage:** "Put the struct in a uapi header and use __u32 and __u64, no longs."
**Related:** regression rule (never break user space), ioctl numbering macros (_IO, _IOR, _IOW, _IOWR), compat ioctl (32-bit compatibility)
**Plain:** The shared rulebook that programs and the system core both read so they understand each other.
**Simple:** The standard shape of a wall socket: once devices are built to fit it, you can't change it.

### kernel-doc
**Meaning:** The structured comment format, opened with /**, used to document kernel functions and types next to the code. A script extracts these comments into the documentation build and warns about missing or mismatched parameters.
**Usage:** "Add a kernel-doc comment to the exported function and say which locks the caller has to hold."
**Related:** EXPORT_SYMBOL, checkpatch.pl, Sphinx
**Plain:** A fixed way of writing notes above code so that a tool can turn them into manual pages.
**Simple:** Labels written in a standard layout, so a machine can collect them all into a catalog.
