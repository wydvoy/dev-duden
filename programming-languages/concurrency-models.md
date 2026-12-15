### data race (data race)
**Meaning:** Two unsynchronized accesses to the same memory location from different threads, at least one a write, executing concurrently without proper synchronization.
**Usage:** "ThreadSanitizer reported a data race on the shared counter between the worker and main thread."
**Related:** race condition, happens-before, critical section, atomic, lock-free, thread sanitizer

### race condition (race condition)
**Meaning:** Behavior that depends on the relative timing or interleaving of concurrent operations; often stems from unsynchronized shared-state access.
**Usage:** "The race condition only manifests under heavy load when thread scheduling shifts."
**Related:** data race, happens-before, critical section, atomic, lock-free, thread sanitizer

### atomic operation (atomic)
**Meaning:** A indivisible read-modify-write operation on shared memory that cannot be interleaved with other atomics; guarantees linearization.
**Usage:** "Compare-and-swap atomically updates the flag and returns its old value."
**Related:** lock-free, compare-and-swap, memory ordering, happens-before, CAS, atomic variable

### compare-and-swap (CAS)
**Meaning:** An atomic instruction that reads the memory word, compares it to an expected value, and writes a new value if they match; used to implement lock-free structures.
**Usage:** "CAS loop retries until the counter's expected value matches the current one."
**Related:** atomic operation, lock-free, compare-and-swap, weak CAS, strong CAS, memory ordering

### memory ordering (memory order)
**Meaning:** Specifies the visibility guarantees of atomic operations; relaxed, acquire, release, and sequentially consistent are the standard models.
**Usage:** "Release ordering ensures all prior writes are visible before the flag is set."
**Related:** acquire, release, seq_cst, relaxed, memory barrier, happens-before

### relaxed (memory order relaxed)
**Meaning:** The weakest atomic ordering; provides atomicity but no synchronization or ordering guarantees across threads.
**Usage:** "A relaxed counter increment needs no synchronization with other threads."
**Related:** atomic, memory ordering, seq_cst, acquire, release, happens-before

### acquire (memory order acquire)
**Meaning:** An atomic load or fence that prevents subsequent memory operations from being reordered before it; establishes happens-before from a release store.
**Usage:** "After an acquire load, the thread sees all writes that happened before the matching release store."
**Related:** memory ordering, release, seq_cst, relaxed, happens-before, fence

### release (memory order release)
**Meaning:** An atomic store or fence that prevents prior memory operations from being reordered after it; establishes happens-before for an acquire load.
**Usage:** "A release store makes all prior writes visible to any thread that does an acquire load."
**Related:** memory ordering, acquire, seq_cst, relaxed, happens-before, fence

### sequentially consistent (seq_cst)
**Meaning:** The strongest atomic ordering; all threads see operations in the same global order, providing a coherent total ordering.
**Usage:** "Using seq_cst ensures the easiest correct reasoning about multi-threaded program behavior."
**Related:** memory ordering, acquire, release, relaxed, happens-before, total order

### lock-free (lock-free)
**Meaning:** An algorithm that ensures at least one thread makes progress without using mutual-exclusion locks; often uses atomic operations.
**Usage:** "A lock-free stack allows push and pop without a global mutex."
**Related:** atomic operation, CAS, lock, wait-free, obstruction-free, progress guarantee

### wait-free (wait-free)
**Meaning:** Every thread completes its operation in a finite number of its own steps, regardless of the speed of other threads; stricter than lock-free.
**Usage:** "Wait-free queues guarantee that every enqueue finishes in a bounded number of steps."
**Related:** lock-free, obstruction-free, atomic, finite steps, progress guarantee, CPU cycles

### critical section (critical section)
**Meaning:** A code segment that accesses shared resources and must not be executed by more than one thread simultaneously; protected by a lock or mutex.
**Usage:** "The EnterCriticalSection/LeaveCriticalSection pair guards the shared buffer."
**Related:** mutex, lock, monitor, atomic, lock-free, thread safety

### mutex (mutex)
**Meaning:** A synchronization primitive that provides mutual exclusion; only one thread can hold the lock at a time.
**Usage:** "Wrap the shared queue in a mutex to prevent concurrent push/pop corruption."
**Related:** lock, critical section, spinlock, semaphore, deadlock, lock_guard

### spinlock (spinlock)
**Meaning:** A mutex that causes the waiting thread to loop (spin) repeatedly checking if the lock is available; efficient for very short critical sections.
**Usage:** "A spinlock is used for the ring buffer's head index because critical sections are microseconds-long."
**Related:** mutex, lock, critical section, atomic, test-and-set, OS abstraction

### semaphore (semaphore)
**Meaning:** A counter-based synchronization object that controls access to a resource pool; can permit multiple concurrent holders.
**Usage:** "A counting semaphore limits the connection pool to eight simultaneous sessions."
**Related:** mutex, lock, critical section, signaling, P/V operations, concurrency control

### condition variable (condvar)
**Meaning:** A synchronization primitive that allows threads to wait for a particular condition to become true, atomically releasing the associated mutex.
**Usage:** "Producers signal the condition variable after pushing items; consumers wait on it."
**Related:** mutex, lock, wait, notify, broadcast, thread synchronization

### thread pool (thread pool)
**Meaning:** A pool of pre-created worker threads that execute submitted tasks; avoids the overhead of per-task thread creation.
**Usage:** "The async task runner uses a fixed-size thread pool to execute coroutines."
**Related:** worker thread, async/await, executor, concurrency, job system, task scheduler

### actor model (actor model)
**Meaning:** Concurrency model where independent actors communicate via immutable messages; each actor has local state, behavior, and a mailbox.
**Usage:** "Akka.NET actors communicate only through message passing, never shared mutable state."
**Related:** message passing, mailbox, isolation, CSP, supervisor, locator pattern

### CSP (communicating sequential processes)
**Meaning:** A concurrency model based on synchronous or asynchronous communication through channels; processes synchronize on sends and receives.
**Usage:** "Go's channels implement CSP-style communication between goroutines."
**Related:** channel, select, goroutine, message passing, rendezvous, barrier

### channel (channel)
**Meaning:** A conduit for message passing between concurrent processes or goroutines; can be buffered or unbuffered.
**Usage:** "Send the result through the channel and the main goroutine receives it."
**Related:** CSP, goroutine, select, send, receive, buffered channel

### goroutine (goroutine)
**Meaning:** A lightweight user-space thread managed by the Go runtime; thousands can run concurrently.
**Usage:** "Launch the HTTP fetch as a goroutine and continue processing other requests."
**Related:** thread, coroutine, concurrency, channel, Go runtime, scheduler

### structured concurrency (structured concurrency)
**Meaning:** A paradigm where concurrency is organized into nested, scoped tasks with a parent-child hierarchy; child tasks are cancelled when the parent exits.
**Usage:** "Structured concurrency ensures all child coroutines are cancelled when the parent scope exits."
**Related:** coroutine, task, supervisor, scope, cancellation, parallelism

### async/await internals (async/await)
**Meaning:** Syntactic sugar for state machines that suspend and resume coroutine execution at await points; implemented via callbacks or continuations.
**Usage:** "The compiler transforms async function into a state machine that resumes via a continuation."
**Related:** coroutine, future, promise, event loop, suspension, non-blocking

### thread (thread)
**Meaning:** OS-level unit of execution with its own stack and scheduling priority; the heaviest concurrency primitive.
**Usage:** "Create a new thread to perform the long-running I/O operation without blocking the main thread."
**Related:** process, goroutine, coroutine, scheduler, preemptive, multiprocessing

### false sharing (false sharing)
**Meaning:** A performance degradation scenario where threads on different cores modify variables that reside on the same cache line, causing unnecessary coherence traffic.
**Usage:** "Padding the struct to 64 bytes eliminates false sharing between the two worker threads."
**Related:** cache line, memory ordering, atomic, contention, false positive, performance bug

### memory order relaxed (relaxed)
**Meaning:** Weakest atomic ordering; guarantees atomicity but provides no synchronization or ordering constraints between threads.
**Usage:** "Atomic flag with relaxed ordering is suitable for stats counters, not control flow."
**Related:** atomic, memory ordering, seq_cst, acquire, release, happens-before

### lock contention (lock contention)
**Meaning:** Multiple threads repeatedly waiting for the same lock, causing serialized execution and reduced parallelism.
**Usage:** "High lock contention on the global mutex limited scalability to four cores."
**Related:** mutex, spinlock, critical section, throughput, scalability, lock-free

### lock starvation (lock starvation)
**Meaning:** A situation where a thread is perpetually denied a lock because other threads keep acquiring it; fairness policies can mitigate this.
**Usage:** "FIFO mutex prevents lock starvation by granting access in arrival order."
**Related:** mutex, fairness, priority inversion, lock contention, deadlock, bias

### thread sanitizer (TSan)
**Meaning:** A dynamic analysis tool that detects data races, lock misuse, and other concurrency bugs at runtime.
**Usage:** "Run the test suite under ThreadSanitizer to find the hidden data race."
**Related:** data race, race condition, happens-before, lock, atomic, debugging tool
