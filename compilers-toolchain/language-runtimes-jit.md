### just-in-time compiler (JIT)
**Meaning:** A compiler that translates source or bytecode to machine code while the program is running, using runtime information to optimize.
**Usage:** "the JIT compiled the hot loop after a few hundred iterations."
**Related:** interpreter, tiered compilation, deoptimization
**Plain:** A JIT compiler translates code into machine language during a program's execution, using real-time data to improve performance.
**Simple:** While playing a game, the JIT compiler speeds up a slow part by rewriting it with faster code just before it runs again.

### ahead-of-time compiler (AOT)
**Meaning:** A compiler that produces executable code before the program starts, as opposed to compiling at runtime.
**Usage:** "the AOT build produces a single startup-fast binary."
**Related:** JIT, native image, linker
**Plain:** An ahead-of-time compiler turns a program into ready-to-run machine code before the program starts, instead of translating it while the program runs.
**Simple:** You translate a whole cookbook before the party. When guests arrive, cooks follow finished pages without stopping to translate.

### tiered compilation
**Meaning:** A JIT strategy that starts with quick code and promotes hot methods through increasingly optimizing tiers.
**Usage:** "tiered compilation kept startup low while still optimizing the hot paths."
**Related:** tier, optimizing compiler, interpreter
**Plain:** A runtime first runs a program using quick, cheap translation so it starts fast. Parts used often are later recompiled with slower but stronger optimization.
**Simple:** You jot rough notes for a new class so you can start now. Topics that keep coming up get rewritten neatly.

### tier (compilation tier)
**Meaning:** A level in a tiered JIT system, each trading compile cost for code quality.
**Usage:** "the method stayed in the baseline tier because it never got hot."
**Related:** tiered compilation, tier-up, optimizing compiler
**Plain:** One level in a system that compiles code while the program runs. Lower levels compile quickly but produce slower code; higher levels take longer to compile but run faster.
**Simple:** A cook first makes a quick rough version of a dish. If guests keep ordering it, the cook perfects the recipe.

### tier-up
**Meaning:** The transition of a method from a lower compilation tier to a higher one when it becomes hot.
**Usage:** "the tier-up decision came from the invocation counter."
**Related:** tier, invocation counter, JIT
**Plain:** Tier-up is when a runtime moves a frequently used method from a quick, basic compiled version to a more heavily optimized one.
**Simple:** A rough sticky-note recipe works at first. After you cook it many times, you rewrite it as a neat, faster card.

### tier-down (deoptimization tier)
**Meaning:** Falling back to a lower tier or the interpreter after deoptimization or repeated failures.
**Usage:** "after many deopts the method stayed at the lower tier."
**Related:** deoptimization, tier, bailout
**Plain:** When a program's optimized code fails too many times, it reverts to a slower, simpler version to keep running.
**Simple:** A game's fast special move glitches. It switches to a basic move that works reliably instead.

### interpreter (bytecode)
**Meaning:** The component that executes instructions one at a time without compiling them to machine code.
**Usage:** "the interpreter runs the cold startup code directly."
**Related:** bytecode, VM, JIT
**Plain:** An interpreter reads and runs each instruction in order, without turning them into machine code first. It processes them directly as they come.
**Simple:** You type a command in a game, and the game reads it, understands what to do, and does it right away without changing the code.

### bytecode
**Meaning:** A compact, portable, low-level instruction format executed by a virtual machine or interpreter.
**Usage:** "the compiler emits bytecode that the VM executes."
**Related:** interpreter, VM, ISA
**Plain:** Bytecode is a compact, portable set of simple instructions that a compiler produces from source code. A virtual machine or interpreter then runs those instructions.
**Simple:** A cook rewrites a long recipe as short numbered steps. Any kitchen helper who knows the numbers can follow them, so the recipe travels anywhere.

### bytecode VM
**Meaning:** A virtual machine executing bytecode, often with an interpreter loop plus JIT tiers.
**Usage:** "the bytecode VM dispatches opcodes from its switch loop."
**Related:** interpreter, JIT, dispatch
**Plain:** A bytecode VM is a program that runs bytecode, usually by looping through instructions one at a time. It may also compile frequently used parts into faster machine code while running.
**Simple:** A reader follows short steps one by one. When the same step keeps coming up, the reader memorizes it and does it faster.

### interpreter loop (dispatch loop)
**Meaning:** The central loop of an interpreter that fetches the next instruction, decodes it, and executes it.
**Usage:** "the interpreter loop reads one opcode per iteration."
**Related:** dispatch, bytecode, VM
**Plain:** An interpreter repeatedly gets the next instruction, figures out what it does, and carries it out, one at a time.
**Simple:** A game reads each move from a player, decides what action it is, and then makes the character do it.

### threaded interpreter
**Meaning:** An interpreter implementation where each handler jumps to the next handler directly, reducing dispatch overhead.
**Usage:** "threaded code dispatch sped up the interpreter noticeably."
**Related:** dispatch, interpreter loop, computed goto
**Plain:** A threaded interpreter ends each instruction's handler with a jump straight to the next handler. This skips going back to a central loop, so it wastes less time per instruction.
**Simple:** Each worker finishes a task and hands the next one straight to the right worker. Nobody returns to the manager's desk, so work moves faster.

### computed goto
**Meaning:** A C extension allowing the interpreter to jump directly between handlers using a label table.
**Usage:** "the interpreter uses computed goto for fast dispatch."
**Related:** threaded interpreter, dispatch, GNU C
**Plain:** Computed goto is a GNU C compiler extension, not standard C. It lets code jump straight to a labeled spot chosen at run time from a table of labels.
**Simple:** A hotel clerk has a board listing each room's key. Given a room number, the clerk grabs that key directly instead of trying every door.

### dispatch table
**Meaning:** A table mapping opcodes to handler functions or addresses, used by interpreters and virtual machines.
**Usage:** "the dispatch table maps each opcode to its handler."
**Related:** interpreter, VM, opcode
**Plain:** A dispatch table lists instructions and links them to the code that runs them. The interpreter uses it to find the right action for each command.
**Simple:** A recipe book lists each dish and points to the chef who cooks it. The kitchen staff checks the book to find who makes each dish.

### superinstruction
**Meaning:** A fused sequence of common bytecode operations executed as one instruction to reduce dispatch overhead.
**Usage:** "the VM fuses the load-and-add into a superinstruction."
**Related:** interpreter, dispatch, optimization
**Plain:** A superinstruction combines several simple operations into one. This reduces the time needed to process them.
**Simple:** The game engine groups loading a number and adding it to another into one step instead of two.

### Quickening
**Meaning:** Replacing generic bytecode ops with specialized variants after they run time, without full compilation.
**Usage:** "quickening specialized the attribute load before the JIT kicked in."
**Related:** interpreter, specialization, bytecode
**Plain:** Quickening replaces general bytecode instructions with faster, specialized versions after the interpreter has seen how they are used while running. It happens without fully compiling the code to machine code.
**Simple:** A cashier notices a customer always buys two coffees. The cashier adds a one-touch 'two coffees' button, so later orders take one press instead of several.

### baseline JIT
**Meaning:** The first JIT tier producing simple machine code quickly, without extensive optimization.
**Usage:** "the baseline JIT replaced the interpreter for the hot method."
**Related:** tier, optimizing JIT, tiered compilation
**Plain:** A baseline JIT is the first tier of a just-in-time compiler, which makes machine code while a program runs. It quickly compiles frequently used code with little optimization, instead of interpreting that code each time.
**Simple:** A translator keeps translating the same sentence slowly. After many repeats, the translator writes a quick, plain version and just reads it out.

### optimizing JIT
**Meaning:** A JIT tier performing aggressive optimizations based on profiling data, with guards that may deoptimize.
**Usage:** "the optimizing JIT inlined the accessor and hoisted the bounds check."
**Related:** speculative optimization, deoptimization, tier
**Plain:** An optimizing JIT is a later compiler tier that uses data on how code actually runs to make it faster. It adds guard checks, and if one fails, execution falls back to slower code.
**Simple:** A cook sees only soup orders and sets up just for soup. When a salad order arrives, the cook switches back to the full menu.

### deoptimization
**Meaning:** Reverting from optimized compiled code to a less optimized or interpreted version when an assumption fails.
**Usage:** "deoptimization happened when the guard saw a new type."
**Related:** guard, bailout, speculative optimization
**Plain:** Deoptimization is when a runtime abandons fast optimized code and goes back to a slower, less optimized version because an assumption the fast code relied on turned out false.
**Simple:** A driver takes the highway shortcut assuming it's open. Finding it closed, the driver returns to the slow, reliable streets.

### deopt point
**Meaning:** A program location in optimized code where the runtime can safely reconstruct the state and deoptimize.
**Usage:** "the deopt point records the frame state before the guard."
**Related:** deopt, guard, state reconstruction
**Plain:** A deopt point is a spot in optimized code where the runtime has recorded enough information to rebuild the program's state. If a check fails there, execution can safely continue in slower code.
**Simple:** A hiker notes position and supplies at each fork. If the shortcut is blocked, the hiker resumes from that note on the slow trail.

### deopt guard
**Meaning:** A runtime check verifying an assumption made by optimized code, triggering deoptimization on failure.
**Usage:** "the call-site deopt guard checks the receiver's class."
**Related:** deoptimization, speculation, check
**Plain:** A deopt guard is a quick check in optimized code that tests whether an assumption still holds. If the check fails, the code triggers deoptimization and returns to slower, safer code.
**Simple:** A sorter assumes parcels are small and uses a fast chute. Checking each size, they send a huge parcel to the slow desk instead.

### bailout (deopt exit)
**Meaning:** The path from optimized code back to the interpreter when an assumption is broken.
**Usage:** "the bailout transferred the frame to the interpreter."
**Related:** deoptimization, interpreter, exit
**Plain:** When optimized code makes a wrong assumption, the program switches back to the slower interpreter to handle it safely.
**Simple:** A car's cruise control fails on a bumpy road. The driver takes over to keep control.

### frame state (deopt metadata)
**Meaning:** The metadata describing virtual values and bytecode positions at a deopt point, enabling state reconstruction.
**Usage:** "the frame state records the live values for the bailout."
**Related:** deoptimization, frame, metadata
**Plain:** A frame state is metadata attached to a deopt point. It records the program's values and its position in the bytecode, so the runtime can rebuild the interpreter's state.
**Simple:** A baker notes 'step 4, eggs already mixed.' If the mixer breaks, a helper reads the note and continues by hand from step 4.

### state reconstruction
**Meaning:** Rebuilding the interpreter frame from optimized machine state during deoptimization.
**Usage:** "state reconstruction materialized the virtual objects for the interpreter."
**Related:** deoptimization, virtual object, frame
**Plain:** When fast, optimized code must hand control back to the slower interpreter, the runtime rebuilds the interpreter's view of the current step and values from the optimized code's state.
**Simple:** A speed-reader skipped ahead, then must hand the book to a friend. They mark the exact page and line first.

### guard condition
**Meaning:** The condition whose failure triggers deoptimization, checking types, shapes, or values the optimized code assumes.
**Usage:** "the guard condition verified the object map is unchanged."
**Related:** speculative optimization, deoptimization, check
**Plain:** A guard condition checks if the code's assumptions are correct. If not, the code slows down to handle the mistake safely.
**Simple:** The code assumes a box is empty. When it finds a toy inside, it stops the fast process and handles it carefully.

### type feedback
**Meaning:** Runtime-observed type information collected at program points that guides specialization decisions.
**Usage:** "type feedback said the call site saw only two receiver types."
**Related:** polymorphic inline cache, profiling, speculation
**Plain:** A program tracks what types of data pass through each step while running. This helps it decide how to optimize code for those specific types later.
**Simple:** A game notices that a button only gets clicked by players or enemies. It then makes the button react faster to those two groups.

### type profile
**Meaning:** A summarized record of observed types at a site, used to choose monomorphic or polymorphic strategies.
**Usage:** "the type profile marked the site as megamorphic."
**Related:** inline cache, type feedback, polymorphic
**Plain:** A type profile is a summary of the types of values seen at one place in a program. The compiler uses it to choose a simple one-type approach or a more flexible one.
**Simple:** A clerk tallies what one counter sells. If it's only coffee, the clerk preps just coffee; if tea and juice appear, preps for several.

### monomorphic call site
**Meaning:** A call site that has only ever seen one receiver type or function, ideal for inlining.
**Usage:** "the monomorphic call site was inlined completely."
**Related:** inline cache, megamorphic, inlining
**Plain:** A monomorphic call site is a place in code that has only ever called one target or seen one type. Because the target is predictable, the compiler can inline it, copying the function's code in place.
**Simple:** A shop always calls the same plumber. So the clerk copies the plumber's steps onto the form instead of looking up the number each time.

### polymorphic call site
**Meaning:** A call site that sees a small number of types, handled by a polymorphic inline cache.
**Usage:** "the polymorphic call site got a small chain of type checks."
**Related:** inline cache, megamorphic, dispatch
**Plain:** A polymorphic call site is a place in code that sees a small number of different types. The runtime handles it with a polymorphic inline cache, a short list of checks, one per seen type.
**Simple:** A doorman keeps a short list of a few regular visitors. He checks each arrival against it and sends known visitors straight to their rooms.

### megamorphic call site
**Meaning:** A call site seeing many types, too varied for inline-cache specialization, falling back to generic dispatch.
**Usage:** "the megamorphic call site lost the inline cache optimization."
**Related:** polymorphic, inline cache, dispatch
**Plain:** A megamorphic call site is a place in code that sees too many different types for inline caching to help. The runtime falls back to a slower, general lookup each time.
**Simple:** A doorman's short list can't hold all the different visitors. So he stops using it and looks up each visitor in the big directory.

### inline cache (IC)
**Meaning:** A runtime cache at a call or property access site storing the last resolved target or shape to speed up repeated access.
**Usage:** "the inline cache remembered that the property lives at offset eight."
**Related:** monomorphic call site, type feedback, dispatch
**Plain:** A program stores the location of a property or method after finding it once, so it doesn't have to search again next time.
**Simple:** You look up a friend's phone number once, then save it so you don't have to search your contacts again.

### hidden class (shape)
**Meaning:** A runtime representation of an object's layout shared among objects with the same property additions, enabling fast property lookup.
**Usage:** "adding the property created a new hidden class and invalidated the cache."
**Related:** inline cache, object shape, transition
**Plain:** When objects have the same properties, the system groups them into a hidden class. This lets the system quickly find properties without checking each object individually.
**Simple:** You add a 'color' to many boxes. The system groups them so it can find 'color' faster next time.

### map transition (shape transition)
**Meaning:** A recorded edge from one hidden class to another when a property is added, forming a shape tree.
**Usage:** "the map transition lets the VM find the shape for the added field."
**Related:** hidden class, inline cache, object
**Plain:** When an object gains a new property, the system records a change from its old form to a new form, creating a path in a shape tree.
**Simple:** Adding a new feature to a toy changes its design, and the system notes this change in a list of design updates.

### property access cache
**Meaning:** Caching the offset or resolution of a property access so subsequent accesses skip lookup.
**Usage:** "the property access cache stores the field offset."
**Related:** inline cache, hidden class, dispatch
**Plain:** A cache stores where a property is located in memory. Next time it's needed, the program goes directly to that spot instead of searching again.
**Simple:** You look up a word in a dictionary. Next time, you go straight to the page you found it on.

### virtual method dispatch
**Meaning:** Selecting the implementation of an overridden method at runtime based on the object's dynamic type.
**Usage:** "virtual method dispatch picks the subclass implementation."
**Related:** inline cache, vtable, dynamic type
**Plain:** When a method is called on an object, the program checks the object's actual type and uses the specific version of the method defined for that type, even if the method was originally defined in a parent class.
**Simple:** A drawing app has a Shape button. Pressing it on a circle draws a circle; on a square, it draws a square.

### method handle
**Meaning:** A typed, directly invokable reference to a method used by dynamic-language runtimes for fast calls.
**Usage:** "the call site bound a method handle to the target function."
**Related:** dispatch, call site, dynamic language
**Plain:** A method handle is a typed reference to a method that code can call directly. Dynamic-language runtimes use it to link a call to its target quickly.
**Simple:** You save a friend's number in your phone's favorites. Tapping it calls them directly, without searching your contacts each time.

### call site (JIT)
**Meaning:** An executable site object that links a call target and caches dispatch decisions.
**Usage:** "the call site relinked when the target changed."
**Related:** inline cache, dispatch, linkage
**Plain:** A call site is the spot in code where a function is called. It links to the chosen target and remembers that choice, relinking if the target changes.
**Simple:** A desk keeps a slip with a recipient's address. Each letter uses it, until the recipient moves and the slip is rewritten.

### dynamic language runtime
**Meaning:** The component supporting dynamic-language features such as dynamic dispatch, redefinition, and object models at runtime.
**Usage:** "the dynamic language runtime handles the duck-typed call."
**Related:** dispatch, runtime, JIT
**Plain:** A dynamic language runtime is the support code that lets flexible languages work while running. It finds the right method at call time, even when methods or objects are redefined.
**Simple:** You ask any pet to speak. At that moment, the program checks what the pet can do, so a dog barks and a parrot talks.

### scalar replacement (JIT)
**Meaning:** Splitting an object into its fields so the allocation disappears and fields become registers.
**Usage:** "scalar replacement turned the point object into two locals."
**Related:** escape analysis, allocation, optimization
**Plain:** A compiler splits an object into its fields and keeps each as a plain variable, often in a fast processor slot called a register. The object itself is never built.
**Simple:** Instead of packing a red ball and a blue ball into a box, you hold one ball in each hand. No box needed.

### bounds-check elimination
**Meaning:** Removing array bounds checks proven redundant by the JIT's range analysis.
**Usage:** "bounds-check elimination removed the per-iteration check."
**Related:** range analysis, optimization, JIT
**Plain:** The JIT compiler removes checks that confirm array indexes are valid, if it can prove they are always safe.
**Simple:** The game checks if a player's move is inside the board. Once it knows the move is always valid, it stops checking each time.

### range analysis (JIT)
**Meaning:** Computing possible value ranges to eliminate checks or choose narrow representations.
**Usage:** "the range analysis proved the index always fits in the array."
**Related:** bounds-check elimination, optimization, static analysis
**Plain:** A compiler works out the smallest and largest values a variable can have. With that, it can skip unneeded checks or store the number in less space.
**Simple:** A shelf has 10 slots. You know your slot number never passes 10, so you skip checking it each time.

### on-stack replacement (OSR)
**Meaning:** Replacing a running method's frame with optimized code while it is still executing, usually at a loop backedge.
**Usage:** "OSR moved the long-running loop into the optimized tier mid-execution."
**Related:** tier-up, loop, JIT
**Plain:** A program replaces a running loop with faster code while it's still running, usually when the loop is about to repeat.
**Simple:** A game keeps playing, but when a slow loop repeats, it switches to a faster version without stopping.

### loop OSR entry
**Meaning:** The specific backedge where execution can enter an optimized loop version while the function is already running.
**Usage:** "the loop OSR entry lets the interpreter jump into compiled code."
**Related:** OSR, loop, tier-up
**Plain:** A loop OSR entry is the point where a loop repeats, at which running code can jump into a faster compiled version of that loop without restarting the function.
**Simple:** A cook repeats a stirring step. At the end of any round, they switch to a faster recipe card without restarting the meal.

### code cache (JIT)
**Meaning:** The runtime-managed memory region holding JIT-compiled machine code.
**Usage:** "the code cache filled up and the JIT flushed cold methods."
**Related:** JIT, method, code flush
**Plain:** A code cache is a memory area where the runtime keeps machine code it compiled while running. When it fills up, it can discard rarely used code to make room.
**Simple:** You pin often-used recipes on a fridge board. When it's full, you take down the least-used one to pin a new one.

### code flush (JIT)
**Meaning:** Discarding compiled code from the cache to reclaim memory, forcing recompilation later if needed.
**Usage:** "code flushing evicted the cold methods to free space."
**Related:** code cache, JIT, recompilation
**Plain:** A compiler removes old code from memory to make space, which may need to be recompiled later if used again.
**Simple:** Your phone clears old game levels from memory to make room for new ones, and rebuilds them if you go back.

### recompilation (JIT)
**Meaning:** Compiling a method again, typically at a higher tier or with updated profile data.
**Usage:** "recompilation used the loop profile that arrived after the first pass."
**Related:** tier-up, code cache, deoptimization
**Plain:** A runtime compiles the same method again, often with stronger optimization or with new information about how the program has been using it.
**Simple:** A cook writes a quick recipe, then after seeing which steps repeat most, rewrites it to make those steps faster.

### method (in a VM)
**Meaning:** The unit of compiled code in a JIT or VM, corresponding to a function or a compiled block.
**Usage:** "the VM compiled the method once its counter crossed the threshold."
**Related:** method handle, code cache, JIT
**Plain:** In a virtual machine, a method is a function-sized unit of code that the machine runs and can compile into faster machine code.
**Simple:** A recipe card is read step by step. After you cook it many times, you write a quick version and use that.

### invocation counter
**Meaning:** A per-method count that determines when a method becomes hot enough to JIT compile.
**Usage:** "the invocation counter triggered compilation after a few thousand calls."
**Related:** tier-up, JIT, threshold
**Plain:** A counter tracks how many times a method is used. When it reaches a certain number, the system compiles the method for faster execution.
**Simple:** Every time you click a button, a hidden counter increases. After many clicks, the app changes how that button works to make it faster.

### backedge counter
**Meaning:** A counter incremented per loop iteration that triggers on-stack replacement for long-running loops.
**Usage:** "the backedge counter reached its threshold and OSR fired."
**Related:** OSR, loop, invocation counter
**Plain:** A counter increases each time a loop repeats. When it reaches a high number, the system replaces the loop with a more efficient version.
**Simple:** A cook counts each stir in a long stirring step. At a set count, the cook switches to a faster whisk and continues.

### signature (method)
**Meaning:** The type-level identity of a method (name plus parameter types) used for dispatch and linkage.
**Usage:** "the VM resolved the method by its signature at runtime."
**Related:** method, dispatch, linking
**Plain:** A method's signature is its name and the types of its parameters. It helps the program find and connect the right method to use.
**Simple:** You ask for 'add' with two whole numbers. The program matches the name and number types to pick the right 'add'.

### tractable interpreter (partial evaluation)
**Meaning:** A technique that partially evaluates a program at compile time to specialize an interpreter.
**Usage:** "the interpreter was specialized by partial evaluation."
**Related:** specialization, interpreter, optimization
**Plain:** Parts of a program whose inputs are already known are worked out before it runs. Applied to an interpreter with a fixed program, this produces a specialized, faster version.
**Simple:** A pizza shop always gets the same order from one customer, so it prepares that pizza's toppings tray ahead of time.

### bytecode rewriting
**Meaning:** Transforming bytecode before execution to faster specialized instructions or simpler forms.
**Usage:** "bytecode rewriting replaced the generic compare with its fast variant."
**Related:** quickening, interpreter, optimization
**Plain:** A system rewrites a program's bytecode, its low-level instructions, into faster specialized or simpler versions before they run.
**Simple:** A recipe says 'cut the vegetable'. Someone rewrites it as 'dice the carrot', a specific step the cook follows faster.

### constant pool (VM)
**Meaning:** The runtime table of constants, strings, and referenced members used by bytecode.
**Usage:** "the constant pool entry points at the string literal."
**Related:** bytecode, VM, symbol
**Plain:** A virtual machine keeps a list of all the fixed values and references used in the code. It looks up these values when running the program.
**Simple:** The game checks a list of all the fixed names and numbers it needs to use while playing.

### verifier (bytecode verifier)
**Meaning:** A check pass ensuring bytecode is well-typed and safe before execution.
**Usage:** "the verifier rejected the method with the stack underflow."
**Related:** bytecode, safety, VM
**Plain:** A verifier checks if bytecode is safe and follows rules before running. It stops dangerous or incorrect code from causing errors.
**Simple:** Before a game loads, it checks if the code is correct. If not, it stops the game from starting.

### garbage collector integration (JIT)
**Meaning:** Coordination between compiled code and the collector via write barriers, safepoints, and stack maps.
**Usage:** "the JIT emits write barriers because the collector needs them."
**Related:** GC, stack map, safepoint
**Plain:** Compiled code includes extra pieces the garbage collector, which frees unused memory, needs: records of memory changes, safe stopping points, and maps showing where object references are held.
**Simple:** A librarian cleans shelves. Workers log each moved book, stop at marked spots, and keep a borrowed-books list, so cleaning loses none.

### stack map
**Meaning:** A table describing where live references sit in registers and stack slots at each safepoint.
**Usage:** "the stack map lets the collector find the pointers in the frame."
**Related:** GC, safepoint, deoptimization
**Plain:** A stack map is a table saying which registers and stack slots hold live object references at each safe pause point. The garbage collector uses it to find them.
**Simple:** A map marks which desk drawers hold borrowed library books. The cleaner checks only those drawers, so none are thrown away.

### allocation elimination
**Meaning:** Removing allocations whose results are unused or can be replaced with registers.
**Usage:** "allocation elimination deleted the string builder temporary."
**Related:** escape analysis, scalar replacement, optimization
**Plain:** The compiler removes temporary memory spaces that aren't needed or can be stored in faster processor parts instead.
**Simple:** The app deletes a box holding a number that no one will look at, freeing up space for other tasks.

### exception handling (JIT)
**Meaning:** The compiled-code representation of try/catch/finally with exception tables and landing pads.
**Usage:** "the JIT emitted the exception table for the method's handler."
**Related:** exception, landing pad, runtime
**Plain:** The compiler creates a table recording which code ranges have error handlers. When an error happens, the program uses the table to jump to the matching handler.
**Simple:** A note lists what to do if milk spills while cooking. When it spills, the cook checks the note and goes to that step.

### synchronization (JIT)
**Meaning:** Lowering language-level monitors and locks to runtime calls or atomic instructions in compiled code.
**Usage:** "the JIT inflated the lock into a runtime monitor call."
**Related:** lock, runtime, atomics
**Plain:** A language lets code lock an object so one task uses it at a time. The JIT compiler, which makes machine code as a program runs, turns that lock into runtime calls or indivisible processor instructions.
**Simple:** A rule says one cook per stove. The kitchen turns it into a real latch on the stove door; a cook who finds it latched waits.

### biased locking
**Meaning:** An optimization that assigns lock ownership handling to one thread, avoiding atomic operations until contention.
**Usage:** "biased locking made the single-threaded lock nearly free."
**Related:** synchronization, lock, optimization
**Plain:** The runtime lets one thread favor a lock, so it can retake it without costly atomic steps (indivisible updates that guard against clashes). When another thread competes, the shortcut ends.
**Simple:** A cabin's usual guest walks in freely with a key. When a second guest asks, the front desk must check every entry.

### profile deoptimization
**Meaning:** Deoptimizing code because its collected profile changed enough to invalidate decisions.
**Usage:** "profile deoptimization kicked in when the call site turned polymorphic."
**Related:** deoptimization, type feedback, speculation
**Plain:** Optimized code is built on assumptions from observed behavior. When the behavior changes enough to break those assumptions, the runtime drops back to slower, general code.
**Simple:** A cook preps only tea because every order was tea. When a coffee order arrives, she drops the shortcut and follows full steps.

### interpreter-only mode
**Meaning:** Running without JIT compilation for deterministic startup or testing.
**Usage:** "interpreter-only mode makes the test reproducible."
**Related:** interpreter, JIT, testing
**Plain:** The program runs without turning code into faster machine instructions while running. Startup and behavior become more predictable, which helps testing.
**Simple:** A musician plays every song straight from sheet music, never improvising, so each performance sounds the same.

### tiered AOT (profile ahead of time)
**Meaning:** An AOT compiler guided by a previously collected profile to emit optimized code before runtime.
**Usage:** "profile ahead-of-time compilation baked the hot-path decisions into the binary."
**Related:** AOT, PGO, profile
**Plain:** A compiler builds optimized machine code before the program runs, guided by notes collected in earlier runs about which parts are used most.
**Simple:** A delivery driver plans tomorrow's route using last week's notes on which streets got the most orders.

### runtime profiler
**Meaning:** The sampling mechanism that observes running code to find hot methods and call-site types for the JIT.
**Usage:** "the runtime profiler found the hot methods after a second."
**Related:** sampling profiling, JIT, type feedback
**Plain:** A runtime profiler checks which parts of a program are used most often while it runs. It helps the JIT compiler decide where to optimize.
**Simple:** The app tracks which buttons you tap most. It then makes those buttons faster next time.

### deoptimization threshold
**Meaning:** A limit on deoptimizations before the runtime stops optimizing or keeps the method at a low tier.
**Usage:** "the method hit the deoptimization threshold and stayed interpreted."
**Related:** deoptimization, tier, bailout
**Plain:** A compiler stops changing how a method works after too many failed optimizations. It keeps the method simple to avoid wasting resources.
**Simple:** A game tries to speed up a slow part, but after too many fails, it just lets that part run normally.

### compiled code linking (patch point)
**Meaning:** A site where the JIT can patch in a new call target, patchable by the runtime when linkage changes.
**Usage:** "the patch point let the runtime relink the call to the optimized method."
**Related:** call site, dispatch, linkage
**Plain:** The JIT compiler inserts a special spot in the code where it can later change which function is called, allowing the program to adapt as it runs.
**Simple:** The game adjusts its rules mid-play by replacing a button's action with a new one when a power-up is used.

### recompilation unit (inlining context)
**Meaning:** The set of methods that must be recompiled together when an inlined callee changes.
**Usage:** "the inlined helper's change invalidated the recompilation unit."
**Related:** inlining, recompilation, dependency
**Plain:** Inlining copies a helper method's body into its caller. If the helper changes, every method holding a copy must be recompiled together; that group is the recompilation unit.
**Simple:** A teacher copies one rule sheet into three handouts. When the rule changes, all three handouts must be reprinted together.

### deopt-on-inlining
**Meaning:** The deoptimization point inserted at the boundary of an inlined call to reconstruct the inlined frame's state.
**Usage:** "deopt-on-inlining metadata let the debugger show the inlined caller."
**Related:** deoptimization, inlining, frame state
**Plain:** Inlining merges a called method into its caller, so the separate call frame disappears. At that boundary, the compiler saves details so the runtime can rebuild the missing frame when falling back.
**Simple:** A cook merges two recipe cards into one but notes where the second began, so a helper can split them back.

### speculative inlining
**Meaning:** Inlining a call based on observed types, guarded so a different type still works.
**Usage:** "speculative inlining applied because the call site stayed monomorphic."
**Related:** inlining, guard, type feedback
**Plain:** A compiler inserts a function directly where it's called, assuming the input type won't change. If the type does change, it safely reverts to the original call.
**Simple:** The compiler copies a recipe into a cake recipe, assuming the same ingredients. If a different ingredient is used later, it switches back to the original recipe.

### feedback vector
**Meaning:** The per-function array holding type feedback and counters used by the JIT.
**Usage:** "the feedback vector shows the branch was never taken."
**Related:** type feedback, profile, JIT
**Plain:** A feedback vector is a per-function record the runtime fills in while code runs, noting which data types appear and how often parts run. The JIT reads it to optimize.
**Simple:** A cook keeps a notecard for each recipe, ticking every step used and ingredient type. Later the chef speeds up the most-ticked steps.

### deopt reason
**Meaning:** The recorded cause explaining why a deoptimization occurred, useful for diagnosing JIT performance.
**Usage:** "the deopt reason pointed to the wrong type at the call site."
**Related:** deoptimization, profiling, diagnostics
**Plain:** A deopt reason is the recorded cause for why optimized code was abandoned for slower code. Developers read it to find out why a program lost speed.
**Simple:** A van's express route fails when an oversized package arrives. The driver logs 'package too big', so the manager can fix the cause.

### fast path (JIT)
**Meaning:** The specialized optimized path for the common case, with the slow path handling the rest.
**Usage:** "the fast path skipped the generic dictionary lookup."
**Related:** slow path, speculation, guard
**Plain:** A compiler takes the most common way to do a task and makes it as quick as possible. The less common ways are handled separately.
**Simple:** A car's main road is smooth and fast. The dirt paths are for when the main road is blocked.

### slow path (JIT)
**Meaning:** The fallback code handling uncommon cases, often a runtime call or deoptimization.
**Usage:** "the slow path calls the generic helper for exotic shapes."
**Related:** fast path, runtime call, guard
**Plain:** The slow path is fallback code that takes over when the common-case assumption doesn't hold. It handles unusual cases in a general, slower way, sometimes by calling the runtime or abandoning optimized code.
**Simple:** A cashier scans normal items quickly. For an item with no barcode, she looks it up in a book, which takes longer.

### runtime call (JIT)
**Meaning:** A call from compiled code into the VM runtime for operations the compiler cannot inline.
**Usage:** "the allocation lowered to a runtime call."
**Related:** call, runtime, lowering
**Plain:** A runtime call is when compiled code hands a job, like creating an object, to the virtual machine's built-in routines because the compiler can't write that job directly into the code.
**Simple:** A fast assembly line can't build a custom cake, so a worker sends that order to the special kitchen and waits.

### deoptimization point metadata
**Meaning:** The per-guard data needed to rebuild interpreter state during deoptimization.
**Usage:** "the deoptimization point metadata maps virtual registers to values."
**Related:** frame state, deoptimization, metadata
**Plain:** Deoptimization point metadata is the saved information at each check in optimized code. It lets the runtime rebuild the interpreter's variables and position when the code must fall back.
**Simple:** A chef notes which step she is on and what is on the counter, so a new cook can continue exactly there.

### JIT warmup
**Meaning:** The startup period during which code runs interpreted or at a low tier before optimization.
**Usage:** "JIT warmup dominates the benchmark's first second."
**Related:** tiered compilation, startup, benchmark
**Plain:** JIT warmup is the early period when a program runs interpreted or lightly optimized code while the runtime watches it. Once busy code is optimized, speed improves.
**Simple:** A new web app answers its first requests slowly. After seeing the same requests repeatedly, the runtime speeds up that code.

### startup latency
**Meaning:** The time from process launch to the point where the program runs at steady-state speed.
**Usage:** "tiered compilation trades startup latency for peak speed."
**Related:** warmup, AOT, tiered compilation
**Plain:** The time between launching a program and the moment it reaches its normal running speed.
**Simple:** A car's engine is cold at first. The time until it drives smoothly is the warm-up wait.

### peak throughput
**Meaning:** The sustained execution rate after JIT compilation has optimized the hot paths.
**Usage:** "the JIT reaches its peak throughput after profiling."
**Related:** tier, warmup, optimization
**Plain:** After warmup, the compiler has optimized the most-used code. Peak throughput is the highest steady rate of work the program sustains from then on.
**Simple:** A new cashier is slow while learning the usual orders. Once routines are practiced, she serves customers at her steady fastest rate.

### deoptimization cost
**Meaning:** The runtime overhead incurred when optimized code falls back, including state reconstruction.
**Usage:** "frequent deoptimization cost more than the optimization saved."
**Related:** deoptimization, bailout, threshold
**Plain:** When optimized code has to revert to a slower version, the time it takes to switch and rebuild the state is the deoptimization cost.
**Simple:** A car's turbo boosts speed, but when it overheats and turns off, the time to cool down and restart slows the car more than the boost helped.

### inline cache hit ratio
**Meaning:** The fraction of call-site visits served by the inline cache without a miss.
**Usage:** "the inline cache hit ratio tells us if the site stays monomorphic."
**Related:** inline cache, profile, dispatch
**Plain:** An inline cache remembers the result of a call lookup at one call site. The hit ratio is the share of visits answered from that memory instead of a new lookup.
**Simple:** A waiter remembers a regular's usual order. Counting how often his memory is right versus looking it up gives the hit ratio.

### VM interpreter fallback
**Meaning:** Executing a method in the interpreter after compilation is disabled or invalidated.
**Usage:** "the VM interpreter fallback kept the error path working."
**Related:** interpreter, deoptimization, fallback
**Plain:** When compiled code is disabled or no longer valid, the virtual machine runs the method with its interpreter instead. This is slower but keeps the program working.
**Simple:** A shop's fast scanner is switched off as out of date, so the cashier types each price by hand. Orders still finish, slowly.

### debug mode (interpreter)
**Meaning:** A runtime mode with reduced optimization to improve debugging and determinism.
**Usage:** "debug mode disabled the JIT so breakpoints behave."
**Related:** debugger, JIT, determinism
**Plain:** Debug mode runs a program with optimizations such as JIT compiling turned down or off. Pauses at breakpoints then match the source code, and runs behave more predictably.
**Simple:** A teacher reads a recipe one step at a time instead of combining steps, so you can stop at any step and inspect the bowl.

### interpreter profiling
**Meaning:** Collecting type and branch data while interpreting to guide later compilation.
**Usage:** "interpreter profiling provides the initial type feedback."
**Related:** interpreter, type feedback, profile
**Plain:** An interpreter tracks what types of data are used and which paths are taken during a program's run. This data helps the compiler make better decisions when converting code to machine language.
**Simple:** You run a program, and it notes which numbers are used and which choices are made. Later, the compiler uses these notes to make the program run faster.

### JVM (Java Virtual Machine)
**Meaning:** A virtual machine that loads and runs Java bytecode with garbage collection and JIT compilation. Java, Kotlin, Scala and Clojure all compile to it, so their programs run on any platform with a JVM.
**Usage:** "The service is fine; the JVM was just spending seconds in GC pauses."
**Related:** JIT compilation, garbage collection, bytecode
**Plain:** The JVM is a program that runs Java-style software on any computer. Code is built once and the JVM handles the differences between machines.
**Simple:** Like a universal adapter that lets one appliance work in any country's sockets.

### WebAssembly (Wasm)
**Meaning:** A portable, sandboxed binary instruction format that languages such as C, C++ and Rust compile to, running at near-native speed in browsers and standalone runtimes. It interoperates with JavaScript and host APIs through imports and exports.
**Usage:** "We compiled the image codec to Wasm so the browser decodes it client-side."
**Related:** WASM modules (WebAssembly plugins), JavaScript, sandbox
**Plain:** WebAssembly is a compact format that lets programs written in many languages run fast and safely inside web browsers and other hosts.
**Simple:** Like a shipping container: any factory can pack goods into it and any port can handle it.

### CLR (Common Language Runtime, .NET runtime)
**Meaning:** The .NET virtual machine that loads assemblies containing CIL (Common Intermediate Language) bytecode, JIT- or ahead-of-time-compiles it to native code, and provides garbage collection, type safety, exceptions and interop. C#, F# and VB.NET all target it.
**Usage:** "The CLR tiered JIT recompiles hot methods, so warm-up numbers look worse than steady state."
**Related:** JIT compiler, bytecode, garbage collection (GC), JVM (Java Virtual Machine)
**Plain:** The engine that runs .NET programs. It takes an in-between code form, turns it into instructions the computer understands, and manages memory automatically.
**Simple:** Like a universal adapter that lets programs written in several languages all plug into the same socket and run.

### stack machine vs register machine
**Meaning:** Two virtual machine designs: a stack machine takes operands from and pushes results onto an operand stack, giving compact bytecode; a register machine names virtual registers in each instruction, needing fewer instructions and dispatches per operation.
**Usage:** "Moving the interpreter from a stack machine to a register machine cut instruction dispatches by about a third."
**Related:** bytecode, interpreter, virtual machine (VM), instruction dispatch
**Plain:** Two ways to design a software engine that runs code: one keeps values in a pile and works on the top, the other keeps them in numbered slots.
**Simple:** Doing sums with a stack of plates, always using the top ones, versus using labelled jars where you name which jars to add.

### meta-compilation JIT (meta-tracing, partial evaluation; RPython, Truffle/Graal)
**Meaning:** A technique for deriving a JIT compiler from an interpreter: RPython traces the interpreter as it runs a user program (meta-tracing), while Truffle/Graal partially evaluates it, both yielding optimized machine code. Language authors write only an interpreter.
**Usage:** "We got a JIT for our DSL for free by writing the interpreter on Truffle and letting Graal partially evaluate it."
**Related:** tracing JIT (trace compilation), partial evaluation, interpreter, JIT compiler
**Plain:** A way to build a fast language engine by writing only a simple step-by-step runner; a framework then turns that runner into a fast compiler automatically.
**Simple:** Like teaching someone a dance step by step, and a machine watches and produces a smooth, fast version of the routine.

### tracing JIT (trace compilation)
**Meaning:** A JIT that records the operations actually executed along a hot path, usually a loop iteration, and compiles that linear trace with guards that exit to the interpreter if assumptions such as types or branches change.
**Usage:** "The tracing JIT bails out on that branch every time, so the loop never stays in compiled code."
**Related:** JIT compiler, guard (deoptimization), hot loop, meta-compilation JIT (meta-tracing, partial evaluation; RPython, Truffle/Graal)
**Plain:** A speed-up trick where the program watches the path it runs most often and turns exactly that path into fast machine code, with checks for when things change.
**Simple:** Recording your usual commute and making it a fast lane; if a road is closed, you drop back to normal driving.

### tree-walking interpreter (AST interpreter)
**Meaning:** An interpreter that runs a program by visiting the nodes of its syntax tree directly, without producing bytecode. It is the easiest kind to write, but following pointers for every operation makes it slow.
**Usage:** "Start with a tree-walking interpreter and add bytecode once the language settles."
**Related:** AST, bytecode VM, interpreter, visitor pattern
**Plain:** The simplest way to run a program: read its structure piece by piece and do what each piece says.
**Simple:** Cooking while reading the recipe line by line, turning back a page every time it says "see above".

### Cranelift
**Meaning:** A code generator written in Rust that favours fast compilation over peak code quality. Wasmtime uses it to compile WebAssembly, and it is available as an alternative Rust backend for quicker debug builds.
**Usage:** "Use the Cranelift backend for local debug builds and keep LLVM for releases."
**Related:** LLVM, Wasmtime, just-in-time compiler, compile-time optimization tradeoffs
**Plain:** A component that turns code into machine instructions very quickly, with slightly less polish.
**Simple:** A line cook who plates fast rather than a chef who decorates every dish.

### copy-and-patch compilation
**Meaning:** A JIT technique that prepares machine code snippets for each operation at build time, then copies them together at runtime and fills in addresses and constants. It compiles extremely fast with decent code quality; CPython's experimental JIT uses it.
**Usage:** "Copy-and-patch gives us a baseline JIT without shipping LLVM to users."
**Related:** baseline JIT, relocation, bytecode, CPython
**Plain:** A quick way to build fast code while a program runs, by gluing together ready-made pieces and filling gaps.
**Simple:** Assembling a letter from prepared paragraphs and just writing in the names.

### V8 compilation tiers (Ignition, Sparkplug, Maglev, TurboFan)
**Meaning:** The stages of the JavaScript engine in Chrome and Node.js: the Ignition interpreter runs bytecode, Sparkplug produces quick unoptimized code, Maglev lightly optimized code and TurboFan heavily optimized code. Hot functions move up, and wrong type assumptions send them back down.
**Usage:** "The function keeps bouncing between V8's tiers, because it's called with both numbers and strings."
**Related:** tiered compilation, deoptimization, inline cache, JavaScript
**Plain:** The browser first runs code simply, then spends more effort on the parts used most.
**Simple:** Walk a path once, then lay gravel, and pave it only when everyone uses it.

### HotSpot (C1 and C2 compilers)
**Meaning:** The standard Java virtual machine in OpenJDK, named after finding and compiling frequently run methods. It interprets first, then compiles with the fast C1 and the heavily optimizing C2, and provides garbage collectors such as G1 and ZGC.
**Usage:** "HotSpot hasn't compiled that method yet, so the first thousand requests are slow."
**Related:** JVM, tiered compilation, GraalVM Native Image, JIT warmup
**Plain:** The usual engine that runs Java programs and speeds up the parts used most often.
**Simple:** A gym trainer who watches which exercises you do most and perfects exactly those.

### GraalVM Native Image
**Meaning:** A tool that compiles a Java application ahead of time into a standalone executable that starts in milliseconds and uses less memory. It assumes a closed world, so reflection and dynamic class loading need configuration, and builds are slow.
**Usage:** "The Native Image binary fails at runtime because that class is only reached by reflection."
**Related:** ahead-of-time compiler, JVM, startup latency, reflection
**Plain:** A way to turn a Java program into one ready-to-run file that starts almost at once.
**Simple:** A packed suitcase by the door: quick to leave, but you can't grab what you forgot.

### LuaJIT
**Meaning:** A very fast tracing JIT compiler and runtime for Lua, largely compatible with Lua 5.1, with an FFI for calling C directly. It is widely embedded in games and in the OpenResty web platform; newer Lua features are mostly missing.
**Usage:** "The mods run on LuaJIT, so integer division from Lua 5.3 won't parse."
**Related:** tracing JIT, Lua, FFI, just-in-time compiler
**Plain:** A very fast program for running code in the small language Lua, often built into games.
**Simple:** A tuned vintage car: older model, yet it overtakes most new ones.

### WASI (WebAssembly System Interface)
**Meaning:** A set of standard interfaces that give WebAssembly modules controlled access to files, clocks, networking and more outside the browser. Access is granted explicitly by the host. WASI 0.3, ratified in June 2026, added native async on top of the component model.
**Usage:** "The module can't open that file because the host never granted the directory through WASI."
**Related:** WebAssembly, WebAssembly Component Model, Wasmtime, capability-based security
**Plain:** Agreed rules for how sandboxed programs may ask the computer for things such as files.
**Simple:** A hotel key card that opens only the doors the front desk enabled.

### WebAssembly Component Model (WIT)
**Meaning:** A standard for packaging WebAssembly modules with typed interfaces, described in the WIT language, so components from different languages can be combined. Strings, records and results are translated between them, with no shared memory.
**Usage:** "Define the plugin API in WIT, then authors can write components in Rust, Go or JavaScript."
**Related:** WebAssembly, WASI, FFI, language binding
**Plain:** A way to join program parts written in different languages without them needing to know each other.
**Simple:** Building bricks from different makers that all share the same studs.

### Wasmtime
**Meaning:** A standalone WebAssembly runtime from the Bytecode Alliance, used on the command line or embedded in other programs. It compiles modules with Cranelift, supports WASI and components, and can limit memory and execution time.
**Usage:** "Embed Wasmtime to run customer scripts and set a fuel limit, so a loop can't hang us."
**Related:** WASI, Cranelift, WebAssembly, sandbox
**Plain:** A program that safely runs WebAssembly code outside a web browser.
**Simple:** A bouncy castle: visitors can go wild inside, but the walls keep everything else safe.

### WasmGC (WebAssembly garbage collection)
**Meaning:** A WebAssembly extension with structs and arrays managed by the host's garbage collector. Languages such as Kotlin, Dart and Java can then compile to small modules without shipping their own collector.
**Usage:** "The Kotlin build shrank a lot once we could target WasmGC instead of bundling a collector."
**Related:** WebAssembly, garbage collection, Kotlin, linear memory
**Plain:** An addition that lets web programs use the browser's own memory cleanup instead of bringing one along.
**Simple:** Using the city's bin collection instead of buying your own garbage truck.

### linear memory (WebAssembly memory)
**Meaning:** The contiguous, growable byte array that a WebAssembly module uses as its memory. Every access is bounds-checked against it, so a bug can corrupt the module's own data but cannot reach the host's; JavaScript sees it as an ArrayBuffer, which is detached when the memory grows.
**Usage:** "The typed array broke because linear memory grew; create the view again after each call."
**Related:** WebAssembly, bounds check, sandbox, allocator
**Plain:** The one block of memory a WebAssembly program may use. It can't reach anything outside.
**Simple:** A single notepad: scribble wherever you like on it, but the desk stays clean.

### wasm-bindgen
**Meaning:** A Rust tool and library that generates the JavaScript glue for calling between WebAssembly and JavaScript, including strings, closures and browser APIs. Each crossing may copy data, so many tiny calls can be slower than one large one.
**Usage:** "Batch the points into one array, because each wasm-bindgen call copies its arguments."
**Related:** WebAssembly, language binding, crate, Emscripten
**Plain:** A tool that writes the translator code between Rust and JavaScript.
**Simple:** An interpreter at a meeting: better one full sentence at a time than word by word.

### Binaryen (wasm-opt)
**Meaning:** A compiler toolchain library for WebAssembly, best known for wasm-opt, which optimizes finished modules for size or speed. Emscripten and several other language toolchains run it as a last step.
**Usage:** "Run wasm-opt with -Oz on the module before publishing, it saved us another 15 percent."
**Related:** WebAssembly, size optimization, Emscripten, post-link optimization
**Plain:** A tool that makes finished WebAssembly programs smaller and faster.
**Simple:** Vacuum-packing clothes after the suitcase has been packed.

### WAT (WebAssembly text format)
**Meaning:** The human-readable form of WebAssembly, written as nested s-expressions and convertible to and from the binary .wasm format. It is used for reading, debugging and small hand-written tests.
**Usage:** "Convert the module to WAT and check whether the import really has that name."
**Related:** WebAssembly, assembly, macro s-expression, disassembly
**Plain:** A readable way to write down WebAssembly programs, which normally are just numbers.
**Simple:** Sheet music for a tune that otherwise exists only on a recording.
