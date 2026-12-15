# Anti-Analysis

Techniques programs use to detect debuggers, VMs and unpackers: and the concepts analysts use to name them.

### anti-debug
**Meaning:** Code that detects a debugger (or emulator) and changes behavior, exits, or lies.
**Usage:** "The anti-debug check flips the result; patch the call and it behaves."
**Related:** IsDebuggerPresent, timing check, anti-VM, exceptions

### IsDebuggerPresent
**Meaning:** A Windows API that reports whether a debugger is attached to the process.
**Usage:** "Hook `IsDebuggerPresent` to return false and the sample stops sulking."
**Related:** anti-debug, PEB, BeingDebugged, API hook

### BeingDebugged
**Meaning:** The `BeingDebugged` byte in the process environment block (PEB), set when a debugger is attached.
**Usage:** "Patching the PEB `BeingDebugged` flag fooled the first check."
**Related:** PEB, IsDebuggerPresent, NtGlobalFlag

### PEB (process environment block)
**Meaning:** A per-process structure holding loader lists, flags and heap information readable by the process itself.
**Usage:** "The check reads `NtGlobalFlag` straight out of the PEB."
**Related:** BeingDebugged, loader, anti-debug

### NtGlobalFlag
**Meaning:** A PEB field set when a process is debugged with certain heap options, used as a debugger tell.
**Usage:** "`NtGlobalFlag != 0` means a debugger launched this process: clear it in the plugin."
**Related:** PEB, heap flags, anti-debug

### CheckRemoteDebuggerPresent
**Meaning:** A Windows API that asks whether any debugger is attached to a process.
**Usage:** "The sample asks a helper process to call `CheckRemoteDebuggerPresent` on it."
**Related:** IsDebuggerPresent, anti-debug, API

### timing check
**Meaning:** Comparing elapsed time (e.g. `rdtsc`, `QueryPerformanceCounter`) to detect single-stepping or breakpoints.
**Usage:** "A timing check saw the huge pause between instructions and took the fake path."
**Related:** rdtsc, anti-debug, single-stepping, side channel

### rdtsc
**Meaning:** The x86 instruction reading the processor's timestamp counter, popular for timing checks.
**Usage:** "Wrap the check between two `rdtsc` reads and compare the delta."
**Related:** timing check, anti-debug, counter

### exception-based anti-debug
**Meaning:** Using intentional faults (e.g. `int 2d`, single-step traps) whose handling differs under a debugger.
**Usage:** "The `int 2d` trick only works because the debugger swallows the exception."
**Related:** SEH, VEH, trap flag, anti-debug

### int 2d trick
**Meaning:** Deliberate `int 2d` whose exception handler's state differs when debugged.
**Usage:** "The int 2d trick sniffs the handler chain to tell if a debugger is present."
**Related:** exception-based anti-debug, SEH, handler

### OutputDebugString trick
**Meaning:** Calling `OutputDebugString` with a special string; outcomes differ whether a debugger consumes it.
**Usage:** "The OutputDebugString trick is useless once you know the pattern."
**Related:** anti-debug, API, exception

### parent process check
**Meaning:** Verifying the launching process is the expected shell rather than a debugger or analysis tool.
**Usage:** "A parent process check refused to run when launched from the debugger."
**Related:** anti-debug, process tree, launch

### window/class enumeration
**Meaning:** Looking for debugger or tool windows/classes by name to detect analysis tools.
**Usage:** "Window enumeration found the debugger's window class and bailed."
**Related:** anti-debug, anti-VM, artifact detection

### debugger artifact
**Meaning:** Any leftover trace of a tool (names, windows, modules, files, timing) that code can search for.
**Usage:** "Rename the tool; the artifact list included its window title."
**Related:** window enumeration, anti-VM, detection

### anti-VM
**Meaning:** Code that detects virtual machines, emulators or sandboxes and alters or stops execution.
**Usage:** "The anti-VM checks the MAC prefix, the disk size and the lack of a mouse."
**Related:** sandbox evasion, artifact detection, VM fingerprint

### VM fingerprint
**Meaning:** The set of guest artifacts (devices, drivers, files, timing) characteristic of a virtualization product.
**Usage:** "The string table is a cookbook of VM fingerprints for six products."
**Related:** anti-VM, sandbox, artifact

### sandbox evasion
**Meaning:** Behaving benignly in an automated sandbox and maliciously (or normally) only on a real target.
**Usage:** "Sandbox evasion waits for human-like mouse movement before the real check runs."
**Related:** anti-VM, delayed execution, trigger

### delayed execution (sleep evasion)
**Meaning:** Sleeping or spinning for a long period so automated analysis times out before the payload runs.
**Usage:** "Delayed execution stalls for ten minutes; patch the sleep or fast-forward the clock."
**Related:** sandbox evasion, timing, sleep, patching

### user interaction check
**Meaning:** Requiring mouse, keyboard, scroll or recent-document activity as a sign of a real user session.
**Usage:** "A user interaction check failed in the sandbox because nobody moved the mouse."
**Related:** sandbox evasion, anti-VM, environment check

### environment check
**Meaning:** Probing CPU count, RAM, disk, locale, uptime and installed software to judge the environment.
**Usage:** "The environment check combined disk size, core count and uptime into one verdict."
**Related:** anti-VM, sandbox evasion, heuristic

### anti-dump
**Meaning:** Techniques that frustrate memory dumping: clearing headers, guard pages, thread hiding, self-erasure.
**Usage:** "Anti-dump wiped the section headers after loading, so the dump needed a rebuild."
**Related:** dumping, self-modifying code, page protection

### anti-VM / anti-sandbox region check (CPUID hypervisor bit)
**Meaning:** Checking the CPUID hypervisor-present bit or vendor string to detect a hypervisor.
**Usage:** "Leaf 1's hypervisor bit was set, and the sample quietly exited."
**Related:** CPUID, anti-VM, artifact

### CPUID
**Meaning:** The x86 instruction that returns CPU vendor, features and hypervisor information.
**Usage:** "CPUID leaf 0x40000000 returned the hypervisor vendor string."
**Related:** hypervisor bit, anti-VM, feature detection

### self-modifying code
**Meaning:** Code that rewrites its own instructions at runtime, often to decrypt the next stage.
**Usage:** "Self-modifying code rewrites the loop on the first pass; a static listing lies."
**Related:** unpacking, anti-analysis, polymorphism

### integrity check (checksum check)
**Meaning:** Verifying code or data hashes against stored values to detect patching or debugging modifications.
**Usage:** "An integrity check hashed the function body; soft breakpoints tripped it."
**Related:** checksum, CRC, anti-tamper, software breakpoint

### CRC check
**Meaning:** An integrity check comparing a cyclic redundancy checksum of a region to an expected value.
**Usage:** "The CRC check covers the whole `.text` section, so every patch must be paired."
**Related:** integrity check, hash, anti-tamper

### anti-tamper
**Meaning:** Protections that detect modification of code or data and degrade or stop execution.
**Usage:** "Anti-tamper does not just quit: it corrupts the derived key."
**Related:** integrity check, obfuscation, packer

### packer
**Meaning:** A program that compresses or encrypts another executable so it appears as a small stub.
**Usage:** "The sample is packed; the real imports only appear after the stub runs."
**Related:** UPX, unpacking, stub, entropy

### cryptor
**Meaning:** A packer variant that focuses on encryption to prevent static analysis of the payload.
**Usage:** "This cryptor brute-forces nothing; it decrypts one block per stub loop."
**Related:** packer, encryption, stub, polymorphic

### protector
**Meaning:** Commercial software combining packing, anti-debug, virtualization and licensing enforcement.
**Usage:** "The protector virtualizes the license check, so there is no clean jump to patch."
**Related:** Themida, VMProtect, virtualization, anti-tamper

### UPX
**Meaning:** A widely used open-source packer for executables, with a well-known stub and many unpackers.
**Usage:** "`upx -d` restored this sample in one step; the stub was stock UPX."
**Related:** packer, stub, entropy, unpacking

### Themida
**Meaning:** A commercial protector known for virtualization, anti-debug and strong packing.
**Usage:** "Themida's VM handlers turned the check into an interpreter loop."
**Related:** protector, virtualization, anti-debug, obfuscation

### VMProtect
**Meaning:** A commercial protector that compiles selected functions into virtual-machine bytecode.
**Usage:** "Reversing VMProtect means devirtualizing the handler table by hand."
**Related:** protector, virtualization, devirtualization

### VMProtect / Themida virtualization
**Meaning:** Replacing native instructions with custom bytecode executed by an embedded interpreter.
**Usage:** "Virtualization replaces the hash loop with forty handler indices."
**Related:** bytecode VM, devirtualization, obfuscation

### obfuscation
**Meaning:** Deliberately making code hard to read or analyse while preserving its behavior.
**Usage:** "Obfuscation is layered: flattening, opaque predicates and junk arithmetic."
**Related:** control-flow flattening, opaque predicate, virtualization

### control-flow flattening
**Meaning:** Restructuring a function into a dispatcher loop over numbered states with a state variable.
**Usage:** "Control-flow flattening hid the loop inside a giant switch on `state`."
**Related:** obfuscation, dispatcher, state machine, deflattening

### dispatcher (flattened)
**Meaning:** The central switch in a flattened function that routes to the next numbered block.
**Usage:** "The dispatcher reads the state variable; each block sets the next state."
**Related:** control-flow flattening, state machine, switch recovery

### opaque predicate
**Meaning:** A condition whose outcome is known to the obfuscator but hard for an analyst to prove.
**Usage:** "An opaque predicate sent every analysis path into a junk block."
**Related:** obfuscation, dead code, junk code, proof

### junk code
**Meaning:** Code inserted to mislead analysis that has no effect on the program's real behavior.
**Usage:** "The junk code computes values into a scratch register that is immediately overwritten."
**Related:** opaque predicate, dead code, obfuscation

### bogus control flow
**Meaning:** Inserting fake branches into junk blocks guarded by opaque predicates.
**Usage:** "Bogus control flow made the CFG double in size while the real path stayed linear."
**Related:** opaque predicate, junk code, control-flow graph

### instruction substitution
**Meaning:** Replacing a simple instruction with an equivalent longer sequence (`a+b` becomes `a-(-b)`).
**Usage:** "Instruction substitution turned every add into a sub of a negated operand."
**Related:** obfuscation, MBA, simplification

### MBA obfuscation (mixed boolean-arithmetic)
**Meaning:** Rewriting arithmetic/bitwise operations into equivalent but unreadable polynomial expressions.
**Usage:** "The MBA expression simplifies to a plain XOR once you factor it."
**Related:** instruction substitution, simplification, obfuscation

### string encryption
**Meaning:** Storing strings encrypted or encoded so static string searches fail.
**Usage:** "String encryption hid every URL; a trace of the decrypt routine recovered them."
**Related:** obfuscation, decryption stub, packer

### API hashing
**Meaning:** Storing imports as hashes so the name table is absent; the loader hashes to resolve.
**Usage:** "API hashing means the import table is empty and every call goes through a hash compare."
**Related:** dynamic resolution, import hiding, resolver

### dynamic API resolution
**Meaning:** Resolving functions at runtime by walking module lists and export tables, without an import table.
**Usage:** "Dynamic API resolution walked the PEB loader list to find `kernel32`."
**Related:** PEB, API hashing, GetProcAddress

### GetProcAddress resolution
**Meaning:** Looking up an exported function by name at runtime instead of linking it statically.
**Usage:** "One GetProcAddress call feeds the whole resolver cache."
**Related:** dynamic resolution, export table, loader

### anti-disassembly
**Meaning:** Tricks that make linear disassembly mis-sync, such as overlapping instructions and junk bytes.
**Usage:** "Anti-disassembly hid the real jump inside a mis-decoded instruction stream."
**Related:** overlapping instructions, junk bytes, recursive descent

### overlapping instructions
**Meaning:** Bytes that decode differently depending on the starting offset, confusing linear sweep disassemblers.
**Usage:** "Overlapping instructions made the listing show a call where a jump actually is."
**Related:** anti-disassembly, instruction boundary, junk bytes

### junk bytes
**Meaning:** Bytes inserted to be mis-decoded into the middle of real instructions by linear disassemblers.
**Usage:** "A junk byte before the real instruction forced the disassembler off by one."
**Related:** anti-disassembly, overlapping instructions

### conditional breakpoint evasion
**Meaning:** Making the checked condition take a different branch under a debugger so breakpoints never land.
**Usage:** "The branch depends on the debug register state, so conditional breakpoints misfire."
**Related:** hardware breakpoint, debug register, anti-debug

### debug register check
**Meaning:** Reading DR0-DR7 to detect hardware breakpoints set by a debugger.
**Usage:** "A debug register check zeroed the registers before doing anything sensitive."
**Related:** hardware breakpoint, anti-debug, context

### thread hiding (Hide from debugger)
**Meaning:** Preventing a debugger from seeing or pausing a thread, e.g. via `NtSetInformationThread`.
**Usage:** "Thread hiding kept the worker invisible to the debugger's thread list."
**Related:** NtSetInformationThread, anti-debug, thread

### NtSetInformationThread (ThreadHideFromDebugger)
**Meaning:** The undocumented call that hides the calling thread from a debugger.
**Usage:** "Hook `NtSetInformationThread` to neutralize ThreadHideFromDebugger."
**Related:** thread hiding, anti-debug, native API

### VEH (vectored exception handler)
**Meaning:** A Windows chain of exception handlers invoked before structured handling, often used to intercept faults.
**Usage:** "The VEH catches the guard-page fault and decrypts the next block."
**Related:** SEH, exception handling, anti-debug

### guard page
**Meaning:** A memory page marked with a guard attribute that raises an exception on first access.
**Usage:** "A guard page fault decrypts the following block under the VEH."
**Related:** page protection, VEH, exception, anti-dump

### page guard (PAGE_GUARD)
**Meaning:** The page attribute itself, causing a one-shot fault on access that handlers exploit.
**Usage:** "The page guard fires once per block, pacing the decryption."
**Related:** guard page, exception, protection

### code signing check (self-integrity)
**Meaning:** Verifying one's own Authenticode signature or hashes at runtime to detect tampering.
**Usage:** "The self-integrity check refuses to run from a dumped image."
**Related:** integrity check, signed binary, anti-tamper

### license check virtualization
**Meaning:** Moving a license/activation decision into a protector VM so it cannot be patched simply.
**Usage:** "The license check is virtualized; patching the exit code does nothing downstream."
**Related:** virtualization, protector, obfuscation

### devirtualization
**Meaning:** Recovering the original logic from a virtualized handler bytecode, e.g. to readable pseudocode.
**Usage:** "Devirtualization lifted the handlers to IR and the state machine fell out."
**Related:** virtualization, lifting, handler recovery

### handler (VM handler)
**Meaning:** One routine in a VMProtect/Themida-style interpreter implementing a single virtual instruction.
**Usage:** "Each handler reads the next index and jumps home to the dispatcher."
**Related:** virtualization, dispatcher, bytecode

### bytecode VM
**Meaning:** An interpreter that executes a custom instruction set encoded as data inside the program.
**Usage:** "The bytecode VM's opcode map is the whole secret of this protector."
**Related:** VMProtect, handler, devirtualization

### polymorphic code
**Meaning:** Code whose byte pattern changes per sample while its semantics stay the same.
**Usage:** "Polymorphic code defeats byte signatures; the decoder stub is the only constant."
**Related:** metamorphic code, mutation engine, signature

### metamorphic code
**Meaning:** Code that rewrites its own body completely (not just encoding) between generations.
**Usage:** "Metamorphic code means family detection needs behavior, not bytes."
**Related:** polymorphic code, mutation, detection

### mutation engine
**Meaning:** The component that generates variant encodings/rewrites of a payload.
**Usage:** "The mutation engine only varies register choice and junk instructions."
**Related:** polymorphic code, metamorphic code, obfuscation

### entropy (high entropy section)
**Meaning:** A measure of byte randomness; packed/encrypted sections score near the maximum.
**Usage:** "The `.themida` section's entropy is 7.9: definitely not plain code."
**Related:** packer, encryption detection, section analysis

### packer stub
**Meaning:** The small loader at the entry of a packed file that decompresses/decrypts the payload in memory.
**Usage:** "Break after the packer stub copies the payload and dump the image."
**Related:** packer, OEP, unpacking, stub

### unpacking
**Meaning:** Recovering the original code from a packed binary, usually by dumping after the stub runs.
**Usage:** "Unpacking gave us a clean image where the imports rebuilt with Scylla."
**Related:** packer, dump, OEP, IAT rebuild

### OEP (original entry point)
**Meaning:** The entry point of the unpacked program, where its own startup begins.
**Usage:** "Find the OEP where the stub's final jump lands."
**Related:** unpacking, entry point, stub, dump

### manual unpacking
**Meaning:** Unpacking by hand in a debugger: breakpoint near the end of the stub, dump, fix imports.
**Usage:** "Manual unpacking took an hour; the automated unpacker missed the second layer."
**Related:** unpacking, debugger, dump, IAT rebuild

### double packing
**Meaning:** Packing an already-packed binary a second time, hiding the first stub.
**Usage:** "Double packing meant two dumps before the real code appeared."
**Related:** packer, layered packing, unpacking

### anti-emulation
**Meaning:** Detecting emulators (CPU features, timing, illegal instructions) and behaving differently.
**Usage:** "Anti-emulation checks for instructions the emulator implements lazily."
**Related:** anti-VM, emulation, CPUID
