### instruction selection
**Meaning:** The backend phase that maps IR operations onto target machine instructions, usually by pattern matching against instruction templates.
**Usage:** "instruction selection turned the compare-and-branch into a single fused instruction."
**Related:** instruction matching, DAG isel, target description
**Plain:** The compiler step that maps each operation in its internal code onto the target processor's instructions, usually by matching patterns against instruction templates.
**Simple:** The compiler sees 'compare two numbers, then jump'. The processor has one instruction doing both, so the compiler picks it instead of two.

### instruction selection DAG (ISel DAG)
**Meaning:** A DAG of IR-derived nodes that instruction selection covers with target instruction patterns.
**Usage:** "the ISel DAG already folded the load into the addressing mode."
**Related:** pattern matching, legalization, instruction selection
**Plain:** A graph of operations built from the compiler's internal code. The compiler covers its nodes with target instruction patterns, so groups of nodes become machine instructions.
**Simple:** Steps 'fetch a number' and 'add it' are drawn as linked boxes. One instruction can cover both boxes, so the compiler uses it.

### selection DAG legalization
**Meaning:** Rewriting DAG nodes whose types or operations the target does not support into supported forms before selection.
**Usage:** "legalization split the 128-bit add into two 64-bit adds."
**Related:** instruction selection, type legalization, lowering
**Plain:** Before choosing instructions, the compiler rewrites operations or types the processor doesn't support into supported ones. For example, a 128-bit add becomes two 64-bit adds.
**Simple:** A calculator shows only 8 digits, but you must add two 16-digit numbers. You add the halves separately, so each step fits.

### pattern matching (instruction patterns)
**Meaning:** Matching DAG fragments or IR trees against declarative templates that describe applicable instructions.
**Usage:** "add the pattern for the multiply-with-wrap form."
**Related:** DAG isel, tablegen, instruction selection
**Plain:** The compiler compares small pieces of its internal code with templates that describe available instructions. When a piece fits a template, it is replaced by that instruction.
**Simple:** A stamp shaped like 'multiply then add' fits one piece of your formula. When it matches, the compiler swaps that piece for one instruction.

### instruction encoding
**Meaning:** Turning a selected machine instruction into its bit-level representation for the target ISA.
**Usage:** "the encoder packed the immediate into the low bits."
**Related:** machine code emission, assembler, ISA
**Plain:** A compiler changes a machine instruction into a specific bit pattern that the computer's processor can understand and execute.
**Simple:** The compiler turns a command like 'add 5' into a unique number that the computer's brain reads as adding five.

### addressing mode
**Meaning:** A target-supported way of forming a memory operand, such as base plus scaled index plus displacement.
**Usage:** "fold the constant offset into the addressing mode."
**Related:** instruction selection, load/store, immediates
**Plain:** A method a computer uses to find data in memory by combining a starting point with other values. It helps locate data in different ways depending on the program's needs.
**Simple:** You look for a book on a shelf by starting at the first book and counting forward or backward to find the right one.

### load/store architecture
**Meaning:** An ISA style where memory operands appear only in explicit load and store instructions.
**Usage:** "RISC targets use a load/store architecture, so arithmetic stays in registers."
**Related:** RISC, addressing mode, register
**Plain:** A processor design where data must be moved to and from memory using specific load and store commands, keeping calculations in temporary storage.
**Simple:** You move blocks from a box to a table to add them, then put the result back in the box.

### register allocation
**Meaning:** Assigning program values to physical CPU registers for their live ranges, spilling to memory where necessary.
**Usage:** "register allocation ran out of registers and spilled the accumulator."
**Related:** register pressure, spilling, live range
**Plain:** A compiler decides which program variables to keep in fast CPU storage and which to move to slower memory when there are not enough registers.
**Simple:** The compiler tries to keep the most-used numbers in the calculator's memory, but if there are too many, it writes some to paper instead.

### graph coloring allocation
**Meaning:** A register allocator that models interference between values as a graph and colors it with available registers.
**Usage:** "the graph coloring allocator found a color for every virtual register."
**Related:** interference graph, coloring, spill cost
**Plain:** A compiler uses a graph to track which values can't share the same register. It then assigns registers to each value, making sure no conflicting values use the same one.
**Simple:** Three friends need desks. Two who work at the same time can't share a desk, so you draw a line between them and give them different desks.

### linear scan allocation
**Meaning:** A faster register allocation method that walks live intervals in order, favored by JIT compilers.
**Usage:** "the JIT uses linear scan for its compile-time budget."
**Related:** live interval, JIT, register allocation
**Plain:** A fast way to assign registers: the compiler scans values once in order, giving each a register for the span it is in use. JIT compilers, which compile as a program runs, favor it.
**Simple:** You walk down a task list once, in order, handing each task a free desk as it starts. Passing the list only once keeps it quick.

### virtual register
**Meaning:** A compiler-internal register identifier before allocation, not tied to a physical register.
**Usage:** "the virtual register got assigned to r8 after allocation."
**Related:** physical register, register allocation, SSA
**Plain:** A compiler uses a temporary placeholder for a value before deciding which real register to use. It helps organize data during processing.
**Simple:** You pack boxes in a warehouse, labeling each with a temporary tag. Later, you assign each tag to a specific shelf.

### physical register
**Meaning:** A real machine register from the target's register file.
**Usage:** "only sixteen physical registers are available in this mode."
**Related:** register file, ABI, register allocation
**Plain:** A physical register is a small storage unit inside a computer's processor that holds data during operations. It is part of the processor's limited set of registers.
**Simple:** A chef keeps a few ingredients on a small tray beside the stove. The stove can only work with what is on the tray.

### register class
**Meaning:** A subset of registers the target allows for particular operand kinds, such as general, vector, or predicate registers.
**Usage:** "the float value belongs to the vector register class."
**Related:** register allocation, instruction encoding, target description
**Plain:** A register class is a group of registers the processor allows for a certain kind of value, such as whole numbers, vectors, or true/false flags. A value must use a register from its class.
**Simple:** A mailroom has letter slots and parcel slots. A parcel only fits a parcel slot, so each kind of item must go in its matching group.

### live range
**Meaning:** The span of program points across which a value must be kept available.
**Usage:** "the live range crosses the loop backedge."
**Related:** liveness, register allocation, interference
**Plain:** A value needs to stay available from when it's created until it's no longer needed. This period is its live range.
**Simple:** You write a number into a box. Until you use it again later, you can't erase what's inside.

### live interval
**Meaning:** A representation of a live range, often used by linear scan allocators for ordering and splitting.
**Usage:** "the allocator splits the live interval at the call."
**Related:** linear scan, live range, splitting
**Plain:** A live interval records the span from when a value is first set to its last use, as a start and end point. Linear scan allocators sort and split these spans when assigning registers.
**Simple:** You mark a pencil's use as steps 2 to 5 on a timeline. Sorting these marks shows which tools overlap and need separate drawers.

### spill (spilling)
**Meaning:** Storing a value from a register to a stack slot and reloading it when registers are insufficient.
**Usage:** "the loop spilled four temporaries to the stack."
**Related:** spill slot, reload, register pressure
**Plain:** When a computer runs out of fast storage (registers), it moves some data to a slower area (stack) and gets it back when needed.
**Simple:** Your fast desk is full, so you put a notebook in a slow drawer. When you need it again, you fetch it.

### spill slot
**Meaning:** A stack location reserved to hold a spilled value.
**Usage:** "the allocator gave each spilled value its own spill slot."
**Related:** stack frame, spilling, frame layout
**Plain:** When a processor can't store a value in a register, it moves it to a special spot on the stack called a spill slot. This keeps the value safe until it's needed again.
**Simple:** Imagine a kitchen counter with no space. You put a dish in the sink (spill slot) to keep it safe while you clear the counter.

### reload
**Meaning:** Re-fetching a spilled value from its stack slot into a register before use.
**Usage:** "the reload sits right before the add."
**Related:** spilling, spill slot, register allocation
**Plain:** A computer moves a value from temporary storage back to a faster location before using it again.
**Simple:** The game needs a player's score. It gets it from a slow shelf, moves it to a fast drawer, then uses it.

### rematerialization
**Meaning:** Recomputing a value instead of spilling and reloading it, cheaper when the computation is simple.
**Usage:** "the allocator rematerialized the constant instead of spilling it."
**Related:** spilling, constant, register allocation
**Plain:** A compiler recalculates a value when it's easier than storing and retrieving it from memory, especially if the calculation is simple.
**Simple:** Instead of saving a number to a drawer and getting it back, the compiler just calculates it again quickly.

### register coalescing
**Meaning:** Merging two virtual registers connected by a copy so the copy can be eliminated.
**Usage:** "coalescing merged the source with the destination register."
**Related:** copy elimination, register allocation, phi
**Plain:** When one value is copied into another, the compiler can give both the same register. Then the copy instruction is no longer needed.
**Simple:** A game moves a ball from one box to another. The compiler uses the same box both times, so no move is needed.

### live range splitting
**Meaning:** Breaking a long live range into pieces around calls or cold regions to reduce register pressure.
**Usage:** "splitting the live range around the call lowered the pressure."
**Related:** live range, register pressure, register allocation
**Plain:** The compiler breaks a value's long live range, the stretch where it must be kept, into smaller pieces, for example around a function call. The value then holds a register only where it is used.
**Simple:** A tool sits unused during a long job. You put it in a drawer meanwhile, freeing desk space, and take it out afterward.

### interference graph
**Meaning:** A graph whose nodes are values and whose edges mean two values cannot share a register.
**Usage:** "the two temporaries interfere, so they cannot share a register."
**Related:** graph coloring allocation, liveness, register allocation
**Plain:** A compiler creates a graph to track which values need separate registers. If two values are connected, they can't use the same register at the same time.
**Simple:** Imagine coloring a map where connected regions can't share the same color. Each color is a register, and connected areas are values that need different registers.

### register pressure
**Meaning:** The number of live values simultaneously needing registers at a program point.
**Usage:** "register pressure peaks inside the inner loop."
**Related:** spilling, live range, register file
**Plain:** Register pressure is how many values a program needs to keep in the processor's fast storage slots (registers) at the same moment. When there are more values than slots, some must be moved to slower memory.
**Simple:** Your desk fits four papers. You're working on six at once, so you must put two in a far drawer and fetch them later.

### calling convention
**Meaning:** The agreed rule for passing arguments, returning values, and preserving registers across calls.
**Usage:** "the calling convention passes the first two arguments in registers."
**Related:** ABI, caller-saved, callee-saved
**Plain:** A calling convention is the agreed rule for how one function hands arguments to another, where the answer comes back, and which registers (the processor's tiny storage slots) must keep their values across the call.
**Simple:** You hand a coworker a form; the agreed rule says answers go in the left tray. So you find yours without asking.

### ABI (application binary interface)
**Meaning:** The full binary contract between compiled modules: calling convention, data layout, symbol naming, and stack rules.
**Usage:** "the library breaks ABI compatibility if it changes the struct layout."
**Related:** calling convention, data layout, symbol mangling
**Plain:** ABI defines how compiled code interacts with other compiled code. It includes rules for how functions are called, how data is arranged, and how symbols are named.
**Simple:** You build a puzzle piece that fits with others. If you change how the tabs and slots work, the whole puzzle breaks.

### caller-saved register
**Meaning:** A register a called function may freely clobber, so the caller saves it if the value is needed.
**Usage:** "the caller saved the loop counter around the call."
**Related:** callee-saved, calling convention, prologue
**Plain:** A caller-saved register is one a called function is free to overwrite. So if the calling function still needs that value afterward, it must save a copy first and restore it after the call.
**Simple:** You share a whiteboard with a roommate who may erase it. Before they use it, you copy your number onto paper, then read it back later.

### callee-saved register
**Meaning:** A register the called function must restore before returning, so the caller can keep values across calls.
**Usage:** "the prologue pushes the callee-saved registers it uses."
**Related:** caller-saved, prologue, calling convention
**Plain:** A callee-saved register is one a called function must leave unchanged for its caller. If the function wants to use it, it saves the old value first and restores it before returning.
**Simple:** You borrow your roommate's desk to work. You first note where their papers sit, then put them back, so they find everything unchanged.

### prologue
**Meaning:** The instructions at function entry that set up the stack frame and save registers.
**Usage:** "the prologue allocates the frame and spills the link register."
**Related:** epilogue, stack frame, callee-saved
**Plain:** A prologue is the code at the start of a function. It reserves space on the stack for the function's local data and saves registers the function must restore later.
**Simple:** Before cooking in a friend's kitchen, you clear counter space and box up their items, so you can work and later put things back.

### epilogue
**Meaning:** The instructions at function exit that restore registers, tear down the frame, and return.
**Usage:** "the epilogue restores the stack pointer and returns."
**Related:** prologue, return, stack frame
**Plain:** An epilogue is the code at the end of a function. It restores saved registers, removes the function's stack space, and then returns control to the caller.
**Simple:** Leaving a borrowed kitchen, you put the owner's items back and clear your counter space, then hand back the key so they can continue.

### stack frame
**Meaning:** The per-call area of the stack holding saved registers, spills, locals, and outgoing arguments.
**Usage:** "the stack frame is 96 bytes after alignment."
**Related:** prologue, spill slot, stack pointer
**Plain:** A stack frame is the block of stack memory a function gets for one call. It holds that call's local values, saved registers, and arguments for other calls, and is released when the call ends.
**Simple:** You start a worksheet and lay it on a pile. Finishing it, you lift it off, so the earlier worksheet is on top again.

### frame pointer
**Meaning:** A register that holds the base of the current stack frame, enabling stable addressing of locals. It makes stack unwinding simple, but optimized builds often omit it.
**Usage:** "with the frame pointer omitted, the debugger needs unwind tables to walk the stack."
**Related:** stack pointer, debug info, unwinding
**Plain:** A frame pointer is a register holding a fixed reference point for the current stack frame, so local variables are easy to find. Optimized code often leaves it out, so debuggers need extra tables to trace calls.
**Simple:** You tie a flag at camp and locate each item by distance from it. Without the flag, you need a separate map.

### red zone
**Meaning:** A small stack area below the stack pointer that leaf functions may use without adjusting the pointer.
**Usage:** "the leaf function stores its temporaries in the red zone."
**Related:** stack frame, stack pointer, leaf function
**Plain:** A small scratch area just past the end of the stack (the memory a function uses for temporary values). A function that calls no others may use it without first reserving the space.
**Simple:** A cook making one quick sandwich uses the empty edge of the counter without clearing a proper workspace first.

### leaf function
**Meaning:** A function that makes no calls, enabling special stack and register handling.
**Usage:** "the leaf function skips the frame entirely."
**Related:** stack frame, red zone, calling convention
**Plain:** A leaf function is a function that calls no other functions. Because of that, the compiler can often skip building a full stack frame for it or handle registers more simply.
**Simple:** A recipe step says "chop the onion" and never sends you to another recipe, so you don't need to bookmark your place.

### tail call
**Meaning:** A call in tail position where the caller's frame can be reused, turning recursion into a loop.
**Usage:** "the compiler optimized the recursive function into a tail call."
**Related:** tail call optimization, stack, recursion
**Plain:** A tail call is a call that is the last thing a function does. Since nothing remains to do afterward, the compiler can reuse the caller's stack space, so repeated recursion can run like a loop.
**Simple:** Your last chore is passing a bag to Sam. Nothing else is left for you, so Sam takes your chair; no new chair is added.

### tail call optimization (TCO)
**Meaning:** Eliminating a caller's frame when returning directly from a call, avoiding stack growth.
**Usage:** "TCO turns the tail-recursive function into a loop."
**Related:** tail call, stack depth, recursion
**Plain:** Tail call optimization removes a function's stack frame when its last action is to call another function and return that result. This stops the stack from growing with each repeated call.
**Simple:** A relay runner hands over the baton and leaves the track. With one runner on the track at a time, the track never gets crowded.

### indirect call
**Meaning:** A call through a register or memory operand rather than a direct target address.
**Usage:** "virtual dispatch compiles to an indirect call through the vtable."
**Related:** branch, vtable, calling convention
**Plain:** An indirect call jumps to a function whose address is held in a register or memory location, not written into the instruction. This lets the target be chosen while the program runs.
**Simple:** You dial whatever number is on the card in your hand. Swap the card, and a different place answers the same call.

### return instruction
**Meaning:** The machine instruction that returns control to the caller, often restoring the return address from the stack.
**Usage:** "the epilogue emits a return after restoring the frame."
**Related:** epilogue, call, control flow
**Plain:** A return instruction sends control back to where a function was called from, usually by reading the saved return address from the stack.
**Simple:** You put a bookmark in your book before answering the door. Afterward, you read the bookmark and resume at that page.

### branch delay slot
**Meaning:** The instruction slot after a branch that executes before the branch takes effect, typical of some RISC architectures.
**Usage:** "the scheduler fills the branch delay slot with an independent instruction."
**Related:** scheduling, branch, pipeline
**Plain:** A branch delay slot is an instruction that runs right after a branch instruction but before the branch changes the program's path. It helps use the processor's time more efficiently.
**Simple:** You tell the computer to jump to a new step. Before it does, it quickly does a simple task that doesn't depend on the jump.

### instruction scheduling
**Meaning:** Ordering instructions to hide latencies, avoid stalls, and maximize issue width while preserving dependencies.
**Usage:** "the scheduler moved the load earlier to cover its latency."
**Related:** latency, pipeline, dependence
**Plain:** Instruction scheduling is a compiler reordering instructions so slow ones start early and the processor isn't left waiting, while any instruction that needs another's result still runs after it.
**Simple:** You start the slow laundry first, then wash dishes while it runs. Starting the slow job earlier means you aren't left waiting.

### list scheduling
**Meaning:** A greedy scheduler that picks the next ready instruction from a priority list each cycle.
**Usage:** "the backend uses list scheduling on the final DAG."
**Related:** instruction scheduling, DAG, priority
**Plain:** List scheduling is a greedy method where, each cycle, the compiler picks the highest-priority instruction that is ready, meaning its inputs are available. It repeats this until all instructions are placed.
**Simple:** You rank chores by importance, but you can't iron a shirt until it's washed. Each time, you pick the top-ranked chore you can start now.

### critical path
**Meaning:** The longest dependency chain through a block, which bounds the shortest achievable schedule.
**Usage:** "the multiply-add forms the critical path of the loop."
**Related:** latency, scheduling, dependency chain
**Plain:** The critical path is the sequence of steps that takes the longest time in a process. It determines the minimum time needed to complete the whole task.
**Simple:** Baking a cake needs mixing, baking, and decorating. If the oven is slow, that step delays the whole cake, making it the critical path.

### VLIW (very long instruction word)
**Meaning:** An architecture that exposes instruction-level parallelism by issuing many operations in one fixed-width bundle.
**Usage:** "the VLIW backend packs the bundle with independent ops."
**Related:** instruction scheduling, bundle, Itanium-style
**Plain:** A VLIW processor groups multiple simple tasks into one command, letting them run at the same time if they don't depend on each other.
**Simple:** You tell a robot to move its arms and legs at the same time. It does both without waiting for one to finish.

### bundle (instruction packet)
**Meaning:** A group of operations issued together in a VLIW or packet-based ISA.
**Usage:** "the compiler could only fill three slots of the bundle."
**Related:** VLIW, instruction scheduling, slot
**Plain:** A compiler groups several operations into a single packet for a processor that handles them together. This helps the processor work more efficiently.
**Simple:** You pack a lunch with a sandwich, fruit, and a drink. The whole lunch is eaten together, not one item at a time.

### superblock scheduling
**Meaning:** Scheduling across a region larger than a basic block by following the hot path and compensating on side exits.
**Usage:** "superblock scheduling hoisted the load above the branch."
**Related:** scheduling, trace, compensation code
**Plain:** Superblock scheduling lets a compiler reorder instructions across several blocks along the most common path, even moving some above a branch. It adds fix-up code for points where the program leaves that path early.
**Simple:** You plan errands along your usual route and do the slow one first. If you leave the route early, you add a stop for skipped items.

### software pipelining (modulo scheduling)
**Meaning:** Rescheduling a loop so different iterations overlap in the pipeline, described by an initiation interval.
**Usage:** "modulo scheduling achieved an initiation interval of two."
**Related:** loop, scheduling, initiation interval
**Plain:** Software pipelining reschedules a loop so parts of different iterations run at the same time, with a new iteration starting at regular intervals. This keeps the processor's units busy.
**Simple:** You bake cookies in batches. While batch one bakes, you shape batch two, so the oven never sits idle and the trays finish sooner.

### initiation interval (II)
**Meaning:** The number of cycles between successive iterations of a software-pipelined loop.
**Usage:** "the recurrence limits the II to three cycles."
**Related:** software pipelining, latency, recurrence
**Plain:** The initiation interval is the number of cycles between starting one iteration of a software-pipelined loop and starting the next. A smaller interval means iterations start more often.
**Simple:** A bakery slides in a new tray every few minutes. That fixed gap sets how often trays come out, however long each one bakes.

### machine code emission
**Meaning:** Writing selected, allocated, and scheduled instructions out as target machine code or an object file.
**Usage:** "machine code emission produced the .text section."
**Related:** assembler, object file, relocations
**Plain:** Machine code emission is the final backend step, where chosen, register-assigned, ordered instructions are written out as the processor's binary instructions, usually in an object file.
**Simple:** After you finish planning a recipe's steps, you copy them onto a printed card in the kitchen's exact format. The cook can then follow it directly.

### object file emission
**Meaning:** Producing relocatable object files with code, data, symbols, and relocation entries for the linker.
**Usage:** "the backend emits an object file with unresolved relocations."
**Related:** linker, relocations, sections
**Plain:** A compiler creates a file with code and data that the linker can use later. It includes symbols and notes about where to adjust addresses.
**Simple:** You write a program. The compiler makes a file with your code and marks where it needs to connect to other parts later.

### assembler
**Meaning:** The tool that converts textual assembly into machine code and object files.
**Usage:** "the assembler turned the .s file into an object for the linker."
**Related:** assembly, object file, mnemonics
**Plain:** An assembler is a tool that translates assembly text, with short instruction names like add, into machine code stored in an object file for the linker.
**Simple:** You type 'add' in a text file. The assembler converts each line into numeric machine code, so the processor can run that step.

### assembly (source)
**Meaning:** Human-readable textual form of machine instructions using mnemonics and symbolic operands.
**Usage:** "dump the assembly and check the loop body."
**Related:** assembler, disassembly, mnemonics
**Plain:** Assembly code is a human-readable version of machine instructions, using short codes and symbols to represent operations and data.
**Simple:** You see a list of simple commands like 'add' and 'jump' that tell a computer exactly what to do, like a recipe written in shorthand.

### disassembly
**Meaning:** Turning machine code back into an assembly listing, used for inspection and debugging.
**Usage:** "the disassembly shows an extra load in the hot path."
**Related:** assembler, objdump, machine code
**Plain:** Disassembly turns machine code back into readable assembly lines, so people can inspect what a compiled program does and debug it.
**Simple:** A program runs slowly. You turn its machine code back into readable add and load lines, then spot one extra load step.

### constant pool
**Meaning:** A read-only data area holding constants, literals, and jump tables referenced by machine code.
**Usage:** "the float constant lives in the constant pool."
**Related:** literals, jump table, data section
**Plain:** A constant pool is a read-only area of memory holding fixed values, such as number literals and jump tables, that the machine code refers to by address.
**Simple:** A program needs the number 3.14. The compiler stores it once in a read-only block, and the code loads it from there when needed.

### jump table
**Meaning:** An array of code addresses used to implement dense switch statements without a branch chain.
**Usage:** "the switch compiled to an indexed jump table."
**Related:** switch lowering, branch, constant pool
**Plain:** A jump table is a list of memory locations that lets a program quickly jump to the right code section, avoiding long chains of conditional checks.
**Simple:** A game menu uses a list of shortcuts to jump directly to each option, instead of checking each choice one by one.

### switch lowering
**Meaning:** Choosing how to compile a switch, such as a jump table, binary search tree, or branch chain.
**Usage:** "switch lowering picked a binary search over branches."
**Related:** jump table, branches, heuristics
**Plain:** Switch lowering is the compiler's choice of how to turn a switch statement into machine code, such as a jump table, a binary search, or a chain of comparisons.
**Simple:** A mail clerk with boxes numbered 1 to 10 grabs the right box directly. With scattered numbers, they halve the list each time instead.

### target description
**Meaning:** The machine-readable model of an ISA's registers, instructions, and constraints used by the backend.
**Usage:** "add the new instruction to the target description."
**Related:** instruction selection, tablegen, register class
**Plain:** A target description tells a compiler what a processor can do. It lists registers, instructions, and limits so the compiler can generate correct code.
**Simple:** You tell the compiler what a processor can do, like which buttons it has and what it can do with them.

### tablegen (TableGen)
**Meaning:** A declarative language and generator used to describe instruction sets and generate selector/encoder code.
**Usage:** "the instruction pattern is written in tablegen."
**Related:** target description, code generation, pattern
**Plain:** A tool that lets you describe computer instructions in a simple format, then automatically creates the code needed to handle those instructions.
**Simple:** You write down what each button on a toy does. A robot reads your notes and builds the instructions for the toy to follow.

### intrinsic
**Meaning:** A compiler-known operation, such as a vector shuffle or prefetch, that maps to specific target semantics. JIT compilers have them too, for example for math methods.
**Usage:** "the source calls a prefetch intrinsic directly."
**Related:** builtin, lowering, SIMD
**Plain:** An intrinsic is a special operation the compiler recognizes by name, such as prefetch or vector shuffle, and maps to specific processor behavior.
**Simple:** You write a prefetch call in your code. The compiler recognizes the name and emits the processor's matching instruction to load data early.

### builtin function
**Meaning:** A compiler-provided function the compiler recognizes and often expands inline.
**Usage:** "the builtin maps to a single popcount instruction."
**Related:** intrinsic, lowering, recognition
**Plain:** A builtin function is a function the compiler itself recognizes, and it often replaces the call with instructions placed directly in the code.
**Simple:** You call a bit-counting builtin. On a processor with a popcount instruction, the compiler puts that one instruction in place of a call.

### peephole pass (post-RA)
**Meaning:** A final local cleanup pass after register allocation that folds or removes redundant instructions.
**Usage:** "the post-RA peephole removed the redundant move."
**Related:** peephole optimization, register allocation, emission
**Plain:** After the compiler assigns processor storage slots (registers) to variables, it scans nearby instructions and removes or merges ones that add nothing.
**Simple:** The compiler spots a step copying a value from a storage slot into the same slot. It deletes the step because nothing changes.

### register allocation spill cost
**Meaning:** A heuristic estimate of how expensive spilling a given value would be, guiding the allocator's choice.
**Usage:** "the allocator spilled the cold value because its spill cost was low."
**Related:** spilling, heuristics, linear scan
**Plain:** Spill cost is the compiler's estimate of how expensive it would be to move a value from a register to memory. The allocator tends to spill low-cost values.
**Simple:** A desk fits three papers. You shelve the one you rarely need, because fetching it later costs little.

### remat costing
**Meaning:** Comparing the cost of recomputing a value against spilling it, used by the allocator.
**Usage:** "remat costing favored recomputing the address instead of a spill."
**Related:** rematerialization, cost model, spilling
**Plain:** Remat costing compares the cost of recomputing a value when needed against saving it to memory and reloading it. The register allocator picks the cheaper choice.
**Simple:** A shop needs a total again. Adding two prices in your head is quicker than fetching the saved note, so you recompute it.

### position-independent code (PIC)
**Meaning:** Code that can execute at any address without text relocations, enabling shared libraries and PIE.
**Usage:** "compile the shared library with position-independent code."
**Related:** GOT, PLT, PIE
**Plain:** Position-independent code works correctly wherever it is loaded in memory, without being edited for a fixed address. This lets shared libraries load at different addresses.
**Simple:** A library loads at different addresses in two programs. Its code finds its own parts by distance from itself, so no edits are needed.

### PIE (position-independent executable)
**Meaning:** An executable built as position-independent so it can be loaded at a randomized base address.
**Usage:** "the default build produces PIE binaries."
**Related:** PIC, ASLR, loader
**Plain:** A position-independent executable is a program built to run at any address, so the system can load it at a random starting address. This makes exploitation harder.
**Simple:** Each time you launch the program, the system may place it at a different starting address, so an attacker can't rely on a fixed location.

### ASLR (address space layout randomization)
**Meaning:** Randomizing the base addresses of code, stack, and libraries to make exploitation harder.
**Usage:** "ASLR is why shared libraries load at different addresses each run."
**Related:** PIE, loader, security
**Plain:** ASLR is a security feature that randomizes where a program's code, stack, and libraries sit in memory each run. This makes it harder for attackers to predict addresses.
**Simple:** You restart a program and its libraries land at new addresses. An attacker who memorized last run's addresses now points at the wrong spot.

### stack alignment
**Meaning:** Guaranteeing the stack pointer satisfies the ABI's alignment rule at call boundaries.
**Usage:** "the prologue realigns the stack so vector spills stay aligned."
**Related:** ABI, stack frame, alignment
**Plain:** When one function calls another, the stack's position in memory must land on a required multiple set by the system's calling rules. Some instructions fail or slow down otherwise.
**Simple:** Boxes on a warehouse shelf must start at marked lines. Place one off the line and the forklift can't grab it.

### data alignment
**Meaning:** Placing data at addresses that are multiples of its required alignment for correct and fast access.
**Usage:** "the struct's alignment forces four bytes of padding."
**Related:** struct layout, padding, ABI
**Plain:** Data alignment places each value at a memory address that is a multiple of its required alignment, so the processor can access it correctly and quickly.
**Simple:** A four-space item must start at a multiple-of-four mark on a shelf, so after a one-space item you leave three spaces empty.

### struct layout
**Meaning:** The fixed ordering, padding, and offsets of fields within a structure per the ABI.
**Usage:** "changing the field order changes the struct layout and breaks the ABI."
**Related:** ABI, padding, alignment
**Plain:** A struct layout is the fixed order, padding, and offsets of a structure's fields in memory. Changing the field order changes these offsets and can break compatibility with code built the old way.
**Simple:** Two programs store a name then an age in a record. If one swaps the order, the other reads the wrong bytes.

### padding (struct padding)
**Meaning:** Unused bytes inserted to satisfy alignment constraints within aggregates.
**Usage:** "reordering the fields removed the tail padding."
**Related:** struct layout, alignment, ABI
**Plain:** Padding is unused bytes the compiler inserts inside or at the end of a structure so each field meets its alignment requirement.
**Simple:** A record has a one-byte flag then a four-byte number. Three empty bytes after the flag let the number start on a multiple of four.

### bit field layout
**Meaning:** How the ABI packs bit-field members into storage units, including bit order and alignment.
**Usage:** "the bit field layout differs between the two compilers."
**Related:** ABI, struct layout, endianness
**Plain:** Bit field layout is how the ABI (the platform's rules) packs small bit-sized members into storage units, including bit order and alignment. Different rules can lay them out differently.
**Simple:** Two compilers pack a 3-bit and 5-bit field into one byte in opposite bit orders, so each reads the other's data wrong.

### endianness
**Meaning:** The byte order used to store multi-byte values, big-endian or little-endian, which affects codegen and data layout.
**Usage:** "the backend emits byte-swap instructions on the big-endian target."
**Related:** data layout, ABI, byte swap
**Plain:** Endianness is the order a computer stores the bytes of a multi-byte number: big-endian puts the biggest byte first, little-endian puts the smallest byte first.
**Simple:** Bytes 12 and 34 are saved in one order on one machine, the reverse on another. Reading them in the wrong order gives a different number.

### symbol visibility
**Meaning:** Controlling whether an object's symbols are exported from a shared library.
**Usage:** "mark the helper hidden so it does not leak into the ABI."
**Related:** shared library, ABI, loader
**Plain:** A shared library can hide some of its internal functions from other programs. This prevents outside code from using them directly.
**Simple:** A library has a secret tool that only it can use. It hides the tool so other apps can't find or use it.

### hidden visibility
**Meaning:** A symbol binding that prevents export from a shared library and enables local optimizations.
**Usage:** "hidden visibility lets the compiler bind the call directly."
**Related:** symbol visibility, PLT, shared library
**Plain:** Hidden visibility keeps a symbol from being exported from a shared library, so outside programs cannot use it. The compiler can then call it directly, allowing local optimizations.
**Simple:** A library marks a helper hidden. Since no outside program can replace it, the compiler jumps straight to it instead of looking it up.

### instruction fusion (macro-op fusion)
**Meaning:** Combining adjacent instructions into a single hardware operation, like compare-and-branch.
**Usage:** "the encoder fuses the compare and branch pair."
**Related:** microarchitecture, instruction selection, branch
**Plain:** A processor can combine two neighboring instructions, such as a comparison and the jump that depends on it, into one internal operation. The pair is then handled as a single step.
**Simple:** A cashier checks your ticket, then points you left or right. With fusion, one glance does both, so two steps become one.

### micro-op (uop)
**Meaning:** The internal operation an out-of-order CPU actually executes after decoding a machine instruction.
**Usage:** "the complex instruction decodes to several micro-ops."
**Related:** microarchitecture, decode, pipeline
**Plain:** A micro-op is a small internal operation a CPU creates when it decodes a machine instruction. One complex instruction may become several micro-ops, which the CPU actually runs.
**Simple:** You order a toasted sandwich. The kitchen splits it into small step cards: slice bread, toast it, add filling. Cooks then work from those cards.

### out-of-order execution
**Meaning:** Hardware executing instructions as their operands become ready rather than in program order.
**Usage:** "the backend relies on out-of-order execution to hide the latency."
**Related:** scheduling, pipeline, microarchitecture
**Plain:** A processor runs instructions as soon as the data they need is ready, even if that differs from the order the program lists them. The final results still match the written order.
**Simple:** Your noodles need more time to boil, so you chop vegetables meanwhile. Ready work goes ahead instead of waiting in written order.

### latency hiding
**Meaning:** Restructuring code or scheduling so memory and arithmetic latencies overlap with other work.
**Usage:** "the vector loop hides load latency with independent chains."
**Related:** scheduling, prefetching, pipelining
**Plain:** A program is organized so that while waiting for data to load, it performs other tasks. This keeps the processor busy and reduces delays.
**Simple:** While waiting for a photo to load, you sort your playlist. The phone doesn't sit idle; it works on other tasks.

### branch layout
**Meaning:** Arranging code so the common branch direction falls through rather than taken.
**Usage:** "branch layout moved the cold path out of line."
**Related:** code layout, branch, fallthrough
**Plain:** Code is organized so the most common path runs straight through without extra steps. Less common paths are placed separately to avoid delays.
**Simple:** A road has a main lane for most cars and a side lane for trucks. Most cars keep moving without stopping, while trucks take the side lane.

### fallthrough
**Meaning:** Control flowing from one basic block directly into the next without a branch.
**Usage:** "put the hot case in the fallthrough block."
**Related:** block placement, branch, layout
**Plain:** Fallthrough is when a program finishes one block of code and continues straight into the next block, with no jump or branch instruction between them.
**Simple:** You finish page 3 of a recipe and simply read page 4, because no note says 'skip to page 9'.

### machine code emission order
**Meaning:** The layout order of functions and blocks in the output, tuned for locality and branch prediction.
**Usage:** "emission order groups the init code together."
**Related:** code layout, linker sections, fallthrough
**Plain:** A compiler arranges functions and code blocks in the output so related parts sit close together. This can improve memory locality and help the processor predict branches.
**Simple:** The compiler places start-up code side by side, like keeping kitchen tools in one drawer, so the computer reaches them together.

### ELF (Executable and Linkable Format)
**Meaning:** The standard binary format for object files, executables, and shared libraries on most Unix-like systems.
**Usage:** "readelf shows the ELF sections and symbols."
**Related:** object file, linker, sections
**Plain:** ELF is a standard format for storing compiled programs and libraries on Unix-like systems. It organizes code and data into sections for the system to use.
**Simple:** A moving box has labeled sections for dishes and books. The system opens an ELF file and finds code and data by their labels.

### COFF (Common Object File Format)
**Meaning:** The object file family used on Windows, including the PE executable format.
**Usage:** "the Windows build emits COFF objects and a PE executable."
**Related:** PE, object file, linker
**Plain:** COFF is a family of file formats for compiled code on Windows. Compilers write COFF object files, and the linker joins them into a PE file, the program Windows runs.
**Simple:** You build a Windows game. The compiler saves parts as object files, then the linker joins them into one program file Windows can open.

### Mach-O
**Meaning:** The binary format for executables and libraries on macOS and iOS, with load commands and segments.
**Usage:** "the Mach-O load commands list the dylibs to load."
**Related:** object file, dyld, sections
**Plain:** Mach-O is the file format for programs and libraries on macOS and iOS. It is organized into segments and includes load commands that tell the system what to load.
**Simple:** You tap an app. Its file lists the code libraries it needs, so the system loads those first, then starts the app.

### section (.text)
**Meaning:** A named area of an object file holding a particular kind of content, such as code in .text or data in .data.
**Usage:** "the function landed in the .text section."
**Related:** object file, .data, linker
**Plain:** A section in a compiled program organizes different types of data and code. The .text section holds the program's executable instructions.
**Simple:** Imagine a filing cabinet where each drawer is labeled. The .text drawer holds all the instructions the computer follows to run the program.

### relocation entry
**Meaning:** A record telling the linker or loader which code or data field to patch for a symbol or address.
**Usage:** "the relocation entry says to add the symbol's address at offset 12."
**Related:** linker, symbol, fixup
**Plain:** A relocation entry is a note in an object file telling the linker or loader which spot in code or data to patch with a symbol's final address.
**Simple:** A letter has a blank saying 'write Sam's street here.' Once the street is known, the mail clerk fills in the blank.

### assembler directive
**Meaning:** A line in assembly source that instructs the assembler rather than emitting an instruction, such as .align or .globl.
**Usage:** "the .align directive pads to a cache line boundary."
**Related:** assembler, section, alignment
**Plain:** An assembler directive tells the assembler how to handle the code, not what to run. It changes how the code is organized or named.
**Simple:** You write a note to the assembler saying, 'Make sure this line starts at a special memory spot.'

### instruction set architecture (ISA)
**Meaning:** The documented contract of instructions, registers, addressing modes, and semantics a processor implements.
**Usage:** "the backend targets the base ISA plus vector extensions."
**Related:** target description, ABI, machine code
**Plain:** An instruction set architecture is the documented list of instructions, registers, and rules a processor supports. Programs built for it can rely on those rules to run.
**Simple:** A board game's rulebook lists every legal move. Players who follow it can play with any copy of the game.

### JIT versus AOT
**Meaning:** The tradeoff between compiling at runtime with profiling knowledge and compiling ahead of time for startup speed and determinism.
**Usage:** "JIT versus AOT came down to startup latency versus peak throughput."
**Related:** JIT, AOT, profile-guided optimization
**Plain:** JIT compiles code while the program runs, so it can use observed behavior to reach higher peak speed. AOT compiles beforehand, so startup is quicker and behavior more predictable, but it lacks runtime observations.
**Simple:** A cook who preps everything beforehand serves the first plate quickly. One who adjusts to diners' orders while cooking starts slower but serves favorites faster.

### tiered codegen
**Meaning:** Emitting quick unoptimized code first and replacing it with optimized code for hot functions later.
**Usage:** "tiered codegen keeps startup fast and warms up to optimized code."
**Related:** JIT, deoptimization, tier
**Plain:** A compiler first produces simple code quickly so the program starts fast. Later, it replaces frequently run parts with more optimized versions.
**Simple:** A program starts at once on rough code. After one button is used again and again, the system rebuilds that part more carefully.

### code generation cache
**Meaning:** Reusing previously generated machine code for identical IR or inputs to cut compile time.
**Usage:** "the codegen cache served the same template instantiation."
**Related:** incremental compilation, caching, IR
**Plain:** A compiler stores machine code it has already created. When the same code is needed again, it uses the stored version to save time.
**Simple:** The compiler builds a car part. If it needs the same part again, it uses the saved one instead of rebuilding it.

### assembly output
**Meaning:** The compiler's option to emit textual assembly instead of an object file for inspection or manual assembly.
**Usage:** "compile with the assembly output flag to inspect the loop."
**Related:** assembly, compiler driver, disassembly
**Plain:** The compiler writes assembly code as text instead of a binary file. This lets you see or edit the low-level instructions it generates.
**Simple:** You write a loop in code. The compiler shows you the matching assembly lines instead of the usual machine code.

### compiler driver
**Meaning:** The top-level program that invokes the front end, optimizer, backend, assembler, and linker in order.
**Usage:** "the compiler driver runs the assembler and linker for you."
**Related:** toolchain, linker, invocation
**Plain:** A compiler driver is the main program that starts and manages other tools in order to turn code into an executable.
**Simple:** You write code. The driver runs tools to turn it into a working app.

### target triple
**Meaning:** The conventional string naming an architecture, vendor, and operating system, used to pick the target configuration.
**Usage:** "pass the target triple for the cross build."
**Related:** cross-compilation, toolchain, ABI
**Plain:** A compiler uses a code string to know which system it's building for. The string includes details like the processor type and operating system.
**Simple:** You tell the compiler you're making an app for phones, not your computer. It changes how it prepares the code for the phone's system.

### cross-compilation backend
**Meaning:** A backend configured to emit code for an architecture or OS other than the host.
**Usage:** "the cross-compilation backend targets the embedded ABI."
**Related:** cross-compilation, target triple, ABI
**Plain:** A compiler part that creates code for a different computer type than the one it's running on. It translates programs into a format the target system can use.
**Simple:** You write code on your laptop. The compiler turns it into a version that runs on a tiny robot's brain.

### machine model
**Meaning:** The backend's description of a specific processor's instruction set, registers, and scheduling resources.
**Usage:** "select the machine model for the target CPU."
**Related:** target description, scheduling, -mcpu
**Plain:** A machine model is the compiler's description of a particular processor: its instructions, registers, and timing resources. The compiler uses it to choose instructions that processor supports.
**Simple:** A translator reads a robot's spec sheet of tools. Since the sheet lists no ladder, the translator writes steps using only listed tools.

### scheduling model
**Meaning:** The target's table of instruction latencies, ports, and resources used by the scheduler.
**Usage:** "the scheduling model says the divide occupies the divider for ten cycles."
**Related:** instruction scheduling, latency, target description
**Plain:** A scheduling model lists how long each instruction takes and which parts of the processor it uses. This helps the scheduler plan when to run instructions.
**Simple:** The model shows how long each step takes and which parts of the computer it needs. The scheduler uses this to decide when to run each step.

### microarchitectural tuning
**Meaning:** Biasing codegen choices toward a specific processor generation's pipeline characteristics.
**Usage:** "tuning for the newer core changes the branch thresholds."
**Related:** scheduling model, machine model, prefetching
**Plain:** A compiler adjusts its code choices to fit how one processor generation's pipeline works. This can make the code run faster on that processor.
**Simple:** A coach sees the new track has tight curves, so she shortens the runners' strides. They now lose less time on every turn.

### prefetch instruction
**Meaning:** A target instruction hinting that a memory address will be accessed soon, bringing it toward cache.
**Usage:** "the backend inserted a prefetch instruction for the next row."
**Related:** prefetching, cache, latency
**Plain:** A prefetch instruction tells the computer to get data from memory before it's needed, so it's ready in the cache when the program uses it.
**Simple:** The game loads the next level's map in the background while you're still playing the current level.

### prefetch distance
**Meaning:** How many iterations ahead a software prefetch targets to cover memory latency without evicting useful data.
**Usage:** "the prefetch distance is tuned to the latency and cache size."
**Related:** prefetching, loop, latency
**Plain:** Prefetch distance is how many loop iterations ahead a program requests data early. Too short, and the data still arrives late; too far, and it may push out data still needed.
**Simple:** A cook starts boiling pasta water a few steps early. Start too late and she waits; too early and the pot blocks the stove.

### write-combining store
**Meaning:** A non-temporal or write-combining store that bypasses cache for streaming writes.
**Usage:** "streaming stores use non-temporal writes to avoid polluting cache."
**Related:** memory, cache, store
**Plain:** A write-combining store writes data straight to main memory instead of through the cache. This keeps one-time streaming data from pushing out data the program will reuse.
**Simple:** You file a huge stack of papers you'll never reread straight into the archive, so your small desk keeps the papers you use daily.

### atomic operation emission
**Meaning:** Lowering atomic reads, writes, and read-modify-write operations to target atomic instructions or library calls.
**Usage:** "the atomic store lowered to a release store."
**Related:** memory model, atomics, barriers
**Plain:** Atomic operation emission is the compiler step that turns atomic reads, writes, and updates into the processor's atomic instructions or library calls. These make each action happen as one indivisible step.
**Simple:** Two cashiers add to one tally. The compiler picks a one-step 'add' instruction, so the tally never loses a count when they act together.

### memory barrier instruction
**Meaning:** A target instruction that constrains reordering of memory operations to enforce a memory order.
**Usage:** "the acquire barrier compiles to a fence instruction on this target."
**Related:** memory model, atomics, ordering
**Plain:** A memory barrier instruction stops the computer from rearranging memory operations in a way that could cause errors. It ensures operations happen in the expected order.
**Simple:** When building a tower of blocks, you place a special block that stops the blocks above from moving before the ones below are set.

### fence (barrier)
**Meaning:** The machine-level instruction that orders memory accesses relative to a memory model.
**Usage:** "the fence separates the data store from the flag store."
**Related:** memory ordering, atomic, release/acquire
**Plain:** A fence instruction tells the computer to complete all memory changes before moving on. It ensures data is stored in the correct order for other parts of the program to use.
**Simple:** You save a game's score, then set a flag. A fence makes sure the score is saved first, so the flag doesn't trigger until the score is ready.

### cache-line padding
**Meaning:** Inserting padding so hot fields from different threads do not share a cache line and cause false sharing.
**Usage:** "cache-line padding removed the false sharing on the counter."
**Related:** false sharing, cache line, alignment
**Plain:** Cache-line padding adds unused space between variables so each thread's frequently changed variable sits on its own cache line, a small block of memory the processor copies as one unit. This prevents false sharing.
**Simple:** Two cooks' salt jars sit on one tray, so they keep waiting for it. Giving each cook a separate tray ends the waiting.

### false sharing
**Meaning:** Performance loss when threads write different variables that happen to share a cache line.
**Usage:** "false sharing showed up as cache-line ping-pong."
**Related:** cache line, concurrency, padding
**Plain:** False sharing happens when threads write different variables stored on the same cache line, a block the processor moves as one unit. The line bounces between cores, slowing the program.
**Simple:** Two cooks keep separate salt jars on one tray. Each time one lifts the tray, the other must wait, though their jars are different.

### code size vs speed tradeoff
**Meaning:** The backend's balance between compact encodings and faster but larger code sequences.
**Usage:** "the size vs speed tradeoff favors shorter branches in this build."
**Related:** inlining budget, optimization level, code size
**Plain:** A compiler chooses between making code smaller or faster. Smaller code uses less memory but might run slower, while larger code can execute more quickly.
**Simple:** Your game runs slowly on a phone. The compiler makes the code bigger so it runs faster, but uses more of the phone's memory.

### branch range
**Meaning:** The maximum distance a relative branch instruction can reach, affecting layout and trampoline needs.
**Usage:** "the hot function was too far away for the short branch range."
**Related:** branch, relocation, trampoline
**Plain:** A branch range limits how far a program can jump to another part. If the jump is too far, the program needs extra code to handle it.
**Simple:** You jump from one page of a book to another. If the pages are too far apart, you need a special bookmark to find the right spot.

### trampoline
**Meaning:** A small jump sequence inserted when a call or branch target is out of direct range.
**Usage:** "the linker added a trampoline for the far-away function."
**Related:** branch range, linker, PLT
**Plain:** A trampoline is a tiny stepping-stone jump added when a call's target is too far to reach directly. The program jumps to it, and it then jumps on to the distant target.
**Simple:** Your jump can't cross the wide creek, so you land on a middle stone first, then jump again to the far bank.

### thunk (codegen)
**Meaning:** A small wrapper routine that adjusts arguments or the this pointer before forwarding a call.
**Usage:** "the thunk fixes up the this pointer for the base class call."
**Related:** multiple inheritance, vtable, calling convention
**Plain:** A thunk is a tiny wrapper function that adjusts an argument, often the pointer to the current object, before passing the call on. It lets the real function receive what it expects.
**Simple:** A package is addressed to a building's front desk. A clerk rewrites the label to the correct office, then forwards it, so it arrives properly.

### vtable (virtual method table)
**Meaning:** The per-class table of function pointers that implements dynamic dispatch in many language ABIs.
**Usage:** "the virtual call loads the function pointer from the vtable."
**Related:** virtual dispatch, ABI, indirect call
**Plain:** Each class has a table of addresses of its methods. When code calls a virtual method, the program looks up the address in this table and jumps to the version that fits the object.
**Simple:** You tell an animal to 'speak'. It checks its own card: a dog's card says bark, a cat's says meow.

### devirtualization
**Meaning:** Converting an indirect virtual call into a direct call when the compiler can prove the dynamic type.
**Usage:** "devirtualization turned the virtual call into a direct call."
**Related:** vtable, inlining, optimization
**Plain:** Devirtualization replaces a virtual call, normally looked up at run time, with a direct call when the compiler can prove the object's exact type. This skips the lookup.
**Simple:** The compiler sees the animal here is always a dog, so it calls the dog's bark directly instead of checking which animal it is.

### ABI stability
**Meaning:** The property that new versions of a binary interface can be used without rebuilding dependent code.
**Usage:** "adding a field to this struct breaks ABI stability."
**Related:** ABI, shared library, compatibility
**Plain:** When a program's binary interface changes, old programs using it might break. ABI stability means these changes don't require rebuilding the old programs.
**Simple:** You build a puzzle with pieces from a box. If the box adds a new piece shape, your puzzle still fits without changing your existing pieces.

### ABI break
**Meaning:** A change to binary interface details that requires dependents to be recompiled.
**Usage:** "the ABI break forced every plugin to rebuild."
**Related:** ABI stability, struct layout, versioning
**Plain:** An ABI break is a change to how compiled code connects, such as a struct's layout, so programs built against the old version no longer work until recompiled.
**Simple:** A shelf's slots are renumbered after a new slot is added. Notes saying 'item in slot 3' now point to the wrong item until rewritten.

### target features
**Meaning:** ISA extensions enabled for the target, such as vector widths, atomics, or crypto instructions.
**Usage:** "enable the modern target features for the app build."
**Related:** ISA, baseline, multiversioning
**Plain:** Target features are optional processor instruction sets, such as wider vector math or encryption instructions, that the compiler may use. Code built with them runs only on processors that support them.
**Simple:** You build an app using a new chip's special math instruction. Phones with that chip run it; older phones without the instruction can't.

### baseline target
**Meaning:** The minimum ISA level the generated binary assumes, keeping it runnable on older processors.
**Usage:** "the baseline target avoids instructions newer than the base extension."
**Related:** target features, compatibility, dispatch
**Plain:** A compiler sets the lowest processor standard for a program. This ensures the program works on older devices that don't support newer features.
**Simple:** You build a game for phones. The compiler makes sure it runs on older phones by avoiding new processor features.

### function multiversioning
**Meaning:** Compiling multiple variants of a function for different target features and dispatching at runtime.
**Usage:** "function multiversioning picks the vector variant when the CPU supports it."
**Related:** target features, dispatch, IFUNC
**Plain:** A program contains several compiled versions of one function, each for different processor features. At run time it picks the best version the current processor supports.
**Simple:** A bakery has a hand-mixing recipe and a mixer recipe. If the kitchen has a mixer, the baker uses that recipe; otherwise hand-mixing.

### codegen testing (QEMU)
**Meaning:** Validating backend output by running generated code on an emulator or cross-target harness.
**Usage:** "codegen tests run the new instructions under an emulator."
**Related:** cross-compilation, testing, emulation
**Plain:** Testing code that runs on a different system by using an emulator to check if it works correctly.
**Simple:** You write code for a robot. Instead of the robot, you test it on a computer that acts like the robot.

### superoptimizer
**Meaning:** A tool that searches for the optimal instruction sequence for a small code fragment.
**Usage:** "the superoptimizer found a shorter sequence for the hash step."
**Related:** peephole, instruction selection, optimization
**Plain:** A superoptimizer finds the shortest and fastest way to make a small part of code work. It tries many options to find the best one.
**Simple:** You want to make a cake quickly. The superoptimizer finds the fastest way to mix the ingredients, cutting steps without missing anything.

### code generator testing (differential)
**Meaning:** Comparing generated code against a reference implementation across random inputs to catch backend bugs.
**Usage:** "differential testing exposed the bad immediate encoding."
**Related:** testing, correctness, fuzzing
**Plain:** Differential testing runs the same random inputs through generated code and a trusted reference version, then compares results. Any difference points to a bug in the code generator.
**Simple:** A teacher gives two calculators the same random sums, one trusted. When the new calculator's answer differs, she knows it has a bug.

### emission of relocations
**Meaning:** Recording relocations the linker must resolve in each emitted section.
**Usage:** "emission of relocations marked every call target as PLT-relative."
**Related:** relocation entry, linker, object file
**Plain:** A compiler marks where the linker needs to fix addresses in each section of the program. This helps the linker know which parts to adjust later.
**Simple:** The compiler adds notes in the code where the linker needs to change addresses to connect different parts of the program.

### thread-local storage (TLS)
**Meaning:** Per-thread variable storage, lowered to specific access models and relocations by the backend.
**Usage:** "the backend lowers TLS access to the local-exec model."
**Related:** relocation, ELF, ABI
**Plain:** Each thread in a program has its own private storage area. The compiler changes how this storage is accessed to match the system's requirements.
**Simple:** Each player in a game has their own score. The game uses a special way to keep each score separate so players don't mix them up.

### TLS access model
**Meaning:** The chosen encoding for accessing thread-local variables, balancing generality and speed.
**Usage:** "choose the initial-exec TLS access model for the shared library."
**Related:** TLS, relocation, ELF
**Plain:** A compiler chooses how to store and retrieve thread-local variables, balancing flexibility and performance.
**Simple:** A program stores a setting for each thread in a separate box, so each thread finds its own without mixing up.

### AArch64 (ARM64)
**Meaning:** The 64-bit execution state and instruction set of the ARM architecture, a load-store RISC design with 31 general-purpose registers. It runs most phones, Apple Silicon Macs and a growing share of servers.
**Usage:** "The CI now builds AArch64 too, since half the fleet runs on ARM instances."
**Related:** x86-64 (AMD64), ARM64e, instruction set architecture
**Plain:** AArch64, also called ARM64, is the type of processor language used by most phones, newer Macs and many servers. Programs must be built for it.
**Simple:** Like a country's language: software must be written in the processor's language to be understood.

### x86-64 (AMD64, x64)
**Meaning:** The 64-bit extension of the x86 instruction set, introduced by AMD and used by most desktop, laptop and server CPUs. It is a variable-length CISC encoding with 16 general-purpose registers.
**Usage:** "We ship x86-64 and AArch64 builds from the same pipeline."
**Related:** AArch64 (ARM64), calling convention, instruction set architecture
**Plain:** x86-64 is the type of processor language used by most Windows PCs and many servers. Programs must be built for it to run there.
**Simple:** Like the most common plug type in a country: most appliances there are made to fit it.

### assembly syntax (AT&T vs Intel)
**Meaning:** The two common notations for x86 assembly. AT&T, the GNU default, puts the source before the destination and uses % and $ prefixes; Intel, used by MASM, NASM and most manuals, puts the destination first.
**Usage:** "objdump defaults to AT&T; pass -M intel so the operand order matches the CPU manual."
**Related:** assembler program (GAS, NASM, MASM), disassembly, assembly (source)
**Plain:** Two different ways of writing the same processor instructions, which list the parts in opposite order.
**Simple:** Like writing dates as day-month or month-day: same date, but misread one and you get it wrong.

### System V AMD64 ABI
**Meaning:** The calling convention and binary interface used by Linux, macOS and BSDs on x86-64: the first six integer arguments go in rdi, rsi, rdx, rcx, r8, r9, floats in xmm0–7, with a 128-byte red zone below the stack pointer.
**Usage:** "Under the System V ABI the first argument is in rdi, so check rdi in the crash dump."
**Related:** calling convention, Windows x64 calling convention, ABI (Application Binary Interface), red zone
**Plain:** The agreed rules on Linux and Mac for how programs pass information between functions on 64-bit Intel and AMD processors.
**Simple:** Like a standard handover form between shifts, so the next worker knows exactly which tray holds what.

### assembler program (GAS, NASM, MASM)
**Meaning:** Standalone tools that translate assembly source into object files, each with its own syntax and directives: GAS (GNU as) defaults to AT&T syntax, NASM uses Intel syntax on many platforms, and MASM is Microsoft's.
**Usage:** "The boot code is NASM syntax, so it won't assemble with GAS without rewriting the directives."
**Related:** assembler, assembly syntax (AT&T vs Intel), assembler directive, object file (.o/.obj)
**Plain:** Programs that turn human-readable processor instructions into the binary code a computer runs. Each has its own dialect.
**Simple:** Like different shorthand systems: each turns notes into a finished letter, but they can't read each other's notes.

### branch prediction hint (likely, unlikely)
**Meaning:** Annotations such as C++20 [[likely]]/[[unlikely]] or __builtin_expect that tell the compiler which branch is expected, so it lays out the common path for straight-line execution. They affect code layout, not CPU prediction directly.
**Usage:** "Mark the error path [[unlikely]] so the hot loop stays tight."
**Related:** out-of-order execution, compiler attribute (__attribute__, [[nodiscard]]), profile-guided optimization (PGO)
**Plain:** Notes in code telling the compiler which choice usually happens, so it arranges the program to make that path faster.
**Simple:** Like putting the most-used items at the front of the shelf and rarely used ones at the back.

### compiler barrier (asm volatile memory clobber)
**Meaning:** A construct like asm volatile("" ::: "memory") or std::atomic_signal_fence that stops the compiler reordering memory accesses across it, without emitting a CPU fence instruction. It does not order accesses between cores.
**Usage:** "A compiler barrier fixed the signal handler, but for cross-core ordering you need a real memory fence."
**Related:** memory barrier (barrier), volatile semantics (compiler), inline assembly (asm block), memory ordering (acquire-release)
**Plain:** A marker in code that stops the compiler from moving reads and writes past it while optimizing. It doesn't affect how the processor itself orders them.
**Simple:** Like a 'do not reorder' sign for the person packing boxes, though the delivery truck may still shuffle them.

### instruction-level parallelism (ILP)
**Meaning:** Executing several independent instructions at the same time within one CPU core through pipelining, superscalar issue and out-of-order execution. Compilers expose more ILP by breaking dependency chains, for example with multiple accumulators.
**Usage:** "Split the sum into four accumulators; the single dependency chain was killing ILP."
**Related:** pipelining, out-of-order execution, loop unrolling
**Plain:** A processor doing several independent small steps at once inside one core, when the steps don't depend on each other.
**Simple:** A cook boils pasta, chops onions and heats sauce at once, because none waits on another.

### Itanium C++ ABI
**Meaning:** The de facto C++ ABI used by GCC and Clang on most non-Windows platforms, defining name mangling, vtable layout, RTTI and zero-cost exception handling. Despite its name, it is used far beyond Itanium processors.
**Usage:** "The _ZN prefix is Itanium ABI mangling; pipe it through c++filt to read it."
**Related:** name mangling, vtable (virtual function table), ABI (Application Binary Interface), zero-cost exception handling
**Plain:** The shared rules most non-Windows C++ compilers follow for how compiled code is laid out, so code built by different compilers can work together.
**Simple:** Like a standard shipping container size, so cargo loaded at any port fits any ship.

### volatile semantics (compiler)
**Meaning:** In C and C++, volatile tells the compiler every access to an object is observable, so it must not remove, merge or reorder those accesses relative to other volatile accesses. It is for memory-mapped I/O, not thread synchronization.
**Usage:** "The register poll got optimized into an infinite loop until we made the pointer volatile."
**Related:** MMIO (memory-mapped I/O), compiler barrier (asm volatile memory clobber), as-if rule
**Plain:** A keyword telling the compiler that a value may change behind its back, so it must read and write it every time, exactly as written.
**Simple:** Like checking the mailbox every time rather than assuming it's still empty because it was this morning.

### Windows x64 calling convention
**Meaning:** Microsoft's x64 ABI: the first four arguments go in rcx, rdx, r8, r9 (or xmm0–3), the caller reserves 32 bytes of shadow space on the stack, and the stack is 16-byte aligned at calls. It differs from System V on Linux.
**Usage:** "The callback crashed because the hand-written stub forgot the 32-byte shadow space."
**Related:** System V AMD64 ABI, calling convention, MSVC (Microsoft Visual C++), stack alignment
**Plain:** The rules 64-bit Windows programs follow for how functions pass information to each other.
**Simple:** Like a building's rule that the first four deliveries go to named lockers, and the rest wait at the desk.

### code generation (codegen)
**Meaning:** The back part of a compiler that turns the optimized intermediate representation into target assembly or machine code. It selects instructions, assigns registers, orders instructions and follows the platform's calling convention.
**Usage:** "The IR looks fine, so the slowdown must come from codegen."
**Related:** compiler backend, instruction selection, register allocation, instruction scheduling
**Plain:** This is the last stage of translating a program, where it becomes the basic commands one type of processor understands.
**Simple:** A finished dance idea is turned into exact steps for the particular dancer who will perform it.

### compiler backend
**Meaning:** The part of a compiler that knows a specific processor family. It takes the intermediate representation, applies target-dependent optimizations and emits code, so adding support for a new chip mainly means writing a new backend.
**Usage:** "Our chip isn't supported yet, someone has to write a compiler backend for it."
**Related:** compiler front end, intermediate representation (IR), code generation (codegen), target triple
**Plain:** The backend is the half of a compiler that adapts your program to a particular kind of processor.
**Simple:** One film script, with separate dubbing studios for each language. A new language needs a new studio, not a new film.

### register (CPU register)
**Meaning:** One of a small set of very fast storage places inside the processor where instructions read and write values. Compilers try to keep busy variables in registers, because loading from memory is much slower.
**Usage:** "The loop spills to the stack because there aren't enough free registers."
**Related:** register allocation, spilling, cache locality, calling convention
**Plain:** Registers are the few tiny slots where a processor holds the numbers it is working on right now.
**Simple:** A cook's two hands hold what is being used this second. Everything else waits on the counter or in the fridge.

### instruction (machine instruction)
**Meaning:** A single operation the processor can execute, such as adding two registers, loading from memory or jumping. Its encoding and meaning are defined by the instruction set architecture, and compilers translate each source line into zero or more of them.
**Usage:** "That whole expression compiles down to a single instruction."
**Related:** opcode (operation code), operand, mnemonic (assembly mnemonic), instruction set architecture
**Plain:** An instruction is one very small command to the processor, like add these two numbers.
**Simple:** A line in a knitting pattern says 'knit one'. A whole sweater is thousands of such tiny steps.

### opcode (operation code)
**Meaning:** The part of an encoded instruction that says which operation to perform, as opposed to the operands it works on. Assemblers translate mnemonics into opcodes, and disassemblers reverse the mapping.
**Usage:** "The disassembler shows raw bytes there, it doesn't recognize that opcode."
**Related:** operand, mnemonic (assembly mnemonic), assembler, disassembler
**Plain:** An opcode is the number that tells the processor which action to carry out, such as add or jump.
**Simple:** On a vending machine, the code you press picks the action. Here the code picks add, copy or jump.

### operand
**Meaning:** A value an instruction works on or writes to: a register, a memory address or a constant. Each instruction set limits which kinds are allowed where, which shapes the code the compiler emits.
**Usage:** "That instruction can't take two memory operands, so the compiler loads one into a register first."
**Related:** opcode (operation code), immediate (immediate operand), register (CPU register), addressing mode
**Plain:** An operand is the thing a command acts on, like the two numbers in an addition.
**Simple:** In 'pour the milk into the bowl', pouring is the action and the milk and bowl are the operands.

### immediate (immediate operand)
**Meaning:** A constant encoded inside the instruction itself, so no separate load is needed. The field has limited width, so large constants may take several instructions or a load from memory, depending on the processor.
**Usage:** "The mask doesn't fit in an immediate, so you get two extra instructions."
**Related:** operand, literal pool, instruction (machine instruction), constant folding
**Plain:** It is a fixed number written directly into a processor command instead of being fetched from somewhere else.
**Simple:** A recipe that says 'add 2 eggs' gives the number right there. It doesn't send you to another page to find it.

### mnemonic (assembly mnemonic)
**Meaning:** The short readable name for a machine instruction in assembly language, such as mov, add or ret. The assembler combines it with the operands to choose the actual encoding, and one mnemonic may cover several opcodes.
**Usage:** "Search the manual for the mnemonic, it lists every form of the instruction."
**Related:** assembly language, opcode (operation code), assembler, operand
**Plain:** A mnemonic is a short word that stands for a processor command, so people don't have to remember numbers.
**Simple:** Airport codes let you read FRA or JFK instead of map coordinates.

### program counter (instruction pointer)
**Meaning:** The register that holds the address of the instruction being fetched next. It advances automatically and is changed by jumps, calls and returns. Debuggers and crash reports use it to show where execution was.
**Usage:** "The program counter is in unmapped memory, so something jumped through a bad function pointer."
**Related:** register (CPU register), stack pointer (SP), link register (LR), branch instruction
**Plain:** It is the processor's bookmark that marks which command comes next.
**Simple:** A finger moving down a checklist. A jump means putting the finger on a different line.

### stack pointer (SP)
**Meaning:** The register that marks the current top of the call stack. Compiled functions move it to make room for locals and saved registers and restore it before returning, usually keeping it aligned as the ABI requires.
**Usage:** "The prologue subtracts from the stack pointer to reserve space for the locals."
**Related:** call stack (stack frames view), stack frame, program counter (instruction pointer), calling convention
**Plain:** It remembers where the program's scratch pile currently ends, so new notes can be added and removed in order.
**Simple:** A bookmark in a stack of trays shows where the top one is, so you know where the next tray goes.

### link register (LR)
**Meaning:** A register where a call instruction stores the return address on architectures such as ARM and RISC-V. A leaf function can return straight from it, while a function that makes further calls must save it, usually on the stack.
**Usage:** "The handler crashed on return because the link register was never saved."
**Related:** stack pointer (SP), calling convention, program counter (instruction pointer), leaf function
**Plain:** It is the processor's note of where to go back to after finishing a side task.
**Simple:** You jot the page number on your hand before looking something up in the appendix. A second lookup means writing the first number elsewhere.

### flags register (condition codes)
**Meaning:** A set of status bits, such as zero, carry, sign and overflow, that arithmetic and compare instructions set and conditional branches read. x86 and ARM have one, while RISC-V compares registers directly in its branches.
**Usage:** "The compare sets the flags and the next instruction branches on them."
**Related:** conditional move (cmov, branchless code), branch prediction, instruction (machine instruction), register (CPU register)
**Plain:** These are small yes or no markers recording how the last calculation turned out, which the program uses to decide what to do next.
**Simple:** Indicator lights on a scale show 'too light' or 'too heavy', and your next move depends on which is lit.

### conditional move (cmov, branchless code)
**Meaning:** An instruction that copies a value only if a condition holds, letting the compiler pick between two results without a jump. It avoids misprediction costs for unpredictable choices but makes the result depend on both inputs, so it is not always faster.
**Usage:** "The compiler turned that max into a cmov, so there's no branch to mispredict."
**Related:** branch prediction, flags register (condition codes), compiler optimization (code optimization), pipeline (CPU pipeline, pipeline stall)
**Plain:** The processor picks one of two values without jumping to a different part of the program, which can save time.
**Simple:** Instead of walking down one of two corridors to fetch an item, both are brought to you and you simply take one.

### RISC vs CISC
**Meaning:** Two styles of instruction set design. RISC uses simpler, regular instructions and accesses memory through loads and stores, CISC offers richer, variable instructions that can work on memory directly. Modern x86 processors split complex instructions into simpler internal operations.
**Usage:** "On a RISC target you'll see a load, an add and a store where x86 uses one instruction."
**Related:** instruction set architecture, RISC-V, x86 (IA-32), micro-operation
**Plain:** These are two ways of designing a processor's set of commands: many simple steps, or fewer but more elaborate ones.
**Simple:** A basic toolbox with simple tools you combine, versus a multi-tool with many special attachments.

### RISC-V
**Meaning:** An open, royalty-free instruction set with a small base and optional extensions, for example for multiplication, atomics, floating point and vectors. Compilers must be told which extensions a chip has through options such as -march.
**Usage:** "It dies with an illegal instruction because you built with -march including vectors."
**Related:** instruction set architecture, RISC vs CISC, -mtune and -mcpu, illegal instruction (SIGILL)
**Plain:** RISC-V is a freely usable design for processor commands. Chip makers choose which optional parts to include.
**Simple:** A car sold as a basic model with optional extras. Directions that assume a roof rack fail on a car without one.

### AArch32 and Thumb
**Meaning:** AArch32 is ARM's 32-bit execution state. It includes the A32 instruction set with 4-byte instructions and T32, called Thumb, which mixes 2-byte and 4-byte instructions for denser code. Cortex-M microcontroller cores run only Thumb.
**Usage:** "Compile with -mthumb, the microcontroller can't execute ARM mode."
**Related:** instruction set architecture, RISC vs CISC, cross compiler, link register (LR)
**Plain:** These are the older 32-bit command sets of ARM processors. Thumb writes many commands in a shorter form to save space.
**Simple:** Using common abbreviations in a note fits more onto one sheet while saying the same things.

### x86 (IA-32)
**Meaning:** The 32-bit Intel instruction set, with variable-length instructions and only eight general-purpose registers. Compilers for it spill more to the stack and typically pass many arguments in memory, unlike its 64-bit successor x86-64.
**Usage:** "The legacy plugin is x86 only, so we still need a 32-bit build."
**Related:** x86-64, RISC vs CISC, calling convention, spilling
**Plain:** This is the older 32-bit command language of many PC processors. It has very few quick storage slots.
**Simple:** Cooking on a tiny counter with room for only a few bowls, so you keep putting things back in the cupboard.

### SIMD (single instruction, multiple data)
**Meaning:** Processor instructions that apply the same operation to several values packed in one wide register. Compilers use them through auto-vectorization when loops are regular and memory accesses allow it, or programmers request them with intrinsics.
**Usage:** "The loop didn't use SIMD because the compiler couldn't rule out overlapping arrays."
**Related:** auto-vectorization, SIMD intrinsics, SSE, AVX and AVX-512, restrict keyword
**Plain:** The processor does the same calculation on several numbers at once instead of one by one.
**Simple:** A stamp that prints four labels in one press instead of stamping each label separately.

### SSE, AVX and AVX-512
**Meaning:** Generations of x86 vector extensions with increasingly wide registers, from 128 bits in SSE to 256 in AVX and 512 in AVX-512. A compiler only emits the newer ones when allowed, and such code fails on processors without them.
**Usage:** "We build for the SSE baseline and pick the AVX version at runtime if the CPU has it."
**Related:** SIMD (single instruction, multiple data), -mtune and -mcpu, illegal instruction (SIGILL), function multiversioning
**Plain:** These are successive additions to PC processors that calculate on more numbers at once. Older processors lack the newer ones.
**Simple:** Buses with more and more seats carry more people per trip, but the biggest one only exists in newer depots.

### NEON and SVE
**Meaning:** ARM's vector extensions. NEON works on fixed 64-bit or 128-bit registers, while the Scalable Vector Extension leaves the width to the hardware, so the same binary can use wider vectors on chips that have them.
**Usage:** "The NEON path is hand-tuned, but the SVE build needs no rewrite for wider hardware."
**Related:** SIMD (single instruction, multiple data), SIMD intrinsics, auto-vectorization, AArch32 and Thumb
**Plain:** These let ARM processors, common in phones, work on several numbers at once. The newer one adapts to how many the chip can handle.
**Simple:** NEON is a muffin tray with a set number of cups. SVE is a recipe that fills whatever size tray you own.

### SIMD intrinsics
**Meaning:** Functions built into the compiler that correspond closely to particular vector instructions. They give control over vectorization without writing assembly, while the compiler still handles register allocation, at the price of code tied to one instruction set.
**Usage:** "The auto-vectorizer gave up, so I wrote that kernel with intrinsics."
**Related:** SIMD (single instruction, multiple data), intrinsic function, inline assembly, auto-vectorization
**Plain:** They are special commands in code that ask the processor directly to work on several numbers at once.
**Simple:** Instead of telling a driver just the destination, you call out which lane to use, while they still do the steering.

### gather and scatter
**Meaning:** Vector operations that load or store each element at its own address, usually given by a vector of indices. They allow vectorizing indirect accesses such as a[idx[i]], but are often much slower than contiguous loads.
**Usage:** "The loop vectorized with gathers, so don't expect a big speedup."
**Related:** SIMD (single instruction, multiple data), auto-vectorization, cache locality, shuffle (vector permute)
**Plain:** The processor collects several values from different places in memory in one go, or spreads them back out.
**Simple:** One shopping trip for four items on four different shelves. It is one list, but you still walk to every shelf.

### horizontal operation (horizontal add)
**Meaning:** A vector operation that combines elements within the same register, such as summing all lanes, instead of matching lanes of two registers. It is usually costlier, so vectorized reductions do it once after the loop.
**Usage:** "Keep the partial sums in a vector and do one horizontal add at the end."
**Related:** SIMD (single instruction, multiple data), reduction, shuffle (vector permute), SIMD intrinsics
**Plain:** It means adding up or comparing the numbers sitting next to each other inside one group.
**Simple:** Four cashiers each count their own drawer all day, and only at closing time are the four totals added together.

### shuffle (vector permute)
**Meaning:** An instruction that rearranges, duplicates or blends the elements of one or two vector registers according to a pattern. Compilers insert shuffles to bring data into the right lanes, and too many can cancel the gain of vectorizing.
**Usage:** "Half the loop body is shuffles, restructure the data as separate arrays."
**Related:** SIMD (single instruction, multiple data), horizontal operation (horizontal add), structure of arrays, gather and scatter
**Plain:** A shuffle changes the order of the numbers inside a group so they line up for the next calculation.
**Simple:** Rearranging cards in your hand so that each one sits opposite the card it will be played with.

### fused multiply-add (FMA)
**Meaning:** A single instruction that computes a times b plus c with one rounding step. It is usually faster and more precise than two instructions, but results can differ slightly, so compiler floating-point settings decide whether it may be formed.
**Usage:** "The results differ in the last digit because one build contracts to FMA."
**Related:** floating-point, -ffast-math, SIMD (single instruction, multiple data), instruction latency and throughput
**Plain:** The processor multiplies and adds in one step, rounding only once at the end.
**Simple:** Rounding a shopping bill once at the checkout can give a slightly different total than rounding partway through.

### branch prediction
**Meaning:** The processor's guess about which way a conditional jump will go, so it can keep fetching instructions before the condition is known. Wrong guesses cost cycles, which is why compilers arrange likely paths to fall through and use profile data.
**Usage:** "Sorting the input made the loop much faster, the branch became predictable."
**Related:** pipeline (CPU pipeline, pipeline stall), conditional move (cmov, branchless code), profile-guided optimization, retpoline (Spectre mitigation)
**Plain:** The processor guesses which path a program will take so it doesn't have to wait. A wrong guess means backing up.
**Simple:** A barista starts your usual coffee as you walk in. If you order tea today, that coffee is wasted.

### pipeline (CPU pipeline, pipeline stall)
**Meaning:** The processor's division of instruction execution into stages that work on several instructions at once. A stall happens when a stage must wait, for example for a result or a memory load, and compilers reorder instructions to reduce such waits.
**Usage:** "The scheduler moved the load earlier to avoid a pipeline stall."
**Related:** instruction scheduling, data hazard (read-after-write dependency), branch prediction, instruction latency and throughput
**Plain:** A processor works like an assembly line with several commands in progress. A stall is when the line has to pause.
**Simple:** At a car wash one car is rinsed while the next is soaped. If one station waits for something, cars line up behind it.

### data hazard (read-after-write dependency)
**Meaning:** A conflict where an instruction needs a result that an earlier, still running instruction has not yet produced. The hardware forwards results or stalls, and the compiler's scheduler tries to place independent work in between.
**Usage:** "Each addition depends on the previous one, that hazard chain limits the loop."
**Related:** pipeline (CPU pipeline, pipeline stall), instruction scheduling, register renaming, loop unrolling
**Plain:** One step needs the answer of the step before, and that answer is not ready yet.
**Simple:** You cannot frost a cake that is still in the oven, so you wash bowls in the meantime.

### register renaming
**Meaning:** A hardware technique that maps the program's register names onto a larger set of physical registers. It removes false dependencies caused by reusing a name, so more instructions can run out of order, but real data dependencies remain.
**Usage:** "Reusing that register isn't a problem, renaming breaks the false dependency."
**Related:** register (CPU register), data hazard (read-after-write dependency), out-of-order execution, register allocation
**Plain:** The processor secretly uses extra storage slots so unrelated tasks don't have to wait just because they use the same label.
**Simple:** Two guests both ask for 'table one', so the host quietly sets up a second table and both eat at once.

### cache locality
**Meaning:** How well a program keeps the data and code it uses close together in memory and in time, so the processor's caches can serve them. Data layout, loop order and code placement by compiler or linker all affect it.
**Usage:** "Swapping the two loops fixed cache locality and the function got several times faster."
**Related:** instruction cache (I-cache), loop interchange, structure of arrays, profile-guided optimization
**Plain:** A program runs faster when the things it needs next are stored near the things it just used.
**Simple:** Keeping salt, pepper and oil next to the stove saves walking to the cellar for each one.

### instruction cache (I-cache)
**Meaning:** A small, fast memory next to the processor core holding recently used instructions. Code that grows through heavy inlining or unrolling may no longer fit, causing misses that cancel the expected gain.
**Usage:** "Aggressive unrolling made it slower, the hot loop no longer fits in the I-cache."
**Related:** cache locality, function inlining, loop unrolling, code size
**Plain:** The processor keeps a small stash of the commands it used recently. A bigger program can overflow it and slow down.
**Simple:** A music stand holds only a few pages. A piece that spills over means constant page turning.

### instruction latency and throughput
**Meaning:** Latency is how many cycles pass until an instruction's result is available. Throughput describes how many such instructions can be started per cycle. Chains of dependent operations are limited by latency, independent ones by throughput.
**Usage:** "Division has terrible latency, so the compiler replaces it with a multiply when it can."
**Related:** pipeline (CPU pipeline, pipeline stall), llvm-mca, data hazard (read-after-write dependency), strength reduction
**Plain:** One number says how long you wait for a single answer, the other how many tasks can be started in a given time.
**Simple:** A pizza takes ten minutes to bake, but the oven can take a new one every minute. Both facts matter.

### llvm-mca
**Meaning:** The LLVM Machine Code Analyzer, a tool that takes assembly and estimates how it would run on a chosen processor, using LLVM's scheduling models. It reports throughput and resource pressure but does not model caches or most memory effects.
**Usage:** "llvm-mca says the loop is bound by the divider, not by the loads."
**Related:** instruction latency and throughput, instruction scheduling, pipeline (CPU pipeline, pipeline stall), microbenchmark
**Plain:** It is a tool that predicts how fast a short piece of processor code will run, without actually running it.
**Simple:** A route planner estimates your travel time from the map, but knows nothing about the traffic jam ahead.

### -mtune and -mcpu
**Meaning:** Compiler flags that name a processor to optimize for. -mtune adjusts code for a chip without using instructions others lack. The meaning of -mcpu depends on the target: on ARM it also enables that chip's features, while GCC for x86 treats it as a deprecated form of -mtune.
**Usage:** "Use -mtune for speed on our servers, -march would break the older ones."
**Related:** target triple, SSE, AVX and AVX-512, illegal instruction (SIGILL), compiler optimization (code optimization)
**Plain:** These options tell the compiler which processor you care about, so it can shape the program for it.
**Simple:** Tailoring a jacket to sit best on one person while others can still wear it, versus cutting it so only they can.

### soft float vs hard float
**Meaning:** Two ways to handle floating-point math. Soft float calls library routines that use integer instructions, for chips without a floating-point unit. Hard float uses that unit. Passing floats in integer or FPU registers is part of the ABI and must match.
**Usage:** "The link fails because one library is soft float and the rest is hard float."
**Related:** application binary interface (ABI), target triple, calling convention, runtime library
**Plain:** Decimal numbers can be calculated by special hardware or, more slowly, by ordinary program steps.
**Simple:** Dividing on a calculator versus working it out by long division on paper. Same answer, very different effort.

### literal pool
**Meaning:** A block of constants that the compiler or assembler places within or near the code, loaded with an address relative to the program counter. It is used when a value or address is too large to encode as an immediate, notably on ARM.
**Usage:** "The disassembly after the function isn't code, it's the literal pool."
**Related:** immediate (immediate operand), program counter (instruction pointer), disassembler, relocation
**Plain:** Big fixed numbers that don't fit inside a command are stored together nearby, and the command fetches them from there.
**Simple:** A recipe too short on space for a long conversion table puts it in a box at the bottom of the page.

### NOP (no operation, NOP padding)
**Meaning:** An instruction that does nothing except take up space and move on. Compilers and assemblers insert NOPs to align loops and functions, and tools reserve them as patch space for tracing or live updates.
**Usage:** "Those NOPs just align the loop to a 16 byte boundary."
**Related:** alignment, instruction (machine instruction), pipeline (CPU pipeline, pipeline stall), hot patching
**Plain:** It is an empty command used as a spacer so that other commands start in a convenient spot.
**Simple:** A blank page added so the next chapter of a book starts on the right-hand side.

### parameter passing (argument registers)
**Meaning:** The rules for how a call hands values to the function: the first arguments usually go in designated registers and the rest on the stack. The platform's calling convention defines which registers, and how large or unusual types are split.
**Usage:** "The seventh argument ends up on the stack because the argument registers are used up."
**Related:** calling convention, application binary interface (ABI), struct return (sret, hidden pointer), stack frame
**Plain:** There are agreed spots where one part of a program puts values so another part can pick them up.
**Simple:** A relay team agrees which hand passes the baton. Without the agreement it gets dropped.

### struct return (sret, hidden pointer)
**Meaning:** The way many ABIs return large structures: the caller reserves space and passes its address as a hidden argument, and the function writes the result there. LLVM marks such a parameter with sret.
**Usage:** "In the assembly every argument is shifted by one because of the hidden sret pointer."
**Related:** calling convention, parameter passing (argument registers), return value optimization, application binary interface (ABI)
**Plain:** When a result is too big to hand back directly, the asker provides an empty space and the function fills it.
**Simple:** You can't pass a wardrobe through a window, so you give the movers your address and they deliver it there.

### variadic function (varargs)
**Meaning:** A function that accepts a varying number of arguments, such as printf. The compiler cannot check extra arguments from the signature alone, applies default promotions, and some ABIs pass them differently from fixed parameters.
**Usage:** "Calling that variadic function through a non-variadic prototype breaks on this architecture."
**Related:** calling convention, parameter passing (argument registers), format string warning (-Wformat), default argument promotions
**Plain:** It is a function that can be given any number of values each time it is used.
**Simple:** A coat check that takes however many items you hand over, as long as there is a way to tell how many there are.

### dynamic stack allocation (alloca, VLA)
**Meaning:** Reserving stack space whose size is only known while running, with alloca or a C variable-length array. It is fast and freed automatically, but a large size can overflow the stack without a clean error.
**Usage:** "Don't size that VLA from user input, allocate it on the heap."
**Related:** stack pointer (SP), stack overflow, stack probing (__chkstk, stack clash protection), heap allocation
**Plain:** The program grabs a temporary working space whose size it decides on the spot. Asking for too much can crash it.
**Simple:** Pulling out a table leaf for however many guests arrive works well until the table no longer fits the room.

### stack probing (__chkstk, stack clash protection)
**Meaning:** Extra code for functions with large stack frames that touches the new space one page at a time. This grows the stack properly and makes an overrun hit the guard page instead of jumping past it. MSVC calls __chkstk, GCC and Clang offer -fstack-clash-protection.
**Usage:** "The kernel build complains about __chkstk because someone put a huge array on the stack."
**Related:** stack overflow, dynamic stack allocation (alloca, VLA), guard page, stack canary
**Plain:** Before using a large chunk of scratch space, the program steps through it bit by bit, so it notices if it runs past the end.
**Simple:** Walking down dark stairs one step at a time, you feel the barrier. Leaping several steps, you might clear it.

### parallel copy (parallel move resolution)
**Meaning:** A set of register moves that must behave as if all happened at once, arising for example when leaving SSA form or setting up call arguments. The compiler orders them so no source is overwritten early, using a temporary or swap to break cycles.
**Usage:** "The bug was in parallel move resolution, two arguments were swapped and one got lost."
**Related:** register allocation, static single assignment (SSA), phi function, parameter passing (argument registers)
**Plain:** Several values need to change places at the same time, and doing it one by one must not erase any of them.
**Simple:** To swap the drinks in two glasses, you need a third empty glass for a moment.

### two-address instruction
**Meaning:** An instruction whose destination is also one of its sources, as in many x86 operations where add a, b overwrites a. The register allocator must copy the old value first if it is still needed.
**Usage:** "That extra mov is there because add is a two-address instruction."
**Related:** register allocation, operand, three-address code, x86 (IA-32)
**Plain:** The command puts its answer on top of one of the numbers it started with.
**Simple:** Adding sugar to your cup of tea: afterwards you have sweet tea, and the plain tea is gone.

### instruction pattern tiling (maximal munch)
**Meaning:** An instruction selection method that treats the program as a tree and covers it with patterns, each matching a machine instruction. Maximal munch greedily takes the largest pattern at each node, while dynamic programming can find a cheaper covering.
**Usage:** "The selector tiles that load, shift and add into one addressing mode."
**Related:** instruction selection, expression tree, code generation (codegen), dynamic programming
**Plain:** The compiler matches pieces of a calculation to processor commands, preferring commands that handle a bigger piece at once.
**Simple:** Covering a floor with tiles by always laying the biggest tile that fits the next spot.

### Sethi-Ullman numbering
**Meaning:** An algorithm that labels each node of an expression tree with the number of registers needed to evaluate it, then evaluates the more demanding subtree first. For simple trees without shared subexpressions this minimizes registers and spills.
**Usage:** "Sethi-Ullman numbering is enough for a toy compiler's expression code."
**Related:** register allocation, expression tree, spilling, code generation (codegen)
**Plain:** It is a method for choosing which part of a calculation to do first so that as few values as possible must be held at once.
**Simple:** When carrying shopping upstairs, fetch the bulky item first while your hands are still empty.

### GlobalISel and FastISel
**Meaning:** Instruction selectors in LLVM besides the traditional SelectionDAG. FastISel translates simple code quickly, mainly for unoptimized builds, and falls back when it cannot. GlobalISel is a newer framework that works on whole functions using Machine IR.
**Usage:** "This target uses GlobalISel at -O0, so the bug isn't in SelectionDAG."
**Related:** instruction selection, Machine IR (MIR), SelectionDAG, compiler backend
**Plain:** These are alternative parts of the LLVM compiler that choose which processor commands to use.
**Simple:** One translator works quickly phrase by phrase for drafts, another plans across the whole chapter.

### Machine IR (MIR)
**Meaning:** LLVM's representation of code as target instructions in basic blocks, first with virtual registers and later with physical ones. Backend passes such as register allocation and scheduling work on it, and it can be saved as text for testing.
**Usage:** "Dump the MIR before register allocation and see where that copy comes from."
**Related:** intermediate representation (IR), compiler backend, register allocation, GlobalISel and FastISel
**Plain:** It is the compiler's in-between draft that already looks almost like processor commands but is not final.
**Simple:** A seating plan with names penciled in, where exact chair numbers still get assigned.

### QBE
**Meaning:** A small open source compiler backend with its own simple intermediate language. It aims to deliver a useful share of the performance of large backends in a fraction of the code, which suits hobby and research compilers.
**Usage:** "For our little language we emit QBE instead of pulling in LLVM."
**Related:** compiler backend, intermediate representation (IR), toy compiler (learning compiler), static single assignment (SSA)
**Plain:** QBE is a compact tool that handles the last part of building a compiler, turning a simple form of code into processor commands.
**Simple:** A small food processor that does the main jobs well enough, without filling half the kitchen like an industrial machine.

### CET and BTI (control-flow protection)
**Meaning:** Hardware features that limit where control can go: Intel's Control-flow Enforcement Technology and Arm's Branch Target Identification. Compilers mark valid indirect jump targets, and CET also keeps a protected shadow stack of return addresses. Violations raise a fault.
**Usage:** "Every object file needs the BTI marking or the protection is not enabled for the binary."
**Related:** control-flow integrity (CFI), pointer authentication (PAC, arm64e), shadow stack, compiler backend
**Plain:** The processor checks that a program only jumps to places marked as allowed, which makes attacks that hijack it harder.
**Simple:** A delivery driver may only stop at marked loading bays. Stopping anywhere else sets off an alarm.

### pointer authentication (PAC, arm64e)
**Meaning:** An Arm feature that puts a cryptographic signature into unused bits of a pointer and verifies it before use. Compilers sign return addresses and, on Apple's arm64e, other pointers too, so a tampered pointer causes a fault.
**Usage:** "The crash is a failed pointer authentication, something overwrote that return address."
**Related:** control-flow integrity (CFI), CET and BTI (control-flow protection), link register (LR), stack canary
**Plain:** The processor puts a hidden seal on important addresses and refuses to use one whose seal is broken.
**Simple:** A tamper-evident sticker on a package: if it has been changed, you don't accept the delivery.

### control-flow integrity (CFI)
**Meaning:** Protection that checks at runtime that indirect calls and jumps reach only targets the program could legitimately use. Compilers add the checks, for example with Clang's -fsanitize=cfi, and a failed check stops the program.
**Usage:** "CFI aborted the call because the function pointer had the wrong type."
**Related:** CET and BTI (control-flow protection), pointer authentication (PAC, arm64e), link-time optimization, virtual method table
**Plain:** The program double-checks that each jump goes somewhere it is supposed to go, and stops if not.
**Simple:** A visitor's badge opens only the doors for their meeting. Trying another door gets them stopped.

### retpoline (Spectre mitigation)
**Meaning:** A code sequence that replaces an indirect jump or call with a construction using a return, so the processor's branch target predictor cannot be steered to speculate into attacker-chosen code. It costs speed and is enabled by compiler flags.
**Usage:** "Indirect calls got slower after we built the kernel with retpolines."
**Related:** branch prediction, speculative execution, Spectre, control-flow integrity (CFI)
**Plain:** It is a special way of writing certain jumps so a processor's guessing cannot be misused to leak secrets.
**Simple:** Instead of letting an eager assistant guess which door you want, you have them wait in a harmless spot until you point.

### compare-and-swap (CAS loop, LL/SC)
**Meaning:** An atomic instruction that writes a new value only if memory still holds the expected one. Some architectures instead provide load-linked and store-conditional pairs. Compilers use either to implement atomic operations, retrying in a loop on failure.
**Usage:** "That atomic max has no single instruction, so it compiles to a CAS loop."
**Related:** atomic operation, lock-free programming, memory ordering, ABA problem
**Plain:** It changes a value only if nobody else changed it since you looked. Otherwise you look again and retry.
**Simple:** You book the last seat only if it still shows as free when you click. If not, you pick again.

### GPU code generation (NVPTX, AMDGPU, SPIR-V)
**Meaning:** Compiler backends that produce code for graphics processors. In LLVM, NVPTX emits PTX for NVIDIA, AMDGPU emits code for AMD chips, and SPIR-V is a portable intermediate format that drivers translate further.
**Usage:** "The kernel lowers fine for NVPTX but the SPIR-V path rejects that type."
**Related:** compiler backend, nvcc and CUDA compilation, intermediate representation (IR), compute shader
**Plain:** This is how a program gets translated for the graphics chip, which works differently from the main processor. GPU means graphics processing unit.
**Simple:** The same instructions are rewritten for a large team that does everything in unison, not for one quick worker.

### Rosetta 2 (binary translation)
**Meaning:** Apple's translator that lets x86-64 Mac programs run on Apple silicon by converting their machine code to ARM instructions, ahead of time where possible and on the fly for code generated at runtime. It is a transition aid that Apple is phasing out, not a replacement for a native build.
**Usage:** "That binary only has an x86 slice, so it's running under Rosetta."
**Related:** universal binary, just-in-time compilation, x86-64, target triple
**Plain:** It lets programs made for older Intel Macs run on newer Macs by translating their commands to the new processor's language.
**Simple:** An interpreter stands beside a foreign speaker so you can talk now, though speaking the language directly would be quicker.
