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
