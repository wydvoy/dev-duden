### instruction selection
**Meaning:** The backend phase that maps IR operations onto target machine instructions, usually by pattern matching against instruction templates.
**Usage:** "instruction selection turned the compare-and-branch into a single fused instruction."
**Related:** instruction matching, DAG isel, target description

### instruction selection DAG (ISel DAG)
**Meaning:** A DAG of IR-derived nodes that instruction selection covers with target instruction patterns.
**Usage:** "the ISel DAG already folded the load into the addressing mode."
**Related:** pattern matching, legalization, instruction selection

### selection DAG legalization
**Meaning:** Rewriting DAG nodes whose types or operations the target does not support into supported forms before selection.
**Usage:** "legalization split the 128-bit add into two 64-bit adds."
**Related:** instruction selection, type legalization, lowering

### pattern matching (instruction patterns)
**Meaning:** Matching DAG fragments or IR trees against declarative templates that describe applicable instructions.
**Usage:** "add the pattern for the multiply-with-wrap form."
**Related:** DAG isel, tablegen, instruction selection

### instruction encoding
**Meaning:** Turning a selected machine instruction into its bit-level representation for the target ISA.
**Usage:** "the encoder packed the immediate into the low bits."
**Related:** machine code emission, assembler, ISA

### addressing mode
**Meaning:** A target-supported way of forming a memory operand, such as base plus scaled index plus displacement.
**Usage:** "fold the constant offset into the addressing mode."
**Related:** instruction selection, load/store, immediates

### load/store architecture
**Meaning:** An ISA style where memory operands appear only in explicit load and store instructions.
**Usage:** "RISC targets use a load/store architecture, so arithmetic stays in registers."
**Related:** RISC, addressing mode, register

### register allocation
**Meaning:** Assigning program values to physical CPU registers for their live ranges, spilling to memory where necessary.
**Usage:** "register allocation ran out of registers and spilled the accumulator."
**Related:** register pressure, spilling, live range

### graph coloring allocation
**Meaning:** A register allocator that models interference between values as a graph and colors it with available registers.
**Usage:** "the graph coloring allocator found a color for every virtual register."
**Related:** interference graph, coloring, spill cost

### linear scan allocation
**Meaning:** A faster register allocation method that walks live intervals in order, favored by JIT compilers.
**Usage:** "the JIT uses linear scan for its compile-time budget."
**Related:** live interval, JIT, register allocation

### virtual register
**Meaning:** A compiler-internal register identifier before allocation, not tied to a physical register.
**Usage:** "the virtual register got assigned to r8 after allocation."
**Related:** physical register, register allocation, SSA

### physical register
**Meaning:** A real machine register from the target's register file.
**Usage:** "only sixteen physical registers are available in this mode."
**Related:** register file, ABI, register allocation

### register class
**Meaning:** A subset of registers the target allows for particular operand kinds, such as general, vector, or predicate registers.
**Usage:** "the float value belongs to the vector register class."
**Related:** register allocation, instruction encoding, target description

### live range
**Meaning:** The span of program points across which a value must be kept available.
**Usage:** "the live range crosses the loop backedge."
**Related:** liveness, register allocation, interference

### live interval
**Meaning:** A representation of a live range, often used by linear scan allocators for ordering and splitting.
**Usage:** "the allocator splits the live interval at the call."
**Related:** linear scan, live range, splitting

### spill (spilling)
**Meaning:** Storing a value from a register to a stack slot and reloading it when registers are insufficient.
**Usage:** "the loop spilled four temporaries to the stack."
**Related:** spill slot, reload, register pressure

### spill slot
**Meaning:** A stack location reserved to hold a spilled value.
**Usage:** "the allocator gave each spilled value its own spill slot."
**Related:** stack frame, spilling, frame layout

### reload
**Meaning:** Re-fetching a spilled value from its stack slot into a register before use.
**Usage:** "the reload sits right before the add."
**Related:** spilling, spill slot, register allocation

### rematerialization
**Meaning:** Recomputing a value instead of spilling and reloading it, cheaper when the computation is simple.
**Usage:** "the allocator rematerialized the constant instead of spilling it."
**Related:** spilling, constant, register allocation

### register coalescing
**Meaning:** Merging two virtual registers connected by a copy so the copy can be eliminated.
**Usage:** "coalescing merged the source with the destination register."
**Related:** copy elimination, register allocation, phi

### live range splitting
**Meaning:** Breaking a long live range into pieces around calls or cold regions to reduce register pressure.
**Usage:** "splitting the live range around the call lowered the pressure."
**Related:** live range, register pressure, register allocation

### interference graph
**Meaning:** A graph whose nodes are values and whose edges mean two values cannot share a register.
**Usage:** "the two temporaries interfere, so they cannot share a register."
**Related:** graph coloring allocation, liveness, register allocation

### register pressure
**Meaning:** The number of live values simultaneously needing registers at a program point.
**Usage:** "register pressure peaks inside the inner loop."
**Related:** spilling, live range, register file

### calling convention
**Meaning:** The agreed rule for passing arguments, returning values, and preserving registers across calls.
**Usage:** "the calling convention passes the first two arguments in registers."
**Related:** ABI, caller-saved, callee-saved

### ABI (application binary interface)
**Meaning:** The full binary contract between compiled modules: calling convention, data layout, symbol naming, and stack rules.
**Usage:** "the library breaks ABI compatibility if it changes the struct layout."
**Related:** calling convention, data layout, symbol mangling

### caller-saved register
**Meaning:** A register a called function may freely clobber, so the caller saves it if the value is needed.
**Usage:** "the caller saved the loop counter around the call."
**Related:** callee-saved, calling convention, prologue

### callee-saved register
**Meaning:** A register the called function must restore before returning, so the caller can keep values across calls.
**Usage:** "the prologue pushes the callee-saved registers it uses."
**Related:** caller-saved, prologue, calling convention

### prologue
**Meaning:** The instructions at function entry that set up the stack frame and save registers.
**Usage:** "the prologue allocates the frame and spills the link register."
**Related:** epilogue, stack frame, callee-saved

### epilogue
**Meaning:** The instructions at function exit that restore registers, tear down the frame, and return.
**Usage:** "the epilogue restores the stack pointer and returns."
**Related:** prologue, return, stack frame

### stack frame
**Meaning:** The per-call area of the stack holding saved registers, spills, locals, and outgoing arguments.
**Usage:** "the stack frame is 96 bytes after alignment."
**Related:** prologue, spill slot, stack pointer

### frame pointer
**Meaning:** A register that holds the base of the current stack frame, enabling stable addressing of locals.
**Usage:** "with the frame pointer omitted, the debugger cannot walk the frame."
**Related:** stack pointer, debug info, unwinding

### red zone
**Meaning:** A small stack area below the stack pointer that leaf functions may use without adjusting the pointer.
**Usage:** "the leaf function stores its temporaries in the red zone."
**Related:** stack frame, stack pointer, leaf function

### leaf function
**Meaning:** A function that makes no calls, enabling special stack and register handling.
**Usage:** "the leaf function skips the frame entirely."
**Related:** stack frame, red zone, calling convention

### tail call
**Meaning:** A call in tail position where the caller's frame can be reused, turning recursion into a loop.
**Usage:** "the compiler optimized the recursive function into a tail call."
**Related:** tail call optimization, stack, recursion

### tail call optimization (TCO)
**Meaning:** Eliminating a caller's frame when returning directly from a call, avoiding stack growth.
**Usage:** "TCO turns the recursive descent into a loop."
**Related:** tail call, stack depth, recursion

### indirect call
**Meaning:** A call through a register or memory operand rather than a direct target address.
**Usage:** "virtual dispatch compiles to an indirect call through the vtable."
**Related:** branch, vtable, calling convention

### return instruction
**Meaning:** The machine instruction that returns control to the caller, often restoring the return address from the stack.
**Usage:** "the epilogue emits a return after restoring the frame."
**Related:** epilogue, call, control flow

### branch delay slot
**Meaning:** The instruction slot after a branch that executes before the branch takes effect, typical of some RISC architectures.
**Usage:** "the scheduler fills the branch delay slot with an independent instruction."
**Related:** scheduling, branch, pipeline

### instruction scheduling
**Meaning:** Ordering instructions to hide latencies, avoid stalls, and maximize issue width while preserving dependencies.
**Usage:** "the scheduler moved the load earlier to cover its latency."
**Related:** latency, pipeline, dependence

### list scheduling
**Meaning:** A greedy scheduler that picks the next ready instruction from a priority list each cycle.
**Usage:** "the backend uses list scheduling on the final DAG."
**Related:** instruction scheduling, DAG, priority

### critical path
**Meaning:** The longest dependency chain through a block, which bounds the shortest achievable schedule.
**Usage:** "the multiply-add forms the critical path of the loop."
**Related:** latency, scheduling, dependency chain

### VLIW (very long instruction word)
**Meaning:** An architecture that exposes instruction-level parallelism by issuing many operations in one fixed-width bundle.
**Usage:** "the VLIW backend packs the bundle with independent ops."
**Related:** instruction scheduling, bundle, Itanium-style

### bundle (instruction packet)
**Meaning:** A group of operations issued together in a VLIW or packet-based ISA.
**Usage:** "the compiler could only fill three slots of the bundle."
**Related:** VLIW, instruction scheduling, slot

### superblock scheduling
**Meaning:** Scheduling across a region larger than a basic block by following the hot path and compensating on side exits.
**Usage:** "superblock scheduling hoisted the load above the branch."
**Related:** scheduling, trace, compensation code

### software pipelining (modulo scheduling)
**Meaning:** Rescheduling a loop so different iterations overlap in the pipeline, described by an initiation interval.
**Usage:** "modulo scheduling achieved an initiation interval of two."
**Related:** loop, scheduling, initiation interval

### initiation interval (II)
**Meaning:** The number of cycles between successive iterations of a software-pipelined loop.
**Usage:** "the recurrence limits the II to three cycles."
**Related:** software pipelining, latency, recurrence

### machine code emission
**Meaning:** Writing selected, allocated, and scheduled instructions out as target machine code or an object file.
**Usage:** "machine code emission produced the .text section."
**Related:** assembler, object file, relocations

### object file emission
**Meaning:** Producing relocatable object files with code, data, symbols, and relocation entries for the linker.
**Usage:** "the backend emits an object file with unresolved relocations."
**Related:** linker, relocations, sections

### assembler
**Meaning:** The tool that converts textual assembly into machine code and object files.
**Usage:** "the assembler turned the .s file into an object for the linker."
**Related:** assembly, object file, mnemonics

### assembly (source)
**Meaning:** Human-readable textual form of machine instructions using mnemonics and symbolic operands.
**Usage:** "dump the assembly and check the loop body."
**Related:** assembler, disassembly, mnemonics

### disassembly
**Meaning:** Turning machine code back into an assembly listing, used for inspection and debugging.
**Usage:** "the disassembly shows an extra load in the hot path."
**Related:** assembler, objdump, machine code

### constant pool
**Meaning:** A read-only data area holding constants, literals, and jump tables referenced by machine code.
**Usage:** "the float constant lives in the constant pool."
**Related:** literals, jump table, data section

### jump table
**Meaning:** An array of code addresses used to implement dense switch statements without a branch chain.
**Usage:** "the switch compiled to an indexed jump table."
**Related:** switch lowering, branch, constant pool

### switch lowering
**Meaning:** Choosing how to compile a switch, such as a jump table, binary search tree, or branch chain.
**Usage:** "switch lowering picked a binary search over branches."
**Related:** jump table, branches, heuristics

### target description
**Meaning:** The machine-readable model of an ISA's registers, instructions, and constraints used by the backend.
**Usage:** "add the new instruction to the target description."
**Related:** instruction selection, tablegen, register class

### tablegen (TableGen)
**Meaning:** A declarative language and generator used to describe instruction sets and generate selector/encoder code.
**Usage:** "the instruction pattern is written in tablegen."
**Related:** target description, code generation, pattern

### intrinsic
**Meaning:** A compiler-known operation, such as a vector shuffle or prefetch, that maps to specific target semantics.
**Usage:** "the source calls a prefetch intrinsic directly."
**Related:** builtin, lowering, SIMD

### builtin function
**Meaning:** A compiler-provided function the compiler recognizes and often expands inline.
**Usage:** "the builtin maps to a single popcount instruction."
**Related:** intrinsic, lowering, recognition

### peephole pass (post-RA)
**Meaning:** A final local cleanup pass after register allocation that folds or removes redundant instructions.
**Usage:** "the post-RA peephole removed the redundant move."
**Related:** peephole optimization, register allocation, emission

### register allocation spill cost
**Meaning:** A heuristic estimate of how expensive spilling a given value would be, guiding the allocator's choice.
**Usage:** "the allocator spilled the cold value because its spill cost was low."
**Related:** spilling, heuristics, linear scan

### remat costing
**Meaning:** Comparing the cost of recomputing a value against spilling it, used by the allocator.
**Usage:** "remat costing favored recomputing the address instead of a spill."
**Related:** rematerialization, cost model, spilling

### position-independent code (PIC)
**Meaning:** Code that can execute at any address without text relocations, enabling shared libraries and PIE.
**Usage:** "compile the shared library with position-independent code."
**Related:** GOT, PLT, PIE

### PIE (position-independent executable)
**Meaning:** An executable built as position-independent so it can be loaded at a randomized base address.
**Usage:** "the default build produces PIE binaries."
**Related:** PIC, ASLR, loader

### ASLR (address space layout randomization)
**Meaning:** Randomizing the base addresses of code, stack, and libraries to make exploitation harder.
**Usage:** "ASLR is why shared libraries load at different addresses each run."
**Related:** PIE, loader, security

### stack alignment
**Meaning:** Guaranteeing the stack pointer satisfies the ABI's alignment rule at call boundaries.
**Usage:** "the prologue realigns the stack so vector spills stay aligned."
**Related:** ABI, stack frame, alignment

### data alignment
**Meaning:** Placing data at addresses that are multiples of its required alignment for correct and fast access.
**Usage:** "the struct's alignment forces four bytes of padding."
**Related:** struct layout, padding, ABI

### struct layout
**Meaning:** The fixed ordering, padding, and offsets of fields within a structure per the ABI.
**Usage:** "changing the field order changes the struct layout and breaks the ABI."
**Related:** ABI, padding, alignment

### padding (struct padding)
**Meaning:** Unused bytes inserted to satisfy alignment constraints within aggregates.
**Usage:** "reordering the fields removed the tail padding."
**Related:** struct layout, alignment, ABI

### bit field layout
**Meaning:** How the ABI packs bit-field members into storage units, including bit order and alignment.
**Usage:** "the bit field layout differs between the two compilers."
**Related:** ABI, struct layout, endianness

### endianness
**Meaning:** The byte order used to store multi-byte values, big-endian or little-endian, which affects codegen and data layout.
**Usage:** "the backend emits byte-swap instructions on the big-endian target."
**Related:** data layout, ABI, byte swap

### name mangling (Itanium ABI)
**Meaning:** The encoding of typed names in symbols, used for overloading and namespaces across C++ compilers.
**Usage:** "the mangled name encodes the parameter types."
**Related:** ABI, symbol, C++

### symbol visibility
**Meaning:** Controlling whether an object's symbols are exported from a shared library.
**Usage:** "mark the helper hidden so it does not leak into the ABI."
**Related:** shared library, ABI, loader

### hidden visibility
**Meaning:** A symbol binding that prevents export from a shared library and enables local optimizations.
**Usage:** "hidden visibility lets the compiler bind the call directly."
**Related:** symbol visibility, PLT, shared library

### instruction fusion (macro-op fusion)
**Meaning:** Combining adjacent instructions into a single hardware operation, like compare-and-branch.
**Usage:** "the encoder fuses the compare and branch pair."
**Related:** microarchitecture, instruction selection, branch

### micro-op (uop)
**Meaning:** The internal operation an out-of-order CPU actually executes after decoding a machine instruction.
**Usage:** "the complex instruction decodes to several micro-ops."
**Related:** microarchitecture, decode, pipeline

### out-of-order execution
**Meaning:** Hardware executing instructions as their operands become ready rather than in program order.
**Usage:** "the backend relies on out-of-order execution to hide the latency."
**Related:** scheduling, pipeline, microarchitecture

### latency hiding
**Meaning:** Restructuring code or scheduling so memory and arithmetic latencies overlap with other work.
**Usage:** "the vector loop hides load latency with independent chains."
**Related:** scheduling, prefetching, pipelining

### branch layout
**Meaning:** Arranging code so the common branch direction falls through rather than taken.
**Usage:** "branch layout moved the cold path out of line."
**Related:** code layout, branch, fallthrough

### fallthrough
**Meaning:** Control flowing from one basic block directly into the next without a branch.
**Usage:** "put the hot case in the fallthrough block."
**Related:** block placement, branch, layout

### machine code emission order
**Meaning:** The layout order of functions and blocks in the output, tuned for locality and branch prediction.
**Usage:** "emission order groups the init code together."
**Related:** code layout, linker sections, fallthrough

### ELF (Executable and Linkable Format)
**Meaning:** The standard binary format for object files, executables, and shared libraries on most Unix-like systems.
**Usage:** "readelf shows the ELF sections and symbols."
**Related:** object file, linker, sections

### COFF (Common Object File Format)
**Meaning:** The object file family used on Windows, including the PE executable format.
**Usage:** "the Windows build emits COFF objects and a PE executable."
**Related:** PE, object file, linker

### Mach-O
**Meaning:** The binary format for executables and libraries on macOS and iOS, with load commands and segments.
**Usage:** "the Mach-O load commands list the dylibs to load."
**Related:** object file, dyld, sections

### section (.text)
**Meaning:** A named area of an object file holding a particular kind of content, such as code in .text or data in .data.
**Usage:** "the function landed in the .text section."
**Related:** object file, .data, linker

### relocation entry
**Meaning:** A record telling the linker or loader which code or data field to patch for a symbol or address.
**Usage:** "the relocation entry says to add the symbol's address at offset 12."
**Related:** linker, symbol, fixup

### assembler directive
**Meaning:** A line in assembly source that instructs the assembler rather than emitting an instruction, such as .align or .globl.
**Usage:** "the .align directive pads to a cache line boundary."
**Related:** assembler, section, alignment

### instruction set architecture (ISA)
**Meaning:** The documented contract of instructions, registers, addressing modes, and semantics a processor implements.
**Usage:** "the backend targets the base ISA plus vector extensions."
**Related:** target description, ABI, machine code

### JIT versus AOT
**Meaning:** The tradeoff between compiling at runtime with profiling knowledge and compiling ahead of time for startup speed and determinism.
**Usage:** "JIT versus AOT came down to startup latency versus peak throughput."
**Related:** JIT, AOT, profile-guided optimization

### tiered codegen
**Meaning:** Emitting quick unoptimized code first and replacing it with optimized code for hot functions later.
**Usage:** "tiered codegen keeps startup fast and warms up to optimized code."
**Related:** JIT, deoptimization, tier

### code generation cache
**Meaning:** Reusing previously generated machine code for identical IR or inputs to cut compile time.
**Usage:** "the codegen cache served the same template instantiation."
**Related:** incremental compilation, caching, IR

### assembly output
**Meaning:** The compiler's option to emit textual assembly instead of an object file for inspection or manual assembly.
**Usage:** "compile with the assembly output flag to inspect the loop."
**Related:** assembly, compiler driver, disassembly

### compiler driver
**Meaning:** The top-level program that invokes the front end, optimizer, backend, assembler, and linker in order.
**Usage:** "the compiler driver runs the assembler and linker for you."
**Related:** toolchain, linker, invocation

### target triple
**Meaning:** The conventional string naming an architecture, vendor, and operating system, used to pick the target configuration.
**Usage:** "pass the target triple for the cross build."
**Related:** cross-compilation, toolchain, ABI

### cross-compilation backend
**Meaning:** A backend configured to emit code for an architecture or OS other than the host.
**Usage:** "the cross-compilation backend targets the embedded ABI."
**Related:** cross-compilation, target triple, ABI

### machine model
**Meaning:** The backend's description of a specific processor's instruction set, registers, and scheduling resources.
**Usage:** "select the machine model for the target CPU."
**Related:** target description, scheduling, -mcpu

### scheduling model
**Meaning:** The target's table of instruction latencies, ports, and resources used by the scheduler.
**Usage:** "the scheduling model says the divide occupies the divider for ten cycles."
**Related:** instruction scheduling, latency, target description

### microarchitectural tuning
**Meaning:** Biasing codegen choices toward a specific processor generation's pipeline characteristics.
**Usage:** "tuning for the newer core changes the branch thresholds."
**Related:** scheduling model, machine model, prefetching

### prefetch instruction
**Meaning:** A target instruction hinting that a memory address will be accessed soon, bringing it toward cache.
**Usage:** "the backend inserted a prefetch instruction for the next row."
**Related:** prefetching, cache, latency

### prefetch distance
**Meaning:** How many iterations ahead a software prefetch targets to cover memory latency without evicting useful data.
**Usage:** "the prefetch distance is tuned to the latency and cache size."
**Related:** prefetching, loop, latency

### write-combining store
**Meaning:** A non-temporal or write-combining store that bypasses cache for streaming writes.
**Usage:** "streaming stores use non-temporal writes to avoid polluting cache."
**Related:** memory, cache, store

### atomic operation emission
**Meaning:** Lowering atomic reads, writes, and read-modify-write operations to target atomic instructions or library calls.
**Usage:** "the atomic store lowered to a release store."
**Related:** memory model, atomics, barriers

### memory barrier instruction
**Meaning:** A target instruction that constrains reordering of memory operations to enforce a memory order.
**Usage:** "the acquire barrier compiles to a fence instruction on this target."
**Related:** memory model, atomics, ordering

### fence (barrier)
**Meaning:** The machine-level instruction that orders memory accesses relative to a memory model.
**Usage:** "the fence separates the data store from the flag store."
**Related:** memory ordering, atomic, release/acquire

### cache-line padding
**Meaning:** Inserting padding so hot fields from different threads do not share a cache line and cause false sharing.
**Usage:** "cache-line padding removed the false sharing on the counter."
**Related:** false sharing, cache line, alignment

### false sharing
**Meaning:** Performance loss when threads write different variables that happen to share a cache line.
**Usage:** "false sharing showed up as cache-line ping-pong."
**Related:** cache line, concurrency, padding

### code size vs speed tradeoff
**Meaning:** The backend's balance between compact encodings and faster but larger code sequences.
**Usage:** "the size vs speed tradeoff favors shorter branches in this build."
**Related:** inlining budget, optimization level, code size

### branch range
**Meaning:** The maximum distance a relative branch instruction can reach, affecting layout and trampoline needs.
**Usage:** "the hot function was too far away for the short branch range."
**Related:** branch, relocation, trampoline

### trampoline
**Meaning:** A small jump sequence inserted when a call or branch target is out of direct range.
**Usage:** "the linker added a trampoline for the far-away function."
**Related:** branch range, linker, PLT

### thunk (codegen)
**Meaning:** A small wrapper routine that adjusts arguments or the this pointer before forwarding a call.
**Usage:** "the thunk fixes up the this pointer for the base class call."
**Related:** multiple inheritance, vtable, calling convention

### vtable (virtual method table)
**Meaning:** The per-class table of function pointers that implements dynamic dispatch in many language ABIs.
**Usage:** "the virtual call loads the function pointer from the vtable."
**Related:** virtual dispatch, ABI, indirect call

### devirtualization
**Meaning:** Converting an indirect virtual call into a direct call when the compiler can prove the dynamic type.
**Usage:** "devirtualization turned the virtual call into a direct call."
**Related:** vtable, inlining, optimization

### ABI stability
**Meaning:** The property that new versions of a binary interface can be used without rebuilding dependent code.
**Usage:** "adding a field to this struct breaks ABI stability."
**Related:** ABI, shared library, compatibility

### ABI break
**Meaning:** A change to binary interface details that requires dependents to be recompiled.
**Usage:** "the ABI break forced every plugin to rebuild."
**Related:** ABI stability, struct layout, versioning

### target features
**Meaning:** ISA extensions enabled for the target, such as vector widths, atomics, or crypto instructions.
**Usage:** "enable the modern target features for the app build."
**Related:** ISA, baseline, multiversioning

### baseline target
**Meaning:** The minimum ISA level the generated binary assumes, keeping it runnable on older processors.
**Usage:** "the baseline target avoids instructions newer than the base extension."
**Related:** target features, compatibility, dispatch

### function multiversioning
**Meaning:** Compiling multiple variants of a function for different target features and dispatching at runtime.
**Usage:** "function multiversioning picks the vector variant when the CPU supports it."
**Related:** target features, dispatch, IFUNC

### codegen testing (QEMU)
**Meaning:** Validating backend output by running generated code on an emulator or cross-target harness.
**Usage:** "codegen tests run the new instructions under an emulator."
**Related:** cross-compilation, testing, emulation

### superoptimizer
**Meaning:** A tool that searches for the optimal instruction sequence for a small code fragment.
**Usage:** "the superoptimizer found a shorter sequence for the hash step."
**Related:** peephole, instruction selection, optimization

### code generator testing (differential)
**Meaning:** Comparing generated code against a reference implementation across random inputs to catch backend bugs.
**Usage:** "differential testing exposed the bad immediate encoding."
**Related:** testing, correctness, fuzzing

### emission of relocations
**Meaning:** Recording relocations the linker must resolve in each emitted section.
**Usage:** "emission of relocations marked every call target as PLT-relative."
**Related:** relocation entry, linker, object file

### thread-local storage (TLS)
**Meaning:** Per-thread variable storage, lowered to specific access models and relocations by the backend.
**Usage:** "the backend lowers TLS access to the local-exec model."
**Related:** relocation, ELF, ABI

### TLS access model
**Meaning:** The chosen encoding for accessing thread-local variables, balancing generality and speed.
**Usage:** "choose the initial-exec TLS access model for the shared library."
**Related:** TLS, relocation, ELF