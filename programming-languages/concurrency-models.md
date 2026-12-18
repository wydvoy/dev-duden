### data race (data race)
**Meaning:** Two unsynchronized accesses to the same memory location, at least one a write, executing concurrently.
**Usage:** "ThreadSanitizer reported a data race on the shared counter between the worker and main thread."
**Related:** race condition, happens-before, critical section, lock-free

### race condition (race condition)
**Meaning:** Behavior that depends on the relative timing or interleaving of concurrent operations; often stems from unsynchronized shared-state access.
**Usage:** "The race condition only manifests under heavy load when thread scheduling shifts."
**Related:** data race, happens-before, critical section, lock-free

### atomic operation (atomic)
**Meaning:** A indivisible read-modify-write operation on shared memory that cannot be interleaved with other atomics; guarantees linearization.
**Usage:** "Compare-and-swap atomically updates the flag and returns its old value."
**Related:** lock-free, compare-and-swap, memory ordering, happens-before

### compare-and-swap (CAS)
**Meaning:** An atomic instruction that reads the memory word, compares it to an expected value, and writes a new value if they match; used to implement lock-free structures.
**Usage:** "CAS loop retries until the counter's expected value matches the current one."
**Related:** atomic operation, lock-free, compare-and-swap, memory ordering

### lock-free (lock-free)
**Meaning:** An algorithm that ensures at least one thread makes progress without using mutual-exclusion locks; often uses atomic operations.
**Usage:** "A lock-free stack allows push and pop without a global mutex."
**Related:** atomic operation, lock, wait-free, obstruction-free

### wait-free (wait-free)
**Meaning:** Every thread completes its operation in a finite number of its own steps, regardless of the speed of other threads; stricter than lock-free.
**Usage:** "Wait-free queues guarantee that every enqueue finishes in a bounded number of steps."
**Related:** lock-free, obstruction-free, atomic, finite steps

### critical section (critical section)
**Meaning:** A code segment that accesses shared resources and must not be executed by more than one thread simultaneously; protected by a lock or mutex.
**Usage:** "The EnterCriticalSection/LeaveCriticalSection pair guards the shared buffer."
**Related:** mutex, lock, lock-free, thread safety

### mutex (mutex)
**Meaning:** A synchronization primitive that provides mutual exclusion; only one thread can hold the lock at a time.
**Usage:** "Wrap the shared queue in a mutex to prevent concurrent push/pop corruption."
**Related:** critical section, spinlock, semaphore, deadlock

### spinlock (spinlock)
**Meaning:** A mutex that causes the waiting thread to loop (spin) repeatedly checking if the lock is available; efficient for very short critical sections.
**Usage:** "A spinlock is used for the ring buffer's head index because critical sections are microseconds-long."
**Related:** mutex, lock, critical section, atomic

### semaphore (semaphore)
**Meaning:** A counter-based synchronization object that controls access to a resource pool; can permit multiple concurrent holders.
**Usage:** "A counting semaphore limits the connection pool to eight simultaneous sessions."
**Related:** mutex, lock, critical section, signaling

### condition variable (condvar)
**Meaning:** A synchronization primitive that allows threads to wait for a particular condition to become true, atomically releasing the associated mutex.
**Usage:** "Producers signal the condition variable after pushing items; consumers wait on it."
**Related:** mutex, lock, wait, broadcast

### thread pool (thread pool)
**Meaning:** A pool of pre-created worker threads that execute submitted tasks; avoids the overhead of per-task thread creation.
**Usage:** "The async task runner uses a fixed-size thread pool to execute coroutines."
**Related:** worker thread, async/await, executor, task scheduler

### actor model (actor model)
**Meaning:** Concurrency model where independent actors communicate via immutable messages; each actor has local state, behavior, and a mailbox.
**Usage:** "Akka.NET actors communicate only through message passing, never shared mutable state."
**Related:** message passing, mailbox, isolation, CSP

### CSP (communicating sequential processes)
**Meaning:** A concurrency model based on synchronous or asynchronous communication through channels; processes synchronize on sends and receives.
**Usage:** "Go's channels implement CSP-style communication between goroutines."
**Related:** channel, select, goroutine, message passing

### channel (channel)
**Meaning:** A conduit for message passing between concurrent processes or goroutines; can be buffered or unbuffered.
**Usage:** "Send the result through the channel and the main goroutine receives it."
**Related:** CSP, goroutine, select, send

### goroutine (goroutine)
**Meaning:** A lightweight user-space thread managed by the Go runtime; thousands can run concurrently.
**Usage:** "Launch the HTTP fetch as a goroutine and continue processing other requests."
**Related:** thread, coroutine, channel, scheduler

### structured concurrency (structured concurrency)
**Meaning:** A paradigm where concurrency is organized into nested, scoped tasks with a parent-child hierarchy; child tasks are cancelled when the parent exits.
**Usage:** "Structured concurrency ensures all child coroutines are cancelled when the parent scope exits."
**Related:** coroutine, task, supervisor, scope

### async/await internals (async/await)
**Meaning:** Syntactic sugar for state machines that suspend and resume coroutine execution at await points; implemented via callbacks or continuations.
**Usage:** "The compiler transforms async function into a state machine that resumes via a continuation."
**Related:** coroutine, future, promise, event loop

### thread (thread)
**Meaning:** OS-level unit of execution with its own stack and scheduling priority; the heaviest concurrency primitive.
**Usage:** "Create a new thread to perform the long-running I/O operation without blocking the main thread."
**Related:** process, goroutine, coroutine, scheduler

### false sharing (false sharing)
**Meaning:** A performance degradation scenario where threads on different cores modify variables that reside on the same cache line, causing unnecessary coherence traffic.
**Usage:** "Padding the struct to 64 bytes eliminates false sharing between the two worker threads."
**Related:** cache line, memory ordering, contention, false positive

### lock contention (lock contention)
**Meaning:** Multiple threads repeatedly waiting for the same lock, causing serialized execution and reduced parallelism.
**Usage:** "High lock contention on the global mutex limited scalability to four cores."
**Related:** mutex, spinlock, critical section, scalability

### lock starvation (lock starvation)
**Meaning:** A situation where a thread is perpetually denied a lock because other threads keep acquiring it; fairness policies can mitigate this.
**Usage:** "FIFO mutex prevents lock starvation by granting access in arrival order."
**Related:** mutex, priority inversion, lock contention, deadlock

### thread sanitizer (TSan)
**Meaning:** A dynamic analysis tool that detects data races, lock misuse, and other concurrency bugs at runtime.
**Usage:** "Run the test suite under ThreadSanitizer to find the hidden data race."
**Related:** data race, race condition, happens-before, lock
