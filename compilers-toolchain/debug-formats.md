### DWARF
**Meaning:** The standard debug information format describing types, scopes, line tables, and frame data for source-level debugging.
**Usage:** "gdb read the DWARF info to map the address to line 42."
**Related:** debug info, line table, unwind tables
**Plain:** DWARF is a standard format of debug information that records types, variable scopes, source line numbers and stack layout. Debuggers use it to link machine addresses back to your source code.
**Simple:** A debugger stops at a memory address. DWARF's table says that address came from line 42, so it shows you that line.

### DWARF DIE (debugging information entry)
**Meaning:** A node in the DWARF tree describing an entity such as a variable, type, or scope, with attributes and children.
**Usage:** "the DIE for the struct lists its member offsets."
**Related:** DWARF, type information, attribute
**Plain:** A DIE is one node in DWARF's tree of debug information. It describes one entity, like a variable, type, or scope, using attributes and child nodes.
**Simple:** A debugger opens a struct's entry, then reads the child entries under it. Each child names one member and its position, so you see every field.

### DWARF attribute
**Meaning:** A name-value pair on a DIE, such as a name, type reference, or location expression.
**Usage:** "the location attribute says the variable lives in rbx."
**Related:** DIE, DWARF, location expression
**Plain:** A DWARF attribute is a name-and-value pair attached to a DIE. It records one fact about that entry, such as its name, its type, or where it is stored.
**Simple:** A variable's entry has a location attribute: "in rbx", a processor storage slot. When you print it, the debugger reads rbx.

### DWARF location expression
**Meaning:** A small stack-machine program describing where a value is at runtime, such as a register plus offset or memory dereference.
**Usage:** "the location expression computes the address from the frame base."
**Related:** DWARF, location list, expression
**Plain:** A location expression is a tiny stack-based program stored in debug information. Running it works out where a value lives at runtime, such as a register plus an offset.
**Simple:** To find a variable, the debugger starts at the function's base address, follows the expression's step to add an offset, then reads memory there.

### DWARF expression
**Meaning:** The bytecode-like sequence used for location and value descriptions in debug information.
**Usage:** "the debugger evaluated the DWARF expression to get the value."
**Related:** location expression, DWARF, evaluation
**Plain:** A DWARF expression is a short bytecode-like sequence in debug information. A debugger runs it to work out where a variable is stored or what its value is.
**Simple:** The debugger runs a variable's expression step by step. The final result is the variable's address or value, so it can show it to you.

### line number table (.debug_line)
**Meaning:** The DWARF data mapping code addresses to source files, lines, and columns for stepping and breakpoints.
**Usage:** "the line table maps the return address back to the call site."
**Related:** line table, DWARF, breakpoint
**Plain:** The line number table is DWARF data that maps machine-code addresses to source files, lines, and columns. Debuggers use it for stepping and breakpoints.
**Simple:** You click a line to set a breakpoint. The debugger looks up that line in the table, finds its machine address, and pauses there.

### line program
**Meaning:** The state-machine program encoding runs of line-table entries compactly.
**Usage:** "the line program advances the source line state for each bytecode."
**Related:** line table, DWARF, DW_LNS
**Plain:** A line program is a compact set of state-machine instructions that builds the line table. Each instruction changes values like the address and line, and can emit a table row.
**Simple:** Instead of storing every row, the file says "move the line forward". The reader follows each step and rebuilds the full address-to-line list.

### statement list
**Meaning:** A debug table enumerating source statement boundaries within a function, used for stepping and breakpoints.
**Usage:** "the statement list marks where each assignment begins."
**Related:** line table, stepping, breakpoint
**Plain:** A table inside debugging information listing where each source statement begins within a function. Debuggers use it to step one statement at a time and to place pause points.
**Simple:** A book's table of contents lists where each chapter starts, so you can jump straight to chapter three.

### DWARF range list
**Meaning:** A list of non-contiguous address ranges associated with a scope or entity.
**Usage:** "the range list covers the two block fragments of the inlined function."
**Related:** DWARF, scope, address range
**Plain:** A DWARF range list holds several separate address ranges for one scope or entity. It lets debug info describe code that is split into pieces, not one block.
**Simple:** A function's code was split into two pieces far apart. The range list names both address ranges, so the debugger knows both belong to it.

### DWARF macro info
**Meaning:** Debug info describing preprocessor macro definitions and expansions at each point in the code.
**Usage:** "the macro info lets the debugger expand the macro in the watch window."
**Related:** macro, preprocessor, DWARF
**Plain:** DWARF macro info is debug data recording each preprocessor macro's definition and where it applies. A debugger can use it to show macros and their expansions.
**Simple:** You watch a macro, a named code shortcut. The debugger looks up its recorded definition at that line and shows the code it expands to.

### split DWARF
**Meaning:** Emitting debug sections into separate files (such as .dwo) so the main object stays small and builds stay fast.
**Usage:** "split DWARF cut the link time for the debug build."
**Related:** debug info, .dwo, link-time optimization
**Plain:** Debugging information (details that map the program back to its source) is written into separate files instead of the main compiled files. The main files stay small, so joining them together runs faster.
**Simple:** You keep your photo album's captions in a separate notebook, so the album stays light to carry.

### .dwo file
**Meaning:** The split DWARF object file holding the debug information for one compilation unit.
**Usage:** "the debugger loads the .dwo file next to the object."
**Related:** split DWARF, debug info, dwo
**Plain:** A .dwo file is a split DWARF object file. It holds the debug information for one compilation unit, meaning one source file compiled on its own.
**Simple:** You open a program in a debugger. It finds the .dwo file beside the object file and loads the detailed debug information from it.

### .dwp file
**Meaning:** A packaged DWARF file combining multiple .dwo units into one for distribution or debugging.
**Usage:** "dwp packs the split debug files into a single .dwp."
**Related:** split DWARF, debug info, dwp
**Plain:** A .dwp file packs many .dwo files into one file. It makes split debug information easier to distribute and use.
**Simple:** A build leaves many small .dwo files. The dwp tool packs them into one .dwp, so you hand over one file instead of many.

### DWARF skeleton unit
**Meaning:** A small compilation unit in split DWARF that points to the external .dwo debug info.
**Usage:** "the skeleton unit references the .dwo for the rest."
**Related:** split DWARF, .dwo, debug info
**Plain:** A skeleton unit is a small compilation unit left in the main binary under split DWARF. It points to the external .dwo file that holds the full debug information.
**Simple:** The debugger reads a tiny entry in the program. It names a .dwo file, so the debugger opens that file to get the rest.

### PDB (program database)
**Meaning:** Microsoft's debug information format holding symbols, types, line info, and other debugging metadata.
**Usage:** "the PDB matched the binary version through its GUID."
**Related:** CodeView, debug info, symbol server
**Plain:** A PDB is Microsoft's debug information file. It stores symbols, types, line information, and other details that let debuggers connect a program's machine code to its source.
**Simple:** A program crashes at a machine address. The debugger reads the PDB to turn that address into a function name and source line.

### CodeView
**Meaning:** Microsoft's debug information encoding used inside PDB files and object files.
**Usage:** "CodeView records map the machine code back to the source lines."
**Related:** PDB, debug info, line info
**Plain:** CodeView is Microsoft's encoding for debug information, used inside PDB files and object files. It records things like symbols, types, and which source lines machine code came from.
**Simple:** The compiler writes CodeView records into the build. Later, the debugger reads them to match a crash address to a source line.

### CodeView record
**Meaning:** A typed record in the CodeView stream describing symbols, types, or line information.
**Usage:** "the CodeView record marks this address as the function start."
**Related:** CodeView, PDB, symbol
**Plain:** A CodeView record is one typed entry in the CodeView stream. Its type says whether it describes a symbol, a data type, or line information.
**Simple:** A debugger reads a record marked "function start" with an address. It now knows a function begins at that address.

### PDB GUID
**Meaning:** The unique identifier linking a PDB to its matching binary, checked by debuggers when loading symbols.
**Usage:** "the debugger complained the PDB GUID did not match the executable."
**Related:** PDB, build-id, symbol server
**Plain:** A PDB GUID is a unique code that connects a debugging file to its matching program. Debuggers use it to ensure they're using the right symbols.
**Simple:** A debugger compares the ID in the program with the ID in the PDB file. The IDs differ, so it warns the PDB doesn't match.

### symbol server
**Meaning:** A service or directory that stores symbol and debug files addressed by binary identifiers for automatic debugger lookup.
**Usage:** "the debugger pulled the PDB from the symbol server by build id."
**Related:** PDB, build-id, symbolization
**Plain:** A symbol server is a service or folder that stores symbol and debug files, indexed by binary identifiers. A debugger can fetch the matching file automatically.
**Simple:** A debugger opens a crashed program, sends its build ID to the symbol server, and receives the matching PDB, so function names appear.

### debug info generation
**Meaning:** The compiler's production of debug metadata describing source locations, types, scopes, and variables.
**Usage:** "debug info generation is enabled with the -g flag."
**Related:** DWARF, PDB, compiler flag
**Plain:** Debug info generation is the compiler producing extra metadata about source locations, types, scopes, and variables. Debuggers use this metadata to relate the running program to its source code.
**Simple:** You compile with the -g flag. The compiler saves line and variable details, so the debugger can show your source lines and variable names.

### debug information level
**Meaning:** The granularity and richness of generated debug info, traded against code size and compile time.
**Usage:** "the line-table debug level is enough for profiling."
**Related:** debug info, line tables, compile time
**Plain:** Debug information level controls how much detail is included in a program's debug data. Higher levels add more details but make the program bigger and slower to compile.
**Simple:** When you build a game, choosing more debug details helps find bugs but makes the game file larger.

### symbolization
**Meaning:** Translating raw addresses from a crash or profile into function names, files, and lines using symbol/debug files.
**Usage:** "symbolization turned the hex stack into function names."
**Related:** symbol table, debug info, stack trace
**Plain:** Symbolization changes memory addresses from a crash into readable function names and file locations using debug files.
**Simple:** After a crash, symbolization turns a confusing hex code into the name of the function that caused the problem.

### addr2line-style lookup
**Meaning:** Querying debug info for the source location corresponding to a code address.
**Usage:** "the crash report resolved each address to a source line."
**Related:** symbolization, line table, DWARF
**Plain:** An addr2line-style lookup takes a code address and searches debug information for the matching source file and line.
**Simple:** A crash report lists an address. You give it to the lookup tool, and it answers with a file name and line number.

### stack trace (backtrace)
**Meaning:** The list of active call frames with addresses and, when symbolized, function names and lines.
**Usage:** "the stack trace pointed at the recursive call."
**Related:** unwinding, symbolization, call frame
**Plain:** A stack trace lists the function calls that are active at one moment. Each entry has an address and, if symbols are available, a function name and line.
**Simple:** An app crashes after a click. The trace lists the function that failed, then the function that called it, and so on back.

### stack walking
**Meaning:** Iterating the call stack from the current frame to the entry point, using frame pointers, unwind tables, or debug info.
**Usage:** "stack walking found the frame where the exception was thrown."
**Related:** unwinding, frame pointer, unwind tables
**Plain:** Stack walking steps through the call stack from the current function back to the program's entry point. It follows frame pointers, unwind tables, or debug info to find each caller's frame.
**Simple:** An exception is thrown. The walker starts at the current function, finds who called it, then that caller's caller, until it reaches the start.

### unwind table (.eh_frame)
**Meaning:** The data structure describing how to restore registers and the stack for each function to unwind frames.
**Usage:** "the unwinder consults .eh_frame to recover the caller's state."
**Related:** .eh_frame, unwinding, exception handling
**Plain:** An unwind table, such as .eh_frame, records how to restore registers and the stack for each function. This lets the unwinder step back from a function to its caller.
**Simple:** An exception is thrown deep in a function. The unwinder reads the table to restore the caller's saved state, then moves up to the caller.

### .eh_frame
**Meaning:** The ELF section holding DWARF-style call frame information used for runtime unwinding.
**Usage:** "the exception unwinder reads .eh_frame for every frame."
**Related:** unwind table, CFI, exception handling
**Plain:** A section of a program file that records how to undo each function's stack changes. When an exception is thrown, the runtime reads it to step back through the active function calls.
**Simple:** An error is thrown inside a function. The runtime reads .eh_frame's exit notes for each active function to step back out, one call at a time.

### CFI (call frame information)
**Meaning:** DWARF data describing the stack pointer, saved registers, and return address across the instructions of a function.
**Usage:** "the CFI says the return address is at CFA minus eight."
**Related:** unwind table, DWARF, frame description
**Plain:** CFI is data describing, for each point in a function, where its stack frame, saved register values and return address are. Debuggers and exception handlers use it to step back to the caller.
**Simple:** You pause inside a function and ask who called it. CFI tells the debugger where the return address is saved, so it follows it back.

### CIE (common information entry)
**Meaning:** The shared part of a call frame information table that defines the initial state and augmentation.
**Usage:** "the CIE records the pointer encoding and personality routine."
**Related:** FDE, CFI, unwind tables
**Plain:** A CIE is the shared header in call frame information. It holds starting rules and settings, such as pointer encoding, that many per-function entries reuse instead of repeating.
**Simple:** A school gives every class the same rulebook. Each class's sheet only lists its own changes, so the shared rules are written once.

### FDE (frame description entry)
**Meaning:** The per-function part of call frame information giving the address range and frame state changes.
**Usage:** "the FDE covers the function prologue and body."
**Related:** CIE, CFI, unwinding
**Plain:** An FDE is the per-function entry in call frame information. It gives the function's address range and lists how its stack frame changes as instructions run, and refers to a CIE.
**Simple:** A debugger stops at an address. It finds the FDE whose range covers it, then reads that function's frame changes to locate the caller.

### personality routine
**Meaning:** A language-runtime function that decides how exceptions unwind through a frame during stack unwinding.
**Usage:** "the C++ personality routine catches the exception at the handler."
**Related:** exception handling, unwinding, LSDA
**Plain:** A personality routine is language-runtime code the unwinder calls for each function frame during an exception. It decides whether that frame catches the exception, runs cleanup, or lets unwinding continue.
**Simple:** An error travels up through calls. At each function, the unwinder asks the personality routine: catch it here, clean up, or keep going?

### LSDA (language-specific data area)
**Meaning:** The per-function table of landing pads and exception handlers used during unwinding.
**Usage:** "the unwinder consulted the LSDA to find the catch block."
**Related:** exception handling, unwind tables, personality routine
**Plain:** An LSDA is a table for one function listing which code ranges have handlers. When an exception occurs, the runtime looks there to find where to jump to catch or clean up.
**Simple:** Mid-recipe, a pan catches fire. The kitchen card for that step says which emergency page to turn to.

### shrinking wrapper
**Meaning:** A small runtime wrapper used to unwind through calls that do not have frame information, such as assembly helpers.
**Usage:** "a shrinking wrapper bridges the call to the C library."
**Related:** unwinding, ABI, stack walking
**Plain:** A small piece of code wrapped around a call that lacks the usual records describing its steps, so an error can still be traced back through it.
**Simple:** A trail has one stretch with no signposts. A guide stands there pointing back the way you came.

### source map
**Meaning:** A JSON mapping generated code positions back to original sources, widely used for transpiled and minified JavaScript.
**Usage:** "the browser used the source map to show the original TypeScript line."
**Related:** source map v3, transpiler, debugger
**Plain:** A source map is a JSON file that links positions in generated code, such as shrunken or converted JavaScript, back to the original source files so tools can show the original lines.
**Simple:** You write readable code and a build squashes it. When an error hits the squashed file, the browser uses the map to show your original line.

### source map v3
**Meaning:** The current specification for source maps, encoding line and column mappings with base64 VLQ segments.
**Usage:** "the build emits source map v3 files next to each bundle."
**Related:** source map, mapping, bundler
**Plain:** Source map v3 is the current version of the source map format. It stores line and column mappings as compact base64 VLQ numbers linking generated code back to original source.
**Simple:** A build creates app.js and app.js.map. When you debug app.js, the map tells the tool which original line and column match.

### source map segment
**Meaning:** One entry in a source map line mapping a generated column to a source, line, and column.
**Usage:** "the segment links the minified column to the original identifier column."
**Related:** source map, mapping, VLQ
**Plain:** A source map segment is one entry in a source map line. It links a column in the generated code to a specific source file, line and column in the original.
**Simple:** An error points to a spot in a squashed line. One segment says that spot matches a particular line and column in your original file.

### VLQ (variable-length quantity)
**Meaning:** The base64-encoded variable-length integer encoding used in source map mappings.
**Usage:** "source maps store their offsets as VLQ numbers."
**Related:** source map, encoding, segment
**Plain:** VLQ is a way to write whole numbers using more or fewer characters as needed. Source maps use base64 VLQ so small offsets take little space.
**Simple:** A map stores many small position changes. Small numbers take few characters while larger ones take more, so the map file stays small.

### names section
**Meaning:** The source map field listing original identifiers referenced by segments.
**Usage:** "the names section keeps the original variable names for debugging."
**Related:** source map, identifier, mapping
**Plain:** In a source map, the names list holds original identifiers, like variable names, that segments can point to. Debuggers use it to show your real names instead of shortened ones.
**Simple:** A build renames total to a. A map entry points to the names list, so the debugger shows total again.

### source map input (sourcesContent)
**Meaning:** The optional field embedding original source text inside a source map so debugging works without the original files.
**Usage:** "ship sourcesContent in the map for browser debugging."
**Related:** source map, packaging, debugger
**Plain:** An optional source map field that stores the original source text inside the map. Debuggers can then show the original code even when the original files are missing.
**Simple:** Your build squashes your code. The map carries a copy of your original text, so the browser shows it even without your files.

### indexed source map
**Meaning:** A source map variant that references sections of other source maps instead of storing all mappings in one file.
**Usage:** "merge the per-module maps with an indexed source map."
**Related:** source map, bundler, section
**Plain:** An indexed source map is a source map made of sections. Each section says where in the generated file it applies and points to or holds its own map.
**Simple:** A build joins several files into one. The index map says which line range belongs to each file's own map, so errors map back correctly.

### debug section compression
**Meaning:** Compressing debug information in object files (like zlib-compressed sections) to shrink debug builds and distributions.
**Usage:** "debug section compression cut the debug info on disk by half."
**Related:** debug info, ELF, compression
**Plain:** Debug section compression shrinks the debugging data stored in object files, for example with zlib, so debug builds and distributed files take less disk space. Tools decompress it when needed.
**Simple:** You build a program and its bug-fixing notes take lots of room. Compressing them, like zipping a folder, shrinks the file on disk.

### debuginfod
**Meaning:** A lookup service serving debug information and source files by build ID for debuggers and profilers.
**Usage:** "the debugger downloaded the missing debug info from the debuginfod server."
**Related:** build-id, debug info, symbol server
**Plain:** Debuginfod is a service that gives debuggers and profilers debug information and source files. They ask for the files using a program's build ID.
**Simple:** A debugger finds a program missing debug info. It sends the program's build ID, an exact-build tag, to the server, which returns matching files.

### debug info reconciliation
**Meaning:** Matching runtime addresses to the correct debug file version when binaries and debug files may differ.
**Usage:** "reconciliation failed because the binary was rebuilt after the crash."
**Related:** build-id, symbolization, PDB GUID
**Plain:** After a crash, the program's memory addresses are matched to the debugging files from the exact same build. If the program was rebuilt, the files may not match and the lookup fails.
**Simple:** A treasure map only works for the island it was drawn for. Use last year's map and the X points nowhere.

### debug session
**Meaning:** A debugger connection tracking processes, threads, and frames while controlling execution.
**Usage:** "the debug session paused at the first source line."
**Related:** debugger, breakpoint, stepping
**Plain:** A debug session is the live connection between a debugger and a program. It tracks the program's processes, threads and active calls while you pause, resume and inspect it.
**Simple:** You run a program under a debugger. When you tell it to pause, you can inspect its calls and values, then tell it to continue.

### breakpoint (debugging)
**Meaning:** A location or condition where the debugger pauses execution, implemented by patching instructions or debug registers.
**Usage:** "set a breakpoint on the error path."
**Related:** debugger, line table, conditional breakpoint
**Plain:** A breakpoint is a spot or condition where a debugger pauses a program so you can inspect it. Debuggers set one by patching an instruction or using special processor debug registers.
**Simple:** You mark a line in your code. When the program reaches it, the debugger pauses, and you can look at the values.

### conditional breakpoint
**Meaning:** A breakpoint that triggers only when an expression evaluates true, evaluated by the debugger.
**Usage:** "the conditional breakpoint fires only for the invalid user id."
**Related:** breakpoint, debugger, expression
**Plain:** A conditional breakpoint pauses the program only when an expression you give is true. The debugger checks the expression each time the breakpoint is reached.
**Simple:** You mark a line that runs for every user, with the condition 'id is invalid'. The debugger pauses only when that is true.

### watchpoint (debugging)
**Meaning:** A breakpoint that triggers when a variable's value changes, typically implemented via hardware watch registers.
**Usage:** "the watchpoint stopped on the first write to the counter."
**Related:** breakpoint, debugger, hardware
**Plain:** A watchpoint pauses a program when a chosen variable's value changes. Debuggers often use special hardware watch registers to detect the change.
**Simple:** You watch a counter variable. The moment some line writes a new value to it, the debugger pauses and shows that line.

### stepping (debugger)
**Meaning:** Single-stepping execution by line, instruction, or over/into calls to follow program progress.
**Usage:** "step into the helper to see its arguments."
**Related:** debugger, line table, statement list
**Plain:** Stepping is running a program a small piece at a time in a debugger, by line or instruction. You can step into a called function or over it.
**Simple:** The debugger stops at a line that calls a helper. Step into enters the helper; step over runs it and stops at the next line.

### debug info size (compression ratio)
**Meaning:** The built binary's debug section footprint, which can dwarf the code and is often compressed or split.
**Usage:** "debug info size is ten times the code in template-heavy builds."
**Related:** debug info, split DWARF, compression
**Plain:** Debug info size is how much space a built program's debugging data takes. It can be larger than the code itself, so it is often compressed or split into a separate file.
**Simple:** A program's code is small, but its debugging notes are bigger. Moving the notes to a separate file shrinks what you ship.

### debug flag (-g)
**Meaning:** The compiler option enabling debug information emission during compilation.
**Usage:** "build with the debug flag and optimization enabled."
**Related:** debug info generation, compiler flag, build
**Plain:** The -g flag tells the compiler to write debug information, such as source lines and variable names, into the built program, so a debugger can show them.
**Simple:** You compile with -g. Later, when the program stops in a debugger, it shows your function names and line numbers instead of raw addresses.

### line table address
**Meaning:** A code address entry in the line table, used to answer which line corresponds to a PC.
**Usage:** "the line table address lookup found no entry for the probe."
**Related:** line table, addr2line, debugger
**Plain:** A line table address is an entry giving a machine-code address and the source line it came from. Debuggers look up the running instruction's address to show the matching line.
**Simple:** A crash happens at one machine address. The debugger looks that address up in the line table and shows the source line it came from.

### column info
**Meaning:** The optional line-table component recording source column numbers for finer-grained debugging.
**Usage:** "enable column info so the profiler can attribute partial lines."
**Related:** line table, DWARF, debugging
**Plain:** Column info is extra debug data that records the column position of code, not just its line. Tools such as profilers can then point to one part of a line.
**Simple:** A line holds two calls, f() + g(). With column numbers saved, the profiler points to g() instead of the whole line.

### discriminators
**Meaning:** DWARF line-table tags that distinguish multiple inlined or merged code blocks sharing a source location.
**Usage:** "the profiler used discriminators to separate the two inlined calls."
**Related:** inlining, line table, DWARF
**Plain:** A discriminator is a number in debug line data that tells apart different blocks of machine code that come from the same source line. Profilers use it to count each block separately.
**Simple:** One line of code gets copied into two places. Each copy gets a different number, so the profiler counts them separately.

### debug info for inlining
**Meaning:** The DWARF inlined_subroutine hierarchy that lets debuggers show inlined frames as if they were real calls.
**Usage:** "the debugger showed the inlined frame thanks to inlining debug info."
**Related:** inlining, DWARF, stack trace
**Plain:** Inlining copies a function's code into its caller. Debug info for inlining records where that copied code came from, so debuggers can still show it as its own call in the stack.
**Simple:** A small function is pasted into its caller. Notes saved with the program let the debugger still list it as its own step.

### call site info
**Meaning:** Debug records mapping an inlined call's address range to its source call expression.
**Usage:** "call site info maps the inlined line to the original call."
**Related:** inlining, DWARF, source location
**Plain:** Debug records show where in the code a function was called, even if the function was inlined. This helps track the original call location.
**Simple:** When you call a function inside another, the debugger shows where the call happened, even if the function is merged into the code.

### type unit
**Meaning:** A DWARF unit holding shared type definitions that many compilation units reference to avoid duplication.
**Usage:** "the type unit deduplicated the common header types."
**Related:** DWARF, type DIE, deduplication
**Plain:** A type unit stores type definitions used by multiple parts of a program. It prevents the same types from being repeated in each part.
**Simple:** A shared box holds the same tools for different workers to use, so each worker doesn't need their own copy.

### debug info deduplication
**Meaning:** Sharing identical debug information across compilation units to reduce size, as with type units.
**Usage:** "debug info deduplication cut the debug section in half."
**Related:** type unit, DWARF, debug info size
**Plain:** When separately compiled files contain identical debug information, it is stored once and shared. This makes the debug data smaller.
**Simple:** Two source files include the same header. Their debug notes about its types match, so the build keeps one copy instead of two.

### build-id note
**Meaning:** The ELF note containing the build identifier that links binaries to symbol and debug files.
**Usage:** "the build-id note gave the crash reporter the right debug file."
**Related:** build-id, ELF, symbol server
**Plain:** A build-id note is a unique ID stored inside a program file. It links that exact build to its matching debug files, so tools like crash reporters can find them.
**Simple:** A game crashes. The crash reporter reads the ID stored in the game file and uses it to pick the matching debug file.

### addr2line
**Meaning:** A tool that translates code addresses to source file and line using debug information.
**Usage:** "addr2line pointed at the exact line for the fault address."
**Related:** symbolization, line table, DWARF
**Plain:** addr2line is a tool that turns an address, a number marking a spot in the compiled program, into a source file and line number. It uses debug information to do this.
**Simple:** A program crashes at an address. You give that address to addr2line, and it prints the file name and line number.

### llvm-symbolizer (symbolizer)
**Meaning:** A fast symbolizer translating addresses to inlined call stacks using debug info.
**Usage:** "feed the addresses to the symbolizer to get source locations."
**Related:** symbolization, addr2line, inlining
**Plain:** llvm-symbolizer is a tool that uses debug information to turn addresses in a compiled program into source file and line locations. It can also list calls that were merged into others.
**Simple:** A crash report lists raw addresses. You feed them to the symbolizer, and it prints file names and line numbers you can read.

### source-level debugger
**Meaning:** A debugger that presents execution in terms of source statements, variables, and types via debug information.
**Usage:** "the source-level debugger showed the struct fields by name."
**Related:** debugger, DWARF, type info
**Plain:** A source-level debugger lets you see and control a program's code as it runs, showing variables and their values in real time.
**Simple:** You step through a game's code line by line, watching the player's health points drop as the game runs.

### debug info stripping
**Meaning:** Removing debug information from produced binaries before distribution while keeping a separate copy.
**Usage:** "debug info stripping shrinks the release binary without losing the debug file."
**Related:** split debug info, stripping, build-id
**Plain:** When making a program, debug info is removed from the final version to save space, but kept in a separate file for troubleshooting.
**Simple:** You build a game. The final app has no clues for fixing problems, but you save the clues in a different file.

### debug info verification
**Meaning:** Checking generated debug information for correctness, such as line table and type consistency, with dedicated tests.
**Usage:** "debug info verification caught a bad location list."
**Related:** testing, DWARF, correctness
**Plain:** Debug information verification means testing that the debug data a compiler produces is correct, such as line numbers and types matching the original code.
**Simple:** A test builds a program, then compares its debug notes to the source. It flags a line number that points to the wrong line.

### GDB (GNU Debugger)
**Meaning:** The GNU debugger for C, C++, Rust and other compiled languages, used mainly from the command line. It sets breakpoints, steps through code, inspects memory and reads core dumps, using the debug info the compiler wrote.
**Usage:** "Run it under gdb and type bt when it crashes."
**Related:** LLDB, debug info (debug symbols), core dump (crash dump), remote debugging (gdbserver)
**Plain:** GDB lets you pause a running program and look inside it to find out what went wrong.
**Simple:** Pausing a film and stepping through it frame by frame to see exactly when the glass fell.

### LLDB
**Meaning:** The debugger of the LLVM project, the default in Xcode. It reuses Clang's parser to evaluate expressions and reads the usual debug formats, with commands similar in spirit to GDB but different in detail.
**Usage:** "In LLDB use po to print the object's description."
**Related:** GDB (GNU Debugger), debug info (debug symbols), dSYM, Debug Adapter Protocol (DAP)
**Plain:** LLDB is a tool for pausing programs and examining them, common when building for Apple devices.
**Simple:** A mechanic's diagnostic device that lets you stop the engine at any moment and read every value.

### WinDbg
**Meaning:** Microsoft's debugger for Windows applications, crash dumps and kernel drivers. It relies on PDB symbol files, often fetched from symbol servers, and has commands such as !analyze for a first diagnosis of a crash.
**Usage:** "Open the dump in WinDbg and run !analyze -v."
**Related:** minidump, PDB file, missing symbols (no symbols loaded), core dump (crash dump)
**Plain:** WinDbg is a Windows tool for finding out why a program or the system itself crashed.
**Simple:** An accident investigator examining the wreck and the records to reconstruct what happened.

### Debug Adapter Protocol (DAP)
**Meaning:** A standard message protocol between development tools and debuggers. An adapter translates it to a specific debugger, so one editor can support many languages without custom integration for each.
**Usage:** "Any editor that speaks DAP can use our debugger once we write the adapter."
**Related:** Language Server Protocol (LSP), GDB (GNU Debugger), LLDB, editor extension
**Plain:** It is an agreed way for code editors and debugging tools to talk, so they can be mixed and matched.
**Simple:** A standard headphone jack lets any headphones work with any player that has one.

### debug info (debug symbols)
**Meaning:** Data the compiler adds or stores separately that maps machine addresses to source files, lines, variables and types. Debuggers, profilers and crash reporters need it, in formats such as DWARF or PDB.
**Usage:** "Build with -g, otherwise the stack trace has no line numbers."
**Related:** DWARF, PDB file, missing symbols (no symbols loaded), strip
**Plain:** It is a map that links the finished program back to the original code, so tools can say where something happened.
**Simple:** The index of a book that tells you which page every name came from.

### optimized out (variable optimized away)
**Meaning:** A debugger message saying a variable's value cannot be shown at this point, because the optimizer kept it only briefly in a register, computed it away or never stored it. Lowering optimization usually makes it visible.
**Usage:** "gdb says the index is optimized out, rebuild that file with -Og."
**Related:** debug build vs release build, compiler optimization (code optimization), debug info (debug symbols), register allocation
**Plain:** The debugger can't show a value because the compiler found a shortcut that never keeps it around.
**Simple:** You add up prices in your head and write only the total, so nobody can later point to a subtotal.

### core dump (crash dump)
**Meaning:** A file with a process's memory, registers and thread state at the moment it crashed or was captured. Loaded into a debugger with the matching binary and symbols, it shows what the program was doing.
**Usage:** "Enable core dumps on the server so we can look at the next crash."
**Related:** post-mortem debugging, segmentation fault (segfault, SIGSEGV), GDB (GNU Debugger), minidump
**Plain:** It is a snapshot of everything a program held in memory when it crashed, saved to study later.
**Simple:** A photo of the whole desk at the moment of the accident, with every paper where it lay.

### minidump
**Meaning:** A compact Windows crash file format holding thread stacks, registers, loaded module lists and optionally selected memory. It is small enough to send from users' machines and is analyzed with matching binaries and symbols.
**Usage:** "The customer sent a minidump, but we need the symbols from that exact build."
**Related:** core dump (crash dump), WinDbg, PDB file, build number (version stamping)
**Plain:** It is a small crash snapshot with just the most useful details, easy to send to the developers.
**Simple:** Instead of shipping the whole damaged car, you send photos of the key parts and the dashboard readings.

### post-mortem debugging
**Meaning:** Finding the cause of a failure from a saved core dump, minidump or trace after the program has stopped. It needs the exact binary and symbols, and you can inspect state but not run the code further.
**Usage:** "We can't reproduce it, so it's post-mortem debugging from the dump."
**Related:** core dump (crash dump), minidump, debug info (debug symbols), time-travel debugging (rr, reverse debugging)
**Plain:** You investigate a crash after it happened, using what the program left behind.
**Simple:** A detective works from the scene afterwards and cannot ask events to happen again.

### time-travel debugging (rr, reverse debugging)
**Meaning:** Debugging from a recorded run that can be replayed deterministically, so you can step or continue backwards to where a value went wrong. rr does this on Linux, and WinDbg offers its own time travel tracing.
**Usage:** "Record it with rr, set a watchpoint on the bad field and reverse-continue."
**Related:** GDB (GNU Debugger), hardware breakpoint, WinDbg, heisenbug
**Plain:** The program's run is recorded, so you can rewind and see how a mistake came about.
**Simple:** Rewinding security camera footage from the spilled drink back to the moment someone bumped the table.

### hardware breakpoint
**Meaning:** A stop condition watched by dedicated processor debug registers, so the code is not modified. It can trigger on execution, or on reading or writing an address as a watchpoint, and only a few are available at once.
**Usage:** "Set a hardware watchpoint on that field and see who overwrites it."
**Related:** breakpoint, watchpoint, GDB (GNU Debugger), memory corruption
**Plain:** The processor itself keeps an eye on a spot and pauses the program when it is touched.
**Simple:** A motion sensor on one drawer rings the moment anyone opens it, without changing the drawer.

### logpoint (tracepoint)
**Meaning:** A breakpoint-like marker that logs a message or expression and lets the program continue. It adds output without editing or rebuilding code, though the exact name and overhead depend on the debugger.
**Usage:** "Don't add a print and rebuild, just put a logpoint on that line."
**Related:** breakpoint, watch expression, Debug Adapter Protocol (DAP), logging
**Plain:** It writes a note each time the program passes a certain line, without stopping it.
**Simple:** A counter at a shop door records each visitor without asking anyone to stop.

### attach to process
**Meaning:** Connecting a debugger to a program that is already running, typically by its process ID. The program pauses for inspection and can continue afterwards. Operating system permissions may block attaching to other processes.
**Usage:** "The server is stuck, attach to the process and dump all thread stacks."
**Related:** GDB (GNU Debugger), LLDB, deadlock, remote debugging (gdbserver)
**Plain:** You connect the inspection tool to a program that is already working, without restarting it.
**Simple:** A doctor listens to your heart while you're going about your day, without starting your day over.

### remote debugging (gdbserver)
**Meaning:** Debugging a program on one machine from a debugger on another. A small stub such as gdbserver controls the process on the target, while GDB on your computer holds the symbols and sources.
**Usage:** "Start gdbserver on the board and connect with target remote."
**Related:** GDB (GNU Debugger), cross compiler, attach to process, debug info (debug symbols)
**Plain:** You examine a program running on another device from your own computer.
**Simple:** A technician at a help desk guides and checks your machine from their own office.

### debugger pretty printer (natvis)
**Meaning:** Display rules that tell a debugger how to show complex types, such as listing a container's elements instead of raw pointers. Visual Studio uses .natvis XML files, GDB and LLDB use Python scripts or type summaries.
**Usage:** "Add a natvis entry so our string type shows its text."
**Related:** watch expression, GDB (GNU Debugger), LLDB, debug info (debug symbols)
**Plain:** It teaches the debugger to show complicated data in a readable way.
**Simple:** Instead of a list of warehouse shelf numbers, you get a list of the actual items stored there.

### watch expression
**Meaning:** A variable or expression you ask the debugger to evaluate and display each time the program stops or you step. It differs from a watchpoint, which stops the program when a value changes, and it may have side effects if it calls functions.
**Usage:** "Add count times size as a watch and step through the loop."
**Related:** watchpoint, breakpoint, stepping, side effect
**Plain:** You pin a value to the screen so you can see it change as you walk through the program.
**Simple:** Keeping an eye on the fuel gauge at every stop of a road trip.

### call stack (stack frames view)
**Meaning:** The chain of functions currently in progress, each with its own frame for locals and a return address. Debuggers show it as a list, newest on top, where you pick a frame to inspect its variables. Inlined functions may appear as extra virtual frames.
**Usage:** "Look two frames up in the call stack, that's where the bad pointer came from."
**Related:** stack frame, backtrace, stack unwinding, debug info (debug symbols)
**Plain:** It shows the chain of which part of the program called which, leading to where you are now.
**Simple:** A trail of open browser tabs, each opened from the one before, showing how you got to this page.

### missing symbols (no symbols loaded)
**Meaning:** A debugger state where it cannot find debug information for a module, so stacks show addresses or only exported names. The files may have been stripped, not shipped or built separately and not matched.
**Usage:** "The trace is all hex, WinDbg says no symbols loaded for our DLL."
**Related:** debug info (debug symbols), PDB file, dSYM, strip
**Plain:** The tool lacks the map from the program back to its code, so it can only show raw numbers.
**Simple:** A phone shows only a number because the caller isn't in your contacts.

### dSYM
**Meaning:** A bundle on Apple platforms holding the DWARF debug information separately from the shipped binary. It is matched by a unique identifier, so the dSYM of the exact build is needed to symbolicate crash reports.
**Usage:** "The crash report is unreadable until you upload the dSYM for that build."
**Related:** DWARF, debug info (debug symbols), symbolication, build number (version stamping)
**Plain:** It is a separate file of clues that turns crash reports from Apple devices back into readable places in the code.
**Simple:** The answer key printed on a separate sheet. It only works with the exact test it was made for.

### CTF and BTF
**Meaning:** Two compact formats for type information. CTF, the Compact C Type Format, originated in Solaris and is supported by GNU tools. BTF, the BPF Type Format, is used by the Linux kernel and eBPF programs. Both are far smaller than full DWARF.
**Usage:** "The kernel needs BTF enabled before that eBPF tool will load."
**Related:** DWARF, eBPF, debug info (debug symbols), binutils
**Plain:** These are slim ways of describing a program's data layouts, small enough to keep available all the time.
**Simple:** A pocket summary card of a thick manual, listing only what each part is made of.

### DWARF version (DWARF 4, DWARF 5)
**Meaning:** The revision of the DWARF debug format that a compiler emits. Newer versions are more compact and express more, but debuggers, profilers and other tools must understand them. A flag such as -gdwarf-4 selects an older one.
**Usage:** "The old analyzer chokes on DWARF 5, build with -gdwarf-4."
**Related:** DWARF, debug info (debug symbols), llvm-dwarfdump, compiler version
**Plain:** The map format that debugging tools read has editions, and an old tool may not understand a new one.
**Simple:** An old music player can't open a file saved in a newer format.

### garbled backtrace (corrupt stack)
**Meaning:** A stack trace with nonsense frames or one that stops early. Causes include overwritten stack memory, missing frame pointers or unwind data, mismatched binaries or a jump through a bad pointer.
**Usage:** "The backtrace is garbage, run it with AddressSanitizer to find the overwrite."
**Related:** call stack (stack frames view), frame pointer, stack unwinding, AddressSanitizer
**Plain:** The list of steps leading to a crash makes no sense, often because the program damaged its own notes.
**Simple:** Following breadcrumbs home after birds ate some and moved others.

### llvm-dwarfdump
**Meaning:** An LLVM tool that prints and checks the DWARF information in object files and binaries. It helps to see which source files, variables and line mappings were really recorded, and its verify option reports malformed data.
**Usage:** "Use llvm-dwarfdump to check whether that function has line info at all."
**Related:** DWARF, debug info (debug symbols), DWARF version (DWARF 4, DWARF 5), objdump
**Plain:** It is a viewer that shows the hidden debugging notes inside a program.
**Simple:** Holding a parcel up to a scanner to see what was actually packed inside.
