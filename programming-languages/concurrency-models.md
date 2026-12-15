### ownership (ownership)
**Meaning:** A discipline that determines who is responsible for creating and destroying a resource, typically memory, enforcing single writer / multiple reader access via static or dynamic checks.
**Usage:** "Rust's ownership model prevents data races at compile time."
**Related:** borrowing, lifetimes, move semantics, RAII, garbage collection, reference counting

### borrowing (borrow)
**Meaning:** Allowing temporary access to a value without transferring ownership, enforced via language rules that may require explicit lifetime annotations.
**Usage:** "In Rust, you can borrow a string immutably multiple times or mutably once."
**Related:** ownership, lifetimes, move semantics, reference counting, arena allocation

### lifetime (lifetime)
**Meaning:** The scope within which a reference is valid; compilers can enforce that references don't outlive the data they point to.
**Usage:** "The compiler rejected the closure because the borrowed reference doesn't live long enough."
**Related:** ownership, borrowing, move semantics, dangling references, aliasing rules

### RAII (Resource Acquisition Is Initialization)
**Meaning:** A programming pattern where resource management is tied to object lifetime; resources are released when the owning scope exits.
**Usage:** "Unique_ptr uses RAII to ensure the heap memory is freed when it goes out of scope."
**Related:** ownership, destructors, smart pointers, finalizers, scope-based resource management

### move semantics (move)
**Meaning:** Transferring ownership of a resource from one entity to another, typically leaving the source in a valid but empty state; avoids deep copies.
**Usage:** "After std::move, the unique_ptr owns the pointer and the original is left unspecified."
**Related:** ownership, borrowing, copy semantics, unique_ptr, transfer, unique_lock

### copy semantics (copy)
**Meaning:** Creating a new independent replica of a value; the original remains unchanged and both copies can be used independently.
**Usage:** "Vec<i32> implements Copy so assigning one vector to another makes a full deep copy."
**Related:** move semantics, ownership, clone, duplicate, deep copy, memcpy

### garbage collection (GC)
**Meaning:** Automatic memory reclamation where the runtime periodically identifies and frees unreachable objects; various strategies exist for generation, marking, and sweeping.
**Usage:** "The Go garbage collector uses a concurrent tri-color marking algorithm."
**Related:** reference counting, generational GC, incremental GC, stop-the-world, memory pressure, write barrier

### reference counting (refcount)
**Meaning:** Each object tracks how many references point to it; when the count drops to zero, the object is immediately destroyed.
**Usage:** "Python's integer objects use deterministic reference counting with a cycle detector."
**Related:** garbage collection, atomic reference counting, weak references, circular references, smart pointers

### manual memory management (manual)
**Meaning:** Programmer-explicit allocation and deallocation via API calls (e.g., malloc/free, new/delete); error-prone but offers fine-grained control.
**Usage:** "C developers must pair every malloc with a free to avoid leaks."
**Related:** allocators, memory leaks, double-free, buffer overflow, smart pointers, RAII

### allocator (allocator)
**Meaning:** A customizable component that manages memory regions; applications can plug in arena, pool, or bump allocators to control layout and lifetime.
**Usage:** "The bump allocator advances a pointer through a pre-allocated buffer, freeing the whole region at once."
**Related:** memory pool, arena allocation, custom allocator, bump pointer, memory fragmentation, slab allocation

### memory safety (memory-safe)
**Meaning:** Guarantees that memory accesses are bounds-checked and initialized; languages like Rust and Go enforce this via the type system.
**Usage:** "Memory-safe languages eliminate entire classes of buffer overflow and use-after-free bugs."
**Related:** bounds checking, initialized memory, use-after-free, spatial safety, temporal safety

### use-after-free (use-after-free)
**Meaning:** Accessing memory after it has been deallocated; a common temporal memory safety bug.
**Usage:** "A use-after-free in the renderer can lead to arbitrary code execution."
**Related:** dangling pointer, double-free, heap corruption, temporal memory safety, smart pointer safety

### dangling pointer (dangling)
**Meaning:** A pointer that references memory that has already been freed; dereferencing it is undefined behavior.
**Usage:** "The iterator held a dangling pointer after the vector reallocated."
**Related:** use-after-free, null pointer, wild pointer, spatial safety, temporal safety

### spatial safety (spatial)
**Meaning:** Memory accesses stay within allocated bounds; prevents buffer overflows and out-of-bounds reads/writes.
**Usage:** "Rust's borrow checker provides spatial safety without a garbage collector."
**Related:** bounds checking, array indexing, pointer arithmetic, memory safety, out-of-bounds

### temporal safety (temporal)
**Meaning:** Memory is accessed only while it is still alive; prevents use-after-free and double-free errors.
**Usage:** "Smart pointers enforce temporal safety by tracking object lifetime."
**Related:** use-after-free, double-free, reference counting, garbage collection, memory safety

### null pointer (null)
**Meaning:** A pointer value that does not point to any valid object; often represented as 0 or nullptr.
**Usage:** "Dereferencing a null pointer typically causes a segmentation fault."
**Related:** null safety, Option type, Maybe, nil, undefined, uninitialized memory

### option type (Option)
**Meaning:** A sum type that wraps a value or represents absence; eliminates nil/null from ordinary code paths.
**Usage:** "In Rust, Option<T> is either Some(value) or None, forcing handling of both cases."
**Related:** null pointer, Maybe, nil, safe navigation, pattern matching, sum type

### uninitialized memory (uninitialized)
**Meaning:** Memory that has been allocated but not written to; reading it yields undefined behavior.
**Usage:** "The compiler warns about reading uninitialized stack variables."
**Related:** use-after-free, spatial safety, definite initialization, undefined behavior, valgrind

### definite initialization (init)
**Meaning:** A guarantee that a variable has been written before its first read; enforced by the compiler or runtime.
**Usage:** "C#'s definite assignment analysis ensures every field is initialized before use."
**Related:** uninitialized memory, spatial safety, definite assignment, compiler warnings, optimization barrier

### memory barrier (barrier)
**Meaning:** A CPU or compiler instruction that prevents reordering of memory operations across the barrier; vital for concurrent correctness.
**Usage:** "A release barrier ensures all prior writes are visible before the flag is set."
**Related:** volatile, fence, atomic, memory ordering, happens-before, sequential consistency

### happens-before (hb)
**Meaning:** A partial ordering relation in concurrent execution; if action A happens-before B, then A's effects are visible to B.
**Usage:** "Release-acquire synchronization establishes a happens-before relationship between threads."
**Related:** program order, synchronization, atomic, memory ordering, thread communication, race condition

### data race (data race)
**Meaning:** Two unsynchronized accesses to the same memory location, at least one a write, executing concurrently.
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

