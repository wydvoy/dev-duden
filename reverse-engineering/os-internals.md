# Operating system internals

Operating system parts a reverse engineer needs to know.

### process
**Meaning:** A running program with its own address space, loaded modules, handles and threads. It is what a reverser attaches a debugger or instrumentation tool to, and its ID, parent and command line are early clues about what a suspicious program is doing.
**Usage:** "Attach to the child process, the parent exits right after starting it."
**Related:** thread, process creation (CreateProcess, fork and exec), address space layout
**Plain:** A program while it is running, with its own private working space.
**Simple:** A recipe on paper is the program. Someone actually cooking it, with their own bowls and ingredients, is the process.

### thread
**Meaning:** A path of execution inside a process with its own registers and stack, sharing memory with the other threads. In analysis you follow a particular thread: where it started, what its stack shows and which one hits the breakpoint. Extra threads can hide checks.
**Usage:** "The anti-debug check runs on a separate thread, that's why you never see it in main."
**Related:** process, process stack (thread stack), thread-local storage
**Plain:** One line of activity inside a running program. A program can have several going at once, and an analyst watches each.
**Simple:** Several people working in one room from the same cupboard. To learn who moved something, you follow one person at a time.

### virtual memory
**Meaning:** The system that gives each process private addresses, mapped by the operating system and hardware to physical memory or files. For reversers, an address is meaningful only within one process, and reading another process needs system support such as a debugging API.
**Usage:** "Both processes show that address, but it's virtual memory, the contents are unrelated."
**Related:** page, page protection (RWX permissions), address space layout
**Plain:** Every running program sees its own private set of memory addresses, which the computer translates to real memory behind the scenes.
**Simple:** Two hotels both have a room 12. The number only means something once you know which building you are in.

### address space layout
**Meaning:** The arrangement of code, data, heap, stacks and libraries in a process's addresses. Knowing it tells you what a pointer refers to at a glance and reveals odd regions, such as executable memory that belongs to no file. Randomization changes positions between runs.
**Usage:** "Check the memory map: that return address points into a region with no module behind it."
**Related:** virtual memory, module base address, proc filesystem (/proc/self/maps)
**Plain:** The map of where a running program keeps its instructions and its data in memory.
**Simple:** A floor plan of a building: knowing a door is in the storage wing tells you a lot before you open it.

### page
**Meaning:** The smallest unit of memory the system maps and protects, often 4 KB, though some systems use larger sizes. Analysis tools care because access rights, guard pages and memory breakpoints apply to whole pages, and dumps and maps are organized by them.
**Usage:** "The memory breakpoint covers the whole page, so it fires on unrelated variables too."
**Related:** virtual memory, page protection (RWX permissions), VirtualAlloc and mmap
**Plain:** A fixed-size block of memory. The computer sets permissions block by block, not byte by byte.
**Simple:** You can lock a whole drawer but not a single sheet inside it.

### page protection (RWX permissions)
**Meaning:** The read, write and execute rights set on memory pages. Memory that is writable and later becomes executable, or both at once, hints at unpacking, just-in-time compilation or injected code. Patching tools must often change rights first.
**Usage:** "Break on the call that flips that region to executable, the unpacked code is ready then."
**Related:** page, VirtualAlloc and mmap, section injection (adding a section)
**Plain:** Settings that say whether a piece of memory may be read, changed or run as a program. RWX stands for read, write, execute.
**Simple:** A notebook page marked "read only" or "may edit". If a blank scratch page suddenly becomes official instructions, look closer.

### VirtualAlloc and mmap
**Meaning:** The Windows and Unix-like functions a program uses to request memory pages directly. Packers and loaders often allocate a region, fill it with decrypted code and mark it executable, so reversers set breakpoints on these calls and their protection-changing relatives.
**Usage:** "Break on VirtualAlloc, then watch the returned buffer until the payload appears."
**Related:** page protection (RWX permissions), dropper and loader, process heap (HeapAlloc, glibc heap)
**Plain:** The calls a program makes to ask the system for fresh memory. Watching them can show where hidden code gets unpacked.
**Simple:** Someone rents an empty workshop and then carries crates in. Watching the rental desk tells you where to look.

### process stack (thread stack)
**Meaning:** The per-thread memory that holds return addresses, saved registers, arguments and local variables for active calls. Reading it in a debugger shows how execution reached a point, and stack frame layouts help recover a function's variables. Optimized code can make the trace unreliable.
**Usage:** "Walk the stack from the breakpoint to find who called the decrypt routine."
**Related:** thread, function, process heap (HeapAlloc, glibc heap)
**Plain:** A thread's working pile of notes: where to go back to after each task, and the values it is using right now.
**Simple:** A pile of bookmarks on top of each other: the top one shows where you just came from, the next one where before that.

### process heap (HeapAlloc, glibc heap)
**Meaning:** Memory a program requests while running for objects whose size or lifetime isn't fixed, managed by an allocator such as the Windows heap or glibc's malloc. Reversers trace allocations to find structures, their sizes and the code that creates them.
**Usage:** "Every player object is a 0x120-byte heap allocation, so log allocations of that size."
**Related:** process stack (thread stack), class reconstruction, VirtualAlloc and mmap
**Plain:** The area where a running program keeps things it creates on the fly. An allocator is the clerk handing out the space.
**Simple:** A rented storage hall where you take lockers of any size as needed and give them back later.

### module (loaded module)
**Meaning:** An executable or library file mapped into a process, such as the main EXE or a DLL. Debuggers list modules with their base addresses and sizes, which turns a raw address into a file plus offset you can look up in the disassembler.
**Usage:** "The crash is in that module at offset 0x1A40, open the DLL and jump there."
**Related:** module base address, LoadLibrary and GetProcAddress, DLL search order
**Plain:** One of the program files currently loaded into a running program. DLL is a library of shared code.
**Simple:** A binder made of several booklets: to find a sentence, you first need to know which booklet it is in.

### module base address
**Meaning:** The address where a module begins in a particular run. Because address randomization can move it, reversers record locations as offsets from the base and add the current base at run time, which also lets them match a debugger to a disassembler.
**Usage:** "Rebase the database to match the debugger's module base, then the addresses line up."
**Related:** module (loaded module), version-dependent offset, address space layout
**Plain:** The starting point of a loaded program file in memory, which can differ each time you start it.
**Simple:** A tent pitched in a different spot each trip: "two steps left of the entrance" still finds the lantern.

### DLL entry function (DllMain)
**Meaning:** The optional function Windows calls when a DLL is loaded into or unloaded from a process, and when threads start or end. Injected and malicious libraries often start their work here, so analysts check it early. Heavy work in it risks deadlocks under the loader lock.
**Usage:** "DllMain just starts a thread, follow that thread to find the real logic."
**Related:** LoadLibrary and GetProcAddress, module (loaded module), thread-local storage
**Plain:** A piece of code in a Windows library that runs on its own as soon as the library is loaded.
**Simple:** A music box that starts playing the moment you lift the lid, before you ask for anything.

### LoadLibrary and GetProcAddress
**Meaning:** Windows functions that load a DLL while a program runs and look up a function in it by name or number. Programs and malware use them to hide dependencies from the import table, so reversers log their arguments or label the resulting pointers.
**Usage:** "The import table is tiny, everything is resolved with GetProcAddress at startup."
**Related:** import analysis, function pointer, DLL search order
**Plain:** Two calls that let a program fetch extra abilities from a library while it is already running.
**Simple:** Instead of listing tools needed in advance, a worker walks to the shed mid-job and asks for one by name.

### DLL search order
**Meaning:** The sequence of places Windows checks when a DLL is requested without a full path, including the program's folder and system folders, affected by several settings. Reversers use it to place proxy libraries, and attackers abuse writable folders, which full paths and safe loading flags prevent.
**Usage:** "A version.dll next to an exe is odd, check whether it's being picked up by search order."
**Related:** known DLLs, LoadLibrary and GetProcAddress, ASI loader
**Plain:** The list of folders Windows looks through, in turn, to find a library a program asks for.
**Simple:** You ask for "the scissors" and someone checks the desk before the cupboard. Put another pair on the desk and they get used.

### known DLLs
**Meaning:** A list in the Windows registry of core system libraries that are mapped from the system directory regardless of the usual search order. A copy of one placed beside a program is therefore ignored, which matters when choosing a proxy DLL or judging a suspicious file.
**Usage:** "You can't proxy that one, it's in the known DLLs list and always comes from System32."
**Related:** DLL search order, kernel32.dll and kernelbase.dll, ntdll.dll
**Plain:** Certain important Windows libraries are always taken from Windows itself, never from another folder.
**Simple:** For medicine, the pharmacy only uses its own locked shelf, even if someone leaves a similar bottle on the counter.

### ntdll.dll
**Meaning:** The lowest Windows user-mode library, loaded into every normal process. It holds the stubs that make system calls, the loader and heap code. Security tools often hook it, and some malware reads a fresh copy or calls the kernel directly to avoid those hooks.
**Usage:** "The first bytes of that ntdll stub are a jump, something has hooked it."
**Related:** system call, Native API (Nt and Zw functions), kernel32.dll and kernelbase.dll
**Plain:** A basic Windows library that sits between programs and the core of the system. Most requests pass through it.
**Simple:** The front desk of a secure office: nearly every request to the back rooms goes over this counter, so it is a natural watch point.

### kernel32.dll and kernelbase.dll
**Meaning:** The libraries behind most basic Windows functions for files, memory, processes and threads. Much of the code lives in kernelbase.dll, with kernel32.dll forwarding to it. Reversers see through the forwarding so breakpoints and hooks land where the work happens.
**Usage:** "Your breakpoint in kernel32 is just a thunk, the real function is in kernelbase."
**Related:** ntdll.dll, Win32 API, import analysis
**Plain:** Two core Windows libraries that offer everyday services such as opening files and starting programs.
**Simple:** A shop front that passes many orders to the workshop behind it. To watch the work, stand in the workshop.

### Native API (Nt and Zw functions)
**Meaning:** The low-level functions exported by ntdll.dll and the kernel, with names starting Nt or Zw, beneath the official Win32 API. Many are undocumented or only partly documented. Seeing a program call them directly can suggest it wants to avoid monitoring.
**Usage:** "It skips the normal call and uses NtWriteVirtualMemory directly."
**Related:** ntdll.dll, system call, undocumented API
**Plain:** The deeper set of Windows functions that ordinary programs rarely use directly.
**Simple:** Using the service entrance instead of the front door: same building, fewer signs, and fewer people noting who comes in.

### Win32 API
**Meaning:** The official, documented Windows functions for files, windows, processes, networking and more. Because imported function names stay visible in many binaries, they are the reverser's best early map: looking up a call's parameters tells you what the surrounding code is doing.
**Usage:** "Look up that CreateFile call's flags, then you can name the variables around it."
**Related:** import analysis, kernel32.dll and kernelbase.dll, A and W functions (ANSI versus wide)
**Plain:** The standard list of requests a program can make to Windows. API means the agreed way to ask for a service.
**Simple:** Even without understanding a stranger's plan, their shopping list of "rope, ladder, torch" tells you a lot.

### A and W functions (ANSI versus wide)
**Meaning:** Many Windows functions come in two versions: names ending in A take text in the current code page, and names ending in W take UTF-16. The A version usually converts and calls the W one. Hooking only one can miss calls.
**Usage:** "Nothing logged because the program calls CreateFileW and you hooked CreateFileA."
**Related:** Unicode strings (UTF-16 strings), Win32 API, hooking
**Plain:** Windows offers many requests twice, one for simple older text and one for text in any language.
**Simple:** A counter with two windows for the same form, one for each script. Watching only one misses half the visitors.

### handle
**Meaning:** A number a Windows program receives to refer to an opened file, process, thread, mutex or other kernel object, valid only within that process. Tracing where a handle comes from and goes shows which file or process later calls act on.
**Usage:** "Follow the handle from OpenProcess to see which calls target that process."
**Related:** Win32 API, named pipe, HMODULE and HINSTANCE
**Plain:** A ticket number that the system gives a program so it can refer to something it has opened.
**Simple:** A coat check tag: the number means nothing by itself, but it gets you that particular coat at that particular counter.

### HMODULE and HINSTANCE
**Meaning:** Windows types for identifying a loaded module. Despite looking like handles, their value is the module's base address in the process, so a reverser can read the PE headers there or compute offsets from it. In modern Windows the two are interchangeable.
**Usage:** "GetModuleHandle returns the base, so add the offset to that HMODULE."
**Related:** module base address, handle, LoadLibrary and GetProcAddress
**Plain:** Two Windows labels for a loaded program file that are really just the spot in memory where it starts.
**Simple:** A "ticket" that turns out to be the street address itself: you can walk straight there.

### NTSTATUS and HRESULT
**Meaning:** Two Windows formats for 32-bit result codes: NTSTATUS from the Native API and kernel, HRESULT from COM and many higher-level interfaces. Recognizing a constant such as 0xC0000005, an access violation, turns a mysterious comparison into a readable check.
**Usage:** "That compare against 0x80004005 is just a generic HRESULT failure."
**Related:** GetLastError, error code as clue, COM interface pointer
**Plain:** Standard numbers Windows uses to say whether something worked and, if not, why.
**Simple:** Warning lights on a dashboard: each code looks cryptic until you look it up in the list.

### GetLastError
**Meaning:** The Windows function returning the error code left by the most recent failed call on the current thread. In a debugger, checking it right after a failure explains why a sample stopped. Some anti-debug tricks and programs also read or set it deliberately.
**Usage:** "CreateFile returned invalid, GetLastError says access denied."
**Related:** NTSTATUS and HRESULT, Win32 API, error code as clue
**Plain:** A way to ask Windows why the last thing a program tried did not work.
**Simple:** The door didn't open, so you ask "why?" at once, before another attempt replaces the answer.

### Windows registry
**Meaning:** The hierarchical database of Windows and program settings. Reversers watch reads and writes to find license data, feature switches, configuration and autostart entries. A monitoring tool showing registry access often points straight to the code that matters.
**Usage:** "Filter the monitor on registry writes and see where the trial counter is kept."
**Related:** registry hive, scheduled task and Run key, persistence mechanism (autostart)
**Plain:** A central place where Windows and programs store their settings.
**Simple:** A huge filing cabinet of preferences: watching which drawer a program opens tells you what it cares about.

### Windows service
**Meaning:** A background program started and managed by the Service Control Manager, often before anyone logs in and with high privileges. Debugging one takes extra steps because it isn't launched by hand, and new services are a common persistence trace in analysis.
**Usage:** "Set the service to manual start, then attach the debugger before it does its work."
**Related:** persistence mechanism (autostart), DLL entry function (DllMain), integrity level and UAC
**Plain:** A program that Windows runs quietly in the background, without a window.
**Simple:** The night shift of a building: nobody sees them start, yet they hold many keys.

### named pipe
**Meaning:** A named channel through which processes exchange data, mainly on one machine, and on Windows also across a network. Reversers capture pipe traffic to understand how a service and its client talk, and distinctive pipe names serve as detection clues.
**Usage:** "The GUI sends commands to the service over a named pipe, let's log the messages."
**Related:** handle, Windows service, request and response matching
**Plain:** A private tube with a name that two programs use to pass messages to each other.
**Simple:** A speaking tube between two rooms: anyone who finds it and listens learns what the rooms tell each other.

### mutex (single-instance mutex)
**Meaning:** A named system object that a program creates to check whether a copy of itself is already running. Because the name is often unusual and fixed, analysts use it to identify a malware family, and sometimes creating it in advance keeps the sample from running.
**Usage:** "Grab the mutex name from the call, it's a good indicator for this family."
**Related:** kill switch, indicator of compromise (IOC), handle
**Plain:** A named flag a program raises to say "I'm already here", so a second copy quits.
**Simple:** A "room occupied" sign with a very odd wording: seeing that sign tells you exactly who is inside.

### window message
**Meaning:** A numbered event, with two parameters, that Windows delivers to a window, such as a click or a key press. Reversers log or break on messages to find the code behind a button, and custom message numbers can carry data between programs.
**Usage:** "Break in the window procedure when the command message for that button arrives."
**Related:** message loop and window procedure, event handler discovery, Win32 API
**Plain:** A small notice Windows sends to a program's window to say that something happened.
**Simple:** A slip dropped in a pigeonhole saying "button 3 was pressed". Follow who picks it up.

### user mode and kernel mode
**Meaning:** Two CPU privilege levels. Applications run in user mode with restricted access, while the operating system and drivers run in kernel mode with full access. An ordinary debugger sees only user mode, so analyzing kernel code needs a kernel debugger, usually on a second or virtual machine.
**Usage:** "The check happens in kernel mode, your user-mode debugger will never step into it."
**Related:** kernel driver, system call, SSDT (System Service Descriptor Table)
**Plain:** Normal programs run with limited powers, while the core of the system can do anything.
**Simple:** Hotel guests can open their own room. Staff with the master key can open all of them, and guests can't watch what they do.

### kernel driver
**Meaning:** Code loaded into the operating system kernel, for hardware or for tasks such as security and anti-cheat. Reversing it means studying entry points and request handlers, and debugging needs a separate or virtual machine because a mistake crashes the whole system.
**Usage:** "Start at DriverEntry, then find the dispatch routine that handles the control codes."
**Related:** user mode and kernel mode, rootkit, EPROCESS
**Plain:** A program that plugs into the heart of the operating system, with far more power than a normal app.
**Simple:** Fixing an ordinary lamp is safe at the table. A driver is the fuse box: one slip and the whole house goes dark.

### system call
**Meaning:** The controlled jump from a program into the kernel to request a service such as opening a file. The call number and arguments are visible to tracing tools like strace, which show a program's real actions even when its code is obfuscated.
**Usage:** "Skip the packed code for now and trace the system calls, that shows what it touches."
**Related:** ntdll.dll, user mode and kernel mode, dynamic analysis
**Plain:** A request from a program to the operating system to do something it isn't allowed to do by itself.
**Simple:** However secretive a guest is, every order goes through room service, and the order slips show what they wanted.

### SSDT (System Service Descriptor Table)
**Meaning:** The Windows kernel table that maps system call numbers to the functions handling them. Older rootkits and security products changed its entries to intercept calls. Patch protection on 64-bit Windows guards it, so a modified entry is a strong warning sign.
**Usage:** "In the memory image, check whether any SSDT entry points outside the kernel."
**Related:** system call, rootkit, kernel driver
**Plain:** A lookup list inside Windows that says which piece of code handles each kind of request.
**Simple:** A switchboard chart: someone who rewires one line gets all calls meant for that office.

### EPROCESS
**Meaning:** The internal Windows kernel structure describing one process, with its ID, name, links to other processes and security token. Its layout is not a stable public interface. Memory forensics and rootkit analysis read it to find processes hidden from normal lists.
**Usage:** "The process was unlinked from the EPROCESS list, but a pool scan still finds it."
**Related:** memory forensics, rootkit, kernel driver
**Plain:** The system's internal record card for each running program.
**Simple:** A file card in a chain of cards: someone can pull one out of the chain, but the card itself is still in the room.

### WOW64
**Meaning:** The Windows layer that runs 32-bit programs on 64-bit systems. Such a process has both 32-bit and 64-bit code and libraries, and its system files and registry views are redirected, so analysts must pick the right debugger and look in the right places.
**Usage:** "It's a WOW64 process, so that DLL is coming from SysWOW64, not System32."
**Related:** Heaven's Gate, ntdll.dll, Windows registry
**Plain:** The part of Windows that lets older 32-bit programs run on newer 64-bit computers.
**Simple:** A travel adapter: the old plug works in the new socket, with an extra piece in between that you should know about.

### Heaven's Gate
**Meaning:** A technique where a 32-bit program on 64-bit Windows switches the processor into 64-bit mode by jumping through a different code segment, then runs 64-bit code or system calls. It confuses tools that expect one mode, and a far jump to segment 0x33 reveals it.
**Usage:** "The debugger shows garbage after that far jump, looks like Heaven's Gate."
**Related:** WOW64, system call, dynamic analysis
**Plain:** A trick where a program quietly switches to a different mode halfway through, to slip past tools watching the usual one.
**Simple:** A speaker suddenly changes language mid-sentence, and the note taker who knows only one writes nonsense.

### integrity level and UAC
**Meaning:** Windows labels processes with integrity levels, and User Account Control runs most programs at medium even for administrators. A debugger or injector at a lower level cannot modify or attach to a process at a higher one, so tools sometimes need to be run elevated.
**Usage:** "Attach fails with access denied, the target is elevated, restart the debugger as administrator."
**Related:** handle, Windows service, rooting and jailbreaking
**Plain:** Windows ranks running programs by how much they are trusted, and a lower one cannot poke into a higher one. UAC is the "allow this app?" prompt.
**Simple:** A visitor badge can't open staff doors. To inspect that room, you need a badge of at least the same rank.

### process creation (CreateProcess, fork and exec)
**Meaning:** How one program starts another: CreateProcess on Windows, and fork followed by exec on Unix-like systems. Analysts follow the chain, since the interesting work may happen in a child, and set debuggers or tracers to follow new processes.
**Usage:** "Turn on child following in the debugger, the sample relaunches itself with a new argument."
**Related:** process, dynamic analysis, living off the land
**Plain:** The way a running program launches another program.
**Simple:** You tail someone who hands the parcel to a second person. Keep watching only the first and you lose the parcel.

### proc filesystem (/proc/self/maps)
**Meaning:** A virtual filesystem on Linux where the kernel exposes process information as files. The maps file lists memory regions with rights and backing files, and others show status, open files and command line. Reversers read it, and anti-debug code checks it too.
**Usage:** "Grep the maps file for the library's base address before setting the breakpoint."
**Related:** procfs memory (/proc/pid/mem), address space layout, module base address
**Plain:** Special files on Linux that don't sit on disk but report live details about running programs.
**Simple:** A live status board you read like a document: it shows which rooms each worker occupies right now.

### procfs memory (/proc/pid/mem)
**Meaning:** A per-process file on Linux through which another process with the required permission can read or write the target's memory by seeking to an address. Tools use it for dumping and patching. Access follows ptrace-style security checks.
**Usage:** "Read the region boundaries from maps, then dump those ranges through /proc/pid/mem."
**Related:** proc filesystem (/proc/self/maps), memory forensics, Linux signals (SIGTRAP, SIGSEGV)
**Plain:** A Linux file that acts as a window into a running program's memory, for those allowed to look.
**Simple:** A hatch into someone's workshop: with the right key you can peek at the bench and even move a part.

### Linux signals (SIGTRAP, SIGSEGV)
**Meaning:** Notifications the kernel delivers to processes. A breakpoint raises SIGTRAP and an invalid memory access raises SIGSEGV, and a debugger receives them first. Some programs install handlers for them to hide control flow or to detect debugging.
**Usage:** "It raises SIGTRAP on purpose and does the real work in the handler, tell gdb to pass it through."
**Related:** dynamic analysis, process, callback registration
**Plain:** Short alerts Linux sends a program, for example when it hits a pause point or touches memory it shouldn't.
**Simple:** A tap on the shoulder: a debugger intercepts the tap and sees why before the worker even turns around.

### libc
**Meaning:** The standard C library that most Linux programs link to, providing functions for memory, strings, files and more. Its function names anchor analysis. In stripped static binaries, reversers identify it with signatures so they can skip library code.
**Usage:** "Apply libc signatures first, half of these unnamed functions are just string routines."
**Related:** statically linked library code, signature generation (making FLIRT signatures), runtime library (CRT functions)
**Plain:** A shared collection of basic building blocks that nearly every Linux program uses.
**Simple:** Standard parts in furniture: once you recognize the common screws and hinges, you can focus on the unusual pieces.

### vDSO
**Meaning:** A small shared library that the Linux kernel maps into every process so that certain frequent calls, such as reading the clock, run without entering the kernel. Tracers based on system calls therefore miss them, which can matter when analyzing timing checks.
**Usage:** "strace shows no time call because it goes through the vDSO."
**Related:** system call, libc, address space layout
**Plain:** A bit of the system's code placed inside every program so that some common requests are answered on the spot.
**Simple:** A wall clock in every office: nobody has to phone reception for the time, so the phone log never shows it.

### launchd and XPC
**Meaning:** launchd is the macOS and iOS process that starts and supervises services and jobs. XPC is the Apple framework for structured messages between processes, often with the privileged work in a helper. Reversers read launch plists and XPC handlers to map what a program can ask for.
**Usage:** "The app's XPC helper runs as root, check what its message handler accepts."
**Related:** Mach messages (mach_msg), persistence mechanism (autostart), attack surface mapping
**Plain:** One Apple system part starts background programs, the other lets programs send each other requests safely.
**Simple:** A manager who wakes the right worker when needed, and order slips passed between desks.

### Mach messages (mach_msg)
**Meaning:** The low-level message passing of the macOS and iOS kernel, sent between ports with the mach_msg call. XPC and many system services are built on it, so it appears in traces. Analysts decode message IDs and payloads to learn who asks whom for what.
**Usage:** "Break on mach_msg and log the message ID to see which service it talks to."
**Related:** launchd and XPC, system call, request and response matching
**Plain:** The basic way parts of Apple systems send notes to each other under the hood.
**Simple:** Pneumatic tubes in an old office: the capsules carry most requests, so opening them shows what departments want.

### Android Runtime (ART)
**Meaning:** The runtime that executes Android apps, running DEX bytecode by interpreting it and compiling it to native code. How a method is executed affects hooking and tracing tools, and unpackers often capture DEX code at the moment ART loads it.
**Usage:** "The app decrypts its DEX at startup, dump it when the runtime loads the class."
**Related:** Java method hooking, smali, Android app reversing (APK reversing)
**Plain:** The engine inside Android that actually runs apps.
**Simple:** An interpreter reads a script aloud and memorizes the often repeated lines. To change a line, you must know which way it is spoken.

### Binder
**Meaning:** Android's core mechanism for calls between processes, built on a kernel driver. Apps reach most system services through it. Analysts trace Binder transactions to see what an app requests, such as location or contacts, even when its own code is obscured.
**Usage:** "Trace the Binder calls to see which system services it really uses."
**Related:** Android Runtime (ART), system call, app sandbox
**Plain:** The internal messenger that carries requests between Android apps and the phone's built-in services.
**Simple:** A hospital porter who carries every request between wards: following the porter shows what each ward asked for.

### app sandbox
**Meaning:** The operating system restrictions that keep a mobile app to its own files and permitted services. For analysts it means other apps and ordinary tools cannot read its data or memory, so testing needs an emulator, a debuggable build, repackaging or a rooted device.
**Usage:** "You can't pull the app's database from a stock phone, the sandbox blocks it."
**Related:** rooting and jailbreaking, LSPatch and app repackaging, Frida Gadget
**Plain:** A fenced play area for each app, so it can't reach into the others and others can't easily reach into it.
**Simple:** Separate lockers at a gym: you can use yours, but not look into the neighbor's without a master key.

### rooting and jailbreaking
**Meaning:** Gaining administrator-level control of an Android device (rooting) or removing iOS restrictions (jailbreaking), so analysis tools can read app data and instrument processes. It weakens security and may void warranties, so use a dedicated test device. Some apps detect it.
**Usage:** "Keep the rooted phone for analysis only, never put your real accounts on it."
**Related:** app sandbox, Frida Gadget, anti-cheat software
**Plain:** Unlocking a phone so you can control everything on it, including things the maker normally blocks.
**Simple:** Taking off the sealed back of a watch to study it: you see everything, but it is less protected afterwards.

### .NET runtime (CLR)
**Meaning:** The runtime that executes .NET programs, compiling Common Intermediate Language methods to machine code when first needed. Reversers rely on the rich metadata it requires for decompiling, and for protected programs they capture methods or assemblies as the runtime loads or compiles them.
**Usage:** "The method bodies are encrypted on disk, hook the JIT and grab them as they compile."
**Related:** Common Intermediate Language (IL, MSIL), .NET metadata tokens, Assembly-CSharp.dll
**Plain:** The engine that runs programs written for Microsoft's .NET platform.
**Simple:** A translator who converts each page just before it is read, so a locked book must be unlocked for the translator.

### Java Virtual Machine (JVM)
**Meaning:** The engine that loads and runs Java class files. It exposes instrumentation interfaces, so an analyst can attach an agent to log or rewrite classes as they load, which is useful when the files on disk are encrypted or obfuscated.
**Usage:** "Write a small Java agent that dumps every class the JVM loads."
**Related:** Java bytecode decompilation (JD-GUI, CFR, Fernflower), Common Intermediate Language (IL, MSIL), dynamic analysis
**Plain:** The program that runs Java software, and a handy place to watch that software from.
**Simple:** A stage manager who sees every actor before they go on, and can note or even change their costume.

### fiber (Windows fiber)
**Meaning:** A unit of execution that the program switches itself, with its own stack, running on a thread. Switching fibers changes the stack and flow without creating a thread, which can confuse call stacks and tracing. Some malware and protectors use this to hide execution.
**Usage:** "The call stack makes no sense after SwitchToFiber, follow the fiber's start address."
**Related:** thread, process stack (thread stack), coroutine and async reversing
**Plain:** A task inside a program that hands control over only when the program says so.
**Simple:** One reader juggling two books with bookmarks: if you don't notice the switch, the story seems to jump.

### thread-local storage
**Meaning:** Memory where each thread has its own copy of a variable, usually reached through a segment register on x86 or a special register elsewhere. Reversers must recognize these accesses, and on Windows TLS callbacks can run code before the program's normal entry point.
**Usage:** "Your breakpoint at the entry point is too late, there's a TLS callback doing the check."
**Related:** thread, DLL entry function (DllMain), dynamic analysis
**Plain:** A private pocket for each line of activity in a program. TLS here means thread-local storage, not web encryption.
**Simple:** Every worker has an apron with the same pocket labeled "notes", but each finds their own notes in it.
