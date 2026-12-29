# Compiler Basics

Everyday terms for compilers, build outputs and the steps from source to executable.

### Clang
**Meaning:** A C, C++ and Objective-C compiler front end built on LLVM, known for clear diagnostics and fast compiles. It also powers tools such as clang-tidy, clang-format and clangd.
**Usage:** "It builds with GCC but Clang flags an uninitialized read in the same code."
**Related:** LLVM, GCC (GNU Compiler Collection), compiler
**Plain:** Clang is a widely used tool that turns C and C++ code into programs a computer can run. It is known for helpful error messages.
**Simple:** Like a strict editor who translates your text and also points out exactly where your mistakes are.

### translation unit (compilation unit)
**Meaning:** The unit a C or C++ compiler processes at once: one source file after the preprocessor has expanded its includes and macros. Each translation unit becomes one object file, and the linker combines them.
**Usage:** "The template is defined in the .cpp, so other translation units can't instantiate it."
**Related:** compiler, linker, object file, header file
**Plain:** A translation unit is one source file plus everything it pulls in, compiled on its own before the pieces are joined into a program.
**Simple:** Like each chapter of a book typeset separately before binding them into one volume.

### compile time vs runtime
**Meaning:** Compile time is when source code is translated, so errors, constants and checks found then cost nothing when the program runs; runtime is when the program actually executes, with real input and real failures.
**Usage:** "Move that check to compile time with a static_assert so it never reaches users."
**Related:** compiler, static typing, constexpr
**Plain:** Compile time is when code is being turned into a program; runtime is when the program is actually running. Problems found earlier are cheaper to fix.
**Simple:** Spotting a typo while proofreading a letter versus the recipient discovering it after it is posted.

### compiler
**Meaning:** A program that translates source code into another form, usually machine code or bytecode, by parsing it, checking it, optimizing an intermediate representation and generating output.
**Usage:** "The compiler inlined the whole loop, so the profiler shows nothing there."
**Related:** interpreter, linker, Clang, ahead-of-time compiler (AOT)
**Plain:** A compiler turns code written by people into instructions a computer can run, checking it for some mistakes along the way.
**Simple:** Like a translator who converts a whole book into another language before anyone reads it.

### compiler flags (CFLAGS, compiler options)
**Meaning:** Command-line options that control a compiler's behavior, such as optimization level (-O2), warnings (-Wall), debug info (-g), target and defines. Build systems pass them through variables such as CFLAGS and CXXFLAGS.
**Usage:** "Release builds use -O2, but add -g so the crash dumps still have symbols."
**Related:** compiler, build configuration, build warning (compiler warning policy)
**Plain:** Compiler flags are settings you give the tool that builds a program, such as how hard to optimize it or which warnings to show.
**Simple:** Like oven settings for the same recipe: temperature, fan on or off, and timer.

### executable (binary, executable file)
**Meaning:** A linked program file in a format such as ELF, PE or Mach-O that the operating system can load into memory and run. It contains machine code, data and metadata the loader needs.
**Usage:** "The CI job uploads the stripped executable and keeps the symbols separately."
**Related:** ELF (Executable and Linkable Format), linker, compiler
**Plain:** An executable is a finished program file that the computer can start and run, like an app you double-click.
**Simple:** Like a printed, bound book ready to read, as opposed to the author's draft pages.

### GCC (GNU Compiler Collection)
**Meaning:** The GNU project's compiler suite for C, C++, Fortran, Ada, Go and other languages, the default system compiler on most Linux distributions. The gcc and g++ drivers run preprocessing, compiling, assembling and linking.
**Usage:** "The build needs GCC 13 or newer for the C++23 features we use."
**Related:** Clang, compiler, runtime library (libgcc/libc)
**Plain:** GCC is a free, long-established tool that turns code in C, C++ and other languages into runnable programs. Most Linux systems use it by default.
**Simple:** Like the standard factory machine most workshops already have for turning designs into finished parts.

### LLVM
**Meaning:** A modular compiler infrastructure built around a typed intermediate representation (LLVM IR), with reusable optimization passes and code generators. Clang, Rust, Swift and many other languages use it as their backend.
**Usage:** "Our language emits LLVM IR, so we get optimizations and ARM support for free."
**Related:** Clang, intermediate representation (IR), compiler
**Plain:** LLVM is a shared toolkit for building compilers. Many languages translate into its common middle format and reuse its optimizing and output parts.
**Simple:** Like a shared engine plant: different car brands design their own bodies but use the same engines.

### compiler attribute (__attribute__, [[nodiscard]])
**Meaning:** An annotation on a declaration that gives the compiler extra information, such as [[nodiscard]], [[deprecated]] or GCC's __attribute__((packed)). Attributes drive warnings, layout and optimization without changing the language's core syntax.
**Usage:** "Mark the error-returning function [[nodiscard]] so callers get a warning if they ignore the result."
**Related:** pragma (#pragma), build warning (compiler warning policy), compiler extension (GNU extensions)
**Plain:** A label added to code that gives the compiler extra instructions, like warning if a result is ignored or marking something as outdated.
**Simple:** Like a 'fragile' sticker on a parcel: the contents are the same, but handlers treat it differently.

### Compiler Explorer (Godbolt)
**Meaning:** A web tool that compiles code snippets with many compilers and versions side by side and shows the generated assembly or IR, line-mapped to the source. Used to check optimizations, codegen and compiler differences.
**Usage:** "Paste it into Compiler Explorer; at -O2 the whole loop folds into a single constant."
**Related:** assembly output, optimization levels (O0-O3), disassembly
**Plain:** A website where you type code and instantly see the low-level machine instructions different compilers turn it into.
**Simple:** Like a translator's window that shows your sentence and its translation side by side, line by line.

### compiler pipeline (front end, middle end, back end)
**Meaning:** The stages of a compiler: the front end lexes, parses and type-checks source into IR; the middle end optimizes the IR; the back end selects instructions, allocates registers and emits machine code. Separation lets languages and targets share components.
**Usage:** "Our language only needs a front end; LLVM gives us the optimizer and back ends for free."
**Related:** lexer (lexical analyzer), IR lowering, codegen (code generation), LLVM
**Plain:** The chain of steps a compiler follows: read and check the code, improve it, then turn it into instructions for a specific computer.
**Simple:** Like a factory line: one station checks the order, the next streamlines it, the last packs it for a specific destination.

### constant expression (constexpr, compile-time constant)
**Meaning:** An expression the compiler can fully evaluate at compile time, required for array sizes, template arguments and case labels. C++ constexpr and consteval let functions run at compile time, moving work out of runtime.
**Usage:** "Make the lookup table constexpr so it's computed during the build, not at startup."
**Related:** constant folding, static_assert (compile-time assertion), compile time vs runtime
**Plain:** A calculation the compiler can finish while building the program, so the answer is baked in and costs nothing when the program runs.
**Simple:** Like pre-printing the times table in a textbook instead of making every reader multiply.

### declaration vs definition
**Meaning:** A declaration introduces a name and its type so code can refer to it; a definition also provides its storage or body. In C and C++ a thing may be declared many times but defined once.
**Usage:** "The header only declares the function; put the definition in the .cpp or you'll get duplicate symbols."
**Related:** forward declaration, one definition rule (ODR), translation unit (compilation unit), header file
**Plain:** Declaring says something exists and what kind it is; defining actually builds it. You can mention it many times but build it only once.
**Simple:** A restaurant menu declares 'soup of the day'; the kitchen defines it by actually making the soup.

### forward declaration
**Meaning:** Declaring a type or function before its full definition so other code can refer to it, for example by pointer. It breaks circular includes and cuts compile times by avoiding heavy headers.
**Usage:** "Forward-declare class Renderer in the header; you only hold a pointer, so you don't need its full include."
**Related:** declaration vs definition, include guard (#pragma once), header file, compile time vs runtime
**Plain:** Telling the compiler early that something exists, with details coming later, so other parts can mention it right away.
**Simple:** Like saying "my friend Sam is coming" before introducing Sam, so people know who you mean.

### include guard (#pragma once)
**Meaning:** A preprocessor guard, either #ifndef/#define/#endif around a header or the #pragma once directive, that makes a header's contents processed only once per translation unit, preventing redefinition errors.
**Usage:** "The build broke with redefinition errors because the new header was missing its include guard."
**Related:** preprocessor, header file, pragma (#pragma), translation unit (compilation unit)
**Plain:** A line at the top of a shared code file that makes sure it is only pulled in once, even if several other files ask for it.
**Simple:** Like a guest list check at the door, so the same person isn't let in twice.

### inline assembly (asm block)
**Meaning:** Assembly instructions embedded directly in C, C++ or Rust source via asm or __asm__ blocks, with constraints telling the compiler which registers and memory are used. Used for special instructions and hand-tuned hot paths.
**Usage:** "We need inline assembly for the cpuid call, with proper clobbers so the optimizer doesn't break it."
**Related:** assembly (source), intrinsic, compiler barrier (asm volatile memory clobber), calling convention
**Plain:** Writing raw processor instructions directly inside normal program code, for the rare cases the language can't express.
**Simple:** Like dropping a sentence in the original language into a translated book where translation would lose the meaning.

### inline function (inline keyword)
**Meaning:** A function marked inline, which in C++ mainly means it may be defined in a header included by many files without breaking the one definition rule. Whether calls are actually inlined is the optimizer's decision.
**Usage:** "Mark the helper inline since it lives in the header; otherwise every .cpp gets its own copy and the linker complains."
**Related:** function inlining, one definition rule (ODR), header-only library
**Plain:** A function marked so it can live in a shared file used by many parts of a program. The compiler may also paste its code directly where it's used.
**Simple:** Like a recipe card photocopied into every cookbook, so each kitchen has it without fetching it.

### language standard (C11, C++17, -std=)
**Meaning:** A published, versioned specification of a language such as C11, C17, C++17 or C++20, selected with flags like -std=c++20 or /std:c++20. It fixes which features and library facilities code may use.
**Usage:** "Bump the project to -std=c++20 so we can use concepts and std::span."
**Related:** compiler extension (GNU extensions), undefined behavior (UB), compiler flags (CFLAGS, compiler options)
**Plain:** The official, numbered rulebook for a programming language. You tell the compiler which version to follow.
**Simple:** Like editions of a board game's rulebook: you agree which edition you're playing before starting.

### MSVC (Microsoft Visual C++)
**Meaning:** Microsoft's C and C++ compiler toolchain, cl.exe with link.exe, shipped with Visual Studio and the Build Tools. It targets Windows, uses its own ABI and flags like /O2 and /std:c++20, and differs from GCC and Clang in extensions and diagnostics.
**Usage:** "It builds with Clang but MSVC rejects the designated initializers, so check the /std flag."
**Related:** Windows x64 calling convention, GCC (GNU Compiler Collection), Clang, PDB (program database)
**Plain:** Microsoft's tool that turns C and C++ code into Windows programs. It comes with Visual Studio.
**Simple:** Like one brand of bread maker: same ingredients go in, but its settings and quirks differ from other brands.

### pragma (#pragma)
**Meaning:** A preprocessor directive giving compiler-specific instructions, such as #pragma once, #pragma pack or #pragma warning. Unknown pragmas are typically ignored, so behavior varies between compilers.
**Usage:** "Wrap the third-party include in a #pragma warning push/pop so its warnings don't fail our build."
**Related:** include guard (#pragma once), compiler attribute (__attribute__, [[nodiscard]]), preprocessor
**Plain:** A special line in code that gives the compiler a direct instruction, like turning off a warning or changing how data is packed.
**Simple:** Like a note to the printer in a manuscript margin: not part of the story, just how to handle it.

### self-hosting compiler (bootstrapping)
**Meaning:** A compiler written in the language it compiles. It is bootstrapped by first building it with an earlier compiler or another language, then using the result to compile itself, often over several stages.
**Usage:** "The Rust compiler is self-hosting, so building it from source starts by downloading a stage0 rustc."
**Related:** compiler pipeline (front end, middle end, back end), toolchain, reproducible build
**Plain:** A compiler that is written in the same language it translates, so it ends up building itself.
**Simple:** Like using an old lathe to build a better lathe, then using the new lathe to build its own replacement parts.

### separate compilation
**Meaning:** Compiling each source file into an object file independently, then linking the objects into a program. Only changed files need recompiling, but cross-file optimization requires LTO.
**Usage:** "Thanks to separate compilation, touching one .cpp rebuilds a single object, not the whole engine."
**Related:** translation unit (compilation unit), linker (link editor), object file (.o/.obj), link-time optimization (LTO)
**Plain:** Building each code file on its own, then joining the pieces at the end, so changing one file only rebuilds that piece.
**Simple:** Like each chef cooking one dish separately, then plating them together; a fixed sauce doesn't mean redoing the whole meal.

### static_assert (compile-time assertion)
**Meaning:** A check evaluated by the compiler that fails the build with a message if a constant condition is false, such as a struct's size or a type trait. It catches broken assumptions before the program ever runs.
**Usage:** "Add a static_assert on sizeof(Header) == 16 so a layout change fails the build, not the network protocol."
**Related:** constant expression (constexpr, compile-time constant), assertion, constant folding
**Plain:** A check the compiler runs while building; if an assumption is wrong, the build stops with a message.
**Simple:** Like a door frame that a too-tall cabinet can't pass through, so you find out in the shop, not at home.

### strict aliasing rule
**Meaning:** The C and C++ rule that an object may only be accessed through an lvalue of a compatible type (or char/byte). Compilers assume pointers of unrelated types don't overlap and optimize on that; violating it is undefined behavior.
**Usage:** "Casting the float* to int* breaks strict aliasing; use memcpy or std::bit_cast instead."
**Related:** type punning, undefined behavior (UB)
**Plain:** A rule saying a piece of memory should be read as the same kind of data it was stored as. Compilers rely on it to speed code up.
**Simple:** If a label says the jar holds sugar, the cook assumes it does; secretly storing salt there ruins the cake.

### as-if rule
**Meaning:** The principle that a C or C++ compiler may transform a program in any way, including removing or reordering code, as long as its observable behavior matches what the abstract machine would produce.
**Usage:** "The loop was deleted under the as-if rule because its result was never used."
**Related:** undefined behavior (UB), dead code elimination, volatile semantics (compiler)
**Plain:** A rule that lets the compiler change code however it likes, as long as what the program visibly does stays the same.
**Simple:** A mover may pack your boxes in any order, as long as everything arrives in the right rooms.

### compiler extension (GNU extensions)
**Meaning:** A language feature offered by a specific compiler beyond the standard, such as GNU statement expressions, __builtin functions or MSVC's __declspec. They are convenient but tie code to that compiler; flags like -pedantic flag them.
**Usage:** "That code relies on a GNU extension, so it won't compile with MSVC."
**Related:** language standard (C11, C++17, -std=), compiler attribute (__attribute__, [[nodiscard]]), Clang
**Plain:** An extra feature that only one compiler supports, outside the official language rules. Code using it may not build elsewhere.
**Simple:** Like a regional slang word: handy at home, but people elsewhere won't understand it.

### integer promotion (usual arithmetic conversions)
**Meaning:** C and C++ rules that convert small integer types like char and short to int in expressions, then bring both operands of an operation to a common type. They cause surprises such as signed/unsigned comparison bugs.
**Usage:** "The check -1 < sizeof(x) is false because of the usual arithmetic conversions; -1 becomes a huge unsigned value."
**Related:** argument promotion (default argument promotion), integer overflow, undefined behavior (UB)
**Plain:** Automatic rules that widen small numbers and match number types before math, which can quietly change results.
**Simple:** Like converting all prices to one currency before adding them; a careless rate turns a debt into a fortune.

### one definition rule (ODR)
**Meaning:** The C++ rule that every function, variable or class has exactly one definition across the program, with inline items and templates allowed identical definitions per file. ODR violations can be silent undefined behavior.
**Usage:** "Two libraries defined different structs named Config, an ODR violation that crashed only in release."
**Related:** declaration vs definition, inline function (inline keyword), linker (link editor), undefined behavior (UB)
**Plain:** A C++ rule that each thing in a program may be defined only once, or in identical copies; otherwise strange bugs can appear.
**Simple:** Like a company with two different employees on the same ID badge: payroll gets confused in unpredictable ways.

### sequence point (evaluation order)
**Meaning:** A point in C execution where all prior side effects are complete, such as the end of a full expression or a && operator. Modifying a variable twice without one between is undefined behavior; C++11 replaced the concept with sequenced-before rules.
**Usage:** "In C, f(i++, i++) modifies i twice with no sequence point between the arguments, so it's undefined behavior."
**Related:** undefined behavior (UB), side effect
**Plain:** A point in a program where every earlier change is guaranteed to be finished. Changing the same thing twice between them gives unpredictable results.
**Simple:** Like a checkpoint in a relay: everything before must be done, so two runners don't grab the baton at once.

### type punning
**Meaning:** Reinterpreting an object's bytes as a different type, for example reading a float's bits as an integer. Done safely with memcpy or std::bit_cast; casting pointers usually breaks strict aliasing.
**Usage:** "Use std::bit_cast for the type punning in the fast inverse square root; the pointer cast is UB."
**Related:** strict aliasing rule, undefined behavior (UB)
**Plain:** Reading the raw data stored as one type as if it were another type, like viewing a number's bits as a different kind of number.
**Simple:** Like reading a barcode as a phone number: same lines, different interpretation.

### warning flags (-Wall, -Wextra, -Werror)
**Meaning:** Compiler options that turn on diagnostics for suspicious code. Despite its name, -Wall does not enable all warnings, which is why -Wextra is usually added; -Werror makes warnings fail the build, which is useful in CI but breaks when a newer compiler adds new ones.
**Usage:** "Keep -Werror in CI only, so users with newer compilers can still build the release."
**Related:** build warning, compiler flags, diagnostics, clang-tidy
**Plain:** Settings that make the tool point out code that is allowed but looks wrong.
**Simple:** A spellchecker's strictness slider, from obvious typos to "are you sure about this comma?"

### -march=native (CPU-specific build)
**Meaning:** A GCC and Clang option that uses every instruction the building machine's processor supports. The code can be faster, but the binary may crash with an illegal instruction on older or different processors, so it is wrong for software you distribute.
**Usage:** "The Docker image was built with -march=native and dies with SIGILL on the older nodes."
**Related:** baseline target, target features, function multiversioning, compiler flags
**Plain:** A setting that tailors a program to exactly the processor it was built on.
**Simple:** A suit cut for one person: perfect on them, bursting at the seams on others.

### trusting trust attack (Ken Thompson hack)
**Meaning:** The idea, described by Ken Thompson in 1984, that a compromised compiler can insert a backdoor into programs, and into new versions of itself, without any trace in the source code. Defences include bootstrapping from a tiny auditable seed and comparing results from independent compilers.
**Usage:** "Reading the source isn't enough here; trusting trust means the compiler binary matters too."
**Related:** self-hosting compiler, diverse double-compiling, supply-chain security, reproducible build
**Plain:** A tool that builds software could secretly add something bad, even though the software's text looks clean.
**Simple:** A photocopier that adds a hidden line to every contract, including the plans for new photocopiers.

### diverse double-compiling (DDC)
**Meaning:** A check for a tampered compiler: build the compiler's source with a second, independent compiler, then use the result to compile the same source again and compare it with the original binary. A bit-identical match is strong evidence that the binary corresponds to its source; it requires deterministic builds.
**Usage:** "We run diverse double-compiling on the bootstrap compiler before publishing it."
**Related:** trusting trust attack, deterministic build, self-hosting compiler, reproducible build
**Plain:** A tool is rebuilt with help from an unrelated tool. If the results are identical, hidden changes are very unlikely.
**Simple:** Having a second, unrelated translator check whether the first one slipped in a sentence.

### Miri
**Meaning:** An interpreter for Rust's intermediate representation that runs tests and detects undefined behavior, such as out-of-bounds access, invalid aliasing or data races, in unsafe code. It is far slower than native execution and checks only the paths that actually run.
**Usage:** "Run the unsafe list code under Miri, because it passes the tests but may still break aliasing rules."
**Related:** undefined behavior, unsafe Rust, UndefinedBehaviorSanitizer, interpreter
**Plain:** A tool that runs Rust code slowly and carefully to find hidden rule violations.
**Simple:** A slow-motion replay that shows the foul nobody saw at full speed.

### verified compiler (CompCert)
**Meaning:** A compiler with a machine-checked mathematical proof that the generated code behaves as the source program specifies. CompCert does this for most of C and is used where certification matters; it optimizes less than GCC or Clang, and the proof does not cover bugs in your own code.
**Usage:** "For the control unit we use a verified compiler, so a miscompile is off the list of risks."
**Related:** miscompile, equivalence checking, functional safety, compiler
**Plain:** A translation tool for code that has been proven, not just tested, to translate faithfully.
**Simple:** A calculator that comes with a proof that every button does what it says.
