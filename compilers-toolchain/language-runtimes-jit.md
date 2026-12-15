### just-in-time compiler (JIT)
**Meaning:** A compiler that translates source or bytecode to machine code while the program is running, using runtime information to optimize.
**Usage:** "the JIT compiled the hot loop after a few hundred iterations."
**Related:** interpreter, tiered compilation, deoptimization

### ahead-of-time compiler (AOT)
**Meaning:** A compiler that produces executable code before the program starts, as opposed to compiling at runtime.
**Usage:** "the AOT build produces a single startup-fast binary."
**Related:** JIT, native image, linker

### tiered compilation
**Meaning:** A JIT strategy that starts with quick code and promotes hot methods through increasingly optimizing tiers.
**Usage:** "tiered compilation kept startup low while still optimizing the hot paths."
**Related:** tier, optimizing compiler, interpreter

### tier (compilation tier)
**Meaning:** A level in a tiered JIT system, each trading compile cost for code quality.
**Usage:** "the method stayed in the baseline tier because it never got hot."
**Related:** tiered compilation, tier-up, optimizing compiler

### tier-up
**Meaning:** The transition of a method from a lower compilation tier to a higher one when it becomes hot.
**Usage:** "the tier-up decision came from the invocation counter."
**Related:** tier, invocation counter, JIT

### tier-down (deoptimization tier)
**Meaning:** Falling back to a lower tier or the interpreter after deoptimization or repeated failures.
**Usage:** "after many deopts the method stayed at the lower tier."
**Related:** deoptimization, tier, bailout

### interpreter (bytecode)
**Meaning:** The component that executes instructions one at a time without compiling them to machine code.
**Usage:** "the interpreter runs the cold startup code directly."
**Related:** bytecode, VM, JIT

### bytecode
**Meaning:** A compact, portable, low-level instruction format executed by a virtual machine or interpreter.
**Usage:** "the compiler emits bytecode that the VM executes."
**Related:** interpreter, VM, ISA

### bytecode VM
**Meaning:** A virtual machine executing bytecode, often with an interpreter loop plus JIT tiers.
**Usage:** "the bytecode VM dispatches opcodes from its switch loop."
**Related:** interpreter, JIT, dispatch

### interpreter loop (dispatch loop)
**Meaning:** The central loop of an interpreter that fetches the next instruction, decodes it, and executes it.
**Usage:** "the interpreter loop reads one opcode per iteration."
**Related:** dispatch, bytecode, VM

### threaded interpreter
**Meaning:** An interpreter implementation where each handler jumps to the next handler directly, reducing dispatch overhead.
**Usage:** "threaded code dispatch sped up the interpreter noticeably."
**Related:** dispatch, interpreter loop, computed goto

### computed goto
**Meaning:** A C extension allowing the interpreter to jump directly between handlers using a label table.
**Usage:** "the interpreter uses computed goto for fast dispatch."
**Related:** threaded interpreter, dispatch, GNU C

### dispatch table
**Meaning:** A table mapping opcodes to handler functions or addresses, used by interpreters and virtual machines.
**Usage:** "the dispatch table maps each opcode to its handler."
**Related:** interpreter, VM, opcode

### superinstruction
**Meaning:** A fused sequence of common bytecode operations executed as one instruction to reduce dispatch overhead.
**Usage:** "the VM fuses the load-and-add into a superinstruction."
**Related:** interpreter, dispatch, optimization

### Quickening
**Meaning:** Replacing generic bytecode ops with specialized variants after they run time, without full compilation.
**Usage:** "quickening specialized the attribute load before the JIT kicked in."
**Related:** interpreter, specialization, bytecode

### baseline JIT
**Meaning:** The first JIT tier producing simple machine code quickly, without extensive optimization.
**Usage:** "the baseline JIT replaced the interpreter for the hot method."
**Related:** tier, optimizing JIT, tiered compilation

### optimizing JIT
**Meaning:** A JIT tier performing aggressive optimizations based on profiling data, with guards that may deoptimize.
**Usage:** "the optimizing JIT inlined the accessor and hoisted the bounds check."
**Related:** speculative optimization, deoptimization, tier

### deoptimization
**Meaning:** Reverting from optimized compiled code to a less optimized or interpreted version when an assumption fails.
**Usage:** "deoptimization happened when the guard saw a new type."
**Related:** guard, bailout, speculative optimization

### deopt point
**Meaning:** A program location in optimized code where the runtime can safely reconstruct the state and deoptimize.
**Usage:** "the deopt point records the frame state before the guard."
**Related:** deopt, guard, state reconstruction

### deopt guard
**Meaning:** A runtime check verifying an assumption made by optimized code, triggering deoptimization on failure.
**Usage:** "the call-site deopt guard checks the receiver's class."
**Related:** deoptimization, speculation, check

### bailout (deopt exit)
**Meaning:** The path from optimized code back to the interpreter when an assumption is broken.
**Usage:** "the bailout transferred the frame to the interpreter."
**Related:** deoptimization, interpreter, exit

### frame state (deopt metadata)
**Meaning:** The metadata describing virtual values and bytecode positions at a deopt point, enabling state reconstruction.
**Usage:** "the frame state records the live values for the bailout."
**Related:** deoptimization, frame, metadata

### state reconstruction
**Meaning:** Rebuilding the interpreter frame from optimized machine state during deoptimization.
**Usage:** "state reconstruction materialized the virtual objects for the interpreter."
**Related:** deoptimization, virtual object, frame

### speculative optimization
**Meaning:** Optimizing under assumptions (types, bounds, shape of objects) that are checked at runtime and may be invalidated.
**Usage:** "speculative optimization assumed the array stays monomorphic."
**Related:** guard, deoptimization, type feedback

### guard condition
**Meaning:** The condition whose failure triggers deoptimization, checking types, shapes, or values the optimized code assumes.
**Usage:** "the guard condition verified the object map is unchanged."
**Related:** speculative optimization, deoptimization, check

### type feedback
**Meaning:** Runtime-observed type information collected at program points that guides specialization decisions.
**Usage:** "type feedback said the call site saw only two receiver types."
**Related:** polymorphic inline cache, profiling, speculation

### type profile
**Meaning:** A summarized record of observed types at a site, used to choose monomorphic or polymorphic strategies.
**Usage:** "the type profile marked the site as megamorphic."
**Related:** inline cache, type feedback, polymorphic

### monomorphic call site
**Meaning:** A call site that has only ever seen one receiver type or function, ideal for inlining.
**Usage:** "the monomorphic call site was inlined completely."
**Related:** inline cache, megamorphic, inlining

### polymorphic call site
**Meaning:** A call site that sees a small number of types, handled by a polymorphic inline cache.
**Usage:** "the polymorphic call site got a small chain of type checks."
**Related:** inline cache, megamorphic, dispatch

### megamorphic call site
**Meaning:** A call site seeing many types, too varied for inline-cache specialization, falling back to generic dispatch.
**Usage:** "the megamorphic call site lost the inline cache optimization."
**Related:** polymorphic, inline cache, dispatch

### inline cache (IC)
**Meaning:** A runtime cache at a call or property access site storing the last resolved target or shape to speed up repeated access.
**Usage:** "the inline cache remembered that the property lives at offset eight."
**Related:** monomorphic call site, type feedback, dispatch

### hidden class (shape)
**Meaning:** A runtime representation of an object's layout shared among objects with the same property additions, enabling fast property lookup.
**Usage:** "adding the property created a new hidden class and invalidated the cache."
**Related:** inline cache, object shape, transition

### map transition (shape transition)
**Meaning:** A recorded edge from one hidden class to another when a property is added, forming a shape tree.
**Usage:** "the map transition lets the VM find the shape for the added field."
**Related:** hidden class, inline cache, object

### property access cache
**Meaning:** Caching the offset or resolution of a property access so subsequent accesses skip lookup.
**Usage:** "the property access cache stores the field offset."
**Related:** inline cache, hidden class, dispatch

### virtual method dispatch
**Meaning:** Selecting the implementation of an overridden method at runtime based on the object's dynamic type.
**Usage:** "virtual method dispatch picks the subclass implementation."
**Related:** inline cache, vtable, dynamic type

### method handle
**Meaning:** A typed, directly invokable reference to a method used by dynamic-language runtimes for fast calls.
**Usage:** "the call site bound a method handle to the target function."
**Related:** dispatch, call site, dynamic language

### call site (JIT)
**Meaning:** An executable site object that links a call target and caches dispatch decisions.
**Usage:** "the call site relinked when the target changed."
**Related:** inline cache, dispatch, linkage

### dynamic language runtime
**Meaning:** The component supporting dynamic-language features such as dynamic dispatch, redefinition, and object models at runtime.
**Usage:** "the dynamic language runtime handles the duck-typed call."
**Related:** dispatch, runtime, JIT

### intrinsic (JIT)
**Meaning:** A runtime-known operation the JIT compiles directly to machine code or a fast path.
**Usage:** "the JIT recognized the math intrinsic and emitted the instruction."
**Related:** builtin, lowering, JIT

### escape analysis (JIT)
**Meaning:** Proving an allocated object does not escape, allowing allocation to be elided or put on the stack.
**Usage:** "escape analysis removed the temporary box allocation."
**Related:** allocation elimination, scalar replacement, JIT

### scalar replacement (JIT)
**Meaning:** Splitting an object into its fields so the allocation disappears and fields become registers.
**Usage:** "scalar replacement turned the point object into two locals."
**Related:** escape analysis, allocation, optimization

### loop-invariant code motion (JIT)
**Meaning:** Hoisting work out of loops inside JIT-compiled code, often combined with bounds-check elimination.
**Usage:** "the JIT's loop-invariant code motion hoisted the length load."
**Related:** loop, optimization, JIT

### bounds-check elimination
**Meaning:** Removing array bounds checks proven redundant by the JIT's range analysis.
**Usage:** "bounds-check elimination removed the per-iteration check."
**Related:** range analysis, optimization, JIT

### range analysis (JIT)
**Meaning:** Computing possible value ranges to eliminate checks or choose narrow representations.
**Usage:** "the range analysis proved the index always fits in the array."
**Related:** bounds-check elimination, optimization, static analysis

### on-stack replacement (OSR)
**Meaning:** Replacing a running method's frame with optimized code while it is still executing, usually at a loop backedge.
**Usage:** "OSR moved the long-running loop into the optimized tier mid-execution."
**Related:** tier-up, loop, JIT

### loop OSR entry
**Meaning:** The specific backedge where execution can enter an optimized loop version while the function is already running.
**Usage:** "the loop OSR entry lets the interpreter jump into compiled code."
**Related:** OSR, loop, tier-up

### code cache (JIT)
**Meaning:** The runtime-managed memory region holding JIT-compiled machine code.
**Usage:** "the code cache filled up and the JIT flushed cold methods."
**Related:** JIT, method, code flush

### code flush (JIT)
**Meaning:** Discarding compiled code from the cache to reclaim memory, forcing recompilation later if needed.
**Usage:** "code flushing evicted the cold methods to free space."
**Related:** code cache, JIT, recompilation

### recompilation (JIT)
**Meaning:** Compiling a method again, typically at a higher tier or with updated profile data.
**Usage:** "recompilation used the loop profile that arrived after the first pass."
**Related:** tier-up, code cache, deoptimization

### method (in a VM)
**Meaning:** The unit of compiled code in a JIT or VM, corresponding to a function or a compiled block.
**Usage:** "the VM compiled the method once its counter crossed the threshold."
**Related:** method handle, code cache, JIT

### invocation counter
**Meaning:** A per-method count that determines when a method becomes hot enough to JIT compile.
**Usage:** "the invocation counter triggered compilation after a few thousand calls."
**Related:** tier-up, JIT, threshold

### backedge counter
**Meaning:** A counter incremented per loop iteration that triggers on-stack replacement for long-running loops.
**Usage:** "the backedge counter reached its threshold and OSR fired."
**Related:** OSR, loop, invocation counter

### signature (method)
**Meaning:** The type-level identity of a method (name plus parameter types) used for dispatch and linkage.
**Usage:** "the VM resolved the method by its signature at runtime."
**Related:** method, dispatch, linking

### symbol resolution (JIT)
**Meaning:** Finding a call target by name or symbol in the runtime's method table at compile time or link time.
**Usage:** "the JIT resolved the symbol to the compiled method entry."
**Related:** method, dispatch, linkage

### tractable interpreter (partial evaluation)
**Meaning:** A technique that partially evaluates a program at compile time to specialize an interpreter.
**Usage:** "the interpreter was specialized by partial evaluation."
**Related:** specialization, interpreter, optimization

### bytecode rewriting
**Meaning:** Transforming bytecode before execution to faster specialized instructions or simpler forms.
**Usage:** "bytecode rewriting replaced the generic compare with its fast variant."
**Related:** quickening, interpreter, optimization

### constant pool (VM)
**Meaning:** The runtime table of constants, strings, and referenced members used by bytecode.
**Usage:** "the constant pool entry points at the string literal."
**Related:** bytecode, VM, symbol

### verifier (bytecode verifier)
**Meaning:** A check pass ensuring bytecode is well-typed and safe before execution.
**Usage:** "the verifier rejected the method with the stack underflow."
**Related:** bytecode, safety, VM

### garbage collector integration (JIT)
**Meaning:** Coordination between compiled code and the collector via write barriers, safepoints, and stack maps.
**Usage:** "the JIT emits write barriers because the collector needs them."
**Related:** GC, stack map, safepoint

### stack map (JIT)
**Meaning:** A table describing where live references sit in registers and stack slots at each safepoint.
**Usage:** "the stack map lets the collector find the pointers in the frame."
**Related:** GC, safepoint, deoptimization

### safepoint (JIT)
**Meaning:** A place in compiled code where the runtime may pause the thread to inspect its state.
**Usage:** "the JIT inserts a safepoint on every loop backedge."
**Related:** stack map, GC, polling

### allocation elimination
**Meaning:** Removing allocations whose results are unused or can be replaced with registers.
**Usage:** "allocation elimination deleted the string builder temporary."
**Related:** escape analysis, scalar replacement, optimization

### tail call optimization (VM)
**Meaning:** Reusing the caller's frame for a tail call in VM-compiled code, avoiding stack growth.
**Usage:** "the VM's tail call optimization keeps the recursive walk flat."
**Related:** tail call, stack, JIT

### exception handling (JIT)
**Meaning:** The compiled-code representation of try/catch/finally with exception tables and landing pads.
**Usage:** "the JIT emitted the exception table for the method's handler."
**Related:** exception, landing pad, runtime

### synchronization (JIT)
**Meaning:** Lowering language-level monitors and locks to runtime calls or atomic instructions in compiled code.
**Usage:** "the JIT inflated the lock into a runtime monitor call."
**Related:** lock, runtime, atomics

### biased locking
**Meaning:** An optimization that assigns lock ownership handling to one thread, avoiding atomic operations until contention.
**Usage:** "biased locking made the single-threaded lock nearly free."
**Related:** synchronization, lock, optimization

### profile deoptimization
**Meaning:** Deoptimizing code because its collected profile changed enough to invalidate decisions.
**Usage:** "profile deoptimization kicked in when the call site turned polymorphic."
**Related:** deoptimization, type feedback, speculation

### interpreter-only mode
**Meaning:** Running without JIT compilation for deterministic startup or testing.
**Usage:** "interpreter-only mode makes the test reproducible."
**Related:** interpreter, JIT, testing

### tiered AOT (profile ahead of time)
**Meaning:** An AOT compiler guided by a previously collected profile to emit optimized code before runtime.
**Usage:** "profile ahead-of-time compilation baked the hot-path decisions into the binary."
**Related:** AOT, PGO, profile

### runtime profiler
**Meaning:** The sampling mechanism that observes running code to find hot methods and call-site types for the JIT.
**Usage:** "the runtime profiler found the hot methods after a second."
**Related:** sampling profiling, JIT, type feedback

### deoptimization threshold
**Meaning:** A limit on deoptimizations before the runtime stops optimizing or keeps the method at a low tier.
**Usage:** "the method hit the deoptimization threshold and stayed interpreted."
**Related:** deoptimization, tier, bailout

### compiled code linking (patch point)
**Meaning:** A site where the JIT can patch in a new call target, patchable by the runtime when linkage changes.
**Usage:** "the patch point let the runtime relink the call to the optimized method."
**Related:** call site, dispatch, linkage

### recompilation unit (inlining context)
**Meaning:** The set of methods that must be recompiled together when an inlined callee changes.
**Usage:** "the inlined helper's change invalidated the recompilation unit."
**Related:** inlining, recompilation, dependency

### deopt-on-inlining
**Meaning:** The deoptimization point inserted at the boundary of an inlined call to reconstruct the inlined frame's state.
**Usage:** "deopt-on-inlining metadata let the debugger show the inlined caller."
**Related:** deoptimization, inlining, frame state

### speculative inlining
**Meaning:** Inlining a call based on observed types, guarded so a different type still works.
**Usage:** "speculative inlining applied because the call site stayed monomorphic."
**Related:** inlining, guard, type feedback

### feedback vector
**Meaning:** The per-function array holding type feedback and counters used by the JIT.
**Usage:** "the feedback vector shows the branch was never taken."
**Related:** type feedback, profile, JIT

### deopt reason
**Meaning:** The recorded cause explaining why a deoptimization occurred, useful for diagnosing JIT performance.
**Usage:** "the deopt reason pointed to the wrong type at the call site."
**Related:** deoptimization, profiling, diagnostics

### fast path (JIT)
**Meaning:** The specialized optimized path for the common case, with the slow path handling the rest.
**Usage:** "the fast path skipped the generic dictionary lookup."
**Related:** slow path, speculation, guard

### slow path (JIT)
**Meaning:** The fallback code handling uncommon cases, often a runtime call or deoptimization.
**Usage:** "the slow path calls the generic helper for exotic shapes."
**Related:** fast path, runtime call, guard

### runtime call (JIT)
**Meaning:** A call from compiled code into the VM runtime for operations the compiler cannot inline.
**Usage:** "the allocation lowered to a runtime call."
**Related:** call, runtime, lowering

### deoptimization point metadata
**Meaning:** The per-guard data needed to rebuild interpreter state during deoptimization.
**Usage:** "the deoptimization point metadata maps virtual registers to values."
**Related:** frame state, deoptimization, metadata

### JIT warmup
**Meaning:** The startup period during which code runs interpreted or at a low tier before optimization.
**Usage:** "JIT warmup dominates the benchmark's first second."
**Related:** tiered compilation, startup, benchmark

### startup latency
**Meaning:** The time from process launch to the point where the program runs at steady-state speed.
**Usage:** "tiered compilation trades startup latency for peak speed."
**Related:** warmup, AOT, tiered compilation

### peak throughput
**Meaning:** The sustained execution rate after JIT compilation has optimized the hot paths.
**Usage:** "the JIT reaches its peak throughput after profiling."
**Related:** tier, warmup, optimization

### deoptimization cost
**Meaning:** The runtime overhead incurred when optimized code falls back, including state reconstruction.
**Usage:** "frequent deoptimization cost more than the optimization saved."
**Related:** deoptimization, bailout, threshold

### inline cache hit ratio
**Meaning:** The fraction of call-site visits served by the inline cache without a miss.
**Usage:** "the inline cache hit ratio tells us if the site stays monomorphic."
**Related:** inline cache, profile, dispatch

### VM interpreter fallback
**Meaning:** Executing a method in the interpreter after compilation is disabled or invalidated.
**Usage:** "the VM interpreter fallback kept the error path working."
**Related:** interpreter, deoptimization, fallback

### debug mode (interpreter)
**Meaning:** A runtime mode with reduced optimization to improve debugging and determinism.
**Usage:** "debug mode disabled the JIT so breakpoints behave."
**Related:** debugger, JIT, determinism

### interpreter profiling
**Meaning:** Collecting type and branch data while interpreting to guide later compilation.
**Usage:** "interpreter profiling provides the initial type feedback."
**Related:** interpreter, type feedback, profile