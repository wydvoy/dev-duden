# Hooking and Patching

Redirecting execution, intercepting calls and changing bytes: in memory and on disk.

### hooking
**Meaning:** Redirecting a call (function, import, vtable slot, syscall) to code you control.
**Usage:** "Hooking the send function logged every packet before it left."
**Related:** inline hook, IAT hook, detour, interception

### inline hook (detour hook)
**Meaning:** Overwriting a function's first bytes with a jump to your code.
**Usage:** "An inline hook on the first five bytes reroutes every call through our logger."
**Related:** hooking, trampoline, detour, patching

### trampoline
**Meaning:** A small stub that holds the stolen prologue and jumps back to the original function.
**Usage:** "The trampoline runs the original five instructions, then jumps to the rest."
**Related:** inline hook, stolen bytes, relay

### stolen bytes (relocated prologue)
**Meaning:** The original head instructions copied to the trampoline so the original logic still runs.
**Usage:** "Stolen bytes must not include a relative branch: relocate it carefully."
**Related:** trampoline, inline hook, prologue

### IAT hook (import address table hook)
**Meaning:** Rewriting an import-address-table entry so calls to that import reach your function.
**Usage:** "An IAT hook on `send` caught every call from this module only."
**Related:** IAT, import table, hooking, GOT hook

### GOT hook (global offset table hook)
**Meaning:** On ELF binaries, rewriting a GOT entry to redirect a lazily-bound import.
**Usage:** "A GOT hook redirected `printf` without touching the PLT."
**Related:** PLT, IAT hook, ELF, lazy binding

### PLT (procedure linkage table)
**Meaning:** The ELF trampoline through which calls to shared-library functions pass.
**Usage:** "The PLT stub jumps through the GOT slot we just rewrote."
**Related:** GOT hook, lazy binding, ELF, relocation

### EAT hook (export address table hook)
**Meaning:** Rewriting a module's export table so importers of that module reach your code.
**Usage:** "An EAT hook in the target DLL affected every consumer of the export."
**Related:** export table, IAT hook, forwarding

### vtable hook
**Meaning:** Replacing a function pointer in a C++ vtable so virtual calls reach your code.
**Usage:** "A vtable hook on the render object intercepted every `Draw` call."
**Related:** vtable, destructor, thiscall, interception

### detour
**Meaning:** A redirected path through replacement code, commonly a library name (Microsoft Detours).
**Usage:** "Detour the function with a five-byte jump and let the trampoline handle the original."
**Related:** inline hook, trampoline, hook library

### hook chaining
**Meaning:** Multiple hooks on one function calling each other in sequence.
**Usage:** "Hook chaining means our logger runs before the profiler's hook."
**Related:** hooking, interception, middleware

### mid-function hook
**Meaning:** A hook placed in the middle of a function to observe or alter a specific operation.
**Usage:** "A mid-function hook at the loop head counted every iteration."
**Related:** inline hook, breakpoint, instrumentation

### breakpoint hook
**Meaning:** Using a debugger breakpoint as an interception point whose handler inspects/modifies state.
**Usage:** "A breakpoint hook dumped the buffer without changing any bytes."
**Related:** breakpoint, debugger script, interception

### syscall hook
**Meaning:** Intercepting system calls near the kernel boundary rather than the user-mode API.
**Usage:** "A syscall hook saw the raw `write` the wrapper API had hidden."
**Related:** API monitoring, SSDT, kernel hook

### SSDT hook
**Meaning:** Rewriting entries in the kernel's system service descriptor table to intercept syscalls (legacy technique).
**Usage:** "SSDT hooks are blocked by modern kernel protections like PatchGuard."
**Related:** syscall hook, kernel, PatchGuard

### PatchGuard
**Meaning:** A Windows kernel protection that periodically verifies critical kernel structures against hooking.
**Usage:** "PatchGuard blue-screens a kernel that keeps an SSDT hook."
**Related:** SSDT hook, kernel integrity, anti-tamper

### binary patching
**Meaning:** Modifying bytes of an executable on disk (or in memory) to change its behavior.
**Usage:** "Binary patching the conditional branch made the check always pass."
**Related:** patch, NOP, patching, hex edit

### patch
**Meaning:** A single byte or instruction change applied to a binary or loaded image.
**Usage:** "One patch (`je` to `jne`) reversed the outcome."
**Related:** binary patching, assembly patch, diff

### NOP (no-operation)
**Meaning:** An instruction that does nothing and advances execution, used to neutralise code.
**Usage:** "NOP out the call so the rest of the function keeps running."
**Related:** NOP sled, patching, sled, padding

### NOP sled
**Meaning:** A run of NOP (`0x90`) bytes so execution landing anywhere in the sled reaches the payload.
**Usage:** "The NOP sled gives the shellcode a wide landing zone."
**Related:** NOP, shellcode, exploit, padding

### NOP slide
**Meaning:** Another name for a NOP sled (region of no-op instructions before a payload).
**Usage:** "Return into the middle of the NOP slide and execution still reaches the payload."
**Related:** NOP sled, shellcode, landing pad

### jump patch
**Meaning:** Rewriting a conditional or unconditional branch target/direction.
**Usage:** "A jump patch on the error branch forced the success path."
**Related:** patch, branch, patching

### hot patching (live patching)
**Meaning:** Changing running code in memory without restarting the process.
**Usage:** "Hot patching in the debugger flipped the flag and the loop continued."
**Related:** binary patching, injection, debugger

### code cave
**Meaning:** Unused padding space inside a binary (often after a section) usable for injected code.
**Usage:** "The code cave after `.text` held our small hook without enlarging the file."
**Related:** slack space, section padding, injection

### slack space
**Meaning:** Unused bytes in a file or section (e.g. padding to alignment) that can hide data or code.
**Usage:** "Slack space in the last section carried the encrypted config."
**Related:** code cave, padding, overlay

### patching on disk vs. in memory
**Meaning:** Editing the file changes every future load; in-memory patching affects only the running copy.
**Usage:** "In-memory patching passed; the on-disk patch tripped the signature check."
**Related:** binary patching, integrity check, hot patching

### DLL injection
**Meaning:** Loading a library into another process so its code runs there.
**Usage:** "DLL injection puts the hook inside the target before its first frame."
**Related:** process injection, LoadLibrary, reflective loading, shim

### CreateRemoteThread injection
**Meaning:** Classic injection: allocate memory in the target, write the DLL path, start a thread on `LoadLibrary`.
**Usage:** "CreateRemoteThread injection is noisy; modern AV flags the pattern."
**Related:** DLL injection, thread creation, shellcode

### reflective loading
**Meaning:** A DLL that loads itself from memory without the OS loader, mapping sections and imports manually.
**Usage:** "Reflective loading avoided the file on disk and the normal load events."
**Related:** manual mapping, DLL injection, loader

### manual mapping
**Meaning:** Manually copying a PE into another process, fixing relocations and imports by hand.
**Usage:** "Manual mapping let the payload run without ever registering in the module list."
**Related:** reflective loading, PE loader, relocation

### APC injection
**Meaning:** Queueing an asynchronous procedure call to a thread so the payload runs in its context.
**Usage:** "APC injection waits for an alertable sleep in the target thread."
**Related:** DLL injection, thread, queue

### thread hijacking
**Meaning:** Suspending a thread, changing its instruction pointer to payload code, then resuming.
**Usage:** "Thread hijacking pointed the main thread at our stub mid-frame."
**Related:** injection, context manipulation, process

### process hollowing
**Meaning:** Creating a process, emptying its image, and writing a different executable into it.
**Usage:** "Process hollowing made Task Manager show one name while another program ran."
**Related:** injection, PE loader, masquerading

### process doppelgänging
**Meaning:** Creating a process from a transacted file image so the on-disk file differs from the running one.
**Usage:** "Process doppelgänging ran our image under the signed file's name."
**Related:** process hollowing, NTFS transaction, masquerading

### shim (application compatibility shim)
**Meaning:** A small DLL registered to intercept specific APIs and fix behavior for an application.
**Usage:** "The shim intercepted the version call and returned the older answer."
**Related:** DLL, hook, compatibility, interception

### API shim
**Meaning:** A compatibility layer intercepting API calls to alter parameters or results.
**Usage:** "An API shim lied about the OS version so the installer proceeded."
**Related:** shim, hooking, forwarding

### forwarding (export forwarding)
**Meaning:** An export that points to a function in another DLL instead of local code.
**Usage:** "Forwarding sends half the exports to `api-ms-win-*` stubs."
**Related:** export table, EAT, DLL

### delay-loading
**Meaning:** Resolving an imported DLL only when its functions are first called.
**Usage:** "Delay-loading hides imports until the feature is actually used."
**Related:** import table, lazy binding, loader

### lazy binding
**Meaning:** Resolving an import address on first call rather than at load time.
**Usage:** "Lazy binding is why a GOT hook only takes effect after the first call."
**Related:** GOT, PLT, loader, binding

### binding (import binding)
**Meaning:** The loader's act of filling IAT/GOT slots with resolved addresses (eager or lazy).
**Usage:** "The binding pass rewrites every IAT slot before `DllMain` runs."
**Related:** IAT, GOT, loader, relocation

### MinHook / Detours (hook libraries)
**Meaning:** Libraries that automate inline hooking with trampolines and thread freezing.
**Usage:** "MinHook created the detour and handled the stolen prologue for us."
**Related:** detour, inline hook, trampoline

### EasyHook
**Meaning:** A .NET/native hooking library for managed and unmanaged targets.
**Usage:** "EasyHook injected the managed hook without a native loader."
**Related:** hooking library, injection, .NET

### hooking the return address
**Meaning:** Overwriting a saved return address on the stack to redirect the function on exit.
**Usage:** "Swapping the return address sent control to our cleanup stub instead."
**Related:** stack, return, hooking, exploit

### stack phosphorylation / canary check
**Meaning:** A stack canary value checked on return to detect overwrites; also (loosely) any return-path guard.
**Usage:** "The stack canary caught the overwrite before the function returned."
**Related:** stack guard, security cookie, GS

### security cookie (GS cookie)
**Meaning:** A random stack value inserted by `/GS` and verified before return to mitigate overwrites.
**Usage:** "The security cookie value comes from a global set at load time."
**Related:** /GS, stack canary, mitigation

### return-oriented programming (ROP)
**Meaning:** Reusing existing function-return sequences (gadgets) to build arbitrary behavior without injected code.
**Usage:** "A ROP chain called the loader with our path using only existing `ret`s."
**Related:** gadget, stack, shellcode, exploit

### gadget
**Meaning:** A short instruction sequence ending in `ret` (or indirect jump) usable as a ROP building block.
**Usage:** "Find a `pop rdi; ret` gadget to set the first argument."
**Related:** ROP, chain, exploit

### JOP (jump-oriented programming)
**Meaning:** Like ROP but chaining indirect jumps instead of returns.
**Usage:** "JOP avoided the shadow stack that watched returns."
**Related:** ROP, gadget, indirect jump

### patch guard / integrity of patches
**Meaning:** Checks that detect edited code bytes, forcing patches to be paired or hidden.
**Usage:** "The patch guard re-hashes `.text` every second."
**Related:** integrity check, anti-tamper, checksum

### binary diff patch
**Meaning:** The diff between original and patched bytes, used to ship or audit a patch.
**Usage:** "Ship the binary diff patch; it shows exactly two bytes changed."
**Related:** binary diffing, patch, audit

### hex editor (hex editing)
**Meaning:** Editing raw byte values in a file with a byte-oriented editor.
**Usage:** "Hex editing the header byte flipped the subsystem from GUI to console."
**Related:** binary patching, offset, header

### patching a conditional branch (force branch)
**Meaning:** Changing `je`/`jne`/`test` so a check takes the desired outcome always.
**Usage:** "Force the branch and the trial path becomes unreachable."
**Related:** jump patch, patch, conditional

### NOP-ing a call
**Meaning:** Replacing a call instruction with NOPs so the callee never runs but surrounding code continues.
**Usage:** "NOP-ing the sleep call removed the ten-minute stall."
**Related:** NOP, patch, call site

### patching out a check
**Meaning:** Removing or neutralising a validation so the code proceeds as if it passed.
**Usage:** "Patching out the signature check let the unsigned module load."
**Related:** binary patching, integrity check, bypass

### memory protection change (VirtualProtect)
**Meaning:** Temporarily making code pages writable/executable to patch them, then restoring protections.
**Usage:** "VirtualProtect the page, write the jump, restore EXECUTE_READ."
**Related:** patching, page protection, RWX

### RWX page
**Meaning:** A memory page that is readable, writable and executable at once (a red flag for injected code).
**Usage:** "The RWX page in the heap is the unpacked payload."
**Related:** page protection, injection, memory map

### code signing bypass (patching the verifier)
**Meaning:** Patching the code that verifies a signature instead of forging a valid signature.
**Usage:** "Patch the verifier's branch rather than re-signing the whole file."
**Related:** signed binary, integrity check, patch

### live patch (hotfix)
**Meaning:** A patch applied to a running system without reboot/restart (enterprise sense).
**Usage:** "The kernel hotfix patched the driver without a reboot."
**Related:** hot patching, update, kernel

### inline assembly patch context
**Meaning:** The surrounding instructions a patch must keep valid (alignment, fall-through, registers).
**Usage:** "The patch breaks fall-through; add a jump to keep the tail reachable."
**Related:** patch, fall-through, trampoline

### hook removal / unhook
**Meaning:** Restoring original bytes or IAT entries to remove a previously installed hook.
**Usage:** "Unhook on unload or the process jumps into freed memory."
**Related:** hooking, trampoline, cleanup

### unhooking (BYOVD / fresh copy remapping)
**Meaning:** Restoring clean copies of system DLLs from disk to remove hooks placed by malware or tools.
**Usage:** "Unhooking remapped `ntdll` from disk so our syscall hooks vanished."
**Related:** hooking, ntdll, clean copy

### ntdll unhooking
**Meaning:** Specifically reloading a pristine `ntdll` copy to defeat user-mode hooks on native APIs.
**Usage:** "Ntdll unhooking bypassed the EDR's `NtWriteVirtualMemory` hook."
**Related:** syscall hook, unhooking, EDR

### Hell's Gate
**Meaning:** A technique that extracts syscall numbers dynamically from a clean `ntdll` to call syscalls directly.
**Usage:** "Hell's Gate read the number from a neighbor stub and invoked the syscall."
**Related:** direct syscall, unhooking, indirect syscall

### indirect syscall
**Meaning:** A direct syscall whose final `syscall` instruction executes inside a legitimate `ntdll` stub.
**Usage:** "An indirect syscall looks like a normal ntdll call on the stack."
**Related:** direct syscall, Hell's Gate, syscall stub

### direct syscall
**Meaning:** Issuing a kernel system call from your own code with the correct number and registers.
**Usage:** "A direct syscall skipped the hooked user-mode wrapper entirely."
**Related:** indirect syscall, syscall number, stub

### syscall stub
**Meaning:** The short `ntdll` routine that sets the syscall number and executes `syscall`.
**Usage:** "Read the number out of the syscall stub next door."
**Related:** direct syscall, ntdll, Hell's Gate

### hook the ITL / intercept by proxy (proxy DLL)
**Meaning:** Placing a DLL ahead of the real one (search-order) so its exports forward to the original.
**Usage:** "A proxy DLL with the same name in the app folder answered every call."
**Related:** DLL hijacking, search order, forwarding

### DLL hijacking (DLL search order hijacking)
**Meaning:** Placing a malicious DLL where the loader searches before the legitimate one.
**Usage:** "DLL hijacking worked because the app folder is searched first."
**Related:** proxy DLL, search order, persistence

### side-loading (DLL side-loading)
**Meaning:** Shipping an unsigned DLL beside a signed executable so the signed program loads it.
**Usage:** "Side-loading runs our code inside a trusted signed host."
**Related:** DLL hijacking, proxy DLL, signed binary attack

### export squatting / forwarder chain
**Meaning:** Resolving through a chain of forwarders to reach the real implementation.
**Usage:** "Follow the forwarder chain: three hops land in the kernelbase export."
**Related:** forwarding, export table, resolution

### PLT/GOT patching vs. inline patching
**Meaning:** Editing binding tables vs. editing code bytes; the former needs no code-page changes.
**Usage:** "PLT patching avoided touching `.text`, so the integrity hash stayed clean."
**Related:** GOT hook, inline hook, integrity check

### patching data (data-only patch)
**Meaning:** Changing a flag, key or pointer in memory/data rather than code bytes.
**Usage:** "A data-only patch set `g_trial = 0` and no checksum complained."
**Related:** binary patching, global variable, integrity check

### code cave injection
**Meaning:** Writing a hook/payload into unused padding inside a loaded module.
**Usage:** "Code cave injection kept us inside the signed module's own section."
**Related:** code cave, slack space, injection

### remote thread creation
**Meaning:** Creating a thread in another process (the classic injection primitive).
**Usage:** "Remote thread creation on the loader entry ran our initializer."
**Related:** DLL injection, CreateRemoteThread, injection

### APC queue
**Meaning:** The per-thread queue of asynchronous procedure calls delivered on alertable waits.
**Usage:** "The APC queue carried our payload into the sleeping thread."
**Related:** APC injection, thread, alertable

### alertable wait
**Meaning:** A wait state in which a thread can process queued APCs instead of blocking.
**Usage:** "An alertable wait is the delivery window for APC injection."
**Related:** APC, thread, injection

### early bird injection
**Meaning:** Queueing an APC to a newly created suspended process so code runs before its entry point.
**Usage:** "Early bird injection ran before the target's own startup code."
**Related:** APC injection, suspended process, loader

### suspended process injection
**Meaning:** Creating a process suspended, injecting, then resuming it so the payload runs first.
**Usage:** "Suspended process injection let us patch imports before they resolved."
**Related:** injection, loader, CreateProcess

### context hijack (register context)
**Meaning:** Modifying a suspended thread's context (RIP/registers) to redirect it.
**Usage:** "Context hijack pointed RIP at our stub and set the argument register."
**Related:** thread hijacking, context, injection

### SetThreadContext
**Meaning:** The API used to rewrite a thread's registers (e.g. RIP) before resuming it.
**Usage:** "SetThreadContext changed EIP; resume and the thread runs our code."
**Related:** context hijack, GetThreadContext

### GetThreadContext
**Meaning:** The API that reads a thread's register context, pair to SetThreadContext.
**Usage:** "GetThreadContext saved the frame we are about to hijack."
**Related:** SetThreadContext, context

### ResumeThread
**Meaning:** The call that continues a suspended thread after its context/code was modified.
**Usage:** "ResumeThread after the patch and control lands in the hook."
**Related:** context hijack, suspended process
