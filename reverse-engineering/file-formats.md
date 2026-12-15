# File Formats

How executables and libraries are laid out on disk and in memory: PE, ELF, Mach-O, sections, relocations and loaders.

### PE format (Portable Executable)
**Meaning:** The Windows executable/object format used for `.exe`, `.dll`, `.sys` and object files.
**Usage:** "The PE header says x64, GUI subsystem, and a 16 MB image size."
**Related:** PE header, section, loader, ELF

### ELF format (Executable and Linkable Format)
**Meaning:** The standard binary format for Linux and other Unix-like systems.
**Usage:** "The ELF program headers show a single `PT_LOAD` covering code and data."
**Related:** section header, program header, Mach-O, loader

### Mach-O format
**Meaning:** The native executable format for macOS and iOS, with load commands and segments.
**Usage:** "Mach-O `fat` binaries carry both x86_64 and arm64 slices."
**Related:** fat binary, segment, load command, ELF

### fat binary (universal binary)
**Meaning:** A file containing multiple architecture implementations, with a header selecting one.
**Usage:** "Extract the arm64 slice from the fat binary for the phone."
**Related:** Mach-O, architecture slice, offset

### DOS header
**Meaning:** The legacy MZ header at the start of a PE file that points to the PE header.
**Usage:** "The DOS header's `e_lfanew` at 0x3C gives the PE header offset."
**Related:** PE header, MZ, stub, e_lfanew

### MZ header
**Meaning:** The `MZ` (0x5A4D) magic marking a DOS/PE executable file start.
**Usage:** "No MZ magic, no PE: check if the sample is a raw shellcode blob."
**Related:** DOS header, magic number, PE format

### PE header (COFF header)
**Meaning:** The structure after the DOS stub signature describing machine, sections count and characteristics.
**Usage:** "The PE header's `NumberOfSections` is nine, three of which are empty."
**Related:** optional header, section table, characteristics

### optional header
**Meaning:** The PE header extension holding entry point, image base, subsystem and data directories.
**Usage:** "The optional header's `AddressOfEntryPoint` is unusually inside the data section."
**Related:** PE header, data directory, entry point

### data directory
**Meaning:** The array in the optional header pointing at imports, exports, resources, TLS and other tables.
**Usage:** "Data directory zero is the export table; directory one is imports."
**Related:** optional header, import table, export table

### section table
**Meaning:** The list of sections with names, virtual/raw sizes and permissions.
**Usage:** "The section table lists `.text`, `.rdata`, `.data` and one suspicious RWX section."
**Related:** section, section header, characteristics

### section header
**Meaning:** One entry in the section table: name, sizes, addresses, alignments and flags.
**Usage:** "The section header's raw size is zero but virtual size is huge: unpacked at runtime."
**Related:** section table, RVA, raw size, virtual size

### .text section
**Meaning:** By convention the section holding executable code.
**Usage:** "The `.text` section is writable in memory, which is the first unpacking clue."
**Related:** section, code, characteristics, RX

### .rdata section
**Meaning:** By convention the read-only data section: imports, constants, strings.
**Usage:** "Strings and the IAT both live in `.rdata` on this build."
**Related:** section, read-only data, IAT

### .data section
**Meaning:** By convention the writable, initialised data section.
**Usage:** "Globals with initial values sit in `.data`; zero-filled ones go to `.bss`."
**Related:** section, BSS, global

### .bss section
**Meaning:** Uninitialised data occupying memory but no file bytes (zero-fill at load).
**Usage:** "The `.bss` holds a 2 MB scratch buffer that costs nothing on disk."
**Related:** section, .data, virtual size, loader

### section characteristics
**Meaning:** Flags describing a section's permissions and content type (code/data, readable, writable, executable).
**Usage:** "Section characteristics show RWX (`CODE|EXECUTE|READ|WRITE`) on a data section."
**Related:** section header, protection, entropy

### RVA (relative virtual address)
**Meaning:** An address offset from the image base, independent of where the module loaded.
**Usage:** "Convert the file offset to an RVA before searching the dump."
**Related:** VA, image base, offset, relocation

### virtual address (VA)
**Meaning:** The absolute in-memory address of a location once the image base is added.
**Usage:** "The VA is the RVA plus the load base chosen by ASLR."
**Related:** RVA, image base, ASLR

### image base
**Meaning:** The preferred load address of a PE image; ASLR may relocate it.
**Usage:** "The image base is 0x140000000, but ASLR loaded it two pages higher."
**Related:** ASLR, relocation, RVA

### raw size vs. virtual size
**Meaning:** Bytes stored in the file vs. bytes the section occupies in memory.
**Usage:** "Raw size 0x200, virtual size 0x4000: most of this section materializes at run time."
**Related:** section header, BSS, unpacking

### file alignment
**Meaning:** The granularity at which section raw data is stored on disk (typically 0x200).
**Usage:** "File alignment pads each section's raw data to a 512-byte boundary."
**Related:** section alignment, raw size, slack

### section alignment
**Meaning:** The granularity at which sections are placed in memory (typically a page).
**Usage:** "Section alignment of 0x1000 means each section starts on a page boundary."
**Related:** file alignment, page, RVA

### overlay
**Meaning:** Extra data appended after the last section in a file, ignored by the loader.
**Usage:** "The overlay is 3 MB of encrypted payload the loader never touches."
**Related:** appended data, section, trailing data, misdirection

### trailing data (appended data)
**Meaning:** Bytes after the declared sections/sectors: often a second payload, config or archive.
**Usage:** "Trailing data unzipped to a full second executable."
**Related:** overlay, appended payload, archive

### resources (.rsrc)
**Meaning:** The PE section holding icons, dialogs, manifests, version info and arbitrary embedded data.
**Usage:** "The payload hides in the `.rsrc` section's custom resource type."
**Related:** resource enumeration, section, manifest

### embedded payload (embedded PE)
**Meaning:** A complete executable stored inside another file's resource/section/overlay.
**Usage:** "The embedded PE in the resource is the actual dropper."
**Related:** resource, overlay, dropper

### relocations (.reloc)
**Meaning:** Fixups applied by the loader when image base differs from preferred (ASLR).
**Usage:** "Without relocations the DLL cannot move; this one has a full `.reloc` section."
**Related:** ASLR, base relocation, loader

### base relocation
**Meaning:** A single fixup record adjusting an absolute address by the load delta.
**Usage:** "Each base relocation patches one 64-bit pointer after ASLR moves the image."
**Related:** relocation, ASLR, DIR64

### TLS callbacks (thread-local storage callbacks)
**Meaning:** Functions in `.tls` that the loader calls before the entry point, per thread.
**Usage:** "A TLS callback runs the anti-debug check before `main` ever starts."
**Related:** entry point, callback table, early execution

### callback table
**Meaning:** A data table of function pointers the runtime/loader invokes (TLS, exception, init arrays).
**Usage:** "The callback table has three entries; the first one unpacks."
**Related:** TLS callbacks, constructor, init array

### import directory
**Meaning:** The PE data directory entry describing the import descriptors.
**Usage:** "Follow the import directory to the descriptor list."
**Related:** data directory, imports, IAT

### export directory
**Meaning:** The PE data directory entry describing exported names/addresses/ordinals.
**Usage:** "The export directory lists 214 names, but only 40 are real functions."
**Related:** data directory, exports, ordinal

### debug directory
**Meaning:** The PE directory pointing at debug info (PDB path, CodeView record).
**Usage:** "The debug directory names the PDB and the exact build path."
**Related:** PDB, CodeView, symbol path

### CodeView
**Meaning:** The debug record format inside a PE's debug directory identifying the PDB.
**Usage:** "CodeView gives the PDB GUID that must match the symbol server's copy."
**Related:** debug directory, PDB, GUID

### certificate table (security directory)
**Meaning:** The PE directory holding the Authenticode signature appended to the file.
**Usage:** "The certificate table is empty: this binary was never signed."
**Related:** signed binary, Authenticode, signature

### Authenticode
**Meaning:** Microsoft's code-signing scheme that hashes the PE (excluding its own fields) and signs it.
**Usage:** "Authenticode verification failed because the overlay grew after signing."
**Related:** code signing, certificate table, hash

### signed binary
**Meaning:** An executable carrying a valid code signature from a trusted publisher.
**Usage:** "A signed binary still needs reversing; the signature only proves origin."
**Related:** Authenticode, certificate, trust

### loader (PE loader)
**Meaning:** The OS component that maps sections, applies relocations, resolves imports and calls the entry.
**Usage:** "The loader honoured the request to load high and relocated everything."
**Related:** mapping, relocation, imports, entry point

### section mapping (image mapping)
**Meaning:** The loader's act of reserving the image address space and committing each section.
**Usage:** "Section mapping made `.bss` zero-filled pages without file backing."
**Related:** loader, virtual memory, page

### program header (ELF program header / segment header)
**Meaning:** ELF's load-time description: each segment's file/memory extent and permissions.
**Usage:** "One program header covers the whole file with `RWE`: too broad to trust."
**Related:** ELF, segment, PT_LOAD

### PT_LOAD segment
**Meaning:** An ELF segment the loader must map into memory.
**Usage:** "The first PT_LOAD maps headers plus `.text` read-only/execute."
**Related:** program header, loader, mapping

### section header (ELF)
**Meaning:** ELF's link-time section description; may be absent from stripped executables.
**Usage:** "No section headers in the shipped ELF: analyse by program headers instead."
**Related:** program header, stripped binary, ELF

### segment
**Meaning:** A contiguous memory region with one protection, from ELF program headers or Mach-O load commands.
**Usage:** "The `__TEXT` segment holds headers and code and is mapped read-only."
**Related:** section, program header, load command

### load command (Mach-O)
**Meaning:** A Mach-O header record instructing the loader to map a segment, link a library, etc.
**Usage:** "An `LC_LOAD_DYLIB` load command pulls in the framework."
**Related:** Mach-O, segment, dylib

### dyld (dynamic linker)
**Meaning:** macOS/iOS's dynamic linker that loads Mach-O images and resolves symbols.
**Usage:** "dyld resolved the weak import to null because the symbol is missing."
**Related:** loader, lazy binding, Mach-O

### dynamic linker (ld.so)
**Meaning:** The Unix ELF runtime loader resolving shared libraries and symbols (ld.so/ld-linux).
**Usage:** "The dynamic linker bound `memcpy` lazily through the PLT."
**Related:** PLT, GOT, lazy binding, ELF

### shared object (.so)
**Meaning:** A dynamically loaded ELF library.
**Usage:** "The `.so` exports the same symbol names as the executable imports."
**Related:** ELF, library, dynamic linker

### DLL (dynamic-link library)
**Meaning:** A Windows shared library in PE format, loaded into processes.
**Usage:** "The DLL's exports are forwarded to the API-set DLL."
**Related:** PE, IAT, export

### API set (api-ms-win-*)
**Meaning:** Windows' modular API-set DLLs that forward to real implementation DLLs.
**Usage:** "This import resolves through an api-set forwarder at load time."
**Related:** forwarding, DLL, loader

### archive (static library .a/.lib)
**Meaning:** A bundle of object files linked into a program at build time.
**Usage:** "The static library carried the crypto code straight into the binary."
**Related:** static linking, library identification, object file

### object file (.o/.obj)
**Meaning:** The compiler's intermediate output with sections and unresolved relocations, not yet linked.
**Usage:** "The object file still lists undefined symbols for the linker to fill."
**Related:** linking, relocation, symbol table

### archive member
**Meaning:** One object inside a static library archive.
**Usage:** "One archive member holds the whole ASN.1 parser."
**Related:** static library, object file

### COFF header
**Meaning:** The Common Object File Format header used in PE and object files.
**Usage:** "The COFF header's timestamp is a useful (forgeable) build clue."
**Related:** PE header, object file, timestamp

### COFF symbol table
**Meaning:** The symbol table in object files (largely superseded by PDBs in PE images).
**Usage:** "Rebuild the names from the COFF symbol table before linking."
**Related:** symbol table, object file

### magic number
**Meaning:** The identifying bytes at a file's start (`MZ`, `7F 45 4C 46` for ELF, `FE ED FA CE` for Mach-O).
**Usage:** "The magic number says Mach-O fat, so slice it before disassembling."
**Related:** file identification, header, format detection

### file type detection (magic / file command)
**Meaning:** Identifying a file's format by magic bytes and structure, often via the `file` utility.
**Usage:** "File type detection called it a UPX-packed PE before we opened a debugger."
**Related:** magic number, heuristic, triage

### header tampering
**Meaning:** Editing format headers (entry point, sizes, counts) to hide, redirect or repair a binary.
**Usage:** "Header tampering pointed the entry point at the overlay."
**Related:** PE header, patching, reconstruction

### header reconstruction (header fixing)
**Meaning:** Rebuilding section/optional headers on a dump so tools accept it as a normal image.
**Usage:** "Header reconstruction after the dump let the decompiler run."
**Related:** dumping, section table, repair

### truncated file
**Meaning:** A file whose declared sizes exceed its actual length (corrupt or deliberately cut).
**Usage:** "The truncated file's last section reads past EOF; extend it with zeros."
**Related:** header, parsing, robustness

### malformed header
**Meaning:** A header with inconsistent counts/sizes/offsets, used to crash parsers or hide data.
**Usage:** "A malformed header claims 4,000 sections; clamp the count before parsing."
**Related:** parser, robustness, fuzzing

### size of image
**Meaning:** The total in-memory size of a PE image after section alignment.
**Usage:** "Size of image includes the alignment gaps between sections."
**Related:** optional header, section alignment, loader

### subsystem
**Meaning:** The PE field naming the runtime environment (GUI, console, native/driver, EFI).
**Usage:** "The subsystem is NATIVE, so this is a driver, not a desktop app."
**Related:** optional header, GUI, console

### characteristic flags (executable characteristics)
**Meaning:** PE header bits: executable, large-address-aware, DLL, relocatable, NX/DEP compatible.
**Usage:** "Characteristics show `LARGE_ADDRESS_AWARE` and `DYNAMIC_BASE`: ASLR is on."
**Related:** PE header, ASLR, DEP, NX

### DEP (data execution prevention) / NX (no-execute)
**Meaning:** Marking data pages non-executable so injected code cannot simply run there.
**Usage:** "DEP forces the exploit into ROP because the stack will not execute."
**Related:** NX, page protection, mitigation, RWX

### ASLR (address space layout randomization)
**Meaning:** Randomising load bases and heap/stack placement so fixed addresses fail.
**Usage:** "ASLR moved the DLL; use module-relative offsets everywhere."
**Related:** relocation, image base, mitigation

### CFG (control-flow guard): binary sense
**Meaning:** A compiler mitigation validating indirect-call targets against a bitmap at run time.
**Usage:** "Control-flow guard rejected our forged vtable call."
**Related:** mitigation, vtable, indirect call

### DLL characteristics
**Meaning:** The optional-header field carrying DYNAMIC_BASE, NX_COMPAT, GUARD_CF and similar flags.
**Usage:** "DLL characteristics lack NX_COMPAT, so the stack executes."
**Related:** optional header, ASLR, DEP

### timestamp (PE timestamp)
**Meaning:** The linker-stamped build time in a PE/COFF header; easily forged.
**Usage:** "The PE timestamp disagrees with the PDB build id: one was edited."
**Related:** COFF header, build identification, reproducibility

### checksum (PE header checksum)
**Meaning:** The optional-header checksum field (required for drivers, optional for user binaries).
**Usage:** "Drivers must carry a correct checksum or the loader refuses them."
**Related:** optional header, driver loading, integrity

### bound imports
**Meaning:** A legacy PE feature pre-resolving import addresses in the file for faster loads.
**Usage:** "Bound-import data is stale after the update; ignore it."
**Related:** import directory, loader, optimisation

### delay-load directory
**Meaning:** The PE directory describing delay-loaded DLLs resolved on first use.
**Usage:** "The delay-load directory hides the network DLL until features need it."
**Related:** delay-loading, import directory

### load configuration directory
**Meaning:** The PE directory with exception handling, CFG, GS cookie and other loader-relevant options.
**Usage:** "The load configuration names the security cookie address."
**Related:** data directory, SEH, security cookie

### exception directory (.pdata)
**Meaning:** The PE directory of runtime-function entries (begin/end/unwind) for x64 exception unwinding.
**Usage:** "The exception directory maps every function for the unwinder."
**Related:** unwind info, RUNTIME_FUNCTION, SEH

### RUNTIME_FUNCTION
**Meaning:** One x64 exception-directory record: function begin, end and unwind-info address.
**Usage:** "A RUNTIME_FUNCTION entry tells the analyst exactly where the function ends."
**Related:** exception directory, unwind info, function boundary

### .debug section (DWARF)
**Meaning:** ELF debug sections holding DWARF type/line information.
**Usage:** "The `.debug` sections survived in the dev build, so variables have names."
**Related:** DWARF, debug symbols, ELF

### DWARF
**Meaning:** The standard debug-information format describing types, variables and lines for a binary.
**Usage:** "DWARF let the debugger show the struct fields by name."
**Related:** debug symbols, .debug, line program

### symtab (ELF symbol table section)
**Meaning:** ELF's full symbol table section, stripped from release binaries but kept in objects.
**Usage:** "The symtab named every static function the dynsym hid."
**Related:** dynsym, symbol table, stripped binary

### dynsym (dynamic symbol table)
**Meaning:** ELF's runtime symbol table of imported/exported symbols needed by the linker/loader.
**Usage:** "Dynsym lists the imports even after the binary is stripped."
**Related:** symtab, DT_SYMTAB, dynamic linker

### DT_NEEDED
**Meaning:** An ELF dynamic entry naming a required shared library.
**Usage:** "DT_NEEDED pointed at a library that does not exist on the target."
**Related:** dynamic section, dependency, ELF

### dynamic section (.dynamic)
**Meaning:** The ELF section of loader directives: needed libs, symbol/hash tables, relocations.
**Usage:** "The dynamic section's `DT_STRTAB` anchors every symbol name."
**Related:** dynsym, relocation, DT_NEEDED

### GOT (global offset table)
**Meaning:** ELF's table of resolved addresses for external symbols, updated by lazy binding.
**Usage:** "The GOT entry was zero until the first call bound it."
**Related:** PLT, lazy binding, relocation

### relocation types (ELF: R_X86_64_64, PC32...)
**Meaning:** ELF relocation kinds describing how a value is patched at link/load time.
**Usage:** "An `R_X86_64_PC32` relocation computed the call offset for us."
**Related:** relocation, linker, PLT

### weak symbol
**Meaning:** A symbol that may be overridden by a stronger definition elsewhere, or resolve to null.
**Usage:** "The weak import resolved to zero, and the null check took over."
**Related:** symbol binding, loader, fallback

### version script / symbol versioning
**Meaning:** ELF symbol versions (e.g. `GLIBC_2.2.5`) pinning which library revision a symbol binds to.
**Usage:** "Symbol versioning tied the import to an older glibc ABI."
**Related:** dynsym, DT_VERNEED, ABI

### ABI (application binary interface)
**Meaning:** The contract for calling, layout and registers between independently-built components.
**Usage:** "v1 and v2 structs share an ABI break at the second field."
**Related:** calling convention, struct layout, versioning

### packed resources / resource encryption
**Meaning:** Resources stored compressed/encrypted, decompressed by the program itself.
**Usage:** "Resource encryption hid the config until the app's own loader ran."
**Related:** .rsrc, embedded payload, decryption

### manifest (PE application manifest)
**Meaning:** XML inside resources declaring requested execution level, DPI awareness and dependencies.
**Usage:** "The manifest requests `requireAdministrator`, so UAC always prompts."
**Related:** .rsrc, UAC, loader

### version resource (VS_VERSIONINFO)
**Meaning:** The resource describing product/company/file version of a binary.
**Usage:** "The version resource claims a year newer than the PE timestamp."
**Related:** resource, identification, metadata

### code-view / debug type (IMAGE_DEBUG_TYPE_CODEVIEW)
**Meaning:** The debug directory entry type carrying the PDB path and signature.
**Usage:** "The CodeView record's GUID is how the symbol server matches the PDB."
**Related:** debug directory, PDB

### relocatable image (DLL can relocate)
**Meaning:** An image whose header advertises it can load at any base (via .reloc).
**Usage:** "A relocatable image survives ASLR because every pointer gets fixed."
**Related:** relocation, ASLR, DYNAMIC_BASE

### no relocations (fixed base)
**Meaning:** An image with no `.reloc` that must load at its preferred base.
**Usage:** "No relocations means the fixed base is mandatory: no ASLR for this DLL."
**Related:** relocation, image base, loader failure

### headerless / raw binary (flat binary)
**Meaning:** Code/data with no format headers, loaded at a known address by a custom loader.
**Usage:** "The firmware chunk is a flat binary; assume it loads at flash base."
**Related:** firmware, load address, shellcode

### shellcode blob
**Meaning:** Position-independent machine code bytes without a container format, often in a buffer/section.
**Usage:** "The shellcode blob starts with a PIC prologue that finds its own base."
**Related:** PIC, raw binary, injection

### position-independent code (PIC)
**Meaning:** Code that runs correctly at any load address (no absolute relocations needed).
**Usage:** "PIC shellcode computes its base from the call/pop trick."
**Related:** shellcode, relocation, RIP-relative

### RIP-relative addressing
**Meaning:** x64 addressing where operands are reached relative to the instruction pointer.
**Usage:** "RIP-relative access is why the same code relocates cleanly under ASLR."
**Related:** PIC, addressing mode, relocation

### load address (load base for firmware/flat binaries)
**Meaning:** The address a raw image is assumed/known to run from.
**Usage:** "Set the load address to 0x08000000 and the vectors line up."
**Related:** flat binary, vector table, firmware

### vector table
**Meaning:** The array of exception/reset handler addresses at a firmware image's base.
**Usage:** "The vector table's second entry is the reset handler: our entry point."
**Related:** firmware, entry point, Cortex-M
