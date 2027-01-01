# Decompilation to Source

Terms for recovering readable, ideally byte-matching, source from a compiled game binary.

### decompilation (decomp)
**Meaning:** Reconstruction of higher-level source code, or something close to it, from a compiled binary. The result aims to be readable and recompilable, not identical to the original text.
**Usage:** "Decompilation gave us readable C for most of the engine, but the renderer still needs manual cleanup."
**Related:** decompiler output, function matching, structure recovery, recompilable source
**Plain:** Rebuilding readable source code, or something close to it, from a finished program. The goal is code people can read and build again, not the original text word for word.
**Simple:** From a finished game file, the team recovers code a person can read, edit and build into the game again.

### decompiler output quality (decompiler readability)
**Meaning:** The closeness of generated code to code a human would write, measured by naming, control flow, and type fidelity. Poor output compiles but resists maintenance.
**Usage:** "Decompiler output quality drops sharply around the inlined math routines."
**Related:** decompilation, pseudo-C, goto-heavy output, type reconstruction
**Plain:** How close the recovered code is to what a person would write: sensible names, clear flow and correct kinds of values. Poor output still builds but is hard to work with.
**Simple:** One recovered function reads like a recipe; another is a pile of var1, var2, goto. Both work, but only one is easy to fix.

### pseudo-C (pseudo-C output)
**Meaning:** Decompiler output in a C-like syntax that captures control flow and expressions without being compilable C. It is a reading aid first and a starting point second.
**Usage:** "The pseudo-C for the save routine is clear once we rename the stack variables."
**Related:** decompiler output quality, recompilable source, variable recovery, cleanup pass
**Plain:** Recovered code written to look like the C programming language, showing the flow and calculations but not ready to build. It is mainly a reading aid and a starting point.
**Simple:** The recovered save routine looks like a recipe with blanks. You can follow it, but it won't run until someone fills it in.

### recompilable source (matching source)
**Meaning:** Reconstructed source that compiles, and in strict projects compiles to bytes identical to the original. Readability and byte identity pull in opposing directions.
**Usage:** "Recompilable source is the goal: every file should build without manual patching."
**Related:** function matching, byte matching, shiftability, decompilation project
**Plain:** Recovered source code that builds, and in strict projects builds into exactly the same bytes as the original. Being readable and being byte-exact often pull against each other.
**Simple:** The team rebuilds the game from recovered code, and in strict projects the new file is identical to the original, byte for byte.

### function matching (matched function)
**Meaning:** The workflow of rewriting one decompiled function in source until the compiler emits identical bytes to the original. Matching is proven by comparing disassembly, not by eye.
**Usage:** "Function matching for the collision routine took a week of register-allocation arguments."
**Related:** byte matching, shiftability, matching percentage, compiler archaeology
**Plain:** Rewriting one recovered function until the tool that builds it produces exactly the original bytes. A match is proven by comparing the machine instructions, not by eye.
**Simple:** The team keeps tweaking the jump function's code and rebuilding, until the output matches the original byte for byte.

### byte matching (byte-identical matching)
**Meaning:** A project rule that regenerated code must produce exactly the original bytes, instruction for instruction. It turns correctness into a diff.
**Usage:** "Byte matching means a single wrong register allocation fails the build check."
**Related:** function matching, matching percentage, shiftability, original build comparison
**Plain:** A project rule that rebuilt code must produce exactly the original bytes, instruction for instruction. Correctness becomes a simple comparison.
**Simple:** The rebuilt game file is compared with the original. One different byte, and the check fails.

### shiftability (shiftable code)
**Meaning:** The property that maturing or reedited source still compiles near-identically even after surrounding code changes. Non-shiftable matches depend on fragile compiler quirks.
**Usage:** "Shiftability is poor in the early files: add a variable and three functions stop matching."
**Related:** function matching, byte matching, compiler version pinning, matching percentage
**Plain:** Recovered code that still builds nearly the same after surrounding code is changed or moved. Matches that depend on fragile building-tool quirks break when nearby code changes.
**Simple:** Add one line in one function, and three other functions stop matching the original. That code is not shiftable.

### matching percentage (percent matched)
**Meaning:** A decompilation project's running score of how much of the binary is reproduced byte-identically. It tracks progress but says nothing about readability.
**Usage:** "Matching percentage hit ninety percent after the audio driver landed."
**Related:** byte matching, decompilation project milestones, function matching, shiftable code
**Plain:** A running score of how much of a program has been rebuilt to match the original byte for byte. It tracks progress but says nothing about how readable the code is.
**Simple:** The project's progress bar climbs as each function matches the original. It says nothing about whether the code is easy to read.

### decompilation project milestones (decomp milestones)
**Meaning:** Staged goals for a decompilation effort, such as booting, reaching a menu, or matching a subsystem. Milestones sequence work by risk, not by file order.
**Usage:** "Decompilation project milestones put a playable loop before the peripheral drivers."
**Related:** matching percentage, boot milestone, subsystem matching, bring-up order
**Plain:** Staged goals for rebuilding a program's source code, such as starting up, reaching the menu, or matching one part. Goals are ordered by risk, not by file order.
**Simple:** First the rebuilt game must start, then reach the title menu, then let you play a level, before tackling the rest.

### boot milestone (first boot)
**Meaning:** The point at which reconstructed code runs from power-on or launch to a stable early screen. It validates the foundation before gameplay code is matched.
**Usage:** "The boot milestone finally reached the logo screen without the original binary."
**Related:** decompilation project milestones, bring-up order, asset extraction
**Plain:** The moment when rebuilt game code can start up on its own and reach a steady early screen, like a logo. It proves the base works before the gameplay code is rebuilt.
**Simple:** A team rebuilding an old game presses start, and for the first time their own version shows the company logo instead of a black screen.

### subsystem matching (per-subsystem matching)
**Meaning:** Matching functions grouped by game subsystem, such as audio, input or rendering, rather than by address order. It lets teams parallelise by expertise.
**Usage:** "Subsystem matching assigns the audio driver to the audio specialist."
**Related:** matching percentage, function matching, decompilation project milestones
**Plain:** Rebuilding a game's code one area at a time, such as sound, controls or drawing, instead of in the order it sits in memory. Each person can take the area they know best.
**Simple:** The sound expert rebuilds all the music and sound effect parts, while a friend who knows controllers handles every button-reading part.

### function boundary recovery (function splitting)
**Meaning:** Determining where one function ends and the next begins in stripped code. Boundaries come from call targets, prologues, and unreachable-data analysis.
**Usage:** "Function boundary recovery found twelve functions hiding inside one oversized blob."
**Related:** control-flow graph recovery, symbol recovery, prologue pattern, frame recovery
**Plain:** Working out where one function (a named, reusable chunk of code) ends and the next begins when names are gone. Clues are places other code calls into, typical opening steps, and regions nothing reaches.
**Simple:** A long recipe has no headings. You mark a new section wherever another step says "now do the sauce" and where sauce-style opening steps begin.

### prologue pattern (function prologue recognition)
**Meaning:** Recognisable instruction sequences that open a guest function, such as stack-frame setup and register saves. Patterns seed boundary and frame recovery.
**Usage:** "The prologue pattern missed the leaf functions that never touch the stack."
**Related:** function boundary recovery, frame recovery, stack frame layout, symbol recovery
**Plain:** The familiar set-up instructions that usually open a piece of code, like making room for its notes and saving values it will change. Spotting them helps find where code pieces start.
**Simple:** Every letter in a pile begins with "Dear". You spot where each new letter starts by that word, though short notes without it get missed.

### stack frame layout (frame layout)
**Meaning:** The arrangement of saved registers, locals, spill slots and arguments in a function's stack frame. Recovering it is prerequisite to naming locals correctly.
**Usage:** "Stack frame layout shows three hidden spill slots the decompiler called variables."
**Related:** frame recovery, variable recovery, local variable naming, register allocation reconstruction
**Plain:** How a piece of code arranges its temporary workspace in memory: saved values, its own variables, overflow slots and incoming inputs. Knowing this layout is needed before those variables can be named correctly.
**Simple:** Opening a toolbox, you learn which drawer holds screws, which holds spare parts, and which holds borrowed tools before labelling any of them.

### frame recovery (frame reconstruction)
**Meaning:** Inference of a function's frame size, saved registers and argument locations from its code. Errors here cascade into every local's type and name.
**Usage:** "Frame recovery had the return address one slot off, so every argument looked wrong."
**Related:** stack frame layout, prologue pattern, argument recovery, variable recovery
**Plain:** Working out, from the code itself, how big a function's temporary workspace is, which values it saves, and where its inputs sit. A mistake here makes every variable's type and name wrong.
**Simple:** You map a friend's locker shelf by shelf. Miscount one shelf and every item you label afterwards gets the wrong label.

### argument recovery (parameter recovery)
**Meaning:** Determining a function's parameters, their types, and which registers or stack slots carry them. Recovery combines call sites with the callee's own usage.
**Usage:** "Argument recovery confirmed the fourth parameter is a flags word, not a pointer."
**Related:** calling convention inference, type reconstruction, frame recovery, function signature recovery
**Plain:** Working out what inputs a piece of code takes, what kind each is, and where each is passed in. Clues come from both the places that call it and how it uses them.
**Simple:** A vending machine has no labels. Watching people feed it coins, then a button, you learn it takes two things: money and a choice.

### function signature recovery (signature reconstruction)
**Meaning:** Rebuilding a function's return type and parameter list as a usable declaration. A wrong signature poisons every caller that uses it.
**Usage:** "Function signature recovery starts from the callers because the callee hides its intent."
**Related:** argument recovery, calling convention inference, type reconstruction, prototype reconstruction
**Plain:** Rebuilding a description of what a piece of code takes in and gives back, written so other code can use it. If this description is wrong, every place that uses the code goes wrong too.
**Simple:** A remote has worn-off labels. Write the wrong label on a button and everyone in the house keeps pressing it for the wrong thing.

### calling convention inference (convention detection)
**Meaning:** Inferring which registers and stack slots a binary uses for arguments and returns at each call. Inference usually runs per function, not per binary.
**Usage:** "Calling convention inference showed this codebase passes structs by hidden pointer."
**Related:** argument recovery, ABI differences, register convention, function signature recovery
**Plain:** Working out, for each call in a compiled program, where inputs are placed and where the result comes back. This is usually decided per piece of code, not once for the whole program.
**Simple:** At each shop counter you watch where customers place money and where change appears. One shop uses a tray, another a hand.

### register convention (register usage convention)
**Meaning:** The de facto agreement in a binary about which registers hold arguments, temporaries, and preserved values. It may differ from any documented ABI.
**Usage:** "The register convention here is consistent enough that the decompiler can trust it."
**Related:** calling convention inference, argument recovery, register allocation reconstruction
**Plain:** The unwritten habit inside a compiled program about which small fast storage spots (registers) hold inputs, scratch values, and values that must survive. It may differ from the official published rules.
**Simple:** In one family kitchen, the left drawer always holds scissors and the right holds tape, even though the store layout guide says otherwise.

### variable recovery (local recovery)
**Meaning:** Promotion of stack slots and registers into named local variables with a plausible lifetime. Good recovery renames temporaries the compiler invented.
**Usage:** "Variable recovery merged six decompiler temporaries into one loop counter."
**Related:** stack frame layout, local variable naming, SSA reconstruction, type reconstruction
**Plain:** Turning raw memory spots and fast storage slots into named variables, each with a sensible span of use. Good recovery merges the many throwaway values the compiler (the code-translating tool) created.
**Simple:** Six sticky notes all track the same running score. You replace them with one notepad labelled "score".

### local variable naming (local naming)
**Meaning:** Replacing generated names like v3 and a2 with names reflecting purpose. Naming is where a decompilation becomes maintainable source.
**Usage:** "Local variable naming took longer than matching: names are a review argument."
**Related:** variable recovery, symbol recovery, glyph naming, cleanup pass
**Plain:** Replacing meaningless auto-made names like v3 or a2 inside a piece of code with names that say what each value is for. This is where rebuilt code becomes something people can maintain.
**Simple:** A spreadsheet's columns say A, B, C. You rename them "Price", "Quantity" and "Total" so anyone can follow it.

### symbol recovery (name recovery)
**Meaning:** Restoring function and data names lost when a binary was stripped. Sources include debug remnants, strings, cross-references and community knowledge.
**Usage:** "Symbol recovery started from string cross-references to find the save functions."
**Related:** dummy names, string cross-reference, data symbol recovery, debug symbol remnants
**Plain:** Bringing back the names of code pieces and data that were removed from a finished program. Clues include leftover debug bits, text messages, which code uses what, and what others already know.
**Simple:** A photo album has lost all captions. You rename pictures using notes on the back, family memories and who appears together.

### dummy names (auto-generated names)
**Meaning:** Placeholder names that a reverse-engineering tool generates for functions and data that have no known name, usually a type prefix plus an address, such as sub_401000. They are replaced as the real purpose is worked out.
**Usage:** "Half the call graph is still dummy names, so rename the functions you have already understood."
**Related:** symbol recovery, stripped binary, data symbol recovery
**Plain:** A tool that takes apart a finished program gives unnamed pieces stand-in names, often built from their location (address) in the program, until someone works out better ones.
**Simple:** Unlabelled moving boxes get tags like 'box at shelf 12'. Once you peek inside, you write 'kitchen pans' instead.

### symbol database (symbol map database)
**Meaning:** A maintained mapping from addresses to names, types and notes shared across a decompilation project. It is the project's collective memory.
**Usage:** "The symbol database is the source of truth, not anyone's local notes."
**Related:** symbol recovery, address notes, cross-reference database, glyph naming
**Plain:** A shared, maintained list linking each memory location to a name, a type and notes for a whole code-rebuilding project. It acts as the team's shared memory.
**Simple:** A family keeps one shared address book. Instead of each person's scraps of paper, everyone checks and updates the same book.

### debug symbol remnants (leftover symbols)
**Meaning:** Surviving fragments of debug information in a release binary, such as section names or stray exports. Even fragments anchor large amounts of recovery.
**Usage:** "Debug symbol remnants in the symbol table named the whole scheduler module."
**Related:** symbol recovery, stripped binary, section name recovery
**Plain:** Leftover scraps of developer labels found in a finished program, like section names or stray exported names. Even small scraps can unlock names for large parts of the code.
**Simple:** A torn shipping label still shows "Kitchen", so you know where every box in that stack goes.

### stripped binary (symbol-stripped binary)
**Meaning:** A binary with names and debug data removed, leaving only code and data at addresses. Recovery on stripped binaries is inference all the way down.
**Usage:** "The stripped binary gives us addresses only, so every name is an inference."
**Related:** debug symbol remnants, symbol recovery, function boundary recovery
**Plain:** A finished program with all names and developer notes removed, leaving only code and data at numbered locations. Every name anyone adds afterwards is an educated guess.
**Simple:** A city map with all street names erased. You only have house numbers, so every street name you write in is a guess.

### string cross-reference (string xref)
**Meaning:** A reference from code to a string literal, used to identify functions, messages and data owners. Strings are often the richest naming evidence in a stripped binary.
**Usage:** "String cross-reference to the error message identified the asset loader instantly."
**Related:** symbol recovery, data symbol recovery, asset extraction, function identification
**Plain:** A link from a piece of code to a piece of text it uses, such as an error message. That text often reveals what the code does, making it the best naming clue.
**Simple:** A nameless kitchen gadget comes with a note saying "Do not overfill with milk". Now you know it froths milk.

### data symbol recovery (global recovery)
**Meaning:** Identifying global variables, tables and buffers and inferring their owners and types. Globals are named by who reads and writes them.
**Usage:** "Data symbol recovery named the globals by their access patterns in the update loop."
**Related:** symbol recovery, global variable naming, type reconstruction, structure recovery
**Plain:** Finding shared program-wide values, tables and memory areas, then working out their type and which part of the program owns them. They get named by what reads and changes them.
**Simple:** A mystery box in the office gets opened only by the accountant to add receipts, so you label it "receipts box".

### global variable naming (global naming)
**Meaning:** Assigning meaningful names to address-identified globals based on usage evidence. Convention keeps names stable across the whole project.
**Usage:** "Global variable naming follows the subsystem prefix so searches stay useful."
**Related:** data symbol recovery, symbol database, naming convention
**Plain:** Giving meaningful names to program-wide values that were only known by their memory location, based on how they are used. A shared naming style keeps names consistent across the project.
**Simple:** A shared shelf is only used for batteries, so you label it "Home: Batteries". Every shared shelf label starts with "Home:", so searching finds them all.

### type reconstruction (type inference decomp)
**Meaning:** Inferring scalar, pointer, array and struct types for variables and fields from how they are accessed. Types turn addresses into meaningful fields.
**Usage:** "Type reconstruction from field offsets revealed a twelve-byte vector struct."
**Related:** structure recovery, field offset analysis, prototype reconstruction, variable recovery
**Plain:** Working out what kind of data each value holds, such as a number, a pointer to something, a list or a grouped record, from how the code uses it. This turns bare memory locations into meaningful fields.
**Simple:** You see someone always reads three numbers from a box together, like left, up, forward, and realise the box holds a position.

### structure recovery (struct reconstruction)
**Meaning:** Rebuilding struct layouts, field types and sizes from repeated offset patterns. Recovered structs are reused across every function touching the type.
**Usage:** "Structure recovery merged three guessed structs into the one real entity struct."
**Related:** type reconstruction, field offset analysis, struct layout recovery, common type database
**Plain:** Rebuilding the shape of grouped records (structs): which fields they contain, their kinds and sizes, from repeated access patterns. The rebuilt shape is then reused everywhere that record appears.
**Simple:** Three people guessed different layouts for the same game character card. You compare and write down the one real layout everyone uses.

### field offset analysis (offset pattern analysis)
**Meaning:** Studying the offsets at which a base pointer is dereferenced to infer field positions and struct size. Consistent offsets are the fingerprint of a struct.
**Usage:** "Field offset analysis shows fields at 0, 4, and 16, so padding fills the gap at 8."
**Related:** structure recovery, type reconstruction, struct layout recovery
**Plain:** Studying how far from a record's start the code reads and writes, to work out where each field sits and how big the record is. Consistent distances reveal a grouped record.
**Simple:** Someone always grabs items from the first, second and fifth slots of an egg carton, so you guess the carton's layout and a gap.

### struct layout recovery (layout inference)
**Meaning:** Determining a struct's total size, alignment and field order, including padding the original compiler inserted. Layout must match to compile identically.
**Usage:** "Struct layout recovery had to account for the compiler's four-byte tail padding."
**Related:** field offset analysis, structure recovery, alignment reconstruction, byte matching
**Plain:** Working out a grouped record's total size, alignment and field order, including the hidden gaps the original compiler (code-translating tool) inserted. The layout must match exactly to rebuild identical code.
**Simple:** Packing a lunchbox, you must leave the same empty corners as the original box, or the lid won't close the same way.

### common type database (shared type library)
**Meaning:** A project-wide collection of recovered structs and typedefs reused instead of redefined per file. Shared types keep matching and readability aligned.
**Usage:** "The common type database stopped five files defining the same guessed entity struct."
**Related:** structure recovery, type reconstruction, decompilation project infrastructure
**Plain:** One shared collection of rebuilt record shapes and type names used across the whole project, instead of each file defining its own. This keeps code consistent and readable.
**Simple:** Instead of five chefs each writing their own pancake recipe, the kitchen pins up one recipe everyone follows.

### prototype reconstruction (declaration reconstruction)
**Meaning:** Writing a trustworthy declaration for a function, including its parameter and return types. Prototypes are the headers of a decompilation.
**Usage:** "Prototype reconstruction for the scheduler exposed a hidden context pointer."
**Related:** function signature recovery, argument recovery, common type database
**Plain:** Writing a reliable description of a piece of code, listing what inputs it takes and what it returns. These descriptions act as the shared reference for the rebuilt project.
**Simple:** You write a clear label on a mystery appliance: "Insert bread and a setting; returns toast".

### enum recovery (enumerant reconstruction)
**Meaning:** Recovering enumerations from switch cases, comparisons and value ranges. Recovered enums replace magic numbers in reconstructed source.
**Usage:** "Enum recovery turned raw comparisons into named input states."
**Related:** type reconstruction, magic number replacement, switch recovery
**Plain:** Rebuilding sets of named options from how code compares and switches on numbers. These names then replace unexplained raw numbers in the rebuilt code.
**Simple:** Code checks if mode equals 0, 1 or 2. You discover these mean Walk, Run and Jump, and write those words instead.

### magic number replacement (constant naming)
**Meaning:** Replacing bare numeric constants with named constants or enums once their meaning is known. It is a readability pass after matching, done carefully.
**Usage:** "Magic number replacement waited until matching was stable, so values stayed checkable."
**Related:** enum recovery, constant recovery, cleanup pass, shiftability
**Plain:** Swapping unexplained raw numbers in code for named values once their meaning is known. It is a careful tidy-up step that should not change how the program is built.
**Simple:** A recipe says "bake at 4". Once you know it means medium heat, you write "medium" instead.

### constant recovery (immediate recovery)
**Meaning:** Interpreting immediate operands as sizes, masks, addresses or enum values instead of raw numbers. Meaning decides whether a name is warranted.
**Usage:** "Constant recovery identified the mask as a channel-enable bitfield."
**Related:** magic number replacement, type reconstruction, flag word recovery
**Plain:** Deciding what a fixed number written directly in the code actually means: a size, a filter of on/off bits, a memory location or a named option. The meaning decides whether it deserves a name.
**Simple:** A sticky note reads "12". You figure out it means a dozen eggs, not the twelfth floor, so you rewrite it accordingly.

### flag word recovery (bitfield recovery)
**Meaning:** Rebuilding the meaning of individual bits in a flags or status word. Each bit gets its evidence from a test or a producer.
**Usage:** "Flag word recovery mapped bit three to the dirty-render flag."
**Related:** constant recovery, bitfield layout, enum recovery
**Plain:** Working out what each single on/off bit inside a status value means. Each bit's meaning comes from code that checks it or code that sets it.
**Simple:** A panel of eight unlabelled light switches. Flip one, the porch light turns on, so you label that switch "porch".

### bitfield layout (bitfield reconstruction)
**Meaning:** Recovering bitfield widths and order inside a word from shifts, masks and stores. Layout errors corrupt every packed field.
**Usage:** "Bitfield layout was the reason the input struct never matched."
**Related:** flag word recovery, structure recovery, alignment reconstruction
**Plain:** Working out how a single value is split into several small packed fields, including each field's width and order, from how code shifts and filters it. A layout mistake garbles every packed field.
**Simple:** A locker code packs floor, row and locker number into one number. Misjudge where the floor digits end and every locker is wrong.

### alignment reconstruction (padding recovery)
**Meaning:** Inferring compiler-inserted padding from struct size, member offsets and access widths. Padding is invisible in source but decisive for matching.
**Usage:** "Alignment reconstruction added an explicit pad field the original compiler generated."
**Related:** struct layout recovery, field offset analysis, byte matching
**Plain:** Working out the hidden gaps a compiler (the code-translating tool) added inside a grouped record, using its size, field positions and how big each access is. Gaps don't appear in source code but matter for an exact match.
**Simple:** Rebuilding a bookshelf, you notice empty spaces between some books and must keep them, or the shelf won't line up like the original.

### array type recovery (buffer type inference)
**Meaning:** Determining element type, stride and length bounds for indexed accesses. Stride evidence usually comes from the indexing arithmetic itself.
**Usage:** "Array type recovery found the stride is twenty bytes, matching the particle struct."
**Related:** type reconstruction, structure recovery, indexing pattern analysis
**Plain:** Working out what each item in a list is, how far apart items sit in memory, and how long the list is. The spacing usually shows up in the code's position calculations.
**Simple:** Every time someone grabs the next box on a shelf, they step exactly two hand-widths, so you know each box is that wide.

### indexing pattern analysis (scaled-index analysis)
**Meaning:** Reading address arithmetic (base, scale, index) to infer array element types and sizes. Patterns repeat across every access to the same array.
**Usage:** "Indexing pattern analysis confirmed a struct array, not a byte buffer."
**Related:** array type recovery, type reconstruction, field offset analysis
**Plain:** Reading how code calculates positions in memory (starting point plus item number times item size) to work out a list's item type and size. The same pattern repeats everywhere that list is used.
**Simple:** Seat numbers in a cinema jump by exactly three per row, so you work out each row holds three seats.

### pointer type recovery (pointer inference)
**Meaning:** Deciding what a pointer points to from dereference offsets and passed arguments. Pointer types propagate through the call graph.
**Usage:** "Pointer type recovery followed the entity pointer into three subsystem headers."
**Related:** type reconstruction, argument recovery, structure recovery
**Plain:** Deciding what kind of thing a memory reference (pointer, a stored address) leads to, based on how the code reads through it and passes it along. The answer then spreads to the code that receives it.
**Simple:** A key opens a door, and inside you always find a bike. Now you label every copy of that key "bike shed".

### function pointer recovery (indirect call typing)
**Meaning:** Typing a stored code address as a function pointer with a specific signature. Signature evidence comes from its call sites.
**Usage:** "Function pointer recovery typed the dispatch table entries as update callbacks."
**Related:** pointer type recovery, callback signature, indirect branch resolution
**Plain:** Recognising that a stored code address is a reference to a piece of code, and describing what inputs and outputs that code expects. The places that call through it supply the evidence.
**Simple:** A phone's speed-dial button 3 always rings the pizza shop and you always order a pizza, so you label it "pizza order".

### vtable recovery (virtual table reconstruction)
**Meaning:** Rebuilding a C++ virtual table from a constructor's stored table pointer and the functions it lists. It restores object-oriented structure to flat code.
**Usage:** "Vtable recovery named the base class methods before any derived class was touched."
**Related:** structure recovery, inheritance recovery, function pointer recovery, RTTI recovery
**Plain:** Rebuilding a C++ lookup table (a vtable) that lists which code each kind of object runs, using the table address set when objects are created. This restores the object-based structure to flattened code.
**Simple:** A universal remote's hidden menu lists which action each button triggers for each TV brand. You rebuild that menu from watching it work.

### inheritance recovery (class hierarchy recovery)
**Meaning:** Reconstructing base and derived classes from shared prefixes, vtables and constructors. Hierarchy recovery is where C++ decompilations are won or lost.
**Usage:** "Inheritance recovery showed the enemy struct extends the actor struct."
**Related:** vtable recovery, structure recovery, RTTI recovery, constructor recovery
**Plain:** Rebuilding which object kinds (classes) are based on others, using shared starting fields, lookup tables and setup code. Getting this family tree right decides whether a C++ rebuild succeeds.
**Simple:** Every enemy card starts with the same health and position boxes as a basic character card, so enemies must be a kind of character.

### RTTI recovery (run-time type information recovery)
**Meaning:** Extracting type names and hierarchy data the runtime keeps for dynamic casts. RTTI, when present, is gold for naming.
**Usage:** "RTTI recovery handed us three class names verbatim."
**Related:** vtable recovery, symbol recovery, inheritance recovery
**Plain:** Pulling out type names and family-tree data that C++ programs keep while running (runtime type information) so they can check object kinds. When present, it gives real names for free.
**Simple:** Inside a nameless toy, you find the factory tag still reading "Robot Dog, model 2". Instant name.

### constructor recovery (ctor reconstruction)
**Meaning:** Recognising constructor code that initialises fields and stores a vtable pointer. Constructors are the fastest route to a struct's identity.
**Usage:** "Constructor recovery revealed every field the class owns."
**Related:** vtable recovery, structure recovery, inheritance recovery, field offset analysis
**Plain:** Recognising the setup code that fills in a new object's fields and stores its lookup-table address. This setup code is the quickest way to identify what a record holds.
**Simple:** Watching a new game character appear, you see its health, speed and name filled in first, so you learn exactly what a character record holds.

### goto-heavy output (goto spaghetti decompiler output)
**Meaning:** Decompiler output structured around explicit jumps instead of structured loops and conditionals. Heavy goto use signals failed structure recovery.
**Usage:** "Goto-heavy output in the state machine hid a simple switch statement."
**Related:** decompiler output quality, structured control flow recovery, switch recovery
**Plain:** Rebuilt code full of direct jump instructions (goto) instead of normal loops and if-statements. Lots of jumps means the tool failed to recover the code's tidy structure.
**Simple:** Directions saying "go to step 9, then back to step 3, then to step 7" instead of simply "repeat these three steps".

### structured control flow recovery (control flow structuring)
**Meaning:** Lifting branches back into if, loop and switch statements a human writes. Structure recovery is the difference between reading and decoding.
**Usage:** "Structured control flow recovery collapsed forty gotos into two loops and a switch."
**Related:** goto-heavy output, switch recovery, loop recovery, decompiler output quality
**Plain:** Turning raw jumps in rebuilt code back into the if, loop and switch statements a person would write. This is what makes the code readable instead of a puzzle to decode.
**Simple:** A tangled list of "jump to line 12" directions gets rewritten as "while the pot isn't boiling, keep heating".

### switch recovery (case statement recovery)
**Meaning:** Recognising jump-table dispatch and rebuilding it as a switch with named cases. Cases often double as an enum recovery source.
**Usage:** "Switch recovery restored the seven enemy states as named cases."
**Related:** jump table recovery, enum recovery, structured control flow recovery
**Plain:** Recognising code that picks a destination from a lookup table of jumps, and rebuilding it as a switch statement with named choices. Those choices often reveal named option sets too.
**Simple:** A lift jumps to a floor based on the button pressed. You rewrite the wiring as "Lobby, Gym, Roof" instead of raw numbers.

### loop recovery (loop recognition decompilation)
**Meaning:** Identifying loop shapes, induction variables and exit conditions in recovered flow. Correct loops are necessary for both readability and matching.
**Usage:** "Loop recovery found the induction variable the compiler had strength-reduced."
**Related:** structured control flow recovery, induction variable recovery, goto-heavy output
**Plain:** Finding repeating sections in rebuilt code, including the counter that changes each round and the condition that ends it. Correct loops are needed both for reading and for exact matching.
**Simple:** You notice a dance repeats the same four moves until the music stops, and write it as "repeat until music ends".

### induction variable recovery (counter variable recovery)
**Meaning:** Recognising the variable that advances each iteration and defines loop bounds. Strength reduction often hides the simple counter.
**Usage:** "Induction variable recovery exposed the original index before optimisation rewrote it."
**Related:** loop recovery, structured control flow recovery, variable recovery
**Plain:** Finding the counter that moves forward each round of a loop and sets when it stops. Compiler speed-ups often replace that simple counter with something harder to spot.
**Simple:** Instead of counting stairs, someone tracks their height on the wall. You realise they were really just counting steps one to ten.

### SSA reconstruction (static single assignment rebuilding)
**Meaning:** Rebuilding single-assignment form with phi nodes at joins so data flow is explicit. SSA makes dead code and redundant copies obvious.
**Usage:** "SSA reconstruction showed the flags value was actually three separate temporaries."
**Related:** variable recovery, data flow analysis, dead code identification
**Plain:** Rebuilding code into a form where every value is set exactly once, with merge points where paths join (static single assignment). This makes data flow clear, exposing unused code and needless copies.
**Simple:** One whiteboard keeps getting erased and rewritten. You give each new value its own sticky note, revealing it held three separate things.

### dead code identification (unreachable code detection)
**Meaning:** Finding code that never executes, whether compiler padding, disabled features, or data mistaken for code. Dead regions must not become fake functions.
**Usage:** "Dead code identification flagged a whole debug menu the retail build never calls."
**Related:** function boundary recovery, data versus code disambiguation, cleanup pass
**Plain:** Finding code that never runs, such as filler, switched-off features, or data wrongly read as code. These regions must not be turned into fake pieces of code.
**Simple:** A game manual mentions a secret testing menu, but no button in the finished game ever opens it.

### data versus code disambiguation (code-data separation)
**Meaning:** Deciding whether a region is instructions, embedded data, or a literal pool. Misclassification invents functions out of tables.
**Usage:** "Data versus code disambiguation moved the literal pool out of the function body."
**Related:** dead code identification, function boundary recovery, literal pool handling
**Plain:** Deciding whether a memory region holds instructions, stored data, or a nearby block of constant values. Getting it wrong invents fake code out of data tables.
**Simple:** A notebook mixes recipes with shopping lists. Reading a shopping list as a recipe gives "step 1: eggs, step 2: milk".

### literal pool handling (constant pool recovery)
**Meaning:** Recognising pools of constants embedded in code streams, common on some architectures. Pools must be excluded from instruction decoding.
**Usage:** "Literal pool handling explained the nonsense instructions after every load."
**Related:** data versus code disambiguation, constant recovery, function boundary recovery
**Plain:** Recognising blocks of constant values stored in the middle of code, common on some processors. These blocks must be skipped when reading instructions.
**Simple:** A song sheet has a list of chord charts squeezed between verses. Singing those charts as lyrics produces nonsense.

### register allocation reconstruction (regalloc matching)
**Meaning:** Reproducing the original compiler's register choices so regenerated code matches byte for byte. This is usually the last, hardest step of matching.
**Usage:** "Register allocation reconstruction needed the exact compiler version's heuristics."
**Related:** function matching, byte matching, compiler archaeology, shiftability
**Plain:** Reproducing exactly which fast storage slots (registers) the original compiler chose for each value, so the rebuilt code matches byte for byte. This is usually the last and hardest matching step.
**Simple:** Rebuilding a stage play, you must put each actor on the exact same spot marked on the floor, not just any spot.

### compiler archaeology (toolchain identification)
**Meaning:** Identifying the original compiler, version and flags from code patterns, so reconstruction uses the same code generator. Wrong toolchains can never match.
**Usage:** "Compiler archaeology pinned the build to a specific SDK compiler release."
**Related:** register allocation reconstruction, byte matching, compiler version pinning
**Plain:** Working out which compiler (code-translating tool), which version, and which settings built the original program, by studying patterns in its code. Using the wrong one means the rebuild can never match exactly.
**Simple:** By the brush strokes and paint type, an expert tells which art kit and brand made a painting.

### compiler version pinning (toolchain pinning)
**Meaning:** Fixing the exact compiler version and flags for a matching project so output stays reproducible. Pins are documented like dependencies.
**Usage:** "Compiler version pinning stopped silent mismatch drift after a toolchain update."
**Related:** compiler archaeology, byte matching, reproducible build, shiftability
**Plain:** Locking a matching project to one exact compiler version and its settings so results stay repeatable. The choice is written down like any other required tool.
**Simple:** A baking club agrees everyone uses the same oven model and setting, so every batch comes out identical.

### original build comparison (binary diff against original)
**Meaning:** Comparing regenerated output against the original retail binary, byte by byte, function by function. The diff is the project's scoreboard.
**Usage:** "Original build comparison runs in CI on every commit."
**Related:** byte matching, matching percentage, function matching, regression against the original build
**Plain:** Comparing the rebuilt program with the original retail program, byte by byte and piece by piece. The differences act as the project's scoreboard.
**Simple:** You lay your traced drawing over the original on a light box and count where the lines don't line up.

### binary diffing (binary comparison)
**Meaning:** Tools and views that align two binaries and highlight differing functions and bytes. Diffing turns matching from guesswork into inspection.
**Usage:** "Binary diffing shows the one instruction keeping this function unmatched."
**Related:** original build comparison, function matching, matching percentage
**Plain:** Using tools that line up two compiled programs side by side and highlight which pieces and bytes differ. It turns matching from guessing into checking.
**Simple:** Two near-identical photos side by side, with the one changed spot circled in red.

### cleanup pass (readability pass)
**Meaning:** A post-matching or pre-matching pass that renames, restructures and de-gotos decompiled code without changing matched bytes. Order matters: cleanup first can break matches.
**Usage:** "The cleanup pass waited for a match because every cleanup risks shifting the bytes."
**Related:** decompiler output quality, local variable naming, magic number replacement, shiftability
**Plain:** A tidy-up round that renames, restructures and removes jumps in rebuilt code without changing matched bytes. Doing it before matching can break a match, so the order matters.
**Simple:** You wait until a puzzle is fully assembled before glueing and labelling it, because moving pieces earlier could shift the fit.

### asset extraction (game asset ripping)
**Meaning:** Extracting textures, models, audio and archives from the original game files for reuse or study. Extraction is separate from code decompilation but shares the format work.
**Usage:** "Asset extraction pulled the level geometry before any code was matched."
**Related:** asset format conversion, container formats, decompilation project
**Plain:** Pulling textures, 3D models, sound and archive files out of the original game files to reuse or study. It is separate from rebuilding code but uses the same file-format knowledge.
**Simple:** Opening a game's files, you pull out every song and character picture into ordinary folders you can open.

### decompilation project infrastructure (decomp tooling)
**Meaning:** The shared tooling around a decompilation: symbol database, diffing, matching reports and build scripts. Infrastructure decides whether progress compounds.
**Usage:** "Decompilation project infrastructure paid for itself the first week."
**Related:** symbol database, binary diffing, original build comparison, matching percentage
**Plain:** The shared tools around a code-rebuilding project: a name list, comparison tools, match reports and build scripts. Good tooling decides whether progress keeps building on itself.
**Simple:** A team sets up one shared checklist, one scoreboard and one build button, so each day's work adds to everyone's.

### bring-up order (reconstruction order)
**Meaning:** The sequence in which subsystems are reconstructed, usually boot-critical code first. Order follows dependency and risk, not address order.
**Usage:** "Bring-up order starts with the scheduler because everything queues behind it."
**Related:** decompilation project milestones, subsystem matching, boot milestone
**Plain:** The order in which parts of a program are rebuilt, usually starting with what is needed to start up. The order follows what depends on what and what is riskiest, not memory order.
**Simple:** Building a house, you pour the foundation and walls before choosing curtains, because everything else rests on them.

### non-matching code (unmatched function)
**Meaning:** Decompiled code that compiles and behaves correctly but does not yet reproduce the original bytes. Non-matching code is progress with an asterisk.
**Usage:** "Non-matching code is allowed in the tree, clearly marked, until someone matches it."
**Related:** function matching, byte matching, matching percentage, acceptable divergence
**Plain:** Rebuilt code that compiles and works correctly but does not yet produce the exact original bytes. It counts as progress, with a note that it is not finished.
**Simple:** Your cake tastes and looks right, but the slice pattern doesn't match the original, so it's labelled "close, not exact".

### acceptable divergence (justified non-match)
**Meaning:** A deliberate decision to keep behaviourally correct source that differs in bytes, documented with its reason. Divergence trades purity for maintainability.
**Usage:** "Acceptable divergence was granted for the floating-point cleanup the compiler cannot reproduce."
**Related:** non-matching code, function matching, shiftability, code review decompilation
**Plain:** A deliberate, written-down decision to keep rebuilt code that behaves correctly but differs in its bytes from the original. It gives up an exact match for code that is easier to maintain.
**Simple:** You rebuild an old cabinet with modern screws instead of original nails, and note why, because it works the same and holds better.

### binary splitting (segment splitting)
**Meaning:** Dividing a ROM or executable into separate code, data and asset segments at boundaries that approximate the original source files, producing assembly and binary pieces a build system can reassemble. It is the first step of most matching decompilation projects.
**Usage:** "Fix the split offsets before decompiling, or functions will land in the wrong file."
**Related:** splat (binary splitter), TU boundary recovery, linker script reconstruction, decompilation (decomp)
**Plain:** Cutting one big finished program file into many smaller pieces that match how the original was organised, so each piece can be worked on separately.
**Simple:** Like carefully cutting a bound book back into its original chapters so different people can each work on one.

### code overlays (overlay manager)
**Meaning:** Chunks of code and data loaded at runtime into a shared memory region, replacing each other as needed, on systems too small to hold everything at once. Overlays reuse addresses, which complicates decompilation, symbol naming and static recompilation.
**Usage:** "Two functions share that address because they live in different overlays, so name them per segment."
**Related:** bank switching, static recompilation, linker script, N64Recomp
**Plain:** On machines with little memory, programs load different parts into the same spot one at a time, swapping them out when another part is needed.
**Simple:** Like a small classroom whiteboard erased and rewritten for each lesson, so the same space holds different content over the day.

### compiler flag matching (optimisation flag recovery)
**Meaning:** Determining the exact compiler version, optimisation level and other flags used to build the original binary, often per file, so that recompiled decompiled code produces byte-identical output. Wrong flags change instruction scheduling and make functions impossible to match.
**Usage:** "This file only matches with -O2 -g3, so it must have been built with different flags than its neighbours."
**Related:** compiler flags (CFLAGS, compiler options), original compiler, scratch (decomp scratch), decompilation (decomp)
**Plain:** Working out which build settings were used to create the original program, so rebuilt code comes out exactly the same down to every byte.
**Simple:** Like finding the exact oven temperature and baking time, because only those make the copy cake identical to the original.

### decomp.me
**Meaning:** An open-source collaborative website where people create and share scratches: single functions paired with target assembly, compiler and flags, then edit C until the compiled output matches. It shows a live diff and score and supports many console toolchains.
**Usage:** "I put the stubborn function on decomp.me; someone found the matching loop shape overnight."
**Related:** scratch (decomp scratch), objdiff, decomp-permuter, asm-differ
**Plain:** A free website where people work together to rewrite small pieces of old games as source code, with a score showing how close each attempt matches the original.
**Simple:** Like a shared online puzzle board where anyone can try to fit the last piece, and a meter shows how close they are.

### shiftable disassembly (reassemblable disassembly)
**Meaning:** A complete disassembly of a binary with symbolic labels in place of hard-coded addresses, so it reassembles into the identical binary and still works when code or data is inserted and everything shifts. It is the base of many ROM hacking and decompilation projects.
**Usage:** "Once the disassembly was shiftable we could finally add code without breaking every pointer."
**Related:** disassembler, symbol_addrs, ROM hacking, binary splitting
**Plain:** A readable listing of a whole program's instructions, written with names instead of fixed positions, so it can be edited and rebuilt without breaking.
**Simple:** Like a document using cross-references such as 'see chapter 3' instead of page numbers, so adding pages never breaks the references.

### linker script reconstruction
**Meaning:** Recreating a linker script that places each recovered section and object file at its original address and order, so a rebuilt decompilation produces a binary laid out exactly like the original. It is often generated by splitting tools.
**Usage:** "The rebuilt ROM is shifted by 0x40 because the linker script reconstruction missed an alignment."
**Related:** linker script, binary splitting, splat (binary splitter), map file
**Plain:** Rebuilding the instructions that tell the build tools where each piece of a program goes, so the rebuilt program is laid out exactly like the original.
**Simple:** Like recreating a seating chart so every guest at a reunion dinner sits exactly where they sat the first time.

### objdiff
**Meaning:** An open-source tool for decompilation projects that compares object files from the original and rebuilt code, showing per-function and per-section diffs and match percentages. It rebuilds automatically on change and reports overall project progress.
**Usage:** "objdiff shows the function at 98 percent; only one register allocation differs now."
**Related:** asm-differ, decomp.me, decompilation (decomp), object file (.o/.obj)
**Plain:** A free tool that shows, side by side, where rebuilt game code still differs from the original and how close each piece is to matching.
**Simple:** Like a spot-the-difference app that highlights every mismatch between two near-identical pictures and gives a similarity score.

### original compiler (period-accurate compiler)
**Meaning:** The exact historical compiler version used to build a target binary, such as IDO for many Nintendo 64 games or Metrowerks CodeWarrior for GameCube and Wii, run natively or under emulation. Matching decompilations need it because modern compilers emit different code.
**Usage:** "Install the old IDO binaries through the recompiled wrapper; modern GCC will never match this code."
**Related:** compiler flag matching, decomp.me, scratch (decomp scratch), decompilation (decomp)
**Plain:** The same old program-building tool the game makers used decades ago. Rebuilding with anything newer produces slightly different machine code.
**Simple:** Like using the same vintage printing press to reproduce an old poster, because a modern printer leaves subtle differences.

### ROM hacking
**Meaning:** Modifying a game's ROM image directly, editing its code, data, text or graphics to fix bugs, translate it or create new content. It ranges from hex edits to full patch frameworks, and results are usually distributed as patch files rather than ROMs.
**Usage:** "The fan translation is distributed as a patch, because ROM hacking communities never share the ROM itself."
**Related:** ROM image, hex editor (hex editing), shiftable disassembly, binary patching
**Plain:** Changing an old game by editing its data file directly, for example to translate its text, fix bugs or add new levels.
**Simple:** Like altering a printed board game by repainting squares and rewriting cards instead of designing a new game.

### asm-differ
**Meaning:** An open-source script used in matching decompilation that disassembles a function from the original binary and from the rebuilt code and shows them side by side, highlighting differing instructions, registers and offsets. It can watch files and refresh on every rebuild.
**Usage:** "Keep asm-differ running in watch mode while you tweak the loop."
**Related:** objdiff, decomp.me, decomp-permuter, disassembler
**Plain:** A free tool that lines up the original game's instructions next to the rebuilt ones and highlights every difference.
**Simple:** Like overlaying a tracing on the original drawing and seeing exactly which lines do not line up.

### decomp-permuter
**Meaning:** An open-source tool that repeatedly applies random semantics-preserving mutations to a decompiled C function, compiles each variant and scores it against the target assembly. It helps find code shapes that make stubborn functions match.
**Usage:** "Let the decomp-permuter run overnight; it often finds the odd temp variable that fixes register allocation."
**Related:** asm-differ, scratch (decomp scratch), decomp.me, compiler flag matching
**Plain:** A free tool that tries thousands of small rewrites of a piece of code, automatically checking which version builds closest to the original game.
**Simple:** Like trying every possible arrangement of a few puzzle pieces automatically until one fits exactly.

### INCLUDE_ASM (GLOBAL_ASM)
**Meaning:** Macros used in decompilation projects that include a function's original assembly in a C file until it has been decompiled. The project builds and matches from day one, and functions are replaced with C one at a time.
**Usage:** "Delete the INCLUDE_ASM line once your C version of the function matches."
**Related:** splat (binary splitter), decompilation, assembler, binary splitting
**Plain:** A placeholder that drops the original machine instructions into a source file where readable code has not been written yet. The project still builds while work continues.
**Simple:** Like taping the original printed page into a handwritten copy of a book until you get round to rewriting that page.

### m2c (mips_to_c)
**Meaning:** An open-source decompiler that turns the MIPS or PowerPC assembly of a single function into a rough C draft. Its output is a starting point for matching decompilation and is then edited by hand until it compiles to identical code.
**Usage:** "Run m2c on the function for a first draft, then fix the types and loop shape."
**Related:** decompiler, decomp.me, scratch (decomp scratch), MIPS
**Plain:** A free tool that turns one function's raw machine instructions into a first rough draft of readable code, which people then polish.
**Simple:** Like machine translation giving you a clumsy first draft of a letter that you then rewrite to sound right.

### RetDec
**Meaning:** An open-source retargetable decompiler originally developed by Avast that lifts binaries for several architectures and executable formats into LLVM IR and produces C-like output. It runs standalone or as a plugin for other analysis tools.
**Usage:** "RetDec gave us readable C for the MIPS firmware where our main decompiler had no support."
**Related:** decompiler, lifting to LLVM IR, Ghidra, rev.ng
**Plain:** A free tool that reads finished programs for various kinds of chips and turns them back into code that people can read.
**Simple:** Like a tool that turns a baked cake back into an approximate recipe you can read.

### scratch (decomp scratch)
**Meaning:** In matching decompilation, a shareable workspace for one function containing the target assembly, the compiler and flags, and the current C attempt with its match score. Scratches let others pick up and improve hard functions.
**Usage:** "Post a scratch for that function, I want to try a different switch layout."
**Related:** decomp.me, original compiler, asm-differ, decomp-permuter
**Plain:** A shared workspace for rewriting one small piece of an old game as readable code, with everything needed to check how close the attempt matches.
**Simple:** Like a shared crossword page with your partial answers, so a friend can pick it up and finish it.

### splat (binary splitter)
**Meaning:** An open-source tool for decompilation projects that splits a ROM or executable into assembly, data and asset files according to a YAML configuration, and generates the matching linker script. It bootstraps projects that rebuild byte-identically from the start.
**Usage:** "Add the new segment to the splat YAML and rerun it to regenerate the asm and linker script."
**Related:** binary splitting, symbol_addrs, INCLUDE_ASM, linker script reconstruction
**Plain:** A free tool that cuts an old game's file into many organised pieces, code, data and graphics, so a team can start rebuilding it as source code.
**Simple:** Like a sorting machine that splits a mixed box of mail into neatly labelled piles.

### symbol_addrs (symbol address file)
**Meaning:** A plain-text file in decompilation projects that maps known addresses to function and variable names, sometimes with types or sizes. Splitting tools and the linker use it so code refers to names rather than raw addresses.
**Usage:** "Add the function name to symbol_addrs.txt so splat labels every call to it."
**Related:** symbol table, splat (binary splitter), map file, shiftable disassembly
**Plain:** A list that gives names to the numbered locations inside an old program, so tools can show 'drawPlayer' instead of a meaningless number.
**Simple:** Like a contact list that turns phone numbers into names on your screen.

### TU boundary recovery (translation unit boundary recovery)
**Meaning:** Identifying where code and data from one original source file end and the next begin in a compiled binary, using clues such as alignment padding, string and data ordering, and static function placement. Correct boundaries let decompilations mirror the original file layout.
**Usage:** "Those padding bytes after the function suggest a TU boundary, so the next function starts a new file."
**Related:** translation unit (compilation unit), binary splitting, linker script reconstruction, decompilation (decomp)
**Plain:** Working out where each original source file's contents start and stop inside a finished program, so the rebuilt project can be organised the same way.
**Simple:** Like spotting chapter breaks in a book with no headings by noticing blank pages and changes in tone.

### context file (decomp context, ctx.c)
**Meaning:** A preprocessed file with all types, macros and declarations one function needs, passed to a decompiler or an online matching tool. A wrong type in the context leads to misleading output even if the assembly was read correctly.
**Usage:** "Regenerate the context file, because the struct has two new fields since yesterday."
**Related:** m2c, decomp.me, scratch, common type database
**Plain:** A collection of background information that a decompiler needs to interpret one function correctly.
**Simple:** The cast list handed to someone who is asked to read a single page from the middle of a novel.

### regswap (register swap)
**Meaning:** A mismatch in matching decompilation where the instructions are right but the compiler chose different registers. Typical causes are a different order of declarations, a missing temporary variable or an inlined function.
**Usage:** "Only a regswap is left; try declaring the counter before the pointer."
**Related:** register allocation reconstruction, decomp-permuter, stack swap, matching percentage
**Plain:** The rebuilt function does the same steps but keeps its numbers in different storage places than the original.
**Simple:** Setting the table correctly, except that the fork and spoon changed places.

### stack swap (stack slot mismatch)
**Meaning:** A mismatch in matching decompilation where local variables lie at different stack offsets than in the original. It often points to the declaration order, an unused variable or a different structure size.
**Usage:** "The stack swap disappeared once the unused matrix was declared again."
**Related:** regswap, stack frame layout, local variable naming, decomp-permuter
**Plain:** Two temporary values are stored in each other's place compared with the original program.
**Simple:** The right suitcases in the car boot, but packed in the wrong order.

### fake match (fakematch)
**Meaning:** Code that compiles to identical bytes but is clearly not what the original author wrote, for example with meaningless temporaries or loops that run once. Projects mark such places so that they can be replaced by a plausible version later.
**Usage:** "It matches, but the do-while around the assignment is a fake match, so leave a note."
**Related:** byte matching, acceptable divergence, decomp-permuter, regswap
**Plain:** The result is right, but the way to it is an odd trick rather than the original solution.
**Simple:** Getting the correct answer in a maths test by adding two mistakes that cancel out.

### small data area (SDA, .sdata, gp-relative data)
**Meaning:** A region for small global variables that code reaches with a short offset from a fixed register, common on PowerPC and MIPS. In decompilation the wrong size limit or section moves variables and changes the instructions.
**Usage:** "This load is relative to r13, so the variable belongs in the small data area."
**Related:** data symbol recovery, compiler flag matching, linker script reconstruction
**Plain:** A quickly reachable place for small, frequently used values of a program.
**Simple:** The kitchen drawer by the stove: small things in there are one grab away.

### BSS ordering (bss reordering problem)
**Meaning:** The problem that uninitialised global variables must end up in the same order as in the original binary. Some old compilers order them by internal hash or symbol number, so an unrelated new declaration can break an already matching file.
**Usage:** "Adding that header changed the BSS ordering, and now three files no longer match."
**Related:** matching percentage, original compiler, data symbol recovery, small data area
**Plain:** The memory places of empty variables must lie in exactly the same order as in the original program.
**Simple:** Adding one guest to the list and finding that the whole seating plan has shifted.

### rodata migration (data migration in decompilation)
**Meaning:** Moving constants, strings and jump tables, and likewise other variables, from extracted assembly into the C file that owns them. Only then can the file be linked completely from source, and the ownership reveals the original file boundaries.
**Usage:** "The functions match, but the rodata migration is missing, so the file still links the assembly."
**Related:** TU boundary recovery, jump table recovery, shiftability, splat
**Plain:** Assigning loose data to the source file it originally belonged to.
**Simple:** Returning the loose photos from a box to the albums they fell out of.

### decomp-toolkit (dtk)
**Meaning:** An open-source toolkit for matching decompilation of GameCube and Wii games. It analyses the executable and its modules, recognises known library functions, splits the binary into relocatable objects and generates what is needed to link it again.
**Usage:** "Let decomp-toolkit split the file at the new boundary and check the hash."
**Related:** binary splitting, objdiff, CodeWarrior compiler, relocatable module
**Plain:** A tool that takes GameCube and Wii programs apart into pieces that can be rebuilt one by one.
**Simple:** A workshop that dismantles a clock, labels every part and can reassemble it at any time.

### CodeWarrior compiler (Metrowerks, mwcc)
**Meaning:** The Metrowerks compiler family used for many GameCube, Wii, Nintendo DS and PlayStation-era games. Matching projects need the exact version and flags, because inlining and register choice differ between releases.
**Usage:** "Switch the file to the older CodeWarrior compiler; the newer one unrolls this loop."
**Related:** original compiler, compiler version pinning, compiler flag matching, IDO compiler
**Plain:** The program many studios used around the year 2000 to turn source code into console games.
**Simple:** Finding the same oven model a bakery used in 2002 to get exactly the same crust.

### IDO compiler (IRIX Development Option)
**Meaning:** The Silicon Graphics C compiler for IRIX, used for many Nintendo 64 games. Decompilation projects run it on modern systems with the help of static recompilation, since its output is needed for byte-identical matches.
**Usage:** "That unrolling pattern is typical of the IDO compiler at -O2."
**Related:** original compiler, CodeWarrior compiler, compiler archaeology, N64Recomp
**Plain:** A compiler from Silicon Graphics workstations with which many Nintendo 64 games were built.
**Simple:** An antique printing press kept running because only it leaves exactly those marks on the paper.

### relocatable module (REL, runtime-loaded code module)
**Meaning:** A piece of code and data that a console game loads during play and adjusts to its memory address, such as REL files on the GameCube. Each module has its own sections, relocations and symbol names, which decompilation tools must handle separately.
**Usage:** "The minigames are relocatable modules, so each one gets its own split file."
**Related:** code overlays, relocation, decomp-toolkit, dynamic linking
**Plain:** A part of the game that is loaded only when it is needed.
**Simple:** Stage sets that are rolled in for one scene and make room again afterwards.

### RSP microcode (N64 microcode, ucode)
**Meaning:** Programs for the Nintendo 64's vector coprocessor, which process geometry and audio and define the format of the display lists. A port must know which variant a game uses, and it either recompiles or replaces it.
**Usage:** "This game ships its own RSP microcode, so the standard display list parser fails."
**Related:** display list, HLE, N64Recomp, RT64
**Plain:** Small programs for a helper chip in the Nintendo 64 that prepare graphics and sound.
**Simple:** A kitchen helper trained in one chef's private shorthand: an order slip from another kitchen means nothing without that training.

### libultra (N64 OS library, ultralib)
**Meaning:** Nintendo's original library for Nintendo 64 games, with threads, messages, controller access and graphics setup, linked statically into each game. Decompilers recognise its functions by signature, and ports replace it with a modern implementation.
**Usage:** "Those forty functions are libultra, so match them against the known version instead of decompiling them."
**Related:** RSP microcode, function signature recovery, libdragon, recompilation runtime
**Plain:** The basic toolkit from Nintendo that is built into almost every Nintendo 64 game.
**Simple:** The same standard screws in every piece of furniture: recognise them once and you know them everywhere.

### AI-assisted decompilation (LLM decompilation, agentic decompilation)
**Meaning:** Letting a language model propose source code for assembly and refine it in a loop with the original compiler and a diff tool. The byte comparison catches wrong code, but readable names, plausible types and fake matches still need human review.
**Usage:** "AI-assisted decompilation clears the small functions; people review the structs."
**Related:** decompilation, byte matching, fake match, decomp-permuter
**Plain:** A language model suggests program code, and a tool checks whether it exactly matches the original.
**Simple:** A keen apprentice cutting key after key while the lock itself decides which one fits.

### decompiler
**Meaning:** A tool that reconstructs C-like source code from machine code. In porting it gives a starting point that people then rename, retype and fix until it compiles, behaves correctly or matches the original binary.
**Usage:** "The decompiler output is a decent first draft, but the types are all guesses."
**Related:** disassembler, matching decompilation, Ghidra, decompilation project
**Plain:** A tool that turns a finished program back into something close to readable code.
**Simple:** Working out a recipe from a finished dish: you get the likely steps, but not the cook's own notes.

### decompilation project (decomp project)
**Meaning:** A shared effort to rebuild readable source code for a released program, usually a game, from its compiled binary. Contributors work function by function in a repository, and a progress figure shows how much has been recovered. Users normally have to supply their own copy of the original for the game data.
**Usage:** "The decomp project only has the player code done so far, so a port is still a long way off."
**Related:** byte matching (byte-identical matching), disassembly (asm dump), porting (port), source code leak
**Plain:** A group of volunteers works backwards from a finished program to write code that people can read again, one small piece at a time.
**Simple:** Like neighbors rebuilding the plans of an old clock tower by measuring every gear, each person taking one floor.

### reverse engineering
**Meaning:** Working out how finished software behaves and is built when its source code is not available, by reading machine code, watching it run and studying its data files. In porting, it produces the knowledge needed to replace the original hardware and libraries.
**Usage:** "Nobody documented the level format, so reverse engineering it was the first month of the port."
**Related:** disassembly (asm dump), Ghidra, decompilation project (decomp project)
**Plain:** Figuring out how a program works by examining it from the outside and the inside, without having the original instructions its authors wrote.
**Simple:** Taking apart a toy that has no manual to learn which spring makes the arm move.

### assembly language
**Meaning:** A text form of machine code where each line is usually one processor instruction, with names for operations and registers. Decompilers and porters read it because it is the most faithful view of what the original program does on its processor.
**Usage:** "The pseudocode looks odd here, so check the assembly language to see what it actually loads."
**Related:** disassembly (asm dump), machine code, register, instruction set
**Plain:** Assembly is a very detailed, low-level way of writing a program, where every line is one tiny step the processor carries out.
**Simple:** Instead of "make tea", it says: lift kettle, open tap, count to five, close tap, press switch.

### disassembly (asm dump)
**Meaning:** The original binary turned back into assembly text, split into files and labeled. Many decompilation repositories start this way, build back to the original file, and then replace the assembly with source one function at a time.
**Usage:** "The first commit is just the disassembly, and it already builds a byte-identical ROM."
**Related:** assembly language, byte matching (byte-identical matching), Ghidra
**Plain:** A tool translates the program file back into readable low-level steps. It is a starting point, still far from the code people originally wrote.
**Simple:** Like typing out a recording of music note by note before anyone writes a proper score with parts and titles.

### Ghidra
**Meaning:** A free, open-source software analysis suite published by the US National Security Agency, with a disassembler and a decompiler for many processors. Decomp and porting work uses it to explore a binary, name functions, define data types and get first-draft C code.
**Usage:** "Load the ELF into Ghidra and fix the struct types first, then the decompiled output gets much easier to read."
**Related:** IDA Pro, disassembly (asm dump), reverse engineering
**Plain:** Ghidra is a free program for looking inside other programs. It shows their low-level steps and guesses what the readable code might have been.
**Simple:** Like an X-ray viewer for software, which shows the skeleton and lets you stick name labels on the bones.

### IDA Pro
**Meaning:** A commercial interactive disassembler with decompiler add-ons, long used to analyze binaries. Porters use it to map functions and data, record names and types in a database, and read pseudocode while recovering how a program works.
**Usage:** "I renamed the render functions in IDA Pro and exported the symbol list for the port."
**Related:** Ghidra, disassembly (asm dump), reverse engineering
**Plain:** A paid program that experts use to examine software without its source code and to write down what each part does.
**Simple:** Like a detective's case board for one program, where every clue gets pinned, named and connected.

### permuter score
**Meaning:** A number that a code permuter gives each variant of a function, measuring how far its compiled assembly is from the target. Lower is better and zero means a match, so the tool keeps mutating the most promising versions.
**Usage:** "The permuter score dropped from a few hundred to 20 overnight, so the last difference is probably one register."
**Related:** byte matching (byte-identical matching), code generation quirk (codegen quirk), instruction reorder (scheduling difference)
**Plain:** A program tries many small rewrites of some code and gives each a distance score. Zero means the result is exactly like the original.
**Simple:** Like the hot and cold game: the number tells you whether your last change brought you closer.

### instruction reorder (scheduling difference)
**Meaning:** A mismatch where the compiled function contains the right instructions in a different order from the original. It usually points to statement order, temporary variables, aliasing or compiler settings that differ from what the original developers had.
**Usage:** "It's only an instruction reorder, try computing the speed before you store the position."
**Related:** byte matching (byte-identical matching), code generation quirk (codegen quirk), permuter score
**Plain:** The rewritten code does the right steps, but the compiler put some of them in another sequence, so the files are not identical.
**Simple:** You put on the left sock then the right one, the original did right then left. Same result, different order.

### code generation quirk (codegen quirk)
**Meaning:** A habit of a particular compiler version that turns a certain source pattern into unusual instructions. Matching work has to discover which way of writing the code triggers it, such as a specific loop form or an extra temporary variable.
**Usage:** "This compiler has a codegen quirk where a ternary uses a different register than an if statement."
**Related:** byte matching (byte-identical matching), instruction reorder (scheduling difference), permuter score
**Plain:** Each translator from code to machine steps has its own peculiar habits. To copy a program exactly, you must write code that brings out the same ones.
**Simple:** Like a particular typewriter whose letter e sits a bit low. A perfect copy needs that same machine and the same keys.

### inline function recovery
**Meaning:** Recognizing that a stretch of repeated instructions was originally a small function the compiler pasted into its callers, and writing it back as one. It makes the source cleaner and is often needed before the callers will match.
**Usage:** "That clamp shows up in forty places, so inline function recovery turns it into one helper."
**Related:** macro recovery, duplicate function detection, byte matching (byte-identical matching)
**Plain:** The compiler often copies a small piece of code into every spot that uses it. Recovery means spotting the copies and giving the piece its own name again.
**Simple:** Finding the same paragraph written into ten letters and realizing it came from one template.

### macro recovery
**Meaning:** Identifying repeated code that was most likely written as a preprocessor macro in the original C, such as the calls that build graphics command lists, and restoring the macro. The source becomes readable while compiling to the same instructions.
**Usage:** "After macro recovery, those twenty lines of bit shifting became one display list command."
**Related:** inline function recovery, Fast3D and F3DEX2, byte matching (byte-identical matching)
**Plain:** Programmers often use a short word that the compiler expands into a long chunk of code. Decompilers work out the short word again.
**Simple:** Seeing "with best regards from the whole team" spelled out everywhere and guessing there was a keyboard shortcut for it.

### weak function ordering
**Meaning:** The order in which inline and template functions appear inside an object file. Compilers emit them as weak symbols when first needed, so the includes, declarations and use order in the source must be arranged to reproduce the original layout.
**Usage:** "Every function matches but the file still differs, it's weak function ordering from that header."
**Related:** byte matching (byte-identical matching), decompiling C++ versus C, static initializer (sinit function)
**Plain:** Some small helper pieces end up in the program in an order set by when the compiler first meets them. An exact copy needs the same order.
**Simple:** Guests are seated in the order they are first mentioned. Change the order of the stories and the seating changes.

### string pooling (merged literals)
**Meaning:** A compiler or linker optimization that stores identical strings or constants only once and lets all users share the copy. It changes where data sits and how code addresses it, so matching builds need the same setting and the same order of literals.
**Usage:** "Turn string pooling on for this file, the original loads both messages from one base address."
**Related:** byte matching (byte-identical matching), code generation quirk (codegen quirk), padding and nop alignment
**Plain:** If the same text appears several times, the compiler keeps one copy. Rebuilding the program exactly means doing the same merging.
**Simple:** One printed timetable on the wall that everyone reads, instead of a copy on every desk.

### static initializer (sinit function)
**Meaning:** A function the compiler generates to set up global C++ objects before the main program starts. Decompilers often see it named with a sinit prefix, and it shows which global objects a source file declares and in what order.
**Usage:** "The static initializer constructs three timers, so this file must declare three globals in that order."
**Related:** decompiling C++ versus C, weak function ordering, byte matching (byte-identical matching)
**Plain:** Some things in a program must be prepared before it really starts. The compiler writes a hidden setup routine for them.
**Simple:** Like staff arranging chairs before the doors open. Nobody ordered it out loud, but it always happens first.

### debug build leak (unstripped build)
**Meaning:** A development version that reached the public with symbols, debug text or less optimized code still inside. Decompilers can learn real function names and structures from it and apply them to the retail version, though projects differ on whether using it is acceptable.
**Usage:** "An unstripped build of the prototype gave us names for half the physics code."
**Related:** symbol map leak in release (shipped map file), assert strings, source code leak
**Plain:** A test version of a program that was never meant to get out still carries helpful labels. Those labels explain what many parts do.
**Simple:** Like finding a furniture prototype with the designer's pencil notes still on every board.

### source code leak
**Meaning:** Original source code published without the owner's permission, for example after a break-in. Decompilation and port projects usually forbid contributors from reading or copying it, because tainted code invites legal claims against the whole project.
**Usage:** "If you've looked at the source code leak, please don't contribute to the engine parts."
**Related:** decompilation project (decomp project), copyright in porting, DMCA takedown
**Plain:** The company's private program text gets out illegally. Careful volunteer projects stay away from it so their own work remains clean.
**Simple:** Like a stolen exam answer sheet: even a peek makes people doubt that your answers are your own.

### symbol map leak in release (shipped map file)
**Meaning:** A linker map file or symbol table accidentally included with a released product, listing function and variable names with their addresses or sizes. It gives a decomp project authentic names and the boundaries between source files.
**Usage:** "Someone found a shipped map file on the disc, so now we know what every source file was called."
**Related:** debug build leak (unstripped build), assert strings, disassembly (asm dump)
**Plain:** A list that names the parts of a program was packed in by mistake. It helps people understand what is where.
**Simple:** Like a sealed box that accidentally includes the factory's parts list with every screw labeled.

### assert strings
**Meaning:** Error messages left in a binary by internal checks, often containing the source file name, line number or tested expression. Decompilers use them to name files and functions and to learn variable names the original developers used.
**Usage:** "One of the assert strings says actor.cpp, so that whole block belongs in that file."
**Related:** symbol map leak in release (shipped map file), debug build leak (unstripped build), reverse engineering
**Plain:** Programs often contain warning texts for their developers. Those texts accidentally reveal how the original code was named and organized.
**Simple:** A note inside a machine saying "check the left drive belt" tells you what that rubber loop is called.

### unused code (cut content)
**Meaning:** Functions, levels or assets that are present in a released program but never reached during normal play. Decomp projects still have to recover them to rebuild the binary, and ports sometimes restore them as optional extras.
**Usage:** "There's unused code for a second boss, keep it in the source but don't enable it by default."
**Related:** decompilation project (decomp project), byte matching (byte-identical matching), enhanced port
**Plain:** Finished programs often carry leftovers that were dropped before release. People studying the program find them.
**Simple:** Like a house with a door that was plastered over but is still inside the wall.

### duplicate function detection
**Meaning:** Finding functions that are identical or nearly identical, within one binary or across related games, by comparing their instructions. Once one copy is matched, the same source can be applied to the others.
**Usage:** "Duplicate function detection found sixty copies of the same actor destructor, so that was an easy afternoon."
**Related:** byte matching (byte-identical matching), inline function recovery, disassembly (asm dump)
**Plain:** A tool looks for pieces of a program that are the same. Solving one of them then solves all its twins.
**Simple:** Spotting that many puzzles in a book are identical, so you solve one and copy the answer.

### region and revision differences (version differences)
**Meaning:** Code and data that differ between regional releases and later reprints of the same program. A single source tree handles them with conditional compilation, so each version can be built and checked against its own original.
**Usage:** "The later revision fixes that item bug, so wrap it in a version check to keep both builds matching."
**Related:** matching check (make compare), region lock (region coding, NTSC and PAL versions), preprocessor maze (ifdef hell)
**Plain:** The same game was often released several times with small changes. One set of code is written so it can recreate each of them.
**Simple:** One recipe card with side notes such as "for the holiday batch, add cinnamon".

### decompiling C++ versus C
**Meaning:** C++ binaries are harder to recover than C because classes, inheritance, virtual tables, templates and exception data leave much structure only implied. Decompilers have to rebuild the class layout and hierarchy before the function code makes sense.
**Usage:** "It's a C++ game, so plan time for the vtables before anyone tries to match functions."
**Related:** weak function ordering, static initializer (sinit function), inline function recovery
**Plain:** Some programming languages organize code in layered families of objects. Most of that organization disappears in the finished program and must be guessed.
**Simple:** Rebuilding a family tree from a crowd photo is harder than just counting the people in it.

### portable decompilation (PC port from decomp)
**Meaning:** A version of decompiled source changed to run natively on modern systems, with console graphics, sound, input and memory assumptions replaced. It gives up byte matching in exchange for portability, higher resolutions and other improvements.
**Usage:** "Once the decomp hit full matching, someone started a portable decompilation that runs on Linux."
**Related:** decompilation project (decomp project), porting (port), enhanced port, hardware-dependent code (hardware register access)
**Plain:** Recovered code is adjusted so the old game runs directly on today's computers, without imitating the old machine.
**Simple:** Taking the recovered plans of an old house and building it again with modern plumbing and wiring.

### loop unrolling artifact
**Meaning:** A run of repeated instruction blocks produced because the compiler unrolled a loop to save branch overhead, often with a small extra loop for leftover items. A decompiler has to fold it back into the original short loop.
**Usage:** "Don't write those eight copies by hand, it's a loop unrolling artifact."
**Related:** code generation quirk (codegen quirk), inline function recovery, byte matching (byte-identical matching)
**Plain:** To run faster, the compiler may write a repeated step out several times. The person recovering the code must see that it was one instruction to repeat.
**Simple:** A note saying "clap, clap, clap, clap" that the composer originally wrote as "clap four times".

### magic division constant
**Meaning:** A large, odd-looking number that a compiler multiplies by, followed by shifts, to replace a slower division by a fixed value. Decompilers recognize the pattern and restore the plain division in the source.
**Usage:** "That magic division constant is just a divide by 10, write it that way."
**Related:** code generation quirk (codegen quirk), sign-extension pattern, assembly language
**Plain:** Dividing is slow for a processor, so the compiler swaps in a multiplication trick. The strange number is really an ordinary division in disguise.
**Simple:** Taking a fifth of a price by doubling it and moving the decimal point. Same answer, easier steps.

### sign-extension pattern
**Meaning:** Instructions that copy the sign bit of an 8-bit or 16-bit value into the upper bits of a register. Their presence or absence tells a decompiler whether a variable was a small signed type, an unsigned type or a full-width integer.
**Usage:** "See the sign-extension pattern after the load? That field is a signed 16-bit value, not an int."
**Related:** assembly language, byte matching (byte-identical matching), code generation quirk (codegen quirk)
**Plain:** When a small number is placed in a bigger box, extra steps keep a minus sign intact. Those steps reveal what kind of number it was.
**Simple:** Rewriting a short debt slip on a bigger form and making sure the minus sign comes along.

### volatile access pattern
**Meaning:** A value that the code reloads from memory or rewrites every time, even though it could have stayed in a register. It suggests the original variable was declared volatile, often because hardware or an interrupt can change it.
**Usage:** "It reads the flag on every pass of the loop, classic volatile access pattern."
**Related:** busy loop on hardware (polling loop), hardware-dependent code (hardware register access), byte matching (byte-identical matching)
**Plain:** The program keeps checking the original value again without trusting its memory of it. That hints that something outside can change it at any time.
**Simple:** Looking at the oven itself every time instead of relying on what you saw a minute ago.

### padding and nop alignment
**Meaning:** Filler bytes or do-nothing instructions placed between functions and data so each starts on a required address boundary. A matching build must reproduce them, and unusual gaps can reveal where one source file ended and the next began.
**Usage:** "The last difference is eight bytes of padding between two files, fix the alignment in the linker script."
**Related:** matching check (make compare), linker script, string pooling (merged literals)
**Plain:** Programs contain empty spacers so that parts begin at tidy positions. An exact copy needs the same spacers.
**Simple:** Blank half pages that let every chapter of a book start on a right-hand page.
