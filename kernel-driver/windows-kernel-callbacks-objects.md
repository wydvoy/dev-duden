# Windows kernel callbacks and objects

Callbacks and kernel objects in Windows drivers.

### process creation callback (PsSetCreateProcessNotifyRoutineEx)
**Meaning:** A kernel registration that has Windows notify a driver when processes are created and exit. The Ex form gives details such as the image name and command line and lets the driver deny creation. The driver must be linked with integrity check and must unregister before unload.
**Usage:** "Our security driver blocks the launch by setting a failure status in the process notify routine."
**Related:** image load callback (PsSetLoadImageNotifyRoutine), thread creation callback (PsSetCreateThreadNotifyRoutine), ObRegisterCallbacks, EDR
**Plain:** The driver asks to be told whenever a program starts or ends, and may even refuse a start.
**Simple:** A doorkeeper who records everyone entering or leaving and can turn a visitor away at the door.

### thread creation callback (PsSetCreateThreadNotifyRoutine)
**Meaning:** A registration through which a driver is told when threads are created and terminated, with process and thread IDs. Security products watch it for threads started in another process. The routine runs often, so it must be quick.
**Usage:** "Flag it when the thread notify shows a creator process different from the target."
**Related:** process creation callback (PsSetCreateProcessNotifyRoutineEx), remote thread, EDR, PsRemoveCreateThreadNotifyRoutine
**Plain:** The driver is informed whenever a program starts or finishes a new line of work.
**Simple:** A time clock that registers every worker clocking in and out, so odd arrivals stand out.

### image load callback (PsSetLoadImageNotifyRoutine)
**Meaning:** A registration that notifies a driver when an executable image, DLL or driver is mapped into memory, with its name, base address and size. The notification can't directly block the load.
**Usage:** "Log every unsigned module from the image load notify and correlate it with the process."
**Related:** process creation callback (PsSetCreateProcessNotifyRoutineEx), minifilter, code integrity, PsRemoveLoadImageNotifyRoutine
**Plain:** The driver hears about each program file being loaded into memory.
**Simple:** A librarian noting each book taken off the shelf, without being the one who can stop it.

### bugcheck callback (KeRegisterBugCheckCallback)
**Meaning:** Routines a driver registers to run during a system crash, used to stop its hardware or add its own data to the crash dump. They run in a very restricted environment with no allocation or normal locking.
**Usage:** "Register a bugcheck reason callback so the firmware log ends up in the dump."
**Related:** bugcheck, crash dump, KeRegisterBugCheckReasonCallback, minidump
**Plain:** A last small task the driver gets to do while the system is going down.
**Simple:** A flight recorder noting the final readings, with no time to do anything fancy.

### callback object (ExCreateCallback)
**Meaning:** A named kernel object that lets one component announce events and others register functions to be called. A driver creates or opens it with ExCreateCallback, registers with ExRegisterCallback and fires it with ExNotifyCallback. Windows also provides some system-defined ones.
**Usage:** "Subscribe to the power state callback object instead of polling for the change."
**Related:** ExRegisterCallback, ExNotifyCallback, object manager, notification
**Plain:** A named bulletin line: one part posts news, and others who signed up get called.
**Simple:** A neighborhood alert group: anyone can join, and one message reaches all members.

### shutdown notification (IRP_MJ_SHUTDOWN)
**Meaning:** A request telling a driver that the system is shutting down. Drivers register with IoRegisterShutdownNotification to get it, and file system drivers also send it down to storage drivers. It is the moment to flush cached data, and a driver may see it more than once.
**Usage:** "We lose the last log records on reboot, register for shutdown and flush there."
**Related:** IoRegisterShutdownNotification, flush, power IRP, write cache
**Plain:** A final warning before the computer turns off, so the driver can save what it still holds.
**Simple:** The closing-time call in a shop, giving staff a moment to put the cash in the safe.

### system worker thread
**Meaning:** One of the kernel's shared threads that run queued work items at PASSIVE_LEVEL in the system process. Drivers use them to do blocking or pageable work from a higher IRQL context, and must not occupy one with long loops or waits.
**Usage:** "Queue a work item from the DPC, the registry read has to happen on a worker thread."
**Related:** work item, DPC, PASSIVE_LEVEL, system thread
**Plain:** Shared helpers inside Windows that take on small jobs drivers can't do right away.
**Simple:** An office runner who handles errands from everyone, so nobody should send them on a week-long trip.

### KeDelayExecutionThread
**Meaning:** The routine that suspends the current thread for a given interval, relative or absolute. It requires an IRQL of APC_LEVEL or below, and the timing is only as precise as the system timer. For delays at high IRQL, only brief busy waits are possible.
**Usage:** "Use KeDelayExecutionThread to wait for the reset, KeStallExecutionProcessor would burn the CPU."
**Related:** KeStallExecutionProcessor, KTIMER, IRQL, system worker thread
**Plain:** The driver lets its current task take a short nap, freeing the processor for others.
**Simple:** Setting an alarm and dozing, rather than staring at the clock until it's time.

### KeStackAttachProcess
**Meaning:** A routine that temporarily attaches the current thread to another process's address space so its user memory can be accessed, undone with KeUnstackDetachProcess. The section should be short, and user addresses from elsewhere are meaningless while attached.
**Usage:** "Detach before you complete the request, and don't touch your caller's buffer while attached."
**Related:** KeUnstackDetachProcess, process context, MmCopyVirtualMemory, MDL (memory descriptor list)
**Plain:** The driver briefly looks at memory from another program's point of view, then switches back.
**Simple:** Stepping into a neighbor's apartment to check their meter. Your own cupboards aren't there while you do.

### dispatcher object
**Meaning:** A kernel object that threads can wait on, such as an event, mutex, semaphore, timer, thread or process. It is either signaled or not, and KeWaitForSingleObject or its multiple-object form blocks until it is.
**Usage:** "The thread object is a dispatcher object, wait on it before unloading."
**Related:** KeWaitForSingleObject, kernel semaphore (KSEMAPHORE), kernel mutant (KMUTEX), KEVENT
**Plain:** Anything inside Windows that a task can wait for until it gives the green light.
**Simple:** A traffic light: you stop while it's red and continue as soon as it turns green.

### kernel semaphore (KSEMAPHORE)
**Meaning:** A dispatcher object with a count. Waiting succeeds while the count is above zero and decrements it, and KeReleaseSemaphore adds to it. Drivers use it to signal queued work to threads or to limit concurrent access.
**Usage:** "Release the semaphore once per queued item so the worker wakes exactly that often."
**Related:** dispatcher object, KeReleaseSemaphore, KeWaitForSingleObject, work queue
**Plain:** A counter of available slots or waiting jobs that puts tasks to sleep when it hits zero.
**Simple:** A stack of tokens for the changing rooms: no token left means you wait.

### kernel mutant (KMUTEX)
**Meaning:** The Windows kernel mutex, historically called a mutant internally. It is a dispatcher object owned by a thread, which can acquire it recursively and must release it itself. Blocking waits on it are only allowed below DISPATCH_LEVEL.
**Usage:** "You can't release the KMUTEX from the DPC, the thread that took it has to."
**Related:** dispatcher object, fast mutex, KeReleaseMutex, spinlock
**Plain:** A lock that remembers which task holds it, and only that task may give it back.
**Simple:** A locker that only the person who closed it can open.

### alertable wait
**Meaning:** A wait in which a thread agrees to be woken to receive asynchronous procedure calls, indicated by the Alertable argument of wait routines. Kernel drivers usually wait non-alertably, since an early return has to be handled correctly.
**Usage:** "Pass FALSE for alertable unless you really handle STATUS_ALERTED and STATUS_USER_APC."
**Related:** APC, KeWaitForSingleObject, wait mode, dispatcher object
**Plain:** A kind of waiting during which the task may be called away to handle a queued message.
**Simple:** Napping with your phone on loud, so a message can wake you before your alarm.

### reader-writer spinlock (EX_SPIN_LOCK)
**Meaning:** A Windows spinlock that allows many readers at once or one writer, acquired with shared or exclusive routines that typically raise to DISPATCH_LEVEL. It fits short, read-mostly sections where sleeping is impossible.
**Usage:** "Lookups happen in the DPC constantly, take the EX_SPIN_LOCK shared and only write exclusive."
**Related:** ExAcquireSpinLockShared, ExAcquireSpinLockExclusive, push lock, spinlock
**Plain:** A busy-waiting lock that lets many read together but only one change things.
**Simple:** Several people can read a wall chart at once, but whoever redraws it needs everyone to step back.

### interlocked list (ExInterlockedInsertTailList)
**Meaning:** Routines that insert into or remove from a doubly linked list while holding a caller-supplied spinlock, so one call is safe across processors and interrupt levels up to DISPATCH_LEVEL. All access to that list must use the same protection.
**Usage:** "Push completed buffers with ExInterlockedInsertTailList and pull them out in the worker."
**Related:** LIST_ENTRY (doubly linked list), spinlock, SLIST (interlocked singly linked list), DPC
**Plain:** A ready-made way to add to a shared list without two parts tripping over each other.
**Simple:** A ticket box with a single slot: only one person can drop something in at a time.

### SLIST (interlocked singly linked list)
**Meaning:** A last-in, first-out list whose push and pop use atomic processor instructions with a sequence number, avoiding most locking. Entries must be suitably aligned. Lookaside lists use it to hand out free blocks quickly.
**Usage:** "Keep free descriptors on an SLIST and pop one in the ISR path."
**Related:** lookaside list, ExInterlockedPushEntrySList, atomic operation, LIST_ENTRY (doubly linked list)
**Plain:** A shared stack that several processors can add to and take from without queuing at a lock.
**Simple:** A stack of clean plates: you take the top one and return plates to the top.

### session space (session 0)
**Meaning:** A range of kernel address space that maps differently for each logon session, holding per-session data such as that of the window system. Services run in session 0, isolated from users' desktops, so a driver can't assume which session it is in.
**Usage:** "That pointer is in session space, it's garbage if you touch it from a system thread."
**Related:** win32k.sys, session 0 isolation, KeStackAttachProcess, paged pool
**Plain:** Each logged-in user gets a private corner of system memory, and background services have their own.
**Simple:** Identical locker numbers in different buildings, each opening onto different contents.

### win32k.sys
**Meaning:** The kernel-mode part of the Windows window manager and graphics interface, reached through its own set of system calls. Its large attack surface is why sandboxes can restrict a process from calling into it.
**Usage:** "The crash is in win32k, but our display filter is on the stack, check what we passed in."
**Related:** GDI, session space (session 0), system call, win32k lockdown
**Plain:** The part of the Windows core that handles windows, menus and drawing on the screen.
**Simple:** The stage crew who move all the scenery you see, working behind the curtain.

### Ntdll.dll
**Meaning:** The user-mode library loaded into every Windows process that contains the stubs making the transition into kernel system calls. Functions such as NtDeviceIoControlFile enter the kernel there. Security tools often inspect calls at this layer.
**Usage:** "The call goes from DeviceIoControl down to NtDeviceIoControlFile in ntdll and into the kernel."
**Related:** system call, Native API, DeviceIoControl, user mode
**Plain:** A library every Windows program carries, serving as the last step before a request reaches the system core.
**Simple:** The counter window through which every request to the back office has to pass.

### LSASS protection
**Meaning:** Measures that keep other processes from reading the memory of the Local Security Authority process, which holds logon secrets. They include running it as a protected process and Credential Guard. Vulnerable or malicious drivers are a way around it, so driver blocking matters.
**Usage:** "Enable LSASS protection and alert on any driver load that tries to get around it."
**Related:** Protected Process Light, Credential Guard, vulnerable driver blocklist, ObRegisterCallbacks
**Plain:** Extra guarding for the Windows program that keeps login secrets, so other programs can't peek.
**Simple:** The key cabinet is kept in a locked room, and even most staff can't walk in.

### PEB and TEB (process and thread environment block)
**Meaning:** User-mode structures Windows keeps per process and per thread. The PEB holds items such as the loaded module list and parameters, the TEB holds stack limits and thread-local data. Since the process can alter them, kernel code must not trust their contents.
**Usage:** "Don't take the image path from the PEB, a process can rewrite it, ask the kernel instead."
**Related:** user mode, KeStackAttachProcess, thread-local storage, EPROCESS
**Plain:** Notes Windows keeps inside each program about itself and its lines of work, which the program can edit.
**Simple:** A name badge you wear and could scribble on, so the guard checks the official register instead.

### access token (kernel TOKEN object)
**Meaning:** The kernel object describing the security identity of a process or thread: user, groups, privileges and integrity level. Access checks compare it with an object's security descriptor, including when someone opens a driver's device.
**Usage:** "The open fails because the caller's token lacks the group your SDDL allows."
**Related:** security descriptor on a device object (SDDL), privilege, integrity level, impersonation
**Plain:** The system's ID card for a running program, saying who it acts for and what it may do.
**Simple:** A staff pass listing your name and departments, checked at every locked door.

### security descriptor on a device object (SDDL)
**Meaning:** The access rules on a device object that decide who may open it and with which rights, often written as an SDDL string in the INF or at creation. A too open descriptor lets any user send requests to a privileged driver.
**Usage:** "Restrict the SDDL to SYSTEM and administrators, right now everyone can open the device."
**Related:** IoCreateDeviceSecure, access token (kernel TOKEN object), ACL, IOCTL
**Plain:** A written rule on a device saying which users are allowed to talk to it.
**Simple:** A sign on a door listing who may enter, and the door really enforces it.

### IoCreateDeviceSecure
**Meaning:** A WDM routine that creates a device object with a security descriptor given as an SDDL string, plus a class GUID that lets administrators override it. It closes the window in which a plain IoCreateDevice object could be opened too freely.
**Usage:** "Replace IoCreateDevice with IoCreateDeviceSecure for the control device."
**Related:** security descriptor on a device object (SDDL), IoCreateDevice, control device object, GUID (globally unique identifier)
**Plain:** A way to create a device with its access rules in place from the very first moment.
**Simple:** Installing a door with the lock already fitted, instead of adding the lock later.
