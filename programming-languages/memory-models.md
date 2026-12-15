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

### memory order acquire (acquire)
**Meaning:** An atomic load or fence that prevents subsequent memory operations from being reordered before it; establishes happens-before from a release store.
**Usage:** "After an acquire load, the thread sees all writes that happened before the matching release store."
**Related:** memory ordering, release, seq_cst, relaxed, happens-before, fence

### memory order release (release)
**Meaning:** An atomic store or fence that prevents prior memory operations from being reordered after it; establishes happens-before for an acquire load.
**Usage:** "A release store makes all prior writes visible to any thread that does an acquire load."
**Related:** memory ordering, acquire, seq_cst, relaxed, happens-before, fence

### hazard pointer (hazard pointer)
**Meaning:** A lock-free memory reclamation technique where threads declare which nodes they are accessing; retired nodes are reclaimed only when no hazard pointers reference them.
**Usage:** "The lock-free stack uses hazard pointers to safely retire popped nodes."
**Related:** lock-free, memory reclamation, safe memory reclamation, reference counting, epoch-based reclamation

### epoch-based reclamation (EBR)
**Meaning:** A lock-free memory reclamation scheme that defers node reclamation until all threads have passed through a quiescent epoch.
**Usage:** "In EBR, a thread marks its last entry into a critical section; nodes from earlier epochs can be freed."
**Related:** lock-free, memory reclamation, hazard pointer, reference counting, quiescent state

### quiescent state (quiescent)
**Meaning:** A program point where a thread is guaranteed not to access a particular data structure; used in lock-free reclamation.
**Usage:** "A thread quiesces when it finishes its current critical section and before it starts a new one."
**Related:** epoch-based reclamation, hazard pointer, lock-free, memory reclamation, grace period

### read-copy-update (RCU)
**Meaning:** A lock-free synchronization mechanism where readers hold a reference to old data; writers create new data and call a callback after a grace period.
**Usage:** "RCU is used in the Linux kernel for updating global data structures without stopping all CPUs."
**Related:** lock-free, synchronization, grace period, read-write lock, concurrent read

### read-write lock (rwlock)
**Meaning:** A lock that allows many concurrent readers or one exclusive writer; favors higher throughput when reads are frequent.
**Usage:** "The database uses a read-write lock so many sessions can read while one writes."
**Related:** lock, mutex, read preference, write preference, scalability, fairness

### read preference (read preference)
**Meaning:** A policy in read-write locks that allows multiple readers to proceed while writers wait; reduces writer starvation.
**Usage:** "A read-preferring rwlock lets new readers jump ahead of waiting writers."
**Related:** rwlock, lock, writer starvation, read-write, fairness

### write preference (write preference)
**Meaning:** A policy in read-write locks that allows waiting writers to proceed before new readers; prevents reader starvation.
**Usage:** "A write-preferring rwlock ensures writers eventually get access despite continuous readers."
**Related:** rwlock, lock, reader starvation, write-write, fairness

### seqlock (seqlock)
**Meaning:** A readers-writer lock optimized for read-heavy workloads; writers increment a sequence number before and after modification.
**Usage:** "Seqlock allows lock-free reads; the reader re-reads if the sequence changed during access."
**Related:** lock, rwlock, read-mostly, sequence number, write-update, consistency

### seqlock reader (seqlock read)
**Meaning:** A read-side critical section that records the sequence number before and after accessing data; detects stale reads.
**Usage:** "The seqlock reader checks that the sequence number didn't change between the two reads."
**Related:** seqlock, lock-free read, sequence number, detect stale, read-write

### seqlock writer (seqlock write)
**Meaning:** A write-side critical section that increments the sequence number before and after updating data; blocks new readers during write.
**Usage:** "The seqlock writer increments seq before modifying and after, blocking new readers."
**Related:** seqlock, lock-free write, sequence number, block readers, write-update

### memory reclamation (memory reclamation)
**Meaning:** The problem of safely reclaiming memory from retired nodes in lock-free data structures; several algorithms exist.
**Usage:** "Effective memory reclamation is essential for high-performance lock-free linked lists."
**Related:** lock-free, hazard pointer, epoch-based, RCU, reference counting, safety

### lock-free data structure (lock-free ds)
**Meaning:** A data structure that guarantees progress for at least one thread without mutual-exclusion locks; often uses atomics.
**Usage:** "A lock-free queue allows concurrent enqueues and dequeues without a global mutex."
**Related:** atomic, CAS, lock-free, concurrent, thread-safe, progress guarantee

### wait-free queue (wait-free qs)
**Meaning:** A queue where every enqueue and dequeue operation completes in a finite number of steps, regardless of other threads' speed.
**Usage:** "The wait-free ring buffer ensures every producer finishes enqueue in bounded steps."
**Related:** wait-free, lock-free, concurrent, bounded steps, progress guarantee

### Michael-Scott queue (MS-queue)
**Meaning:** A non-blocking, lock-free circular queue; one of the most cited lock-free FIFO queue implementations.
**Usage:** "The Michael-Scott queue provides O(1) enqueue and dequeue without locks."
**Related:** lock-free, queue, FIFO, non-blocking, MS-queue, MichaelScott

### treiber stack (Treiber stack)
**Meaning:** A lock-free LIFO stack using compare-and-swap; one of the simplest lock-free data structures.
**Usage:** "The Treiber stack uses a single CAS to push and pop without a lock."
**Related:** lock-free, stack, LIFO, CAS, Treiber, stack operations

### safe memory reclamation (SMR)
**Meaning:** Techniques that ensure retired nodes in lock-free structures are not reclaimed while any thread might still access them.
**Usage:** "Hazard pointers and EBR are two SMR schemes used in production lock-free libraries."
**Related:** lock-free, hazard pointer, epoch-based, RCU, memory reclamation, safety

### quiescent period (quiescent period)
**Meaning:** A time window during which no threads access a shared data structure; used by EBR to determine when nodes can be freed.
**Usage:** "After the quiescent period, nodes from the previous epoch can be safely reclaimed."
**Related:** epoch-based reclamation, grace period, EBR, quiescent state, memory reclamation

### grace period (grace period)
**Meaning:** A period after which all threads have passed through a quiescent state; in RCU, after a grace period, old memory can be freed.
**Usage:** "RCU calls the callback after a grace period so callers can free the old data structures."
**Related:** RCU, quiescent period, callback, synchronize, memory free, old data

### RCU read lock (RCU read)
**Meaning:** A lightweight read-side primitive that marks the start of an RCU read-side critical section; typically just disables preemption.
**Usage:** "rcu_read_lock() enters an RCU read-side critical section; rcu_read_unlock() exits."
**Related:** RCU, read-side critical section, preemption, grace period, synchronize

### RCU read unlock (RCU read unlock)
**Meaning:** A lightweight read-side primitive that marks the end of an RCU read-side critical section; re-enables preemption if disabled.
**Usage:** "rcu_read_unlock() exits the RCU read-side critical section and re-enables preemption."
**Related:** RCU, read-side critical section, preemption, grace period, synchronize

### RCU callback (RCU callback)
**Meaning:** A function registered with RCU that is invoked after a grace period; used to free old data structures.
**Usage:** "call_rcu() registers a callback that runs after a grace period to free the memory."
**Related:** RCU, grace period, callback, synchronize, memory free, old data

### RCU synchronize (RCU sync)
**Meaning:** A blocking call that waits for a grace period to complete; ensures all prior readers have finished.
**Usage:** "synchronize_rcu() blocks until all pre-existing readers have exited their critical sections."
**Related:** RCU, grace period, block, wait, synchronize, reader completion

### lock-free linked list (lock-free LL)
**Meaning:** A singly or doubly linked list where insertions and deletions use atomic operations; no global lock is held.
**Usage:** "The lock-free linked list uses CAS to splice nodes without stopping other threads."
**Related:** lock-free, linked list, CAS, splice, concurrent, lock-free BS

### lock-free stack (lock-free stack)
**Meaning:** A stack where push and pop operations use atomic CAS; at least one thread makes progress without a lock.
**Usage:** "The lock-free stack uses a CAS-based top pointer for lock-free push/pop."
**Related:** lock-free, stack, CAS, push, pop, top pointer

### lock-free queue (lock-free queue)
**Meaning:** A queue where enqueue and dequeue use atomic operations; concurrent access without mutual exclusion.
**Usage:** "A lock-free circular buffer supports multiple producers and consumers without a mutex."
**Related:** lock-free, queue, enqueue, dequeue, concurrent, circular buffer

### Michael-Scott queue (MS queue)
**Meaning:** A non-blocking FIFO queue based on the Michael-Scott algorithm; uses CAS on head/tail pointers.
**Usage:** "The MS queue is a widely-used lock-free FIFO queue for producer-consumer patterns."
**Related:** lock-free, queue, FIFO, non-blocking, MS-queue, Michael-Scott

### lock-free stack push (lock-free push)
**Meaning:** The operation of adding an element to the top of a lock-free stack using CAS.
**Usage:** "lock-free stack push does a CAS on the top pointer to link the new node."
**Related:** lock-free, stack, push, CAS, top, node link

### lock-free stack pop (lock-free pop)
**Meaning:** The operation of removing the top element from a lock-free stack using CAS.
**Usage:** "lock-free stack pop does a CAS on the top pointer to unlink and return the old top."
**Related:** lock-free, stack, pop, CAS, top, node unlink

### lock-free queue enqueue (lock-free enqueue)
**Meaning:** The operation of adding an element to the rear of a lock-free queue using CAS on the tail pointer.
**Usage:** "lock-free queue enqueue CASes the tail pointer to append the new node."
**Related:** lock-free, queue, enqueue, CAS, tail, node append

### lock-free queue dequeue (lock-free dequeue)
**Meaning:** The operation of removing an element from the front of a lock-free queue using CAS on the head pointer.
**Usage:** "lock-free queue dequeue CASes the head pointer to remove and return the old head node."
**Related:** lock-free, queue, dequeue, CAS, head, node remove

### lock-free concurrent (lock-free concurrent)
**Meaning:** A property of algorithms or data structures where concurrent operations make progress without blocking.
**Usage:** "The lock-free concurrent hash map allows insertions and lookups without mutual exclusion."
**Related:** lock-free, concurrent, hash map, non-blocking, progress, lock-free

### lock-free hash map (lock-free HM)
**Meaning:** A hash map using fine-grained locking or atomic operations to allow concurrent insertions and lookups.
**Usage:** "The lock-free hash map uses split ordered lists for concurrent insert and lookup."
**Related:** lock-free, hash map, concurrent, fine-grained, atomic, split ordered

### lock-free concurrent set (lock-free set)
**Meaning:** A set data structure that supports concurrent insert, remove, and contains without locks.
**Usage:** "A lock-free hash set provides O(1) expected operations without blocking other threads."
**Related:** lock-free, set, concurrent, hash set, non-blocking, lock-free

### lock-free concurrent map (lock-free map)
**Meaning:** A map (key-value) data structure that supports concurrent insert, remove, and lookup without locks.
**Usage:** "A lock-free concurrent map allows multiple threads to insert and lookup without contention."
**Related:** lock-free, map, concurrent, fine-grained, atomic, non-blocking

### lock-free vs lock-based (lock-free vs lock-based)
**Meaning:** Comparison of concurrency strategies; lock-free ensures progress for at least one thread, lock-based uses mutexes.
**Usage:** "Lock-free queues avoid the bottleneck of a global mutex under high contention."
**Related:** lock-free, lock-based, mutex, contention, throughput, scalability

### lock-based (lock-based)
**Meaning:** Concurrency strategy that uses mutual-exclusion locks to protect shared data; every thread acquires the lock before access.
**Usage:** "Lock-based stack uses a mutex to serialize push and pop operations."
**Related:** lock-free, mutex, critical section, serialization, throughput, lock-based

### lock-free progress guarantee (progress guarantee)
**Meaning:** The property that at least one thread makes progress in a finite number of steps; distinguishes lock-free from wait-free.
**Usage:** "Lock-free guarantees that some thread completes its operation, but not necessarily all threads."
**Related:** lock-free, wait-free, obstruction-free, progress, finite steps, guarantee

### obstruction-free (obstruction-free)
**Meaning:** An algorithm where a thread makes progress as long as it runs uninterrupted; stricter than lock-free in some contexts.
**Usage:** "Obstruction-free ensures that a thread unhelpfully interrupted can retry when it gets CPU time."
**Related:** lock-free, wait-free, progress, uninterrupted, thread, retry

### wait-free strict (wait-free)
**Meaning:** Every thread completes its operation in a finite number of its own steps, regardless of other threads' speed.
**Usage:** "Wait-free pop guarantees the caller always returns in bounded steps, even under contention."
**Related:** lock-free, wait-free, finite steps, progress, all threads, bounded

### atomic CAS (atomic compare-and-swap)
**Meaning:** The hardware instruction that atomically compares memory to an expected value and writes a new value if they match.
**Usage:** "Atomic CAS is the foundation of most lock-free algorithms; it returns the old value."
**Related:** atomic, CAS, compare-and-swap, hardware, instruction, lock-free

### atomic LL/SC (atomic load-linked/store-conditional)
**Meaning:** A pair of instructions used in some lock-free algorithms; load-linked reads a word, store-conditional writes only if unchanged.
**Usage:** "LL/SC is used on ARM/POWER for implementing lock-free data structures without CAS."
**Related:** atomic, ARM, POWER, load-linked, store-conditional, lock-free

### atomic fetch-and-add (atomic FA)
**Meaning:** An atomic instruction that reads and increments a memory location, returning the old value; used for counters.
**Usage:** "Atomic fetch-and-add increments the counter and returns the previous value atomically."
**Related:** atomic, fetch-and-add, counter, increment, thread-safe, atomic

### atomic atomic swap (atomic swap)
**Meaning:** An atomic instruction that exchanges the contents of a memory location with a new value and returns the old value.
**Usage:** "Atomic swap exchanges the pointer and returns the old pointer for lock-free manipulation."
**Related:** atomic, swap, exchange, old value, new value, lock-free

### atomic load (atomic load)
**Meaning:** An atomic instruction that reads a memory value without modifying it; may have ordering guarantees.
**Usage:** "Atomic load reads the flag value with acquire ordering for synchronization."
**Related:** atomic, load, read, value, acquire, memory ordering

### atomic store (atomic store)
**Meaning:** An atomic instruction that writes a value to memory without reading the old value; may have ordering guarantees.
**Usage:** "Atomic store writes the new flag with release ordering for synchronization."
**Related:** atomic, store, write, value, release, memory ordering

### atomic read-modify-write (atomic RMW)
**Meaning:** An atomic instruction that reads, modifies, and writes memory in one indivisible operation; includes CAS, FA, swap.
**Usage:** "Atomic RMW instructions are the building blocks of lock-free data structures."
**Related:** atomic, RMW, CAS, fetch-and-add, swap, modify-write

### atomic ordering constraint (atomic ordering)
**Meaning:** A specification of which memory operations are visible across threads; relaxed, acquire, release, seq_cst.
**Usage:** "The atomic ordering constraint determines happens-before relationships between threads."
**Related:** atomic, ordering, happens-before, relaxed, acquire, release, seq_cst