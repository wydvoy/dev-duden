# ABI and API Mapping

Terms for the binary-interface and operating-system differences a port must bridge between guest and host.

### ABI differences (ABI mismatch)
**Meaning:** Systematic differences between two platforms in how code calls functions, lays out data and returns values. Ports reimplement the guest ABI on the host or adapt at every boundary.
**Usage:** "ABI differences in struct padding alone broke half the save-file compatibility."
**Related:** calling convention, structure layout, alignment rules, word size differences

### calling convention (call convention)
**Meaning:** The contract for passing arguments, returning values, and balancing the stack at a call. Porting must translate between conventions at every foreign call.
**Usage:** "The calling convention here passes the first four arguments in registers, so our shim must too."
**Related:** ABI differences, argument registers, stack discipline, convention shim

### argument registers (parameter registers)
**Meaning:** Registers designated to carry the first arguments of a call instead of stack slots. The count and assignment differ per platform and per type.
**Usage:** "Argument registers run out at the fourth integer, so the fifth goes on the stack."
**Related:** calling convention, variadic argument handling, floating-point registers

### stack discipline (stack calling rules)
**Meaning:** Rules for who allocates stack arguments, aligns the stack pointer, and cleans up after a call. Discipline mismatches corrupt returns, not just arguments.
**Usage:** "Stack discipline differs on alignment at entry, which the thunk has to fix up."
**Related:** calling convention, stack alignment, red zone, frame layout

### stack alignment (stack pointer alignment)
**Meaning:** The requirement that the stack pointer hold a particular alignment at call boundaries, often sixteen bytes. Misalignment faults on strict host ABIs and vector code.
**Usage:** "Stack alignment of sixteen is mandatory before any vector call on the host."
**Related:** ABI differences, stack discipline, vector alignment, calling convention

### red zone (below-stack scratch area)
**Meaning:** A region below the stack pointer a function may use without adjusting it, defined by some ABIs. Code assuming a red zone breaks where none exists.
**Usage:** "The red zone assumption is baked into the guest leaf functions but not the host ABI."
**Related:** stack discipline, leaf function, ABI differences, calling convention

### variadic argument handling (varargs translation)
**Meaning:** Passing variable argument lists across ABIs with different save and promotion rules. Variadics are notoriously the last calls a shim gets right.
**Usage:** "Variadic argument handling needed a register save area the guest ABI never built."
**Related:** argument registers, calling convention shim, argument promotion, ABI differences

### argument promotion (default argument promotion)
**Meaning:** Rules that widen small integer and float arguments before passing them in variadic calls. Promotion differs between C dialects and platforms.
**Usage:** "Argument promotion turned the guest byte argument into a host int at the boundary."
**Related:** variadic argument handling, calling convention, ABI differences

### return value convention (return convention)
**Meaning:** How return values are delivered: in a register, a register pair, or hidden stack storage for large structs. Large-struct returns are a porting trap.
**Usage:** "Return value convention for the matrix type uses a hidden first pointer on the host."
**Related:** calling convention, hidden return pointer, struct return, ABI differences

### hidden return pointer (sret pointer)
**Meaning:** A caller-supplied pointer through which a function returns a large struct by value. The pointer occupies the first argument slot invisibly in source.
**Usage:** "The hidden return pointer shifts every real argument by one register."
**Related:** return value convention, calling convention, argument registers

### struct return by value (aggregate return)
**Meaning:** Returning a whole structure instead of a pointer, with platform-specific delivery. Ports must reproduce the delivery, not just the fields.
**Usage:** "Struct return by value was passing through memory on the guest and registers on the host."
**Related:** return value convention, hidden return pointer, structure layout

### structure layout (struct layout)
**Meaning:** The order, offsets and padding of fields inside a composite type as compiled. Layout is ABI, not source: same declaration, different bytes.
**Usage:** "Structure layout differs between the platforms, so the network packet needs translation."
**Related:** alignment rules, padding rules, field offset, packed structures

### alignment rules (member alignment)
**Meaning:** Constraints on where each field type may start inside a struct, derived from the type's natural alignment. Rules decide where padding appears.
**Usage:** "Alignment rules put the eight-byte field at offset eight on one platform and four on the other."
**Related:** structure layout, natural alignment, padding rules, word size differences

### natural alignment (natural member alignment)
**Meaning:** Aligning each member to its own size, the default on most ABIs. Packed layouts deliberately violate it for file and network formats.
**Usage:** "Natural alignment is why the in-memory struct is bigger than the file version."
**Related:** alignment rules, packed structures, structure layout, padding rules

### padding rules (padding bytes)
**Meaning:** Filler bytes inserted between fields or at a struct's tail to satisfy alignment. Padding bytes have no defined value and must never leak into files.
**Usage:** "Padding rules differ at the tail, so we serialise field by field instead of dumping memory."
**Related:** structure layout, alignment rules, tail padding, serialisation

### tail padding (trailing padding)
**Meaning:** Padding after the last field so arrays stride correctly to the next element's alignment. Tail padding is the field everyone forgets.
**Usage:** "Tail padding explains the two mystery bytes in each array element."
**Related:** padding rules, structure layout, array stride

### packed structures (packed layout)
**Meaning:** Structs compiled with no inter-field padding, each field at its wire or file offset. Packing trades alignment faults for exact layout.
**Usage:** "Packed structures are used for the network header, never for in-memory objects."
**Related:** structure layout, natural alignment, serialisation, endian-aware parsers

### alignment fault (unaligned access fault)
**Meaning:** A fault or slow path caused by loading a value from insufficiently aligned memory. Guest code may rely on hardware silently handling unaligned loads.
**Usage:** "Alignment fault on the host where the guest hardware just loaded through it."
**Related:** alignment rules, unaligned access emulation, structure layout, exception translation

### unaligned access emulation (unaligned load handling)
**Meaning:** Runtime handling that services guest unaligned accesses the host cannot perform atomically. It must preserve atomicity where the guest guaranteed it.
**Usage:** "Unaligned access emulation splits the load into two aligned pieces and merges them."
**Related:** alignment fault, atomic access translation, exception translation

### atomic access translation (atomicity preservation)
**Meaning:** Reproducing guest atomic load and store guarantees on host hardware with different widths and rules. Lock-free code breaks silently without it.
**Usage:** "Atomic access translation needs a lock fallback for the guest's wide atomic store."
**Related:** unaligned access emulation, memory model mapping, lock-free code

### word size differences (pointer width differences)
**Meaning:** The move between 32-bit and 64-bit addressing, register width and long-integer size. Width changes pointer values, struct layout and code assumptions at once.
**Usage:** "Word size differences invalidate every stored pointer in the original save format."
**Related:** 32-to-64-bit porting, pointer width, long type size, address space layout

### 32-to-64-bit porting (64-bit widening port)
**Meaning:** Adapting code written for 32-bit pointers and longs to a 64-bit host. The work is hunting truncation assumptions, not just recompiling.
**Usage:** "32-to-64-bit porting found a dozen places truncating pointers to int."
**Related:** word size differences, pointer truncation, long type size, sign extension

### pointer truncation (pointer-to-int truncation)
**Meaning:** Storing a pointer in a narrower integer, safe only when addresses fit. Truncation bugs surface years later when the address space grows.
**Usage:** "Pointer truncation in the handle table corrupts every object past four gigabytes."
**Related:** 32-to-64-bit porting, word size differences, handle encoding, address mapping

### long type size (long integer width)
**Meaning:** The platform-dependent width of the long integer type, four bytes in some ABIs and eight in others. Code relying on it is never portable.
**Usage:** "Long type size is the one ABI choice that changed between our two targets."
**Related:** word size differences, fixed-width types, struct layout, ABI differences

### fixed-width integer types (explicit-width types)
**Meaning:** Types with guaranteed widths such as int32 or uint64, used to make layouts portable. File and network formats should use these, never plain long.
**Usage:** "Fixed-width integer types made the save format survive the 64-bit port untouched."
**Related:** long type size, word size differences, serialisation, structure layout

### sign extension (sign widening)
**Meaning:** Extending a negative value's sign bit when widening it to a wider type. Guest code often assumes extension the host instruction does not perform.
**Usage:** "Sign extension must be explicit where the guest load automatically sign-extended."
**Related:** word size differences, load extension rules, instruction lifting

### zero extension (zero widening)
**Meaning:** Padding a widened value with zeros instead of sign bits, the rule for unsigned loads. Mixing the two extension rules is a classic lifter bug.
**Usage:** "Zero extension of the byte load was accidentally emitting a sign-extending move."
**Related:** sign extension, load extension rules, instruction lifting

### load extension rules (load widening semantics)
**Meaning:** Whether a narrow load sign-extends, zero-extends, or leaves upper bits untouched. The rule is part of the ISA contract a lifter must encode.
**Usage:** "Load extension rules differ between the guest load and the host load equivalent."
**Related:** sign extension, zero extension, instruction lifting, ISA-to-ISA translation

### endianness (byte order)
**Meaning:** Whether multi-byte values store their most significant byte first (big-endian) or last (little-endian). Porting swaps or preserves it per data kind, never blindly.
**Usage:** "Endianness flips every multi-byte field in the asset files, but not the instructions."
**Related:** big-endian, little-endian, endian-aware parsers, byte swapping

### big-endian (BE)
**Meaning:** Byte order storing the most significant byte at the lowest address. Many console architectures are big-endian where PCs are little-endian.
**Usage:** "Big-endian guest data must be swapped field by field on the little-endian host."
**Related:** endianness, little-endian, byte swapping, mixed-endian systems

### little-endian (LE)
**Meaning:** Byte order storing the least significant byte at the lowest address, the PC convention. Most host-native formats assume it throughout.
**Usage:** "Little-endian host code reads the guest constants back byte-reversed."
**Related:** endianness, big-endian, byte swapping, native byte order

### byte swapping (byteswap)
**Meaning:** Reversing the byte order of a multi-byte value, in hardware or software. Swapping belongs at format boundaries, not smeared through gameplay code.
**Usage:** "Byte swapping at the file layer keeps the engine code endian-clean."
**Related:** endianness, endian-aware parsers, network byte order, format conversion

### mixed-endian systems (peripheral endianness)
**Meaning:** Machines whose CPU and devices or buses disagree on byte order. Each peripheral may need its own swap policy.
**Usage:** "Mixed-endian systems are why the sound DMA needed its own swap flag."
**Related:** endianness, byte swapping, device emulation, OS API shim

### endian-aware parsers (byte-order-aware readers)
**Meaning:** Parsers that read a declared byte order explicitly and convert fields as they go. They document the format's order in one place.
**Usage:** "Endian-aware parsers read the header marker and branch once, cleanly."
**Related:** endianness, byte swapping, asset format conversion, file format versioning

### network byte order (wire byte order)
**Meaning:** The fixed big-endian convention used on the wire to keep protocols machine-independent. Host order is converted at exactly the socket boundary.
**Usage:** "Network byte order conversion happens in the packet layer, nowhere else."
**Related:** byte swapping, endianness, serialisation, protocol translation

### syscall translation (system call mapping)
**Meaning:** Reissuing guest system calls on the host kernel with translated arguments, buffers and error codes. Kernel objects rarely map one to one.
**Usage:** "Syscall translation maps guest file handles onto host descriptors behind an indirection table."
**Related:** OS API shim, system call trapping, error code mapping, handle translation

### OS API shim (platform API shim)
**Meaning:** A compatibility layer presenting the guest operating system's API surface on the host. Shims translate calls, objects and conventions together.
**Usage:** "The OS API shim is where guest thread priorities become host thread classes."
**Related:** syscall translation, middleware replacement, platform abstraction layer

### platform abstraction layer (PAL)
**Meaning:** The port's own seam where platform services (windowing, input, files, threads) are isolated behind one interface. A good seam makes the second port cheap.
**Usage:** "The platform abstraction layer swallowed the window and input differences in one module."
**Related:** OS API shim, backend replacement, portability seam, middleware replacement

### handle translation (handle mapping)
**Meaning:** Maintaining a table that maps guest kernel or library handles to host objects. Translation lets invalid guest handles fail the way the guest expects.
**Usage:** "Handle translation keeps guest handle numbers stable so save data referencing them still parses."
**Related:** syscall translation, object identity mapping, error code mapping

### error code mapping (errno translation)
**Meaning:** Converting error values between guest and host conventions at the shim boundary. Codes rarely align, so mappings are explicit tables.
**Usage:** "Error code mapping turned host access-denied into the guest's distinct read-only code."
**Related:** syscall translation, OS API shim, status propagation

### thread model mapping (threading model translation)
**Meaning:** Mapping guest threads, fibers or cooperative tasks onto host threads or coroutines. Scheduling guarantees matter more than the raw mapping.
**Usage:** "Thread model mapping runs guest fibers on a host thread pool with saved contexts."
**Related:** scheduling model mapping, cooperative multitasking, fibre migration, thread priority mapping

### scheduling model mapping (scheduler translation)
**Meaning:** Reproducing guest scheduling policy (priorities, timeslices, cooperative yields) on the host scheduler. Timing-sensitive code depends on it.
**Usage:** "Scheduling model mapping preserves the guest's cooperative yield points exactly."
**Related:** thread model mapping, thread priority mapping, deterministic replay, timing model

### thread priority mapping (priority translation)
**Meaning:** Converting guest priority numbers or classes onto host priority values. The scales almost never align linearly.
**Usage:** "Thread priority mapping compresses the guest's sixty-four levels into the host's five classes."
**Related:** scheduling model mapping, thread model mapping, OS API shim

### cooperative multitasking (cooperative scheduling guest side)
**Meaning:** A guest model where tasks yield voluntarily at explicit points rather than being preempted. Ports must keep yield points or deadlock.
**Usage:** "Cooperative multitasking in the guest means our preemptive host threads must still yield at the same spots."
**Related:** thread model mapping, scheduling model mapping, fibre migration

### fibre migration (fiber relocation)
**Meaning:** Moving a guest fiber or coroutine between host threads while preserving its stack and context. Migration is required by work-stealing schedulers.
**Usage:** "Fibre migration copies the whole guest stack when the task moves pools."
**Related:** cooperative multitasking, thread model mapping, context save and restore

### context save and restore (context switch translation)
**Meaning:** Saving and restoring execution context when switching between guest tasks or modes. The saved set must match what the guest context actually holds.
**Usage:** "Context save and restore includes the guest flags nobody else remembers to save."
**Related:** thread model mapping, register mapping, context state, fibre migration

### memory model mapping (memory ordering translation)
**Meaning:** Reproducing guest memory-ordering guarantees on host hardware with different consistency rules. Missing barriers create heisenbugs in lock-free code.
**Usage:** "Memory model mapping inserts the fence the guest hardware gave us for free."
**Related:** atomic access translation, thread model mapping, lock-free code, barrier translation

### barrier translation (fence translation)
**Meaning:** Emitting host memory barriers where guest code relied on implicit ordering. Barriers are placed by dependence analysis, not everywhere.
**Usage:** "Barrier translation added a full fence after every flag store on the weak host."
**Related:** memory model mapping, atomic access translation, instruction scheduling

### cache coherency mapping (coherency model translation)
**Meaning:** Reproducing the guest's cache and DMA coherency guarantees on the host. Incoherent paths need explicit flushes the guest never wrote.
**Usage:** "Cache coherency mapping flushes before DMA because the host path is not coherent."
**Related:** memory model mapping, DMA translation, device emulation

### virtual address space mapping (address space translation)
**Meaning:** Reproducing the guest's virtual memory layout, protections and reserve patterns on the host. Fixed-address guests need a reserved replica region.
**Usage:** "Virtual address space mapping reserves the guest layout so absolute pointers stay valid."
**Related:** address mapping, memory remapping, word size differences, memory protection

### memory protection mapping (page protection translation)
**Meaning:** Translating guest page permission bits (read, write, execute) onto host protections. Execute-never host policies can forbid guest self-modifying code outright.
**Usage:** "Memory protection mapping had to grant execute on the data region for the legacy overlay loader."
**Related:** virtual address space mapping, self-modifying code handling, page permissions

### page size differences (page granularity mismatch)
**Meaning:** Guest and host page sizes differing, so protection and mapping granularity change. Sub-page guest protections need emulation bookkeeping.
**Usage:** "Page size differences mean one host page covers four guest pages of mixed permission."
**Related:** memory protection mapping, virtual address space mapping, translation granularity

### floating-point ABI differences (FP calling differences)
**Meaning:** Differences in how floating-point arguments, returns and rounding modes are passed and configured. Denormals and contraction rules ride along.
**Usage:** "Floating-point ABI differences in contraction changed results in the last decimal place."
**Related:** calling convention, floating-point mode translation, precision matching, rounding mode

### rounding mode mapping (FP rounding translation)
**Meaning:** Preserving guest rounding modes on a host floating-point unit configured differently per thread. Modes must be saved around foreign calls.
**Usage:** "Rounding mode mapping sets round-to-nearest before every guest block that depends on it."
**Related:** floating-point ABI differences, floating-point mode translation, precision matching

### overflow and saturation mapping (saturating arithmetic translation)
**Meaning:** Reproducing guest saturating or wrapping arithmetic where the host wraps or traps. Multimedia instructions saturate most often.
**Usage:** "Overflow and saturation mapping emulates the guest's saturating add with a clamp sequence."
**Related:** vector instruction translation, floating-point ABI differences, instruction emulation

### struct packing for wire formats (wire struct layout)
**Meaning:** Laying out protocol and file structs with explicit field order and no compiler padding. Wire layout is specified in bytes, never in C.
**Usage:** "Struct packing for wire formats spells out every offset in the specification."
**Related:** packed structures, serialisation, structure layout, endian-aware parsers

### serialisation alignment (serialised layout)
**Meaning:** The rule that serialised data follows the format spec, not the in-memory struct layout. Conflating the two corrupts files across platforms.
**Usage:** "Serialisation alignment is documented per format, never assumed from the struct."
**Related:** packed structures, structure layout, file format versioning, endian-aware parsers

### calling convention for callbacks (callback convention)
**Meaning:** The convention the host uses when calling back into guest or port code, which differs from the guest's own call sites. Bridges must translate both directions.
**Usage:** "Calling convention for callbacks is the mirror image of the outbound shim."
**Related:** callback thunk, calling convention shim, foreign function thunk

### variadic callback handling (callback varargs)
**Meaning:** Passing variadic arguments through a callback bridge whose host form has no variadic concept. The bridge usually marshals to an array.
**Usage:** "Variadic callback handling marshals everything into an argument array first."
**Related:** variadic argument handling, callback thunk, calling convention shim
