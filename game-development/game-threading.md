# Threads and background work in games

Multithreading, async code and background loading in game engines.

### multithreading
**Meaning:** Running parts of a game on several CPU threads at the same time, so slow work such as loading, world generation or pathfinding happens in the background while the main thread keeps drawing frames and reading input. Results are usually handed back to the main thread, because most engine objects are only safe to change there.
**Usage:** "Move the chunk generation to a thread, otherwise the game freezes every time the player reaches a new area."
**Related:** main thread / game thread (simulation thread), race condition, mutex, thread pool
**Plain:** Multithreading means the game does several things at once instead of one after the other. Heavy work runs in the background, so the picture doesn't freeze.
**Simple:** One cook chops vegetables while another serves guests. With only one cook, everybody waits until the chopping is done.

### race condition
**Meaning:** A bug where the result depends on which thread happens to get to shared data first, such as two threads adding loot to the same inventory. It often shows up only now and then, which makes it hard to reproduce.
**Usage:** "The coin count is sometimes one short. That's a race condition, both threads write to it without a lock."
**Related:** multithreading, mutex, thread safety, deadlock
**Plain:** Two parts of the game change the same thing at the same moment and one change gets lost. Whether it goes wrong depends on luck and timing.
**Simple:** Two people edit the same shopping list on paper copies. Whoever comes home last overwrites the other one's changes.

### mutex (lock)
**Meaning:** An object that lets only one thread at a time use shared data, such as the list of finished map chunks. A thread locks it before touching the data and unlocks it afterwards, and other threads wait in between.
**Usage:** "Lock the mutex, copy the finished chunks out and unlock it right away, so the worker isn't blocked for long."
**Related:** race condition, semaphore, deadlock, multithreading
**Plain:** A mutex is a lock around something several threads share. Only the thread holding the lock may touch it, and the rest wait their turn.
**Simple:** A café toilet with one key. Whoever has the key goes in, and the next person waits until it's back.

### thread (background thread)
**Meaning:** A separate line of execution inside the game that runs alongside the main thread, used for work such as loading files, generating terrain or talking to a server. It shares the game's memory, so changes to shared data need care.
**Usage:** "Save the world file on a background thread so autosave stops causing a hitch."
**Related:** main thread, worker thread, race condition, thread safety
**Plain:** A thread is a helper inside the program that works on one task while the rest of the game carries on.
**Simple:** A shop assistant fetches a box from storage while the other keeps serving at the counter.

### semaphore
**Meaning:** A thread-safe counter that a thread can wait on and others can increase. In games a worker sleeps on it until the main thread signals that a new job, such as a chunk to generate, has arrived, instead of checking in a loop.
**Usage:** "Post the semaphore when you add a chunk request, so the generator wakes up."
**Related:** mutex, producer-consumer pattern, worker thread, spinlock
**Plain:** A signal counter. A waiting helper sleeps until someone adds to the count, then gets to work.
**Simple:** Each order slip dropped into a tray rings a bell. The packer naps until it rings, then handles one slip per ring.

### deadlock (frozen threads)
**Meaning:** A state where threads wait on each other forever, such as one holding the inventory lock and wanting the map lock while another holds the map lock and wants the inventory. The game freezes. Taking locks in one fixed order prevents it.
**Usage:** "It hangs on quit because the main thread waits for the worker, and the worker waits for the main thread."
**Related:** mutex, livelock, thread join, race condition
**Plain:** Two parts of the game each wait for the other to finish first, so neither ever does and the game hangs.
**Simple:** One player holds the key and needs the torch, the other holds the torch and needs the key, and neither lets go.

### thread safety (thread-safe code)
**Meaning:** Whether code or data can be used by several threads at once without corrupting results. Much of an engine's scene and UI API is not thread-safe, so background work should compute plain data and let the main thread apply it.
**Usage:** "That list isn't thread-safe, guard it or hand the results over through a queue."
**Related:** race condition, mutex, thread-safe queue, single-threaded engine API
**Plain:** Thread-safe means several helpers can use something at the same time without breaking it.
**Simple:** A vending machine serves one person correctly. Two people pressing buttons at once might get the wrong snack.

### worker thread
**Meaning:** A background thread that takes jobs from a queue, such as pathfinding requests, mesh building or audio decoding, and hands back results. It keeps heavy work off the main thread, which must finish each frame on time.
**Usage:** "Queue the path request for a worker and use the result next frame."
**Related:** thread pool, main thread, thread-safe queue, task graph
**Plain:** A helper that does behind-the-scenes calculations so the game on screen stays smooth.
**Simple:** A stagehand builds the next set backstage while the actors keep performing.

### thread pool (worker thread pool)
**Meaning:** A fixed group of reusable threads that pick small tasks from a queue, avoiding the cost of starting a new thread each time. Game engines typically size it to the CPU and share it between their systems.
**Usage:** "Don't spawn a thread per enemy, submit the tasks to the pool."
**Related:** worker thread, WorkerThreadPool, work stealing, batch size
**Plain:** A small team of helpers stays ready and takes on one little task after another.
**Simple:** A supermarket keeps a few cashiers who serve whoever is next, instead of hiring one per customer.

### background loading (threaded loading)
**Meaning:** Reading and preparing levels, textures or sounds on another thread while the game keeps animating and responding. It powers smooth loading screens and seamless world streaming, though the final setup on the main thread can still cause a hitch.
**Usage:** "Start loading the next area in the background when the player enters the tunnel."
**Related:** loading screen, level streaming, AsyncOperation, ResourceLoader threaded loading
**Plain:** The game fetches the next part while you are still playing or watching something move.
**Simple:** Running the bath while you get your towel, so you don't stand waiting by the tub.

### concurrency
**Meaning:** Having several tasks in progress during the same period, such as an enemy patrol, a download and a fade-out, whether by taking turns on one thread or running on many. Coroutines are concurrent without being parallel.
**Usage:** "Coroutines give us concurrency here, but it all still runs on the main thread."
**Related:** parallelism, coroutine, asynchronous code, multithreading
**Plain:** Several things are underway at once, even if only one is being worked on at any given instant.
**Simple:** One chess player runs three boards by moving between them. All three games advance.

### parallelism (parallel work)
**Meaning:** Splitting one large job, such as updating 10,000 agents or thousands of particles, into pieces that run on different CPU cores at the same moment. It pays off when the pieces are independent and large enough to outweigh scheduling costs.
**Usage:** "The boid update is independent per bird, perfect for running in parallel."
**Related:** concurrency, parallel for, job system, data-oriented design
**Plain:** Many workers do different parts of the same job at exactly the same time.
**Simple:** Eight people each paint one fence panel at once, so the fence is done far sooner.

### asynchronous code (async programming)
**Meaning:** Code that starts slow work, such as a web request or asset load, and continues later when the result is ready without stopping the frame. It doesn't necessarily use another thread.
**Usage:** "Make the leaderboard request async so the menu doesn't lock up."
**Related:** coroutine, future and promise, blocking call, background loading
**Plain:** The game asks for something, carries on, and deals with the answer when it arrives.
**Simple:** You order a pizza and play cards until the doorbell rings, instead of waiting at the door.

### blocking call (synchronous call)
**Meaning:** A call that doesn't return until its work is done. On the main thread, a slow one such as loading a large file or waiting for a server freezes rendering and input until it finishes.
**Usage:** "That synchronous load in the door trigger is why the game freezes for a second."
**Related:** asynchronous code, background loading, main thread, frame hitch
**Plain:** The game stops everything and waits until one task is finished.
**Simple:** Standing at the toaster doing nothing until the bread pops up, while the eggs could have been cooking.

### critical section
**Meaning:** A short stretch of code that touches shared game data and must run on only one thread at a time, usually protected by a lock. Keeping it short means other threads wait less.
**Usage:** "Only the list swap belongs in the critical section, do the mesh building outside."
**Related:** mutex, race condition, thread contention, FCriticalSection
**Plain:** A part of the code where helpers must take turns because they all touch the same thing.
**Simple:** A single-lane bridge: one car crosses at a time, so keep the bridge short and don't park on it.

### atomic operation (atomic variable)
**Meaning:** An operation that other threads see as either fully done or not started, such as adding one to a shared counter of finished jobs. It avoids a lock for single values but doesn't keep several related values consistent.
**Usage:** "Use an atomic increment for the loaded-chunk counter, two workers are losing counts."
**Related:** race condition, lock-free queue, mutex, memory ordering
**Plain:** A change that happens in one indivisible step, so no one can catch it halfway or overwrite it.
**Simple:** A handheld tally clicker: every press adds exactly one, even when people take turns very quickly.

### lock-free queue (SPSC queue, MPSC queue)
**Meaning:** A queue that moves data between threads using atomic operations instead of locks, often between audio, loading and game threads. SPSC allows one producer and one consumer, MPSC many producers and one consumer.
**Usage:** "The audio thread must never wait, so send it commands through an SPSC queue."
**Related:** atomic operation, thread-safe queue, ring buffer, producer-consumer pattern
**Plain:** A way for helpers to pass notes to each other without anyone having to stop and wait for a lock.
**Simple:** A sushi conveyor belt: the chef keeps putting plates on, the guest keeps taking them off, and neither blocks the other.

### thread-safe queue (concurrent queue)
**Meaning:** A queue that several threads can add to and take from safely, commonly used for workers to deliver finished chunks or network messages. The main thread empties part or all of it each frame.
**Usage:** "Workers push finished meshes into a concurrent queue and we apply two per frame."
**Related:** producer-consumer pattern, main thread dispatch, lock-free queue, time slicing
**Plain:** A shared waiting line where helpers drop off results for the game to collect without mix-ups.
**Simple:** An office in-tray: colleagues drop finished forms in, and one person takes them out in order.

### main thread dispatch (main thread dispatcher)
**Meaning:** Passing an action or result from a background thread to the main thread, which runs it at a safe point in the frame. It is needed because spawning objects or changing UI from other threads is often forbidden.
**Usage:** "The download finishes on a worker, dispatch the UI update to the main thread."
**Related:** single-threaded engine API, thread-safe queue, call_deferred from threads, SynchronizationContext in Unity
**Plain:** A background helper doesn't touch the screen itself. It asks the main part of the game to do it.
**Simple:** A guest may not cook in the restaurant's kitchen, so they hand the chef a written request.

### thread contention (lock contention)
**Meaning:** Lost time when several threads keep waiting for the same lock or shared resource, so adding workers barely speeds anything up. A profiler shows it as threads sitting idle between short bursts of work.
**Usage:** "All eight workers queue on one mutex, give each its own list and merge at the end."
**Related:** mutex, critical section, false sharing, profiler
**Plain:** Helpers spend their time waiting for each other instead of working.
**Simple:** Five cooks and one knife. Hiring a sixth cook won't get the vegetables cut any sooner.

### false sharing
**Meaning:** A slowdown where threads write to different variables that happen to sit in the same CPU cache line, forcing the cores to keep passing that line back and forth. Per-worker counters packed side by side are a typical cause.
**Usage:** "Pad the per-thread score counters, false sharing is eating our speedup."
**Related:** CPU cache, parallelism, thread-local storage, data-oriented design
**Plain:** Helpers use separate data that lies so close together that the processor treats it as shared and slows down.
**Simple:** Two people write in separate boxes on the same sheet of paper, so the sheet keeps being passed between them.

### thread affinity (core affinity)
**Meaning:** A restriction on which CPU cores a thread may run on. Console and engine code sometimes pins audio or render threads to certain cores, while poor pinning on PC can leave some cores idle and others overloaded.
**Usage:** "Don't pin the worker to core zero, it's fighting the main thread there."
**Related:** thread priority, worker thread, CPU core, performance profiling
**Plain:** A setting that ties a helper to particular parts of the processor.
**Simple:** Assigning each cook a fixed stove. It avoids shuffling, but a free stove elsewhere can't be used.

### thread priority
**Meaning:** A hint to the operating system about which threads to run first when cores are busy, for example audio above background asset compression. It is no guarantee, and too many high priorities can starve other work.
**Usage:** "Lower the priority of the shader compile threads so the game stays responsive."
**Related:** thread affinity, thread starvation, worker thread, scheduler
**Plain:** A mark that says which helper should get the processor first when there isn't room for everyone.
**Simple:** At an emergency room, the urgent patient is seen before the one with a scraped knee.

### job dependency (job handle)
**Meaning:** A rule that one job may start only after others have finished, such as moving units after their paths are computed. In Unity's job system the scheduler returns a JobHandle that you pass to the next job.
**Usage:** "Pass the path job's handle to the movement job, or they'll run at the same time."
**Related:** task graph, job system, fork-join, race condition
**Plain:** Some tasks have to wait for others, and the game keeps track of which comes first.
**Simple:** You can only ice the cake after it's baked, even if the icing helper is already free.

### parallel for (ParallelFor)
**Meaning:** A loop whose iterations are divided among several worker threads, for example updating every particle or terrain vertex. Iterations must not depend on each other or write to the same data without protection.
**Usage:** "Turn the vertex loop into a ParallelFor, each vertex is independent."
**Related:** parallelism, batch size, IJobParallelFor, race condition
**Plain:** A repeated task is shared out so several helpers each do a portion of the repetitions.
**Simple:** A stack of 300 envelopes split among six people, each stamping their own pile.

### batch size (job granularity)
**Meaning:** The number of items a worker grabs at once in a parallel loop. Very small batches waste time on scheduling, very large ones leave some cores idle while one finishes, so the value is tuned by profiling.
**Usage:** "Raise the batch size to 64, the jobs are so tiny that scheduling costs more than the work."
**Related:** parallel for, work stealing, job system, profiler
**Plain:** How big a portion each helper takes at a time.
**Simple:** Carrying one brick per trip means endless walking. Carrying them all at once leaves your friends standing around.

### fork-join (join point)
**Meaning:** A pattern that splits work across threads and then waits at a join point until every part is done before continuing. Games use it inside a frame, for instance to finish all animation updates before rendering.
**Usage:** "Fork the skinning work and join before we submit draw calls."
**Related:** parallel for, job dependency, thread join, task graph
**Plain:** The work is split among helpers, and the game waits for all of them before moving on.
**Simple:** Friends split up to buy snacks, drinks and tickets, and meet at the door before going in together.

### producer-consumer pattern
**Meaning:** One or more threads create work or data and put it in a queue, while others take it out and process it. A typical case is the main thread requesting chunks as the player moves and a worker generating them.
**Usage:** "The player position produces chunk requests and the generator thread consumes them."
**Related:** thread-safe queue, semaphore, worker thread, background loading
**Plain:** One side makes a to-do list and the other works through it, each at its own speed.
**Simple:** A baker keeps putting loaves on a rack while the seller takes them off as customers arrive.

### double buffering of game state (state buffering)
**Meaning:** Keeping two copies of the state so readers use the finished previous frame while writers fill the next one, then swapping them. It lets rendering or AI read consistent data without locks, at the cost of memory and a frame of delay.
**Usage:** "The AI reads last frame's positions, so it never sees a half-updated squad."
**Related:** double buffering, race condition, render thread, simulation tick
**Plain:** The game writes the new situation on a fresh sheet while everyone else reads the last complete one.
**Simple:** A station board shows the current timetable while staff prepare the next one out of sight, then swap them.

### task graph (job graph)
**Meaning:** A set of jobs connected by their dependencies, which the scheduler runs across cores as soon as each job's inputs are ready. Engines use it to organize a frame's physics, animation and rendering preparation.
**Usage:** "The task graph shows animation waiting on physics, that's our bottleneck."
**Related:** job dependency, job system, work stealing, frame budget
**Plain:** A map of which tasks need which others first, so everything that can run at once does.
**Simple:** Building a house: walls wait for the foundation, but the doors can be painted in the meantime.

### fiber (fiber-based job system)
**Meaning:** A lightweight execution context with its own stack that a program switches to and from itself, without the operating system scheduling it. Some game job systems run jobs on fibers so a waiting job can be paused and its thread reused.
**Usage:** "When the job waits on its children, the fiber yields and the worker picks up something else."
**Related:** job system, coroutine, green thread vs OS thread, call stack
**Plain:** A task that can be put aside halfway and picked up again exactly where it left off, managed by the game itself.
**Simple:** A cook bookmarks one recipe while the dough rises, works on another, then returns to the marked page.

### green thread vs OS thread (user-level threads)
**Meaning:** An OS (operating system) thread is scheduled by the system and can run on its own core. A green thread is scheduled by a runtime or engine, is cheaper to create, and doesn't run in parallel unless mapped onto several OS threads.
**Usage:** "Those script tasks are green threads, they won't use a second core for you."
**Related:** coroutine, fiber, concurrency, worker thread
**Plain:** Some threads are real workers managed by the computer. Others are pretend ones the program juggles by itself.
**Simple:** Several hand puppets look like a crowd, but one puppeteer can only speak one line at a time.

### work stealing
**Meaning:** A scheduling method where each worker has its own queue of jobs and an idle worker takes jobs from a busy one's queue. It balances uneven game workloads, such as a few expensive pathfinding requests among many cheap ones.
**Usage:** "One chunk is way heavier than the rest, work stealing keeps the other cores busy."
**Related:** job system, thread pool, task graph, batch size
**Plain:** A helper who runs out of tasks takes some from a colleague who still has a pile.
**Simple:** A waiter with empty tables starts serving a couple from a colleague's crowded section.

### thread join (waiting for a thread)
**Meaning:** Waiting until a thread has finished before continuing, done before unloading a level or quitting so it doesn't touch freed objects. Joining a long-running thread on the main thread freezes the game, so signal it to stop first.
**Usage:** "Set the exit flag, wake the worker and then join it before you free the map."
**Related:** thread, deadlock, canceling background work, Thread class
**Plain:** The game waits for a helper to finish and leave before it clears away what the helper was using.
**Simple:** You don't lock up the workshop until your coworker has put down the tools and walked out.

### thread starvation
**Meaning:** A thread or queued task gets little or no CPU time because others keep taking it, for example a save job stuck behind a pool full of long blocking tasks. Features then stall although the game still runs.
**Usage:** "The loading jobs are starved, our pool threads are all sleeping inside network waits."
**Related:** thread pool, thread priority, deadlock, livelock
**Plain:** One helper never gets a turn because others keep going first.
**Simple:** At a busy bar, the quiet customer at the end waits all evening while louder ones are served.

### livelock
**Meaning:** Threads or agents keep changing state in response to each other without making progress. Unlike a deadlock they aren't blocked, so the CPU stays busy. In games, two units forever stepping aside for each other behave the same way.
**Usage:** "Both threads grab a lock, back off and retry at the same moment, classic livelock."
**Related:** deadlock, thread starvation, try-lock, collision avoidance
**Plain:** Everyone is busy reacting to each other, yet nothing actually gets done.
**Simple:** Two people in a hallway keep stepping to the same side to let each other pass.

### spinlock (busy waiting)
**Meaning:** A lock where a waiting thread loops, checking again and again, instead of going to sleep. It can be fast for extremely short waits in engine job code but wastes a core, and on busy systems may stall badly.
**Usage:** "Don't spin while waiting for the disk, that burns a whole core."
**Related:** mutex, semaphore, atomic operation, critical section
**Plain:** A helper keeps knocking on the door nonstop until it opens, rather than sitting down to wait.
**Simple:** Pressing redial over and over because you expect the line to be free within seconds.

### read-write lock (RWLock)
**Meaning:** A lock that lets many threads read data at once but gives a writer exclusive access. It suits game data that is read constantly and changed rarely, such as a navigation grid consulted by many pathfinding workers.
**Usage:** "Pathfinders take the read lock, and only the door update takes the write lock."
**Related:** mutex, thread contention, pathfinding, critical section
**Plain:** Many may look at the same time, but whoever wants to change something must be alone.
**Simple:** Lots of people can read a bulletin board together. While someone replaces the notices, everyone else waits.

### volatile and done flags (shared boolean between threads)
**Meaning:** A true/false value that one thread sets to tell another a job is finished or should stop. It needs an atomic type or proper synchronization. In C++, volatile does not make it thread-safe, while C# volatile gives only limited ordering guarantees.
**Usage:** "Make the done flag atomic, the release build never sees it change."
**Related:** atomic operation, memory ordering, canceling background work, thread join
**Plain:** A shared yes-or-no signal between helpers, which must be set up so that the other side reliably sees it.
**Simple:** A "ready" card at a hatch only helps if it is placed where the waiter actually looks, not left in the cook's pocket.

### thread-local storage (TLS, thread-local data)
**Meaning:** Variables of which every thread has its own copy, such as a scratch list for neighbor searches or a random generator per worker. Threads then need no lock, and results are combined afterwards if needed.
**Usage:** "Give each worker a thread-local scratch buffer so they stop fighting over one."
**Related:** false sharing, thread contention, worker thread, memory allocation
**Plain:** Each helper gets a private notepad instead of all sharing one.
**Simple:** Every painter has their own water jar, so no one waits to rinse a brush.

### time slicing (spreading work over frames)
**Meaning:** Doing a long task a little at a time, such as updating a tenth of the AI agents or building part of a map each frame, within a time budget. It works on the main thread and avoids hitches without threading.
**Usage:** "Time slice the visibility checks, 50 enemies per frame is plenty."
**Related:** coroutine, frame budget, staggered spawning, frame hitch
**Plain:** A big job is chopped into small pieces and done bit by bit, so the game never stalls.
**Simple:** Washing a few dishes during each commercial break instead of missing half the film.

### staggered spawning (spawn queue)
**Meaning:** Creating a large group of enemies, props or effects over several frames instead of all at once. Requests go into a queue and a few are processed per frame, which avoids a spike from instantiation and setup.
**Usage:** "The wave of 200 zombies freezes the frame, queue them and spawn five at a time."
**Related:** time slicing, object pooling, frame hitch, wave spawner
**Plain:** New things appear in small groups a split second apart, so the game doesn't choke.
**Simple:** Guests enter a party a few at a time rather than all squeezing through the door together.

### canceling background work (cancellation token)
**Meaning:** Telling running async tasks or threads that their result is no longer wanted, for example after a scene change. In C# a CancellationToken is passed along and checked by the task, which must stop itself.
**Usage:** "Cancel the token when the enemy is destroyed, or the task will try to move a dead object."
**Related:** asynchronous code, destroyed object reference, scene management, fire and forget
**Plain:** A polite stop signal for work that no longer matters. The task has to notice it and quit.
**Simple:** Texting the friend who went for snacks that the film is canceled, so they can turn back.

### fire and forget (unawaited async call)
**Meaning:** Starting an async task and never awaiting it. The caller can't tell when it finishes, and errors may pass unnoticed, so even deliberate cases such as sending analytics should log failures and respect object lifetime.
**Usage:** "The save is fire and forget, so nobody noticed it's been failing for a week."
**Related:** asynchronous code, async void pitfall, error handling, canceling background work
**Plain:** The game starts a task and never checks whether it worked.
**Simple:** Posting an important form without tracking: if it gets lost, you only find out much later.

### async void pitfall (Unity async void)
**Meaning:** In C#, a method declared async void can't be awaited, so callers can't know when it ends or catch its exceptions. In Unity, prefer returning Task or Awaitable and keep async void for event handlers that handle their own errors.
**Usage:** "Change that async void to async Task so we can await it and see the exception."
**Related:** fire and forget, asynchronous code, future and promise, coroutine
**Plain:** A kind of background instruction that gives back nothing to watch, so its failures are hard to catch.
**Simple:** Sending a helper off without a phone: you can't ask whether they're done or hear that something went wrong.

### future and promise (Task result)
**Meaning:** An object that stands for a value not yet ready, such as a generated path or a server reply. The game can await it or check each frame whether it has completed, while a promise is the side that supplies the value.
**Usage:** "Store the path task and read its result once it's completed, don't block on it."
**Related:** asynchronous code, blocking call, worker thread, AsyncOperation
**Plain:** A placeholder for an answer that will arrive later.
**Simple:** The numbered buzzer at a food stand: you hold it now and swap it for your meal when it rings.

### single-threaded engine API (main-thread-only API)
**Meaning:** Engine functions that may only be called from the main thread, such as most of Unity's scene object API. Calling them from a worker can raise errors, corrupt data or crash, so workers prepare data and the main thread applies it.
**Usage:** "You can't instantiate from that thread, just return the positions and spawn on the main one."
**Related:** main thread dispatch, thread safety, main thread check, worker thread
**Plain:** Many engine commands only work when the main part of the game gives them. API means the set of commands a program offers.
**Simple:** Many can suggest changes to a painting, but only one painter holds the brush.

### Thread class (Godot Thread)
**Meaning:** Godot's class for running a Callable on a separate thread, begun with start(). The script must call wait_to_finish() to clean it up, and node changes should be handed back to the main thread.
**Usage:** "Start a Thread for the terrain and call wait_to_finish in _exit_tree."
**Related:** WorkerThreadPool, Mutex, Semaphore class, call_deferred from threads
**Plain:** In the Godot engine, this is how you create a helper that runs one of your functions in the background.
**Simple:** You send an assistant off with one written task, and collect them when it's done before going home.

### WorkerThreadPool (Godot)
**Meaning:** A Godot singleton with shared worker threads. add_task runs a single Callable, add_group_task runs one many times with an index, and you wait for completion with the matching wait functions.
**Usage:** "Use add_group_task in WorkerThreadPool to process all the tiles across cores."
**Related:** Thread class, thread pool, parallel for, worker thread
**Plain:** Godot keeps a team of helpers ready, so you hand them tasks instead of hiring your own.
**Simple:** A shared pool of office staff: you drop off a stack of forms and whoever is free takes the next one.

### Semaphore class (Godot Semaphore)
**Meaning:** Godot's counter for signaling between threads. A worker calls wait() and sleeps until another thread calls post(), which is useful for a long-lived thread that handles requests as they arrive.
**Usage:** "The generator thread waits on the semaphore until we post a new chunk request."
**Related:** Thread class, Mutex, semaphore, producer-consumer pattern
**Plain:** A wake-up signal in Godot. One helper dozes until another gives it a nudge.
**Simple:** A doorbell for the night porter: they rest until it rings, deal with the visitor and sit down again.

### thread-safe scene tree access (Godot thread-safe APIs)
**Meaning:** In Godot, the active scene tree is not safe to change from other threads. Workers can prepare data or build nodes that are not yet in the tree, then add them with a deferred call on the main thread.
**Usage:** "Build the chunk node in the thread, but attach it with call_deferred."
**Related:** call_deferred from threads, Thread class, main thread, thread safety
**Plain:** Only the main part of a Godot game should change the objects currently in the world.
**Simple:** You can assemble a chair in the garage, but only the host moves it into the room where the party is going on.

### call_deferred from threads (call_deferred_thread_group, set_deferred hand-off)
**Meaning:** Using Godot's deferred calls so a function call or property change made in a worker runs later on the main thread. call_deferred_thread_group instead runs the call when the node's process thread group is processed, which may be on a sub-thread.
**Usage:** "The worker finishes the mesh and calls add_child through call_deferred."
**Related:** thread-safe scene tree access, thread groups in Godot, main thread dispatch, Thread class
**Plain:** A background helper leaves a note saying "do this", and it is carried out at a safe moment.
**Simple:** Instead of walking onto the stage mid-scene, you hand the prop to the stage manager to place at the next break.

### ResourceLoader threaded loading (load_threaded_request, load_threaded_get)
**Meaning:** Godot's way of loading resources in the background: load_threaded_request starts it, load_threaded_get_status reports progress and load_threaded_get returns the resource. Calling get before loading finishes blocks until it does.
**Usage:** "Request the next level early and poll the status to drive the loading bar."
**Related:** background loading, loading screen, PackedScene, blocking call
**Plain:** The game asks Godot to fetch a file quietly, checks how far it is, and picks it up when ready.
**Simple:** Ordering a parcel, following its tracking bar and collecting it once it arrives.

### thread groups in Godot (process_thread_group)
**Meaning:** A node property in Godot 4 that lets a branch of the scene tree run its processing on the main thread or on a sub-thread. Nodes in different groups must not access each other directly during processing.
**Usage:** "Put the crowd branch in a sub-thread process group and talk to it with deferred calls."
**Related:** call_deferred from threads, thread-safe scene tree access, _process, multithreading
**Plain:** A setting that gives one family of game objects its own helper to update it.
**Simple:** One teacher takes a group of children to another room. The groups work side by side and pass messages through the door.

### SynchronizationContext in Unity (UnitySynchronizationContext)
**Meaning:** The mechanism that makes C# code after an await resume on Unity's main thread when the await started there, so it can safely use scene objects. Using ConfigureAwait(false) gives up that guarantee.
**Usage:** "After the await you're back on the main thread thanks to Unity's synchronization context."
**Related:** asynchronous code, main thread dispatch, Task Parallel Library in games, single-threaded engine API
**Plain:** A behind-the-scenes rule that brings the program back to its main worker after it has waited for something.
**Simple:** However long the errand takes, the messenger returns to the same desk before carrying on with the paperwork.

### AsyncOperation (Unity LoadSceneAsync handle)
**Meaning:** The object Unity returns from background operations such as LoadSceneAsync, with progress, isDone and a completed event. With allowSceneActivation off, progress stops at 0.9 until you allow the scene to activate.
**Usage:** "The loading bar sticks at 90 percent because scene activation is still disabled."
**Related:** background loading, loading screen, scene management, coroutine
**Plain:** A progress ticket Unity gives you so you can see how far a background load has got.
**Simple:** The tracking page for a delivery: it shows how close the parcel is and tells you when it has arrived.

### IJobParallelFor (Unity parallel job)
**Meaning:** A Unity job interface whose Execute method is called once for each index, split into batches across worker threads. It works on unmanaged data in native containers and is often compiled with Burst.
**Usage:** "Move the boid update into an IJobParallelFor with a batch count of 32."
**Related:** job system, Burst compiler, NativeArray, batch size
**Plain:** A Unity template for doing the same small calculation on thousands of items, shared between processor cores.
**Simple:** A class of pupils each marks a few sheets from one numbered pile, all following the same answer key.

### NativeContainer safety system (Unity job safety checks)
**Meaning:** Editor checks in Unity that track which jobs read or write native containers and raise errors when jobs are scheduled or data is accessed in a way that could race. Marking data ReadOnly or adding a job dependency resolves typical reports.
**Usage:** "The safety system says two jobs write the same array, chain the second one on the first."
**Related:** NativeArray allocators, job dependency, race condition, IJobParallelFor
**Plain:** A built-in watchdog that warns when two background tasks could trample the same data.
**Simple:** A booking system refuses to give the same room to two meetings at once and tells you about the clash.

### NativeArray allocators (Temp, TempJob, Persistent)
**Meaning:** The choice of lifetime for Unity's native memory. Temp lasts at most a frame and can't be passed to jobs, TempJob is for short jobs and should be disposed within four frames, and Persistent lives until you call Dispose.
**Usage:** "Use TempJob for the raycast buffer and dispose it after completing the job."
**Related:** memory leak, NativeContainer safety system, IJobParallelFor, garbage collector
**Plain:** You tell Unity how long you need some memory. It isn't cleaned up like ordinary C# objects.
**Simple:** Renting a locker for an hour, a day or indefinitely. The long rental keeps costing until you hand back the key.

### FRunnable (FRunnableThread, Unreal)
**Meaning:** An Unreal Engine interface for code that runs on its own dedicated thread, with Init, Run, Stop and Exit methods. FRunnableThread creates the thread. It suits long-lived work such as listening on a connection, not many small tasks.
**Usage:** "The voice server listener is an FRunnable that loops until Stop sets the flag."
**Related:** AsyncTask and game thread hand-off, FCriticalSection, Unreal Tasks System, thread
**Plain:** The Unreal way to hire one permanent helper for a job that keeps going.
**Simple:** A night guard with a single round to walk all night, unlike temps who take one errand each.

### AsyncTask and game thread hand-off (AsyncTask, ENamedThreads::GameThread)
**Meaning:** An Unreal function that queues a lambda on a named thread, such as the game thread, or on background worker threads of the task graph. Background work commonly ends with AsyncTask on ENamedThreads::GameThread to update actors or UI safely.
**Usage:** "Parse the file in the background, then hop back with AsyncTask to spawn the actors."
**Related:** main thread dispatch, Unreal Tasks System, weak object pointer, FRunnable
**Plain:** In Unreal, a short instruction that says which worker should run a piece of code.
**Simple:** A runner fetches the results from the lab and hands them to the one person allowed to update the scoreboard.

### FNonAbandonableTask (FAsyncTask, FAutoDeleteAsyncTask, Unreal)
**Meaning:** A base class for Unreal tasks that define DoWork and run on a thread pool through FAsyncTask or FAutoDeleteAsyncTask. The first is kept so you can wait for it, the second deletes itself when done.
**Usage:** "Wrap the compression in an FAutoDeleteAsyncTask, we don't need to track it."
**Related:** thread pool, AsyncTask and game thread hand-off, fire and forget, Unreal Tasks System
**Plain:** A template in Unreal for handing one job to a team of background helpers and not letting it be dropped.
**Simple:** A laundry ticket: either you keep the stub to collect your shirts, or it's a donation you never pick up.

### Unreal Tasks System (UE::Tasks::Launch)
**Meaning:** Unreal Engine's API for launching small asynchronous tasks on worker threads with UE::Tasks::Launch, which returns a handle. Tasks can list other tasks as prerequisites, so they start in the right order.
**Usage:** "Launch the navmesh analysis as a task with the load task as its prerequisite."
**Related:** task graph, job dependency, worker thread, AsyncTask and game thread hand-off
**Plain:** A newer Unreal tool for sending work to background helpers and saying what has to finish first.
**Simple:** Sticky notes handed to a team, some marked "start only after the blue note is done".

### FCriticalSection (FScopeLock, Unreal)
**Meaning:** Unreal's mutex type, which one thread at a time can lock. FScopeLock locks it when created and unlocks it automatically at the end of the code block, including on early returns.
**Usage:** "Put an FScopeLock at the top of the function that adds to the shared array."
**Related:** mutex, critical section, deadlock, FRunnable
**Plain:** A lock in Unreal, plus a helper that remembers to unlock it for you.
**Simple:** A bathroom door that unlocks by itself when you leave, so nobody forgets and blocks it.

### latent action (Unreal Delay node, Blueprint delay)
**Meaning:** A Blueprint node that starts now and continues its output later while the game carries on, such as Delay or Async Load Asset. It doesn't by itself run your logic on another thread, and it can't be used inside ordinary functions.
**Usage:** "Delay won't work in that function, move the logic to the event graph."
**Related:** Blueprint, event graph, asynchronous code, timer
**Plain:** A step in Unreal's visual scripting that says "carry on here later" without freezing the game.
**Simple:** Setting a kitchen timer and doing other things until it beeps, then continuing the recipe.

### Task Parallel Library in games (Task.Run, Parallel.For)
**Meaning:** .NET's tools for background and parallel work, usable in Unity and Godot C# for plain calculations. Code run this way must not call main-thread-only engine APIs, and web builds may not support the extra threads.
**Usage:** "Task.Run the map generation and only create the tiles after the await."
**Related:** asynchronous code, single-threaded engine API, parallel for, SynchronizationContext in Unity
**Plain:** Ready-made C# tools for giving calculations to background helpers.
**Simple:** An accountant can total the figures in another room, but shouldn't rearrange the shop shelves from there.

### thread sanitizer (TSan)
**Meaning:** A compiler instrumentation tool that watches memory accesses during a run and reports data races with both call stacks. It slows the game considerably and only finds races in code paths that actually execute.
**Usage:** "Run a TSan build through a level load, it should point at the race."
**Related:** race condition, address sanitizer, call stack, profiler
**Plain:** A test tool that catches helpers touching the same data without taking turns.
**Simple:** A referee with slow-motion cameras: play gets sluggish, but every collision on the filmed pitch is spotted.

### main thread check (IsInGameThread, is_main_thread)
**Meaning:** Asking whether code is currently running on the main or game thread, with IsInGameThread() in Unreal or a comparison of thread IDs in other engines. It is often used in assertions that catch unsafe calls early.
**Usage:** "Add a check for IsInGameThread at the top, someone keeps calling this from a worker."
**Related:** single-threaded engine API, assertion, main thread dispatch, thread safety
**Plain:** The code asks "am I the main worker?" before doing something only that worker may do.
**Simple:** A staff badge check at the door of the cash room.

### SharedArrayBuffer in web games (cross-origin isolation, web thread support)
**Meaning:** A browser object for memory shared between threads, which exported games need for real multithreading. Browsers allow it only on cross-origin isolated pages, set up with the COOP and COEP HTTP headers on the server.
**Usage:** "The web build shows a black screen because the host doesn't send the isolation headers."
**Related:** web export, Web Worker in games, WebAssembly, HTTP headers
**Plain:** For a browser game to use several threads, the website hosting it has to switch on extra security settings.
**Simple:** A shared workshop key is only handed out if the building first locks its doors to strangers.

### Web Worker in games (browser worker thread)
**Meaning:** A browser thread running JavaScript apart from the page, used in web games for physics, terrain or pathfinding. It can't touch the DOM and normally exchanges data with the main thread by messages.
**Usage:** "Move pathfinding into a Web Worker so the canvas keeps animating smoothly."
**Related:** SharedArrayBuffer in web games, main thread, OffscreenCanvas, asynchronous code
**Plain:** A helper the web browser runs in the background so a browser game stays responsive.
**Simple:** A colleague in the next room who gets questions on slips of paper and sends answers back the same way.

### RenderingServer thread model (Godot separate rendering thread)
**Meaning:** A Godot project setting that controls whether rendering commands run on the main thread or a separate one. A separate thread can ease CPU load, but it should be tested carefully since its stability depends on the engine version and project.
**Usage:** "Try the separate rendering thread setting and profile it before we keep it."
**Related:** render thread, RenderingServer, draw call, thread safety
**Plain:** A switch in Godot that lets the drawing work happen beside the game's thinking instead of after it.
**Simple:** One person decides what the picture shows while a second one paints it, so neither has to do both jobs.
