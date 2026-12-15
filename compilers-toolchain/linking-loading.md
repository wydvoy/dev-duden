### static linking
**Meaning:** Combining object files and archives into a single executable at build time so all symbol addresses are resolved before the program runs.
**Usage:** "static linking gave us one self-contained binary with no runtime dependencies."
**Related:** object file, archive, symbol resolution

### dynamic linking
**Meaning:** Deferring symbol resolution to load time by referencing shared libraries instead of embedding their code into the executable.
**Usage:** "dynamic linking keeps the libraries out of the executable and shares them across processes."
**Related:** shared library, loader, symbol resolution

### linker (link editor)
**Meaning:** The tool that merges object files and libraries, resolves symbols, applies relocations, and writes an executable or shared library.
**Usage:** "the linker reported an undefined reference in the final pass."
**Related:** object file, symbol table, relocation

### symbol resolution
**Meaning:** Binding each undefined symbol reference to exactly one definition among object files and libraries.
**Usage:** "symbol resolution picked the strong definition over the weak one."
**Related:** symbol table, strong symbol, weak symbol

### symbol table
**Meaning:** The record of names to addresses and attributes in object files, used to resolve references and export interfaces.
**Usage:** "strip the symbol table from the release binary."
**Related:** symbol, object file, debug info

### undefined reference
**Meaning:** A linker error where a referenced symbol has no definition in any input object or library.
**Usage:** "the undefined reference came from a missing library on the link line."
**Related:** symbol resolution, link order, library

### relocation
**Meaning:** A recorded adjustment the linker or loader applies to code or data so addresses are correct after layout.
**Usage:** "the call site needs a relocation so the linker can patch the offset."
**Related:** fixup, relocation type, linker

### relocation type
**Meaning:** The specific rule for computing a relocation, such as PC-relative branch, absolute address, or GOT entry.
**Usage:** "the compiler emitted a PC-relative relocation for the call."
**Related:** relocation, PLT, GOT

### PC-relative relocation
**Meaning:** A relocation computed relative to the program counter, common for branches and data references in position-independent code.
**Usage:** "the call uses a PC-relative relocation so it works at any load address."
**Related:** relocation, PIE, branch

### absolute relocation
**Meaning:** A relocation that writes the full address of a symbol into a data field, common in non-PIC code.
**Usage:** "the absolute relocation forces the data into a writable section."
**Related:** relocation, PIC, dynamic relocation

### text relocation
**Meaning:** A relocation that must patch read-only code pages at load time, hurting sharing and requiring writable mappings.
**Usage:** "text relocations in the shared library increase its load time."
**Related:** PIC, relocation, shared library

### PLT (procedure linkage table)
**Meaning:** A table of small stubs that branch through the GOT to reach dynamically linked functions, enabling lazy binding.
**Usage:** "the call goes through the PLT to the shared library function."
**Related:** GOT, lazy binding, dynamic linking

### GOT (global offset table)
**Meaning:** A table holding runtime addresses of global symbols and data for position-independent references.
**Usage:** "the client code loads the function pointer from the GOT."
**Related:** PLT, PIC, dynamic relocation

### lazy binding
**Meaning:** Resolving a dynamic symbol on the first call rather than at program start, trading latency for startup speed.
**Usage:** "the first call goes through the PLT and resolves lazily."
**Related:** PLT, eager binding, GOT

### eager binding (now)
**Meaning:** Resolving all dynamic symbols when the program loads, avoiding latency spikes on first calls.
**Usage:** "we link with the now option for deterministic startup."
**Related:** lazy binding, PLT, BIND_NOW

### IFUNC (indirect function)
**Meaning:** An ELF mechanism where the loader calls a resolver at load time to select the function implementation, used for CPU dispatch.
**Usage:** "the string functions dispatch to the best implementation through IFUNC."
**Related:** function multiversioning, relocation, dynamic linker

### dynamic linker (ld.so)
**Meaning:** The runtime component that loads shared libraries, maps them, resolves dynamic symbols, and transfers control to the program.
**Usage:** "the dynamic linker could not find the library in the search path."
**Related:** loader, shared library, LD_LIBRARY_PATH

### loader
**Meaning:** The part of the operating system and runtime that maps executables into memory and starts execution.
**Usage:** "the loader maps the segments and jumps to the entry point."
**Related:** dynamic linker, entry point, program header

### program header (segment)
**Meaning:** An ELF structure describing a loadable segment's permissions, file offset, and address mapping.
**Usage:** "the text segment is mapped read-execute by the program header."
**Related:** section, ELF, memory mapping

### section header
**Meaning:** ELF metadata describing a section's name, type, size, and file offset used by linkers and tools.
**Usage:** "the linker script maps .text into the executable segment."
**Related:** section, ELF, linker script

### linker script
**Meaning:** A file controlling output section layout, memory regions, and symbol placement for the linker.
**Usage:** "the embedded build uses a linker script to place code at flash addresses."
**Related:** linker, section, memory map

### link order
**Meaning:** The order of libraries and objects on the link line, which affects symbol resolution for static archives.
**Usage:** "move the library after the object that references it to fix link order."
**Related:** static linking, archive, --start-group

### archive (static library)
**Meaning:** A file bundling object files, from which the linker extracts only the members needed to resolve symbols.
**Usage:** "the archive contains the object files for the whole module."
**Related:** static linking, object file, ar

### whole-archive
**Meaning:** A linker option that pulls every object from an archive rather than only the members resolving references.
**Usage:** "the registration code disappeared until we used whole-archive."
**Related:** archive, static linking, linker flag

### dead stripping (--gc-sections)
**Meaning:** Removing unreachable sections and symbols from the final binary to shrink hard size and load time.
**Usage:** "dead stripping dropped a third of the library's code."
**Related:** linker, section, code size

### link map
**Meaning:** A linker report showing input files, sections, symbol placements, and sizes that produced the output.
**Usage:** "the link map showed which library brought in the extra code."
**Related:** linker, diagnostics, code size

### link-time optimization (LTO)
**Meaning:** Performing optimization across object files at link time, enabling inlining and specialization across translation units.
**Usage:** "LTO inlined the helper from another translation unit."
**Related:** IR, inlining, linker

### thin LTO
**Meaning:** An LTO variant that optimizes per module with cross-module summaries instead of loading the whole program at once.
**Usage:** "thin LTO keeps large builds parallel and fast."
**Related:** LTO, incremental, summary

### shared library (dynamic library)
**Meaning:** A binary module linked at load time and mapped once into memory for all users, such as a .so, .dylib, or DLL.
**Usage:** "put the reusable code in a shared library."
**Related:** dynamic linking, soname, GOT

### DLL (dynamic-link library)
**Meaning:** The Windows shared library form, loaded by the OS loader and exporting symbols through an import/export mechanism.
**Usage:** "the plugin ships as a DLL next to the executable."
**Related:** shared library, import library, loader

### dylib
**Meaning:** The macOS shared library form, typically versioned with a compatibility version and install name.
**Usage:** "the framework exposes a dylib with a stable install name."
**Related:** shared library, dyld, install name

### soname
**Meaning:** The name a shared library advertises for runtime lookup, typically a versioned filename that dependent binaries record.
**Usage:** "the soname embeds the major version so updates stay compatible."
**Related:** shared library, versioning, dynamic linker

### library versioning
**Meaning:** Managing compatible and incompatible library releases through versioned sonames and symbol versions.
**Usage:** "the soname major bump signals a breaking library versioning change."
**Related:** soname, symbol versioning, ABI

### symbol versioning
**Meaning:** Attaching version tags to exported symbols so old and new implementations can coexist in one library.
**Usage:** "symbol versioning lets the new library keep serving old binaries."
**Related:** version script, shared library, ABI

### version script
**Meaning:** A linker file declaring which symbols are exported and under which version node.
**Usage:** "the version script hides all internal helpers from the export list."
**Related:** symbol versioning, shared library, symbol visibility

### rpath (DT_RPATH)
**Meaning:** An embedded search path in a binary for the runtime linker, searched before environment paths.
**Usage:** "the rpath points at the bundled library directory."
**Related:** runpath, dynamic linker, search path

### runpath (DT_RUNPATH)
**Meaning:** A newer embedded search path that applies after LD_LIBRARY_PATH and is inherited less broadly than rpath.
**Usage:** "set the runpath so the bundled libraries are found."
**Related:** rpath, dynamic linker, search path

### library search path
**Meaning:** The ordered list of directories the dynamic linker searches to locate shared libraries.
**Usage:** "the loader searched the default path, then the configured library search path."
**Related:** LD_LIBRARY_PATH, runpath, loader

### import library
**Meaning:** The small library file a linker uses to bind references to a DLL's exports on Windows.
**Usage:** "the project links against the import library for the DLL."
**Related:** DLL, linker, export table

### export table
**Meaning:** The list of symbols and addresses a shared library or DLL exposes to other modules.
**Usage:** "the export table grew when the new API was added."
**Related:** symbol visibility, DLL, shared library

### weak symbol
**Meaning:** A symbol definition that may be overridden by a strong definition or left undefined at link time.
**Usage:** "make the hook a weak symbol so the app can override it."
**Related:** strong symbol, symbol resolution, dynamic linking

### strong symbol
**Meaning:** A definition that takes precedence over weak symbols of the same name.
**Usage:** "the strong symbol in the executable wins over the library's weak one."
**Related:** weak symbol, symbol resolution, interposition

### common symbol
**Meaning:** A tentative global definition that the linker may merge with other definitions under older C rules.
**Usage:** "the common symbol merged two tentative definitions into one."
**Related:** weak symbol, symbol resolution, C linkage

### symbol interposition
**Meaning:** The dynamic linker's rule that a symbol defined earlier in the load order can override a later definition, enabling debugging shims.
**Usage:** "interposition let the profiler replace malloc."
**Related:** dynamic linking, LD_PRELOAD, symbol resolution

### LD_PRELOAD
**Meaning:** An environment mechanism that loads a shared library before the program's normal dependencies, intercepting its symbols.
**Usage:** "LD_PRELOAD injected the allocator tracer."
**Related:** interposition, dynamic linker, shared library

### visibility attribute
**Meaning:** A source annotation controlling whether a symbol is exported from a shared library by default.
**Usage:** "the hidden visibility attribute keeps the helper internal."
**Related:** symbol visibility, shared library, ABI

### copy relocation
**Meaning:** A dynamic relocation mechanism where a copy of a global variable is placed in the executable and references point to it.
**Usage:** "the executable got a copy relocation for the library's global."
**Related:** relocation, dynamic linking, PIC

### GNU hash table (GNU_HASH)
**Meaning:** The ELF dynamic symbol lookup hash that speeds up symbol resolution in large shared libraries.
**Usage:** "the GNU hash table made symbol lookup fast for the big library."
**Related:** dynamic symbol table, dynamic linker, ELF

### dynamic symbol table
**Meaning:** The subset of a symbol table exported or imported at runtime, visible to the dynamic linker.
**Usage:** "strip everything but the dynamic symbol table from the runtime binary."
**Related:** dynamic linking, symbol table, export table

### build-id
**Meaning:** A unique identifier section added to binaries to match them with debug files and symbol servers.
**Usage:** "the build-id matched the crash address to the debug file."
**Related:** debug info, symbolization, ELF

### split debug info
**Meaning:** Keeping debug information in separate files and referencing it from the binary to save runtime footprint.
**Usage:** "the package ships split debug info in a separate file."
**Related:** debug info, debug link, build-id

### debug link
**Meaning:** A small section pointing at an external debug file, used by debuggers to find separated debug information.
**Usage:** "the debug link leads to the .debug file for the stripped binary."
**Related:** split debug info, DWARF, symbolization

### static PIE
**Meaning:** A position-independent executable statically linked yet still relocatable at a randomized base address.
**Usage:** "the musl build produces a static PIE binary."
**Related:** PIE, static linking, ASLR

### relocation relaxation
**Meaning:** Linker optimization that replaces a long call or address sequence with a shorter one when the target is in range.
**Usage:** "relocation relaxation shortened the calls to the local functions."
**Related:** linker, trampoline, relocation

### section garbage collection
**Meaning:** The linker pass that discards sections not reachable from entry points or exported symbols.
**Usage:** "enable section garbage collection to shrink the image."
**Related:** dead stripping, linker, sections

### link-time dead code elimination
**Meaning:** Removing unused functions and data across object files during linking by analyzing reachability from roots.
**Usage:** "link-time dead code elimination removed the unused template instances."
**Related:** dead stripping, LTO, reachability

### entry point
**Meaning:** The initial address the loader transfers control to, typically the C runtime startup routine.
**Usage:** "the entry point runs the startup code before main."
**Related:** loader, CRT, main

### startup code (CRT)
**Meaning:** The runtime initialization code executed before main that sets up the C library and arguments.
**Usage:** "the CRT initializes the stack protector and global constructors."
**Related:** entry point, constructor, runtime

### constructor (global initializer)
**Meaning:** A function run before main to initialize globals and static objects, listed in init arrays.
**Usage:** "the static object's constructor runs during startup."
**Related:** .init_array, startup code, static initialization

### .init_array (init array)
**Meaning:** The ELF section holding function pointers to global constructors run at startup.
**Usage:** "add the initializer pointer to .init_array."
**Related:** constructor, ELF, startup code

### prelink
**Meaning:** An older technique of pre-resolving dynamic relocations in binaries ahead of time to speed up loading.
**Usage:** "prelink reduced startup cost but complicated updates."
**Related:** dynamic linking, relocation, startup

### dyld
**Meaning:** The macOS dynamic loader that maps dylibs, runs initializers, and resolves symbols.
**Usage:** "dyld printed the library search order with its diagnostic variable."
**Related:** loader, macOS, shared library

### dynamic loader audit
**Meaning:** A linker facility to trace dynamic linking events such as search paths and resolutions for debugging.
**Usage:** "set the audit variable to see every library the loader opens."
**Related:** dynamic linker, diagnostics, LD_DEBUG

### relocatable object
**Meaning:** An object file containing code and data with unresolved relocations, ready to be merged by the linker.
**Usage:** "compile each translation unit into a relocatable object."
**Related:** object file, relocation, linker

### static archive archive header
**Meaning:** The metadata block at the start of an archive listing the member files and offsets.
**Usage:** "the archive header records the member name and size."
**Related:** archive, object file, linker

### section group (COMDAT)
**Meaning:** A group of sections that must be included or discarded together, used for templates and inline functions.
**Usage:** "the COMDAT group lets the linker keep one copy of the template instantiation."
**Related:** linker, duplicate definitions, template

### linkonce (inline definition)
**Meaning:** A linkage rule allowing duplicate definitions of a function that the linker merges into one.
**Usage:** "the inline function is emitted as linkonce and merged."
**Related:** COMDAT, inline function, linker

### incremental linking
**Meaning:** Fast relinking by reusing previous link results for unchanged inputs, typical of MSVC and large builds.
**Usage:** "incremental linking cut the relink after the small edit."
**Related:** linker, incremental builds, object file

### link error (multiple definition)
**Meaning:** A linker failure when two strong definitions of the same symbol appear in the link.
**Usage:** "move the definition into the library to fix the multiple definition error."
**Related:** strong symbol, symbol resolution, link order

### linker flag (LDFLAGS)
**Meaning:** Options passed to the linker controlling library search, output type, layout, and optimizations.
**Usage:** "add the linker flag to link statically."
**Related:** compiler driver, linker, build flags

### link-time symbol wrapping
**Meaning:** A linker feature redirecting references to a symbol toward a wrapper function while leaving the original available.
**Usage:** "the wrap option let the test intercept the allocator."
**Related:** linker, interposition, symbol

### symbol stripping
**Meaning:** Removing symbol tables and debug information from a binary to reduce size.
**Usage:** "strip symbols from the shipped binary but keep the debug file."
**Related:** debug info, symbol table, code size

### ELF interpreter
**Meaning:** The ET_INTERP dynamic loader path embedded in an executable, specifying which ld.so to run.
**Usage:** "readelf lists the ELF interpreter used by the binary."
**Related:** ELF, dynamic linker, program header

### vDSO (virtual dynamic shared object)
**Meaning:** A small shared object mapped by the kernel to expose fast userspace implementations of system calls.
**Usage:** "the clock read goes through the vDSO instead of a syscall."
**Related:** dynamic linker, kernel, symbol

### symbol map file
**Meaning:** A linker output summarizing where symbols and sections landed in the final binary.
**Usage:** "the symbol map file showed the hot function at a bad alignment."
**Related:** link map, diagnostics, code layout

### relocation addend
**Meaning:** The constant offset added to the resolved symbol address when applying a relocation.
**Usage:** "the relocation addend accounted for the struct field offset."
**Related:** relocation, linker, symbol

### function address table
**Meaning:** A linker-populated array of function pointers used for dispatch or table-driven code.
**Usage:** "the loader fills the function address table at startup."
**Related:** relocation, dispatch, startup

### binding (symbol binding)
**Meaning:** The linker attribute of a symbol as global, local, or weak controlling its resolution behavior.
**Usage:** "the binding says local, so other modules cannot see the symbol."
**Related:** symbol visibility, weak symbol, strong symbol

### ELF section attributes (flags)
**Meaning:** The permissions and type bits on a section, such as allocatable, writable, or executable.
**Usage:** "mark the section executable so the linker places it in text."
**Related:** ELF, section, memory mapping

### page alignment (section alignment)
**Meaning:** Padding sections to page boundaries so each mapping has correct permissions.
**Usage:** "page alignment separates the read-only and writable segments."
**Related:** loader, section, memory mapping