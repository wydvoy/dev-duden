### SSA (static single assignment)
**Meaning:** An IR property where every variable is assigned exactly once, making data dependencies explicit and enabling phi functions at merge points.
**Usage:** "we lower everything into SSA form before optimizing;";
**Related:** phi function, CFG, use-def chain
**Plain:** A compiler rewrites code so each variable is assigned exactly once, using new names for later values. Where two code paths join, a phi function picks the right version.
**Simple:** A recipe says 'sauce = tomato', later 'sauce = cream'. The compiler renames them sauce1 and sauce2, so each name is filled once.

### control flow graph (CFG)
**Meaning:** A graph of basic blocks connected by edges representing possible execution paths, including branches and loops.
**Usage:** "run the analysis over the CFG;";
**Related:** basic block, dominance, loop
**Plain:** A compiler maps a program's steps into a graph. Each block shows a sequence of commands, and edges show how the program might jump between them.
**Simple:** Imagine a recipe with steps that can skip ahead or loop. The graph shows all the possible paths through the recipe.

### basic block
**Meaning:** A straight-line run of instructions with a single entry and single exit, no internal branches.
**Usage:** "split the function into basic blocks;";
**Related:** CFG, leader, straight-line code
**Plain:** A basic block is a run of instructions with one way in and one way out. Once it starts, every instruction runs in order, with no branches in the middle.
**Simple:** A recipe says: chop, mix, bake. You can't jump in at 'mix' or leave early, so these three steps form one block.

### phi function
**Meaning:** An SSA pseudo-instruction that selects a value depending on which predecessor block control arrived from.
**Usage:** "insert phi nodes at the join point;";
**Related:** SSA, dominance frontier, merge
**Plain:** A phi function chooses a value based on which path of code was taken to reach a point. It helps track different data values from separate code paths.
**Simple:** A road splits into two, each leading to a different store. At the end, a sign picks which store's item you get based on which road you took.

### dominance
**Meaning:** A relation where block A dominates block B if every path to B passes through A, used for SSA construction and optimizations.
**Usage:** "compute the dominance frontier for phi placement;";
**Related:** immediate dominator, dominance frontier, post-dominance
**Plain:** In code structure, block A dominates block B if every path to B must go through A first. This helps organize and simplify code during optimization.
**Simple:** Imagine a maze where every path to the treasure room must pass through a guard post. The guard post dominates the treasure room.

### immediate dominator
**Meaning:** The closest unique node that dominates a given CFG node, forming the dominator tree.
**Usage:** "build the dominator tree from the immediate dominators;";
**Related:** dominator tree, dominance, SSA
**Plain:** A block's immediate dominator is the nearest block that every path to it must pass through. Of all its dominators, it is the one closest to it.
**Simple:** Every route to the treasure room passes the town gate, then the castle guard. The castle guard is nearest, so it's the immediate dominator.

### def-use chain
**Meaning:** The links between each variable definition and the uses it reaches, the data skeleton of SSA.
**Usage:** "walk the def-use chain to find dead assignments;";
**Related:** SSA, DCE, dataflow
**Plain:** A compiler tracks where each variable is defined and where that value is used later. This helps find assignments whose values are never used, so they don't affect the result.
**Simple:** You note 'sugar = 2' but never use sugar again. Following the chain from that note finds no uses, so the compiler can drop it.

### use-def chain
**Meaning:** For each use of a value, the definition that provides it, the reverse direction of def-use chains.
**Usage:** "the use-def chain tells us the value is never redefined;";
**Related:** def-use chain, SSA, live variables
**Plain:** For each place a variable's value is used, a use-def chain points back to the assignment that supplied that value. It lets a compiler trace where a value came from.
**Simple:** A recipe says 'add the sauce'. You follow the chain back to the step that made the sauce, so you know which batch it is.

### dataflow analysis
**Meaning:** A framework that computes facts at each program point by propagating them along CFG edges until a fixed point.
**Usage:** "this is a classic dataflow analysis over the CFG;";
**Related:** lattice, fixed point, live variables
**Plain:** A compiler works out facts at each point in a program by passing them along the paths code can take. It repeats until a full pass changes nothing.
**Simple:** You pass a note through a loop of coworkers, and each adds details. When a full round adds nothing new, you stop.

### live variable analysis
**Meaning:** A dataflow analysis determining which variables hold values that will be read before being overwritten at each point.
**Usage:** "liveness drives the register allocator;";
**Related:** liveness, register allocation, dataflow
**Plain:** A compiler finds, at each point, which variables still hold a value that will be read later before being overwritten. It uses this to decide which values to keep in the processor's few fast storage slots.
**Simple:** You write a number on a sticky note. If you'll read it later, you keep it handy; if you'll overwrite it unread, you toss it.

### available expressions analysis
**Meaning:** A forward dataflow analysis computing which expressions are guaranteed already computed on every path to a point.
**Usage:** "available expressions feed the GVN pass;";
**Related:** GVN, CSE, dataflow
**Plain:** A compiler finds expressions already computed on every path leading to a point, with their inputs unchanged since. Code there can reuse the earlier result instead of computing it again.
**Simple:** You add a+b on both the 'yes' and 'no' paths. Later you need a+b again, and since a and b are unchanged, you reuse it.

### constant folding
**Meaning:** Evaluating expressions with constant operands at compile time, replacing them with their results.
**Usage:** "the compiler constant-folds 2 + 3 into 5;";
**Related:** constant propagation, peephole, compile-time evaluation
**Plain:** The compiler calculates the result of math operations using only numbers at compile time, replacing the operation with the result.
**Simple:** The compiler sees 2 + 3 in your code and changes it to 5 before the program runs.

### constant propagation
**Meaning:** Replacing variables known to always hold a constant value with that constant throughout their live ranges.
**Usage:** "constant propagation collapses the conditional;";
**Related:** constant folding, sparse conditional, specialization
**Plain:** A compiler replaces variables that always have the same value with that value wherever they are used in the code.
**Simple:** You write a number in a box that never changes. The compiler uses that number directly instead of the box everywhere.

### sparse conditional constant propagation (SCCP)
**Meaning:** A combined algorithm that propagates constants and prunes unreachable code in a single fixed-point pass.
**Usage:** "SCCP handles both the constants and the dead branches;";
**Related:** constant propagation, DCE, partial redundancy
**Plain:** A compiler step that finds values that are always the same and removes code that can never run. It handles both together in one pass because each finding can reveal the other.
**Simple:** A program sets mode to 2, then says 'if mode is 3, do X'. The compiler sees the test never passes and deletes X.

### copy propagation
**Meaning:** Replacing uses of a variable with the variable it was assigned from when the values are known equal.
**Usage:** "copy propagation cleans up the SSA phis;";
**Related:** SSA, simplification, value numbering
**Plain:** When one variable is just a copy of another and neither has changed, the compiler uses the original variable instead of the copy. The copy may then become unused.
**Simple:** You write y = x, then use y in a sum. The compiler uses x there instead, since y is only a copy.

### common subexpression elimination (CSE)
**Meaning:** Eliminating recomputation of an expression whose value is already available and unchanged.
**Usage:** "CSE hoists the repeated address computation;";
**Related:** GVN, available expressions, redundancy
**Plain:** A compiler spots a calculation repeated with the same unchanged inputs. It does the calculation once and reuses that result in the other places.
**Simple:** You work out price times quantity for a receipt, then need it again. Since neither number changed, you reuse the first answer.

### global value numbering (GVN)
**Meaning:** Assigning numbers to equivalent expressions across a function to find and remove value redundancies.
**Usage:** "GVN unifies the two identical loads;";
**Related:** CSE, hashconsing, redundancy elimination
**Plain:** A compiler gives the same number to expressions that must produce the same value, even in different places in a function. Expressions sharing a number are repeats, so extras can be removed.
**Simple:** Two spots in a program both compute price times quantity, with unchanged numbers. The compiler tags both with one label, computes once, and reuses the answer.

### dead code elimination (DCE)
**Meaning:** Removing computations whose results never flow to a store, return value, or side effect.
**Usage:** "DCE drops the unused multiply;";
**Related:** liveness, SSA, side effects
**Plain:** A compiler removes parts of the code that do not affect the final result or any visible action. It deletes calculations that are never used or stored.
**Simple:** You write a math problem that doesn't get used. The compiler deletes it before the app runs.

### dead store elimination (DSE)
**Meaning:** Removing stores to memory locations whose stored values are overwritten before being read.
**Usage:** "DSE removes the redundant initialization;";
**Related:** DCE, liveness, memory
**Plain:** A compiler removes a write to memory when a later write replaces that value before anything reads it.
**Simple:** You write 5 on a sticky note, then write 9 over it before anyone reads it. The compiler skips the first write.

### loop-invariant code motion (LICM)
**Meaning:** Hoisting computations that produce the same value on every loop iteration out of the loop body.
**Usage:** "LICM pulls the division out of the loop."
**Related:** hoisting, loop, invariants
**Plain:** A compiler moves calculations that don't change during a loop to before the loop starts, so they only run once.
**Simple:** You divide 10 by 2 inside a loop that runs 100 times. The compiler moves the division outside so it only happens once.

### strength reduction
**Meaning:** Replacing expensive operations with cheaper equivalent ones, like induction variable multiplication into addition.
**Usage:** "strength reduction turns the power into repeated adds;";
**Related:** induction variables, loops, arithmetic
**Plain:** A compiler swaps an expensive operation for a cheaper one that gives the same result. For example, a multiplication inside a loop can become an addition to a running total.
**Simple:** A loop needs 4, 8, 12, 16. Instead of multiplying the counter by 4 each time, the compiler adds 4 to the last answer.

### induction variable elimination
**Meaning:** Removing loop counters that are computed but never used after loop analysis.
**Usage:** "the induction variable is dead, so it gets eliminated;";
**Related:** strength reduction, loops, DCE
**Plain:** A compiler removes loop counters that are not needed, either because nothing uses them or because another counter in the loop can supply the same value.
**Simple:** A loop tracks step count and distance walked, always 4 feet per step. The compiler tracks only distance and stops when it reaches the end.

### loop unrolling
**Meaning:** Duplicating the loop body a fixed number of times to cut loop overhead and expose parallelism.
**Usage:** "unroll the inner loop by four;";
**Related:** loop overhead, vectorization, epilogue
**Plain:** A compiler copies the code inside a loop multiple times to reduce the number of times it has to check the loop's condition and potentially allow tasks to be done at the same time.
**Simple:** The app repeats the same step four times in a row instead of using a loop, so it doesn't have to check each time if it should stop.

### loop fission (loop distribution)
**Meaning:** Splitting one loop with multiple independent computations into separate loops for better cache and vectorization behavior.
**Usage:** "loop fission separates the reduction from the output writes;";
**Related:** loop fusion, tiling, cache
**Plain:** A compiler splits one loop that does several independent jobs into separate loops, one per job. Each smaller loop then works on less data at a time.
**Simple:** One loop totals a list and copies it, and neither job needs the other. The compiler splits it into a totaling loop and a copying loop.

### loop fusion
**Meaning:** Merging adjacent loops over the same iteration space into one to reduce iteration overhead and improve locality.
**Usage:** "loop fusion combines the two passes;";
**Related:** loop fission, locality, iteration space
**Plain:** Loop fusion merges two neighboring loops that go over the same range into one loop. The program then steps through the data once instead of twice.
**Simple:** You stamp every card in a pile, then sign every card. Doing both as you pick up each card means handling the pile once.

### loop tiling (blocking)
**Meaning:** Restructuring nested loops into rectangular chunks so working sets fit in cache.
**Usage:** "tiling improves the reuse distance;";
**Related:** cache blocking, locality, nested loops
**Plain:** Loop tiling reorganizes nested loops to work on small blocks of data at a time. Each block fits in the cache, the computer's small fast memory, so it can be reused before moving on.
**Simple:** You must reread a big grid of numbers often. You copy one small patch to your desk, finish all work on it, then fetch the next.

### loop interchange
**Meaning:** Swapping the nesting order of loops to improve memory access locality or enable vectorization.
**Usage:** "interchange the loops so the inner loop strides by one;";
**Related:** locality, vectorization, nested loops
**Plain:** Loop interchange swaps which loop sits inside the other. The program then reads memory in order, one neighboring item after another, instead of jumping around.
**Simple:** A grid sits in memory row by row. Reading down a column jumps far each step, so the compiler swaps loops to read along rows.

### partial redundancy elimination (PRE)
**Meaning:** Making a computation fully available along all paths, by hoisting it or sinking duplicate copies.
**Usage:** "PRE eliminates the branchy duplication;";
**Related:** CSE, lazy code motion, hoisting
**Plain:** A compiler finds a calculation that is repeated on only some routes through the code. It adds the calculation on the other routes so every route has the result, then removes the repeat.
**Simple:** Some days you check weather before leaving, other days not, but always at lunch. Checking every morning lets you skip lunch's check.

### lazy code motion
**Meaning:** The algorithm behind PRE that computes where to place a computation so it is executed exactly once per path.
**Meaning-note:** places computations at the earliest safe point and sinks them past redundant branches;
**Usage:** "lazy code motion schedules the guard expression;";
**Related:** PRE, hoisting, sinking
**Plain:** Lazy code motion is a way to remove calculations repeated on some routes. It places each calculation at the latest safe point that still removes the repeats, so no route does extra work.
**Simple:** Before a shared checkout, one path already totaled the bill. The other path totals it right before checkout, not earlier, so each path does it once.

### alias analysis (pointer analysis)
**Meaning:** Determining whether two memory references may refer to the same location, deciding when reordering or caching is safe.
**Usage:** "the alias analysis proves the pointers do not overlap;";
**Related:** may-alias, no-alias, memory disambiguation
**Plain:** Alias analysis checks whether two memory references might point to the same location. If they might, the compiler must not reorder or cache around them as if they were separate.
**Simple:** Two sticky notes might both name the same drawer. If they might, changing the drawer through one note means the other note's view is outdated.

### no-alias (restrict) analysis
**Meaning:** Proving two pointers reference disjoint memory so loads and stores can be freely reordered between them.
**Usage:** "the restrict qualifier feeds the no-alias analysis;";
**Related:** alias analysis, restrict, reordering
**Plain:** A compiler checks if two pointers access separate memory areas. If yes, it can rearrange code steps that read or write to those areas without causing errors.
**Simple:** You tell the compiler two pointers don't share memory. It then moves the steps that use them around freely, like rearranging puzzle pieces that don't overlap.

### escape analysis
**Meaning:** Determining whether an object can be reached from outside its allocating scope. If it cannot, stack allocation or scalar replacement becomes possible.
**Usage:** "escape analysis lets the buffer stay on the stack."
**Related:** scalar replacement, stack allocation, objects
**Plain:** A compiler checks whether an object can be reached from outside the code that created it. If not, it can keep the object in short-lived function memory or split it into simple variables.
**Simple:** A function makes a scratch note, uses it, and never hands it out. The compiler keeps it in the function's temporary space, discarded on return.

### scalar replacement of aggregates
**Meaning:** Breaking an object or struct into independent scalar variables when the whole never escapes.
**Usage:** "scalar replacement removes the temporary record entirely;";
**Related:** escape analysis, SROA, struct layout
**Plain:** If a grouped object never leaves the code that made it, the compiler replaces it with separate plain variables for each part. The group itself is then not needed.
**Simple:** You bag a sandwich and apple just to carry them to your desk. Since nobody else gets the bag, you carry both loose.

### interprocedural analysis
**Meaning:** Analysis that reasons across function boundaries, combining summaries of callers and callees.
**Usage:** "interprocedural analysis tracks the return values;";
**Related:** call graph, function summaries, IPA
**Plain:** A compiler studies how functions affect each other, using summaries of what each one takes in and gives back. It does this instead of examining each function alone.
**Simple:** Function A always passes 5 to function B. Looking across both, the compiler knows B's input is always 5, which a one-function view would miss.

### call graph
**Meaning:** A graph of functions with edges for call relationships, the basis for interprocedural optimization.
**Usage:** "walk the call graph bottom-up for inlining;";
**Related:** IPA, inlining, reachability
**Plain:** A call graph is a map of a program's functions, with an arrow from each function to the functions it calls. Compilers use it to reason across function boundaries.
**Simple:** main calls load, and load calls parse. Nothing else calls parse, so the compiler knows parse runs only when load runs.

### function inlining
**Meaning:** Replacing a call site with the callee body, eliminating call overhead and enabling further local optimization.
**Usage:** "the inliner expands the small accessor;";
**Related:** call graph, cost model, inlining budget
**Plain:** A compiler replaces a function call with the actual code inside that function. This removes the extra steps needed to call the function and allows more optimizations.
**Simple:** You copy a recipe's step into your cooking plan instead of referencing the recipe. Now you skip flipping back and forth and can adjust the steps directly.

### inlining budget
**Meaning:** A cost limit controlling how much code the inliner may add per function or call site.
**Usage:** "raise the inlining budget for the hot path;";
**Related:** inlining, cost model, code growth
**Plain:** An inlining budget is a limit on how much extra code the compiler may add by copying function bodies into callers. Raising it allows more copying.
**Simple:** You may copy recipe steps onto your plan only until the page is full. A bigger page lets you copy more steps.

### profile-guided optimization (PGO)
**Meaning:** Using runtime execution profiles to guide optimizations like inlining, layout, and branch ordering.
**Usage:** "PGO puts the hot functions close together;";
**Related:** profiling, instrumentation, BOLT
**Plain:** A compiler uses data from how a program runs to decide where to make it faster, like grouping often-used parts together.
**Simple:** You play a game where certain levels are replayed a lot. The game rearranges those levels to load faster next time.

### instrumentation profiling
**Meaning:** Collecting profile data by compiling extra counting code into the program and running it.
**Usage:** "instrumentation profiling gives exact counters;";
**Related:** PGO, sampling, counters
**Plain:** A compiler adds special code to a program to count how often parts run. Running the program then shows exact usage numbers.
**Simple:** You add counters to a game's code. When you play, the counters show how many times each level is completed.

### sampling profiling
**Meaning:** Collecting profile data by periodically interrupting the process and recording where it is executing.
**Usage:** "sampling profiling has lower overhead than instrumentation;";
**Related:** PGO, statistical profiles, hot spots
**Plain:** A tool checks a program's activity at regular intervals, noting where it is running. This helps find slow parts without slowing the program much.
**Simple:** Every minute, you glance at a kitchen and note which cook is busy. After an hour, the most-noted cook shows the busiest station.

### branch probability annotation
**Meaning:** Attaching predicted branch weights to control flow so downstream passes can lay out code accordingly.
**Usage:** "the front end attaches branch probabilities from the profile;";
**Related:** branch layout, PGO, weights
**Plain:** A compiler adds guesses about how often each path in a program will be used. This helps arrange the code for better performance.
**Simple:** A map note says most drivers turn left at a fork. Road crews then make the left road the straight, easy route.

### hot/cold splitting
**Meaning:** Partitioning a function so frequently executed code and rarely executed code land in separate sections.
**Usage:** "hot/cold splitting keeps the fast path in cache;";
**Related:** code layout, sections, PGO
**Plain:** A compiler separates often-used code from rarely-used code into different sections. This keeps the fast path in the cache, improving performance.
**Simple:** A game's main menu loads quickly because the code for rare settings is stored separately.

### code layout optimization
**Meaning:** Reordering functions and basic blocks in the output to improve instruction cache and branch prediction.
**Usage:** "the layout optimizer chains the hot blocks;";
**Related:** hot/cold splitting, fallthrough, cache
**Plain:** A compiler reorders functions and code chunks in the finished program, so the processor's small fast memory holds needed instructions and its guesses about which way code branches are right more often.
**Simple:** You put the tools you use daily in one drawer by the door. Now you grab them in one reach instead of walking around.

### superblock formation
**Meaning:** Joining straight-line regions from a single entry into larger blocks for better optimization scope.
**Usage:** "superblocks give the scheduler a bigger window;";
**Related:** basic blocks, trace scheduling, regions
**Plain:** A compiler joins code sections that run one after another, entered only at the top, into one larger block. A bigger block gives the compiler more room to reorder and improve instructions.
**Simple:** A cook merges three short recipe steps into one long step list. Now the cook can see all of it and start the oven earlier.

### trace scheduling
**Meaning:** Optimizing the most frequently executed path (trace) through a program, compensating for side effects on other paths.
**Usage:** "trace scheduling specializes the common case;";
**Related:** traces, hot paths, compensation code
**Plain:** A compiler picks the most frequently run path through a program and rearranges its steps to run faster. It adds extra fix-up steps so the other paths still give correct results.
**Simple:** A cafe preps for its most common order ahead of time. When a rarer order comes, staff do a quick fix-up step first.

### region-based optimization
**Meaning:** Optimizing self-contained regions of a program that have single entry and exit points.
**Usage:** "the region optimizer treats the loop nest as one unit;";
**Related:** regions, structured code, superblocks
**Plain:** A compiler improves code one section at a time, where each section has exactly one way in and one way out, so it can be treated as a single unit.
**Simple:** A cleaner tidies one room at a time, each with a single door, so nothing from other rooms gets mixed in.

### vectorizer (auto-vectorization)
**Meaning:** A pass that transforms scalar operations into SIMD instructions, choosing vector width and handling remainder iterations.
**Usage:** "the vectorizer unrolls the reduction with shuffles;";
**Related:** SIMD, loop vectorization, masking
**Plain:** A compiler step that turns one-at-a-time calculations into SIMD instructions, which work on several values at once. It chooses how many values to group and handles leftovers that don't fill a group.
**Simple:** You add a long list one number at a time. Adding small groups together takes fewer steps; leftovers that don't fill a group go singly.

### loop vectorization
**Meaning:** Applying SIMD to iterations of a loop, including stride analysis and interleaving for memory-bound loops.
**Usage:** "loop vectorization needs a contiguous access pattern;";
**Related:** SIMD, strided access, gather/scatter
**Plain:** A compiler changes a loop so each step handles several items at once using SIMD, which works on many values together. This works best when the items sit next to each other in memory.
**Simple:** You add 1 to every number on a list. If they sit side by side, you update several in one move.

### SLP vectorizer (superword-level parallelism)
**Meaning:** A vectorization strategy that groups independent scalar operations within a basic block into vector ops.
**Usage:** "the SLP vectorizer packs the four multiplies;";
**Related:** SIMD, straight-line vectorization, shuffle
**Plain:** A compiler finds independent calculations of the same kind side by side in one straight block of code and packs them into one vector operation, which handles several values at once.
**Simple:** A baker has four muffin cups to fill. Instead of four separate pours, one wide pitcher fills all four together.

### masking (vector predication)
**Meaning:** Executing some lanes of a vector conditionally, handling loop remainders and conditional data without branches.
**Usage:** "masked stores handle the leftover elements;";
**Related:** SIMD, predication, remainders
**Plain:** A vector operation, which handles several values at once, uses a mask to switch off some slots. This covers leftover items and conditional work without branching.
**Simple:** You roll paint across a wide wall with a wide roller. Tape covers the window, so the roller passes over it without painting.

### scalar optimization
**Meaning:** Improvements to the scalar (non-vector) code path, applied when vectorization is impossible or unprofitable.
**Usage:** "the scalar fallback keeps correctness for odd sizes;";
**Related:** vectorization, fallback, code size
**Plain:** When a compiler can't process several values at once with vector instructions, it still improves the plain one-value-at-a-time code, which also serves as a safe fallback for leftover or odd-sized data.
**Simple:** A few items are left over, too few for the group method. The compiler still trims the one-by-one steps, so they finish with less work.

### peephole optimization
**Meaning:** Local pattern-based rewriting of small instruction windows, such as replacing multiply-by-power-of-two patterns with shifts.
**Usage:** "the peephole pass cleans up redundant moves;";
**Related:** instruction selection, local patterns, macro expansion
**Plain:** A compiler scans a small window of instructions and swaps known patterns for cheaper ones, like replacing multiply-by-two with a shift, which moves a number's binary digits over.
**Simple:** A checker scans a few instructions at a time. Seeing a number copied somewhere and copied right back, it deletes the useless copy.

### algebraic simplification
**Meaning:** Rewriting expressions using algebraic identities, like x + 0 to x or x * 1 to x.
**Usage:** "algebraic simplification removes the trivial terms;";
**Related:** constant folding, canonicalization, identities
**Plain:** A compiler changes math expressions by replacing them with simpler forms using rules like turning x + 0 into just x.
**Simple:** The compiler sees 'x + 0' and changes it to 'x' because adding zero doesn't change the value.

### canonicalization
**Meaning:** Rewriting equivalent expressions into a standard form so later passes can compare and match them.
**Usage:** "canonicalization commutes the operands;";
**Related:** normalization, GVN, commutativity
**Plain:** A compiler rewrites expressions that always give the same result into one standard form. That makes matching expressions easier to spot.
**Simple:** Your code contains both “score + 1” and “1 + score”. For a whole number score, the compiler can write both as “score + 1”.

### strength-driven layout
**Meaning:** Placing related code near each other according to expected execution frequency from profiles.
**Usage:** "the layout follows the profile ordering;";
**Related:** code layout, PGO, cache
**Plain:** A compiler uses profile data about how often code runs to place related, frequently used code close together in the program. Nearby placement helps the processor reach it quickly.
**Simple:** A shop notes which tools workers grab together most often. It then shelves those tools side by side, so each job takes fewer trips.

### memory disambiguation
**Meaning:** Proving that loads and stores do not overlap so they can be reordered or forwarded in the pipeline.
**Usage:** "memory disambiguation allows the load to issue early;";
**Related:** alias analysis, store-to-load forwarding, scheduling
**Plain:** A compiler or processor proves that a read and a write touch different memory locations. Then it can safely run them in a different order, such as reading earlier.
**Simple:** A cook writes a note on one shelf, then reads a label from another. Since the shelves differ, the cook can read first without waiting.

### store-to-load forwarding
**Meaning:** Satisfying a load directly from a recent overlapping store when addresses match, without waiting for the store to commit.
**Usage:** "store-to-load forwarding hides the store latency;";
**Related:** memory disambiguation, microarchitecture, latency
**Plain:** When a program writes a value to a memory address and soon reads that same address, the processor hands over the pending written value directly. It doesn't wait for the write to finish.
**Simple:** You write a number on a note to file. Before filing, someone asks for it, so you read the note aloud instead of waiting.

### loop distribution
**Meaning:** Distributing statements of one loop into separate loops to expose parallelism or improve locality per loop.
**Usage:** "loop distribution isolates the reduction;";
**Related:** loop fission, locality, parallelism
**Plain:** A compiler splits one loop that does several jobs into separate loops, each doing some of the jobs. This can allow parallel work or better memory use in each loop.
**Simple:** A worker waters and prunes each plant in turn. Splitting into a watering round and a pruning round lets two people work at once.

### array contraction
**Meaning:** Shrinking an array's lifetime or extent when only a window of elements is live at once.
**Usage:** "array contraction cuts the temporary buffer to one row;";
**Related:** scalar replacement, memory footprint, loops
**Plain:** When a loop uses only a small part of a temporary array at a time, the compiler shrinks the array to just that part. This saves memory.
**Simple:** Each step needs only the current row of a big table. So you copy one row onto your desk, not the whole table.

### unroll-and-jam
**Meaning:** Unrolling an outer loop and fusing it with the inner loop to increase reuse and ILP.
**Usage:** "unroll-and-jam doubles the working set per iteration;";
**Related:** loop unrolling, loop fusion, ILP
**Plain:** A compiler repeats the body of an outer loop several times, then merges the copies of the inner loop into one. Each inner pass then reuses loaded data and does more independent work.
**Simple:** You stir pot one with a spice jar, then fetch the same jar again for pot two. Doing both pots together means one jar fetch.

### polyhedral optimization
**Meaning:** Representing loop iteration spaces and dependencies as polyhedra to derive optimal loop transformations automatically.
**Usage:** "the polyhedral model finds the legal tiling;";
**Related:** loop tiling, iteration space, dependence analysis
**Plain:** A compiler represents every pass of a loop, and which passes must come before others, as a geometric shape. It uses that to rearrange loops safely and automatically.
**Simple:** A teacher maps homework tasks as dots, with arrows where one needs another done first. She regroups the dots into batches that respect every arrow.

### dependence analysis
**Meaning:** Determining the ordering constraints between memory accesses in loops to decide legal transformations.
**Usage:** "dependence analysis proves the iterations are independent;";
**Related:** loop transformations, data dependencies, polyhedral
**Plain:** A compiler checks whether one loop step reads or writes memory that another step writes. If none do, the steps are independent, so it can safely reorder or overlap them.
**Simple:** Each cook uses their own cutting board. Since no board is shared, start order doesn't matter, so cooks can work at once.

### loop fusion legality (dependence check)
**Meaning:** Verifying that fusing loops does not violate loop-carried dependences before applying the transformation.
**Usage:** "a dependence check gates the fusion decision;";
**Related:** dependence analysis, loop fusion, legality
**Plain:** Before merging two loops into one, a compiler checks whether any step depends on a result from the other loop in a way merging would reorder. If so, it doesn't merge.
**Simple:** One loop fills every cup; a second loop checks the next cup. Merging them would check a cup before it's filled, so the compiler refuses.

### optimization pipeline
**Meaning:** The ordered sequence of optimization passes a compiler runs, often configurable per optimization level.
**Usage:** "the O2 pipeline adds vectorization;";
**Related:** pass manager, optimization levels, lowering
**Plain:** A compiler runs a series of steps to improve code efficiency, and these steps can be adjusted based on the optimization level chosen.
**Simple:** You choose a setting to make your app run faster. The compiler then uses a list of steps to tweak your code for that speed.

### pass manager
**Meaning:** The infrastructure that schedules, runs, and reports compiler passes over an IR.
**Usage:** "register the pass with the pass manager;";
**Related:** pipeline, IR, plugin passes
**Plain:** A pass manager is the part of a compiler that schedules and runs each optimization step over the code, and reports what each step did.
**Simple:** A kitchen helper calls each cook in turn: washing, chopping, then cooking. Each cook works only when called, and the helper notes what finished.

### IR lowering
**Meaning:** Gradually refining an IR from a high level toward the target, adding detail at each stage.
**Usage:** "lower the typed AST to a simpler IR;";
**Related:** IR, legalization, codegen
**Plain:** IR lowering rewrites a high-level internal form of the code into more detailed forms, one stage at a time, until it is close to what the target machine runs.
**Simple:** A builder starts with a house sketch, then draws room plans, then wiring and pipe diagrams. Each drawing adds detail closer to the real building.

### legalization
**Meaning:** Transforming IR operations into forms the target supports, such as splitting wide types or expanding abstract ops.
**Usage:** "legalize the vector op for the target width;";
**Related:** lowering, type legalization, target
**Plain:** A compiler changes instructions into forms the target hardware can use. It adjusts operations that are too complex or not directly supported.
**Simple:** You try to draw a wide shape on a small screen. The app redraws it as smaller shapes that fit.

### type legalization
**Meaning:** Rewriting operations on unusual types into combinations of supported types.
**Usage:** "type legalization splits the i128 multiply;";
**Related:** legalization, types, target
**Plain:** Type legalization rewrites operations on types the target hardware doesn't support, such as very wide numbers, into combinations of operations on types it does support.
**Simple:** A calculator handles only 8-digit numbers. To multiply two 16-digit numbers, it splits each into halves, multiplies pieces, then adds the results.

### tail duplication
**Meaning:** Duplicating a block's code into multiple predecessors to specialize each path and remove branches.
**Usage:** "tail duplication specializes the two exits;";
**Related:** block duplication, branch removal, specialization
**Plain:** A compiler copies a piece of code to each path that leads to it, removing the need for branching decisions.
**Simple:** A recipe is printed twice, once for each way to reach the oven, so no one has to choose a path.

### block placement
**Meaning:** Choosing the layout order of basic blocks to maximize fallthrough on likely paths.
**Usage:** "block placement lines up the hot path;";
**Related:** code layout, fallthrough, branch prediction
**Plain:** A compiler arranges code sections to make the most common steps run smoothly without needing extra jumps.
**Simple:** The compiler lines up the most used steps so the computer moves through them without stopping.

### branch folding
**Meaning:** Combining consecutive conditional branches on the same condition into a single test.
**Usage:** "branch folding merges the two null checks;";
**Related:** branches, code layout, specialization
**Plain:** When a program checks the same condition twice in a row, the compiler combines them into one check to make the code run faster.
**Simple:** The app checks if a name is empty before saving, then again before sending. The compiler changes it to check once and skip both steps if it's empty.

### jump threading
**Meaning:** Rewriting branches to jump directly to their final destination when the target is also a conditional branch.
**Usage:** "jump threading short-circuits the guard;";
**Related:** branches, CFG simplification, specialization
**Plain:** When one branch leads to a second branch whose outcome is already known on that path, the compiler jumps straight to the final destination, skipping the second test.
**Simple:** A clerk checks your ticket, then sends you to a desk that checks it again. Knowing it passed, the clerk sends you past that desk.

### critical edge splitting
**Meaning:** Inserting a new block on a critical edge, meaning an edge from a block with several successors to a block with several predecessors. Code can then be placed on that one path without affecting any other path.
**Usage:** "Split the critical edge before lowering the phi, or the copy will also run on the other branch."
**Related:** edge splitting, control-flow graph, phi function
**Plain:** A compiler (code translator) adds an empty step on a connection that leaves a fork and enters a merge point. New code placed there runs only for that route.
**Simple:** A road leaves a fork and joins others at a roundabout. A new stretch added to it holds a stop sign only those drivers meet.

### edge splitting
**Meaning:** Breaking CFG edges into two with a new block, enabling block insertion without disturbing block semantics.
**Usage:** "edge splitting makes room for the guard;";
**Related:** critical edge, CFG, block insertion
**Plain:** Edge splitting puts a new, empty step in the middle of a connection between two steps in a program's flow. This gives a place to insert code without changing existing steps.
**Simple:** A road connects two towns. Add a short empty stretch midway: the route stays the same, but now there's a spot to put a toll booth.

### loop rotation
**Meaning:** Transforming loops between pre-test and post-test forms to enable better optimization or match the target.
**Usage:** "loop rotation turns the while into a do-while;";
**Related:** loops, do-while, rotation
**Plain:** Loop rotation switches a loop between checking its condition before each round and checking after each round. This can enable other optimizations or suit the target machine.
**Simple:** A guard checks tickets before each ride. Moved to the exit, the check happens after each ride, deciding whether you go again.

### loop peeling
**Meaning:** Splitting the first (or last) iterations out of a loop to handle special cases like remainders or initial values.
**Usage:** "loop peeling handles the first iteration separately;";
**Related:** unrolling, remainders, specialization
**Plain:** Loop peeling pulls the first (or last) pass out of a loop and runs it separately to handle special cases, like setup values, so the remaining passes follow one pattern.
**Simple:** A cook stirs a pot five times, but the first stir also adds salt. She does that stir separately, then repeats the plain stir four times.

### loop versioning
**Meaning:** Generating two loop variants, a fast specialized one and a general fallback, choosing at runtime.
**Usage:** "loop versioning checks alignment before the fast path;";
**Related:** specialization, guards, runtime checks
**Plain:** A compiler creates two versions of a loop: one optimized for specific conditions and a slower, more general one. It picks the right one while the program runs.
**Simple:** The app checks if data is lined up neatly. If yes, it uses a quick way to process it. If not, it switches to a slower, safer method.

### runtime checks (in optimization)
**Meaning:** Inserting cheap assertions so an aggressive optimization can bail out safely when its assumption fails.
**Usage:** "the optimizer adds a runtime check for overlap;";
**Related:** speculation, guards, deoptimization
**Plain:** A compiler adds simple checks during program execution to safely stop using an optimization if its assumptions are wrong.
**Simple:** A game speeds up a character's jump, but checks if the ground is still there. If not, it reverts to the slower, safe jump.

### speculative optimization
**Meaning:** Optimizing under an assumption and emitting a check that recovers correctness if the assumption fails. Typical assumptions in a JIT are types, bounds and object shapes.
**Usage:** "speculative optimization assumes no aliasing."
**Related:** deoptimization, guards, prediction
**Plain:** A compiler optimizes code by assuming something is true, such as a value's type, and adds a check that restores correct behavior if the assumption turns out false.
**Simple:** A cashier assumes your bag holds one item and rings it fast. If a quick look shows more, she switches to the slow full count.

### code motion (sinking)
**Meaning:** Moving computations to the latest point where their result is needed, freeing registers early.
**Usage:** "sinking pushes the division past the early return;";
**Related:** LICM, hoisting, register pressure
**Plain:** Sinking moves a calculation down to the latest point that needs its result, so paths that exit earlier skip it and its temporary storage is freed sooner.
**Simple:** A cook weighs flour at the start, though an early step may end the recipe. Moving the weighing to just before mixing avoids wasted work.

### hoisting
**Meaning:** Moving a computation to an earlier point so it dominates more uses, often out of loops or branches.
**Usage:** "hoist the invariant test above the loop;";
**Related:** LICM, sinking, PRE
**Plain:** Hoisting moves a calculation earlier in the code, often out of a loop, so it is done once and its result is available to later uses.
**Simple:** A cook checks the oven temperature once before baking twelve trays, because it never changes, instead of checking before every tray.

### instruction combining
**Meaning:** Merging pairs of instructions into fused or stronger forms, like multiply-add from multiply plus add.
**Usage:** "instruction combining emits an FMA;";
**Related:** peephole, FMA, DAG optimization
**Plain:** A compiler merges two simple instructions into a single, more powerful one, like turning multiply and add into a fused multiply-add.
**Simple:** The app changes 'multiply then add' into a single step that does both at once.

### DAG representation
**Meaning:** A directed acyclic graph of expressions where common subtrees are shared, used for local optimization.
**Usage:** "build the DAG so the shared term appears once;";
**Related:** CSE, expression trees, local optimization
**Plain:** A compiler builds a graph of expressions, sharing parts that are the same to make optimization easier.
**Simple:** When you write math in a program, the compiler sees repeated steps and only does them once.

### value numbering (local)
**Meaning:** Numbering expressions within a block so identical ones are computed only once.
**Usage:** "local value numbering catches the duplicate load;";
**Related:** GVN, CSE, blocks
**Plain:** Within one straight stretch of code, the compiler gives each calculation a label. When two calculations match, it reuses the first result instead of computing again.
**Simple:** You compute price times tax for an item, then price times tax again. The compiler spots the match and reuses the first answer.

### hashconsing
**Meaning:** Interning IR nodes so structurally identical nodes share one object, speeding equality and passes.
**Usage:** "hashconsing makes the IR nodes cheap to compare;";
**Related:** interning, IR, deduplication
**Plain:** Hashconsing keeps only one stored copy of each identical piece of code, and every use points to it. Checking whether two pieces match then needs only a quick identity check.
**Simple:** A library shelves one copy of each title. Two requests for the same title point to that copy, so matching them takes one glance.

### canonical IR forms
**Meaning:** Normalized IR shapes chosen to simplify passes, such as explicit memory model or single successor form.
**Usage:** "pick a canonical form before the analysis passes;";
**Related:** IR design, normalization, passes
**Plain:** A canonical IR form is a standard shape the compiler puts its internal code into, so later passes can expect a predictable layout and stay simpler.
**Simple:** A mailroom rewrites every address into one standard layout. Sorters then read each label the same way, without handling odd formats.

### fixed-point iteration
**Meaning:** Repeatedly applying transfer functions until dataflow facts stop changing, guaranteeing convergence.
**Usage:** "the analysis iterates to a fixed point;";
**Related:** dataflow, lattice, convergence
**Plain:** A compiler repeatedly updates what it knows about the code until a full round changes nothing. With suitably structured facts, this repetition must eventually stop.
**Simple:** You guess a number, apply a rule to get a new guess, and repeat. When the rule gives back the same number, you stop.

### lattice (dataflow)
**Meaning:** The ordered set of values a dataflow analysis tracks, with meet operations for merging paths.
**Usage:** "the lattice has top, bottom, and partial values;";
**Related:** dataflow, meet, transfer function
**Plain:** A lattice is the ordered set of facts an analysis can track about a value. When two code paths join, a meet combines their facts into the one that holds for both.
**Simple:** Two friends report on a door. Both say locked, so you record locked. If one says open, you record unknown.

### transfer function
**Meaning:** The function an analysis applies at each instruction to update the running facts.
**Usage:** "the transfer function kills the old value;";
**Related:** dataflow, gen-kill, facts
**Plain:** A transfer function is the rule an analysis applies at each instruction. It takes the facts known before the instruction and produces the updated facts known after it.
**Simple:** Your list says 3 eggs. A step uses 2, so you cross out 3 and write 1 before reading the next step.

### gen-kill framework
**Meaning:** A classic dataflow formulation where each statement generates and kills facts.
**Usage:** "live variables fit the gen-kill framework;";
**Related:** dataflow, live variables, reaching definitions
**Plain:** A gen-kill framework describes each statement by what it generates (new facts) and what it kills (facts no longer true). The analysis uses these to update known facts after each statement.
**Simple:** A step says 'use up the eggs, buy milk.' You cross eggs off your list and add milk before reading the next step.

### reaching definitions
**Meaning:** A dataflow analysis computing which assignments may reach each program point.
**Usage:** "reaching definitions drive the SSA construction;";
**Related:** dataflow, SSA, DCE
**Plain:** Reaching definitions finds, for each point in a program, which earlier assignments to a variable might still supply its value there. A later read could see any of them.
**Simple:** If it rains, you write 5 on a board; if not, 7. When you read the board later, either write could be what you see.

### availability analysis
**Meaning:** Computing which expressions or facts are guaranteed to hold at each program point.
**Usage:** "availability analysis powers the CSE pass;";
**Related:** CSE, GVN, dataflow
**Plain:** Availability analysis finds which expressions have already been computed on every path to a point, with their inputs unchanged. The compiler can reuse those results instead of computing them again.
**Simple:** You work out 12×5 on paper, and neither number changes. Later you need it again, so you copy the saved answer.

### constant folding in IR construction
**Meaning:** Folding constants while building the IR so downstream passes see simplified code from the start.
**Usage:** "fold during IR construction to keep the passes simple;";
**Related:** constant folding, IR building, simplification
**Plain:** When building the intermediate representation, the compiler combines constant values into single values. This simplifies later steps by reducing complex expressions.
**Simple:** The compiler sees 2 + 3 and changes it to 5 before passing it to the next step.

### optimization levels (O0-O3)
**Meaning:** Named bundles of optimization passes traded against compile time and debugging fidelity.
**Usage:** "build with O2 for the release;";
**Related:** pipeline, pass manager, debugging
**Plain:** Different settings control how much a compiler changes your code to make it faster or smaller, which affects how long it takes to compile and how well you can debug it.
**Simple:** You choose a setting that makes your app run faster, but it takes longer to build and hides some details that help you find bugs.

### compile-time optimization tradeoffs
**Meaning:** Balancing analysis depth and pass count against acceptable compile duration.
**Usage:** "we hit the compile-time budget at O3;";
**Related:** optimization levels, IR complexity, caching
**Plain:** A compiler decides how much time to spend improving code quality versus how long it takes to finish compiling. More analysis can make the code faster but takes longer to process.
**Simple:** You cook a meal. If you spend more time perfecting each step, the food is better, but it takes longer to finish.

### size optimization
**Meaning:** Optimizing for smaller code, preferring calls over inlining and compact encodings.
**Usage:** "the size build disables unrolling;";
**Related:** code size, inlining, Os
**Plain:** Size optimization makes compiled code smaller. The compiler reuses shared code through calls instead of copying it into every place, and picks compact instruction forms.
**Simple:** Instead of copying the same long recipe onto five pages, you write it once and write 'see page 1' on the others.

### performance optimization
**Meaning:** Optimizing for execution speed, accepting larger code when the payoff is throughput or latency.
**Usage:** "the perf build inlines aggressively;";
**Related:** O3, PGO, inlining
**Plain:** Making code run faster by changing how it's structured, even if the code becomes bigger. This helps when speed is more important than saving space.
**Simple:** You make a game load faster by combining some parts of the code, even though the code file gets bigger.

### cost model
**Meaning:** An estimate of the cost or benefit of a transformation, guiding decisions like inlining and unrolling.
**Usage:** "the cost model weighs code growth against speedup;";
**Related:** inlining budget, heuristics, TCO
**Plain:** A cost model estimates the benefit and cost of a code change, such as speedup versus larger code. The compiler uses it to decide whether to do changes like inlining.
**Simple:** Copying a short recipe into each page saves page-flipping but adds paper. You add up both and copy it only if the saving wins.

### transformation cost (TCO)
**Meaning:** A framework comparing before and after versions of code to decide whether a rewrite is profitable.
**Usage:** "TCO gates the speculative expansion;";
**Related:** cost model, profitability, transformation
**Plain:** A way for a compiler to compare code before and after a possible rewrite, and apply the rewrite only if it is likely to pay off.
**Simple:** Before moving furniture, you sketch both layouts and only move it if the new one actually gives more space.

### profiling-driven layout
**Meaning:** Ordering functions and data by measured runtime behavior to improve cache and TLB locality.
**Usage:** "the linker lays out functions by profile counts;";
**Related:** code layout, PGO, function ordering
**Plain:** A compiler arranges code and data based on how often they're used during a program's run, making it faster by keeping related items in memory together.
**Simple:** The compiler moves the parts of the code that run most often closer together in memory so the computer can access them faster.

### machine-independent optimization
**Meaning:** Transformations that apply regardless of target hardware, like CSE and constant propagation.
**Usage:** "keep these passes machine-independent;";
**Related:** IR, portability, passes
**Plain:** The compiler makes code more efficient without knowing the specific computer it will run on. It removes redundant steps and replaces fixed values with direct results.
**Simple:** The compiler sees you add 2+2 and changes it to 4 before deciding which computer to use.

### machine-dependent optimization
**Meaning:** Transformations exploiting target specifics like register classes, pipeline shapes, or instruction encodings.
**Usage:** "the machine-dependent pass picks the fast immediates;";
**Related:** backend, target, instruction selection
**Plain:** Machine-dependent optimization uses details of one target processor, such as its small fast storage slots (registers) or built-in operations, to make code faster or smaller. It helps only on hardware with those features.
**Simple:** Your oven has a one-touch 'reheat' button, so you press it instead of setting time and power. A different oven may lack that button.

### loop nest optimization
**Meaning:** Applying transformations across nested loops together, like interchange, fission, and tiling in combination.
**Usage:** "the loop nest optimizer picks interchange plus tiling;";
**Related:** tiling, interchange, locality
**Plain:** When loops sit inside other loops, the compiler reorders or reshapes them together, such as swapping them or working in small blocks, so data is used while still nearby in memory.
**Simple:** Seats are listed row by row. Visiting them column by column makes you jump around; swapping to row by row keeps you moving.

### reduction optimization
**Meaning:** Special handling of associative accumulations, enabling vectorization and reassociation of reductions.
**Usage:** "reassociation lets the vectorizer combine the sums;";
**Related:** vectorization, associativity, accumulators
**Plain:** A compiler simplifies repeated additions or multiplications by rearranging them for faster processing.
**Simple:** Adding 1+2+3+4 becomes (1+2)+(3+4) so the computer can do both at once.

### reassociation
**Meaning:** Regrouping operations to change evaluation order, exposing parallelism or better vectorization at the cost of exact FP semantics.
**Usage:** "reassociation reorders the float adds;";
**Related:** associativity, vectorization, FP semantics
**Plain:** Reassociation regroups operations, such as (a+b)+c into a+(b+c), so they can run faster or in parallel. With floating-point numbers, rounding can change, so the result may differ slightly.
**Simple:** Computers round decimals like 0.1. Adding 0.1+0.2 first, then 0.3, can end slightly different from adding 0.2+0.3 first.

### fast-math assumptions
**Meaning:** Relaxing IEEE floating-point guarantees, like associativity, to enable more aggressive optimizations.
**Usage:** "fast-math lets the compiler reassociate;";
**Related:** FP semantics, reassociation, flags
**Plain:** Fast-math is a compiler setting that drops strict floating-point rules, such as keeping the exact order of additions. The program may run faster, but its results can change.
**Simple:** You let the cashier add prices in any order to go faster, even though rounding each partial sum may shift the total slightly.

### memory optimization (stack coloring)
**Meaning:** Placing stack objects so their live ranges share storage, shrinking the stack frame.
**Usage:** "stack coloring merges the short-lived locals;";
**Related:** stack frame, liveness, memory layout
**Plain:** Stack coloring lets local variables whose lifetimes do not overlap share the same stack space. This makes the function's stack frame smaller.
**Simple:** You mix batter in a bowl, finish and wash it, then reuse that bowl for icing, so you need only one bowl.

### frame layout optimization
**Meaning:** Ordering stack slots by size and alignment to minimize padding in the frame.
**Usage:** "frame layout sorts slots by alignment;";
**Related:** stack frame, alignment, padding
**Plain:** A compiler arranges data in memory to reduce wasted space between variables. It places larger or aligned data first to avoid gaps.
**Simple:** Packing lunch items in a bag, you put the big sandwich first, then smaller snacks to avoid empty spaces.

### alignment optimization
**Meaning:** Choosing data alignments to match target access patterns and avoid split accesses.
**Usage:** "align the array to the vector width;";
**Related:** alignment, vectorization, data layout
**Plain:** A compiler arranges data in memory so that the computer can read it quickly. It matches how the computer accesses data to prevent reading parts of data separately.
**Simple:** The compiler lines up numbers in a row so the computer can grab them all at once, like picking up a whole deck of cards instead of one by one.

### data layout specification
**Meaning:** A description of type sizes, alignments, and address spaces guiding IR and codegen decisions.
**Usage:** "the data layout puts pointers at eight bytes;";
**Related:** ABI, alignment, target
**Plain:** A data layout specification tells a compiler how much space each data type needs, where it can be placed in memory, and which memory areas it can use.
**Simple:** You tell the compiler that numbers need four bytes and pointers need eight, so it knows where to put them in memory.

### address space annotation
**Meaning:** Tagging IR values with distinct address spaces like stack, global, or constant memory.
**Usage:** "annotate the constant pool loads with their address space;";
**Related:** memory model, IR, address spaces
**Plain:** Address space annotation tags values in the compiler's intermediate code with the kind of memory they use, such as stack, global, or constant memory. The compiler then treats each access accordingly.
**Simple:** Each box carries a label: attic, garage, or locked cabinet. Because of the label, you know where to fetch it and which rules apply.

### region analysis
**Meaning:** Identifying self-contained code regions with single entries and exits to scope optimizations.
**Usage:** "region analysis groups the inner loop into one unit;";
**Related:** regions, superblocks, optimization scope
**Plain:** Region analysis finds groups of code with one way in and one way out. The compiler can then treat each group as a unit and limit an optimization to it.
**Simple:** A room with one door in and one door out can be tidied alone, since nothing else enters or leaves while you work.

### interprocedural constant propagation
**Meaning:** Propagating constants across call boundaries using call-site information and function summaries.
**Usage:** "interprocedural constant propagation specializes the callee;";
**Related:** IPA, constant propagation, cloning
**Plain:** When a function is called with a known constant value, the compiler carries that value into the function and uses it there. This can simplify the function's code.
**Simple:** Every order says 'size: large.' So the kitchen stops checking the size each time and prepares large directly, skipping the question.

### function cloning (specialization)
**Meaning:** Creating specialized copies of a function for particular argument patterns or call contexts.
**Usage:** "the compiler clones the function for the constant flag;";
**Related:** IPA, specialization, constant propagation
**Plain:** A compiler makes a separate copy of a function tailored to particular inputs, such as a constant flag, so the copy can skip checks that input makes unnecessary.
**Simple:** A drawing function takes a filled flag. Calls always pass true, so the compiler copies the function with true built in and drops the check.

### context sensitivity
**Meaning:** Distinguishing multiple call sites of the same function during analysis for more precise results.
**Usage:** "context sensitivity separates the recursive calls;";
**Related:** IPA, call graph, precision
**Plain:** During analysis, the compiler treats each call of the same function separately instead of blending all calls together. This gives more precise results about what each call does.
**Simple:** A function returns its input. One call passes a number, another passes text. Separate analysis gives number and text; blending says "either" for both.

### field-sensitive analysis
**Meaning:** Tracking object fields separately rather than treating a whole object as one value.
**Usage:** "field sensitivity tells the loads apart;";
**Related:** pointer analysis, precision, fields
**Plain:** An analysis tracks each field of an object separately instead of treating the whole object as one value, so a change to one field isn't assumed to affect the others.
**Simple:** A point has x and y. The code sets x to 5, then reads y. Tracking fields separately shows y is unchanged.

### object-sensitive analysis
**Meaning:** Distinguishing analysis results per receiver object, improving precision for object-oriented code.
**Usage:** "object sensitivity helps the virtual call analysis;";
**Related:** pointer analysis, IPA, precision
**Plain:** An analysis keeps separate results for each receiver object, the object a method is called on, instead of merging them. This gives more precise results for object-oriented code.
**Simple:** Two boxes hold different items. Calling get on box A returns its item. Object-sensitive analysis keeps the boxes' contents apart instead of mixing them.

### k-limiting
**Meaning:** Bounding analysis contexts (like call chain length) to keep interprocedural analysis tractable.
**Usage:** "k-limiting keeps the call-string analysis bounded;";
**Related:** context sensitivity, IPA, precision
**Plain:** The analysis remembers only the last k calls in a chain of function calls, treating chains that share those k calls as the same. This keeps the analysis finite and manageable.
**Simple:** To track who called a function, the compiler remembers only the last two callers. Chains that differ earlier look the same, so the work stays bounded.

### demand-driven analysis
**Meaning:** Computing only the facts needed for a specific query instead of the whole program's facts.
**Usage:** "demand-driven analysis answers just the reachability question;";
**Related:** pointer analysis, on-demand, precision
**Plain:** A compiler finds only the information needed for a specific question, not all possible information.
**Simple:** You ask if a button can reach a screen. The compiler checks only that path, not the whole app.

### on-demand pointer analysis
**Meaning:** Refining points-to information lazily as queries arise, avoiding full-program analysis cost.
**Usage:** "the on-demand pointer analysis resolves only the hot references;";
**Related:** alias analysis, demand-driven, precision
**Plain:** A compiler works out what a pointer may refer to only when a question about it comes up, instead of analyzing every pointer in the program first. This saves analysis time.
**Simple:** A sticky note says "see shelf 3". You check what it points to only when asked, so you skip checking every other note.

### optimization fuzzing
**Meaning:** Generating random programs and comparing optimized versus unoptimized behavior to find miscompiles.
**Usage:** "optimization fuzzing caught the vectorizer bug;";
**Related:** testing, correctness, random programs
**Plain:** A tool creates random programs and checks if the compiler's optimized version behaves the same as the original. It finds errors that happen only when the compiler changes the code for efficiency.
**Simple:** You make a random math game. The tool plays it twice: once as written, once with speed boosts. If the answers differ, there's a mistake in the speed boosts.

### equivalence checking (compiler)
**Meaning:** Verifying that before and after IR are semantically equivalent for a transformation.
**Usage:** "equivalence checking validates the rewrite;";
**Related:** verification, transformations, correctness
**Plain:** Equivalence checking tests whether code before and after a compiler transformation has the same meaning. It helps catch rewrites that would change what the program does.
**Simple:** A rewrite turns x times 2 into x plus x. The checker shows both give the same result for every x, so the rewrite is accepted.

### miscompile
**Meaning:** A compiler bug where valid input produces code with wrong behavior.
**Usage:** "the optimization triggered a miscompile on wide types;";
**Related:** correctness, optimization bug, testing
**Plain:** A compiler error causes correct code to run incorrectly. The compiler's mistake changes how the program behaves, even though the original code was right.
**Simple:** You write a game where a character jumps. The app runs, but the character falls through the floor because the compiler made a mistake.

### optimization opportunity analysis
**Meaning:** Surveying code to find where planned optimizations would actually pay off.
**Usage:** "the opportunity analysis flags the reduction loops;";
**Related:** profiling, cost model, hot spots
**Plain:** A compiler surveys code to find where a planned optimization would actually be worthwhile, so effort goes to the places that benefit rather than everywhere.
**Simple:** The compiler notices a loop adding numbers runs many times. It marks that loop for optimizing and skips code that runs once.

### scalar evolution analysis
**Meaning:** Computing how a value changes across loop iterations, typically as linear or affine expressions.
**Usage:** "scalar evolution proves the pointer advances by a constant;";
**Related:** induction variables, vectorization, loops
**Plain:** A compiler tracks how a single value changes as a loop repeats. It finds patterns like adding the same number each time.
**Simple:** You count steps in a race. Each lap, you add 10 to your total. The compiler sees this pattern and knows your total grows by 10 each time.

### polyhedral transformation legality
**Meaning:** Checking that a loop transformation preserves all dependences within the iteration space.
**Usage:** "legality under the polyhedral model depends on the dependences;";
**Related:** polyhedral, dependence analysis, legality
**Plain:** A compiler checks if rearranging loops in a program won't break how data is used in each step. It ensures the order of operations stays correct.
**Simple:** You rearrange steps in a recipe. The compiler checks that ingredients are ready when needed, so the recipe still works.

### iteration space
**Meaning:** The multi-dimensional index space over which a loop nest executes.
**Usage:** "the iteration space is three dimensions deep;";
**Related:** polyhedral, loop nest, transformations
**Plain:** The iteration space is the set of all index combinations that a loop nest, meaning loops placed inside other loops, runs through. Each point stands for one pass of the innermost body.
**Simple:** Three loops nested inside each other use indexes i, j and k. Every combination is one dot in a 3D grid.

### dependence distance
**Meaning:** The iteration offset between dependent accesses, determining how far transformations can move code.
**Usage:** "the dependence distance is one iteration;";
**Related:** dependence analysis, loop transformations, legality
**Plain:** A compiler checks how far apart repeated code steps are when they depend on each other. This tells it how much it can rearrange the code without breaking the program.
**Simple:** You add numbers in a loop. If each step needs the previous result, the compiler can't move steps far apart or the answer will be wrong.

### affine transformation
**Meaning:** A loop transformation expressible as affine index functions, the sweet spot for polyhedral optimization.
**Usage:** "interchange is an affine transformation;";
**Related:** polyhedral, loop interchange, index maps
**Plain:** A loop change where each new index is computed from old ones by multiplying by constants and adding, such as swapping two loops. Compilers can analyze these changes reliably.
**Simple:** A loop visits grid cells by (row, col). Swapping loops visits (col, row) instead: each new index is just an old one, easy to analyze.

### unroll factor
**Meaning:** The number of loop body copies produced by unrolling, chosen by cost and divisibility heuristics.
**Usage:** "pick an unroll factor of four for the inner loop;";
**Related:** loop unrolling, cost model, remainders
**Plain:** The unroll factor is how many copies of a loop's body the compiler puts in one pass, chosen by estimated cost and whether the iteration count divides evenly.
**Simple:** A loop prints 8 lines. With factor four, each pass prints four lines, so the loop runs twice instead of eight times.

### epilogue loop
**Meaning:** The leftover-iteration loop after unrolling when the trip count is not a multiple of the factor.
**Usage:** "the epilogue handles the last two iterations;";
**Related:** unrolling, remainders, loops
**Plain:** After a loop is unrolled, the epilogue loop runs the remaining iterations that don't fit into the unrolled pattern.
**Simple:** You unroll a loop to do 4 steps at once. If there are 5 total steps, the epilogue does the last one.

### prologue loop
**Meaning:** Peel-off iterations executed before the main loop, often to establish initial values.
**Usage:** "the prologue runs once before the vector loop;";
**Related:** peeling, remainders, loops
**Plain:** A prologue loop runs the first few iterations of a loop separately, before the main loop starts. The main loop then handles the remaining iterations.
**Simple:** A loop handles 10 items. The compiler runs the first 2 separately, so the main loop starts after them and treats the remaining 8 alike.

### strip mining
**Meaning:** Splitting a loop into chunks of fixed size, the basis of tiling and unroll-plus-jam schemes.
**Usage:** "strip mining bounds the working set per chunk;";
**Related:** tiling, loops, blocking
**Plain:** Strip mining splits one long loop into an outer loop over fixed-size chunks and an inner loop within each chunk, so each chunk touches only a limited amount of data.
**Simple:** A loop adds 1,000 prices. Split into chunks of 100: finish one chunk before the next, so only that chunk's prices are in use at once.

### runtime library calls in optimization
**Meaning:** Replacing inline expansions with calls to optimized library routines when size or complexity dominates.
**Usage:** "the optimizer calls the runtime memcpy for the big copy;";
**Related:** runtime library, code size, expansion
**Plain:** When expanding an operation inline would take too much code or be too complex, the compiler instead calls a ready-made, tuned routine from a runtime library.
**Simple:** A big copy would need very long inline code. The compiler calls memcpy, a ready-made copy routine, so the program stays small.

### builtin recognition
**Meaning:** Mapping common source patterns onto target builtins or intrinsics during optimization.
**Usage:** "the builtin pass recognizes the popcount idiom;";
**Related:** intrinsics, patterns, lowering
**Plain:** The compiler spots a common code pattern and swaps it for the matching built-in operation the target supports, such as counting set bits.
**Simple:** The compiler sees a loop counting the 1s in a number. If the processor has a bit-count operation, the compiler swaps the loop for it.

### intrinsic lowering
**Meaning:** Expanding architecture intrinsics into concrete instruction sequences during code generation.
**Usage:** "lower the intrinsic to the vector shuffle sequence;";
**Related:** intrinsics, codegen, expansion
**Plain:** The compiler replaces an intrinsic, a built-in special operation, with the exact sequence of machine instructions that carries it out on the target processor.
**Simple:** A program asks for a built-in 'swap halves' operation. The processor has no single instruction for it, so the compiler writes several simple ones.

### peephole register tightening
**Meaning:** Local rewrites that reduce register usage or remove moves in instruction sequences.
**Usage:** "peephole tightening drops the redundant move;";
**Related:** peephole, register allocation, moves
**Plain:** A compiler examines a few neighboring instructions and rewrites them to use fewer registers or drop needless moves that copy a value from one register to another.
**Simple:** The code copies a total into a second register, then uses only the copy. The compiler uses the original directly and deletes the copy.

### copy coalescing
**Meaning:** Merging virtual registers connected by copies so they share physical registers.
**Usage:** "coalescing eliminates the move between the registers;";
**Related:** register allocation, interference, copies
**Plain:** A compiler combines registers that only copy data between each other. This reduces the need for separate physical registers.
**Simple:** The compiler sees two registers that only copy data. It makes them share one physical register instead.

### interference-based allocation input
**Meaning:** The interference graph or interval structure derived from liveness for the register allocator.
**Usage:** "build the interference graph before coloring;";
**Related:** liveness, register allocation, graph coloring
**Plain:** A compiler records which values are needed at the same time, as a graph or as time ranges. The register allocator uses this to give overlapping values different registers.
**Simple:** You carry keys and a phone at once, so they need separate pockets. Items never carried together can share one pocket.

### chunked optimization
**Meaning:** Optimizing large functions in segments to bound compile time and memory use.
**Usage:** "chunked optimization keeps the big kernel compilable;";
**Related:** compile time, IR size, segmentation
**Plain:** A compiler breaks a large function into smaller parts to manage memory and time during processing.
**Simple:** You're baking a huge cake, but your oven is small. You bake each layer separately and then put them together.

### incremental compilation (optimization)
**Meaning:** Re-optimizing only changed regions of code while preserving cached results for the rest.
**Usage:** "incremental compilation re-runs passes on the edited function;";
**Related:** caching, incremental builds, IR
**Plain:** A compiler updates only the parts of the code that changed, keeping the rest the same. This saves time by not reprocessing unchanged sections.
**Simple:** You fix a small part of a game's code. The compiler only checks that part again, not the whole game.

### optimization replays
**Meaning:** Re-running an optimization pipeline over saved IR without recompiling from source.
**Usage:** "replays let us compare pass orderings;";
**Related:** caching, pipeline, experimentation
**Plain:** A compiler saves its partly translated program, then runs the optimization steps on it again, perhaps in a different order, without reading the original source code again.
**Simple:** You save a photo, then try filters in different orders on the saved copy. You never retake the photo.

### pass ordering
**Meaning:** The sequence in which optimization passes run, which strongly affects final code quality.
**Usage:** "pass ordering matters more than any single pass;";
**Related:** pipeline, heuristics, experimentation
**Plain:** Pass ordering is the sequence in which a compiler runs its optimization steps. Each step changes the code the next one sees, so the order strongly affects the final code's quality.
**Simple:** You sweep the floor, then mop. Mopping first turns crumbs into mud, so the floor ends up dirtier.

### optimization heuristics
**Meaning:** Rule-of-thumb decisions that trade precision for speed when making transformation choices.
**Usage:** "the inlining heuristic caps growth at ten times;";
**Related:** cost model, thresholds, decisions
**Plain:** Optimization heuristics are fast, approximate rules that compilers use to decide which code changes will improve performance.
**Simple:** A compiler guesses which parts of your code to speed up, like choosing the fastest route on a map without checking every possible path.

### threshold tuning
**Meaning:** Adjusting numeric limits like unroll counts or inlining sizes based on measurement.
**Usage:** "threshold tuning improved the loop by a few percent;";
**Related:** heuristics, cost model, measurement
**Plain:** Threshold tuning means adjusting numeric limits that guide compiler optimizations, such as how large a function may be to get copied into its caller, by measuring how the program performs.
**Simple:** You test different oven timers, check how each pizza turns out, then keep the timer setting that gives the best result.

### optimization report
**Meaning:** Compiler output summarizing which optimizations fired and why others did not.
**Usage:** "the optimization report shows the loop did not vectorize;";
**Related:** diagnostics, remarks, feedback
**Plain:** A compiler's report lists which optimizations it applied and explains why others were not applied. Programmers read it to find code that was not sped up and why.
**Simple:** After building your program, the report says one loop was sped up and another was skipped, with a reason beside each.

### optimization remarks
**Meaning:** Non-error diagnostics explaining optimization decisions, such as why vectorization was skipped.
**Usage:** "read the remarks to see the vectorizer's reason;";
**Related:** diagnostics, reports, vectorizer
**Plain:** Optimization remarks are ordinary messages, not errors, in which a compiler explains its optimization choices, such as why it skipped a particular speedup.
**Simple:** Your program builds without errors. A note beside one loop explains why the compiler left it unchanged, so you know where to look.

### vectorization report
**Meaning:** A diagnostic detailing which loops were vectorized, at what width, and what blocked others.
**Usage:** "the vectorization report names the offending stride;";
**Related:** vectorizer, remarks, diagnostics
**Plain:** A compiler report listing which loops were rewritten to handle several values at once, how many at a time, and what stopped other loops from being rewritten.
**Simple:** The report says one loop now adds several numbers at once. Another still adds one at a time because it reads scattered memory spots.

### analysis caching
**Meaning:** Reusing analysis results across passes or compilations when the IR has not changed.
**Usage:** "analysis caching avoids recomputing dominators;";
**Related:** caching, dataflow, incremental
**Plain:** A compiler stores the results of its code analyses and reuses them while the code has not changed. This saves time in later steps or later builds.
**Simple:** You measure a room once for curtains. The room hasn't changed, so you reuse the measurements instead of measuring again.

### IR verification
**Meaning:** Checking IR invariants like SSA form and type correctness after each transformation.
**Usage:** "run IR verification after every pass;";
**Related:** SSA, invariants, correctness
**Plain:** After each change, the compiler checks that its internal copy of the program, called intermediate representation, still follows its rules, such as every value being assigned once and types matching.
**Simple:** You rearrange a puzzle step by step. After each move, you check every piece still fits, so a bad move is caught right away.

### pass instrumentation
**Meaning:** Wrapping passes to record timing, statistics, and IR changes during optimization.
**Usage:** "pass instrumentation shows where compile time goes;";
**Related:** profiling, passes, statistics
**Plain:** A compiler tracks how long each optimization step takes and what changes it makes to the code.
**Simple:** The compiler counts how long each step takes to find the slowest part of building the app.

### optimization statistics
**Meaning:** Counters collected during compilation, like inlined calls or vectorized loops, guiding tuning.
**Usage:** "the statistics show forty percent of calls inlined;";
**Related:** instrumentation, heuristics, reporting
**Plain:** Optimization statistics are counters a compiler keeps while building a program, such as how many function calls it copied inline or loops it sped up. Programmers use them to tune settings.
**Simple:** While building, the compiler counts how many function calls it replaced with the function's body. You read the count to decide whether to change settings.

### late optimization
**Meaning:** Applying final improvements after register allocation or scheduling when target details are known.
**Usage:** "late optimization fixes the peephole patterns;";
**Related:** codegen, peephole, scheduling
**Plain:** Late optimization means final code improvements made after the compiler has chosen registers (the processor's tiny storage slots) or instruction order, when target hardware details are known.
**Simple:** You pack a suitcase, then learn the airline's exact size limit. Only now can you refold items to fit.

### early optimization
**Meaning:** Applying high-level simplifications before IR is fully lowered, when structure is richest.
**Usage:** "early optimization collapses the redundant branches;";
**Related:** lowering, IR, simplification
**Plain:** Early optimization simplifies code before the compiler reduces it to low-level form, while its high-level structure, such as loops and branches, is still visible.
**Simple:** You tidy an essay outline while its headings are visible, cutting a repeated section. Once it's typed out, spotting repeats is harder.

### mid-end optimization
**Meaning:** The target-independent optimization stage between front-end lowering and back-end code generation.
**Usage:** "the mid-end runs the alias and loop passes;";
**Related:** IR, passes, backend
**Plain:** After the front end turns source code into an internal form, the mid-end improves it with changes that don't depend on the target hardware, before final machine code is made.
**Simple:** You shorten a recipe by cutting repeated steps, without choosing any oven. Later, a cook adapts it for their own oven.

### middle-end passes
**Meaning:** The machine-independent transformation passes operating on the mid-level IR.
**Usage:** "middle-end passes keep the IR portable;";
**Related:** mid-end, IR, passes
**Plain:** Middle-end passes are steps that improve the program's mid-level internal form in ways that don't depend on any particular machine, so the same improved code can later be turned into code for different machines.
**Simple:** You trim a travel plan by removing repeated stops, without naming any airline. Any airline can then book the shortened plan.

### LLVM IR (LLVM bitcode)
**Meaning:** LLVM's typed, SSA-based intermediate representation, written as human-readable .ll text or compact binary bitcode (.bc). Front ends like Clang and rustc emit it, and LLVM optimizes and lowers it to machine code.
**Usage:** "Emit the LLVM IR with -emit-llvm -S and check whether the loop got vectorized."
**Related:** LLVM, IR lowering, SSA (static single assignment), compiler pipeline (front end, middle end, back end)
**Plain:** The in-between code format used by the LLVM compiler toolkit, sitting between source code and machine instructions.
**Simple:** Like a universal draft language that translators write first, before producing the final text for each country.

### A-normal form (ANF, administrative normal form)
**Meaning:** An intermediate representation in which every argument to a function or operator is a variable or constant, so all intermediate results are bound to names with let. It makes evaluation order explicit and is a lighter alternative to CPS for functional compilers.
**Usage:** "Lower the AST to ANF first so every subexpression has a name before we do closure conversion."
**Related:** continuation-passing style (CPS), SSA (static single assignment), three-address code, intermediate representation (IR)
**Plain:** A way for a compiler to rewrite code so every small step of a calculation gets its own name. That makes the order of steps clear.
**Simple:** Instead of writing 'cook (chop onion + fry garlic)', you write 'a = chop onion; b = fry garlic; cook a and b'.

### AutoFDO (sample-based profile-guided optimization)
**Meaning:** Profile-guided optimization that uses hardware performance-counter samples collected from production runs, rather than an instrumented build, to guide inlining, block layout and branch decisions. It has low overhead, so profiles can come from real traffic.
**Usage:** "We switched to AutoFDO so the profiles come from production perf samples instead of a slow instrumented build."
**Related:** profile-guided optimization (PGO), post-link optimization (BOLT), sampling profiler, function inlining
**Plain:** A way to make a program faster by watching how it really runs in use, with light sampling, then telling the compiler which parts matter most.
**Simple:** A shop checks which aisles customers actually walk most during normal days, then moves the popular items closer to the door.

### closure conversion
**Meaning:** A compiler transformation that turns functions with free variables into closed code that takes an explicit environment record, paired with that record as a closure object. It lets nested and first-class functions be compiled to flat machine-level code.
**Usage:** "After closure conversion every lambda becomes a code pointer plus an environment struct."
**Related:** closure, lambda lifting, A-normal form (ANF), continuation-passing style (CPS)
**Plain:** A compiler step that packs up the outside values a small function uses and hands them over in a bundle, so the function no longer reaches outside itself.
**Simple:** Instead of a helper shouting to the kitchen for salt, you give them a lunchbox with the salt already packed inside.

### continuation-passing style (CPS)
**Meaning:** A program form in which functions never return; each takes an extra continuation argument representing the rest of the computation and calls it with its result. Compilers use CPS as an IR because control flow, returns and exceptions all become explicit calls.
**Usage:** "In CPS, an early return is just calling a different continuation, so the optimizer sees it like any other call."
**Related:** A-normal form (ANF), callback, tail call optimization (TCO), closure conversion
**Plain:** A style of code where, instead of giving an answer back, each step is told what to do next and passes its result straight on.
**Simple:** Rather than a clerk handing you a form back, they pass it directly to the next desk with a note saying who handles it after.

### Csmith (random program generation)
**Meaning:** A tool that generates random, valid C programs free of undefined behavior, used for differential testing of compilers: the same program is compiled by several compilers or optimization levels and any differing output reveals a compiler bug.
**Usage:** "Csmith found a miscompile: -O2 printed a different checksum than -O0 on the same generated program."
**Related:** fuzzing, differential testing, undefined behavior (UB), miscompilation
**Plain:** A tool that writes lots of random but correct test programs. Running them through different compilers shows bugs when the results disagree.
**Simple:** Giving the same random maths puzzle to three calculators; if one gives a different answer, that calculator is broken.

### e-graph (equality saturation)
**Meaning:** A data structure that compactly stores many equivalent forms of a program by grouping equal expressions into e-classes. Equality saturation applies rewrite rules until no new equivalences appear, then extracts the cheapest version, avoiding the phase-ordering problem of destructive rewrites.
**Usage:** "With an e-graph we can apply every rewrite rule at once and pick the cheapest form at extraction time."
**Related:** peephole optimization, term rewriting, phase ordering, instruction selection
**Plain:** A way for a compiler to keep many equally correct versions of a calculation at once, then pick the cheapest one at the end.
**Simple:** Writing down every route to the station on one map before choosing, instead of committing to the first shortcut you think of.

### inlining attributes and heuristics (always_inline, noinline)
**Meaning:** The cost model that decides whether a call is inlined, based on callee size, call frequency and thresholds, plus attributes like always_inline, noinline or forceinline that override it. Tuning them trades code size against call overhead and optimization opportunity.
**Usage:** "Mark the error path noinline so it stops bloating the hot loop, and let the heuristics handle the rest."
**Related:** function inlining, profile-guided optimization (PGO), code size, hot path
**Plain:** The rules a compiler uses to decide when to paste a small function's code directly where it is used, plus markers developers add to force or forbid that.
**Simple:** Deciding whether to copy a short recipe into your main recipe card or just write 'see page 12'; you can also insist either way.

### lambda lifting
**Meaning:** A transformation that moves nested functions to the top level, turning their free variables into extra parameters passed at every call site. Unlike closure conversion it needs no heap-allocated environment, but only works when all call sites are known.
**Usage:** "Lambda lifting removed the closure allocation, since the helper is only called directly inside this function."
**Related:** closure conversion, closure, function inlining, escape analysis
**Plain:** A compiler step that moves a function defined inside another function to the outside, and passes in the values it needed as extra inputs.
**Simple:** Instead of a cook asking the kitchen for the spices, the spices are handed over with every order, so the cook can work anywhere.

### loop unswitching
**Meaning:** A loop optimization that moves a loop-invariant condition outside the loop and creates one specialized copy of the loop per branch, removing the repeated test at the cost of larger code.
**Usage:** "Loop unswitching hoisted the debug flag check, so the hot loop has no branch at all."
**Related:** loop-invariant code motion (LICM), loop unrolling, branch prediction, code size
**Plain:** When a check inside a loop gives the same answer every time, the compiler checks it once and makes two separate loops, one for each answer.
**Simple:** Instead of asking 'is it raining?' before every step of your walk, you decide once at the door and grab an umbrella or not.

### MLIR (Multi-Level Intermediate Representation)
**Meaning:** A compiler infrastructure from the LLVM project for building IRs out of extensible dialects at different abstraction levels, such as tensors, loops and hardware ops, and progressively lowering between them. It is widely used in machine-learning and hardware compilers.
**Usage:** "We model the tensor ops as an MLIR dialect and lower them to the linalg and LLVM dialects."
**Related:** LLVM, intermediate representation (IR), lowering, domain-specific language (DSL)
**Plain:** A toolkit for building compilers that describes programs at several levels of detail, from high-level ideas down to machine steps, and converts between those levels.
**Simple:** Like having a building plan, then a floor plan, then a wiring diagram, each one turned into the next more detailed version.

### post-link optimization (BOLT)
**Meaning:** Optimizing an already linked binary using runtime profile data, mainly by reordering functions and basic blocks so hot code is packed together. BOLT is a widely used tool for this; gains come from fewer instruction-cache and TLB misses.
**Usage:** "Running BOLT on the release binary gave us a few percent just from better hot code layout."
**Related:** profile-guided optimization (PGO), AutoFDO (sample-based profile-guided optimization), instruction cache, link-time optimization (LTO)
**Plain:** Speeding up a finished program by rearranging its pieces so the most used parts sit close together, based on how it ran in practice.
**Simple:** Reorganizing a finished kitchen so the pans you grab most often hang right beside the stove.

### sea of nodes
**Meaning:** A graph-based IR where instructions are nodes connected by data and control dependency edges instead of being fixed in basic blocks, letting operations float freely until scheduling. It is used in several JIT compilers for Java and JavaScript.
**Usage:** "In a sea of nodes IR, pure arithmetic isn't tied to a block, so code motion basically comes for free."
**Related:** SSA (static single assignment), control flow graph (CFG), instruction scheduling, JIT compiler
**Plain:** A way for a compiler to represent a program as a web of steps linked only by what depends on what, so steps can be moved around freely.
**Simple:** A to-do list drawn as arrows showing which tasks need which, rather than a fixed order, so you can shuffle anything that isn't blocked.

### three-address code (TAC)
**Meaning:** A linear IR where each instruction performs one operation with at most three operands, typically a result and two inputs, such as t1 = a + b. Complex expressions are broken into temporaries, which simplifies analysis and code generation.
**Usage:** "The front end emits three-address code, so every expression is already split into temporaries."
**Related:** intermediate representation (IR), SSA (static single assignment), A-normal form (ANF), basic block
**Plain:** A simple way for a compiler to write a program as tiny steps, each doing one operation on at most two values and storing the result.
**Simple:** Writing 'total = price x 2 + tax' as two lines: 'step1 = price x 2', then 'total = step1 + tax'.

### undef and poison (LLVM poison value)
**Meaning:** Special LLVM values that stand for the results of questionable operations. Poison, for example from a signed overflow marked nsw, may flow through calculations and becomes undefined behavior only when it matters, such as in a branch; the freeze instruction stops it. This lets the optimizer move code safely.
**Usage:** "The pass speculated the add, so we need a freeze, or poison reaches the branch."
**Related:** undefined behavior, LLVM IR, speculative optimization, miscompile
**Plain:** A marker inside the compiler that says: this result can't be trusted, so don't base a decision on it.
**Simple:** A suspicious egg set aside: fine while it sits there, trouble once it goes into the cake.

### getelementptr (GEP)
**Meaning:** The LLVM IR instruction that calculates the address of a struct field or array element from a base pointer, types and indices. It never reads memory; a separate load does that. With inbounds, leaving the object's bounds yields poison.
**Usage:** "The GEP is fine, it's the load after it that crashes."
**Related:** LLVM IR, addressing mode, pointer arithmetic, undef and poison
**Plain:** A step that works out where something is stored without looking at it.
**Simple:** Working out that seat 14C is in row 14, third from the left, without walking there.

### mem2reg (SSA promotion)
**Meaning:** An LLVM pass that turns stack variables into SSA values by placing phi functions. Front ends can therefore emit simple loads and stores for every local variable and leave SSA construction to the compiler; most other optimizations depend on it.
**Usage:** "Just emit allocas for the locals, and mem2reg will clean them up."
**Related:** SSA, phi function, scalar replacement of aggregates, LLVM IR
**Plain:** A cleanup step that stops a program from writing values to memory when it could keep them at hand.
**Simple:** Keeping the screwdriver in your hand instead of returning it to the box after every screw.

### type-based alias analysis (TBAA)
**Meaning:** Alias analysis that assumes pointers to incompatible types do not refer to the same memory, as the strict aliasing rule of C and C++ allows. It enables reordering and vectorizing, but breaks code that reinterprets memory through casts; -fno-strict-aliasing turns it off.
**Usage:** "It works at -O0 and fails at -O2, so I suspect the pointer cast violates type-based alias analysis."
**Related:** alias analysis, strict aliasing rule, type punning, TypeSanitizer
**Plain:** The compiler assumes that differently labelled things are never the same thing, which lets it work faster.
**Simple:** Assuming the "shoes" box never contains hats, so you don't check it when a hat is missing.

### opt and llc (LLVM command-line tools)
**Meaning:** LLVM's developer tools: opt runs chosen optimization passes on LLVM IR, and llc turns IR into assembly or object code for a target. They are used to debug or test single compiler stages without a full front end.
**Usage:** "Dump the IR from clang and run opt with only that pass to see what it changes."
**Related:** LLVM IR, pass manager, instruction selection, Compiler Explorer
**Plain:** Two tools that let compiler developers try individual steps of the process separately.
**Simple:** Testing one station of an assembly line with the rest switched off.

### machine outliner (function outlining)
**Meaning:** A size optimization that moves repeated instruction sequences into a shared function and replaces each copy with a call, the opposite of inlining. It saves noticeable space in mobile apps and firmware, at the cost of extra calls.
**Usage:** "The machine outliner got us under the flash limit, but keep it off for the interrupt path."
**Related:** function inlining, size optimization, identical code folding, tail call
**Plain:** Steps that appear many times in a program are written once and referred to.
**Simple:** A songbook that prints the chorus once and then just says "repeat chorus".

### abstract interpretation
**Meaning:** A theory of static analysis that runs a program on simplified values, such as signs or ranges, instead of real ones, to find properties that hold for every execution. It is sound but approximate, so it may raise false alarms while never missing a covered error.
**Usage:** "The analyzer uses abstract interpretation with intervals, so it proves the index stays below 64."
**Related:** dataflow analysis, lattice, fixed-point iteration, clang static analyzer
**Plain:** A way to learn something certain about a program without running it, by using rough values.
**Simple:** Knowing a sum of two even numbers is even, without adding them up.

### partial evaluation (Futamura projections)
**Meaning:** Specializing a program for inputs that are already known, leaving a faster residual program for the rest. The first Futamura projection applies this to an interpreter and a fixed source program, and the result is effectively a compiled version of that program.
**Usage:** "Truffle uses partial evaluation to turn our AST interpreter into machine code."
**Related:** meta-compilation JIT, constant folding, function cloning, interpreter
**Plain:** Doing the parts of a job that are already decided in advance, so less is left for later.
**Simple:** Prefilling a form with everything that never changes, so only the date is missing.

### Halide
**Meaning:** A domain-specific language embedded in C++ for image and array processing that separates the algorithm from its schedule, meaning the tiling, vectorization and parallelism. You can tune performance without touching the algorithm.
**Usage:** "Only change the Halide schedule for the phone build; the blur algorithm stays the same."
**Related:** DSL, loop tiling, vectorizer, MLIR
**Plain:** A language for picture processing where what to compute and how to do it fast are written separately.
**Simple:** A play script and a stage plan: you can rearrange the stage without rewriting a line.

### XLA (Accelerated Linear Algebra)
**Meaning:** A compiler for machine learning computations, used by JAX and available for other frameworks, that takes a whole graph of tensor operations, fuses them and generates code for CPUs, GPUs and TPUs. It specializes on tensor shapes, so changing shapes can trigger recompilation.
**Usage:** "Pad the batches to fixed sizes, because XLA recompiles for every new shape."
**Related:** MLIR, loop fusion, just-in-time compiler, Triton
**Plain:** A tool that looks at a whole calculation for artificial intelligence and makes it run faster on special chips.
**Simple:** Planning all errands as one round trip instead of driving home after each stop.

### data flow (data-flow graph)
**Meaning:** The paths values take from where they are computed to where they are used. A compiler models this as a graph of operations linked by value dependencies, which shows what can be reordered, removed or run in parallel.
**Usage:** "There's no data flow from that load to the branch, so the scheduler is free to move it."
**Related:** data-flow analysis, control flow, def-use chain, static single assignment
**Plain:** It tracks where each result goes next. The compiler uses this to see which steps depend on each other and which don't.
**Simple:** In cooking, the sauce needs the chopped onions first, but the table can be set at any time.

### control flow
**Meaning:** The order in which the parts of a program may execute, including branches, loops, calls and exceptions. Compilers represent it as a control-flow graph of basic blocks and base many analyses and optimizations on it.
**Usage:** "The early return complicates the control flow, check the graph before and after the pass."
**Related:** control-flow graph, basic block, data flow, dominator tree
**Plain:** It is the route a program can take through its instructions: which step comes next, where it chooses and where it repeats.
**Simple:** A choose-your-own-adventure book: finish a page, then turn to the next one, jump ahead or loop back depending on your choice.

### dominance frontier
**Meaning:** For a block, the set of blocks just beyond the region it dominates: places where control can also arrive from paths that skip it. SSA construction uses dominance frontiers to decide where phi functions are needed.
**Usage:** "The variable is assigned in the then block, so it gets a phi in that block's dominance frontier."
**Related:** dominator tree, phi function, static single assignment, control-flow graph
**Plain:** It marks the first meeting points where a route through one part of the code joins routes that never went there. Values may differ there and need to be merged.
**Simple:** Where the road from your town first meets traffic from elsewhere, you can no longer assume every driver came through your town.

### dominator tree
**Meaning:** A tree over a function's basic blocks in which each block's parent is its closest dominator, the last block every path from the entry must pass through before reaching it. Passes use it for SSA, code motion and loop detection.
**Usage:** "Walk the dominator tree and reuse any expression an ancestor already computed."
**Related:** dominance frontier, post-dominator, control-flow graph, global value numbering
**Plain:** It is a family tree of code sections showing which ones you must have gone through to get to another. The compiler uses it to know what has surely already happened.
**Simple:** To reach the gate you must pass security, and to pass security you must pass check-in. Anyone at the gate has done both.

### post-dominator
**Meaning:** A block that every path from a given block to the function's exit must pass through. It tells the compiler what is certain to happen later, which helps with control dependence, code placement and finding where branches rejoin.
**Usage:** "The unlock sits in a post-dominator of the lock, so every path releases it."
**Related:** dominator tree, control-flow graph, control dependence, code sinking
**Plain:** It is a point in the code that you can't avoid on the way out. Whatever route the program takes from here, it will get there.
**Simple:** Whichever aisles you wander through in a shop, you pass the checkout before leaving.

### back edge (natural loop)
**Meaning:** A jump in the control-flow graph from a block to one that dominates it. The target is the loop header, and the natural loop consists of that header plus all blocks that can reach the jump without passing through the header.
**Usage:** "No back edge here, so what looks like a loop in the source was fully unrolled."
**Related:** control-flow graph, loop header and preheader, dominator tree, irreducible control flow
**Plain:** It is the jump that sends a program back to the start of a section it came through before. That jump is how the compiler recognizes a loop.
**Simple:** On a running track, the stretch that brings you back past the starting line is what turns a path into laps.

### loop header and preheader
**Meaning:** The header is the single entry block of a natural loop, executed at the start of every iteration. A preheader is a block placed just before it that runs once on entry, giving optimizations a place to move loop-invariant work.
**Usage:** "The pass created a preheader and hoisted the length lookup into it."
**Related:** natural loop, loop-invariant code motion, back edge, induction variable
**Plain:** The header is the doorway of a repeated section. The preheader is a spot right before the doorway for things that only need doing once.
**Simple:** Before painting ten fences you open the paint can once outside the routine, then start each fence at the same post.

### induction variable
**Meaning:** A variable that changes by a regular amount on each loop iteration, such as a counter or an array offset derived from it. Compilers analyze it to compute trip counts, simplify address arithmetic, unroll and vectorize.
**Usage:** "The compiler replaced the multiply with an add because the index is an induction variable."
**Related:** strength reduction, trip count, loop unrolling, scalar evolution
**Plain:** It is a number in a repeating section that goes up or down by the same step each round. Because it is predictable, the compiler can take shortcuts.
**Simple:** House numbers that rise by two along a street let you work out the tenth house without walking past the other nine.

### trip count
**Meaning:** The number of times a loop body runs for a given entry into the loop. When the compiler knows or can estimate it, it decides whether unrolling, peeling or vectorizing is worth the extra code.
**Usage:** "The trip count is only known at runtime, so the vectorizer added a scalar loop for the leftovers."
**Related:** induction variable, loop unrolling, vectorization, profile-guided optimization
**Plain:** It is how many rounds a loop goes. A compiler that knows this number can prepare the loop better.
**Simple:** Whether you carry plates one by one or fetch a trolley depends on how many trips you'd otherwise make.

### hot path and cold path
**Meaning:** The hot path is the code that runs very often in real use, while the cold path runs rarely, such as error handling. Compilers use hints or profiles to inline and lay out hot code tightly and move cold code out of the way.
**Usage:** "Mark the error branch as cold so it stops bloating the hot path."
**Related:** profile-guided optimization, code layout, inlining, branch hint
**Plain:** Some parts of a program run all the time and others almost never. The compiler puts its effort into the busy parts and tucks the rare ones aside.
**Simple:** You keep the coffee mugs at arm's reach and the fondue set in the back of the cupboard.

### redundant load elimination
**Meaning:** An optimization that removes a memory read when the value is already available from an earlier read or write and nothing in between could have changed it. Alias analysis decides whether that can be proven.
**Usage:** "It reads the field twice because the call in between might modify it, so redundant load elimination can't fire."
**Related:** alias analysis, MemorySSA, global value numbering, dead store elimination
**Plain:** If the program already fetched a value and it can't have changed, the compiler reuses it and skips fetching it again.
**Simple:** You checked the oven temperature a second ago and nobody touched the dial, so you don't walk over to look again.

### unreachable code elimination
**Meaning:** A compiler pass that deletes basic blocks no execution path can enter, for example after an unconditional return or behind a condition proven false. It shrinks code and simplifies the control-flow graph for later passes.
**Usage:** "After constant folding the debug branch is gone, unreachable code elimination swept it away."
**Related:** dead code elimination, constant propagation, control-flow graph, compiler warning
**Plain:** The compiler throws out instructions that the program could never get to. It makes the result smaller without changing what it does.
**Simple:** Pages that come after "The End" and that no chapter points to can be cut from the book.

### flow sensitivity and path sensitivity
**Meaning:** Two measures of how precise a program analysis is. A flow-sensitive analysis respects statement order and keeps facts per program point, while a path-sensitive one also distinguishes branches by their conditions instead of merging them.
**Usage:** "The warning is a false positive because the checker is flow-sensitive but not path-sensitive."
**Related:** data-flow analysis, abstract interpretation, may and must analysis, type narrowing
**Plain:** One kind of checking pays attention to the order of steps. The other also remembers which choices led there, which is more accurate and more work.
**Simple:** A doctor can note when each symptom appeared, and can also keep separate notes for days you did or didn't take the medicine.

### points-to set
**Meaning:** In pointer analysis, the set of memory objects that a pointer might refer to at some point in the program. Small or disjoint sets let the compiler prove that two accesses don't overlap and resolve indirect calls.
**Usage:** "The points-to set has only one function in it, so we can turn that indirect call into a direct one."
**Related:** alias analysis, pointer analysis, escape analysis, devirtualization
**Plain:** For each arrow in a program, it lists everything the arrow could be pointing at. A short list lets the compiler be braver.
**Simple:** A spare key could open the flat or the garage and nothing else. Knowing that list tells you which doors you never need to worry about.

### program slicing
**Meaning:** Extracting only the statements that can affect the value of a chosen variable at a chosen point, or, going forward, the statements it can affect. It follows data and control dependencies and helps debugging and analysis.
**Usage:** "Slice backwards from the wrong total and you only have a dozen lines to read."
**Related:** data flow, control dependence, static analysis, test case reduction
**Plain:** It cuts a program down to just the parts that matter for one particular result. Everything unrelated is left out.
**Simple:** To find out why the soup is salty, you look only at steps that put something into the soup, not at how you set the table.

### whole-program optimization (WPO)
**Meaning:** Optimizing with visibility into all source files or modules at once instead of one at a time. It enables cross-module inlining, removal of unused functions and devirtualization, at the cost of longer and more memory-hungry builds.
**Usage:** "Turn on whole-program optimization for release builds only, it doubles the link on my laptop."
**Related:** link-time optimization, inlining, translation unit, devirtualization
**Plain:** The compiler looks at the entire program together, not file by file. Seeing everything lets it cut and combine more, but building takes longer.
**Simple:** Planning meals for the whole week at once lets you use up leftovers that planning each day alone would waste.

### -Os and -Oz
**Meaning:** Compiler options that favor small output over top speed. -Os applies most optimizations while avoiding ones that grow the code, and -Oz, supported by Clang and newer GCC, shrinks size more aggressively.
**Usage:** "The firmware no longer fits in flash, try -Os before we start deleting features."
**Related:** optimization level, code size, inlining, -Og
**Plain:** These are switches that tell the compiler to make the finished program as compact as it reasonably can, even if it runs a bit slower.
**Simple:** Packing a carry-on bag: you roll the clothes tight and leave out bulky extras, even if unpacking takes a little longer.

### -Og
**Meaning:** An optimization level meant for the edit, compile and debug cycle. It enables optimizations that don't badly disturb debugging, so code runs faster than with -O0 while variables and line stepping stay more usable than at higher levels.
**Usage:** "Build the dev profile with -Og, plain -O0 is too slow to test and -O2 hides half the variables."
**Related:** optimization level, debug symbols, -Os and -Oz, debugger
**Plain:** It is a middle setting that speeds the program up a little while keeping it easy to inspect when something goes wrong.
**Simple:** Tidying your desk enough to work fast, but leaving papers where you can still trace what you did.

### missed optimization
**Meaning:** A case where the compiler could legally have produced better code but didn't, often because an analysis couldn't prove something or a heuristic decided against it. Optimization remarks help find the reason.
**Usage:** "File it as a missed optimization, the loop doesn't vectorize although the arrays can't overlap."
**Related:** optimization remarks, cost model, alias analysis, auto-vectorization
**Plain:** The compiler had a chance to make the program faster or smaller and didn't take it. Often it simply couldn't be sure the change was safe.
**Simple:** A driver sticks to the long route because the shortcut had no sign saying it was open.

### deforestation (fusion)
**Meaning:** A transformation that removes the temporary lists or trees built between chained operations, such as a map followed by a filter, by merging them into one traversal. It is common in functional language compilers and stream libraries.
**Usage:** "Fusion didn't kick in, so we're still allocating a whole intermediate list between the two maps."
**Related:** loop fusion, inlining, lazy evaluation, operator fusion
**Plain:** Instead of making a complete new list after every step, the compiler makes each item go through all steps at once. Less temporary stuff gets created.
**Simple:** Peel and chop each potato right away rather than filling a bowl with peeled ones first and then chopping them all.

### term rewriting
**Meaning:** Transforming expressions by repeatedly replacing parts that match a left-hand pattern with its right-hand side until no rule applies. Compilers use it for simplification and lowering rules, and must take care that rules terminate and don't undo each other.
**Usage:** "Adding that rule made term rewriting loop forever, because another rule turns it straight back."
**Related:** peephole optimization, pattern matching, instruction selection, e-graph
**Plain:** The compiler keeps swapping small pieces of a formula for simpler ones, following fixed rules, until nothing else can be swapped.
**Simple:** Swapping coins for bigger ones: five ones become a five, two fives become a ten, until no swap is left.

### binary decision diagram (BDD)
**Meaning:** A compact graph representing a Boolean function as a series of yes or no decisions with shared sub-results. Some program analyses use it to store very large sets and relations, such as points-to facts, efficiently.
**Usage:** "The analysis ran out of memory until we encoded the points-to relation as a BDD."
**Related:** points-to set, SAT solver, model checking, variable ordering
**Plain:** It is a flowchart of yes or no questions in which repeated parts are drawn only once. That saves a lot of space for complicated logic.
**Simple:** A troubleshooting chart where many different answers lead into the same follow-up box instead of copying that box each time.

### SMT solver (Z3)
**Meaning:** A program that decides whether logical formulas over things like bit vectors, integers and arrays can be satisfied, and returns an example if so. Compiler developers use solvers such as Z3 to verify rewrites and search for counterexamples.
**Usage:** "Ask Z3 whether the shift rewrite holds for every 32-bit input before we merge it."
**Related:** SAT solver, Alive2, formal verification, symbolic execution
**Plain:** It is a tool that answers whether some set of mathematical conditions can ever be true at once. People use it to check that a shortcut in a compiler is never wrong.
**Simple:** Rather than trying every key by hand, you ask a locksmith who can tell whether any key at all would open this lock.

### Alive2
**Meaning:** A tool that checks whether an LLVM IR function after optimization still refines the original, using an SMT solver. It reports a counterexample when a transformation is wrong, and its checking is bounded, for example for loops.
**Usage:** "Paste both functions into Alive2, it found an input where our rewrite introduces poison."
**Related:** SMT solver, miscompilation, undefined behavior, translation validation
**Plain:** It compares a piece of code before and after the compiler changed it and looks for any input where the new version behaves in a way the old one didn't allow.
**Simple:** A proofreader who compares the original and the translation and points to the exact sentence where the meaning changed.

### polyhedral optimizers (Polly, Pluto)
**Meaning:** Tools that model loop iterations and array accesses as points in geometric shapes, then reshape the schedule to improve locality and parallelism. Polly works on LLVM IR, and Pluto transforms C source code.
**Usage:** "Polly tiled the matrix multiply without us touching the source."
**Related:** loop tiling, loop interchange, data dependence, automatic parallelization
**Plain:** These tools treat nested loops like a grid of squares and find a smarter order to visit them. That makes better use of fast memory and several processor cores.
**Simple:** Tiling a floor in small square patches, so the tools and tiles you need stay within reach instead of crossing the room each time.

### tail merging (cross jumping)
**Meaning:** A size optimization that finds blocks ending in the same instruction sequence and keeps one copy, with the others jumping to it. It saves space but can make stack traces and line numbers point to surprising places.
**Usage:** "The crash shows the wrong line because tail merging folded both error exits into one."
**Related:** code size, -Os and -Oz, identical code folding, basic block
**Plain:** When several parts of the code finish the same way, the compiler writes that ending once and sends everyone there.
**Simple:** Three recipes that all end with the same glaze print it once and say "now go to the glaze page".

### if-conversion
**Meaning:** Replacing a branch with instructions that compute both outcomes and select one, such as a conditional move or predicated instructions. It avoids branch mispredictions but does extra work, so the compiler weighs the cost.
**Usage:** "If-conversion turned that unpredictable branch into a conditional move and the loop got much faster."
**Related:** branch prediction, conditional move, predication, vectorization
**Plain:** Instead of stopping to choose a route, the processor prepares both small results and then keeps the right one.
**Simple:** Unsure whether a guest wants tea or coffee, you prepare both small cups and hand over the one they name.

### MemorySSA
**Meaning:** An LLVM analysis that builds an SSA-like form over memory operations, linking each read to the writes that may define what it sees. Passes use it to find clobbering stores quickly without rescanning instructions.
**Usage:** "Ask MemorySSA for the clobbering access instead of walking back through the block yourself."
**Related:** static single assignment, alias analysis, redundant load elimination, phi function
**Plain:** It keeps track of which earlier write each read might be getting its value from. That helps the compiler decide what it can safely reuse or remove.
**Simple:** A logbook for a shared whiteboard: each time someone reads it, you can look up who wrote on it last.

### block arguments (basic block arguments)
**Meaning:** A way to merge values in SSA form by giving basic blocks parameters, with each jump passing values for them. They serve the role of phi functions and are used in IRs such as MLIR, Cranelift and Swift's SIL.
**Usage:** "This IR has block arguments, so the loop counter is passed along on the branch back to the header."
**Related:** phi function, static single assignment, basic block, MLIR
**Plain:** A section of code states which values it expects, and whoever jumps there hands them over, much like calling a small function.
**Simple:** A checkout desk that asks every customer for a receipt number, whichever door they came in through.

### region (nested IR region)
**Meaning:** In IRs such as MLIR, a list of basic blocks nested inside an operation, such as the body of a loop or function. The enclosing operation defines what the region means and how control enters and leaves it.
**Usage:** "The loop op keeps its body in a region, so we don't have to rediscover the loop from jumps."
**Related:** MLIR dialect, basic block, block arguments, structured control flow
**Plain:** It is a box of code placed inside a single instruction, such as everything that belongs to one loop. The structure stays visible to the compiler.
**Simple:** A folder inside a to-do list item holding the smaller steps that belong only to that item.

### dialect (MLIR dialect)
**Meaning:** In MLIR, a named set of operations, types and attributes that models one domain or abstraction level, such as arithmetic, linear algebra or LLVM IR. Several dialects can be mixed in one module and converted into one another.
**Usage:** "Keep it in the linalg dialect as long as possible, we lose the structure once it drops to loops."
**Related:** MLIR, progressive lowering, region, intermediate representation
**Plain:** It is a specialized vocabulary inside a compiler framework. Each vocabulary describes programs at one level of detail, from broad math down to machine-like steps.
**Simple:** Architects, electricians and plumbers each draw the same house with their own symbols.

### progressive lowering
**Meaning:** Translating a program from high-level to low-level form through several intermediate stages instead of one jump. Each stage keeps enough structure for the optimizations that are easiest at that level.
**Usage:** "With progressive lowering we fuse at the tensor level first and only then generate loops."
**Related:** lowering, MLIR dialect, intermediate representation, code generation
**Plain:** The compiler breaks a program down into simpler forms step by step, improving it at each step while the big picture is still visible.
**Simple:** Building a house plan from sketch to floor plan to wiring diagram, fixing each kind of problem at the stage where it shows best.

### tensor compiler (ML compiler, TVM)
**Meaning:** A compiler that takes a computation on multidimensional arrays, typically a neural network, and generates efficient code for CPUs, GPUs or accelerators. It fuses operations, picks memory layouts and schedules loops. Apache TVM is one example.
**Usage:** "The tensor compiler fused the normalization into the convolution and latency dropped."
**Related:** operator fusion, computation graph, progressive lowering, accelerator
**Plain:** It turns the math of an AI model into fast instructions for a particular chip.
**Simple:** A coach turns a general workout into a plan fitted to the machines in your particular gym.

### operator fusion
**Meaning:** Combining several tensor operations, such as a multiply followed by an add and an activation, into one kernel. Intermediate results then stay in registers or local memory instead of being written out and read back.
**Usage:** "Fusion fails across that reshape, so we're round-tripping the whole tensor through memory."
**Related:** tensor compiler, deforestation, loop fusion, computation graph
**Plain:** Several small math steps are done in one pass, so half-finished results don't have to be stored and fetched again.
**Simple:** Wash, dry and put away each plate in one motion instead of stacking all the wet ones first.

### automatic parallelization (OpenMP)
**Meaning:** Splitting work such as loop iterations across CPU threads with compiler help. Fully automatic parallelization needs proof that iterations are independent, while OpenMP directives let the programmer state it and have the compiler generate the threading code.
**Usage:** "The compiler won't parallelize that loop on its own, add the OpenMP pragma and declare the reduction."
**Related:** data dependence, vectorization, thread pool, race condition
**Plain:** The compiler divides a repetitive job among several processor cores. Often you have to tell it that the pieces don't depend on each other.
**Simple:** Four people can each address a quarter of the envelopes, but only if no envelope needs the one before it finished first.

### may and must analysis
**Meaning:** Two kinds of data-flow analysis. A may analysis collects facts that hold on at least one path, such as possible aliases, while a must analysis keeps only facts that hold on every path, such as variables definitely assigned.
**Usage:** "Definite assignment is a must analysis, so one branch without an initializer is enough to fail."
**Related:** data-flow analysis, flow sensitivity and path sensitivity, points-to set, lattice
**Plain:** One asks what could possibly be true, the other what is guaranteed to be true no matter which route the program takes.
**Simple:** You might take an umbrella if any forecast says rain, but only promise a picnic if every forecast says sun.

### cache (processor cache in optimization)
**Meaning:** The small fast memory near the CPU that compilers try to use well. Loop reordering, tiling, field layout and code placement aim to reuse data and instructions while they are still cached, because fetching from main memory is far slower.
**Usage:** "Interchange the loops so we walk the array row by row and stop missing the cache."
**Related:** data locality, loop tiling, cache miss, code layout
**Plain:** The processor keeps recently used things close by. A compiler arranges the work so that the next thing needed is usually already there.
**Simple:** Cooking goes faster when you use each spice several times while its jar is on the counter, before putting it back.
