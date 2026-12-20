# Hooking and Patching

Redirecting execution, intercepting calls and changing bytes: in memory and on disk.

### hooking
**Meaning:** Redirecting a call (function, import, vtable slot, syscall) to code you control.
**Usage:** "Hooking the send function logged every packet before it left."
**Related:** inline hook, IAT hook, detour, interception
**Plain:** Changing where a call goes, so a request meant for one piece of code first reaches code you control. That code can watch, change or pass the request along.
**Simple:** Every letter to the office first lands on your desk, so you can read it before sending it on.

### inline hook (detour hook)
**Meaning:** Overwriting a function's first bytes with a jump to your code.
**Usage:** "An inline hook on the first five bytes reroutes every call through our logger."
**Related:** hooking, trampoline, detour, patching
**Plain:** The first few instructions of a function are overwritten with a jump to other code, so every call to that function goes there first.
**Simple:** Someone tapes a "Go to room 5 first" sign over a classroom door, so everyone heading in takes a detour.

### trampoline
**Meaning:** A small stub that holds the stolen prologue and jumps back to the original function.
**Usage:** "The trampoline runs the original five instructions, then jumps to the rest."
**Related:** inline hook, stolen bytes, relay
**Plain:** A small piece of code that holds the first instructions taken from a hooked function. It runs them, then jumps back into the rest of the original function.
**Simple:** A hooked recipe's first steps are copied onto a card. Cooks do the card's steps, then go back to the original recipe's step four.

### stolen bytes (relocated prologue)
**Meaning:** The original head instructions copied to the trampoline so the original logic still runs.
**Usage:** "Stolen bytes must not include a relative branch: relocate it carefully."
**Related:** trampoline, inline hook, prologue
**Plain:** The opening instructions of a function, copied out before being overwritten. They are moved into the trampoline so the function's original work still happens.
**Simple:** Before taping a sign over a recipe's first lines, you copy them onto a card so nobody misses those steps.

### IAT hook (import address table hook)
**Meaning:** Rewriting an import-address-table entry so calls to that import reach your function.
**Usage:** "An IAT hook on `send` caught every call from this module only."
**Related:** IAT, import table, hooking, GOT hook
**Plain:** A program keeps a table of addresses for functions it borrows from other libraries. Changing one entry sends that program's calls to a different function instead.
**Simple:** You edit one name in your phone's contact list, so tapping "Pizza" calls a different shop.

### GOT hook (global offset table hook)
**Meaning:** On ELF binaries, rewriting a GOT entry to redirect a lazily-bound import.
**Usage:** "A GOT hook redirected `printf` without touching the PLT."
**Related:** PLT, IAT hook, ELF, lazy binding
**Plain:** On Linux-style programs, a table lists addresses of borrowed functions. Changing one entry sends calls to that function somewhere else, even when the address is only filled in at first use.
**Simple:** A team's shared phone list gets one number changed, so everyone calling "Support" reaches a new person.

### PLT (procedure linkage table)
**Meaning:** The ELF trampoline through which calls to shared-library functions pass.
**Usage:** "The PLT stub jumps through the GOT slot we just rewrote."
**Related:** GOT hook, lazy binding, ELF, relocation
**Plain:** In Linux-style programs, calls to functions in shared libraries go through small stubs in this table, which look up the real address and jump there.
**Simple:** Calls to a company go through a receptionist, who checks the directory and puts you through to the right desk.

### EAT hook (export address table hook)
**Meaning:** Rewriting a module's export table so importers of that module reach your code.
**Usage:** "An EAT hook in the target DLL affected every consumer of the export."
**Related:** export table, IAT hook, forwarding
**Plain:** A library lists the addresses of functions it offers to others. Changing an entry in that list sends every program borrowing that function to different code.
**Simple:** A shop changes its own sign, so every customer looking for the bakery walks into a different room.

### vtable hook
**Meaning:** Replacing a function pointer in a C++ vtable so virtual calls reach your code.
**Usage:** "A vtable hook on the render object intercepted every `Draw` call."
**Related:** vtable, destructor, thiscall, interception
**Plain:** C++ objects find their changeable functions through a table of pointers (vtable). Replacing one pointer sends those calls to different code.
**Simple:** A TV remote's button labels get swapped, so pressing "Volume" now runs something else.

### detour
**Meaning:** A redirected path through replacement code, commonly a library name (Microsoft Detours).
**Usage:** "Detour the function with a five-byte jump and let the trampoline handle the original."
**Related:** inline hook, trampoline, hook library
**Plain:** A path that sends a function call through replacement code first. The word is also the name of a hooking library from Microsoft.
**Simple:** Road work sends every car down a side street before it rejoins the main road.

### hook chaining
**Meaning:** Multiple hooks on one function calling each other in sequence.
**Usage:** "Hook chaining means our logger runs before the profiler's hook."
**Related:** hooking, interception, middleware
**Plain:** Several hooks are placed on the same function, and each one passes the call to the next in a set order.
**Simple:** A letter passes through three desks, each stamping it, before reaching the person it was addressed to.

### mid-function hook
**Meaning:** A hook placed in the middle of a function to observe or alter a specific operation.
**Usage:** "A mid-function hook at the loop head counted every iteration."
**Related:** inline hook, breakpoint, instrumentation
**Plain:** A hook placed in the middle of a function rather than its start, to watch or change one specific step.
**Simple:** A counter sits halfway along a conveyor belt, clicking each time a box passes that spot.

### breakpoint hook
**Meaning:** Using a debugger breakpoint as an interception point whose handler inspects/modifies state.
**Usage:** "A breakpoint hook dumped the buffer without changing any bytes."
**Related:** breakpoint, debugger script, interception
**Plain:** A debugger pause point is used as a hook: when the code reaches it, a handler looks at or changes the program's data, then lets it continue.
**Simple:** A referee blows the whistle at one spot, checks the ball, then lets play carry on.

### syscall hook
**Meaning:** Intercepting system calls near the kernel boundary rather than the user-mode API.
**Usage:** "A syscall hook saw the raw `write` the wrapper API had hidden."
**Related:** API monitoring, SSDT, kernel hook
**Plain:** Catching the requests a program makes to the operating system core (system calls) close to that boundary, instead of at the friendlier functions programs usually call.
**Simple:** Instead of reading letters at your desk, you read them at the post office counter, where every letter must pass.

### SSDT hook
**Meaning:** Rewriting entries in the kernel's system service descriptor table to intercept syscalls (legacy technique).
**Usage:** "SSDT hooks are blocked by modern kernel protections like PatchGuard."
**Related:** syscall hook, kernel, PatchGuard
**Plain:** An older technique that changes entries in a Windows core table listing system-call handlers, so those requests reach other code. Modern Windows protections block it.
**Simple:** Someone changes the main switchboard's wiring so calls go elsewhere, until the building adds guards who check the wiring.

### PatchGuard
**Meaning:** A Windows kernel protection that periodically verifies critical kernel structures against hooking.
**Usage:** "PatchGuard blue-screens a kernel that keeps an SSDT hook."
**Related:** SSDT hook, kernel integrity, anti-tamper
**Plain:** A Windows protection that regularly checks key parts of the operating system core. If it finds them changed, it stops the computer to prevent tampering.
**Simple:** A night guard checks that every lock is the original; finding a swapped one, they shut the whole building.

### binary patching
**Meaning:** Modifying bytes of an executable on disk (or in memory) to change its behavior.
**Usage:** "Binary patching the conditional branch made the check always pass."
**Related:** patch, NOP, patching, hex edit
**Plain:** Changing the bytes of a program, in its file or while it runs in memory, so it behaves differently.
**Simple:** You white-out one word in printed directions, "left" becomes "right", and everyone now turns the other way.

### patch
**Meaning:** A single byte or instruction change applied to a binary or loaded image.
**Usage:** "One patch (`je` to `jne`) reversed the outcome."
**Related:** binary patching, assembly patch, diff
**Plain:** One small change to a single byte or instruction in a program file or a running program.
**Simple:** Changing one digit on a lock's code card, so a different number now opens it.

### NOP (no-operation)
**Meaning:** An instruction that does nothing and advances execution, used to neutralise code.
**Usage:** "NOP out the call so the rest of the function keeps running."
**Related:** NOP sled, patching, sled, padding
**Plain:** An instruction that does nothing; the processor just moves to the next one. Writing these over code switches that code off while the rest still runs.
**Simple:** You cross out one step of a recipe; the cook skips it and carries on with the next.

### NOP sled
**Meaning:** A run of NOP (`0x90`) bytes so execution landing anywhere in the sled reaches the payload.
**Usage:** "The NOP sled gives the shellcode a wide landing zone."
**Related:** NOP, shellcode, exploit, padding
**Plain:** A long run of do-nothing instructions placed before some code, so if the processor jumps anywhere into that run, it slides along to the code.
**Simple:** A long slide at a water park: land anywhere on it and you still end up in the pool.

### NOP slide
**Meaning:** Another name for a NOP sled (region of no-op instructions before a payload).
**Usage:** "Return into the middle of the NOP slide and execution still reaches the payload."
**Related:** NOP sled, shellcode, landing pad
**Plain:** Another name for a NOP sled: a stretch of do-nothing instructions that leads into some code.
**Simple:** A long hallway with no doors: enter anywhere and you still reach the room at the end.

### jump patch
**Meaning:** Rewriting a conditional or unconditional branch target/direction.
**Usage:** "A jump patch on the error branch forced the success path."
**Related:** patch, branch, patching
**Plain:** Changing a jump in a program, either where it goes or which way a decision sends it.
**Simple:** A railway switch gets flipped, so the train always goes down the left track.

### hot patching (live patching)
**Meaning:** Changing running code in memory without restarting the process.
**Usage:** "Hot patching in the debugger flipped the flag and the loop continued."
**Related:** binary patching, injection, debugger
**Plain:** Changing a program's code in memory while it is still running, without restarting it.
**Simple:** A mechanic swaps a tire while the race car keeps going in the pit lane, never fully stopping the race.

### code cave
**Meaning:** Unused padding space inside a binary (often after a section) usable for injected code.
**Usage:** "The code cave after `.text` held our small hook without enlarging the file."
**Related:** slack space, section padding, injection
**Plain:** Unused empty space inside a program file, often padding after a section, that can hold extra code without making the file bigger.
**Simple:** Extra notes fit on the blank back pages of a notebook, so you don't need a new notebook.

### slack space
**Meaning:** Unused bytes in a file or section (e.g. padding to alignment) that can hide data or code.
**Usage:** "Slack space in the last section carried the encrypted config."
**Related:** code cave, padding, overlay
**Plain:** Leftover unused bytes in a file or section, such as padding, which can hide extra data or code.
**Simple:** The empty corners of a gift box hold a small note nobody notices.

### patching on disk vs. in memory
**Meaning:** Editing the file changes every future load; in-memory patching affects only the running copy.
**Usage:** "In-memory patching passed; the on-disk patch tripped the signature check."
**Related:** binary patching, integrity check, hot patching
**Plain:** Changing the file affects every future run of the program. Changing the running copy in memory affects only that one run and vanishes on restart.
**Simple:** Editing the recipe book changes every future meal; scribbling on today's printout changes only tonight's dinner.

### DLL injection
**Meaning:** Loading a library into another process so its code runs there.
**Usage:** "DLL injection puts the hook inside the target before its first frame."
**Related:** process injection, LoadLibrary, reflective loading, shim
**Plain:** Making another running program load a library (DLL), so the library's code runs inside that program.
**Simple:** Slipping your own page into someone else's binder, so they read it as part of their notes.

### CreateRemoteThread injection
**Meaning:** Classic injection: allocate memory in the target, write the DLL path, start a thread on `LoadLibrary`.
**Usage:** "CreateRemoteThread injection is noisy; modern AV flags the pattern."
**Related:** DLL injection, thread creation, shellcode
**Plain:** A classic Windows way to make another program load a library: put the library's name into that program's memory, then start a task there that loads it. Security tools commonly detect it.
**Simple:** Someone leaves a note inside a neighbor's house saying "open this box", and a helper there follows it; alarms often notice.

### reflective loading
**Meaning:** A DLL that loads itself from memory without the OS loader, mapping sections and imports manually.
**Usage:** "Reflective loading avoided the file on disk and the normal load events."
**Related:** manual mapping, DLL injection, loader
**Plain:** A library loads itself straight from memory, doing the setup steps itself, instead of letting the operating system load it from a file.
**Simple:** Instead of checking in at the front desk, a guest finds their own room and unpacks, never appearing on the guest list.

### manual mapping
**Meaning:** Manually copying a PE into another process, fixing relocations and imports by hand.
**Usage:** "Manual mapping let the payload run without ever registering in the module list."
**Related:** reflective loading, PE loader, relocation
**Plain:** Copying a Windows program file into another process by hand, fixing its addresses and borrowed functions manually instead of using the normal loader.
**Simple:** Moving into an apartment by carrying everything yourself, without the building's official move-in list ever recording you.

### APC injection
**Meaning:** Queueing an asynchronous procedure call to a thread so the payload runs in its context.
**Usage:** "APC injection waits for an alertable sleep in the target thread."
**Related:** DLL injection, thread, queue
**Plain:** Adding a queued task to another program's thread, so the thread runs that code the next time it pauses in a way that allows queued tasks.
**Simple:** You leave a note on a coworker's desk; they read it the next time they sit down for a break.

### thread hijacking
**Meaning:** Suspending a thread, changing its instruction pointer to payload code, then resuming.
**Usage:** "Thread hijacking pointed the main thread at our stub mid-frame."
**Related:** injection, context manipulation, process
**Plain:** A running thread is paused, its next-step pointer is changed to point at different code, and then it is resumed so it runs that code.
**Simple:** Someone pauses a reader, flips the book to another page, and the reader carries on reading from there.

### process hollowing
**Meaning:** Creating a process, emptying its image, and writing a different executable into it.
**Usage:** "Process hollowing made Task Manager show one name while another program ran."
**Related:** injection, PE loader, masquerading
**Plain:** A program is started, its own contents are emptied out, and a different program is written in its place, so it shows one name but runs another.
**Simple:** A cereal box on the shelf still shows the same label, but someone swapped what's inside.

### process doppelgänging
**Meaning:** Creating a process from a transacted file image so the on-disk file differs from the running one.
**Usage:** "Process doppelgänging ran our image under the signed file's name."
**Related:** process hollowing, NTFS transaction, masquerading
**Plain:** A process is created from a file version that is never really saved, so the program file on disk differs from what is actually running.
**Simple:** A shop window shows one dress, but the dress on the mannequin was swapped from a version never put on the rack.

### shim (application compatibility shim)
**Meaning:** A small DLL registered to intercept specific APIs and fix behavior for an application.
**Usage:** "The shim intercepted the version call and returned the older answer."
**Related:** DLL, hook, compatibility, interception
**Plain:** A small add-on library that catches specific requests an app makes and adjusts them, so an older app keeps working properly.
**Simple:** An old game asks what year it is, and a helper answers "2005" so the game starts happily.

### API shim
**Meaning:** A compatibility layer intercepting API calls to alter parameters or results.
**Usage:** "An API shim lied about the OS version so the installer proceeded."
**Related:** shim, hooking, forwarding
**Plain:** A layer placed between an app and the functions it calls, changing what the app sends or what it gets back.
**Simple:** A translator stands between two people, adjusting what each says so they understand each other.

### forwarding (export forwarding)
**Meaning:** An export that points to a function in another DLL instead of local code.
**Usage:** "Forwarding sends half the exports to `api-ms-win-*` stubs."
**Related:** export table, EAT, DLL
**Plain:** A library lists a function as its own, but the entry just points to that function in another library instead of having code locally.
**Simple:** A shop lists "keys cut" on its sign, but sends you to the store next door to actually get it done.

### delay-loading
**Meaning:** Resolving an imported DLL only when its functions are first called.
**Usage:** "Delay-loading hides imports until the feature is actually used."
**Related:** import table, lazy binding, loader
**Plain:** A program loads a needed library only when one of its functions is first used, instead of at startup.
**Simple:** A game only downloads the bonus level when you first walk through its door.

### lazy binding
**Meaning:** Resolving an import address on first call rather than at load time.
**Usage:** "Lazy binding is why a GOT hook only takes effect after the first call."
**Related:** GOT, PLT, loader, binding
**Plain:** The real address of a borrowed function is looked up the first time it's called, not when the program starts.
**Simple:** You look up the pizza shop's number only the first time you order, then save it for next time.

### binding (import binding)
**Meaning:** The loader's act of filling IAT/GOT slots with resolved addresses (eager or lazy).
**Usage:** "The binding pass rewrites every IAT slot before `DllMain` runs."
**Related:** IAT, GOT, loader, relocation
**Plain:** When a program loads, the loader fills its tables with the real addresses of the borrowed functions, either all at once or on first use.
**Simple:** Before a party, the host fills in each guest's seat number on the place cards.

### MinHook / Detours (hook libraries)
**Meaning:** Libraries that automate inline hooking with trampolines and thread freezing.
**Usage:** "MinHook created the detour and handled the stolen prologue for us."
**Related:** detour, inline hook, trampoline
**Plain:** Libraries that do the work of inline hooking for you: they set up the trampoline and pause other threads while making the change.
**Simple:** A hired crew puts up the detour signs and keeps traffic stopped while they work, so you don't have to.

### EasyHook
**Meaning:** A .NET/native hooking library for managed and unmanaged targets.
**Usage:** "EasyHook injected the managed hook without a native loader."
**Related:** hooking library, injection, .NET
**Plain:** A hooking library that works with both .NET programs and regular native programs.
**Simple:** One adapter plug fits both old and new outlets, so you only need one.

### hooking the return address
**Meaning:** Overwriting a saved return address on the stack to redirect the function on exit.
**Usage:** "Swapping the return address sent control to our cleanup stub instead."
**Related:** stack, return, hooking, exploit
**Plain:** Changing the saved place a function will go back to when it finishes, so it continues somewhere else on exit.
**Simple:** Someone changes your return ticket, so when the trip ends you arrive in a different city.

### stack phosphorylation / canary check
**Meaning:** A stack canary value checked on return to detect overwrites; also (loosely) any return-path guard.
**Usage:** "The stack canary caught the overwrite before the function returned."
**Related:** stack guard, security cookie, GS

### security cookie (GS cookie)
**Meaning:** A random stack value inserted by `/GS` and verified before return to mitigate overwrites.
**Usage:** "The security cookie value comes from a global set at load time."
**Related:** /GS, stack canary, mitigation
**Plain:** A random value the compiler places on the stack (with the /GS option) and checks before a function returns, to catch overwrites.
**Simple:** A random sticker number is stuck on your locker; if the number differs when you return, someone tampered with it.

### return-oriented programming (ROP)
**Meaning:** Reusing existing function-return sequences (gadgets) to build arbitrary behavior without injected code.
**Usage:** "A ROP chain called the loader with our path using only existing `ret`s."
**Related:** gadget, stack, shellcode, exploit
**Plain:** An attack technique that strings together tiny existing pieces of a program, each ending in a return, to make it do new things without adding new code.
**Simple:** Making a ransom note by cutting letters out of magazines instead of writing anything new.

### gadget
**Meaning:** A short instruction sequence ending in `ret` (or indirect jump) usable as a ROP building block.
**Usage:** "Find a `pop rdi; ret` gadget to set the first argument."
**Related:** ROP, chain, exploit
**Plain:** A short piece of existing code ending in a return or jump, which can serve as one building block in return-oriented programming.
**Simple:** One letter cut out of a magazine, ready to be glued into a new message.

### JOP (jump-oriented programming)
**Meaning:** Like ROP but chaining indirect jumps instead of returns.
**Usage:** "JOP avoided the shadow stack that watched returns."
**Related:** ROP, gadget, indirect jump
**Plain:** Like return-oriented programming, but chaining existing code pieces that end in jumps instead of returns, which can avoid defenses that watch returns.
**Simple:** Cutting words from road signs instead of magazines, because the magazines are now being watched.

### patch guard / integrity of patches
**Meaning:** Checks that detect edited code bytes, forcing patches to be paired or hidden.
**Usage:** "The patch guard re-hashes `.text` every second."
**Related:** integrity check, anti-tamper, checksum
**Plain:** Checks that notice when a program's code has been edited, so anyone patching it must also fool or hide from the check.
**Simple:** A museum guard re-counts the paintings every minute, so swapping one gets noticed fast.

### binary diff patch
**Meaning:** The diff between original and patched bytes, used to ship or audit a patch.
**Usage:** "Ship the binary diff patch; it shows exactly two bytes changed."
**Related:** binary diffing, patch, audit
**Plain:** A record of exactly which bytes differ between the original and changed program, used to share the change or review it.
**Simple:** A teacher marks just the two words you changed in your essay, instead of reprinting the whole thing.

### hex editor (hex editing)
**Meaning:** Editing raw byte values in a file with a byte-oriented editor.
**Usage:** "Hex editing the header byte flipped the subsystem from GUI to console."
**Related:** binary patching, offset, header
**Plain:** A hex editor shows a file as its raw numbered bytes and lets you change any of them directly, instead of opening the file in its usual app.
**Simple:** Instead of opening a photo normally, you see rows of number pairs and change one pair by hand.

### patching a conditional branch (force branch)
**Meaning:** Changing `je`/`jne`/`test` so a check takes the desired outcome always.
**Usage:** "Force the branch and the trial path becomes unreachable."
**Related:** jump patch, patch, conditional
**Plain:** Someone edits a program's yes-or-no check so it always goes the same way, no matter what the check actually finds.
**Simple:** A door asks for a ticket, but someone rewires it so it always swings open, ticket or no ticket.

### NOP-ing a call
**Meaning:** Replacing a call instruction with NOPs so the callee never runs but surrounding code continues.
**Usage:** "NOP-ing the sleep call removed the ten-minute stall."
**Related:** NOP, patch, call site
**Plain:** The instruction that starts another piece of code is overwritten with do-nothing instructions, so that piece never runs while everything around it carries on.
**Simple:** A recipe says "now wait an hour". You cover that line with tape, and the cook skips straight to the next step.

### patching out a check
**Meaning:** Removing or neutralising a validation so the code proceeds as if it passed.
**Usage:** "Patching out the signature check let the unsigned module load."
**Related:** binary patching, integrity check, bypass
**Plain:** A program's safety or validity check is removed or disabled, so the code continues as if the check had succeeded.
**Simple:** A game asks "Did you buy this level?" Someone cuts the question out, and the level just opens.

### memory protection change (VirtualProtect)
**Meaning:** Temporarily making code pages writable/executable to patch them, then restoring protections.
**Usage:** "VirtualProtect the page, write the jump, restore EXECUTE_READ."
**Related:** patching, page protection, RWX
**Plain:** To change a program's instructions while it runs, the memory holding them is briefly made changeable, edited, then locked back to its original settings (VirtualProtect is the Windows tool for this).
**Simple:** A museum guard unlocks a glass case, swaps one label inside, then locks the case again exactly as before.

### RWX page
**Meaning:** A memory page that is readable, writable and executable at once (a red flag for injected code).
**Usage:** "The RWX page in the heap is the unpacked payload."
**Related:** page protection, injection, memory map
**Plain:** An RWX page is a chunk of memory that can be read, changed and run as instructions all at once. That combination is unusual and often signals code was slipped in.
**Simple:** A notebook where anyone can write new orders and the staff instantly follow them. A careful manager finds that suspicious.

### code signing bypass (patching the verifier)
**Meaning:** Patching the code that verifies a signature instead of forging a valid signature.
**Usage:** "Patch the verifier's branch rather than re-signing the whole file."
**Related:** signed binary, integrity check, patch
**Plain:** Instead of making a fake approval stamp, someone edits the part of a program that checks the stamp, so any file gets accepted.
**Simple:** Rather than forging a concert wristband, someone bribes the bouncer to wave everyone in.

### live patch (hotfix)
**Meaning:** A patch applied to a running system without reboot/restart (enterprise sense).
**Usage:** "The kernel hotfix patched the driver without a reboot."
**Related:** hot patching, update, kernel
**Plain:** A fix is applied to a system while it keeps running, so nothing has to be restarted to get the change.
**Simple:** A mechanic changes a car's wiper blade while the engine stays on and the radio keeps playing.

### inline assembly patch context
**Meaning:** The surrounding instructions a patch must keep valid (alignment, fall-through, registers).
**Usage:** "The patch breaks fall-through; add a jump to keep the tail reachable."
**Related:** patch, fall-through, trampoline
**Plain:** When patching a program, the instructions around the change must still fit together: correct positions, the next step still reachable, and the values in use left intact.
**Simple:** You replace one train track piece. It must line up with neighbors, or trains coming through derail.

### hook removal / unhook
**Meaning:** Restoring original bytes or IAT entries to remove a previously installed hook.
**Usage:** "Unhook on unload or the process jumps into freed memory."
**Related:** hooking, trampoline, cleanup
**Plain:** Unhooking puts back the original bytes or address-table entries that a hook replaced, so calls go straight to the real code again.
**Simple:** You remove a detour sign someone placed on a road, and cars follow the normal route again.

### unhooking (BYOVD / fresh copy remapping)
**Meaning:** Restoring clean copies of system DLLs from disk to remove hooks placed by malware or tools.
**Usage:** "Unhooking remapped `ntdll` from disk so our syscall hooks vanished."
**Related:** hooking, ntdll, clean copy
**Plain:** Clean copies of core system files are reloaded from disk to wipe out redirections that malware or monitoring tools had inserted in memory.
**Simple:** Someone scribbled over a shared recipe card. You print a fresh copy from the cookbook and swap it in.

### ntdll unhooking
**Meaning:** Specifically reloading a pristine `ntdll` copy to defeat user-mode hooks on native APIs.
**Usage:** "Ntdll unhooking bypassed the EDR's `NtWriteVirtualMemory` hook."
**Related:** syscall hook, unhooking, EDR
**Plain:** A program reloads a fresh, untouched copy of ntdll (Windows' core library for talking to the operating system), which strips out redirections that security tools placed in it.
**Simple:** A security guard taped notes inside the building's phone book. Someone swaps in a brand-new phone book, and the notes vanish.

### Hell's Gate
**Meaning:** A technique that extracts syscall numbers dynamically from a clean `ntdll` to call syscalls directly.
**Usage:** "Hell's Gate read the number from a neighbor stub and invoked the syscall."
**Related:** direct syscall, unhooking, indirect syscall
**Plain:** Hell's Gate reads the request numbers for operating-system services out of a clean copy of a system library while running, then uses them to ask the system directly.
**Simple:** Instead of asking the receptionist, someone peeks at the directory for the extension number and dials the office straight.

### indirect syscall
**Meaning:** A direct syscall whose final `syscall` instruction executes inside a legitimate `ntdll` stub.
**Usage:** "An indirect syscall looks like a normal ntdll call on the stack."
**Related:** direct syscall, Hell's Gate, syscall stub
**Plain:** A program asks the operating system for a service directly, but arranges for the final step to happen inside the normal system library, so it looks like an ordinary request.
**Simple:** You write a letter yourself but drop it through the official post office slot, so it looks like normal mail.

### direct syscall
**Meaning:** Issuing a kernel system call from your own code with the correct number and registers.
**Usage:** "A direct syscall skipped the hooked user-mode wrapper entirely."
**Related:** indirect syscall, syscall number, stub
**Plain:** A program asks the operating system's core for a service straight from its own code, supplying the right request number itself instead of going through the usual library.
**Simple:** Instead of ordering through the waiter, you walk into the kitchen and tell the cook the exact dish number.

### syscall stub
**Meaning:** The short `ntdll` routine that sets the syscall number and executes `syscall`.
**Usage:** "Read the number out of the syscall stub next door."
**Related:** direct syscall, ntdll, Hell's Gate
**Plain:** A syscall stub is a tiny routine in a system library that loads the right request number and then hands the request to the operating system's core.
**Simple:** A speed-dial button: press it and it fills in the number and starts the call for you.

### hook the ITL / intercept by proxy (proxy DLL)
**Meaning:** Placing a DLL ahead of the real one (search-order) so its exports forward to the original.
**Usage:** "A proxy DLL with the same name in the app folder answered every call."
**Related:** DLL hijacking, search order, forwarding
**Plain:** A substitute library with the same name is placed where the program looks first. It answers calls and passes them along to the real library, seeing everything on the way.
**Simple:** A fake front desk sits before the real one. It takes every message, reads it, then forwards it to the real desk.

### DLL hijacking (DLL search order hijacking)
**Meaning:** Placing a malicious DLL where the loader searches before the legitimate one.
**Usage:** "DLL hijacking worked because the app folder is searched first."
**Related:** proxy DLL, search order, persistence
**Plain:** A harmful library file is put in a folder the program searches before reaching the genuine one, so the program loads the harmful file by mistake.
**Simple:** Mail goes to the first box labeled with your name. Someone puts a fake box first, and grabs your letters.

### side-loading (DLL side-loading)
**Meaning:** Shipping an unsigned DLL beside a signed executable so the signed program loads it.
**Usage:** "Side-loading runs our code inside a trusted signed host."
**Related:** DLL hijacking, proxy DLL, signed binary attack
**Plain:** An unsigned library file is placed next to a trusted, signed program, so the trusted program loads it and runs it as part of itself.
**Simple:** A stranger sticks an unchecked page inside an official, sealed booklet, and readers trust it like the rest.

### export squatting / forwarder chain
**Meaning:** Resolving through a chain of forwarders to reach the real implementation.
**Usage:** "Follow the forwarder chain: three hops land in the kernelbase export."
**Related:** forwarding, export table, resolution
**Plain:** A request for a function is passed along through several libraries, each pointing to the next, until it reaches the one that actually does the work.
**Simple:** You call a help line, get told "call this other number", then another, and the third finally answers your question.

### PLT/GOT patching vs. inline patching
**Meaning:** Editing binding tables vs. editing code bytes; the former needs no code-page changes.
**Usage:** "PLT patching avoided touching `.text`, so the integrity hash stayed clean."
**Related:** GOT hook, inline hook, integrity check
**Plain:** Two ways to redirect a program: change its table of where functions live, or change its instruction bytes. Editing the table leaves the instructions themselves untouched.
**Simple:** To reroute visitors, you can change the building directory, or rebuild hallways. Changing the directory leaves every wall alone.

### patching data (data-only patch)
**Meaning:** Changing a flag, key or pointer in memory/data rather than code bytes.
**Usage:** "A data-only patch set `g_trial = 0` and no checksum complained."
**Related:** binary patching, global variable, integrity check
**Plain:** Instead of changing a program's instructions, someone changes a stored value it relies on, such as an on-off setting, a key or an address.
**Simple:** Instead of rewriting a board game's rules, someone just moves the score marker on the board.

### code cave injection
**Meaning:** Writing a hook/payload into unused padding inside a loaded module.
**Usage:** "Code cave injection kept us inside the signed module's own section."
**Related:** code cave, slack space, injection
**Plain:** Extra code is written into unused empty space inside a program that is already loaded, so it sits within that program's own area.
**Simple:** Someone hides a note in the blank pages at the back of a printed book instead of adding new pages.

### remote thread creation
**Meaning:** Creating a thread in another process (the classic injection primitive).
**Usage:** "Remote thread creation on the loader entry ran our initializer."
**Related:** DLL injection, CreateRemoteThread, injection
**Plain:** One program starts a new line of work inside a different running program, which makes that other program run chosen code.
**Simple:** You slip a new worker into a neighbor's kitchen, and they start cooking your dish in that kitchen.

### APC queue
**Meaning:** The per-thread queue of asynchronous procedure calls delivered on alertable waits.
**Usage:** "The APC queue carried our payload into the sleeping thread."
**Related:** APC injection, thread, alertable
**Plain:** Each worker thread in a program has its own waiting list of small tasks, which it runs only when it pauses in a special state that allows interruptions.
**Simple:** A clerk keeps a tray of sticky notes and only reads them while sitting on a break.

### alertable wait
**Meaning:** A wait state in which a thread can process queued APCs instead of blocking.
**Usage:** "An alertable wait is the delivery window for APC injection."
**Related:** APC, thread, injection
**Plain:** An alertable wait is a pause during which a thread may stop and run tasks queued for it, instead of just sitting idle.
**Simple:** A cashier on break says "bring me notes now" and handles them, instead of ignoring the tray until work resumes.

### early bird injection
**Meaning:** Queueing an APC to a newly created suspended process so code runs before its entry point.
**Usage:** "Early bird injection ran before the target's own startup code."
**Related:** APC injection, suspended process, loader
**Plain:** A new program is started paused, a queued task is added for its first thread, and that task runs before the program's own startup code.
**Simple:** Before the shop opens, someone leaves a note on the counter. The first employee in reads it before anything else.

### suspended process injection
**Meaning:** Creating a process suspended, injecting, then resuming it so the payload runs first.
**Usage:** "Suspended process injection let us patch imports before they resolved."
**Related:** injection, loader, CreateProcess
**Plain:** A program is created paused, outside code is placed into it, then it is resumed so that code runs before the program's normal work.
**Simple:** A wind-up toy is held still, a new gear is slipped in, then released, so the new gear moves first.

### context hijack (register context)
**Meaning:** Modifying a suspended thread's context (RIP/registers) to redirect it.
**Usage:** "Context hijack pointed RIP at our stub and set the argument register."
**Related:** thread hijacking, context, injection
**Plain:** While a thread is paused, its saved position and working values are changed, so when it resumes it continues somewhere else.
**Simple:** A reader takes a break; someone moves their bookmark to a different chapter, and they continue reading there.

### SetThreadContext
**Meaning:** The API used to rewrite a thread's registers (e.g. RIP) before resuming it.
**Usage:** "SetThreadContext changed EIP; resume and the thread runs our code."
**Related:** context hijack, GetThreadContext
**Plain:** SetThreadContext is a Windows function that overwrites a paused thread's saved values, including where it will continue running, before it is restarted.
**Simple:** A paused movie is set to a new scene by hand; press play and it starts from there.

### GetThreadContext
**Meaning:** The API that reads a thread's register context, pair to SetThreadContext.
**Usage:** "GetThreadContext saved the frame we are about to hijack."
**Related:** SetThreadContext, context
**Plain:** GetThreadContext is a Windows function that reads a thread's saved position and working values. It is the reading partner of SetThreadContext.
**Simple:** Before moving someone's bookmark, you note which page it was on.

### ResumeThread
**Meaning:** The call that continues a suspended thread after its context/code was modified.
**Usage:** "ResumeThread after the patch and control lands in the hook."
**Related:** context hijack, suspended process
**Plain:** ResumeThread is the call that lets a paused thread continue running, after its saved state or code may have been changed.
**Simple:** You press play on a paused video, and it continues from wherever the slider now points.

### software cracking (cracking)
**Meaning:** Modifying or analysing a program to remove or bypass copy protection, licence checks or trial limits, typically by patching conditional branches, emulating licence servers or generating valid keys. Illegal in many jurisdictions when used to pirate software.
**Usage:** "The crack just flips the jump after the licence check, so the trial never expires."
**Related:** patching a conditional branch (force branch), software licensing (license key, product key), keygen, DRM (digital rights management)
**Plain:** Changing a program so it skips its own checks for a paid licence or a trial limit. Doing this to use software without paying is usually illegal.
**Simple:** Like rewiring a parking barrier so it lifts even when no ticket is inserted.

### Xposed / LSPosed (Android hooking framework)
**Meaning:** Frameworks for rooted Android devices that inject into the Zygote process so modules can hook Java methods of any app or the system at runtime. LSPosed is the maintained successor that runs via Zygisk.
**Usage:** "Write an LSPosed module that hooks the cert check so the app trusts our proxy."
**Related:** API hook, Frida, root (rooting), Zygote
**Plain:** Tools for Android phones with full owner access that let add-ons change how any app behaves while it runs, without editing the app itself.
**Simple:** Like a stagehand who can feed any actor different lines mid-play without rewriting the script.

### trainer (game trainer)
**Meaning:** A standalone program that attaches to a running game and reads or writes its memory, or patches code, to provide cheats such as infinite health, ammo or money, usually toggled with hotkeys.
**Usage:** "The trainer finds the ammo counter via a pointer chain, so it still works after the level reloads."
**Related:** game hacking, Cheat Engine, pointer scan, binary patching
**Plain:** A small helper program you run next to a game that changes numbers inside it, like lives or money, while you play.
**Simple:** Like a hidden dial on a board game's bank that lets you print extra money whenever you like.
