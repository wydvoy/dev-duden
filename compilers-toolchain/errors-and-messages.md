# Compiler errors and messages

Common compiler, linker and build messages and what they mean.

### compiler error (compile error)
**Meaning:** A diagnostic saying the compiler cannot translate the code, such as a syntax or type violation. No usable output is produced for that file until it is fixed. The message names a location, which may be just after the real mistake.
**Usage:** "Fix the first compiler error and rebuild, the rest may disappear."
**Related:** compiler warning, syntax error, type error (type mismatch), cascading errors
**Plain:** The translator found something in your code it cannot accept, and no program is made until you fix it.
**Simple:** A form is returned unprocessed because a required field is filled in wrong.

### compiler warning
**Meaning:** A diagnostic about code that is legal enough to compile but likely wrong or risky, such as an unused value or a suspicious conversion. Flags choose which warnings appear, and -Werror turns them into errors.
**Usage:** "We build with warnings as errors, so clean that up before merging."
**Related:** compiler error (compile error), static analysis, unused variable warning, linter
**Plain:** The compiler builds the program but points out something that looks like a mistake.
**Simple:** A car beeps that a door is not fully closed. It will still drive, but you'd better check.

### syntax error
**Meaning:** A mistake in source code that breaks the language's grammar, for example a missing bracket. The parser reports where it got stuck, which can be later than the actual mistake, and may guess to continue.
**Usage:** "Syntax error on line 40, but the missing brace is probably further up."
**Related:** parser, grammar, expected ';' before token, cascading errors
**Plain:** The code breaks the writing rules of the programming language, so the computer can't make sense of it.
**Simple:** A sentence with a bracket that opens and never closes leaves the reader waiting for the end.

### type error (type mismatch)
**Meaning:** A diagnostic that a value's type does not fit how it is used, such as passing text where a number is required. The message usually states the expected and the found type, and the type checker reports it before the program runs.
**Usage:** "It's a type mismatch, the function returns an option and you're treating it as a value."
**Related:** type checking, type inference, implicit conversion, compiler error (compile error)
**Plain:** You used one kind of data where another kind is needed, and the compiler noticed.
**Simple:** A vending machine that takes coins rejects a button, even though both are small and round.

### expected ';' before token
**Meaning:** A C and C++ parser message that a semicolon was needed before the next piece of code. The fix is usually at the end of the previous line, or after a class or struct definition in a header.
**Usage:** "It points at the return, but you forgot the semicolon after the struct."
**Related:** syntax error, parser, cascading errors, header file (.h, .hpp)
**Plain:** The compiler wanted the mark that ends a statement and found the next word instead.
**Simple:** You only notice that a period is missing when the next sentence suddenly begins.

### undeclared identifier (was not declared in this scope)
**Meaning:** The compiler met a name it has no declaration for at that point. Typical causes are a typo, a missing include or import, a wrong namespace or using a variable outside the block that declares it.
**Usage:** "string was not declared in this scope, you're missing the std prefix."
**Related:** identifier, scope, include directive (#include), symbol table
**Plain:** You used a name the compiler has not been introduced to yet, or not in this part of the code.
**Simple:** Telling a new colleague to 'ask Sam' when they have no idea who Sam is.

### implicit declaration of function
**Meaning:** A C diagnostic for calling a function with no visible declaration, usually because a header is missing. Old C assumed it returned int, which could corrupt results, and modern compilers often treat it as an error.
**Usage:** "Include the header, that implicit declaration breaks with the new compiler."
**Related:** header file (.h, .hpp), function prototype, undeclared identifier (was not declared in this scope), linker
**Plain:** The code uses a function before telling the compiler what it looks like.
**Simple:** Ordering a spare part by name only and assuming it takes standard screws, without ever checking its description.

### No such file or directory (missing header)
**Meaning:** A compiler error that an included header was not found in any search path. The library's development package may be missing, the name's case may be wrong or an include path flag such as -I is absent.
**Usage:** "zlib.h: No such file or directory, install the zlib development package."
**Related:** include directive (#include), header file (.h, .hpp), CMake Error: could not find package, sysroot
**Plain:** The compiler was told to read a file and could not find it in the places it looks.
**Simple:** A recipe says 'see the sauce card', but that card isn't in the box you searched.

### incompatible pointer type
**Meaning:** A C diagnostic that a pointer to one type was used where a pointer to a different type is expected, such as passing int** for int*. It often means a real bug, and newer GCC releases treat it as an error by default.
**Usage:** "You're passing the address of the pointer, hence the incompatible pointer type."
**Related:** type error (type mismatch), implicit conversion, undefined behavior (UB), compiler warning
**Plain:** The code hands over the address of one kind of data where the address of another kind is expected.
**Simple:** Giving the piano tuner the address of a garage. It is a valid address, but there's no piano there.

### no matching function for call
**Meaning:** A C++ error saying no overload or template of that name accepts the given argument types or count. The notes below list each candidate and why it was rejected.
**Usage:** "Read the candidate notes, the second argument is const and the function wants non-const."
**Related:** overload resolution, template argument deduction, type error (type mismatch), template error wall (template backtrace)
**Plain:** There is a function with that name, but none that takes what you gave it.
**Simple:** The shop sells batteries, just not one that fits your device in that size.

### ambiguous call (ambiguous overload)
**Meaning:** A compile error where two or more overloads match a call equally well, so the compiler refuses to pick. An explicit cast, a more specific signature or a qualified name resolves it.
**Usage:** "Passing zero there is ambiguous between the long and the pointer version."
**Related:** overload resolution, implicit conversion, no matching function for call, type error (type mismatch)
**Plain:** More than one function fits your request equally well, and the compiler will not guess.
**Simple:** You call 'Alex!' in a room with two people named Alex, and neither knows who you mean.

### redefinition error
**Meaning:** The compiler found the same name defined twice within one translation unit, often a header without include guards being pulled in twice, or two declarations that clash.
**Usage:** "Add pragma once to that header and the redefinition goes away."
**Related:** include guard, one definition rule, translation unit, LNK2005 (already defined)
**Plain:** Something was defined two times in the same place, and the compiler doesn't know which one counts.
**Simple:** A contact list with two different entries under exactly the same label.

### incomplete type error
**Meaning:** An error for using a type that has only been declared, where its full definition is needed, for example to create an object or access a member. Include the defining header or move the code to where it is complete.
**Usage:** "You only forward declared it, include the header in the source file."
**Related:** forward declaration, header file (.h, .hpp), opaque pointer, circular dependency (dependency cycle)
**Plain:** The compiler knows something exists but not what it consists of, so it cannot work with its parts.
**Simple:** You've heard there is a toolbox, but without opening it you can't be asked to hand over the hammer.

### undefined reference to main
**Meaning:** A linker error saying the program has no entry function. The file with main was not linked, main is misspelled or a library was built as if it were a program.
**Usage:** "You're linking a library as an executable, that's why main is missing."
**Related:** linker, entry point, add_executable and add_library, startup code
**Plain:** The computer can't find the place where the program is supposed to start.
**Simple:** A board game with all its pieces but no start square.

### undefined reference to vtable
**Meaning:** A linker error in C++ that a class's table of virtual functions was never generated. Usually the first non-inline virtual function, often the destructor, is declared but not defined, or its source file is not linked.
**Usage:** "Define the virtual destructor and the vtable error disappears."
**Related:** virtual method table, linker, LNK2019 and LNK2001 (unresolved external symbol), key function
**Plain:** A class promised some functions that were never actually written, so a needed lookup table is missing.
**Simple:** A book's index was to be printed with the last chapter. That chapter was never written, so there is no index.

### LNK2019 and LNK2001 (unresolved external symbol)
**Meaning:** Microsoft linker errors for a symbol that is referenced but not defined in any input. Check for a missing .lib or object file, a declaration without definition, a name mangling mismatch between C and C++ or the wrong architecture.
**Usage:** "LNK2019 for that C function, wrap the header in extern C."
**Related:** linker, symbol, name mangling, LNK2005 (already defined)
**Plain:** The Windows tool that joins program pieces can't find something that one piece asks for.
**Simple:** Instructions say 'attach part F', and there is no part F in any of the bags.

### LNK2005 (already defined)
**Meaning:** A Microsoft linker error that one symbol is defined in more than one object file or library. A typical cause is a variable or non-inline function defined in a header, or mixing runtime library variants.
**Usage:** "Make it inline or move the definition out of the header to fix LNK2005."
**Related:** one definition rule, linker, redefinition error, header file (.h, .hpp)
**Plain:** Two pieces of the program both claim to be the same thing, and the joining tool can't choose.
**Simple:** Two people hand in a seating card for seat 14, and only one can have it.

### cannot find -lfoo
**Meaning:** A Unix linker error that no file matching libfoo was found for the -lfoo option. The development package may be missing, or the library sits in a folder that needs to be added with -L.
**Usage:** "cannot find -lssl, install the OpenSSL development package."
**Related:** linker, static library, shared library, DSO missing from command line
**Plain:** The tool that joins the program together was asked for a code library it cannot locate.
**Simple:** You send someone for the blue binder, and it is not on any shelf they were told to check.

### cannot open shared object file
**Meaning:** A dynamic loader error at program start: a required .so library is not found. It may not be installed or may be outside the search paths, which rpath, LD_LIBRARY_PATH or the ldconfig cache control. ldd shows what is missing.
**Usage:** "It builds but dies on start, run ldd and see which library isn't found."
**Related:** shared library, dynamic loader, rpath, LD_LIBRARY_PATH
**Plain:** The program is installed, but a shared piece it needs to start is missing or in an unknown place.
**Simple:** A lamp that needs a separate power adapter won't switch on when the adapter is in another room.

### symbol lookup error
**Meaning:** A dynamic loader failure where a library was loaded but does not contain a symbol the program or another library needs. It usually means an older or different version is picked up than the one used at build time.
**Usage:** "Symbol lookup error means we're loading the old libfoo from /usr/local."
**Related:** shared library, symbol versioning, application binary interface (ABI), cannot open shared object file
**Plain:** The program found the shared piece it needs, but that copy lacks a part it expects.
**Simple:** You borrow the right cookbook in an old edition, and the recipe you need isn't in it yet.

### version GLIBC not found
**Meaning:** A loader error that a binary requires newer GNU C library symbol versions than the system provides, because it was built on a newer distribution. Build on the oldest system you support or in a matching container or sysroot.
**Usage:** "Build the release in an older container, users get GLIBC not found."
**Related:** glibc, symbol versioning, build container (Docker build image), static linking
**Plain:** The program was made on a newer Linux system and expects things an older one doesn't have.
**Simple:** A new charger standard: a phone accessory made this year may not work with a much older phone.

### DSO missing from command line
**Meaning:** A GNU linker error: your code uses a symbol from a shared library that was only pulled in indirectly by another library. List that library explicitly with its own -l option. DSO means dynamic shared object.
**Usage:** "Add -ldl yourself, relying on the other library to bring it in no longer works."
**Related:** linker, shared library, cannot find -lfoo, transitive dependency
**Plain:** Your program uses a code library directly but only asked for it through someone else.
**Simple:** You can't count on your friend's friend bringing the corkscrew. Put it on your own list.

### relocation truncated to fit
**Meaning:** A linker error that a final address or offset does not fit in the bits the instruction provides, because code or data ended up too far apart. Remedies include a different code model, restructuring large static data or fixing the linker script.
**Usage:** "That huge static array gives relocation truncated to fit, allocate it at runtime."
**Related:** relocation, code model, linker script, immediate (immediate operand)
**Plain:** The program grew so that one part is too far from another for the short way of pointing to it.
**Simple:** A form has room for a four-digit house number, and yours has five digits.

### recompile with -fPIC
**Meaning:** A linker message that an object file was not built as position-independent code and so cannot go into a shared library. Rebuild that object or static library with -fPIC.
**Usage:** "The static lib needs recompiling with -fPIC before we can put it in the .so."
**Related:** position-independent code, shared library, relocation, static library
**Plain:** Some code was built assuming a fixed place in memory, but shared code must work wherever it is loaded.
**Simple:** Directions saying 'go to number 40' fail after a move. 'Two doors down from here' still works.

### file format not recognized (wrong architecture)
**Meaning:** A linker or binary tool error that an input is not in the expected format. It is often an object built for another processor or operating system, a leftover from a cross build, or a file that is not an object at all.
**Usage:** "Clean the tree, those are leftover ARM objects from yesterday's cross build."
**Related:** relocatable object, target triple, make clean (clean target), ELF
**Plain:** The tool was given a file of a kind it cannot read, often one made for a different type of computer.
**Simple:** Trying to play a vinyl record in a CD player.

### Exec format error
**Meaning:** An operating system error when asked to run a file it cannot execute, often a binary for another processor architecture or a script without a proper first line. It is common when container images are built on one architecture and run on another.
**Usage:** "Exec format error in the pod, we built the image for ARM and the nodes are x86."
**Related:** target triple, cross compiler, shebang, build container (Docker build image)
**Plain:** The computer was asked to start a program that is not made for its kind of processor.
**Simple:** Putting diesel-engine instructions into an electric car: it cannot follow them at all.

### missing separator (Makefile)
**Meaning:** A make parse error, most often caused by a recipe line indented with spaces where make requires a tab. It can also come from a malformed rule or directive on that line.
**Usage:** "Your editor turned the tab into spaces, hence missing separator."
**Related:** Makefile, recipe, syntax error, EditorConfig
**Plain:** The build instructions have the wrong kind of blank space at the start of a line.
**Simple:** A form scanner only accepts a ticked box, and you circled it. It looks close enough to people, not to the machine.

### No rule to make target
**Meaning:** A make error that a needed file does not exist and no rule says how to create it. Common causes are a misspelled or moved source file, stale dependency files or running make in the wrong folder.
**Usage:** "You renamed the header, so the old dependency file gives no rule to make target."
**Related:** Makefile, dependency graph, make clean (clean target), Nothing to be done (up to date)
**Plain:** The build tool needs a file that isn't there and has no instructions for making it.
**Simple:** A recipe needs homemade stock, you have none, and no page says how to make it.

### Nothing to be done (up to date)
**Meaning:** A make message that it considers the requested target already current, based on file modification times. If you expected a rebuild, a dependency may be missing from the rules, or the target is not what you think.
**Usage:** "I changed the header and make says nothing to be done, the dependency isn't listed."
**Related:** incremental build, Makefile, clock skew detected, make clean (clean target)
**Plain:** The build tool sees no changes it knows about, so it does no work.
**Simple:** A gardener skips the flowerbed because their list doesn't say anything was planted there since the last visit.

### CMake Error: could not find package
**Meaning:** A configure failure where find_package cannot locate a required dependency's configuration or find module. Install its development files, or point CMake to them with CMAKE_PREFIX_PATH or the package's directory variable.
**Usage:** "CMake can't find the package, set CMAKE_PREFIX_PATH to where you installed it."
**Related:** CMakeLists.txt, CMakeCache.txt (CMake cache variables), pkg-config, No such file or directory (missing header)
**Plain:** While preparing the build, the tool can't locate a piece of outside code the project needs.
**Simple:** Before assembly starts, you check the box and find a listed tool you don't own or can't locate.

### command not found (compiler not installed)
**Meaning:** A shell message that a program such as gcc or make cannot be found. Either it is not installed or its folder is not on PATH, which often happens in fresh containers and on new machines.
**Usage:** "gcc: command not found, the slim image doesn't ship a compiler."
**Related:** PATH (compiler lookup), build-essential, Xcode Command Line Tools, toolchain
**Plain:** You typed the name of a tool the computer doesn't have or doesn't know where to find.
**Simple:** Asking for the drill in a house that has none, or where nobody knows which cupboard it's in.

### unused variable warning
**Meaning:** A warning that a variable is declared or assigned but its value is never read. It may be harmless leftover code or a sign that the wrong variable is used somewhere.
**Usage:** "That unused variable warning found a real bug, we return the old total."
**Related:** compiler warning, dead code elimination, dead code warning (unreachable code), linter
**Plain:** You created a named value and never used it, which might be a slip.
**Simple:** After assembling a shelf, one screw is left over. Maybe it's spare, maybe it was meant to go somewhere.

### maybe-uninitialized warning
**Meaning:** A GCC warning that on some path a variable might be read before receiving a value. It depends on the optimizer's analysis, so it can differ between optimization levels and sometimes be a false alarm.
**Usage:** "Initialize it at declaration, the warning shows only in optimized builds."
**Related:** compiler warning, undefined behavior (UB), data-flow analysis, MemorySanitizer
**Plain:** The compiler suspects a value could be used before anyone set it.
**Simple:** A note says 'add the amount in the envelope', and on some days nobody put money in it.

### implicit fallthrough warning
**Meaning:** A warning that one switch case runs on into the next without break or a marker saying it is intended. Mark deliberate cases with the fallthrough attribute, and add the missing break otherwise.
**Usage:** "Either add the break or annotate it, the build treats fallthrough as an error."
**Related:** switch statement, compiler warning, attribute, jump table
**Plain:** One branch of a choice accidentally continues into the next one unless you say you meant it.
**Simple:** Ordering menu option one and also receiving option two, because nothing marked where one ends.

### signed/unsigned comparison warning
**Meaning:** A warning for comparing a signed and an unsigned integer. In C and C++ the signed value may be converted to unsigned, so -1 can compare as a very large number. Use matching types or check the sign first.
**Usage:** "That signed and unsigned comparison is why a negative index passed the bounds check."
**Related:** integer overflow, implicit conversion, compiler warning, size_t
**Plain:** Comparing a number that can be negative with one that can't may give a surprising answer.
**Simple:** On a clock that cannot show negative time, one minute before midnight looks like a very late hour.

### format string warning (-Wformat)
**Meaning:** A warning that the placeholders in a printf or scanf style string do not match the argument types or count. The mismatch is undefined behavior, and GCC and Clang can check your own logging functions with the format attribute.
**Usage:** "-Wformat says you print a size_t with %d, use %zu."
**Related:** variadic function (varargs), compiler warning, undefined behavior (UB), attribute
**Plain:** The text template says one kind of value goes in a gap, but the code supplies another kind.
**Simple:** A form's blank is labeled 'date', and someone hands you a phone number to write there.

### deprecated warning
**Meaning:** A warning that code uses a function, type or option its authors have marked as outdated. It still works for now, but may be removed later, and the message often names the replacement.
**Usage:** "Fix the deprecation warnings before the upgrade turns them into errors."
**Related:** deprecation, attribute, compiler warning, semantic versioning (SemVer)
**Plain:** The feature you use is being retired, so you should switch to the newer one.
**Simple:** A road sign says the old bridge will close someday, so learn the new route now.

### dead code warning (unreachable code)
**Meaning:** A warning that some code can never run or is never used, such as statements after return or an uncalled private function. It often points to a logic mistake or leftover code.
**Usage:** "The compiler says that branch is unreachable, the condition above is always true."
**Related:** dead code elimination, control-flow graph, compiler warning, unused variable warning
**Plain:** Part of the program can never be reached, which suggests something is wrong or left over.
**Simple:** A sign placed behind a locked door with no key will never be read.

### segmentation fault (segfault, SIGSEGV)
**Meaning:** A crash where the operating system stops a program for accessing memory it may not, such as through a null or dangling pointer or past an array. Debuggers and AddressSanitizer help locate the faulty access.
**Usage:** "It segfaults only at -O2, run it with AddressSanitizer."
**Related:** undefined behavior (UB), core dump (crash dump), AddressSanitizer, null pointer dereference
**Plain:** The program reached into memory it wasn't allowed to touch, and the system shut it down.
**Simple:** Trying your key in a stranger's door sets off the alarm and security removes you.

### illegal instruction (SIGILL)
**Meaning:** A crash when the processor meets an instruction it cannot execute. Common causes are code built for newer CPU features than the machine has, a deliberate trap inserted by the compiler or corrupted code pointers.
**Usage:** "SIGILL on the old server, the build used AVX-512."
**Related:** -mtune and -mcpu, SSE, AVX and AVX-512, segmentation fault (segfault, SIGSEGV), trap instruction
**Plain:** The program gave the processor a command it does not know, and it stopped.
**Simple:** A washing machine is asked to run a drying program it was never built with.

### stack overflow
**Meaning:** A crash from using more call stack than the thread has, usually through endless or very deep recursion or huge local arrays. It often appears as a segmentation fault, with thousands of repeated frames in the trace.
**Usage:** "The parser hits a stack overflow on deeply nested input."
**Related:** call stack (stack frames view), recursion, tail call optimization, stack probing (__chkstk, stack clash protection)
**Plain:** The program piled up too many unfinished tasks and ran out of room to keep track of them.
**Simple:** A pile of plates grows with each one added and none removed, until it hits the ceiling.

### fatal error vs error
**Meaning:** A compiler normally keeps checking after an error to report more problems, but a fatal error stops it immediately because it cannot continue sensibly, for example when an included file is missing.
**Usage:** "It's a fatal error, so there may be more problems hiding behind it."
**Related:** compiler error (compile error), cascading errors, No such file or directory (missing header), compiler warning
**Plain:** Some mistakes let the compiler carry on looking for others. A fatal one makes it give up right away.
**Simple:** A teacher marks a spelling slip and reads on, but stops completely if the second half of the essay is missing.

### cascading errors
**Meaning:** A flood of messages caused by one early mistake, because the compiler's recovery misreads the code that follows. Fix the first reported error and rebuild before reading the rest.
**Usage:** "Two hundred errors, but it's just cascading from one missing brace."
**Related:** syntax error, error recovery, fatal error vs error, template error wall (template backtrace)
**Plain:** One small mistake confuses the compiler so much that it reports many more that aren't real.
**Simple:** Button a shirt wrong at the top, and every button below looks wrong too.

### template error wall (template backtrace)
**Meaning:** The very long output C++ compilers produce when an error occurs deep inside nested templates, listing each instantiation step. Look for the first error line and the step in your own code. C++20 concepts can make messages shorter.
**Usage:** "Scroll past the template backtrace to the first line that mentions our file."
**Related:** template instantiation, concepts, no matching function for call, cascading errors
**Plain:** One mistake in a certain style of C++ code produces pages of messages showing every layer it passed through.
**Simple:** A returned parcel covered in forwarding stickers, where only the first and last tell you what went wrong.

### error code (diagnostic code)
**Meaning:** A short identifier attached to a compiler message, such as E0382 from rustc or C2065 from MSVC. It stays more stable than the wording, so you can search documentation or configure that specific diagnostic.
**Usage:** "Run rustc --explain with the error code for a longer description."
**Related:** compiler error (compile error), compiler warning, fix-it hint, caret diagnostic
**Plain:** Each kind of compiler message has a short number or code you can look up.
**Simple:** A code on a washing machine's display lets you find the exact problem in the manual.

### fix-it hint
**Meaning:** A machine-readable suggestion attached to a diagnostic, showing what text to insert, remove or replace. Editors can apply it with one click, but it is a guess and should be checked.
**Usage:** "Clang's fix-it swaps the dot for an arrow, just accept it."
**Related:** caret diagnostic, compiler error (compile error), language server, clang-tidy
**Plain:** Besides naming the problem, the compiler proposes the exact change that might fix it.
**Simple:** A spell checker underlines a word and offers the correction, which you still need to read.

### caret diagnostic
**Meaning:** A compiler message that prints the offending source line with a ^ under the exact column, often with underlines for related parts. It relies on precise source locations kept from lexing onward.
**Usage:** "Look where the caret points, it's the second argument that's wrong."
**Related:** fix-it hint, compiler error (compile error), source location, lexeme
**Plain:** The error message shows your line and points with a small arrow at the spot with the problem.
**Simple:** Someone returns your letter with a finger on the exact word they couldn't read.

### borrow of moved value (E0382)
**Meaning:** A Rust compile error for using a value after its ownership was moved elsewhere, for instance into a function or another variable. Pass a reference, clone the value or restructure so the later use is not needed.
**Usage:** "E0382 again, pass a reference instead of handing the vector over."
**Related:** ownership, borrow checker, move semantics, cannot borrow as mutable more than once (E0499)
**Plain:** You gave something away and then tried to use it as if you still had it.
**Simple:** You handed your only ticket to a friend and then tried to enter with it yourself.

### cannot borrow as mutable more than once (E0499)
**Meaning:** A Rust compile error when a second mutable reference to the same data is created while the first is still in use. End the first borrow sooner or split the data into separate parts.
**Usage:** "E0499 here, grab the index first and borrow the element afterwards."
**Related:** borrow checker, mutable reference, ownership, borrowed value does not live long enough (E0597)
**Plain:** Rust allows only one part of the code at a time to have the right to change something.
**Simple:** A single pen for a guest book: a second person can't write until the first puts it down.

### borrowed value does not live long enough (E0597)
**Meaning:** A Rust compile error where a reference would still be used after the data it points to has been dropped. Keep the owner alive longer, return an owned value or narrow the reference's use.
**Usage:** "The temporary string dies at the end of the block, that's your E0597."
**Related:** lifetime, borrow checker, dangling pointer, borrow of moved value (E0382)
**Plain:** The code keeps pointing at something after it has already been thrown away.
**Simple:** Keeping the claim ticket for a coat rack that will be removed before you come back.

### class file has wrong version (UnsupportedClassVersionError)
**Meaning:** A Java failure where a class was compiled for a newer Java release than the runtime or compiler reading it supports. Use a newer JDK to run it, or compile with --release set to the older target.
**Usage:** "Set --release in the build, the server still runs an older JVM."
**Related:** javac, bytecode, Java Virtual Machine (JVM), target triple
**Plain:** The program was prepared for a newer version of Java than the one trying to run it.
**Simple:** A film in a new format won't play on an older player, though the film itself is fine.

### module not found (bundler error)
**Meaning:** A bundler error that an import path cannot be resolved to a file or installed package. Check the spelling and letter case, whether dependencies are installed and how aliases and extensions are configured.
**Usage:** "Module not found only on CI, the file name differs in capital letters."
**Related:** module resolution, node_modules, Webpack, package.json
**Plain:** The tool packing your website can't locate a file or package your code asks for.
**Simple:** A playlist points to a song that was renamed, so the player skips it with an error.

### out of memory during build (killed compiler)
**Meaning:** A build failure where the compiler or linker needs more memory than is available and the system kills it, often with only a short 'Killed' message. Lower the number of parallel jobs, add memory or reduce link-time work.
**Usage:** "The runner kills cc1plus, drop to make -j2."
**Related:** make -j (parallel jobs), link-time optimization, build agent (build machine, CI runner), OOM killer
**Plain:** Building the program needed more working memory than the computer had, so the system stopped it.
**Simple:** Too many cooks spread their ingredients on one small table until someone has to be sent out.

### clock skew detected
**Meaning:** A make warning that some file's modification time is in the future compared with the current clock, common with network drives, virtual machines or copied archives. Rebuilds may then be skipped or repeated wrongly.
**Usage:** "Sync the clock on that VM, make keeps warning about clock skew."
**Related:** incremental build, Nothing to be done (up to date), make clean (clean target), NTP
**Plain:** The dates on some files are ahead of the computer's clock, which confuses the tool that checks what changed.
**Simple:** A milk carton dated next week as 'opened' makes it impossible to judge which is freshest.

### symbol not found for architecture (ld: arm64)
**Meaning:** Apple's linker error that a referenced symbol has no definition for the processor being built, printed as 'Undefined symbols for architecture arm64'. A library may be missing or built only for another architecture.
**Usage:** "That library has no arm64 slice, so the linker can't find the symbol."
**Related:** linker, universal binary, LNK2019 and LNK2001 (unresolved external symbol), Rosetta 2 (binary translation)
**Plain:** While building for a certain Apple processor, a needed piece can't be found in a form made for that chip.
**Simple:** You have the spare part, but only in the size for last year's model.
