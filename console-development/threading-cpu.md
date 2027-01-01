# Threading and CPU

Threads, cores and CPU work on consoles.

### multithreading (threading)
**Meaning:** Spreading game work across the console's several CPU cores by running threads at the same time. Because the hardware is fixed and the system reserves some capacity, teams plan which work runs where to meet the frame time on every unit.
**Usage:** "We're only using two cores, so the next performance step is real multithreading of animation and culling."
**Related:** thread, job system (task system), thread affinity (core affinity), race condition
**Plain:** The game splits its work so several parts of the processor handle it at once instead of one doing everything.
**Simple:** Four painters on four walls of a room, who still have to agree who does the corners.

### main thread (game thread)
**Meaning:** The thread that usually runs startup, game logic and the frame loop. Blocking it with file loading or long work causes hitches and can leave system events unanswered, which on console may end in termination or a certification failure.
**Usage:** "Don't open the save synchronously on the game thread, the frame will stall."
**Related:** game loop (main loop), render thread, asynchronous I/O thread, watchdog (watchdog timer)
**Plain:** The one line of work that keeps the game moving. If it gets stuck, the whole game seems frozen.
**Simple:** The conductor of an orchestra: if they stop to search for a page, everyone waits.

### render thread
**Meaning:** A thread that turns the scene prepared by game logic into graphics commands for the GPU while the next update is already being computed. It needs its own copy of the data it draws.
**Usage:** "The render thread is the bottleneck, we're submitting far too many draw calls."
**Related:** main thread (game thread), double-buffered state (game and render state), frame pipelining (pipelined rendering), command buffer
**Plain:** A separate line of work that only handles drawing, so the game can keep thinking meanwhile.
**Simple:** A writer drafts the next page while a typist prints the one just finished.

### worker thread
**Meaning:** A background thread that waits for work and runs it, such as animation, physics or decompression jobs. Console engines often create about one per available core and pin or prioritize them deliberately.
**Usage:** "The workers are idle while the game thread does all the skinning, move it into jobs."
**Related:** job system (task system), thread affinity (core affinity), main thread (game thread), thread pool
**Plain:** A helper line of work that takes on tasks so the main one doesn't have to do everything.
**Simple:** Kitchen helpers waiting for the next ticket to come in and grabbing it.

### job system (task system)
**Meaning:** An engine component that breaks frame work into small jobs and hands them to worker threads across the cores. It keeps cores busy without creating threads during play.
**Usage:** "Split particle updates into jobs of a few hundred each and let the job system balance them."
**Related:** job graph (task dependencies), worker thread, fiber (cooperative thread), oversubscription
**Plain:** The game chops its work into small tasks and lets free processor cores pick them up.
**Simple:** A stack of small chores on the table that family members take one at a time.

### job graph (task dependencies)
**Meaning:** A description of which jobs must finish before others may start, forming a directed graph without cycles. The scheduler runs independent branches in parallel, and the longest chain limits how fast the frame can be.
**Usage:** "Culling depends on animation in the job graph, so that chain sets our frame time."
**Related:** job system (task system), synchronization point (sync point), critical path, deadlock
**Plain:** A plan showing which tasks have to wait for others and which can happen at the same time.
**Simple:** Getting dressed: socks and shirt in any order, but socks before shoes.

### thread
**Meaning:** A separate line of execution inside the game's process, with its own stack, priority and allowed cores, sharing memory with the other threads. Console titles set these properties explicitly and usually create their threads at startup.
**Usage:** "Give the streaming thread a lower priority than audio, or we'll hear crackles."
**Related:** CPU core, thread scheduler, context switch, worker thread
**Plain:** A thread is one sequence of steps a program is carrying out. A game runs several side by side.
**Simple:** One person's to-do list in a shared flat, while everyone uses the same cupboards.

### CPU core
**Meaning:** One independent processing unit of the console's processor. The number available to a title is fixed per platform, since the system keeps part of the machine for itself, so engines can plan thread placement exactly.
**Usage:** "One core is shared with the system, don't put anything time-critical on it."
**Related:** logical core vs physical core, thread affinity (core affinity), reserved system resources, simultaneous multithreading (SMT)
**Plain:** A processor is made of several cores, each able to work on its own task. Games are told how many they may use.
**Simple:** The number of burners on a stove, with one always taken by the kettle.

### logical core vs physical core
**Meaning:** A physical core is real processing hardware. With simultaneous multithreading it appears as two logical cores that share most of that hardware, so two busy threads on one core run slower than on two separate cores.
**Usage:** "Keep the two heaviest threads on different physical cores, not on sibling logical cores."
**Related:** simultaneous multithreading (SMT), CPU core, thread affinity (core affinity), cache miss
**Plain:** One real worker can appear as two, but they share the same pair of hands and tools.
**Simple:** Two clerks sharing one desk and one phone get more done than one, though far less than with two desks.

### thread affinity (core affinity)
**Meaning:** The set of cores a thread is allowed to run on. Consoles let titles control it, and engines use it to keep heavy threads apart and make timing predictable across frames.
**Usage:** "The render and audio threads share a core by mistake, fix the affinity mask."
**Related:** thread pinning (hard affinity), thread scheduler, CPU core, logical core vs physical core
**Plain:** Rules saying which processor cores a particular piece of work may use.
**Simple:** A shop rota that says which tills each employee is allowed to staff.

### thread pinning (hard affinity)
**Meaning:** Restricting a thread to exactly one core. It avoids moving between cores and keeps caches warm, but the thread then waits if its core is busy, even when others are idle.
**Usage:** "Pin the game thread to its own core and leave the workers free to float."
**Related:** thread affinity (core affinity), thread starvation, cache miss, CPU core
**Plain:** One task is tied to one processor core and may not run anywhere else.
**Simple:** A reserved desk: your things are always there, but you can't use an empty one next door.

### context switch
**Meaning:** The moment a core stops one thread, saves its state and resumes another. It costs some time directly and more through cold caches, so frequent switching shows up as wasted frame time.
**Usage:** "The capture is full of context switches because every tiny job wakes a thread."
**Related:** thread scheduler, oversubscription, time slice (quantum), cache miss
**Plain:** The processor puts one task down and picks another up, which takes a moment each time.
**Simple:** Clearing your desk of one project and laying out another before you can continue.

### thread scheduler
**Meaning:** The system component that decides which ready thread runs on each core. Console schedulers follow title-set priorities and affinities closely, and some do not rotate threads the way a desktop system does, so a greedy thread can block others.
**Usage:** "The scheduler never runs our loader because a higher-priority thread is spinning on that core."
**Related:** thread, context switch, time slice (quantum), thread starvation
**Plain:** The part of the system that chooses whose turn it is on each processor core.
**Simple:** A referee deciding which player gets on the field next, following a strict ranking.

### time slice (quantum)
**Meaning:** The stretch of time a thread may run before the scheduler can switch to another of equal priority. Whether and how this happens differs between platforms, so code should not rely on being interrupted to make progress.
**Usage:** "On this kit those two workers don't get time slices the way you expect, add a proper wait."
**Related:** thread scheduler, context switch, thread starvation, busy waiting (polling loop)
**Plain:** A short turn on the processor, after which an equally important task may get its go.
**Simple:** Siblings sharing a swing, switching when the timer rings.

### mutex (lock)
**Meaning:** An object that only one thread can hold at a time, used to guard shared data. On console, holding it in a low-priority thread can stall a critical one, so locked sections are kept short and priority inheritance is used where offered.
**Usage:** "The asset registry mutex is held during a disk read, move the read outside."
**Related:** critical section, lock contention, deadlock, priority inversion
**Plain:** A lock that lets only one part of the program touch certain data at any moment.
**Simple:** The single microphone in a meeting: only whoever holds it may speak.

### critical section
**Meaning:** A stretch of code that accesses shared data and must be run by only one thread at a time, protected by a lock. The term is also the name of a lightweight lock type in the Windows family of APIs.
**Usage:** "Keep the critical section tiny, just swap the pointers and get out."
**Related:** mutex (lock), lock contention, race condition, atomic operation
**Plain:** A part of the program that only one worker may be inside at once.
**Simple:** A narrow bridge where cars from both sides must cross one at a time.

### semaphore
**Meaning:** A synchronization object with a counter: waiting takes one unit or blocks when none are left, and signaling adds one. Games use it to wake workers when jobs arrive or to limit simultaneous requests.
**Usage:** "Signal the semaphore once per queued job so a sleeping worker wakes up."
**Related:** mutex (lock), condition variable, worker thread, job system (task system)
**Plain:** A counter of free slots. A task may go ahead while slots remain and otherwise waits.
**Simple:** A parking garage sign showing free spaces: at zero, the barrier stays down.

### condition variable
**Meaning:** A tool that lets a thread sleep, releasing a mutex, until another thread signals that something changed. The waiter rechecks the condition in a loop because it can wake without the condition being true.
**Usage:** "The loader waits on a condition variable instead of polling the queue."
**Related:** mutex (lock), semaphore, busy waiting (polling loop), spurious wakeup
**Plain:** A way for one task to nap until another tells it there is news, then check for itself.
**Simple:** Waiting in your seat until your number is called, then looking at the board to make sure.

### spinlock
**Meaning:** A lock whose waiters loop until it is free instead of sleeping. On consoles with fixed priorities a high-priority spinner can keep the lock holder from running on the same core, so spinlocks are used sparingly.
**Usage:** "That spinlock hangs on the kit because the owner never gets scheduled."
**Related:** mutex (lock), busy waiting (polling loop), priority inversion, atomic operation
**Plain:** A task keeps checking a lock over and over instead of resting until it opens.
**Simple:** Rattling a door handle nonstop instead of sitting down until someone opens it.

### lock contention
**Meaning:** Time lost because several threads want the same lock at once and must wait. On a console with a fixed frame budget it appears as idle gaps in captures, and is reduced by shorter locked sections, per-thread data or fewer shared structures.
**Usage:** "All workers queue on the allocator lock, that contention costs us two milliseconds."
**Related:** mutex (lock), critical section, false sharing, CPU trace (timing capture)
**Plain:** Several workers keep waiting for the same key, so they stand around instead of working.
**Simple:** One stapler for a whole office on deadline day.

### deadlock
**Meaning:** A state where threads each hold something another needs and all wait forever, freezing the title. Taking locks in a fixed order and avoiding waits while holding one are common ways to prevent it.
**Usage:** "The game hangs on level load, looks like the game and streaming threads deadlocked."
**Related:** mutex (lock), lock ordering, watchdog (watchdog timer), job graph (task dependencies)
**Plain:** Two tasks each wait for the other to finish first, so neither ever does.
**Simple:** Two people in a doorway, each insisting the other go first, forever.

### race condition
**Meaning:** A bug where behavior depends on which thread gets there first. It can stay hidden on one console and appear on another with different speed, core count or memory ordering, often as rare crashes during certification testing.
**Usage:** "It only crashes on the slower model, which smells like a race condition in streaming."
**Related:** mutex (lock), atomic operation, memory barrier (memory ordering), debug-only bug and release-only bug (Heisenbug)
**Plain:** Two tasks touch the same thing without taking turns, and the result depends on luck and timing.
**Simple:** Two people reach for the last concert ticket online, and the outcome changes with each one's connection.

### atomic operation
**Meaning:** A read, write or update of memory that other threads see as fully done or not at all, such as incrementing a counter. It avoids a lock for simple cases, though ordering rules and cache traffic still matter.
**Usage:** "Use an atomic for the remaining job count, no need for a mutex."
**Related:** memory barrier (memory ordering), lock-free queue (ring buffer between threads), mutex (lock), compare-and-swap
**Plain:** A change to shared data that happens in one indivisible step, so nobody sees it half done.
**Simple:** A turnstile counter clicks up once per person, even when two crowds push in together.

### memory barrier (memory ordering)
**Meaning:** An instruction or ordering setting that controls the order in which one core's memory accesses become visible to others. ARM and PowerPC hardware reorders more freely than x86, so missing barriers often surface there first.
**Usage:** "Publish the flag with release ordering and read it with acquire, or the handheld sees stale data."
**Related:** atomic operation, acquire and release semantics, x86-64 vs ARM port differences, lock-free queue (ring buffer between threads)
**Plain:** A rule that makes sure other processor cores see changes in the right order.
**Simple:** Packing the parcel must be finished before you put up the "ready for pickup" sign.

### lock-free queue (ring buffer between threads)
**Meaning:** A queue that passes items between threads using atomic operations instead of locks, often a fixed-size ring buffer with one producer and one consumer. It suits audio and rendering commands where waiting is unacceptable.
**Usage:** "The game thread pushes sound events into a lock-free queue that the audio thread drains."
**Related:** atomic operation, memory barrier (memory ordering), audio thread, ring buffer
**Plain:** A handover tray one task fills and another empties without either having to lock it.
**Simple:** A rotating sushi belt: the chef puts plates on, guests take them off, and nobody waits for a key.

### priority inversion
**Meaning:** An important thread waiting on a lock held by a low-priority thread that cannot run because medium-priority work occupies its core. Priority inheritance, where available, temporarily raises the holder.
**Usage:** "Audio stutters because the logger holds the lock and never gets scheduled, textbook priority inversion."
**Related:** mutex (lock), thread scheduler, thread starvation, audio thread
**Plain:** An urgent task is stuck behind an unimportant one that holds what it needs and can't get time to finish.
**Simple:** An ambulance waits behind a parked van whose driver is stuck in a long queue.

### thread starvation
**Meaning:** A thread that is ready to run but gets too little or no core time, because higher-priority or never-yielding threads occupy its allowed cores. Loading can then stall or frames arrive late.
**Usage:** "The loader is starved, its only allowed core is taken by a spinning worker."
**Related:** thread scheduler, thread affinity (core affinity), priority inversion, busy waiting (polling loop)
**Plain:** A task never gets its turn because others keep the processor to themselves.
**Simple:** A quiet person at the table who never gets a word in.

### oversubscription
**Meaning:** Having more busy threads than available cores, for instance when the engine and middleware each create full sets of workers. The result is extra context switches, uneven timing and hitches.
**Usage:** "The physics library spawns its own pool, so we're oversubscribed, hook it into our job system."
**Related:** context switch, job system (task system), thread affinity (core affinity), worker thread
**Plain:** More tasks want to run at once than there are processor cores, so they get in each other's way.
**Simple:** Ten cooks in a kitchen with six stoves spend time squeezing past each other.

### fiber (cooperative thread)
**Meaning:** A lightweight execution context with its own stack that the program itself switches, without the system scheduler. Some console job systems run jobs on fibers so a waiting job can be set aside and the core can continue.
**Usage:** "The job waits on a counter, the fiber yields and the worker picks up something else."
**Related:** job system (task system), coroutine, context switch, worker thread
**Plain:** A task that can pause itself and hand over to another by choice, which is quick and under the program's control.
**Simple:** Putting a bookmark in one book, reading another while you wait, then returning to the same line.

### coroutine
**Meaning:** A function that can pause and later continue where it left off. In games it spreads a sequence over frames, such as a fade or scripted event, usually on one thread, so it does not by itself use more cores.
**Usage:** "Make the level intro a coroutine so it waits between lines without blocking the loop."
**Related:** game loop (main loop), fiber (cooperative thread), main thread (game thread), asynchronous loading
**Plain:** A piece of code that does a bit, takes a break and picks up later, while the game carries on.
**Simple:** Knitting a few rows each evening and always continuing from the last stitch.

### double-buffered state (game and render state)
**Meaning:** Keeping two copies of data so one side writes the next version while another reads the finished one, swapping at a safe point. It lets simulation and rendering overlap without locking each object.
**Usage:** "The renderer reads last frame's transforms from the other buffer, then we swap at the sync point."
**Related:** render thread, synchronization point (sync point), frame pipelining (pipelined rendering), race condition
**Plain:** One copy is being updated while the other is being shown, and then they trade places.
**Simple:** Two whiteboards: the class reads one while the teacher fills the other, then they are flipped.

### frame pipelining (pipelined rendering)
**Meaning:** Overlapping stages of several frames, so game logic works on one while the render thread and GPU handle earlier ones. It raises throughput but adds delay between pressing a button and seeing the result.
**Usage:** "Cutting one frame of pipelining made aiming feel much tighter, at some cost in headroom."
**Related:** render thread, input latency, double-buffered state (game and render state), CPU-bound vs GPU-bound
**Plain:** The machine works on several pictures at once, each at a different step. It is faster, but your input shows up a bit later.
**Simple:** A car wash with three stations handles three cars at once, though each car still passes all three.

### synchronization point (sync point)
**Meaning:** A place in the frame where threads must wait until others reach a certain stage, for example before swapping game and render data. Each one limits parallelism, and time spent waiting there shows as gaps in captures.
**Usage:** "That sync point after physics leaves five cores idle, can we push the dependency later?"
**Related:** job graph (task dependencies), double-buffered state (game and render state), lock contention, CPU trace (timing capture)
**Plain:** A meeting spot where all the parallel tasks wait for the slowest one before going on.
**Simple:** A hiking group waits at the fork until the last person arrives.

### CPU-bound vs GPU-bound
**Meaning:** A game is CPU-bound when processor work sets the frame time and GPU-bound when graphics work does. Lowering resolution mainly helps the GPU-bound case, so checking which one applies comes before optimizing.
**Usage:** "Dropping resolution changed nothing, so we're CPU-bound in that crowd scene."
**Related:** frame budget, dynamic resolution, on-screen stats (performance overlay), draw call
**Plain:** Either the main processor or the graphics chip is the slower of the two, and that one decides how smooth the game runs.
**Simple:** A line moves at the pace of its slowest counter, so speeding up the other one changes nothing.

### SIMD (single instruction, multiple data)
**Meaning:** Processor instructions that apply one operation to several values at once, used in console math, animation, physics and culling. Instruction sets differ, such as AVX on x86-based consoles and NEON on ARM, so engines wrap them.
**Usage:** "Process eight bounding boxes per instruction with SIMD and culling drops out of the profile."
**Related:** vector register, data-oriented design, cache line, x86-64 vs ARM port differences
**Plain:** One instruction does the same calculation on a whole group of numbers in one go.
**Simple:** A stamp that marks four envelopes with one press instead of one at a time.

### cache miss
**Meaning:** The processor needs data that is not in its small fast cache and waits for it from a slower level or main memory. Scattered data and pointer chasing cause many misses, which console captures can count.
**Usage:** "That loop jumps between objects all over the heap, it's one cache miss after another."
**Related:** cache line, data-oriented design, hot loop, false sharing
**Plain:** The processor doesn't have what it needs close at hand and has to wait while it is fetched.
**Simple:** The spice isn't on the counter, so the cooking stops while you go down to the cellar.

### cache line
**Meaning:** The fixed-size block, commonly 64 bytes, that moves between memory and cache. Keeping data used together on the same lines, and data written by different threads on separate ones, affects console performance noticeably.
**Usage:** "Pack the hot fields into one cache line and move the rarely used ones elsewhere."
**Related:** cache miss, false sharing, data alignment, data-oriented design
**Plain:** Memory is fetched in small bundles, not one item at a time, so neighbors arrive together.
**Simple:** Eggs come by the carton, so the ones you need next are already on your counter.

### false sharing
**Meaning:** A slowdown where threads on different cores write separate variables that happen to sit on the same cache line, forcing the line to bounce between cores. Padding or per-thread buffers fix it.
**Usage:** "The per-worker counters are packed together, that's false sharing, pad them out."
**Related:** cache line, lock contention, data alignment, worker thread
**Plain:** Two workers don't share any data, yet slow each other down because their items are stored side by side.
**Simple:** Two people with separate notes on the same sheet of paper, passing it back and forth to write.

### hot loop
**Meaning:** A small section of code executed so often that it takes a large share of the frame time, such as a per-particle or per-vertex update. Data layout, SIMD and removing work inside it pay off most.
**Usage:** "Don't allocate inside that hot loop, it runs fifty thousand times a frame."
**Related:** instrumentation vs sampling profiler, SIMD (single instruction, multiple data), cache miss, frame budget
**Plain:** A few lines that run over and over, so making them faster speeds up the whole game.
**Simple:** On a daily commute, shaving a minute off the step you repeat most matters more than tidying a rare errand.

### asynchronous I/O thread
**Meaning:** A thread that issues and completes file requests so the game thread never waits for storage. It orders requests by priority and hands finished data to decompression jobs or the game.
**Usage:** "Queue the texture on the I/O thread and show the low-res version until it arrives."
**Related:** asset streaming, main thread (game thread), asynchronous loading, job system (task system)
**Plain:** A separate helper fetches files in the background so the game doesn't stop while reading.
**Simple:** A runner collects files from the archive while you keep working at your desk.

### audio thread
**Meaning:** A high-priority thread that mixes and submits sound buffers on a strict schedule. If it is late, players hear crackles or gaps, so it avoids blocking locks, allocations and file access.
**Usage:** "Never load a file on the audio thread, that's where the crackling came from."
**Related:** priority inversion, lock-free queue (ring buffer between threads), audio buffer, thread scheduler
**Plain:** The part of the game that keeps sound flowing. It must never be late, or you hear clicks and dropouts.
**Simple:** A drummer who has to keep the beat no matter what the rest of the band is doing.

### watchdog (watchdog timer)
**Meaning:** A system or engine timer that expects regular signs of life and reports or terminates a title that stops responding. Long blocking work or a deadlock trips it, and a debugger pause may need it disabled.
**Usage:** "The watchdog killed the title during shader warmup because the main thread never pumped events."
**Related:** deadlock, main thread (game thread), crash (title crash), certification
**Plain:** A guard that closes the game if it seems frozen for too long.
**Simple:** A train driver's safety pedal: stop pressing it at intervals and the brakes come on.

### busy waiting (polling loop)
**Meaning:** Repeatedly checking a condition in a loop instead of sleeping until notified. It occupies a core, drains battery and raises heat on handheld consoles, and can keep the very thread being waited for from running.
**Usage:** "Replace that polling loop with an event, it burns a whole core and the battery."
**Related:** spinlock, condition variable, semaphore, thread starvation
**Plain:** The program keeps asking "done yet?" without rest, wasting power while it waits.
**Simple:** Opening the oven every few seconds instead of setting a timer.

### thread name
**Meaning:** A readable label given to a thread, shown in debuggers, timing captures and crash dumps. Naming every thread, including those made by middleware, quickly shows what was running where.
**Usage:** "The crash is on an unnamed thread, set names at creation so we can tell them apart."
**Related:** CPU trace (timing capture), symbolication (symbolicated crash dump), debugger, worker thread
**Plain:** A name tag on each line of work so developers know which one they are looking at.
**Simple:** Labels on identical moving boxes so you know which one broke.

### stack overflow
**Meaning:** A crash caused by a thread using more stack memory than was reserved for it, from deep recursion or large local variables. Console thread stacks are sized explicitly and often smaller than on PC.
**Usage:** "That big array on the stack is fine on PC but overflows the worker thread on the kit."
**Related:** call stack (stack trace), recursion, crash (title crash), thread
**Plain:** Each task has a limited scratch area. Pile too much onto it and the game crashes.
**Simple:** A tray stack in a narrow slot: add one too many and they topple.

### tick (game tick)
**Meaning:** One update step of the game's simulation, in which input, physics, AI and other systems advance. Ticks may match rendered frames or run at their own rate.
**Usage:** "The server ticks slower than we render, so interpolate positions between ticks."
**Related:** game loop (main loop), fixed timestep, delta time, frame rate
**Plain:** One small step forward in the game world, repeated many times each second.
**Simple:** Each click of a clock's second hand moves time on by one step.

### game loop (main loop)
**Meaning:** The repeating cycle that reads input, updates the game and renders a frame. On console it must also handle system events such as suspend, focus changes and controller disconnects without delay.
**Usage:** "Process the system notifications at the top of the game loop, before input."
**Related:** tick (game tick), delta time, main thread (game thread), focus loss (input focus)
**Plain:** The circle the game runs through constantly: check the controls, move things, draw the picture, repeat.
**Simple:** A juggler's rhythm of catch and throw, which has to keep going while also hearing someone call.

### delta time
**Meaning:** The time elapsed since the previous frame, used to scale movement and timers so the game runs at the same speed at 30 or 60 frames per second. After resuming from suspend the value must be clamped.
**Usage:** "Clamp delta time, otherwise everything teleports after rest mode."
**Related:** fixed timestep, game loop (main loop), tick (game tick), suspend and resume
**Plain:** How much time passed since the last picture. The game uses it to move things the right distance.
**Simple:** Glance at someone walking steadily: if you look less often, they have moved further each time, though their pace never changed.

### fixed timestep
**Meaning:** Advancing the simulation in steps of equal length, running zero or more per rendered frame to keep up with real time. It gives stable physics across 30 and 60 fps modes and different consoles.
**Usage:** "Run physics at a fixed timestep and interpolate for the performance mode."
**Related:** delta time, tick (game tick), interpolation, floating-point determinism
**Plain:** The game world moves forward in equal-sized steps, however quickly pictures are drawn.
**Simple:** A metronome ticks evenly whether the musician turns pages quickly or slowly.
