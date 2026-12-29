### custom allocator
**Meaning:** Application-specific memory management replacing the default heap, tuned for an engine's access patterns: size classes, arenas, pools.
**Usage:** "Route all engine allocations through the custom allocator for predictable performance."
**Related:** arena allocator, pool allocator, frame allocator, memory budget
**Plain:** Memory handling written for a specific application, replacing the default system, and tuned to how the engine uses memory, such as grouping requests by size or using big reusable blocks.
**Simple:** A bakery that builds its own racks to fit its exact tray sizes instead of buying general shelves.

### arena allocator (linear allocator, bump allocator)
**Meaning:** A allocator that hands out sequential bumps from one large block and frees everything at once by resetting the pointer: fast allocation, bulk lifetime.
**Usage:** "Allocate all per-frame scratch from the arena and reset it each frame."
**Related:** frame allocator, scratch memory, memory budget, alignment
**Plain:** Hands out memory by moving a marker forward through one large block. Nothing is freed individually; everything is freed at once by moving the marker back to the start.
**Simple:** Writing notes down a whiteboard line after line, then wiping the whole board clean at the end of class.

### pool allocator (fixed-size pool)
**Meaning:** An allocator pre-slicing memory into equal-size blocks, giving O(1) alloc/free with no fragmentation for uniform objects.
**Usage:** "The pool allocator serves particles as fixed 64-byte blocks."
**Related:** arena allocator, free list, object pooling, slab allocator
**Plain:** Splits memory ahead of time into blocks of equal size. Taking or returning a block is always quick, and there are no awkward leftover gaps when every object is the same size.
**Simple:** An egg carton: every slot fits exactly one egg, so you always know where to put one or take one.

### slab allocator
**Meaning:** An allocator dividing memory into slabs per size class or type, often suballocating within slabs for mixed small allocations.
**Usage:** "The slab allocator caches decompressed textures by size class."
**Related:** pool allocator, arena allocator, free list, memory fragmentation
**Plain:** Splits memory into larger chunks, each dedicated to one size or type of object, and hands out smaller pieces from inside those chunks.
**Simple:** A toolbox with separate drawers for screws, nails and washers, each drawer split into little matching compartments.

### frame allocator
**Meaning:** A double- or triple-buffered arena reset on a frame schedule, giving transient per-frame storage with zero per-allocation cost.
**Usage:** "Each subsystem draws its transient data from the frame allocator."
**Related:** arena allocator, ring buffer, scratch memory, frame loop
**Plain:** A reusable block of memory for data that only lasts one frame, wiped clean on a schedule. Two or three copies take turns so data still in use isn't wiped.
**Simple:** Two whiteboards: write today's plan on one while yesterday's is still being read, then wipe and swap.

### ring buffer (circular buffer memory)
**Meaning:** A fixed-size memory region written sequentially with wraparound, reused without reallocation for streaming and per-frame data.
**Usage:** "The GPU upload ring buffer wraps each frame without allocating."
**Related:** frame allocator, streaming memory, lock-free queue, bandwidth
**Plain:** A fixed-size area of memory written from start to end and then wrapping around to the start, reused over and over without asking for new memory.
**Simple:** A sushi conveyor belt: plates keep circling, and freed spots get filled with new dishes as they come around.

### memory budget
**Meaning:** A per-subsystem or per-platform allocation ceiling enforced at runtime, keeping total memory within target for the platform.
**Usage:** "The render memory budget caps textures at 512 MB on the console target."
**Related:** memory tracking, streaming memory, GPU memory heaps, memory pressure
**Plain:** A limit on how much memory each part of the game, or each device, may use. The game checks it while running so total memory stays within what the device has.
**Simple:** Each family member gets a set shelf in the fridge, so groceries never overflow the fridge.

### memory tracking (allocation tracking)
**Meaning:** Recording every live allocation with size, tag and call site so engines can report usage, find leaks and audit hot paths.
**Usage:** "Memory tracking shows the particle system holds 40 MB of live blocks."
**Related:** leak detection, memory budget, allocation profiling, debug allocator
**Plain:** Recording every piece of memory currently in use, with its size, a label and the code that asked for it, so the engine can report usage and find memory that's never returned.
**Simple:** A library logs every borrowed book with the borrower's name, so it can see who still hasn't returned theirs.

### leak detection
**Meaning:** Finding allocations never freed at shutdown or after a period, via tracking snapshots diffed over time.
**Usage:** "Leak detection flags the font cache that never releases on level change."
**Related:** memory tracking, graceful shutdown, debug allocator, free list
**Plain:** Finding memory that was taken but never given back, by comparing snapshots of memory use over time or at shutdown.
**Simple:** Counting the office's pens each week and noticing the count keeps dropping because someone never returns theirs.

### allocation profiling
**Meaning:** Measuring allocation counts, sizes and call sites to find allocator churn and hot paths worth pooling.
**Usage:** "Allocation profiling reveals 200k small allocations per frame in the UI layer."
**Related:** memory tracking, object pooling, frame allocator, profiling
**Plain:** Measuring how often memory is requested, how much, and from where in the code, to find spots making too many small requests that could reuse memory instead.
**Simple:** Tracking every trip to the store and discovering you go daily for one item you could buy in bulk.

### fragmentation
**Meaning:** Wasted memory from free blocks too small or scattered to satisfy new allocations: internal (within blocks) or external (between blocks).
**Usage:** "External fragmentation forced a compaction pass after hours of play."
**Related:** pool allocator, slab allocator, free list, memory compaction
**Plain:** Free memory gets broken into pieces too small or too scattered to fit new requests. It can be wasted space inside handed-out blocks or gaps between them.
**Simple:** A parking lot with many single empty spaces scattered around, but nowhere to park a bus.

### memory pressure (OOM policy)
**Meaning:** The engine's behavior when allocations approach the budget: evict caches, drop mipmaps, or fail gracefully instead of crashing.
**Usage:** "Under memory pressure the streaming system evicts the least-recently-used textures."
**Related:** memory budget, streaming memory, eviction, graceful shutdown
**Plain:** What the engine does when memory use nears its limit: dropping cached data, using lower-detail images, or failing in a controlled way instead of crashing.
**Simple:** Your phone runs low on storage, so it offloads old photos rather than freezing when you take a new one.

### streaming memory
**Meaning:** Memory for data loaded progressively (textures, levels, audio) with bounded residency, evicting and refetching as content moves through the world.
**Usage:** "Streaming memory keeps only the visible district resident at once."
**Related:** level streaming, eviction, ring buffer, memory budget
**Plain:** Memory for content loaded bit by bit as the player moves, such as images, level pieces and sounds. Only a limited amount stays loaded; old content is dropped and reloaded when needed.
**Simple:** A theatre brings in scenery for the current scene and wheels out the last one, since the stage can't hold everything.

### eviction (LRU eviction)
**Meaning:** Removing the least useful cached items when memory is tight, commonly least-recently-used or least-frequently-used policies.
**Usage:** "Eviction drops mip chains nobody has sampled in the last minute."
**Related:** streaming memory, memory pressure, cache, memory budget
**Plain:** When memory is tight, removing the cached items judged least useful, often the ones used least recently or least often.
**Simple:** Your closet is full, so you give away the shirt you haven't worn in the longest time.

### alignment
**Meaning:** Placing data at addresses that are multiples of a boundary (16/32/64 bytes) so CPU vector loads and GPU buffers stay efficient and legal.
**Usage:** "Align the transform array to 64 bytes so every cache line is full."
**Related:** memory padding, struct of arrays, cache line, SIMD
**Plain:** Placing data at memory positions that are exact multiples of a set size, such as 16 or 64 bytes. Processors and graphics chips read such data efficiently, and some require it.
**Simple:** Parking cars only in marked bays so each fits neatly, instead of leaving them straddling two spaces.

### memory padding
**Meaning:** Adding unused bytes between fields or allocations to satisfy alignment or avoid false sharing between threads.
**Usage:** "Pad the per-worker counters to one cache line each to stop false sharing."
**Related:** alignment, false sharing, cache line, slab allocator
**Plain:** Adding unused bytes between pieces of data so each starts at a proper position, or so two threads' data don't share the same small chunk of memory and slow each other down.
**Simple:** Putting an empty seat between two test-takers so they don't bump elbows while writing.

### scratch memory (temporary memory)
**Meaning:** Short-lived storage for intermediate results during a computation, reused across frames rather than allocated fresh each time.
**Usage:** "The cull pass writes candidate lists into scratch memory reset each frame."
**Related:** arena allocator, frame allocator, stack allocation, thread-local storage
**Plain:** Short-lived space for in-between results during a calculation. The same space is reused frame after frame instead of being requested fresh every time.
**Simple:** A chalkboard used for working out sums, erased and reused for each new problem.

### stack allocation vs heap allocation
**Meaning:** Choosing compiler-managed stack frames for shallow, short-lived data versus heap/arena allocation for persistent or large objects.
**Usage:** "Keep the traversal stack on the stack; heap-allocate only the node pool."
**Related:** scratch memory, arena allocator, object lifetime, recursion
**Plain:** Choosing where data lives. The stack (memory managed automatically by the compiler) suits small data needed briefly; the heap or a big reusable block suits large or long-lasting data.
**Simple:** Sticky notes on your desk for quick reminders today, a filing cabinet for papers you'll keep for years.

### virtual memory (reserve-commit)
**Meaning:** PC OS memory management separating address-space reservation from physical backing, letting engines reserve huge regions and commit lazily.
**Usage:** "Reserve 8 GB of address space for the texture heap and commit as needed."
**Related:** memory-mapped file, large pages, memory budget, page fault
**Plain:** The operating system lets a program claim a range of memory addresses first and attach real memory to them only later, when needed. Engines can claim huge ranges cheaply.
**Simple:** Booking a whole row of seats in a theatre, but only paying for each seat once someone actually sits in it.

### memory-mapped file (mmap)
**Meaning:** Mapping a file into the address space so pages fault in on access, used for asset streaming and huge read-only data.
**Usage:** "Memory-map the pak so the OS pages in only the bytes we touch."
**Related:** virtual memory, asset pipeline, streaming memory, page fault
**Plain:** A file is linked into a program's memory so reading that memory reads the file. Only the parts actually touched are loaded from disk, which suits big, read-only game data.
**Simple:** A huge photo album where only the pages you flip open are actually brought out of storage.

### large pages (huge pages)
**Meaning:** OS memory pages larger than 4 KB (2 MB/1 GB) reducing TLB misses for big contiguous allocations.
**Usage:** "Back the texture arena with large pages to cut TLB pressure."
**Related:** virtual memory, memory budget, alignment, page fault
**Plain:** Memory pages (the chunks the operating system hands out) much larger than the usual 4 KB. Fewer, bigger pages mean fewer lookups when a program uses large continuous blocks.
**Simple:** Labelling boxes instead of every single item: finding things in a big storeroom needs far fewer labels.

### free list
**Meaning:** A linked chain of recycled memory blocks awaiting reuse, avoiding allocator calls for repeated same-size allocations.
**Usage:** "Pop a block off the free list instead of allocating a new particle struct."
**Related:** pool allocator, object pooling, ABA problem, generational index
**Plain:** A linked chain of memory blocks that were used and given back, kept ready for reuse. New requests of the same size take a block from the chain instead of asking for fresh memory.
**Simple:** A stack of returned trays at a cafeteria: the next customer grabs one from the pile instead of a new one.

### memory compaction
**Meaning:** Relocating live allocations to defragment a heap so large contiguous blocks become available again.
**Usage:** "Compaction recovered a contiguous 64 MB block after the fragmentation spike."
**Related:** fragmentation, free list, virtual memory, memory budget
**Plain:** Moving pieces of memory still in use closer together so the free gaps between them merge into large continuous blocks again.
**Simple:** Shuffling books along a shelf to close the gaps, leaving one big empty space at the end for a new box set.

### debug allocator (guard bytes)
**Meaning:** A slower allocator adding canaries, fill patterns and metadata to catch overflows, use-after-free and uninitialized reads in debug builds.
**Usage:** "The debug allocator paints freed blocks with a pattern so use-after-free reads loudly."
**Related:** leak detection, memory tracking, crash handler, build variants
**Plain:** A slower memory manager used while testing. It adds markers around blocks, fills memory with recognizable patterns and keeps extra notes, to catch writing past the end, using freed memory, and reading unset values.
**Simple:** Painting the edges of a parking space bright red, so anyone whose car crosses the line is instantly noticed.

### allocator statistics (high-water mark)
**Meaning:** Per-allocator metrics (peak usage, current usage, allocation count) exposing memory behavior over time.
**Usage:** "The high-water mark shows the audio arena peaks at 12 MB."
**Related:** memory tracking, profiling, memory budget, leak detection
**Plain:** Numbers each memory manager records, like peak use, current use and how many requests it handled. The peak, called the high-water mark, shows the most memory ever used.
**Simple:** A line on the bathtub shows how high the water ever rose, even after it drains.

### deterministic allocation
**Meaning:** Making allocation order and addresses reproducible across runs, required for deterministic replay and lockstep networking.
**Usage:** "Deterministic allocation from a fixed-order arena keeps replays in sync."
**Related:** determinism, arena allocator, fixed timestep, frame allocator
**Plain:** Making the order and positions of memory handed out the same on every run. Replays and networked games that run in lockstep need this to stay identical.
**Simple:** Every player sets up the board game pieces in exactly the same spots, so all copies of the game play out identically.

### global allocator override
**Meaning:** Replacing the language's default new/malloc globally with the engine allocator so all code benefits without changing call sites.
**Usage:** "Override the global operator new to route everything through our allocator."
**Related:** custom allocator, memory tracking, build variants, platform
**Plain:** Replacing the language's built-in way of getting memory with the engine's own memory manager everywhere at once, so all code uses it without being rewritten.
**Simple:** Changing the building's main water supply to filtered water, so every tap gets it without replacing any taps.

### GPU memory budget (VRAM budget)
**Meaning:** The ceiling on graphics memory use, enforced by streaming, aliasing and quality scaling so the game fits the target card.
**Usage:** "The VRAM budget forces texture streaming on cards with 4 GB or less."
**Related:** memory budget, GPU memory heaps, resource aliasing, streaming memory
**Plain:** A limit on how much of the graphics card's own memory the game uses. Loading textures gradually, sharing memory and lowering quality keep the game within what the card has.
**Simple:** Packing for a carry-on bag: you swap bulky jackets for thinner ones so everything still fits.

### per-subsystem arenas
**Meaning:** Giving each subsystem its own arena so its allocations are isolated, budgetable and reset together.
**Usage:** "Per-subsystem arenas make the audio memory report trivial to attribute."
**Related:** arena allocator, memory budget, memory tagging, allocator statistics
**Plain:** Each part of the engine, like sound or graphics, gets its own big block of memory. Its usage stays separate, easy to cap, and can be cleared all at once.
**Simple:** Each kid gets their own toy bin, so you know whose mess is whose and can empty one bin at a time.

### double buffering (state double buffering)
**Meaning:** Keeping two copies of per-frame state that alternate, so writers and readers never collide without locks.
**Usage:** "Double buffering the cull lists lets render read last frame's while we write this frame's."
**Related:** frame allocator, ring buffer, main-thread ownership, lock-free queue
**Plain:** Keeping two copies of the frame's data that swap roles each frame. One part reads last frame's copy while another writes the new one, so they never clash and need no locks.
**Simple:** Two whiteboards: the class reads yesterday's notes on one while the teacher writes today's on the other, then they swap.

### size classes
**Meaning:** Rounding allocation requests to standard size buckets so pools serve them in O(1) with bounded waste.
**Usage:** "Size classes snap small allocations to 16, 32, 64-byte pools."
**Related:** pool allocator, slab allocator, free list, fragmentation
**Plain:** Rounding each memory request up to one of a few standard sizes. Each size has its own pool of ready blocks, so requests are served quickly with limited wasted space.
**Simple:** A coffee shop offers only small, medium and large cups; any order gets poured into the nearest cup that fits.

### per-thread arenas
**Meaning:** Each thread allocating from its own arena, eliminating contention and enabling lock-free temporary storage.
**Usage:** "Per-thread arenas keep job scratch allocations off the shared heap."
**Related:** thread-local storage, arena allocator, scratch memory, lock-free queue
**Plain:** Each thread gets its own big block of memory to take from, so threads never wait on each other, and temporary storage needs no locks.
**Simple:** Each painter gets their own paint tray instead of everyone dipping into one shared bucket.

### persistent vs transient memory
**Meaning:** Classifying data by lifetime (session-long versus frame-scoped) and choosing allocators accordingly.
**Usage:** "Persistent memory holds loaded assets; transient memory serves per-frame scratch."
**Related:** frame allocator, arena allocator, streaming memory, object lifetime
**Plain:** Sorting data by how long it lives, such as the whole game session or just one frame, and choosing a memory manager to match.
**Simple:** Some groceries go in the pantry for months; today's sandwich goes on a paper plate you toss after lunch.

### handle-based references
**Meaning:** Referring to objects via indices or handles instead of raw pointers, giving safety, compactness and serializability.
**Usage:** "Handle-based references let us serialize the scene without pointer fixups."
**Related:** generational index, entity handle, free list, scene serialization format
**Plain:** Pointing to objects with a number or ticket instead of their direct memory address. This is safer if objects move or disappear, takes less space, and can be saved to a file.
**Simple:** A coat-check ticket: you hand over number 42 and get your coat, even if staff moved it to another rack.

### allocation batching
**Meaning:** Grouping many small allocations into one large block with manual suballocation, cutting allocator call overhead.
**Usage:** "Allocation batching packs the UI widgets into one 4 MB block."
**Related:** slab allocator, suballocation, size classes, arena allocator
**Plain:** Getting one large block of memory and dividing it up by hand among many small needs, instead of making many separate requests to the memory manager.
**Simple:** Buying one big pizza and slicing it for everyone instead of ordering ten tiny pizzas separately.

### memory tagging (categorization)
**Meaning:** Labeling every allocation with a subsystem or type tag so usage reports and budgets attribute memory correctly.
**Usage:** "Memory tagging shows physics holds 18% of the frame's live allocations."
**Related:** memory tracking, per-subsystem arenas, memory budget, allocation profiling
**Plain:** Labelling every memory request with the part of the program or kind of data it belongs to, so usage reports and limits charge memory to the right place.
**Simple:** Writing each roommate's name on their groceries so everyone knows how much fridge space they take.

### growth strategies (resizable buffers)
**Meaning:** Policies for growing dynamic arrays and pools (doubling, geometric growth) amortizing reallocation cost.
**Usage:** "Geometric growth keeps the vertex buffer's amortized copy cost near zero."
**Related:** size classes, free list, chunked storage, allocation batching
**Plain:** Rules for enlarging lists and pools that run out of room, such as doubling their size each time, so the cost of moving to a bigger space happens rarely.
**Simple:** When your bookshelf fills, you buy one twice as big instead of adding a single slot each time.

### pool exhaustion fallback
**Meaning:** Falling back to general allocation when a specialized pool runs dry, with metrics exposing how often it happens.
**Usage:** "Pool exhaustion fallback caught the spike when the particle pool overflowed."
**Related:** pool allocator, memory tracking, allocator statistics, fragmentation
**Plain:** When a special pool of ready memory blocks runs out, the program asks the regular memory manager instead, while counting how often this happens so the pool can be resized.
**Simple:** When the office supply cupboard runs out of pens, staff buy one at the shop and jot it on a list.

### data locality
**Meaning:** Arranging related data contiguously so CPU caches fetch useful bytes together, the biggest silent performance lever.
**Usage:** "Data locality over the particle arrays tripled simulation throughput."
**Related:** struct of arrays, cache line, chunked storage, alignment
**Plain:** Keeping data that is used together side by side in memory. The processor fetches nearby bytes together into its fast storage, so well-placed data gets processed faster.
**Simple:** Keeping all your baking ingredients on one shelf so one trip to the pantry gets everything you need.

### heap snapshots (memory visualizer)
**Meaning:** Capturing the live allocation state at a moment for offline inspection, diffing and leak hunts.
**Usage:** "Heap snapshots before and after the level load reveal the 200 MB leak."
**Related:** memory tracking, leak detection, allocation profiling, debug allocator
**Plain:** Capturing a picture of all memory in use at one moment so it can be studied later, compared with other snapshots, and searched for memory never given back.
**Simple:** Photographing your fridge each Sunday and comparing photos to spot the jar that never gets used up.

### engine object garbage collection (object GC)
**Meaning:** An engine-level mark-and-sweep collector for its own managed objects that walks references from root objects using reflection data and destroys unreachable ones, often run incrementally or at chosen times to limit hitches.
**Usage:** "The actor got garbage-collected because nothing held a tracked reference to it."
**Related:** garbage collection (GC), engine reflection system (property metadata), frame hitch
**Plain:** The engine regularly finds its own game objects that nothing uses anymore and deletes them to free memory.
**Simple:** Cleaning a shared fridge: anything without a name label gets thrown out.

### memory stomp (stomp allocator)
**Meaning:** A bug where code writes past or into memory it does not own, silently corrupting unrelated data; engines detect it with stomp allocators that place each allocation against a protected page so the bad write crashes immediately.
**Usage:** "Something stomps the inventory array; run with the stomp allocator to catch the writer."
**Related:** heap corruption, debug allocator (guard bytes), buffer overflow
**Plain:** A bug where the program writes over memory that belongs to something else, and the special tool that makes this crash right away so it can be found.
**Simple:** Spilling paint onto your neighbour's canvas; a fence between easels makes the spill obvious instantly.

### small object allocator (small block allocator)
**Meaning:** A memory allocator specialised for very many tiny allocations, which keeps separate pools of fixed-size blocks for each size class so allocating and freeing is fast and fragmentation stays low.
**Usage:** "Most of our allocations are under 64 bytes, so route them through the small object allocator."
**Related:** pool allocator (fixed-size pool), slab allocator, custom allocator
**Plain:** A memory system tuned for handing out lots of very small pieces quickly, keeping same-size pieces together.
**Simple:** A tackle box with small compartments for each hook size, instead of tossing everything in one bag.

### stack allocator (double-ended stack allocator)
**Meaning:** A memory allocator that hands out memory by moving a top pointer and frees in reverse order by rolling back to a saved marker; a double-ended version grows from both ends, for example level data at one end and temporary data at the other.
**Usage:** "Load level data from the bottom of the stack allocator and put per-frame scratch at the top."
**Related:** arena allocator (linear allocator, bump allocator), frame allocator, memory budget
**Plain:** A memory system that hands out space in order and takes it back in reverse order, by rolling back to a saved point.
**Simple:** A stack of plates: you can only add or remove from the top.

### debug fill patterns (0xCDCDCDCD, 0xDEADBEEF)
**Meaning:** Recognisable byte values that debug allocators and runtimes write into new, freed or guard memory, so a value seen in a crash or debugger reveals use of uninitialised or freed memory.
**Usage:** "The pointer is 0xDDDDDDDD, so we're reading an object that was already freed."
**Related:** debug allocator (guard bytes), magic number, use-after-free
**Plain:** Special, easy-to-spot values written into unused memory so that if the program reads them by mistake, developers immediately recognise it.
**Simple:** Marking spoiled food with a bright red sticker so anyone grabbing it knows instantly.

### TLSF allocator (two-level segregated fit)
**Meaning:** A general-purpose memory allocator that finds a suitable free block in constant time using a two-level bitmap of size classes, giving predictable allocation times and low fragmentation, popular in real-time systems and game engines.
**Usage:** "We moved GPU heap management to TLSF so allocation time stays flat under load."
**Related:** custom allocator, memory fragmentation, slab allocator
**Plain:** A way to hand out memory that always takes about the same short time, which suits programs that must never stall.
**Simple:** A car park with signs per bay size, so you always find a fitting bay right away.

### mimalloc and jemalloc (general-purpose allocators)
**Meaning:** Open-source replacements for the standard malloc, built to scale over many threads and limit fragmentation. mimalloc comes from Microsoft; jemalloc started in FreeBSD and was developed further at Facebook. A swap can speed up allocation-heavy code without other changes.
**Usage:** "Linking mimalloc shaved 8 percent off the cook time."
**Related:** global allocator override, small object allocator, per-thread arenas, size classes
**Plain:** Free building blocks that hand out memory to a program faster than the standard ones, especially when many tasks run at once.
**Simple:** Replacing a single ticket counter with several well-organized ones, while the tickets stay the same.

### tagged pointer (pointer tagging)
**Meaning:** A pointer that stores a few extra bits of information in bits an address doesn't use, such as the low bits freed by alignment. It saves memory and helps lock-free code, but the tag usually has to be masked off before use.
**Usage:** "The low bit of the tagged pointer says whether the node is a leaf."
**Related:** alignment, ABA problem, handle-based references, NaN boxing
**Plain:** A memory address with a tiny note hidden in its unused digits. The note usually has to be removed before the address is used.
**Simple:** Folding the corner of an envelope as a secret sign: the address on it still works.

### hot-cold data splitting (hot/cold fields)
**Meaning:** Separating fields that are read every frame from rarely used ones and storing them in different places. More useful data fits in each cache line, so tight loops run faster.
**Usage:** "Position and radius stay in the hot array; name and quest data move to the cold one."
**Related:** data locality, struct of arrays, cache line, data-oriented design
**Plain:** Information needed all the time is kept together, and rarely used information is stored elsewhere. The computer has less to carry.
**Simple:** Keys and phone go in your pocket, while the insurance papers stay in a drawer.

### inline storage (small buffer optimization, small vector)
**Meaning:** Reserving space for a few elements inside the container object itself and using the heap only when it grows beyond that. It avoids most allocations for small lists, but makes the object larger.
**Usage:** "Most hits touch fewer than eight actors, so use an array with inline storage for eight."
**Related:** stack allocation vs heap allocation, allocation batching, custom allocator, scratch memory
**Plain:** A list carries a few built-in places with it. Only when those are full does it need extra space from outside.
**Simple:** A jacket with pockets: you only fetch a bag when they're full.

### intrusive container (intrusive linked list)
**Meaning:** A container whose links are stored as fields inside the elements themselves instead of in separate nodes. It needs no allocation to insert and removes in constant time, but an element can only be in one list per link field.
**Usage:** "Sleeping bodies sit in an intrusive container, so waking one never allocates."
**Related:** pool allocator, free list, data locality, object pooling
**Plain:** Each item itself knows who comes before and after it. No extra list has to be written.
**Simple:** Children holding hands in a row: no list needed, and each can hold only two hands.

### write-combined memory (WC memory, uncached upload memory)
**Meaning:** A CPU memory type that isn't cached but gathers writes into larger bursts, typical for GPU upload buffers. Writing in order is fast, while reading from it is extremely slow, even by accident.
**Usage:** "That += on the mapped constant buffer reads write-combined memory, so build the value locally first."
**Related:** staging buffer, GPU memory heaps, cache line, resizable BAR
**Plain:** A kind of memory that is good for sending data out in bulk but very slow to read back.
**Simple:** A letterbox: dropping in a stack of letters is quick, getting one back out is not.

### mirrored ring buffer (double-mapped ring buffer, magic ring buffer)
**Meaning:** A ring buffer whose memory is mapped twice in a row in virtual address space, so data that wraps around the end still looks contiguous. It removes split copies, but the size must suit the system's page granularity.
**Usage:** "With a mirrored ring buffer the decoder can read any packet without a wrap check."
**Related:** ring buffer, virtual memory, streaming memory, memory-mapped file
**Plain:** A trick that makes a circular store look like one long straight one, so nothing appears cut at the end.
**Simple:** Two identical wall calendars hung side by side, so a week that crosses New Year reads straight through.
