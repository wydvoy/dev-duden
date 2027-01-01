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

### source code (source file)
**Meaning:** The text programmers write and the compiler takes as input, stored in files such as .c or .rs. It is the version you edit and keep under version control, while binaries are generated from it and can be rebuilt.
**Usage:** "The binary is useless for fixing this, we need the source file it was built from."
**Related:** compiler, relocatable object, version control, machine code (native code)
**Plain:** Source code is the readable text of a program, written by people before the computer translates it.
**Simple:** Sheet music is what the composer writes and edits. The recording is made from it.

### machine code (native code)
**Meaning:** The binary instructions a processor executes directly, specific to its architecture. Compilers, assemblers and just-in-time compilers produce it, and code built for one instruction set does not run natively on another.
**Usage:** "The plugin ships native code, so we need one build per architecture."
**Related:** assembly language, instruction set architecture, bytecode, compiler
**Plain:** This is the language of zeros and ones that the processor itself understands, different for different kinds of chips.
**Simple:** A piano roll's punched holes drive the instrument directly, and a roll made for one model won't play on another.

### compiled vs interpreted language
**Meaning:** A rough distinction between translating code to another form before it runs and having a program execute it as it goes. It describes implementations more than languages, and many mix both through bytecode and just-in-time compilation.
**Usage:** "Calling it interpreted is half true, it compiles to bytecode and then JIT compiles the hot parts."
**Related:** interpreter, just-in-time compilation, bytecode, ahead-of-time compilation
**Plain:** Some programs are translated fully before they start, others are read and carried out step by step by another program.
**Simple:** A translated book you read on your own, versus a live interpreter who translates each sentence as you listen.

### header file (.h, .hpp)
**Meaning:** A file of declarations, types, macros and inline code that source files pull in with #include. The preprocessor pastes its text into each including file, so changing a widely used header recompiles many files.
**Usage:** "Declare it in the header and define it in one source file."
**Related:** include directive (#include), translation unit, include guard, forward declaration
**Plain:** A header is a shared list that tells different code files what exists elsewhere and how to use it.
**Simple:** A restaurant menu tells every waiter what can be ordered, without containing the cooking steps.

### library (code library)
**Meaning:** A collection of compiled, reusable code with an interface that programs link against. A static library is copied into the executable at link time, a shared library is loaded when the program runs and can serve several programs.
**Usage:** "Link against the library, don't copy its source files into our tree."
**Related:** static library, shared library, linker, header file (.h, .hpp)
**Plain:** A library is ready-made code that many programs can use, so nobody has to write the same thing again.
**Simple:** Buying ready puff pastry for your pie instead of making it from scratch every time.

### standard library (stdlib)
**Meaning:** The functions and types that come with a language implementation, such as input and output, strings and containers. The compiler may know some of them specially and replace calls with faster instructions.
**Usage:** "The compiler turned our copy loop into a memcpy call from the standard library."
**Related:** runtime library, builtin function, freestanding vs hosted, header file (.h, .hpp)
**Plain:** It is the basic toolkit that ships with a programming language, for everyday jobs like reading files.
**Simple:** The basic set of wrenches that comes in the car's trunk, so you don't have to buy one for a flat tire.

### host compiler
**Meaning:** A compiler that runs on your build machine and produces code for that same machine. Cross builds need it for helper tools that run during the build, and projects like compilers use it to bootstrap.
**Usage:** "The code generator has to be built with the host compiler, not the ARM one."
**Related:** cross compiler, target triple, compiler bootstrapping stages (stage 1, stage 2), toolchain
**Plain:** It is the translator that makes programs for the very computer you are working on.
**Simple:** Before building furniture for a client, you first make a jig for use in your own workshop.

### debug build vs release build
**Meaning:** A debug build compiles with little or no optimization and keeps debug info and checks, so it is easy to step through. A release build optimizes for speed or size, and can expose timing bugs or undefined behavior that debug hid.
**Usage:** "It only crashes in the release build, which smells like undefined behavior."
**Related:** debug info (debug symbols), compiler optimization (code optimization), assertion, optimized out (variable optimized away)
**Plain:** One version is made for finding mistakes, the other for users, with extra speed and fewer helpers inside.
**Simple:** A stage rehearsal with lights on and notes everywhere, versus the polished show the audience sees.

### undefined behavior (UB)
**Meaning:** Code for which the language standard imposes no requirements, such as signed integer overflow or using freed memory in C. Optimizers assume it never happens, so a program may crash, seem to work or lose checks you wrote.
**Usage:** "The compiler deleted the null check because we had already dereferenced the pointer, classic UB."
**Related:** unspecified and implementation-defined behavior, compiler optimization (code optimization), UndefinedBehaviorSanitizer, strict aliasing
**Plain:** Some mistakes in code have no defined result at all. The program may do anything, even appear fine for a while.
**Simple:** A board game's rules assume nobody draws from an empty deck. If someone does, no rule says what happens next.

### unspecified and implementation-defined behavior
**Meaning:** Behavior that C and C++ allow to vary while the program stays valid. Implementation-defined choices, such as the size of int, must be documented by the compiler. Unspecified ones, such as argument evaluation order, need not be.
**Usage:** "The two compilers print in a different order because argument evaluation order is unspecified."
**Related:** undefined behavior (UB), portability, sequence point, application binary interface (ABI)
**Plain:** The language leaves some details to the compiler. The program still works, but the detail can differ between tools.
**Simple:** A recipe says 'add the spices' without an order. Any order is fine, but don't count on a particular one.

### single-pass vs multi-pass compiler
**Meaning:** A single-pass compiler processes the source once and emits code as it goes, which is fast but limits optimization and forward references. A multi-pass compiler builds intermediate forms and walks them repeatedly to analyze and improve the code.
**Usage:** "It's a single-pass compiler, so you must declare a function before you call it."
**Related:** intermediate representation (IR), compiler pass, forward declaration, TinyCC (tcc)
**Plain:** One kind of translator reads your program once from top to bottom. The other goes over it several times to do a better job.
**Simple:** Interpreting a speech live versus translating it with a second and third read to polish it.

### side effect
**Meaning:** Anything an expression or function does besides producing its value, such as writing memory, doing input or output or calling unknown code. The optimizer must preserve observable effects, which limits removing, merging or reordering code.
**Usage:** "That call can't be removed, the compiler has to assume it has side effects."
**Related:** pure function, volatile semantics, dead code elimination, as-if rule
**Plain:** It is a change a piece of code makes to the outside, beyond just giving back an answer.
**Simple:** Asking someone the time has no lasting effect. Asking them to water the plants does, so you can't just skip it.

### expression vs statement
**Meaning:** An expression is code that evaluates to a value, such as a + b. A statement performs an action or controls flow, such as a loop or declaration. Grammars treat them differently, and some languages make constructs like if an expression.
**Usage:** "You can't assign an if there, in this language it's a statement, not an expression."
**Related:** grammar, abstract syntax tree (AST), lvalue and rvalue, side effect
**Plain:** One kind of code gives you a value back, the other just tells the computer to do something.
**Simple:** 'Two plus three' has an answer. 'Close the window' is an order and has none.

### lvalue and rvalue
**Meaning:** In C and C++, an lvalue names an object with a location, such as a variable, while an rvalue is typically a temporary value. The compiler uses the category to decide what can be assigned, referenced or moved from.
**Usage:** "You can't take the address of that, it's an rvalue."
**Related:** expression vs statement, move semantics, reference, temporary object
**Plain:** Some values live in a named place you can come back to, others exist only for a moment.
**Simple:** A labeled jar on the shelf can be refilled. The spoonful you just scooped out has no place of its own.

### storage duration (static, automatic, dynamic)
**Meaning:** How long an object's memory lasts. Static objects live for the whole program, automatic ones until their block ends and dynamic ones until explicitly freed. C and C++ also have thread storage duration, and compilers place each kind accordingly.
**Usage:** "You're returning a pointer to something with automatic storage duration, it's gone after return."
**Related:** stack frame, heap allocation, dangling pointer, initialization (zero, static, dynamic initialization)
**Plain:** It describes how long a piece of data stays around before its space is given back.
**Simple:** A house number stays for good, a hotel room lasts until checkout, a rented locker until you return the key.

### initialization (zero, static, dynamic initialization)
**Meaning:** How objects get their first values. In C++, static-duration objects are zeroed or given constant values before any code runs, while those needing computation are initialized dynamically at startup, with no guaranteed order across translation units.
**Usage:** "The crash at startup is dynamic initialization order, that global uses another one too early."
**Related:** storage duration (static, automatic, dynamic), static initialization order fiasco, constexpr, BSS section
**Plain:** This is about setting starting values, some fixed before the program begins and others worked out as it starts.
**Simple:** Some shop shelves are stocked before opening, others only once the morning delivery arrives, and one may need the other.

### restrict keyword
**Meaning:** A C qualifier by which the programmer promises that an object accessed through one pointer is not also accessed through another in that scope, if it is modified. The compiler can then cache values and vectorize, and breaking the promise is undefined behavior.
**Usage:** "Add restrict to both pointers and the loop vectorizes."
**Related:** aliasing, auto-vectorization, undefined behavior (UB), const correctness
**Plain:** You promise the compiler that two arrows into memory never point at the same data, so it can take shortcuts.
**Simple:** Two painters are told their walls never overlap, so both can work without checking on each other.

### const correctness
**Meaning:** The habit of marking data, parameters and member functions const wherever they should not change, so the compiler rejects accidental writes. It documents intent, though in C and C++ it rarely lets the optimizer assume much about memory reached through pointers.
**Usage:** "Make the parameter const, then the compiler catches anyone who modifies it."
**Related:** type error (type mismatch), immutability, restrict keyword, compiler error (compile error)
**Plain:** You label things that must stay unchanged, and the compiler complains if code tries to change them.
**Simple:** A museum sign saying 'do not touch', with a guard who stops anyone who tries.

### header dependency hell (include explosion)
**Meaning:** A state where headers include many others, so each source file pulls in huge amounts of text and small edits trigger large rebuilds. Forward declarations, precompiled headers, modules and include cleanup reduce it.
**Usage:** "Touching that one header rebuilds nearly everything, we have an include explosion."
**Related:** forward declaration, precompiled header, build time (slow builds), -ftime-trace (ClangBuildAnalyzer)
**Plain:** Code files drag in so many other files that the computer spends ages reading, and one small change redoes much work.
**Simple:** To borrow one recipe you must take the whole cookbook, and every book that cookbook mentions.

### predefined macro (__FILE__, __LINE__, _WIN32)
**Meaning:** A macro the compiler or standard defines automatically, giving the current file or line, the language version or the target platform and compiler. Code uses them in logging and in platform checks.
**Usage:** "Wrap the Windows headers in a check for _WIN32."
**Related:** conditional compilation (#ifdef), macro (C preprocessor macro), target triple, assertion
**Plain:** These are built-in labels the compiler fills in, such as which file it is reading or which system it builds for.
**Simple:** A form that comes with today's date and office name already printed, so nobody has to write them in.

### conditional compilation (#ifdef)
**Meaning:** Preprocessor directives that include or drop code depending on which macros are defined. It selects platform code or features at build time, and excluded branches are not compiled, so they can rot unnoticed.
**Usage:** "The Linux branch under that #ifdef hasn't compiled in months and nobody noticed."
**Related:** predefined macro (__FILE__, __LINE__, _WIN32), macro (C preprocessor macro), preprocessor, build matrix (CI matrix)
**Plain:** Parts of the code are switched in or out before translation, depending on the settings.
**Simple:** A printed invitation with lines you cross out before copying, depending on whether guests come to dinner or only drinks.

### macro (C preprocessor macro)
**Meaning:** A name defined with #define that the preprocessor replaces with text before compilation, optionally with parameters. It knows nothing about types or scope, so missing parentheses or arguments evaluated twice cause surprising bugs.
**Usage:** "MAX is a macro, so i++ gets evaluated twice there."
**Related:** preprocessor, inline function, token pasting and stringizing (## and #), conditional compilation (#ifdef)
**Plain:** A macro is a shortcut that is swapped for its full text before the compiler reads the program.
**Simple:** Auto-replace on a phone turns 'omw' into a full sentence, without caring whether it fits the context.

### token pasting and stringizing (## and #)
**Meaning:** Two operators usable in C macro definitions. ## joins two tokens into one, such as building a function name, and # turns a macro argument into a string literal. Arguments used this way are not macro-expanded first, so an extra macro layer is often needed.
**Usage:** "Add a helper macro, otherwise # gives you the name of the constant, not its value."
**Related:** macro (C preprocessor macro), preprocessor, literal, identifier
**Plain:** These let a shortcut glue words together or turn what you typed into quoted text.
**Simple:** A label maker that can join 'room' and '12' into one word, or print exactly what you typed as a sign.

### freestanding vs hosted
**Meaning:** Two kinds of C and C++ environment. A hosted program has the full standard library and starts at main, a freestanding one, such as a kernel or firmware, is only guaranteed a small part of the library and defines its own startup.
**Usage:** "This is a freestanding build, so there's no printf unless we write it."
**Related:** freestanding flags (-nostdlib, -ffreestanding), standard library (stdlib), startup code, firmware
**Plain:** Some programs run on top of an operating system with all the usual helpers. Others run on bare hardware with very few.
**Simple:** Cooking in a fully fitted kitchen versus on a campfire with a single pot.

### freestanding flags (-nostdlib, -ffreestanding)
**Meaning:** -ffreestanding tells GCC or Clang not to assume a hosted library. -nostdlib stops linking the standard libraries and startup files. The compiler may still emit calls such as memcpy, which you then have to provide.
**Usage:** "With -nostdlib the link fails on memset, you need your own version."
**Related:** freestanding vs hosted, linker script, startup code, cross compiler
**Plain:** These options tell the compiler not to rely on the usual ready-made helpers, as needed for the most basic system software.
**Simple:** Ordering a bare frame without engine or seats because you intend to fit your own.

### compiler version
**Meaning:** The specific release of a compiler, which determines the supported language features, warnings, optimizations and bugs. Projects state a minimum or pin an exact one so that all builds behave alike.
**Usage:** "Check your compiler version, that syntax needs a newer release."
**Related:** compiler bug, toolchain, build container (Docker build image), works on my machine
**Plain:** Compilers are updated over time, and an older one may not understand newer code.
**Simple:** An old edition of a dictionary doesn't list new words, even though they are perfectly valid today.

### compiler bug
**Meaning:** A defect in the compiler that makes it reject valid code, crash or produce wrong machine code. Most suspected cases turn out to be errors in the program, so a small reproducing example is needed before reporting one.
**Usage:** "I reduced it to ten lines, and it really does look like a compiler bug."
**Related:** internal compiler error (ICE, compiler crash), undefined behavior (UB), test case reduction, compiler version
**Plain:** The translator itself has a mistake and turns correct code into something wrong. This is rare.
**Simple:** A calculator that gives a wrong sum is possible, but first check that you pressed the right keys.

### internal compiler error (ICE, compiler crash)
**Meaning:** A failure inside the compiler itself, such as a broken internal assertion or a crash, reported as an internal error instead of a normal diagnostic. Your code may be unusual, but the compiler is at fault. Reducing the input helps to work around and report it.
**Usage:** "The new release hits an ICE on our template code."
**Related:** compiler bug, compiler error (compile error), test case reduction, assertion
**Plain:** The translator program broke down while working, which is its own fault even if your code triggered it.
**Simple:** A photocopier jams on a certain page. The page may be odd, but the machine should not jam.

### compiler bootstrapping stages (stage 1, stage 2)
**Meaning:** The rounds used to build a compiler that is written in its own language. An existing compiler builds stage 1, stage 1 builds stage 2, and often a third round checks that the results match, which guards against miscompilation.
**Usage:** "The stage 2 and stage 3 binaries differ, so something is being miscompiled."
**Related:** bootstrapping, self-hosting compiler, host compiler, reproducible build
**Plain:** A new compiler is first built by an old one, then rebuilds itself to make sure it works properly.
**Simple:** A blacksmith uses borrowed tools to forge new ones, then uses the new tools to forge a second, cleaner set.

### TinyCC (tcc)
**Meaning:** A very small C compiler that compiles extremely fast and can run C source directly, almost like a script. It does little optimization, so its programs are usually slower than those from GCC or Clang.
**Usage:** "We use tcc to compile generated snippets on the fly."
**Related:** single-pass vs multi-pass compiler, just-in-time compilation, compiler optimization (code optimization), toy compiler (learning compiler)
**Plain:** TinyCC is a tiny, quick translator for the C language. It favors speed of building over speed of the result.
**Simple:** A quick sketch artist finishes in a minute, but a painter who takes a day gives a finer picture.

### Zig cc
**Meaning:** A command in the Zig toolchain that acts as a drop-in C and C++ compiler based on Clang. It ships with headers and C library support for many targets, which makes cross-compiling possible without installing separate toolchains.
**Usage:** "Set CC to zig cc and the ARM build just works from my laptop."
**Related:** cross compiler, target triple, make variables (CC, CXX, CFLAGS), sysroot
**Plain:** It is a single download that can make programs for many kinds of computers from C code.
**Simple:** A universal charger with all the plugs in the box, instead of hunting for a different one per device.

### MinGW-w64
**Meaning:** A set of headers, libraries and runtime files that lets GCC, and also Clang, build native Windows programs without a Unix emulation layer. It is often used to cross-compile Windows executables from Linux.
**Usage:** "We build the Windows release on Linux with MinGW-w64."
**Related:** cross compiler, Cygwin and MSYS2, MSVC, application binary interface (ABI)
**Plain:** It lets free compilers from the Unix world make ordinary Windows programs.
**Simple:** An adapter that lets a foreign workshop produce parts that fit your local machines exactly.

### Cygwin and MSYS2
**Meaning:** Unix-like environments on Windows with shells and package managers. Cygwin provides a POSIX compatibility layer its programs depend on. MSYS2 uses a similar layer for tools and offers MinGW-w64 toolchains that build native Windows programs.
**Usage:** "Run the configure script from an MSYS2 shell, cmd.exe won't handle it."
**Related:** MinGW-w64, ./configure && make && make install, POSIX, package manager
**Plain:** They give Windows the command tools that many programs expect from Linux-like systems when being built.
**Simple:** A corner of your home set up like a friend's kitchen, so their recipes work without changes.

### Xcode Command Line Tools
**Meaning:** A smaller Apple download with Clang, the linker, make, git and the macOS headers, usable without the full Xcode app. It is installed with xcode-select --install, and many other tools expect it.
**Usage:** "The install fails on your new Mac because the Command Line Tools are missing."
**Related:** build-essential, Xcode build settings (.xcconfig, xcodebuild), Visual Studio Build Tools, LLDB
**Plain:** This is Apple's basic package of developer programs for building software from the terminal.
**Simple:** A starter tool bag with the essentials, without buying the entire workshop.

### build-essential
**Meaning:** A metapackage on Debian and Ubuntu that pulls in GCC, G++, make and the basic C library development files. Installing it is the usual first step before compiling software or native extensions.
**Usage:** "apt install build-essential first, then try the pip install again."
**Related:** Xcode Command Line Tools, package manager, command not found (compiler not installed), toolchain
**Plain:** It is one install name that brings all the basic tools needed to turn code into programs on these Linux systems.
**Simple:** Ordering a baking starter kit instead of buying flour, yeast and tins one by one.

### rustc
**Meaning:** The Rust compiler. It compiles one crate at a time into libraries or executables, performs type and borrow checking and uses LLVM as its main backend. Most developers run it indirectly through Cargo.
**Usage:** "Cargo prints the full rustc command if you add the verbose flag."
**Related:** crate (crates.io), cargo check, Cargo profile (dev, release), LLVM
**Plain:** rustc is the translator that turns code written in the Rust language into programs.
**Simple:** Cargo is the site manager who organizes the job, and rustc is the worker who actually lays the bricks.

### javac
**Meaning:** The Java compiler in the JDK. It turns .java source files into .class files containing bytecode for the Java Virtual Machine, which later interprets it and compiles busy parts to machine code.
**Usage:** "javac is fine with it, the error only shows up at runtime."
**Related:** bytecode, Java Virtual Machine (JVM), just-in-time compilation, class file has wrong version (UnsupportedClassVersionError)
**Plain:** javac translates Java code into an in-between form that the Java system can run on many kinds of computers.
**Simple:** A composer's score is written into a standard notation that any trained orchestra anywhere can play.

### Emscripten (emcc)
**Meaning:** A toolchain that compiles C and C++ to WebAssembly using LLVM, with JavaScript glue code that emulates parts of the system such as files and graphics. Its compiler driver is called emcc.
**Usage:** "We compiled the old C library with emcc and now it runs in the browser."
**Related:** WebAssembly, cross compiler, LLVM, sandbox
**Plain:** It turns programs written in C or C++ into a form that web browsers can run.
**Simple:** Converting an old home video tape so it plays on today's phones.

### SWC
**Meaning:** A fast JavaScript and TypeScript compiler written in Rust. It transforms newer syntax, strips types and minifies, and is used inside other web build tools. It does not type-check TypeScript.
**Usage:** "SWC strips the types, but we still run tsc to check them."
**Related:** Babel, transpiler, minification, bundler loader and plugin
**Plain:** SWC quickly rewrites modern web code into a form browsers can use. It does not check it for type mistakes.
**Simple:** A fast typist who reformats your document but doesn't proofread the content.

### Babel
**Meaning:** A JavaScript compiler that rewrites newer syntax and extensions such as JSX into code that the chosen browsers or runtimes understand. Presets and plugins select the transformations, and polyfills cover missing library features.
**Usage:** "Add the React preset to Babel or the JSX won't compile."
**Related:** transpiler, SWC, polyfill, bundler loader and plugin
**Plain:** Babel rewrites new-style JavaScript into older style so that older software can still run it.
**Simple:** Rewriting a text full of new slang in plain words so that your grandparents understand it.

### nvcc and CUDA compilation
**Meaning:** nvcc is NVIDIA's compiler driver for CUDA. It splits a source file into CPU code, handed to a host compiler, and GPU code, compiled to PTX or machine code for specific GPU architectures, then combines both.
**Usage:** "nvcc rejects our host compiler version, check which ones this CUDA release supports."
**Related:** GPU code generation (NVPTX, AMDGPU, SPIR-V), host compiler, kernel, fat binary
**Plain:** This tool builds programs that run partly on the main processor and partly on the graphics chip.
**Simple:** A script is split so that a soloist gets their lines and the choir gets its parts, then both perform together.

### Triton compiler
**Meaning:** An open source language and compiler for writing GPU kernels in Python-like code. The programmer describes operations on blocks of data, and the compiler handles many low-level details such as memory movement within a block and instruction selection.
**Usage:** "Write the fused attention kernel in Triton before you drop down to CUDA."
**Related:** GPU code generation (NVPTX, AMDGPU, SPIR-V), nvcc and CUDA compilation, kernel fusion, domain-specific language (DSL) compiler
**Plain:** It lets people write fast programs for graphics chips in a style close to Python, with many hard details handled automatically.
**Simple:** You tell a moving crew which crates go where, and they decide how to lift and load each one.

### domain-specific language (DSL) compiler
**Meaning:** A compiler for a small language designed for one problem area, such as database queries, shaders or tensor math. Knowing the domain lets it check and optimize things a general compiler could not, often by targeting an existing backend.
**Usage:** "Our rules DSL compiles to LLVM IR, so we get the optimizer for free."
**Related:** intermediate representation (IR), code generation (codegen), MLIR, toy compiler (learning compiler)
**Plain:** It translates a special little language made for one kind of job into something the computer can run.
**Simple:** Knitting patterns have their own shorthand. Someone who knows knitting can spot mistakes a general translator would miss.

### decompiler
**Meaning:** A tool that reconstructs higher-level source from machine code or bytecode. Names, comments and structure lost in compilation cannot be fully recovered, so the output approximates behavior and is not the original source.
**Usage:** "The decompiler output is ugly, but it shows what that optimized function does."
**Related:** disassembler, reverse engineering, debug info (debug symbols), obfuscation
**Plain:** A decompiler tries to turn a finished program back into readable code. The result is a best guess.
**Simple:** Tasting a dish and writing down a recipe. You get close, but the cook's notes are gone.

### quine
**Meaning:** A program that prints exactly its own source code without reading its file. It usually stores a description of itself as data and prints that both as data and as code, a classic puzzle linked to compiler bootstrapping ideas.
**Usage:** "As a warm-up, try writing a quine in our new language."
**Related:** self-hosting compiler, bootstrapping, literal, source code (source file)
**Plain:** A quine is a program whose only output is its own text, written as a brain teaser.
**Simple:** A sentence that tells you to write down this very sentence, word for word.

### toy compiler (learning compiler)
**Meaning:** A small compiler written to learn how compilation works, usually for a tiny language. It goes through lexing, parsing, type checking and code generation, often emitting C, LLVM IR or simple assembly.
**Usage:** "I wrote a toy compiler over the weekend, it only does integers and if."
**Related:** lexing, parser, abstract syntax tree (AST), code generation (codegen)
**Plain:** It is a practice translator for a very small made-up language, built to understand how real ones work.
**Simple:** Building a model engine on the kitchen table to learn how a car engine works.

### language runtime (runtime environment)
**Meaning:** The support code a compiled program needs while running, such as startup, memory management, garbage collection, exceptions or a scheduler. It is linked into the binary or installed separately, and the compiler emits calls into it.
**Usage:** "The binary is bigger than you'd expect because the runtime is linked in."
**Related:** runtime library, garbage collection, standard library (stdlib), virtual machine
**Plain:** It is the background helper that has to be present while a program runs, taking care of chores for it.
**Simple:** Stage crew who move sets and handle lights during the play, without being actors in it.

### compiler optimization (code optimization)
**Meaning:** Transformations a compiler applies so a program runs faster or gets smaller while keeping its observable behavior as the language defines it. Levels such as -O0, -O2 and -Os choose how much effort and which trade-offs.
**Usage:** "Turn optimization on before you measure anything."
**Related:** function inlining, dead code elimination, optimization level, undefined behavior (UB)
**Plain:** The compiler rearranges and trims your program to make it quicker or smaller, without changing what it does.
**Simple:** Planning your errands so you pass each shop once gets the same shopping done with less walking.

### compiler phase vs pass
**Meaning:** A phase is a logical stage of compilation, such as lexing or type checking. A pass is one traversal of the program or its intermediate form. One pass may cover several phases, and one phase, such as optimization, usually runs many passes.
**Usage:** "Type checking is one phase, but we do it in two passes to allow forward references."
**Related:** single-pass vs multi-pass compiler, pass manager, intermediate representation (IR), compiler backend
**Plain:** A phase is a kind of job the compiler does. A pass is one trip through your program while doing jobs.
**Simple:** Washing and drying dishes are two jobs, and you can do both in one trip along the counter or in two.

### memory model (language memory model)
**Meaning:** The part of a language definition that says which values a thread may read when other threads write, and which reorderings the compiler and processor may make. Programs without data races get predictable results.
**Usage:** "It works on x86, but the language memory model doesn't allow it, so the compiler may break it."
**Related:** memory order (acquire, release, relaxed, seq_cst), atomics (atomic operations), data race, happens-before
**Plain:** It is the rulebook for when one part of a program running in parallel is sure to see what another part wrote.
**Simple:** Office rules say a notice counts as seen only once it is posted on the board, not while it sits on your desk.

### atomics (atomic operations)
**Meaning:** Operations on shared memory that other threads see as happening entirely or not at all, such as an atomic add or exchange. Compilers map them to special instructions and limit reordering around them according to the chosen memory order.
**Usage:** "Make the counter atomic, a plain increment loses updates."
**Related:** compare-and-swap (CAS loop, LL/SC), memory order (acquire, release, relaxed, seq_cst), volatile semantics, data race
**Plain:** These are changes to shared data that cannot be interrupted halfway, so no update gets lost.
**Simple:** A turnstile counts each person in one click. Two people can't share a click and count as one.

### memory order (acquire, release, relaxed, seq_cst)
**Meaning:** The argument of an atomic operation that states how surrounding reads and writes may be reordered. Release publishes earlier writes, acquire lets a reader see them, relaxed only guarantees atomicity and seq_cst, the default in C++, adds one global order.
**Usage:** "The flag is stored relaxed, so the reader may see it before the data. Use release and acquire."
**Related:** atomics (atomic operations), memory model (language memory model), memory barrier, happens-before
**Plain:** It is a setting that says how strictly the computer must keep steps in order when threads share data.
**Simple:** Seal the parcel before you announce it was sent, and open it only after hearing the announcement.

### multithreading (compiler view)
**Meaning:** For a compiler, code running on several threads may be optimized as if no data race happens. It can keep shared values in registers or move accesses unless atomics, locks or other synchronization forbid it.
**Usage:** "The worker never sees the stop flag because the compiler hoisted the read out of the loop."
**Related:** memory model (language memory model), atomics (atomic operations), data race, ThreadSanitizer
**Plain:** When a program does several things at once, the compiler needs to be told which data they share, or its shortcuts can break things.
**Simple:** A cook who reads the order list once at the start misses later changes unless told to look again.

### observable behavior
**Meaning:** The effects of a program that an optimizing compiler must preserve, such as accesses to volatile objects and the data and interactions that reach files or the screen. Everything else may be reordered or removed under the as-if rule.
**Usage:** "The loop has no observable behavior, so the benchmark got optimized away."
**Related:** as-if rule, side effect, volatile semantics, dead code elimination
**Plain:** The compiler may change how your program works inside, as long as what you can see from outside stays the same.
**Simple:** A caterer may cook in any order they like, as long as the right dishes reach the table as promised.
