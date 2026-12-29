# ABI and API Mapping

Terms for the binary-interface and operating-system differences a port must bridge between guest and host.

### ABI differences (ABI mismatch)
**Meaning:** Systematic differences between two platforms in how code calls functions, lays out data and returns values. Ports reimplement the guest ABI on the host or adapt at every boundary.
**Usage:** "ABI differences in struct padding alone broke half the save-file compatibility."
**Related:** calling convention, structure layout, alignment rules, word size differences
**Plain:** Differences between two platforms in the low-level rules for calling functions, arranging data in memory and returning results. A port must recreate the original rules or convert at every crossing point.
**Simple:** A game saved on one console stores numbers in a different order than the new console expects, so the saved game loads as garbage.

### calling convention (call convention)
**Meaning:** The contract for passing arguments, returning values, and balancing the stack at a call. Porting must translate between conventions at every foreign call.
**Usage:** "The calling convention here passes the first four arguments in registers, so our shim must too."
**Related:** ABI differences, argument registers, stack discipline, convention shim
**Plain:** The agreed rules for how a function receives its inputs, hands back its result, and cleans up afterward. When ported code calls into foreign code, these rules must be translated at each call.
**Simple:** A restaurant takes orders by ticket; the kitchen next door takes them shouted. A runner rewrites every ticket into a shout.

### argument registers (parameter registers)
**Meaning:** Registers designated to carry the first arguments of a call instead of stack slots. The count and assignment differ per platform and per type.
**Usage:** "Argument registers run out at the fourth integer, so the fifth goes on the stack."
**Related:** calling convention, variadic argument handling, floating-point registers
**Plain:** Small, very fast storage slots inside the processor that carry a function's first few inputs, instead of placing them in memory. How many there are and which input goes where differs per platform.
**Simple:** A cashier has four hand trays for items. The fifth item has to go on the slower belt behind them.

### stack discipline (stack calling rules)
**Meaning:** Rules for who allocates stack arguments, aligns the stack pointer, and cleans up after a call. Discipline mismatches corrupt returns, not just arguments.
**Usage:** "Stack discipline differs on alignment at entry, which the thunk has to fix up."
**Related:** calling convention, stack alignment, red zone, frame layout
**Plain:** Rules for who makes room in memory for a function's inputs, how that memory area is lined up, and who tidies it after the call. Getting these wrong can corrupt returned results, not only inputs.
**Simple:** Two roommates share a desk. Each assumes the other clears it after dinner, so tomorrow's homework lands on old plates.

### stack alignment (stack pointer alignment)
**Meaning:** The requirement that the stack pointer hold a particular alignment at call boundaries, often sixteen bytes. Misalignment faults on strict host ABIs and vector code.
**Usage:** "Stack alignment of sixteen is mandatory before any vector call on the host."
**Related:** ABI differences, stack discipline, vector alignment, calling convention
**Plain:** The rule that the top of the memory stack must sit at a position evenly divisible by a set number, often sixteen bytes, whenever a function is called. Some hardware crashes if it isn't.
**Simple:** A parking garage only lets buses park starting at painted lines. Start halfway between lines and the gate refuses the bus.

### red zone (below-stack scratch area)
**Meaning:** A region below the stack pointer a function may use without adjusting it, defined by some ABIs. Code assuming a red zone breaks where none exists.
**Usage:** "The red zone assumption is baked into the guest leaf functions but not the host ABI."
**Related:** stack discipline, leaf function, ABI differences, calling convention
**Plain:** A scratch area just beyond the top of the memory stack that some platforms let a function use without officially reserving it. Code relying on it breaks on platforms that don't allow this.
**Simple:** In one office you may jot notes on the desk edge. Move offices and the edge belongs to a coworker who wipes it clean.

### variadic argument handling (varargs translation)
**Meaning:** Passing variable argument lists across ABIs with different save and promotion rules. Variadics are notoriously the last calls a shim gets right.
**Usage:** "Variadic argument handling needed a register save area the guest ABI never built."
**Related:** argument registers, calling convention shim, argument promotion, ABI differences
**Plain:** Passing a changing number of inputs to a function across platforms whose rules for storing and enlarging those inputs differ. These calls are usually the hardest for translation layers to get right.
**Simple:** A courier carries parcel stacks of any size between two post offices that number and wrap parcels differently, so every stack needs rewrapping.

### argument promotion (default argument promotion)
**Meaning:** Rules that widen small integer and float arguments before passing them in variadic calls. Promotion differs between C dialects and platforms.
**Usage:** "Argument promotion turned the guest byte argument into a host int at the boundary."
**Related:** variadic argument handling, calling convention, ABI differences
**Plain:** Rules that automatically enlarge small numbers to a standard bigger size before passing them to functions that accept a varying number of inputs. These rules differ between language versions and platforms.
**Simple:** A shipping company only accepts medium boxes, so every tiny parcel gets placed inside a medium box before it travels.

### return value convention (return convention)
**Meaning:** How return values are delivered: in a register, a register pair, or hidden stack storage for large structs. Large-struct returns are a porting trap.
**Usage:** "Return value convention for the matrix type uses a hidden first pointer on the host."
**Related:** calling convention, hidden return pointer, struct return, ABI differences
**Plain:** The rules for how a function delivers its result: in one fast processor slot, in two, or through hidden memory for large data. Large results are especially tricky when porting.
**Simple:** A delivery driver hands small parcels straight to you, but a sofa gets left in a hidden storage room you must check.

### hidden return pointer (sret pointer)
**Meaning:** A caller-supplied pointer through which a function returns a large struct by value. The pointer occupies the first argument slot invisibly in source.
**Usage:** "The hidden return pointer shifts every real argument by one register."
**Related:** return value convention, calling convention, argument registers
**Plain:** A hidden extra input, added by the compiler, that tells a function where in memory to place a large result. It takes the first input position, so every real input shifts over by one.
**Simple:** Before ordering, you hand the waiter a tray for your huge cake. Now everything you hand over afterward moves one spot down.

### struct return by value (aggregate return)
**Meaning:** Returning a whole structure instead of a pointer, with platform-specific delivery. Ports must reproduce the delivery, not just the fields.
**Usage:** "Struct return by value was passing through memory on the guest and registers on the host."
**Related:** return value convention, hidden return pointer, structure layout
**Plain:** Returning a whole bundle of fields from a function at once, instead of returning its address. How the bundle travels depends on the platform, and a port must copy that delivery method exactly.
**Simple:** One mail service ships a full toolbox in a truck; another hands it over in pieces. Same tools, but you must receive it their way.

### structure layout (struct layout)
**Meaning:** The order, offsets and padding of fields inside a composite type as compiled. Layout is ABI, not source: same declaration, different bytes.
**Usage:** "Structure layout differs between the platforms, so the network packet needs translation."
**Related:** alignment rules, padding rules, field offset, packed structures
**Plain:** How fields inside a grouped data record are actually ordered, positioned and spaced in memory once compiled. The same written code can produce different bytes on different platforms.
**Simple:** Two printers print the same form, but one adds wider margins, so the boxes land in different spots on the page.

### alignment rules (member alignment)
**Meaning:** Constraints on where each field type may start inside a struct, derived from the type's natural alignment. Rules decide where padding appears.
**Usage:** "Alignment rules put the eight-byte field at offset eight on one platform and four on the other."
**Related:** structure layout, natural alignment, padding rules, word size differences
**Plain:** Rules saying where each field may begin inside a grouped data record, based on its size. These rules decide where empty filler space gets inserted between fields.
**Simple:** On a bookshelf, big books may only start at marked spots, so small gaps appear before them.

### natural alignment (natural member alignment)
**Meaning:** Aligning each member to its own size, the default on most ABIs. Packed layouts deliberately violate it for file and network formats.
**Usage:** "Natural alignment is why the in-memory struct is bigger than the file version."
**Related:** alignment rules, packed structures, structure layout, padding rules
**Plain:** Placing each field in memory at a position that is a multiple of its own size, which most platforms do by default. Packed file and network formats deliberately skip this.
**Simple:** On a shelf with marks every inch, a 4-inch book may only start at 0, 4 or 8. A 1-inch book can start anywhere.

### padding rules (padding bytes)
**Meaning:** Filler bytes inserted between fields or at a struct's tail to satisfy alignment. Padding bytes have no defined value and must never leak into files.
**Usage:** "Padding rules differ at the tail, so we serialise field by field instead of dumping memory."
**Related:** structure layout, alignment rules, tail padding, serialisation
**Plain:** Empty filler bytes inserted between fields or at the end of a data record so each field starts at an allowed position. Their contents are unpredictable and must never be written into files.
**Simple:** Packing peanuts fill gaps between items in a box. You wouldn't list the peanuts on the packing slip as items.

### tail padding (trailing padding)
**Meaning:** Padding after the last field so arrays stride correctly to the next element's alignment. Tail padding is the field everyone forgets.
**Usage:** "Tail padding explains the two mystery bytes in each array element."
**Related:** padding rules, structure layout, array stride
**Plain:** Filler bytes added after the last field of a data record, so the next record in a row starts at an allowed position. It is easily overlooked.
**Simple:** Each locker in a row has empty space at the back, so the next locker's door lines up with the painted marks.

### packed structures (packed layout)
**Meaning:** Structs compiled with no inter-field padding, each field at its wire or file offset. Packing trades alignment faults for exact layout.
**Usage:** "Packed structures are used for the network header, never for in-memory objects."
**Related:** structure layout, natural alignment, serialisation, endian-aware parsers
**Plain:** Data records stored with no filler between fields, so each field sits at the exact position a file or network format expects. This gives exact layout, but some hardware then struggles reading fields.
**Simple:** Books squeezed tightly onto a shelf with no gaps fit the shelf exactly, but some are now hard to grab.

### alignment fault (unaligned access fault)
**Meaning:** A fault or slow path caused by loading a value from insufficiently aligned memory. Guest code may rely on hardware silently handling unaligned loads.
**Usage:** "Alignment fault on the host where the guest hardware just loaded through it."
**Related:** alignment rules, unaligned access emulation, structure layout, exception translation
**Plain:** An error, or a slowdown, that happens when a processor reads a value from a memory position its rules don't allow. Old code may depend on hardware that quietly handled such reads.
**Simple:** A coin machine only accepts coins dropped straight into the slot. Drop one at an angle and the machine jams instead of taking it.

### unaligned access emulation (unaligned load handling)
**Meaning:** Runtime handling that services guest unaligned accesses the host cannot perform atomically. It must preserve atomicity where the guest guaranteed it.
**Usage:** "Unaligned access emulation splits the load into two aligned pieces and merges them."
**Related:** alignment fault, atomic access translation, exception translation
**Plain:** Code running on the new hardware that handles reads from awkward memory positions the hardware can't do directly, often by splitting them into smaller reads. It must keep any all-at-once guarantee the old hardware gave.
**Simple:** A cashier can't scan a torn label, so they scan both halves and join the numbers, making sure no one else grabs the item meanwhile.

### atomic access translation (atomicity preservation)
**Meaning:** Reproducing guest atomic load and store guarantees on host hardware with different widths and rules. Lock-free code breaks silently without it.
**Usage:** "Atomic access translation needs a lock fallback for the guest's wide atomic store."
**Related:** unaligned access emulation, memory model mapping, lock-free code
**Plain:** Recreating the original hardware's promise that certain reads and writes happen all at once, never half-done, on new hardware with different rules. Code sharing data between threads breaks quietly without this.
**Simple:** Two people grab the same cookie jar. The lid only allows one hand in at a time, so nobody gets half a cookie.

### word size differences (pointer width differences)
**Meaning:** The move between 32-bit and 64-bit addressing, register width and long-integer size. Width changes pointer values, struct layout and code assumptions at once.
**Usage:** "Word size differences invalidate every stored pointer in the original save format."
**Related:** 32-to-64-bit porting, pointer width, long type size, address space layout
**Plain:** The change between 32-bit and 64-bit machines, which alters how big memory addresses, processor slots and some whole-number types are. Addresses, data layouts and assumptions in code all change together.
**Simple:** A town switches from five-digit to nine-digit house numbers. Every old address book entry suddenly points to the wrong house.

### 32-to-64-bit porting (64-bit widening port)
**Meaning:** Adapting code written for 32-bit pointers and longs to a 64-bit host. The work is hunting truncation assumptions, not just recompiling.
**Usage:** "32-to-64-bit porting found a dozen places truncating pointers to int."
**Related:** word size differences, pointer truncation, long type size, sign extension
**Plain:** Adapting code built for 32-bit addresses and numbers to run on a 64-bit machine. The real work is finding spots where code cuts large values down to smaller sizes, not just rebuilding it.
**Simple:** Moving from short to long phone numbers, you hunt for every form that only has room for seven digits.

### pointer truncation (pointer-to-int truncation)
**Meaning:** Storing a pointer in a narrower integer, safe only when addresses fit. Truncation bugs surface years later when the address space grows.
**Usage:** "Pointer truncation in the handle table corrupts every object past four gigabytes."
**Related:** 32-to-64-bit porting, word size differences, handle encoding, address mapping
**Plain:** Storing a memory address in a number type too small to hold it. This only works while addresses are small, and the bug appears later when memory grows.
**Simple:** You write phone numbers on a sticky note with room for seven digits. It works until someone has a ten-digit number.

### long type size (long integer width)
**Meaning:** The platform-dependent width of the long integer type, four bytes in some ABIs and eight in others. Code relying on it is never portable.
**Usage:** "Long type size is the one ABI choice that changed between our two targets."
**Related:** word size differences, fixed-width types, struct layout, ABI differences
**Plain:** How big the "long" whole-number type is, which depends on the platform: four bytes on some, eight on others. Code that depends on its size breaks when moved.
**Simple:** One country's "large" coffee is 12 ounces, another's is 20. Ordering "large" abroad gives you a surprise.

### fixed-width integer types (explicit-width types)
**Meaning:** Types with guaranteed widths such as int32 or uint64, used to make layouts portable. File and network formats should use these, never plain long.
**Usage:** "Fixed-width integer types made the save format survive the 64-bit port untouched."
**Related:** long type size, word size differences, serialisation, structure layout
**Plain:** Number types whose size is guaranteed, like exactly 32 or 64 bits. They make data layouts the same everywhere, so files and network messages should use them.
**Simple:** A recipe says "250 grams" instead of "one cup", so it turns out the same in every kitchen.

### sign extension (sign widening)
**Meaning:** Extending a negative value's sign bit when widening it to a wider type. Guest code often assumes extension the host instruction does not perform.
**Usage:** "Sign extension must be explicit where the guest load automatically sign-extended."
**Related:** word size differences, load extension rules, instruction lifting
**Plain:** When a negative number is copied into a bigger slot, its sign is copied into the new space so it stays negative. Old code may expect this to happen automatically where the new hardware doesn't do it.
**Simple:** Moving -5 from a small box to a big one, you fill the extra space with minus markers so it still reads negative.

### zero extension (zero widening)
**Meaning:** Padding a widened value with zeros instead of sign bits, the rule for unsigned loads. Mixing the two extension rules is a classic lifter bug.
**Usage:** "Zero extension of the byte load was accidentally emitting a sign-extending move."
**Related:** sign extension, load extension rules, instruction lifting
**Plain:** When a number is copied into a bigger slot, the new space is filled with zeros. This is the rule for numbers that can't be negative; mixing it up with sign extension is a classic bug.
**Simple:** You write 42 in a wider box and fill the empty spots in front with zeros: 0042.

### load extension rules (load widening semantics)
**Meaning:** Whether a narrow load sign-extends, zero-extends, or leaves upper bits untouched. The rule is part of the ISA contract a lifter must encode.
**Usage:** "Load extension rules differ between the guest load and the host load equivalent."
**Related:** sign extension, zero extension, instruction lifting, ISA-to-ISA translation
**Plain:** Rules for what happens to the extra space when a small value is read into a bigger slot: copy the sign, fill zeros, or leave it unchanged. A translation tool must reproduce exactly these rules.
**Simple:** A small number goes into a bigger slot. The rule says whether the empty front gets minus signs, zeros, or is left with old scribbles.

### endianness (byte order)
**Meaning:** Whether multi-byte values store their most significant byte first (big-endian) or last (little-endian). Porting swaps or preserves it per data kind, never blindly.
**Usage:** "Endianness flips every multi-byte field in the asset files, but not the instructions."
**Related:** big-endian, little-endian, endian-aware parsers, byte swapping
**Plain:** Whether numbers spanning several bytes are stored with the biggest part first (big-endian) or the smallest part first (little-endian). Porting decides for each kind of data whether to flip the order.
**Simple:** One country writes dates day-month-year, another year-month-day. Read the wrong way and 01-02 becomes a different day.

### big-endian (BE)
**Meaning:** Byte order storing the most significant byte at the lowest address. Many console architectures are big-endian where PCs are little-endian.
**Usage:** "Big-endian guest data must be swapped field by field on the little-endian host."
**Related:** endianness, little-endian, byte swapping, mixed-endian systems
**Plain:** Storing the most significant part of a number first, at the lowest memory position. Many game consoles did this, while PCs do the opposite.
**Simple:** Writing the number 1,234 starting with the thousands: "1, 2, 3, 4", the way you'd say it out loud.

### little-endian (LE)
**Meaning:** Byte order storing the least significant byte at the lowest address, the PC convention. Most host-native formats assume it throughout.
**Usage:** "Little-endian host code reads the guest constants back byte-reversed."
**Related:** endianness, big-endian, byte swapping, native byte order
**Plain:** Storing the least significant part of a number first, at the lowest memory position. This is the usual order on PCs, and most PC formats assume it.
**Simple:** Writing 1,234 starting with the ones digit: "4, 3, 2, 1". Read the usual way, it looks like 4,321.

### byte swapping (byteswap)
**Meaning:** Reversing the byte order of a multi-byte value, in hardware or software. Swapping belongs at format boundaries, not smeared through gameplay code.
**Usage:** "Byte swapping at the file layer keeps the engine code endian-clean."
**Related:** endianness, endian-aware parsers, network byte order, format conversion
**Plain:** Reversing the byte order of a number made of several bytes, done by hardware or code. It belongs where data enters or leaves, not scattered throughout the game code.
**Simple:** A customs officer flips every incoming sign to read left-to-right at the border, so nobody inside the country ever has to.

### mixed-endian systems (peripheral endianness)
**Meaning:** Machines whose CPU and devices or buses disagree on byte order. Each peripheral may need its own swap policy.
**Usage:** "Mixed-endian systems are why the sound DMA needed its own swap flag."
**Related:** endianness, byte swapping, device emulation, OS API shim
**Plain:** Machines where the processor and its attached devices disagree about byte order. Each device may need its own rule for flipping data.
**Simple:** In one house the TV remote and the radio read dial numbers in opposite directions, so each needs its own instructions.

### network byte order (wire byte order)
**Meaning:** The fixed big-endian convention used on the wire to keep protocols machine-independent. Host order is converted at exactly the socket boundary.
**Usage:** "Network byte order conversion happens in the packet layer, nowhere else."
**Related:** byte swapping, endianness, serialisation, protocol translation
**Plain:** A fixed byte order, biggest part first, that all machines use when sending data over a network, so any machine can read it. Each machine converts its own order exactly where data is sent or received.
**Simple:** Everyone at an international meeting speaks English at the table, then translates back to their own language at home.

### syscall translation (system call mapping)
**Meaning:** Reissuing guest system calls on the host kernel with translated arguments, buffers and error codes. Kernel objects rarely map one to one.
**Usage:** "Syscall translation maps guest file handles onto host descriptors behind an indirection table."
**Related:** OS API shim, system call trapping, error code mapping, handle translation
**Plain:** Taking requests a ported program makes to the original operating system and reissuing them to the new one, converting the inputs, data and error results. The two systems' objects rarely match one to one.
**Simple:** A traveler's foreign plug won't fit the wall, so an adapter converts it, and also changes the voltage.

### OS API shim (platform API shim)
**Meaning:** A compatibility layer presenting the guest operating system's API surface on the host. Shims translate calls, objects and conventions together.
**Usage:** "The OS API shim is where guest thread priorities become host thread classes."
**Related:** syscall translation, middleware replacement, platform abstraction layer
**Plain:** A layer that pretends to be the original operating system's set of services, while actually running on a different one. It converts requests, objects and conventions together.
**Simple:** A tour guide speaks your language and handles the local ticket booths for you, so you never deal with them directly.

### platform abstraction layer (PAL)
**Meaning:** The port's own seam where platform services (windowing, input, files, threads) are isolated behind one interface. A good seam makes the second port cheap.
**Usage:** "The platform abstraction layer swallowed the window and input differences in one module."
**Related:** OS API shim, backend replacement, portability seam, middleware replacement
**Plain:** A dividing layer in a port that hides platform services like windows, input, files and threads behind one interface. A well-built one makes porting to another platform much cheaper.
**Simple:** A universal phone charger brick: swap only the wall plug for each country, and the phone side never changes.

### handle translation (handle mapping)
**Meaning:** Maintaining a table that maps guest kernel or library handles to host objects. Translation lets invalid guest handles fail the way the guest expects.
**Usage:** "Handle translation keeps guest handle numbers stable so save data referencing them still parses."
**Related:** syscall translation, object identity mapping, error code mapping
**Plain:** Keeping a lookup table that connects the ID numbers the original program uses for system objects to the real objects on the new platform. Invalid IDs can then fail the way the original expects.
**Simple:** A coat check gives you ticket 12. Staff look it up on their list and fetch your real coat from wherever it hangs.

### error code mapping (errno translation)
**Meaning:** Converting error values between guest and host conventions at the shim boundary. Codes rarely align, so mappings are explicit tables.
**Usage:** "Error code mapping turned host access-denied into the guest's distinct read-only code."
**Related:** syscall translation, OS API shim, status propagation
**Plain:** Converting error codes between the original platform's conventions and the new platform's, wherever the two meet. The codes rarely line up, so explicit lookup tables are used.
**Simple:** A translator sees the hotel's "room unavailable" note and tells you your country's version: "fully booked".

### thread model mapping (threading model translation)
**Meaning:** Mapping guest threads, fibers or cooperative tasks onto host threads or coroutines. Scheduling guarantees matter more than the raw mapping.
**Usage:** "Thread model mapping runs guest fibers on a host thread pool with saved contexts."
**Related:** scheduling model mapping, cooperative multitasking, fibre migration, thread priority mapping
**Plain:** Fitting the original program's threads and lightweight tasks onto the new platform's threads or similar. Keeping the original's timing and ordering guarantees matters more than the direct match.
**Simple:** A play written for three actors is staged with two, who switch roles, while keeping every scene in the same order.

### scheduling model mapping (scheduler translation)
**Meaning:** Reproducing guest scheduling policy (priorities, timeslices, cooperative yields) on the host scheduler. Timing-sensitive code depends on it.
**Usage:** "Scheduling model mapping preserves the guest's cooperative yield points exactly."
**Related:** thread model mapping, thread priority mapping, deterministic replay, timing model
**Plain:** Recreating the original platform's rules for which task runs when, such as priorities, time slices and voluntary pauses, on the new platform. Code that depends on timing relies on this.
**Simple:** A board game gets ported to an app; the app must still give players turns in exactly the original order.

### thread priority mapping (priority translation)
**Meaning:** Converting guest priority numbers or classes onto host priority values. The scales almost never align linearly.
**Usage:** "Thread priority mapping compresses the guest's sixty-four levels into the host's five classes."
**Related:** scheduling model mapping, thread model mapping, OS API shim
**Plain:** Converting the original program's task priority numbers into the new platform's priority values. The two scales almost never line up evenly.
**Simple:** One school grades from 1 to 100; another uses A to F. Each score must be mapped onto the nearest letter.

### cooperative multitasking (cooperative scheduling guest side)
**Meaning:** A guest model where tasks yield voluntarily at explicit points rather than being preempted. Ports must keep yield points or deadlock.
**Usage:** "Cooperative multitasking in the guest means our preemptive host threads must still yield at the same spots."
**Related:** thread model mapping, scheduling model mapping, fibre migration
**Plain:** A setup in the original program where tasks hand over control only at chosen points, instead of being interrupted. A port must keep those hand-off points or tasks can get stuck waiting forever.
**Simple:** Kids share one swing and only swap when the rider says "your turn". Skip that call and nobody else ever swings.

### fibre migration (fiber relocation)
**Meaning:** Moving a guest fiber or coroutine between host threads while preserving its stack and context. Migration is required by work-stealing schedulers.
**Usage:** "Fibre migration copies the whole guest stack when the task moves pools."
**Related:** cooperative multitasking, thread model mapping, context save and restore
**Plain:** Moving a paused lightweight task from one worker thread to another while keeping its memory and progress intact. Schedulers that let idle workers take others' tasks need this.
**Simple:** A half-built puzzle on its board is carried to another table, so a different friend can keep working on it.

### context save and restore (context switch translation)
**Meaning:** Saving and restoring execution context when switching between guest tasks or modes. The saved set must match what the guest context actually holds.
**Usage:** "Context save and restore includes the guest flags nobody else remembers to save."
**Related:** thread model mapping, register mapping, context state, fibre migration
**Plain:** Saving a task's current state when switching to another task, then restoring it later. The saved state must include everything the original platform's tasks actually keep.
**Simple:** You bookmark your page and note where your pen rested before lending the book, so you can resume exactly where you stopped.

### memory model mapping (memory ordering translation)
**Meaning:** Reproducing guest memory-ordering guarantees on host hardware with different consistency rules. Missing barriers create heisenbugs in lock-free code.
**Usage:** "Memory model mapping inserts the fence the guest hardware gave us for free."
**Related:** atomic access translation, thread model mapping, lock-free code, barrier translation
**Plain:** Recreating the original hardware's guarantees about the order in which memory changes become visible, on new hardware with looser rules. Missing ordering steps cause rare bugs that vanish when you look for them.
**Simple:** A chef posts the order ticket only after plating. On the new kitchen's board, tickets can appear early unless the chef waits.

### barrier translation (fence translation)
**Meaning:** Emitting host memory barriers where guest code relied on implicit ordering. Barriers are placed by dependence analysis, not everywhere.
**Usage:** "Barrier translation added a full fence after every flag store on the weak host."
**Related:** memory model mapping, atomic access translation, instruction scheduling
**Plain:** Adding instructions on the new hardware that force memory changes to happen in order, where the original code relied on ordering that happened automatically. They are placed only where analysis shows they're needed.
**Simple:** A crossing guard stops cars so kids cross before traffic moves on, placed only at the busy corners.

### cache coherency mapping (coherency model translation)
**Meaning:** Reproducing the guest's cache and DMA coherency guarantees on the host. Incoherent paths need explicit flushes the guest never wrote.
**Usage:** "Cache coherency mapping flushes before DMA because the host path is not coherent."
**Related:** memory model mapping, DMA translation, device emulation
**Plain:** Recreating the original hardware's guarantees that its processor and other devices see the same memory contents. Where the new hardware doesn't keep them in sync, the port adds explicit flushes the original never needed.
**Simple:** Before the delivery truck reads your shared notebook, you copy your scribbled sticky notes into it, or the driver sees stale pages.

### virtual address space mapping (address space translation)
**Meaning:** Reproducing the guest's virtual memory layout, protections and reserve patterns on the host. Fixed-address guests need a reserved replica region.
**Usage:** "Virtual address space mapping reserves the guest layout so absolute pointers stay valid."
**Related:** address mapping, memory remapping, word size differences, memory protection
**Plain:** Recreating the original platform's memory map, its access permissions and reserved areas, on the new platform. Programs that expect fixed memory positions need a matching copy of that area set aside.
**Simple:** A theater rebuilds the old stage with seats in identical spots, so every old ticket still leads to the right seat.

### memory protection mapping (page protection translation)
**Meaning:** Translating guest page permission bits (read, write, execute) onto host protections. Execute-never host policies can forbid guest self-modifying code outright.
**Usage:** "Memory protection mapping had to grant execute on the data region for the legacy overlay loader."
**Related:** virtual address space mapping, self-modifying code handling, page permissions
**Plain:** Converting the original program's memory permission settings (read, write, run) to the new platform's. Some new platforms forbid running code from writable memory, blocking programs that rewrite their own code.
**Simple:** An old school let students write on the board and read it aloud. The new school bans reading aloud anything students wrote.

### page size differences (page granularity mismatch)
**Meaning:** Guest and host page sizes differing, so protection and mapping granularity change. Sub-page guest protections need emulation bookkeeping.
**Usage:** "Page size differences mean one host page covers four guest pages of mixed permission."
**Related:** memory protection mapping, virtual address space mapping, translation granularity
**Plain:** The original and new platforms dividing memory into chunks of different sizes, which changes how finely permissions and mappings can be set. Smaller original chunks need extra tracking to emulate.
**Simple:** An old map divides land into small lots; the new map only uses big blocks, so you track which part of each block was which lot.

### floating-point ABI differences (FP calling differences)
**Meaning:** Differences in how floating-point arguments, returns and rounding modes are passed and configured. Denormals and contraction rules ride along.
**Usage:** "Floating-point ABI differences in contraction changed results in the last decimal place."
**Related:** calling convention, floating-point mode translation, precision matching, rounding mode
**Plain:** Differences between platforms in how decimal-point numbers are passed to and returned from functions, and how rounding is set up. Handling of tiny values and combined operations also differs, slightly changing results.
**Simple:** Two calculators show the same sum differently in the last digit, because each rounds its steps in its own way.

### rounding mode mapping (FP rounding translation)
**Meaning:** Preserving guest rounding modes on a host floating-point unit configured differently per thread. Modes must be saved around foreign calls.
**Usage:** "Rounding mode mapping sets round-to-nearest before every guest block that depends on it."
**Related:** floating-point ABI differences, floating-point mode translation, precision matching
**Plain:** Keeping the original program's rounding behavior for decimal numbers on new hardware whose rounding setting can differ per thread. The setting must be saved and restored around calls into other code.
**Simple:** Two cashiers round prices differently. Before you serve, you remind the new cashier: always round to the nearest cent.

### overflow and saturation mapping (saturating arithmetic translation)
**Meaning:** Reproducing guest saturating or wrapping arithmetic where the host wraps or traps. Multimedia instructions saturate most often.
**Usage:** "Overflow and saturation mapping emulates the guest's saturating add with a clamp sequence."
**Related:** vector instruction translation, floating-point ABI differences, instruction emulation
**Plain:** Recreating how the original hardware handled numbers that get too big: stopping at the maximum or wrapping around, where the new hardware behaves differently. Audio and video instructions most often stop at the maximum.
**Simple:** A volume knob turned past max stays at max. On the new stereo, it would jump back to silent unless you add a stop.

### struct packing for wire formats (wire struct layout)
**Meaning:** Laying out protocol and file structs with explicit field order and no compiler padding. Wire layout is specified in bytes, never in C.
**Usage:** "Struct packing for wire formats spells out every offset in the specification."
**Related:** packed structures, serialisation, structure layout, endian-aware parsers
**Plain:** Arranging records for files and network messages with an exact field order and no automatic filler bytes. The layout is described byte by byte, not left to how a programming language would arrange it.
**Simple:** A form specifies exactly which box on which line holds your name, so every office reads it the same.

### serialisation alignment (serialised layout)
**Meaning:** The rule that serialised data follows the format spec, not the in-memory struct layout. Conflating the two corrupts files across platforms.
**Usage:** "Serialisation alignment is documented per format, never assumed from the struct."
**Related:** packed structures, structure layout, file format versioning, endian-aware parsers
**Plain:** The rule that saved or sent data follows its written format description, not however the program arranges data in memory. Mixing the two up corrupts files when moved between platforms.
**Simple:** You copy a recipe onto the official card template, not by photocopying your messy notebook page.

### calling convention for callbacks (callback convention)
**Meaning:** The convention the host uses when calling back into guest or port code, which differs from the guest's own call sites. Bridges must translate both directions.
**Usage:** "Calling convention for callbacks is the mirror image of the outbound shim."
**Related:** callback thunk, calling convention shim, foreign function thunk
**Plain:** The rules the new platform uses when it calls back into ported code, which differ from the original's own calls. Bridges must translate calls in both directions.
**Simple:** An interpreter translates your question for the shopkeeper, then translates the reply back for you.

### variadic callback handling (callback varargs)
**Meaning:** Passing variadic arguments through a callback bridge whose host form has no variadic concept. The bridge usually marshals to an array.
**Usage:** "Variadic callback handling marshals everything into an argument array first."
**Related:** variadic argument handling, callback thunk, calling convention shim
**Plain:** Passing a changing number of inputs through a callback bridge whose new-platform side doesn't support that. The bridge usually packs the inputs into a list first.
**Simple:** A mailroom only takes one envelope, so it stuffs your loose pages into a single folder before sending.

### compatibility layer
**Meaning:** Software that lets programs built for one operating system or platform run on another by translating its system calls, library APIs or ABI to the host's equivalents, without emulating the whole machine.
**Usage:** "We don't need a VM; the compatibility layer maps those Win32 calls to POSIX."
**Related:** Wine, emulator, ABI, binary translation
**Plain:** A translator layer that lets a program made for one kind of computer system run on another by converting its requests.
**Simple:** A travel plug adapter lets your charger work abroad without changing the charger itself.

### POSIX (Portable Operating System Interface)
**Meaning:** An IEEE family of standards defining a Unix-like operating system API, including file I/O, processes, threads, signals and the shell and utilities. Linux, macOS and BSDs largely conform, making it the usual porting target.
**Usage:** "Stick to POSIX calls and the tool builds on both Linux and macOS."
**Related:** system call, Unix, compatibility layer, signal
**Plain:** A shared rulebook for how Unix-style operating systems should work, so programs written to it run on many of them.
**Simple:** Like standard paper sizes: a document formatted for A4 prints fine on any printer that follows the standard.

### Wine (Wine Is Not an Emulator)
**Meaning:** An open-source compatibility layer that runs Windows applications on Linux, macOS and BSD by reimplementing the Windows API and loading PE executables natively, rather than emulating a CPU or running Windows.
**Usage:** "The installer runs fine under Wine, but the anti-cheat driver obviously won't."
**Related:** compatibility layer, DXVK, PE format, Proton
**Plain:** A free tool that lets Windows programs run on Linux or Mac by imitating the parts of Windows those programs ask for.
**Simple:** Like an interpreter at a meeting: the guest speaks their usual language and the hosts still understand them.

### Win32-to-POSIX mapping
**Meaning:** Translating Windows API concepts to POSIX equivalents when porting or emulating: HANDLEs to file descriptors, events and critical sections to condition variables and mutexes, backslash drive paths to slash paths, and wide UTF-16 strings to UTF-8.
**Usage:** "Most of the port is Win32-to-POSIX mapping: CreateFile becomes open, WaitForSingleObject becomes a condvar wait."
**Related:** Win32 API (Windows API), POSIX (Portable Operating System Interface), error code mapping (errno translation), Wine (Wine Is Not an Emulator)
**Plain:** Working out which Linux or macOS feature does the job of each Windows feature when moving a program between them.
**Simple:** Translating a recipe from cups and Fahrenheit to grams and Celsius: each step has an equivalent, but some need care.

### Wine prefix (WINEPREFIX)
**Meaning:** A self-contained directory holding a fake Windows drive_c, registry and configuration in which Wine runs programs, selected with the WINEPREFIX environment variable. Separate prefixes isolate apps with conflicting DLL overrides, Windows versions or architectures.
**Usage:** "Give the old installer its own Wine prefix so its DLL overrides don't break the other app."
**Related:** Wine (Wine Is Not an Emulator), DLL override, environment variable, sandbox
**Plain:** A folder that acts like a separate pretend Windows computer, so a Windows program can run on Linux in its own space.
**Simple:** Like giving each house guest their own room with its own furniture, so they don't rearrange each other's things.

### ARM64EC (ARM64 Emulation Compatible)
**Meaning:** A Windows application binary interface for ARM64 code that follows x64 calling and data conventions, so native ARM64 functions and emulated x64 code can call each other inside one process. It lets apps port to ARM incrementally while keeping x64-only plugins.
**Usage:** "Build the host as ARM64EC so the old x64 plugin DLLs still load under emulation."
**Related:** Windows on ARM x64 emulation, ABI (application binary interface), AArch64 (ARM64), calling convention
**Plain:** A way for Windows programs on ARM-based PCs to mix new native ARM code with older Intel-style code in the same running app. Developers can convert parts of an app one at a time.
**Simple:** Like renovating a house room by room while people keep living in it; the old rooms and new rooms still connect through the same doors.

### LP64 and LLP64 (64-bit data models)
**Meaning:** The two common sets of type sizes on 64-bit systems. In LP64, used by Linux and macOS, long and pointers have 64 bits; in LLP64, used by Windows, long stays at 32 bits. Code that stores pointers in long breaks when moving to Windows.
**Usage:** "It works on Linux because of LP64; on Windows the cast to long drops half of the pointer."
**Related:** long type size, pointer truncation, fixed-width integer types, 32-to-64-bit porting
**Plain:** Two different agreements about how much space certain numbers take up in 64-bit programs.
**Simple:** Two countries both sell "large" cups, but in one of them the large cup holds only half as much.

### char signedness (signed versus unsigned char)
**Meaning:** Whether plain char in C can be negative is decided by the platform: usually yes on x86, usually no on ARM Linux. Comparisons with -1 or uses as an array index then change behaviour in a port, and compiler flags or explicit types fix it.
**Usage:** "The loop never ends on ARM because of char signedness; use int for the return value."
**Related:** sign extension, fixed-width integer types, ABI differences, undefined behavior
**Plain:** The same small number type may contain negative values on one processor but not on another.
**Simple:** A thermometer that shows minus five on one model and 251 on another.

### wchar_t size difference (16-bit versus 32-bit wide characters)
**Meaning:** The C type for wide characters has 16 bits on Windows and usually 32 bits on Linux and macOS. File formats, network data and structures that contain it are therefore not portable; UTF-8 or explicit char16_t types avoid the problem.
**Usage:** "The Linux tool wrote the header with wchar_t, so the Windows build sees a zero after every letter."
**Related:** text encoding conversion, structure layout, fixed-width integer types
**Plain:** A letter in memory takes up twice as much space on some systems as on others.
**Simple:** Two typewriters with different spacing: a form printed for one doesn't fit the other.

### sse2neon (SSE to NEON header)
**Meaning:** A C/C++ header that implements Intel SSE intrinsics with ARM NEON, so existing x86 vector code compiles for ARM64. It gives a fast first port, but intrinsics without a direct match are slower and hot loops deserve native NEON.
**Usage:** "Include sse2neon to get the ARM build running, then profile the skinning loop."
**Related:** SIMDe, vector instruction translation, Apple Silicon transition, NEON
**Plain:** A file that lets fast calculation code written for Intel processors also work on ARM chips.
**Simple:** A converted recipe with grams for cups: you can cook at once and refine it later.

### SIMDe (SIMD Everywhere)
**Meaning:** A header library that provides vector intrinsics of one processor family on others, for example AVX2 or NEON, through native instructions or portable fallbacks. It covers more instruction sets than sse2neon but still needs profiling on the target.
**Usage:** "With SIMDe we can test the NEON code path on an x86 machine."
**Related:** sse2neon, vector instruction translation, cross-compilation
**Plain:** A library that makes special fast instructions of one processor available on many others.
**Simple:** A universal remote control: it works with almost every television, but not always every button.

### feature test macro (_GNU_SOURCE, _POSIX_C_SOURCE)
**Meaning:** A macro defined before the first include that tells the C library which standards or extensions its headers should expose. If it is missing or defined too late, functions appear undeclared on some systems although they exist.
**Usage:** "Move the feature test macro above the includes, then the musl build finds the function."
**Related:** POSIX, conditional compilation, headers
**Plain:** A line at the start of a program that states which extra system functions it wants to use.
**Simple:** Telling the waiter first that you want the full menu, before the lunch card arrives.

### floating-point contraction (FMA contraction, -ffp-contract)
**Meaning:** The compiler's freedom to merge a multiplication and an addition into one fused operation with a single rounding. The result is often more accurate but not identical, so ARM64 and x86 builds of the same code can drift apart.
**Usage:** "Disable floating-point contraction for the simulation, or replays desync between the Mac and the PC."
**Related:** floating-point determinism, precision matching, rounding mode mapping, fused multiply-add
**Plain:** The computer does two calculation steps in one and therefore rounds only once, giving a slightly different result.
**Simple:** Rounding the bill once at the end instead of after every item: the totals differ by a cent.
