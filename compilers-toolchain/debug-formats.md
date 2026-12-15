### DWARF
**Meaning:** The standard debug information format describing types, scopes, line tables, and frame data for source-level debugging.
**Usage:** "gdb read the DWARF info to map the address to line 42."
**Related:** debug info, line table, unwind tables

### DWARF DIE (debugging information entry)
**Meaning:** A node in the DWARF tree describing an entity such as a variable, type, or scope, with attributes and children.
**Usage:** "the DIE for the struct lists its member offsets."
**Related:** DWARF, type information, attribute

### DWARF attribute
**Meaning:** A name-value pair on a DIE, such as a name, type reference, or location expression.
**Usage:** "the location attribute says the variable lives in rbx."
**Related:** DIE, DWARF, location expression

### DWARF location expression
**Meaning:** A small stack-machine program describing where a value is at runtime, such as a register plus offset or memory dereference.
**Usage:** "the location expression computes the address from the frame base."
**Related:** DWARF, location list, expression

### DWARF expression
**Meaning:** The bytecode-like sequence used for location and value descriptions in debug information.
**Usage:** "the debugger evaluated the DWARF expression to get the value."
**Related:** location expression, DWARF, evaluation

### line number table (.debug_line)
**Meaning:** The DWARF data mapping code addresses to source files, lines, and columns for stepping and breakpoints.
**Usage:** "the line table maps the return address back to the call site."
**Related:** line table, DWARF, breakpoint

### line program
**Meaning:** The state-machine program encoding runs of line-table entries compactly.
**Usage:** "the line program advances the source line state for each bytecode."
**Related:** line table, DWARF, DW_LNS

### statement list
**Meaning:** A debug table enumerating source statement boundaries within a function, used for stepping and breakpoints.
**Usage:** "the statement list marks where each assignment begins."
**Related:** line table, stepping, breakpoint

### DWARF range list
**Meaning:** A list of non-contiguous address ranges associated with a scope or entity.
**Usage:** "the range list covers the two block fragments of the inlined function."
**Related:** DWARF, scope, address range

### DWARF macro info
**Meaning:** Debug info describing preprocessor macro definitions and expansions at each point in the code.
**Usage:** "the macro info lets the debugger expand the macro in the watch window."
**Related:** macro, preprocessor, DWARF

### split DWARF
**Meaning:** Emitting debug sections into separate files (such as .dwo) so the main object stays small and builds stay fast.
**Usage:** "split DWARF cut the link time for the debug build."
**Related:** debug info, .dwo, link-time optimization

### .dwo file
**Meaning:** The split DWARF object file holding the debug information for one compilation unit.
**Usage:** "the debugger loads the .dwo file next to the object."
**Related:** split DWARF, debug info, dwo

### .dwp file
**Meaning:** A packaged DWARF file combining multiple .dwo units into one for distribution or debugging.
**Usage:** "dwp packs the split debug files into a single .dwp."
**Related:** split DWARF, debug info, dwp

### DWARF skeleton unit
**Meaning:** A small compilation unit in split DWARF that points to the external .dwo debug info.
**Usage:** "the skeleton unit references the .dwo for the rest."
**Related:** split DWARF, .dwo, debug info

### PDB (program database)
**Meaning:** Microsoft's debug information format holding symbols, types, line info, and other debugging metadata.
**Usage:** "the PDB matched the binary version through its GUID."
**Related:** CodeView, debug info, symbol server

### CodeView
**Meaning:** Microsoft's debug information encoding used inside PDB files and object files.
**Usage:** "CodeView records map the machine code back to the source lines."
**Related:** PDB, debug info, line info

### CodeView record
**Meaning:** A typed record in the CodeView stream describing symbols, types, or line information.
**Usage:** "the CodeView record marks this address as the function start."
**Related:** CodeView, PDB, symbol

### PDB GUID
**Meaning:** The unique identifier linking a PDB to its matching binary, checked by debuggers when loading symbols.
**Usage:** "the debugger complained the PDB GUID did not match the executable."
**Related:** PDB, build-id, symbol server

### symbol server
**Meaning:** A service or directory that stores symbol and debug files addressed by binary identifiers for automatic debugger lookup.
**Usage:** "the debugger pulled the PDB from the symbol server by build id."
**Related:** PDB, build-id, symbolization

### debug info generation
**Meaning:** The compiler's production of debug metadata describing source locations, types, scopes, and variables.
**Usage:** "debug info generation is enabled with the -g flag."
**Related:** DWARF, PDB, compiler flag

### debug information level
**Meaning:** The granularity and richness of generated debug info, traded against code size and compile time.
**Usage:** "the line-table debug level is enough for profiling."
**Related:** debug info, line tables, compile time

### symbolization
**Meaning:** Translating raw addresses from a crash or profile into function names, files, and lines using symbol/debug files.
**Usage:** "symbolization turned the hex stack into function names."
**Related:** symbol table, debug info, stack trace

### addr2line-style lookup
**Meaning:** Querying debug info for the source location corresponding to a code address.
**Usage:** "the crash report resolved each address to a source line."
**Related:** symbolization, line table, DWARF

### stack trace (backtrace)
**Meaning:** The list of active call frames with addresses and, when symbolized, function names and lines.
**Usage:** "the stack trace pointed at the recursive call."
**Related:** unwinding, symbolization, call frame

### stack walking
**Meaning:** Iterating the call stack from the current frame to the entry point, using frame pointers, unwind tables, or debug info.
**Usage:** "stack walking found the frame where the exception was thrown."
**Related:** unwinding, frame pointer, unwind tables

### unwind table (.eh_frame)
**Meaning:** The data structure describing how to restore registers and the stack for each function to unwind frames.
**Usage:** "the unwinder consults .eh_frame to recover the caller's state."
**Related:** .eh_frame, unwinding, exception handling

### .eh_frame
**Meaning:** The ELF section holding DWARF-style call frame information used for runtime unwinding.
**Usage** "the exception unwinder reads .eh_frame for every frame."
**Related:** unwind table, CFI, exception handling

### CFI (call frame information)
**Meaning:** DWARF data describing the stack pointer, saved registers, and return address across the instructions of a function.
**Usage:** "the CFI says the return address is at CFA minus eight."
**Related:** unwind table, DWARF, frame description

### CIE (common information entry)
**Meaning:** The shared part of a call frame information table that defines the initial state and augmentation.
**Usage:** "the CIE records the pointer encoding and personality routine."
**Related:** FDE, CFI, unwind tables

### FDE (frame description entry)
**Meaning:** The per-function part of call frame information giving the address range and frame state changes.
**Usage:** "the FDE covers the function prologue and body."
**Related:** CIE, CFI, unwinding

### personality routine
**Meaning:** A language-runtime function that decides how exceptions unwind through a frame during stack unwinding.
**Usage:** "the C++ personality routine catches the exception at the handler."
**Related:** exception handling, unwinding, LSDA

### LSDA (language-specific data area)
**Meaning:** The per-function table of landing pads and exception handlers used during unwinding.
**Usage:** "the unwinder consulted the LSDA to find the catch block."
**Related:** exception handling, unwind tables, personality routine

### frame pointer (unwinding)
**Meaning:** A saved stack frame base register that simplifies unwinding, often omitted in optimized builds.
**Usage:** "omit-frame-pointer makes unwinding rely on unwind tables."
**Related:** stack walking, unwind tables, frame pointer

### shrinking wrapper
**Meaning:** A small runtime wrapper used to unwind through calls that do not have frame information, such as assembly helpers.
**Usage:** "a shrinking wrapper bridges the call to the C library."
**Related:** unwinding, ABI, stack walking

### source map
**Meaning:** A JSON mapping generated code positions back to original sources, widely used for transpiled and minified JavaScript.
**Usage:** "the browser used the source map to show the original TypeScript line."
**Related:** source map v3, transpiler, debugger

### source map v3
**Meaning:** The current specification for source maps, encoding line and column mappings with base64 VLQ segments.
**Usage:** "the build emits source map v3 files next to each bundle."
**Related:** source map, mapping, bundler

### source map segment
**Meaning:** One entry in a source map line mapping a generated column to a source, line, and column.
**Usage:** "the segment links the minified column to the original identifier column."
**Related:** source map, mapping, VLQ

### VLQ (variable-length quantity)
**Meaning:** The base64-encoded variable-length integer encoding used in source map mappings.
**Usage:** "source maps store their offsets as VLQ numbers."
**Related:** source map, encoding, segment

### names section
**Meaning:** The source map field listing original identifiers referenced by segments.
**Usage:** "the names section keeps the original variable names for debugging."
**Related:** source map, identifier, mapping

### source map input (sourcesContent)
**Meaning:** The optional field embedding original source text inside a source map so debugging works without the original files.
**Usage:** "ship sourcesContent in the map for browser debugging."
**Related:** source map, packaging, debugger

### indexed source map
**Meaning:** A source map variant that references sections of other source maps instead of storing all mappings in one file.
**Usage:** "merge the per-module maps with an indexed source map."
**Related:** source map, bundler, section

### debug section compression
**Meaning:** Compressing debug information in object files (like zlib-compressed sections) to shrink debug builds and distributions.
**Usage:** "debug section compression cut the debug info on disk by half."
**Related:** debug info, ELF, compression

### debuginfod
**Meaning:** A lookup service serving debug information and source files by build ID for debuggers and profilers.
**Usage:** "the debugger downloaded the missing debug info from the debuginfod server."
**Related:** build-id, debug info, symbol server

### debug info reconciliation
**Meaning:** Matching runtime addresses to the correct debug file version when binaries and debug files may differ.
**Usage:** "reconciliation failed because the binary was rebuilt after the crash."
**Related:** build-id, symbolization, PDB GUID

### debug session
**Meaning:** A debugger connection tracking processes, threads, and frames while controlling execution.
**Usage:** "the debug session paused at the first source line."
**Related:** debugger, breakpoint, stepping

### breakpoint (debugging)
**Meaning:** A location or condition where the debugger pauses execution, implemented by patching instructions or debug registers.
**Usage:** "set a breakpoint on the error path."
**Related:** debugger, line table, conditional breakpoint

### conditional breakpoint
**Meaning:** A breakpoint that triggers only when an expression evaluates true, evaluated by the debugger.
**Usage:** "the conditional breakpoint fires only for the invalid user id."
**Related:** breakpoint, debugger, expression

### watchpoint (debugging)
**Meaning:** A breakpoint that triggers when a variable's value changes, typically implemented via hardware watch registers.
**Usage:** "the watchpoint stopped on the first write to the counter."
**Related:** breakpoint, debugger, hardware

### stepping (debugger)
**Meaning:** Single-stepping execution by line, instruction, or over/into calls to follow program progress.
**Usage:** "step into the helper to see its arguments."
**Related:** debugger, line table, statement list

### debug info size (compression ratio)
**Meaning:** The built binary's debug section footprint, which can dwarf the code and is often compressed or split.
**Usage:** "debug info size is ten times the code in template-heavy builds."
**Related:** debug info, split DWARF, compression

### debug flag (-g)
**Meaning:** The compiler option enabling debug information emission during compilation.
**Usage:** "build with the debug flag and optimization enabled."
**Related:** debug info generation, compiler flag, build

### line table address
**Meaning:** A code address entry in the line table, used to answer which line corresponds to a PC.
**Usage:** "the line table address lookup found no entry for the probe."
**Related:** line table, addr2line, debugger

### column info
**Meaning:** The optional line-table component recording source column numbers for finer-grained debugging.
**Usage:** "enable column info so the profiler can attribute partial lines."
**Related:** line table, DWARF, debugging

### discriminators
**Meaning:** DWARF line-table tags that distinguish multiple inlined or merged code blocks sharing a source location.
**Usage:** "the profiler used discriminators to separate the two inlined calls."
**Related:** inlining, line table, DWARF

### debug info for inlining
**Meaning:** The DWARF inlined_subroutine hierarchy that lets debuggers show inlined frames as if they were real calls.
**Usage:** "the debugger showed the inlined frame thanks to inlining debug info."
**Related:** inlining, DWARF, stack trace

### call site info
**Meaning:** Debug records mapping an inlined call's address range to its source call expression.
**Usage:** "call site info maps the inlined line to the original call."
**Related:** inlining, DWARF, source location

### type unit
**Meaning:** A DWARF unit holding shared type definitions that many compilation units reference to avoid duplication.
**Usage:** "the type unit deduplicated the common header types."
**Related:** DWARF, type DIE, deduplication

### debug info deduplication
**Meaning:** Sharing identical debug information across compilation units to reduce size, as with type units.
**Usage:** "debug info deduplication cut the debug section in half."
**Related:** type unit, DWARF, debug info size

### build-id note
**Meaning:** The ELF note containing the build identifier that links binaries to symbol and debug files.
**Usage:** "the build-id note gave the crash reporter the right debug file."
**Related:** build-id, ELF, symbol server

### addr2line
**Meaning:** A tool that translates code addresses to source file and line using debug information.
**Usage:** "addr2line pointed at the exact line for the fault address."
**Related:** symbolization, line table, DWARF

### llvm-symbolizer (symbolizer)
**Meaning:** A fast symbolizer translating addresses to inlined call stacks using debug info.
**Usage:** "feed the addresses to the symbolizer to get source locations."
**Related:** symbolization, addr2line, inlining

### stack map (debug)
**Meaning:** A table describing which stack slots and registers hold live values at a safepoint for GC or debugger use.
**Usage:** "the stack map lists the live pointers at the safepoint."
**Related:** unwinding, garbage collection, safepoint

### safepoint (debug info)
**Meaning:** A point where the runtime records the machine state so the stack and live references can be inspected.
**Usage:** "the stack map exists at every safepoint."
**Related:** stack map, runtime, garbage collection

### source-level debugger
**Meaning:** A debugger that presents execution in terms of source statements, variables, and types via debug information.
**Usage:** "the source-level debugger showed the struct fields by name."
**Related:** debugger, DWARF, type info

### debug info stripping
**Meaning:** Removing debug information from produced binaries before distribution while keeping a separate copy.
**Usage:** "debug info stripping shrinks the release binary without losing the debug file."
**Related:** split debug info, stripping, build-id

### debug info verification
**Meaning:** Checking generated debug information for correctness, such as line table and type consistency, with dedicated tests.
**Usage:** "debug info verification caught a bad location list."
**Related:** testing, DWARF, correctness