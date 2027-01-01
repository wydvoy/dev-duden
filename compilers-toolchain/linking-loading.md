### static linking
**Meaning:** Combining object files and archives into a single executable at build time so all symbol addresses are resolved before the program runs.
**Usage:** "static linking gave us one self-contained binary with no runtime dependencies."
**Related:** object file, archive, symbol resolution
**Plain:** Static linking combines all code into one file before the program runs, so it doesn't need extra files to work.
**Simple:** You build a game. All its pieces are packed into one file. When you run it, everything is already there.

### dynamic linking
**Meaning:** Deferring symbol resolution to load time by referencing shared libraries instead of embedding their code into the executable.
**Usage:** "dynamic linking keeps the libraries out of the executable and shares them across processes."
**Related:** shared library, loader, symbol resolution
**Plain:** A program uses separate files for common tasks instead of including them directly. These files are loaded when the program starts, allowing multiple programs to share them.
**Simple:** A game uses a separate file for its sound effects. When the game starts, it loads the sound file, and other games can use the same file too.

### linker (link editor)
**Meaning:** The tool that merges object files and libraries, resolves symbols, applies relocations, and writes an executable or shared library.
**Usage:** "the linker reported an undefined reference in the final pass."
**Related:** object file, symbol table, relocation
**Plain:** The linker combines separate code pieces into a single program. It fixes references between them and prepares the final file for running.
**Simple:** You write two parts of a game separately. The linker puts them together so the game runs as one.

### symbol resolution
**Meaning:** Binding each undefined symbol reference to exactly one definition among object files and libraries.
**Usage:** "symbol resolution picked the strong definition over the weak one."
**Related:** symbol table, strong symbol, weak symbol
**Plain:** When a program is built, the linker matches each name the code uses but doesn't define to exactly one place where that name is defined, in the object files and libraries.
**Simple:** Your code calls 'playSound', defined in another file. The linker finds the one file defining 'playSound' and connects the call to it.

### symbol table
**Meaning:** The record of names to addresses and attributes in object files, used to resolve references and export interfaces.
**Usage:** "strip the symbol table from the release binary."
**Related:** symbol, object file, debug info
**Plain:** A symbol table is a list inside a compiled file that records each function and variable name with its address and details. The linker uses it to match references to definitions.
**Simple:** You write a function called 'calculate' in one file. The symbol table notes its address, so the linker can connect a call from another file.

### undefined reference
**Meaning:** A linker error where a referenced symbol has no definition in any input object or library.
**Usage:** "the undefined reference came from a missing library on the link line."
**Related:** symbol resolution, link order, library
**Plain:** The linker can't find the code for a function or variable that was mentioned but never provided in the project's files or libraries.
**Simple:** You use a function from a library, but forget to include that library when linking, so the program can't find the function's code.

### relocation
**Meaning:** A recorded adjustment the linker or loader applies to code or data so addresses are correct after layout.
**Usage:** "the call site needs a relocation so the linker can patch the offset."
**Related:** fixup, relocation type, linker
**Plain:** A relocation is a note in compiled code marking an address that must be corrected once the code's final position in memory is known. The linker or loader then patches it.
**Simple:** Your note says 'see page 5', but binding the book moves that section. A marker tells the printer to fix the page number.

### relocation type
**Meaning:** The specific rule for computing a relocation, such as PC-relative branch, absolute address, or GOT entry.
**Usage:** "the compiler emitted a PC-relative relocation for the call."
**Related:** relocation, PLT, GOT
**Plain:** A relocation type is the exact rule for working out a corrected address, such as a distance from the current spot, a fixed full address, or a lookup-table entry.
**Simple:** A note says 'go to the café'. One rule writes steps from where you stand; another writes a street address.

### PC-relative relocation
**Meaning:** A relocation computed relative to the program counter, common for branches and data references in position-independent code.
**Usage:** "the call uses a PC-relative relocation so it works at any load address."
**Related:** relocation, PIE, branch
**Plain:** A PC-relative relocation records a target as a distance from the instruction being run, using the program counter, which holds that instruction's address. The distance stays correct wherever the whole program is loaded.
**Simple:** A note says 'the shop is 3 doors down'. Move the whole street anywhere and the note still works, because it counts from where you stand.

### absolute relocation
**Meaning:** A relocation that writes the full address of a symbol into a data field, common in non-PIC code.
**Usage:** "the absolute relocation forces the data into a writable section."
**Related:** relocation, PIC, dynamic relocation
**Plain:** An absolute relocation writes a symbol's full memory address into a data field. If the program loads somewhere else, that stored address must be corrected again at load time.
**Simple:** You write a friend's full street address on a card. If your friend moves, the card is wrong until you rewrite it.

### text relocation
**Meaning:** A relocation that must patch read-only code pages at load time, hurting sharing and requiring writable mappings.
**Usage:** "text relocations in the shared library increase its load time."
**Related:** PIC, relocation, shared library
**Plain:** A text relocation is an address fix that must be written into code pages meant to be read-only. The code must be temporarily editable at load time, which slows loading and reduces sharing between programs.
**Simple:** Readers share one locked manual copy. If it needs a correction, each reader needs a personal edited copy, so sharing is lost.

### PLT (procedure linkage table)
**Meaning:** A table of small stubs that branch through the GOT to reach dynamically linked functions, enabling lazy binding.
**Usage:** "the call goes through the PLT to the shared library function."
**Related:** GOT, lazy binding, dynamic linking
**Plain:** A table of tiny jump points in a program. Calls to functions in shared libraries go through it, and each function's real address can be looked up the first time it is called.
**Simple:** A hotel front desk forwards calls to guests. On the first call the clerk looks up the room; later calls connect straight away.

### GOT (global offset table)
**Meaning:** A table holding runtime addresses of global symbols and data for position-independent references.
**Usage:** "the client code loads the function pointer from the GOT."
**Related:** PLT, PIC, dynamic relocation
**Plain:** A GOT is a table of memory addresses for global data and functions, filled in when the program loads. Code reads addresses from it instead of fixing them in the code, so it works wherever things end up.
**Simple:** A hotel desk board lists which room each guest is in. Staff read the board instead of memorizing rooms, so guests can switch rooms.

### lazy binding
**Meaning:** Resolving a dynamic symbol on the first call rather than at program start, trading latency for startup speed.
**Usage:** "the first call goes through the PLT and resolves lazily."
**Related:** PLT, eager binding, GOT
**Plain:** Lazy binding looks up a library function's address only the first time the program calls it, not at startup. Startup is faster, but that first call takes longer.
**Simple:** A phone app skips finding a button's destination while opening. The first tap pauses to find it, so opening is faster.

### eager binding (now)
**Meaning:** Resolving all dynamic symbols when the program loads, avoiding latency spikes on first calls.
**Usage:** "we link with the now option for deterministic startup."
**Related:** lazy binding, PLT, BIND_NOW
**Plain:** Eager binding finds the addresses of all shared-library functions when the program loads, not on first use. Startup does more work, but no later first call pauses to look one up.
**Simple:** Before opening, a shop checks every supplier's phone number. Opening takes longer, but no one stops mid-day to look one up.

### IFUNC (indirect function)
**Meaning:** An ELF mechanism where the loader calls a resolver at load time to select the function implementation, used for CPU dispatch.
**Usage:** "the string functions dispatch to the best implementation through IFUNC."
**Related:** function multiversioning, relocation, dynamic linker
**Plain:** IFUNC lets a small resolver function run when a program loads and choose which version of a function to use, such as one matching the computer's CPU features.
**Simple:** A travel app has two versions of a feature, one per phone type. At launch, it checks your phone and uses the version that fits.

### dynamic linker (ld.so)
**Meaning:** The runtime component that loads shared libraries, maps them, resolves dynamic symbols, and transfers control to the program.
**Usage:** "the dynamic linker could not find the library in the search path."
**Related:** loader, shared library, LD_LIBRARY_PATH
**Plain:** The dynamic linker loads shared libraries when a program starts. It finds the libraries, connects them to the program, and lets the program use their functions.
**Simple:** When you run a game, the dynamic linker finds the extra files it needs, connects them to the game, and lets the game start using them.

### loader
**Meaning:** The part of the operating system and runtime that maps executables into memory and starts execution.
**Usage:** "the loader maps the segments and jumps to the entry point."
**Related:** dynamic linker, entry point, program header
**Plain:** The loader is part of the operating system that loads a program into memory and begins running it.
**Simple:** When you open an app, the loader puts its code into the phone's memory and starts it running.

### program header (segment)
**Meaning:** An ELF structure describing a loadable segment's permissions, file offset, and address mapping.
**Usage:** "the text segment is mapped read-execute by the program header."
**Related:** section, ELF, memory mapping
**Plain:** A program header in an ELF file tells the system how to load a part of the program into memory, including where it comes from in the file and what it can do there.
**Simple:** When you run a game, the header says which parts of the game file go into memory and if they can be read or run.

### section header
**Meaning:** ELF metadata describing a section's name, type, size, and file offset used by linkers and tools.
**Usage:** "the linker script maps .text into the executable segment."
**Related:** section, ELF, linker script
**Plain:** A section header in an ELF file tells tools like linkers about a section's name, type, size, and position. It helps organize and combine code and data during building.
**Simple:** A section header is like a label on a box in a warehouse. It says what's inside, how big it is, and where to put it when packing the final product.

### linker script
**Meaning:** A file controlling output section layout, memory regions, and symbol placement for the linker.
**Usage:** "the embedded build uses a linker script to place code at flash addresses."
**Related:** linker, section, memory map
**Plain:** A linker script is a file of layout rules for the linker. It says which sections go where in memory, which memory areas exist, and where certain names are placed.
**Simple:** A warehouse plan says tools go on shelf A and food on shelf B. Workers follow it, so every box lands where the plan says.

### link order
**Meaning:** The order of libraries and objects on the link line, which affects symbol resolution for static archives.
**Usage:** "move the library after the object that references it to fix link order."
**Related:** static linking, archive, --start-group
**Plain:** Link order is the sequence of object files and libraries given to the linker. For static libraries, the linker only pulls in code needed by what it has already seen, so order matters.
**Simple:** You list your game code, then the sound library. The linker reads the code first, sees it needs sound, then takes it from the library.

### archive (static library)
**Meaning:** A file bundling object files, from which the linker extracts only the members needed to resolve symbols.
**Usage:** "the archive contains the object files for the whole module."
**Related:** static linking, object file, ar
**Plain:** A static library is a file that groups compiled code pieces. The linker picks only what it needs to complete the program.
**Simple:** You build a puzzle from separate pieces. The box holds all the pieces, but you only use the ones that fit your picture.

### whole-archive
**Meaning:** A linker option that pulls every object from an archive rather than only the members resolving references.
**Usage:** "the registration code disappeared until we used whole-archive."
**Related:** archive, static linking, linker flag
**Plain:** Whole-archive is a linker option that includes every piece from a static library, even pieces no other code refers to. Without it, the linker leaves those unreferenced pieces out.
**Simple:** You pack only items on your list, so the unlisted flashlight stays home. With whole-archive, you pack the whole box, flashlight included.

### dead stripping (--gc-sections)
**Meaning:** Removing unreachable sections and symbols from the final binary to shrink hard size and load time.
**Usage:** "dead stripping dropped a third of the library's code."
**Related:** linker, section, code size
**Plain:** Dead stripping is when the linker removes code and data that nothing can reach from the final program. The file gets smaller and can load faster.
**Simple:** You build a game with extra tools. The linker drops tools no part of the game calls, so the game file shrinks.

### link map
**Meaning:** A linker report showing input files, sections, symbol placements, and sizes that produced the output.
**Usage:** "the link map showed which library brought in the extra code."
**Related:** linker, diagnostics, code size
**Plain:** A link map lists all the files and parts of code used to create a program. It shows where each piece is placed and how big they are.
**Simple:** You build a puzzle from different pieces. The link map is a list showing which pieces were used and where they fit in the final picture.

### link-time optimization (LTO)
**Meaning:** Performing optimization across object files at link time, enabling inlining and specialization across translation units.
**Usage:** "LTO inlined the helper from another translation unit."
**Related:** IR, inlining, linker
**Plain:** Link-time optimization lets the compiler optimize code across separate source files at the final linking step. It can copy a small function into the code that calls it, even from another file.
**Simple:** File B calls a helper written in file A. At link time, the compiler copies the helper into B's call spot, so no jump happens.

### thin LTO
**Meaning:** An LTO variant that optimizes per module with cross-module summaries instead of loading the whole program at once.
**Usage:** "thin LTO keeps large builds parallel and fast."
**Related:** LTO, incremental, summary
**Plain:** Thin LTO optimizes each module separately, using short summaries of the other modules. This avoids loading the whole program at once, so work can run in parallel.
**Simple:** Each part of a big app reads short notes about the others, then improves itself, so many parts can be improved at once.

### shared library (dynamic library)
**Meaning:** A binary module linked at load time and mapped once into memory for all users, such as a .so, .dylib, or DLL.
**Usage:** "put the reusable code in a shared library."
**Related:** dynamic linking, soname, GOT
**Plain:** A shared library is a file of compiled code that many programs use at once. The system loads it when a program starts, and its code sits in memory once for all of them.
**Simple:** Two apps both need the same image-reading code. The system loads one shared library file, and both apps use it instead of carrying separate copies.

### DLL (dynamic-link library)
**Meaning:** The Windows shared library form, loaded by the OS loader and exporting symbols through an import/export mechanism.
**Usage:** "the plugin ships as a DLL next to the executable."
**Related:** shared library, import library, loader
**Plain:** A DLL is a Windows file holding code that programs can share. The operating system loads it when a program needs it, and the program calls the functions it offers.
**Simple:** A Windows game starts and needs plugin code. The system loads the plugin's DLL file next to the game, so the game can call its functions.

### dylib
**Meaning:** The macOS shared library form, typically versioned with a compatibility version and install name.
**Usage:** "the framework exposes a dylib with a stable install name."
**Related:** shared library, dyld, install name
**Plain:** A dylib is a shared library file on macOS that many programs can use. Its install name is the path programs record to find it, and its compatibility version lets the system check that it still suits them.
**Simple:** A Mac app records its dylib's install name, a saved path. At launch, the system looks for the library there.

### soname
**Meaning:** The name a shared library advertises for runtime lookup, typically a versioned filename that dependent binaries record.
**Usage:** "the soname embeds the major version so updates stay compatible."
**Related:** shared library, versioning, dynamic linker
**Plain:** A soname is the name a shared library gives for programs to look it up at run time. It usually includes a version number, and programs record it when they are built.
**Simple:** An app was built with libexample.so.1 and saved that name. When libexample.so.2 is installed, the app still asks for .so.1 by name.

### library versioning
**Meaning:** Managing compatible and incompatible library releases through versioned sonames and symbol versions.
**Usage:** "the soname major bump signals a breaking library versioning change."
**Related:** soname, symbol versioning, ABI
**Plain:** Library versioning labels releases so compatible and incompatible changes can be told apart. A breaking change raises the soname's major number, so old programs keep asking for the old version.
**Simple:** A library changes how a function works and its name goes from .so.1 to .so.2. Old apps still ask for .so.1; new apps ask for .so.2.

### symbol versioning
**Meaning:** Attaching version tags to exported symbols so old and new implementations can coexist in one library.
**Usage:** "symbol versioning lets the new library keep serving old binaries."
**Related:** version script, shared library, ABI
**Plain:** Symbol versioning puts version tags on a library's exported functions. A library can keep an old and a new version of the same function, and each program gets the one it was built with.
**Simple:** A library tags two draw functions v1 and v2. An old game built with v1 calls the first; a new game calls v2.

### version script
**Meaning:** A linker file declaring which symbols are exported and under which version node.
**Usage:** "the version script hides all internal helpers from the export list."
**Related:** symbol versioning, shared library, symbol visibility
**Plain:** A version script is a file given to the linker. It lists which symbols a shared library exports, groups them under version labels, and hides the rest.
**Simple:** A library has one public function and two internal helpers. The script lists only the public one, so other programs can't see the helpers.

### rpath (DT_RPATH)
**Meaning:** An embedded search path in a binary for the runtime linker, searched before environment paths.
**Usage:** "the rpath points at the bundled library directory."
**Related:** runpath, dynamic linker, search path
**Plain:** An rpath is a list of folders stored inside a program for finding its libraries at run time. The system searches it first, before the environment's library paths.
**Simple:** An app stores the folder 'libs' next to itself as its rpath. When it starts, the system looks in 'libs' first and finds the bundled library.

### runpath (DT_RUNPATH)
**Meaning:** A newer embedded search path that applies after LD_LIBRARY_PATH and is inherited less broadly than rpath.
**Usage:** "set the runpath so the bundled libraries are found."
**Related:** rpath, dynamic linker, search path
**Plain:** A runpath is a list of folders stored in a program for finding libraries at run time. It is searched after LD_LIBRARY_PATH, and is not reused for a loaded library's own dependencies.
**Simple:** A user sets LD_LIBRARY_PATH to a test folder. The app's runpath names 'libs', but the system checks the test folder first, so the test library loads.

### library search path
**Meaning:** The ordered list of directories the dynamic linker searches to locate shared libraries.
**Usage:** "the loader searched the default path, then the configured library search path."
**Related:** LD_LIBRARY_PATH, runpath, loader
**Plain:** When a program starts, the dynamic linker checks an ordered list of folders to find the shared libraries it needs. It uses the first match it finds.
**Simple:** An app needs libfoo. The system checks folder A, finds nothing, then checks folder B, finds it, and loads it.

### import library
**Meaning:** The small library file a linker uses to bind references to a DLL's exports on Windows.
**Usage:** "the project links against the import library for the DLL."
**Related:** DLL, linker, export table
**Plain:** On Windows, an import library is a small file the linker reads to connect a program's calls to functions a DLL exports. It lists those functions but doesn't hold their full code.
**Simple:** Your program calls a DLL function. At build time, the linker reads the import library to record which DLL and function name to call.

### export table
**Meaning:** The list of symbols and addresses a shared library or DLL exposes to other modules.
**Usage:** "the export table grew when the new API was added."
**Related:** symbol visibility, DLL, shared library
**Plain:** A shared library lists the functions and locations it makes available to other programs. This list helps other programs find and use those functions.
**Simple:** A library has a list of tools it offers. When another app needs one, it checks this list to find where the tool is located.

### weak symbol
**Meaning:** A symbol definition that may be overridden by a strong definition or left undefined at link time.
**Usage:** "make the hook a weak symbol so the app can override it."
**Related:** strong symbol, symbol resolution, dynamic linking
**Plain:** A weak symbol is a definition the linker uses only if no strong definition of the same name exists. A weak reference to a missing symbol may stay unresolved without causing an error.
**Simple:** A library supplies a default hook marked weak. If the app defines its own hook, the linker uses the app's; otherwise the default runs.

### strong symbol
**Meaning:** A definition that takes precedence over weak symbols of the same name.
**Usage:** "the strong symbol in the executable wins over the library's weak one."
**Related:** weak symbol, symbol resolution, interposition
**Plain:** A strong symbol is a normal definition of a name. When the linker also finds a weak definition of that name, it keeps the strong one.
**Simple:** A library defines a weak hook, and your app defines a strong hook with the same name. The linker keeps your app's, so your code runs.

### common symbol
**Meaning:** A tentative global definition that the linker may merge with other definitions under older C rules.
**Usage:** "the common symbol merged two tentative definitions into one."
**Related:** weak symbol, symbol resolution, C linkage
**Plain:** A common symbol is an uninitialized global variable that older C rules let several files define. The linker merges them into one shared variable.
**Simple:** Two files each declare 'int count;' with no starting value. Under older C rules, the linker merges them, so both files use one variable.

### symbol interposition
**Meaning:** The dynamic linker's rule that a symbol defined earlier in the load order can override a later definition, enabling debugging shims.
**Usage:** "interposition let the profiler replace malloc."
**Related:** dynamic linking, LD_PRELOAD, symbol resolution
**Plain:** When a program loads, the dynamic linker uses the first definition of a name it finds in load order. A later library's definition of that name is hidden, which lets tools like profilers replace functions.
**Simple:** A profiler's library loads first and defines malloc, the memory-request function. When the app calls malloc, the profiler's version runs and counts it.

### LD_PRELOAD
**Meaning:** An environment mechanism that loads a shared library before the program's normal dependencies, intercepting its symbols.
**Usage:** "LD_PRELOAD injected the allocator tracer."
**Related:** interposition, dynamic linker, shared library
**Plain:** LD_PRELOAD is an environment setting that names a shared library for the loader to load before a program's others. Functions in it can take the place of same-named functions the program would otherwise use.
**Simple:** A developer starts a program with LD_PRELOAD naming a tracing library. That library loads first, so its malloc runs and logs each memory request.

### visibility attribute
**Meaning:** A source annotation controlling whether a symbol is exported from a shared library by default.
**Usage:** "the hidden visibility attribute keeps the helper internal."
**Related:** symbol visibility, shared library, ABI
**Plain:** A visibility attribute tells the compiler if a symbol should be visible outside a shared library. Hidden means only the library can use it.
**Simple:** You write a helper function inside a library. Mark it as hidden so other programs can't access it directly.

### copy relocation
**Meaning:** A dynamic relocation mechanism where a copy of a global variable is placed in the executable and references point to it.
**Usage:** "the executable got a copy relocation for the library's global."
**Related:** relocation, dynamic linking, PIC
**Plain:** When a program uses a global variable from a shared library, the variable is copied into the program itself, and both the program and the library then use that copy.
**Simple:** Instead of borrowing the neighbor's calendar, you copy it onto your fridge, and the neighbor starts writing on yours too.

### GNU hash table (GNU_HASH)
**Meaning:** The ELF dynamic symbol lookup hash that speeds up symbol resolution in large shared libraries.
**Usage:** "the GNU hash table made symbol lookup fast for the big library."
**Related:** dynamic symbol table, dynamic linker, ELF
**Plain:** GNU_HASH is a lookup structure in ELF shared libraries. It turns a symbol's name into a number that points to a small group of candidates, so the dynamic linker finds symbols faster in large libraries.
**Simple:** An app asks for 'draw_circle' from a huge library. The loader turns the name into a number and checks only that small group of names.

### dynamic symbol table
**Meaning:** The subset of a symbol table exported or imported at runtime, visible to the dynamic linker.
**Usage:** "strip everything but the dynamic symbol table from the runtime binary."
**Related:** dynamic linking, symbol table, export table
**Plain:** The dynamic symbol table lists the names a binary exports to others or imports from others at run time. The dynamic linker reads it to connect programs and libraries.
**Simple:** An app calls 'draw' from a library. At startup, the dynamic linker finds 'draw' in the library's dynamic symbol table and connects the call.

### build-id
**Meaning:** A unique identifier section added to binaries to match them with debug files and symbol servers.
**Usage:** "the build-id matched the crash address to the debug file."
**Related:** debug info, symbolization, ELF
**Plain:** A build ID is a unique code stored in a binary when it is built. Tools use it to match that exact build to its debug files, for example to read a crash report.
**Simple:** A game crashes and reports its build ID. Developers find the debug file with that ID, so report addresses become function names.

### split debug info
**Meaning:** Keeping debug information in separate files and referencing it from the binary to save runtime footprint.
**Usage:** "the package ships split debug info in a separate file."
**Related:** debug info, debug link, build-id
**Plain:** Split debug info keeps debugging details in a separate file instead of inside the binary. The binary stays smaller, and a debugger can still load the separate file when needed.
**Simple:** A game ships small, with debug details in a second file. After a crash, a developer loads that file to see where it failed.

### debug link
**Meaning:** A small section pointing at an external debug file, used by debuggers to find separated debug information.
**Usage:** "the debug link leads to the .debug file for the stripped binary."
**Related:** split debug info, DWARF, symbolization
**Plain:** A debug link is a reference in a program that tells a debugger where to find extra debugging details stored in a separate file.
**Simple:** A game file with its debug details removed crashes. Your debugger follows the link inside it to a separate file and shows the failing line.

### static PIE
**Meaning:** A position-independent executable statically linked yet still relocatable at a randomized base address.
**Usage:** "the musl build produces a static PIE binary."
**Related:** PIE, static linking, ASLR
**Plain:** A static PIE is a program with all its libraries built in that can still be loaded at a different, random memory address each run. It fixes its own addresses at startup.
**Simple:** You run a self-contained program twice. Each time it lands at a different memory spot, so it updates its own address notes to match.

### relocation relaxation
**Meaning:** Linker optimization that replaces a long call or address sequence with a shorter one when the target is in range.
**Usage:** "relocation relaxation shortened the calls to the local functions."
**Related:** linker, trampoline, relocation
**Plain:** When the linker sees that a call's target is close enough, it replaces a long call or address sequence with a shorter one. This makes the code smaller.
**Simple:** A call has long directions to a function. The linker sees the function is nearby and swaps in short directions.

### section garbage collection
**Meaning:** The linker pass that discards sections not reachable from entry points or exported symbols.
**Usage:** "enable section garbage collection to shrink the image."
**Related:** dead stripping, linker, sections
**Plain:** The linker keeps only the code and data reachable from the program's starting point or from names it shares with other programs. It discards the rest, so the file gets smaller.
**Simple:** Your program never calls a helper function. The linker finds no path to it from the start, drops it, and the file shrinks.

### link-time dead code elimination
**Meaning:** Removing unused functions and data across object files during linking by analyzing reachability from roots.
**Usage:** "link-time dead code elimination removed the unused template instances."
**Related:** dead stripping, LTO, reachability
**Plain:** The linker removes code that isn't used by checking which parts of the program can be reached from the starting points.
**Simple:** You write a function to draw a circle, but never call it. The linker deletes that function from the final program.

### entry point
**Meaning:** The initial address the loader transfers control to, typically the C runtime startup routine.
**Usage:** "the entry point runs the startup code before main."
**Related:** loader, CRT, main
**Plain:** The entry point is the address where the loader hands control to a program. It usually holds startup code that prepares things before main begins.
**Simple:** You double-click an app. The system jumps to its entry point, which runs setup steps first, and only then starts your main code.

### startup code (CRT)
**Meaning:** The runtime initialization code executed before main that sets up the C library and arguments.
**Usage:** "the CRT initializes the stack protector and global constructors."
**Related:** entry point, constructor, runtime
**Plain:** Before a program starts, startup code prepares the environment by setting up the C library and handling arguments.
**Simple:** You run a program with a file name. Startup code first sets up the C library and passes that name along, then main starts.

### constructor (global initializer)
**Meaning:** A function run before main to initialize globals and static objects, listed in init arrays.
**Usage:** "the static object's constructor runs during startup."
**Related:** .init_array, startup code, static initialization
**Plain:** A global constructor is a function that runs before main to set up global and static objects. Programs keep these functions in a startup list.
**Simple:** A game has a global score object. Before the first screen appears, its constructor runs and sets the score to zero.

### .init_array (init array)
**Meaning:** The ELF section holding function pointers to global constructors run at startup.
**Usage:** "add the initializer pointer to .init_array."
**Related:** constructor, ELF, startup code
**Plain:** .init_array is a list inside an ELF file (a common Linux program format) holding pointers to global constructors. At startup, each listed function is called before main.
**Simple:** A program has two global objects. At launch, it walks down a list and runs each object's setup function, then starts main.

### prelink
**Meaning:** An older technique of pre-resolving dynamic relocations in binaries ahead of time to speed up loading.
**Usage:** "prelink reduced startup cost but complicated updates."
**Related:** dynamic linking, relocation, startup
**Plain:** Prelink speeds up program startup by fixing address references before the program runs. It makes loading faster but can cause issues when updating the program.
**Simple:** Before running a game, prelink sets all its pieces to the right spots. But if the game changes, those spots might be wrong.

### dyld
**Meaning:** The macOS dynamic loader that maps dylibs, runs initializers, and resolves symbols.
**Usage:** "dyld printed the library search order with its diagnostic variable."
**Related:** loader, macOS, shared library
**Plain:** dyld is macOS's dynamic loader. When an app launches, it loads the shared libraries the app needs, runs their setup code, and links the app's function names to library code.
**Simple:** You open a Mac app that uses a shared drawing library. dyld loads that library first, so the app's draw calls reach working code.

### dynamic loader audit
**Meaning:** A linker facility to trace dynamic linking events such as search paths and resolutions for debugging.
**Usage:** "set the audit variable to see every library the loader opens."
**Related:** dynamic linker, diagnostics, LD_DEBUG
**Plain:** A tool that tracks how a program finds and loads libraries at runtime for debugging. It shows paths and resolution steps.
**Simple:** You run a game that crashes. The tool lists every library it tried to load, helping you find the missing one.

### relocatable object
**Meaning:** An object file containing code and data with unresolved relocations, ready to be merged by the linker.
**Usage:** "compile each translation unit into a relocatable object."
**Related:** object file, relocation, linker
**Plain:** A relocatable object is a file with code and data that needs adjustments before it can run. The linker fixes these adjustments when combining files.
**Simple:** You write a function in one file and a call to it in another. The linker connects them when building the final program.

### static archive archive header
**Meaning:** The metadata block at the start of an archive listing the member files and offsets.
**Usage:** "the archive header records the member name and size."
**Related:** archive, object file, linker
**Plain:** Information at the start of an archive file (a bundle of compiled files) that records each member's name, size and where it sits inside.
**Simple:** A photo folder lists each photo's name and size at the front, so you know what's inside without opening it.

### section group (COMDAT)
**Meaning:** A group of sections that must be included or discarded together, used for templates and inline functions.
**Usage:** "the COMDAT group lets the linker keep one copy of the template instantiation."
**Related:** linker, duplicate definitions, template
**Plain:** A section group keeps related code parts together. The linker includes or removes them all at once, avoiding duplicate copies of things like templates.
**Simple:** Two source files both use the same template, so each makes a copy. The linker sees the matching group and keeps one copy.

### linkonce (inline definition)
**Meaning:** A linkage rule allowing duplicate definitions of a function that the linker merges into one.
**Usage:** "the inline function is emitted as linkonce and merged."
**Related:** COMDAT, inline function, linker
**Plain:** The linker combines multiple copies of a function into one, removing duplicates. This happens when the function is marked as linkonce.
**Simple:** Two source files each include the same inline function, marked linkonce. When linking, the linker keeps one copy and drops the other.

### link error (multiple definition)
**Meaning:** A linker failure when two strong definitions of the same symbol appear in the link.
**Usage:** "move the definition into the library to fix the multiple definition error."
**Related:** strong symbol, symbol resolution, link order
**Plain:** The linker finds the same symbol defined in two places. It can't decide which one to use, so it stops the build.
**Simple:** You define a function in two files. When you build, the linker says it doesn't know which one to use.

### linker flag (LDFLAGS)
**Meaning:** Options passed to the linker controlling library search, output type, layout, and optimizations.
**Usage:** "add the linker flag to link statically."
**Related:** compiler driver, linker, build flags
**Plain:** A linker flag is an option given to the linker. It controls things like where to look for libraries, what kind of output to make, and how code is arranged.
**Simple:** You add a flag telling the linker to copy library code into your program. The finished file then carries its own copy of the library.

### link-time symbol wrapping
**Meaning:** A linker feature redirecting references to a symbol toward a wrapper function while leaving the original available.
**Usage:** "the wrap option let the test intercept the allocator."
**Related:** linker, interposition, symbol
**Plain:** A linker changes where a function call goes, sending it to a special wrapper instead. The original function is still there but not used directly.
**Simple:** You call a function to draw a shape. The linker sends that call to a helper first, which then lets the real drawing function run.

### symbol stripping
**Meaning:** Removing symbol tables and debug information from a binary to reduce size.
**Usage:** "strip symbols from the shipped binary but keep the debug file."
**Related:** debug info, symbol table, code size
**Plain:** Symbol stripping removes the symbol table and debug information from a program file to make it smaller. Developers can keep that removed information in a separate file for debugging.
**Simple:** You remove the name labels and debug notes from a program before sharing it. The file gets smaller, but crash reports show fewer readable names.

### ELF interpreter
**Meaning:** The PT_INTERP dynamic loader path embedded in an executable, specifying which ld.so to run.
**Usage:** "readelf lists the ELF interpreter used by the binary."
**Related:** ELF, dynamic linker, program header
**Plain:** An ELF interpreter is a path stored in a program file that names the dynamic loader the system should run first to load the program's libraries.
**Simple:** You launch a Linux program. The system reads its stored loader path, starts that loader first, and the loader brings in the program's libraries.

### vDSO (virtual dynamic shared object)
**Meaning:** A small shared object mapped by the kernel to expose fast userspace implementations of system calls.
**Usage:** "the clock read goes through the vDSO instead of a syscall."
**Related:** dynamic linker, kernel, symbol
**Plain:** The kernel provides a special helper library in memory that lets programs quickly access system functions without full system calls.
**Simple:** A game checks the time by reading a fast memory spot instead of asking the computer for help each time.

### symbol map file
**Meaning:** A linker output summarizing where symbols and sections landed in the final binary.
**Usage:** "the symbol map file showed the hot function at a bad alignment."
**Related:** link map, diagnostics, code layout
**Plain:** A report from the linker (the tool that joins compiled pieces into one program) showing where each function and data piece ended up in the final program.
**Simple:** After moving house, you write a list: books in the attic box, plates in kitchen drawer two.

### relocation addend
**Meaning:** The constant offset added to the resolved symbol address when applying a relocation.
**Usage:** "the relocation addend accounted for the struct field offset."
**Related:** relocation, linker, symbol
**Plain:** A relocation addend is a fixed number the linker adds to a symbol's final address when filling in a reference. It lets code point to a spot inside or after the symbol.
**Simple:** Code refers to a field inside a record. The linker finds the record's address, then adds the stored offset to reach that field.

### function address table
**Meaning:** A linker-populated array of function pointers used for dispatch or table-driven code.
**Usage:** "the loader fills the function address table at startup."
**Related:** relocation, dispatch, startup
**Plain:** A function address table is an array of function addresses. A program picks an entry by position to call that function, and the linker or loader fills in the addresses.
**Simple:** A program keeps a list of action functions. When you pick the third menu choice, it reads the third list entry and runs that function.

### binding (symbol binding)
**Meaning:** The linker attribute of a symbol as global, local, or weak controlling its resolution behavior.
**Usage:** "the binding says local, so other modules cannot see the symbol."
**Related:** symbol visibility, weak symbol, strong symbol
**Plain:** A symbol's binding is a linker label saying whether other files can see it and how name clashes are settled. Local means private to its file; global is shared; weak is shared but can be overridden.
**Simple:** A file marks its helper function 'local'. Another file calls that helper by name, but the joining tool can't see it, so it reports an error.

### ELF section attributes (flags)
**Meaning:** The permissions and type bits on a section, such as allocatable, writable, or executable.
**Usage:** "mark the section executable so the linker places it in text."
**Related:** ELF, section, memory mapping
**Plain:** ELF section attributes are flags on each part of a program file. They say whether the part is loaded into memory, can be changed, or can be run as code.
**Simple:** A program file marks its code 'run' and its data 'edit'. At startup, the system lets the code run but refuses to run the data.

### page alignment (section alignment)
**Meaning:** Padding sections to page boundaries so each mapping has correct permissions.
**Usage:** "page alignment separates the read-only and writable segments."
**Related:** loader, section, memory mapping
**Plain:** Page alignment adds padding so each section starts at the beginning of a memory page, a fixed-size block. Since permissions apply per page, each section can get its own access rules.
**Simple:** A bookcase lock works on whole shelves only. To lock the manuals but not the notebooks, you put each on its own shelf, leaving gaps.

### linker error (link failure)
**Meaning:** A build failure at the link step, after compilation succeeds, usually from undefined symbols (a declaration with no definition or missing library) or duplicate symbols defined in more than one object file.
**Usage:** "It compiles fine, it's a linker error: the library isn't on the link line."
**Related:** undefined reference, link error (multiple definition), linker, translation unit
**Plain:** A linker error happens when the pieces of a program compile but cannot be joined, because something is missing or defined twice.
**Simple:** Like assembling furniture where every part is fine but one screw is missing from the box.

### C++ standard library implementation (libstdc++, libc++, MSVC STL)
**Meaning:** The concrete library that provides the containers, algorithms, strings and runtime support defined by the C++ standard. libstdc++ ships with GCC, libc++ with LLVM and the MSVC STL with Visual Studio; they are not ABI-compatible, so passing standard types between code built against different ones breaks.
**Usage:** "The crash came from linking one library against libc++ and the rest against libstdc++."
**Related:** ABI (application binary interface), standard library, C runtime (CRT), linker
**Plain:** The actual code that provides C++'s built-in tools, like lists and text handling. Different compilers ship their own versions, which don't always mix.
**Simple:** Like different brands of the same toolkit: each has a hammer and screwdriver, but parts from one don't fit the other's case.

### DLL hell (dependency hell for shared libraries)
**Meaning:** Breakage caused when applications share system-wide dynamic libraries and one install replaces a library with an incompatible version, or several versions conflict. Side-by-side assemblies, versioned sonames and app-local copies are the usual remedies.
**Usage:** "Installing the other tool overwrote the shared runtime, classic DLL hell."
**Related:** shared library (dynamic library), soname, ABI (application binary interface), dynamic linking
**Plain:** Problems that appear when several programs share the same helper files and one program swaps in a version the others can't use.
**Simple:** Two families share one fridge, and one swaps the milk for oat milk; the other family's recipes stop working.

### ldd (list shared library dependencies)
**Meaning:** A Unix tool that prints which shared libraries an executable or library needs and where the dynamic loader would resolve each one, used to diagnose missing or wrong library versions. It may run the loader, so avoid it on untrusted binaries.
**Usage:** "Run ldd on the binary; libssl shows 'not found', so the container is missing it."
**Related:** dynamic linker, shared library, rpath, soname
**Plain:** A command that lists which shared helper files a program needs to start, and where the computer will find each one.
**Simple:** Like checking a recipe's ingredient list against your pantry before cooking, to spot anything missing.

### library search path (-L, -l)
**Meaning:** Linker options that control which libraries are linked: -L adds a directory to search, and -l<name> links lib<name> found there. Order matters for static libraries, and the link-time path differs from the runtime loader path.
**Usage:** "It links fine with -L pointing at the build dir, but at runtime it fails because the loader path doesn't include it."
**Related:** linker, rpath, static library, ldd (list shared library dependencies)
**Plain:** Settings that tell the build tool which folders to look in for shared code and which pieces of shared code to include.
**Simple:** Telling a helper 'look in the garage and the shed' and 'bring the ladder', so they know where to search and what to fetch.

### nm (symbol listing tool)
**Meaning:** A command-line tool that lists the symbols in object files, archives and binaries, with their type such as defined, undefined, weak, text or data. It is used to debug undefined-reference errors and check what a library exports.
**Usage:** "Check nm on the archive; the symbol shows as U, so it's referenced but never defined."
**Related:** symbol table, undefined reference, objdump, name mangling
**Plain:** A command that lists the names of functions and data inside a compiled file, and whether each one is provided there or needed from elsewhere.
**Simple:** Like reading a book's index to see which topics it covers and which it only refers you elsewhere for.

### fast linkers (lld, gold, mold)
**Meaning:** Alternative linkers designed to be much faster than the traditional GNU ld: gold from GNU binutils (now deprecated), lld from LLVM and mold, which links heavily in parallel. They shorten build turnaround for large C, C++ and Rust projects.
**Usage:** "Switching to mold took our incremental link from forty seconds to two."
**Related:** linker, link-time optimization (LTO), incremental build, build time
**Plain:** Newer versions of the tool that joins compiled pieces into a finished program, built to do the joining much faster.
**Simple:** Like swapping one person stapling a big report page by page for a team that staples sections at the same time.

### glibc (GNU C Library)
**Meaning:** The C standard library of most Linux distributions, providing system call wrappers, memory allocation, threads and the dynamic linker. A program built against a newer version may fail on an older system with "GLIBC_2.x not found"; the usual fix is to build on the oldest system you support.
**Usage:** "Build in the older container, otherwise customers on that distro get a glibc version error."
**Related:** dynamic linker, symbol versioning, musl / uClibc, C++ standard library implementation
**Plain:** The basic toolbox nearly every Linux program relies on. A program made for a newer one may not start with an older one.
**Simple:** A key cut for this year's lock that won't turn in last year's door.

### internal and external linkage (static, anonymous namespace)
**Meaning:** Whether a C or C++ name can be used from other source files: external linkage makes it visible to the linker, internal linkage keeps it private to one translation unit. Use static or an unnamed namespace for file-local helpers to avoid clashes and allow better optimization.
**Usage:** "Give the helper internal linkage, because another file defines a function with the same name."
**Related:** translation unit, one definition rule, symbol visibility, linker
**Plain:** Whether a name in one file can be used by other files or stays private.
**Simple:** Nicknames used only within the family versus the name in the phone book.

### extern "C" (C linkage)
**Meaning:** A C++ declaration that gives a function C linkage, so its name is not mangled and other languages can find it. Such functions cannot be overloaded, and exceptions should not escape through them into C callers.
**Usage:** "Give the exported functions C linkage, or the plugin loader won't find them by name."
**Related:** name mangling, FFI, ABI, calling convention
**Plain:** A mark that gives a function a plain name, so programs in other languages can call it.
**Simple:** Using your plain name on an international badge instead of a nickname with symbols.

### identical code folding (ICF, COMDAT folding)
**Meaning:** A linker optimization that keeps only one copy of functions with identical machine code, which is common with templates and generics. It shrinks binaries, but aggressive modes give different functions the same address, which breaks address comparisons and confuses stack traces.
**Usage:** "The trace shows the wrong function name because identical code folding merged the two."
**Related:** linker, template instantiation, size optimization, section group
**Plain:** When two pieces of a program are exactly the same, only one is kept.
**Simple:** Two identical phone books on one shelf: keep one and point both labels at it.

### objcopy
**Meaning:** A binutils tool that copies an object file while changing its format or contents, such as extracting a raw binary for firmware, adding or removing sections, or splitting off debug information. LLVM provides llvm-objcopy.
**Usage:** "Use objcopy to turn the ELF file into a flat binary before flashing it."
**Related:** objdump, ELF, symbol stripping, split debug info
**Plain:** A tool that converts finished program files into another form or removes parts of them.
**Simple:** Repacking a gift: same present, different box, and the receipt taken out.

### symbol (linker symbol)
**Meaning:** A named entry in an object file that stands for a function or variable, either defined there or referenced from elsewhere. The linker matches references to definitions and assigns addresses.
**Usage:** "Undefined symbol means we declared it but no object file provides the body."
**Related:** symbol table, linker, relocation, name mangling
**Plain:** It is a name the compiled pieces use to find each other when they are joined into one program.
**Simple:** A name on a mailbox lets letters from other buildings find the right flat.

### import (symbol import) and export (symbol export)
**Meaning:** An export is a symbol a module makes available to others, and an import is a symbol it needs from another module. Linkers and loaders connect the two, especially across shared libraries.
**Usage:** "The loader fails because the plugin imports a function the host never exports."
**Related:** symbol, shared library, dynamic linker, symbol visibility
**Plain:** Compiled pieces publish what they offer and list what they need, so the system can hook them together.
**Simple:** A neighborhood board with one column for things people lend and another for things people are looking for.

### dllexport and dllimport
**Meaning:** Microsoft-specific declarations that mark what a DLL exposes and what code takes from one. dllexport places a function or data in the export table, and dllimport tells the compiler to access it through the import table.
**Usage:** "Wrap it in a macro that expands to dllexport when building the DLL and dllimport for users."
**Related:** DLL, import address table, symbol visibility, calling convention
**Plain:** Labels in Windows code saying which functions a library shares and which ones a program borrows.
**Simple:** One tag says "free to borrow" on the owner's shelf, the other says "borrowed from next door" on yours.

### .data, .bss and .rodata
**Meaning:** Common sections of a compiled binary for variables and constants. .data holds writable values with initial contents, .bss reserves zero-filled space that takes almost no room in the file, and .rodata holds read-only constants.
**Usage:** "That lookup table should be const so it lands in .rodata and stays out of RAM."
**Related:** .text section, linker script, ELF, object file
**Plain:** A program file sorts its stored values into groups: ones that start with a value, ones that start empty and ones that never change.
**Simple:** A filled-in form, a blank pad you only need to count, and a printed poster nobody writes on.

### .text section
**Meaning:** The section of an object file or executable that holds machine code. The loader normally maps it read-only and executable, so it can be shared between processes running the same program.
**Usage:** "The .text section doubled after we turned on aggressive unrolling."
**Related:** .data .bss and .rodata, ELF, code size, code layout
**Plain:** The part of a program file that contains the actual instructions the processor carries out. The name is historical and does not mean readable text.
**Simple:** In a furniture box, it is the assembly steps themselves, separate from the screws and spare parts.

### PE (Portable Executable, .exe)
**Meaning:** The file format Windows uses for executables, DLLs and drivers. It holds headers, sections of code and data, and tables for imports, exports and relocations that the loader reads.
**Usage:** "The PE header says it's a 32-bit build, so it won't load our 64-bit DLL."
**Related:** DLL, ELF, Mach-O, import address table
**Plain:** The standard layout of Windows program files, which tells the system how to load and start them.
**Simple:** A standard shipping container with a manifest on the door, so every port knows how to unload it.

### import address table (IAT)
**Meaning:** A table in a Windows PE image that the loader fills with the addresses of functions imported from DLLs. Code calls through its entries, so the machine code itself doesn't need patching for each load.
**Usage:** "The call goes through the IAT, which is why you see an indirect jump in the disassembly."
**Related:** PE format, dllimport, dynamic linker, global offset table
**Plain:** A lookup list that Windows fills in at startup with where each borrowed function actually is.
**Simple:** A blank phone list by the door gets the current numbers written in on moving day, and everyone dials from the list.

### LoadLibrary and dlopen (runtime loading)
**Meaning:** Library functions that load a shared library while a program is running: LoadLibrary on Windows and dlopen on Unix-like systems. The program then looks up functions by name with GetProcAddress or dlsym.
**Usage:** "We dlopen the codec only if it's installed, so the app still starts without it."
**Related:** shared library, plugin, dynamic linker, delay-loaded DLL
**Plain:** A running program can fetch an extra piece of code on demand and start using it.
**Simple:** Calling in a specialist only when a job needs one, instead of keeping them in the office all day.

### plugin (loadable module)
**Meaning:** A shared library or module that a host program finds and loads at runtime to add features, through an agreed interface. Host and plugin must match in ABI and version, or loading fails or crashes.
**Usage:** "The plugin was built with a different runtime, so passing strings across the boundary crashes."
**Related:** dlopen, ABI stability, shared library, symbol export
**Plain:** An add-on file that a program can load to gain new abilities without being rebuilt.
**Simple:** A new lens clicks onto a camera and works because the mount matches.

### delay-loaded DLL
**Meaning:** A Windows DLL that the linker sets up to be loaded only when one of its functions is first called, not at process start. A small helper stub does the loading, so failures surface at that first call.
**Usage:** "Delay-load the graphics DLL so the command-line mode starts without it."
**Related:** DLL, LoadLibrary, import address table, startup time
**Plain:** The program waits to bring in an extra code file until the moment it is first needed.
**Simple:** You only get the ladder from the shed when a bulb actually blows.

### main function vs _start
**Meaning:** main is where the programmer's code begins, but the operating system or loader jumps to an entry point such as _start first. That startup code sets up the runtime, runs initializers, calls main and handles its return value.
**Usage:** "It crashes before main, so look at the global constructors that run from the startup code."
**Related:** entry point, C runtime, static initialization order fiasco, loader
**Plain:** A program does some preparation before your first line runs and some wrapping up after your last one.
**Simple:** Before the actor steps on stage, someone has already opened the theater and switched on the lights.

### LD_LIBRARY_PATH
**Meaning:** An environment variable on Linux and other Unix-like systems listing extra directories the dynamic linker searches for shared libraries. It is handy for testing, and relying on it in production invites loading the wrong version.
**Usage:** "It only runs in your shell because LD_LIBRARY_PATH points at your build folder."
**Related:** dynamic linker, RPATH, ldconfig, shared library
**Plain:** A setting that tells the system to look in certain folders first for the shared code a program needs.
**Simple:** Telling a helper to check your own toolbox before going to the common storeroom.

### DYLD_LIBRARY_PATH and @rpath
**Meaning:** macOS mechanisms for locating dynamic libraries. DYLD_LIBRARY_PATH overrides the search through the environment and is restricted for protected processes, while @rpath in a library's install name is resolved against paths stored in the loading binary.
**Usage:** "Don't rely on DYLD_LIBRARY_PATH, set an @rpath so the bundled library is found."
**Related:** dyld, install_name_tool, RPATH, dynamic library
**Plain:** These settings tell a Mac where to look for the extra code files a program needs. One comes from outside, the other is written into the program.
**Simple:** A shouted tip about where the spare key is, compared with directions written on the key tag that move with the house.

### ldconfig (ld.so.cache)
**Meaning:** A Linux command that scans the configured library directories, updates version symlinks and writes ld.so.cache, which the dynamic linker consults to find libraries quickly. It is usually run after installing a shared library.
**Usage:** "You copied the .so into /usr/local/lib, now run ldconfig so the loader finds it."
**Related:** dynamic linker, shared library, soname, LD_LIBRARY_PATH
**Plain:** It refreshes the system's list of where shared code files are stored.
**Simple:** After adding new books, someone has to update the catalog, or visitors won't be told they exist.

### LD_DEBUG
**Meaning:** An environment variable understood by the glibc dynamic linker that makes it print what it is doing, such as library searches and symbol bindings. Setting it to help lists the categories.
**Usage:** "Run it with LD_DEBUG=libs and you'll see which copy of the library gets picked."
**Related:** dynamic linker, LD_LIBRARY_PATH, symbol resolution, glibc
**Plain:** A switch that makes the part of Linux that connects programs to their libraries explain each step.
**Simple:** Asking a delivery driver to call out every address they try, so you learn where the parcel went.

### patchelf and install_name_tool
**Meaning:** Tools that edit loading information in already built binaries. patchelf changes the interpreter, RPATH and needed libraries of ELF files, and install_name_tool changes library names and rpaths in Mach-O files.
**Usage:** "Fix the RPATH with patchelf during packaging instead of asking users to set variables."
**Related:** RPATH, ELF, Mach-O, dynamic linker
**Plain:** They change where a finished program looks for its helper files, without rebuilding it.
**Simple:** Crossing out the old address on a return label and writing the new one, leaving the parcel sealed.

### ar and ranlib
**Meaning:** ar bundles object files into a static library archive, and ranlib adds or updates the symbol index that lets the linker find the needed members. Modern ar can write the index itself.
**Usage:** "The linker says the archive has no index, run ranlib on it."
**Related:** static library, object file, linker, binutils
**Plain:** One tool packs compiled pieces into a single library file, the other makes a list of what is in it.
**Simple:** One person puts recipes into a binder, the other writes the index at the front.

### start-group and end-group
**Meaning:** The GNU-style linker options --start-group and --end-group, which make the linker rescan the enclosed static libraries until no new undefined symbols get resolved. They handle libraries that depend on each other, at some cost in link time.
**Usage:** "Wrap those two archives in a start-group and end-group, they call into each other."
**Related:** static library, circular library dependency, link order, linker
**Plain:** They tell the linker to go back and look again through a set of libraries instead of reading each one only once.
**Simple:** Two clues point to each other, so you flip between both pages until nothing new turns up.

### circular library dependency
**Meaning:** A situation where libraries need symbols from each other. Static linkers that scan archives in order may then report undefined symbols, fixed by grouping, repeating a library or restructuring the code.
**Usage:** "We've got a circular dependency between core and utils, move the logger into its own library."
**Related:** static library, link order, start-group and end-group, dependency graph
**Plain:** Two code libraries each need something from the other, which confuses the tool that joins them.
**Simple:** Each of two friends waits for the other to text first, unless someone breaks the circle.

### --as-needed
**Meaning:** A GNU-style linker option that records a shared library as a runtime dependency only if the program actually uses symbols from it. It affects libraries listed after it, so command line order matters.
**Usage:** "With --as-needed the library before the object files gets dropped, fix the link order."
**Related:** shared library, link order, dynamic linker, DT_NEEDED
**Plain:** The linker only notes down the helper libraries that are really used, not every one you mentioned.
**Simple:** You only put items on the packing list that you will actually wear on the trip.

### -Bsymbolic
**Meaning:** A linker option for shared libraries that binds references to global symbols to the library's own definitions when present, so the executable or other libraries can't override them. It changes interposition behavior and needs care.
**Usage:** "Link the plugin with -Bsymbolic so the host's same-named function doesn't hijack our calls."
**Related:** symbol interposition, shared library, symbol visibility, symbol collision
**Plain:** A library is told to use its own version of a function first, even if someone else offers one with the same name.
**Simple:** A household rule to use the kitchen's own salt, no matter what a guest brought along.

### fixup (linker fixup)
**Meaning:** A spot in generated code or data whose final value isn't known yet, together with a note on how to fill it in. The assembler resolves some fixups itself and turns the rest into relocations for the linker.
**Usage:** "The fixup is out of range for a short branch, so the linker needs a veneer."
**Related:** relocation, linker, assembler, symbol
**Plain:** A blank left in the compiled code that gets filled with the right address once it is known.
**Simple:** A draft says "see page ??" and the number is filled in when the layout is final.

### full RELRO (relocation read-only)
**Meaning:** A hardening setup where the dynamic linker resolves all symbols at startup and then marks relocated tables, including the global offset table, read-only. It is enabled with -z relro and -z now, at some startup cost.
**Usage:** "Enable full RELRO on the daemon, a bit of extra startup time is fine there."
**Related:** global offset table, lazy binding, dynamic linker, exploit mitigation
**Plain:** The program fills in its address lists once at the start and then locks them, so an attacker can't redirect them later.
**Simple:** Write all the emergency numbers in the book on day one, then seal the page under glass.

### base address (image base, load address)
**Meaning:** The memory address at which a program or library is placed. The linker may record a preferred base, but with address space randomization the actual one differs between runs, and other addresses are offsets from it.
**Usage:** "Subtract the load address from the crash address before you look it up in the symbols."
**Related:** position-independent code, relocation, address space layout randomization, rebasing
**Plain:** The starting point in memory where a program is put. Everything inside it is measured from there.
**Simple:** A tent can be pitched anywhere on the field, and the sleeping bag is always two steps from its door.

### rebasing (DLL rebasing)
**Meaning:** Loading a module at a different address than its preferred base and adjusting its absolute addresses using relocation information. It costs some load time and can reduce page sharing.
**Usage:** "Both DLLs want the same base, so one of them gets rebased at load."
**Related:** base address, relocation, DLL, address space layout randomization
**Plain:** When a code file can't go where it planned to, the system moves it and corrects the addresses inside.
**Simple:** Your reserved seat is taken, so the whole group moves two rows back and updates who sits where.

### static initialization order fiasco
**Meaning:** A C++ problem where a global object in one source file uses a global from another that may not be constructed yet, because the order across files is not defined. A function-local static is a common fix.
**Usage:** "It only crashes in the release link order, classic static initialization order fiasco."
**Related:** global constructor, translation unit, link order, lazy initialization
**Plain:** Two shared items are set up before the program starts, in no guaranteed order, and one may need the other too early.
**Simple:** Hanging pictures on a wall that another crew may not have built yet.

### musl
**Meaning:** A small, standards-focused C library for Linux, popular for fully static binaries and compact container images. Its behavior differs from glibc in some areas, such as DNS resolution details and allocator performance.
**Usage:** "Build against musl and the binary runs on any distro without glibc version errors."
**Related:** glibc, static linking, C standard library, cross-compilation
**Plain:** A lightweight version of the basic toolbox that C programs use, which makes it easy to ship a single self-contained file.
**Simple:** A compact travel kit you can seal inside the suitcase, so you don't depend on what the hotel provides.

### C runtime versions (UCRT, /MD, /MT)
**Meaning:** On Windows, C and C++ programs link the Microsoft runtime either dynamically with /MD or statically with /MT. The Universal C Runtime (UCRT) is the C library part shipped with modern Windows. Mixing settings causes link errors or heap crashes.
**Usage:** "One library is /MT and the rest are /MD, which is why the linker complains about duplicate symbols."
**Related:** Visual C++ Redistributable, static linking, DLL, ABI stability
**Plain:** A program can carry its basic support code inside itself or use a shared copy on the computer. All its parts should agree on which.
**Simple:** Roommates either share one kitchen or each bring a camping stove, and mixing the two leads to trouble over whose pan is whose.

### Visual C++ Redistributable
**Meaning:** Microsoft's installer for the runtime DLLs that programs built with Visual C++ and linked dynamically need. Missing or outdated packages cause startup errors about absent DLLs.
**Usage:** "The tester gets a missing vcruntime DLL, add the redistributable to our installer."
**Related:** C runtime versions, DLL, installer, side-by-side assemblies
**Plain:** A package of shared helper files that many Windows programs need before they can start.
**Simple:** A toy that needs batteries sold separately won't switch on until someone adds them.

### universal binary (fat binary, lipo)
**Meaning:** A single macOS or iOS file holding machine code for more than one architecture, so the system picks the matching slice. The lipo tool combines, inspects and extracts slices.
**Usage:** "The library is arm64 only, check with lipo before we ship a universal app."
**Related:** Mach-O, cross-compilation, target architecture, Apple silicon
**Plain:** One app file that contains versions for different kinds of processors and uses the right one.
**Simple:** A leaflet printed in two languages: each reader turns to their own half.

### dyld shared cache
**Meaning:** A large prelinked file on Apple systems that combines many system libraries, mapped into processes to speed up launches and save memory. On recent systems the individual library files may not exist on disk.
**Usage:** "You won't find that dylib on disk, it only lives in the dyld shared cache."
**Related:** dyld, dynamic library, prelinking, startup time
**Plain:** Apple bundles its common code libraries into one ready-made block that every program can use.
**Simple:** A pre-packed emergency kit that everyone grabs whole, instead of collecting each item from different drawers.

### tbd file (text-based stub)
**Meaning:** A small text file in Apple SDKs that lists a dynamic library's exported symbols, architectures and install name. The linker uses it in place of the real binary.
**Usage:** "The symbol is missing from the tbd file, so this SDK is older than the API you're calling."
**Related:** dynamic library, linker, SDK, dyld shared cache
**Plain:** A text list of what a library offers, enough for building a program without having the library itself.
**Simple:** You can plan a dinner from a restaurant's printed menu without the food being in your house.

### partial linking (ld -r)
**Meaning:** Combining several object files into one relocatable object file, resolving references between them while leaving other symbols and relocations for the final link. The linker option is -r.
**Usage:** "We partial link the module into one object, then hide the internal symbols."
**Related:** object file, relocation, linker, symbol visibility
**Plain:** Several compiled pieces are glued into one bigger piece that still has to be joined with the rest later.
**Simple:** Assemble the drawer first, then fit it into the cabinet another day.

### LTO plugin and bitcode objects
**Meaning:** With link-time optimization, object files can contain compiler IR, such as LLVM bitcode, instead of only machine code. A linker plugin or built-in support hands them to the compiler backend, which optimizes across files and emits the final code.
**Usage:** "The system ar can't index those bitcode objects, use llvm-ar so the LTO symbols are visible."
**Related:** link-time optimization, LLVM bitcode, linker, ar and ranlib
**Plain:** The compiled pieces are kept half-translated so that the compiler can finish them all together at the end and find more improvements.
**Simple:** Furniture parts arrive uncut, so the carpenter can plan all the cuts together and waste less wood.

### link time (link duration)
**Meaning:** The time the linker spends combining objects and libraries into the final binary. It repeats on most changes, so in small incremental rebuilds of large projects it can dominate, which faster linkers or less debug data address.
**Usage:** "Compiling one file takes two seconds, but link time is nearly a minute."
**Related:** incremental build, linker, mold, debug symbols
**Plain:** The wait while all the compiled pieces are put together into the finished program.
**Simple:** Changing one page is quick, but the whole book still has to be bound again.

### symbol collision (symbol clash)
**Meaning:** Two linked objects or libraries define a global symbol with the same name. Static linking may fail with a duplicate definition error, while dynamic linking may silently bind callers to the wrong one.
**Usage:** "Both libraries ship their own copy of the parser, and we're getting a symbol collision at load."
**Related:** namespace, symbol visibility, symbol interposition, one definition rule
**Plain:** Two pieces of code use the same public name, so the system can't tell them apart or picks the wrong one.
**Simple:** Two people called Kim share one pigeonhole, and each keeps getting the other's mail.

### side-by-side assemblies (DLL manifest)
**Meaning:** A Windows mechanism that lets several versions of a DLL coexist. A manifest in or beside an application names the required assembly identity and version, and the loader picks the matching one.
**Usage:** "The app fails with a side-by-side configuration error, the manifest asks for a version that isn't installed."
**Related:** DLL, manifest, Visual C++ Redistributable, DLL hell
**Plain:** Windows can keep several versions of a shared file, and each program states which one it wants.
**Simple:** A library keeps every edition of a textbook, and each course list names the edition to borrow.
