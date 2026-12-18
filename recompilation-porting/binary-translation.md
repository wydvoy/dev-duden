# Binary Translation

Terms for converting guest machine code into host-executable code, whether offline, at runtime, or in tiers between.

### static binary translation (static recompilation)
**Meaning:** Offline conversion of an entire guest binary into equivalent host code before it runs. The output is a native executable or library that needs no translator at runtime.
**Usage:** "We chose static binary translation so the shipped build runs at native speed with no translation overhead."
**Related:** dynamic binary translation, static recompilation, binary translator, ahead-of-time translation

### dynamic binary translation (DBT)
**Meaning:** Runtime translation of guest code blocks as they are first executed, with translated blocks cached for reuse. It adapts to code that is generated or patched at runtime.
**Usage:** "Dynamic binary translation lets us handle self-modifying code that a purely offline pass would miss."
**Related:** static binary translation, code cache, translation block, just-in-time recompilation

### static recompilation (recomp)
**Meaning:** A synonymous term for translating a whole binary ahead of time into host machine code or a host binary format. It emphasises the build-time nature of the conversion.
**Usage:** "Static recompilation gives us a clean PC binary we can profile like any native build."
**Related:** static binary translation, ahead-of-time translation, relocatable recompiled binary

### ahead-of-time translation (AOT translation)
**Meaning:** Converting code into a target representation before it runs, typically during a build or packaging step. A system can combine this with translation at runtime for other code paths.
**Usage:** "We translated the main program ahead of time and left the optional modules for runtime translation."
**Related:** static binary translation, just-in-time recompilation, eager translation

### just-in-time recompilation (JIT recompilation)
**Meaning:** Compilation of guest instructions into host code at the moment they are needed during execution. Early executions pay a translation cost that later executions amortise.
**Usage:** "Just-in-time recompilation means the first level load stutters, then everything runs fast."
**Related:** dynamic binary translation, code cache, hot block promotion, tiered translation

### instruction lifting (lifting)
**Meaning:** Raising guest machine instructions into a higher-level intermediate representation that preserves their semantics. Lifting is the front half of most translators.
**Usage:** "Instruction lifting to our IR lets the optimiser work without knowing the guest encoding."
**Related:** IR lifter, intermediate representation, binary lifting, decompiler lifting

### IR lifter (lifter)
**Meaning:** The component that decodes guest instructions and emits intermediate representation operations for them. Its correctness bounds the correctness of everything downstream.
**Usage:** "The IR lifter mishandles one flag-setting instruction, so every block using it is suspect."
**Related:** instruction lifting, intermediate representation, instruction decoder, semantic translation

### binary lifting (binary translation to IR)
**Meaning:** The practice of converting binary code into a compiler intermediate representation such as LLVM IR or a register-transfer form. It enables reuse of existing optimisers and backends.
**Usage:** "Binary lifting to LLVM IR lets us reuse the host optimiser instead of writing our own."
**Related:** instruction lifting, IR lifter, intermediate representation, static recompilation

### intermediate representation (IR)
**Meaning:** A language-neutral form between guest instructions and host code, exposing explicit semantics for registers, flags, memory and control flow. Good IRs make translation correct by construction.
**Usage:** "Our IR models condition flags explicitly because the host CPU has no direct equivalent."
**Related:** IR lifter, instruction selection, register allocation, translation validation

### ISA-to-ISA translation (cross-architecture translation)
**Meaning:** Translation from one instruction set architecture directly to another, instruction set to instruction set. Register widths, flags, endianness and calling conventions all change at once.
**Usage:** "ISA-to-ISA translation is the whole job: the guest ISA and the host ISA share almost nothing."
**Related:** binary translator, instruction mapping, architecture shim, guest-to-host mapping

### binary translator (translator)
**Meaning:** A program or runtime component that converts guest binary code into host-executable code. It may work offline, at runtime, or in a hybrid of both.
**Usage:** "The binary translator handles the common integer instructions natively and traps the rest."
**Related:** static binary translation, dynamic binary translation, IR lifter, code cache

### translation block (TB, translated block)
**Meaning:** A unit of guest code, usually a basic block or a traced region, translated as one piece of host code. Blocks are the unit of caching, chaining and invalidation.
**Usage:** "Each translation block ends at a branch so we can chain directly to the next block."
**Related:** basic block, code cache, block chaining, trace-based translation

### basic block translation (block translation)
**Meaning:** Translation of a straight-line sequence of guest instructions with single entry and single exit. It is the simplest correctness anchor for any translator.
**Usage:** "Basic block translation keeps the control flow trivial while we validate the instruction semantics."
**Related:** translation block, basic block, instruction lifting, block chaining

### basic block (BB)
**Meaning:** A maximal straight-line instruction sequence with one entry point and no internal branches. Translators split guest code into basic blocks before reassembling it.
**Usage:** "We split the function into basic blocks at every jump target and fall-through."
**Related:** basic block translation, translation block, control-flow graph

### control-flow graph recovery (CFG recovery)
**Meaning:** Reconstruction of a function's basic blocks and edges from raw guest code. Ambiguous indirect branches are the hard part of recovery.
**Usage:** "CFG recovery stalls on that computed jump until we find the table it indexes."
**Related:** basic block, function boundary recovery, indirect branch resolution, decompilation

### code cache (translation cache)
**Meaning:** Storage for translated host code blocks, keyed by guest address, so hot code is translated once. It must be invalidated when guest code changes underneath it.
**Usage:** "The code cache fills during the first minute, then hit rate climbs above ninety percent."
**Related:** translation block, cache invalidation, dynamic binary translation, lookup cache

### translation cache (translated code cache)
**Meaning:** A cache indexed by guest program counter that maps to host code entry points. Lookup caches trade a hash or table probe on every block entry for simplicity.
**Usage:** "The translation cache lookup is clear once we enable direct block chaining on hot edges."
**Related:** code cache, direct block chaining, lookup block, block chaining

### cache invalidation (translated block invalidation)
**Meaning:** Discarding cached translations whose guest source bytes have changed, typically because of self-modifying code. Failing to invalidate runs stale host code.
**Usage:** "Cache invalidation on that code patch is why the self-modifying routine works at all."
**Related:** code cache, self-modifying code, translation block, write-watch protection

### block chaining (block linkage)
**Meaning:** Directly patching the end of one translated block to jump to the next translated block, avoiding a return to the dispatcher. It removes per-block dispatch overhead.
**Usage:** "Block chaining turned our dispatcher-bound loop into near-native straight-line code."
**Related:** direct block chaining, translation block, dispatcher, code cache

### direct block chaining (direct chaining)
**Meaning:** Block chaining where the host branch target is patched in place once the successor block exists. It is faster but harder to undo on invalidation.
**Usage:** "Direct block chaining needs a patch list so invalidation can safely unhook every edge."
**Related:** block chaining, cache invalidation, patch list, translation block

### dispatcher (dispatch loop)
**Meaning:** The runtime loop that looks up the translation for the current guest address and transfers control to it. Simple translators dispatch on every block.
**Usage:** "The dispatcher costs us a hash lookup per block until chaining is enabled."
**Related:** translation cache, block chaining, interpreter loop, dynamic binary translation

### indirect branch resolution (computed jump resolution)
**Meaning:** Determining the actual target of a guest indirect branch, jump table, or return so translation can continue. Unresolved targets force a dispatch or a runtime check.
**Usage:** "Indirect branch resolution is blocked on that function pointer stored in the save data."
**Related:** control-flow graph recovery, jump table recovery, return address prediction, thunk

### jump table recovery (switch table recovery)
**Meaning:** Identifying tables of addresses or offsets used by guest switch and computed-branch instructions. Recovered tables restore accurate control flow.
**Usage:** "Jump table recovery cleaned up half the false fall-through blocks in this translation."
**Related:** indirect branch resolution, control-flow graph recovery, basic block

### return address handling (return translation)
**Meaning:** Mapping guest return addresses to host return addresses, often through a shadow stack or a mapping table. It must survive callbacks and nested translation.
**Usage:** "Return address handling breaks when guest code pushes a fake return address for a tail call."
**Related:** thunk, shadow stack, block chaining, callback thunk

### shadow stack (guest return stack)
**Meaning:** A runtime stack mirroring the guest call stack, used to resolve returns to the right translated blocks. It decouples guest returns from host call/return pairs.
**Usage:** "The shadow stack lets translated code return correctly even when blocks are chained directly."
**Related:** return address handling, thunk, trampoline, context state

### thunk (thunk function)
**Meaning:** A small piece of generated code that bridges mismatched calling conventions, addresses, or execution modes. Thunks adjust registers, stack, or machine state and jump onward.
**Usage:** "A thunk translates the guest calling convention into the host one at every boundary."
**Related:** trampoline, callback thunk, calling convention shim, foreign function thunk

### trampoline (trampoline stub)
**Meaning:** Generated code that redirects execution from one address or mode to another, often via a register or memory cell. Trampolines also implement lazy binding and cross-mode entry.
**Usage:** "The trampoline saves guest registers, switches mode, and jumps to the host entry point."
**Related:** thunk, entry trampoline, exit trampoline, lazy binding trampoline

### trampoline generation (stub generation)
**Meaning:** Automatic creation of trampoline code for calls, callbacks, entries and exits that cannot be made directly. Generated stubs are patched as targets become known.
**Usage:** "Trampoline generation runs at load time once every imported entry point is resolved."
**Related:** trampoline, thunk, lazy binding, patch list

### entry trampoline (entry stub)
**Meaning:** Trampoline code placed at a guest entry point that transfers control into translated or host code. It is the front door between the two worlds.
**Usage:** "The entry trampoline at the guest start address initialises the translation runtime."
**Related:** exit trampoline, thunk, hand-off point, context switch trampoline

### exit trampoline (exit stub)
**Meaning:** Trampoline code that leaves translated code cleanly, restoring guest state before returning to the dispatcher or interpreter. It is the mirror of the entry trampoline.
**Usage:** "The exit trampoline materialises guest flags before we fall back to the interpreter."
**Related:** entry trampoline, deoptimization, fallback interpreter, context state

### callback thunk (callback bridge)
**Meaning:** A thunk that lets host code call back into guest code while preserving the guest execution context. Callbacks are where mode-switching bugs usually hide.
**Usage:** "The callback thunk rebuilds the guest stack frame so the original code sees a coherent world."
**Related:** thunk, foreign function thunk, shadow stack, context switch trampoline

### foreign function thunk (FFI thunk)
**Meaning:** Generated bridging code for calling between translated code and native host libraries. It marshals arguments, registers and stack layout across the boundary.
**Usage:** "Foreign function thunks generated the wrong float register for every second argument."
**Related:** thunk, calling convention shim, ABI translation, callback thunk

### calling convention shim (convention adapter)
**Meaning:** Code that rearranges arguments, return values and stack discipline between guest and host conventions. Shims sit at every translation boundary.
**Usage:** "The calling convention shim moves the fifth argument from a register to the stack."
**Related:** thunk, ABI differences, register mapping, foreign function thunk

### register mapping (register translation)
**Meaning:** Assignment of guest registers to host registers, stack slots, or memory throughout translated code. Good mapping is most of the performance in a translator.
**Usage:** "Register mapping keeps the guest frame pointer in a callee-saved host register across calls."
**Related:** instruction selection, context state, guest-to-host mapping, register allocation

### context state (guest CPU state)
**Meaning:** The complete register, flag and program-counter state of the guest machine as the runtime sees it. Context state must be materialised whenever execution leaves translated code.
**Usage:** "We materialise context state on every trap so the debugger sees accurate guest registers."
**Related:** register mapping, exit trampoline, deoptimization, guest-to-host mapping

### guest-to-host mapping (host mapping)
**Meaning:** The correspondence between guest addresses, registers and semantics and their host equivalents. Mapping decisions drive both correctness and speed.
**Usage:** "Guest-to-host mapping is one-to-one for memory but many-to-one for condition flags."
**Related:** register mapping, address mapping, host-to-guest mapping, instruction selection

### address mapping (memory mapping guest to host)
**Meaning:** Translation of guest virtual addresses, sections and segments onto host memory regions. It includes relocation, rebasing and region permissions.
**Usage:** "Address mapping puts the guest data segment at a fixed host base so pointers stay stable."
**Related:** guest-to-host mapping, relocatable recompiled binary, memory remapping, section mapping

### memory remapping (address space remapping)
**Meaning:** Rebasing guest memory onto a host-chosen base address while preserving relative layout. Remapping is essential when the host loader will not honour guest addresses.
**Usage:** "Memory remapping shifts every guest pointer by the load bias in the recompiled binary."
**Related:** address mapping, relocatable recompiled binary, load bias, section mapping

### relocatable recompiled binary (relocatable output)
**Meaning:** Translated output that still embeds placeholders for addresses to be fixed up at load time. Relocation lets one translation run at any host load address.
**Usage:** "A relocatable recompiled binary cannot use absolute guest addresses for host pointers."
**Related:** static recompilation, memory remapping, load bias, position-independent code

### position-independent translated code (PIC translation)
**Meaning:** Translated code that accesses its data and helpers through a base register rather than absolute addresses. It survives being loaded almost anywhere.
**Usage:** "Position-independent translated code pays one extra dereference per helper call."
**Related:** relocatable recompiled binary, address mapping, load bias

### load bias (rebase offset)
**Meaning:** The constant added to guest-relative addresses to obtain host addresses after remapping. Every translated pointer computation must use it consistently.
**Usage:** "The load bias is applied in the address-mapping layer, never scattered through generated code."
**Related:** memory remapping, address mapping, relocatable recompiled binary

### instruction selection (code selection)
**Meaning:** Choosing host instructions that implement each IR operation efficiently. Selection quality decides whether translated code approaches native speed.
**Usage:** "Instruction selection picks a single host compare-and-set where the lifter emitted five operations."
**Related:** IR lifter, register mapping, peephole translation, superscalar translation

### instruction scheduling host side (host scheduling)
**Meaning:** Reordering host instructions within a block to hide latency and fill delay slots or issue slots. It must not disturb guest-visible semantics.
**Usage:** "Host scheduling helps the simple pipeline but the wide host machine barely notices."
**Related:** instruction selection, delay slot filling, superscalar translation, VLIW translation

### delay slot filling (branch delay slot handling)
**Meaning:** Placing useful instructions into guest branch delay slots, or neutralising them when the host has no delay slots. Mishandling is a classic translation bug.
**Usage:** "Delay slot filling in the lifter was copying the wrong instruction into the slot."
**Related:** instruction scheduling host side, branch translation, ISA-to-ISA translation

### branch translation (control transfer translation)
**Meaning:** Converting guest branches, calls and returns into host control transfers with equivalent semantics. It covers delay slots, link registers and flag side effects.
**Usage:** "Branch translation must set the link register before the call, exactly as the guest would."
**Related:** delay slot filling, return address handling, block chaining, shadow stack

### privileged instruction trapping (trap translation)
**Meaning:** Intercepting guest instructions that only a supervisor may execute and emulating or rejecting them in the runtime. User-mode translators trap and emulate what they can.
**Usage:** "Privileged instruction trapping fires on the cache-control instruction in the boot path."
**Related:** system call trapping, exception translation, faithful emulation, emulation mode

### exception translation (fault translation)
**Meaning:** Converting guest exceptions and host faults into each other's model with matching priority and state. Precise faults are the hardest part of faithful translation.
**Usage:** "Exception translation must stop the host block at the exact guest instruction that faulted."
**Related:** precise exception, trap translation, signal translation, context state

### precise exception (precise translation fault)
**Meaning:** An exception model where all earlier instructions have completed and later ones have not begun when the fault is reported. Precise exceptions make translated code debuggable.
**Usage:** "Precise exceptions mean we roll guest state back to the faulting instruction before trapping."
**Related:** exception translation, context state, exit trampoline, deterministic translation

### signal translation (host signal mapping)
**Meaning:** Mapping host signals such as segmentation faults onto guest faults, and guest signals onto host equivalents. The mapping must preserve the faulting guest address.
**Usage:** "Signal translation recovers the guest address from the host fault and re-raises the right guest fault."
**Related:** exception translation, system call trapping, crash parity

### system call trapping (syscall interception in translation)
**Meaning:** Catching guest system calls from translated code and reissuing them, adapted, on the host. Arguments, buffers and error codes all need translation.
**Usage:** "System call trapping is where the guest file API becomes host file calls."
**Related:** syscall translation, OS API shim, exception translation

### self-modifying code handling (SMC handling)
**Meaning:** Detection and recompilation of guest code that rewrites itself at runtime. Techniques range from write-watching pages to verifiable checksums.
**Usage:** "Self-modifying code handling invalidates the block before the guest jumps back into it."
**Related:** cache invalidation, code cache, write-watch protection, dynamic binary translation

### write-watch protection (page write watch)
**Meaning:** Protecting translated code pages so guest writes fault and trigger invalidation. It is the reliable, if slow, way to catch self-modifying code.
**Usage:** "Write-watch protection costs a fault per patched instruction but keeps semantics simple."
**Related:** self-modifying code handling, cache invalidation, code cache

### trace-based translation (trace translation)
**Meaning:** Translation of the actual dynamic path taken through several basic blocks as a single host block. Traces capture hot loops that block translation fragments.
**Usage:** "Trace-based translation cut our block exits by half on the physics loop."
**Related:** translation block, region-based translation, hot block promotion, block chaining

### region-based translation (region translation)
**Meaning:** Translation of a whole region of guest code, such as a loop nest, as one optimisable unit. Larger regions optimise better but invalidate more coarsely.
**Usage:** "Region-based translation spans the whole update loop, so the optimiser sees the full iteration."
**Related:** trace-based translation, translation block, code cache

### hot block promotion (hot path promotion)
**Meaning:** Compiling frequently executed blocks at a higher optimisation tier after counting their executions. Promotion trades startup time for steady-state speed.
**Usage:** "Hot block promotion kicks in after a block runs a thousand times in one frame."
**Related:** tiered translation, profile-guided translation, just-in-time recompilation, code cache

### tiered translation (multi-tier recompilation)
**Meaning:** A strategy that interprets first, translates cheaply next, and optimises hot code last. Tiers bound worst-case translation cost while keeping hot paths fast.
**Usage:** "Tiered translation keeps menus instant and still gets the gameplay loop fully native."
**Related:** hot block promotion, fallback interpreter, profile-guided translation

### profile-guided translation (profile-directed recompilation)
**Meaning:** Translation guided by an execution profile collected from earlier runs, prioritising hot code for optimisation. Profiles make offline translation behave like a good JIT.
**Usage:** "Profile-guided translation optimises the renderer loop we recorded during gameplay."
**Related:** hot block promotion, tiered translation, ahead-of-time translation

### peephole translation (peephole optimisation in translation)
**Meaning:** Local rewriting of short host-instruction windows emitted by the lifter, such as folding patterns the selector missed. It is cheap and safe because it stays local.
**Usage:** "Peephole translation removes the redundant guest-flag reload after every compare."
**Related:** instruction selection, dead instruction elimination, constant folding in translation

### dead instruction elimination in translation (dead code elimination guest side)
**Meaning:** Removing translated instructions whose results are never observable in guest state. Care is needed with flags, which are often live across blocks.
**Usage:** "Dead instruction elimination in translation must keep flag-setting ops until proved dead."
**Related:** peephole translation, constant folding in translation, instruction selection

### constant folding in translation (constant propagation guest side)
**Meaning:** Evaluating guest computations on known constants during translation instead of emitting host code for them. It also resolves many address computations at build time.
**Usage:** "Constant folding in translation resolved the table base before the first block even ran."
**Related:** dead instruction elimination in translation, peephole translation, instruction lifting

### vector instruction translation (SIMD translation)
**Meaning:** Mapping guest vector and multimedia instructions onto host vector units, including lane width and saturation differences. Width mismatches need widening or widening-free fallbacks.
**Usage:** "Vector instruction translation widens the 64-bit guest lanes to the host 128-bit registers."
**Related:** instruction selection, superscalar translation, faithful emulation, register mapping

### superscalar translation (host issue translation)
**Meaning:** Emitting host instructions organised for multiple-issue execution from guest code written for a narrower machine. The translator does the scheduling the guest compiler never needed.
**Usage:** "Superscalar translation packs two guest operations per host bundle on this wide core."
**Related:** vector instruction translation, instruction scheduling host side, VLIW translation

### VLIW translation (very-long-instruction-word translation)
**Meaning:** Translating guest code into explicit host instruction bundles for VLIW machines. Bundle formation must respect guest dependencies exactly.
**Usage:** "VLIW translation stalls when a guest load's result feeds the next bundle slot."
**Related:** superscalar translation, instruction scheduling host side, instruction selection

### cycle-approximate translation (timing translation)
**Meaning:** Translated code annotated or padded so its timing roughly matches guest timing. It supports demos and timing-sensitive code that assumes a clock rate.
**Usage:** "Cycle-approximate translation is why the raster effects still sync on the recompiled build."
**Related:** deterministic translation, faithful emulation, timing model mapping

### deterministic translation (deterministic recompilation)
**Meaning:** Translation whose host code and runtime behaviour are reproducible run to run, with no address or timing randomness. It is a prerequisite for replay-based testing.
**Usage:** "Deterministic translation gives identical frame hashes across two runs of the same replay."
**Related:** cycle-approximate translation, translation validation, golden-output tests

### translation validation (translated code verification)
**Meaning:** Checking that translated host code preserves guest semantics, by proof, testing, or differential execution. Validation catches lifter bugs before they ship.
**Usage:** "Translation validation runs the block against the interpreter on random inputs."
**Related:** deterministic translation, behavioural equivalence testing, IR lifter

### fallback interpreter (interpretive fallback)
**Meaning:** A plain guest interpreter kept alongside the translator for untranslatable or cold code. Fallback guarantees progress on odd instructions.
**Usage:** "The fallback interpreter handles the one coprocessor instruction the translator refuses."
**Related:** tiered translation, mixed-mode execution, exit trampoline, instruction interpreter

### mixed-mode execution (hybrid execution)
**Meaning:** Running some code translated, some interpreted, and some native, with smooth hand-offs between modes. Most practical translators are mixed-mode somewhere.
**Usage:** "Mixed-mode execution interprets the boot code and translates the game loop once it is hot."
**Related:** fallback interpreter, tiered translation, entry trampoline, exit trampoline

### user-mode emulation (user-level translation)
**Meaning:** Translation of application code only, with system calls handed to the host operating system. It is faster and simpler than emulating a whole machine.
**Usage:** "User-mode emulation stops at the system call boundary and lets the host kernel do the rest."
**Related:** full-system emulation, syscall emulation mode, system call trapping

### full-system emulation (whole-system translation)
**Meaning:** Translation or emulation of the entire guest machine including devices and kernel. It is required to run bare-metal code with no guest OS calls to reuse.
**Usage:** "Full-system emulation must model the guest interrupt controller, not just the CPU."
**Related:** user-mode emulation, device emulation, faithful emulation, instruction interpreter

### instruction interpreter (interpreter core)
**Meaning:** A decoder-executor that runs guest instructions one by one without translating them into host code. It is slow but simple and maximally faithful.
**Usage:** "The instruction interpreter is our oracle: translators must match it instruction for instruction."
**Related:** fallback interpreter, full-system emulation, translation validation

### emulation versus recompilation tradeoff (accuracy versus speed tradeoff)
**Meaning:** The standing choice between interpreting guest code faithfully and slowly, or translating it for speed with more risk. Ports pick a point on this spectrum per subsystem.
**Usage:** "The emulation versus recompilation tradeoff lands differently for audio than for the CPU core."
**Related:** faithful emulation, static binary translation, dynamic binary translation, accuracy budget

### faithful emulation (cycle-faithful emulation)
**Meaning:** Execution that reproduces guest behaviour, including quirks and timing, as closely as possible. Faithfulness is bought with speed and complexity.
**Usage:** "Faithful emulation of the sound hardware matters more than raw CPU speed for this port."
**Related:** emulation versus recompilation tradeoff, cycle-approximate translation, crash parity
