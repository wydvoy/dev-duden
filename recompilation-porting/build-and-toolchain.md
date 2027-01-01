# Builds and toolchains

Compilers, build setup and toolchains in porting work.

### cross-compilation (cross-compiler)
**Meaning:** Building on one system a program that runs on another, such as compiling for ARM Linux or a console from an x86 PC. It needs a compiler for the target plus its headers and libraries.
**Usage:** "We cross-compile the ARM build on the x86 runner, it's much faster than building on the device."
**Related:** toolchain, sysroot, target triple (x86_64-pc-windows-msvc), host, build and target machine
**Plain:** Making a program on one kind of computer that will run on a different kind.
**Simple:** A tailor in one city sews clothes to the measurements of a customer who lives far away.

### toolchain
**Meaning:** The matched set of compiler, assembler, linker, libraries and helper tools that produces programs for one target. Ports often need a modern one for the new platform, and matching decompilations the exact old one.
**Usage:** "Install the console toolchain first, the host compiler can't build that target."
**Related:** cross-compilation (cross-compiler), sysroot, linker script, Docker build environment
**Plain:** The full set of tools needed to turn source code into a program for a particular machine.
**Simple:** A baker's set of mixer, molds and oven chosen for one kind of bread.

### sysroot
**Meaning:** A folder that mirrors the target system's headers and libraries. A cross-compiler searches it instead of the build machine's own files, so the output links against what the target really has.
**Usage:** "Point the compiler at the device's sysroot, otherwise it picks up your desktop headers."
**Related:** cross-compilation (cross-compiler), toolchain, CMake toolchain file, linker
**Plain:** A copy of the other system's building materials, kept in one folder on your computer.
**Simple:** Before sewing curtains remotely, you work with an exact mock-up of the other window, not your own.

### target triple (x86_64-pc-windows-msvc)
**Meaning:** A string naming what to build for: processor architecture, vendor, operating system and often environment or ABI. Clang, Rust and other tools use it to choose code generation, libraries and conventions.
**Usage:** "Wrong target triple, you're building for MinGW but linking MSVC libraries."
**Related:** cross-compilation (cross-compiler), ABI (application binary interface), toolchain, sysroot
**Plain:** A short label saying exactly what kind of machine and system a program is being built for.
**Simple:** A clothing tag giving size, fit and cut in one line, so the factory makes the right version.

### host, build and target machine
**Meaning:** Three roles in GNU terminology when building tools: build is where compilation happens, host is where the resulting program will run, and target is what that program, if it is a compiler, generates code for.
**Usage:** "For the console compiler, build and host are your PC and target is the console."
**Related:** cross-compilation (cross-compiler), toolchain, target triple (x86_64-pc-windows-msvc), GCC
**Plain:** Where a tool is made, where it is used and what it makes things for can be three different computers.
**Simple:** A mold is made in one factory, used in a second, and produces parts that fit a third company's product.

### GCC
**Meaning:** The GNU Compiler Collection, a free compiler suite for many processors. Several old console kits used GCC versions, so matching decompilations rebuild those exactly, and many ports compile with current releases.
**Usage:** "That game was built with an old patched GCC, which is why we need that exact one."
**Related:** Clang and clang-cl, MSVC, matching decompilation, devkitPro (devkitARM, devkitPPC)
**Plain:** A widely used free program that turns source code into programs for many kinds of machines.
**Simple:** A printing press with plates for many languages, and collectors still keep old models to reproduce early prints exactly.

### Clang and clang-cl
**Meaning:** Clang is the C and C++ compiler of the LLVM project, largely compatible with GCC options and extensions. clang-cl is its driver that accepts MSVC command line options and targets the Microsoft ABI.
**Usage:** "Build the Windows target with clang-cl so the existing project flags keep working."
**Related:** LLVM, MSVC, GCC, compiler extension differences (MSVC, GCC and Clang)
**Plain:** A compiler that can act like either of the two other big ones, which helps when moving code.
**Simple:** A substitute teacher who can follow either of two schools' timetables.

### MSVC
**Meaning:** Microsoft's C and C++ compiler for Windows. Much old Windows code relies on its extensions, lenient parsing, ABI and runtime behavior, and matching decompilations of Windows programs may need specific old versions.
**Usage:** "This only compiles with MSVC, it uses a lot of its special keywords."
**Related:** Clang and clang-cl, GCC, Visual C++ redistributable (vcredist), compiler extension differences (MSVC, GCC and Clang)
**Plain:** Microsoft's tool for turning code into Windows programs, with some habits of its own.
**Simple:** A workshop with its own screw sizes: furniture built there needs adjusting before another shop can repair it.

### devkitPro (devkitARM, devkitPPC)
**Meaning:** A community project providing GCC-based toolchains and libraries for homebrew on Nintendo systems: devkitARM for ARM consoles, devkitPPC for GameCube, Wii and Wii U, and devkitA64 for Switch.
**Usage:** "The port's Wii target builds with devkitPPC and libogc."
**Related:** homebrew, toolchain, libogc, cross-compilation (cross-compiler)
**Plain:** A free set of tools for making your own programs for Nintendo consoles.
**Simple:** A shared hobby workshop with benches fitted out for different machine models.

### libdragon
**Meaning:** An open source development library and toolchain for writing Nintendo 64 software without the official kit, covering graphics, audio, controllers and storage. Homebrew and test programs for emulator and port work are built with it.
**Usage:** "Write the timing test with libdragon so we can run it on real hardware."
**Related:** homebrew, flashcart (flash cartridge), toolchain, N64
**Plain:** A free toolkit for making new programs for the Nintendo 64.
**Simple:** A community-made box of parts that lets you build new models for an old train set.

### PSn00bSDK and PSYQ
**Meaning:** Two kits for PlayStation 1 development: PSYQ was a widely used official SDK of the console's era, and PSn00bSDK is a modern open source alternative. Decompilers identify PSYQ library code in original games.
**Usage:** "These functions match the PSYQ graphics library, so we don't have to decompile them."
**Related:** static library matching, homebrew, toolchain, matching decompilation
**Plain:** An old official toolkit and a newer free one for making PlayStation 1 programs.
**Simple:** The factory's original manual set and a volunteer-written one that lets hobbyists build without it.

### CMake
**Meaning:** A tool that reads project descriptions and generates build files for Ninja, Make, Visual Studio or Xcode. Ports adopt it so one configuration builds the same code for several platforms and compilers.
**Usage:** "Replace the old solution files with CMake so Linux and macOS can build too."
**Related:** Ninja, CMake toolchain file, build system migration, Meson
**Plain:** A tool that writes the building instructions for each system from one shared description.
**Simple:** One master recipe that gets rewritten to suit each kitchen's oven and units.

### Ninja
**Meaning:** A small build tool focused on starting quickly and running jobs in parallel. Its input files are usually generated, by CMake, Meson or a project script, which is how many decompilation projects drive thousands of compile steps.
**Usage:** "Run configure to generate the Ninja file, then rebuilds take seconds."
**Related:** Makefile (make), CMake, Meson, incremental build
**Plain:** A fast tool that works through a list of build steps and redoes only what changed.
**Simple:** A stage manager with a prepared cue sheet who calls only the scenes that need another run.

### Makefile (make)
**Meaning:** The file of targets, dependencies and commands that the make tool follows to build software. Many decompilation projects and old codebases use one to compile, assemble, link and check the checksum in order.
**Usage:** "The Makefile compiles each file with the original flags and then verifies the hash."
**Related:** Ninja, CMake, linker script, incremental build
**Plain:** A recipe file that lists what to build, from which pieces, and in what order.
**Simple:** A checklist for assembling furniture: finish the drawers before they go into the cabinet.

### Meson
**Meaning:** A build system with its own readable configuration language, usually generating Ninja files. It describes cross-compilation through cross files, which makes adding new target platforms to a port fairly direct.
**Usage:** "Write a cross file for the handheld and Meson handles the rest."
**Related:** Ninja, CMake, cross-compilation (cross-compiler), build system migration
**Plain:** A newer tool for organizing how a program is built, including for other kinds of devices.
**Simple:** A moving planner with a separate sheet for each destination, while the packing list stays the same.

### build system migration
**Meaning:** Moving a project's build from old or platform-specific project files to a portable tool such as CMake or Meson. Flags, source lists and hidden settings have to be carried over and checked for identical behavior.
**Usage:** "Do the build system migration first, then we can even try compiling on Linux."
**Related:** CMake, Meson, compiler flags, missing dependency
**Plain:** Replacing the old building instructions with ones that work on every system.
**Simple:** Copying a family recipe from faded cards into a new book, then cooking it to check it tastes the same.

### CMake toolchain file
**Meaning:** A small CMake script that states the target system, compilers, sysroot and search rules for a cross build. It is passed at configure time, keeping platform settings out of the project's own CMake files.
**Usage:** "Pass the console's CMake toolchain file when configuring, not after."
**Related:** CMake, cross-compilation (cross-compiler), sysroot, toolchain
**Plain:** A settings file telling CMake which tools to use when building for another machine.
**Simple:** A note handed to a print shop stating paper, size and machine, while the document stays unchanged.

### compiler flags
**Meaning:** Options passed to the compiler that control optimization, processor features, warnings and language rules. In ports they can change behavior, and in matching decompilation the original flags must be found or the output won't match.
**Usage:** "Same source, different bytes, one of the compiler flags is wrong."
**Related:** optimization level (-O0, -O2), strict aliasing flag (-fno-strict-aliasing), matching decompilation, CMake
**Plain:** Settings that tell the compiler how to turn code into a program.
**Simple:** The dials on a washing machine: the same laundry comes out differently depending on how you set them.

### optimization level (-O0, -O2)
**Meaning:** The compiler setting for how aggressively to transform code, from none at -O0 to heavy optimization at -O2 and above. Matching requires the original level per file, and higher levels can expose old undefined behavior in ports.
**Usage:** "That file only matches at -O0, it must have been built as debug code."
**Related:** compiler flags, undefined behavior exposed by a port, matching decompilation, inlining
**Plain:** A setting for how hard the compiler tries to make a program fast, which changes the instructions it produces.
**Simple:** Giving directions step by step, or letting the driver take whatever shortcuts reach the same place.

### linker script
**Meaning:** A file telling the linker where to put each section of code and data in memory and in the output. Decompilation projects use it to reproduce the original layout exactly, and console builds to fit the hardware.
**Usage:** "Add the new object to the linker script in the original order or every address shifts."
**Related:** linker map (map file), object file (.o), splat (binary splitter), memory map
**Plain:** A layout plan saying where every part of a program goes.
**Simple:** A seating plan that fixes each guest to a numbered chair, in a set order.

### linker map (map file)
**Meaning:** A report the linker writes listing sections, object files and symbols with their final addresses and sizes. It helps find why a build stops matching, and an original leftover map file reveals names and file boundaries.
**Usage:** "Diff our linker map against the original to find the first function that moved."
**Related:** linker script, symbol file for recompilation, object file (.o), matching decompilation
**Plain:** A list showing where every piece of a program ended up.
**Simple:** The index of a finished atlas, giving the page and square where each town was placed.

### object file (.o)
**Meaning:** The compiled output of one source file: machine code, data, symbols and relocations, not yet linked. Decompilation tools compare object files against pieces of the original to check matching function by function.
**Usage:** "Diff the object file against the target, only two instructions are off."
**Related:** translation unit, linker script, relocation, assembler
**Plain:** One compiled piece of a program, waiting to be joined with the others.
**Simple:** A single finished jigsaw section that you can check against the picture before joining it to the rest.

### assembler
**Meaning:** A tool that turns assembly language into machine code in object files. Decompilation projects use it to build the parts not yet rewritten in C, so the whole binary can be reassembled and verified.
**Usage:** "The unmatched functions still go through the assembler as raw assembly."
**Related:** disassembler, object file (.o), linker script, inline assembly
**Plain:** A tool that turns readable processor commands into the numbers the processor runs.
**Simple:** Punching a player piano roll from written notes: each written note becomes one precise hole.

### translation unit
**Meaning:** One source file together with everything its includes bring in, compiled into one object file. In decompilation it is the natural work unit, and finding the original file boundaries matters for ordering, constants and inlining.
**Usage:** "These three functions share a constant, so they were probably one translation unit."
**Related:** object file (.o), linker map (map file), preprocessor, matching decompilation
**Plain:** One file of code plus everything it pulls in, turned into a program piece in one go.
**Simple:** One chapter with its footnotes pasted in, typeset on its own before the book is bound.

### static library matching
**Meaning:** Recognizing code in an original binary that came from a prebuilt vendor or runtime library, by comparing its bytes or signatures with known copies. Matched functions get real names and needn't be decompiled from scratch.
**Usage:** "Signature matching identified the whole audio library, that's a large chunk done."
**Related:** function boundary recovery, FLIRT signatures, matching decompilation, PSn00bSDK and PSYQ
**Plain:** Spotting ready-made parts inside an old program by comparing them with known ones.
**Simple:** Recognizing standard shop-bought parts in a homemade machine, so you don't have to draw them yourself.

### reproducible build
**Meaning:** A build that produces bit-identical output from the same source and tools. Porting and decompilation projects rely on it to verify matching by checksum and to let users confirm that a released binary came from the published code.
**Usage:** "Pin the compiler version and strip timestamps so the build is reproducible."
**Related:** checksum (CRC32, MD5, SHA-1), Docker build environment, matching decompilation, compiler flags
**Plain:** Anyone building the same code the same way gets exactly the same file.
**Simple:** Two people following a precise knitting pattern with the same yarn end up with scarves identical to the stitch.

### compiler wrapper (ccache, wibo)
**Meaning:** A program that sits in front of or around a compiler. ccache stores results to speed up rebuilds, while wibo runs old Windows command line compilers on Linux without a full Wine setup.
**Usage:** "CI uses wibo to run the original compiler and ccache to skip unchanged files."
**Related:** Wine, matching decompilation, incremental build, Docker build environment
**Plain:** A helper that runs the compiler for you, either remembering past results or letting it run on another system.
**Simple:** An assistant who takes your print jobs: hands back a saved copy if nothing changed, or works the foreign printer for you.

### compiler recompilation (ido-static-recomp)
**Meaning:** Statically recompiling an old compiler so it runs natively on modern computers. ido-static-recomp does this for IDO, the SGI compiler used for many Nintendo 64 games, so matching projects no longer need to emulate it.
**Usage:** "With ido-static-recomp the original compiler runs natively and builds finish much faster."
**Related:** static recompilation, matching decompilation, toolchain, QEMU user mode
**Plain:** The old tool that built a game is itself converted to run on today's computers.
**Simple:** Rebuilding an antique sewing machine to run on modern power, so it still makes its distinctive stitch.

### Docker build environment
**Meaning:** A container image holding the compiler, libraries and tools a port needs, in fixed versions. Contributors and CI build inside it, which avoids setup differences and keeps old toolchains usable.
**Usage:** "Build it in the Docker image, no need to install the old toolchain on your machine."
**Related:** toolchain, reproducible build, Dockerfile, continuous integration for ports (CI matrix)
**Plain:** A packaged workspace with all the right tools already inside, the same for everyone.
**Simple:** A fully stocked work van: whoever drives it has exactly the same tools on board.

### continuous integration for ports (CI matrix)
**Meaning:** Automatically building, and where possible testing, a port for every supported combination of operating system, processor and compiler after each change. It catches code that works on one platform but breaks another.
**Usage:** "The CI matrix went red on macOS ARM, your change assumes x86 intrinsics."
**Related:** cross-compilation (cross-compiler), reproducible build, Docker build environment, regression testing
**Plain:** A robot that rebuilds the program for all systems after every change and reports what broke.
**Simple:** Every new key copy is tried in all the doors it should open, not just the one nearest the shop.

### compile_commands.json
**Meaning:** A JSON file listing, for every source file, the exact compiler command and working directory. Language servers and analysis tools read it to understand includes and defines, including those of cross builds and unusual toolchains.
**Usage:** "The editor shows errors everywhere until you generate compile_commands.json."
**Related:** clangd, CMake, compiler flags, language server
**Plain:** A record of how each file gets built, so your editor can understand the code correctly.
**Simple:** A sheet telling a proofreader which dictionary and style rules apply to each chapter.

### precompiled library without source (binary blob)
**Meaning:** A library available only in compiled form for particular platforms. A port to another processor or system can't rebuild it, so it has to be replaced, reimplemented, emulated or obtained from its vendor.
**Usage:** "The video codec is a binary blob for x86 only, that blocks the ARM port."
**Related:** missing dependency, static library matching, ABI (application binary interface), high-level emulation
**Plain:** A ready-made part with no blueprints, which only fits the machine it was made for.
**Simple:** A sealed battery pack of one odd shape: a new device needs a different one, since you can't remake it.

### missing dependency
**Meaning:** In porting, a library, framework or service the program needs that doesn't exist on the new platform. The options are to port it, swap in an equivalent, write a replacement or drop the feature.
**Usage:** "The launcher uses a Windows-only web view, that's our missing dependency on Linux."
**Related:** precompiled library without source (binary blob), compatibility layer, DirectX dependency, package manager
**Plain:** Something the program relies on isn't available on the new system.
**Simple:** You move abroad and your coffee machine's capsules aren't sold there: find a substitute or change machines.

### vcpkg and Conan
**Meaning:** Package managers for C and C++ that fetch and build third-party libraries for chosen platforms and compilers. vcpkg comes from Microsoft, Conan is an independent open source project. Both ease multi-platform builds.
**Usage:** "Add SDL through vcpkg so every platform gets the same version."
**Related:** package manager, CMake, missing dependency, cross-compilation (cross-compiler)
**Plain:** Tools that download and set up the outside building blocks a program needs.
**Simple:** A supplier who delivers the same parts to each of your workshops, cut to fit that workshop's machines.

### link-time optimization (LTO)
**Meaning:** Optimization performed at link time across all object files, allowing inlining and dead code removal between them. It can speed up large recompiled programs noticeably, at the cost of long links and much memory.
**Usage:** "Enable LTO only for release builds, linking the generated code takes ages."
**Related:** compile time explosion, unity build (jumbo build), inlining, optimization level (-O0, -O2)
**Plain:** A final pass that looks at the whole program at once to make it faster.
**Simple:** Planning all delivery routes together, which finds shortcuts that separate drivers planning alone would miss.

### compile time explosion
**Meaning:** Builds of generated code becoming extremely slow or memory hungry because of huge files and functions. Recompiler projects counter it by splitting output, compiling in parallel, lowering optimization for cold code and caching.
**Usage:** "One generated function is enormous and the compiler eats all the RAM, split the output."
**Related:** translator output (generated C code), link-time optimization (LTO), unity build (jumbo build), compiler wrapper (ccache, wibo)
**Plain:** The converted code is so big that turning it into a program takes hours or overwhelms the computer.
**Simple:** Proofreading a single sentence that runs for hundreds of pages takes far longer than many short chapters.

### unity build (jumbo build)
**Meaning:** Compiling many source files as one by including them into a single file, which cuts repeated header parsing and allows more optimization. It needs more memory and can reveal clashing names, and in decompilation it changes output.
**Usage:** "The jumbo build fails because two files define the same static helper."
**Related:** translation unit, link-time optimization (LTO), compile time explosion, incremental build
**Plain:** Gluing many code files into one before building, which can be quicker but has side effects.
**Simple:** Washing all the laundry in one big load saves runs, until a red sock meets the white shirts.

### strict aliasing flag (-fno-strict-aliasing)
**Meaning:** A GCC and Clang option that stops the compiler from assuming pointers of different types never refer to the same memory. Ports of old game code use it to keep pointer casts working, at some optimization cost.
**Usage:** "Physics breaks at -O2 but not with -fno-strict-aliasing, so we have punned pointers."
**Related:** type punning, undefined behavior exposed by a port, optimization level (-O0, -O2), compiler flags
**Plain:** A setting that tells the compiler to be cautious with old code that views the same data in two ways.
**Simple:** Telling a cleaner that two differently labeled keys might open the same drawer, so always check it again.

### universal binary
**Meaning:** A macOS executable or library containing code for more than one processor architecture, today typically x86-64 and ARM64. The system runs the matching slice, so one download serves both kinds of Mac.
**Usage:** "Build both architectures and merge them with lipo into a universal binary."
**Related:** Rosetta, AArch64, cross-compilation (cross-compiler), Mach-O
**Plain:** One Mac program file that works natively on both older Intel Macs and newer Apple chips.
**Simple:** A manual printed in two languages back to back: each reader opens the side they understand.

### minimum OS version (deployment target)
**Meaning:** The oldest operating system release a build is meant to run on, set at compile time. Newer system functions then need availability checks or fallbacks, and libraries must be built with a compatible setting.
**Usage:** "Lower the deployment target, or users on the older macOS can't even launch it."
**Related:** symbol versioning trouble (glibc version not found), universal binary, SDK, backward compatibility
**Plain:** The oldest version of a system on which the program promises to work.
**Simple:** A sign at a ride stating the minimum height: anyone below it isn't let on.

### symbol versioning trouble (glibc version not found)
**Meaning:** A Linux failure where a program built against a newer glibc requires symbol versions an older system lacks, so it won't start. Releases are therefore built on an old base system, in a container or against a chosen runtime.
**Usage:** "Users get version GLIBC not found, build the release in an older container."
**Related:** libc differences (glibc, musl, MSVCRT), Steam Linux Runtime, AppImage, minimum OS version (deployment target)
**Plain:** A program built on a new Linux may refuse to start on an older one.
**Simple:** A document saved by a new editor uses features the old editor has never heard of, so it won't open.
