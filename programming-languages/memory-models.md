### ownership (ownership)
**Meaning:** A discipline that determines who is responsible for creating and destroying a resource, typically memory, enforcing single writer / multiple reader access via static or dynamic checks.
**Usage:** "Rust's ownership model prevents data races at compile time."
**Related:** borrowing, move semantics, RAII, garbage collection
**Plain:** Ownership is a rule that decides which part of a program creates a resource, usually memory, and must clean it up. It also controls who may change or read it.
**Simple:** Only the kid who checked out the class hamster may take it home and must bring it back; others can only visit.

### borrowing (borrow)
**Meaning:** Allowing temporary access to a value without transferring ownership, enforced via language rules that may require explicit lifetime annotations.
**Usage:** "In Rust, you can borrow a string immutably multiple times or mutably once."
**Related:** ownership, lifetimes, move semantics, reference counting
**Plain:** Borrowing lets code use a value for a while without taking over responsibility for it. Language rules check that the borrow stays valid.
**Simple:** You borrow a friend's bike for the afternoon. It's still theirs, and you must return it before they need it.

### lifetime (lifetime)
**Meaning:** The scope within which a reference is valid; compilers can enforce that references don't outlive the data they point to.
**Usage:** "The compiler rejected the closure because the borrowed reference doesn't live long enough."
**Related:** ownership, borrowing, move semantics, dangling references
**Plain:** A lifetime is how long a reference to some data stays valid. The compiler (the tool that turns code into a program) can check a reference never outlives the data it points to.
**Simple:** Your concert ticket only works on the show date; once the concert ends, the ticket points to nothing.

### RAII (Resource Acquisition Is Initialization)
**Meaning:** A programming pattern where resource management is tied to object lifetime; resources are released when the owning scope exits.
**Usage:** "Unique_ptr uses RAII to ensure the heap memory is freed when it goes out of scope."
**Related:** ownership, destructors, smart pointers, finalizers
**Plain:** RAII ties a resource, like memory or an open file, to an object's life. When the code block holding that object ends, the resource is released automatically.
**Simple:** A hotel key card stops working the moment you check out, without you having to hand it back.

### move semantics (move)
**Meaning:** Transferring ownership of a resource from one entity to another, typically leaving the source in a valid but empty state; avoids deep copies.
**Usage:** "After std::move, the unique_ptr owns the pointer and the original is left unspecified."
**Related:** ownership, borrowing, copy semantics, unique_ptr
**Plain:** Move semantics hand a resource from one owner to another instead of copying it. The original is left valid but empty, which avoids slow, full copies.
**Simple:** You hand your packed suitcase to a friend. They now carry everything, and your hands are simply empty.

### copy semantics (copy)
**Meaning:** Creating a new independent replica of a value; the original remains unchanged and both copies can be used independently.
**Usage:** "Vec<i32> implements Copy so assigning one vector to another makes a full deep copy."
**Related:** move semantics, ownership, clone, deep copy
**Plain:** Copy semantics make a new, independent duplicate of a value. The original stays unchanged, and both can be used separately.
**Simple:** You photocopy a recipe for a friend. They scribble notes on theirs, and your page stays clean.

### garbage collection (GC)
**Meaning:** Automatic memory reclamation where the runtime periodically identifies and frees unreachable objects; various strategies exist for generation, marking, and sweeping.
**Usage:** "The Go garbage collector uses a concurrent tri-color marking algorithm."
**Related:** reference counting, generational GC, memory pressure, write barrier
**Plain:** Garbage collection is automatic memory cleanup: while a program runs, the system finds data nothing can reach anymore and frees that memory.
**Simple:** A cleaner walks through a café and clears tables where nobody is sitting, leaving occupied tables alone.

### reference counting (refcount)
**Meaning:** Each object tracks how many references point to it; when the count drops to zero, the object is immediately destroyed.
**Usage:** "Python's integer objects use deterministic reference counting with a cycle detector."
**Related:** garbage collection, atomic reference counting, weak references, circular references
**Plain:** With reference counting, each object keeps a count of how many places point to it. When the count drops to zero, the object is destroyed immediately.
**Simple:** A shared photo album counts how many friends saved it. When the last friend deletes their copy, the album is erased right away.

### manual memory management (manual)
**Meaning:** Programmer-explicit allocation and deallocation via API calls (e.g., malloc/free, new/delete); error-prone but offers fine-grained control.
**Usage:** "C developers must pair every malloc with a free to avoid leaks."
**Related:** allocators, memory leaks, buffer overflow, RAII
**Plain:** In manual memory management, the programmer asks for memory and gives it back explicitly. It offers precise control, but forgetting or mistiming a step causes bugs.
**Simple:** You rent a locker and must remember to return the key; forget, and the locker stays locked forever.

### allocator (allocator)
**Meaning:** A customizable component that manages memory regions; applications can plug in arena, pool, or bump allocators to control layout and lifetime.
**Usage:** "The bump allocator advances a pointer through a pre-allocated buffer, freeing the whole region at once."
**Related:** memory pool, arena allocation, custom allocator, memory fragmentation
**Plain:** An allocator is a swappable part that hands out and reclaims memory. Programs can pick different styles, such as clearing a whole region at once, to control layout and timing.
**Simple:** A party organizer reserves a whole room, hands out chairs as guests arrive, then folds them all away at the end.

### memory safety (memory-safe)
**Meaning:** Guarantees that memory accesses are bounds-checked and initialized; languages like Rust and Go enforce this via the type system.
**Usage:** "Memory-safe languages eliminate entire classes of buffer overflow and use-after-free bugs."
**Related:** bounds checking, use-after-free, spatial safety, temporal safety
**Plain:** Memory safety means a program can only touch memory within the right bounds and only after it holds real values. Some languages enforce this through their rules.
**Simple:** A notebook with numbered pages that refuses to let you write past the last page or read a page before writing on it.

### use-after-free (use-after-free)
**Meaning:** Accessing memory after it has been deallocated; a common temporal memory safety bug.
**Usage:** "A use-after-free in the renderer can lead to arbitrary code execution."
**Related:** dangling pointer, double-free, heap corruption, temporal memory safety
**Plain:** Use-after-free is a bug where a program keeps using memory after it has already given it back. That memory may now hold someone else's data.
**Simple:** You return a rental car but later use your old key to grab something from it, and find another family's luggage inside.

### dangling pointer (dangling)
**Meaning:** A pointer that references memory that has already been freed; dereferencing it is undefined behavior.
**Usage:** "The iterator held a dangling pointer after the vector reallocated."
**Related:** use-after-free, null pointer, wild pointer, spatial safety
**Plain:** A dangling pointer is a reference to memory that has already been freed. Following it leads to unpredictable results.
**Simple:** Your contact list still has a friend's old number, but someone else owns it now, and a stranger answers.

### spatial safety (spatial)
**Meaning:** Memory accesses stay within allocated bounds; prevents buffer overflows and out-of-bounds reads/writes.
**Usage:** "Rust's borrow checker provides spatial safety without a garbage collector."
**Related:** bounds checking, array indexing, memory safety, out-of-bounds
**Plain:** Spatial safety means a program only reads and writes memory inside the space it was given, which prevents overflowing into neighboring data.
**Simple:** Each kid in class writes only in their own box on a shared poster and never spills into a neighbor's box.

### temporal safety (temporal)
**Meaning:** Memory is accessed only while it is still alive; prevents use-after-free and double-free errors.
**Usage:** "Smart pointers enforce temporal safety by tracking object lifetime."
**Related:** use-after-free, reference counting, garbage collection, memory safety
**Plain:** Temporal safety means a program only uses memory while it is still valid. That prevents using memory after it was freed, or freeing it twice.
**Simple:** A parking spot can only be used while your ticket is valid; once it expires, you can't park there.

### null pointer (null)
**Meaning:** A pointer value that does not point to any valid object; often represented as 0 or nullptr.
**Usage:** "Dereferencing a null pointer typically causes a segmentation fault."
**Related:** null safety, Option type, Maybe, uninitialized memory
**Plain:** A null pointer is a reference that deliberately points at nothing valid, often written as zero. Trying to follow it usually crashes the program.
**Simple:** You tap a contact's name, but no number is saved, so the call can't go anywhere.

### uninitialized memory (uninitialized)
**Meaning:** Memory that has been allocated but not written to; reading it yields undefined behavior.
**Usage:** "The compiler warns about reading uninitialized stack variables."
**Related:** use-after-free, spatial safety, definite initialization, valgrind
**Plain:** Uninitialized memory has been set aside but never filled with a value. Reading it gives unpredictable results, since it may hold leftover junk.
**Simple:** You grab a mug from the office shelf and drink without looking; it still has someone's old cold coffee.

### definite initialization (init)
**Meaning:** A guarantee that a variable has been written before its first read; enforced by the compiler or runtime.
**Usage:** "C#'s definite assignment analysis ensures every field is initialized before use."
**Related:** uninitialized memory, spatial safety, definite assignment, compiler warnings
**Plain:** Definite initialization guarantees a variable gets a value before anything reads it. The compiler or runtime checks this and stops code that might read an empty one.
**Simple:** A form won't let you press Submit until you've filled in your name, so the name is never blank.

### memory barrier (barrier)
**Meaning:** A CPU or compiler instruction that prevents reordering of memory operations across the barrier; vital for concurrent correctness.
**Usage:** "A release barrier ensures all prior writes are visible before the flag is set."
**Related:** volatile, fence, memory ordering, happens-before
**Plain:** A memory barrier is an instruction that stops the processor or compiler from reshuffling memory reads and writes across it. Programs running several tasks at once need it to stay correct.
**Simple:** A cook must finish plating before ringing the bell, so the waiter never grabs an empty plate.

### happens-before (hb)
**Meaning:** A partial ordering relation in concurrent execution; if action A happens-before B, then A's effects are visible to B.
**Usage:** "Release-acquire synchronization establishes a happens-before relationship between threads."
**Related:** program order, synchronization, memory ordering, race condition
**Plain:** Happens-before is an ordering rule between tasks running at the same time: if A happens-before B, then B is guaranteed to see A's changes.
**Simple:** You post the new menu on the board before calling the staff, so everyone who looks after the call sees it.

### memory ordering (memory order)
**Meaning:** Specifies the visibility guarantees of atomic operations; relaxed, acquire, release, and sequentially consistent are the standard models.
**Usage:** "Release ordering ensures all prior writes are visible before the flag is set."
**Related:** acquire, release, relaxed, memory barrier
**Plain:** Memory ordering sets what guarantees other tasks get about seeing a shared value's changes, and in what order. Standard choices range from relaxed to fully ordered.
**Simple:** One group chat may show messages slightly out of order. Another guarantees everyone sees them in the same order.

### relaxed (memory order relaxed)
**Meaning:** The weakest atomic ordering; provides atomicity but no synchronization or ordering guarantees across threads.
**Usage:** "A relaxed counter increment needs no synchronization with other threads."
**Related:** memory ordering, acquire, release, happens-before
**Plain:** Relaxed is the weakest ordering for shared values: each change happens as one whole step, but nothing guarantees when or in what order other tasks see it.
**Simple:** Several people tally visitors on one clicker. Every click counts, but nobody knows which click happened first.

### acquire (memory order acquire)
**Meaning:** An atomic load or fence that prevents subsequent memory operations from being reordered before it; establishes happens-before from a release store.
**Usage:** "After an acquire load, the thread sees all writes that happened before the matching release store."
**Related:** memory ordering, release, happens-before, fence
**Plain:** An acquire read of a shared value stops later memory steps from being moved before it. Once it sees a value set by a matching release write, it sees everything written before that.
**Simple:** You see the "Food ready" sign, and only then walk to the counter, where every dish is already waiting.

### release (memory order release)
**Meaning:** An atomic store or fence that prevents prior memory operations from being reordered after it; establishes happens-before for an acquire load.
**Usage:** "A release store makes all prior writes visible to any thread that does an acquire load."
**Related:** memory ordering, acquire, happens-before, fence
**Plain:** A release write to a shared value stops earlier memory steps from moving after it. Any task that later reads it with an acquire sees everything written before.
**Simple:** A cook sets out every dish first, then flips the sign to "Food ready", never before.

### sequentially consistent (seq_cst)
**Meaning:** The strongest atomic ordering; all threads see operations in the same global order, providing a coherent total ordering.
**Usage:** "Using seq_cst ensures the easiest correct reasoning about multi-threaded program behavior."
**Related:** memory ordering, acquire, release, relaxed
**Plain:** Sequentially consistent is the strongest ordering for shared values: every task sees all those operations in the same single order, which makes behavior easiest to reason about.
**Simple:** Everyone in a group chat sees all messages in exactly the same order, with no one seeing a reply before the question.

### memory order relaxed (relaxed)
**Meaning:** Weakest atomic ordering; guarantees atomicity but provides no synchronization or ordering constraints between threads.
**Usage:** "Atomic flag with relaxed ordering is suitable for stats counters, not control flow."
**Related:** memory ordering, acquire, release, happens-before
**Plain:** Relaxed memory order is the weakest choice: each update to a shared value happens as one whole step, but there is no promise about ordering between tasks.
**Simple:** Fans tap a like button. The total stays correct, but nobody knows whose tap landed first.

### memory order acquire (acquire)
**Meaning:** An atomic load or fence that prevents subsequent memory operations from being reordered before it; establishes happens-before from a release store.
**Usage:** "After an acquire load, the thread sees all writes that happened before the matching release store."
**Related:** memory ordering, release, happens-before, fence
**Plain:** An acquire read stops later memory steps from being moved before it. When it sees a value from a matching release write, everything written before that write is visible.
**Simple:** You see the mailbox flag is up, open it, and every letter placed inside before the flag went up is there.

### memory order release (release)
**Meaning:** An atomic store or fence that prevents prior memory operations from being reordered after it; establishes happens-before for an acquire load.
**Usage:** "A release store makes all prior writes visible to any thread that does an acquire load."
**Related:** memory ordering, acquire, happens-before, fence
**Plain:** A release write stops earlier memory steps from moving after it. A task that later reads the value with an acquire sees all the writes made before it.
**Simple:** You put every letter in the mailbox first, then raise the flag, never the other way round.

### hazard pointer (hazard pointer)
**Meaning:** A lock-free memory reclamation technique where threads declare which nodes they are accessing; retired nodes are reclaimed only when no hazard pointers reference them.
**Usage:** "The lock-free stack uses hazard pointers to safely retire popped nodes."
**Related:** lock-free, memory reclamation, safe memory reclamation, reference counting
**Plain:** With hazard pointers, each task announces which items it is currently using. Removed items are only freed once no task has announced it is using them.
**Simple:** Guests put a "still eating" card on their plate; staff only clear plates without a card.

### epoch-based reclamation (EBR)
**Meaning:** A lock-free memory reclamation scheme that defers node reclamation until all threads have passed through a quiescent epoch.
**Usage:** "In EBR, a thread marks its last entry into a critical section; nodes from earlier epochs can be freed."
**Related:** lock-free, memory reclamation, hazard pointer, reference counting
**Plain:** Epoch-based reclamation delays freeing removed items until every task has moved past the time period when it might have been using them.
**Simple:** A museum waits until every visitor from the morning tour group has left before taking down the old exhibit.

### quiescent state (quiescent)
**Meaning:** A program point where a thread is guaranteed not to access a particular data structure; used in lock-free reclamation.
**Usage:** "A thread quiesces when it finishes its current critical section and before it starts a new one."
**Related:** epoch-based reclamation, hazard pointer, lock-free, memory reclamation
**Plain:** A quiescent state is a point in a program where a task is guaranteed not to be touching a particular shared structure. Cleanup schemes use these points to know freeing is safe.
**Simple:** A cashier steps away from the register between customers, the moment a manager can safely swap the cash drawer.

### read-copy-update (RCU)
**Meaning:** A lock-free synchronization mechanism where readers hold a reference to old data; writers create new data and call a callback after a grace period.
**Usage:** "RCU is used in the Linux kernel for updating global data structures without stopping all CPUs."
**Related:** lock-free, synchronization, grace period, read-write lock
**Plain:** In read-copy-update, readers keep using the old data while a writer builds a new copy and swaps it in. The old copy is freed only after a waiting period, once earlier readers are finished.
**Simple:** A café hangs a new menu beside the old one and removes the old one once everyone reading it has ordered.

### read-write lock (rwlock)
**Meaning:** A lock that allows many concurrent readers or one exclusive writer; favors higher throughput when reads are frequent.
**Usage:** "The database uses a read-write lock so many sessions can read while one writes."
**Related:** mutex, read preference, write preference, scalability
**Plain:** A read-write lock lets many tasks read shared data at the same time, or one task write alone. It helps when reading happens much more often than writing.
**Simple:** Many people can read the class notice board at once, but when a teacher updates it, everyone steps back.

### read preference (read preference)
**Meaning:** A policy in read-write locks that allows multiple readers to proceed while writers wait; reduces writer starvation.
**Usage:** "A read-preferring rwlock lets new readers jump ahead of waiting writers."
**Related:** rwlock, lock, writer starvation, read-write
**Plain:** Read preference is a policy in a read-write lock that lets readers keep going while writers wait, so reading stays fast but writers may wait a long time.
**Simple:** Visitors keep crowding the notice board, and the teacher holding an update must wait until nobody is reading.

### write preference (write preference)
**Meaning:** A policy in read-write locks that allows waiting writers to proceed before new readers; prevents reader starvation.
**Usage:** "A write-preferring rwlock ensures writers eventually get access despite continuous readers."
**Related:** rwlock, lock, reader starvation, write-write
**Plain:** Write preference is a policy in a read-write lock where a waiting writer goes before newly arriving readers, so the writer isn't stuck forever behind a stream of readers.
**Simple:** When the teacher arrives to update the board, new readers wait until the update is done.

### seqlock (seqlock)
**Meaning:** A readers-writer lock optimized for read-heavy workloads; writers increment a sequence number before and after modification.
**Usage:** "Seqlock allows lock-free reads; the reader re-reads if the sequence changed during access."
**Related:** lock, rwlock, sequence number, consistency
**Plain:** A seqlock is a lock for data that is read much more than written. Writers bump a counter before and after changing the data, so readers can tell if a change happened.
**Simple:** A scoreboard flashes while being updated; if you glance and it flashed, you look again.

### seqlock reader (seqlock read)
**Meaning:** A read-side critical section that records the sequence number before and after accessing data; detects stale reads.
**Usage:** "The seqlock reader checks that the sequence number didn't change between the two reads."
**Related:** seqlock, lock-free read, sequence number, detect stale
**Plain:** A seqlock reader notes the counter before and after reading the data. If the counter changed, the read may be stale, so it reads again.
**Simple:** You check the scoreboard's update number, read the score, check the number again, and reread if it changed.

### seqlock writer (seqlock write)
**Meaning:** A write-side critical section that increments the sequence number before and after updating data; blocks new readers during write.
**Usage:** "The seqlock writer increments seq before modifying and after, blocking new readers."
**Related:** seqlock, lock-free write, sequence number, block readers
**Plain:** A seqlock writer increases the counter before updating the data and again after. Readers who notice the change know to retry, and other writers wait their turn.
**Simple:** The scorekeeper flips a "changing" sign, updates the score, then flips it back, so viewers know when to look again.

### memory reclamation (memory reclamation)
**Meaning:** The problem of safely reclaiming memory from retired nodes in lock-free data structures; several algorithms exist.
**Usage:** "Effective memory reclamation is essential for high-performance lock-free linked lists."
**Related:** lock-free, hazard pointer, RCU, reference counting
**Plain:** Memory reclamation is the problem of safely freeing removed items in shared structures that tasks use without locks, since another task might still be using them. Several methods exist.
**Simple:** A waiter wants to clear a plate, but can't be sure the guest is finished eating yet.

### lock-free data structure (lock-free ds)
**Meaning:** A data structure that guarantees progress for at least one thread without mutual-exclusion locks; often uses atomics.
**Usage:** "A lock-free queue allows concurrent enqueues and dequeues without a global mutex."
**Related:** atomic, CAS, lock-free, concurrent
**Plain:** A lock-free data structure lets many tasks use it without waiting on locks, and guarantees that at least one of them always makes progress.
**Simple:** A busy self-checkout where shoppers never queue for one key; at any moment, someone is always paying.

### wait-free queue (wait-free qs)
**Meaning:** A queue where every enqueue and dequeue operation completes in a finite number of steps, regardless of other threads' speed.
**Usage:** "The wait-free ring buffer ensures every producer finishes enqueue in bounded steps."
**Related:** wait-free, lock-free, concurrent, bounded steps
**Plain:** In a wait-free queue, every add and remove finishes within a limited number of steps, no matter how slow or fast other tasks are.
**Simple:** Every person in a ticket line gets served within a fixed number of moves, even if someone ahead freezes.

### Michael-Scott queue (MS-queue)
**Meaning:** A non-blocking, lock-free circular queue; one of the most cited lock-free FIFO queue implementations.
**Usage:** "The Michael-Scott queue provides O(1) enqueue and dequeue without locks."
**Related:** lock-free, queue, FIFO, non-blocking
**Plain:** The Michael-Scott queue is a well-known first-in, first-out queue that many tasks can use at once without locks.
**Simple:** Customers join the back of a line and are served from the front, while helpers add and remove people without stopping the line.

### treiber stack (Treiber stack)
**Meaning:** A lock-free LIFO stack using compare-and-swap; one of the simplest lock-free data structures.
**Usage:** "The Treiber stack uses a single CAS to push and pop without a lock."
**Related:** lock-free, stack, LIFO, CAS
**Plain:** A Treiber stack is a simple lock-free stack where the newest item comes off first. Adding and removing use a check-and-swap step on the top item.
**Simple:** You put a plate on top of a pile only if the top plate is still the one you saw; otherwise you look again.

### safe memory reclamation (SMR)
**Meaning:** Techniques that ensure retired nodes in lock-free structures are not reclaimed while any thread might still access them.
**Usage:** "Hazard pointers and EBR are two SMR schemes used in production lock-free libraries."
**Related:** lock-free, hazard pointer, RCU, memory reclamation
**Plain:** Safe memory reclamation is a set of methods ensuring that items removed from a lock-free structure are not freed while any task might still be using them.
**Simple:** A library won't recycle a book until every reader who might still have it has checked out.

### quiescent period (quiescent period)
**Meaning:** A time window during which no threads access a shared data structure; used by EBR to determine when nodes can be freed.
**Usage:** "After the quiescent period, nodes from the previous epoch can be safely reclaimed."
**Related:** epoch-based reclamation, grace period, quiescent state, memory reclamation
**Plain:** A quiescent period is a stretch of time during which no task touches a shared structure. Epoch-based cleanup uses it to decide when old items can be freed.
**Simple:** The museum closes for the night, and with no visitors inside, staff can safely take down an old exhibit.

### grace period (grace period)
**Meaning:** A period after which all threads have passed through a quiescent state; in RCU, after a grace period, old memory can be freed.
**Usage:** "RCU calls the callback after a grace period so callers can free the old data structures."
**Related:** RCU, quiescent period, callback, old data
**Plain:** A grace period lasts until every task has passed through a point where it is not using shared data. In read-copy-update, old memory can then be freed.
**Simple:** The old menu stays on the wall until every customer who was reading it has ordered; then it comes down.

### RCU read lock (RCU read)
**Meaning:** A lightweight read-side primitive that marks the start of an RCU read-side critical section; typically just disables preemption.
**Usage:** "rcu_read_lock() enters an RCU read-side critical section; rcu_read_unlock() exits."
**Related:** RCU, read-side critical section, preemption, grace period
**Plain:** An RCU read lock is a very cheap marker showing where a reader starts using shared data in read-copy-update. It often just keeps the task from being paused and swapped out.
**Simple:** A reader holds up a hand saying "I'm reading," so the old menu won't be taken down yet.

### RCU read unlock (RCU read unlock)
**Meaning:** A lightweight read-side primitive that marks the end of an RCU read-side critical section; re-enables preemption if disabled.
**Usage:** "rcu_read_unlock() exits the RCU read-side critical section and re-enables preemption."
**Related:** RCU, read-side critical section, preemption, grace period
**Plain:** An RCU read unlock marks the end of a reader's use of shared data in read-copy-update, letting the task be paused and swapped out again if that was blocked.
**Simple:** The reader lowers their hand, signaling they've finished, so the old menu can come down once everyone else is done.

### RCU callback (RCU callback)
**Meaning:** A function registered with RCU that is invoked after a grace period; used to free old data structures.
**Usage:** "call_rcu() registers a callback that runs after a grace period to free the memory."
**Related:** RCU, grace period, callback, old data
**Plain:** An RCU callback is a function handed to read-copy-update that runs after the grace period ends, usually to free old data.
**Simple:** You leave a note: "Throw away the old menu after everyone's ordered." Staff follow it once that happens.

### RCU synchronize (RCU sync)
**Meaning:** A blocking call that waits for a grace period to complete; ensures all prior readers have finished.
**Usage:** "synchronize_rcu() blocks until all pre-existing readers have exited their critical sections."
**Related:** RCU, grace period, block, wait
**Plain:** RCU synchronize is a call that pauses the caller until a grace period ends, so every reader that started earlier has finished.
**Simple:** The manager waits by the old menu until every customer who was reading it has ordered, then removes it.

### lock-free linked list (lock-free LL)
**Meaning:** A singly or doubly linked list where insertions and deletions use atomic operations; no global lock is held.
**Usage:** "The lock-free linked list uses CAS to splice nodes without stopping other threads."
**Related:** lock-free, linked list, CAS, splice
**Plain:** A lock-free linked list is a chain of items where adding and removing use single uninterruptible steps, so no task ever holds a lock over the whole list.
**Simple:** People in a conga line let newcomers slip in between them without stopping the whole line to rearrange.

### lock-free stack (lock-free stack)
**Meaning:** A stack where push and pop operations use atomic CAS; at least one thread makes progress without a lock.
**Usage:** "The lock-free stack uses a CAS-based top pointer for lock-free push/pop."
**Related:** lock-free, stack, CAS, pop
**Plain:** A lock-free stack is a pile where adding and removing items use a check-and-swap step instead of a lock, so at least one task always makes progress.
**Simple:** Two kids add plates to a pile; each only places theirs if the top hasn't changed, otherwise they try again.

### lock-free queue (lock-free queue)
**Meaning:** A queue where enqueue and dequeue use atomic operations; concurrent access without mutual exclusion.
**Usage:** "A lock-free circular buffer supports multiple producers and consumers without a mutex."
**Related:** lock-free, queue, enqueue, dequeue
**Plain:** A lock-free queue lets tasks add items at the back and remove them at the front using single uninterruptible steps, without taking turns through a lock.
**Simple:** Several cooks put orders on a rail while several waiters take them off, and nobody waits for a key.

### Michael-Scott queue (MS queue)
**Meaning:** A non-blocking FIFO queue based on the Michael-Scott algorithm; uses CAS on head/tail pointers.
**Usage:** "The MS queue is a widely-used lock-free FIFO queue for producer-consumer patterns."
**Related:** lock-free, queue, FIFO, non-blocking
**Plain:** The MS queue is a first-in, first-out queue built on the Michael-Scott method. It uses check-and-swap steps on its front and back positions instead of locks.
**Simple:** Bakers add loaves at one end of a conveyor and packers take them from the other, without stopping the belt.

### lock-free stack push (lock-free push)
**Meaning:** The operation of adding an element to the top of a lock-free stack using CAS.
**Usage:** "lock-free stack push does a CAS on the top pointer to link the new node."
**Related:** lock-free, stack, push, CAS
**Plain:** Lock-free push adds an item to the top of a lock-free stack. It swaps in the new top only if the top hasn't changed since it looked; otherwise it retries.
**Simple:** You add a book to a pile only if the top book is still the one you saw; if not, you check again.

### lock-free stack pop (lock-free pop)
**Meaning:** The operation of removing the top element from a lock-free stack using CAS.
**Usage:** "lock-free stack pop does a CAS on the top pointer to unlink and return the old top."
**Related:** lock-free, stack, pop, CAS
**Plain:** Lock-free pop removes the top item from a lock-free stack. It swaps the top to the next item only if nobody changed it meanwhile; otherwise it retries.
**Simple:** You take the top book from a pile only if it's still the one you saw; if someone swapped it, try again.

### lock-free queue enqueue (lock-free enqueue)
**Meaning:** The operation of adding an element to the rear of a lock-free queue using CAS on the tail pointer.
**Usage:** "lock-free queue enqueue CASes the tail pointer to append the new node."
**Related:** lock-free, queue, enqueue, CAS
**Plain:** Lock-free enqueue adds an item to the back of a lock-free queue by swapping the back position to the new item, only if it hasn't changed meanwhile.
**Simple:** You step into line behind the last person only if they're still last; if someone just joined, you go behind them.

### lock-free queue dequeue (lock-free dequeue)
**Meaning:** The operation of removing an element from the front of a lock-free queue using CAS on the head pointer.
**Usage:** "lock-free queue dequeue CASes the head pointer to remove and return the old head node."
**Related:** lock-free, queue, dequeue, CAS
**Plain:** Lock-free dequeue removes the item at the front of a lock-free queue by moving the front position forward, only if nobody else already took it.
**Simple:** A clerk calls the front customer only if they're still at the front; if another clerk took them, the clerk calls the next one.

### lock-free concurrent (lock-free concurrent)
**Meaning:** A property of algorithms or data structures where concurrent operations make progress without blocking.
**Usage:** "The lock-free concurrent hash map allows insertions and lookups without mutual exclusion."
**Related:** lock-free, concurrent, hash map, progress
**Plain:** Lock-free concurrent describes algorithms or data structures where many tasks running at once keep making progress without stopping to wait for each other.
**Simple:** Shoppers at self-checkouts never wait for a single shared key; someone is always finishing a purchase.

### lock-free hash map (lock-free HM)
**Meaning:** A hash map using fine-grained locking or atomic operations to allow concurrent insertions and lookups.
**Usage:** "The lock-free hash map uses split ordered lists for concurrent insert and lookup."
**Related:** lock-free, hash map, concurrent, fine-grained
**Plain:** A lock-free hash map stores key-value pairs and lets many tasks add and look up entries at once, using uninterruptible steps instead of one big lock.
**Simple:** Many people add and look up words in a shared dictionary at once, without anyone locking the whole book.

### lock-free concurrent set (lock-free set)
**Meaning:** A set data structure that supports concurrent insert, remove, and contains without locks.
**Usage:** "A lock-free hash set provides O(1) expected operations without blocking other threads."
**Related:** lock-free, set, concurrent, hash set
**Plain:** Several tasks can add, remove or look up unique items in one shared collection without locking it. The group keeps making progress even if one task has to retry.
**Simple:** One task pauses halfway through adding a player ID. Another can still add a different ID without waiting for the first to release a lock.

### lock-free concurrent map (lock-free map)
**Meaning:** A map (key-value) data structure that supports concurrent insert, remove, and lookup without locks.
**Usage:** "A lock-free concurrent map allows multiple threads to insert and lookup without contention."
**Related:** lock-free, map, concurrent, fine-grained
**Plain:** A lock-free concurrent map stores items by key and lets many tasks add, remove and look them up at the same time without locks.
**Simple:** Many guests check in and out of a hotel's key rack at once, each grabbing their own hook without waiting.

### lock-free vs lock-based (lock-free vs lock-based)
**Meaning:** Comparison of concurrency strategies; lock-free ensures progress for at least one thread, lock-based uses mutexes.
**Usage:** "Lock-free queues avoid the bottleneck of a global mutex under high contention."
**Related:** lock-free, lock-based, mutex, contention
**Plain:** Two ways to let several parts of a program (threads) share data. Lock-based makes each wait its turn for a lock; lock-free avoids locks and guarantees at least one thread keeps moving forward.
**Simple:** One bathroom key means everyone waits in line. With no key, people may bump into each other, but someone always gets through.

### lock-based (lock-based)
**Meaning:** Concurrency strategy that uses mutual-exclusion locks to protect shared data; every thread acquires the lock before access.
**Usage:** "Lock-based stack uses a mutex to serialize push and pop operations."
**Related:** lock-free, mutex, critical section, lock-based
**Plain:** Several parts of a program running at once (threads) share data by taking a lock first. Only the thread holding the lock may touch the data; the others wait until it is released.
**Simple:** Kids share one diary. Whoever holds the only pen writes; everyone else waits until the pen is handed back.

### lock-free progress guarantee (progress guarantee)
**Meaning:** The property that at least one thread makes progress in a finite number of steps; distinguishes lock-free from wait-free.
**Usage:** "Lock-free guarantees that some thread completes its operation, but not necessarily all threads."
**Related:** lock-free, wait-free, obstruction-free, progress
**Plain:** A promise that, among threads sharing data, at least one finishes its step within a limited number of moves. Unlike stricter wait-free code, some individual threads may still have to retry repeatedly.
**Simple:** Shoppers grab for the last few sale items. Someone always walks away with one, though an unlucky shopper may keep reaching and missing.

### obstruction-free (obstruction-free)
**Meaning:** An algorithm where a thread makes progress as long as it runs uninterrupted; stricter than lock-free in some contexts.
**Usage:** "Obstruction-free ensures that a thread unhelpfully interrupted can retry when it gets CPU time."
**Related:** lock-free, wait-free, progress, thread
**Plain:** A way of sharing data where a thread is guaranteed to finish its work if it gets to run alone for a while. If others keep interrupting, it may have to retry.
**Simple:** You can finish a puzzle whenever nobody else touches the table. If people keep bumping it, you start that piece again.

### wait-free strict (wait-free)
**Meaning:** Every thread completes its operation in a finite number of its own steps, regardless of other threads' speed.
**Usage:** "Wait-free pop guarantees the caller always returns in bounded steps, even under contention."
**Related:** lock-free, wait-free, finite steps, bounded
**Plain:** A guarantee that every thread finishes its operation within a limited number of its own steps, no matter how fast or slow the other threads are.
**Simple:** Each shopper has their own checkout lane, so everyone finishes in their own steps, however slowly the other shoppers move.

### atomic CAS (atomic compare-and-swap)
**Meaning:** The hardware instruction that atomically compares memory to an expected value and writes a new value if they match.
**Usage:** "Atomic CAS is the foundation of most lock-free algorithms; it returns the old value."
**Related:** atomic, CAS, compare-and-swap, lock-free
**Plain:** A single processor instruction that checks whether a memory spot still holds an expected value and, only if it does, replaces it with a new value, all in one unbreakable step.
**Simple:** You erase the whiteboard score only if it still says 5. If someone changed it, you leave it and look again.

### atomic LL/SC (atomic load-linked/store-conditional)
**Meaning:** A pair of instructions used in some lock-free algorithms; load-linked reads a word, store-conditional writes only if unchanged.
**Usage:** "LL/SC is used on ARM/POWER for implementing lock-free data structures without CAS."
**Related:** atomic, ARM, POWER, lock-free
**Plain:** A pair of processor instructions: the first reads a value and starts watching it; the second writes a new value only if nothing changed that spot since the read.
**Simple:** You note the cookie count, then add one only if nobody touched the jar since you looked. Otherwise your update is cancelled.

### atomic fetch-and-add (atomic FA)
**Meaning:** An atomic instruction that reads and increments a memory location, returning the old value; used for counters.
**Usage:** "Atomic fetch-and-add increments the counter and returns the previous value atomically."
**Related:** atomic, fetch-and-add, counter, increment
**Plain:** A single processor instruction that adds to a number in memory and hands back the number it held before, in one unbreakable step, so shared counters never lose updates.
**Simple:** At the deli, you pull a ticket. You get the current number and the machine moves to the next, so no two people match.

### atomic atomic swap (atomic swap)
**Meaning:** An atomic instruction that exchanges the contents of a memory location with a new value and returns the old value.
**Usage:** "Atomic swap exchanges the pointer and returns the old pointer for lock-free manipulation."
**Related:** atomic, swap, exchange, lock-free
**Plain:** A single processor instruction that puts a new value into a memory spot and returns whatever was there before, in one unbreakable step.
**Simple:** You drop your coat on the hook and grab the coat already hanging there in one motion, so nobody slips in between.

### atomic load (atomic load)
**Meaning:** An atomic instruction that reads a memory value without modifying it; may have ordering guarantees.
**Usage:** "Atomic load reads the flag value with acquire ordering for synchronization."
**Related:** atomic, load, acquire, memory ordering
**Plain:** A processor instruction that reads a value from memory in one piece, without changing it, so it never sees a half-written value. It can also carry rules about ordering with other threads' work.
**Simple:** You glance at the scoreboard and read either the old score or the new one, never a half-changed mix of both.

### atomic store (atomic store)
**Meaning:** An atomic instruction that writes a value to memory without reading the old value; may have ordering guarantees.
**Usage:** "Atomic store writes the new flag with release ordering for synchronization."
**Related:** atomic, store, release, memory ordering
**Plain:** A processor instruction that writes a value to memory in one piece, so other threads see either the old value or the new one, never a mix. It may carry ordering rules.
**Simple:** You flip a sign from Closed to Open in one move. Anyone looking sees one word or the other, never a jumble.

### atomic read-modify-write (atomic RMW)
**Meaning:** An atomic instruction that reads, modifies, and writes memory in one indivisible operation; includes CAS, FA, swap.
**Usage:** "Atomic RMW instructions are the building blocks of lock-free data structures."
**Related:** atomic, RMW, CAS, swap
**Plain:** An instruction that reads a memory value, changes it and writes it back as one unbreakable step, so no other thread can sneak in between. Compare-and-swap, fetch-and-add and swap are examples.
**Simple:** You take the last cookie, eat half and put half back in one quick move, before any sibling can reach into the jar.

### atomic ordering constraint (atomic ordering)
**Meaning:** A specification of which memory operations are visible across threads; relaxed, acquire, release, seq_cst.
**Usage:** "The atomic ordering constraint determines happens-before relationships between threads."
**Related:** happens-before, relaxed, acquire, release
**Plain:** A setting on a shared-memory operation that says which other memory changes must be visible to other threads around it. Options range from relaxed (no ordering) to strict, fully ordered.
**Simple:** You post Dinner ready only after setting the table, so anyone who reads the note can count on finding plates.

### shallow copy vs deep copy
**Meaning:** A shallow copy duplicates only the top-level object, so nested objects are still shared by reference; a deep copy recursively duplicates everything it references. Mutating nested data in a shallow copy also changes the original.
**Usage:** "The spread operator is only a shallow copy, so editing the nested settings changed the original."
**Related:** reference semantics, value semantics, immutability, aliasing
**Plain:** A shallow copy copies the outer container but still shares the items inside; a deep copy duplicates everything, inside and out.
**Simple:** Copying a folder of shortcuts versus copying the actual files they point to.

### borrow checker
**Meaning:** The part of the Rust compiler that enforces ownership and borrowing rules: any number of shared references or one mutable reference, and no reference outliving its data. It prevents data races and use-after-free at compile time.
**Usage:** "The borrow checker won't let me push to the vector while I'm holding a reference into it."
**Related:** borrowing (borrow), ownership (ownership), lifetime (lifetime), Rust
**Plain:** A strict checker in the Rust language that refuses to build a program if two parts could misuse the same memory unsafely.
**Simple:** A library rule: many people may read a book at once, but only one may write in it, and only when nobody's reading.

### unique_ptr and shared_ptr (C++ smart pointers)
**Meaning:** C++ standard smart pointers: unique_ptr owns an object exclusively and deletes it when destroyed, and can only be moved; shared_ptr shares ownership through a reference count, deleting the object when the last owner goes away.
**Usage:** "Return a unique_ptr; nothing else needs to share ownership of the parser."
**Related:** smart pointer (smart pointer), RAII (Resource Acquisition Is Initialization), reference counting, weak_ptr
**Plain:** Two C++ tools that automatically free memory: one for when a single owner holds something, one for when several share it.
**Simple:** A rented car with one driver returns when they're done; a shared car returns only when the last passenger leaves.

### value semantics vs reference semantics
**Meaning:** With value semantics, assigning or passing a variable copies its data, so copies are independent; with reference semantics, both names refer to the same object, so changes through one are visible through the other.
**Usage:** "Swift structs have value semantics, so mutating the copy doesn't touch the original array."
**Related:** mutable vs immutable (mutability), pass by value vs pass by reference, deep copy
**Plain:** Either a copy gives you your own separate version, or both names point to the same single thing that both see change.
**Simple:** Photocopying a document versus sharing an online document link: edits to the photocopy stay private, edits online everyone sees.

### memory-safe language
**Meaning:** A language whose normal code cannot read or write invalid memory, thanks to garbage collection, bounds checks or compile-time ownership rules, for example Rust, Go, Java, C# and Swift. Security agencies recommend them for new software; unsafe blocks and native libraries can still break the guarantee.
**Usage:** "Write the new parser in a memory-safe language, since it handles untrusted files."
**Related:** memory safety, Rust, ownership, use-after-free
**Plain:** A programming language that prevents a whole group of dangerous mistakes in how programs use memory.
**Simple:** A kitchen knife with a finger guard: you can still cook badly, but you won't lose a finger.
