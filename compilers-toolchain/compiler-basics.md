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
