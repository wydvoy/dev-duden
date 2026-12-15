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
**Related:** bounds checking, initialized memory, use-after-free, spatial safety, temporal safety, spatial-temporal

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
**Usage:** "The sanitizer detected a data race on the shared counter between the worker and main thread."
**Related:** race condition, happens-before, critical section, atomic, lock-free, thread sanitizer
