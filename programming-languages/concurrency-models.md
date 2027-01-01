### data race (data race)
**Meaning:** Two unsynchronized accesses to the same memory location, at least one a write, executing concurrently.
**Usage:** "ThreadSanitizer reported a data race on the shared counter between the worker and main thread."
**Related:** race condition, happens-before, critical section, lock-free
**Plain:** A bug where two parts of a program running at the same time touch the same piece of memory without coordinating, and at least one of them changes it.
**Simple:** Two people edit the same cell in a spreadsheet at the same moment, and one person's number silently overwrites the other's.

### race condition (race condition)
**Meaning:** Behavior that depends on the relative timing or interleaving of concurrent operations; often stems from unsynchronized shared-state access.
**Usage:** "The race condition only manifests under heavy load when thread scheduling shifts."
**Related:** data race, happens-before, critical section, lock-free
**Plain:** A bug where the result depends on the exact timing or order of things happening at the same time, often because they share data without coordinating.
**Simple:** Two friends both see the last concert ticket available and both tap Buy. Who gets it depends on who was a split second faster.

### atomic operation (atomic)
**Meaning:** A indivisible read-modify-write operation on shared memory that cannot be interleaved with other atomics; guarantees linearization.
**Usage:** "Compare-and-swap atomically updates the flag and returns its old value."
**Related:** lock-free, compare-and-swap, memory ordering, happens-before
**Plain:** An operation on shared memory that happens all at once, so no other such operation can slip in halfway through, for example reading a value and updating it in one step.
**Simple:** A turnstile counts each person fully before the next can push through, so two people can never be counted as one.

### compare-and-swap (CAS)
**Meaning:** An atomic instruction that reads the memory word, compares it to an expected value, and writes a new value if they match; used to implement lock-free structures.
**Usage:** "CAS loop retries until the counter's expected value matches the current one."
**Related:** atomic operation, lock-free, compare-and-swap, memory ordering
**Plain:** A single instruction that checks whether a memory value still equals what you expected and, only if it does, replaces it with a new value. It helps build structures without locks.
**Simple:** You change a shared shopping list item from "milk" to "bread" only if it still says "milk"; if someone changed it, you look again and retry.

### lock-free (lock-free)
**Meaning:** An algorithm that ensures at least one thread makes progress without using mutual-exclusion locks; often uses atomic operations.
**Usage:** "A lock-free stack allows push and pop without a global mutex."
**Related:** atomic operation, lock, wait-free, obstruction-free
**Plain:** A way of writing code shared by many threads (separate lines of work in a program) without locks, so at least one thread always keeps making progress.
**Simple:** At a buffet with no queue, people may bump hands, but someone always gets food, so the line never freezes.

### wait-free (wait-free)
**Meaning:** Every thread completes its operation in a finite number of its own steps, regardless of the speed of other threads; stricter than lock-free.
**Usage:** "Wait-free queues guarantee that every enqueue finishes in a bounded number of steps."
**Related:** lock-free, obstruction-free, atomic, finite steps
**Plain:** A stronger guarantee than lock-free: every thread (line of work in a program) finishes its operation in a limited number of its own steps, no matter how slow others are.
**Simple:** Every shopper at the self-checkout finishes in a set number of scans, even if the person next to them is very slow.

### critical section (critical section)
**Meaning:** A code segment that accesses shared resources and must not be executed by more than one thread simultaneously; protected by a lock or mutex.
**Usage:** "The EnterCriticalSection/LeaveCriticalSection pair guards the shared buffer."
**Related:** mutex, lock, lock-free, thread safety
**Plain:** A piece of code that uses something shared and must only be run by one thread (line of work in a program) at a time, usually protected by a lock.
**Simple:** Only one person may use the single bathroom at a time; the others wait outside until the door unlocks.

### mutex (mutex)
**Meaning:** A synchronization primitive that provides mutual exclusion; only one thread can hold the lock at a time.
**Usage:** "Wrap the shared queue in a mutex to prevent concurrent push/pop corruption."
**Related:** critical section, spinlock, semaphore, deadlock
**Plain:** A lock that only one thread (line of work in a program) can hold at a time. Others wanting the shared thing must wait until it is released.
**Simple:** A talking stick in a meeting: only the person holding it may speak, and others wait for it to be passed.

### spinlock (spinlock)
**Meaning:** A mutex that causes the waiting thread to loop (spin) repeatedly checking if the lock is available; efficient for very short critical sections.
**Usage:** "A spinlock is used for the ring buffer's head index because critical sections are microseconds-long."
**Related:** mutex, lock, critical section, atomic
**Plain:** A lock where a waiting thread (line of work in a program) keeps checking again and again until the lock is free, instead of sleeping. It suits very short waits.
**Simple:** You stand at the microwave, tapping your foot and checking every second, because your friend's popcorn is almost done.

### semaphore (semaphore)
**Meaning:** A counter-based synchronization object that controls access to a resource pool; can permit multiple concurrent holders.
**Usage:** "A counting semaphore limits the connection pool to eight simultaneous sessions."
**Related:** mutex, lock, critical section, signaling
**Plain:** A counter that controls how many threads (lines of work in a program) may use a group of shared resources at once, allowing more than one holder.
**Simple:** A parking lot sign shows free spaces. Cars enter while the count is above zero; when it hits zero, the next car waits.

### condition variable (condvar)
**Meaning:** A synchronization primitive that allows threads to wait for a particular condition to become true, atomically releasing the associated mutex.
**Usage:** "Producers signal the condition variable after pushing items; consumers wait on it."
**Related:** mutex, lock, wait, broadcast
**Plain:** A tool that lets a thread (line of work in a program) sleep until some condition becomes true, releasing its lock while it waits so others can make that condition happen.
**Simple:** A diner leaves the counter and sits down until the cook rings the bell that the order is ready.

### thread pool (thread pool)
**Meaning:** A pool of pre-created worker threads that execute submitted tasks; avoids the overhead of per-task thread creation.
**Usage:** "The async task runner uses a fixed-size thread pool to execute coroutines."
**Related:** worker thread, async/await, executor, task scheduler
**Plain:** A group of threads (lines of work in a program) created ahead of time that take submitted tasks and run them, avoiding the cost of starting a new thread for every task.
**Simple:** A restaurant keeps five waiters on shift; each new table goes to whoever is free instead of hiring someone new.

### actor model (actor model)
**Meaning:** Concurrency model where independent actors communicate via immutable messages; each actor has local state, behavior, and a mailbox.
**Usage:** "Akka.NET actors communicate only through message passing, never shared mutable state."
**Related:** message passing, mailbox, isolation, CSP
**Plain:** A way of organizing a program as independent actors, each with its own private data and an inbox. They never share data directly and only communicate by sending messages.
**Simple:** Office workers each have their own desk and inbox. They never grab each other's papers; they just leave notes in inboxes.

### CSP (communicating sequential processes)
**Meaning:** A concurrency model based on synchronous or asynchronous communication through channels; processes synchronize on sends and receives.
**Usage:** "Go's channels implement CSP-style communication between goroutines."
**Related:** channel, select, goroutine, message passing
**Plain:** A way of designing programs as separate processes that talk only by passing messages through channels, coordinating when they send and receive.
**Simple:** Two kids pass notes through a tube between their rooms, and each waits for the note before doing the next step.

### channel (channel)
**Meaning:** A conduit for message passing between concurrent processes or goroutines; can be buffered or unbuffered.
**Usage:** "Send the result through the channel and the main goroutine receives it."
**Related:** CSP, goroutine, select, send
**Plain:** A pipe that parts of a program running at the same time use to send messages to each other. It can hold several waiting messages or none.
**Simple:** One kid drops marbles into a tube; another kid at the far end catches them one by one.

### goroutine (goroutine)
**Meaning:** A lightweight user-space thread managed by the Go runtime; thousands can run concurrently.
**Usage:** "Launch the HTTP fetch as a goroutine and continue processing other requests."
**Related:** thread, coroutine, channel, scheduler
**Plain:** A very lightweight thread (line of work in a program) managed by the Go language itself rather than the operating system, so thousands can run at once.
**Simple:** A juggler keeps hundreds of tiny paper balls in the air, far easier than juggling a few heavy bowling balls.

### structured concurrency (structured concurrency)
**Meaning:** A paradigm where concurrency is organized into nested, scoped tasks with a parent-child hierarchy; child tasks are cancelled when the parent exits.
**Usage:** "Structured concurrency ensures all child coroutines are cancelled when the parent scope exits."
**Related:** coroutine, task, supervisor, scope
**Plain:** A way of organizing tasks that run at the same time into a parent-and-children tree. When a parent task ends, its unfinished child tasks are cancelled.
**Simple:** A teacher ends a field trip, and every student group still out exploring is called back to the bus too.

### async/await internals (async/await)
**Meaning:** Syntactic sugar for state machines that suspend and resume coroutine execution at await points; implemented via callbacks or continuations.
**Usage:** "The compiler transforms async function into a state machine that resumes via a continuation."
**Related:** coroutine, future, promise, event loop
**Plain:** Async/await is shorthand the language turns into a step-by-step record of progress. The function pauses at each await and later resumes from that exact spot.
**Simple:** You put a bookmark in a novel while waiting for the kettle, then pick up reading from the same page when it boils.

### thread (thread)
**Meaning:** OS-level unit of execution with its own stack and scheduling priority; the heaviest concurrency primitive.
**Usage:** "Create a new thread to perform the long-running I/O operation without blocking the main thread."
**Related:** process, goroutine, coroutine, scheduler
**Plain:** A line of work inside a program, managed by the operating system, with its own memory for tracking calls and its own turn on the processor. Threads cost more to create than lighter alternatives.
**Simple:** A kitchen hires a separate cook to bake the bread so the head cook can keep making salads at the same time.

### false sharing (false sharing)
**Meaning:** A performance degradation scenario where threads on different cores modify variables that reside on the same cache line, causing unnecessary coherence traffic.
**Usage:** "Padding the struct to 64 bytes eliminates false sharing between the two worker threads."
**Related:** cache line, memory ordering, contention, false positive
**Plain:** A slowdown where threads on different processor cores change separate variables that happen to sit in the same small block of memory, forcing the cores to keep resyncing it.
**Simple:** Two roommates write on different lines of one shared notepad, but must keep passing it back and forth, so both write slowly.

### lock contention (lock contention)
**Meaning:** Multiple threads repeatedly waiting for the same lock, causing serialized execution and reduced parallelism.
**Usage:** "High lock contention on the global mutex limited scalability to four cores."
**Related:** mutex, spinlock, critical section, scalability
**Plain:** When many threads (lines of work in a program) keep waiting for the same lock, so they end up running one after another instead of in parallel.
**Simple:** Ten people share one pen to sign forms, so they stand in line even though they each have their own form.

### lock starvation (lock starvation)
**Meaning:** A situation where a thread is perpetually denied a lock because other threads keep acquiring it; fairness policies can mitigate this.
**Usage:** "FIFO mutex prevents lock starvation by granting access in arrival order."
**Related:** mutex, priority inversion, lock contention, deadlock
**Plain:** When one thread (line of work in a program) never gets a lock because others keep grabbing it first. Fair ordering rules can help prevent it.
**Simple:** At a crowded bar, the quiet person keeps getting skipped while louder people get served first, again and again.

### thread sanitizer (TSan)
**Meaning:** A dynamic analysis tool that detects data races, lock misuse, and other concurrency bugs at runtime.
**Usage:** "Run the test suite under ThreadSanitizer to find the hidden data race."
**Related:** data race, race condition, happens-before, lock
**Plain:** A tool that watches a program while it runs and reports bugs from things happening at the same time, such as unsafe shared data or misused locks.
**Simple:** A referee watches two kids playing with one toy and blows the whistle the moment both grab it at once.

### cancellation token (cooperative cancellation)
**Meaning:** A shared object or signal passed to asynchronous work that it checks to stop early when the caller no longer needs the result. Cancellation is cooperative: the work must poll the token or pass it on, as with CancellationToken in .NET or AbortSignal in JavaScript.
**Usage:** "Pass the cancellation token into the HTTP call so a closed page stops the request."
**Related:** async/await, timeout, job cancellation, structured concurrency
**Plain:** A signal handed to a running task so that, if the result is no longer wanted, the task notices and stops itself.
**Simple:** A 'stop' card given to a cook; they glance at it between steps and quit if you've left the restaurant.

### fork-join (fork/join parallelism)
**Meaning:** A parallel pattern that splits a task into subtasks run concurrently (fork) and then waits for all of them to finish and combines their results (join), often recursively. Java's ForkJoinPool and parallel divide-and-conquer algorithms use it.
**Usage:** "Use fork-join for the image filter: split into tiles, process in parallel, then merge."
**Related:** divide and conquer, work stealing, thread pool, parallelism
**Plain:** Splitting a big job into pieces that run at the same time, then waiting for all pieces and combining the results.
**Simple:** A teacher splits a stack of exams among four helpers, waits for all to finish, then adds up the scores.

### GIL (global interpreter lock)
**Meaning:** A lock in some interpreters, notably CPython and Ruby's MRI, that lets only one thread execute interpreter code at a time. It simplifies memory management but prevents CPU-bound threads from running in parallel; CPython now offers an optional free-threaded build without it.
**Usage:** "Threads won't speed up this number crunching because of the GIL; use multiprocessing."
**Related:** Python, threading, multiprocessing, mutex (mutex)
**Plain:** A rule inside some programming language engines that only one task can run the engine's code at any moment, even on multi-core machines.
**Simple:** A kitchen with many cooks but only one knife: they can take turns, but never chop at the same time.

### green thread (user-space thread)
**Meaning:** A thread scheduled by a language runtime or library in user space instead of by the operating system, so many can be multiplexed onto few OS threads cheaply. Goroutines, Erlang processes and Java virtual threads are modern forms.
**Usage:** "Java virtual threads are green threads, so blocking calls no longer tie up an OS thread each."
**Related:** goroutine (goroutine), virtual thread, coroutine, M:N threading
**Plain:** A lightweight task managed by the program itself rather than the computer's operating system, so thousands can run cheaply.
**Simple:** A restaurant where one waiter juggles many tables, instead of hiring one waiter per table.

### shared-memory concurrency
**Meaning:** A concurrency model where threads communicate by reading and writing the same memory, coordinating with locks, atomics and memory barriers. It is fast but prone to data races and deadlocks, contrasting with message passing.
**Usage:** "Shared-memory concurrency is fine here, but every access to the cache map must hold the lock."
**Related:** message passing, data race, mutex (mutex), atomic operation
**Plain:** Several tasks run at once and share the same stored data, so they must take turns carefully to avoid overwriting each other.
**Simple:** Roommates sharing one whiteboard: fast to communicate, but two people writing at once makes a mess.

### software transactional memory (STM)
**Meaning:** A concurrency control mechanism where groups of memory reads and writes run as atomic transactions; conflicting transactions are detected and retried instead of using locks. Clojure and Haskell provide it as a composable alternative to manual locking.
**Usage:** "With STM the two account updates commit together or retry, and there's no lock ordering to get wrong."
**Related:** transaction, optimistic concurrency control, shared-memory concurrency, deadlock
**Plain:** A way for simultaneous tasks to change shared data in all-or-nothing batches, automatically redoing a batch if another task got in the way.
**Simple:** Editing a shared document draft: if someone saved first, your edit is rejected and you redo it on the new version.

### function coloring (colored functions)
**Meaning:** The split that async/await creates between synchronous and asynchronous functions: an async function can only be awaited from another async one, so the async marker spreads up the call chain. Go's goroutines and Java's virtual threads avoid it by letting ordinary blocking code yield.
**Usage:** "Making this one lookup async turned forty callers async too, which is function coloring at its worst."
**Related:** async/await, green thread, virtual threads, coroutine
**Plain:** In some languages, waiting code and normal code are separate kinds. Turning one piece into waiting code forces everything that uses it to change too.
**Simple:** One red sock in the white wash: soon everything it touches is pink.

### event loop starvation (blocking the event loop)
**Meaning:** A failure in single-threaded async runtimes in which long synchronous work keeps the event loop from running other callbacks, timers and I/O. One slow function then delays every connection; the fix is to split the work or move it to a worker thread.
**Usage:** "Parsing that 80 MB file is blocking the event loop, so health checks time out while it runs."
**Related:** Event loop, async/await, thread pool, asyncio
**Plain:** One slow task holds up everything else because there is only one worker handling all of them.
**Simple:** A single cashier chatting with one customer while the whole queue waits.

### multithreading (multi-threading)
**Meaning:** Running several threads inside one program so that pieces of work overlap on one core or run in parallel on several. The threads share the program's memory, which makes passing data cheap and also makes unprotected access to it a source of bugs.
**Usage:** "We added multithreading to the image converter, and now it uses all the cores instead of one."
**Related:** concurrency, parallelism, thread safety, thread synchronization
**Plain:** One program does several jobs side by side. Each line of work is called a thread, and all of them can reach the same data.
**Simple:** Several painters work on one house. They finish sooner, but they have to agree who uses the only ladder.

### concurrency
**Meaning:** Structuring a program as several tasks whose lifetimes overlap, so each can make progress without waiting for the others to finish. It can be done with threads, an event loop or coroutines, and it does not require more than one CPU core.
**Usage:** "This is a concurrency problem, not a speed problem. We need to handle a thousand open connections at once."
**Related:** parallelism, event loop, coroutine, multithreading
**Plain:** A program has several jobs in progress at the same time. It may switch between them quickly rather than truly doing them all at once.
**Simple:** One chess player plays ten boards, making a move and walking to the next while each opponent thinks.

### parallelism
**Meaning:** Executing two or more pieces of work at the same instant on separate cores or processors. In a program it is used to finish a computation sooner, and the gain depends on how well the work splits into independent parts.
**Usage:** "We get real parallelism here because each thread runs on its own core and touches its own slice of the array."
**Related:** concurrency, data parallelism, task parallelism, Amdahl's law
**Plain:** Several calculations really happen at the same moment on different parts of the processor, so the whole job is done sooner.
**Simple:** Four checkout lanes are open and four customers are being served right now, not one cashier jumping between them.

### process
**Meaning:** A running program with its own memory space and at least one thread. Unlike threads, processes do not share memory by default, so they exchange data through pipes, sockets or shared memory, and a crash in one usually leaves the others running.
**Usage:** "We run the plugin in a separate process, so a crash there doesn't take the editor down with it."
**Related:** multithreading, message passing, context switch, graceful shutdown
**Plain:** A process is a program while it is running. Each one gets its own private memory and cannot simply look into another's.
**Simple:** Two households in separate apartments. Each has its own fridge, and to share food someone has to carry it across.

### main thread
**Meaning:** The thread on which a program starts running. In many UI frameworks it is the only thread allowed to change the interface, so long work must run elsewhere and send its results back.
**Usage:** "Don't parse that file on the main thread or the whole window stops responding."
**Related:** worker thread (background thread), event loop, thread affinity, blocking call (blocking)
**Plain:** The first line of work in a program. It usually draws the window and reacts to clicks, so keeping it busy makes the program seem stuck.
**Simple:** A receptionist who also has to carry boxes cannot answer the phone until the boxes are moved.

### worker thread (background thread)
**Meaning:** An additional thread that takes slow or heavy work, such as file processing or network calls, off the main thread. It typically reports results back through a queue, a future or a callback instead of changing shared objects directly.
**Usage:** "Hand the export to a worker thread and update the progress bar from the main thread."
**Related:** main thread, thread safety (thread-safe), producer-consumer pattern, blocking queue (concurrent queue)
**Plain:** A helper inside a program that does slow jobs out of sight, so you can keep using the program meanwhile.
**Simple:** You keep writing an email while your phone uploads the photos in the background.

### daemon thread
**Meaning:** A background thread that does not keep the program alive. When all other threads have finished, the runtime exits and the daemon thread is stopped abruptly, possibly in the middle of its work.
**Usage:** "The log flusher is a daemon thread, so the last lines can get lost when the program exits."
**Related:** worker thread (background thread), graceful shutdown, thread join (join)
**Plain:** A helper that the program does not wait for. When the main work ends, the helper is cut off wherever it is.
**Simple:** The shop's background music stops mid-song when the last person locks up. Nobody stays behind to let it finish.

### thread join (join)
**Meaning:** An operation that makes the calling thread wait until another thread has finished. It is used to collect results safely and to make sure background work is done before the program continues or exits.
**Usage:** "Join all the workers before you read the totals, otherwise some of them are still adding to it."
**Related:** daemon thread, countdown latch (latch), thread synchronization (synchronization)
**Plain:** One part of a program stops and waits for another part to finish before carrying on.
**Simple:** On a hike, you wait at the fork until your friend catches up, then you both go on.

### thread safety (thread-safe)
**Meaning:** The property that a function, object or library behaves correctly when several threads use it at the same time, without extra coordination by the caller. It is achieved through locks, atomic operations, immutability or by not sharing state at all.
**Usage:** "Check whether that date formatter is thread-safe before you share one instance across requests."
**Related:** race condition, std::atomic, thread confinement, concurrent collection (concurrent hash map)
**Plain:** Code is thread-safe when many parts of a program can use it at the same moment without mixing up its data.
**Simple:** A ticket machine that hands out one number per press stays correct even when a whole crowd is pressing.

### deadlock
**Meaning:** A state in which two or more threads wait for each other forever, typically because each holds a lock the other needs. The affected threads stop without any error message, so it often shows up as a program that hangs.
**Usage:** "It's a deadlock: one thread holds the account lock and wants the log lock, and the other has them the other way round."
**Related:** lock ordering (lock hierarchy), deadlock detection, thread dump, livelock
**Plain:** Two parts of a program each wait for something the other one has. Neither gives way, so both stay stuck.
**Simple:** Two cars meet on a narrow bridge, each waiting for the other to back up. Neither ever moves.

### livelock
**Meaning:** A situation where threads keep changing state in response to each other but none makes progress. Unlike a deadlock they are still running and using CPU, often because each backs off and retries in the same rhythm.
**Usage:** "Both workers release and grab again at the same moment, so it's a livelock. Add a random delay to the retry."
**Related:** deadlock, thread starvation (thread pool exhaustion), busy waiting (spinning)
**Plain:** Parts of a program are busy reacting to each other but nothing gets finished.
**Simple:** Two people in a corridor both step left, then both step right, again and again, and neither gets past.

### lock ordering (lock hierarchy)
**Meaning:** A rule that all code takes multiple locks in one agreed order, such as by account ID or by layer. Because no thread can then hold a later lock while waiting for an earlier one, circular waits between those locks cannot form.
**Usage:** "Always lock the account with the smaller ID first, that's our lock ordering for transfers."
**Related:** deadlock, lock granularity (coarse-grained vs fine-grained locking), std::mutex and lock_guard (scoped_lock, unique_lock)
**Plain:** Everyone who needs two locks picks them up in the same order, so two parts of a program never end up blocking each other.
**Simple:** The house rule is broom first, then dustpan. Nobody can be holding the dustpan while waiting for the broom.

### reentrant lock (recursive mutex)
**Meaning:** A lock that the thread already holding it can acquire again without blocking. It counts the acquisitions and is only free once the thread has released it the same number of times.
**Usage:** "The public method locks and then calls another public method, so we need a reentrant lock or we block ourselves."
**Related:** monitor (monitor object), deadlock, synchronized keyword
**Plain:** A lock that does not shut out its own owner. The same part of a program can lock it twice and must then unlock it twice.
**Simple:** You are already inside your apartment, so walking from the hall into the kitchen does not require someone else to let you in.

### reader-writer starvation
**Meaning:** A problem with read-write locks where one side waits indefinitely because the other keeps getting in. A steady stream of readers can keep a writer out, and a lock that favors writers can do the same to readers.
**Usage:** "The config reload never happens under load, that's writer starvation on the read-write lock."
**Related:** thread starvation (thread pool exhaustion), lock granularity (coarse-grained vs fine-grained locking), thread synchronization (synchronization)
**Plain:** Some parts of a program only look at data and others change it. If one group never pauses, the other never gets a turn.
**Simple:** A cleaner waits to mop a room, but new visitors keep arriving before the last ones leave.

### lock granularity (coarse-grained vs fine-grained locking)
**Meaning:** How much data a single lock protects. Coarse-grained locking uses few locks and is easy to reason about but makes threads queue, while fine-grained locking allows more parallel work at the price of complexity, overhead and more chances for deadlock.
**Usage:** "One lock for the whole cache is too coarse, let's lock per bucket."
**Related:** lock ordering (lock hierarchy), deadlock, concurrent collection (concurrent hash map)
**Plain:** It is the choice between one big lock for everything and many small locks for separate parts.
**Simple:** Locking the whole filing room for one folder makes everyone wait. Locking only one drawer lets others use the rest.

### monitor (monitor object)
**Meaning:** An object that combines a mutual exclusion lock with the ability to wait for a condition and be woken when it changes. Only one thread runs its protected code at a time, and Java builds this into every object through synchronized, wait and notify.
**Usage:** "Make the buffer a monitor: synchronized methods, wait while it's empty, notifyAll after adding."
**Related:** synchronized keyword, notify and notifyAll (signal, broadcast), spurious wakeup
**Plain:** An object that lets only one part of a program work with it at a time, and lets others wait inside until things change.
**Simple:** A doctor's practice with one consulting room and a waiting area. Patients wait until called, and only one is treated at once.

### double-checked locking
**Meaning:** A lazy initialization idiom that checks whether a value exists, takes a lock only if it doesn't, and checks again inside. It is only correct when the shared reference is published with proper memory ordering, such as volatile in Java or an atomic in C++.
**Usage:** "Your double-checked locking is broken without volatile, another thread can see a half-built object."
**Related:** visibility (memory visibility), Java memory model (JMM), std::atomic
**Plain:** A trick for creating something only once while avoiding the lock on later uses. It needs care, or another part of the program may see it unfinished.
**Simple:** You peek whether the coffee is made. If not, you take the pot, look once more, and only then brew.

### event loop
**Meaning:** A loop, usually on a single thread, that takes ready events, timers and callbacks from a queue and runs them one after another. Async features in many runtimes are built on it, so one long-running callback delays everything else.
**Usage:** "That synchronous file read blocks the event loop, and every request stalls behind it."
**Related:** non-blocking, single-threaded, coroutine, async runtime
**Plain:** A program keeps a to-do list of things that are ready and handles them one at a time, over and over.
**Simple:** A host at a party keeps glancing around: refill a glass, open the door, take out the pizza, then look again.

### coroutine
**Meaning:** A function that can pause partway through, hand control back and later resume where it left off with its local state intact. Languages use coroutines to build generators and async code without dedicating a thread to every waiting operation.
**Usage:** "Each download is a coroutine, so thousands of them can wait on the network with only a few threads."
**Related:** suspension point, stackful vs stackless coroutine, async runtime, cooperative scheduling (cooperative multitasking)
**Plain:** A piece of code that can take a break in the middle and continue later exactly where it stopped.
**Simple:** You put a bookmark in a novel, cook dinner, and then carry on from that page.

### stackful vs stackless coroutine
**Meaning:** A stackful coroutine has its own call stack and can suspend from deep inside nested calls. A stackless coroutine is compiled into a state object holding its locals and can only suspend in its own body, which uses less memory but requires async functions all the way up.
**Usage:** "These coroutines are stackless, so you can't await inside a plain helper function."
**Related:** coroutine, suspension point, M:N threading, C++20 coroutines (co_await, co_yield, co_return)
**Plain:** Two ways to remember where paused code stopped. One keeps the whole chain of calls, the other only a small note for one function.
**Simple:** One traveler leaves the entire desk as it is for later. The other writes the next step on a sticky note and clears the desk.

### suspension point
**Meaning:** A place in a coroutine, such as an await or yield, where it may pause and let other work run. Between two suspension points a single-threaded runtime will not switch away, while anything read before one may have changed after it.
**Usage:** "There's a suspension point between the balance check and the update, so another request can slip in."
**Related:** coroutine, check-then-act (TOCTOU race), cooperative scheduling (cooperative multitasking)
**Plain:** A marked spot in the code where it can pause and let something else go ahead.
**Simple:** In a board game you may only be interrupted at the end of your turn, and the board can look different when play returns.

### task (async task)
**Meaning:** A unit of asynchronous work that a runtime schedules, usually created from a coroutine or function and represented by a handle. You can await its result or cancel it, and many tasks can share a few threads.
**Usage:** "Start both requests as tasks first, then await them, so they run concurrently."
**Related:** async runtime, executor, promise chaining, fire and forget
**Plain:** One job handed to the program to work on, with a ticket you can use later to get the result.
**Simple:** You drop off clothes at the cleaner, take a slip, and collect them with that slip when they are ready.

### executor
**Meaning:** A component that accepts submitted tasks and decides on which thread and when they run, such as a fixed pool or a single-thread queue. It separates describing work from managing the threads that do it.
**Usage:** "Pass a dedicated executor for the blocking database calls so they don't eat the shared pool."
**Related:** ExecutorService, scheduler (task scheduler), task (async task), thread starvation (thread pool exhaustion)
**Plain:** The part of a program that takes jobs and chooses who works on them and when.
**Simple:** A dispatcher at a courier firm receives parcels and decides which driver takes each one.

### async runtime
**Meaning:** The library or language component that drives asynchronous code: it polls or resumes tasks, waits for I/O and timers, and assigns work to threads. Some languages ship one built in, while others such as Rust leave the choice to a library.
**Usage:** "These two libraries expect different async runtimes, so you can't just mix them."
**Related:** event loop, executor, task (async task), non-blocking
**Plain:** The engine behind waiting code. It keeps track of which paused jobs can continue and runs them.
**Simple:** A stage manager watches who is ready and cues each performer, so nobody stands on stage just waiting.

### scheduler (task scheduler)
**Meaning:** The part of a runtime or operating system that picks which thread, goroutine or task runs next and where. Its policy affects latency, fairness and throughput, and programs can rarely rely on a particular execution order.
**Usage:** "The test assumes the first goroutine runs first, but the scheduler makes no such promise."
**Related:** executor, preemption (preemptive scheduling), work stealing, context switch
**Plain:** The referee that decides which waiting job gets the processor next.
**Simple:** An air traffic controller decides which plane may use the runway now and which keeps circling.

### preemption (preemptive scheduling)
**Meaning:** The scheduler interrupting a running thread or task, without its cooperation, so another can run. It stops one busy loop from hogging a core, but it also means a switch can happen between almost any two instructions.
**Usage:** "Don't assume that increment is safe, the thread can be preempted right between the read and the write."
**Related:** cooperative scheduling (cooperative multitasking), context switch, scheduler (task scheduler), race condition
**Plain:** The system can pause a running job at almost any moment to give another one a turn.
**Simple:** A debate moderator cuts off a speaker when their minutes are up, even mid-sentence.

### cooperative scheduling (cooperative multitasking)
**Meaning:** Scheduling in which a task keeps running until it yields, awaits or finishes on its own. Switches happen only at known points, which simplifies shared state, but one task that never gives up control stalls all others on that thread.
**Usage:** "That hashing loop never awaits, and with cooperative scheduling nothing else gets to run."
**Related:** suspension point, coroutine, preemption (preemptive scheduling), event loop
**Plain:** Each job decides for itself when to let others have a turn. A job that never does blocks everyone.
**Simple:** People share one microphone and pass it on when done. One endless talker means nobody else speaks.

### context switch
**Meaning:** Saving the state of one thread or task and loading that of another so a core can run it. Thread switches done by the operating system cost far more than switching coroutines in user space, partly because they disturb CPU caches.
**Usage:** "With two thousand threads we spend more time on context switches than on real work."
**Related:** scheduler (task scheduler), oversubscription, M:N threading, coroutine
**Plain:** The processor puts one job aside, noting where it was, and picks up another. The change itself takes a little time.
**Simple:** A tutor switching between two students needs a moment to remember where each one was.

### work stealing
**Meaning:** A scheduling technique in which each worker thread has its own task queue and, when it runs out, takes tasks from another worker's queue. It balances uneven workloads with little contention and is common in fork-join pools and async runtimes.
**Usage:** "Some subtrees are much bigger than others, but work stealing evens it out."
**Related:** scheduler (task scheduler), task parallelism, executor
**Plain:** A helper with nothing left to do takes jobs from the pile of a busier one.
**Simple:** A fruit picker who finishes their row walks over and starts from the far end of a colleague's row.

### M:N threading
**Meaning:** A model where a runtime multiplexes many lightweight user-level threads onto a smaller number of operating system threads. Goroutines and Java virtual threads work this way, so very large numbers of waiting tasks stay cheap.
**Usage:** "With M:N threading you can give each connection its own goroutine and not worry about it."
**Related:** context switch, scheduler (task scheduler), stackful vs stackless coroutine, blocking call (blocking)
**Plain:** The program creates a huge number of small workers and lets them take turns on a few real ones provided by the system.
**Simple:** Hundreds of passengers share a handful of shuttle buses. A seat is only needed while someone is actually riding.

### blocking call (blocking)
**Meaning:** A call that does not return until its result is ready, holding the calling thread in the meantime. It is simple to write, but on a UI thread, event loop or small pool it can freeze or starve other work.
**Usage:** "There's a blocking call inside the async handler, move it to a separate pool."
**Related:** non-blocking, sync over async, thread starvation (thread pool exhaustion), event loop
**Plain:** The program asks for something and stands still until the answer arrives.
**Simple:** You stay on hold with the phone to your ear and can do nothing else until someone picks up.

### non-blocking
**Meaning:** Describes an operation that returns immediately even if the result is not ready, reporting that fact or delivering the result later through a callback or future. The thread stays free to do other work.
**Usage:** "Use the non-blocking read, then the loop can keep serving other sockets."
**Related:** blocking call (blocking), event loop, async vs sync (asynchronous vs synchronous)
**Plain:** The program asks for something and moves straight on instead of standing around for the answer.
**Simple:** You ask the shop to text you when the repair is done and go about your day.

### busy waiting (spinning)
**Meaning:** Repeatedly checking a condition in a loop instead of sleeping until notified. It keeps a core busy and wastes power, though spinning very briefly can be cheaper than putting a thread to sleep and waking it.
**Usage:** "That while loop on the flag is busy waiting and pins one core at full load."
**Related:** notify and notifyAll (signal, broadcast), sleep (thread sleep), context switch
**Plain:** The program keeps asking whether something is ready, as fast as it can, instead of resting until told.
**Simple:** Opening the oven every two seconds to see if the cake is done, instead of setting a timer.

### thread synchronization (synchronization)
**Meaning:** Coordinating threads so that shared data is accessed safely and steps happen in a required order. Common tools are locks, condition variables, semaphores, barriers and atomics.
**Usage:** "The bug isn't in the math, it's missing synchronization between the loader and the reader."
**Related:** thread safety (thread-safe), race condition, visibility (memory visibility), barrier synchronization (cyclic barrier)
**Plain:** Rules that make different parts of a program take turns or wait for each other, so they don't trip over shared data.
**Simple:** Traffic lights let streams of cars use the same crossing without hitting each other.

### thread-local storage (TLS, thread-local variable)
**Meaning:** A variable for which every thread gets its own separate copy under the same name. It avoids locking for things like per-thread buffers or request context, but values can linger when pooled threads are reused.
**Usage:** "We stored the user in a thread-local and forgot to clear it, so the next request on that thread saw it."
**Related:** thread confinement, thread safety (thread-safe), ExecutorService
**Plain:** Each line of work in a program has its own private copy of a value, even though the code uses one name for it.
**Simple:** Every employee has a drawer labeled "notes". The label is the same, but each drawer holds different papers.

### barrier synchronization (cyclic barrier)
**Meaning:** A synchronization point where each of a fixed number of threads waits until all have arrived, then all continue. A cyclic barrier resets afterwards, so it can separate the phases of a repeated computation.
**Usage:** "Put a barrier after each simulation step so nobody starts the next one on stale values."
**Related:** countdown latch (latch), thread join (join), data parallelism
**Plain:** A meeting point where every worker waits until the whole group has arrived before anyone goes on.
**Simple:** A tour guide waits at each stop until all members are back, then the bus moves to the next one.

### countdown latch (latch)
**Meaning:** A counter that threads can wait on until other threads have counted it down to zero. Once open it stays open and cannot be reset, which suits one-time events such as waiting for all services to start.
**Usage:** "The test waits on a countdown latch until all three consumers have reported in."
**Related:** barrier synchronization (cyclic barrier), thread join (join), thread synchronization (synchronization)
**Plain:** A gate that opens only after a set number of things have happened, and then never closes again.
**Simple:** A rocket countdown ticks down to zero, liftoff happens once, and the count does not start over.

### producer-consumer pattern
**Meaning:** A design in which some threads or tasks create work items and others process them, connected by a queue. The queue lets both sides run at their own pace, and giving it a size limit keeps a fast producer from exhausting memory.
**Usage:** "One producer reads the file and four consumers parse the lines from a bounded queue."
**Related:** blocking queue (concurrent queue), backpressure, poison pill (shutdown message), bounded channel (buffered channel)
**Plain:** One part of a program makes jobs and puts them in a line, and another part takes them from the line and does them.
**Simple:** At a car wash, attendants wave cars into the lane and the washing bays take the next one whenever free.

### blocking queue (concurrent queue)
**Meaning:** A thread-safe queue whose take operation waits while it is empty and whose put waits while a bounded queue is full. Some concurrent queues are non-blocking and return at once instead, so check the method you call.
**Usage:** "Use a blocking queue and the workers just sleep until there's something to do."
**Related:** producer-consumer pattern, bounded channel (buffered channel), concurrent collection (concurrent hash map), backpressure
**Plain:** A waiting line for data that several parts of a program can safely use. Whoever finds it empty waits until something arrives.
**Simple:** A ticket spike in a print shop: staff take the oldest order, and when there is none they wait for the next.

### bounded channel (buffered channel)
**Meaning:** A channel with a fixed-size buffer for passing values between tasks. Sends complete immediately while there is room and wait when the buffer is full, which limits memory use and slows producers to the pace of consumers.
**Usage:** "Make it a buffered channel with room for a hundred, so short bursts don't stall the producer."
**Related:** message passing, backpressure, producer-consumer pattern, blocking queue (concurrent queue)
**Plain:** A pipe between two parts of a program that can hold only a few items. When it is full, the sender has to wait.
**Simple:** A bread rack holds twenty loaves. Once full, the baker pauses until someone takes one.

### backpressure
**Meaning:** A way for a slow consumer to make producers slow down, through bounded buffers, blocking sends or explicit demand in reactive streams. Without it, queues in a program grow until memory runs out or latency becomes huge.
**Usage:** "The stream has no backpressure, so the reader buffers the whole file while the writer crawls."
**Related:** bounded channel (buffered channel), producer-consumer pattern, concurrency limit (max concurrency)
**Plain:** When the receiving side can't keep up, it signals the sending side to slow down instead of letting work pile up.
**Simple:** When you pour into a narrow funnel, you stop for a moment whenever it fills to the brim.

### message passing
**Meaning:** A concurrency style in which threads, tasks or actors communicate by sending messages instead of reading and writing shared variables. Ownership of the data moves with the message or a copy is sent, which removes many locking problems.
**Usage:** "Instead of sharing the map behind a lock, send updates to one goroutine that owns it."
**Related:** mailbox, bounded channel (buffered channel), thread confinement, supervisor
**Plain:** Parts of a program send each other notes rather than all writing on the same sheet.
**Simple:** Colleagues hand each other filled-in forms instead of crowding around one whiteboard.

### mailbox
**Meaning:** The queue where an actor or process receives the messages sent to it and handles them one at a time. Since only its owner processes them, the actor's state needs no locks, but an unbounded mailbox can grow without limit.
**Usage:** "That actor's mailbox is filling up because each message triggers a slow database call."
**Related:** message passing, supervisor, backpressure
**Plain:** An inbox where messages for one part of a program wait until it gets to them.
**Simple:** Request slips drop into a tray on a clerk's desk, and the clerk works through them one after another.

### supervisor
**Meaning:** A process, actor or scope that watches child tasks and reacts when one fails, usually by restarting it according to a set strategy. Erlang and Elixir build reliability around trees of supervisors.
**Usage:** "Don't catch every error in the worker, let it crash and let the supervisor restart it with clean state."
**Related:** message passing, mailbox, graceful shutdown
**Plain:** A part of a program whose job is to keep an eye on the others and start them again if they crash.
**Simple:** A lifeguard does not swim the laps for anyone but steps in when someone gets into trouble.

### fire and forget
**Meaning:** Starting asynchronous work without awaiting it or keeping a handle to its result. Exceptions can go unnoticed, and the work may be cut off when the request or program ends.
**Usage:** "That email send is fire and forget, so nobody notices when it fails."
**Related:** task (async task), graceful shutdown, promise chaining
**Plain:** The program starts a job and never checks how it turned out.
**Simple:** You drop a postcard in the box. If it gets lost, you will never hear about it.

### fan-out, fan-in
**Meaning:** A pattern that splits work across many concurrent workers (fan-out) and then gathers their results into one place (fan-in). It is often built with task groups or channels, together with a limit on how many run at once.
**Usage:** "We fan out one request per shard and fan in the results before sorting."
**Related:** concurrency limit (max concurrency), task parallelism, producer-consumer pattern, CompletableFuture
**Plain:** One job is split among many helpers, and their answers are then collected into one result.
**Simple:** A teacher hands each group one chapter to summarize and then staples all the summaries together.

### concurrency limit (max concurrency)
**Meaning:** A cap on how many tasks may be in progress at the same time, often enforced with a semaphore or a fixed-size worker pool. It protects memory, file handles and downstream services from being flooded.
**Usage:** "Set the concurrency limit to ten, otherwise we open thousands of connections at once."
**Related:** backpressure, semaphore, oversubscription, executor
**Plain:** A maximum number of jobs allowed to run at once. Others wait until a slot is free.
**Simple:** A climbing gym allows only so many people on the wall, and the next one starts when someone comes down.

### heisenbug
**Meaning:** A bug that disappears or changes when you try to observe it, for example after adding logging or running under a debugger. In concurrent code this happens because the observation shifts timing and hides a race.
**Usage:** "Classic heisenbug: add one print statement and the crash is gone."
**Related:** race condition, visibility (memory visibility), thread dump, lost wakeup
**Plain:** An error that hides as soon as you look for it, usually because looking changes how fast things happen.
**Simple:** A rattle in your car that stops every time the mechanic listens.

### check-then-act (TOCTOU race)
**Meaning:** A race where code tests a condition and then acts on it, while another thread or process changes it in between. TOCTOU stands for time of check to time of use, and the fix is to make both steps one atomic operation.
**Usage:** "If absent then put is check-then-act, use the map's atomic method instead."
**Related:** lost update, race condition, std::atomic, concurrent collection (concurrent hash map)
**Plain:** The program looks, then does something, but the situation has changed between the two steps.
**Simple:** You see a free parking space, signal, and another car slips in before you turn.

### lost update
**Meaning:** A race in which two threads read the same value, each change it and write it back, so one change overwrites the other. A lock or an atomic read-modify-write operation prevents it.
**Usage:** "The hit counter is low because of lost updates, count++ is not atomic."
**Related:** check-then-act (TOCTOU race), std::atomic, thread safety (thread-safe)
**Plain:** Two parts of a program change the same number at once, and one of the changes vanishes.
**Simple:** Two cashiers both read a total of 10 on the board, and each writes 11. Two sales happened, one was counted.

### visibility (memory visibility)
**Meaning:** Whether a value written by one thread is guaranteed to be seen by another. Compilers and CPUs may cache or reorder memory operations, so without synchronization a thread can keep seeing an old value.
**Usage:** "The worker never sees the stop flag, that's a visibility problem, make it volatile or atomic."
**Related:** Java memory model (JMM), std::atomic, double-checked locking, thread synchronization (synchronization)
**Plain:** One part of a program changes a value, but another part may not notice unless the change is properly announced.
**Simple:** You update the menu in your own notebook, but the waiter keeps reading from the old printed card.

### thread affinity
**Meaning:** A rule that an object or resource may only be used from one particular thread, usually the one that created it. UI controls in many frameworks have it, so background code must post its updates back to that thread.
**Usage:** "You touched the label from a worker, UI objects have thread affinity to the main thread."
**Related:** main thread, thread confinement, SynchronizationContext
**Plain:** Some things in a program may only be handled by the one worker they belong to.
**Simple:** Only the person whose name is on the parcel may sign for it, so others have to pass it to them.

### thread confinement
**Meaning:** A design that keeps a piece of data accessible to only one thread, through local variables, thread-local storage or a single owning thread. Since nothing is shared, no locks are needed for that data.
**Usage:** "We confine the parser state to one thread and pass only finished results around."
**Related:** thread-local storage (TLS, thread-local variable), message passing, thread safety (thread-safe)
**Plain:** Data is given to a single worker only, so no one else can interfere with it.
**Simple:** A personal notebook that never leaves your pocket needs no rules about who writes in it.

### concurrent collection (concurrent hash map)
**Meaning:** A list, map, set or queue designed to be used by many threads at once without external locking. Single operations are safe, but a sequence of several calls still needs an atomic method or a lock.
**Usage:** "Swap the HashMap for a concurrent hash map and use its compute method for the counter."
**Related:** thread safety (thread-safe), check-then-act (TOCTOU race), lock granularity (coarse-grained vs fine-grained locking), blocking queue (concurrent queue)
**Plain:** A data container built so that many parts of a program can add and read entries at the same time without damaging it.
**Simple:** A wall of lockers lets many people store things at once, because each locker has its own door.

### spurious wakeup
**Meaning:** A thread returning from a condition wait even though nobody signaled it and the condition may still be false. The standard remedy is to wait inside a loop that rechecks the condition.
**Usage:** "Use while, not if, around the wait because of spurious wakeups."
**Related:** notify and notifyAll (signal, broadcast), monitor (monitor object), lost wakeup
**Plain:** A waiting part of a program sometimes wakes up for no reason, so it must check whether there is really something to do.
**Simple:** You think you heard the doorbell, so you look before inviting anyone in.

### thundering herd
**Meaning:** Many waiting threads or tasks being woken by a single event when only one of them can make use of it. The rest burn CPU competing and then go back to sleep.
**Usage:** "notifyAll on every new item causes a thundering herd with two hundred idle workers."
**Related:** notify and notifyAll (signal, broadcast), context switch, oversubscription
**Plain:** Lots of sleeping workers all jump up for one job, only one gets it, and the effort of the others is wasted.
**Simple:** Someone calls "one free slice of pizza" and the whole office runs to the kitchen.

### notify and notifyAll (signal, broadcast)
**Meaning:** Operations that wake threads waiting on a condition: one of them with notify or signal, or every one with notifyAll or broadcast. Waking one is cheaper but only safe when any waiter can handle the change.
**Usage:** "Producers and consumers wait on the same monitor, so use notifyAll or the wrong one may wake."
**Related:** monitor (monitor object), spurious wakeup, thundering herd, lost wakeup
**Plain:** Ways of telling waiting parts of a program that something changed, either tapping one on the shoulder or calling out to all.
**Simple:** A barista can call one customer by name or ring a bell that makes everyone look up.

### lost wakeup
**Meaning:** A bug where a notification is sent before the receiving thread starts waiting, so the signal has no effect and the thread may sleep forever. Checking a state variable under the same lock before waiting prevents it.
**Usage:** "The consumer hangs on startup because of a lost wakeup, set a ready flag under the lock."
**Related:** notify and notifyAll (signal, broadcast), spurious wakeup, deadlock
**Plain:** The "go ahead" message comes before anyone is listening, so the listener waits for something that already happened.
**Simple:** The delivery driver rings while you are still out. You then sit by the door all evening waiting for the ring.

### oversubscription
**Meaning:** Having more threads ready to compute than there are CPU cores to run them. Extra time goes into context switches and cache misses, and it often happens when nested libraries each start a full set of threads.
**Usage:** "Eight processes each starting eight math threads on eight cores is pure oversubscription."
**Related:** context switch, concurrency limit (max concurrency), parallelism
**Plain:** More workers are trying to calculate than the computer has room for, so they keep getting in each other's way.
**Simple:** Twelve people trying to cook on a stove with four burners spend much of their time swapping pots.

### Amdahl's law
**Meaning:** A formula for the best speedup from parallelizing a program when part of it must run serially. With a serial share of 10 percent, no number of cores can make the whole program more than ten times faster.
**Usage:** "By Amdahl's law more threads won't help much while the merge step is still single-threaded."
**Related:** parallelism, embarrassingly parallel, data parallelism
**Plain:** The part of a job that can only be done one step at a time limits how much faster extra helpers can make it.
**Simple:** Ten friends can pack your boxes quickly, but the single moving van still takes an hour to drive over.

### data parallelism
**Meaning:** Applying the same operation to many elements of a data set at once by giving each thread or vector lane its own portion. It scales well when the elements don't depend on each other.
**Usage:** "Resizing the thumbnails is plain data parallelism, just split the list across the cores."
**Related:** task parallelism, parallel loop (parallel for), embarrassingly parallel
**Plain:** The data is cut into pieces and every worker does the same step on its own piece.
**Simple:** Four people each take a stack of envelopes and all do the same thing: stick on a stamp.

### task parallelism
**Meaning:** Running different pieces of work at the same time, such as parsing, indexing and compressing, each on its own thread or core. Unlike data parallelism, the tasks do different things and may depend on one another's results.
**Usage:** "Loading the config and warming the cache are independent, so that's easy task parallelism."
**Related:** data parallelism, pipeline parallelism, task (async task), parallelism
**Plain:** Different jobs are done at the same time by different workers.
**Simple:** While one person paints the fence, another mows the lawn and a third washes the windows.

### parallel loop (parallel for)
**Meaning:** A loop whose iterations are divided among several threads by a library or language feature. It is only safe when iterations don't depend on each other or when shared results are combined with a reduction or synchronization.
**Usage:** "Turn that into a parallel for, but don't append to the shared list inside it."
**Related:** data parallelism, work stealing, embarrassingly parallel, race condition
**Plain:** A repeated step whose repetitions are shared out among several workers instead of being done one by one.
**Simple:** A hundred exam papers are split among five graders rather than one grader going through them all.

### embarrassingly parallel
**Meaning:** Describes work that splits into independent parts needing little or no communication, such as converting many files separately. Such programs speed up almost in line with the number of cores until another limit like disk or memory is reached.
**Usage:** "Each test file is independent, so the run is embarrassingly parallel."
**Related:** data parallelism, Amdahl's law, parallel loop (parallel for)
**Plain:** A job so easy to split that the helpers never need to talk to each other.
**Simple:** Several people peel potatoes. Nobody has to wait for anyone else's potato.

### async vs sync (asynchronous vs synchronous)
**Meaning:** A synchronous call makes the caller wait until the work is done. An asynchronous one returns early and delivers the result later through a callback, future or await, letting the caller continue meanwhile.
**Usage:** "The old client is sync, so we need the async one to call it from the event loop."
**Related:** blocking call (blocking), non-blocking, sync over async, task (async task)
**Plain:** Synchronous means wait for the answer before doing anything else. Asynchronous means carry on and deal with the answer when it comes.
**Simple:** A phone call needs both people right now. A text message can be answered whenever it suits.

### sync over async
**Meaning:** Calling asynchronous code from synchronous code and blocking the thread until it finishes, for example with .Result in C#. It ties up threads and can deadlock when the continuation needs the very thread that is blocked.
**Usage:** "Remove that .Result, it's sync over async and it hangs the UI."
**Related:** SynchronizationContext, deadlock, blocking call (blocking), thread starvation (thread pool exhaustion)
**Plain:** The program starts a job meant to run on the side and then stands frozen waiting for it, sometimes forever.
**Simple:** You ask for a callback and then refuse to hang up, so the call can never come through.

### sleep (thread sleep)
**Meaning:** Pausing the current thread or task for at least a given time. It is fine for delays and retry backoff but unreliable for coordinating threads, because it guesses at timing instead of waiting for an actual event.
**Usage:** "Don't fix the flaky test with a longer sleep, wait on the future."
**Related:** busy waiting (spinning), timeout, countdown latch (latch)
**Plain:** The program takes a nap for a set time before it continues.
**Simple:** Waiting exactly five minutes and hoping your friend is ready, instead of waiting until they say so.

### timeout
**Meaning:** A limit on how long code waits for a lock, task, channel or call before giving up with an error or a fallback value. The abandoned work may keep running unless it is also canceled.
**Usage:** "Put a timeout on the future, and cancel the task when it fires."
**Related:** cancellation token, thread interruption, deadlock
**Plain:** A maximum waiting time. When it runs out, the program stops waiting and does something else.
**Simple:** You give the bus fifteen minutes, then you walk. The bus is still on its way even though you left.

### single-threaded
**Meaning:** Describes a program or runtime that executes its user code on only one thread, so two pieces of that code never run at the same instant. It can still be concurrent through an event loop, and background work may use other threads.
**Usage:** "The runtime is single-threaded, so one heavy calculation stalls every request."
**Related:** event loop, multithreading (multi-threading), cooperative scheduling (cooperative multitasking)
**Plain:** The program follows only one line of work at a time.
**Simple:** A one-person ice cream stand serves one cone at a time, however long the line gets.

### thread dump
**Meaning:** A snapshot listing every thread of a running program with its state and call stack, often including the locks it holds or waits for. It is a main tool for diagnosing hangs, deadlocks and stuck pools.
**Usage:** "Take a thread dump while it's frozen and see what everyone is waiting on."
**Related:** deadlock detection, deadlock, thread starvation (thread pool exhaustion)
**Plain:** A report showing what every line of work inside a program was doing at one moment.
**Simple:** A photo of a whole workshop that shows who is working, who is waiting and for which tool.

### deadlock detection
**Meaning:** Finding threads that wait on each other in a cycle, through runtime checks, analysis tools or reading thread dumps. Some runtimes report certain cases themselves, such as Go when every goroutine is blocked.
**Usage:** "The JVM's deadlock detection in the thread dump pointed straight at the two locks."
**Related:** deadlock, thread dump, lock ordering (lock hierarchy)
**Plain:** Methods for finding out that parts of a program are stuck waiting for each other, and which ones.
**Simple:** You draw arrows for who is waiting on whom. If the arrows form a circle, nobody will ever move.

### poison pill (shutdown message)
**Meaning:** A special item put into a queue to tell a consumer to stop after handling everything before it. With several consumers, one pill is usually sent for each, or each passes it on.
**Usage:** "Push one poison pill per worker and then join them all."
**Related:** producer-consumer pattern, blocking queue (concurrent queue), graceful shutdown
**Plain:** A special note placed at the end of the job line that means "you can go home now".
**Simple:** A "lane closed" divider on a checkout belt: everything ahead of it gets scanned, then the cashier leaves.

### graceful shutdown
**Meaning:** Stopping a program by first refusing new work, letting running tasks finish or cancel cleanly, flushing buffers and closing resources. A time limit usually forces the exit if something does not finish.
**Usage:** "We handle the termination signal and do a graceful shutdown, so no job gets cut in half."
**Related:** poison pill (shutdown message), cancellation token, thread join (join), daemon thread
**Plain:** The program finishes what it started and tidies up before closing, instead of stopping dead.
**Simple:** A restaurant stops seating new guests, lets the others finish eating, and then turns off the lights.

### thread interruption
**Meaning:** A cooperative request for a thread to stop what it is doing. In Java, interrupt sets a flag and makes many blocking methods throw InterruptedException, and the thread's code decides how to react.
**Usage:** "Don't swallow InterruptedException, restore the interrupt flag so the caller can stop too."
**Related:** cancellation token, graceful shutdown, blocking call (blocking), ExecutorService
**Plain:** A polite tap on the shoulder asking a worker to stop. The worker has to notice and cooperate.
**Simple:** Someone knocks on the meeting room door to say time is up. The people inside still wrap up themselves.

### thread starvation (thread pool exhaustion)
**Meaning:** A state where all threads in a pool are busy or blocked, so queued tasks wait very long or never start. It commonly happens when pool tasks block while waiting for other tasks in the same pool.
**Usage:** "Requests time out with low CPU, looks like thread pool exhaustion from those blocking calls."
**Related:** blocking call (blocking), executor, sync over async, deadlock
**Plain:** Every worker is tied up, so new jobs just sit in the line.
**Simple:** All the taxis are parked waiting for slow passengers, and nobody new can get a ride.

### I/O-bound vs CPU-bound
**Meaning:** I/O-bound work spends its time waiting for disks, networks or databases, while CPU-bound work spends it computing. Async code or many threads help the first, and the second benefits from parallelism on roughly as many threads as cores.
**Usage:** "This job is CPU-bound, making it async won't speed it up at all."
**Related:** async vs sync (asynchronous vs synchronous), parallelism, oversubscription
**Plain:** Some jobs are slow because they wait for something, others because there is a lot to calculate. Each needs a different fix.
**Simple:** Waiting for laundry to finish versus solving a large puzzle. A friend helps with the puzzle, not with the spin cycle.

### pipeline parallelism
**Meaning:** Arranging processing as stages that run at the same time, each handing its output to the next through a queue or channel. Overall throughput is limited by the slowest stage.
**Usage:** "Read, decode and write each get their own goroutine, simple pipeline parallelism."
**Related:** task parallelism, producer-consumer pattern, bounded channel (buffered channel), backpressure
**Plain:** A job is split into steps that all work at once, each passing its result on to the next.
**Simple:** On a sandwich line one person spreads, the next adds filling and the third wraps, all at the same time.

### dataflow programming (dataflow concurrency)
**Meaning:** A style where a program is described as operations connected by their data dependencies, and each runs as soon as its inputs are available. The order, and any parallelism, follows from those connections rather than from line order.
**Usage:** "It's dataflow: the report node fires once both the sales and stock futures are done."
**Related:** promise chaining, CompletableFuture, pipeline parallelism, task parallelism
**Plain:** You say which results each step needs, and every step starts on its own once those are ready.
**Simple:** A spreadsheet cell recalculates as soon as the cells it refers to have new values.

### asynchronous iterator (async generator)
**Meaning:** A sequence whose next item must be awaited, consumed with constructs such as for await or await foreach. An async generator is a function that produces such a sequence by yielding values between asynchronous steps.
**Usage:** "Return an async iterator so the caller can process pages as they arrive."
**Related:** coroutine, suspension point, Kotlin Flow (StateFlow, SharedFlow), backpressure
**Plain:** A list whose entries arrive over time, where the program waits for each one without freezing.
**Simple:** Like a conveyor sushi bar: you take each plate when it comes along and do other things in between.

### promise chaining
**Meaning:** Attaching follow-up steps to a promise or future so each runs when the previous one completes, with errors passed down to a handler. Returning the next promise from a step keeps the chain in order.
**Usage:** "The catch misses it because you forgot to return inside the promise chaining."
**Related:** task (async task), CompletableFuture, async vs sync (asynchronous vs synchronous), fire and forget
**Plain:** You line up what should happen after a slow job finishes, and after that, one step following another.
**Simple:** A recipe note: when the dough has risen, shape it, and when that is done, bake it.
