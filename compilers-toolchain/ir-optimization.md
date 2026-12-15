### SSA (static single assignment)
**Meaning:** An IR property where every variable is assigned exactly once, making data dependencies explicit and enabling phi functions at merge points.
**Usage:** "we lower everything into SSA form before optimizing;";
**Related:** phi function, CFG, use-def chain

### control flow graph (CFG)
**Meaning:** A graph of basic blocks connected by edges representing possible execution paths, including branches and loops.
**Usage:** "run the analysis over the CFG;";
**Related:** basic block, dominance, loop

### basic block
**Meaning:** A straight-line run of instructions with a single entry and single exit, no internal branches.
**Usage:** "split the function into basic blocks;";
**Related:** CFG, leader, straight-line code

### phi function
**Meaning:** An SSA pseudo-instruction that selects a value depending on which predecessor block control arrived from.
**Usage:** "insert phi nodes at the join point;";
**Related:** SSA, dominance frontier, merge

### dominance
**Meaning:** A relation where block A dominates block B if every path to B passes through A, used for SSA construction and optimizations.
**Usage:** "compute the dominance frontier for phi placement;";
**Related:** immediate dominator, dominance frontier, post-dominance

### immediate dominator
**Meaning:** The closest unique node that dominates a given CFG node, forming the dominator tree.
**Usage:** "build the dominator tree from the immediate dominators;";
**Related:** dominator tree, dominance, SSA

### def-use chain
**Meaning:** The links between each variable definition and the uses it reaches, the data skeleton of SSA.
**Usage:** "walk the def-use chain to find dead assignments;";
**Related:** SSA, DCE, dataflow

### use-def chain
**Meaning:** For each use of a value, the definition that provides it, the reverse direction of def-use chains.
**Usage:** "the use-def chain tells us the value is never redefined;";
**Related:** def-use chain, SSA, live variables

### dataflow analysis
**Meaning:** A framework that computes facts at each program point by propagating them along CFG edges until a fixed point.
**Usage:** "this is a classic dataflow analysis over the CFG;";
**Related:** lattice, fixed point, live variables

### live variable analysis
**Meaning:** A dataflow analysis determining which variables hold values that will be read before being overwritten at each point.
**Usage:** "liveness drives the register allocator;";
**Related:** liveness, register allocation, dataflow

### available expressions analysis
**Meaning:** A forward dataflow analysis computing which expressions are guaranteed already computed on every path to a point.
**Usage:** "available expressions feed the GVN pass;";
**Related:** GVN, CSE, dataflow

### constant folding
**Meaning:** Evaluating expressions with constant operands at compile time, replacing them with their results.
**Usage:** "the compiler constant-folds 2 + 3 into 5;";
**Related:** constant propagation, peephole, compile-time evaluation

### constant propagation
**Meaning:** Replacing variables known to always hold a constant value with that constant throughout their live ranges.
**Usage:** "constant propagation collapses the conditional;";
**Related:** constant folding, sparse conditional, specialization

### sparse conditional constant propagation (SCCP)
**Meaning:** A combined algorithm that propagates constants and prunes unreachable code in a single fixed-point pass.
**Usage:** "SCCP handles both the constants and the dead branches;";
**Related:** constant propagation, DCE, partial redundancy

### copy propagation
**Meaning:** Replacing uses of a variable with the variable it was assigned from when the values are known equal.
**Usage:** "copy propagation cleans up the SSA phis;";
**Related:** SSA, simplification, value numbering

### common subexpression elimination (CSE)
**Meaning:** Eliminating recomputation of an expression whose value is already available and unchanged.
**Usage:** "CSE hoists the repeated address computation;";
**Related:** GVN, available expressions, redundancy

### global value numbering (GVN)
**Meaning:** Assigning numbers to equivalent expressions across a function to find and remove value redundancies.
**Usage:** "GVN unifies the two identical loads;";
**Related:** CSE, hashconsing, redundancy elimination

### dead code elimination (DCE)
**Meaning:** Removing computations whose results never flow to a store, return value, or side effect.
**Usage:** "DCE drops the unused multiply;";
**Related:** liveness, SSA, side effects

### dead store elimination (DSE)
**Meaning:** Removing stores to memory locations whose stored values are overwritten before being read.
**Usage:** "DSE removes the redundant initialization;";
**Related:** DCE, liveness, memory

### loop-invariant code motion (LICM)
**Meaning:** Hoisting computations that produce the same value on every loop iteration out of the loop body.
**Usage:** "LICM pulls the division out of the loop;";
**Related:** hoisting, loop, invariants

### strength reduction
**Meaning:** Replacing expensive operations with cheaper equivalent ones, like induction variable multiplication into addition.
**Usage:** "strength reduction turns the power into repeated adds;";
**Related:** induction variables, loops, arithmetic

### induction variable elimination
**Meaning:** Removing loop counters that are computed but never used after loop analysis.
**Usage:** "the induction variable is dead, so it gets eliminated;";
**Related:** strength reduction, loops, DCE

### loop unrolling
**Meaning:** Duplicating the loop body a fixed number of times to cut loop overhead and expose parallelism.
**Usage:** "unroll the inner loop by four;";
**Related:** loop overhead, vectorization, epilogue

### loop fission (loop distribution)
**Meaning:** Splitting one loop with multiple independent computations into separate loops for better cache and vectorization behavior.
**Usage:** "loop fission separates the reduction from the output writes;";
**Related:** loop fusion, tiling, cache

### loop fusion
**Meaning:** Merging adjacent loops over the same iteration space into one to reduce iteration overhead and improve locality.
**Usage:** "loop fusion combines the two passes;";
**Related:** loop fission, locality, iteration space

### loop tiling (blocking)
**Meaning:** Restructuring nested loops into rectangular chunks so working sets fit in cache.
**Usage:** "tiling improves the reuse distance;";
**Related:** cache blocking, locality, nested loops

### loop interchange
**Meaning:** Swapping the nesting order of loops to improve memory access locality or enable vectorization.
**Usage:** "interchange the loops so the inner loop strides by one;";
**Related:** locality, vectorization, nested loops

### software pipelining
**Meaning:** Overlapping iterations of a loop by interleaving stages, sustaining high throughput with an initiation interval.
**Usage:** "the scheduler software-pipelines the inner loop;";
**Related:** initiation interval, VLIW, modulo scheduling

### partial redundancy elimination (PRE)
**Meaning:** Making a computation fully available along all paths, by hoisting it or sinking duplicate copies.
**Usage:** "PRE eliminates the branchy duplication;";
**Related:** CSE, lazy code motion, hoisting

### lazy code motion
**Meaning:** The algorithm behind PRE that computes where to place a computation so it is executed exactly once per path.
**Meaning-note:** places computations at the earliest safe point and sinks them past redundant branches;
**Usage:** "lazy code motion schedules the guard expression;";
**Related:** PRE, hoisting, sinking

### alias analysis (pointer analysis)
**Meaning:** Determining whether two memory references may refer to the same location, deciding when reordering or caching is safe.
**Usage:** "the alias analysis proves the pointers do not overlap;";
**Related:** may-alias, no-alias, memory disambiguation

### no-alias (restrict) analysis
**Meaning:** Proving two pointers reference disjoint memory so loads and stores can be freely reordered between them.
**Usage:** "the restrict qualifier feeds the no-alias analysis;";
**Related:** alias analysis, restrict, reordering

### escape analysis
**Meaning:** Determining whether an object fails to escape its allocating scope, enabling stack allocation or scalar replacement.
**Usage:** "escape analysis lets the buffer stay on the stack;";
**Related:** scalar replacement, stack allocation, objects

### scalar replacement of aggregates
**Meaning:** Breaking an object or struct into independent scalar variables when the whole never escapes.
**Usage:** "scalar replacement removes the temporary record entirely;";
**Related:** escape analysis, SROA, struct layout

### interprocedural analysis
**Meaning:** Analysis that reasons across function boundaries, combining summaries of callers and callees.
**Usage:** "interprocedural analysis tracks the return values;";
**Related:** call graph, function summaries, IPA

### call graph
**Meaning:** A graph of functions with edges for call relationships, the basis for interprocedural optimization.
**Usage:** "walk the call graph bottom-up for inlining;";
**Related:** IPA, inlining, reachability

### function inlining
**Meaning:** Replacing a call site with the callee body, eliminating call overhead and enabling further local optimization.
**Usage:** "the inliner expands the small accessor;";
**Related:** call graph, cost model, inlining budget

### inlining budget
**Meaning:** A cost limit controlling how much code the inliner may add per function or call site.
**Usage:** "raise the inlining budget for the hot path;";
**Related:** inlining, cost model, code growth

### inline cache (compiler sense)
**Meaning:** Caching resolution decisions such as devirtualization results to avoid recomputing them during optimization.
**Usage:** "the inline cache keeps the devirtualization decision;";
**Related:** devirtualization, memoization, call sites

### profile-guided optimization (PGO)
**Meaning:** Using runtime execution profiles to guide optimizations like inlining, layout, and branch ordering.
**Usage:** "PGO puts the hot functions close together;";
**Related:** profiling, instrumentation, BOLT

### instrumentation profiling
**Meaning:** Collecting profile data by compiling extra counting code into the program and running it.
**Usage:** "instrumentation profiling gives exact counters;";
**Related:** PGO, sampling, counters

### sampling profiling
**Meaning:** Collecting profile data by periodically interrupting the process and recording where it is executing.
**Usage:** "sampling profiling has lower overhead than instrumentation;";
**Related:** PGO, statistical profiles, hot spots

### branch probability annotation
**Meaning:** Attaching predicted branch weights to control flow so downstream passes can lay out code accordingly.
**Usage:** "the front end attaches branch probabilities from the profile;";
**Related:** branch layout, PGO, weights

### hot/cold splitting
**Meaning:** Partitioning a function so frequently executed code and rarely executed code land in separate sections.
**Usage:** "hot/cold splitting keeps the fast path in cache;";
**Related:** code layout, sections, PGO

### code layout optimization
**Meaning:** Reordering functions and basic blocks in the output to improve instruction cache and branch prediction.
**Usage:** "the layout optimizer chains the hot blocks;";
**Related:** hot/cold splitting, fallthrough, cache

### superblock formation
**Meaning:** Joining straight-line regions from a single entry into larger blocks for better optimization scope.
**Usage:** "superblocks give the scheduler a bigger window;";
**Related:** basic blocks, trace scheduling, regions

### trace scheduling
**Meaning:** Optimizing the most frequently executed path (trace) through a program, compensating for side effects on other paths.
**Usage:** "trace scheduling specializes the common case;";
**Related:** traces, hot paths, compensation code

### region-based optimization
**Meaning:** Optimizing self-contained regions of a program that have single entry and exit points.
**Usage:** "the region optimizer treats the loop nest as one unit;";
**Related:** regions, structured code, superblocks

### vectorizer (auto-vectorization)
**Meaning:** A pass that transforms scalar operations into SIMD instructions, choosing vector width and handling remainder iterations.
**Usage:** "the vectorizer unrolls the reduction with shuffles;";
**Related:** SIMD, loop vectorization, masking

### loop vectorization
**Meaning:** Applying SIMD to iterations of a loop, including stride analysis and interleaving for memory-bound loops.
**Usage:** "loop vectorization needs a contiguous access pattern;";
**Related:** SIMD, strided access, gather/scatter

### SLP vectorizer (superword-level parallelism)
**Meaning:** A vectorization strategy that groups independent scalar operations within a basic block into vector ops.
**Usage:** "the SLP vectorizer packs the four multiplies;";
**Related:** SIMD, straight-line vectorization, shuffle

### masking (vector predication)
**Meaning:** Executing some lanes of a vector conditionally, handling loop remainders and conditional data without branches.
**Usage:** "masked stores handle the leftover elements;";
**Related:** SIMD, predication, remainders

### scalar optimization
**Meaning:** Improvements to the scalar (non-vector) code path, applied when vectorization is impossible or unprofitable.
**Usage:** "the scalar fallback keeps correctness for odd sizes;";
**Related:** vectorization, fallback, code size

### peephole optimization
**Meaning:** Local pattern-based rewriting of small instruction windows, such as replacing multiply-by-power-of-two patterns with shifts.
**Usage:** "the peephole pass cleans up redundant moves;";
**Related:** instruction selection, local patterns, macro expansion

### algebraic simplification
**Meaning:** Rewriting expressions using algebraic identities, like x + 0 to x or x * 1 to x.
**Usage:** "algebraic simplification removes the trivial terms;";
**Related:** constant folding, canonicalization, identities

### canonicalization
**Meaning:** Rewriting equivalent expressions into a standard form so later passes can compare and match them.
**Usage:** "canonicalization commutes the operands;";
**Related:** normalization, GVN, commutativity

### strength-driven layout
**Meaning:** Placing related code near each other according to expected execution frequency from profiles.
**Usage:** "the layout follows the profile ordering;";
**Related:** code layout, PGO, cache

### memory disambiguation
**Meaning:** Proving that loads and stores do not overlap so they can be reordered or forwarded in the pipeline.
**Usage:** "memory disambiguation allows the load to issue early;";
**Related:** alias analysis, store-to-load forwarding, scheduling

### store-to-load forwarding
**Meaning:** Satisfying a load directly from a recent overlapping store when addresses match, without waiting for the store to commit.
**Usage:** "store-to-load forwarding hides the store latency;";
**Related:** memory disambiguation, microarchitecture, latency

### loop distribution
**Meaning:** Distributing statements of one loop into separate loops to expose parallelism or improve locality per loop.
**Usage:** "loop distribution isolates the reduction;";
**Related:** loop fission, locality, parallelism

### array contraction
**Meaning:** Shrinking an array's lifetime or extent when only a window of elements is live at once.
**Usage:** "array contraction cuts the temporary buffer to one row;";
**Related:** scalar replacement, memory footprint, loops

### unroll-and-jam
**Meaning:** Unrolling an outer loop and fusing it with the inner loop to increase reuse and ILP.
**Usage:** "unroll-and-jam doubles the working set per iteration;";
**Related:** loop unrolling, loop fusion, ILP

### polyhedral optimization
**Meaning:** Representing loop iteration spaces and dependencies as polyhedra to derive optimal loop transformations automatically.
**Usage:** "the polyhedral model finds the legal tiling;";
**Related:** loop tiling, iteration space, dependence analysis

### dependence analysis
**Meaning:** Determining the ordering constraints between memory accesses in loops to decide legal transformations.
**Usage:** "dependence analysis proves the iterations are independent;";
**Related:** loop transformations, data dependencies, polyhedral

### loop fusion legality (dependence check)
**Meaning:** Verifying that fusing loops does not violate loop-carried dependences before applying the transformation.
**Usage:** "a dependence check gates the fusion decision;";
**Related:** dependence analysis, loop fusion, legality

### optimization pipeline
**Meaning:** The ordered sequence of optimization passes a compiler runs, often configurable per optimization level.
**Usage:** "the O2 pipeline adds vectorization;";
**Related:** pass manager, optimization levels, lowering

### pass manager
**Meaning:** The infrastructure that schedules, runs, and reports compiler passes over an IR.
**Usage:** "register the pass with the pass manager;";
**Related:** pipeline, IR, plugin passes

### IR lowering
**Meaning:** Gradually refining an IR from a high level toward the target, adding detail at each stage.
**Usage:** "lower the typed AST to a simpler IR;";
**Related:** IR, legalization, codegen

### legalization
**Meaning:** Transforming IR operations into forms the target supports, such as splitting wide types or expanding abstract ops.
**Usage:** "legalize the vector op for the target width;";
**Related:** lowering, type legalization, target

### type legalization
**Meaning:** Rewriting operations on unusual types into combinations of supported types.
**Usage:** "type legalization splits the i128 multiply;";
**Related:** legalization, types, target

### tail duplication
**Meaning:** Duplicating a block's code into multiple predecessors to specialize each path and remove branches.
**Usage:** "tail duplication specializes the two exits;";
**Related:** block duplication, branch removal, specialization

### block placement
**Meaning:** Choosing the layout order of basic blocks to maximize fallthrough on likely paths.
**Usage:** "block placement lines up the hot path;";
**Related:** code layout, fallthrough, branch prediction

### branch folding
**Meaning:** Combining consecutive conditional branches on the same condition into a single test.
**Usage:** "branch folding merges the two null checks;";
**Related:** branches, code layout, specialization

### jump threading
**Meaning:** Rewriting branches to jump directly to their final destination when the target is also a conditional branch.
**Usage:** "jump threading short-circuits the guard;";
**Related:** branches, CFG simplification, specialization

### critical edge splitting
**Meaning:** Inserting blocks on edges from a multi-successor block to a single-predecessor block so profiles can be split cleanly.
**Usage:** "split the critical edge before inserting the phi;";
**Related:** CFG, edges, profiling

### edge splitting
**Meaning:** Breaking CFG edges into two with a new block, enabling block insertion without disturbing block semantics.
**Usage:** "edge splitting makes room for the guard;";
**Related:** critical edge, CFG, block insertion

### loop rotation
**Meaning:** Transforming loops between pre-test and post-test forms to enable better optimization or match the target.
**Usage:** "loop rotation turns the while into a do-while;";
**Related:** loops, do-while, rotation

### loop peeling
**Meaning:** Splitting the first (or last) iterations out of a loop to handle special cases like remainders or initial values.
**Usage:** "loop peeling handles the first iteration separately;";
**Related:** unrolling, remainders, specialization

### loop versioning
**Meaning:** Generating two loop variants, a fast specialized one and a general fallback, choosing at runtime.
**Usage:** "loop versioning checks alignment before the fast path;";
**Related:** specialization, guards, runtime checks

### runtime checks (in optimization)
**Meaning:** Inserting cheap assertions so an aggressive optimization can bail out safely when its assumption fails.
**Usage:** "the optimizer adds a runtime check for overlap;";
**Related:** speculation, guards, deoptimization

### speculative optimization
**Meaning:** Optimizing under an assumption and emitting a check that recovers correctness if the assumption fails.
**Usage:** "speculative optimization assumes no aliasing;";
**Related:** deoptimization, guards, prediction

### code motion (sinking)
**Meaning:** Moving computations to the latest point where their result is needed, freeing registers early.
**Usage:** "sinking pushes the division past the early return;";
**Related:** LICM, hoisting, register pressure

### hoisting
**Meaning:** Moving a computation to an earlier point so it dominates more uses, often out of loops or branches.
**Usage:** "hoist the invariant test above the loop;";
**Related:** LICM, sinking, PRE

### instruction combining
**Meaning:** Merging pairs of instructions into fused or stronger forms, like multiply-add from multiply plus add.
**Usage:** "instruction combining emits an FMA;";
**Related:** peephole, FMA, DAG optimization

### DAG representation
**Meaning:** A directed acyclic graph of expressions where common subtrees are shared, used for local optimization.
**Usage:** "build the DAG so the shared term appears once;";
**Related:** CSE, expression trees, local optimization

### value numbering (local)
**Meaning:** Numbering expressions within a block so identical ones are computed only once.
**Usage:** "local value numbering catches the duplicate load;";
**Related:** GVN, CSE, blocks

### hashconsing
**Meaning:** Interning IR nodes so structurally identical nodes share one object, speeding equality and passes.
**Usage:** "hashconsing makes the IR nodes cheap to compare;";
**Related:** interning, IR, deduplication

### canonical IR forms
**Meaning:** Normalized IR shapes chosen to simplify passes, such as explicit memory model or single successor form.
**Usage:** "pick a canonical form before the analysis passes;";
**Related:** IR design, normalization, passes

### fixed-point iteration
**Meaning:** Repeatedly applying transfer functions until dataflow facts stop changing, guaranteeing convergence.
**Usage:** "the analysis iterates to a fixed point;";
**Related:** dataflow, lattice, convergence

### lattice (dataflow)
**Meaning:** The ordered set of values a dataflow analysis tracks, with meet operations for merging paths.
**Usage:** "the lattice has top, bottom, and partial values;";
**Related:** dataflow, meet, transfer function

### transfer function
**Meaning:** The function an analysis applies at each instruction to update the running facts.
**Usage:** "the transfer function kills the old value;";
**Related:** dataflow, gen-kill, facts

### gen-kill framework
**Meaning:** A classic dataflow formulation where each statement generates and kills facts.
**Usage:** "live variables fit the gen-kill framework;";
**Related:** dataflow, live variables, reaching definitions

### reaching definitions
**Meaning:** A dataflow analysis computing which assignments may reach each program point.
**Usage:** "reaching definitions drive the SSA construction;";
**Related:** dataflow, SSA, DCE

### availability analysis
**Meaning:** Computing which expressions or facts are guaranteed to hold at each program point.
**Usage:** "availability analysis powers the CSE pass;";
**Related:** CSE, GVN, dataflow

### constant folding in IR construction
**Meaning:** Folding constants while building the IR so downstream passes see simplified code from the start.
**Usage:** "fold during IR construction to keep the passes simple;";
**Related:** constant folding, IR building, simplification

### optimization levels (O0-O3)
**Meaning:** Named bundles of optimization passes traded against compile time and debugging fidelity.
**Usage:** "build with O2 for the release;";
**Related:** pipeline, pass manager, debugging

### compile-time optimization tradeoffs
**Meaning:** Balancing analysis depth and pass count against acceptable compile duration.
**Usage:** "we hit the compile-time budget at O3;";
**Related:** optimization levels, IR complexity, caching

### size optimization
**Meaning:** Optimizing for smaller code, preferring calls over inlining and compact encodings.
**Usage:** "the size build disables unrolling;";
**Related:** code size, inlining, Os

### performance optimization
**Meaning:** Optimizing for execution speed, accepting larger code when the payoff is throughput or latency.
**Usage:** "the perf build inlines aggressively;";
**Related:** O3, PGO, inlining

### cost model
**Meaning:** An estimate of the cost or benefit of a transformation, guiding decisions like inlining and unrolling.
**Usage:** "the cost model weighs code growth against speedup;";
**Related:** inlining budget, heuristics, TCO

### transformation cost (TCO)
**Meaning:** A framework comparing before and after versions of code to decide whether a rewrite is profitable.
**Usage:** "TCO gates the speculative expansion;";
**Related:** cost model, profitability, transformation

### profiling-driven layout
**Meaning:** Ordering functions and data by measured runtime behavior to improve cache and TLB locality.
**Usage:** "the linker lays out functions by profile counts;";
**Related:** code layout, PGO, function ordering

### machine-independent optimization
**Meaning:** Transformations that apply regardless of target hardware, like CSE and constant propagation.
**Usage:** "keep these passes machine-independent;";
**Related:** IR, portability, passes

### machine-dependent optimization
**Meaning:** Transformations exploiting target specifics like register classes, pipeline shapes, or instruction encodings.
**Usage:** "the machine-dependent pass picks the fast immediates;";
**Related:** backend, target, instruction selection

### loop nest optimization
**Meaning:** Applying transformations across nested loops together, like interchange, fission, and tiling in combination.
**Usage:** "the loop nest optimizer picks interchange plus tiling;";
**Related:** tiling, interchange, locality

### reduction optimization
**Meaning:** Special handling of associative accumulations, enabling vectorization and reassociation of reductions.
**Usage:** "reassociation lets the vectorizer combine the sums;";
**Related:** vectorization, associativity, accumulators

### reassociation
**Meaning:** Regrouping operations to change evaluation order, exposing parallelism or better vectorization at the cost of exact FP semantics.
**Usage:** "reassociation reorders the float adds;";
**Related:** associativity, vectorization, FP semantics

### fast-math assumptions
**Meaning:** Relaxing IEEE floating-point guarantees, like associativity, to enable more aggressive optimizations.
**Usage:** "fast-math lets the compiler reassociate;";
**Related:** FP semantics, reassociation, flags

### memory optimization (stack coloring)
**Meaning:** Placing stack objects so their live ranges share storage, shrinking the stack frame.
**Usage:** "stack coloring merges the short-lived locals;";
**Related:** stack frame, liveness, memory layout

### frame layout optimization
**Meaning:** Ordering stack slots by size and alignment to minimize padding in the frame.
**Usage:** "frame layout sorts slots by alignment;";
**Related:** stack frame, alignment, padding

### alignment optimization
**Meaning:** Choosing data alignments to match target access patterns and avoid split accesses.
**Usage:** "align the array to the vector width;";
**Related:** alignment, vectorization, data layout

### data layout specification
**Meaning:** A description of type sizes, alignments, and address spaces guiding IR and codegen decisions.
**Usage:** "the data layout puts pointers at eight bytes;";
**Related:** ABI, alignment, target

### address space annotation
**Meaning:** Tagging IR values with distinct address spaces like stack, global, or constant memory.
**Usage:** "annotate the constant pool loads with their address space;";
**Related:** memory model, IR, address spaces

### region analysis
**Meaning:** Identifying self-contained code regions with single entries and exits to scope optimizations.
**Usage:** "region analysis groups the inner loop into one unit;";
**Related:** regions, superblocks, optimization scope

### interprocedural constant propagation
**Meaning:** Propagating constants across call boundaries using call-site information and function summaries.
**Usage:** "interprocedural constant propagation specializes the callee;";
**Related:** IPA, constant propagation, cloning

### function cloning (specialization)
**Meaning:** Creating specialized copies of a function for particular argument patterns or call contexts.
**Usage:** "the compiler clones the function for the constant flag;";
**Related:** IPA, specialization, constant propagation

### context sensitivity
**Meaning:** Distinguishing multiple call sites of the same function during analysis for more precise results.
**Usage:** "context sensitivity separates the recursive calls;";
**Related:** IPA, call graph, precision

### field-sensitive analysis
**Meaning:** Tracking object fields separately rather than treating a whole object as one value.
**Usage:** "field sensitivity tells the loads apart;";
**Related:** pointer analysis, precision, fields

### object-sensitive analysis
**Meaning:** Distinguishing analysis results per receiver object, improving precision for object-oriented code.
**Usage:** "object sensitivity helps the virtual call analysis;";
**Related:** pointer analysis, IPA, precision

### k-limiting
**Meaning:** Bounding analysis contexts (like call chain length) to keep interprocedural analysis tractable.
**Usage:** "k-limiting keeps the call-string analysis bounded;";
**Related:** context sensitivity, IPA, precision

### demand-driven analysis
**Meaning:** Computing only the facts needed for a specific query instead of the whole program's facts.
**Usage:** "demand-driven analysis answers just the reachability question;";
**Related:** pointer analysis, on-demand, precision

### on-demand pointer analysis
**Meaning:** Refining points-to information lazily as queries arise, avoiding full-program analysis cost.
**Usage:** "the on-demand pointer analysis resolves only the hot references;";
**Related:** alias analysis, demand-driven, precision

### optimization fuzzing
**Meaning:** Generating random programs and comparing optimized versus unoptimized behavior to find miscompiles.
**Usage:** "optimization fuzzing caught the vectorizer bug;";
**Related:** testing, correctness, random programs

### equivalence checking (compiler)
**Meaning:** Verifying that before and after IR are semantically equivalent for a transformation.
**Usage:** "equivalence checking validates the rewrite;";
**Related:** verification, transformations, correctness

### miscompile
**Meaning:** A compiler bug where valid input produces code with wrong behavior.
**Usage:** "the optimization triggered a miscompile on wide types;";
**Related:** correctness, optimization bug, testing

### optimization opportunity analysis
**Meaning:** Surveying code to find where planned optimizations would actually pay off.
**Usage:** "the opportunity analysis flags the reduction loops;";
**Related:** profiling, cost model, hot spots

### scalar evolution analysis
**Meaning:** Computing how a value changes across loop iterations, typically as linear or affine expressions.
**Usage:** "scalar evolution proves the pointer advances by a constant;";
**Related:** induction variables, vectorization, loops

### polyhedral transformation legality
**Meaning:** Checking that a loop transformation preserves all dependences within the iteration space.
**Usage:** "legality under the polyhedral model depends on the dependences;";
**Related:** polyhedral, dependence analysis, legality

### iteration space
**Meaning:** The multi-dimensional index space over which a loop nest executes.
**Usage:** "the iteration space is three dimensions deep;";
**Related:** polyhedral, loop nest, transformations

### dependence distance
**Meaning:** The iteration offset between dependent accesses, determining how far transformations can move code.
**Usage:** "the dependence distance is one iteration;";
**Related:** dependence analysis, loop transformations, legality

### affine transformation
**Meaning:** A loop transformation expressible as affine index functions, the sweet spot for polyhedral optimization.
**Usage:** "interchange is an affine transformation;";
**Related:** polyhedral, loop interchange, index maps

### unroll factor
**Meaning:** The number of loop body copies produced by unrolling, chosen by cost and divisibility heuristics.
**Usage:** "pick an unroll factor of four for the inner loop;";
**Related:** loop unrolling, cost model, remainders

### epilogue loop
**Meaning:** The leftover-iteration loop after unrolling when the trip count is not a multiple of the factor.
**Usage:** "the epilogue handles the last two iterations;";
**Related:** unrolling, remainders, loops

### prologue loop
**Meaning:** Peel-off iterations executed before the main loop, often to establish initial values.
**Usage:** "the prologue runs once before the vector loop;";
**Related:** peeling, remainders, loops

### strip mining
**Meaning:** Splitting a loop into chunks of fixed size, the basis of tiling and unroll-plus-jam schemes.
**Usage:** "strip mining bounds the working set per chunk;";
**Related:** tiling, loops, blocking

### runtime library calls in optimization
**Meaning:** Replacing inline expansions with calls to optimized library routines when size or complexity dominates.
**Usage:** "the optimizer calls the runtime memcpy for the big copy;";
**Related:** runtime library, code size, expansion

### builtin recognition
**Meaning:** Mapping common source patterns onto target builtins or intrinsics during optimization.
**Usage:** "the builtin pass recognizes the popcount idiom;";
**Related:** intrinsics, patterns, lowering

### intrinsic lowering
**Meaning:** Expanding architecture intrinsics into concrete instruction sequences during code generation.
**Usage:** "lower the intrinsic to the vector shuffle sequence;";
**Related:** intrinsics, codegen, expansion

### peephole register tightening
**Meaning:** Local rewrites that reduce register usage or remove moves in instruction sequences.
**Usage:** "peephole tightening drops the redundant move;";
**Related:** peephole, register allocation, moves

### copy coalescing
**Meaning:** Merging virtual registers connected by copies so they share physical registers.
**Usage:** "coalescing eliminates the move between the registers;";
**Related:** register allocation, interference, copies

### interference-based allocation input
**Meaning:** The interference graph or interval structure derived from liveness for the register allocator.
**Usage:** "build the interference graph before coloring;";
**Related:** liveness, register allocation, graph coloring

### chunked optimization
**Meaning:** Optimizing large functions in segments to bound compile time and memory use.
**Usage:** "chunked optimization keeps the big kernel compilable;";
**Related:** compile time, IR size, segmentation

### incremental compilation (optimization)
**Meaning:** Re-optimizing only changed regions of code while preserving cached results for the rest.
**Usage:** "incremental compilation re-runs passes on the edited function;";
**Related:** caching, incremental builds, IR

### optimization replays
**Meaning:** Re-running an optimization pipeline over saved IR without recompiling from source.
**Usage:** "replays let us compare pass orderings;";
**Related:** caching, pipeline, experimentation

### pass ordering
**Meaning:** The sequence in which optimization passes run, which strongly affects final code quality.
**Usage:** "pass ordering matters more than any single pass;";
**Related:** pipeline, heuristics, experimentation

### optimization heuristics
**Meaning:** Rule-of-thumb decisions that trade precision for speed when making transformation choices.
**Usage:** "the inlining heuristic caps growth at ten times;";
**Related:** cost model, thresholds, decisions

### threshold tuning
**Meaning:** Adjusting numeric limits like unroll counts or inlining sizes based on measurement.
**Usage:** "threshold tuning improved the loop by a few percent;";
**Related:** heuristics, cost model, measurement

### optimization report
**Meaning:** Compiler output summarizing which optimizations fired and why others did not.
**Usage:** "the optimization report shows the loop did not vectorize;";
**Related:** diagnostics, remarks, feedback

### optimization remarks
**Meaning:** Non-error diagnostics explaining optimization decisions, such as why vectorization was skipped.
**Usage:** "read the remarks to see the vectorizer's reason;";
**Related:** diagnostics, reports, vectorizer

### vectorization report
**Meaning:** A diagnostic detailing which loops were vectorized, at what width, and what blocked others.
**Usage:** "the vectorization report names the offending stride;";
**Related:** vectorizer, remarks, diagnostics

### analysis caching
**Meaning:** Reusing analysis results across passes or compilations when the IR has not changed.
**Usage:** "analysis caching avoids recomputing dominators;";
**Related:** caching, dataflow, incremental

### IR verification
**Meaning:** Checking IR invariants like SSA form and type correctness after each transformation.
**Usage:** "run IR verification after every pass;";
**Related:** SSA, invariants, correctness

### pass instrumentation
**Meaning:** Wrapping passes to record timing, statistics, and IR changes during optimization.
**Usage:** "pass instrumentation shows where compile time goes;";
**Related:** profiling, passes, statistics

### optimization statistics
**Meaning:** Counters collected during compilation, like inlined calls or vectorized loops, guiding tuning.
**Usage:** "the statistics show forty percent of calls inlined;";
**Related:** instrumentation, heuristics, reporting

### late optimization
**Meaning:** Applying final improvements after register allocation or scheduling when target details are known.
**Usage:** "late optimization fixes the peephole patterns;";
**Related:** codegen, peephole, scheduling

### early optimization
**Meaning:** Applying high-level simplifications before IR is fully lowered, when structure is richest.
**Usage:** "early optimization collapses the redundant branches;";
**Related:** lowering, IR, simplification

### mid-end optimization
**Meaning:** The target-independent optimization stage between front-end lowering and back-end code generation.
**Usage:** "the mid-end runs the alias and loop passes;";
**Related:** IR, passes, backend

### middle-end passes
**Meaning:** The machine-independent transformation passes operating on the mid-level IR.
**Usage:** "middle-end passes keep the IR portable;";
**Related:** mid-end, IR, passes