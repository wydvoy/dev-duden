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
