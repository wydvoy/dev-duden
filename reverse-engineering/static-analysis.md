# Static Analysis

Terms for understanding a binary without running it: disassembly, decompilation, cross-references, calling conventions, symbols and structure recovery.

### disassembly (disasm)
**Meaning:** The translation of raw machine code bytes into human-readable assembly instructions, one instruction at a time.
**Usage:** "I pulled the disassembly around the crash address and spotted a null pointer dereference."
**Related:** disassembler, listing, instruction decoder, decompilation
**Plain:** Turning a program's raw number codes into short readable commands (assembly), one command at a time, so a person can follow what the program does.
**Simple:** A wall of numbers becomes a list of steps: “put 5 in box A, add box B, jump back.”

### disassembler
**Meaning:** A tool that turns machine code into assembly text, either offline or inside a debugger.
**Usage:** "The disassembler split the jump table into twenty unreachable blocks, so I followed it manually."
**Related:** disassembly, IDA Pro, objdump, lifting
**Plain:** A tool that turns a program's raw number codes into readable assembly text. It can work on a saved file or inside a tool that runs the program step by step.
**Simple:** You feed a music box's punched paper strip into a reader, and it prints the notes as letters.

### linear sweep disassembly
**Meaning:** A disassembly strategy that decodes every byte sequentially from start to end, whether or not it is actually executed.
**Usage:** "Linear sweep flagged data as instructions after the inline string table."
**Related:** recursive descent disassembly, disassembler, instruction boundary, alignment
**Plain:** A way of reading a program that decodes every byte from start to end in order, even bytes that are stored data and never run as commands.
**Simple:** You read a recipe book cover to cover, treating the shopping list page as cooking steps too.

### recursive descent disassembly
**Meaning:** A disassembly strategy that starts at known entry points and follows control flow, decoding only reachable code.
**Usage:** "Recursive descent missed the handler because nothing branches to it; I added it as an entry point."
**Related:** linear sweep disassembly, control-flow graph, entry point, code xref
**Plain:** A way of reading a program that starts at known starting points and follows each jump and call, decoding only parts the program can actually reach.
**Simple:** You follow a choose-your-own-adventure book only by its “turn to page” links, skipping pages nothing points to.

### decompilation
**Meaning:** The translation of assembly back into a higher-level, C-like representation that is easier to reason about.
**Usage:** "The decompiler lost the loop variable type, so I fixed it in the local types and regenerated."
**Related:** decompiler, pseudocode, type propagation, static analysis
**Plain:** Turning low-level assembly commands back into code that looks like a higher-level programming language, such as C, so the logic is easier to understand.
**Simple:** Hundreds of tiny “move this, add that” steps become one readable line: “total = price times count.”

### decompiler
**Meaning:** A tool that lifts machine code into readable pseudo-source, usually with inferred types and variable names.
**Usage:** "The decompiler output was clean enough to copy the algorithm straight into a script."
**Related:** decompilation, pseudocode, Hex-Rays, lifting
**Plain:** A tool that turns a program's raw machine code into readable, source-like code. It usually guesses the kinds of values involved and gives variables names.
**Simple:** You hand over a baked cake, and the tool writes out a likely recipe with ingredient names.

### cross-reference (xref)
**Meaning:** A recorded link from one location in a binary to another: typically from a reference to the code or data it touches.
**Usage:** "I opened the xrefs on that string to find the function that prints the error."
**Related:** code xref, data xref, reference, call graph
**Plain:** A recorded link from one spot in a program to another, usually from the place that uses something to the code or data it uses.
**Simple:** In a book's index, “dragon” lists pages 12 and 48, showing every place the dragon appears.

### code xref
**Meaning:** A cross-reference from an instruction to another instruction, usually a branch, call or literal address.
**Usage:** "There are only two code xrefs to the validation routine; both go through the same wrapper."
**Related:** cross-reference, data xref, call site, branch target
**Plain:** A cross-reference from one command to another command, usually because it jumps there, calls it, or names its exact address.
**Simple:** A recipe step says “now go to step 9.” That link is noted so you can trace it later.

### data xref
**Meaning:** A cross-reference from code or data to a data address such as a string, global or table.
**Usage:** "The data xrefs on that global showed it was written in one place and read in dozens."
**Related:** code xref, global variable, string reference, structure recovery
**Plain:** A cross-reference from code or data to a stored piece of data, such as a text message, a shared value or a table.
**Simple:** Every recipe step that mentions “the sugar jar” is listed, so you can see who uses the sugar.

### control-flow graph (CFG)
**Meaning:** A directed graph of basic blocks connected by edges that represent possible transitions of execution.
**Usage:** "The CFG is a single chain with one dispatch at the top: that screams state machine."
**Related:** basic block, edge, call graph, obfuscation
**Plain:** A map of a program's chunks of straight-line code, with arrows showing which chunk can run next.
**Simple:** A board game map: squares are steps, arrows show where you might move next, including forks.

### basic block
**Meaning:** A straight-line sequence of instructions with one entry and one exit, containing no internal branch.
**Usage:** "The whole validation logic lives in one basic block; the rest is error handling."
**Related:** control-flow graph, edge, fall-through, branch
**Plain:** A run of commands that always executes start to finish: only one way in, one way out, and no jumps in the middle.
**Simple:** A straight hallway with one door at each end. Once you enter, you walk to the other door.

### call graph
**Meaning:** A graph whose nodes are functions and whose edges are calls between them.
**Usage:** "The call graph shows every path to the crypto routine funnels through one dispatcher."
**Related:** control-flow graph, call site, depth-first ordering, function identification
**Plain:** A map where each function (a named chunk of code) is a dot, and an arrow from one dot to another means the first one calls the second.
**Simple:** A family phone tree: Mom calls Aunt Jo, Aunt Jo calls two cousins. Arrows show who calls whom.

### function identification
**Meaning:** The process of locating function boundaries in a binary that has lost its symbols.
**Usage:** "Function identification nailed most boundaries, but the tail-call optimization fooled the last few."
**Related:** function boundary, function prologue, entry point, signature
**Plain:** Finding where each function starts and ends in a program whose names and labels were removed.
**Simple:** A book with no chapter titles. You mark where each chapter begins and ends by reading the text.

### function boundary
**Meaning:** The start and end address of a function as recovered by analysis or debug symbols.
**Usage:** "The boundary was off by one call because the function shares its epilogue with the neighbour."
**Related:** function prologue, epilogue, thunk, tail call
**Plain:** The start and end addresses of a function (a named chunk of code), found by analysis or read from saved debugging labels.
**Simple:** Sticky notes mark where chapter seven starts and stops in a book with no chapter headings.

### function prologue
**Meaning:** The instructions at the start of a function that set up its stack frame and preserve registers.
**Usage:** "The prologue sets up a frame pointer and saves three registers; the meat comes after."
**Related:** epilogue, stack frame, frame pointer, calling convention
**Plain:** The first few commands of a function. They set up its own scratch space in memory and save values that must be restored later.
**Simple:** Before cooking, you clear a counter space and set aside the tools you'll need to put back.

### function epilogue
**Meaning:** The instructions at the end of a function that restore the stack frame and return to the caller.
**Usage:** "Both exits jump to a single shared epilogue that restores the callee-saved registers."
**Related:** prologue, stack frame, return, tail call
**Plain:** The last few commands of a function. They put saved values back, release its scratch space, and return to the code that called it.
**Simple:** After cooking, you put borrowed tools back, wipe the counter, and hand the dish to whoever asked.

### thunk
**Meaning:** A small piece of code that redirects a call to another address, often used for imports or compiler padding.
**Usage:** "This thunk just jumps into the import table entry, so I renamed it after the API."
**Related:** tail call, import thunk, jump, wrapper
**Plain:** A tiny piece of code whose only job is to send a call on to another address. It often appears for functions borrowed from libraries or as filler.
**Simple:** A receptionist who answers every call only to say, “I'll transfer you,” and passes it along.

### tail call
**Meaning:** A call that is the last action of a function and is often compiled into a jump instead of a call.
**Usage:** "The tail call means this function has no epilogue of its own."
**Related:** jump, thunk, function boundary, optimization
**Plain:** A call that is the very last thing a function does. It is often turned into a plain jump, so the called function returns straight to the original caller.
**Simple:** A clerk passes your question to a coworker and leaves; the coworker answers you directly.

### calling convention
**Meaning:** The agreed rule for how arguments are passed, who cleans the stack and which registers are preserved.
**Usage:** "If we call it with the wrong calling convention the stack is trashed on return."
**Related:** cdecl, stdcall, fastcall, thiscall
**Plain:** The agreed rules for calling a function: where its inputs go, who cleans up afterward, and which stored values must survive the call.
**Simple:** A relay team agrees: hand the baton with your left hand, and the receiver puts away the water bottles.

### cdecl
**Meaning:** The calling convention where arguments are pushed on the stack and the caller cleans them up, used widely on x86.
**Usage:** "Variadic functions force cdecl because only the caller knows how many arguments there were."
**Related:** calling convention, stdcall, stack cleanup, variadic
**Plain:** A calling convention, common on older 32-bit Intel-style chips, where inputs are placed on the stack (a pile of saved values) and the calling code removes them afterward.
**Simple:** You bring dishes to a friend's dinner, and you take your own empty dishes home afterward.

### stdcall
**Meaning:** The x86 calling convention where arguments are passed on the stack and the callee cleans them up.
**Usage:** "Windows API functions almost all use stdcall, so the `ret 8` at the end is expected."
**Related:** calling convention, cdecl, WinAPI, stack cleanup
**Plain:** A 32-bit Intel-style calling convention where inputs are placed on the stack (a pile of saved values) and the called function removes them before returning.
**Simple:** You bring dishes to a friend's dinner, and the host washes and clears them before you leave.

### fastcall
**Meaning:** A calling convention that passes the first arguments in registers to reduce stack traffic.
**Usage:** "The first two arguments arrive in ECX and EDX, so this is fastcall, not stdcall."
**Related:** calling convention, thiscall, register argument, x64 calling convention
**Plain:** A calling convention that passes the first few inputs in the processor's quick storage slots (registers) instead of the slower stack.
**Simple:** A cashier takes the first two items straight from your hands; the rest go on the conveyor belt.

### thiscall
**Meaning:** The calling convention used by C++ member functions, passing `this` in a register on x86.
**Usage:** "ECX holds the object pointer, so it's thiscall and the struct starts at the address in ECX."
**Related:** calling convention, member function, vtable, fastcall
**Plain:** The calling convention for functions that belong to C++ objects. On 32-bit Intel-style chips, the object being worked on is passed in a register (a quick storage slot).
**Simple:** Every request to the mechanic comes with your car keys in a special tray, so they know which car.

### x64 calling convention
**Meaning:** The standard argument-passing rules for 64-bit code, which pass the first few arguments in registers.
**Usage:** "On x64 we only see four register arguments, so the rest are spilled on the stack."
**Related:** calling convention, register argument, shadow space, stack unwinding
**Plain:** The standard rules for passing inputs in 64-bit programs. The first few inputs go into the processor's quick storage slots (registers); any extra go on the stack.
**Simple:** A coat check has a few hooks by the desk. The first coats go there; extra coats go in the back.

### stack frame
**Meaning:** The per-call region of the stack storing saved registers, local variables and arguments.
**Usage:** "The stack frame is 0x40 bytes, mostly for two local buffers."
**Related:** frame pointer, local variable, stack offset, prologue
**Plain:** The private piece of the stack a function gets each time it is called, holding its local values, its inputs and saved values to restore.
**Simple:** Each card game hand gets its own tray for your cards and notes, cleared when the hand ends.

### frame pointer
**Meaning:** A register (commonly EBP/RBP) that points at a fixed position in the stack frame so locals and args are at constant offsets.
**Usage:** "Frame pointer omission makes the offsets relative to RSP, which shifts with every push."
**Related:** stack frame, stack offset, prologue, frame pointer omission
**Plain:** During a function call, the processor can keep a fixed reference address in a small storage slot. The program finds that call’s data at known distances from this address.
**Simple:** A calculation needs extra temporary space. Its starting reference stays put, so it can still find the saved price eight bytes away.

### stack unwinding
**Meaning:** The process of walking back through stack frames to recover the call chain, using frame pointers or unwind metadata.
**Usage:** "The backtrace ended early because an exception handler skipped the unwind info."
**Related:** call stack, unwind info, exception handling, frame pointer
**Plain:** Stepping back through the stack frames, one call at a time, to rebuild the chain of which function called which, using saved links or stored notes.
**Simple:** You retrace your steps: kitchen, before that hallway, before that front door. Now you know your route.

### import table
**Meaning:** The PE/ELF table listing external functions and data the binary needs from shared libraries.
**Usage:** "Nothing in the import table hints at networking, so the resolver must be resolving APIs dynamically."
**Related:** export table, IAT, imported function, ordinal
**Plain:** A list inside a program file naming the outside functions and data it needs from shared libraries (code files other programs also use).
**Simple:** A recipe's ingredient list names items you'll borrow from the neighbor: eggs from Sam, flour from Ana.

### export table
**Meaning:** The list of functions and data a module makes available to other modules.
**Usage:** "The export table is empty, which tells us this is an executable and not a library."
**Related:** import table, exported symbol, ordinal, EAT
**Plain:** A list of the functions and data a code file offers for other code files to use.
**Simple:** A library's catalog of books available to borrow, showing what it lends to others.

### imported function
**Meaning:** A function that the binary calls but does not define itself; it resolves to a library at load time.
**Usage:** "The imported function list is almost a map of the program's capabilities."
**Related:** import table, IAT, library, API monitoring
**Plain:** A function a program calls but does not contain. When the program loads, the call is connected to that function in a shared library.
**Simple:** Your game's “save to cloud” button calls code that lives in the phone's system, not in the game.

### ordinal
**Meaning:** An index into a module's export table used to import a function when no name is present.
**Usage:** "This callback is imported by ordinal only, so we have to map the ordinal to a name ourselves."
**Related:** export table, import table, name mangling
**Plain:** A number that picks an entry in a code file's list of offered functions. It is used to import a function when no name is given.
**Simple:** Ordering “number 7” at a takeout place without knowing the dish's name.

### import address table (IAT)
**Meaning:** The array of resolved addresses that an executable reads when calling imported functions.
**Usage:** "Reading the IAT at runtime gave us the resolved address of every WinAPI import."
**Related:** import table, IAT hook, imported function, dynamic resolution
**Plain:** A list of addresses, filled in when the program loads, that the program reads to find each borrowed function when calling it.
**Simple:** A phone's speed dial: press 3 and it calls whatever number was filled into slot 3 earlier.

### signature
**Meaning:** A byte pattern or metadata record used to recognise a function, library or structure automatically.
**Usage:** "The signature matched a hundred functions in the binary but only one in the crypto library."
**Related:** FLIRT, byte pattern, fingerprint, library identification
**Plain:** A byte pattern or stored description that lets a tool recognise a known function, library or data layout automatically.
**Simple:** A face-recognition app spots your friend in a crowd photo by matching their features.

### FLIRT signature
**Meaning:** A Fast Library Identification and Recognition Technology record that matches known library functions in IDA.
**Usage:** "Applying the FLIRT signatures renamed half the functions back to their CRT names."
**Related:** signature, library identification, IDA Pro, pattern
**Plain:** A record used by the IDA analysis tool (FLIRT, Fast Library Identification and Recognition Technology) to recognise known library functions inside a program and name them.
**Simple:** A song-recognition app hears a few seconds of music and shows the title of the famous song.

### byte pattern signature
**Meaning:** A short sequence of bytes (often with wildcards) used to locate a specific spot in a binary across versions.
**Usage:** "A three-instruction byte pattern found the function even after the update moved it."
**Related:** signature, wildcard, pattern scan, version tracking
**Plain:** A short sequence of bytes, often with “match anything” spots, used to find the same place in a program even across different versions.
**Simple:** Searching a reissued book for the phrase “once upon a ___ time” finds the opening page even if layout changed.

### structure recovery
**Meaning:** The reconstruction of a data layout (fields, offsets, sizes) from how a program reads and writes memory.
**Usage:** "Structure recovery gave us a 0x18-byte struct with a pointer at offset 0x10."
**Related:** struct layout, field offset, type propagation, local types
**Plain:** Rebuilding the layout of a group of stored values (which pieces, where, and how big) by watching how a program reads and writes memory.
**Simple:** Watching someone always grab a toothbrush from the left slot and floss from the right, you sketch the holder's layout.

### struct layout inference
**Meaning:** The act of deducing field names, types and offsets of a structure from access patterns.
**Usage:** "Access patterns plus the constructor prologue gave us the full struct layout inference."
**Related:** structure recovery, field offset, padding, vtable
**Plain:** Working out the names, kinds and positions of the pieces in a group of stored values by studying how the program accesses them.
**Simple:** Seeing a bento box opened, rice always scooped from corner one, fish from corner two, you label each compartment.

### local types
**Meaning:** A user-editable type database in an analyzer where recovered structs and prototypes are stored.
**Usage:** "I added the recovered struct to local types and immediately the decompiler cleaned up."
**Related:** types database, structure recovery, header file, type propagation
**Plain:** An editable collection inside an analysis tool where a person stores recovered data layouts and function descriptions to reuse while studying a program.
**Simple:** A notebook where you write “Box A holds name, then age” so every later page can use it.

### header file
**Meaning:** A source-level type and prototype file imported into an analyzer to improve decompilation.
**Usage:** "Importing the Windows header file retyped every API call in one pass."
**Related:** local types, signature, PDB, API definitions
**Plain:** A source file of type and function descriptions that can be loaded into an analysis tool so its readable output becomes clearer.
**Simple:** Loading a TV remote's button labels into a universal remote, so buttons show names instead of numbers.

### PDB (program database)
**Meaning:** A debug-symbol file containing function names, types, and line information for a binary.
**Usage:** "The PDB was shipped alongside the executable, so we had every function name for free."
**Related:** debug symbols, public symbols, symbol server, line numbers
**Plain:** A separate debugging file holding a program's function names, data types and source line details.
**Simple:** A map's legend sheet that names every road and building, sold separately from the blank map.

### symbol table
**Meaning:** A table linking names to addresses inside a binary or object file.
**Usage:** "The ELF symbol table survived the strip because the dynamic table is still present."
**Related:** stripped binary, debug symbols, symbol, linking
**Plain:** A symbol table lists names of functions and variables with their memory addresses in a compiled program. It helps find where each part is stored.
**Simple:** You look up a phone book to find a person's number. The symbol table is like that book for a program's parts.

### stripped binary
**Meaning:** A binary whose symbol table and debugging information have been removed.
**Usage:** "The binary is stripped, so everything must be named by hand or matched by signature."
**Related:** symbol table, function identification, signature, names
**Plain:** A compiled program whose list of names and debugging details have been removed.
**Simple:** A board game with all labels peeled off the pieces. You must work out which piece is which.

### name mangling
**Meaning:** The encoding of namespaces, classes and parameter types into a linker symbol, as C++ compilers do.
**Usage:** "The mangled name decodes to an `operator<<` overload, which tells us the class is a stream."
**Related:** demangling, RTTI, exported symbol, C++
**Plain:** The way C++ compilers pack a function's group names, class and input types into one coded name the linker (the tool that joins code pieces) can tell apart.
**Simple:** Two kids named Max become “Max-from-room3-age9” and “Max-from-room5-age7” on the school list.

### demangling
**Meaning:** The decoding of a mangled symbol back into a readable C++ signature.
**Usage:** "Demangling turned `_ZN4Shop5totalEv` into `Shop::total(void)`."
**Related:** name mangling, symbol, RTTI
**Plain:** Decoding a packed, coded function name back into a readable C++ name showing its class, function and input types.
**Simple:** A coded label “Max-r3-a9” is read aloud as “Max, room three, age nine.”

### RTTI (run-time type information)
**Meaning:** Compiler-generated type metadata that lets C++ code identify objects at runtime across an inheritance tree.
**Usage:** "The RTTI list gave us the class hierarchy without opening a single function."
**Related:** vtable, name mangling, class hierarchy, structure recovery
**Plain:** Type details a C++ compiler adds to a program so the code can check, while running, what kind of object something is within a family of related classes.
**Simple:** At a pet show, each animal wears a tag: “Dog, a kind of Mammal, a kind of Animal.”

### vtable (virtual function table)
**Meaning:** A per-class array of function pointers used to implement virtual dispatch in C++.
**Usage:** "The first field of the object is a vtable pointer, and the table lists eleven methods."
**Related:** thiscall, RTTI, vtable hook, member function
**Plain:** A list of function addresses kept for each C++ class. An object points to its class's list, so calling a shared method runs the right version for that object.
**Simple:** Each game character carries a card saying which jump move to use: the frog's card says hop, the bird's says fly.

### string reference
**Meaning:** An occurrence of a readable string in the binary and its cross-references.
**Usage:** "One string reference in an error path led straight to the license check."
**Related:** data xref, cross-reference, heuristic, identification
**Plain:** A piece of readable text stored inside a program, together with links to every place in the code that uses it.
**Simple:** You spot the message “Wrong password” in a game's files and jump to the code that shows it.

### jump table
**Meaning:** A table of branch targets used to implement dense switch statements via an indexed indirect jump.
**Usage:** "The jump table has 32 entries; I named each one as a state in the parser."
**Related:** switch recovery, indirect jump, basic block, dispatch
**Plain:** A list of destination addresses used to run a switch statement with many cases: the program uses a number to pick an entry and jumps there.
**Simple:** An elevator panel: press 4 and the elevator looks up floor 4 and goes straight there.

### switch statement recovery
**Meaning:** The process of reconstructing a switch from an indirect jump and its target table.
**Usage:** "Switch statement recovery was lost because the table is obfuscated behind an offset."
**Related:** jump table, indirect jump, control-flow graph, decompiler
**Plain:** Rebuilding the original many-choice switch statement from a jump whose destination comes from a table, plus that table of destinations.
**Simple:** Seeing an elevator panel and its floor list, you write: “if 1, lobby; if 2, gym; if 3, pool.”

### indirect jump
**Meaning:** A jump whose destination is computed at runtime from a register or memory location.
**Usage:** "The indirect jump reads from the table at RDX, so we dumped the table to see all targets."
**Related:** jump table, switch recovery, virtual call, dispatch
**Plain:** A jump whose destination is not written in the command but worked out while the program runs, from a stored value.
**Simple:** A bus driver doesn't know the stop until checking today's note on the dashboard.

### pseudocode
**Meaning:** The higher-level, source-like output a decompiler produces for a function.
**Usage:** "The pseudocode is 200 lines, but the core loop is just four lines."
**Related:** decompilation, decompiler, type propagation, variable renaming
**Plain:** The readable, source-like code a decompiler produces for a function.
**Simple:** Instead of raw numbers, you see “if score > 100, show trophy.”

### type propagation
**Meaning:** The inference of variable and expression types across the decompiler's analysis from usage.
**Usage:** "Once the pointer type propagated, the decompiler stopped showing accesses as raw offsets."
**Related:** decompilation, structure recovery, local types, inference
**Plain:** Working out what kind of value each variable holds by spreading clues from where it is used to everything connected to it.
**Simple:** Once you know one box holds shoes, the box it was poured into must hold shoes too.

### local variable identification
**Meaning:** The attribution of stack or register slots to distinct source-level variables.
**Usage:** "Local variable identification merged two separate flags into one slot because both were reused."
**Related:** stack variable, decompiler, variable renaming, stack offset
**Plain:** Deciding which memory or register slots belong to which separate variables from the original source code.
**Simple:** A shared locker holds gym clothes in the morning and books later; you realize it's two different uses.

### stack variable
**Meaning:** A variable stored at a fixed offset within a function's stack frame.
**Usage:** "The stack variable at `rbp-0x24` holds the loop counter."
**Related:** stack frame, local variable, stack offset, frame pointer
**Plain:** A variable kept at a fixed spot inside a function's private area of the stack.
**Simple:** Your seat number on a train: seat 12 in your car is always where your bag sits this trip.

### argument recovery
**Meaning:** The reconstruction of a function's parameter list from how the calling convention uses registers and stack.
**Usage:** "Argument recovery gave us six parameters, three of them pointers to input buffers."
**Related:** calling convention, prototype, decompiler, local types
**Plain:** Rebuilding a function's list of inputs by looking at which registers and stack spots the calling rules say carry them.
**Simple:** Watching what a chef grabs from the delivery tray each time, you list the dish's ingredients.

### library identification
**Meaning:** The identification of statically linked library code within a binary, usually by signature matching.
**Usage:** "Library identification tagged the compression routine as zlib, which saved hours."
**Related:** FLIRT, signature, compiler detection, library function recognition
**Plain:** Spotting code from a known library that was copied into a program, usually by matching it against stored patterns.
**Simple:** A music app recognizes a sampled chorus inside a new song and names the original track.

### compiler fingerprinting
**Meaning:** The inference of which compiler, version and optimization level built a binary from code and metadata patterns.
**Usage:** "The library call idiom and the prologue pattern point to a specific MSVC version."
**Related:** optimization level, library identification, pattern, identification
**Plain:** Guessing which compiler, which version and which speed settings built a program by looking at telltale patterns in its code and extra data.
**Simple:** Recognizing which bakery made a cookie from its shape, stamp and the way the edges are crimped.

### optimization level detection
**Meaning:** Determining whether code was compiled optimized or in debug mode from structure and idioms.
**Usage:** "No frame pointer, aggressive inlining, and no call to a stack check routine imply full optimization."
**Related:** compiler fingerprinting, inlining, prologue, tail call
**Plain:** Telling whether a program was built for speed or for easy debugging, by looking at how its code is shaped.
**Simple:** A fast-cooking recipe merges and skips steps; a practice version lists and labels every step. You tell which one you hold by its shape.

### dead code elimination
**Meaning:** Removing code that can never execute or whose result is unused, done by compilers and by analysts for readability.
**Usage:** "The compiler's dead code elimination left only the fast path, which is why the function looks short."
**Related:** optimization, code coverage, reachability, basic block
**Plain:** Removing code that can never run or whose result is never used. Compilers do it automatically, and analysts do it by hand to make code easier to read.
**Simple:** You cross out a recipe step that says “prepare garnish” when the garnish is never served.

### constant folding
**Meaning:** The compile-time evaluation of an expression whose operands are constant; also a decompiler cleanup pass.
**Usage:** "Constant folding turned the hash into one immediate value, so we searched for that literal."
**Related:** optimization, immediate, decompiler, pattern
**Plain:** Working out a calculation ahead of time when all its values are already fixed, and storing just the answer. Decompilers use the same trick to tidy their output.
**Simple:** A recipe says “2 cups plus 3 cups.” You just write “5 cups” on the card.

### dominator tree
**Meaning:** A tree over a control-flow graph where each node dominates all paths to its descendants, used to find loops and structure.
**Usage:** "The dominator tree showed the dispatcher block dominates every case block."
**Related:** control-flow graph, loop detection, SSA form, basic block
**Plain:** A tree built from a control-flow graph: a block sits above another if every path from the start to that block must pass through it. It helps find loops and structure.
**Simple:** Every route into the stadium passes the main gate, so the gate sits above every section on the chart.

### loop detection
**Meaning:** The identification of loops in a control-flow graph by finding back edges and strongly connected components.
**Usage:** "Loop detection grouped the nine blocks into one loop with a single exit."
**Related:** dominator tree, back edge, control-flow graph, basic block
**Plain:** Finding loops in a control-flow graph by looking for arrows that lead back to earlier blocks and groups of blocks that can all reach each other.
**Simple:** On a board game map, you notice arrows that send you back to earlier squares, forming a circuit.

### SSA form (static single assignment)
**Meaning:** An intermediate representation where each variable is assigned once, making data-flow analysis explicit.
**Usage:** "The lift to SSA exposed the constant being computed in a register chain."
**Related:** data flow, intermediate representation, decompiler, dominator tree
**Plain:** A way of writing code where every variable gets a value exactly once. Each change becomes a new variable, so it is clear where every value came from.
**Simple:** Instead of erasing “score” on a whiteboard, you write score1, score2, score3 so each value stays visible.

### intermediate representation (IR)
**Meaning:** A normalized representation between machine code and source code, easy to analyse and rewrite.
**Usage:** "Working at IR level let us write one pass that handled every architecture."
**Related:** lifting, SSA form, VEX IR, P-code
**Plain:** A standard in-between form of code, between machine code and source code, that tools can study and rewrite easily.
**Simple:** Translators turn French and Japanese into one shared simple English draft, then edit that draft.

### lifting
**Meaning:** Translating low-level instructions into a higher-level representation such as IR or pseudocode.
**Usage:** "Lifting x86 semantics gave us expressions instead of mnemonics."
**Related:** intermediate representation, decompiler, VEX IR, P-code
**Plain:** Translating low-level machine commands into a higher-level form, such as an in-between code format or readable pseudocode.
**Simple:** “Move 5 to box A, add box B” becomes “total = 5 + b.”

### VEX IR
**Meaning:** The IR format used by Valgrind and several analysis tools, describing each instruction as statements and expressions.
**Usage:** "The VEX IR dump showed the memory read clearly separated from the arithmetic."
**Related:** intermediate representation, lifting, memory access, taint analysis
**Plain:** The in-between code format used by Valgrind and several analysis tools, which describes each machine command as simple statements and calculations.
**Simple:** Each dance move is written as small notes: “left foot forward,” “turn,” so any dancer can follow.

### P-code
**Meaning:** An architecture-neutral instruction set used by Ghidra to model CPU semantics for analysis and emulation.
**Usage:** "The P-code for a call instruction makes parameters and the return target explicit."
**Related:** intermediate representation, lifting, emulation, decompiler
**Plain:** A chip-independent set of simple commands that the Ghidra tool uses to describe what processor commands do, for analysis and for imitating the processor.
**Simple:** A universal recipe card style that rewrites dishes from any cuisine into the same basic steps.

### binary diffing (bin-diff)
**Meaning:** Comparing two binaries to identify matched functions and the changes between them.
**Usage:** "Binary diffing between the two versions matched 2,300 functions and flagged the changed checks."
**Related:** similarity, patch diffing, function matching, version tracking
**Plain:** Comparing two compiled programs to pair up matching functions and point out what changed between them.
**Simple:** Laying two versions of a spot-the-difference picture side by side and circling what changed.

### similarity hashing
**Meaning:** Hashing a file or code fragment in a way that preserves similarity, so near variants share a hash.
**Usage:** "Similarity hashing clustered the samples into one family."
**Related:** binary diffing, clustering, fingerprint, family attribution
**Plain:** Making a short fingerprint of a file or code piece so that near-identical versions get matching or close fingerprints.
**Simple:** Two photos of the same dog, one slightly cropped, get nearly the same thumbnail code, so they're grouped.

### entry point
**Meaning:** The address where execution begins, as given in the executable's header; TLS callbacks run even before it. In firmware it is the reset handler from the vector table.
**Usage:** "The entry point is not `main`; it is the CRT startup that calls `main`."
**Related:** startup routine, TLS callback, function identification, OEP
**Plain:** The address where a program starts running, as listed in its file header, though some setup code can run before it. In device firmware, it is the startup routine run at power-on.
**Simple:** A theme park's main gate: every visit starts there, though staff unlock it before guests arrive.

### listing
**Meaning:** The full disassembly document of a binary, mixing code and data in address order.
**Usage:** "I scrolled the listing to the data segment and defined the table."
**Related:** disassembly, disassembler, segment
**Plain:** The full disassembled view of a program, showing code and data together in order of their addresses.
**Simple:** A full transcript of a recording, line by line, including both the dialogue and the background notes.

### mnemonic
**Meaning:** The short human-readable name of an instruction, such as `mov` or `jmp`.
**Usage:** "The mnemonic alone is not enough; the operand tells you whether it is a call or a jump."
**Related:** operand, instruction, disassembly
**Plain:** The short readable name of a machine command, such as mov or jmp.
**Simple:** Instead of “button 37,” the remote's button just says “Play.”

### operand
**Meaning:** A value or location used by an instruction: register, immediate, or memory reference.
**Usage:** "The second operand is a memory read through RSI, so we typed it as `char*`."
**Related:** mnemonic, immediate, addressing mode, instruction
**Plain:** A value or location a command works on: a processor storage slot (register), a number written in the command, or a spot in memory.
**Simple:** In “put 5 in box A,” the 5 and box A are what the command works on.

### unwind info
**Meaning:** Metadata that describes how to restore registers and the stack after a function's prologue has run.
**Usage:** "The unwind info confirms the function touches RSP only in its prologue."
**Related:** stack unwinding, exception handling, exception directory, frame pointer
**Plain:** Saved notes that describe how to put back registers and the stack to the state from before a function's setup commands ran.
**Simple:** A note says: “I moved the couch and borrowed two chairs,” so anyone can put the room back.

### exception handling
**Meaning:** The language or OS mechanism by which code resumes from faults, often stored as tables in the binary.
**Usage:** "The exception handling table has one handler for the whole function, which we analysed next."
**Related:** unwind info, structured exception handling, landing pad, stack unwinding
**Plain:** The way a language or operating system lets code recover and carry on after an error, often stored as tables inside the program.
**Simple:** A game crashes into a wall; instead of quitting, it restarts you at the last checkpoint.

### structured exception handling (SEH)
**Meaning:** The Windows mechanism for handling faults across nested frames, visible in the binary as handler records.
**Usage:** "A suspicious `__try` block in the decompiler hinted at an anti-debug trick."
**Related:** exception handling, unwind info, VEH, anti-debug
**Plain:** The Windows way of handling errors across functions called inside one another, visible in a program as records pointing to handler code.
**Simple:** Each room in a building has a fire plan; if one room fails, the next room out takes over.

### global variable
**Meaning:** A variable at a fixed address shared across a module, reachable by direct reference from code.
**Usage:** "The global variable holding the license key is written once and read on every check."
**Related:** data xref, segment, reference, symbol
**Plain:** A variable kept at one fixed address that all the code in a module (one program file) can reach directly by that address.
**Simple:** A family whiteboard on the fridge: anyone in the house can read or change the grocery list.

### array recovery
**Meaning:** Inferring the base address, element type and length of an array from indexed access patterns.
**Usage:** "The loop bound `cmp esi, 0x10` and the stride of four bytes gave us a 16-entry array of dwords."
**Related:** structure recovery, loop detection, indexing, type propagation
**Plain:** Working out where a list of same-kind items starts in memory, what each item is, and how many there are, from how the code steps through it.
**Simple:** Seeing someone grab cups from a shelf every few inches, sixteen times, you figure out it holds sixteen cups.

### enumerator recovery
**Meaning:** Reconstructing an enum from the distinct constants compared against a single variable.
**Usage:** "Enumerator recovery listed seven states, each matching a case in the switch."
**Related:** switch recovery, constant folding, decompiler, local types
**Plain:** Rebuilding a named list of options (an enum) from the different fixed numbers that the code compares one variable against.
**Simple:** A traffic light code checks “if 1… if 2… if 3”; you label them red, yellow, green.

### compiler padding
**Meaning:** Extra bytes inserted into structures or between functions for alignment purposes.
**Usage:** "The four bytes before the pointer are compiler padding, not a separate field."
**Related:** structure recovery, alignment, padding, struct layout
**Plain:** Extra empty bytes the compiler adds inside data layouts or between functions so later items start at a tidy address.
**Simple:** An egg carton keeps empty spaces so every egg sits neatly in its own slot.

### alignment
**Meaning:** The rule by which fields, code and sections start at addresses of a particular multiple.
**Usage:** "The struct reads are all 8-byte aligned, so the layout targets x64."
**Related:** padding, structure recovery, section, offset
**Plain:** The rule that data fields, code and file sections must start at addresses that are a multiple of a certain number.
**Simple:** Parking spaces painted every ten feet; every car must start at a line, not in between.

### section
**Meaning:** A named region of a binary with a purpose such as code, constants, data or resources.
**Usage:** "The string sits in the section marked read-only, so it cannot be a buffer."
**Related:** segment, header, section table, memory protection
**Plain:** A named region of a program file with one job, such as holding code, fixed values, changeable data or extras like images.
**Simple:** A binder with labeled tabs: Recipes, Shopping Lists, Photos. Each tab holds one kind of page.

### fingerprint
**Meaning:** A compact summary of code or binary traits used for identification and clustering.
**Usage:** "The function-level fingerprint matched across three firmware versions."
**Related:** similarity hashing, signature, clustering, identification
**Plain:** A short summary of a program's or code piece's telltale traits, used to recognise it and group it with similar ones.
**Simple:** Sorting birds by beak shape, wing color and song lets you name a species and group lookalikes.

### pattern scan
**Meaning:** Searching for a byte pattern, often with wildcards, to find a target address inside a memory image.
**Usage:** "A pattern scan for the function prologue and a nearby constant found the target reliably."
**Related:** signature, byte pattern, wildcard, hooking
**Plain:** Searching a program's memory for a byte pattern, often with “match anything” spots, to find a specific address.
**Simple:** Searching a crossword grid for “C_T” finds both CAT and COT.

### wildcard
**Meaning:** A placeholder in a byte pattern that matches any byte, used to ignore fields that change between versions.
**Usage:** "The call offset varies, so I wildcarded those four bytes."
**Related:** pattern scan, signature, byte pattern
**Plain:** A placeholder in a byte pattern that matches any byte, used to skip over parts that differ between versions.
**Simple:** In a word search for “B_LL,” the blank matches BALL, BELL or BILL.

### identification
**Meaning:** Naming a code region, function or data structure by matching it against known knowledge.
**Usage:** "The identification of the routine as a base64 decoder explained the strange constants."
**Related:** library identification, signature, fingerprint, naming
**Plain:** Naming a piece of code, a function or a data layout by matching it against things already known.
**Simple:** A birdwatcher compares a bird to a field guide and writes “robin” next to the sketch.

### renaming
**Meaning:** Assigning meaningful names to recovered functions, variables and structures in an analyzer.
**Usage:** "Renaming the function after its effect made the call graph readable."
**Related:** symbolication, function identification, local types, naming
**Plain:** Giving meaningful names to recovered functions, variables and data layouts inside an analysis tool.
**Simple:** Relabeling jars marked “Jar 7” and “Jar 12” as “Sugar” and “Salt” once you taste them.

### symbolication
**Meaning:** Replacing raw addresses in a trace or listing with symbol names.
**Usage:** "Symbolication mapped the stall address to a mutex wait inside the audio thread."
**Related:** symbol table, backtrace, renaming, PDB
**Plain:** Replacing raw memory addresses in a log or listing with the readable names of the functions or data at those addresses.
**Simple:** A crash report saying “error at 0x4F2A” becomes “error in saveGame.”

### Hex-Rays
**Meaning:** The decompiler component shipped with IDA Pro that produces C-like pseudocode.
**Usage:** "Hex-Rays produced a clean loop after I retyped the pointer argument."
**Related:** decompiler, decompilation, IDA Pro, pseudocode
**Plain:** The decompiler that comes with the IDA Pro analysis tool and produces C-like readable code.
**Simple:** An add-on that turns a game's raw number codes into readable lines like “if lives == 0, end game.”

### objdump
**Meaning:** A command-line disassembler for object files and executables.
**Usage:** "A quick objdump of the section headers showed which regions are executable."
**Related:** disassembler, listing, tooling, section
**Plain:** A command-line tool that disassembles compiled program files, printing their machine code as readable commands.
**Simple:** You type one command and a program file prints out as a list of readable steps.

### back edge
**Meaning:** An edge in a control-flow graph that points backwards, forming a loop.
**Usage:** "The back edge jumps from the end of the block back to the top of the loop."
**Related:** loop detection, control-flow graph, basic block
**Plain:** An arrow in a control-flow graph that leads back to an earlier block, creating a loop.
**Simple:** A board game square that says “go back to start,” so you circle around again.

### call site
**Meaning:** The instruction address where a function invokes another function.
**Usage:** "The call site in the error path is the only caller of the cleanup routine."
**Related:** call graph, xref, call, reference
**Plain:** The address of the exact command where one function calls another.
**Simple:** The line in a play script where the actor shouts, “Enter the doctor!”

### variadic function
**Meaning:** A function accepting a variable number of arguments, typically using a format string or explicit count.
**Usage:** "The variadic function uses cdecl so the caller knows how many arguments to pop."
**Related:** cdecl, calling convention, argument recovery, format string
**Plain:** A function that accepts any number of inputs. It usually learns how many from a format text or a given count.
**Simple:** A pizza order taking any number of toppings, with the first line saying “3 toppings follow.”

### data flow
**Meaning:** The tracking of where values come from and where they go through registers and memory.
**Usage:** "Data flow analysis showed the key bytes come from the import table, not a constant."
**Related:** taint analysis, SSA form, propagation, def-use chain
**Plain:** Tracking where values come from and where they travel through registers (processor storage slots) and memory.
**Simple:** Following a coin from your wallet, to the vending machine, to the snack you get.

### def-use chain
**Meaning:** A link between a definition of a value and each use of it, used to reason about variable lifetimes.
**Usage:** "The def-use chain showed the flag is set once and read nowhere."
**Related:** data flow, SSA form, dead code elimination, variable
**Plain:** A link from the place a value is set to each place it is later used, which helps show how long the value stays alive.
**Simple:** A note says “I filled the water bottle,” with arrows to every time someone drinks from it.

### heuristic
**Meaning:** A rule of thumb used by analysis tools to guess meaning without proof.
**Usage:** "The heuristic marked it as `strcpy`, but the length argument says otherwise."
**Related:** signature, identification, decompiler, false positive
**Plain:** A rule of thumb an analysis tool uses to guess what something means, without proof it is right.
**Simple:** Guessing a cloudy sky means rain. Usually right, sometimes not.

### false positive
**Meaning:** A match or classification produced by analysis that is not actually correct.
**Usage:** "The library signature gave a false positive on the function next door."
**Related:** signature, heuristic, verification, identification
**Plain:** A match or label an analysis produces that turns out to be wrong.
**Simple:** A spam filter puts your friend's party invite in the junk folder.

### fan-in
**Meaning:** The count of incoming references to a function or block, a measure of how much depends on it.
**Usage:** "The high fan-in on this encoder suggests it is a shared helper called by every output format."
**Related:** call graph, xref, call site, fan-out
**Plain:** How many references point into a function or block, showing how much other code depends on it.
**Simple:** A popular coffee shop with many streets leading to it; closing it affects lots of people.

### fan-out
**Meaning:** The count of outgoing references from a function or block, a measure of its complexity and dependencies.
**Usage:** "Fan-out of fifty means the function touches half the API surface."
**Related:** call graph, xref, dependency, complexity
**Plain:** How many references a function or block makes to other code, a sign of how complex it is and how much it relies on others.
**Simple:** A wedding planner who calls the florist, baker, band and venue depends on many people.

### .NET decompilation (IL decompilation)
**Meaning:** Recovering C# or VB source from .NET assemblies by decompiling their CIL bytecode, which keeps type names, methods and metadata, so output is often close to the original unless the assembly is obfuscated or compiled with Native AOT.
**Usage:** "It's a managed DLL, so .NET decompilation will give you near-original C# in seconds."
**Related:** dnSpy / ILSpy, decompilation, bytecode, obfuscation
**Plain:** Turning a finished .NET program back into readable source code. It often works well because such programs keep many original names.
**Simple:** Like reversing a translation where the translator kept all the original names and headings.

### checksec
**Meaning:** A script, also built into tools like pwntools, that reports a binary's exploit mitigations: NX, PIE, stack canaries, RELRO and FORTIFY_SOURCE. It is a standard first step when assessing exploitability.
**Usage:** "checksec says no PIE and partial RELRO, so the GOT overwrite is on the table."
**Related:** stack canary, PIE (position-independent executable), RELRO, NX bit
**Plain:** A quick check that lists which built-in protections against hacking a program was built with.
**Simple:** Like a quick inspection noting which doors have locks, alarms or cameras before judging a building's security.

### BinDiff
**Meaning:** A binary diffing tool that matches functions and basic blocks between two versions of a binary using control-flow graph structure and other signatures, working with IDA Pro, Ghidra and Binary Ninja exports. Used for patch analysis and porting symbols.
**Usage:** "BinDiff the patched DLL against last month's and the changed function is the bounds check."
**Related:** binary diffing (binary comparison), Diaphora, patch diffing, control-flow graph
**Plain:** A tool that compares two versions of a compiled program and shows which parts changed, even without the source code.
**Simple:** Like spot-the-difference between two photos of the same room, matching each object first.

### Detect It Easy (DIE)
**Meaning:** A file identification tool that uses scriptable signatures to report a binary's type, compiler, linker, packer, protector and installer, plus entropy views. Widely used for triage and considered a successor to PEiD.
**Usage:** "DIE says UPX 3.96 with a modified stub, so the standard unpacker probably won't work."
**Related:** Packer / Protector Detection, packer, entropy analysis, triage
**Plain:** A tool that looks at a program file and tells you what built it and whether it has been packed or protected to hide its contents.
**Simple:** Like reading the maker's stamp and the type of glue on a parcel before you open it.

### Windows driver reversing (DriverEntry, IOCTL dispatch)
**Meaning:** Analysing a Windows kernel driver by starting at DriverEntry, finding the MajorFunction dispatch table it fills in, and following the IRP_MJ_DEVICE_CONTROL handler to map each IOCTL code to its handler and input checks.
**Usage:** "Find the IRP_MJ_DEVICE_CONTROL handler from DriverEntry, then audit each IOCTL's buffer length check."
**Related:** IOCTL (Input/Output Control), IRP (I/O Request Packet), device driver, BYOVD (Bring Your Own Vulnerable Driver)
**Plain:** Studying the low-level software that lets Windows talk to hardware, by finding where it starts and which commands it accepts from programs.
**Simple:** Like finding a building's front desk, then reading the list of requests each office will handle.

### Electron app reversing (asar extraction)
**Meaning:** Analysing an Electron desktop app by extracting its app.asar archive, which bundles the JavaScript, HTML and resources, to read or modify the code, sometimes after undoing minification or checking asar integrity settings.
**Usage:** "Unpack app.asar and the whole frontend is just minified JavaScript you can read."
**Related:** Electron, minification, source map, JavaScript deobfuscation
**Plain:** Many desktop apps are built from web code packed into one archive file. Unpacking that file reveals the app's code so you can read it.
**Simple:** Like unzipping a parcel that turns out to contain the app's full instruction booklet.

### FindCrypt (crypto constant detection)
**Meaning:** A plugin and technique for disassemblers that scans a binary for known cryptographic constants, such as AES S-boxes, SHA initial values and CRC tables, to locate and identify crypto routines quickly.
**Usage:** "FindCrypt hit the AES S-box at 0x4a2000, so the function that references it is the encryptor."
**Related:** crypto identification, YARA rule, static analysis, S-box
**Plain:** A tool that searches a program for special numbers that well-known encryption methods always use, to find where the program encrypts data.
**Simple:** Like spotting a recipe because it lists the unusual spice that only that dish uses.

### Go binary reversing (gopclntab recovery)
**Meaning:** Analysing stripped Go binaries by parsing the runtime's pclntab, moduledata and type metadata, which survive stripping, to recover function names, source file paths, types and string layouts that Go does not null-terminate.
**Usage:** "The binary is stripped, but gopclntab still has every function name; run the Go loader script first."
**Related:** Go (Golang), symbol recovery, stripped binary, Rust binary reversing
**Plain:** Programs written in the Go language keep a hidden table of their own function names even after cleanup, which helps when taking them apart.
**Simple:** Like a book with its chapter titles removed but the index still in the back.

### Il2CppDumper
**Meaning:** An open-source tool that reads a Unity IL2CPP game's global-metadata.dat and native library to recover class, method and field names with their addresses, producing scripts and stub assemblies for disassemblers.
**Usage:** "Run Il2CppDumper on the APK, then load the script in Ghidra so every method gets its C# name back."
**Related:** IL2CPP, Unity game reversing, symbol recovery, metadata
**Plain:** A tool that recovers the original names of code in games made with Unity after they were converted into machine code.
**Simple:** Like matching numbered lockers back to their owners using the gym's member list.

### Java bytecode decompilation (JD-GUI, CFR, Fernflower)
**Meaning:** Reconstructing Java source code from compiled .class and .jar files. Because JVM bytecode keeps class, method and type information, decompilers such as CFR, Fernflower and Procyon usually produce readable code unless it was obfuscated.
**Usage:** "Throw the JAR into a decompiler; unless it's been through ProGuard you'll get near-original source."
**Related:** Decompilation, bytecode, JVM (Java Virtual Machine), ProGuard
**Plain:** Turning a compiled Java program back into readable source code. Java keeps lots of detail when compiled, so the result is often close to the original.
**Simple:** Like rebuilding a cake recipe from a cake that still has its ingredient labels attached.

### Android native library reversing (JNI_OnLoad)
**Meaning:** Analysing an Android app's .so libraries by finding exported Java_ functions or the JNI_OnLoad routine that calls RegisterNatives, which maps Java native methods to their C or C++ implementations.
**Usage:** "The method isn't exported by name; check JNI_OnLoad for the RegisterNatives table."
**Related:** JNI (Java Native Interface), ELF (Executable and Linkable Format), Frida, APK
**Plain:** Studying the fast, compiled parts of an Android app by finding the spot where it links its Java code to its machine code.
**Simple:** Like finding the switchboard that connects each phone extension to the right desk.

### objc_msgSend (Objective-C message dispatch)
**Meaning:** The Objective-C runtime function through which method calls are made: it takes the receiver and a selector and looks up the implementation at runtime. In disassembly, calls through it are resolved by recovering the selector string.
**Usage:** "Everything goes through objc_msgSend, so follow the selector in x1 to see which method is called."
**Related:** Objective-C (Obj-C), selector, dynamic dispatch, class-dump
**Plain:** In Apple's older programming language, every method call goes through one central function that looks up which code to run by name.
**Simple:** Like a hotel operator who connects your call after you say the guest's name rather than dialling the room.

### PyInstaller extraction (.pyc decompilation)
**Meaning:** Unpacking a Python application frozen with PyInstaller by extracting its embedded archive, for example with pyinstxtractor, then decompiling the recovered .pyc bytecode back to Python source with tools such as pycdc or uncompyle6.
**Usage:** "It's a PyInstaller exe; extract it and decompile main.pyc to read the stealer's config."
**Related:** Decompilation, bytecode, Python, packer
**Plain:** Some Python programs are bundled into a single runnable file. Extraction pulls the bundled pieces out so they can be turned back into readable code.
**Simple:** Like opening a ship-in-a-bottle kit to get the original parts and plans back out.

### rebasing (program rebase, image rebase)
**Meaning:** Changing the base address a disassembler or debugger assumes for a loaded image so its addresses match where the code actually ran, for example to line up with an ASLR runtime address or a discovered firmware base.
**Usage:** "Rebase the IDB to 0x7ff6a0000000 so the crash addresses from the dump match the listing."
**Related:** ASLR (address space layout randomization), firmware base address discovery (load address recovery), relocation, image base
**Plain:** Shifting all the addresses in an analysis tool so they match where the program really sat in memory when it ran.
**Simple:** Like renumbering a street map's house numbers after learning the street actually starts two blocks later.

### STL container recognition (C++ standard library layouts)
**Meaning:** Identifying C++ standard library types such as std::string, std::vector and std::map in decompiled code from their in-memory layouts, like begin, end and capacity pointers or small-string buffers, and applying matching struct types.
**Usage:** "Those three pointers at +0x18 are a std::vector; type them and the loop reads as a range-for."
**Related:** structure recovery, decompilation, template instantiation, type recovery
**Plain:** Spotting the common building blocks of C++ programs, like lists and text strings, in compiled code by recognising their typical shape in memory.
**Simple:** Like recognising a filing cabinet in a blurry photo from its drawers and handles.

### syscall number (system call number)
**Meaning:** The index that selects which kernel service a system call invokes, passed in a register such as eax or x8. Numbers differ between architectures and, on Windows, between OS builds, which is why direct-syscall code must resolve them.
**Usage:** "The syscall number for NtCreateFile changed in this build, so the hardcoded stub hits the wrong service."
**Related:** system call (syscall), direct syscall, syscall table, ABI (application binary interface)
**Plain:** The number a program gives the operating system to say which basic service it wants, like opening a file. These numbers can change between system versions.
**Simple:** Like a ticket number at a deli counter that tells staff which dish you ordered.

### Unity game reversing (Mono and IL2CPP)
**Meaning:** Reverse engineering games built with Unity by decompiling Assembly-CSharp.dll for Mono builds with .NET decompilers, or by recovering metadata with tools like Il2CppDumper for IL2CPP builds, then hooking or modding methods.
**Usage:** "It's a Mono build, so open Assembly-CSharp in dnSpy; no need for Il2CppDumper."
**Related:** Il2CppDumper, IL2CPP, .NET decompilation (IL decompilation), game hacking
**Plain:** Taking apart games made with the popular Unity engine to read or change their logic, using different tools depending on how the game was built.
**Simple:** Like servicing a car: the tools you need depend on whether it has a petrol or electric engine.

### WebAssembly reversing (wasm2wat, wasm decompilation)
**Meaning:** Analysing WebAssembly modules by converting the binary to the text format with wasm2wat, decompiling with tools like wasm-decompile or Ghidra plugins, and tracing imports and exports to the surrounding JavaScript.
**Usage:** "wasm2wat the module and check what it imports from JS; the license check calls back through env.verify."
**Related:** WebAssembly (Wasm), decompilation, disassembly, JavaScript deobfuscation
**Plain:** Studying code that runs inside web browsers in a compact compiled form, by turning it back into a readable text version.
**Simple:** Like translating a recipe written in compact shorthand back into full sentences.

### Binary Ninja IL (LLIL, MLIL, HLIL)
**Meaning:** Binary Ninja's stack of intermediate languages: Low Level IL close to instructions, Medium Level IL with variables and types, and High Level IL resembling decompiled code, each available in SSA form for scripted analysis.
**Usage:** "Write the plugin against MLIL in SSA form so you don't care about which registers the compiler chose."
**Related:** Binary Ninja, intermediate representation (IR), SSA (static single assignment), lifting
**Plain:** The readable in-between versions of a program that the Binary Ninja tool creates, from close-to-machine detail up to something like source code.
**Simple:** Like a story summarised at three levels: every word, each paragraph's point, then the plot.

### BSim (Ghidra function similarity)
**Meaning:** A Ghidra feature that builds feature vectors from decompiled functions and stores them in a database, so similar functions can be found across many binaries, versions and even architectures.
**Usage:** "Query BSim with the unknown function; it matched zlib's inflate in three other firmware images."
**Related:** Ghidra, binary diffing (binary comparison), function signature recovery (signature reconstruction), FLIRT signature
**Plain:** A feature of the free Ghidra tool that finds pieces of code that look alike across many programs, even if they were built differently.
**Simple:** Like a music app recognising a song even when it's played on a different instrument.

### class-dump
**Meaning:** A command-line tool that reads Objective-C runtime metadata in a Mach-O binary and prints the class, protocol, method and property declarations as header files.
**Usage:** "class-dump the app and grep the headers for anything with 'jailbreak' in the selector name."
**Related:** Objective-C (Obj-C), Mach-O, objc_msgSend (Objective-C message dispatch), iOS app decryption (FairPlay decryption, decrypting IPAs)
**Plain:** A tool that lists all the named building blocks and their actions inside an Apple app, just by reading the compiled file.
**Simple:** Like reading a company's staff directory to learn every department and job title.

### COM reversing (CLSID and interface recovery)
**Meaning:** Identifying COM objects in Windows binaries by their CLSIDs and interface IIDs, then resolving calls made through interface vtables to named methods using type libraries, registry entries and known interface definitions.
**Usage:** "That call through [rax+0xA0] is IWbemServices::ExecQuery once you apply the interface type."
**Related:** COM (Component Object Model), GUID (globally unique identifier), vtable (virtual function table), type library
**Plain:** Working out which shared Windows components a program uses, by matching their long ID numbers and their lists of actions to known names.
**Simple:** Like identifying parcels by tracking numbers, then looking up what's inside each one.

### Delphi binary reversing (IDR, DeDe)
**Meaning:** Analysing programs built with Delphi or C++Builder by recovering class names, method tables, published event handlers and form resources from Delphi RTTI, using tools such as Interactive Delphi Reconstructor.
**Usage:** "Load it in IDR first; the button's OnClick handler name points straight at the licence check."
**Related:** RTTI (run-time type information), symbol recovery, resource section, decompilation
**Plain:** Studying programs made with the Delphi language by reading the extra built-in information it leaves about windows, buttons and the code behind them.
**Simple:** Like finding a stage play's prop list, which tells you which actor handles which prop and when.

### Diaphora
**Meaning:** An open-source binary diffing plugin, originally for IDA Pro, that matches functions between two databases using many heuristics, including pseudocode, graph and constant comparisons, and highlights changed functions for patch analysis.
**Usage:** "Diaphora flagged a partial match in the parser; the new version adds a size check."
**Related:** BinDiff, binary diffing (binary comparison), patch diffing, IDA Pro
**Plain:** A free tool that compares two versions of a program and points out which parts changed, to understand what a security update fixed.
**Simple:** Like comparing two editions of a book to highlight every changed sentence.

### Hex-Rays microcode
**Meaning:** The intermediate representation used internally by the IDA Pro Hex-Rays decompiler, which plugins can inspect and transform at several maturity levels, for example to remove obfuscation before pseudocode is generated.
**Usage:** "Write a microcode optimizer to fold the opaque predicates before Hex-Rays builds the pseudocode."
**Related:** IDA Pro, intermediate representation (IR), decompilation, deobfuscation
**Plain:** The internal working version of a program that a popular decompiler builds on its way to readable code, which add-ons can clean up.
**Simple:** Like a rough draft an editor can tidy before the final book is printed.

### Lua bytecode decompilation (luac, LuaJIT)
**Meaning:** Recovering Lua source from compiled bytecode chunks produced by luac or LuaJIT, used for scripting in games and embedded apps, with decompilers such as unluac or luajit-decompiler, often after reversing custom opcodes or encryption.
**Usage:** "The game ships luac files with shuffled opcodes, so remap them before running unluac."
**Related:** Lua, bytecode, decompilation, game hacking
**Plain:** Turning compiled scripts written in the Lua language, often used in games, back into readable code.
**Simple:** Like rewriting a knitting pattern by studying a finished scarf stitch by stitch.

### Lumina (IDA Lumina server)
**Meaning:** A Hex-Rays service for IDA Pro that stores function metadata, such as names, prototypes and comments, keyed by function hashes, so analysts can pull known names for matching functions or push their own.
**Usage:** "Pull from Lumina first; half the statically linked OpenSSL gets named automatically."
**Related:** IDA Pro, FLIRT signature, BSim (Ghidra function similarity), symbol recovery
**Plain:** An online service for the IDA tool that shares names for well-known pieces of code, so each analyst doesn't have to rename them by hand.
**Simple:** Like a shared contacts list that fills in names for numbers your friends already saved.

### Miasm
**Meaning:** An open-source Python reverse engineering framework that lifts machine code to its own intermediate representation and provides emulation, symbolic execution, data-flow analysis and simplification, often used for deobfuscation.
**Usage:** "I used Miasm's symbolic engine to simplify the handler's mixed boolean-arithmetic expression."
**Related:** symbolic execution, intermediate representation (IR), angr, Triton (dynamic binary analysis library)
**Plain:** A free Python toolkit for taking apart compiled programs, simulating them and simplifying deliberately confusing code.
**Simple:** Like a puzzle solver that rewrites a tangled riddle into a simple sentence.

### multiple and virtual inheritance layout (C++ object layout)
**Meaning:** How C++ compilers lay out objects that inherit from several bases: each polymorphic base subobject has its own vtable pointer, this-pointer adjustor thunks fix up calls, and virtual bases are reached through offsets in a vbtable or vtable.
**Usage:** "That second vtable pointer at +0x10 means multiple inheritance, so the thunk subtracts 16 before jumping."
**Related:** vtable (virtual function table), inheritance (class inheritance), thunk, vtable recovery (virtual table reconstruction)
**Plain:** How C++ programs arrange an object in memory when it inherits features from more than one parent, which adds extra lookup tables and small fix-up steps.
**Simple:** Like a child with two family address books, each opened at a different page.

### ReClass (ReClass.NET)
**Meaning:** A tool for interactively reconstructing data structures in a running process's memory: you point it at an address, view memory as typed fields, and refine classes and pointers as you learn them, then export them as C++ structs.
**Usage:** "Map the entity list in ReClass, then export the struct for the overlay."
**Related:** structure recovery, game hacking, Cheat Engine, memory layout
**Plain:** A tool that shows a program's live memory as a grid you can label piece by piece, to work out how its data is organised.
**Simple:** Like labelling the boxes in a stranger's attic one by one until you know what's where.

### ropper
**Meaning:** A command-line tool that searches binaries in formats like ELF, PE and Mach-O across x86, ARM, MIPS and PowerPC for return-oriented programming gadgets, with filtering and basic chain generation.
**Usage:** "ropper found a pop rdi; ret in libc, so the chain is three gadgets."
**Related:** ROP gadget, ROP (return-oriented programming), ROPgadget / gadget hunting, gadget chain
**Plain:** A tool that hunts through a program for tiny reusable pieces of code that security researchers chain together to test exploits.
**Simple:** Like searching old magazines for exact words to cut out and build a ransom-note sentence.

### Rust binary reversing
**Meaning:** Analysing compiled Rust programs, which involves demangling Rust symbols, coping with heavy monomorphization and inlining, recognising fat pointers for slices and trait objects, and filtering out panic and bounds-check paths.
**Usage:** "Strings aren't null-terminated in Rust, so look for pointer plus length pairs around that panic call."
**Related:** Rust, demangling, monomorphization, Go binary reversing (gopclntab recovery)
**Plain:** Taking apart programs written in the Rust language, whose compiled form has its own quirks, like many near-copies of the same code and extra safety checks.
**Simple:** Like reading a textbook where each chapter is printed five times with small changes.

### SEH chain (exception registration chain)
**Meaning:** On 32-bit Windows, a linked list of exception registration records stored on the stack, each holding a next pointer and a handler address, starting at FS:[0]. Overwriting it was a classic exploit technique, countered by SafeSEH and SEHOP.
**Usage:** "The overflow reaches the SEH chain, so overwrite the handler and trigger an access violation."
**Related:** structured exception handling (SEH), stack buffer overflow, SafeSEH, unwind info table (Win64 SEH)
**Plain:** On older 32-bit Windows programs, a chain of notes on the program's working memory pointing to code that handles errors.
**Simple:** Like a list of emergency contacts pinned to the wall; swap a number and the wrong person gets called.

### Sleigh (Ghidra processor specification language)
**Meaning:** Ghidra's language for describing an instruction set: how bytes decode to instructions and what each instruction does in P-code. Writing a Sleigh spec adds disassembly and decompilation support for a new or custom processor.
**Usage:** "There's no Ghidra support for that DSP, so we wrote a Sleigh spec for its 40 opcodes."
**Related:** Ghidra, P-code, instruction set architecture (ISA), disassembler
**Plain:** A way of describing a processor's commands to the free Ghidra tool, so it can read and explain programs for that processor.
**Simple:** Like writing a phrasebook so a translator can handle a new language.

### Swift binary reversing
**Meaning:** Analysing compiled Swift code by demangling Swift symbols, using type metadata and protocol conformance records to recover types, and accounting for Swift's calling convention, such as self and error passed in dedicated registers.
**Usage:** "swift-demangle the symbol first; it's a closure inside the login view model's validate method."
**Related:** Swift, demangling, Mach-O, objc_msgSend (Objective-C message dispatch)
**Plain:** Taking apart apps written in Apple's Swift language, which stores names and types in a compressed, coded way that must be decoded first.
**Simple:** Like reading a package's shipping label written in abbreviations you first have to expand.

### stack strings (inline-built strings)
**Meaning:** Text that a program puts together on the stack piece by piece with move instructions instead of storing it whole. It can come from the compiler or be used to hide text, and the normal strings tool misses it.
**Usage:** "No URLs in the data section, they are built as stack strings, so run FLOSS."
**Related:** strings, string encryption, FLOSS, stack variable
**Plain:** Words are assembled letter by letter only while the program runs, so a simple search does not find them.
**Simple:** A ransom note glued together from single letters at the last minute.

### division by magic number (reciprocal multiplication)
**Meaning:** A compiler trick that replaces division by a constant with a multiplication by a precomputed number and a shift. In disassembly it looks like odd constants, and decompilers usually turn it back into a division.
**Usage:** "That 0xCCCCCCCD with a shift is just a division by 10, not a hash."
**Related:** constant folding, optimization level detection, crypto identification, LEA
**Plain:** Computers divide slowly, so compilers multiply by a special number instead. In machine code this looks mysterious.
**Simple:** Taking 20 percent off by multiplying by 0.8 instead of working out the discount.

### finding main (CRT startup code)
**Meaning:** Locating the program's own main function behind the start-up code that the compiler's runtime runs at the entry point. Clues are the call that receives argc, argv and the environment and the exit call after it. On Linux, main is an argument to __libc_start_main.
**Usage:** "Don't reverse the CRT startup code, follow the first argument of __libc_start_main."
**Related:** entry point, startup code, OEP, library identification
**Plain:** A program first runs some standard set-up code. The interesting part starts later and has to be found.
**Simple:** Skipping the opening credits to get to where the film begins.

### value set analysis (VSA)
**Meaning:** A static analysis that estimates which values and addresses each register and memory location can hold at every point. Decompilers use it to resolve jump tables, stack access and indirect calls. The result is an approximation.
**Usage:** "VSA shows the index is at most seven, so the jump table has eight entries."
**Related:** data flow, jump table, indirect jump
**Plain:** The tool works out which values a variable could possibly have, without running the program.
**Simple:** Knowing a die shows one to six without having to roll it.

### program slicing (backward slice, forward slice)
**Meaning:** Reducing code to only the instructions that affect a chosen value (backward) or are affected by it (forward). It answers questions such as where a length comes from without reading the whole function.
**Usage:** "Take a backward slice from the memcpy size to see whether the packet controls it."
**Related:** def-use chain, data flow, taint analysis, cross-reference
**Plain:** Showing only those parts of a program that have to do with one particular value.
**Simple:** Following one thread through a tapestry and ignoring all the others.

### Function ID (FID, Ghidra function identification)
**Meaning:** Ghidra's database of hashes for known library functions. During analysis, matching functions get their real names, much like IDA's FLIRT signatures. You can build your own databases from libraries you compile.
**Usage:** "Build a Function ID database from that SDK so its library code gets named automatically."
**Related:** FLIRT signature, BSim, library identification, Ghidra
**Plain:** Ghidra recognises common ready-made functions by their fingerprint and labels them for you.
**Simple:** An app that names a song from a few seconds of music.

### type libraries for reversing (TIL files, GDT archives)
**Meaning:** Collections of structures, enums and function prototypes that a disassembler applies to a binary. IDA uses TIL files and Ghidra uses data type archives with the ending .gdt. The right one gives system calls correct parameter names and types.
**Usage:** "Load the driver kit type library, then the IRP fields show up by name."
**Related:** local types, header file, type propagation, structure recovery
**Plain:** Ready-made descriptions of data formats that make analysed code much easier to read.
**Simple:** A phrasebook for one country: with it, the signs suddenly make sense.

### XOR encryption (single-byte XOR, repeating-key XOR)
**Meaning:** A very simple scheme that combines data with a short key using XOR, common in malware, games and firmware. It is weak: zero bytes reveal the key, and one known piece of text is often enough to recover it.
**Usage:** "The config is full of 0x5A bytes, so it's probably XOR with that value over zeros."
**Related:** crypto identification, string decryption, entropy, keystream reuse
**Plain:** A very weak way of scrambling data with a short secret. Applying it twice gives back the original.
**Simple:** A light switch: flip it once and it is off, flip it again and it is back.

### RC4 key scheduling (KSA recognition)
**Meaning:** The set-up loop of the RC4 cipher, easy to spot in disassembly: an array is filled with 0 to 255 and then shuffled with the key. RC4 has no fixed constant tables, so analysts find it by these loops instead of by signatures.
**Usage:** "Two loops up to 256 and a swap, that's the RC4 key schedule."
**Related:** FindCrypt, crypto identification, substitution box, keystream reuse
**Plain:** A typical pattern of steps that gives away one particular old encryption method.
**Simple:** Recognising a card trick by the way the deck is shuffled.

### substitution box (S-box recognition)
**Meaning:** A fixed lookup table used by ciphers such as AES. Its known values, 63 7C 77 7B at the start for AES, make the algorithm easy to find in a binary, unless the code computes the table at run time or uses CPU instructions.
**Usage:** "Search for the AES S-box bytes, their cross-reference leads straight to the encrypt function."
**Related:** FindCrypt, crypto identification, white-box cryptography, RC4 key scheduling
**Plain:** A fixed table inside an encryption method. Finding it in a program reveals which method is used.
**Simple:** Spotting a restaurant chain by the pattern on its napkins.

### white-box cryptography
**Meaning:** Implementing a cipher so that the key is never visible in memory, usually by merging it into large lookup tables. DRM and payment apps use it. It raises the effort, but many published schemes have been broken by analysis or fault and power-style attacks.
**Usage:** "There is no key in memory, this is a white-box AES with half a megabyte of tables."
**Related:** substitution box, obfuscation, power analysis, VMProtect / Themida virtualization
**Plain:** A secret key is mixed into the program so thoroughly that you cannot simply read it out.
**Simple:** Baking the secret ingredient into the cake instead of keeping the jar on the shelf.

### PEB walking (module list traversal, PEB_LDR_DATA)
**Meaning:** Finding loaded DLLs by reading the module lists in the process environment block instead of calling an API. Shellcode and packers do it to locate functions without imports. In x64 code the sign is a read from gs:[60h].
**Usage:** "It reads gs:[60h] and loops over a list, so that's PEB walking before the API hashing."
**Related:** PEB, API hashing, segment registers in x64, dynamic API resolution
**Plain:** A program looks up its loaded libraries in an internal list rather than asking Windows for them.
**Simple:** Reading the guest list over the receptionist's shoulder instead of asking.

### JavaScript deobfuscation (webcrack, unminify)
**Meaning:** Making minified or obfuscated JavaScript readable: unpacking bundles, restoring string arrays, simplifying expressions and renaming variables, mostly by transforming the syntax tree. Original names return only if a source map exists.
**Usage:** "Check for a source map first, otherwise run the bundle through a deobfuscator."
**Related:** deobfuscation, source map, Electron app reversing, string decryption
**Plain:** Turning deliberately unreadable website code back into something people can follow.
**Simple:** Untangling headphone cables: nothing new is added, you can just see where each goes.

### Flutter app reversing (Dart AOT, blutter)
**Meaning:** Analysing Flutter apps, whose Dart code is compiled ahead of time into a native library, libapp.so on Android. Normal Java tools show almost nothing, so specialised tools such as blutter recover names and object pools for a matching Dart version.
**Usage:** "The Java part is empty because it's Flutter, look at libapp.so with blutter."
**Related:** Android native library reversing, jadx, Frida, decompilation
**Plain:** Apps built with Flutter hide their logic in a different file than usual, so special tools are needed.
**Simple:** A house where the front door is painted on and the real one is round the back.

### React Native app reversing (Hermes bytecode, JS bundle)
**Meaning:** Analysing React Native apps by extracting their JavaScript bundle. Older apps contain minified text, and newer ones usually Hermes bytecode, which needs a disassembler or decompiler made for its version.
**Usage:** "The bundle starts with the Hermes magic, so a JavaScript beautifier won't help."
**Related:** Hermes, JavaScript deobfuscation, jadx, apktool
**Plain:** Taking apart apps written in JavaScript, whose code is often stored in a compact special form.
**Simple:** Opening a letter and finding it written in shorthand.

### installer unpacking (Inno Setup, NSIS, MSI extraction)
**Meaning:** Taking the files and scripts out of a setup program without running it, with tools such as innoextract, 7-Zip or lessmsi. The install script can also show registry changes and hidden steps.
**Usage:** "Don't run the setup, unpack it and look at the script first."
**Related:** unpacking, overlay, triage, PyInstaller extraction
**Plain:** Getting the contents out of an installation program without installing anything.
**Simple:** Looking into a parcel through a side flap instead of unpacking it on your table.

### reading disassembly
**Meaning:** Following machine instructions to understand what a function does: tracking registers and memory, recognizing calling conventions and compiler patterns, and summarizing blocks in plain words. It is the skill to fall back on when a decompiler misleads.
**Usage:** "The decompiler is confused here, read the disassembly and follow that register."
**Related:** static analysis, decompiler artifact, renaming and commenting workflow (marking up)
**Plain:** Reading the very low-level instructions of a program and working out what they achieve.
**Simple:** Following tiny dance steps written one by one until you realize, "oh, this is a waltz".

### function
**Meaning:** The basic unit a reverser works with: code with an entry point, arguments and a return, called from other places. Finding its boundaries, signature and callers, then giving it a meaningful name, is how a binary gradually becomes understandable.
**Usage:** "That function has forty callers and takes a pointer and a length, probably a logger or a copy."
**Related:** reading disassembly, reachability analysis, inlined function
**Plain:** A self-contained task inside a program that can be used from many places.
**Simple:** An unlabeled machine in a factory: watch what goes in, what comes out and who uses it, then give it a name.

### if-else in assembly
**Meaning:** A compare or test instruction followed by a conditional jump that skips one block, often with an unconditional jump around the other. The jump condition is frequently the inverse of the source code's, which matters when reading or patching it.
**Usage:** "The jnz skips the error path, so the fall-through is the failure case."
**Related:** loop in assembly, reading disassembly, binary diff patch
**Plain:** At the lowest level, a decision is a check followed by "jump over this part if not".
**Simple:** "If it isn't raining, skip to step 5." Step 4, taking an umbrella, only happens when you don't skip.

### loop in assembly
**Meaning:** A block that ends in a jump back to an earlier address, with a condition to leave. Spotting the back edge, the counter and what advances each round tells you what is processed, such as a string, an array or a decryption buffer.
**Usage:** "There's a backward jump and an index up to 16, it's processing one block."
**Related:** if-else in assembly, loop unrolling, array access pattern (base plus index times scale)
**Plain:** Repetition at the machine level: a jump that goes back to do the same steps again.
**Simple:** A board game square that says "go back four spaces" until you have collected three tokens.

### array access pattern (base plus index times scale)
**Meaning:** An address formed from a start pointer, an index multiplied by an element size and sometimes a fixed offset. The multiplier hints at the element size, and the extra offset at a field inside each element. Compilers may use shifts or added pointers instead.
**Usage:** "Index times 8 plus 4, so it's an array of 8-byte records and we read the second field."
**Related:** loop in assembly, data structure recognition (linked list, tree), variable type setting (set type)
**Plain:** The typical calculation a program uses to find the nth item in a list.
**Simple:** On a street where each plot is 8 meters wide, walk past 5 plots and you are 40 meters from the start.

### function pointer
**Meaning:** A stored code address that a program calls indirectly. Static analysis often can't tell where such a call goes, so reversers trace where the value is written, inspect tables of addresses or log the target in a debugger.
**Usage:** "The call goes through a function pointer, break on it and see where it lands."
**Related:** virtual call (indirect call through vtable), callback registration, backward tracing (trace to source)
**Plain:** A note that holds where some code is, so the program decides while running which task to start.
**Simple:** "Call the number on the whiteboard": you can't know who answers until you see what's written there.

### virtual call (indirect call through vtable)
**Meaning:** A C++ call that loads the object's table pointer, picks an entry at a fixed offset and calls it. Reversing it means finding the object's class, locating that table and reading the slot, which also reveals the class hierarchy.
**Usage:** "It's a call to slot 3 of the vtable, find the constructor to see which table that is."
**Related:** function pointer, this pointer, constructor identification
**Plain:** A call where the exact code run depends on what kind of object is being used.
**Simple:** "Make your sound" leads to a bark or a meow, depending on the animal's own instruction card.

### this pointer
**Meaning:** The hidden argument giving a C++ member function the object it works on, passed in a particular register or position depending on the platform's calling convention. Spotting it, and the offsets read from it, shows that functions belong to the same class.
**Usage:** "Those functions all take this in rcx and read offset 0x18, same class."
**Related:** class reconstruction, virtual call (indirect call through vtable), variable type setting (set type)
**Plain:** A silent extra input that tells a function which particular object it is dealing with.
**Simple:** A nurse's task "take the temperature" comes with an unspoken "of this patient", and you need to know which bed.

### class reconstruction
**Meaning:** Rebuilding a C++ class from compiled code by grouping the methods that share an object pointer, mapping field offsets and types, and connecting virtual tables and constructors. Runtime type information, if present, adds names and inheritance.
**Usage:** "Make a struct for the player class and the decompiler output suddenly reads well."
**Related:** this pointer, constructor identification, variable type setting (set type)
**Plain:** Working backwards to figure out what kinds of objects a program was built from and what each holds.
**Simple:** From loose furniture parts and matching screw holes, you work out which pieces belong to the same cabinet.

### constructor identification
**Meaning:** Finding the functions that initialize new objects, typically recognizable because they run after memory allocation, store a virtual table pointer and set fields. They reveal object size, layout and base classes, since base constructors are called first.
**Usage:** "Look who writes that vtable address, that's your constructor."
**Related:** class reconstruction, virtual call (indirect call through vtable), process heap (HeapAlloc, glibc heap)
**Plain:** Locating the code that sets up a new object, which tells you a lot about what the object is.
**Simple:** Watching a new employee's first day shows which badge, desk and tools that job comes with.

### string table
**Meaning:** A section of a binary or resource file where names and texts are stored together, such as ELF symbol name tables or Windows string resources. Code refers to entries by offset or ID, so reversers resolve those numbers to see which text is meant.
**Usage:** "It loads resource ID 104, check the string table to see which message that is."
**Related:** debug strings (log messages), Unicode strings (UTF-16 strings), import analysis
**Plain:** A list inside a program file where its readable words are kept.
**Simple:** A numbered list of phrases at the back of a booklet: the pages only say "phrase 104".

### Unicode strings (UTF-16 strings)
**Meaning:** Text stored with 16-bit units, common in Windows and .NET programs. For English text every second byte is zero, so a search for plain ASCII misses it. Disassemblers and string tools need the wide string option.
**Usage:** "Strings found nothing because they're UTF-16, run it with the little-endian option."
**Related:** A and W functions (ANSI versus wide), debug strings (log messages), FLOSS
**Plain:** Text saved with two bytes per common letter, which simple text searches can overlook. Unicode is the standard for writing all languages.
**Simple:** Writing with a blank between every letter: someone searching for the word without gaps doesn't find it.

### FLOSS
**Meaning:** An open source tool that extracts strings ordinary tools miss, including stack strings and strings decoded by small routines, by analyzing and emulating the code. It is a quick step in triaging Windows malware.
**Usage:** "Plain strings shows junk, FLOSS recovered the server names."
**Related:** triage, debug strings (log messages), emulating a single function
**Plain:** A tool that digs out hidden text from a program, including text it only puts together while running.
**Simple:** Instead of reading only the signs on the wall, it also assembles the words hidden as scattered letters.

### debug strings (log messages)
**Meaning:** Messages left in a binary for logging, assertions and errors, often naming functions, source files or variables. Following references to them is one of the fastest ways to label unknown code.
**Usage:** "This log line literally says failed to parse header, so name the function accordingly."
**Related:** string table, renaming and commenting workflow (marking up), error code as clue
**Plain:** Notes the programmers left for themselves that are still inside the finished program.
**Simple:** Labels left on the wires behind a panel: "to kitchen light" saves you a lot of testing.

### import analysis
**Meaning:** Reading which external functions a program uses to guess what it can do: file, network, crypto, process or registry calls. Following the references leads to the relevant code. Very few imports can itself be a sign of packing or runtime lookup.
**Usage:** "It imports socket functions and crypto, start at their callers."
**Related:** Win32 API, LoadLibrary and GetProcAddress, capa
**Plain:** Looking at the list of outside services a program asks for, to guess its purpose.
**Simple:** A shopping list with flour, eggs and candles suggests a birthday cake before you see the kitchen.

### constant lookup (magic constants)
**Meaning:** Searching unusual numbers or byte tables from a binary to identify the algorithm, library or file format behind them, such as hash initial values, cipher tables or file signatures. Disassembler plugins automate this for common cryptography.
**Usage:** "Search 0x67452301, those are the classic hash initialization values."
**Related:** hash algorithm identification, AES, compression identification
**Plain:** Recognizing a well-known method by the odd special numbers it always uses.
**Simple:** Seeing 3.14159 in someone's notes tells you they are working with circles.

### hash algorithm identification
**Meaning:** Recognizing which hash a piece of code computes from its starting values, round constants, block size and output length, as with MD5, the SHA family or CRCs. Confirm by hashing known input with a library and comparing the results.
**Usage:** "Feed it hello and compare with SHA-1, if it matches we're done."
**Related:** constant lookup (magic constants), CRC parameters (reveng), algorithm reimplementation
**Plain:** Working out which standard fingerprint method a program uses. MD5 and SHA are names of such methods.
**Simple:** Recognizing a brand of blender from its parts, then checking by making the same smoothie.

### custom encryption
**Meaning:** A homemade scrambling scheme, usually visible as loops of XOR, shifts, additions and table lookups over a buffer without known constants. Reversers rewrite it to decrypt data. Such schemes are often weak, which is why standard algorithms should be used instead.
**Usage:** "It's a rolling XOR with an added counter, easy to port to a script."
**Related:** encryption versus encoding, algorithm reimplementation, XOR checksum
**Plain:** A secret code the programmer invented, which careful study can usually undo.
**Simple:** A child's secret alphabet: it looks mysterious until someone watches how it's written.

### Base64 identification
**Meaning:** Recognizing Base64 by its 64-character alphabet in the binary, by text made of letters, digits, plus and slash with optional equals padding, or by code handling groups of three bytes. Some programs reorder the alphabet, which makes normal decoders output nonsense.
**Usage:** "Decoding gives garbage, check whether they use a shuffled alphabet."
**Related:** encryption versus encoding, constant lookup (magic constants), PowerShell deobfuscation
**Plain:** Spotting a common way of writing any data as ordinary letters and digits.
**Simple:** A long word-like jumble ending in one or two equals signs is a familiar costume, and easy to take off.

### compression identification
**Meaning:** Recognizing compressed data and the method used, from header bytes, such as those of zlib or gzip, from high randomness, or from the shape of the decompression code. Methods like raw LZ4 may have no header, so the code is the evidence.
**Usage:** "Those bytes start with 78 9C, just run it through zlib."
**Related:** constant lookup (magic constants), encryption versus encoding, archive format of a game (PAK, WAD)
**Plain:** Working out whether data has been squeezed smaller, and with which method, so it can be unpacked.
**Simple:** A vacuum-packed bag looks like a solid brick until you recognize the valve and let the air back in.

### statically linked library code
**Meaning:** Library functions copied into the executable at build time. A small program can then contain thousands of nameless functions that hide its own code. Signatures and function matching identify the library parts so you can skip them.
**Usage:** "Apply signatures first, this binary is mostly a static crypto library."
**Related:** signature generation (making FLIRT signatures), libc, runtime library (CRT functions)
**Plain:** Ready-made code packed directly into a program, mixed in with the part that is actually new.
**Simple:** A letter with an entire phone book stapled into it: first mark the phone book pages, then read the letter.

### runtime library (CRT functions)
**Meaning:** Code the compiler toolchain adds to a program: startup before main, memory and string routines, and exception support. Recognizing these C runtime functions lets a reverser skip them and jump to the programmer's own code.
**Usage:** "That's just CRT startup, follow the call that passes argc and argv."
**Related:** statically linked library code, libc, top-down and bottom-up analysis
**Plain:** Standard helper code that comes with a program automatically. CRT means C runtime.
**Simple:** The opening credits of a film: recognize them and fast forward to where the story begins.

### inlined function
**Meaning:** A function whose body the compiler copied into its caller instead of calling it. No call or separate function remains, so the same logic appears repeated in many places. Recognizing the pattern and naming it once helps read all copies.
**Usage:** "That block shows up everywhere, it's probably an inlined string length check."
**Related:** compiler optimization effects, link-time optimization effects, function
**Plain:** A small task that was written once but got pasted into every place that used it.
**Simple:** Instead of "see recipe on page 3", the sauce instructions are reprinted inside every dish that needs it.

### loop unrolling
**Meaning:** An optimization that repeats the loop body several times per round, with a separate tail for leftovers, to reduce jumps. In disassembly it looks like long repetitive code and large strides, so don't mistake each copy for distinct logic.
**Usage:** "These eight identical blocks are one unrolled loop, read one of them."
**Related:** loop in assembly, compiler optimization effects, inlined function
**Plain:** The compiler writes a repeated step out several times in a row to save time.
**Simple:** Rather than "clap once, check the count" eight times, the note just says "clap clap clap clap" and checks less often.

### compiler optimization effects
**Meaning:** The changes a compiler makes that separate machine code from source: inlining, reordered and removed code, variables living only in registers and math replaced by shortcuts. Knowing the patterns, such as multiplication instead of division, prevents wrong conclusions.
**Usage:** "That odd multiply and shift is just a division by ten."
**Related:** debug versus release build, inlined function, ground truth
**Plain:** The compiler rewrites code to be faster, so the result looks quite different from what the programmer wrote.
**Simple:** A courier reorders your errand list to save steps. Everything gets done, but the original list is hard to guess.

### debug versus release build
**Meaning:** Debug builds are compiled with little optimization, often with symbols and checks, so functions map closely to source. Release builds are optimized and usually stripped. Finding a leaked or older debug build of a program can make analysis far easier.
**Usage:** "The old beta is a debug build with symbols, use it to name things in the release."
**Related:** compiler optimization effects, symbol porting (symbol transfer), ground truth
**Plain:** One version of a program is made for fixing problems and is easy to read. The other is made for users and is compact and harder to follow.
**Simple:** A draft with margin notes and headings compared with the same text squeezed onto one page without them.

### link-time optimization effects
**Meaning:** Optimization across source files while linking can inline, merge, clone or specialize functions and change how arguments are passed. Boundaries between libraries and your code blur, so signatures and assumed calling conventions may fail.
**Usage:** "This function ignores the usual argument registers, LTO probably rewrote it."
**Related:** inlined function, identical code folding (ICF), compiler optimization effects
**Plain:** A final optimization pass that mixes and reshapes code from the whole program, making its parts harder to tell apart.
**Simple:** Several chapters by different authors edited into one: repeated parts merge, and you can't see where each ended.

### identical code folding (ICF)
**Meaning:** A linker optimization that keeps one copy of functions whose machine code is identical and points all references to it. In analysis a function may then carry one misleading name while serving unrelated classes, for example every method that just returns zero.
**Usage:** "Don't trust that name, ICF folded a dozen tiny getters into one."
**Related:** link-time optimization effects, virtual call (indirect call through vtable), code similarity
**Plain:** Identical pieces of code are stored once and shared, so one piece may be known by the wrong name.
**Simple:** Twins share one passport photo, so the name under it may belong to the other one.

### outlined code (cold code splitting)
**Meaning:** Rarely executed parts of a function, such as error handling, that the compiler or linker moves to a distant address. Disassemblers may show them as separate functions or odd chunks, so follow the jumps and attach them to the right owner.
**Usage:** "That tiny orphan function is the error path of the parser, split off as cold code."
**Related:** function chunk (noncontiguous function), compiler optimization effects, noreturn function
**Plain:** Seldom used parts of a task are stored somewhere else to keep the busy part compact.
**Simple:** A cookbook moves "what to do if it burns" to an appendix, and you must follow the reference back.

### decompiler artifact
**Meaning:** Something odd in decompiled output that comes from the analysis and not the original program, such as extra variables, strange casts, missing arguments or impossible branches. Checking the disassembly and fixing types or calling conventions usually clears it up.
**Usage:** "That undefined variable is a decompiler artifact, the function prototype is wrong."
**Related:** variable type setting (set type), reading disassembly, compiler optimization effects
**Plain:** Strange-looking results created by the translation tool itself. A decompiler turns machine code back into readable code, imperfectly.
**Simple:** A machine translation that invents an odd word: the mistake is the translator's, not the author's.

### variable type setting (set type)
**Meaning:** Telling a decompiler the real type of a variable, argument or return value, such as a pointer to a particular structure. The output then shows field names instead of offset arithmetic, and the knowledge often spreads to related functions.
**Usage:** "Set that argument to the packet struct and half the casts disappear."
**Related:** class reconstruction, decompiler artifact, renaming and commenting workflow (marking up)
**Plain:** Giving the analysis tool a hint about what kind of thing a value is, so it can show clearer results.
**Simple:** Telling someone "those numbers are a date" turns 20, 3, 5 from noise into meaning.

### auto-analysis (initial analysis)
**Meaning:** The automatic first pass a disassembler runs on a loaded file: finding code and functions, following references, recognizing strings and known library code. Wait for it to finish, and check its results where code is unusual, packed or data is mixed in.
**Usage:** "Let auto-analysis finish before you rename anything."
**Related:** undefined data and make code (define code), signature generation (making FLIRT signatures), static analysis
**Plain:** The first automatic sorting a tool does before a person starts studying a program.
**Simple:** A scanner that pre-sorts a box of mail into piles. Most are right, and a few need a human look.

### undefined data and make code (define code)
**Meaning:** Bytes the disassembler has not interpreted, often reached only through indirect jumps or hidden by tricks. The analyst marks them as code or data at the right address. Starting at the wrong byte produces plausible but wrong instructions.
**Usage:** "The handler table points into undefined bytes, press make code there."
**Related:** auto-analysis (initial analysis), function pointer, function chunk (noncontiguous function)
**Plain:** Parts of a program file the tool couldn't classify, where you tell it "these are instructions".
**Simple:** Marking where a sentence starts in a run of letters: begin one letter late and you get nonsense words.

### function chunk (noncontiguous function)
**Meaning:** A piece of a function located apart from its main body, common after optimization splits rarely used paths. The disassembler has to attach the chunk to its owner, otherwise the graph and decompiled output are incomplete or show stray functions.
**Usage:** "Append that block as a chunk of the parent, then the decompiler stops complaining."
**Related:** outlined code (cold code splitting), undefined data and make code (define code), reachability analysis
**Plain:** One task whose instructions are stored in several separate places.
**Simple:** A magazine article that says "continued on page 48": you need both parts to read it.

### noreturn function
**Meaning:** A function that never returns to its caller, such as one that ends the process or throws. Compilers omit code after such calls. If the analysis doesn't know, it runs on into unrelated bytes, so mark these functions correctly.
**Usage:** "Mark that error handler as noreturn and the caller's graph makes sense."
**Related:** function chunk (noncontiguous function), decompiler artifact, runtime library (CRT functions)
**Plain:** A task that ends the program or jumps away for good, so nothing after it in that spot ever happens.
**Simple:** An emergency exit with no way back: whatever the leaflet prints after it is about something else.

### reachability analysis
**Meaning:** Determining which code can actually execute from a given starting point, or which inputs can lead to a given function. It helps skip dead code and judge whether a suspicious or flawed routine is ever called. Indirect calls leave gaps.
**Usage:** "The weak function is there, but can any network input actually reach it?"
**Related:** interprocedural analysis, attack surface mapping, function pointer
**Plain:** Checking whether there is any route by which the program could get to a particular piece of code.
**Simple:** Tracing a subway map to see whether any line from your station ever arrives at that stop.

### interprocedural analysis
**Meaning:** Following data and control across function boundaries, through arguments, return values and globals, instead of reading one function at a time. It shows where an input ends up or where a value came from, by hand or with tool support.
**Usage:** "The length comes from three calls up, we need to follow it interprocedurally."
**Related:** backward tracing (trace to source), reachability analysis, function pointer
**Plain:** Tracking information as it is passed from one part of a program to another.
**Simple:** Following a parcel through every hand-off, not just watching what one courier does with it.

### data structure recognition (linked list, tree)
**Meaning:** Identifying structures such as linked lists, trees, arrays or hash tables in compiled code from how pointers are followed and updated. A loop loading the next pointer from the current item suggests a list, and two child pointers with comparisons suggest a tree.
**Usage:** "It keeps loading offset 8 until it hits null, that's a linked list walk."
**Related:** class reconstruction, variable type setting (set type), loop in assembly
**Plain:** Working out how a program organizes its information by watching how it moves through it.
**Simple:** In a treasure hunt where each clue names the next spot, you soon realize the clues form a chain.

### state machine recognition
**Meaning:** Spotting a loop around a switch on a state variable, where each case does work and sets the next state. It appears in parsers, protocols, malware command handling and obfuscated code. Mapping the transitions explains behavior better than reading top to bottom.
**Usage:** "Draw the states out, it's a parser going header, length, body and back."
**Related:** coroutine and async reversing, custom TCP protocol, if-else in assembly
**Plain:** Recognizing code that moves step by step between a few situations, deciding each time what comes next.
**Simple:** A washing machine: fill, wash, rinse, spin. Know which step leads to which and the whole program is clear.

### callback registration
**Meaning:** A place where a program hands a function's address to a library or system to be called later, for events, threads, timers or notifications. The handler has no direct caller, so reversers find it by inspecting these registration calls.
**Usage:** "Nothing calls that function directly, it's registered as a timer callback."
**Related:** function pointer, event handler discovery, message loop and window procedure
**Plain:** A program leaves a note saying "when this happens, run that code".
**Simple:** Leaving your number at a shop: you never see who dials it until the parcel arrives.

### message loop and window procedure
**Meaning:** The core of a classic Windows GUI program: a loop fetches messages and a window procedure decides what each one does, usually through a large switch. Finding the procedure, via window class registration or dialog creation, leads to the program's actions.
**Usage:** "Find RegisterClass, the window procedure address is in the structure."
**Related:** window message, event handler discovery, callback registration
**Plain:** The part of a Windows program that waits for clicks and key presses and decides how to react. GUI means a graphical interface.
**Simple:** A receptionist who takes each visitor in turn and sends them to the right desk.

### event handler discovery
**Meaning:** Locating the code that runs for a given user action, such as a button click, through resources, framework metadata, message IDs or breakpoints on related calls. It is a direct route to the feature you care about.
**Usage:** "Break on the dialog command message, click Register and see where it goes."
**Related:** message loop and window procedure, callback registration, top-down and bottom-up analysis
**Plain:** Finding the piece of program that wakes up when you press a particular button.
**Simple:** Flipping a light switch to find out which fuse and wire belong to it.

### COM interface pointer
**Meaning:** A pointer to a Windows COM object that is used only through a table of function addresses. Calls show up as offsets into that table, so reversers identify the interface from its GUID and apply the matching type to get method names.
**Usage:** "Apply the interface type and that call at offset 0x18 turns into a named method."
**Related:** GUID lookup, virtual call (indirect call through vtable), variable type setting (set type)
**Plain:** A handle to a Windows building block whose abilities are reached through a numbered list. COM stands for Component Object Model.
**Simple:** A remote with unlabeled buttons: once you know the model, you know what button 3 does.

### GUID lookup
**Meaning:** Taking a 16-byte identifier found in a binary and searching the registry, headers or online references to learn which COM class, interface or device it names. It often turns an opaque call sequence into a recognizable Windows feature.
**Usage:** "Look up that GUID, it's the task scheduler interface, so it's creating a task."
**Related:** COM interface pointer, Windows registry, constant lookup (magic constants)
**Plain:** Looking up a long unique number to find out which Windows component it stands for. GUID means globally unique identifier.
**Simple:** Typing a barcode into a search to learn which product it belongs to.

### Visual Basic 6 reversing
**Meaning:** Analyzing programs built with Visual Basic 6, which rely on its own runtime library and are compiled either to native code or to P-code. Specialized decompilers recover forms and event handlers. It mostly comes up with old business software and some malware.
**Usage:** "It's a P-code VB6 binary, a normal disassembler won't help much there."
**Related:** legacy binary without source, event handler discovery, Common Intermediate Language (IL, MSIL)
**Plain:** Taking apart old Windows programs made with an early, very popular Microsoft programming tool.
**Simple:** An old appliance with its own kind of screws: you need the matching screwdriver.

### .NET metadata tokens
**Meaning:** 32-bit numbers used inside .NET code to refer to types, methods, fields and strings, where the top byte names the table and the rest the entry. Decompilers resolve them, and tools or hooks can use them when names are obfuscated.
**Usage:** "The names are scrambled, so note the method token and set the breakpoint by that."
**Related:** Common Intermediate Language (IL, MSIL), .NET runtime (CLR), version-dependent offset
**Plain:** Reference numbers inside .NET programs that point to the entry describing each part.
**Simple:** "Table 6, row 12" finds one method, even if its name has been scribbled over.

### Common Intermediate Language (IL, MSIL)
**Meaning:** The stack-based bytecode that .NET languages compile into. Together with metadata it decompiles back to readable C# quite faithfully. Reversers read or edit IL directly when the decompiler fails or a precise patch is needed.
**Usage:** "The C# view looks wrong, switch to IL and check what the method really does."
**Related:** .NET runtime (CLR), .NET metadata tokens, Assembly-CSharp.dll
**Plain:** A halfway form of a .NET program, between the programmer's text and the processor's instructions, which is easy to turn back into readable code.
**Simple:** A recipe in neat shorthand: not the original prose, but far easier to reconstruct than a baked cake.

### Android app reversing (APK reversing)
**Meaning:** Analyzing an Android app by unpacking its APK: reading the manifest and resources, decompiling DEX code to Java-like form and examining native libraries in a disassembler. Runtime tools then confirm behavior on a test device or emulator.
**Usage:** "The Java side just calls into a native library, so that's where we need to look."
**Related:** jadx, smali, Android Runtime (ART)
**Plain:** Taking an Android app package apart to understand what it does. APK is the file an app is installed from.
**Simple:** Unpacking a flat-pack box to see the parts list, the instructions and the one sealed motor inside.

### smali
**Meaning:** A human-readable assembly form of Android's DEX bytecode, produced by tools such as apktool. Because it can be reassembled, analysts edit smali to patch an app, for example to add logging, which is more reliable than recompiling decompiled Java.
**Usage:** "Add a log call in the smali, rebuild, sign and watch the output."
**Related:** jadx, apk resigning (zipalign, apksigner), Android Runtime (ART)
**Plain:** A readable, very low-level version of an Android app's code that can be changed and put back.
**Simple:** Editing a piece of music note by note, not by humming it again from memory.

### jadx
**Meaning:** An open source decompiler that turns Android DEX and APK files into readable Java, with a graphical viewer for search, cross references and renaming. Output is not always complete or recompilable, so failed methods need a look at the smali.
**Usage:** "Open the APK in jadx and search for the base URL."
**Related:** smali, Android app reversing (APK reversing), ProGuard and R8 naming
**Plain:** A free tool that shows the code of an Android app in a form people can read.
**Simple:** A translator that turns the app back into something close to what the programmer typed, with a few garbled sentences.

### ProGuard and R8 naming
**Meaning:** The shrinking tools of Android builds rename classes, methods and fields to short meaningless names such as a, b and c. Analysts rebuild meaning from strings, Android framework calls and structure, and rename as they go. The developer's mapping file reverses it.
**Usage:** "Everything is called a.b.c, start from the strings and the system API calls."
**Related:** jadx, renaming and commenting workflow (marking up), symbol porting (symbol transfer)
**Plain:** Release versions of apps often replace descriptive names with single letters, which makes the code harder to follow.
**Simple:** A play where every character is renamed A, B, C: you work out who's who from what they say and do.

### iOS app reversing
**Meaning:** Analyzing iPhone and iPad apps, which are Mach-O binaries in an app bundle. Store copies are encrypted and must be obtained decrypted from a test device you control. Class names, selectors and entitlements then give a strong starting map.
**Usage:** "Dump the class list first, the selectors will show where the login logic is."
**Related:** Objective-C selectors, Swift name demangling, rooting and jailbreaking
**Plain:** Studying how an iPhone app works from the installed app itself.
**Simple:** A sealed parcel that opens only on the right device. Once open, the parts inside often still carry labels.

### Objective-C selectors
**Meaning:** The names of Objective-C messages, such as setObject:forKey:, which must stay in the binary because calls are resolved while running. They describe intent directly, so reversers search them and follow the references to methods and callers.
**Usage:** "Search the selectors for verify, there's a verifyReceipt method right there."
**Related:** method swizzling, iOS app reversing, macOS app reversing
**Plain:** Readable names of actions that stay inside many Apple programs and help a lot in understanding them.
**Simple:** Buttons on a machine that must keep their labels because the machine itself reads them to work.

### Swift name demangling
**Meaning:** Decoding the compact symbol names the Swift compiler produces, which pack module, type, function and signature into one string, back into readable form. The swift demangle tool and most disassemblers do it, recovering a surprising amount of structure.
**Usage:** "Run the symbols through swift demangle before you try to read them."
**Related:** iOS app reversing, macOS app reversing, symbol porting (symbol transfer)
**Plain:** Turning the scrambled-looking names inside Swift programs back into ones people can read. Swift is Apple's programming language.
**Simple:** A luggage tag code like a long string of letters, expanded into owner, destination and contents.

### macOS app reversing
**Meaning:** Examining Mac applications: the app bundle, property lists, code signature and entitlements, and Mach-O binaries that may contain both Intel and Apple silicon code. Helpers and XPC services often hold the interesting logic, and changed files must be re-signed.
**Usage:** "It's a universal binary, make sure you load the arm64 slice."
**Related:** launchd and XPC, ad hoc codesign (codesign -s -), Objective-C selectors
**Plain:** Studying how a Mac program is put together and what it does.
**Simple:** A Mac app is a folder dressed up as one icon: open it and look through the compartments.

### Linux binary reversing
**Meaning:** Analyzing ELF programs and libraries with tools such as readelf, objdump, strace, ltrace, gdb and a decompiler. Sections, dynamic symbols and library calls give early clues, even when the binary is stripped of its own function names.
**Usage:** "Check file and readelf first, it's stripped and statically linked."
**Related:** libc, system call, proc filesystem (/proc/self/maps)
**Plain:** Working out what a Linux program does without its original code. ELF is the usual Linux program file format.
**Simple:** Checking a device's type plate, then listening to it run, before unscrewing the case.

### Nim and Zig binaries
**Meaning:** Native programs from two newer compiled languages that often confuse analysts: runtime code, string and slice layouts and naming differ from typical C. Building small test programs with the same compiler helps recognize library code. Some malware authors use these languages.
**Usage:** "Those strings aren't null terminated, this looks like a Zig binary with slices."
**Related:** statically linked library code, ground truth, signature generation (making FLIRT signatures)
**Plain:** Programs written in less common languages, whose insides look unfamiliar to tools and people used to older ones.
**Simple:** A familiar kind of furniture built with unusual joints: same purpose, but you must learn how it fits together.

### AutoIt and script wrappers (script-to-exe)
**Meaning:** Executables that are mainly an interpreter with an embedded script, as made by AutoIt or script-to-exe converters. Reading the machine code is wasted effort. Extracting the script, sometimes after decompression or decryption, shows the real behavior.
**Usage:** "It's a compiled AutoIt script, extract it instead of reversing the interpreter."
**Related:** Nuitka (compiled Python), triage, downloader script
**Plain:** A program file that is really a short list of commands packed together with the player that runs them.
**Simple:** A music box with a paper roll inside: don't study the gears, pull out the roll to read the tune.

### Nuitka (compiled Python)
**Meaning:** A compiler that translates Python into C and then native code. Unlike packers that carry bytecode, it leaves no simple way back to the source, so analysts work with native disassembly, Python API calls, constants and runtime hooks.
**Usage:** "This isn't a bytecode bundle, it was built with Nuitka, so decompilers for pyc won't help."
**Related:** AutoIt and script wrappers (script-to-exe), import analysis, dynamic analysis
**Plain:** A tool that turns Python programs into regular machine programs, which are much harder to read back.
**Simple:** A script that was performed and only recorded as stage movements: you infer the lines from what happens.

### minified code
**Meaning:** JavaScript compressed for delivery, with whitespace removed and names shortened. Reversers format it, then recover meaning from strings, property names, API calls and breakpoints in browser developer tools. Source maps, if published, restore it much more fully.
**Usage:** "Pretty-print it and set a breakpoint on the fetch call."
**Related:** source map leak, API endpoint discovery, dynamic analysis
**Plain:** Website code squeezed to be small, which also makes it hard to read.
**Simple:** A paragraph with no spaces and every name cut to one letter: readable with patience, once you add the spaces back.

### source map leak
**Meaning:** A source map published with production code, often by mistake, that links minified JavaScript to the original files and names, sometimes including their contents. It makes analysis easy and may expose internal logic, so builds should keep such maps private.
**Usage:** "The .map file is public, you can see our whole frontend in the browser."
**Related:** minified code, debug versus release build, attack surface mapping
**Plain:** A helper file that was meant for developers and accidentally lets anyone see the readable version of a website's code.
**Simple:** Shipping a puzzle with the solution picture tucked into the box.

### Excel macro analysis (VBA, olevba)
**Meaning:** Reading the macro code inside Office files without opening them in Office. olevba, part of oletools, extracts VBA source and flags auto-run triggers and suspicious calls. Analysts then decode obfuscated strings to find what would be downloaded or run.
**Usage:** "Run olevba on the spreadsheet, it'll flag anything that runs on open."
**Related:** malicious document (maldoc), downloader script, PowerShell deobfuscation
**Plain:** Safely inspecting the small programs hidden in spreadsheets. VBA is the language those Office programs are written in.
**Simple:** Reading the instructions inside a suspicious gadget's manual without ever pressing its start button.

### PowerShell deobfuscation
**Meaning:** Peeling away layers such as Base64, compression, string splicing and character codes to reveal what a PowerShell script really does. Let the script decode itself only in an isolated lab, replacing execution commands with printing, or use script block logs.
**Usage:** "Decode the encoded command argument, it's just a download and run."
**Related:** Base64 identification, downloader script, living off the land
**Plain:** Unscrambling a deliberately confusing Windows command script so you can see its purpose.
**Simple:** Untangling a note written backwards and in pieces until it reads as one plain instruction.

### shader reversing
**Meaning:** Reading compiled graphics programs, as bytecode such as DXBC, DXIL or SPIR-V, back into logic. Frame capture tools show their inputs and outputs, which helps name values. It is used to fix rendering, port effects and understand a game's look.
**Usage:** "Grab the water shader in a frame capture and disassemble it."
**Related:** model and texture ripping, widescreen and frame rate patch, reading disassembly
**Plain:** Working out how a game draws its effects by studying the small programs that run on the graphics chip.
**Simple:** Studying a stage light's color filters and timing to learn how the sunset effect was made.

### format string as clue
**Meaning:** A printf-style text such as "user %s id %d" tells a reverser how many arguments a call takes, their types and often what they mean. It is a quick source of variable and function names.
**Usage:** "The format string says retry %d of %d, so those two registers are the counter and the limit."
**Related:** debug strings (log messages), variable type setting (set type), renaming and commenting workflow (marking up)
**Plain:** A message template with blanks, which reveals what kind of information goes into each blank.
**Simple:** "Dear ___, you owe ___ dollars" tells you the first blank is a name and the second a number.

### error code as clue
**Meaning:** A distinctive number a program returns or logs that can be matched to system headers, library documentation or protocol references. Identifying it names the failing check and often the library involved.
**Usage:** "Search that constant, it turns out to be a certificate error from the TLS library."
**Related:** NTSTATUS and HRESULT, GetLastError, constant lookup (magic constants)
**Plain:** A failure number that, once looked up, tells you what a piece of a program was trying to do.
**Simple:** A fault code on a washing machine: look it up and you know it was checking the water drain.

### code similarity
**Meaning:** A measure of how alike functions or files are, using byte hashes, instruction features, call graphs or learned models. It helps find reused code, match functions across versions and group samples, though compiler settings can hide real relationships.
**Usage:** "Similarity search found this function in last year's sample, already named."
**Related:** patch diffing, symbol porting (symbol transfer), code reuse in malware
**Plain:** A way of checking how much two programs or parts of them resemble each other.
**Simple:** Comparing two essays for shared passages, even when a few words were swapped.

### symbol porting (symbol transfer)
**Meaning:** Carrying function names, types and comments from an analyzed binary to another version or related file by matching functions. Diffing tools do most of it, and low-confidence matches need manual review before you trust the names.
**Usage:** "Port the names from last release, then we only have to look at what's new."
**Related:** patch diffing, code similarity, signature generation (making FLIRT signatures)
**Plain:** Copying the labels you already worked out onto a newer copy of the program.
**Simple:** Moving your sticky notes from the old edition of a textbook to the matching paragraphs of the new one.

### signature generation (making FLIRT signatures)
**Meaning:** Creating byte patterns from known libraries so a disassembler can recognize and name their functions in other binaries. IDA's FLIRT tools build them from static libraries or objects. The compiler and settings need to be close to the target's.
**Usage:** "Make signatures from that SDK's .lib and apply them, it'll name hundreds of functions."
**Related:** statically linked library code, libc, symbol porting (symbol transfer)
**Plain:** Building a catalog of fingerprints for common code so a tool can recognize it automatically next time.
**Simple:** Photographing every part in a standard kit, so you can spot those parts inside any new machine.

### backward tracing (trace to source)
**Meaning:** Starting at a value of interest, such as a key or a bad length, and following it back to where it was written or computed. Cross references, memory write breakpoints and recorded execution traces are the main tools.
**Usage:** "Put a hardware write breakpoint on that field and see who fills it."
**Related:** interprocedural analysis, dynamic analysis, top-down and bottom-up analysis
**Plain:** Following a piece of information back to find out where it came from.
**Simple:** Finding a puddle and following the drips back to the leaking pipe.

### algorithm reimplementation
**Meaning:** Rewriting recovered logic, such as a checksum or decryption routine, in a language like Python and comparing its output with the original on the same inputs. Matching results show the analysis is right and give a usable tool.
**Usage:** "My script matches the program's output on all twenty test inputs, the analysis holds."
**Related:** ground truth, emulating a single function, custom encryption
**Plain:** Writing your own version of a method you found inside a program, to check you understood it.
**Simple:** Cooking the dish from your guessed recipe and tasting it next to the original.

### emulating a single function
**Meaning:** Running one routine from a binary in a CPU emulator, such as Unicorn, with memory, registers and arguments you set up yourself. It decodes strings or computes values without running the whole program, though external calls must be stubbed.
**Usage:** "Emulate the string decryptor over every call site and dump the results."
**Related:** dynamic analysis, shellcode analysis, algorithm reimplementation
**Plain:** Running just one small piece of a program in a pretend processor to see what it produces.
**Simple:** Taking one gadget out of a machine and powering it on the workbench to see what it does alone.

### C++ exceptions in disassembly
**Meaning:** Error handling compiled into tables and landing pads that the runtime uses while unwinding the stack, so the catch code has no visible jump leading to it. Decompilers often omit it, and reversers consult the unwind tables to find it.
**Usage:** "The catch block isn't in the pseudocode, check the exception tables for the landing pad."
**Related:** decompiler artifact, reading disassembly, function chunk (noncontiguous function)
**Plain:** The code that handles errors is reached through hidden lookup lists, so it can seem to be missing.
**Simple:** A fire exit that no ordinary corridor leads to: it is listed only on the emergency plan.

### coroutine and async reversing
**Meaning:** Compilers turn async functions and coroutines into state machines with a saved state object and a resume function. In a binary, one logical flow looks split across a switch and callbacks, so reversers reconstruct the state structure and follow the states in order.
**Usage:** "Each await is a new state, label the cases and the flow reads normally again."
**Related:** state machine recognition, callback registration, class reconstruction
**Plain:** Code that pauses and resumes is rearranged by the compiler, so you have to piece the original order back together.
**Simple:** A story told in installments with a bookmark: collect the chapters and put them in order.
