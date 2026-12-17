# Static Analysis

Terms for understanding a binary without running it: disassembly, decompilation, cross-references, calling conventions, symbols and structure recovery.

### disassembly (disasm)
**Meaning:** The translation of raw machine code bytes into human-readable assembly instructions, one instruction at a time.
**Usage:** "I pulled the disassembly around the crash address and spotted a null pointer dereference."
**Related:** disassembler, listing, instruction decoder, decompilation

### disassembler
**Meaning:** A tool that turns machine code into assembly text, either offline or inside a debugger.
**Usage:** "The disassembler split the jump table into twenty unreachable blocks, so I followed it manually."
**Related:** disassembly, IDA Pro, objdump, lifting

### linear sweep disassembly
**Meaning:** A disassembly strategy that decodes every byte sequentially from start to end, whether or not it is actually executed.
**Usage:** "Linear sweep flagged data as instructions after the inline string table."
**Related:** recursive descent disassembly, disassembler, instruction boundary, alignment

### recursive descent disassembly
**Meaning:** A disassembly strategy that starts at known entry points and follows control flow, decoding only reachable code.
**Usage:** "Recursive descent missed the handler because nothing branches to it; I added it as an entry point."
**Related:** linear sweep disassembly, control-flow graph, entry point, code xref

### decompilation
**Meaning:** The translation of assembly back into a higher-level, C-like representation that is easier to reason about.
**Usage:** "The decompiler lost the loop variable type, so I fixed it in the local types and regenerated."
**Related:** decompiler, pseudocode, type propagation, static analysis

### decompiler
**Meaning:** A tool that lifts machine code into readable pseudo-source, usually with inferred types and variable names.
**Usage:** "The decompiler output was clean enough to copy the algorithm straight into a script."
**Related:** decompilation, pseudocode, Hex-Rays, lifting, IR

### cross-reference (xref)
**Meaning:** A recorded link from one location in a binary to another: typically from a reference to the code or data it touches.
**Usage:** "I opened the xrefs on that string to find the function that prints the error."
**Related:** code xref, data xref, reference, call graph

### code xref
**Meaning:** A cross-reference from an instruction to another instruction, usually a branch, call or literal address.
**Usage:** "There are only two code xrefs to the validation routine; both go through the same wrapper."
**Related:** cross-reference, data xref, call site, branch target

### data xref
**Meaning:** A cross-reference from code or data to a data address such as a string, global or table.
**Usage:** "The data xrefs on that global showed it was written in one place and read in dozens."
**Related:** code xref, global variable, string reference, structure recovery

### control-flow graph (CFG)
**Meaning:** A directed graph of basic blocks connected by edges that represent possible transitions of execution.
**Usage:** "The CFG is a single chain with one dispatch at the top: that screams state machine."
**Related:** basic block, edge, call graph, obfuscation

### basic block
**Meaning:** A straight-line sequence of instructions with one entry and one exit, containing no internal branch.
**Usage:** "The whole validation logic lives in one basic block; the rest is error handling."
**Related:** control-flow graph, edge, fall-through, branch

### call graph
**Meaning:** A graph whose nodes are functions and whose edges are calls between them.
**Usage:** "The call graph shows every path to the crypto routine funnels through one dispatcher."
**Related:** control-flow graph, call site, depth-first ordering, function identification

### function identification
**Meaning:** The process of locating function boundaries in a binary that has lost its symbols.
**Usage:** "Function identification nailed most boundaries, but the tail-call optimization fooled the last few."
**Related:** function boundary, function prologue, entry point, signature

### function boundary
**Meaning:** The start and end address of a function as recovered by analysis or debug symbols.
**Usage:** "The boundary was off by one call because the function shares its epilogue with the neighbour."
**Related:** function prologue, epilogue, thunk, tail call

### function prologue
**Meaning:** The instructions at the start of a function that set up its stack frame and preserve registers.
**Usage:** "The prologue sets up a frame pointer and saves three registers; the meat comes after."
**Related:** epilogue, stack frame, frame pointer, calling convention

### function epilogue
**Meaning:** The instructions at the end of a function that restore the stack frame and return to the caller.
**Usage:** "Both exits jump to a single shared epilogue that restores the callee-saved registers."
**Related:** prologue, stack frame, return, tail call

### thunk
**Meaning:** A small piece of code that redirects a call to another address, often used for imports or compiler padding.
**Usage:** "This thunk just jumps into the import table entry, so I renamed it after the API."
**Related:** tail call, import thunk, jump, wrapper

### tail call
**Meaning:** A call that is the last action of a function and is often compiled into a jump instead of a call.
**Usage:** "The tail call means this function has no epilogue of its own."
**Related:** jump, thunk, function boundary, optimization

### calling convention
**Meaning:** The agreed rule for how arguments are passed, who cleans the stack and which registers are preserved.
**Usage:** "If we call it with the wrong calling convention the stack is trashed on return."
**Related:** cdecl, stdcall, fastcall, thiscall

### cdecl
**Meaning:** The calling convention where arguments are pushed on the stack and the caller cleans them up, used widely on x86.
**Usage:** "Variadic functions force cdecl because only the caller knows how many arguments there were."
**Related:** calling convention, stdcall, stack cleanup, variadic

### stdcall
**Meaning:** The x86 calling convention where arguments are passed on the stack and the callee cleans them up.
**Usage:** "Windows API functions almost all use stdcall, so the `ret 8` at the end is expected."
**Related:** calling convention, cdecl, WinAPI, stack cleanup

### fastcall
**Meaning:** A calling convention that passes the first arguments in registers to reduce stack traffic.
**Usage:** "The first two arguments arrive in ECX and EDX, so this is fastcall, not stdcall."
**Related:** calling convention, thiscall, register argument, x64 calling convention

### thiscall
**Meaning:** The calling convention used by C++ member functions, passing `this` in a register on x86.
**Usage:** "ECX holds the object pointer, so it's thiscall and the struct starts at the address in ECX."
**Related:** calling convention, member function, vtable, fastcall

### x64 calling convention
**Meaning:** The standard argument-passing rules for 64-bit code, which pass the first few arguments in registers.
**Usage:** "On x64 we only see four register arguments, so the rest are spilled on the stack."
**Related:** calling convention, register argument, shadow space, stack unwinding

### stack frame
**Meaning:** The per-call region of the stack storing saved registers, local variables and arguments.
**Usage:** "The stack frame is 0x40 bytes, mostly for two local buffers."
**Related:** frame pointer, local variable, stack offset, prologue

### frame pointer
**Meaning:** A register (commonly EBP/RBP) that points at a fixed position in the stack frame so locals and args are at constant offsets.
**Usage:** "Frame pointer omission makes the offsets relative to RSP, which shifts with every push."
**Related:** stack frame, stack offset, prologue, frame pointer omission

### stack unwinding
**Meaning:** The process of walking back through stack frames to recover the call chain, using frame pointers or unwind metadata.
**Usage:** "The backtrace ended early because an exception handler skipped the unwind info."
**Related:** call stack, unwind info, exception handling, frame pointer

### import table
**Meaning:** The PE/ELF table listing external functions and data the binary needs from shared libraries.
**Usage:** "Nothing in the import table hints at networking, so the resolver must be resolving APIs dynamically."
**Related:** export table, IAT, imported function, ordinal

### export table
**Meaning:** The list of functions and data a module makes available to other modules.
**Usage:** "The export table is empty, which tells us this is an executable and not a library."
**Related:** import table, exported symbol, ordinal, EAT

### imported function
**Meaning:** A function that the binary calls but does not define itself; it resolves to a library at load time.
**Usage:** "The imported function list is almost a map of the program's capabilities."
**Related:** import table, IAT, library, API monitoring

### ordinal
**Meaning:** An index into a module's export table used to import a function when no name is present.
**Usage:** "This callback is imported by ordinal only, so we have to map the ordinal to a name ourselves."
**Related:** export table, import table, name mangling

### import address table (IAT)
**Meaning:** The array of resolved addresses that an executable reads when calling imported functions.
**Usage:** "Reading the IAT at runtime gave us the resolved address of every WinAPI import."
**Related:** import table, IAT hook, imported function, dynamic resolution

### signature
**Meaning:** A byte pattern or metadata record used to recognise a function, library or structure automatically.
**Usage:** "The signature matched a hundred functions in the binary but only one in the crypto library."
**Related:** FLIRT, byte pattern, fingerprint, library identification

### FLIRT signature
**Meaning:** A Fast Library Identification and Recognition Technology record that matches known library functions in IDA.
**Usage:** "Applying the FLIRT signatures renamed half the functions back to their CRT names."
**Related:** signature, library identification, IDA Pro, pattern

### byte pattern signature
**Meaning:** A short sequence of bytes (often with wildcards) used to locate a specific spot in a binary across versions.
**Usage:** "A three-instruction byte pattern found the function even after the update moved it."
**Related:** signature, wildcard, pattern scan, version tracking

### structure recovery
**Meaning:** The reconstruction of a data layout (fields, offsets, sizes) from how a program reads and writes memory.
**Usage:** "Structure recovery gave us a 0x18-byte struct with a pointer at offset 0x10."
**Related:** struct layout, field offset, type propagation, local types

### struct layout inference
**Meaning:** The act of deducing field names, types and offsets of a structure from access patterns.
**Usage:** "Access patterns plus the constructor prologue gave us the full struct layout inference."
**Related:** structure recovery, field offset, padding, vtable

### local types
**Meaning:** A user-editable type database in an analyzer where recovered structs and prototypes are stored.
**Usage:** "I added the recovered struct to local types and immediately the decompiler cleaned up."
**Related:** types database, structure recovery, header file, type propagation

### header file
**Meaning:** A source-level type and prototype file imported into an analyzer to improve decompilation.
**Usage:** "Importing the Windows header file retyped every API call in one pass."
**Related:** local types, signature, PDB, API definitions

### PDB (program database)
**Meaning:** A debug-symbol file containing function names, types, and line information for a binary.
**Usage:** "The PDB was shipped alongside the executable, so we had every function name for free."
**Related:** debug symbols, public symbols, symbol server, line numbers

### symbol table
**Meaning:** A table linking names to addresses inside a binary or object file.
**Usage:** "The ELF symbol table survived the strip because the dynamic table is still present."
**Related:** stripped binary, debug symbols, symbol, linking

### stripped binary
**Meaning:** A binary whose symbol table and debugging information have been removed.
**Usage:** "The binary is stripped, so everything must be named by hand or matched by signature."
**Related:** symbol table, function identification, signature, names

### name mangling
**Meaning:** The encoding of namespaces, classes and parameter types into a linker symbol, as C++ compilers do.
**Usage:** "The mangled name decodes to an `operator<<` overload, which tells us the class is a stream."
**Related:** demangling, RTTI, exported symbol, C++

### demangling
**Meaning:** The decoding of a mangled symbol back into a readable C++ signature.
**Usage:** "Demangling turned `_ZN4Shop5totalEv` into `Shop::total(void)`."
**Related:** name mangling, symbol, RTTI

### RTTI (run-time type information)
**Meaning:** Compiler-generated type metadata that lets C++ code identify objects at runtime across an inheritance tree.
**Usage:** "The RTTI list gave us the class hierarchy without opening a single function."
**Related:** vtable, name mangling, class hierarchy, structure recovery

### vtable (virtual function table)
**Meaning:** A per-class array of function pointers used to implement virtual dispatch in C++.
**Usage:** "The first field of the object is a vtable pointer, and the table lists eleven methods."
**Related:** thiscall, RTTI, vtable hook, member function

### string reference
**Meaning:** An occurrence of a readable string in the binary and its cross-references.
**Usage:** "One string reference in an error path led straight to the license check."
**Related:** data xref, cross-reference, heuristic, identification

### jump table
**Meaning:** A table of branch targets used to implement dense switch statements via an indexed indirect jump.
**Usage:** "The jump table has 32 entries; I named each one as a state in the parser."
**Related:** switch recovery, indirect jump, basic block, dispatch

### switch statement recovery
**Meaning:** The process of reconstructing a switch from an indirect jump and its target table.
**Usage:** "Switch statement recovery was lost because the table is obfuscated behind an offset."
**Related:** jump table, indirect jump, control-flow graph, decompiler

### indirect jump
**Meaning:** A jump whose destination is computed at runtime from a register or memory location.
**Usage:** "The indirect jump reads from the table at RDX, so we dumped the table to see all targets."
**Related:** jump table, switch recovery, virtual call, dispatch

### pseudocode
**Meaning:** The higher-level, source-like output a decompiler produces for a function.
**Usage:** "The pseudocode is 200 lines, but the core loop is just four lines."
**Related:** decompilation, decompiler, type propagation, variable renaming

### type propagation
**Meaning:** The inference of variable and expression types across the decompiler's analysis from usage.
**Usage:** "Once the pointer type propagated, the decompiler stopped showing accesses as raw offsets."
**Related:** decompilation, structure recovery, local types, inference

### local variable identification
**Meaning:** The attribution of stack or register slots to distinct source-level variables.
**Usage:** "Local variable identification merged two separate flags into one slot because both were reused."
**Related:** stack variable, decompiler, variable renaming, stack offset

### stack variable
**Meaning:** A variable stored at a fixed offset within a function's stack frame.
**Usage:** "The stack variable at `rbp-0x24` holds the loop counter."
**Related:** stack frame, local variable, stack offset, frame pointer

### argument recovery
**Meaning:** The reconstruction of a function's parameter list from how the calling convention uses registers and stack.
**Usage:** "Argument recovery gave us six parameters, three of them pointers to input buffers."
**Related:** calling convention, prototype, decompiler, local types

### library identification
**Meaning:** The identification of statically linked library code within a binary, usually by signature matching.
**Usage:** "Library identification tagged the compression routine as zlib, which saved hours."
**Related:** FLIRT, signature, compiler detection, library function recognition

### compiler fingerprinting
**Meaning:** The inference of which compiler, version and optimization level built a binary from code and metadata patterns.
**Usage:** "The library call idiom and the prologue pattern point to a specific MSVC version."
**Related:** optimization level, library identification, pattern, identification

### optimization level detection
**Meaning:** Determining whether code was compiled optimized or in debug mode from structure and idioms.
**Usage:** "No frame pointer, aggressive inlining, and no call to a stack check routine imply full optimization."
**Related:** compiler fingerprinting, inlining, prologue, tail call

### dead code elimination
**Meaning:** Removing code that can never execute or whose result is unused, done by compilers and by analysts for readability.
**Usage:** "The compiler's dead code elimination left only the fast path, which is why the function looks short."
**Related:** optimization, code coverage, reachability, basic block

### constant folding
**Meaning:** The compile-time evaluation of an expression whose operands are constant; also a decompiler cleanup pass.
**Usage:** "Constant folding turned the hash into one immediate value, so we searched for that literal."
**Related:** optimization, immediate, decompiler, pattern

### dominator tree
**Meaning:** A tree over a control-flow graph where each node dominates all paths to its descendants, used to find loops and structure.
**Usage:** "The dominator tree showed the dispatcher block dominates every case block."
**Related:** control-flow graph, loop detection, SSA form, basic block

### loop detection
**Meaning:** The identification of loops in a control-flow graph by finding back edges and strongly connected components.
**Usage:** "Loop detection grouped the nine blocks into one loop with a single exit."
**Related:** dominator tree, back edge, control-flow graph, basic block

### SSA form (static single assignment)
**Meaning:** An intermediate representation where each variable is assigned once, making data-flow analysis explicit.
**Usage:** "The lift to SSA exposed the constant being computed in a register chain."
**Related:** data flow, intermediate representation, decompiler, dominator tree

### intermediate representation (IR)
**Meaning:** A normalized representation between machine code and source code, easy to analyse and rewrite.
**Usage:** "Working at IR level let us write one pass that handled every architecture."
**Related:** lifting, SSA form, VEX IR, P-code

### lifting
**Meaning:** Translating low-level instructions into a higher-level representation such as IR or pseudocode.
**Usage:** "Lifting x86 semantics gave us expressions instead of mnemonics."
**Related:** intermediate representation, decompiler, VEX IR, P-code

### VEX IR
**Meaning:** The IR format used by Valgrind and several analysis tools, describing each instruction as statements and expressions.
**Usage:** "The VEX IR dump showed the memory read clearly separated from the arithmetic."
**Related:** intermediate representation, lifting, memory access, taint analysis

### P-code
**Meaning:** An architecture-neutral instruction set used by Ghidra to model CPU semantics for analysis and emulation.
**Usage:** "The P-code for a call instruction makes parameters and the return target explicit."
**Related:** intermediate representation, lifting, emulation, decompiler

### binary diffing (bin-diff)
**Meaning:** Comparing two binaries to identify matched functions and the changes between them.
**Usage:** "Binary diffing between the two versions matched 2,300 functions and flagged the changed checks."
**Related:** similarity, patch diffing, function matching, version tracking

### similarity hashing
**Meaning:** Hashing a file or code fragment in a way that preserves similarity, so near variants share a hash.
**Usage:** "Similarity hashing clustered the samples into one family."
**Related:** binary diffing, clustering, fingerprint, family attribution

### entry point
**Meaning:** The address where execution begins, as given in the executable's header; TLS callbacks run even before it. In firmware it is the reset handler from the vector table.
**Usage:** "The entry point is not `main`; it is the CRT startup that calls `main`."
**Related:** startup routine, TLS callback, function identification, OEP

### listing
**Meaning:** The full disassembly document of a binary, mixing code and data in address order.
**Usage:** "I scrolled the listing to the data segment and defined the table."
**Related:** disassembly, disassembler, segment

### mnemonic
**Meaning:** The short human-readable name of an instruction, such as `mov` or `jmp`.
**Usage:** "The mnemonic alone is not enough; the operand tells you whether it is a call or a jump."
**Related:** operand, instruction, disassembly

### operand
**Meaning:** A value or location used by an instruction: register, immediate, or memory reference.
**Usage:** "The second operand is a memory read through RSI, so we typed it as `char*`."
**Related:** mnemonic, immediate, addressing mode, instruction

### unwind info
**Meaning:** Metadata that describes how to restore registers and the stack after a function's prologue has run.
**Usage:** "The unwind info confirms the function touches RSP only in its prologue."
**Related:** stack unwinding, exception handling, exception directory, frame pointer

### exception handling
**Meaning:** The language or OS mechanism by which code resumes from faults, often stored as tables in the binary.
**Usage:** "The exception handling table has one handler for the whole function, which we analysed next."
**Related:** unwind info, structured exception handling, landing pad, stack unwinding

### structured exception handling (SEH)
**Meaning:** The Windows mechanism for handling faults across nested frames, visible in the binary as handler records.
**Usage:** "A suspicious `__try` block in the decompiler hinted at an anti-debug trick."
**Related:** exception handling, unwind info, VEH, anti-debug

### global variable
**Meaning:** A variable at a fixed address shared across a module, reachable by direct reference from code.
**Usage:** "The global variable holding the license key is written once and read on every check."
**Related:** data xref, segment, reference, symbol

### array recovery
**Meaning:** Inferring the base address, element type and length of an array from indexed access patterns.
**Usage:** "The loop bound `cmp esi, 0x10` and the stride of four bytes gave us a 16-entry array of dwords."
**Related:** structure recovery, loop detection, indexing, type propagation

### enumerator recovery
**Meaning:** Reconstructing an enum from the distinct constants compared against a single variable.
**Usage:** "Enumerator recovery listed seven states, each matching a case in the switch."
**Related:** switch recovery, constant folding, decompiler, local types

### compiler padding
**Meaning:** Extra bytes inserted into structures or between functions for alignment purposes.
**Usage:** "The four bytes before the pointer are compiler padding, not a separate field."
**Related:** structure recovery, alignment, padding, struct layout

### alignment
**Meaning:** The rule by which fields, code and sections start at addresses of a particular multiple.
**Usage:** "The struct reads are all 8-byte aligned, so the layout targets x64."
**Related:** padding, structure recovery, section, offset

### section
**Meaning:** A named region of a binary with a purpose such as code, constants, data or resources.
**Usage:** "The string sits in the section marked read-only, so it cannot be a buffer."
**Related:** segment, header, section table, memory protection

### fingerprint
**Meaning:** A compact summary of code or binary traits used for identification and clustering.
**Usage:** "The function-level fingerprint matched across three firmware versions."
**Related:** similarity hashing, signature, clustering, identification

### pattern scan
**Meaning:** Searching for a byte pattern, often with wildcards, to find a target address inside a memory image.
**Usage:** "A pattern scan for the function prologue and a nearby constant found the target reliably."
**Related:** signature, byte pattern, wildcard, hooking

### wildcard
**Meaning:** A placeholder in a byte pattern that matches any byte, used to ignore fields that change between versions.
**Usage:** "The call offset varies, so I wildcarded those four bytes."
**Related:** pattern scan, signature, byte pattern

### identification
**Meaning:** Naming a code region, function or data structure by matching it against known knowledge.
**Usage:** "The identification of the routine as a base64 decoder explained the strange constants."
**Related:** library identification, signature, fingerprint, naming

### renaming
**Meaning:** Assigning meaningful names to recovered functions, variables and structures in an analyzer.
**Usage:** "Renaming the function after its effect made the call graph readable."
**Related:** symbolication, function identification, local types, naming

### symbolication
**Meaning:** Replacing raw addresses in a trace or listing with symbol names.
**Usage:** "Symbolication mapped the stall address to a mutex wait inside the audio thread."
**Related:** symbol table, backtrace, renaming, PDB

### Hex-Rays
**Meaning:** The decompiler component shipped with IDA Pro that produces C-like pseudocode.
**Usage:** "Hex-Rays produced a clean loop after I retyped the pointer argument."
**Related:** decompiler, decompilation, IDA Pro, pseudocode

### objdump
**Meaning:** A command-line disassembler for object files and executables.
**Usage:** "A quick objdump of the section headers showed which regions are executable."
**Related:** disassembler, listing, tooling, section

### back edge
**Meaning:** An edge in a control-flow graph that points backwards, forming a loop.
**Usage:** "The back edge jumps from the end of the block back to the top of the loop."
**Related:** loop detection, control-flow graph, basic block

### call site
**Meaning:** The instruction address where a function invokes another function.
**Usage:** "The call site in the error path is the only caller of the cleanup routine."
**Related:** call graph, xref, call, reference

### variadic function
**Meaning:** A function accepting a variable number of arguments, typically using a format string or explicit count.
**Usage:** "The variadic function uses cdecl so the caller knows how many arguments to pop."
**Related:** cdecl, calling convention, argument recovery, format string

### data flow
**Meaning:** The tracking of where values come from and where they go through registers and memory.
**Usage:** "Data flow analysis showed the key bytes come from the import table, not a constant."
**Related:** taint analysis, SSA form, propagation, def-use chain

### def-use chain
**Meaning:** A link between a definition of a value and each use of it, used to reason about variable lifetimes.
**Usage:** "The def-use chain showed the flag is set once and read nowhere."
**Related:** data flow, SSA form, dead code elimination, variable

### heuristic
**Meaning:** A rule of thumb used by analysis tools to guess meaning without proof.
**Usage:** "The heuristic marked it as `strcpy`, but the length argument says otherwise."
**Related:** signature, identification, decompiler, false positive

### false positive
**Meaning:** A match or classification produced by analysis that is not actually correct.
**Usage:** "The library signature gave a false positive on the function next door."
**Related:** signature, heuristic, verification, identification

### fan-in
**Meaning:** The count of incoming references to a function or block, a measure of how much depends on it.
**Usage:** "The high fan-in on this encoder suggests it is a shared helper called by every output format."
**Related:** call graph, xref, call site, fan-out

### fan-out
**Meaning:** The count of outgoing references from a function or block, a measure of its complexity and dependencies.
**Usage:** "Fan-out of fifty means the function touches half the API surface."
**Related:** call graph, xref, dependency, complexity
