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
**Meaning:** A lock-free first-in, first-out queue published by Maged Michael and Michael Scott in 1996. It is a linked list whose head and tail pointers are changed with compare-and-swap, and it is the basis of many concurrent queues, such as Java's ConcurrentLinkedQueue.
**Usage:** "The Michael-Scott queue provides O(1) enqueue and dequeue without locks."
**Related:** lock-free, compare-and-swap, FIFO, ABA problem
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

### stack vs heap
**Meaning:** The stack holds data of active function calls and is freed automatically when each call returns. The heap holds data that can outlive a call, managed by you or a garbage collector, and is more flexible but slower to allocate.
**Usage:** "That array is too big for the stack, put it on the heap."
**Related:** stack frame (activation record), heap allocation (dynamic memory), stack overflow, garbage collection
**Plain:** Two kinds of program memory: a tidy one that cleans itself up after each task, and a roomy one for things that must stay longer.
**Simple:** A stack of trays you take from the top, versus a storage room where you put things anywhere and must remember them.

### stack frame (activation record)
**Meaning:** The block on the call stack belonging to one function call, holding its parameters, locals, saved registers and return address. It is created on entry and discarded on return, and debuggers show one per level.
**Usage:** "Go up one stack frame in the debugger and check what the caller passed."
**Related:** call stack, local variable, stack trace, calling convention
**Plain:** The workspace set aside for one running function, including where to go back when it's done.
**Simple:** A bookmark with notes for each task you paused, piled up with the latest on top.

### stack overflow
**Meaning:** A failure that happens when the call stack runs out of space, usually from recursion that is too deep or never ends, or very large local arrays. Some languages raise an error, C programs typically crash.
**Usage:** "Stack overflow again, the recursive getter is calling itself."
**Related:** recursion, base case, stack frame (activation record), tail call optimization
**Plain:** The program piled up too many unfinished tasks and ran out of room for them.
**Simple:** A stack of plates that keeps growing until it hits the ceiling.

### heap allocation (dynamic memory)
**Meaning:** Requesting memory at run time, for sizes or lifetimes not known when compiling. It is freed by hand, by an owning object or by a garbage collector, and frequent small allocations can cost noticeable time.
**Usage:** "There's a heap allocation on every frame in that loop, reuse the buffer."
**Related:** stack vs heap, malloc and free, garbage collection, memory pool (object pool)
**Plain:** The program asks for extra space while running and keeps it as long as it needs it.
**Simple:** Renting a storage unit once you know how much stuff you have, and handing it back later.

### malloc and free
**Meaning:** The C standard library functions for heap memory. malloc returns a pointer to an uninitialized block or NULL if it fails, and free gives it back. Each successful allocation should be freed exactly once.
**Usage:** "Check what malloc returns, and make sure every path reaches the free."
**Related:** heap allocation (dynamic memory), memory leak, double free, dangling pointer
**Plain:** In the C language, one command borrows a piece of memory and the other returns it.
**Simple:** Borrowing a library book: you must return it, and you can't return the same copy twice.

### memory leak
**Meaning:** Memory that a program no longer needs but never releases. In C it is an allocation without free, and in garbage-collected languages an object still referenced by a forgotten list, cache or listener.
**Usage:** "Memory climbs all night, something keeps adding to that cache and never removes it."
**Related:** heap dump, reference cycle (circular reference, retain cycle), weak reference, garbage collection
**Plain:** The program holds on to memory it is done with, so it slowly needs more and more.
**Simple:** Never throwing out old newspapers until there is no room left to sit.

### double free
**Meaning:** Releasing the same heap block twice, which is undefined behavior in C and C++. It can corrupt the allocator and cause crashes far away or security holes. Clear ownership and smart pointers prevent it, and memory checkers detect it.
**Usage:** "Both objects think they own the buffer, that's your double free."
**Related:** malloc and free, dangling pointer, ownership, AddressSanitizer
**Plain:** A program gives back the same piece of memory twice, which confuses its bookkeeping.
**Simple:** Checking out of a hotel room twice: the second time you may be evicting the next guest.

### buffer overflow (out-of-bounds write)
**Meaning:** Writing beyond the end of an array or buffer, overwriting neighboring memory. It causes crashes and serious vulnerabilities in C and C++, and is prevented by bounds checks, safer library functions or memory-safe languages.
**Usage:** "The name field is copied without a length check, that's a buffer overflow waiting to happen."
**Related:** bounds checking, memory safety, AddressSanitizer, segmentation fault (segfault, access violation)
**Plain:** More data is put into a space than fits, and the extra spills over whatever is next to it.
**Simple:** Writing past the edge of your box on a form and covering up the answer in the next box.

### bounds checking
**Meaning:** A run-time test that an index lies within an array before it is used. Java, Python and Rust do it by default and raise an error or panic, while plain C does not check.
**Usage:** "Thanks to bounds checking we got a clear exception instead of silently reading garbage."
**Related:** buffer overflow (out-of-bounds write), index (subscript), memory safety, off-by-one error (fencepost error)
**Plain:** The program makes sure a position really exists before reading or writing there.
**Simple:** An elevator that refuses to go to floor 12 in a building with ten floors.

### null pointer dereference
**Meaning:** Trying to read or write through a pointer or reference that points to nothing. Java throws NullPointerException, while in C and C++ it is undefined behavior that usually crashes. Checks and non-nullable types prevent it.
**Usage:** "The lookup can return null, you're dereferencing it without checking."
**Related:** null safety, optional type, segmentation fault (segfault, access violation), pointer
**Plain:** The program tries to use something that isn't there and usually stops.
**Simple:** Following a signpost with no address on it and trying to knock on the door anyway.

### segmentation fault (segfault, access violation)
**Meaning:** A crash raised when a program touches memory it isn't allowed to access, called a segmentation fault on Unix-like systems and an access violation on Windows. Bad pointers and out-of-bounds indexes are typical causes.
**Usage:** "It segfaults on exit, run it under a debugger and get the backtrace."
**Related:** null pointer dereference, wild pointer, buffer overflow (out-of-bounds write), core dump
**Plain:** The operating system stops a program that tried to reach into memory that isn't its to use.
**Simple:** Trying to open a door in a building where your key card has no access: security steps in at once.

### wild pointer
**Meaning:** A pointer that was never given a valid address, so it holds whatever value happened to be there. Using it reads or corrupts random memory. Initializing pointers, to NULL if nothing else, makes mistakes visible.
**Usage:** "That pointer is only set in one branch, otherwise it's wild."
**Related:** dangling pointer, uninitialized variable, null pointer dereference, segmentation fault (segfault, access violation)
**Plain:** A pointer that points somewhere random because nobody ever told it where to point.
**Simple:** A scrap of paper with leftover digits that someone dials as if it were a friend's number.

### garbage collector pause (stop-the-world)
**Meaning:** A period where a garbage collector halts application threads to do its work safely. Modern collectors shorten pauses by working concurrently, but latency-sensitive programs still measure and tune them.
**Usage:** "Those latency spikes line up with the collector's stop-the-world pauses."
**Related:** garbage collection, generational garbage collection, latency, allocation-free code (zero allocation)
**Plain:** The program briefly freezes while it cleans up memory it no longer uses.
**Simple:** A shop that closes the doors for a moment so staff can clear the aisles.

### mark and sweep
**Meaning:** A garbage collection method that first marks every object reachable from the roots, then reclaims everything unmarked. It handles reference cycles, and variants compact memory or run alongside the program.
**Usage:** "Cycles don't matter here, mark and sweep collects them if nothing reaches them."
**Related:** GC root, reachability, generational garbage collection, memory fragmentation
**Plain:** The cleaner first tags everything still in use, then throws away all that has no tag.
**Simple:** Clearing an office fridge: stick a dot on food someone claims, then throw out whatever has no dot.

### generational garbage collection
**Meaning:** A collection strategy based on the observation that most objects die young. New objects are collected often and cheaply, and survivors are promoted to an older area that is collected less frequently.
**Usage:** "These objects live just long enough to get promoted, which makes collections expensive."
**Related:** mark and sweep, garbage collector pause (stop-the-world), young generation, object lifetime
**Plain:** Memory cleanup that checks recently created things often, because they usually become useless quickly.
**Simple:** You empty the kitchen trash daily but sort through the attic only once in a while.

### GC root
**Meaning:** A reference the garbage collector treats as a starting point, such as local variables on active stacks, global or static fields and native handles. Anything reachable from a root is kept alive.
**Usage:** "The heap dump shows a static map as the GC root holding all those sessions."
**Related:** reachability, mark and sweep, heap dump, memory leak
**Plain:** The things a program surely still uses, from which the cleaner starts looking for what else must be kept.
**Simple:** The hooks in the ceiling: whatever hangs from them, directly or through other items, doesn't fall.

### reachability
**Meaning:** Whether an object can be reached from a GC root by following references. Garbage collectors keep reachable objects even if the program will never use them again, which explains most leaks in managed languages.
**Usage:** "It isn't collected because it's still reachable through the event listener."
**Related:** GC root, strong reference, weak reference, mark and sweep
**Plain:** An object is kept as long as there is some path of links leading to it.
**Simple:** A balloon stays as long as a string connects it, however many knots away, to someone's hand.

### tracing vs reference counting
**Meaning:** Two basic ways to find dead objects. Tracing follows references from the roots and frees what it never visits. Reference counting frees an object when its count drops to zero, immediately but missing cycles without extra help.
**Usage:** "Swift uses reference counting, so watch for cycles that a tracing collector would handle."
**Related:** mark and sweep, reference cycle (circular reference, retain cycle), garbage collection, reachability
**Plain:** One method looks for everything still in use, the other keeps a tally of how many things point to each item.
**Simple:** Either inspect the house for things still used, or have each book count its borrowers and leave when none remain.

### reference cycle (circular reference, retain cycle)
**Meaning:** Objects that refer to each other, directly or in a ring, so under pure reference counting their counts never reach zero. A weak reference breaks the cycle, and some runtimes have an extra cycle collector.
**Usage:** "The closure captures self strongly, that's a retain cycle."
**Related:** weak reference, strong reference, tracing vs reference counting, memory leak
**Plain:** Two things keep holding on to each other, so neither is ever cleaned up.
**Simple:** Two people each waiting to leave until the other has left, so both stay all night.

### weak reference
**Meaning:** A reference that doesn't keep its target alive. Once no strong references remain, the object can be freed and the weak reference becomes empty or detects this, which suits caches, observers and parent links.
**Usage:** "Make the back-pointer to the parent a weak reference."
**Related:** strong reference, reference cycle (circular reference, retain cycle), garbage collection, observer pattern
**Plain:** A link that lets you find something as long as it exists, without being a reason to keep it.
**Simple:** Having a shop's address doesn't stop the shop from closing down.

### strong reference
**Meaning:** The normal kind of reference, which keeps the object it points to alive. As long as a chain of strong references leads from the program to an object, it won't be reclaimed.
**Usage:** "The registry holds a strong reference, so closing the window frees nothing."
**Related:** weak reference, reachability, reference cycle (circular reference, retain cycle), GC root
**Plain:** A link that says "I still need this", so the thing stays in memory.
**Simple:** Holding a dog's leash: while you hold it, the dog can't wander off.

### finalizer
**Meaning:** A method a garbage collector may call some time before reclaiming an object. When or whether it runs isn't reliably guaranteed, so files and connections should be closed explicitly instead.
**Usage:** "Don't rely on the finalizer to close the socket, use a with block."
**Related:** destructor, deterministic destruction, garbage collection, try-with-resources
**Plain:** A last-minute cleanup step that may happen when an object is thrown away, though nobody can say when.
**Simple:** Hoping the cleaner will switch off your lamp: maybe tonight, maybe never.

### destructor
**Meaning:** Code that runs when an object's lifetime ends, used to release memory, files or locks it owns. In C++ it runs automatically when an object leaves scope or is deleted, and Rust offers the Drop trait for this.
**Usage:** "The destructor unlocks the mutex, so an early return can't leave it locked."
**Related:** RAII, deterministic destruction, finalizer, constructor
**Plain:** Cleanup instructions an object carries with it, run at the moment it goes away.
**Simple:** A rental car return: handing it back automatically includes giving up the keys and closing the account.

### deterministic destruction
**Meaning:** Cleanup that happens at a predictable point, such as the end of a scope or the moment the last reference disappears, rather than whenever a collector runs. C++ and Rust rely on it to manage resources.
**Usage:** "With deterministic destruction the file is flushed and closed right at the closing brace."
**Related:** RAII, destructor, finalizer, reference counting
**Plain:** You know exactly when the program tidies up something it used.
**Simple:** A light that switches off the moment you leave the room, not sometime later when a guard walks by.

### memory pool (object pool)
**Meaning:** A set of blocks or objects created up front and handed out and returned instead of allocated and freed each time. This reduces allocation cost and fragmentation, but returned objects must be reset.
**Usage:** "Take the buffers from a pool, we're allocating thousands per second."
**Related:** custom allocator, memory fragmentation, allocation-free code (zero allocation), arena allocation (region-based memory, bump allocator)
**Plain:** The program prepares a stock of reusable items instead of making and discarding them constantly.
**Simple:** A bowling alley lends out shoes and takes them back, rather than making a new pair per visitor.

### arena allocation (region-based memory, bump allocator)
**Meaning:** Allocating many objects from one large region, often by just advancing a pointer, and freeing them all together. It is very fast and suits data with a shared lifetime, such as everything belonging to one request.
**Usage:** "Put the whole parse tree in an arena and drop it in one go."
**Related:** custom allocator, memory pool (object pool), heap allocation (dynamic memory), object lifetime
**Plain:** Memory is taken in one big chunk, filled piece by piece and thrown away all at once.
**Simple:** Doodle on one big pad during a meeting, then recycle the whole pad instead of erasing each sketch.

### custom allocator
**Meaning:** Code that replaces or supplements the default memory allocator to gain speed, reduce fragmentation, track usage or place data in particular memory. It pays off only when measurements show the default is a problem.
**Usage:** "We added a custom allocator that tags allocations so we can see who owns what."
**Related:** arena allocation (region-based memory, bump allocator), memory pool (object pool), memory fragmentation, profiling
**Plain:** A program's own system for handing out memory, tuned to how it actually uses it.
**Simple:** A busy workshop sets up its own tool counter instead of queueing at the general warehouse.

### memory fragmentation
**Meaning:** Free memory scattered in small gaps between live blocks, so a large request can fail or memory use stays high although enough is free in total. Compacting collectors, pools and arenas reduce it.
**Usage:** "The process has free heap but can't get one big block, it's fragmented."
**Related:** memory pool (object pool), arena allocation (region-based memory, bump allocator), heap allocation (dynamic memory), compaction
**Plain:** The unused memory is split into many small holes that big things don't fit into.
**Simple:** A parking lot with ten half-spaces free: plenty of room in total, but no bus can park.

### memory alignment
**Meaning:** Placing data at addresses that are multiples of a required boundary, often its size. Processors access aligned data efficiently, and some fault on misaligned access, so compilers arrange it and low-level code must respect it.
**Usage:** "You can't just cast that byte pointer to an int, the alignment may be wrong."
**Related:** padding (struct padding), cache locality (data locality), strict aliasing rule, cache line
**Plain:** Data is placed at neat positions in memory so the processor can grab it efficiently.
**Simple:** Cars parked inside the painted bays are easy to reach. One straddling two bays causes extra trouble.

### padding (struct padding)
**Meaning:** Unused bytes a compiler inserts between or after struct fields so each is properly aligned. Reordering fields can shrink a struct, and padding makes raw byte comparison or writing structs to files risky.
**Usage:** "Put the two bools next to each other, padding is wasting space in every record."
**Related:** memory alignment, struct, fixed-width integer types (int32_t, u8), serialization
**Plain:** Empty filler the computer adds inside a record so each piece starts at a convenient spot.
**Simple:** Crumpled paper in a parcel: it holds nothing useful but keeps items where they should sit.

### cache locality (data locality)
**Meaning:** Arranging data used together close in memory and visiting it in order, so the processor's cache serves more accesses. A contiguous array often beats a linked structure for this reason.
**Usage:** "Loop over rows, not columns, the cache locality is much better."
**Related:** CPU cache, data-oriented design, array, memory alignment
**Plain:** Keeping related data side by side so the computer can fetch it quickly.
**Simple:** Keep flour, sugar and eggs on one shelf and baking takes far fewer trips to the cellar.

### volatile
**Meaning:** A type qualifier or keyword about values that may change unexpectedly, with different meanings per language. In C and C++ it forces real reads and writes but does not synchronize threads, while Java's volatile also guarantees visibility between threads.
**Usage:** "Volatile won't fix that race in C, you need an atomic."
**Related:** memory model, atomic operation, compiler optimization, race condition
**Plain:** A mark telling the computer not to rely on a remembered copy of a value but to look again each time.
**Simple:** Checking the departure board every time instead of trusting what you read ten minutes ago.

### memory model
**Meaning:** The rules of a language about what values a thread may observe when several threads read and write memory, and which synchronization orders those events. Without proper synchronization, results can look impossible.
**Usage:** "Under the memory model, the other thread isn't guaranteed to see that flag without a lock or atomic."
**Related:** instruction reordering, atomic operation, happens-before, data race
**Plain:** The agreement about when a change made by one part of a running program becomes visible to another.
**Simple:** Office rules on when a note counts as delivered: dropping it on your own desk doesn't inform anyone.

### instruction reordering
**Meaning:** Compilers and processors executing memory operations in a different order than written, to run faster. A single thread can't tell, but other threads can, unless atomics, locks or memory barriers restrict it.
**Usage:** "The ready flag got set before the data because of reordering, use release and acquire."
**Related:** memory model, memory barrier, atomic operation, race condition
**Plain:** The computer may do steps in another order than you wrote them when it thinks the result is the same.
**Simple:** A cook starts the water before chopping although the recipe lists chopping first, and a helper watching gets confused.

### aliasing
**Meaning:** Two or more names, references or pointers referring to the same memory, so a change through one appears through the others. It causes surprise mutations and limits what a compiler can safely optimize.
**Usage:** "It's aliasing, both rows of the grid are the same list object."
**Related:** reference, strict aliasing rule, shallow copy, ownership
**Plain:** One piece of data is reachable under two names, so changing it via one changes it for both.
**Simple:** "Mom" and "Dr. Lee" can be the same person: give one a haircut and the other has it too.

### strict aliasing rule
**Meaning:** A C and C++ rule that an object may only be accessed through certain compatible types, with character types as a general exception. Compilers optimize on that assumption, so reinterpreting memory through other pointer types is undefined behavior.
**Usage:** "That pointer cast breaks strict aliasing, copy the bytes with memcpy instead."
**Related:** aliasing, undefined behavior, type punning, compiler optimization
**Plain:** In C and C++ you may not read the same data as if it were a different kind of thing, apart from a few allowed cases.
**Simple:** A jar labeled sugar is assumed to hold sugar. Secretly using it for salt spoils what others cook.

### ABA problem
**Meaning:** In lock-free code, a compare-and-swap succeeds because a value looks unchanged, although it went from A to B and back to A in between. Version counters or safe memory reclamation schemes prevent it.
**Usage:** "The lock-free stack has an ABA problem, add a version tag to the head pointer."
**Related:** compare-and-swap, lock-free programming, atomic operation, hazard pointer
**Plain:** A program checks that nothing changed, but something did change and was changed back, so the check is fooled.
**Simple:** Your parking spot shows the same car model as before, but it left and another one arrived.

### escape analysis
**Meaning:** A compiler analysis that checks whether an object can be used outside the function or thread that created it. If not, it may be placed on the stack or removed, which saves heap allocation.
**Usage:** "Returning the pointer makes it escape, so Go allocates it on the heap."
**Related:** stack vs heap, compiler optimization, heap allocation (dynamic memory), just-in-time compilation
**Plain:** The compiler works out whether a piece of data ever leaves its task, and if not, keeps it in cheaper memory.
**Simple:** A note you'll never show anyone can go on your palm. One you pass on needs real paper.

### static storage duration
**Meaning:** The lifetime of data that exists from program start to end, such as C globals and static locals. Without an explicit initializer such objects start as zero in C and C++.
**Usage:** "The counter is a static local, so it keeps its value between calls."
**Related:** global variable, local variable, stack vs heap, object lifetime
**Plain:** Some data stays around for as long as the program runs.
**Simple:** The sign bolted above a shop door stays from opening to closing down, unlike daily price tags.

### memory-mapped file
**Meaning:** A file mapped into a process's address space so it can be read and written like normal memory, with the operating system loading pages on demand. Languages expose it through mmap or similar APIs.
**Usage:** "Memory-map the index file instead of reading all of it at startup."
**Related:** virtual memory, mmap, page fault, file I/O
**Plain:** A file on disk is made to look like it is already in memory, and parts are fetched only when touched.
**Simple:** A huge wall map where you only unfold the section you're looking at.

### memory footprint
**Meaning:** The amount of memory a program, object or data structure takes up. It includes overhead such as object headers, padding and unused capacity, and differs widely between languages for the same data.
**Usage:** "Switching from boxed objects to a plain array cut the memory footprint a lot."
**Related:** profiling, heap dump, padding (struct padding), memory leak
**Plain:** How much of the computer's working memory something needs.
**Simple:** The floor space a piece of furniture takes, including the gap needed to open its doors.

### heap dump
**Meaning:** A snapshot of the objects in a program's heap with their sizes and references, written to a file. Analysis tools show what takes the space and what keeps it alive.
**Usage:** "Take a heap dump before the restart, and treat it as sensitive since it holds real data."
**Related:** memory leak, GC root, profiling, core dump
**Plain:** A saved picture of everything a program is holding in memory at one moment, used to find waste.
**Simple:** Photographing every shelf of an overfull garage to work out later what is eating the space.

### allocation-free code (zero allocation)
**Meaning:** Code, usually a hot path, written so it makes no heap allocations while running, by reusing buffers and using stack values. It avoids allocator cost and garbage collector pauses.
**Usage:** "Keep the audio callback allocation-free, one pause there is audible."
**Related:** memory pool (object pool), garbage collector pause (stop-the-world), hot path, profiling
**Plain:** A busy part of a program written so it never asks for new memory while working.
**Simple:** A barista who washes and reuses the same few cups during the rush instead of unpacking new ones.

### copy-on-write (COW)
**Meaning:** Letting several holders share one copy of data until one of them changes it, and only then making a private copy. Swift's standard collections use it, as do some string and array implementations.
**Usage:** "Passing the array is cheap thanks to copy-on-write, the copy only happens if you modify it."
**Related:** value semantics, immutability, reference counting, shallow copy
**Plain:** Copies are postponed until someone actually wants to change something.
**Simple:** Colleagues read one shared printout, and a personal photocopy is made only when someone wants to scribble on it.

### fat pointer
**Meaning:** A pointer stored together with extra data, such as a length for a Rust slice or a method table for a trait object. It is larger than a plain pointer and enables bounds checks or dynamic dispatch.
**Usage:** "A slice is a fat pointer, so you don't have to pass the length separately."
**Related:** slice, vtable, dynamic dispatch, bounds checking
**Plain:** A memory address that carries a bit of extra information about what it points to.
**Simple:** A luggage tag showing not just where the bags are but also how many there are.

### opaque pointer (handle)
**Meaning:** A pointer or ID that callers pass around without knowing what lies behind it, as with FILE* used only through library functions. It lets a library change internals without breaking users.
**Usage:** "Expose an opaque handle in the C API and keep the struct private."
**Related:** encapsulation, information hiding, ABI, pointer
**Plain:** A token that stands for something inside a library. You can hand it back, but you aren't meant to look inside.
**Simple:** A cloakroom ticket: you present it to get service without ever seeing how the back room is organized.

### address
**Meaning:** A number identifying a location in a program's memory, usually of one byte. A pointer stores an address, and on modern systems it is a virtual address the operating system translates.
**Usage:** "Print the address of both objects to see whether they're really the same one."
**Related:** pointer, pointer arithmetic, virtual memory, reference
**Plain:** Every spot in a computer's memory has a number, and programs use it to find data again.
**Simple:** House numbers on a very long street: the number tells you where to go, not what's inside.

### void pointer (void*)
**Meaning:** A C and C++ pointer with no element type, able to hold the address of any object. It must be converted to a concrete pointer type before the data can be used, and the compiler can't check the choice.
**Usage:** "The callback gets a void pointer, cast it back to the type you registered."
**Related:** pointer, type casting, generics, opaque pointer (handle)
**Plain:** A pointer that says where something is but not what it is. You have to remember that yourself.
**Simple:** An unlabeled box in storage: you know where it sits, but must already know what you put in it.
