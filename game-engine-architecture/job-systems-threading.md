### job (task)
**Meaning:** A discrete unit of work submitted to the scheduler with no dependencies, executed by any worker when one becomes free.
**Usage:** "Submit the texture-decode job and let a worker pick it up."
**Related:** task graph, job scheduler, worker thread, job granularity

### task graph
**Meaning:** A directed acyclic graph of tasks with dependency edges, letting the scheduler run independent work in parallel and honor ordering.
**Usage:** "The task graph encodes that collision runs after broadphase and before solve."
**Related:** job, dependency edge, job scheduler, critical path

### dependency edge
**Meaning:** An edge in a task graph meaning one task must finish before another starts, expressing data or ordering constraints.
**Usage:** "The dependency edge from skinning to sorting keeps the sort deterministic."
**Related:** task graph, read-write sets, critical path, barrier synchronization

### job scheduler
**Meaning:** The component that decides which task runs on which worker when, based on dependencies, priorities and locality.
**Usage:** "The job scheduler keeps all eight cores busy during level load."
**Related:** task graph, worker thread, work stealing, scheduling latency

### work stealing
**Meaning:** A load-balancing strategy where idle workers take tasks from busy workers' queues, keeping utilization high without coordination.
**Usage:** "Work stealing evens out the tail when some particles cost more than others."
**Related:** worker thread, job scheduler, load balancing, work-stealing deque

### worker thread (worker pool)
**Meaning:** Background threads owned by the job system that execute submitted tasks; the pool size typically matches core count.
**Usage:** "The worker pool spins up six threads at engine startup."
**Related:** job scheduler, work stealing, main thread, thread pool

### thread pool
**Meaning:** A reusable set of threads with a shared task queue, the general concurrency primitive behind job systems.
**Usage:** "Don't spawn threads per asset: use the thread pool."
**Related:** worker thread, job scheduler, lock-free queue, backpressure

### fiber job (stackful coroutine)
**Meaning:** A job implemented as a stackful fiber that can suspend mid-function and resume later, allowing blocking-style async code inside tasks.
**Usage:** "A fiber job lets the loader await disk reads without callbacks."
**Related:** coroutine, job, continuation, async IO

### coroutine
**Meaning:** A function that can suspend and resume, used for jobs, async loading and scripting without callback pyramids.
**Usage:** "Write the streaming logic as a coroutine so it reads top to bottom."
**Related:** fiber job, continuation, async IO, scripting-plugins

### continuation
**Meaning:** The remaining computation after an await point, stored and resumed when the awaited work completes.
**Usage:** "The continuation resumes on the main thread once the readback finishes."
**Related:** coroutine, fiber job, task graph, deferred commands

### job granularity
**Meaning:** The size of work per task; too fine and scheduling overhead dominates, too coarse and workers idle on stragglers.
**Usage:** "Batch chunks of 256 entities per job to fix our granularity problem."
**Related:** task graph, work stealing, parallel-for, scheduling latency

### parallel-for
**Meaning:** A construct that distributes loop iterations across workers, the most common parallel pattern in engines.
**Usage:** "Wrap the transform update in parallel-for over the component array."
**Related:** job scheduler, chunked storage, parallel reduction, job granularity

### parallel reduction
**Meaning:** Combining many partial results (sums, minima, counts) hierarchically in parallel, often via tree or atomic accumulation.
**Usage:** "Parallel reduction computes the total particle count without a lock."
**Related:** parallel-for, atomic operations, task graph, load balancing

### critical path
**Meaning:** The longest dependency chain through a task graph; its duration sets the lower bound for parallel execution time.
**Usage:** "Shorten the critical path by splitting the serial bake into two tasks."
**Related:** task graph, dependency edge, load balancing, job profiling

### CPU affinity (affinity mask)
**Meaning:** Binding threads to specific cores so the OS scheduler doesn't migrate them, reducing cache misses and improving predictability.
**Usage:** "Pin render and audio threads with CPU affinity to avoid migration stalls."
**Related:** worker thread, main thread, NUMA, thread priority

### lock-free queue
**Meaning:** A queue implemented with atomics so producers and consumers never block each other, used between main thread and workers.
**Usage:** "Producers push job descriptors onto the lock-free queue without a mutex."
**Related:** atomic operations, work-stealing deque, memory ordering, backpressure

### ABA problem
**Meaning:** A lock-free hazard where a value changes A->B->A between a check and an update, fooling compare-and-swap logic.
**Usage:** "Tag the stack nodes to avoid the ABA problem in the free list."
**Related:** lock-free queue, atomic operations, generational index, free list

### spinlock
**Meaning:** A lock where waiters burn CPU cycles in a loop instead of sleeping, useful for very short critical sections.
**Usage:** "Use a spinlock for the frame counter, not for asset loading."
**Related:** mutex, lock-free queue, contention, worker thread

### mutex (critical section)
**Meaning:** An OS-level lock granting exclusive access to shared data, sleeping waiters to save CPU.
**Usage:** "Guard the logger with a mutex; contention here is negligible."
**Related:** spinlock, lock-free queue, thread safety contract, contention

### memory ordering (acquire-release)
**Meaning:** Atomics semantics controlling visibility of writes across threads, required for correct lock-free code on weakly-ordered CPUs.
**Usage:** "Use acquire-release on the job counter so workers see the payload writes."
**Related:** atomic operations, lock-free queue, false sharing, thread safety contract

### false sharing
**Meaning:** Two threads writing nearby variables that share a cache line, causing silent ping-pong invalidations and slowdowns.
**Usage:** "Pad the per-worker counters to kill the false sharing."
**Related:** cache line, CPU affinity, atomic operations, memory padding

### cache line
**Meaning:** The hardware unit (typically 64 bytes) of memory transfer between CPU and cache; the granularity at which locality and sharing matter.
**Usage:** "One cache line holds eight transforms, so the sweep streams cleanly."
**Related:** false sharing, struct of arrays, memory padding, prefetch

### NUMA (non-uniform memory access)
**Meaning:** Multi-socket hardware where memory access cost depends on physical proximity, motivating affinity and per-node allocation.
**Usage:** "Allocate per-NUMA-node scratch on the workstation to avoid remote-memory stalls."
**Related:** CPU affinity, memory allocator, worker thread, bandwidth

### data parallelism
**Meaning:** Splitting one dataset across workers so each does the same operation on its slice, the dominant engine parallelism.
**Usage:** "Data parallelism over the particle array scales linearly to six cores."
**Related:** task parallelism, parallel-for, chunked storage, load balancing

### task parallelism
**Meaning:** Running different operations (physics, audio, streaming) concurrently as separate tasks rather than splitting one dataset.
**Usage:** "Task parallelism overlaps the bake with the texture upload."
**Related:** task graph, data parallelism, job scheduler, pipeline parallelism

### pipeline parallelism
**Meaning:** Overlapping stages of a multi-stage pipeline so stage N+1 processes item i while stage N processes item i+1.
**Usage:** "Pipeline parallelism keeps cook, compress and pak stages running together."
**Related:** task parallelism, asset pipeline, job scheduler, throughput

### load balancing
**Meaning:** Distributing work evenly across workers so no thread idles while others finish late.
**Usage:** "Work stealing is our load balancing answer for uneven particle costs."
**Related:** work stealing, critical path, job granularity, job scheduler

### barrier synchronization
**Meaning:** A point where all workers wait until every task in a group completes, separating graph phases.
**Usage:** "The barrier after culling guarantees all frustum tests finish before sorting."
**Related:** task graph, dependency edge, worker thread, phase

### thread priority
**Meaning:** OS scheduling weights favoring certain threads (render, audio) over others to meet latency-sensitive deadlines.
**Usage:** "Raise the audio thread's priority so dropouts disappear under load."
**Related:** CPU affinity, main thread, render thread, priority inversion

### thread-local storage (TLS)
**Meaning:** Per-thread storage with no locking needed, used for scratch buffers, caches and counters private to each worker.
**Usage:** "Give each worker a TLS scratch arena for its decompression output."
**Related:** worker thread, memory arena, lock-free queue, thread safety contract

### work-stealing deque
**Meaning:** A per-worker double-ended queue where the owner pushes/pops at one end and stealers take from the other, minimizing contention.
**Usage:** "Each worker's work-stealing deque keeps steals rare and fast."
**Related:** work stealing, lock-free queue, worker thread, job scheduler

### job cancellation
**Meaning:** Aborting or skipping in-flight tasks safely, e.g., when a level unload invalidates their inputs.
**Usage:** "Check the cancellation token so unload doesn't wait on stale jobs."
**Related:** job, task graph, deferred destruction, worker thread

### dynamic parallelism (spawn from job)
**Meaning:** Tasks submitting further tasks at runtime, enabling recursive decomposition like tree traversal or fracture.
**Usage:** "Dynamic parallelism lets each fracture chunk spawn its own debris job."
**Related:** task graph, job, job granularity, recursion

### scheduling latency
**Meaning:** The delay between a task becoming ready and a worker starting it; matters for tiny, frequent tasks.
**Usage:** "Scheduling latency dwarfed the work, so we batched into bigger jobs."
**Related:** job granularity, job scheduler, task graph, throughput

### backpressure
**Meaning:** Slowing or rejecting producers when queues fill, preventing unbounded growth and memory blowups.
**Usage:** "Backpressure pauses the streaming producer when the decode queue saturates."
**Related:** lock-free queue, streaming memory, throughput, job scheduler

### thread watchdog (hang detection)
**Meaning:** Monitoring threads for missed heartbeats or stuck loops, dumping stacks when a worker or the main thread hangs.
**Usage:** "The thread watchdog caught the deadlock after the shader compile stalled."
**Related:** crash handler, profiling, job scheduler, graceful shutdown

### job profiling (timing markers)
**Meaning:** Instrumenting task start/end and dependencies to visualize scheduler behavior and find stragglers.
**Usage:** "Job profiling shows one task hogging a worker for 12 ms."
**Related:** profiling, critical path, load balancing, task graph

### priority inversion
**Meaning:** A scheduling pathology where a low-priority holder blocks a high-priority waiter, fixed by inheritance or lock-free design.
**Usage:** "We hit priority inversion until the audio lock got priority inheritance."
**Related:** thread priority, mutex, render thread, main thread

### main thread
**Meaning:** The thread running the frame loop and owning primary engine state; it submits work to workers and waits at frame barriers.
**Usage:** "The main thread applies deferred commands before dispatching jobs."
**Related:** frame loop, render thread, worker thread, deferred commands

### render thread
**Meaning:** The thread that owns render command generation and submission to the GPU, potentially running a frame behind the game thread.
**Usage:** "The render thread records command lists while the main thread simulates ahead."
**Related:** main thread, multithreaded command recording, frame loop, job system

### task priorities
**Meaning:** Weights influencing which ready tasks workers execute first, favoring latency-sensitive or deadline-bound work.
**Usage:** "Give the audio mix task a higher priority so it never misses the callback."
**Related:** job scheduler, job, scheduling latency, thread priority

### data-driven dependencies
**Meaning:** Deriving task dependencies automatically from declared component reads and writes instead of manual graph wiring.
**Usage:** "Data-driven dependencies infer the ordering from the systems' read-write sets."
**Related:** read-write sets, task graph, system scheduler, barrier synchronization

### job memory (per-job scratch)
**Meaning:** Memory allocated for a task's intermediate results, sized per job and released when the task completes.
**Usage:** "Each cull job draws its candidate list from job memory."
**Related:** scratch memory, thread-local storage, arena allocator, work submission

### deterministic parallelism
**Meaning:** Producing identical results despite nondeterministic task completion order, via fixed reduction orders or deterministic partitioning.
**Usage:** "Deterministic parallelism sorts particles by index before reducing so replays match."
**Related:** determinism, parallel reduction, task graph, fixed timestep

### task reuse (task pooling)
**Meaning:** Recycling task objects instead of allocating one per submission, avoiding allocator churn in hot job systems.
**Usage:** "Task pooling reuses descriptors from a free list between frames."
**Related:** free list, work submission, object pooling, scheduling latency

### worker wait strategy (spin vs sleep)
**Meaning:** How idle workers wait for work: spinning briefly for low latency, then sleeping to save power and avoid contention.
**Usage:** "Tune the worker wait strategy: spin for 50 microseconds, then yield."
**Related:** worker thread, spinlock, worker wake-up, scheduling latency

### worker wake-up (event signaling)
**Meaning:** Signaling sleeping workers that work arrived, via events, futexes or condition variables, with minimal wakeup latency.
**Usage:** "Worker wake-up uses one signal per submission batch to avoid thundering herds."
**Related:** worker wait strategy, lock-free queue, job scheduler, thread priority

### thread lifetime
**Meaning:** The startup, steady-state and join phases of worker threads, including graceful drain at shutdown.
**Usage:** "Thread lifetime ends with a drain: workers finish queued jobs before join."
**Related:** worker thread, graceful shutdown, job cancellation, main thread

### work submission (enqueue API)
**Meaning:** The API through which engine code hands work to the job system (submit, parallel-for, depend-on) with low overhead.
**Usage:** "The work submission API takes a lambda and returns a future for the result."
**Related:** job, job scheduler, task graph, work-stealing deque

### frame barrier (job sync point)
**Meaning:** A synchronization point at end of frame ensuring all submitted jobs complete before presentation or shutdown proceeds.
**Usage:** "The frame barrier waits for all workers before the swapchain presents."
**Related:** barrier synchronization, job scheduler, swapchain management, graceful shutdown