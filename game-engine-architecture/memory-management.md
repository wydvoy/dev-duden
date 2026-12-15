### custom allocator
**Meaning:** Application-specific memory management replacing the default heap, tuned for an engine's access patterns: size classes, arenas, pools.
**Usage:** "Route all engine allocations through the custom allocator for predictable performance."
**Related:** arena allocator, pool allocator, frame allocator, memory budget

### arena allocator (linear allocator, bump allocator)
**Meaning:** A allocator that hands out sequential bumps from one large block and frees everything at once by resetting the pointer: fast allocation, bulk lifetime.
**Usage:** "Allocate all per-frame scratch from the arena and reset it each frame."
**Related:** frame allocator, scratch memory, memory budget, alignment

### pool allocator (fixed-size pool)
**Meaning:** An allocator pre-slicing memory into equal-size blocks, giving O(1) alloc/free with no fragmentation for uniform objects.
**Usage:** "The pool allocator serves particles as fixed 64-byte blocks."
**Related:** arena allocator, free list, object pooling, slab allocator

### slab allocator
**Meaning:** An allocator dividing memory into slabs per size class or type, often suballocating within slabs for mixed small allocations.
**Usage:** "The slab allocator caches decompressed textures by size class."
**Related:** pool allocator, arena allocator, free list, memory fragmentation

### frame allocator
**Meaning:** A double- or triple-buffered arena reset on a frame schedule, giving transient per-frame storage with zero per-allocation cost.
**Usage:** "Each subsystem draws its transient data from the frame allocator."
**Related:** arena allocator, ring buffer, scratch memory, frame loop

### ring buffer (circular buffer memory)
**Meaning:** A fixed-size memory region written sequentially with wraparound, reused without reallocation for streaming and per-frame data.
**Usage:** "The GPU upload ring buffer wraps each frame without allocating."
**Related:** frame allocator, streaming memory, lock-free queue, bandwidth

### memory budget
**Meaning:** A per-subsystem or per-platform allocation ceiling enforced at runtime, keeping total memory within target for the platform.
**Usage:** "The render memory budget caps textures at 512 MB on the console target."
**Related:** memory tracking, streaming memory, GPU memory heaps, memory pressure

### memory tracking (allocation tracking)
**Meaning:** Recording every live allocation with size, tag and call site so engines can report usage, find leaks and audit hot paths.
**Usage:** "Memory tracking shows the particle system holds 40 MB of live blocks."
**Related:** leak detection, memory budget, allocation profiling, debug allocator

### leak detection
**Meaning:** Finding allocations never freed at shutdown or after a period, via tracking snapshots diffed over time.
**Usage:** "Leak detection flags the font cache that never releases on level change."
**Related:** memory tracking, graceful shutdown, debug allocator, free list

### allocation profiling
**Meaning:** Measuring allocation counts, sizes and call sites to find allocator churn and hot paths worth pooling.
**Usage:** "Allocation profiling reveals 200k small allocations per frame in the UI layer."
**Related:** memory tracking, object pooling, frame allocator, profiling

### fragmentation
**Meaning:** Wasted memory from free blocks too small or scattered to satisfy new allocations: internal (within blocks) or external (between blocks).
**Usage:** "External fragmentation forced a compaction pass after hours of play."
**Related:** pool allocator, slab allocator, free list, memory compaction

### memory pressure (OOM policy)
**Meaning:** The engine's behavior when allocations approach the budget: evict caches, drop mipmaps, or fail gracefully instead of crashing.
**Usage:** "Under memory pressure the streaming system evicts the least-recently-used textures."
**Related:** memory budget, streaming memory, eviction, graceful shutdown

### streaming memory
**Meaning:** Memory for data loaded progressively (textures, levels, audio) with bounded residency, evicting and refetching as content moves through the world.
**Usage:** "Streaming memory keeps only the visible district resident at once."
**Related:** level streaming, eviction, ring buffer, memory budget

### eviction (LRU eviction)
**Meaning:** Removing the least useful cached items when memory is tight, commonly least-recently-used or least-frequently-used policies.
**Usage:** "Eviction drops mip chains nobody has sampled in the last minute."
**Related:** streaming memory, memory pressure, cache, memory budget

### alignment
**Meaning:** Placing data at addresses that are multiples of a boundary (16/32/64 bytes) so CPU vector loads and GPU buffers stay efficient and legal.
**Usage:** "Align the transform array to 64 bytes so every cache line is full."
**Related:** memory padding, struct of arrays, cache line, SIMD

### memory padding
**Meaning:** Adding unused bytes between fields or allocations to satisfy alignment or avoid false sharing between threads.
**Usage:** "Pad the per-worker counters to one cache line each to stop false sharing."
**Related:** alignment, false sharing, cache line, slab allocator

### scratch memory (temporary memory)
**Meaning:** Short-lived storage for intermediate results during a computation, reused across frames rather than allocated fresh each time.
**Usage:** "The cull pass writes candidate lists into scratch memory reset each frame."
**Related:** arena allocator, frame allocator, stack allocation, thread-local storage

### stack allocation vs heap allocation
**Meaning:** Choosing compiler-managed stack frames for shallow, short-lived data versus heap/arena allocation for persistent or large objects.
**Usage:** "Keep the traversal stack on the stack; heap-allocate only the node pool."
**Related:** scratch memory, arena allocator, object lifetime, recursion

### virtual memory (reserve-commit)
**Meaning:** PC OS memory management separating address-space reservation from physical backing, letting engines reserve huge regions and commit lazily.
**Usage:** "Reserve 8 GB of address space for the texture heap and commit as needed."
**Related:** memory-mapped file, large pages, memory budget, page fault

### memory-mapped file (mmap)
**Meaning:** Mapping a file into the address space so pages fault in on access, used for asset streaming and huge read-only data.
**Usage:** "Memory-map the pak so the OS pages in only the bytes we touch."
**Related:** virtual memory, asset pipeline, streaming memory, page fault

### large pages (huge pages)
**Meaning:** OS memory pages larger than 4 KB (2 MB/1 GB) reducing TLB misses for big contiguous allocations.
**Usage:** "Back the texture arena with large pages to cut TLB pressure."
**Related:** virtual memory, memory budget, alignment, page fault

### free list
**Meaning:** A linked chain of recycled memory blocks awaiting reuse, avoiding allocator calls for repeated same-size allocations.
**Usage:** "Pop a block off the free list instead of allocating a new particle struct."
**Related:** pool allocator, object pooling, ABA problem, generational index

### memory compaction
**Meaning:** Relocating live allocations to defragment a heap so large contiguous blocks become available again.
**Usage:** "Compaction recovered a contiguous 64 MB block after the fragmentation spike."
**Related:** fragmentation, free list, virtual memory, memory budget

### debug allocator (guard bytes)
**Meaning:** A slower allocator adding canaries, fill patterns and metadata to catch overflows, use-after-free and uninitialized reads in debug builds.
**Usage:** "The debug allocator paints freed blocks with a pattern so use-after-free reads loudly."
**Related:** leak detection, memory tracking, crash handler, build variants

### allocator statistics (high-water mark)
**Meaning:** Per-allocator metrics (peak usage, current usage, allocation count) exposing memory behavior over time.
**Usage:** "The high-water mark shows the audio arena peaks at 12 MB."
**Related:** memory tracking, profiling, memory budget, leak detection

### deterministic allocation
**Meaning:** Making allocation order and addresses reproducible across runs, required for deterministic replay and lockstep networking.
**Usage:** "Deterministic allocation from a fixed-order arena keeps replays in sync."
**Related:** determinism, arena allocator, fixed timestep, frame allocator

### global allocator override
**Meaning:** Replacing the language's default new/malloc globally with the engine allocator so all code benefits without changing call sites.
**Usage:** "Override the global operator new to route everything through our allocator."
**Related:** custom allocator, memory tracking, build variants, platform

### GPU memory budget (VRAM budget)
**Meaning:** The ceiling on graphics memory use, enforced by streaming, aliasing and quality scaling so the game fits the target card.
**Usage:** "The VRAM budget forces texture streaming on cards with 4 GB or less."
**Related:** memory budget, GPU memory heaps, resource aliasing, streaming memory

### per-subsystem arenas
**Meaning:** Giving each subsystem its own arena so its allocations are isolated, budgetable and reset together.
**Usage:** "Per-subsystem arenas make the audio memory report trivial to attribute."
**Related:** arena allocator, memory budget, memory tagging, allocator statistics

### double buffering (state double buffering)
**Meaning:** Keeping two copies of per-frame state that alternate, so writers and readers never collide without locks.
**Usage:** "Double buffering the cull lists lets render read last frame's while we write this frame's."
**Related:** frame allocator, ring buffer, main-thread ownership, lock-free queue

### size classes
**Meaning:** Rounding allocation requests to standard size buckets so pools serve them in O(1) with bounded waste.
**Usage:** "Size classes snap small allocations to 16, 32, 64-byte pools."
**Related:** pool allocator, slab allocator, free list, fragmentation

### per-thread arenas
**Meaning:** Each thread allocating from its own arena, eliminating contention and enabling lock-free temporary storage.
**Usage:** "Per-thread arenas keep job scratch allocations off the shared heap."
**Related:** thread-local storage, arena allocator, scratch memory, lock-free queue

### persistent vs transient memory
**Meaning:** Classifying data by lifetime (session-long versus frame-scoped) and choosing allocators accordingly.
**Usage:** "Persistent memory holds loaded assets; transient memory serves per-frame scratch."
**Related:** frame allocator, arena allocator, streaming memory, object lifetime

### handle-based references
**Meaning:** Referring to objects via indices or handles instead of raw pointers, giving safety, compactness and serializability.
**Usage:** "Handle-based references let us serialize the scene without pointer fixups."
**Related:** generational index, entity handle, free list, scene serialization format

### allocation batching
**Meaning:** Grouping many small allocations into one large block with manual suballocation, cutting allocator call overhead.
**Usage:** "Allocation batching packs the UI widgets into one 4 MB block."
**Related:** slab allocator, suballocation, size classes, arena allocator

### memory tagging (categorization)
**Meaning:** Labeling every allocation with a subsystem or type tag so usage reports and budgets attribute memory correctly.
**Usage:** "Memory tagging shows physics holds 18% of the frame's live allocations."
**Related:** memory tracking, per-subsystem arenas, memory budget, allocation profiling

### growth strategies (resizable buffers)
**Meaning:** Policies for growing dynamic arrays and pools (doubling, geometric growth) amortizing reallocation cost.
**Usage:** "Geometric growth keeps the vertex buffer's amortized copy cost near zero."
**Related:** size classes, free list, chunked storage, allocation batching

### pool exhaustion fallback
**Meaning:** Falling back to general allocation when a specialized pool runs dry, with metrics exposing how often it happens.
**Usage:** "Pool exhaustion fallback caught the spike when the particle pool overflowed."
**Related:** pool allocator, memory tracking, allocator statistics, fragmentation

### data locality
**Meaning:** Arranging related data contiguously so CPU caches fetch useful bytes together, the biggest silent performance lever.
**Usage:** "Data locality over the particle arrays tripled simulation throughput."
**Related:** struct of arrays, cache line, chunked storage, alignment

### heap snapshots (memory visualizer)
**Meaning:** Capturing the live allocation state at a moment for offline inspection, diffing and leak hunts.
**Usage:** "Heap snapshots before and after the level load reveal the 200 MB leak."
**Related:** memory tracking, leak detection, allocation profiling, debug allocator