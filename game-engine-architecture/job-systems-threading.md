### job (task)
**Meaning:** A discrete unit of work submitted to the scheduler with no dependencies, executed by any worker when one becomes free.
**Usage:** "Submit the texture-decode job and let a worker pick it up."
**Related:** task graph, job scheduler, worker thread, job granularity
**Plain:** A job is a small, separate piece of work handed to a scheduler, with nothing it must wait for. Whichever helper thread (an independent line of work) is free next runs it.
**Simple:** A pile of letters to stamp: any helper with free hands grabs the next one.

### task graph
**Meaning:** A directed acyclic graph of tasks with dependency edges, letting the scheduler run independent work in parallel and honor ordering.
**Usage:** "The task graph encodes that collision runs after broadphase and before solve."
**Related:** job, dependency edge, job scheduler, critical path
**Plain:** A task graph links tasks with arrows showing which must wait for which, with no loops. The scheduler runs unlinked tasks at the same time while keeping required order.
**Simple:** Making breakfast: toast and coffee start together, but butter waits for the toast.

### dependency edge
**Meaning:** An edge in a task graph meaning one task must finish before another starts, expressing data or ordering constraints.
**Usage:** "The dependency edge from skinning to sorting keeps the sort deterministic."
**Related:** task graph, read-write sets, critical path, barrier synchronization
**Plain:** A dependency edge is a link in a task graph meaning one task must finish before another starts, because it needs its data or must follow its order.
**Simple:** You can't frost a cake until it's baked. That 'wait for' link connects the two steps.

### job scheduler
**Meaning:** The component that decides which task runs on which worker when, based on dependencies, priorities and locality.
**Usage:** "The job scheduler keeps all eight cores busy during level load."
**Related:** task graph, worker thread, work stealing, scheduling latency
**Plain:** A job scheduler decides which task runs on which helper thread and when. It considers what each task waits for, its priority, and where its data already sits.
**Simple:** A restaurant host seats each party at a free table, putting VIPs first and families near the play area.

### work stealing
**Meaning:** A load-balancing strategy where idle workers take tasks from busy workers' queues, keeping utilization high without coordination.
**Usage:** "Work stealing evens out the tail when some particles cost more than others."
**Related:** worker thread, job scheduler, load balancing, work-stealing deque
**Plain:** When a helper thread runs out of tasks, it takes tasks from a busy helper's queue. Work spreads out without needing a central coordinator.
**Simple:** At the checkout, an idle cashier waves over shoppers from the longest line.

### worker thread (worker pool)
**Meaning:** Background threads owned by the job system that execute submitted tasks; the pool size typically matches core count.
**Usage:** "The worker pool spins up six threads at engine startup."
**Related:** job scheduler, work stealing, main thread, thread pool
**Plain:** Worker threads are background lines of work owned by the job system that run submitted tasks. Their number usually matches the processor's core count.
**Simple:** A kitchen has four cooks for four stoves; each takes the next order slip from the rail.

### thread pool
**Meaning:** A reusable set of threads with a shared task queue, the general concurrency primitive behind job systems.
**Usage:** "Don't spawn threads per asset: use the thread pool."
**Related:** worker thread, job scheduler, lock-free queue, backpressure
**Plain:** A thread pool is a reusable group of threads (independent lines of work) sharing one task queue; threads stay ready instead of being created for each task. Job systems are built on it.
**Simple:** A taxi stand keeps a fleet waiting; riders take the next taxi instead of buying a car each trip.

### fiber job (stackful coroutine)
**Meaning:** A job implemented as a stackful fiber that can suspend mid-function and resume later, allowing blocking-style async code inside tasks.
**Usage:** "A fiber job lets the loader await disk reads without callbacks."
**Related:** coroutine, job, continuation, async IO
**Plain:** A fiber job can pause in the middle of its work, keeping its exact place, and continue later. Code inside a task can wait simply, without freezing a whole thread.
**Simple:** A reader slips in a bookmark mid-sentence, lends the chair to someone else, then returns to the exact spot.

### coroutine
**Meaning:** A function that can suspend and resume, used for jobs, async loading and scripting without callback pyramids.
**Usage:** "Write the streaming logic as a coroutine so it reads top to bottom."
**Related:** fiber job, continuation, async IO, scripting-plugins
**Plain:** A coroutine is a function that can pause and resume later from the same spot. It's used for jobs, loading in the background and scripts, without deeply nested follow-up functions.
**Simple:** A cook starts the soup, pauses to let it simmer, then picks up stirring exactly where they left off.

### continuation
**Meaning:** The remaining computation after an await point, stored and resumed when the awaited work completes.
**Usage:** "The continuation resumes on the main thread once the readback finishes."
**Related:** coroutine, fiber job, task graph, deferred commands
**Plain:** A continuation is the rest of the work after a point where code waits for something. It is saved and run once the awaited work finishes.
**Simple:** You order a pizza and write 'set the table' on a note. When the pizza arrives, you do that next.

### job granularity
**Meaning:** The size of work per task; too fine and scheduling overhead dominates, too coarse and workers idle on stragglers.
**Usage:** "Batch chunks of 256 entities per job to fix our granularity problem."
**Related:** task graph, work stealing, parallel-for, scheduling latency
**Plain:** Job granularity is how much work goes in each task. Tasks too small waste time on scheduling; tasks too large leave helpers idle while one slow task finishes.
**Simple:** Moving house: carrying one spoon per trip wastes time, but one giant box means everyone waits for the one person carrying it.

### parallel-for
**Meaning:** A construct that distributes loop iterations across workers, the most common parallel pattern in engines.
**Usage:** "Wrap the transform update in parallel-for over the component array."
**Related:** job scheduler, chunked storage, parallel reduction, job granularity
**Plain:** A parallel-for splits the rounds of a loop across helper threads, so many rounds run at the same time. It is the most common parallel pattern in game engines.
**Simple:** Thirty envelopes to stuff, split among three friends, so each fills ten at the same time.

### parallel reduction
**Meaning:** Combining many partial results (sums, minima, counts) hierarchically in parallel, often via tree or atomic accumulation.
**Usage:** "Parallel reduction computes the total particle count without a lock."
**Related:** parallel-for, atomic operations, task graph, load balancing
**Plain:** Many partial results, like sums, smallest values or counts, are combined in parallel, often pairing them up in stages until one result remains.
**Simple:** Each table counts its votes, then pairs of tables add their totals, until one final count is left.

### critical path
**Meaning:** The longest dependency chain through a task graph; its duration sets the lower bound for parallel execution time.
**Usage:** "Shorten the critical path by splitting the serial bake into two tasks."
**Related:** task graph, dependency edge, load balancing, job profiling
**Plain:** A program's jobs often wait on each other. The critical path is the longest chain of jobs that must run one after another, so even unlimited helpers cannot finish sooner than that chain takes.
**Simple:** Making dinner: rice takes longest and the sauce waits for it. Extra cooks chopping vegetables won't get dinner ready before the rice is done.

### CPU affinity (affinity mask)
**Meaning:** Binding threads to specific cores so the OS scheduler doesn't migrate them, reducing cache misses and improving predictability.
**Usage:** "Pin render and audio threads with CPU affinity to avoid migration stalls."
**Related:** worker thread, main thread, NUMA, thread priority
**Plain:** A program tells the computer to keep certain threads (separate lines of work) on chosen processor cores. Staying put means they keep their recently used data nearby and run more predictably.
**Simple:** A chef always works at the same station, so their knives and spices are right where they left them instead of being carried around.

### lock-free queue
**Meaning:** A queue implemented with atomics so producers and consumers never block each other, used between main thread and workers.
**Usage:** "Producers push job descriptors onto the lock-free queue without a mutex."
**Related:** atomic operations, work-stealing deque, memory ordering, backpressure
**Plain:** A waiting line of work that several threads (separate lines of work) can add to and take from at once. Special one-step updates let them do it without ever making each other wait.
**Simple:** Cooks drop order tickets into a rack while servers grab them from the other side, and nobody ever waits for someone else's hand to move.

### ABA problem
**Meaning:** A lock-free hazard where a value changes A->B->A between a check and an update, fooling compare-and-swap logic.
**Usage:** "Tag the stack nodes to avoid the ABA problem in the free list."
**Related:** lock-free queue, atomic operations, generational index, free list
**Plain:** A trap in code that avoids locks. A thread checks a value, another thread changes it and then changes it back, and the first thread wrongly assumes nothing happened before updating it.
**Simple:** You leave your coffee mug on the desk. Someone drinks it and refills it. You return, see a full mug, and think nobody touched it.

### spinlock
**Meaning:** A lock where waiters burn CPU cycles in a loop instead of sleeping, useful for very short critical sections.
**Usage:** "Use a spinlock for the frame counter, not for asset loading."
**Related:** mutex, lock-free queue, contention, worker thread
**Plain:** A lock where a waiting thread keeps checking in a tight loop instead of going to sleep. This wastes processor work, so it only suits locks held for a very short moment.
**Simple:** Waiting outside a bathroom by rattling the handle over and over, instead of sitting down until someone calls you.

### mutex (critical section)
**Meaning:** An OS-level lock granting exclusive access to shared data, sleeping waiters to save CPU.
**Usage:** "Guard the logger with a mutex; contention here is negligible."
**Related:** spinlock, lock-free queue, thread safety contract, contention
**Plain:** A lock, provided by the operating system, that lets only one thread at a time use shared data. Threads waiting for it are put to sleep, so they don't waste processor work.
**Simple:** One talking stick in a meeting: only its holder may speak, and everyone else sits quietly until it's handed over.

### memory ordering (acquire-release)
**Meaning:** Atomics semantics controlling visibility of writes across threads, required for correct lock-free code on weakly-ordered CPUs.
**Usage:** "Use acquire-release on the job counter so workers see the payload writes."
**Related:** atomic operations, lock-free queue, false sharing, thread safety contract
**Plain:** Rules for when one thread's memory changes become visible to other threads: a release publishes earlier writes, and a matching acquire is guaranteed to see them. Some processors need this for code that avoids locks.
**Simple:** You put the gift in the box first, then raise the flag saying 'ready'. Whoever sees the flag is sure to find the gift inside.

### false sharing
**Meaning:** Two threads writing nearby variables that share a cache line, causing silent ping-pong invalidations and slowdowns.
**Usage:** "Pad the per-worker counters to kill the false sharing."
**Related:** cache line, CPU affinity, atomic operations, memory padding
**Plain:** Two threads write to different variables that happen to sit in the same small chunk of memory the processor copies as one piece. Each write forces the other's copy to refresh, slowing both down.
**Simple:** Two people writing on separate lines of one shared notepad keep snatching it back and forth, though they never touch each other's lines.

### cache line
**Meaning:** The hardware unit (typically 64 bytes) of memory transfer between CPU and cache; the granularity at which locality and sharing matter.
**Usage:** "One cache line holds eight transforms, so the sweep streams cleanly."
**Related:** false sharing, struct of arrays, memory padding, prefetch
**Plain:** The fixed-size piece of memory a processor copies into its fast nearby storage at once, often 64 bytes. Data close together arrives together, so layout within these pieces affects speed.
**Simple:** Eggs come in cartons, not one at a time. Grab one carton and you get the neighbouring eggs too.

### NUMA (non-uniform memory access)
**Meaning:** Multi-socket hardware where memory access cost depends on physical proximity, motivating affinity and per-node allocation.
**Usage:** "Allocate per-NUMA-node scratch on the workstation to avoid remote-memory stalls."
**Related:** CPU affinity, memory allocator, worker thread, bandwidth
**Plain:** Computers with several processor chips where each chip reaches its own nearby memory faster than memory attached to another chip. Programs keep work and its data on the same chip.
**Simple:** In a big kitchen, grabbing flour from your own shelf is quick; walking to the pantry across the room takes much longer.

### data parallelism
**Meaning:** Splitting one dataset across workers so each does the same operation on its slice, the dominant engine parallelism.
**Usage:** "Data parallelism over the particle array scales linearly to six cores."
**Related:** task parallelism, parallel-for, chunked storage, load balancing
**Plain:** Splitting one big pile of data among several workers so each runs the same steps on its own share. This is the most common way game engines use many processor cores.
**Simple:** Four friends each fold a quarter of a laundry pile, all using the same folding steps.

### task parallelism
**Meaning:** Running different operations (physics, audio, streaming) concurrently as separate tasks rather than splitting one dataset.
**Usage:** "Task parallelism overlaps the bake with the texture upload."
**Related:** task graph, data parallelism, job scheduler, pipeline parallelism
**Plain:** Running different kinds of work at the same time as separate jobs, such as physics, sound and loading, instead of splitting one pile of data among workers.
**Simple:** While one friend cooks, another sets the table and a third picks music, all different chores at once.

### pipeline parallelism
**Meaning:** Overlapping stages of a multi-stage pipeline so stage N+1 processes item i while stage N processes item i+1.
**Usage:** "Pipeline parallelism keeps cook, compress and pak stages running together."
**Related:** task parallelism, asset pipeline, job scheduler, throughput
**Plain:** Work passes through several stages in order. While a later stage handles one item, an earlier stage already starts on the next item, so all stages stay busy together.
**Simple:** A car wash line: while one car is being dried, the next is being soaped, and another is getting rinsed.

### load balancing
**Meaning:** Distributing work evenly across workers so no thread idles while others finish late.
**Usage:** "Work stealing is our load balancing answer for uneven particle costs."
**Related:** work stealing, critical path, job granularity, job scheduler
**Plain:** Spreading work evenly across workers so no one sits idle while others are still busy, and the whole job finishes sooner.
**Simple:** When one cashier's line gets long, shoppers move to the empty register so every cashier keeps working.

### barrier synchronization
**Meaning:** A point where all workers wait until every task in a group completes, separating graph phases.
**Usage:** "The barrier after culling guarantees all frustum tests finish before sorting."
**Related:** task graph, dependency edge, worker thread, phase
**Plain:** A meeting point where every worker in a group stops and waits until all of that group's tasks are done. Only then does the next phase of work begin.
**Simple:** A hiking group waits at the bridge until everyone arrives, then they all cross together.

### thread priority
**Meaning:** OS scheduling weights favoring certain threads (render, audio) over others to meet latency-sensitive deadlines.
**Usage:** "Raise the audio thread's priority so dropouts disappear under load."
**Related:** CPU affinity, main thread, render thread, priority inversion
**Plain:** Settings that tell the operating system which threads should get the processor first. Time-sensitive threads, such as graphics or sound, are favoured so they meet their deadlines.
**Simple:** An ambulance gets the green lights and drives ahead while ordinary cars wait at the crossing.

### thread-local storage (TLS)
**Meaning:** Per-thread storage with no locking needed, used for scratch buffers, caches and counters private to each worker.
**Usage:** "Give each worker a TLS scratch arena for its decompression output."
**Related:** worker thread, memory arena, lock-free queue, thread safety contract
**Plain:** Storage that each thread (separate line of work) gets its own private copy of. Since no other thread touches it, no locking is needed for things like scratch space or counters.
**Simple:** Each student gets their own scratch paper during a test, so nobody has to share or wait.

### work-stealing deque
**Meaning:** A per-worker double-ended queue where the owner pushes/pops at one end and stealers take from the other, minimizing contention.
**Usage:** "Each worker's work-stealing deque keeps steals rare and fast."
**Related:** work stealing, lock-free queue, worker thread, job scheduler
**Plain:** Each worker keeps its own to-do list open at both ends. The owner adds and takes jobs at one end, while idle workers take extra jobs from the other end, so they rarely collide.
**Simple:** You stack and grab plates from the top of your pile, while a helper with nothing to do quietly slides one off the bottom.

### job cancellation
**Meaning:** Aborting or skipping in-flight tasks safely, e.g., when a level unload invalidates their inputs.
**Usage:** "Check the cancellation token so unload doesn't wait on stale jobs."
**Related:** job, task graph, deferred destruction, worker thread
**Plain:** Safely stopping or skipping jobs already in progress when their results are no longer needed, for example because the level they were working on is being unloaded.
**Simple:** You start wrapping a gift, then hear the party is cancelled, so you stop and put the paper away instead of finishing.

### dynamic parallelism (spawn from job)
**Meaning:** Tasks submitting further tasks at runtime, enabling recursive decomposition like tree traversal or fracture.
**Usage:** "Dynamic parallelism lets each fracture chunk spawn its own debris job."
**Related:** task graph, job, job granularity, recursion
**Plain:** Running jobs can create new jobs while the program runs. This lets a problem split itself into smaller pieces, like breaking an object into chunks that each break further.
**Simple:** A teacher asks two students to grade papers; each student hands half their stack to another friend, and so on.

### scheduling latency
**Meaning:** The delay between a task becoming ready and a worker starting it; matters for tiny, frequent tasks.
**Usage:** "Scheduling latency dwarfed the work, so we batched into bigger jobs."
**Related:** job granularity, job scheduler, task graph, throughput
**Plain:** The delay between a job being ready to run and a worker actually starting it. It matters most when jobs are tiny and frequent, since the wait can outlast the work.
**Simple:** Waiting five minutes for a cashier just to buy a single gum: the wait takes longer than the purchase.

### backpressure
**Meaning:** Slowing or rejecting producers when queues fill, preventing unbounded growth and memory blowups.
**Usage:** "Backpressure pauses the streaming producer when the decode queue saturates."
**Related:** lock-free queue, streaming memory, throughput, job scheduler
**Plain:** When a waiting line of work fills up, whatever keeps adding work is slowed down or turned away. This stops the line from growing forever and using up all the memory.
**Simple:** A busy restaurant stops seating new guests when the kitchen falls behind, instead of letting orders pile up endlessly.

### thread watchdog (hang detection)
**Meaning:** Monitoring threads for missed heartbeats or stuck loops, dumping stacks when a worker or the main thread hangs.
**Usage:** "The thread watchdog caught the deadlock after the shader compile stalled."
**Related:** crash handler, profiling, job scheduler, graceful shutdown
**Plain:** A monitor that watches threads for missed regular check-ins or endless loops. When one seems stuck, it records what each thread was doing so the problem can be found.
**Simple:** A lifeguard expects every swimmer to wave each lap; when one stops waving, the lifeguard notes exactly where they were.

### job profiling (timing markers)
**Meaning:** Instrumenting task start/end and dependencies to visualize scheduler behavior and find stragglers.
**Usage:** "Job profiling shows one task hogging a worker for 12 ms."
**Related:** profiling, critical path, load balancing, task graph
**Plain:** Adding markers to record when each job starts and ends and what it waits for. Drawn on a timeline, they show how work was scheduled and reveal slow jobs holding things up.
**Simple:** A coach times every runner in a relay and plots the splits, spotting the one runner who's much slower than the rest.

### priority inversion
**Meaning:** A scheduling pathology where a low-priority holder blocks a high-priority waiter, fixed by inheritance or lock-free design.
**Usage:** "We hit priority inversion until the audio lock got priority inheritance."
**Related:** thread priority, mutex, render thread, main thread
**Plain:** A low-priority thread holds a lock that a high-priority thread needs, so the important thread is stuck waiting. Fixes include temporarily raising the holder's priority or avoiding locks.
**Simple:** A doctor needs the only stethoscope, but an intern borrowed it and keeps getting interrupted, so the doctor waits.

### main thread
**Meaning:** The thread running the frame loop and owning primary engine state; it submits work to workers and waits at frame barriers.
**Usage:** "The main thread applies deferred commands before dispatching jobs."
**Related:** frame loop, render thread, worker thread, deferred commands
**Plain:** The thread that runs the game's frame-by-frame loop and owns the core game state. It hands work to helper threads and waits for them at fixed points each frame.
**Simple:** A head chef plans each dish, hands tasks to assistants, and waits for them all before sending the plate out.

### render thread
**Meaning:** The thread that owns render command generation and submission to the GPU, potentially running a frame behind the game thread.
**Usage:** "The render thread records command lists while the main thread simulates ahead."
**Related:** main thread, multithreaded command recording, frame loop, job system
**Plain:** The thread that prepares drawing instructions and sends them to the graphics chip. It may work one frame behind the main game thread, drawing the previous frame while the game moves ahead.
**Simple:** A comic artist inks yesterday's page while the writer is already scripting today's page.

### task priorities
**Meaning:** Weights influencing which ready tasks workers execute first, favoring latency-sensitive or deadline-bound work.
**Usage:** "Give the audio mix task a higher priority so it never misses the callback."
**Related:** job scheduler, job, scheduling latency, thread priority
**Plain:** Weights that decide which ready jobs workers pick first. Jobs with tight deadlines, like sound, are favoured over jobs that can wait.
**Simple:** At the post office, express parcels go out first and regular letters wait for the next round.

### data-driven dependencies
**Meaning:** Deriving task dependencies automatically from declared component reads and writes instead of manual graph wiring.
**Usage:** "Data-driven dependencies infer the ordering from the systems' read-write sets."
**Related:** read-write sets, task graph, system scheduler, barrier synchronization
**Plain:** The engine works out which jobs must wait for which by checking what data each job says it reads and writes, instead of a person wiring up the order by hand.
**Simple:** Labels on recipe steps say 'needs chopped onions', so the kitchen automatically chops onions before frying them.

### job memory (per-job scratch)
**Meaning:** Memory allocated for a task's intermediate results, sized per job and released when the task completes.
**Usage:** "Each cull job draws its candidate list from job memory."
**Related:** scratch memory, thread-local storage, arena allocator, work submission
**Plain:** Memory set aside for one job's in-between results, sized for that job and given back as soon as the job finishes.
**Simple:** A student gets a fresh sheet of scratch paper for one math problem and hands it back when done.

### deterministic parallelism
**Meaning:** Producing identical results despite nondeterministic task completion order, via fixed reduction orders or deterministic partitioning.
**Usage:** "Deterministic parallelism sorts particles by index before reducing so replays match."
**Related:** determinism, parallel reduction, task graph, fixed timestep
**Plain:** Getting exactly the same results every time, even though parallel jobs finish in different orders. Results are combined in a fixed order, or work is split the same way each run.
**Simple:** Several friends count coins, but the totals are always added up in name order, so the final number never changes.

### task reuse (task pooling)
**Meaning:** Recycling task objects instead of allocating one per submission, avoiding allocator churn in hot job systems.
**Usage:** "Task pooling reuses descriptors from a free list between frames."
**Related:** free list, work submission, object pooling, scheduling latency
**Plain:** Reusing old job objects instead of creating a new one every time work is submitted. This avoids constantly asking for and returning memory in busy job systems.
**Simple:** A café washes and reuses the same order slips rather than printing new ones for every customer.

### worker wait strategy (spin vs sleep)
**Meaning:** How idle workers wait for work: spinning briefly for low latency, then sleeping to save power and avoid contention.
**Usage:** "Tune the worker wait strategy: spin for 50 microseconds, then yield."
**Related:** worker thread, spinlock, worker wake-up, scheduling latency
**Plain:** How idle workers wait for new jobs. They first keep checking for a short while to react quickly, then go to sleep to save power and stop competing for the processor.
**Simple:** Waiting for a bus, you stand watching the road for a minute, then sit on the bench and rest.

### worker wake-up (event signaling)
**Meaning:** Signaling sleeping workers that work arrived, via events, futexes or condition variables, with minimal wakeup latency.
**Usage:** "Worker wake-up uses one signal per submission batch to avoid thundering herds."
**Related:** worker wait strategy, lock-free queue, job scheduler, thread priority
**Plain:** Waking sleeping workers when new jobs arrive, using operating-system signals designed to wake them quickly.
**Simple:** A restaurant bell rings when an order is ready, so the waiter can nap in back until it dings.

### thread lifetime
**Meaning:** The startup, steady-state and join phases of worker threads, including graceful drain at shutdown.
**Usage:** "Thread lifetime ends with a drain: workers finish queued jobs before join."
**Related:** worker thread, graceful shutdown, job cancellation, main thread
**Plain:** The life of a worker thread: starting up, doing jobs during normal running, and at shutdown finishing the jobs still queued before it closes cleanly.
**Simple:** At closing time, cashiers serve everyone already in line before locking the door and going home.

### work submission (enqueue API)
**Meaning:** The API through which engine code hands work to the job system (submit, parallel-for, depend-on) with low overhead.
**Usage:** "The work submission API takes a lambda and returns a future for the result."
**Related:** job, job scheduler, task graph, work-stealing deque
**Plain:** The set of functions engine code uses to hand work to the job system, such as submitting a job, running a loop in parallel, or saying one job waits on another, with little added cost.
**Simple:** A restaurant's order window: drop a ticket in, choose rush or normal, and say which dish comes first.

### frame barrier (job sync point)
**Meaning:** A synchronization point at end of frame ensuring all submitted jobs complete before presentation or shutdown proceeds.
**Usage:** "The frame barrier waits for all workers before the swapchain presents."
**Related:** barrier synchronization, job scheduler, swapchain management, graceful shutdown
**Plain:** A checkpoint at the end of each frame where the engine waits until every job submitted that frame has finished, before the image is shown or the game shuts down.
**Simple:** The stage curtain stays closed until every actor is in place, then it opens on the scene.

### async loading thread (loading thread)
**Meaning:** A dedicated background thread that performs file reads, decompression and deserialisation of assets off the game thread, handing finished objects back for final setup so loading does not cause frame hitches.
**Usage:** "Turn on the async loading thread; deserialisation is eating 30 ms on the game thread."
**Related:** asset streaming (async loading), main thread / game thread (simulation thread), frame hitch from asset loading (loading stall / synchronous load)
**Plain:** A separate worker inside the game that loads files in the background so the game doesn't freeze while it waits.
**Simple:** A waiter brings dishes from the kitchen while you keep chatting at the table.

### job dependency counter (atomic wait counter)
**Meaning:** An atomic counter attached to a group of jobs that is decremented as each finishes; jobs or fibers waiting on the counter are released when it reaches zero, expressing dependencies in a job system without locks.
**Usage:** "Kick the animation jobs with a counter and have the skinning job wait on it hitting zero."
**Related:** job system, fiber job (stackful coroutine), job graph (work dependency graph)
**Plain:** A shared number that counts down as tasks finish; when it hits zero, the tasks waiting for them can start.
**Simple:** A teacher counts pupils back onto the bus; when the missing count reaches zero, the bus can leave.

### SPSC and MPMC queue (single-producer single-consumer queue, multi-producer multi-consumer queue)
**Meaning:** Names that say how many threads may push to and pop from a concurrent queue at once. SPSC queues can be simple, very fast ring buffers; MPMC queues allow any thread, but need costlier synchronization.
**Usage:** "Audio gets commands from one thread only, so an SPSC queue is enough."
**Related:** lock-free queue, ring buffer, work-stealing deque, memory ordering
**Plain:** These names tell how many senders and receivers may use a waiting line at the same time. The fewer there are, the simpler and faster it can be.
**Simple:** One cashier and one customer need no rules; ten of each need a proper queue.

### performance and efficiency cores (P-cores and E-cores, hybrid CPU, big.LITTLE)
**Meaning:** A processor design that mixes fast cores with slower, power-saving ones. Job systems that split work evenly can end up waiting for the slow cores, so critical threads need high priority and work should be stealable.
**Usage:** "The hitch only appears on hybrid CPUs, the render thread landed on an E-core."
**Related:** CPU affinity, thread priority, work stealing, load balancing
**Plain:** Some processors have strong cores and economical ones. If important work lands on an economical core, everything else may have to wait.
**Simple:** A relay team of sprinters and joggers: hand the last leg to a jogger and the race drags.

### ISPC (Intel Implicit SPMD Program Compiler)
**Meaning:** An open-source compiler for a C-like language that turns code written for one element into code that processes many elements at once with the CPU's vector instructions. Engines use it for animation, physics and culling.
**Usage:** "The skinning loop went to ISPC and got four times faster without hand-written intrinsics."
**Related:** data parallelism, struct of arrays, engine math library, parallel-for
**Plain:** A tool that lets programmers write instructions for one item and have the processor apply them to several items at once.
**Simple:** You write one cookie recipe, and the baker cuts eight cookies with each press.

### thread pool starvation (worker starvation)
**Meaning:** A state where all workers in a pool are blocked, often waiting for jobs that can't start because no worker is free. Blocking file or lock calls inside jobs are typical causes.
**Usage:** "Synchronous file reads in jobs led to thread pool starvation, so nothing decompressed."
**Related:** thread pool, worker thread, async IO, deadlock
**Plain:** All helpers are busy waiting, so nobody is left to do the work they are waiting for.
**Simple:** Every waiter stands at the kitchen door for food, while the cook waits for a waiter to bring orders.

### job batch size (inner loop batch count, minimum batch size)
**Meaning:** How many items of a parallel loop one job takes at a time. Too small and scheduling overhead dominates; too large and some workers sit idle at the end.
**Usage:** "Raise the batch size to 64, each item only takes 50 nanoseconds."
**Related:** parallel-for, job granularity, load balancing, work stealing
**Plain:** How many small tasks a worker picks up in one go. Too few means constant walking back, too many means uneven work.
**Simple:** Carrying dishes to the kitchen: one plate per trip is silly, thirty at once is a disaster.

### pipelined rendering (frame pipelining, one frame behind rendering)
**Meaning:** Letting the render thread draw the previous frame while the game thread already simulates the next one. It uses more cores and raises frame rate, but adds up to about a frame of input latency.
**Usage:** "Pipelined rendering gives us 20 percent more frames, but the shooter team wants it off."
**Related:** render thread, render extraction, frame queue depth, frame barrier
**Plain:** One worker prepares the next picture while another still draws the current one. More pictures get done, but each appears slightly later.
**Simple:** The cook starts on the next order while the previous plate is still being garnished.

### C# Job System safety system (job safety checks)
**Meaning:** Unity's checks that track which native containers each job reads and writes and raise an error when two jobs could conflict or a dependency is missing. They run in the editor and are left out of release builds, because they cost time.
**Usage:** "The safety system complains because both jobs write to the same position array."
**Related:** read-write sets, data-driven dependencies, deterministic parallelism, C# Job System
**Plain:** A built-in inspector that warns when two tasks could change the same data at the same time.
**Simple:** A site manager who won't sign off if the painter and the plasterer are booked for the same wall.

### long-running job (long-running task, background job)
**Meaning:** Work that spans many frames, such as pathfinding, procedural generation or compression. Put into the normal frame queue it blocks workers that frame-critical jobs need, so engines use separate threads or low-priority lanes.
**Usage:** "Move navmesh baking to a low-priority background job, it's stalling animation."
**Related:** task priorities, job granularity, async loading thread, job cancellation
**Plain:** A task that takes much longer than a single picture. It should run separately so that it doesn't hold up the urgent work.
**Simple:** A full trolley doesn't belong in the express checkout.

### multithreading (threading, multi-threading)
**Meaning:** Splitting a game's work across several CPU threads, for example physics, rendering preparation and asset loading, so it runs side by side on different cores. The difficulty is sharing data safely, since most engine objects may only be changed on the main thread.
**Usage:** "World generation freezes the game, move it onto a worker thread and hand the finished chunk back to the main thread."
**Related:** job system, main thread, race condition, dispatch to main thread (main thread queue, call deferred)
**Plain:** The game does several pieces of work at the same time, so a slow task in the background doesn't freeze the picture.
**Simple:** While one stagehand builds the next set backstage, the actors keep performing, instead of the show stopping.

### thread (CPU thread)
**Meaning:** A sequence of instructions inside the game process that the operating system schedules onto a processor core. Threads share the process's memory but each has its own stack, and engines typically keep a main thread, a render thread and workers.
**Usage:** "The profiler shows the render thread waiting on the main thread every frame."
**Related:** worker thread (worker pool), CPU core, context switch, main thread
**Plain:** One stream of work inside a running game. A game usually has several, each busy with its own tasks.
**Simple:** One pair of hands following its own to-do list in a shared workshop with shared tools.

### single-threaded game loop
**Meaning:** A loop where input, game logic, physics and rendering run one after another on a single thread each frame. It is simple to reason about and debug, but the frame takes the sum of all steps and other cores stay idle.
**Usage:** "The prototype is single-threaded, which is fine until the enemy count triples."
**Related:** frame loop (main loop), multithreading (threading, multi-threading), main thread stall (blocking the main thread), job system
**Plain:** The game does one thing after another, over and over: read controls, update the world, draw.
**Simple:** One person running a food stall takes the order, cooks and collects money in turn, so a slow dish holds up everyone.

### CPU core
**Meaning:** A physical processing unit in the CPU that executes instructions independently of the others. Engines spread frame work across cores through threads and jobs, and consoles may reserve some of them for the system.
**Usage:** "We have eight cores and the game is pinned on one while the rest sleep."
**Related:** hardware thread (logical core, hyper-threading, SMT), job system, CPU affinity (affinity mask), performance and efficiency cores (P-cores and E-cores, hybrid CPU, big.LITTLE)
**Plain:** One of the separate workers inside a processor. More of them can do more things at the same time, if the game is written to use them.
**Simple:** Stove burners: four pots can cook at once, but one pot doesn't boil faster because the other three exist.

### hardware thread (logical core, hyper-threading, SMT)
**Meaning:** One of the execution slots a core presents to the operating system, often two per core with simultaneous multithreading. Siblings share the core's execution units, so the second adds far less speed than a real core, which affects worker counts.
**Usage:** "Spawning one worker per logical core made frame times worse, try physical cores."
**Related:** CPU core, CPU affinity (affinity mask), oversubscription (too many threads), worker thread (worker pool)
**Plain:** Some processor cores can juggle two streams of work, so the computer appears to have more cores than it really does. SMT means simultaneous multithreading.
**Simple:** One cook with two cutting boards fills waiting moments on the other board, but is still only one cook.

### concurrency
**Meaning:** Several tasks being in progress over the same period, whether they truly run at once or take turns. In engines it covers loading, timers and network handling that overlap with the game loop, even on a single core with coroutines.
**Usage:** "Coroutines give us concurrency, not extra speed, they still run on the main thread."
**Related:** parallelism, coroutine, async/await, multithreading (threading, multi-threading)
**Plain:** Having several jobs going and switching between them, so none has to finish before the next can start.
**Simple:** One person doing laundry and cooking: start the washer, chop vegetables, check the washer. Both progress with one pair of hands.

### parallelism
**Meaning:** Work executing at the same instant on different cores or processors, such as animating many characters on several workers. It can shorten the frame, provided the pieces don't depend on each other or fight over the same data.
**Usage:** "The skinning scales nicely with parallelism because each character is independent."
**Related:** concurrency, data parallelism, task parallelism, Amdahl's law (serial fraction)
**Plain:** Several pieces of work truly happening at the same time, which can finish the total sooner.
**Simple:** Four people painting four walls at once finish much sooner than one person doing the walls in turn.

### race condition
**Meaning:** A bug where the outcome depends on the timing of threads or jobs, such as one reading an enemy list while another removes from it. It may appear only on some hardware or under load, which makes it hard to reproduce.
**Usage:** "It only crashes on the eight-core test machine, smells like a race condition in the spawner."
**Related:** data race, thread safety (thread-safe), lock (locking), thread sanitizer (TSan)
**Plain:** Two parts of the game work at once and the result depends on which gets there first, so errors appear seemingly at random.
**Simple:** Two people see the last chair free and both go to sit. Who ends up on the floor depends on a split second.

### data race
**Meaning:** Two threads accessing the same memory at the same time, at least one of them writing, with no synchronization between them. In C++ this is undefined behavior, even if tests seem to pass.
**Usage:** "That bool flag is a data race, make it atomic or put it behind a lock."
**Related:** race condition, atomic operation (atomics), memory barrier (memory fence), thread sanitizer (TSan)
**Plain:** One part of the program changes a value while another is using it, with nothing to keep them apart. The result can be garbage.
**Simple:** Reading a sign while someone is repainting it: you may see half the old words and half the new.

### deadlock
**Meaning:** A standstill where threads each hold something the others need and all wait forever, typically two locks taken in opposite order or a job waiting for the main thread while the main thread waits for that job.
**Usage:** "The game hangs on level load, the loader waits for the main thread and the main thread waits for the loader."
**Related:** livelock, lock (locking), sync point, thread watchdog (hang detection)
**Plain:** Two parts of the game each wait for the other to finish first, so neither ever does and the game freezes.
**Simple:** Two cars meet on a one-lane bridge, and each driver waits for the other to back up.

### livelock
**Meaning:** A situation where threads keep running and changing state in response to each other but make no progress, for example repeatedly backing off and retrying at the same moment. The CPU looks busy while the frame never completes.
**Usage:** "Both jobs release and retry in lockstep, it's a livelock, add a random backoff."
**Related:** deadlock, lock-free programming (lock-free), yield (thread yield, pause instruction), compare-and-swap (CAS)
**Plain:** Parts of the program stay busy reacting to one another but never get anything done.
**Simple:** Two people in a hallway keep stepping aside in the same direction, again and again, and neither gets past.

### thread safety (thread-safe)
**Meaning:** The property of code or data that can be used from several threads without corruption. In engines the documentation states which calls are safe off the main thread, and most scene object functions are not.
**Usage:** "Is spawning thread-safe here, or do we have to queue it for the main thread?"
**Related:** thread safety contract, dispatch to main thread (main thread queue, call deferred), race condition, lock (locking)
**Plain:** Whether something can safely be used by several streams of work at once without breaking.
**Simple:** A coat rack with separate hooks works for a crowd, while a single pair of scissors needs people to take turns.

### lock (locking)
**Meaning:** The general name for tools that make threads wait before touching shared engine data, including mutexes, spinlocks and reader-writer locks. Which kind fits depends on how long and how often it is held. Keeping the locked section short and taking multiple locks in a fixed order avoids stalls and deadlocks.
**Usage:** "Don't load files while holding the lock, every worker queues behind you."
**Related:** mutex (critical section), lock contention (contention), deadlock, spinlock
**Plain:** A way of saying "in use, please wait", so only one part of the program changes something at a time.
**Simple:** A fitting room curtain: while it's closed, others wait outside until the person comes out.

### lock contention (contention)
**Meaning:** Time lost when several threads want the same lock and have to wait for each other. Heavily contended locks can make parallel code run no faster than serial code, and profilers show it as idle or waiting workers.
**Usage:** "All the workers log through one lock, that contention is why the jobs don't scale."
**Related:** sharded lock (lock striping), lock-free programming (lock-free), job profiling (timing markers), false sharing
**Plain:** Many workers queue up for the same thing, so much of their time goes into waiting.
**Simple:** Twenty office workers sharing one printer spend the morning standing in line.

### reader-writer lock (RW lock, shared mutex)
**Meaning:** A lock that lets any number of threads read at once but gives a writer exclusive access. It suits data that is read far more than changed, such as an asset registry, though its overhead can outweigh the gain for tiny sections.
**Usage:** "Lookups happen constantly and registration rarely, use a shared mutex for the registry."
**Related:** mutex (critical section), lock contention (contention), immutable snapshot (read-only snapshot)
**Plain:** Many may look at the same time, but whoever wants to change something must be alone.
**Simple:** Visitors can all view a museum display together, but when staff rearrange it, the room is closed.

### recursive mutex (reentrant lock)
**Meaning:** A mutex that the owning thread may lock again without blocking itself, releasing only after the same number of unlocks. It helps when locked functions call each other, but often hides unclear ownership of the data.
**Usage:** "The callback calls back into the manager, so a plain mutex deadlocks and a recursive one only papers over it."
**Related:** mutex (critical section), deadlock, reentrancy guard
**Plain:** A lock that doesn't shut out the one who already holds it.
**Simple:** You turn the bathroom latch twice from inside. Nobody else gets in until you have turned it back twice.

### semaphore
**Meaning:** A synchronization counter that threads decrement to acquire and increment to release, blocking when it is zero. Engines use it to wake workers when jobs arrive or to limit how many loads or frames are in flight.
**Usage:** "Use a semaphore to cap the loader at four files at once."
**Related:** condition variable, thread event (manual-reset event, auto-reset event), worker wake-up (event signaling), backpressure
**Plain:** A counter of free slots. When none are left, the next one waits until somebody gives one back.
**Simple:** A parking garage sign showing free spaces: at zero, the barrier stays down until a car leaves.

### condition variable
**Meaning:** A tool that lets a thread sleep, releasing a mutex, until another thread signals that something changed. The woken thread must recheck the condition in a loop, because wakeups can happen spuriously or the work may already be taken.
**Usage:** "Wake the loader with a condition variable instead of polling the queue in a loop."
**Related:** mutex (critical section), semaphore, worker wait strategy (spin vs sleep), worker wake-up (event signaling)
**Plain:** A worker goes to sleep until someone rings to say there is something to do.
**Simple:** You nap until the oven timer rings, then still check whether the cake is actually done.

### thread event (manual-reset event, auto-reset event)
**Meaning:** A signal object that threads wait on until another thread sets it. An auto-reset event releases one waiter and clears itself, while a manual-reset event stays set and lets all through until reset.
**Usage:** "Use a manual-reset event for load complete, several threads are waiting on it."
**Related:** condition variable, semaphore, worker wake-up (event signaling), sync point
**Plain:** A flag one part of the program raises to tell others they may continue.
**Simple:** A turnstile lets one person through per ticket, while an opened gate lets everyone pass until it's closed again.

### atomic operation (atomics)
**Meaning:** A read, write or read-modify-write that other threads see as a single indivisible step. Engines use atomics for job counters, reference counts and flags, and memory ordering decides what other data becomes visible with them.
**Usage:** "Decrement the pending counter atomically, whoever hits zero kicks off the next job."
**Related:** compare-and-swap (CAS), memory ordering (acquire-release), job dependency counter (atomic wait counter), data race
**Plain:** A tiny change that nobody else can interrupt halfway through.
**Simple:** A hand tally clicker: each press adds exactly one, and no press can be half counted.

### compare-and-swap (CAS)
**Meaning:** An atomic instruction that writes a new value only if the current one still equals an expected value, and reports whether it did. Lock-free queues and allocators retry it in a loop, and must watch for the ABA problem.
**Usage:** "If the CAS fails, someone else moved the head, so read it again and retry."
**Related:** atomic operation (atomics), lock-free programming (lock-free), ABA problem, lock-free queue
**Plain:** "Change this only if nobody else has changed it since I looked", done in one unbreakable step. CAS stands for compare-and-swap.
**Simple:** You claim a sign-up slot only if it's still blank when your pen touches it. Otherwise you pick again.

### lock-free programming (lock-free)
**Meaning:** Coordinating threads with atomic operations so that a paused thread can never block all others and at least one always makes progress. It avoids lock stalls but is hard to get right, and is not automatically faster.
**Usage:** "Use the tested lock-free queue from the library, don't write your own."
**Related:** compare-and-swap (CAS), wait-free algorithm, memory ordering (acquire-release), lock contention (contention)
**Plain:** Letting workers share data without anyone locking it, using very careful small steps instead.
**Simple:** A roundabout instead of traffic lights: nobody holds the whole intersection, but every driver must follow the rules exactly.

### wait-free algorithm
**Meaning:** An algorithm where every thread finishes its operation in a bounded number of steps, no matter what the others do. It matters for real-time code such as audio callbacks, which cannot afford to wait or retry indefinitely.
**Usage:** "The audio callback reads parameters through a wait-free ring buffer, never a mutex."
**Related:** lock-free programming (lock-free), SPSC and MPMC queue (single-producer single-consumer queue, multi-producer multi-consumer queue), audio thread (audio mixing thread)
**Plain:** A method that guarantees nobody ever gets stuck waiting: each worker is done within a fixed amount of effort.
**Simple:** Every person at a buffet has their own serving spoon and path, so each finishes in a known time.

### memory barrier (memory fence)
**Meaning:** An instruction or atomic ordering that limits how the compiler and CPU may reorder memory accesses, so writes made before a signal are visible to the thread that sees it. It matters especially on weakly ordered processors such as ARM.
**Usage:** "It works on PC and breaks on the phone, the ready flag is missing a release barrier."
**Related:** memory ordering (acquire-release), atomic operation (atomics), lock-free programming (lock-free), data race
**Plain:** A marker telling the computer not to shuffle certain steps, so other workers see things in the intended order.
**Simple:** Put the letter in the envelope before raising the mailbox flag. The barrier stops the flag going up first.

### volatile keyword misuse (volatile)
**Meaning:** The mistake of using C or C++ volatile to share variables between threads. It stops the compiler from removing accesses but gives no atomicity and no general ordering between threads, so std::atomic or locks are needed.
**Usage:** "Replace that volatile bool with an atomic, it only looks like it works."
**Related:** atomic operation (atomics), data race, memory barrier (memory fence), thread sanitizer (TSan)
**Plain:** A code word that looks like it makes sharing between workers safe, but doesn't.
**Simple:** A sticky note saying "check this again" makes people look twice, yet stops nobody from changing it mid-read.

### context switch
**Meaning:** The operating system saving one thread's state and resuming another on the same core. It costs time directly and often more indirectly because the new thread finds cold caches, so engines try to keep busy threads at about the core count.
**Usage:** "The trace is full of context switches, we have far too many threads fighting over six cores."
**Related:** oversubscription (too many threads), thread (CPU thread), cache miss, fiber job (stackful coroutine)
**Plain:** A processor core putting one task aside to pick up another, which costs a little time each time.
**Simple:** Switching between two jigsaw puzzles on one small table means clearing one away and laying out the other.

### oversubscription (too many threads)
**Meaning:** Having more runnable threads than hardware threads, often because several libraries each create their own pool. The operating system then swaps them in and out, causing uneven frame times and stalled critical work.
**Usage:** "Physics, audio and our job system all spawn a pool per core, that's heavy oversubscription."
**Related:** context switch, thread pool, hardware thread (logical core, hyper-threading, SMT), priority inversion
**Plain:** More workers than there are places to work, so they keep taking turns and get in each other's way.
**Simple:** Twelve cooks and four stoves: most stand around, and swapping pans wastes time.

### thread join (joining a thread)
**Meaning:** Blocking until another thread has finished, which also releases its resources. Engines join threads before shutdown or before unloading data the thread uses, after first telling it to stop.
**Usage:** "Set the quit flag, wake the loader and join it before you free its buffers."
**Related:** thread lifetime, graceful shutdown, std::thread and std::jthread, deadlock
**Plain:** Waiting for a background worker to finish before moving on or cleaning up.
**Simple:** Before locking the office, you wait for the last colleague to come out.

### thread creation cost (spawn overhead)
**Meaning:** The time and memory needed to start a new thread, including operating system setup and a stack. Doing it during gameplay can cause hitches, so engines create workers at startup and feed them jobs.
**Usage:** "We spawn a thread per pathfinding request, use the pool instead."
**Related:** thread pool, job system, worker thread (worker pool), job granularity
**Plain:** Starting a new stream of work takes some effort, so games set them up once and keep reusing them.
**Simple:** A delivery firm keeps drivers on staff rather than hiring and training a new one for every parcel.

### named threads (thread naming)
**Meaning:** Giving each thread a readable name such as audio or loader so debuggers, crash reports and profilers show what it is. It is a small platform-specific call that saves a lot of guessing.
**Usage:** "Name your worker threads, the crash dump just says thread 47."
**Related:** thread watchdog (hang detection), job profiling (timing markers), crash handler
**Plain:** Labeling each background worker so developers can tell them apart when something goes wrong.
**Simple:** Name badges at a conference: you can say who did something instead of "the person in blue".

### render hardware interface thread (RHI thread)
**Meaning:** A separate thread, known from Unreal, that takes the render thread's platform-independent commands and translates them into graphics API calls. This lets scene traversal continue while the driver work happens.
**Usage:** "The RHI thread is the long bar this frame, we're issuing too many draw calls."
**Related:** RHI (render hardware interface), render thread, multithreaded command recording, pipelined rendering (frame pipelining, one frame behind rendering)
**Plain:** A dedicated worker that turns the game's drawing instructions into the language of the graphics card's software.
**Simple:** A director describes the shot, and an interpreter passes it on to a foreign camera crew while the director plans the next one.

### audio thread (audio mixing thread)
**Meaning:** A high-priority thread that mixes voices and effects into buffers the sound device needs on a strict schedule. Blocking it with locks, file reads or memory allocation causes crackles and dropouts.
**Usage:** "Never allocate on the audio thread, that's where the popping comes from."
**Related:** audio engine (audio subsystem), wait-free algorithm, thread priority, ring buffer (circular buffer memory)
**Plain:** The part of the game that keeps feeding sound to the speakers. If it is ever late, you hear a click or a gap.
**Simple:** A drummer must keep the beat without pause, so nobody hands them other chores mid-song.

### physics thread (asynchronous physics)
**Meaning:** Running the physics simulation on its own thread, usually at a fixed step, while the game thread continues. Results are exchanged at defined points, so gameplay may see them a step late and interpolate for display.
**Usage:** "With async physics on, apply forces in the physics callback, not in the normal update."
**Related:** fixed timestep, physics world sync (physics scene synchronisation), frame interpolation (interpolation), double buffering (state double buffering)
**Plain:** The calculations for falling and colliding objects run separately, on their own steady rhythm.
**Simple:** A metronome keeps its own even beat while the musician glances at it now and then.

### network thread
**Meaning:** A thread dedicated to receiving and sending packets so that socket work and timing don't depend on the frame rate. It passes messages to the game thread through queues, where they are applied at a safe point.
**Usage:** "The network thread only fills the inbox, the game thread drains it at the start of each tick."
**Related:** queue (work queue, FIFO), dispatch to main thread (main thread queue, call deferred), UDP in games (game transport), packet (network packet)
**Plain:** A separate worker that handles online messages, even while the game is busy drawing.
**Simple:** A mail room collects letters all day, and the manager reads the pile at set times.

### future and promise (async result)
**Meaning:** A pair of objects for delivering a value later: the producer fulfills the promise, and the consumer holds the future to check or wait for the result. Calling wait on the main thread stalls the frame, so games poll or attach a continuation.
**Usage:** "The save function returns a future, don't block on it, check it next frame."
**Related:** async/await, continuation, job handle, main thread stall (blocking the main thread)
**Plain:** A placeholder for an answer that isn't ready yet but will arrive.
**Simple:** A buzzer from a food counter stands in for your meal until it's ready to collect.

### async/await
**Meaning:** Language syntax that lets a function pause at a slow operation and continue when it completes, without blocking the caller. In game scripts it reads like straight code for loading or delays, but it does not by itself move work to another thread.
**Usage:** "Await the scene load, but check the player object still exists afterwards."
**Related:** coroutine, future and promise (async result), async scripts (coroutine scripting), continuation
**Plain:** A way to write "wait for this, then carry on" without freezing the rest of the game.
**Simple:** You put bread in the toaster, set the table, and return to the toast when it pops up.

### fork-join (fork-join model)
**Meaning:** A pattern where a step splits into independent tasks that run in parallel, and execution continues only after all have finished. Engines use it for per-frame work such as updating animations, where uneven task sizes leave cores waiting.
**Usage:** "Fork the culling into one job per region, then join before building the draw list."
**Related:** parallel-for, sync point, load balancing, frame barrier (job sync point)
**Plain:** Split a job into pieces, hand them out, and wait until every piece is back before going on.
**Simple:** Friends split up to shop for different items and meet at the checkout before paying.

### job system
**Meaning:** The engine component that runs many small units of work on a fixed set of worker threads, tracking which jobs depend on which. It lets frame work spread across however many cores the machine has.
**Usage:** "Don't create your own thread for that, schedule it on the job system."
**Related:** job scheduler, task graph, work stealing, worker thread (worker pool)
**Plain:** A manager inside the engine that cuts work into small tasks and gives them to whichever worker is free.
**Simple:** A shared pile of task cards: whoever finishes takes the next card, as long as the earlier steps are done.

### job handle
**Meaning:** A small value returned when a job is scheduled, used to check or wait for its completion or to make other jobs depend on it. Dropping it usually means losing the way to tell when the job is done.
**Usage:** "Pass the animation handle into the skinning job as a dependency."
**Related:** job system, dependency edge, sync point, fire-and-forget job (detached task)
**Plain:** A receipt for a background task, which you can use to ask whether it's finished or to queue something after it.
**Simple:** A dry cleaning ticket: you keep it to check on your clothes and collect them when ready.

### fire-and-forget job (detached task)
**Meaning:** A job that is launched without anyone waiting for its result or completion. It is handy for logging or telemetry, but dangerous if it still uses objects or memory that a level unload or shutdown has freed.
**Usage:** "That detached save task is still running when we tear down the world, keep a handle and wait."
**Related:** job handle, job cancellation, use-after-free, unload safety (unload dependencies)
**Plain:** Starting a background task and never checking on it again.
**Simple:** Asking someone to water the plants and then demolishing the house without telling them.

### sync point
**Meaning:** A place in the frame where one thread waits for scheduled jobs to finish before going on, for example before reading their results or changing entity structure. Each one can leave cores idle, so engines keep them few and wait as late as possible.
**Usage:** "Calling complete right after scheduling creates a sync point and wastes the whole job."
**Related:** job handle, frame barrier (job sync point), structural change (ECS), entity command buffer (ECB, deferred structural changes)
**Plain:** A checkpoint where the game stops and waits for background work to catch up.
**Simple:** A tour group pauses at the gate until the last member arrives before moving on.

### main thread stall (blocking the main thread)
**Meaning:** A delay where the main thread is busy or waiting, for instance on a synchronous file load, a lock or a network call. No input, logic or new frames happen meanwhile, and the operating system may report the program as not responding.
**Usage:** "Opening the inventory stalls the main thread because it loads every icon synchronously."
**Related:** async IO (background loading), frame pacing, thread watchdog (hang detection), dispatch to main thread (main thread queue, call deferred)
**Plain:** The part of the game that keeps everything moving gets stuck on a slow task, so the picture freezes.
**Simple:** The only cashier leaves to search the stockroom, and the whole line stands still.

### dispatch to main thread (main thread queue, call deferred)
**Meaning:** Handing a function or result from a background thread to the main thread, which runs it at a safe point in the frame. It is how workers update scene objects they must not touch directly, such as with call_deferred in Godot.
**Usage:** "The worker built the mesh, now call_deferred the part that adds it to the scene tree."
**Related:** main thread, thread safety (thread-safe), deferred commands (command queue), queue (work queue, FIFO)
**Plain:** A background worker doesn't change the scene itself. It leaves a note for the main part of the game to do it.
**Simple:** A kitchen helper never serves guests, but puts the finished plate on the counter for the waiter.

### shared mutable state (shared state)
**Meaning:** Data that more than one thread can access and at least one can change, such as a global entity list or a score counter. It is the source of most race conditions, and the usual fixes are to copy it, partition it, freeze it or guard it.
**Usage:** "Give each job its own output array so there's no shared mutable state to lock."
**Related:** data race, immutable snapshot (read-only snapshot), lock (locking), read-write sets (system dependency declaration)
**Plain:** Information that several workers can reach and change, which is where things tend to go wrong.
**Simple:** One shared notebook that everyone scribbles in causes more mix-ups than each person having their own page.

### immutable snapshot (read-only snapshot)
**Meaning:** A copy of game state that is never changed after creation, so render, AI or save threads can read it without locks while the game moves on. It costs memory and copy time, and readers see data slightly behind.
**Usage:** "Snapshot the inventory and let the save job write that, the player can keep trading."
**Related:** shared mutable state (shared state), double buffering (state double buffering), simulation and presentation separation (sim-view split), reader-writer lock (RW lock, shared mutex)
**Plain:** A frozen copy of how things were at one moment, safe for others to read.
**Simple:** A photo of the whiteboard: colleagues can study it while someone keeps writing on the board.

### double-checked locking
**Meaning:** A pattern that tests a condition without a lock, locks only if needed and tests again before initializing, often for lazy singletons. It is broken unless the flag is atomic with proper ordering, and language facilities such as C++ static locals are usually simpler.
**Usage:** "Drop the hand-rolled double check, a function-local static is already initialized thread-safely."
**Related:** manager class (GameManager, singleton manager), memory barrier (memory fence), atomic operation (atomics), lock contention (contention)
**Plain:** Look first, and only lock the door and look again if the thing still needs to be set up. This avoids locking every single time.
**Simple:** Check whether the coffee is made. If not, claim the machine, then check once more before brewing.

### thread sanitizer (TSan)
**Meaning:** A compiler instrumentation tool in Clang and GCC that detects data races while the program runs and reports both conflicting accesses. It slows execution considerably and only finds races on code paths that actually execute.
**Usage:** "Run the level load under TSan overnight, it'll tell us which two threads touch that list."
**Related:** data race, race condition, debug allocator (guard bytes)
**Plain:** A checking tool that watches the running program and points out where two workers collide over the same data.
**Simple:** A smoke detector for shared data: it warns you where there is trouble, but only in rooms where something is burning.

### Amdahl's law (serial fraction)
**Meaning:** The rule that the speedup from more cores is limited by the part of the work that must run serially. If half a frame is serial, the frame can never become more than twice as fast, however many workers exist.
**Usage:** "More workers won't help, Amdahl says the serial gameplay update is the ceiling."
**Related:** critical path, parallelism, sync point, job granularity
**Plain:** Adding more workers only speeds up the parts that can be shared out. The rest sets a limit.
**Simple:** Ten people can pack boxes faster, but the single delivery van still takes just as long to drive.

### SIMD (vector instructions, SSE, AVX, NEON)
**Meaning:** Processor instructions that apply one operation to several values at once, such as four or eight floats. Engines use them for math libraries, culling, skinning and particles, with SSE and AVX on x86 and NEON on ARM.
**Usage:** "With the positions in separate arrays, SIMD can process eight particles per instruction."
**Related:** SIMD intrinsics, auto-vectorization, struct of arrays (SoA), data parallelism
**Plain:** The processor does the same calculation on several numbers in one go. SIMD means single instruction, multiple data.
**Simple:** A stamp that prints four labels with one press instead of one label at a time.

### auto-vectorization
**Meaning:** A compiler optimization that turns ordinary loops into SIMD instructions on its own. It works best with simple loops over contiguous data and can silently fail because of branches, possible pointer aliasing or floating point ordering rules.
**Usage:** "Check the compiler report, that loop didn't vectorize because the two pointers might overlap."
**Related:** SIMD (vector instructions, SSE, AVX, NEON), SIMD intrinsics, Burst compiler (Unity Burst), data locality
**Plain:** The tool that translates code notices it can do several steps at once and arranges that without being told.
**Simple:** A helper sees you folding towels one by one and starts folding a whole stack at a time for you.

### SIMD intrinsics
**Meaning:** Functions built into the compiler that map closely to specific vector instructions, giving control in hot engine code without writing assembly. They are tied to an instruction set, so engines wrap them or keep versions per platform.
**Usage:** "The culling is written with SSE intrinsics, we need a NEON path for the handheld."
**Related:** SIMD (vector instructions, SSE, AVX, NEON), auto-vectorization, ISPC (Intel Implicit SPMD Program Compiler), alignment
**Plain:** Special commands that let a programmer tell the processor exactly how to handle several numbers at once.
**Simple:** Shifting gears by hand instead of using an automatic: more control, and more to get right for each car.

### Burst compiler (Unity Burst)
**Meaning:** Unity's compiler that turns a restricted subset of C#, typically jobs, into optimized native code with SIMD. Code has to avoid managed objects, and errors or unsupported features show up at Burst compile time.
**Usage:** "Add the Burst attribute to that job and keep it free of managed types."
**Related:** C# Job System safety system (job safety checks), NativeArray (native containers), SIMD (vector instructions, SSE, AVX, NEON), auto-vectorization
**Plain:** A Unity tool that makes certain pieces of game code run much faster, if they stick to simple rules.
**Simple:** A racing version of a car: much quicker, but you have to leave the bulky luggage at home.

### NativeArray (native containers)
**Meaning:** A Unity array backed by unmanaged memory, usable from jobs and Burst without garbage collection. You choose an allocator lifetime, and anything beyond the short-lived Temp kind must be disposed when done, or it leaks.
**Usage:** "Dispose the NativeArray after the job completes, the console is warning about a leak."
**Related:** Burst compiler (Unity Burst), C# Job System safety system (job safety checks), memory leak, per-frame allocation (GC pressure)
**Plain:** A list stored outside Unity's automatic cleanup, which the programmer has to give back by hand.
**Simple:** A rented trailer: very useful for hauling, but nobody collects it unless you return it.

### Unreal Tasks System (UE Tasks)
**Meaning:** Unreal Engine's API for launching functions as asynchronous tasks on worker threads, with prerequisites, results and waiting. It is a newer, simpler interface built on the same scheduler as the older Task Graph.
**Usage:** "Launch it with UE::Tasks and list the mesh build as a prerequisite."
**Related:** task graph, FRunnable (Unreal thread class), continuation, job handle
**Plain:** Unreal's built-in way to hand a piece of work to a background worker and say what has to happen first.
**Simple:** A to-do board where you pin a task and note "only after the delivery arrives".

### FRunnable (Unreal thread class)
**Meaning:** An Unreal interface with Init, Run, Stop and Exit methods for code that runs on its own thread, created through FRunnableThread. It suits long-running work, while short jobs belong in the task system.
**Usage:** "Make the socket listener an FRunnable and have Stop set a flag that Run checks."
**Related:** Unreal Tasks System (UE Tasks), thread join (joining a thread), thread lifetime, long-running job (long-running task, background job)
**Plain:** A template in Unreal for a worker that gets its own stream of work for a long-lasting task.
**Simple:** Hiring a dedicated night guard rather than asking whoever is free to glance at the door.

### WorkerThreadPool (Godot)
**Meaning:** A Godot singleton that runs callables on a shared set of worker threads, as single tasks or as group tasks spread over many elements. Every task should eventually be waited for, and scene tree changes must be deferred to the main thread.
**Usage:** "Use WorkerThreadPool add_group_task for the chunk meshing, then call_deferred the results."
**Related:** Godot Thread class, thread pool, parallel-for, dispatch to main thread (main thread queue, call deferred)
**Plain:** Godot's ready team of background helpers that you can hand tasks to.
**Simple:** A pool of movers on call: you give them boxes, and they share the carrying among whoever is free.

### Godot Thread class
**Meaning:** Godot's object for running a callable on a new thread, begun with start. The result is collected with wait_to_finish, which must be called before the thread object is discarded.
**Usage:** "Call wait_to_finish in _exit_tree, or Godot complains when the scene closes."
**Related:** WorkerThreadPool (Godot), thread join (joining a thread), thread creation cost (spawn overhead), dispatch to main thread (main thread queue, call deferred)
**Plain:** The Godot tool for starting one extra worker for a specific task and collecting it when done.
**Simple:** Sending a friend on an errand: you carry on, but you wait for them to return before leaving.

### enkiTS (task scheduler library)
**Meaning:** A small, permissively licensed C and C++ library that schedules task sets across worker threads, with priorities and dependencies. Custom engines embed it instead of writing their own job system.
**Usage:** "We dropped enkiTS into the engine and had parallel culling running the same day."
**Related:** job system, oneTBB (Threading Building Blocks), work stealing, job scheduler
**Plain:** A free, compact piece of code that shares out work among the processor's cores for you.
**Simple:** A ready-made duty roster you adopt instead of inventing your own system for who does what.

### oneTBB (Threading Building Blocks)
**Meaning:** An open-source C++ library, originally from Intel, with parallel loops and reductions, task graphs, concurrent containers and a work-stealing scheduler. Engines and tools use it to parallelize work without managing threads directly.
**Usage:** "The cooker uses TBB parallel_for over the assets, it scales with the build machine."
**Related:** enkiTS (task scheduler library), parallel-for, concurrent hash map (thread-safe map), work stealing
**Plain:** A C++ toolbox that spreads a program's work over several processor cores.
**Simple:** A catering service that brings its own staff rules: you say what needs doing, and it arranges who does it.

### std::thread and std::jthread
**Meaning:** The standard C++ classes for running a function on a new thread. A std::thread must be joined or detached before destruction, while std::jthread, added in C++20, requests stop and joins automatically.
**Usage:** "Switch the loader to jthread so shutdown can't terminate the game on a forgotten join."
**Related:** thread join (joining a thread), thread lifetime, thread creation cost (spawn overhead), RAII (scope-based cleanup)
**Plain:** C++'s built-in ways of starting a second stream of work. The newer one tidies up after itself.
**Simple:** One kettle must be switched off by hand, while the other switches itself off when you're done.

### concurrent hash map (thread-safe map)
**Meaning:** A key-value map that several threads can read and write safely, often by splitting it into independently locked parts or using atomics. Single operations are safe, but a check followed by an insert still needs a combined operation.
**Usage:** "Two jobs loaded the same texture, use insert-if-absent instead of find then add."
**Related:** sharded lock (lock striping), hash function (fast non-cryptographic hash, xxHash, FNV), race condition, lock contention (contention)
**Plain:** A lookup list that many workers can use at once without garbling it.
**Simple:** A library card catalog with many drawers: people search different drawers at the same time without bumping into each other.

### sharded lock (lock striping)
**Meaning:** Using several locks, each guarding part of a data structure chosen by a hash of the key, so threads working on different parts don't wait for each other. It reduces contention at the cost of harder whole-structure operations.
**Usage:** "One lock per bucket group instead of one for the cache and the waiting mostly disappears."
**Related:** lock contention (contention), concurrent hash map (thread-safe map), false sharing, deadlock
**Plain:** Instead of one lock for everything, each section gets its own, so more workers can proceed at once.
**Simple:** A supermarket opens several checkouts, each with its own line, instead of one for everyone.

### blocked worker (blocking call in a job)
**Meaning:** A worker thread stuck waiting on disk, network, a lock or another job while it still counts as busy. With a fixed pool this leaves cores idle and can deadlock if all workers wait for queued work.
**Usage:** "Don't do synchronous file reads in a job, you're parking a worker for milliseconds."
**Related:** thread pool starvation (worker starvation), async IO (background loading), fiber job (stackful coroutine), long-running job (long-running task, background job)
**Plain:** A background helper that stands around waiting for something, so other tasks pile up.
**Simple:** A taxi waiting outside a shop for an hour can't pick up anyone else.

### heterogeneous jobs (GPU or DSP offload)
**Meaning:** Sending suitable frame work to processors other than the main CPU cores, such as GPU compute for particles or a DSP for audio. Transfers and synchronization cost time, and results usually arrive later than from a CPU job.
**Usage:** "Move the particle simulation to GPU compute, but keep anything gameplay needs on the CPU."
**Related:** job system, data parallelism, pipeline parallelism, unified memory (shared memory)
**Plain:** Giving parts of the work to specialized chips, such as the graphics chip or a sound processor. DSP means digital signal processor.
**Simple:** A household sends laundry to the machine and dishes to the dishwasher instead of doing it all by hand.

### yield (thread yield, pause instruction)
**Meaning:** A way for a waiting thread to ease off: a yield offers the rest of its time slice to other threads, while a CPU pause instruction keeps the thread running but makes spinning gentler on the core and its sibling.
**Usage:** "Spin with a pause a few times, then yield, and only then go to sleep."
**Related:** spinlock, worker wait strategy (spin vs sleep), context switch, hardware thread (logical core, hyper-threading, SMT)
**Plain:** A waiting worker steps back for a moment so others can use the processor.
**Simple:** While waiting at a crowded counter, you let someone else go first and try again shortly.

### time slicing (amortized update)
**Meaning:** Spreading expensive work across several frames, such as updating a fraction of the AI agents each frame or building navigation data in small steps. It removes spikes, but some results are a few frames old.
**Usage:** "Update a tenth of the enemies' perception per frame, nobody will notice the delay."
**Related:** frame timing budget, coroutine, mass entity simulation (crowds, swarms), frame pacing
**Plain:** Doing a big task a little at a time, so no single picture takes too long.
**Simple:** Cleaning one room each day instead of the whole house in one exhausting afternoon.
