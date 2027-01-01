# File Formats

How executables and libraries are laid out on disk and in memory: PE, ELF, Mach-O, sections, relocations and loaders.

### PE format (Portable Executable)
**Meaning:** The Windows executable/object format used for `.exe`, `.dll`, `.sys` and object files.
**Usage:** "The PE header says x64, GUI subsystem, and a 16 MB image size."
**Related:** PE header, section, loader, ELF
**Plain:** The file layout Windows uses for programs and code libraries, such as .exe and .dll files, telling Windows how to load them.
**Simple:** Every Windows app ships in the same kind of box, with a label inside saying how to unpack it.

### ELF format (Executable and Linkable Format)
**Meaning:** The standard binary format for Linux and other Unix-like systems.
**Usage:** "The ELF program headers show a single `PT_LOAD` covering code and data."
**Related:** section header, program header, Mach-O, loader
**Plain:** The standard file layout for programs and libraries on Linux and similar systems, describing how to load them into memory.
**Simple:** Linux apps all come packed the same way, like flat-pack furniture with a standard instruction sheet.

### Mach-O format
**Meaning:** The native executable format for macOS and iOS, with load commands and segments.
**Usage:** "Mach-O `fat` binaries carry both x86_64 and arm64 slices."
**Related:** fat binary, segment, load command, ELF
**Plain:** The file layout for programs on Mac and iPhone, made of loader instructions (load commands) and regions to place in memory (segments).
**Simple:** Every iPhone app arrives like a moving box with a checklist saying which room each item goes in.

### fat binary (universal binary)
**Meaning:** A file containing multiple architecture implementations, with a header selecting one.
**Usage:** "Extract the arm64 slice from the fat binary for the phone."
**Related:** Mach-O, architecture slice, offset
**Plain:** A single file holding several versions of a program, each for a different kind of processor, with a header that picks the right one.
**Simple:** A DVD case holds a disc for old players and one for new; your player takes the one it can play.

### DOS header
**Meaning:** The legacy MZ header at the start of a PE file that points to the PE header.
**Usage:** "The DOS header's `e_lfanew` at 0x3C gives the PE header offset."
**Related:** PE header, MZ, stub, e_lfanew
**Plain:** The old-style header at the very start of a Windows program file. It mainly points to where the real Windows header begins.
**Simple:** A book's first page just says: "The real story starts on page 64."

### MZ header
**Meaning:** The `MZ` (0x5A4D) magic marking a DOS/PE executable file start.
**Usage:** "No MZ magic, no PE: check if the sample is a raw shellcode blob."
**Related:** DOS header, magic number, PE format
**Plain:** The two letters MZ at the very start of a file, marking it as an old DOS or Windows program.
**Simple:** Every Windows app file opens with the letters MZ, like a stamp on an envelope saying what's inside.

### PE header (COFF header)
**Meaning:** The structure after the DOS stub signature describing machine, sections count and characteristics.
**Usage:** "The PE header's `NumberOfSections` is nine, three of which are empty."
**Related:** optional header, section table, characteristics
**Plain:** The block after the old-style opening of a Windows program file, stating which processor it targets, how many sections it has, and its main traits.
**Simple:** A shipping label lists the destination country and how many boxes are in the delivery.

### optional header
**Meaning:** The PE header extension holding entry point, image base, subsystem and data directories.
**Usage:** "The optional header's `AddressOfEntryPoint` is unusually inside the data section."
**Related:** PE header, data directory, entry point
**Plain:** The part of a Windows program's header that says where the code starts, its preferred memory spot, what kind of program it is, and where key tables are.
**Simple:** A recipe card says which step to start with, which shelf to use, and where the ingredient lists are.

### data directory
**Meaning:** The array in the optional header pointing at imports, exports, resources, TLS and other tables.
**Usage:** "Data directory zero is the export table; directory one is imports."
**Related:** optional header, import table, export table
**Plain:** A list inside a Windows program's header pointing to important tables, such as the outside functions it needs, the ones it offers, and its embedded files.
**Simple:** A book's contents page pointing to the glossary, the index and the picture credits.

### section table
**Meaning:** The list of sections with names, virtual/raw sizes and permissions.
**Usage:** "The section table lists `.text`, `.rdata`, `.data` and one suspicious RWX section."
**Related:** section, section header, characteristics
**Plain:** The list of a program file's sections, giving each one's name, its size on disk and in memory, and whether it can be read, written or run.
**Simple:** A building directory lists each floor's name, its size, and who may enter.

### section header
**Meaning:** One entry in the section table: name, sizes, addresses, alignments and flags.
**Usage:** "The section header's raw size is zero but virtual size is huge: unpacked at runtime."
**Related:** section table, RVA, raw size, virtual size
**Plain:** One entry in the section table, describing a single section's name, sizes, locations, spacing rules and permission flags.
**Simple:** One line on the building directory: Floor 3, kitchen, large, staff only.

### .text section
**Meaning:** By convention the section holding executable code.
**Usage:** "The `.text` section is writable in memory, which is the first unpacking clue."
**Related:** section, code, characteristics, RX
**Plain:** The part of a program file that, by convention, holds the instructions the computer actually runs.
**Simple:** In a recipe book, the pages with the cooking steps, not the photos or shopping lists.

### .rdata section
**Meaning:** By convention the read-only data section: imports, constants, strings.
**Usage:** "Strings and the IAT both live in `.rdata` on this build."
**Related:** section, read-only data, IAT
**Plain:** The part of a program file that, by convention, holds data meant only to be read, such as fixed text, constant values and the list of borrowed functions.
**Simple:** The laminated rules card in a board game box: you read it, but never write on it.

### .data section
**Meaning:** By convention the writable, initialised data section.
**Usage:** "Globals with initial values sit in `.data`; zero-filled ones go to `.bss`."
**Related:** section, BSS, global
**Plain:** The part of a program file that, by convention, holds values that start with a set value and may be changed while the program runs.
**Simple:** A whiteboard scoreboard starts at zero to zero, then gets rewritten each time a goal is scored.

### .bss section
**Meaning:** Uninitialised data occupying memory but no file bytes (zero-fill at load).
**Usage:** "The `.bss` holds a 2 MB scratch buffer that costs nothing on disk."
**Related:** section, .data, virtual size, loader
**Plain:** Space for values that start at zero. It takes up memory while running but no room in the file, because the loader fills it with zeros.
**Simple:** A recipe says "bring an empty bowl". The book doesn't contain the bowl; you grab one when cooking.

### section characteristics
**Meaning:** Flags describing a section's permissions and content type (code/data, readable, writable, executable).
**Usage:** "Section characteristics show RWX (`CODE|EXECUTE|READ|WRITE`) on a data section."
**Related:** section header, protection, entropy
**Plain:** Flags on each section saying what it holds (code or data) and whether it can be read, written or run.
**Simple:** Labels on folders: "read only", "you may edit", "steps to follow".

### RVA (relative virtual address)
**Meaning:** An address offset from the image base, independent of where the module loaded.
**Usage:** "Convert the file offset to an RVA before searching the dump."
**Related:** VA, image base, offset, relocation
**Plain:** A location given as a distance from where the program starts in memory, so it stays correct no matter where the program gets placed.
**Simple:** "Third door from the entrance" works in any building, unlike a fixed street address.

### virtual address (VA)
**Meaning:** The absolute in-memory address of a location once the image base is added.
**Usage:** "The VA is the RVA plus the load base chosen by ASLR."
**Related:** RVA, image base, ASLR
**Plain:** The full memory address of a spot, found by adding its distance from the program's start to where the program actually loaded.
**Simple:** The shop is three doors past the corner; the corner is number 100, so the shop is number 103.

### image base
**Meaning:** The preferred load address of a PE image; ASLR may relocate it.
**Usage:** "The image base is 0x140000000, but ASLR loaded it two pages higher."
**Related:** ASLR, relocation, RVA
**Plain:** The memory address where a Windows program would prefer to be loaded. A security feature (ASLR, which shuffles where code is placed) may move it elsewhere.
**Simple:** You reserve table 5 at a restaurant, but the host may seat you somewhere else.

### raw size vs. virtual size
**Meaning:** Bytes stored in the file vs. bytes the section occupies in memory.
**Usage:** "Raw size 0x200, virtual size 0x4000: most of this section materializes at run time."
**Related:** section header, BSS, unpacking
**Plain:** Raw size is how many bytes a section takes in the file; virtual size is how much memory it takes once loaded. The two can differ.
**Simple:** A vacuum-packed sleeping bag is tiny in its pouch but fluffs up to full size when opened.

### file alignment
**Meaning:** The granularity at which section raw data is stored on disk (typically 0x200).
**Usage:** "File alignment pads each section's raw data to a 512-byte boundary."
**Related:** section alignment, raw size, slack
**Plain:** The fixed block size that each section's data is padded to when stored on disk, so every section starts on a block boundary.
**Simple:** Every chapter in a book starts on a new page, leaving blank space after short chapters.

### section alignment
**Meaning:** The granularity at which sections are placed in memory (typically a page).
**Usage:** "Section alignment of 0x1000 means each section starts on a page boundary."
**Related:** file alignment, page, RVA
**Plain:** The fixed block size that sections are placed on once loaded into memory, usually one page (the unit memory is managed in), so each starts on a boundary.
**Simple:** In a parking lot, every car takes a whole marked space, even a tiny one.

### overlay
**Meaning:** Extra data appended after the last section in a file, ignored by the loader.
**Usage:** "The overlay is 3 MB of encrypted payload the loader never touches."
**Related:** appended data, section, trailing data, misdirection
**Plain:** Extra data stuck onto the end of a program file, after its last section. The system's loader ignores it when starting the program.
**Simple:** Extra pages stapled to the back of a manual that the contents page never mentions.

### trailing data (appended data)
**Meaning:** Bytes after the declared sections/sectors: often a second payload, config or archive.
**Usage:** "Trailing data unzipped to a full second executable."
**Related:** overlay, appended payload, archive
**Plain:** Bytes sitting after the parts a file officially declares. They often hold a second program, settings or a compressed bundle.
**Simple:** After the last song on a CD, a hidden track starts playing following a long silence.

### resources (.rsrc)
**Meaning:** The PE section holding icons, dialogs, manifests, version info and arbitrary embedded data.
**Usage:** "The payload hides in the `.rsrc` section's custom resource type."
**Related:** resource enumeration, section, manifest
**Plain:** The part of a Windows program file that stores icons, dialog boxes, version info and any other files the developer chose to include.
**Simple:** A toy box holds the toy, a sticker sheet, instructions and a mystery extra item tucked inside.

### embedded payload (embedded PE)
**Meaning:** A complete executable stored inside another file's resource/section/overlay.
**Usage:** "The embedded PE in the resource is the actual dropper."
**Related:** resource, overlay, dropper
**Plain:** A complete program stored inside another file, for example among its resources or tacked onto its end.
**Simple:** A gift box opens to reveal a second, fully wrapped gift inside.

### relocations (.reloc)
**Meaning:** Fixups applied by the loader when image base differs from preferred (ASLR).
**Usage:** "Without relocations the DLL cannot move; this one has a full `.reloc` section."
**Related:** ASLR, base relocation, loader
**Plain:** A list of spots the loader must adjust when a program gets loaded at a different memory address than it preferred.
**Simple:** After moving house, you update every card and account that still lists your old address.

### base relocation
**Meaning:** A single fixup record adjusting an absolute address by the load delta.
**Usage:** "Each base relocation patches one 64-bit pointer after ASLR moves the image."
**Related:** relocation, ASLR, DIR64
**Plain:** One record saying a single stored address must be shifted by how far the program moved from its preferred memory spot.
**Simple:** One sticker on one envelope: cross out the old house number and add five.

### TLS callbacks (thread-local storage callbacks)
**Meaning:** Functions in `.tls` that the loader calls before the entry point, per thread.
**Usage:** "A TLS callback runs the anti-debug check before `main` ever starts."
**Related:** entry point, callback table, early execution
**Plain:** Functions stored in a Windows program that the system runs automatically for each thread before the program's normal starting point.
**Simple:** Before the main show, a warm-up act always performs first, and many people forget it happened.

### callback table
**Meaning:** A data table of function pointers the runtime/loader invokes (TLS, exception, init arrays).
**Usage:** "The callback table has three entries; the first one unpacks."
**Related:** TLS callbacks, constructor, init array
**Plain:** A list of functions, stored as data, that the system or loader runs automatically at set moments, such as startup or when an error happens.
**Simple:** A wedding schedule card lists speeches, then cake, then dancing, and the host follows it in order.

### import directory
**Meaning:** The PE data directory entry describing the import descriptors.
**Usage:** "Follow the import directory to the descriptor list."
**Related:** data directory, imports, IAT
**Plain:** An entry in a Windows program's header that points to the list describing which outside libraries and functions the program needs.
**Simple:** A recipe's shopping list section says which store supplies each ingredient.

### export directory
**Meaning:** The PE data directory entry describing exported names/addresses/ordinals.
**Usage:** "The export directory lists 214 names, but only 40 are real functions."
**Related:** data directory, exports, ordinal
**Plain:** An entry in a Windows program's header pointing to the functions the file offers to others, listed by name, location and number.
**Simple:** A restaurant menu lists each dish by name and number, so customers know what they can order.

### debug directory
**Meaning:** The PE directory pointing at debug info (PDB path, CodeView record).
**Usage:** "The debug directory names the PDB and the exact build path."
**Related:** PDB, CodeView, symbol path
**Plain:** An entry in a Windows program's header pointing to debugging info, such as the path of its matching symbol file (names for its functions).
**Simple:** A product label says the full instructions are kept on shelf 12 at the factory.

### CodeView
**Meaning:** The debug record format inside a PE's debug directory identifying the PDB.
**Usage:** "CodeView gives the PDB GUID that must match the symbol server's copy."
**Related:** debug directory, PDB, GUID
**Plain:** A record format inside a Windows program's debug info that names its matching symbol file (PDB) and identifies the exact copy.
**Simple:** A camera's serial number sticker must match the one on its warranty card.

### certificate table (security directory)
**Meaning:** The PE directory holding the Authenticode signature appended to the file.
**Usage:** "The certificate table is empty: this binary was never signed."
**Related:** signed binary, Authenticode, signature
**Plain:** The part of a Windows program file that holds its digital signature, added at the end, showing who published it.
**Simple:** A painting has the artist's signed certificate taped to the back of its frame.

### Authenticode
**Meaning:** Microsoft's code-signing scheme that hashes the PE (excluding its own fields) and signs it.
**Usage:** "Authenticode verification failed because the overlay grew after signing."
**Related:** code signing, certificate table, hash
**Plain:** Microsoft's way of signing programs: a fingerprint is computed over the file, leaving out the signature parts themselves, and the publisher signs that fingerprint.
**Simple:** A notary stamps a contract; add one more page later, and the stamp no longer matches.

### signed binary
**Meaning:** An executable carrying a valid code signature from a trusted publisher.
**Usage:** "A signed binary still needs reversing; the signature only proves origin."
**Related:** Authenticode, certificate, trust
**Plain:** A program file carrying a valid digital signature from a trusted publisher, which shows where it came from.
**Simple:** A sealed bakery box with the shop's stamp tells you who baked it, not whether it tastes good.

### loader (PE loader)
**Meaning:** The OS component that maps sections, applies relocations, resolves imports and calls the entry.
**Usage:** "The loader honoured the request to load high and relocated everything."
**Related:** mapping, relocation, imports, entry point
**Plain:** The part of the operating system that places a program's sections in memory, adjusts addresses, connects needed libraries, and then starts it.
**Simple:** A stagehand sets up the props, fixes the seat numbers, brings in guest actors, then raises the curtain.

### section mapping (image mapping)
**Meaning:** The loader's act of reserving the image address space and committing each section.
**Usage:** "Section mapping made `.bss` zero-filled pages without file backing."
**Related:** loader, virtual memory, page
**Plain:** The loader sets aside memory space for the whole program, then fills in each section in its place.
**Simple:** A theater blocks off a whole row first, then seats each group in its marked seats.

### program header (ELF program header / segment header)
**Meaning:** ELF's load-time description: each segment's file/memory extent and permissions.
**Usage:** "One program header covers the whole file with `RWE`: too broad to trust."
**Related:** ELF, segment, PT_LOAD
**Plain:** In a Linux program file, the load-time description of each segment: where it sits in the file, how much memory it takes, and its permissions.
**Simple:** A moving checklist says which box goes to which room, how big it is, and who may open it.

### PT_LOAD segment
**Meaning:** An ELF segment the loader must map into memory.
**Usage:** "The first PT_LOAD maps headers plus `.text` read-only/execute."
**Related:** program header, loader, mapping
**Plain:** A segment in a Linux program file that the loader must actually place into memory when the program starts.
**Simple:** Boxes marked "unpack now" go into the house on moving day; the rest stay in the garage.

### section header (ELF)
**Meaning:** ELF's link-time section description; may be absent from stripped executables.
**Usage:** "No section headers in the shipped ELF: analyse by program headers instead."
**Related:** program header, stripped binary, ELF
**Plain:** The section description a Linux program file uses while the program is being built. Finished programs may leave it out entirely.
**Simple:** Builders' labels on each wall panel, often peeled off once the house is done.

### segment
**Meaning:** A contiguous memory region with one protection, from ELF program headers or Mach-O load commands.
**Usage:** "The `__TEXT` segment holds headers and code and is mapped read-only."
**Related:** section, program header, load command
**Plain:** One unbroken stretch of memory with a single set of permissions, described in a Linux or Mac program file.
**Simple:** A fenced garden bed where one rule applies everywhere inside: look, don't pick.

### load command (Mach-O)
**Meaning:** A Mach-O header record instructing the loader to map a segment, link a library, etc.
**Usage:** "An `LC_LOAD_DYLIB` load command pulls in the framework."
**Related:** Mach-O, segment, dylib
**Plain:** A record in a Mac or iPhone program file's header telling the loader to do something, such as place a segment in memory or link a library.
**Simple:** A moving-day note says "put this box in the kitchen" or "borrow the neighbor's ladder".

### dyld (dynamic linker)
**Meaning:** macOS/iOS's dynamic linker that loads Mach-O images and resolves symbols.
**Usage:** "dyld resolved the weak import to null because the symbol is missing."
**Related:** loader, lazy binding, Mach-O
**Plain:** The Mac and iPhone component that loads program files and connects each name a program uses to the matching code in a library.
**Simple:** As an app opens, a helper finds every borrowed tool it asks for and hands each one over.

### dynamic linker (ld.so)
**Meaning:** The Unix ELF runtime loader resolving shared libraries and symbols (ld.so/ld-linux).
**Usage:** "The dynamic linker bound `memcpy` lazily through the PLT."
**Related:** PLT, GOT, lazy binding, ELF
**Plain:** The Linux component that, when a program starts, loads the shared libraries it needs and connects each name it uses to the right code.
**Simple:** As a play begins, a stage manager fetches the guest actors each scene calls for.

### shared object (.so)
**Meaning:** A dynamically loaded ELF library.
**Usage:** "The `.so` exports the same symbol names as the executable imports."
**Related:** ELF, library, dynamic linker
**Plain:** A Linux code library that programs load while they run, instead of having it built into them.
**Simple:** Several apps share one spell-checker, loading it when needed instead of each keeping a copy.

### DLL (dynamic-link library)
**Meaning:** A Windows shared library in PE format, loaded into processes.
**Usage:** "The DLL's exports are forwarded to the API-set DLL."
**Related:** PE, IAT, export
**Plain:** A Windows code library, stored in the same format as programs, that is loaded into running programs so they can share its code.
**Simple:** Every app on the computer borrows one shared printing tool instead of each building its own.

### API set (api-ms-win-*)
**Meaning:** Windows' modular API-set DLLs that forward to real implementation DLLs.
**Usage:** "This import resolves through an api-set forwarder at load time."
**Related:** forwarding, DLL, loader
**Plain:** Windows library files named like api-ms-win-..., which hold no real code themselves but pass each request on to the library that does.
**Simple:** A help-desk number forwards every call to whichever department actually handles it.

### archive (static library .a/.lib)
**Meaning:** A bundle of object files linked into a program at build time.
**Usage:** "The static library carried the crypto code straight into the binary."
**Related:** static linking, library identification, object file
**Plain:** A bundle of compiled code pieces that gets copied into a program when it is built, rather than loaded later.
**Simple:** You glue bricks from a Lego box into your model for good, instead of borrowing them each time.

### object file (.o/.obj)
**Meaning:** The compiler's intermediate output with sections and unresolved relocations, not yet linked.
**Usage:** "The object file still lists undefined symbols for the linker to fill."
**Related:** linking, relocation, symbol table
**Plain:** What a compiler produces from source code: compiled code in sections, with some addresses left blank until linking joins files into a finished program.
**Simple:** A puzzle piece whose tabs still need to connect to its neighbors before the picture is complete.

### archive member
**Meaning:** One object inside a static library archive.
**Usage:** "One archive member holds the whole ASN.1 parser."
**Related:** static library, object file
**Plain:** One single compiled code file inside a static library bundle.
**Simple:** One brick taken from a box of Lego.

### COFF header
**Meaning:** The Common Object File Format header used in PE and object files.
**Usage:** "The COFF header's timestamp is a useful (forgeable) build clue."
**Related:** PE header, object file, timestamp
**Plain:** The header format shared by Windows programs and compiled code files. It records basic facts about the file, such as what machine it targets and how many sections it has.
**Simple:** The cover sheet on a binder says what's inside and how many tabs it has.

### COFF symbol table
**Meaning:** The symbol table in object files (largely superseded by PDBs in PE images).
**Usage:** "Rebuild the names from the COFF symbol table before linking."
**Related:** symbol table, object file
**Plain:** The list of names for functions and data inside compiled code files. In Windows programs, separate symbol files (PDBs) have mostly replaced it.
**Simple:** A name list taped inside a toolbox lid says which tool sits in which slot.

### magic number
**Meaning:** The identifying bytes at a file's start (`MZ`, `7F 45 4C 46` for ELF, `FE ED FA CE` for Mach-O).
**Usage:** "The magic number says Mach-O fat, so slice it before disassembling."
**Related:** file identification, header, format detection
**Plain:** The first few bytes of a file that identify its type, such as the letters MZ at the start of a Windows program.
**Simple:** A jar has "JAM" pressed into its lid, so you know what's inside before opening it.

### file type detection (magic / file command)
**Meaning:** Identifying a file's format by magic bytes and structure, often via the `file` utility.
**Usage:** "File type detection called it a UPX-packed PE before we opened a debugger."
**Related:** magic number, heuristic, triage
**Plain:** Figuring out a file's format by checking its opening bytes and structure, not its name, often with a tool called file.
**Simple:** A file named photo.jpg actually starts with the telltale bytes of a song file, so the tool says it is audio.

### header tampering
**Meaning:** Editing format headers (entry point, sizes, counts) to hide, redirect or repair a binary.
**Usage:** "Header tampering pointed the entry point at the overlay."
**Related:** PE header, patching, reconstruction
**Plain:** Editing the information at the start of a program file, such as where code begins or section sizes, to hide, redirect or repair it.
**Simple:** Someone edits a book's contents page so "Chapter 1" points to page 200 instead.

### header reconstruction (header fixing)
**Meaning:** Rebuilding section/optional headers on a dump so tools accept it as a normal image.
**Usage:** "Header reconstruction after the dump let the decompiler run."
**Related:** dumping, section table, repair
**Plain:** Rebuilding the headers of a program copied out of memory so analysis tools accept it as a normal program file.
**Simple:** A torn book gets a fresh cover and contents page so the library can shelve it again.

### truncated file
**Meaning:** A file whose declared sizes exceed its actual length (corrupt or deliberately cut).
**Usage:** "The truncated file's last section reads past EOF; extend it with zeros."
**Related:** header, parsing, robustness
**Plain:** A file shorter than its own header says it should be, because it was damaged or deliberately cut off.
**Simple:** A book's contents page lists 20 chapters, but the pages stop after chapter 12.

### malformed header
**Meaning:** A header with inconsistent counts/sizes/offsets, used to crash parsers or hide data.
**Usage:** "A malformed header claims 4,000 sections; clamp the count before parsing."
**Related:** parser, robustness, fuzzing
**Plain:** A header whose counts, sizes or positions don't add up, sometimes on purpose to crash tools that read it or to hide data.
**Simple:** A form says three pages follow, but five are attached, and the clerk's sorting machine jams.

### size of image
**Meaning:** The total in-memory size of a PE image after section alignment.
**Usage:** "Size of image includes the alignment gaps between sections."
**Related:** optional header, section alignment, loader
**Plain:** The total memory a Windows program takes once loaded, after each section is padded to its memory block size.
**Simple:** Three shirts fit in one suitcase, but unpacked one per drawer they fill three whole drawers.

### subsystem
**Meaning:** The PE field naming the runtime environment (GUI, console, native/driver, EFI).
**Usage:** "The subsystem is NATIVE, so this is a driver, not a desktop app."
**Related:** optional header, GUI, console
**Plain:** A setting inside a Windows program file says what kind of environment it needs to run in, such as a window app, a text console, a hardware driver, or startup firmware.
**Simple:** A label on a game cartridge says which console it plays on, so you know before plugging it in.

### characteristic flags (executable characteristics)
**Meaning:** PE header bits: executable, large-address-aware, DLL, relocatable, NX/DEP compatible.
**Usage:** "Characteristics show `LARGE_ADDRESS_AWARE` and `DYNAMIC_BASE`: ASLR is on."
**Related:** PE header, ASLR, DEP, NX
**Plain:** A program file's header holds on/off switches (flags) describing it: whether it can run, whether it is a shared library, whether it can be moved in memory, and which safety features it supports.
**Simple:** A shipping box has stickers: "fragile", "this side up", "keep dry". Workers read the stickers before handling it.

### DEP (data execution prevention) / NX (no-execute)
**Meaning:** Marking data pages non-executable so injected code cannot simply run there.
**Usage:** "DEP forces the exploit into ROP because the stack will not execute."
**Related:** NX, page protection, mitigation, RWX
**Plain:** Parts of memory meant for data are marked as not runnable. If an attacker sneaks code into that data, the processor refuses to run it there.
**Simple:** A school rule says notes on the bulletin board are only read, never obeyed. A fake order pinned there does nothing.

### ASLR (address space layout randomization)
**Meaning:** Randomising load bases and heap/stack placement so fixed addresses fail.
**Usage:** "ASLR moved the DLL; use module-relative offsets everywhere."
**Related:** relocation, image base, mitigation
**Plain:** Each time a program starts, the system places its pieces at random spots in memory. An attack that relies on a fixed, known location then misses.
**Simple:** Every night your parents hide the cookie jar in a different cupboard, so last night's sneaky plan stops working.

### CFG (control-flow guard): binary sense
**Meaning:** A compiler mitigation validating indirect-call targets against a bitmap at run time.
**Usage:** "Control-flow guard rejected our forged vtable call."
**Related:** mitigation, vtable, indirect call
**Plain:** The compiler (the tool that turns code into a program) adds checks so that, when the program jumps to a function chosen at run time, the target is looked up in an approved list first.
**Simple:** A bus driver only stops at stops printed on the official route map, even if a passenger shouts a different address.

### DLL characteristics
**Meaning:** The optional-header field carrying DYNAMIC_BASE, NX_COMPAT, GUARD_CF and similar flags.
**Usage:** "DLL characteristics lack NX_COMPAT, so the stack executes."
**Related:** optional header, ASLR, DEP
**Plain:** A field in a Windows program file's header holds switches saying which safety features the file supports, such as being placed at a random memory spot or blocking code in data areas.
**Simple:** A car's window sticker lists its safety features: airbags, seatbelt alarm, backup camera. Each box is either ticked or not.

### timestamp (PE timestamp)
**Meaning:** The linker-stamped build time in a PE/COFF header; easily forged.
**Usage:** "The PE timestamp disagrees with the PDB build id: one was edited."
**Related:** COFF header, build identification, reproducibility
**Plain:** A Windows program file stores the date and time it was built, written in by the build tools. Anyone can change it, so it cannot be fully trusted.
**Simple:** A handwritten date on a homemade jam jar tells when it was made, but anyone with a pen could rewrite it.

### checksum (PE header checksum)
**Meaning:** The optional-header checksum field (required for drivers, optional for user binaries).
**Usage:** "Drivers must carry a correct checksum or the loader refuses them."
**Related:** optional header, driver loading, integrity
**Plain:** A Windows program file has a slot for a number computed from its contents. Hardware drivers must have it correct, while ordinary programs may leave it unchecked.
**Simple:** A long-distance train checks every ticket's code, but the local bus lets riders hop on without scanning.

### bound imports
**Meaning:** A legacy PE feature pre-resolving import addresses in the file for faster loads.
**Usage:** "Bound-import data is stale after the update; ignore it."
**Related:** import directory, loader, optimisation
**Plain:** An old Windows feature stores ready-made memory addresses for borrowed functions directly in the program file, so loading is quicker. If the borrowed library changes, those stored addresses become outdated.
**Simple:** You write a friend's address on your hand to save looking it up. If they move, the note now points to the wrong house.

### delay-load directory
**Meaning:** The PE directory describing delay-loaded DLLs resolved on first use.
**Usage:** "The delay-load directory hides the network DLL until features need it."
**Related:** delay-loading, import directory
**Plain:** A table in a Windows program file lists shared libraries that are only loaded the first time the program actually uses something from them, rather than at startup.
**Simple:** A game only downloads the snow level when you first walk into the mountains, not when you press Start.

### load configuration directory
**Meaning:** The PE directory with exception handling, CFG, GS cookie and other loader-relevant options.
**Usage:** "The load configuration names the security cookie address."
**Related:** data directory, SEH, security cookie
**Plain:** A table in a Windows program file gives the loader extra settings, such as how errors are handled and where its built-in safety checks and a protective guard value are stored.
**Simple:** A packing slip inside a box tells the unpacker how to handle breakages and where the alarm sensor is hidden.

### exception directory (.pdata)
**Meaning:** The PE directory of runtime-function entries (begin/end/unwind) for x64 exception unwinding.
**Usage:** "The exception directory maps every function for the unwinder."
**Related:** unwind info, RUNTIME_FUNCTION, SEH
**Plain:** A table in 64-bit Windows program files lists each function's start, end and cleanup notes, so the system can unwind the steps correctly when an error happens.
**Simple:** A hiking trail map marks where each path begins and ends, so rescuers can retrace steps back to the start.

### RUNTIME_FUNCTION
**Meaning:** One x64 exception-directory record: function begin, end and unwind-info address.
**Usage:** "A RUNTIME_FUNCTION entry tells the analyst exactly where the function ends."
**Related:** exception directory, unwind info, function boundary
**Plain:** One record in the 64-bit Windows error-handling table, giving where a single function starts, where it ends, and where its cleanup instructions are kept.
**Simple:** One line in a table of contents: "Chapter 4, pages 30 to 41, notes on page 200."

### .debug section (DWARF)
**Meaning:** ELF debug sections holding DWARF type/line information.
**Usage:** "The `.debug` sections survived in the dev build, so variables have names."
**Related:** DWARF, debug symbols, ELF
**Plain:** Linux program files can include extra sections holding debug notes in the DWARF format, which describe data types and which source line each piece of code came from.
**Simple:** A recipe book keeps margin notes naming each ingredient and the page of the original recipe, so a cook can follow along.

### DWARF
**Meaning:** The standard debug-information format describing types, variables and lines for a binary.
**Usage:** "DWARF let the debugger show the struct fields by name."
**Related:** debug symbols, .debug, line program
**Plain:** A standard format for debug notes that describes a program's data types, variable names and source lines, so tools can show readable names instead of raw numbers.
**Simple:** A labeled map shows "Library" and "Park" instead of bare coordinates, so you know what each spot is.

### symtab (ELF symbol table section)
**Meaning:** ELF's full symbol table section, stripped from release binaries but kept in objects.
**Usage:** "The symtab named every static function the dynsym hid."
**Related:** dynsym, symbol table, stripped binary
**Plain:** A Linux program file section listing every named function and variable. Finished release programs usually have it removed, while unfinished build pieces keep it.
**Simple:** A movie's full cast list appears in the director's copy, but the theater version only shows the main stars.

### dynsym (dynamic symbol table)
**Meaning:** ELF's runtime symbol table of imported/exported symbols needed by the linker/loader.
**Usage:** "Dynsym lists the imports even after the binary is stripped."
**Related:** symtab, DT_SYMTAB, dynamic linker
**Plain:** A smaller list in a Linux program file naming only the functions it borrows from or shares with other libraries. The loader needs it to connect pieces when the program runs.
**Simple:** Even after you remove all name tags at a party, the guest list at the door still shows who arrived from outside.

### DT_NEEDED
**Meaning:** An ELF dynamic entry naming a required shared library.
**Usage:** "DT_NEEDED pointed at a library that does not exist on the target."
**Related:** dynamic section, dependency, ELF
**Plain:** An entry in a Linux program file naming a shared library it requires. The loader looks for that library before the program can run.
**Simple:** A board game box says "batteries required". Without them in the drawer, the game can't start.

### dynamic section (.dynamic)
**Meaning:** The ELF section of loader directives: needed libs, symbol/hash tables, relocations.
**Usage:** "The dynamic section's `DT_STRTAB` anchors every symbol name."
**Related:** dynsym, relocation, DT_NEEDED
**Plain:** A section in a Linux program file holding instructions for the loader: which libraries are needed, where name tables live, and which addresses must be fixed up.
**Simple:** An assembly sheet tells you which extra parts to buy, where the parts list is, and which screws to tighten last.

### GOT (global offset table)
**Meaning:** ELF's table of resolved addresses for external symbols, updated by lazy binding.
**Usage:** "The GOT entry was zero until the first call bound it."
**Related:** PLT, lazy binding, relocation
**Plain:** A table in a Linux program that holds the real memory addresses of functions from other libraries. Each slot is filled in when the program first calls that function.
**Simple:** A phone contact saved as just a name gets its number filled in the first time you actually call them.

### relocation types (ELF: R_X86_64_64, PC32...)
**Meaning:** ELF relocation kinds describing how a value is patched at link/load time.
**Usage:** "An `R_X86_64_PC32` relocation computed the call offset for us."
**Related:** relocation, linker, PLT
**Plain:** Each spot in a Linux program that needs an address filled in later has a kind telling the linker or loader how to compute the value, such as a full address or a distance from here.
**Simple:** Directions say either "go to 12 Oak Street" or "walk three houses past this one". Each needs a different way to figure out.

### weak symbol
**Meaning:** A symbol that may be overridden by a stronger definition elsewhere, or resolve to null.
**Usage:** "The weak import resolved to zero, and the null check took over."
**Related:** symbol binding, loader, fallback
**Plain:** A name for a function or variable that can be replaced if a stronger version is found elsewhere. If no version exists at all, it may become empty (null).
**Simple:** A substitute teacher is listed for class, but if the regular teacher shows up, the substitute steps aside.

### version script / symbol versioning
**Meaning:** ELF symbol versions (e.g. `GLIBC_2.2.5`) pinning which library revision a symbol binds to.
**Usage:** "Symbol versioning tied the import to an older glibc ABI."
**Related:** dynsym, DT_VERNEED, ABI
**Plain:** Linux libraries can label their functions with version tags, so a program stays tied to the exact library version of each function it was built against.
**Simple:** A game save says 'made with version 1.2'. The game loads the 1.2 rules, even though newer rules exist.

### ABI (application binary interface)
**Meaning:** The contract for calling, layout and registers between independently-built components.
**Usage:** "v1 and v2 structs share an ABI break at the second field."
**Related:** calling convention, struct layout, versioning
**Plain:** The low-level agreement between separately built pieces of software on how functions are called and how data is laid out in memory, so they can work together without rebuilding.
**Simple:** Lego bricks from different boxes snap together because every brick uses the same bump size and spacing.

### packed resources / resource encryption
**Meaning:** Resources stored compressed/encrypted, decompressed by the program itself.
**Usage:** "Resource encryption hid the config until the app's own loader ran."
**Related:** .rsrc, embedded payload, decryption
**Plain:** A program keeps pictures, settings or text stored squeezed or scrambled, and only unpacks them itself while running, so they cannot be read just by looking at the file.
**Simple:** A board game's secret cards come sealed. You only see them when the rules tell you to open the envelope mid-game.

### manifest (PE application manifest)
**Meaning:** XML inside resources declaring requested execution level, DPI awareness and dependencies.
**Usage:** "The manifest requests `requireAdministrator`, so UAC always prompts."
**Related:** .rsrc, UAC, loader
**Plain:** A short text document stored inside a Windows program that declares what it needs, such as administrator rights, how it handles screen scaling, and which shared parts it depends on.
**Simple:** A guest's note to the hotel says: "I need a ground-floor room, a quiet floor, and an extra pillow."

### version resource (VS_VERSIONINFO)
**Meaning:** The resource describing product/company/file version of a binary.
**Usage:** "The version resource claims a year newer than the PE timestamp."
**Related:** resource, identification, metadata
**Plain:** A block of information stored inside a Windows program giving its product name, company and version numbers, shown in the file's properties.
**Simple:** The label on the back of a cereal box shows the brand, the factory and the batch number.

### code-view / debug type (IMAGE_DEBUG_TYPE_CODEVIEW)
**Meaning:** The debug directory entry type carrying the PDB path and signature.
**Usage:** "The CodeView record's GUID is how the symbol server matches the PDB."
**Related:** debug directory, PDB
**Plain:** A record inside a Windows program file that names the separate debug file (PDB) made for it and carries a unique code, so tools can match the right debug file.
**Simple:** A coat-check ticket carries a number, and only the coat with the matching tag is handed back.

### relocatable image (DLL can relocate)
**Meaning:** An image whose header advertises it can load at any base (via .reloc).
**Usage:** "A relocatable image survives ASLR because every pointer gets fixed."
**Related:** relocation, ASLR, DYNAMIC_BASE
**Plain:** A program file whose header says it can be loaded at any memory location, because it includes a list of addresses to fix up when moved.
**Simple:** A sticker sheet with a peel-off backing can go on any notebook, and the edges still line up.

### no relocations (fixed base)
**Meaning:** An image with no `.reloc` that must load at its preferred base.
**Usage:** "No relocations means the fixed base is mandatory: no ASLR for this DLL."
**Related:** relocation, image base, loader failure
**Plain:** A program file without a list of addresses to fix, so it must be loaded at the exact memory location it was built for, and cannot be moved around.
**Simple:** A painting nailed to one specific spot on the wall: move it and the nail holes no longer line up.

### headerless / raw binary (flat binary)
**Meaning:** Code/data with no format headers, loaded at a known address by a custom loader.
**Usage:** "The firmware chunk is a flat binary; assume it loads at flash base."
**Related:** firmware, load address, shellcode
**Plain:** Code and data stored with no header describing them. A special loader must already know where in memory to place it and where to start.
**Simple:** A loose pile of puzzle pieces without a box picture. You have to already know what it builds.

### shellcode blob
**Meaning:** Position-independent machine code bytes without a container format, often in a buffer/section.
**Usage:** "The shellcode blob starts with a PIC prologue that finds its own base."
**Related:** PIC, raw binary, injection
**Plain:** A chunk of raw machine instructions with no file format around it, written to work wherever it lands in memory, often found tucked inside another file or memory area.
**Simple:** A folded note hidden inside a library book, with no envelope, written so it makes sense on any page.

### position-independent code (PIC)
**Meaning:** Code that runs correctly at any load address (no absolute relocations needed).
**Usage:** "PIC shellcode computes its base from the call/pop trick."
**Related:** shellcode, relocation, RIP-relative
**Plain:** Code written so it works correctly no matter where in memory it is loaded, because it never relies on fixed addresses that would need fixing up.
**Simple:** Directions saying "two doors past where you're standing" work in any hallway, unlike "go to room 214".

### RIP-relative addressing
**Meaning:** x64 addressing where operands are reached relative to the instruction pointer.
**Usage:** "RIP-relative access is why the same code relocates cleanly under ASLR."
**Related:** PIC, addressing mode, relocation
**Plain:** On 64-bit processors, code can reach data by stating its distance from the current instruction instead of a fixed address, so the code still works when moved.
**Simple:** "The snacks are three shelves above the cereal" works in any store layout, as long as both move together.

### vector table
**Meaning:** The array of exception/reset handler addresses at a firmware image's base. On Cortex-M the first entry is the initial stack pointer.
**Usage:** "The vector table's second entry is the reset handler: our entry point."
**Related:** firmware, entry point, Cortex-M
**Plain:** A list of addresses at the very start of a firmware image saying where to jump on reset and on each kind of error. On some small ARM chips, the first entry is the starting stack position instead.
**Simple:** An apartment building's front directory: "Fire? Go to room 3. Power cut? Room 7." Everyone checks it first.

### 010 Editor binary templates (BT templates)
**Meaning:** Scripts for the 010 Editor hex editor, written in a C-like language, that parse a binary file into named, typed fields and structures, so a file's layout can be read and edited as a tree instead of raw bytes.
**Usage:** "Load the PNG template in 010 Editor and you'll see the bad chunk length straight away."
**Related:** hex editor, file format, Kaitai Struct, magic number
**Plain:** Small recipes for a hex editor program that label the raw bytes of a file, so you see named parts instead of a wall of numbers.
**Simple:** Like laying a stencil over a jumbled form so each box is labelled: name, date, address.

### dyld shared cache
**Meaning:** A single large prelinked file on Apple platforms that bundles most system frameworks and libraries for faster loading. Because individual library files are not shipped separately, analysts extract them from the cache to reverse system code.
**Usage:** "UIKit isn't on disk as its own file; pull it out of the dyld shared cache first."
**Related:** Mach-O, dynamic linker, prelinking, kernelcache
**Plain:** On iPhones and Macs, most built-in system code is packed into one big file to load faster. To study one part, you first have to pull it out.
**Simple:** Like a box set of books glued together; to read one, you first cut it out of the bundle.

### Kaitai Struct
**Meaning:** A declarative YAML-based language for describing binary file and protocol formats, from which parsers are generated for many programming languages and which a web IDE can use to visualise parsed data.
**Usage:** "Write the format once in Kaitai Struct and we get a Python parser and a visual dump for free."
**Related:** file format, parser generator, 010 Editor binary templates, protocol reverse engineering
**Plain:** A way to write down how a file's bytes are laid out, once, and automatically get reading tools for many programming languages.
**Simple:** Like writing one floor plan and having builders in every country use it to build the same house.

### Mach-O code signature (LC_CODE_SIGNATURE)
**Meaning:** The Mach-O load command pointing to a signature blob that holds the code directory of per-page hashes, requirements, entitlements and the CMS signature. The kernel checks these hashes as pages load, so patched binaries must be re-signed.
**Usage:** "After patching the binary you have to re-sign it, or the page hashes in LC_CODE_SIGNATURE won't match."
**Related:** load command (Mach-O), code signing, entitlements, Mach-O
**Plain:** A section of an Apple program file holding fingerprints of every piece of the code plus its permissions, so the system can tell if anything was changed.
**Simple:** Like a wax seal on each page of a letter; break one and the reader knows it was tampered with.

### pefile
**Meaning:** A widely used Python library for parsing and editing Windows PE files, exposing headers, sections, imports, exports, resources and other data directories for scripting and triage.
**Usage:** "I wrote a quick pefile script to list every sample's imphash and section entropy."
**Related:** PE (Portable Executable), import table, imphash, LIEF
**Plain:** A free Python tool for reading the inside of Windows program files, such as which other code they use and how they are laid out.
**Simple:** Like a librarian's scanner that reads a book's contents page, index and publisher details in one go.

### auxiliary vector (auxv)
**Meaning:** A list of key-value pairs the Linux kernel places on a new process's stack after the environment, telling the dynamic loader things like the program entry (AT_ENTRY), interpreter base (AT_BASE), page size and the vDSO address.
**Usage:** "Read AT_BASE from the auxiliary vector to find where ld.so was mapped under ASLR."
**Related:** ELF (Executable and Linkable Format), dynamic linker, ASLR (address space layout randomization), vDSO
**Plain:** A short list of facts the Linux system hands to every program as it starts, such as where its code begins and where helper code was placed.
**Simple:** Like a welcome note on a hotel bed listing your room's Wi-Fi password, breakfast time and fire exits.

### kernelcache
**Meaning:** A prelinked image on iOS and macOS containing the XNU kernel together with its kernel extensions, often compressed and wrapped in an IMG4 container. Reversing iOS kernel code starts by extracting and splitting it.
**Usage:** "Decompress the kernelcache from the IPSW, then split out the kexts you care about."
**Related:** XNU, kernel extension (kext), dyld shared cache, firmware extraction
**Plain:** A single file on Apple devices that holds the core of the operating system plus its add-on drivers, packed together.
**Simple:** Like a car engine shipped with all its parts already bolted on, in one crate.

### LIEF (Library to Instrument Executable Formats)
**Meaning:** An open-source library with C++, Python and Rust APIs that parses, modifies and rebuilds PE, ELF and Mach-O binaries, for example to add sections, change imports or edit headers.
**Usage:** "Use LIEF to add a new import to the ELF instead of hand-editing the dynamic section."
**Related:** pefile, ELF (Executable and Linkable Format), Mach-O, binary patching
**Plain:** A free toolkit for reading and changing program files for Windows, Linux and Apple systems, then saving a working new copy.
**Simple:** Like a tailor who can take in, extend or re-stitch any garment and hand it back still wearable.

### TLS directory (PE TLS directory)
**Meaning:** A data directory in a Windows PE file describing thread-local storage: the template data, index slot and an array of callback addresses that the loader calls before the entry point, which malware uses to run code early.
**Usage:** "There's a callback in the TLS directory; that's where the anti-debug check runs before main."
**Related:** TLS callbacks (thread-local storage callbacks), PE (Portable Executable), thread-local storage (TLS), break on entry (initial breakpoint, entry breakpoint)
**Plain:** A section of a Windows program file that sets up per-thread storage and can list code to run even before the program's normal start.
**Simple:** Like an opening act listed on the ticket that plays before the main band takes the stage.

### Rich header
**Meaning:** An undocumented block between the DOS stub and the PE header, written by Microsoft's linker, that lists the build tools and how many objects each produced. It is lightly XOR-encoded and helps to link related binaries, but can be forged or removed.
**Usage:** "Both samples have the same Rich header, so they probably came from the same build setup."
**Related:** DOS header, PE header, compiler fingerprinting, imphash
**Plain:** A hidden note in Windows programs that records which tools built them.
**Simple:** The maker's marks under a table that show which workshop's tools were used.

### binary file
**Meaning:** A file made of raw bytes that aren't meant to be read as text, such as a program, image or save game. Reversers open it in a hex editor and work out its layout from magic numbers, strings and repeating patterns.
**Usage:** "It's a binary file with no docs, start with the first few bytes."
**Related:** file structure (binary layout), hexadecimal, executable file (EXE)
**Plain:** A file written for computers, not people. Opened as text, it looks like random symbols.
**Simple:** A music box cylinder: the bumps mean something to the machine, not to a reader.

### executable file (EXE)
**Meaning:** A file the operating system can load and run, such as a Windows PE file with the .exe extension or an ELF program on Linux. Its headers say where code, data and imports are, which is where analysis starts.
**Usage:** "Check the executable's headers to see whether it's 32 or 64 bit before loading it."
**Related:** binary file, import table, ELF header (e_type, e_machine)
**Plain:** A file that is a program: opening it makes the computer do something.
**Simple:** A document is something you read, while an EXE is a machine that starts when you press it.

### file structure (binary layout)
**Meaning:** The order and sizes of headers, tables and data blocks inside a file, including the offsets that point between them. Recovering it for an unknown format lets you extract, edit or generate such files.
**Usage:** "Once we know the binary layout, extracting the textures is easy."
**Related:** offset, chunk-based format (RIFF, PNG chunks), parser (writing a parser)
**Plain:** The plan of how a file is arranged inside: what comes first, how big each part is and where to find things.
**Simple:** The floor plan of a building tells you which room is where.

### offset
**Meaning:** A distance in bytes from the start of a file, section or structure to a piece of data. Reversers note field positions this way, since offsets stay the same while absolute addresses change between runs.
**Usage:** "The item count is at offset 0x0C in the header."
**Related:** file offset versus memory address, file structure (binary layout), pointer chain
**Plain:** How far into something you have to count to find a particular piece.
**Simple:** "The third seat from the aisle" works in any row you sit down in.

### file offset versus memory address
**Meaning:** A file offset is a position in the file on disk, while a memory address is where that data sits once loaded. Loaders place sections with different alignment and base addresses, so you convert between them using the section headers.
**Usage:** "That's a memory address, convert it to a file offset before patching in the hex editor."
**Related:** offset, relative versus absolute address, PIE (position-independent executable)
**Plain:** The same piece of data is found at one spot in the stored file and at another once the program is running.
**Simple:** A book is on shelf 3 in storage, but on table 12 when laid out for reading.

### symbols
**Meaning:** Names stored in or alongside a binary that belong to addresses of functions and variables. Release builds often strip most of them, leaving exports and dynamic symbols, so a reverser's work is partly to recreate the names.
**Usage:** "The binary still has symbols, that saves us days."
**Related:** debug information, nm, c++filt and undname
**Plain:** The readable names attached to parts of a program. Without them you only see numbers.
**Simple:** A street map with street names, compared with one showing only blank lines.

### debug information
**Meaning:** Extra data that links machine code to source files, line numbers, variables and types, stored as DWARF in ELF files or in PDB files on Windows. When it was left in or can be obtained, decompilation becomes far more readable.
**Usage:** "They shipped one library with debug information, so we get the structure layouts for free."
**Related:** symbols, PDB path, GUID and age
**Plain:** Extra notes that connect a finished program back to the code its authors wrote.
**Simple:** An assembled shelf that still has every part labeled with its number from the manual.

### PDB path
**Meaning:** The path to the debug symbol file that many Windows builds record inside the program. It may reveal project names, folder layouts or user names from the build machine, which helps group related samples.
**Usage:** "Check the PDB path, it names the project and hints at how it was built."
**Related:** debug information, GUID and age, string encoding in binaries (ASCII, UTF-8, UTF-16)
**Plain:** A leftover note inside a Windows program saying where its helper file was when it was built.
**Simple:** A price sticker from the original shop still stuck under a gift.

### GUID and age
**Meaning:** A unique identifier plus a counter stored both in a Windows program and in its PDB file. Debuggers and symbol servers compare them to load exactly the matching symbols, so a PDB from another build is rejected.
**Usage:** "The symbols won't load because the GUID and age don't match this build."
**Related:** symbol path (loading symbols, .sympath), PDB path, build ID (GNU build-id)
**Plain:** A matching tag on a program and its helper file, so a tool knows the two belong together.
**Simple:** The numbered stubs of a coat check ticket: only the matching pair gets you the coat.

### build ID (GNU build-id)
**Meaning:** A unique value the linker can place in an ELF file, typically a hash of its contents. It survives stripping, so debuggers use it to find the matching separate debug file and analysts use it to identify exact builds.
**Usage:** "Use the build ID to fetch the matching debug file for that system library."
**Related:** GUID and age, debug information, symbols
**Plain:** A fingerprint inside a Linux program that tells exactly which version of it you have.
**Simple:** A batch number on a food package points to exactly the right production record.

### .init_array and constructors
**Meaning:** An ELF section listing functions the loader or startup code calls before main, such as C++ global constructors. Analysts check it because setup, decryption or anti-debugging code can hide there.
**Usage:** "The strings are already decrypted in main, so look at the .init_array constructors."
**Related:** ELF header (e_type, e_machine), ELF interpreter (PT_INTERP), anti-debug
**Plain:** A list of tasks a Linux program carries out before its official starting point.
**Simple:** The preparations backstage before the curtain rises, which the audience never sees.

### .rodata
**Meaning:** The read-only data section of an ELF file, holding string literals, constant tables and jump tables. Browsing its strings and following the references to them is a common way to find interesting code.
**Usage:** "The error message is in .rodata, follow the cross-reference to the check."
**Related:** string encoding in binaries (ASCII, UTF-8, UTF-16), file structure (binary layout), symbols
**Plain:** The part of a Linux program that stores fixed texts and numbers that never change.
**Simple:** The printed signs in a building: they are read often and never rewritten.

### .eh_frame
**Meaning:** An ELF section with unwind information that tells how to restore the stack at each point of each function, used for exceptions and stack traces. It usually survives stripping, so disassemblers use it to find function boundaries.
**Usage:** "The binary is stripped, but .eh_frame still gives us where every function starts."
**Related:** frame pointer omission (FPO), symbols, return address
**Plain:** Bookkeeping inside a Linux program for retracing its steps after an error, which also shows where its parts begin.
**Simple:** A trail of markers for finding the way back, which also shows a hiker where each section starts.

### ELF header (e_type, e_machine)
**Meaning:** The block at the start of an ELF file giving the word size, byte order, file type in e_type, processor in e_machine and the entry point. It tells you how to load the file before anything else.
**Usage:** "Check e_machine in the ELF header, it's a MIPS binary from the router."
**Related:** executable file (EXE), instruction set architecture (ISA), ELF interpreter (PT_INTERP)
**Plain:** The label at the start of a Linux program file saying what it is and which kind of processor it needs.
**Simple:** The label on a parcel tells you what's inside and how to handle it before you open it.

### ELF interpreter (PT_INTERP)
**Meaning:** The path, stored in a PT_INTERP program header, of the dynamic loader that the kernel starts to prepare a program and its libraries. An unusual path hints at a different C library or a tampered file.
**Usage:** "The interpreter path points to musl, so run it with that loader."
**Related:** static versus dynamic linking, RPATH and RUNPATH, LD_DEBUG
**Plain:** A note in a Linux program naming the helper that must set everything up before it can start.
**Simple:** A ticket that says which guide will show you in before the tour begins.

### SONAME
**Meaning:** The name a shared library records for itself, usually including a major version. Programs linked against it store that name, so it identifies the library and its interface version even if the file was renamed.
**Usage:** "The file is called lib.bin, but its SONAME shows which library it really is."
**Related:** static versus dynamic linking, ldd, PLT (procedure linkage table)
**Plain:** The official name written inside a shared code file, whatever the file is called on disk.
**Simple:** A name stitched inside a jacket stays even if someone changes the tag on the hanger.

### RPATH and RUNPATH
**Meaning:** Entries in an ELF file listing extra folders where the dynamic loader searches for libraries. RPATH is the older form, searched before LD_LIBRARY_PATH and ignored if a RUNPATH exists. RUNPATH is searched after LD_LIBRARY_PATH and only for direct dependencies.
**Usage:** "It picks up their bundled library because of the RUNPATH in the binary."
**Related:** LD_DEBUG, SONAME, ELF interpreter (PT_INTERP)
**Plain:** A note inside a Linux program naming extra places to look for the code files it needs.
**Simple:** A note on the recipe: "the spices are in the top cupboard, check there".

### PIE (position-independent executable)
**Meaning:** An executable built so it can load at any base address, which address space randomization changes between runs. Reversers add the current base to the offsets from static analysis, or rebase the disassembler to match the debugger.
**Usage:** "It's PIE, so set the breakpoint as module base plus offset."
**Related:** relative versus absolute address, file offset versus memory address, RELRO
**Plain:** A program that can be placed anywhere in memory and usually lands somewhere new each time it starts.
**Simple:** A food truck parks in a different spot daily, but the menu board is always two steps left of the window.

### RELRO
**Meaning:** Relocation read-only, a hardening option that makes ELF link tables read-only after the loader has filled them. Full RELRO resolves everything at startup and protects the whole global offset table, which also prevents patching those entries at run time.
**Usage:** "With full RELRO the write to the GOT just crashes."
**Related:** PLT (procedure linkage table), PIE (position-independent executable), static versus dynamic linking
**Plain:** A safety setting that locks a Linux program's connection table once it has been filled in.
**Simple:** Filling in the phone list in pen and then sealing it behind glass.

### static versus dynamic linking
**Meaning:** Static linking copies library code into the program, and dynamic linking loads libraries as separate files. A static binary is larger and mixes library and own code, while a dynamic one shows imported names that guide analysis.
**Usage:** "It's statically linked, so run signature matching first to label the library functions."
**Related:** import table, LD_PRELOAD, COFF import library (.lib)
**Plain:** A program can carry all its helper code inside itself or borrow it from separate files.
**Simple:** Packing your own tools in your suitcase, or borrowing the ones at the place you visit.

### .NET assembly
**Meaning:** A DLL or EXE containing intermediate language code and rich metadata about types and methods. Because so much is kept, decompilers can rebuild readable C#, unless the assembly was obfuscated or compiled ahead of time to native code.
**Usage:** "It's a plain .NET assembly, just open it in a decompiler."
**Related:** CLR header (COR20 header), dotPeek, bytecode versus machine code
**Plain:** A file with a program made on Microsoft's .NET platform. It keeps many names, so it is fairly easy to read back.
**Simple:** A flat-pack box with the parts still labeled and the plan inside.

### CLR header (COR20 header)
**Meaning:** A structure inside a PE file, referenced by the COM descriptor data directory entry, that marks it as .NET and points to the metadata and entry point. Triage tools check it to choose .NET tooling.
**Usage:** "There's a CLR header, so don't load it as native code."
**Related:** .NET assembly, executable file (EXE), .NET single-file application
**Plain:** A marker inside a Windows program file showing that it was made with Microsoft's .NET platform.
**Simple:** A symbol on a plastic bottle tells the sorter which bin and process it needs.

### .NET single-file application
**Meaning:** A .NET app published as one executable: a native host with the managed DLLs and other files bundled inside. A decompiler pointed at the host may show little, so you extract the bundle first or use a tool that reads it.
**Usage:** "The EXE looks native, but it's a single-file application, extract the bundle."
**Related:** .NET assembly, self-extracting archive (SFX), CLR header (COR20 header)
**Plain:** A program delivered as one file that secretly holds many smaller files inside.
**Simple:** A nesting doll: the outer figure is all you see until you open it.

### Java class file (CAFEBABE)
**Meaning:** The compiled form of a Java or other JVM language class, starting with the bytes CA FE BA BE and holding a version, constant pool, fields, methods and bytecode. Decompilers recover source-like code from it.
**Usage:** "The blob starts with CAFEBABE, save it as a class file and decompile it."
**Related:** constant pool, Recaf and Bytecode Viewer, bytecode versus machine code
**Plain:** A file with one compiled piece of a Java program. It begins with a recognizable signature.
**Simple:** A stamp on the first page that says at once what kind of document this is.

### constant pool
**Meaning:** The numbered table in a Java class file holding strings, numbers and the names of classes, fields and methods that the bytecode refers to by index. Skimming it shows quickly what a class talks to.
**Usage:** "The constant pool already shows the server address, no need to decompile."
**Related:** Java class file (CAFEBABE), DEX file, string encoding in binaries (ASCII, UTF-8, UTF-16)
**Plain:** A list inside a compiled Java file of all the names and fixed values it uses.
**Simple:** The glossary at the back of a manual, where the text only refers to entry numbers.

### APK
**Meaning:** The Android app package, a ZIP archive with the binary manifest, DEX bytecode, resources, native libraries and signing data. Reversers unpack it to read permissions, decompile the code and inspect native parts.
**Usage:** "Pull the APK off the test phone and open it in the decompiler."
**Related:** DEX file, apktool, IPA
**Plain:** The file an Android app comes in, with all its parts zipped together.
**Simple:** A moving box holding the app's instructions, pictures and a signed packing slip.

### DEX file
**Meaning:** The file holding an Android app's bytecode in Dalvik Executable format, with shared tables of strings, types and methods. An APK may contain several, and tools turn them into smali or Java-like code.
**Usage:** "The class you want is in the second DEX file."
**Related:** APK, OAT, ODEX and VDEX, constant pool
**Plain:** The file inside an Android app that contains its program instructions.
**Simple:** The sheet music inside the album box: this is the part the phone actually plays.

### OAT, ODEX and VDEX
**Meaning:** Files the Android runtime creates on a device from an app's DEX code. ODEX and OAT files hold code compiled ahead of time, and VDEX keeps verification data and sometimes the DEX itself. Analysts meet them when pulling system apps.
**Usage:** "The system app has no DEX in its APK, check the VDEX next to it."
**Related:** DEX file, APK, bytecode versus machine code
**Plain:** Ready-prepared versions of app code that an Android phone makes to start apps faster.
**Simple:** Meal prep: ingredients chopped in advance so dinner is quicker later.

### IPA
**Meaning:** The iOS app package, a ZIP archive containing a Payload folder with the app bundle. App Store copies have an encrypted main binary, so analysis needs a decrypted copy obtained in a lawful way, such as your own build.
**Usage:** "Unzip the IPA and look at Info.plist and the linked frameworks first."
**Related:** APK, app bundle (Info.plist), property list (plist)
**Plain:** The file an iPhone or iPad app comes in, which is really a zipped folder.
**Simple:** A gift box that, once unwrapped, holds one folder with everything the app needs.

### app bundle (Info.plist)
**Meaning:** The folder structure of a macOS or iOS application, holding the executable, frameworks, resources and an Info.plist with its identifier, version, URL schemes and permission texts. Info.plist is a good first stop in analysis.
**Usage:** "Info.plist inside the app bundle lists the URL schemes it registers."
**Related:** IPA, property list (plist), System Integrity Protection (SIP, hardened runtime)
**Plain:** An Apple app is really a folder that looks like one item, with a description card inside.
**Simple:** A lunch box that looks like one thing but holds separate compartments and a label listing them.

### MSI
**Meaning:** A Windows Installer package, a database in a compound file with tables for files, registry entries, custom actions and conditions. Analysts extract it and check the custom actions, which can run arbitrary code during installation.
**Usage:** "Open the MSI tables and look at the custom actions before running it."
**Related:** OLE compound file (CFBF), self-extracting archive (SFX), file system activity
**Plain:** A Windows installation file that lists what to copy and what to do while installing.
**Simple:** A moving company's work order: which boxes go where, plus any extra jobs to do.

### self-extracting archive (SFX)
**Meaning:** An executable that carries compressed files and unpacks them when run, sometimes launching one afterwards. Analysts open it with an archive tool instead of running it, then check the script that says what gets started.
**Usage:** "It's just an SFX, extract it with an archive tool and read the setup script."
**Related:** packer, MSI, Resource Hacker
**Plain:** A program whose main job is to unzip the files stored inside it.
**Simple:** A suitcase that unpacks itself and then switches on one of the things inside.

### OLE compound file (CFBF)
**Meaning:** A Microsoft container format that works like a small file system with storages and streams, used by legacy Office documents and MSI packages. Analysts list the streams to find macros and embedded objects.
**Usage:** "List the streams in the compound file, one of them holds the macros."
**Related:** RTF and Office Open XML files, MSI, file structure (binary layout)
**Plain:** An older Microsoft file type that holds many smaller pieces inside one file, like folders within a file.
**Simple:** A ring binder: one object from outside, with labeled sections inside.

### RTF and Office Open XML files
**Meaning:** Document formats often examined in suspicious attachments. RTF is a text markup that can embed objects, and Office Open XML files such as .docx are ZIP archives of XML parts, where analysts check links to remote content and embedded files.
**Usage:** "Unzip the .docx and look at the relationship files for external links."
**Related:** OLE compound file (CFBF), PDF structure (PDF objects), LNK file
**Plain:** Common document file types. Investigators look inside them because they can carry hidden extras.
**Simple:** Checking a greeting card for anything slipped between the pages before you trust it.

### PDF structure (PDF objects)
**Meaning:** A PDF is built from numbered objects, some holding compressed streams, located through a cross-reference table. Analysts inspect the objects for scripts, automatic actions and embedded files without opening the document in a normal viewer.
**Usage:** "Check the PDF objects for JavaScript and open actions before anyone clicks it."
**Related:** compressed stream (zlib header), RTF and Office Open XML files, parser (writing a parser)
**Plain:** A PDF is made of many numbered building blocks, and some can do more than show text.
**Simple:** Examining each envelope in a mail bundle without following any instructions written inside.

### LNK file
**Meaning:** A Windows shortcut file storing the target path, command-line arguments, working folder, icon and often timestamps and details of the machine that made it. Analysts read them because a harmless icon can launch a command.
**Usage:** "Parse the LNK file, its arguments start a hidden PowerShell command."
**Related:** program arguments and working directory, RTF and Office Open XML files, self-extracting archive (SFX)
**Plain:** A shortcut on Windows. It can point to something quite different from what its picture suggests.
**Simple:** A door sign saying "Library" on a door that leads to the boiler room.

### SQLite database file
**Meaning:** A single-file database that many desktop and mobile apps use for local storage, recognizable by its header text. Standard tools open it unless it's encrypted, which often reveals how an app organizes its data.
**Usage:** "The app keeps its cache in a SQLite database file, open it and check the tables."
**Related:** binary file, property list (plist), registry hive
**Plain:** One file that holds organized tables of an app's data, which free tools can open.
**Simple:** A single workbook with several labeled sheets that you can leaf through.

### registry hive
**Meaning:** A file that stores one part of the Windows registry, such as the SYSTEM, SOFTWARE or per-user hive. Analysts load copies offline or compare them before and after running a sample to see what it changed.
**Usage:** "Export the user hive before and after the install and diff them."
**Related:** Autoruns, file system activity, clean snapshot (revert the VM)
**Plain:** A file that holds part of the big settings database of Windows.
**Simple:** One drawer of a large filing cabinet, which you can take out and examine on its own.

### property list (plist)
**Meaning:** Apple's format for settings and metadata, stored as XML or as a compact binary form. Reversers read them for app identifiers, permissions and saved preferences, converting binary ones with the plutil tool.
**Usage:** "That plist is binary, run plutil to convert it to XML first."
**Related:** app bundle (Info.plist), IPA, binary file
**Plain:** A file in which Apple devices keep settings and descriptions as pairs of names and values.
**Simple:** A form with labeled fields: "Name", "Version", "Allowed to use the camera".

### string encoding in binaries (ASCII, UTF-8, UTF-16)
**Meaning:** The way text is stored as bytes in a program. Windows programs often use UTF-16 with two bytes for common letters, so a search for plain ASCII misses them unless the tool looks for both.
**Usage:** "Run strings again for UTF-16, the messages aren't in the ASCII output."
**Related:** length-prefixed string (Pascal string), .rodata, little-endian in memory dumps
**Plain:** Computers can write the same words as numbers in different ways, and a search must use the right one.
**Simple:** Looking for a name in a list written in another alphabet finds nothing, although it's there.

### length-prefixed string (Pascal string)
**Meaning:** Text stored with its length in front instead of a zero byte at the end. In binaries and file formats, a small number followed by exactly that many characters is a sign of it, and the disassembler may need a custom type.
**Usage:** "Those aren't garbage bytes, it's a length-prefixed string with a two-byte count."
**Related:** string encoding in binaries (ASCII, UTF-8, UTF-16), file structure (binary layout), data type manager
**Plain:** A piece of text that starts with a number saying how many letters follow.
**Simple:** A note that begins "5:" tells you to read exactly five letters and stop.

### chunk-based format (RIFF, PNG chunks)
**Meaning:** A file layout made of blocks, each with a type tag and a size, as in RIFF audio files or PNG images. A reader can skip unknown blocks, which lets a reverser map a format piece by piece.
**Usage:** "It's a chunk-based format, so dump every tag and size first."
**Related:** file structure (binary layout), parser (writing a parser), unknown field (unk, reserved)
**Plain:** A file built from labeled boxes, each saying what it is and how big it is.
**Simple:** A moving truck of labeled boxes: you can skip the ones you don't care about.

### compressed stream (zlib header)
**Meaning:** Packed data inside a file, often recognizable by its first bytes, such as 78 9C for a common zlib setting. Finding and decompressing these streams exposes content that looked random.
**Usage:** "There's a 78 9C at offset 32, try inflating from there."
**Related:** binary visualization (entropy graph, byte plot), PDF structure (PDF objects), self-extracting archive (SFX)
**Plain:** Data squeezed to take less space. A few telltale numbers at its start give away how it was packed.
**Simple:** A vacuum bag with a printed label telling you how to open it.

### bit field in a header
**Meaning:** Several small values or flags packed into one integer in a file or protocol header. You separate them with shifts and masks, and the code that reads the header shows which bits mean what.
**Usage:** "The low four bits of that word are the version, it's a bit field."
**Related:** bit mask, unknown field (unk, reserved)
**Plain:** One number that secretly holds several small settings side by side.
**Simple:** A single row of switches on a panel, where different groups control different things.

### unknown field (unk, reserved)
**Meaning:** A part of a structure or file format whose purpose you haven't worked out yet, often named unk with its offset, or reserved if it seems unused. Keeping it as a placeholder preserves the layout until more evidence appears.
**Usage:** "Leave it as unk_10 for now, it's always zero in our samples."
**Related:** file structure (binary layout), bit field in a header, watching a structure change (struct view)
**Plain:** A piece of data whose meaning nobody has figured out yet, marked so it isn't forgotten.
**Simple:** A blank spot on a hand-drawn map labeled "not explored yet".

### checksum recalculation (fixing the checksum)
**Meaning:** Computing a file's checksum or hash again after editing it, so the program that reads it accepts the change. First you find which algorithm and which byte range are used, usually from the verification code.
**Usage:** "The game rejects our edited save until we fix the checksum."
**Related:** firmware signature check, file structure (binary layout), parser (writing a parser)
**Plain:** After changing a file, you update its built-in control number so it still looks consistent.
**Simple:** If you change one price on a receipt, you have to redo the total at the bottom.

### parser (writing a parser)
**Meaning:** A script or program that reads a file format field by field into usable data. Writing one and running it on many samples tests your understanding of the format, because wrong assumptions show up quickly.
**Usage:** "Write a parser and run it over all the files, see which ones break it."
**Related:** Python struct module, Construct, file structure (binary layout)
**Plain:** A small program that reads a file piece by piece and turns it into information you can use.
**Simple:** Following your own key to a secret code: if every message makes sense, the key is right.

### Python struct module
**Meaning:** A standard Python module that converts between bytes and values using short format strings that state sizes and byte order. Reversers use it in quick scripts to read headers and write patched fields.
**Usage:** "Just unpack the header with the struct module and print the offsets."
**Related:** parser (writing a parser), Construct, little-endian in memory dumps
**Plain:** A built-in Python tool that turns raw file data into ordinary numbers and back.
**Simple:** A stencil laid over a row of bytes that says "this is a number, and so is this".

### Construct
**Meaning:** A Python library in which you describe a binary format once as a structure and get both parsing and building from it. It handles nested, repeated and conditional fields that become messy with manual unpacking.
**Usage:** "Describe the format in Construct and we can both read and rewrite the files."
**Related:** Python struct module, parser (writing a parser), chunk-based format (RIFF, PNG chunks)
**Plain:** A Python add-on where you describe how a file is laid out and it reads or writes it for you.
**Simple:** One blueprint used both to take a model apart and to put it back together.

### binary visualization (entropy graph, byte plot)
**Meaning:** Drawing a file's bytes or their randomness as a picture, so text, code, padding and compressed or encrypted regions become visible at a glance. It guides where to look first in unknown files and firmware.
**Usage:** "The entropy graph is flat and high in the middle, that part is encrypted or compressed."
**Related:** firmware encryption, packer detection, compressed stream (zlib header)
**Plain:** Turning a file's raw data into a picture so different kinds of content stand out.
**Simple:** An X-ray of a suitcase shows the dense parts without unpacking anything.

### COFF import library (.lib)
**Meaning:** A Windows library file that tells the linker which functions a DLL exports, without containing their code. Reversers can generate one from a DLL's export list to call its functions from their own test program.
**Usage:** "There's no .lib for that DLL, so build one from its exports."
**Related:** import table, static versus dynamic linking, debugging a DLL
**Plain:** A small index file that lets a program being built know what another code file offers.
**Simple:** A takeout menu: it lists the dishes and where to order them, but contains no food.

### side-by-side assembly (WinSxS)
**Meaning:** The Windows mechanism and WinSxS folder that keep several versions of system libraries, chosen according to an application's manifest. Analysts check it to learn which copy of a DLL a program really loads.
**Usage:** "It loads the DLL from WinSxS because of the manifest, not the one next to the EXE."
**Related:** import table, debugging a DLL, file system activity
**Plain:** Windows keeps several editions of shared code files so each program gets the one it expects.
**Simple:** A bookshelf with several editions of one textbook, and each class uses its own.
