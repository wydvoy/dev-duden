# Decompilation to Source

Terms for recovering readable, ideally byte-matching, source from a compiled game binary.

### decompilation (decomp)
**Meaning:** Reconstruction of higher-level source code, or something close to it, from a compiled binary. The result aims to be readable and recompilable, not identical to the original text.
**Usage:** "Decompilation gave us readable C for most of the engine, but the renderer still needs manual cleanup."
**Related:** decompiler output, function matching, structure recovery, recompilable source

### decompiler output quality (decompiler readability)
**Meaning:** The closeness of generated code to code a human would write, measured by naming, control flow, and type fidelity. Poor output compiles but resists maintenance.
**Usage:** "Decompiler output quality drops sharply around the inlined math routines."
**Related:** decompilation, pseudo-C, goto-heavy output, type reconstruction

### pseudo-C (pseudo-C output)
**Meaning:** Decompiler output in a C-like syntax that captures control flow and expressions without being compilable C. It is a reading aid first and a starting point second.
**Usage:** "The pseudo-C for the save routine is clear once we rename the stack variables."
**Related:** decompiler output quality, recompilable source, variable recovery, cleanup pass

### recompilable source (matching source)
**Meaning:** Reconstructed source that compiles, and in strict projects compiles to bytes identical to the original. Readability and byte identity pull in opposing directions.
**Usage:** "Recompilable source is the goal: every file should build without manual patching."
**Related:** function matching, byte matching, shiftability, decompilation project

### function matching (matched function)
**Meaning:** The workflow of rewriting one decompiled function in source until the compiler emits identical bytes to the original. Matching is proven by comparing disassembly, not by eye.
**Usage:** "Function matching for the collision routine took a week of register-allocation arguments."
**Related:** byte matching, shiftability, matching percentage, compiler archaeology

### byte matching (byte-identical matching)
**Meaning:** A project rule that regenerated code must produce exactly the original bytes, instruction for instruction. It turns correctness into a diff.
**Usage:** "Byte matching means a single wrong register allocation fails the build check."
**Related:** function matching, matching percentage, shiftability, original build comparison

### shiftability (shiftable code)
**Meaning:** The property that maturing or reedited source still compiles near-identically even after surrounding code changes. Non-shiftable matches depend on fragile compiler quirks.
**Usage:** "Shiftability is poor in the early files: add a variable and three functions stop matching."
**Related:** function matching, byte matching, compiler version pinning, matching percentage

### matching percentage (percent matched)
**Meaning:** A decompilation project's running score of how much of the binary is reproduced byte-identically. It tracks progress but says nothing about readability.
**Usage:** "Matching percentage hit ninety percent after the audio driver landed."
**Related:** byte matching, decompilation project milestones, function matching, shiftable code

### decompilation project milestones (decomp milestones)
**Meaning:** Staged goals for a decompilation effort, such as booting, reaching a menu, or matching a subsystem. Milestones sequence work by risk, not by file order.
**Usage:** "Decompilation project milestones put a playable loop before the peripheral drivers."
**Related:** matching percentage, boot milestone, subsystem matching, bring-up order

### boot milestone (first boot)
**Meaning:** The point at which reconstructed code runs from power-on or launch to a stable early screen. It validates the foundation before gameplay code is matched.
**Usage:** "The boot milestone finally reached the logo screen without the original binary."
**Related:** decompilation project milestones, bring-up order, asset extraction

### subsystem matching (per-subsystem matching)
**Meaning:** Matching functions grouped by game subsystem, such as audio, input or rendering, rather than by address order. It lets teams parallelise by expertise.
**Usage:** "Subsystem matching assigns the audio driver to the audio specialist."
**Related:** matching percentage, function matching, decompilation project milestones

### function boundary recovery (function splitting)
**Meaning:** Determining where one function ends and the next begins in stripped code. Boundaries come from call targets, prologues, and unreachable-data analysis.
**Usage:** "Function boundary recovery found twelve functions hiding inside one oversized blob."
**Related:** control-flow graph recovery, symbol recovery, prologue pattern, frame recovery

### prologue pattern (function prologue recognition)
**Meaning:** Recognisable instruction sequences that open a guest function, such as stack-frame setup and register saves. Patterns seed boundary and frame recovery.
**Usage:** "The prologue pattern missed the leaf functions that never touch the stack."
**Related:** function boundary recovery, frame recovery, stack frame layout, symbol recovery

### stack frame layout (frame layout)
**Meaning:** The arrangement of saved registers, locals, spill slots and arguments in a function's stack frame. Recovering it is prerequisite to naming locals correctly.
**Usage:** "Stack frame layout shows three hidden spill slots the decompiler called variables."
**Related:** frame recovery, variable recovery, local variable naming, register allocation reconstruction

### frame recovery (frame reconstruction)
**Meaning:** Inference of a function's frame size, saved registers and argument locations from its code. Errors here cascade into every local's type and name.
**Usage:** "Frame recovery had the return address one slot off, so every argument looked wrong."
**Related:** stack frame layout, prologue pattern, argument recovery, variable recovery

### argument recovery (parameter recovery)
**Meaning:** Determining a function's parameters, their types, and which registers or stack slots carry them. Recovery combines call sites with the callee's own usage.
**Usage:** "Argument recovery confirmed the fourth parameter is a flags word, not a pointer."
**Related:** calling convention inference, type reconstruction, frame recovery, function signature recovery

### function signature recovery (signature reconstruction)
**Meaning:** Rebuilding a function's return type and parameter list as a usable declaration. A wrong signature poisons every caller that uses it.
**Usage:** "Function signature recovery starts from the callers because the callee hides its intent."
**Related:** argument recovery, calling convention inference, type reconstruction, prototype reconstruction

### calling convention inference (convention detection)
**Meaning:** Inferring which registers and stack slots a binary uses for arguments and returns at each call. Inference usually runs per function, not per binary.
**Usage:** "Calling convention inference showed this codebase passes structs by hidden pointer."
**Related:** argument recovery, ABI differences, register convention, function signature recovery

### register convention (register usage convention)
**Meaning:** The de facto agreement in a binary about which registers hold arguments, temporaries, and preserved values. It may differ from any documented ABI.
**Usage:** "The register convention here is consistent enough that the decompiler can trust it."
**Related:** calling convention inference, argument recovery, register allocation reconstruction

### variable recovery (local recovery)
**Meaning:** Promotion of stack slots and registers into named local variables with a plausible lifetime. Good recovery renames temporaries the compiler invented.
**Usage:** "Variable recovery merged six decompiler temporaries into one loop counter."
**Related:** stack frame layout, local variable naming, SSA reconstruction, type reconstruction

### local variable naming (local naming)
**Meaning:** Replacing generated names like v3 and a2 with names reflecting purpose. Naming is where a decompilation becomes maintainable source.
**Usage:** "Local variable naming took longer than matching: names are a review argument."
**Related:** variable recovery, symbol recovery, glyph naming, cleanup pass

### symbol recovery (name recovery)
**Meaning:** Restoring function and data names lost when a binary was stripped. Sources include debug remnants, strings, cross-references and community knowledge.
**Usage:** "Symbol recovery started from string cross-references to find the save functions."
**Related:** name recovery glyphs, string cross-reference, data symbol recovery, debug symbol remnants

### name recovery glyphs (glyphs)
**Meaning:** Short tags or placeholders assigned to unnamed symbols so tools and humans can refer to them consistently. Glyphs graduate to real names as evidence accumulates.
**Usage:** "Name recovery glyphs like func_80012AB0 keep references stable while we investigate."
**Related:** symbol recovery, local variable naming, symbol database

### symbol database (symbol map database)
**Meaning:** A maintained mapping from addresses to names, types and notes shared across a decompilation project. It is the project's collective memory.
**Usage:** "The symbol database is the source of truth, not anyone's local notes."
**Related:** symbol recovery, address notes, cross-reference database, glyph naming

### debug symbol remnants (leftover symbols)
**Meaning:** Surviving fragments of debug information in a release binary, such as section names or stray exports. Even fragments anchor large amounts of recovery.
**Usage:** "Debug symbol remnants in the symbol table named the whole scheduler module."
**Related:** symbol recovery, stripped binary, section name recovery

### stripped binary (symbol-stripped binary)
**Meaning:** A binary with names and debug data removed, leaving only code and data at addresses. Recovery on stripped binaries is inference all the way down.
**Usage:** "The stripped binary gives us addresses only, so every name is an inference."
**Related:** debug symbol remnants, symbol recovery, function boundary recovery

### string cross-reference (string xref)
**Meaning:** A reference from code to a string literal, used to identify functions, messages and data owners. Strings are often the richest naming evidence in a stripped binary.
**Usage:** "String cross-reference to the error message identified the asset loader instantly."
**Related:** symbol recovery, data symbol recovery, asset extraction, function identification

### data symbol recovery (global recovery)
**Meaning:** Identifying global variables, tables and buffers and inferring their owners and types. Globals are named by who reads and writes them.
**Usage:** "Data symbol recovery named the globals by their access patterns in the update loop."
**Related:** symbol recovery, global variable naming, type reconstruction, structure recovery

### global variable naming (global naming)
**Meaning:** Assigning meaningful names to address-identified globals based on usage evidence. Convention keeps names stable across the whole project.
**Usage:** "Global variable naming follows the subsystem prefix so searches stay useful."
**Related:** data symbol recovery, symbol database, naming convention

### type reconstruction (type inference decomp)
**Meaning:** Inferring scalar, pointer, array and struct types for variables and fields from how they are accessed. Types turn addresses into meaningful fields.
**Usage:** "Type reconstruction from field offsets revealed a twelve-byte vector struct."
**Related:** structure recovery, field offset analysis, prototype reconstruction, variable recovery

### structure recovery (struct reconstruction)
**Meaning:** Rebuilding struct layouts, field types and sizes from repeated offset patterns. Recovered structs are reused across every function touching the type.
**Usage:** "Structure recovery merged three guessed structs into the one real entity struct."
**Related:** type reconstruction, field offset analysis, struct layout recovery, common type database

### field offset analysis (offset pattern analysis)
**Meaning:** Studying the offsets at which a base pointer is dereferenced to infer field positions and struct size. Consistent offsets are the fingerprint of a struct.
**Usage:** "Field offset analysis shows fields at 0, 4, and 16, so padding fills the gap at 8."
**Related:** structure recovery, type reconstruction, struct layout recovery

### struct layout recovery (layout inference)
**Meaning:** Determining a struct's total size, alignment and field order, including padding the original compiler inserted. Layout must match to compile identically.
**Usage:** "Struct layout recovery had to account for the compiler's four-byte tail padding."
**Related:** field offset analysis, structure recovery, alignment reconstruction, byte matching

### common type database (shared type library)
**Meaning:** A project-wide collection of recovered structs and typedefs reused instead of redefined per file. Shared types keep matching and readability aligned.
**Usage:** "The common type database stopped five files defining the same guessed entity struct."
**Related:** structure recovery, type reconstruction, decompilation project infrastructure

### prototype reconstruction (declaration reconstruction)
**Meaning:** Writing a trustworthy declaration for a function, including its parameter and return types. Prototypes are the headers of a decompilation.
**Usage:** "Prototype reconstruction for the scheduler exposed a hidden context pointer."
**Related:** function signature recovery, argument recovery, common type database

### enum recovery (enumerant reconstruction)
**Meaning:** Recovering enumerations from switch cases, comparisons and value ranges. Recovered enums replace magic numbers in reconstructed source.
**Usage:** "Enum recovery turned raw comparisons into named input states."
**Related:** type reconstruction, magic number replacement, switch recovery

### magic number replacement (constant naming)
**Meaning:** Replacing bare numeric constants with named constants or enums once their meaning is known. It is a readability pass after matching, done carefully.
**Usage:** "Magic number replacement waited until matching was stable, so values stayed checkable."
**Related:** enum recovery, constant recovery, cleanup pass, shiftability

### constant recovery (immediate recovery)
**Meaning:** Interpreting immediate operands as sizes, masks, addresses or enum values instead of raw numbers. Meaning decides whether a name is warranted.
**Usage:** "Constant recovery identified the mask as a channel-enable bitfield."
**Related:** magic number replacement, type reconstruction, flag word recovery

### flag word recovery (bitfield recovery)
**Meaning:** Rebuilding the meaning of individual bits in a flags or status word. Each bit gets its evidence from a test or a producer.
**Usage:** "Flag word recovery mapped bit three to the dirty-render flag."
**Related:** constant recovery, bitfield layout, enum recovery

### bitfield layout (bitfield reconstruction)
**Meaning:** Recovering bitfield widths and order inside a word from shifts, masks and stores. Layout errors corrupt every packed field.
**Usage:** "Bitfield layout was the reason the input struct never matched."
**Related:** flag word recovery, structure recovery, alignment reconstruction

### alignment reconstruction (padding recovery)
**Meaning:** Inferring compiler-inserted padding from struct size, member offsets and access widths. Padding is invisible in source but decisive for matching.
**Usage:** "Alignment reconstruction added an explicit pad field the original compiler generated."
**Related:** struct layout recovery, field offset analysis, byte matching

### array type recovery (buffer type inference)
**Meaning:** Determining element type, stride and length bounds for indexed accesses. Stride evidence usually comes from the indexing arithmetic itself.
**Usage:** "Array type recovery found the stride is twenty bytes, matching the particle struct."
**Related:** type reconstruction, structure recovery, indexing pattern analysis

### indexing pattern analysis (scaled-index analysis)
**Meaning:** Reading address arithmetic (base, scale, index) to infer array element types and sizes. Patterns repeat across every access to the same array.
**Usage:** "Indexing pattern analysis confirmed a struct array, not a byte buffer."
**Related:** array type recovery, type reconstruction, field offset analysis

### pointer type recovery (pointer inference)
**Meaning:** Deciding what a pointer points to from dereference offsets and passed arguments. Pointer types propagate through the call graph.
**Usage:** "Pointer type recovery followed the entity pointer into three subsystem headers."
**Related:** type reconstruction, argument recovery, structure recovery

### function pointer recovery (indirect call typing)
**Meaning:** Typing a stored code address as a function pointer with a specific signature. Signature evidence comes from its call sites.
**Usage:** "Function pointer recovery typed the dispatch table entries as update callbacks."
**Related:** pointer type recovery, callback signature, indirect branch resolution

### vtable recovery (virtual table reconstruction)
**Meaning:** Rebuilding a C++ virtual table from a constructor's stored table pointer and the functions it lists. It restores object-oriented structure to flat code.
**Usage:** "Vtable recovery named the base class methods before any derived class was touched."
**Related:** structure recovery, inheritance recovery, function pointer recovery, RTTI recovery

### inheritance recovery (class hierarchy recovery)
**Meaning:** Reconstructing base and derived classes from shared prefixes, vtables and constructors. Hierarchy recovery is where C++ decompilations are won or lost.
**Usage:** "Inheritance recovery showed the enemy struct extends the actor struct."
**Related:** vtable recovery, structure recovery, RTTI recovery, constructor recovery

### RTTI recovery (run-time type information recovery)
**Meaning:** Extracting type names and hierarchy data the runtime keeps for dynamic casts. RTTI, when present, is gold for naming.
**Usage:** "RTTI recovery handed us three class names verbatim."
**Related:** vtable recovery, symbol recovery, inheritance recovery

### constructor recovery (ctor reconstruction)
**Meaning:** Recognising constructor code that initialises fields and stores a vtable pointer. Constructors are the fastest route to a struct's identity.
**Usage:** "Constructor recovery revealed every field the class owns."
**Related:** vtable recovery, structure recovery, inheritance recovery, field offset analysis

### goto-heavy output (goto spaghetti decompiler output)
**Meaning:** Decompiler output structured around explicit jumps instead of structured loops and conditionals. Heavy goto use signals failed structure recovery.
**Usage:** "Goto-heavy output in the state machine hid a simple switch statement."
**Related:** decompiler output quality, structured control flow recovery, switch recovery

### structured control flow recovery (control flow structuring)
**Meaning:** Lifting branches back into if, loop and switch statements a human writes. Structure recovery is the difference between reading and decoding.
**Usage:** "Structured control flow recovery collapsed forty gotos into two loops and a switch."
**Related:** goto-heavy output, switch recovery, loop recovery, decompiler output quality

### switch recovery (case statement recovery)
**Meaning:** Recognising jump-table dispatch and rebuilding it as a switch with named cases. Cases often double as an enum recovery source.
**Usage:** "Switch recovery restored the seven enemy states as named cases."
**Related:** jump table recovery, enum recovery, structured control flow recovery

### loop recovery (loop recognition decompilation)
**Meaning:** Identifying loop shapes, induction variables and exit conditions in recovered flow. Correct loops are necessary for both readability and matching.
**Usage:** "Loop recovery found the induction variable the compiler had strength-reduced."
**Related:** structured control flow recovery, induction variable recovery, goto-heavy output

### induction variable recovery (counter variable recovery)
**Meaning:** Recognising the variable that advances each iteration and defines loop bounds. Strength reduction often hides the simple counter.
**Usage:** "Induction variable recovery exposed the original index before optimisation rewrote it."
**Related:** loop recovery, structured control flow recovery, variable recovery

### SSA reconstruction (static single assignment rebuilding)
**Meaning:** Rebuilding single-assignment form with phi nodes at joins so data flow is explicit. SSA makes dead code and redundant copies obvious.
**Usage:** "SSA reconstruction showed the flags value was actually three separate temporaries."
**Related:** variable recovery, data flow analysis, dead code identification

### dead code identification (unreachable code detection)
**Meaning:** Finding code that never executes, whether compiler padding, disabled features, or data mistaken for code. Dead regions must not become fake functions.
**Usage:** "Dead code identification flagged a whole debug menu the retail build never calls."
**Related:** function boundary recovery, data versus code disambiguation, cleanup pass

### data versus code disambiguation (code-data separation)
**Meaning:** Deciding whether a region is instructions, embedded data, or a literal pool. Misclassification invents functions out of tables.
**Usage:** "Data versus code disambiguation moved the literal pool out of the function body."
**Related:** dead code identification, function boundary recovery, literal pool handling

### literal pool handling (constant pool recovery)
**Meaning:** Recognising pools of constants embedded in code streams, common on some architectures. Pools must be excluded from instruction decoding.
**Usage:** "Literal pool handling explained the nonsense instructions after every load."
**Related:** data versus code disambiguation, constant recovery, function boundary recovery

### register allocation reconstruction (regalloc matching)
**Meaning:** Reproducing the original compiler's register choices so regenerated code matches byte for byte. This is usually the last, hardest step of matching.
**Usage:** "Register allocation reconstruction needed the exact compiler version's heuristics."
**Related:** function matching, byte matching, compiler archaeology, shiftability

### compiler archaeology (toolchain identification)
**Meaning:** Identifying the original compiler, version and flags from code patterns, so reconstruction uses the same code generator. Wrong toolchains can never match.
**Usage:** "Compiler archaeology pinned the build to a specific SDK compiler release."
**Related:** register allocation reconstruction, byte matching, compiler version pinning

### compiler version pinning (toolchain pinning)
**Meaning:** Fixing the exact compiler version and flags for a matching project so output stays reproducible. Pins are documented like dependencies.
**Usage:** "Compiler version pinning stopped silent mismatch drift after a toolchain update."
**Related:** compiler archaeology, byte matching, reproducible build, shiftability

### original build comparison (binary diff against original)
**Meaning:** Comparing regenerated output against the original retail binary, byte by byte, function by function. The diff is the project's scoreboard.
**Usage:** "Original build comparison runs in CI on every commit."
**Related:** byte matching, matching percentage, function matching, regression against the original build

### binary diffing (binary comparison)
**Meaning:** Tools and views that align two binaries and highlight differing functions and bytes. Diffing turns matching from guesswork into inspection.
**Usage:** "Binary diffing shows the one instruction keeping this function unmatched."
**Related:** original build comparison, function matching, matching percentage

### cleanup pass (readability pass)
**Meaning:** A post-matching or pre-matching pass that renames, restructures and de-gotos decompiled code without changing matched bytes. Order matters: cleanup first can break matches.
**Usage:** "The cleanup pass waited for a match because every cleanup risks shifting the bytes."
**Related:** decompiler output quality, local variable naming, magic number replacement, shiftability

### asset extraction (game asset ripping)
**Meaning:** Extracting textures, models, audio and archives from the original game files for reuse or study. Extraction is separate from code decompilation but shares the format work.
**Usage:** "Asset extraction pulled the level geometry before any code was matched."
**Related:** asset format conversion, container formats, decompilation project

### decompilation project infrastructure (decomp tooling)
**Meaning:** The shared tooling around a decompilation: symbol database, diffing, matching reports and build scripts. Infrastructure decides whether progress compounds.
**Usage:** "Decompilation project infrastructure paid for itself the first week."
**Related:** symbol database, binary diffing, original build comparison, matching percentage

### bring-up order (reconstruction order)
**Meaning:** The sequence in which subsystems are reconstructed, usually boot-critical code first. Order follows dependency and risk, not address order.
**Usage:** "Bring-up order starts with the scheduler because everything queues behind it."
**Related:** decompilation project milestones, subsystem matching, boot milestone

### non-matching code (unmatched function)
**Meaning:** Decompiled code that compiles and behaves correctly but does not yet reproduce the original bytes. Non-matching code is progress with an asterisk.
**Usage:** "Non-matching code is allowed in the tree, clearly marked, until someone matches it."
**Related:** function matching, byte matching, matching percentage, acceptable divergence

### acceptable divergence (justified non-match)
**Meaning:** A deliberate decision to keep behaviourally correct source that differs in bytes, documented with its reason. Divergence trades purity for maintainability.
**Usage:** "Acceptable divergence was granted for the floating-point cleanup the compiler cannot reproduce."
**Related:** non-matching code, function matching, shiftability, code review decompilation
