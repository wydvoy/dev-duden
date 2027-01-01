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

### ABI (application binary interface)
**Meaning:** The machine-level contract of a compiled program: which registers carry arguments, how the stack is laid out, how large types are and how structures are padded. A port or recompiler has to bridge the original platform's ABI and the host's wherever code from both sides meets.
**Usage:** "The guest passes that argument in a register our host ABI treats differently, so the wrapper has to move it."
**Related:** calling convention, struct padding, guest and host, name mangling
**Plain:** The exact rules compiled programs follow to talk to each other. Moving a program to another machine means translating between two sets of rules.
**Simple:** Plugs and sockets differ between countries. The device works abroad only with an adapter that matches every pin to the right contact.

### API (application programming interface)
**Meaning:** In porting, the set of functions a program expects its original system or console to provide, such as drawing, sound, input and files. Each one it uses must be found on the new platform, wrapped or rewritten.
**Usage:** "The game only touches about sixty functions of the console API, so we can reimplement those natively."
**Related:** ABI (application binary interface), compatibility layer, import stub (stubbed function), system call (syscall)
**Plain:** The list of services a program asks its system for. A new system has to offer the same services, or someone has to build them.
**Simple:** A traveling band expects a stage, microphones and power. A new venue has to supply each one, or the band can't play.

### import stub (stubbed function)
**Meaning:** A minimal replacement for a system function the program imports, which does nothing real and usually just returns success or a fixed value. Porters use it to get past calls that don't matter yet and to see what the program does next.
**Usage:** "I stubbed the achievement calls to return success, and now it boots to the menu."
**Related:** unimplemented import, high-level emulation, compatibility layer, mock
**Plain:** A fake version of a missing function that just says "done" so the program keeps running.
**Simple:** A light switch mounted on the wall before the wiring exists. You can flip it, and nothing else in the house has to wait.

### unimplemented import
**Meaning:** A function the program takes from the original system that the port or emulator hasn't written yet. When execution reaches it, the program stops or logs the name, which tells the developer what to implement or stub next.
**Usage:** "It crashes on an unimplemented import from the networking library, right after the title screen."
**Related:** import stub (stubbed function), import table, fixme message, dynamic linking
**Plain:** The program asks for a system service that nobody has built yet on the new platform, so it gets stuck there.
**Simple:** A recipe calls for an ingredient your pantry doesn't have. Cooking stops at that line, and now you know what to buy.

### system call (syscall)
**Meaning:** A request from a program to the operating system kernel, identified by number and arguments that differ between systems and processors. Emulators and compatibility layers intercept guest system calls and carry them out with host equivalents.
**Usage:** "The binary issues raw syscalls instead of going through the C library, so hooking the library doesn't catch them."
**Related:** kernel, QEMU user mode, compatibility layer, ABI (application binary interface)
**Plain:** The way a program asks the operating system to do something, like opening a file. Each system has its own way of asking.
**Simple:** Ordering at a counter abroad: you want the same coffee, but the staff only understand the order in their own language.

### libc differences (glibc, musl, MSVCRT)
**Meaning:** Variations between C standard libraries such as glibc and musl on Linux and Microsoft's C runtime on Windows. Extensions, error handling, locale support and formatting details differ, so code that relies on one may fail to build or act differently with another.
**Usage:** "It builds against glibc but not musl, because we call a GNU-only extension."
**Related:** POSIX, C standard library, symbol versioning trouble (glibc version not found), portability
**Plain:** The basic toolbox of C programs exists in several versions that don't behave exactly alike.
**Simple:** Two toolboxes both contain a wrench, but one has an extra adapter. A job that needs the adapter fails with the other box.

### Win32 API (Windows API)
**Meaning:** The core set of Windows functions for windows, files, threads, memory and more, which many older programs call directly. Porting them means replacing those calls with portable libraries or running the program through a reimplementation such as Wine.
**Usage:** "The tool calls Win32 everywhere, so a native Linux port means rewriting the window and file code."
**Related:** Wine, SDL, DirectX dependency, MSVC
**Plain:** The set of services Windows offers to programs. A program built around them doesn't run on other systems without help.
**Simple:** An appliance that only takes cartridges from one brand. Elsewhere you need a compatible replacement or a rebuilt slot.

### DirectX dependency
**Meaning:** A program's reliance on Microsoft's DirectX interfaces for graphics, sound or controller input, which other platforms don't provide. A port replaces them with cross-platform libraries, or translates the calls at run time, for example from Direct3D to Vulkan.
**Usage:** "The only thing keeping this game on Windows is the DirectX dependency in the renderer and audio."
**Related:** Direct3D, DXVK, SDL, Vulkan
**Plain:** The program needs Microsoft's tools for picture, sound and controls. Other systems need substitutes.
**Simple:** A stage show written around one theater's built-in lights and speakers. To tour, the crew has to swap in other equipment.

### COM emulation (Component Object Model)
**Meaning:** Providing Windows COM objects on another system, with their interface tables, reference counting and globally unique identifiers. Programs using DirectX or other COM-based services expect these, so compatibility layers and ports have to supply objects that behave the same way.
**Usage:** "The video player creates a COM object, so our shim needs a fake interface with working reference counting."
**Related:** Win32 API (Windows API), Wine, vtable, DirectX dependency
**Plain:** Many Windows programs get features through a special kind of building block. On other systems someone has to imitate those blocks.
**Simple:** A stand-in actor learns the same cues and lines as the original, so the rest of the cast can carry on unchanged.

### POSIX threads versus Windows threads
**Meaning:** The two common native threading interfaces, pthreads on Unix-like systems and the Win32 functions on Windows. Creating threads, waiting, events and priorities follow different rules, so a port maps one onto the other or switches to standard C++ or library threads.
**Usage:** "Windows events have no direct pthreads match, so we built one from a mutex and a condition variable."
**Related:** pthreads, condition variable, mutex, portability layer
**Plain:** Windows and Unix-like systems both let programs do several things at once, but with different commands and fine print.
**Simple:** Two sports both have referees and timeouts, yet the signals and rules differ. A team switching over has to relearn them.

### signals versus structured exceptions
**Meaning:** The two ways systems report faults such as invalid memory access: Unix-like systems send signals to a handler, while Windows raises structured exceptions. Emulators that catch faults on purpose, for example to detect hardware accesses, need separate code for each.
**Usage:** "The fastmem handler uses a signal on Linux, and on Windows we rewrote it with structured exception handling."
**Related:** segmentation fault, fastmem, SEH, crash handler
**Plain:** When a program does something illegal, Unix and Windows raise the alarm differently, so a port must listen for both.
**Simple:** One building warns of fire with a bell, another with flashing lights. Staff moving between them must react to the right one.

### file path separator (slash and backslash)
**Meaning:** The character between folder names in a path. Unix-like systems use the forward slash, Windows traditionally uses the backslash but also accepts slashes in most functions. Old code with hard-coded backslashes fails to find files after a port.
**Usage:** "The assets don't load on Linux because the paths are built with backslashes."
**Related:** case sensitivity, drive letters versus mount points, path normalization, portability
**Plain:** Windows and Unix write folder paths with different slashes, and a program using the wrong one can't find its files.
**Simple:** A phone number dialed with the wrong country format. The digits are right, but the call doesn't get through.

### line ending differences (CRLF and LF)
**Meaning:** Windows text files usually end lines with carriage return plus line feed (CRLF), Unix-like systems with line feed only (LF). After a port, parsers may keep a stray carriage return, scripts may fail to start and checksums of text files stop matching.
**Usage:** "The shell script dies with a strange error because it was checked out with CRLF line endings."
**Related:** gitattributes, text mode, checksum (CRC32, MD5, SHA-1), shebang
**Plain:** Systems mark the end of a line in text files differently. The mismatch can break programs or make files look odd.
**Simple:** One person ends each radio message with "over and out", another only with "over". A strict listener gets confused by the extra words.

### drive letters versus mount points
**Meaning:** Windows names storage volumes with letters such as C:, while Unix-like systems attach every volume somewhere inside one directory tree. Ported programs must stop assuming fixed drive paths, and compatibility layers map drive letters to host folders.
**Usage:** "The old installer writes to C: directly, so under Wine that ends up in a folder inside the prefix."
**Related:** Wine prefix, file path separator (slash and backslash), filesystem hierarchy, relative path
**Plain:** Windows gives each disk a letter. Linux and macOS hang disks into one big folder tree instead.
**Simple:** One town numbers separate buildings, another has one building with many wings. An address written for the first doesn't fit the second.

### symbolic link differences
**Meaning:** Symbolic links, files that point to another path, behave differently across systems. They are routine on Unix-like systems, while Windows may require developer mode or elevated rights to create them and distinguishes file links from directory links.
**Usage:** "The repo's symlinks arrive as plain text files on Windows, so the build can't find the headers."
**Related:** symbolic link, junction, Git, developer mode
**Plain:** A shortcut-like file that works freely on some systems needs extra permission or setup on others.
**Simple:** A note saying "see the blue folder" works in an office that follows such notes. Elsewhere people just read the note itself.

### SIMD intrinsics porting (SSE to NEON)
**Meaning:** Rewriting vector code that uses x86 SSE intrinsics so it runs on ARM with NEON. Most operations have close counterparts, but shuffles, rounding, NaN handling and some packed operations differ. Translation headers such as SIMDe or sse2neon can do much of the work.
**Usage:** "We got it running on ARM with sse2neon first, then hand-wrote the two hottest loops."
**Related:** NEON (ARM Advanced SIMD), SSE, intrinsics, SIMDe
**Plain:** Speed tricks written for one kind of processor must be rewritten for another, which does the same jobs with different commands.
**Simple:** A pianist's fingering doesn't carry over to an accordion. The melody stays, but the hand movements are worked out again.

### NEON (ARM Advanced SIMD)
**Meaning:** The vector instruction set of ARM processors, processing several numbers at once in 64 or 128 bit registers. In ports and translators it is the usual target for code that used x86 SSE or a console's vector unit.
**Usage:** "The recompiler maps the console's vector instructions to NEON on ARM builds."
**Related:** SIMD intrinsics porting (SSE to NEON), AArch64, SSE, intrinsics
**Plain:** ARM chips, found in phones and many newer computers, have special commands that handle several numbers in one step.
**Simple:** Stamping four envelopes with one wide stamp instead of stamping each envelope on its own.

### inline assembly replacement
**Meaning:** Rewriting processor-specific assembly embedded in C or C++ source as portable code, intrinsics or new assembly for the target. It is needed because the original instructions don't exist on the new processor, and some compilers reject the old syntax on certain targets.
**Usage:** "That inline x86 block was just a fast square root, so I replaced it with the standard function."
**Related:** inline assembly, intrinsics, MSVC, portability
**Plain:** Bits of code written directly in one chip's language have to be rewritten so other chips understand them.
**Simple:** A manual mostly in plain English has one paragraph in local slang. Readers elsewhere need that paragraph rephrased.

### compiler extension differences (MSVC, GCC and Clang)
**Meaning:** Non-standard language features that each compiler offers, such as special keywords, attributes, pragmas and relaxed syntax rules. Code written for one compiler may not build with another until these are replaced, wrapped in macros or enabled by a compatibility flag.
**Usage:** "Half the errors under GCC come from MSVC-only keywords in the headers."
**Related:** compiler built-in functions (builtins), MSVC, Clang and clang-cl, preprocessor macro
**Plain:** Each compiler, the tool that turns code into programs, accepts some extra phrases that the others don't understand.
**Simple:** A regional dialect works fine at home, but a listener from elsewhere stumbles over words that aren't in the standard language.

### compiler built-in functions (builtins)
**Meaning:** Functions the compiler implements itself, such as bit counting, byte swapping or overflow checks, often turning into one instruction. Their names and edge cases differ between compilers, so portable code and generated C wrap them behind common macros.
**Usage:** "The generated code uses the GCC byte swap builtin, and we map it to the MSVC intrinsic."
**Related:** intrinsics, byte swapping, compiler extension differences (MSVC, GCC and Clang), preprocessor macro
**Plain:** Ready-made shortcuts inside a compiler. Another compiler may call them something else or not have them.
**Simple:** Every phone has a timer, but the button sits in a different menu on each, so your instructions need a version per phone.

### unaligned pointer cast
**Meaning:** Treating a byte address as a pointer to a larger type even though it isn't a multiple of that type's size. It is undefined behavior in C, often works on x86, and can fault or misbehave on other processors or in vectorized code.
**Usage:** "The loader reads an int straight from offset three, which crashes on the ARM build."
**Related:** memory alignment, type punning, undefined behavior exposed by a port, bus error
**Plain:** The program reads a number from an awkward position in memory. Some chips tolerate that, others don't.
**Simple:** Parking across two bays works in an empty lot, but a garage with posts between the bays won't allow it.

### type punning
**Meaning:** Reading the bytes of one type as another, for example a float as an integer, through casts or unions. Old game code does it often; ports must watch for byte order and aliasing rules, and copying with memcpy is the safe form.
**Usage:** "The fast inverse square root relies on type punning, so I rewrote it with memcpy."
**Related:** strict aliasing flag (-fno-strict-aliasing), endianness, unaligned pointer cast, union
**Plain:** Looking at the same stored bits as if they were a different kind of value. The result can change between machines.
**Simple:** The digits 0304 mean the third of April in one country and the fourth of March in another. Same marks, different reading.

### bit-field order
**Meaning:** The order in which a compiler places C bit fields inside their storage unit, which the language leaves to the implementation. A port that maps them onto hardware registers or file data can read the wrong bits after changing compiler or byte order.
**Usage:** "On the little-endian host we had to reverse the bit-field order in the texture header."
**Related:** endianness, struct padding, bit mask, ABI (application binary interface)
**Plain:** Several small values packed into one number may be arranged front to back or back to front, depending on the compiler.
**Simple:** Two people pack the same items into a suitcase in opposite order. Reaching for the top item gives each of them something different.

### enum size
**Meaning:** The number of bytes a compiler uses to store an enumeration. Some old and embedded compilers shrink enums to the smallest type that fits, while desktop compilers usually use the size of an int, which shifts structure layouts and breaks saved data.
**Usage:** "The struct is four bytes too big because the original compiler used one-byte enums."
**Related:** struct padding, ABI (application binary interface), compiler flags, serialization
**Plain:** A list of named choices can take more or less memory depending on the compiler, which moves everything stored after it.
**Simple:** Swap a small box for a large one on a packed shelf and every item to its right ends up somewhere else.

### bool size
**Meaning:** The storage width of a true or false value, which the C and C++ standards don't fix. Some older compilers and platform conventions use four bytes where modern ones use one, changing structure layouts, function signatures and binary data.
**Usage:** "That old platform stored bool as four bytes, so the save struct doesn't line up on the host."
**Related:** struct padding, enum size, ABI (application binary interface), data type
**Plain:** Even a simple yes or no value takes different amounts of memory on different systems.
**Simple:** One form gives a yes or no question a single box, another a whole line. Copy answers between them and they land in the wrong spots.

### time_t size (year 2038 problem)
**Meaning:** The width of the C type holding seconds since 1970. Signed 32-bit values overflow in January 2038, and switching to 64 bits changes the layout of structures and save files that stored the old type.
**Usage:** "The save header embeds a 32-bit time_t, so we have to convert it instead of reading the struct directly."
**Related:** Unix time, integer overflow, serialization, 64-bit porting
**Plain:** Many old programs count time in a number that runs out of room in 2038. Making it bigger also changes how data is stored.
**Simple:** A car odometer with too few digits rolls over to zero. Fitting a longer one means redesigning the dashboard slot.

### uninitialized variable exposed by a port
**Meaning:** A variable read before it gets a value, harmless by luck in the original build because memory happened to hold something suitable. A new compiler or platform leaves other leftovers there, and the old bug suddenly shows.
**Usage:** "Enemies spawn at random spots only on the new build, turns out a position was never initialized."
**Related:** undefined behavior exposed by a port, MemorySanitizer, Valgrind, matching decompilation
**Plain:** The program forgot to set a value and got away with it for years. On a new machine the random leftover is different.
**Simple:** You always found a pen in that drawer without putting one there. In a new house, the drawer holds something else.

### undefined behavior exposed by a port
**Meaning:** Code that breaks the C or C++ rules, such as signed overflow or out-of-bounds access, but worked with the original compiler and processor. A new compiler may optimize it differently, so the ported program fails although the source looks unchanged.
**Usage:** "The loop never ends with optimizations on, it's relying on signed overflow."
**Related:** undefined behavior, UndefinedBehaviorSanitizer, optimization level (-O0, -O2), strict aliasing flag (-fno-strict-aliasing)
**Plain:** The code did something the language never promised would work. It worked by luck, and the luck ran out on the new system.
**Simple:** A shortcut across a neighbor's lawn worked for years. New owners put up a fence, and the usual route suddenly fails.

### evaluation order differences
**Meaning:** C and C++ leave the order in which function arguments and many subexpressions are computed up to the compiler. If they have side effects, such as drawing random numbers, a ported build can behave differently and replays or matching output can diverge.
**Usage:** "Both arguments call the random generator, and the new compiler evaluates them the other way around."
**Related:** side effect, unspecified behavior, determinism, matching decompilation
**Plain:** When one line asks for two things, the compiler picks which happens first, and another compiler may pick differently.
**Simple:** Two guests are told to take a card from the same deck. Who draws first decides which card each one gets.

### guest pointer (32-bit pointer in 64-bit host)
**Meaning:** An address that belongs to the emulated or recompiled program's memory space. The 64-bit host can't use it directly; it has to add the base of the guest memory block or look it up first, and byte-swap stored pointers where needed.
**Usage:** "You passed a guest pointer straight to memcpy, translate it with the memory base first."
**Related:** guest memory (emulated RAM), pointer relocation in assets, endianness, 64-bit porting
**Plain:** An address that only makes sense inside the imitated machine. The real computer must convert it before using it.
**Simple:** "Seat 12" means nothing until you know which train car it refers to. Add the car, and you can find the seat.

### pointer tagging conflicts
**Meaning:** Problems when a program hides flags in address bits it assumes are unused, high bits on old 32-bit machines or low alignment bits. On a new system, addresses may use those bits, so removing or checking the tag produces invalid pointers.
**Usage:** "The engine stores a flag in the top bit, which breaks as soon as allocations land above two gigabytes."
**Related:** tagged pointer, memory alignment, address space, 64-bit porting
**Plain:** The program scribbled notes into parts of an address it thought nobody used. On the new system those parts are needed.
**Simple:** You marked library books by writing in the last digit of their shelf number. Once shelves need that digit, books get lost.

### hard-coded address
**Meaning:** A fixed memory location written directly into code or data, such as a hardware register or a buffer's position on the original console. After porting nothing valid lives there, so it must become a symbol, a variable or an emulated access.
**Usage:** "It writes to a hard-coded address that was video memory on the console, so the port segfaults immediately."
**Related:** magic number (file signature), memory-mapped I/O, relocation, guest memory (emulated RAM)
**Plain:** The program insists on a specific spot in memory that meant something only on the old machine.
**Simple:** A letter addressed to a house that was demolished when the town was rebuilt. The mail carrier finds nothing there.

### reentrancy (re-entry into the translator)
**Meaning:** In recompiled or emulated programs, guest code calling host code that calls back into guest code while the first guest call is still active. The translator must keep register state, stack pointer and locks correct across these nested entries.
**Usage:** "The guest callback runs from inside our sort wrapper, and it clobbers the registers of the outer call."
**Related:** callback, register file (emulated registers), recursion, thunk
**Plain:** The translated program steps out to the real system, which calls back in before the first visit is finished.
**Simple:** While reading aloud you're asked to look up a word in the same book. Unless you keep a bookmark, you lose your place.

### exception model differences (SEH, Itanium)
**Meaning:** Compilers implement throwing and catching errors in incompatible ways, notably Windows structured exception handling and the table-based Itanium C++ ABI used by GCC and Clang elsewhere. Code from both worlds can't unwind through each other without help, and recompilers must recreate the guest's scheme.
**Usage:** "An exception can't cross from the recompiled PowerPC code into our host code, the models don't match."
**Related:** stack unwinding, signals versus structured exceptions, ABI (application binary interface), exception handling
**Plain:** Systems handle a program's error jumps in different ways that don't mix.
**Simple:** Two buildings have their own evacuation plans. Someone following one plan gets stuck at a door the other plan keeps closed.

### C++ name mangling differences
**Meaning:** Compilers encode C++ function names, namespaces and parameter types into symbol names using different schemes, chiefly Microsoft's and the Itanium ABI's. Objects built by different schemes don't link, so ports use C interfaces or match the original scheme.
**Usage:** "The symbol dump is MSVC-mangled, so run it through a demangler before writing the hooks."
**Related:** name mangling, demangler, extern C, linker
**Plain:** Each compiler invents its own internal labels for functions, so pieces built by different ones can't find each other.
**Simple:** Two warehouses label the same box with different coding systems. A picker trained on one can't find it in the other.

### stack size differences
**Meaning:** The default memory reserved for each thread's call stack varies between systems and C libraries, and some are small. Code with deep recursion or large local arrays can run fine on one platform and crash with a stack overflow on another.
**Usage:** "The loader thread overflows on musl, its default stack is much smaller, so we set the size explicitly."
**Related:** stack overflow, recursion, thread, libc differences (glibc, musl, MSVCRT)
**Plain:** Each system gives a program a different amount of scratch space for its running tasks, and too little makes it crash.
**Simple:** A stack of plates that fits a tall cupboard topples out of a low one.

### locale differences
**Meaning:** System language settings change how programs format and parse numbers and dates, compare strings and convert case. A port may suddenly read "1.5" as 1 where the decimal separator is a comma, or sort text differently.
**Usage:** "The config won't parse on German systems because the float parser expects a comma."
**Related:** localization, decimal separator, character encoding, collation
**Plain:** Countries write numbers and dates differently, and a program that follows the system setting can misread its own files.
**Simple:** A recipe says 1,500 grams of flour. One reader takes that as fifteen hundred grams, another as one and a half.

### clock source mapping (timer resolution)
**Meaning:** Replacing a program's original time sources, such as a console cycle counter or a Windows tick count, with host clocks of suitable precision and frequency. Wrong scaling or coarse resolution causes games to run too fast, stutter or desync.
**Usage:** "The port runs at double speed because we fed nanoseconds into code expecting console ticks."
**Related:** timer emulation, monotonic clock, frame pacing, cycle counting
**Plain:** The program measured time with the old machine's clock. The new one counts differently, so the values must be converted.
**Simple:** A recipe timed in one oven clock that ticks in half minutes goes wrong if you read those ticks as full minutes.

### socket API differences (Winsock and BSD sockets)
**Meaning:** Windows networking through Winsock closely resembles the BSD socket interface of Unix-like systems but differs in startup calls, handle types, error codes, closing functions and some options. Ports usually hide these behind a small wrapper or a networking library.
**Usage:** "It fails on Windows because nobody calls the Winsock startup function first."
**Related:** socket, Winsock, POSIX, portability layer
**Plain:** Windows and Unix handle network connections in nearly the same way, with enough small differences to break a program.
**Simple:** Two rental cars drive alike, but the wiper lever and fuel cap sit on opposite sides.

### dynamic library loading (LoadLibrary and dlopen)
**Meaning:** Loading a shared library while a program runs and looking up its functions by name, done with LoadLibrary and GetProcAddress on Windows and dlopen and dlsym on Unix-like systems. Ports also handle different file names and search paths.
**Usage:** "Plugins load through LoadLibrary today, we need a dlopen path for the Linux build."
**Related:** shared library, DLL, symbol, plugin
**Plain:** A program can pull in extra code while running. Each system has its own commands and file types for that.
**Simple:** Borrowing a tool mid-job: every workshop lends them, but each has its own sign-out sheet and shelf labels.
