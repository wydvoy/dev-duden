# Binary Translation

Terms for converting guest machine code into host-executable code, whether offline, at runtime, or in tiers between.

### static binary translation (static recompilation)
**Meaning:** Offline conversion of an entire guest binary into equivalent host code before it runs. The output is a native executable or library that needs no translator at runtime.
**Usage:** "We chose static binary translation so the shipped build runs at native speed with no translation overhead."
**Related:** dynamic binary translation, static recompilation, binary translator, ahead-of-time translation
**Plain:** An entire program written for one machine is converted into code for another machine before it ever runs. The result runs directly, without a translator running alongside.
**Simple:** An old console game is converted once into a regular computer program. Players just double-click it; no converter runs while they play.

### dynamic binary translation (DBT)
**Meaning:** Runtime translation of guest code blocks as they are first executed, with translated blocks cached for reuse. It adapts to code that is generated or patched at runtime.
**Usage:** "Dynamic binary translation lets us handle self-modifying code that a purely offline pass would miss."
**Related:** static binary translation, code cache, translation block, just-in-time recompilation
**Plain:** Pieces of a program written for one machine are converted for another machine the first time they run, and the results are saved for reuse. It copes with code created or changed while running.
**Simple:** The game runs a new section, which gets converted on the spot and saved. Next time that section runs, the saved version is used.

### static recompilation (recomp)
**Meaning:** A synonymous term for translating a whole binary ahead of time into host machine code or a host binary format. It emphasises the build-time nature of the conversion.
**Usage:** "Static recompilation gives us a clean PC binary we can profile like any native build."
**Related:** static binary translation, ahead-of-time translation, relocatable recompiled binary
**Plain:** Another name for converting a whole program for a different machine ahead of time, before it runs. The name stresses that the work happens while building, not while playing.
**Simple:** Before release, the whole old console game is converted into a computer program. Nothing is converted while you play.

### ahead-of-time translation (AOT translation)
**Meaning:** Converting code into a target representation before it runs, typically during a build or packaging step. A system can combine this with translation at runtime for other code paths.
**Usage:** "We translated the main program ahead of time and left the optional modules for runtime translation."
**Related:** static binary translation, just-in-time recompilation, eager translation
**Plain:** A tool converts a program’s instructions into a form another system can run before the program starts. This can happen when the software is built or packaged.
**Simple:** You convert an older game’s instructions for a new console while building the game. The console receives the already translated code.

### just-in-time recompilation (JIT recompilation)
**Meaning:** Compilation of guest instructions into host code at the moment they are needed during execution. Early executions pay a translation cost that later executions amortise.
**Usage:** "Just-in-time recompilation means the first level load stutters, then everything runs fast."
**Related:** dynamic binary translation, code cache, hot block promotion, tiered translation
**Plain:** Code written for one machine is converted for another right when it is about to run. The first runs are slower because of the conversion; later runs reuse the result.
**Simple:** Entering a level for the first time stutters briefly. Come back later and it runs smoothly, because the conversion is already done.

### instruction lifting (lifting)
**Meaning:** Raising guest machine instructions into a higher-level intermediate representation that preserves their semantics. Lifting is the front half of most translators.
**Usage:** "Instruction lifting to our IR lets the optimiser work without knowing the guest encoding."
**Related:** IR lifter, intermediate representation, binary lifting, decompiler lifting
**Plain:** Raw machine instructions are rewritten into a more general in-between form that keeps their exact meaning. This is the first half of most program converters.
**Simple:** "Add 2 to box A" in a console's code becomes a neutral note anyone can read, before being written for the new computer.

### IR lifter (lifter)
**Meaning:** The component that decodes guest instructions and emits intermediate representation operations for them. Its correctness bounds the correctness of everything downstream.
**Usage:** "The IR lifter mishandles one flag-setting instruction, so every block using it is suspect."
**Related:** instruction lifting, intermediate representation, instruction decoder, semantic translation
**Plain:** The part of a converter that reads each original machine instruction and writes it out in the in-between form. If it gets something wrong, everything after it can be wrong too.
**Simple:** The reader misreads one kind of instruction. Every piece of the converted game that uses that instruction may now behave oddly.

### binary lifting (binary translation to IR)
**Meaning:** The practice of converting binary code into a compiler intermediate representation such as LLVM IR or a register-transfer form. It enables reuse of existing optimisers and backends.
**Usage:** "Binary lifting to LLVM IR lets us reuse the host optimiser instead of writing our own."
**Related:** instruction lifting, IR lifter, intermediate representation, static recompilation
**Plain:** Turning finished machine code into the in-between form used by existing compiler tools (programs that turn code into machine instructions). This lets those tools improve and finish the job.
**Simple:** Old game code is rewritten into a common format, so ready-made tools can speed it up instead of the team writing their own.

### intermediate representation (IR)
**Meaning:** A language-neutral form between guest instructions and host code, exposing explicit semantics for registers, flags, memory and control flow. Good IRs make translation correct by construction.
**Usage:** "Our IR models condition flags explicitly because the host CPU has no direct equivalent."
**Related:** IR lifter, instruction selection, register allocation, translation validation
**Plain:** An in-between form of code, not tied to the original or new machine, that spells out exactly what happens to stored values, checks, memory and jumps.
**Simple:** Instead of a console's shorthand, each step is written plainly: put 5 here, compare these two, jump there if equal.

### ISA-to-ISA translation (cross-architecture translation)
**Meaning:** Translation from one instruction set architecture directly to another, instruction set to instruction set. Register widths, flags, endianness and calling conventions all change at once.
**Usage:** "ISA-to-ISA translation is the whole job: the guest ISA and the host ISA share almost nothing."
**Related:** binary translator, instruction mapping, architecture shim, guest-to-host mapping
**Plain:** Converting code from one kind of processor's instruction set straight to another's. Storage sizes, result checks, byte order and how functions pass values all change together.
**Simple:** A game made for an old console's chip must run on a phone's chip. Almost every instruction has to be rewritten differently.

### binary translator (translator)
**Meaning:** A program or runtime component that converts guest binary code into host-executable code. It may work offline, at runtime, or in a hybrid of both.
**Usage:** "The binary translator handles the common integer instructions natively and traps the rest."
**Related:** static binary translation, dynamic binary translation, IR lifter, code cache
**Plain:** A program or part of a program that converts code built for one machine into code another machine can run. It can work ahead of time, while running, or both.
**Simple:** A tool takes a game built for an old console and turns it into something a laptop can run.

### translation block (TB, translated block)
**Meaning:** A unit of guest code, usually a basic block or a traced region, translated as one piece of host code. Blocks are the unit of caching, chaining and invalidation.
**Usage:** "Each translation block ends at a branch so we can chain directly to the next block."
**Related:** basic block, code cache, block chaining, trace-based translation
**Plain:** A small piece of original code, often a run of steps with no jumps, converted as one piece for the new machine. These pieces are saved, linked and thrown away as units.
**Simple:** The converter handles the game a few lines at a time, stopping at each jump, and saves each converted chunk separately.

### basic block translation (block translation)
**Meaning:** Translation of a straight-line sequence of guest instructions with single entry and single exit. It is the simplest correctness anchor for any translator.
**Usage:** "Basic block translation keeps the control flow trivial while we validate the instruction semantics."
**Related:** translation block, basic block, instruction lifting, block chaining
**Plain:** Converting a short run of instructions that is always entered at the start and left at the end. It is the simplest reliable starting point for checking a converter.
**Simple:** The converter handles just one straight run of steps with no jumps, checking that each step works before tackling jumps.

### basic block (BB)
**Meaning:** A maximal straight-line instruction sequence with one entry point and no internal branches. Translators split guest code into basic blocks before reassembling it.
**Usage:** "We split the function into basic blocks at every jump target and fall-through."
**Related:** basic block translation, translation block, control-flow graph
**Plain:** The longest run of instructions with one way in and no jumps inside. Converters chop code into these runs before putting it back together.
**Simple:** Steps: add, multiply, store, then jump. Those four steps form one piece; the next piece starts wherever a jump can land.

### control-flow graph recovery (CFG recovery)
**Meaning:** Reconstruction of a function's basic blocks and edges from raw guest code. Ambiguous indirect branches are the hard part of recovery.
**Usage:** "CFG recovery stalls on that computed jump until we find the table it indexes."
**Related:** basic block, function boundary recovery, indirect branch resolution, decompilation
**Plain:** Rebuilding a map of a function's straight runs of steps and the jumps between them, from raw machine code. Jumps whose target is calculated while running are the hard part.
**Simple:** Like drawing a road map from tire tracks: straight roads are easy, but a sign saying "go to the number in your pocket" is not.

### code cache (translation cache)
**Meaning:** Storage for translated host code blocks, keyed by guest address, so hot code is translated once. It must be invalidated when guest code changes underneath it.
**Usage:** "The code cache fills during the first minute, then hit rate climbs above ninety percent."
**Related:** translation block, cache invalidation, dynamic binary translation, lookup cache
**Plain:** A store of already converted code pieces, looked up by their original location, so busy code is converted only once. It must be cleared when the original code changes.
**Simple:** A level's code is converted the first time it runs and kept. Each later visit reuses the stored version instead of converting again.

### translation cache (translated code cache)
**Meaning:** A cache indexed by guest program counter that maps to host code entry points. Lookup caches trade a hash or table probe on every block entry for simplicity.
**Usage:** "The translation cache lookup is clear once we enable direct block chaining on hot edges."
**Related:** code cache, direct block chaining, lookup block, block chaining
**Plain:** A lookup that maps a location in the original program to the start of its converted code. Checking it on every piece run is simple but costs a little each time.
**Simple:** Each time the game reaches a new spot, it checks a list: original spot 100, converted code over here. Then it jumps there.

### cache invalidation (translated block invalidation)
**Meaning:** Discarding cached translations whose guest source bytes have changed, typically because of self-modifying code. Failing to invalidate runs stale host code.
**Usage:** "Cache invalidation on that code patch is why the self-modifying routine works at all."
**Related:** code cache, self-modifying code, translation block, write-watch protection
**Plain:** Throwing away saved converted code whose original bytes have changed, usually because the program rewrote itself. Without this, old outdated code keeps running.
**Simple:** The game patches its own code mid-level. The saved converted copy is thrown out, so the new version runs instead of the old.

### block chaining (block linkage)
**Meaning:** Directly patching the end of one translated block to jump to the next translated block, avoiding a return to the dispatcher. It removes per-block dispatch overhead.
**Usage:** "Block chaining turned our dispatcher-bound loop into near-native straight-line code."
**Related:** direct block chaining, translation block, dispatcher, code cache
**Plain:** The end of one converted piece is changed to jump straight to the next converted piece, skipping the central lookup loop. This removes a lookup between pieces.
**Simple:** Instead of returning to the front desk after each room, a door is added straight into the next room.

### direct block chaining (direct chaining)
**Meaning:** Block chaining where the host branch target is patched in place once the successor block exists. It is faster but harder to undo on invalidation.
**Usage:** "Direct block chaining needs a patch list so invalidation can safely unhook every edge."
**Related:** block chaining, cache invalidation, patch list, translation block
**Plain:** A form of linking converted pieces where the jump target is written directly into the code once the next piece exists. It is faster but harder to undo when pieces are thrown away.
**Simple:** Room A's door is bricked straight into room B. Quick to walk through, but if room B is torn down, someone must remove that door.

### dispatcher (dispatch loop)
**Meaning:** The runtime loop that looks up the translation for the current guest address and transfers control to it. Simple translators dispatch on every block.
**Usage:** "The dispatcher costs us a hash lookup per block until chaining is enabled."
**Related:** translation cache, block chaining, interpreter loop, dynamic binary translation
**Plain:** The running loop that finds the converted code for the current location in the original program and jumps to it. Simple converters go through it after every piece.
**Simple:** Like a front desk: after each room, you return and ask where to go next, and the desk sends you to the right room.

### indirect branch resolution (computed jump resolution)
**Meaning:** Determining the actual target of a guest indirect branch, jump table, or return so translation can continue. Unresolved targets force a dispatch or a runtime check.
**Usage:** "Indirect branch resolution is blocked on that function pointer stored in the save data."
**Related:** control-flow graph recovery, jump table recovery, return address prediction, thunk
**Plain:** Working out where a jump goes when its destination is calculated or looked up while the program runs. Unknown destinations need a lookup or a check while running.
**Simple:** A note says "go to the room number written on the card". Until someone reads the card, nobody knows which room comes next.

### jump table recovery (switch table recovery)
**Meaning:** Identifying tables of addresses or offsets used by guest switch and computed-branch instructions. Recovered tables restore accurate control flow.
**Usage:** "Jump table recovery cleaned up half the false fall-through blocks in this translation."
**Related:** indirect branch resolution, control-flow graph recovery, basic block
**Plain:** Finding the lists of addresses that the original program uses to pick where to jump, such as for a menu of choices. Recovering them restores the program's true flow.
**Simple:** A game picks walk, run or jump from a hidden list of locations. Finding that list shows where each choice really goes.

### return address handling (return translation)
**Meaning:** Mapping guest return addresses to host return addresses, often through a shadow stack or a mapping table. It must survive callbacks and nested translation.
**Usage:** "Return address handling breaks when guest code pushes a fake return address for a tail call."
**Related:** thunk, shadow stack, block chaining, callback thunk
**Plain:** Matching where the original program expects to return after a function with where the converted code returns. It must keep working through calls back and forth and nested conversions.
**Simple:** A function finishes and says "go back to step 40". The converter must know which converted spot step 40 became.

### shadow stack (guest return stack)
**Meaning:** A runtime stack mirroring the guest call stack, used to resolve returns to the right translated blocks. It decouples guest returns from host call/return pairs.
**Usage:** "The shadow stack lets translated code return correctly even when blocks are chained directly."
**Related:** return address handling, thunk, trampoline, context state
**Plain:** A separate list, kept while running, that copies the original program's record of who called whom, so returns go to the right converted code.
**Simple:** Each time the game calls a helper, a sticky note records where to come back. Finishing the helper, it reads the top note.

### thunk (thunk function)
**Meaning:** A small piece of generated code that bridges mismatched calling conventions, addresses, or execution modes. Thunks adjust registers, stack, or machine state and jump onward.
**Usage:** "A thunk translates the guest calling convention into the host one at every boundary."
**Related:** trampoline, callback thunk, calling convention shim, foreign function thunk
**Plain:** A small piece of generated code that bridges two pieces of code which expect things differently. It adjusts values or memory and then passes control on.
**Simple:** Like a travel plug adapter: one side expects round pins, the other flat. The adapter reshapes the connection and passes power on.

### trampoline (trampoline stub)
**Meaning:** Generated code that redirects execution from one address or mode to another, often via a register or memory cell. Trampolines also implement lazy binding and cross-mode entry.
**Usage:** "The trampoline saves guest registers, switches mode, and jumps to the host entry point."
**Related:** thunk, entry trampoline, exit trampoline, lazy binding trampoline
**Plain:** Generated code that redirects running from one location or mode to another. It is also used to link things up only when first needed, and to enter a different mode.
**Simple:** Calling the old address lands on a tiny springboard that instantly sends the program to the right place in the converted code.

### trampoline generation (stub generation)
**Meaning:** Automatic creation of trampoline code for calls, callbacks, entries and exits that cannot be made directly. Generated stubs are patched as targets become known.
**Usage:** "Trampoline generation runs at load time once every imported entry point is resolved."
**Related:** trampoline, thunk, lazy binding, patch list
**Plain:** Automatically making redirecting code for calls and entry and exit points that cannot be linked directly. These pieces are updated as their real targets become known.
**Simple:** When the game starts, the tool writes a small signpost for each outside feature. Once a feature's location is known, its signpost points there.

### entry trampoline (entry stub)
**Meaning:** Trampoline code placed at a guest entry point that transfers control into translated or host code. It is the front door between the two worlds.
**Usage:** "The entry trampoline at the guest start address initialises the translation runtime."
**Related:** exit trampoline, thunk, hand-off point, context switch trampoline
**Plain:** Redirecting code placed where the original program starts or is called into, passing control to the converted or new machine's code. It is the front door between the two.
**Simple:** The old game begins at its usual starting point, but a small doorway there sends it into the converted version instead.

### exit trampoline (exit stub)
**Meaning:** Trampoline code that leaves translated code cleanly, restoring guest state before returning to the dispatcher or interpreter. It is the mirror of the entry trampoline.
**Usage:** "The exit trampoline materialises guest flags before we fall back to the interpreter."
**Related:** entry trampoline, deoptimization, fallback interpreter, context state
**Plain:** Redirecting code that leaves converted code cleanly, restoring the original machine's saved values before handing back to the lookup loop or step-by-step runner. It mirrors the entry one.
**Simple:** Before leaving the converted section, every value is tidied back where the old game expects it, so the slow runner can carry on.

### callback thunk (callback bridge)
**Meaning:** A thunk that lets host code call back into guest code while preserving the guest execution context. Callbacks are where mode-switching bugs usually hide.
**Usage:** "The callback thunk rebuilds the guest stack frame so the original code sees a coherent world."
**Related:** thunk, foreign function thunk, shadow stack, context switch trampoline
**Plain:** A bridge that lets new-machine code call back into the original program's code while keeping that program's own saved values intact. Bugs often hide at these crossings.
**Simple:** The new system asks the old game, "what happens on button press?" The bridge sets up the game's world so it answers correctly.

### foreign function thunk (FFI thunk)
**Meaning:** Generated bridging code for calling between translated code and native host libraries. It marshals arguments, registers and stack layout across the boundary.
**Usage:** "Foreign function thunks generated the wrong float register for every second argument."
**Related:** thunk, calling convention shim, ABI translation, callback thunk
**Plain:** Generated bridging code for calling between converted code and ready-made libraries on the new machine. It rearranges values and memory so each side reads them correctly.
**Simple:** The converted game asks the computer's sound library to play a song. The bridge repacks the request into the shape the library expects.

### calling convention shim (convention adapter)
**Meaning:** Code that rearranges arguments, return values and stack discipline between guest and host conventions. Shims sit at every translation boundary.
**Usage:** "The calling convention shim moves the fifth argument from a register to the stack."
**Related:** thunk, ABI differences, register mapping, foreign function thunk
**Plain:** Code that rearranges how values are passed in and returned between the original and the new machine's rules. These adapters sit wherever the two sides meet.
**Simple:** The old game hands over five items in its hands; the new machine wants the fifth one on a shelf. The adapter moves it.

### register mapping (register translation)
**Meaning:** Assignment of guest registers to host registers, stack slots, or memory throughout translated code. Good mapping is most of the performance in a translator.
**Usage:** "Register mapping keeps the guest frame pointer in a callee-saved host register across calls."
**Related:** instruction selection, context state, guest-to-host mapping, register allocation
**Plain:** Deciding where each of the original processor's small fast storage slots lives in converted code: in a fast slot on the new machine, or in slower memory. Good choices matter most for speed.
**Simple:** The old game uses eight quick pockets. The converter decides which go in the new machine's quick pockets and which go in a backpack.

### context state (guest CPU state)
**Meaning:** The complete register, flag and program-counter state of the guest machine as the runtime sees it. Context state must be materialised whenever execution leaves translated code.
**Usage:** "We materialise context state on every trap so the debugger sees accurate guest registers."
**Related:** register mapping, exit trampoline, deoptimization, guest-to-host mapping
**Plain:** The full set of the original machine's processor values, check results and current position, as the converter sees them. This must be written out fully whenever running leaves converted code.
**Simple:** Before pausing the converted game, every value and the current step are written on a card, so anyone inspecting it sees the true state.

### guest-to-host mapping (host mapping)
**Meaning:** The correspondence between guest addresses, registers and semantics and their host equivalents. Mapping decisions drive both correctness and speed.
**Usage:** "Guest-to-host mapping is one-to-one for memory but many-to-one for condition flags."
**Related:** register mapping, address mapping, host-to-guest mapping, instruction selection
**Plain:** How the original machine's memory locations, storage slots and behaviours correspond to the new machine's. These choices affect both correctness and speed.
**Simple:** Each memory spot in the old console matches one in the new machine, but several old result flags share a single new one.

### address mapping (memory mapping guest to host)
**Meaning:** Translation of guest virtual addresses, sections and segments onto host memory regions. It includes relocation, rebasing and region permissions.
**Usage:** "Address mapping puts the guest data segment at a fixed host base so pointers stay stable."
**Related:** guest-to-host mapping, relocatable recompiled binary, memory remapping, section mapping
**Plain:** Placing the original program's memory locations and sections onto memory areas of the new machine, including shifting them and setting what each area allows.
**Simple:** The old game's data always lived at house number 1000. On the new machine it is placed at a fixed new street, so links still work.

### memory remapping (address space remapping)
**Meaning:** Rebasing guest memory onto a host-chosen base address while preserving relative layout. Remapping is essential when the host loader will not honour guest addresses.
**Usage:** "Memory remapping shifts every guest pointer by the load bias in the recompiled binary."
**Related:** address mapping, relocatable recompiled binary, load bias, section mapping
**Plain:** Moving the original program's memory to a starting point the new machine chooses, while keeping everything in the same relative positions.
**Simple:** A whole street of houses is moved across town. Each house keeps its neighbours, so "three doors down" still works.

### relocatable recompiled binary (relocatable output)
**Meaning:** Translated output that still embeds placeholders for addresses to be fixed up at load time. Relocation lets one translation run at any host load address.
**Usage:** "A relocatable recompiled binary cannot use absolute guest addresses for host pointers."
**Related:** static recompilation, memory remapping, load bias, position-independent code
**Plain:** Converted output that still has blanks for addresses, filled in when it is loaded. This lets one converted program run wherever the new machine places it.
**Simple:** The converted game is shipped with blank spots for locations. When it loads, those blanks are filled with wherever it landed.

### position-independent translated code (PIC translation)
**Meaning:** Translated code that accesses its data and helpers through a base register rather than absolute addresses. It survives being loaded almost anywhere.
**Usage:** "Position-independent translated code pays one extra dereference per helper call."
**Related:** relocatable recompiled binary, address mapping, load bias
**Plain:** Converted code that finds its data and helpers relative to a starting point kept in a processor slot, rather than at fixed addresses. It works almost wherever it is loaded.
**Simple:** Directions say "two doors from where you stand" instead of a street address, so they work no matter where you start.

### load bias (rebase offset)
**Meaning:** The constant added to guest-relative addresses to obtain host addresses after remapping. Every translated pointer computation must use it consistently.
**Usage:** "The load bias is applied in the address-mapping layer, never scattered through generated code."
**Related:** memory remapping, address mapping, relocatable recompiled binary
**Plain:** The fixed amount added to the original program's addresses to get the new machine's addresses after its memory is moved. Every converted address calculation must use it the same way.
**Simple:** Every house moved 500 numbers up the street. To find old house 20, always go to 520, never anywhere else.

### instruction selection (code selection)
**Meaning:** Choosing host instructions that implement each IR operation efficiently. Selection quality decides whether translated code approaches native speed.
**Usage:** "Instruction selection picks a single host compare-and-set where the lifter emitted five operations."
**Related:** IR lifter, register mapping, peephole translation, superscalar translation
**Plain:** Picking which new-machine instructions carry out each in-between step efficiently. Good picks decide whether converted code runs nearly as fast as code made for the machine.
**Simple:** The converter's notes say five small steps; the new chip can do the same thing in one instruction, so it picks that one.

### instruction scheduling host side (host scheduling)
**Meaning:** Reordering host instructions within a block to hide latency and fill delay slots or issue slots. It must not disturb guest-visible semantics.
**Usage:** "Host scheduling helps the simple pipeline but the wide host machine barely notices."
**Related:** instruction selection, delay slot filling, superscalar translation, VLIW translation
**Plain:** Rearranging the new machine's instructions within a piece of code so slow steps overlap with others. The visible result must stay exactly as the original program expects.
**Simple:** While waiting for the oven to heat, you chop the vegetables. Dinner is the same, just ready sooner.

### delay slot filling (branch delay slot handling)
**Meaning:** Placing useful instructions into guest branch delay slots, or neutralising them when the host has no delay slots. Mishandling is a classic translation bug.
**Usage:** "Delay slot filling in the lifter was copying the wrong instruction into the slot."
**Related:** instruction scheduling host side, branch translation, ISA-to-ISA translation
**Plain:** Some older processors run one extra instruction right after a jump, called a delay slot. The converter must put a useful step there, or handle it correctly when the new machine lacks it.
**Simple:** The old chip always does one more step after deciding to jump. If the converter forgets that step, the converted game goes subtly wrong.

### branch translation (control transfer translation)
**Meaning:** Converting guest branches, calls and returns into host control transfers with equivalent semantics. It covers delay slots, link registers and flag side effects.
**Usage:** "Branch translation must set the link register before the call, exactly as the guest would."
**Related:** delay slot filling, return address handling, block chaining, shadow stack
**Plain:** Converting the original program's jumps, calls and returns into the new machine's equivalents with the same effects, including saving where to return and any side effects on result checks.
**Simple:** Before calling a helper, the old game writes "come back here" in a special spot. The converted call must write it there too.

### privileged instruction trapping (trap translation)
**Meaning:** Intercepting guest instructions that only a supervisor may execute and emulating or rejecting them in the runtime. User-mode translators trap and emulate what they can.
**Usage:** "Privileged instruction trapping fires on the cache-control instruction in the boot path."
**Related:** system call trapping, exception translation, faithful emulation, emulation mode
**Plain:** Catching instructions that only the operating system's protected part may run, then imitating or refusing them. Converters for ordinary programs imitate what they can.
**Simple:** The game tries a staff-only action. The converter stops it at the door and either does a safe imitation or refuses.

### exception translation (fault translation)
**Meaning:** Converting guest exceptions and host faults into each other's model with matching priority and state. Precise faults are the hardest part of faithful translation.
**Usage:** "Exception translation must stop the host block at the exact guest instruction that faulted."
**Related:** precise exception, trap translation, signal translation, context state
**Plain:** Turning errors on the original machine and crashes on the new machine into each other's terms, keeping the same priority and saved values. Stopping at exactly the right instruction is the hardest part.
**Simple:** The old game divides by zero on step 12. The converted code must stop at step 12, not three steps later.

### precise exception (precise translation fault)
**Meaning:** An exception model where all earlier instructions have completed and later ones have not begun when the fault is reported. Precise exceptions make translated code debuggable.
**Usage:** "Precise exceptions mean we roll guest state back to the faulting instruction before trapping."
**Related:** exception translation, context state, exit trampoline, deterministic translation
**Plain:** A way of reporting errors where every earlier instruction has finished and no later one has started. This makes converted code possible to inspect and debug.
**Simple:** When a mistake is reported on step 7, steps 1 to 6 are done and step 8 never began.

### signal translation (host signal mapping)
**Meaning:** Mapping host signals such as segmentation faults onto guest faults, and guest signals onto host equivalents. The mapping must preserve the faulting guest address.
**Usage:** "Signal translation recovers the guest address from the host fault and re-raises the right guest fault."
**Related:** exception translation, system call trapping, crash parity
**Plain:** Matching the new operating system's error alerts, such as a bad memory access, to the original program's errors, and the reverse, keeping the exact original address involved.
**Simple:** The new computer shouts "bad memory access". The converter works out which old-game location caused it and raises the old game's matching error.

### system call trapping (syscall interception in translation)
**Meaning:** Catching guest system calls from translated code and reissuing them, adapted, on the host. Arguments, buffers and error codes all need translation.
**Usage:** "System call trapping is where the guest file API becomes host file calls."
**Related:** syscall translation, OS API shim, exception translation
**Plain:** Catching the original program's requests to the operating system from converted code and passing them, adjusted, to the new operating system. Values, buffers and error codes all need converting.
**Simple:** The old game asks its console to save a file. The converter rewrites the request so the computer's system saves it instead.

### self-modifying code handling (SMC handling)
**Meaning:** Detection and recompilation of guest code that rewrites itself at runtime. Techniques range from write-watching pages to verifiable checksums.
**Usage:** "Self-modifying code handling invalidates the block before the guest jumps back into it."
**Related:** cache invalidation, code cache, write-watch protection, dynamic binary translation
**Plain:** Spotting when the original program rewrites its own code while running, and converting the new version. Methods range from watching memory for writes to checking fingerprints.
**Simple:** The game edits one of its own instructions mid-level. The converter notices and re-converts that piece before it runs again.

### write-watch protection (page write watch)
**Meaning:** Protecting translated code pages so guest writes fault and trigger invalidation. It is the reliable, if slow, way to catch self-modifying code.
**Usage:** "Write-watch protection costs a fault per patched instruction but keeps semantics simple."
**Related:** self-modifying code handling, cache invalidation, code cache
**Plain:** Marking memory pages that hold converted code so any write by the original program raises an alert and throws away the stale code. Reliable but slow.
**Simple:** Pages with converted code are made read-only. When the game writes there, an alarm goes off and the old conversion is discarded.

### trace-based translation (trace translation)
**Meaning:** Translation of the actual dynamic path taken through several basic blocks as a single host block. Traces capture hot loops that block translation fragments.
**Usage:** "Trace-based translation cut our block exits by half on the physics loop."
**Related:** translation block, region-based translation, hot block promotion, block chaining
**Plain:** Converting the actual path a program took through several short runs of code as one longer piece. This captures busy loops that piece-by-piece converting would chop up.
**Simple:** Instead of converting each step of the jump-run-land loop separately, the converter records the path players take and converts it as one.

### region-based translation (region translation)
**Meaning:** Translation of a whole region of guest code, such as a loop nest, as one optimisable unit. Larger regions optimise better but invalidate more coarsely.
**Usage:** "Region-based translation spans the whole update loop, so the optimiser sees the full iteration."
**Related:** trace-based translation, translation block, code cache
**Plain:** Converting a whole area of the original code, such as a loop with its inner loops, as one unit that can be improved together. Bigger areas speed up better but must be thrown away in bigger chunks.
**Simple:** The converter takes the whole game update loop at once, so it can tidy the entire round, not just bits.

### hot block promotion (hot path promotion)
**Meaning:** Compiling frequently executed blocks at a higher optimisation tier after counting their executions. Promotion trades startup time for steady-state speed.
**Usage:** "Hot block promotion kicks in after a block runs a thousand times in one frame."
**Related:** tiered translation, profile-guided translation, just-in-time recompilation, code cache
**Plain:** Counting how often each piece of code runs, then converting the busiest pieces again with more effort. Startup gets slower in exchange for faster steady running.
**Simple:** A piece of code runs over and over. Once the count is high enough, the converter rebuilds it carefully to run faster.

### tiered translation (multi-tier recompilation)
**Meaning:** A strategy that interprets first, translates cheaply next, and optimises hot code last. Tiers bound worst-case translation cost while keeping hot paths fast.
**Usage:** "Tiered translation keeps menus instant and still gets the gameplay loop fully native."
**Related:** hot block promotion, fallback interpreter, profile-guided translation
**Plain:** A strategy that first runs code step by step, then converts it quickly, and finally converts busy code with full effort. This keeps conversion costs limited while busy parts run fast.
**Simple:** Menus run right away step by step, while the main game loop, used constantly, gets fully tuned to run fast.

### profile-guided translation (profile-directed recompilation)
**Meaning:** Translation guided by an execution profile collected from earlier runs, prioritising hot code for optimisation. Profiles make offline translation behave like a good JIT.
**Usage:** "Profile-guided translation optimises the renderer loop we recorded during gameplay."
**Related:** hot block promotion, tiered translation, ahead-of-time translation
**Plain:** Conversion guided by a record of which code ran most in earlier runs, so that code gets the most improvement. This lets ahead-of-time conversion behave like a well-tuned live converter.
**Simple:** The team plays the game once while recording which parts run most, then converts those parts with extra care.

### peephole translation (peephole optimisation in translation)
**Meaning:** Local rewriting of short host-instruction windows emitted by the lifter, such as folding patterns the selector missed. It is cheap and safe because it stays local.
**Usage:** "Peephole translation removes the redundant guest-flag reload after every compare."
**Related:** instruction selection, dead instruction elimination, constant folding in translation
**Plain:** Rewriting a few instructions at a time in the converter's output, such as merging steps that could be simpler. It is cheap and safe because it only looks at a tiny window.
**Simple:** The converted code says "load score, load score again". A quick pass notices the repeat and removes the second load.

### dead instruction elimination in translation (dead code elimination guest side)
**Meaning:** Removing translated instructions whose results are never observable in guest state. Care is needed with flags, which are often live across blocks.
**Usage:** "Dead instruction elimination in translation must keep flag-setting ops until proved dead."
**Related:** peephole translation, constant folding in translation, instruction selection
**Plain:** Removing converted instructions whose results the original program can never see. Care is needed with result flags, which later code may still read.
**Simple:** The game calculates a number nobody ever uses. The converter drops that step, but keeps any flag a later step still checks.

### constant folding in translation (constant propagation guest side)
**Meaning:** Evaluating guest computations on known constants during translation instead of emitting host code for them. It also resolves many address computations at build time.
**Usage:** "Constant folding in translation resolved the table base before the first block even ran."
**Related:** dead instruction elimination in translation, peephole translation, instruction lifting
**Plain:** Working out calculations on fixed, known values during conversion instead of writing code to do them while running. This also settles many address calculations ahead of time.
**Simple:** The code says "start at 1000 plus 24". The converter writes 1024 directly, so the game never has to add it.

### vector instruction translation (SIMD translation)
**Meaning:** Mapping guest vector and multimedia instructions onto host vector units, including lane width and saturation differences. Width mismatches need widening or widening-free fallbacks.
**Usage:** "Vector instruction translation widens the 64-bit guest lanes to the host 128-bit registers."
**Related:** instruction selection, superscalar translation, faithful emulation, register mapping
**Plain:** Matching the original machine's instructions that work on several values at once to the new machine's equivalents, handling differences in size and how they cap results.
**Simple:** The old chip updates four colours in one go. The new chip can do eight, so the converter widens the step to fit.

### superscalar translation (host issue translation)
**Meaning:** Emitting host instructions organised for multiple-issue execution from guest code written for a narrower machine. The translator does the scheduling the guest compiler never needed.
**Usage:** "Superscalar translation packs two guest operations per host bundle on this wide core."
**Related:** vector instruction translation, instruction scheduling host side, VLIW translation
**Plain:** Arranging converted instructions so a new processor that can run several at once gets steps it can do together, even though the original code was made for a simpler processor.
**Simple:** The old chip did one chore at a time. The converter pairs chores that don't depend on each other so the new chip does two together.

### VLIW translation (very-long-instruction-word translation)
**Meaning:** Translating guest code into explicit host instruction bundles for VLIW machines. Bundle formation must respect guest dependencies exactly.
**Usage:** "VLIW translation stalls when a guest load's result feeds the next bundle slot."
**Related:** superscalar translation, instruction scheduling host side, instruction selection
**Plain:** Converting the original code into explicit bundles of instructions for processors that run a bundle's parts together. Each bundle must respect which steps depend on others.
**Simple:** Steps are packed into trays that run together. A step needing another's answer must go in a later tray, or it gets the wrong value.

### cycle-approximate translation (timing translation)
**Meaning:** Translated code annotated or padded so its timing roughly matches guest timing. It supports demos and timing-sensitive code that assumes a clock rate.
**Usage:** "Cycle-approximate translation is why the raster effects still sync on the recompiled build."
**Related:** deterministic translation, faithful emulation, timing model mapping
**Plain:** Converted code adjusted or padded so its speed roughly matches the original machine's. This supports code that assumes the original machine's clock speed.
**Simple:** An old effect changes screen colours at exact moments. The converted game waits just enough so the stripes still line up.

### deterministic translation (deterministic recompilation)
**Meaning:** Translation whose host code and runtime behaviour are reproducible run to run, with no address or timing randomness. It is a prerequisite for replay-based testing.
**Usage:** "Deterministic translation gives identical frame hashes across two runs of the same replay."
**Related:** cycle-approximate translation, translation validation, golden-output tests
**Plain:** Conversion whose output and running behaviour are the same every time, with no random addresses or timing. It is needed for testing by replaying recorded play.
**Simple:** Replay the same recorded game twice, and every frame comes out exactly the same both times.

### translation validation (translated code verification)
**Meaning:** Checking that translated host code preserves guest semantics, by proof, testing, or differential execution. Validation catches lifter bugs before they ship.
**Usage:** "Translation validation runs the block against the interpreter on random inputs."
**Related:** deterministic translation, behavioural equivalence testing, IR lifter
**Plain:** Checking that converted code does exactly what the original did, by proof, tests, or running both and comparing. It catches converter mistakes before release.
**Simple:** The same random numbers are fed to the converted piece and to the slow step-by-step runner. Their answers must match.

### fallback interpreter (interpretive fallback)
**Meaning:** A plain guest interpreter kept alongside the translator for untranslatable or cold code. Fallback guarantees progress on odd instructions.
**Usage:** "The fallback interpreter handles the one coprocessor instruction the translator refuses."
**Related:** tiered translation, mixed-mode execution, exit trampoline, instruction interpreter
**Plain:** A simple step-by-step runner kept next to the converter for code it cannot or need not convert. It ensures the program can always move forward on unusual instructions.
**Simple:** The converter doesn't understand one rare instruction. The game hands that step to the slow runner, then continues normally.

### mixed-mode execution (hybrid execution)
**Meaning:** Running some code translated, some interpreted, and some native, with smooth hand-offs between modes. Most practical translators are mixed-mode somewhere.
**Usage:** "Mixed-mode execution interprets the boot code and translates the game loop once it is hot."
**Related:** fallback interpreter, tiered translation, entry trampoline, exit trampoline
**Plain:** Running some code converted, some step by step, and some made directly for the new machine, with smooth handovers between them. Most practical converters mix modes somewhere.
**Simple:** Startup runs slowly step by step; once the main game loop gets busy, it switches to converted code without a hiccup.

### user-mode emulation (user-level translation)
**Meaning:** Translation of application code only, with system calls handed to the host operating system. It is faster and simpler than emulating a whole machine.
**Usage:** "User-mode emulation stops at the system call boundary and lets the host kernel do the rest."
**Related:** full-system emulation, syscall emulation mode, system call trapping
**Plain:** Converting only the application's own code and handing its requests to the operating system to the new machine's operating system. It is faster and simpler than imitating a whole machine.
**Simple:** The converted game asks to open a file, and the laptop's own system does it, instead of a pretend console doing it.

### full-system emulation (whole-system translation)
**Meaning:** Translation or emulation of the entire guest machine including devices and kernel. It is required to run bare-metal code with no guest OS calls to reuse.
**Usage:** "Full-system emulation must model the guest interrupt controller, not just the CPU."
**Related:** user-mode emulation, device emulation, faithful emulation, instruction interpreter
**Plain:** Imitating the entire original machine, including its devices and operating system core. Needed to run programs that talk straight to the hardware with no operating system to borrow.
**Simple:** To run an old cartridge, the emulator pretends to be the whole console: the controller ports, the screen chip and the timers.

### instruction interpreter (interpreter core)
**Meaning:** A decoder-executor that runs guest instructions one by one without translating them into host code. It is slow but simple and maximally faithful.
**Usage:** "The instruction interpreter is our oracle: translators must match it instruction for instruction."
**Related:** fallback interpreter, full-system emulation, translation validation
**Plain:** A reader-and-doer that runs the original machine's instructions one at a time without converting them. It is slow but simple and as faithful as possible.
**Simple:** Like reading a recipe aloud and doing each step yourself as you go, rather than rewriting the recipe first.

### emulation versus recompilation tradeoff (accuracy versus speed tradeoff)
**Meaning:** The standing choice between interpreting guest code faithfully and slowly, or translating it for speed with more risk. Ports pick a point on this spectrum per subsystem.
**Usage:** "The emulation versus recompilation tradeoff lands differently for audio than for the CPU core."
**Related:** faithful emulation, static binary translation, dynamic binary translation, accuracy budget
**Plain:** The ongoing choice between imitating the original code slowly but faithfully, or converting it for speed with more risk. A port can choose differently for each part.
**Simple:** A team imitates the sound chip exactly, so music sounds right, but converts the main game code so it runs fast.

### faithful emulation (cycle-faithful emulation)
**Meaning:** Execution that reproduces guest behaviour, including quirks and timing, as closely as possible. Faithfulness is bought with speed and complexity.
**Usage:** "Faithful emulation of the sound hardware matters more than raw CPU speed for this port."
**Related:** emulation versus recompilation tradeoff, cycle-approximate translation, crash parity
**Plain:** Running the original program so its behaviour, including odd quirks and timing, matches the original machine as closely as possible. This costs speed and effort.
**Simple:** The old console's music has a slight crackle players love. Faithful imitation keeps the crackle, even though it runs slower.

### dynarec (dynamic recompiler)
**Meaning:** The emulation-community name for a just-in-time translator that converts blocks of guest machine code into host machine code at runtime and caches them, making emulators much faster than pure interpretation.
**Usage:** "The interpreter core is accurate but slow; enable the dynarec for full speed."
**Related:** just-in-time compiler (JIT), binary translation, interpreter (bytecode), emulator
**Plain:** A part of an emulator that translates the old machine's instructions into the current computer's instructions on the fly, and remembers them for reuse.
**Simple:** Translating a book chapter once and keeping the translation, instead of re-translating each sentence every time you read it.

### HLE (high-level emulation)
**Meaning:** An emulation approach that reimplements the behavior of a system's operating system, firmware or library calls directly in host code instead of emulating the underlying hardware that ran them. Faster but less accurate than low-level emulation.
**Usage:** "Audio uses HLE, so games that poke the DSP directly sound wrong."
**Related:** LLE (low-level emulation), emulator, compatibility layer, dynarec
**Plain:** Imitating what an old system's built-in software does, rather than imitating its chips in detail. It is faster but less exact.
**Simple:** Acting out a play from its script, rather than copying every actor's exact movement.

### Rosetta 2
**Meaning:** Apple's translation layer for running Intel macOS apps on Apple silicon Macs. It translates most code ahead of time and generated code at runtime. Apple is phasing it out: macOS 27 is the last version with general support, after that only certain older games keep working.
**Usage:** "The plugin is still Intel-only, so it needs a native build before Rosetta 2 goes away."
**Related:** binary translation, ARM / AArch64, x86 / x86-64, ahead-of-time compiler (AOT)
**Plain:** Software on newer Macs that converts apps made for older Intel Macs so they still run. Apple is ending it, so apps need a version for the new chips.
**Simple:** Like a translator who translates a whole book before you start, and only handles new notes as they come in.

### cycle-accurate emulation (cycle-exact emulation)
**Meaning:** Emulation that steps every hardware component, such as CPU, video and audio chips, in lockstep at clock-cycle granularity, so timing-sensitive behaviour matches the real machine exactly. It is very accurate but far slower than instruction-level or high-level emulation.
**Usage:** "That demo only renders correctly under cycle-accurate emulation because it rewrites video registers mid-scanline."
**Related:** LLE (low-level emulation), emulation versus recompilation tradeoff, scanline timing, test ROM
**Plain:** An emulator that copies a machine's timing down to each tick of its internal clock. It is very faithful to the original, but needs a much faster computer.
**Simple:** Like a re-enacted orchestra where every musician plays each note at exactly the original moment, not just roughly together.

### fastmem (fast memory mapping)
**Meaning:** An emulator technique that maps the guest's memory directly into a reserved region of the host address space, so translated loads and stores become plain host memory accesses. Accesses to device memory are caught through page faults and handled slowly.
**Usage:** "With fastmem on, guest loads compile to a single host instruction instead of a call into the memory handler."
**Related:** software MMU (softMMU), page fault, dynarec (dynamic recompiler), MMIO emulation
**Plain:** A speed trick where an emulator lays out the old machine's memory so the real computer can read and write it directly. Only special cases need extra checking.
**Simple:** Like putting a guest's belongings on your own shelves so you grab things instantly, instead of asking a clerk to fetch each item.

### lazy flag evaluation (lazy condition codes)
**Meaning:** An emulator and translator optimisation that records the operands and operation type of the last flag-setting instruction instead of computing guest condition flags immediately. Flags are derived only when a later instruction actually reads them, which most never do.
**Usage:** "Lazy flag evaluation cut the interpreter cost almost in half because most ADD results are never tested."
**Related:** flags register (EFLAGS / RFLAGS, NZCV), dynarec (dynamic recompiler), dynamic binary translation
**Plain:** An emulator saves the inputs of a calculation and only works out the extra yes/no status results if something later asks for them. Usually nothing does, so time is saved.
**Simple:** Like keeping the receipt but only adding up the tax when someone actually asks for it.

### lifting to LLVM IR (LLVM lifting)
**Meaning:** Translating machine code into LLVM intermediate representation that models each instruction's effect on registers, flags and memory. The lifted IR can then be analysed, optimised and compiled for another architecture with standard LLVM tooling.
**Usage:** "After lifting to LLVM IR we can run the usual optimisation passes and emit ARM64 instead of x86."
**Related:** instruction lifting (lifting), LLVM, remill, McSema
**Plain:** Converting a finished program's raw machine instructions into a neutral in-between language used by a popular compiler toolkit. From there it can be cleaned up and rebuilt for a different processor.
**Simple:** Like translating a recipe from French into a universal shorthand first, so it can then be rewritten in any language.

### LLE (low-level emulation)
**Meaning:** Emulation that reproduces the actual hardware components and runs the original firmware or microcode, rather than reimplementing their behaviour at a high level. It is more accurate and game-agnostic but slower and needs firmware dumps.
**Usage:** "The audio DSP only sounds right with LLE, so we load the real microcode instead of the HLE shortcut."
**Related:** HLE (high-level emulation), cycle-accurate emulation, emulation, firmware
**Plain:** Copying an old machine by recreating its actual chips and running its original built-in software. It is more faithful but slower than imitating what the software does.
**Simple:** Like building a working replica of an old engine part by part, instead of just making something that sounds like it.

### MMIO emulation (hardware register emulation)
**Meaning:** The emulator logic that intercepts guest reads and writes to memory-mapped I/O addresses and produces the side effects the real device would, such as starting a DMA transfer or returning a status bit. Accuracy here often decides whether games boot.
**Usage:** "The game hangs on boot because our MMIO emulation never sets the DMA-done bit it polls."
**Related:** MMIO (memory-mapped I/O), software MMU (softMMU), LLE (low-level emulation), fastmem
**Plain:** Old hardware is controlled by writing to special memory addresses. The emulator watches those addresses and pretends to be the hardware, reacting the way the real chip would.
**Simple:** Like a stage actor answering a prop phone with the right line whenever another actor dials it.

### software MMU (softMMU, software TLB)
**Meaning:** An emulator component that translates every guest virtual memory access in software, using a lookup table that caches recent page translations like a hardware TLB. It supports full guest paging and device memory at the cost of extra work per access.
**Usage:** "The softMMU fast path is a TLB compare and an add; misses fall back to a full page-table walk."
**Related:** TLB (translation lookaside buffer), fastmem, page fault, dynamic binary translation
**Plain:** Inside an emulator, a piece of software looks up where each memory address really lives, keeping a small cheat sheet of recent answers to go faster.
**Simple:** Like a receptionist with a short list of recent room numbers, checking a full directory only when a name is not on the list.

### Windows on ARM x64 emulation (Prism)
**Meaning:** The translator built into Windows on ARM64 that runs x86 and x64 applications by dynamically translating their code to ARM64 and caching the results. It works alongside ARM64EC so emulated and native code can share a process.
**Usage:** "Our installer still runs under Prism, but the main app ships native ARM64 for battery life."
**Related:** ARM64EC, Rosetta 2, dynamic binary translation, x86 TSO emulation
**Plain:** A feature of Windows on ARM-based laptops that lets programs made for Intel and AMD chips run anyway, by converting their instructions on the fly.
**Simple:** Like a live interpreter at a meeting, letting a speaker of another language be understood without rewriting their speech.

### x86 TSO emulation (memory ordering emulation on ARM)
**Meaning:** Preserving x86's strong total store ordering when running x86 code on ARM, whose memory model allows more reordering. Translators insert barriers or ordered load/store instructions, or switch the CPU into a hardware TSO mode where available.
**Usage:** "Without x86 TSO emulation the lock-free queue sees stale data on ARM, so the translator emits acquire-release loads."
**Related:** memory model mapping (memory ordering translation), memory ordering (acquire-release), Rosetta 2, box64 / box86
**Plain:** Intel-style chips guarantee that memory changes are seen in a strict order; ARM chips are looser. Translators add extra steps so translated programs still see things in the expected order.
**Simple:** Like making a relaxed post office deliver letters in the exact order they were sent, because the recipient expects that.

### x87 FPU emulation (80-bit float emulation)
**Meaning:** Reproducing the legacy x86 floating-point unit, with its register stack and 80-bit extended precision, on hosts that only have 64-bit doubles. Translators trade speed against exactness, often using doubles by default and software floats where precision matters.
**Usage:** "Physics drifts because our x87 FPU emulation rounds to 64-bit, so we enabled the slow exact mode for this title."
**Related:** IEEE 754 (floating-point standard), dynamic binary translation (DBT), box64 / box86, Rosetta 2
**Plain:** Old Intel-style chips did maths with fractional numbers at extra precision that newer chips lack. Emulators must imitate that extra precision, or results can come out slightly different.
**Simple:** Like copying a recipe measured to the gram using only cups; you need extra care or the cake turns out slightly different.

### bank switching (memory bank controller, MBC)
**Meaning:** A technique used by older consoles and cartridges in which a mapper chip swaps different ROM or RAM banks into a fixed window of the CPU's small address space. Emulators, decompilations and recompilers must track the active bank to resolve addresses correctly.
**Usage:** "That pointer is ambiguous until you know which bank the mapper had switched in at that point."
**Related:** MMIO emulation, MMIO (memory-mapped I/O), ROM image, code overlays
**Plain:** Old game machines could only see a small amount of memory at once, so a chip swapped different chunks of the cartridge into view as needed.
**Simple:** Like a small display window where a shopkeeper swaps which shelf of products is showing, since only one fits at a time.

### box64 / box86
**Meaning:** Open-source userspace emulators that run x86-64 and x86 Linux programs on ARM and other hosts using dynamic recompilation. They forward calls to common libraries such as libc, SDL and OpenGL to native host versions, which greatly improves speed.
**Usage:** "Under box64 the game itself is translated, but its SDL and GL calls go straight to the native ARM libraries."
**Related:** FEX-Emu, dynarec (dynamic recompiler), Wine (Wine Is Not an Emulator), Rosetta 2
**Plain:** Free tools that let programs made for Intel-style Linux computers run on ARM devices like single-board computers, by translating them and handing common tasks to built-in parts.
**Simple:** Like a traveller who uses a phrasebook for unusual requests but simply points at familiar signs everyone already understands.

### cached interpreter (predecoding interpreter)
**Meaning:** An emulator design that decodes each guest instruction once into a compact host-friendly form, such as a handler pointer plus operands, and caches it for later executions. It is faster than a plain interpreter and simpler and more portable than a JIT.
**Usage:** "On platforms that forbid JIT we fall back to the cached interpreter instead of the plain one."
**Related:** instruction interpreter (interpreter core), dynarec (dynamic recompiler), interpreter loop (dispatch loop), basic block
**Plain:** An emulator that figures out what each instruction means once, writes down the answer, and reuses it every time, instead of working it out again.
**Simple:** Like annotating a foreign-language song sheet once, so every later rehearsal reads your notes instead of the dictionary.

### FEX-Emu (FEX)
**Meaning:** An open-source userspace emulator that runs x86 and x86-64 Linux applications on ARM64 Linux using a JIT translator. It supports forwarding selected library calls, such as graphics drivers, to native host libraries and is used to run PC games on ARM devices.
**Usage:** "We test the ARM handheld build with FEX-Emu running the x86-64 Steam client."
**Related:** box64 / box86, dynamic binary translation, Rosetta 2, Proton (Steam Play)
**Plain:** A free tool that lets Linux programs and games made for Intel-style chips run on Linux computers with ARM chips, translating instructions as they run.
**Simple:** Like subtitles generated live, so a film made in one language plays to an audience that speaks another.

### McSema
**Meaning:** An open-source tool that lifts x86, x86-64 and AArch64 binaries into LLVM bitcode using a disassembler's control-flow recovery, so the result can be analysed, instrumented or recompiled. It builds on the remill instruction semantics library and is now largely unmaintained.
**Usage:** "We used McSema to lift the legacy binary, then recompiled the bitcode with sanitizers enabled."
**Related:** remill, lifting to LLVM IR, binary lifting (binary translation to IR), static recompilation
**Plain:** A free tool that turns a finished program's machine code into a neutral form a compiler toolkit understands, so it can be studied or rebuilt.
**Simple:** Like scanning a printed book back into an editable document so you can fix typos and print a new edition.

### N64Recomp
**Meaning:** An open-source static recompiler that converts Nintendo 64 MIPS machine code into C, which is then compiled natively with a runtime that reimplements the console's services. It underpins native PC ports with features like high frame rates and widescreen.
**Usage:** "We ran N64Recomp over the overlays too, so every function has a C equivalent in the port."
**Related:** static recompilation, MIPS, code overlays, XenonRecomp
**Plain:** A free tool that turns the instructions of Nintendo 64 games into regular source code, so the games can be rebuilt to run natively on PCs.
**Simple:** Like rewriting an old player-piano roll as sheet music so any modern pianist can play it.

### remill
**Meaning:** An open-source library that lifts individual machine instructions for x86, AArch64 and other architectures into LLVM bitcode with precise semantics for registers, flags and memory. Higher-level lifters and analysis tools are built on top of it.
**Usage:** "Our lifter uses remill for instruction semantics and only handles control-flow recovery itself."
**Related:** McSema, lifting to LLVM IR, instruction lifting (lifting), LLVM
**Plain:** A free code library that describes exactly what each processor instruction does, in a neutral form a compiler toolkit understands. Other tools use it as a building block.
**Simple:** Like a precise phrase-by-phrase dictionary that bigger translation tools rely on for each word.

### rev.ng
**Meaning:** An open-source binary analysis framework that uses QEMU's instruction translator to lift binaries for many architectures into LLVM IR, then recovers functions, types and C-like code. It supports decompilation and static recompilation workflows.
**Usage:** "rev.ng recovered the function boundaries well, but we still had to fix the struct types by hand."
**Related:** lifting to LLVM IR, decompiler, McSema, binary lifting (binary translation to IR)
**Plain:** A free toolkit that reads finished programs for many kinds of processors and turns them back into readable code, using parts of an existing emulator to understand instructions.
**Simple:** Like a translator who borrows an established dictionary to turn many foreign manuals back into plain readable notes.

### trap-and-emulate
**Meaning:** A virtualisation technique that runs guest code directly on the CPU in a less privileged mode, so sensitive or privileged instructions trap to the hypervisor, which emulates their effect and resumes the guest. It requires every sensitive instruction to cause a trap.
**Usage:** "Classic x86 broke trap-and-emulate because some sensitive instructions ran silently in user mode."
**Related:** Hypervisor Type 1 (bare-metal), dynamic binary translation (DBT), emulation, binary translation
**Plain:** Software inside a virtual machine runs at full speed on the real chip, but whenever it tries something restricted, control jumps to a supervisor that safely fakes the result.
**Simple:** Like letting a learner drive freely, but the instructor grabs the wheel only when they try a risky manoeuvre.

### XenonRecomp
**Meaning:** An open-source static recompiler that translates Xbox 360 PowerPC executables into C++ source, which is compiled natively alongside a runtime reimplementing the console's system services and graphics. It is used to build native PC ports of Xbox 360 games.
**Usage:** "XenonRecomp handles the PowerPC code, but the port still needs its own GPU layer for the Xenos shaders."
**Related:** static recompilation (recomp), N64Recomp, big-endian to little-endian port, endianness (byte order)
**Plain:** A free tool that turns the instructions of Xbox 360 games into regular source code, so those games can be rebuilt to run directly on PCs.
**Simple:** Like transcribing an old cassette recording into sheet music so a modern band can perform it live.

### dual mapping (RW and RX aliases)
**Meaning:** Mapping the same physical memory at two virtual addresses, one writable and one executable. A JIT can then emit code through one view and run it through the other without permission switches, at the price of careful address handling and cache maintenance.
**Usage:** "Use dual mapping so that patching a branch doesn't cost two mprotect calls."
**Related:** W^X, code cache, cache invalidation, virtual memory
**Plain:** The same memory gets two addresses: one for writing, one for running.
**Simple:** A glass display case with the shop assistant's door at the back and a window for customers in front.

### idle loop detection (idle skipping)
**Meaning:** Recognising guest code that only waits for an interrupt or a changed value, then advancing emulated time to the next event instead of running the loop. It saves host CPU time, but a false match can break timing.
**Usage:** "Idle loop detection matched a loop with a side effect, and now the music starts late."
**Related:** cycle-accurate emulation, timing model mapping, dynarec
**Plain:** The emulator notices when the old console is only waiting and skips that waiting time.
**Simple:** Fast-forwarding a security video through the hours when nobody walks past.

### function lookup table (guest address to host function map)
**Meaning:** A table in a statically recompiled program that maps original function addresses to generated host functions, used for calls through pointers. A missing entry means the analysis never found that function and usually ends in a crash.
**Usage:** "The crash is an address missing in the function lookup table, so add that function to the config."
**Related:** indirect branch resolution, dispatcher, static binary translation, function boundary recovery
**Plain:** A directory that translates old code addresses into the matching new functions.
**Simple:** A forwarding list at the post office after a whole street has moved.

### recompilation runtime (recomp runtime, host runtime)
**Meaning:** The library linked with statically recompiled code that replaces the original console: memory, threads, system functions, graphics, audio and input. The translator handles the instructions, but the runtime is usually where most of the porting work lies.
**Usage:** "The code compiles; what's missing is file I/O in the recompilation runtime."
**Related:** static binary translation, HLE, kernel reimplementation, N64Recomp
**Plain:** The program part that plays the role of the old console for the translated game.
**Simple:** A translated play still needs a stage, lights and a crew before anyone can see it.

### kernel reimplementation (kernel HLE)
**Meaning:** Rewriting a console's operating system functions natively instead of running the original kernel. Imports in the guest program are bound to these replacements, which must copy undocumented return values and timing that games rely on.
**Usage:** "The kernel reimplementation returns success too early, so the loader thread never waits."
**Related:** HLE, recompilation runtime, syscall translation, OS API shim
**Plain:** Rebuilding the services of the old console's system so that the game doesn't notice the difference.
**Simple:** Understudies who must know not only the lines but also every pause of the original actors.

### AltiVec and VMX128 (PowerPC vector instructions)
**Meaning:** The 128-bit vector instruction set of PowerPC, with VMX128 as the Xbox 360's variant with 128 registers. Ports map it to SSE or NEON and must reproduce its big-endian element order and rounding behaviour.
**Usage:** "The skinning is mirrored because the AltiVec permute mask was not adjusted for byte order."
**Related:** vector instruction translation, big-endian, XenonRecomp, Cell SPU
**Plain:** Commands of older console processors that calculate four numbers at once.
**Simple:** A stamp that prints four fields at once, but in the opposite order to your forms.

### branch-likely instruction (MIPS branch likely, nullified delay slot)
**Meaning:** A MIPS branch variant whose delay slot instruction runs only if the branch is taken. Translators that treat it like a normal branch run an instruction too many, which causes subtle, rare errors.
**Usage:** "The off-by-one comes from a branch-likely whose delay slot always executes in our output."
**Related:** delay slot filling, branch translation, instruction lifting
**Plain:** A special jump command of older processors: the next step counts only if the jump really happens.
**Simple:** Putting your coat on only if the taxi actually comes.

### paired singles (Gekko SIMD, PS instructions)
**Meaning:** GameCube and Wii processor instructions that work on two 32-bit floats in one register, with fast loading of quantised integers. Decompilers struggle with them because the original source used intrinsics or assembly.
**Usage:** "That matrix function is hand-written paired singles, so leave it as assembly for now."
**Related:** vector instruction translation, floating-point determinism, small data area, decomp-toolkit
**Plain:** A feature of the GameCube processor that calculates two decimal numbers in one step.
**Simple:** Carrying two shopping bags at once, one in each hand, instead of walking twice.

### QEMU TCG (Tiny Code Generator)
**Meaning:** QEMU's built-in dynamic binary translator, used when hardware virtualisation is unavailable or the guest has a different architecture. It translates guest blocks into an intermediate form and then into host code, which is much slower than virtualisation.
**Usage:** "The ARM image is slow on the x86 runner because it runs through TCG, not KVM."
**Related:** translation block, dynamic binary translation, user-mode emulation, intermediate representation
**Plain:** The part of the QEMU emulator that rewrites programs for another processor while they run.
**Simple:** A live interpreter at a lecture: everyone understands, but it takes longer than speaking the same language.

### FPGA emulation (hardware emulation, MiSTer)
**Meaning:** Recreating a console's chips as logic in a programmable chip instead of simulating them in software. All parts run in parallel, which gives very low latency, but accuracy still depends on how well the original was understood and described.
**Usage:** "The FPGA core shows the same glitch, so it was in the original hardware."
**Related:** cycle-accurate emulation, hardware accelerator, test ROM, input latency
**Plain:** A configurable chip is wired to behave like the old console's chips.
**Simple:** Rebuilding an old clockwork from the same gears instead of filming its hands.

### BIOS image (firmware dump, system ROM)
**Meaning:** A copy of a console's built-in system software, which some emulators need to start games or to match original behaviour. It is copyrighted, so projects ask users for their own dump or provide a free replacement.
**Usage:** "The bug report is useless without the BIOS image version, because the memory card screen differs."
**Related:** HLE, LLE, ROM image, bring your own assets
**Plain:** A copy of the start program from inside a real console.
**Simple:** A borrowed car runs only with its original ignition key, and you must own that key yourself.

### run-ahead (emulator latency reduction)
**Meaning:** An emulator technique that saves the state, computes one or more frames ahead with the current input, shows that later frame and then rolls back. It hides the game's internal input delay but multiplies the CPU load and needs reliable savestates.
**Usage:** "Set run-ahead to one frame; with two, this game skips the first animation step."
**Related:** savestate, input latency, libretro core, rollback netcode
**Plain:** The emulator secretly calculates a little into the future so that key presses appear on screen sooner.
**Simple:** A waiter who starts your usual coffee when you walk in, before you sit down.

### PS2Recomp
**Meaning:** An experimental open-source static recompiler that turns PlayStation 2 executables into C++ and links them with a runtime for memory, system calls and hardware stubs. Vector units and graphics remain the hard part, so it is a base for porting work, not a finished player.
**Usage:** "PS2Recomp gets us to the first loading screen; the graphics path is still stubbed."
**Related:** Emotion Engine, static binary translation, N64Recomp, recompilation runtime
**Plain:** A tool still in development that translates PlayStation 2 games into code for modern computers.
**Simple:** A rough translation of a novel: the plot is there, but the poems still need work.

### ReXGlue (Xbox 360 recompilation toolkit)
**Meaning:** An open-source toolkit in early development for building native ports of Xbox 360 games from recompiled code. It draws on XenonRecomp for translating PowerPC code to C++ and on the Xenia emulator for system and graphics functions.
**Usage:** "With ReXGlue we get the kernel functions from Xenia and spend our time on the renderer."
**Related:** XenonRecomp, Xenia, recompilation runtime, static binary translation
**Plain:** A kit that combines existing building blocks to turn Xbox 360 games into PC programs.
**Simple:** A flat-pack kitchen with cupboards from one maker and appliances from another, plus instructions to join them.

### Dolphin (GameCube and Wii emulator)
**Meaning:** A mature open-source emulator for GameCube and Wii, known for its dynarecs, ubershaders and strong debugger. Decompilation projects use it to run, trace and compare builds.
**Usage:** "Set the breakpoint in Dolphin and compare the registers with our recompiled function."
**Related:** dynarec, ubershader fallback, fastmem, decomp-toolkit
**Plain:** A free program that runs GameCube and Wii games on a computer.
**Simple:** A glass-bodied copy of an engine: it drives, and you can watch every piston.

### RPCS3 (PlayStation 3 emulator)
**Meaning:** An open-source PlayStation 3 emulator that recompiles PowerPC and SPU code with LLVM and other JIT compilers. Its speed depends heavily on translating the Cell's SPU workloads efficiently.
**Usage:** "The first launch in RPCS3 takes minutes because it compiles the modules ahead of time."
**Related:** Cell SPU, dynarec, HLE, AltiVec and VMX128
**Plain:** A free program that runs PlayStation 3 games on a computer.
**Simple:** One very good juggler doing an act that was written for eight performers.

### PCSX2 (PlayStation 2 emulator)
**Meaning:** A long-running open-source PlayStation 2 emulator with recompilers for the main processor and vector units. Per-game settings for rounding and clamping exist because PS2 floating-point maths differs from standard hardware.
**Usage:** "PCSX2 has a clamping fix for this title, which explains the exploding geometry in our port."
**Related:** Emotion Engine, dynarec, floating-point determinism, PS2Recomp
**Plain:** A free program that runs PlayStation 2 games on a computer.
**Simple:** A pianist who keeps a note for each song saying which keys to play slightly differently.

### Xenia (Xbox 360 emulator)
**Meaning:** An open-source research emulator for the Xbox 360 that translates PowerPC code at runtime and reimplements the console's kernel and GPU behaviour. Several recompilation projects reuse its findings and code.
**Usage:** "Check how Xenia handles this kernel export before you guess the structure."
**Related:** XenonRecomp, ReXGlue, HLE, eDRAM and ESRAM
**Plain:** A free program for running Xbox 360 games on a computer, also used as a reference by other projects.
**Simple:** The first explorer's map, which every later expedition copies and corrects.

### MAME (Multiple Arcade Machine Emulator)
**Meaning:** An open-source project that documents and emulates arcade machines, computers and consoles at component level. Its device code is a valued reference, because preserving how the hardware works comes before speed or convenience.
**Usage:** "Look at MAME's sound chip source; the envelope behaviour is commented there."
**Related:** cycle-accurate emulation, LLE, ROM set verification, full-system emulation
**Plain:** A project that imitates thousands of old arcade machines so that they are not forgotten.
**Simple:** A museum workshop that rebuilds old machines down to every screw, because the exact inner workings matter most.
