# Anti-Analysis

Techniques programs use to detect debuggers, VMs and unpackers: and the concepts analysts use to name them.

### anti-debug
**Meaning:** Code that detects a debugger (or emulator) and changes behavior, exits, or lies.
**Usage:** "The anti-debug check flips the result; patch the call and it behaves."
**Related:** IsDebuggerPresent, timing check, anti-VM, exceptions
**Plain:** Code that notices when it is being examined by a debugger (a tool for pausing and inspecting a program) or an emulator, then changes behavior, quits or gives false results.
**Simple:** A magician notices someone filming in slow motion and quietly switches to a fake trick.

### IsDebuggerPresent
**Meaning:** A Windows API that reports whether a debugger is attached to the process.
**Usage:** "Hook `IsDebuggerPresent` to return false and the sample stops sulking."
**Related:** anti-debug, PEB, BeingDebugged, API hook
**Plain:** A Windows feature a program can call to ask whether a debugger (a tool that pauses and inspects programs) is attached to it.
**Simple:** A shop clerk asks out loud, "Is anyone watching me right now?" and gets a yes or no.

### BeingDebugged
**Meaning:** The `BeingDebugged` byte in the process environment block (PEB), set when a debugger is attached.
**Usage:** "Patching the PEB `BeingDebugged` flag fooled the first check."
**Related:** PEB, IsDebuggerPresent, NtGlobalFlag
**Plain:** A one-byte flag in a program's process environment block (its own record of basic settings) that Windows sets when a debugger (an inspection tool) is attached.
**Simple:** A light above a stage door turns on whenever someone is watching from the back row, and the actor can glance at it.

### PEB (process environment block)
**Meaning:** A per-process structure holding loader lists, flags and heap information readable by the process itself.
**Usage:** "The check reads `NtGlobalFlag` straight out of the PEB."
**Related:** BeingDebugged, loader, anti-debug
**Plain:** A record Windows keeps for each running program, holding lists of loaded pieces, settings flags and memory details. The program itself can read it.
**Simple:** Each hotel guest gets a card in their room listing their booking, preferences and keys, which they can read anytime.

### NtGlobalFlag
**Meaning:** A PEB field set when a process is debugged with certain heap options, used as a debugger tell.
**Usage:** "`NtGlobalFlag != 0` means a debugger launched this process: clear it in the plugin."
**Related:** PEB, heap flags, anti-debug
**Plain:** A field in a program's process record (the per-program settings list) that gets set when certain debugging memory options are on. Programs read it as a sign of a debugger.
**Simple:** A hotel sets a special note on your room card only if security asked to monitor you. Seeing the note, you know.

### CheckRemoteDebuggerPresent
**Meaning:** A Windows API that asks whether any debugger is attached to a process.
**Usage:** "The sample asks a helper process to call `CheckRemoteDebuggerPresent` on it."
**Related:** IsDebuggerPresent, anti-debug, API
**Plain:** A Windows feature that asks whether any debugger (a tool for pausing and inspecting programs) is attached to a given program.
**Simple:** One friend asks another, "Is anyone watching you?" and the second one answers honestly.

### timing check
**Meaning:** Comparing elapsed time (e.g. `rdtsc`, `QueryPerformanceCounter`) to detect single-stepping or breakpoints.
**Usage:** "A timing check saw the huge pause between instructions and took the fake path."
**Related:** rdtsc, anti-debug, single-stepping, side channel
**Plain:** A program measures the time between steps. If a step takes far too long, someone may be pausing or stepping through it with a debugger (an inspection tool).
**Simple:** A quiz player who usually answers in one second suddenly takes a minute, so the host suspects someone is helping.

### rdtsc
**Meaning:** The x86 instruction reading the processor's timestamp counter, popular for timing checks.
**Usage:** "Wrap the check between two `rdtsc` reads and compare the delta."
**Related:** timing check, anti-debug, counter
**Plain:** A processor instruction on common PC chips that reads a counter which keeps ticking up. Programs read it twice and compare to time short steps.
**Simple:** Glance at a ticking counter, do a task, glance again. The difference tells you how long the task took.

### exception-based anti-debug
**Meaning:** Using intentional faults (e.g. `int 2d`, single-step traps) whose handling differs under a debugger.
**Usage:** "The `int 2d` trick only works because the debugger swallows the exception."
**Related:** SEH, VEH, trap flag, anti-debug
**Plain:** Code that deliberately causes errors which a debugger (an inspection tool) handles differently than a normal run. By seeing which reaction happens, the program detects the debugger.
**Simple:** A smoke alarm is tested on purpose. Normally it rings; if someone has covered it, it stays silent, revealing they were there.

### int 2d trick
**Meaning:** Deliberate `int 2d` whose exception handler's state differs when debugged.
**Usage:** "The int 2d trick sniffs the handler chain to tell if a debugger is present."
**Related:** exception-based anti-debug, SEH, handler
**Plain:** A specific deliberate error instruction on Windows whose handling looks different when a debugger is attached, letting the program notice the debugger.
**Simple:** Ring a special bell. Alone, nothing happens; if a helper is hiding nearby, they react, giving themselves away.

### OutputDebugString trick
**Meaning:** Calling `OutputDebugString` with a special string; outcomes differ whether a debugger consumes it.
**Usage:** "The OutputDebugString trick is useless once you know the pattern."
**Related:** anti-debug, API, exception
**Plain:** A program sends a special message to a debugging output feature. What happens next differs depending on whether a debugger is reading those messages.
**Simple:** Whisper a message into an intercom. If someone's listening, it gets picked up; if not, it simply vanishes, and you can tell the difference.

### parent process check
**Meaning:** Verifying the launching process is the expected shell rather than a debugger or analysis tool.
**Usage:** "A parent process check refused to run when launched from the debugger."
**Related:** anti-debug, process tree, launch
**Plain:** A program checks which program started it. If it was launched by a debugger or analysis tool instead of the usual launcher, it can refuse to run.
**Simple:** A party guest asks who dropped them off. If it was a detective's car, they refuse to come inside.

### window/class enumeration
**Meaning:** Looking for debugger or tool windows/classes by name to detect analysis tools.
**Usage:** "Window enumeration found the debugger's window class and bailed."
**Related:** anti-debug, anti-VM, artifact detection
**Plain:** A program searches the names of open windows for ones belonging to debuggers or analysis tools, to detect that it is being examined.
**Simple:** Before speaking, someone scans the room's name tags. Spotting "Inspector," they stay quiet.

### debugger artifact
**Meaning:** Any leftover trace of a tool (names, windows, modules, files, timing) that code can search for.
**Usage:** "Rename the tool; the artifact list included its window title."
**Related:** window enumeration, anti-VM, detection
**Plain:** Any leftover sign of an analysis tool, such as its name, window, loaded parts, files or effect on timing, that a program can search for.
**Simple:** A detective leaves their magnifying glass on the table. The suspect spots it and knows they're being investigated.

### anti-VM
**Meaning:** Code that detects virtual machines, emulators or sandboxes and alters or stops execution.
**Usage:** "The anti-VM checks the MAC prefix, the disk size and the lack of a mouse."
**Related:** sandbox evasion, artifact detection, VM fingerprint
**Plain:** Code that detects it is running inside a virtual machine (a simulated computer), emulator or sandbox, then changes or stops what it does.
**Simple:** An actor realises they are on a fake film set, not a real street, and stops performing the real scene.

### VM fingerprint
**Meaning:** The set of guest artifacts (devices, drivers, files, timing) characteristic of a virtualization product.
**Usage:** "The string table is a cookbook of VM fingerprints for six products."
**Related:** anti-VM, sandbox, artifact
**Plain:** The collection of telltale signs, like specific devices, drivers, files and timing quirks, that reveal a particular virtual machine (simulated computer) product.
**Simple:** Cardboard walls, painted windows and a crew behind the door: together they reveal a film set, not a real house.

### sandbox evasion
**Meaning:** Behaving benignly in an automated sandbox and maliciously (or normally) only on a real target.
**Usage:** "Sandbox evasion waits for human-like mouse movement before the real check runs."
**Related:** anti-VM, delayed execution, trigger
**Plain:** A program acts harmless inside an automated test environment (sandbox) and only does its real work on an actual target computer.
**Simple:** A shoplifter behaves perfectly while the store's security guard watches, then acts only once the guard looks away.

### delayed execution (sleep evasion)
**Meaning:** Sleeping or spinning for a long period so automated analysis times out before the payload runs.
**Usage:** "Delayed execution stalls for ten minutes; patch the sleep or fast-forward the clock."
**Related:** sandbox evasion, timing, sleep, patching
**Plain:** A program waits or keeps itself busy for a long time, so automated analysis gives up before the hidden part ever runs.
**Simple:** An inspector watches a box for five minutes. The box only opens after ten, so the inspector leaves having seen nothing.

### user interaction check
**Meaning:** Requiring mouse, keyboard, scroll or recent-document activity as a sign of a real user session.
**Usage:** "A user interaction check failed in the sandbox because nobody moved the mouse."
**Related:** sandbox evasion, anti-VM, environment check
**Plain:** A program looks for signs of a real person, like mouse movement, typing, scrolling or recently opened documents, before it acts.
**Simple:** A lamp only turns on if someone has touched the light switch recently, so an empty test room stays dark.

### environment check
**Meaning:** Probing CPU count, RAM, disk, locale, uptime and installed software to judge the environment.
**Usage:** "The environment check combined disk size, core count and uptime into one verdict."
**Related:** anti-VM, sandbox evasion, heuristic
**Plain:** A program checks things like processor count, memory, disk size, language settings, time since startup and installed software to judge whether it's on a real computer.
**Simple:** A visitor notes the house has no photos, an empty fridge and a tiny closet, and decides it's a showroom, not someone's home.

### anti-dump
**Meaning:** Techniques that frustrate memory dumping: clearing headers, guard pages, thread hiding, self-erasure.
**Usage:** "Anti-dump wiped the section headers after loading, so the dump needed a rebuild."
**Related:** dumping, self-modifying code, page protection
**Plain:** Techniques that make it hard to copy a running program's memory to a file, such as erasing headers, setting tripwire pages, hiding threads or erasing itself.
**Simple:** After guests enter a building, the floor plan on the wall is torn down, so nobody can sketch the layout later.

### anti-VM / anti-sandbox region check (CPUID hypervisor bit)
**Meaning:** Checking the CPUID hypervisor-present bit or vendor string to detect a hypervisor.
**Usage:** "Leaf 1's hypervisor bit was set, and the sample quietly exited."
**Related:** CPUID, anti-VM, artifact
**Plain:** A program asks the processor whether a hypervisor (software running simulated computers) is present, using a feature flag or the reported vendor name.
**Simple:** You ask the building if it has a landlord upstairs. A yes tells you you're renting, not in your own house.

### CPUID
**Meaning:** The x86 instruction that returns CPU vendor, features and hypervisor information.
**Usage:** "CPUID leaf 0x40000000 returned the hypervisor vendor string."
**Related:** hypervisor bit, anti-VM, feature detection
**Plain:** A processor instruction on common PC chips that reports the chip's maker, its features and whether it runs inside a simulated computer.
**Simple:** Like checking a device's settings page to see the brand, model and which features it supports.

### self-modifying code
**Meaning:** Code that rewrites its own instructions at runtime, often to decrypt the next stage.
**Usage:** "Self-modifying code rewrites the loop on the first pass; a static listing lies."
**Related:** unpacking, anti-analysis, polymorphism
**Plain:** Code that rewrites its own instructions while running, often to unlock the next piece of hidden code.
**Simple:** A recipe card says "step 3: erase this card and write the real recipe here," so a photo taken early is wrong.

### integrity check (checksum check)
**Meaning:** Verifying code or data hashes against stored values to detect patching or debugging modifications.
**Usage:** "An integrity check hashed the function body; soft breakpoints tripped it."
**Related:** checksum, CRC, anti-tamper, software breakpoint
**Plain:** A program calculates fingerprints of its code or data and compares them with stored values. A mismatch shows something was changed or a debugger edited it.
**Simple:** A shopkeeper weighs a sealed box. If it weighs differently than the label says, someone opened it.

### CRC check
**Meaning:** An integrity check comparing a cyclic redundancy checksum of a region to an expected value.
**Usage:** "The CRC check covers the whole `.text` section, so every patch must be paired."
**Related:** integrity check, hash, anti-tamper
**Plain:** A check that computes a cyclic redundancy checksum (a short number summarising data) for part of the program and compares it with the expected value.
**Simple:** Count the letters in a page and compare to the number written at the bottom. Change a word and the count is off.

### anti-tamper
**Meaning:** Protections that detect modification of code or data and degrade or stop execution.
**Usage:** "Anti-tamper does not just quit: it corrupts the derived key."
**Related:** integrity check, obfuscation, packer
**Plain:** Protections that notice when a program's code or data has been changed, then make the program work worse or stop.
**Simple:** A tamper-proof seal on a medicine bottle shows if it was opened, and the pharmacy refuses to sell it.

### packer
**Meaning:** A program that compresses or encrypts another executable so it appears as a small stub.
**Usage:** "The sample is packed; the real imports only appear after the stub runs."
**Related:** UPX, unpacking, stub, entropy
**Plain:** A program that squeezes or scrambles another program, so the file looks like a small starter piece that unpacks the real program when run.
**Simple:** A vacuum-packed sleeping bag looks tiny until you open it and it expands into full size.

### cryptor
**Meaning:** A packer variant that focuses on encryption to prevent static analysis of the payload.
**Usage:** "This cryptor brute-forces nothing; it decrypts one block per stub loop."
**Related:** packer, encryption, stub, polymorphic
**Plain:** A type of packer (a tool that wraps another program) that mainly scrambles the program with encryption so it can't be read without running it.
**Simple:** A letter is locked in a puzzle box. You can't read it until the box unlocks itself when opened properly.

### protector
**Meaning:** Commercial software combining packing, anti-debug, virtualization and licensing enforcement.
**Usage:** "The protector virtualizes the license check, so there is no clean jump to patch."
**Related:** Themida, VMProtect, virtualization, anti-tamper
**Plain:** Commercial software that bundles several protections: wrapping the program, detecting debuggers, converting code into a private instruction format and enforcing licences.
**Simple:** A bank vault with a lock, cameras, a guard and a custom code language, all bought as one security package.

### UPX
**Meaning:** A widely used open-source packer for executables, with a well-known stub and many unpackers.
**Usage:** "`upx -d` restored this sample in one step; the stub was stock UPX."
**Related:** packer, stub, entropy, unpacking
**Plain:** A widely used free, open-source packer that shrinks program files. Its starter code is well known, and many tools can undo it.
**Simple:** A common zip bag everyone recognises. Most people already know how to open it in one pull.

### Themida
**Meaning:** A commercial protector known for virtualization, anti-debug and strong packing.
**Usage:** "Themida's VM handlers turned the check into an interpreter loop."
**Related:** protector, virtualization, anti-debug, obfuscation
**Plain:** A commercial protection tool known for converting code into a private instruction format, detecting debuggers and strong wrapping of programs.
**Simple:** A famous brand of high-security lock that combines a secret code, alarms and a heavy steel case.

### VMProtect
**Meaning:** A commercial protector that compiles selected functions into virtual-machine bytecode.
**Usage:** "Reversing VMProtect means devirtualizing the handler table by hand."
**Related:** protector, virtualization, devirtualization
**Plain:** A commercial protection tool that converts chosen parts of a program into instructions for its own private interpreter (a built-in mini computer program).
**Simple:** A diary written in a secret language that only a tiny translator tucked in the back cover can read aloud.

### VMProtect / Themida virtualization
**Meaning:** Replacing native instructions with custom bytecode executed by an embedded interpreter.
**Usage:** "Virtualization replaces the hash loop with forty handler indices."
**Related:** bytecode VM, devirtualization, obfuscation
**Plain:** The program's normal instructions are replaced with made-up instructions that a small built-in interpreter (an instruction-reading program) carries out.
**Simple:** A cooking recipe gets rewritten as numbered codes; a helper in the kitchen looks up each code and does the step.

### obfuscation
**Meaning:** Deliberately making code hard to read or analyse while preserving its behavior.
**Usage:** "Obfuscation is layered: flattening, opaque predicates and junk arithmetic."
**Related:** control-flow flattening, opaque predicate, virtualization
**Plain:** Deliberately making code hard to read or understand, while keeping exactly what it does the same.
**Simple:** A recipe rewritten with confusing wording and pointless detours still makes the same cake, but is hard to follow.

### control-flow flattening
**Meaning:** Restructuring a function into a dispatcher loop over numbered states with a state variable.
**Usage:** "Control-flow flattening hid the loop inside a giant switch on `state`."
**Related:** obfuscation, dispatcher, state machine, deflattening
**Plain:** A function is rearranged into one loop that jumps between numbered pieces. A variable decides which piece runs next, hiding the original order.
**Simple:** A story's pages are shuffled and numbered. Each page ends with "next, read page 7," so the plot is hard to follow.

### dispatcher (flattened)
**Meaning:** The central switch in a flattened function that routes to the next numbered block.
**Usage:** "The dispatcher reads the state variable; each block sets the next state."
**Related:** control-flow flattening, state machine, switch recovery
**Plain:** The central decision point in a rearranged (flattened) function. It reads a state number and sends the program to the matching numbered piece next.
**Simple:** A receptionist reads your ticket number and points you to the right counter every single time.

### opaque predicate
**Meaning:** A condition whose outcome is known to the obfuscator but hard for an analyst to prove.
**Usage:** "An opaque predicate sent every analysis path into a junk block."
**Related:** obfuscation, dead code, junk code, proof
**Plain:** A condition whose answer the code hider already knows, but which is hard for someone examining the code to prove. It makes the code look like it might branch.
**Simple:** A sign says "Turn left if today is a day." It always applies, but it looks like a real choice.

### junk code
**Meaning:** Code inserted to mislead analysis that has no effect on the program's real behavior.
**Usage:** "The junk code computes values into a scratch register that is immediately overwritten."
**Related:** opaque predicate, dead code, obfuscation
**Plain:** Extra code added to confuse anyone reading it. It has no effect on what the program really does.
**Simple:** A recipe includes "tap the spoon twice and hum." Doing it changes nothing about the soup.

### bogus control flow
**Meaning:** Inserting fake branches into junk blocks guarded by opaque predicates.
**Usage:** "Bogus control flow made the CFG double in size while the real path stayed linear."
**Related:** opaque predicate, junk code, control-flow graph
**Plain:** Fake branches leading to useless code are added, guarded by conditions that never actually send the program there.
**Simple:** A maze gets extra side paths behind doors that never open, but on the map they look like real routes.

### instruction substitution
**Meaning:** Replacing a simple instruction with an equivalent longer sequence (`a+b` becomes `a-(-b)`).
**Usage:** "Instruction substitution turned every add into a sub of a negated operand."
**Related:** obfuscation, MBA, simplification
**Plain:** A simple instruction is replaced with a longer one that gives the same result, such as writing a plus b as a minus negative b.
**Simple:** Instead of "add 2," the note says "subtract negative 2." Same answer, but slower to read.

### MBA obfuscation (mixed boolean-arithmetic)
**Meaning:** Rewriting arithmetic/bitwise operations into equivalent but unreadable polynomial expressions.
**Usage:** "The MBA expression simplifies to a plain XOR once you factor it."
**Related:** instruction substitution, simplification, obfuscation
**Plain:** Simple math and bit operations are rewritten as long formulas mixing both kinds of operation. The results stay the same but are very hard to read.
**Simple:** Instead of writing 5, someone writes a long scribble of sums and swaps that still works out to 5.

### string encryption
**Meaning:** Storing strings encrypted or encoded so static string searches fail.
**Usage:** "String encryption hid every URL; a trace of the decrypt routine recovered them."
**Related:** obfuscation, decryption stub, packer
**Plain:** Text inside a program is stored scrambled or encoded, so simply searching the file for words finds nothing.
**Simple:** A diary is written backwards in code, so flipping through for your name turns up nothing.

### API hashing
**Meaning:** Storing imports as hashes so the name table is absent; the loader hashes to resolve.
**Usage:** "API hashing means the import table is empty and every call goes through a hash compare."
**Related:** dynamic resolution, import hiding, resolver
**Plain:** A program stores the system features it needs as short fingerprints instead of names. At run time, it fingerprints available names to find matches.
**Simple:** Instead of a guest list with names, the doorman has a list of fingerprints and checks each arriving guest against it.

### dynamic API resolution
**Meaning:** Resolving functions at runtime by walking module lists and export tables, without an import table.
**Usage:** "Dynamic API resolution walked the PEB loader list to find `kernel32`."
**Related:** PEB, API hashing, GetProcAddress
**Plain:** A program finds the system features it needs while running, by searching through loaded parts and their published lists, instead of listing them up front.
**Simple:** Instead of a packed lunch, you walk through the food court reading menus until you find the dish you need.

### GetProcAddress resolution
**Meaning:** Looking up an exported function by name at runtime instead of linking it statically.
**Usage:** "One GetProcAddress call feeds the whole resolver cache."
**Related:** dynamic resolution, export table, loader
**Plain:** A program looks up a system feature by its name while running, instead of having it connected in advance when the program was built.
**Simple:** Rather than saving a friend's number, you search the phone book by name each time you want to call.

### anti-disassembly
**Meaning:** Tricks that make linear disassembly mis-sync, such as overlapping instructions and junk bytes.
**Usage:** "Anti-disassembly hid the real jump inside a mis-decoded instruction stream."
**Related:** overlapping instructions, junk bytes, recursive descent
**Plain:** Tricks that make tools that translate machine code into readable instructions lose their place, such as overlapping instructions and junk bytes.
**Simple:** Insert one extra letter at the start of a sentence and everyone reading in fixed chunks of three gets gibberish.

### overlapping instructions
**Meaning:** Bytes that decode differently depending on the starting offset, confusing linear sweep disassemblers.
**Usage:** "Overlapping instructions made the listing show a call where a jump actually is."
**Related:** anti-disassembly, instruction boundary, junk bytes
**Plain:** The same bytes mean different instructions depending on where reading starts, confusing tools that read code straight from start to end.
**Simple:** "THEREST" reads as "the rest" or "there st" depending on where you start splitting it.

### junk bytes
**Meaning:** Bytes inserted to be mis-decoded into the middle of real instructions by linear disassemblers.
**Usage:** "A junk byte before the real instruction forced the disassembler off by one."
**Related:** anti-disassembly, overlapping instructions
**Plain:** Extra bytes are slipped into code so tools reading straight through mistake them for the start of an instruction and lose their place.
**Simple:** A stray letter in a line of text throws off someone counting letters in fixed groups, so every word after splits wrong.

### conditional breakpoint evasion
**Meaning:** Making the checked condition take a different branch under a debugger so breakpoints never land.
**Usage:** "The branch depends on the debug register state, so conditional breakpoints misfire."
**Related:** hardware breakpoint, debug register, anti-debug
**Plain:** The program makes a checked condition go a different way when a debugger is attached, so stopping points set by the debugger are never reached.
**Simple:** A guard waits at the left door, but the visitor quietly takes the right door whenever they sense someone watching.

### debug register check
**Meaning:** Reading DR0-DR7 to detect hardware breakpoints set by a debugger.
**Usage:** "A debug register check zeroed the registers before doing anything sensitive."
**Related:** hardware breakpoint, anti-debug, context
**Plain:** A program reads special processor slots that hold hardware stopping points set by a debugger (an inspection tool), to find out whether any are set.
**Simple:** Someone checks the bookmarks slipped into their notebook. Finding new ones, they know a reader has been marking pages.

### thread hiding (Hide from debugger)
**Meaning:** Preventing a debugger from seeing or pausing a thread, e.g. via `NtSetInformationThread`.
**Usage:** "Thread hiding kept the worker invisible to the debugger's thread list."
**Related:** NtSetInformationThread, anti-debug, thread
**Plain:** A program prevents a debugger (an inspection tool) from seeing or pausing one of its threads (separate running tasks), for example with a special Windows call.
**Simple:** One worker slips behind a curtain where the supervisor can't see them or tell them to stop.

### NtSetInformationThread (ThreadHideFromDebugger)
**Meaning:** The undocumented call that hides the calling thread from a debugger.
**Usage:** "Hook `NtSetInformationThread` to neutralize ThreadHideFromDebugger."
**Related:** thread hiding, anti-debug, native API
**Plain:** An undocumented Windows call that a program can use to hide its own running task (thread) from a debugger (an inspection tool).
**Simple:** A worker flips a switch that makes them invisible to the supervisor's camera.

### VEH (vectored exception handler)
**Meaning:** A Windows chain of exception handlers invoked before structured handling, often used to intercept faults.
**Usage:** "The VEH catches the guard-page fault and decrypts the next block."
**Related:** SEH, exception handling, anti-debug
**Plain:** A Windows chain of error handlers that gets the first chance to react to an error, before the usual handling. Programs often use it to catch faults.
**Simple:** When the fire alarm sounds, a building's own team checks first, before the regular fire department is called.

### guard page
**Meaning:** A memory page marked with a guard attribute that raises an exception on first access.
**Usage:** "A guard page fault decrypts the following block under the VEH."
**Related:** page protection, VEH, exception, anti-dump
**Plain:** A memory area marked so that the first time anything touches it, an error is raised. The marker then clears.
**Simple:** A door with a tripwire: the first person through sets off the bell, then the wire is gone.

### page guard (PAGE_GUARD)
**Meaning:** The page attribute itself, causing a one-shot fault on access that handlers exploit.
**Usage:** "The page guard fires once per block, pacing the decryption."
**Related:** guard page, exception, protection
**Plain:** The special memory setting itself that makes the first touch of a page raise a one-time error. Error handlers can use that moment to react.
**Simple:** A sticky note on a drawer saying "ring when opened." The first opener rings it, and the note falls off.

### code signing check (self-integrity)
**Meaning:** Verifying one's own Authenticode signature or hashes at runtime to detect tampering.
**Usage:** "The self-integrity check refuses to run from a dumped image."
**Related:** integrity check, signed binary, anti-tamper
**Plain:** A program checks its own digital signature or fingerprints while running to see whether its code has been changed.
**Simple:** Before work each day, you check the wax seal on your own letter is still unbroken.

### license check virtualization
**Meaning:** Moving a license/activation decision into a protector VM so it cannot be patched simply.
**Usage:** "The license check is virtualized; patching the exit code does nothing downstream."
**Related:** virtualization, protector, obfuscation
**Plain:** The decision about whether a licence is valid is converted to run inside a protection tool's private interpreter, so it can't be changed with one simple edit.
**Simple:** The "are you a member?" question is asked in a secret language, so you can't just cross out the no and write yes.

### devirtualization
**Meaning:** Recovering the original logic from a virtualized handler bytecode, e.g. to readable pseudocode.
**Usage:** "Devirtualization lifted the handlers to IR and the state machine fell out."
**Related:** virtualization, lifting, handler recovery
**Plain:** Recovering the original logic from code that was converted into a private instruction format, turning it back into something readable.
**Simple:** Decoding a diary written in a secret language back into plain sentences, one symbol at a time.

### handler (VM handler)
**Meaning:** One routine in a VMProtect/Themida-style interpreter implementing a single virtual instruction.
**Usage:** "Each handler reads the next index and jumps home to the dispatcher."
**Related:** virtualization, dispatcher, bytecode
**Plain:** One small routine inside a protection tool's private interpreter. Each one carries out a single made-up instruction.
**Simple:** In a kitchen where each order code means one step, one cook only ever does "chop onion" when code 4 comes in.

### bytecode VM
**Meaning:** An interpreter that executes a custom instruction set encoded as data inside the program.
**Usage:** "The bytecode VM's opcode map is the whole secret of this protector."
**Related:** VMProtect, handler, devirtualization
**Plain:** A small interpreter built into a program that reads a made-up instruction set stored as data and carries each instruction out.
**Simple:** A player piano reads holes in a paper roll and plays each note; the roll is the music, the piano is the reader.

### polymorphic code
**Meaning:** Code whose byte pattern changes per sample while its semantics stay the same.
**Usage:** "Polymorphic code defeats byte signatures; the decoder stub is the only constant."
**Related:** metamorphic code, mutation engine, signature
**Plain:** A program whose stored bytes look different in every copy, while what it actually does stays exactly the same.
**Simple:** Two letters say the same thing, but one is written in pencil and one in marker, so they look different.

### metamorphic code
**Meaning:** Code that rewrites its own body completely (not just encoding) between generations.
**Usage:** "Metamorphic code means family detection needs behavior, not bytes."
**Related:** polymorphic code, mutation, detection
**Plain:** A program that rewrites its whole body between copies, not just disguising it. Each new version has different instructions but still does the same job.
**Simple:** A recipe rewritten from scratch each time with new steps and words, yet it always produces the same cake.

### mutation engine
**Meaning:** The component that generates variant encodings/rewrites of a payload.
**Usage:** "The mutation engine only varies register choice and junk instructions."
**Related:** polymorphic code, metamorphic code, obfuscation
**Plain:** The part of a program that produces new disguised or rewritten versions of the code it carries.
**Simple:** A machine that repaints the same toy car a new color each time, so no two look alike.

### entropy (high entropy section)
**Meaning:** A measure of byte randomness; packed/encrypted sections score near the maximum.
**Usage:** "The `.themida` section's entropy is 7.9: definitely not plain code."
**Related:** packer, encryption detection, section analysis
**Plain:** A score for how random a file's bytes look. Parts that are squeezed (compressed) or scrambled (encrypted) score close to the highest possible value.
**Simple:** A page of normal sentences looks orderly; a page of random letters looks like noise and scores high.

### packer stub
**Meaning:** The small loader at the entry of a packed file that decompresses/decrypts the payload in memory.
**Usage:** "Break after the packer stub copies the payload and dump the image."
**Related:** packer, OEP, unpacking, stub
**Plain:** The small loader at the start of a squeezed or scrambled program. When run, it unpacks the real program into memory first.
**Simple:** A gift box with a tiny helper inside the lid that unwraps the real present before you see it.

### unpacking
**Meaning:** Recovering the original code from a packed binary, usually by dumping after the stub runs.
**Usage:** "Unpacking gave us a clean image where the imports rebuilt with Scylla."
**Related:** packer, dump, OEP, IAT rebuild
**Plain:** Getting back a program's original code from a squeezed or scrambled file, usually by saving memory after the built-in loader has finished unpacking it.
**Simple:** You wait for the vacuum-sealed sweater to puff back up, then take a photo of it unrolled.

### OEP (original entry point)
**Meaning:** The entry point of the unpacked program, where its own startup begins.
**Usage:** "Find the OEP where the stub's final jump lands."
**Related:** unpacking, entry point, stub, dump
**Plain:** The spot where the real, unpacked program starts running its own code, after the unpacking loader hands over control.
**Simple:** The movie's first real scene, right after the studio logos and ads finish playing.

### manual unpacking
**Meaning:** Unpacking by hand in a debugger: breakpoint near the end of the stub, dump, fix imports.
**Usage:** "Manual unpacking took an hour; the automated unpacker missed the second layer."
**Related:** unpacking, debugger, dump, IAT rebuild
**Plain:** Unpacking a program by hand inside a debugger (a tool that pauses programs): pause near the end of the loader, save memory, then repair the list of outside functions it uses.
**Simple:** A self-opening package unwraps itself. You pause it just as it finishes, photograph the contents, then rewrite the torn labels yourself.

### double packing
**Meaning:** Packing an already-packed binary a second time, hiding the first stub.
**Usage:** "Double packing meant two dumps before the real code appeared."
**Related:** packer, layered packing, unpacking
**Plain:** Squeezing or scrambling a program that is already packed, so the first unpacking loader is hidden inside a second layer.
**Simple:** A present wrapped, then the whole box wrapped again, so you unwrap twice before finding the gift.

### anti-emulation
**Meaning:** Detecting emulators (CPU features, timing, illegal instructions) and behaving differently.
**Usage:** "Anti-emulation checks for instructions the emulator implements lazily."
**Related:** anti-VM, emulation, CPUID
**Plain:** A program checks whether it is running inside a pretend computer (an emulator), using clues like speed or odd instructions, and behaves differently if so.
**Simple:** A guard notices the practice course has painted-on props, so they hide their real moves and act differently than they would for real.

### deobfuscation
**Meaning:** The process of undoing obfuscation to recover readable code, control flow or data, using techniques such as string decryption, control-flow unflattening, symbolic simplification and emulation of decoder routines.
**Usage:** "Run the deobfuscation script first; it decrypts the strings so the imports make sense."
**Related:** obfuscation, string encryption, MBA obfuscation (mixed boolean-arithmetic), decompilation
**Plain:** Cleaning up code that was deliberately scrambled so people can read and understand it again.
**Simple:** Unscrambling a jigsaw puzzle that someone shuffled on purpose, until the picture is clear again.

### crackme
**Meaning:** A small program written as a reverse-engineering exercise that typically asks for a password, serial or key, which the solver must find or generate by analysing the binary. Crackmes are legally shared for practice and CTF-style learning.
**Usage:** "Start with a few easy crackmes to get comfortable stepping through comparisons in a debugger."
**Related:** keygen, serial key validation, x64dbg, CTF (capture the flag)
**Plain:** A puzzle program built for practice, where the challenge is to study how it works to find the secret password it asks for.
**Simple:** Like a puzzle box made to be opened; the fun is working out its hidden mechanism.

### IAT rebuilding (import reconstruction)
**Meaning:** Restoring the import address table and import directory of a Windows executable dumped from memory after unpacking, by resolving the API addresses it uses back to DLL and function names. Without it the dump will not run and analysis tools show no API names.
**Usage:** "Dump at the OEP, then do IAT rebuilding so the imports resolve again."
**Related:** import address table (IAT), OEP (original entry point), manual unpacking, Memory Dumping (Runtime Unpacking)
**Plain:** After copying a protected program out of memory, its list of borrowed system functions is broken. Rebuilding that list lets it run and be studied normally.
**Simple:** Like restoring a phone's contact names after a backup only kept the bare numbers.

### keygen (key generator)
**Meaning:** A program that produces valid licence or serial keys for software by reimplementing the key-checking algorithm recovered through reverse engineering. Writing them is a common crackme exercise; distributing them for commercial software is typically copyright infringement.
**Usage:** "The crackme asks for a keygen, so you need to invert the checksum rather than patch the jump."
**Related:** crackme, serial key validation, software licensing (license key, product key), binary patching
**Plain:** A small program that creates working activation codes for software, made by figuring out how the software checks its codes.
**Simple:** Like working out the rule behind valid ticket numbers and then printing your own.

### OLLVM (Obfuscator-LLVM)
**Meaning:** An open-source fork of the LLVM compiler that adds obfuscation passes such as control-flow flattening, bogus control flow and instruction substitution. It and its derivatives are widely used to protect mobile apps and native libraries, and frequently seen by reverse engineers.
**Usage:** "The function is a giant switch dispatcher, classic OLLVM control-flow flattening."
**Related:** control-flow flattening, code obfuscation (code protection), LLVM, deobfuscation
**Plain:** A free modified compiler that scrambles programs while building them, so they still work but are much harder for people to understand.
**Simple:** Like a recipe rewritten with steps shuffled and fake steps added, but a hidden numbering still gives the same dish.

### serial key validation (licence key check)
**Meaning:** The routine in software that decides whether a user-entered serial or licence key is valid, by checksum, algorithm or cryptographic signature, often with an online check. Weak offline checks are classic reverse-engineering targets and crackme subjects.
**Usage:** "The serial key validation is a simple checksum, so move to a signed licence verified with a public key."
**Related:** software licensing (license key, product key), keygen, crackme, digital signature
**Plain:** The part of a program that checks whether the activation code you typed is real.
**Simple:** Like a ticket inspector checking a ticket's number pattern or hologram before letting you in.

### string decryption (string deobfuscation)
**Meaning:** Recovering strings that malware or protected software stores encrypted or encoded and only decodes at runtime. Analysts locate the decrypt routine and reimplement, emulate or call it to reveal URLs, keys and messages, often annotating results back into the disassembly.
**Usage:** "Script the string decryption over all call sites so the C2 domains show up as comments in the decompiler."
**Related:** deobfuscation, code obfuscation (code protection), IDAPython, Unicorn engine
**Plain:** Some programs hide their text, such as web addresses, in scrambled form. Analysts find the unscrambling step and use it to reveal the hidden text.
**Simple:** Like finding a coded notebook's key and using it to read every hidden message inside.

### TEB (thread environment block)
**Meaning:** A per-thread Windows data structure, also called TIB, reachable through the FS segment register on 32-bit and GS on 64-bit, holding the stack limits, last error, thread-local storage and a pointer to the PEB. Malware and anti-debug code read it directly.
**Usage:** "The code reads gs:[60h] to get the PEB pointer from the TEB without calling any API."
**Related:** PEB (process environment block), anti-debug, thread-local storage (TLS), WinDbg
**Plain:** A small record Windows keeps for every running thread of a program, with details like its memory limits and a link to information about the whole program.
**Simple:** Like a worker's badge holding their shift details and a link to the company's main file.

### ConfuserEx
**Meaning:** An open-source obfuscator for .NET assemblies that renames symbols, encrypts constants and resources, flattens control flow and adds anti-debug and anti-tamper protections. Original development stopped, but forks and its output are still common in .NET malware and apps.
**Usage:** "The assembly has ConfuserEx markers, so run it through de4dot before opening it in dnSpy."
**Related:** de4dot, dnSpy / ILSpy (.NET decompilers), code obfuscation (code protection), .NET decompilation (IL decompilation)
**Plain:** A free tool that scrambles programs built with Microsoft's .NET so they are hard for others to read or copy.
**Simple:** Like shredding labels and shuffling drawers in a workshop so only the owner knows where tools are.

### de4dot
**Meaning:** An open-source .NET deobfuscator and unpacker that detects many common obfuscators, removes their protections, decrypts strings and restores readable names where possible. Its output is then studied in a .NET decompiler.
**Usage:** "Clean it with de4dot first, otherwise every method in dnSpy is a wall of switch statements."
**Related:** ConfuserEx, dnSpy / ILSpy (.NET decompilers), deobfuscation, .NET decompilation (IL decompilation)
**Plain:** A free tool that undoes much of the scrambling applied to .NET programs, making them readable again for analysis.
**Simple:** Like a tool that unshuffles a deliberately mixed-up deck back into order.

### KUSER_SHARED_DATA
**Meaning:** A read-only page that the Windows kernel maps at a fixed address into every process, exposing data such as system time, tick count, OS version and processor features. Code reads it to get time or version without system calls, including for anti-debug timing checks.
**Usage:** "The sample reads tick counts from KUSER_SHARED_DATA, so hooking GetTickCount will not fool its timing check."
**Related:** TEB (thread environment block), PEB (process environment block), anti-debug, timing check
**Plain:** A small shared area of memory Windows places at the same spot in every program, holding facts like the current time and Windows version.
**Simple:** Like a public clock and notice board in a town square that everyone can glance at without asking anyone.
