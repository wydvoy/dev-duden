# Languages

The major programming languages and what they are used for.

### C (C language)
**Meaning:** A compiled, statically typed systems programming language from the early 1970s, with manual memory management and direct pointer access. Most operating system kernels, embedded firmware and language runtimes are written in C, and its ABI is the common interop layer.
**Usage:** "The library exposes a C API so any language can call it."
**Related:** C++, pointer, undefined behavior, C ABI
**Plain:** An older, very widely used programming language that gives programmers close control of the computer's memory. Much of the software that runs computers themselves is written in it.
**Simple:** C is like a manual car: more control and speed, but stalling or crashing is entirely up to the driver.

### C++ (cpp)
**Meaning:** A compiled systems language extending C with classes, templates, RAII and a large standard library, while keeping low-level control and zero-cost abstractions. Widely used for games, browsers, databases and performance-critical software.
**Usage:** "The engine core is C++, gameplay scripting sits on top in a higher-level language."
**Related:** C, RAII, templates, undefined behavior
**Plain:** A fast programming language built on C that adds ways to organize big programs. It is common in games, browsers and other speed-critical software.
**Simple:** If C is a basic toolbox, C++ is the same toolbox plus power tools and organizers, still sharp enough to cut you.

### Java
**Meaning:** A statically typed, class-based language compiled to bytecode that runs on the Java Virtual Machine (JVM), with garbage collection and a large ecosystem. Common for enterprise back ends, big data systems and historically Android apps.
**Usage:** "The billing service is Java on the JVM, so heap tuning matters."
**Related:** JVM, bytecode, garbage collection, Kotlin
**Plain:** A popular programming language whose programs run on a helper layer called a virtual machine, so the same program works on many kinds of computers.
**Simple:** Like a recipe written for a standard kitchen: any kitchen with that setup can cook it the same way.

### JavaScript (JS, ECMAScript)
**Meaning:** A dynamically typed, prototype-based language standardized as ECMAScript, built into every web browser and also run on servers through runtimes such as Node.js. It uses an event loop with async functions and promises.
**Usage:** "Ship less JavaScript on the landing page; it's blocking first render."
**Related:** TypeScript, Node.js, event loop, DOM
**Plain:** The programming language web browsers run to make pages interactive, such as menus, forms and live updates. It can also run on servers.
**Simple:** When a web page updates your cart count without reloading, JavaScript did that.

### Python
**Meaning:** A dynamically typed, interpreted language with readable indentation-based syntax and a very large package ecosystem. Widely used for scripting, automation, web back ends, data science and machine learning.
**Usage:** "Prototype it in Python first; we can move the hot loop to native code later."
**Related:** pip, NumPy, interpreter, virtual environment
**Plain:** A popular programming language known for being easy to read. People use it for automating tasks, analyzing data and building websites and AI tools.
**Simple:** Python reads almost like instructions on a sticky note, so beginners and scientists both pick it up quickly.

### Rust
**Meaning:** A compiled systems language that guarantees memory and thread safety in safe code without a garbage collector, using ownership, borrowing and lifetimes checked at compile time. Its toolchain includes the cargo build tool and package manager.
**Usage:** "We rewrote the parser in Rust and the fuzzing crashes went away."
**Related:** borrow checker, ownership, memory safety, cargo
**Plain:** A fast programming language whose compiler refuses to build code that could misuse memory, preventing a big class of crashes and security bugs.
**Simple:** Like a strict librarian who won't let two people edit the same page at once, so no one's work gets scribbled over.

### TypeScript (TS)
**Meaning:** A superset of JavaScript that adds optional static types, interfaces and generics, checked by a compiler that emits plain JavaScript. Types are erased at runtime, so they catch errors only at build and edit time.
**Usage:** "Turn on strict mode in TypeScript; half these bugs are undefined being passed around."
**Related:** JavaScript, type annotation, static typing, type inference
**Plain:** JavaScript with extra labels saying what kind of data each thing holds, so mistakes are caught before the code runs. It is converted to normal JavaScript to run.
**Simple:** Like labeling moving boxes "plates" or "books" so nobody stacks books on the fragile box by mistake.

### Go (Golang)
**Meaning:** A compiled, statically typed, garbage-collected language created at Google, known for simple syntax, fast builds, single static binaries and built-in concurrency through goroutines and channels. It is widely used for network services, cloud tooling and command-line programs.
**Usage:** "We rewrote the proxy in Go so it ships as one binary with no runtime to install."
**Related:** goroutine (goroutine), channel, garbage collection (GC), static typing
**Plain:** A programming language designed to be simple to read and quick to build, popular for internet servers and tools that run in the cloud.
**Simple:** Like a sturdy, no-frills kitchen knife: not fancy, but easy to learn and reliable for most everyday cutting.

### Haskell
**Meaning:** A statically typed, purely functional programming language with lazy evaluation, type inference and type classes. Side effects are tracked in the type system through monads, which makes it influential in language research and used for compilers, finance and verification-heavy tools.
**Usage:** "The parser is in Haskell, so the type checker catches most mistakes before tests even run."
**Related:** functional programming (FP), lazy evaluation (lazy evaluation), monad (monad), type class
**Plain:** A programming language built around math-like functions that never change data in place. Its strict checks catch many mistakes before the program runs.
**Simple:** Like a recipe card that only lists ingredients and steps, never scribbles on the ingredients, so the same card always gives the same cake.

### Lisp (Lisp family, Scheme, Clojure)
**Meaning:** A family of languages, dating from 1958, whose code is written as nested parenthesized lists called s-expressions. Because code is data, Lisps have powerful macros; well-known dialects include Common Lisp, Scheme, Racket and Clojure.
**Usage:** "Clojure gives us a Lisp on the JVM, so we keep macros and still use Java libraries."
**Related:** homoiconicity (code as data), s-expression, functional programming (FP)
**Plain:** One of the oldest families of programming languages, recognizable by its many parentheses. Programs are written in the same list format as the data they handle.
**Simple:** Like a set of nesting boxes where both the instructions and the things they work on are packed in the same kind of box.

### Zig
**Meaning:** A low-level, compiled systems language aimed at replacing C, with manual memory management, no hidden control flow or allocations, compile-time code execution via comptime, and a toolchain that can also build and cross-compile C code.
**Usage:** "We use zig cc as a drop-in cross-compiler even for the parts still written in C."
**Related:** C (C language), comptime, cross-compilation, manual memory management
**Plain:** A newer programming language for writing fast, low-level software, meant as a cleaner, safer-to-use alternative to the older C language.
**Simple:** Like a modern manual car: still full control of the gears, but with clearer dashboard warnings than the old model.

### PHP
**Meaning:** A dynamically typed scripting language built for server-side web development, where each request normally runs in a fresh state. It powers WordPress, Laravel and Symfony, and modern versions add type declarations, enums and a JIT compiler.
**Usage:** "The shop runs on PHP 8, so we can use enums and readonly properties instead of loose arrays."
**Related:** scripting language, dynamic typing, JavaScript, just-in-time compiler
**Plain:** A programming language mostly used to build websites. It runs on the web server and produces the page before it reaches your browser.
**Simple:** Like a kitchen that sets up a clean counter for every single order, then wipes it down afterwards.

### Ruby
**Meaning:** A dynamically typed, object-oriented language in which almost everything is an object and blocks make internal DSLs easy to write. It is best known for the Ruby on Rails web framework; its flexible metaprogramming can make behaviour hard to trace.
**Usage:** "Rails generates those finder methods at runtime, so searching the Ruby source for their definition won't help."
**Related:** object-oriented programming, DSL, monkey patching, Python
**Plain:** A programming language designed to be pleasant to read and write. It is best known for building websites quickly.
**Simple:** Reads almost like a recipe card: three times, print hello.

### Elixir
**Meaning:** A functional language that runs on the Erlang virtual machine and inherits its lightweight processes and fault tolerance. Since version 1.20 it is gradually typed: the compiler infers types and reports proven mistakes without annotations. It is popular for real-time web services built with the Phoenix framework.
**Usage:** "We moved the chat service to Elixir because each connection can be its own cheap process."
**Related:** Erlang, actor model, functional programming, green thread
**Plain:** A programming language for services that must handle huge numbers of connections at once and stay online when parts fail.
**Simple:** A call centre with a million tiny booths, where one dropped call never disturbs the others.

### Erlang (BEAM, OTP)
**Meaning:** A functional language created at Ericsson for telephone switches, built around isolated processes that communicate only by messages. Its BEAM virtual machine and OTP libraries support supervision, preemptive scheduling and replacing code while the system runs.
**Usage:** "The broker is written in Erlang, so a crashed connection process gets restarted without touching the others."
**Related:** Elixir, actor model, supervision tree, fault tolerance
**Plain:** A language made for phone networks that must never go down. Work is split into many small independent parts, and broken ones are restarted.
**Simple:** A theatre with understudies: when one actor collapses, another steps in and the show goes on.

### supervision tree (let it crash)
**Meaning:** A structure from Erlang and Elixir in which supervisor processes start, watch and restart worker processes according to a chosen strategy. It supports the "let it crash" style: a faulty process dies and restarts from a known good state instead of handling every error itself.
**Usage:** "Put the socket workers under their own supervisor so a crash there doesn't restart the whole supervision tree."
**Related:** Erlang, Elixir, actor model, fail-fast
**Plain:** A program is organised so that some parts only watch others and restart them when they fail.
**Simple:** A shift manager who sends a dizzy worker home and calls in a fresh one instead of treating them on the spot.

### Scala
**Meaning:** A statically typed language that combines object-oriented and functional programming and compiles mainly to JVM bytecode. It is widely used for data processing, for example with Apache Spark; Scala 3 reworked implicits and added simpler syntax.
**Usage:** "Spark's core is written in Scala, so the newest APIs usually read most naturally there."
**Related:** JVM, functional programming, Java, Kotlin
**Plain:** A programming language that mixes two common styles of programming. It is often used for processing very large amounts of data.
**Simple:** A hybrid car: it switches between two engines depending on the road.

### OCaml
**Meaning:** A functional language of the ML family with strong type inference, algebraic data types, pattern matching and a fast native compiler. It allows mutation where needed and is often used for compilers, proof tools and finance; the first Rust compiler was written in it.
**Usage:** "We wrote the config language's type checker in OCaml because pattern matching over the tree is so concise."
**Related:** Hindley-Milner type inference, algebraic data types, functional programming, F#
**Plain:** A programming language that catches many mistakes before a program runs, with little extra writing. It is popular for building tools that analyse other programs.
**Simple:** A strict proofreader who works out what you meant without making you label every sentence.

### F# (F Sharp)
**Meaning:** A functional-first language for .NET, descended from OCaml, with type inference, discriminated unions, pattern matching and units of measure checked at compile time. It can use C# libraries directly.
**Usage:** "The pricing rules live in an F# project so the compiler flags any case we forgot to handle."
**Related:** OCaml, CLR, functional programming, sum type
**Plain:** A programming language from Microsoft's .NET family that favours describing calculations over step-by-step changes.
**Simple:** A spreadsheet that refuses to add metres to kilograms.

### COBOL
**Meaning:** A verbose, English-like language from 1959 designed for business data processing, with fixed record layouts and exact decimal arithmetic. Large amounts of it still run on mainframes in banking, insurance and government, which makes migrating it risky and valuable.
**Usage:** "The nightly settlement is still a COBOL batch job, so don't rename that input field without checking its record layout."
**Related:** Fortran, procedural programming, legacy code, batch processing
**Plain:** A very old programming language for business. Many banks and government offices still depend on programs written in it.
**Simple:** Old plumbing behind the walls: nobody admires it, but the whole building runs on it.

### Ada (SPARK)
**Meaning:** A statically typed compiled language designed for large, safety-critical and embedded systems, with range-checked types, packages, built-in tasking and contracts. Its SPARK subset allows tools to prove the absence of certain errors mathematically.
**Usage:** "The flight control module is in Ada, so an out-of-range altitude raises an error instead of silently wrapping."
**Related:** static typing, contract, memory-safe language, functional safety
**Plain:** A programming language used where mistakes can cost lives, such as aircraft and trains. It checks values very strictly.
**Simple:** A power tool that will not start until the guard is closed and both hands are in place.

### Perl
**Meaning:** A dynamically typed scripting language with regular expressions built into its syntax, long popular for text processing, system administration and early web scripts. Its many ways to write the same thing make terse code quick to write but often hard to read.
**Usage:** "That log parser is a 200-line Perl script nobody dares to touch, so let's add tests before porting it."
**Related:** regular expression, scripting language, Python, shell
**Plain:** An older programming language that is very good at searching and reshaping text.
**Simple:** Shorthand notes: fast to jot down, puzzling to read a year later.

### Nim
**Meaning:** A statically typed compiled language with Python-like indentation, powerful compile-time macros and default memory management through reference counting. It usually compiles by generating C, C++ or JavaScript.
**Usage:** "Nim gave us a small native binary while keeping the script nearly as short as the Python version."
**Related:** macros, reference counting, transpiler, Python
**Plain:** A programming language that looks simple but produces fast programs. It first turns your code into another common language.
**Simple:** Dictating a letter in casual speech while an assistant types it up in formal style.

### Mojo
**Meaning:** A statically typed language from Modular with Python-like syntax, ownership-based memory management and compile-time metaprogramming, built on MLIR to target CPUs and GPUs. Version 1.0 was released in August 2026. It can import Python modules but is not a drop-in replacement for Python.
**Usage:** "Rewrite only the hot preprocessing loop in Mojo and keep calling it from the existing Python code."
**Related:** MLIR, Python, ownership, Triton
**Plain:** A newer programming language that looks like Python but is made to run very fast on graphics chips and other hardware.
**Simple:** A familiar family car body with a racing engine underneath.

### Gleam
**Meaning:** A small, statically typed functional language that compiles to Erlang or JavaScript. It has no null values and no exceptions, so failures are returned as result values that the caller must handle.
**Usage:** "Gleam gets us the Erlang runtime with a type checker that catches wrong message shapes early."
**Related:** Erlang, Elixir, result type, static typing
**Plain:** A small, friendly programming language that checks your code before it runs and works with systems built for high reliability.
**Simple:** A short menu where every dish is good, instead of a hundred pages of options.

### Odin
**Meaning:** A compiled, statically typed systems language positioned as a simpler alternative to C, with explicit allocators, built-in vector and matrix types and struct-of-arrays support. It is mostly used for games, graphics and tools, and its safety relies on the programmer rather than a borrow checker.
**Usage:** "The prototype engine is in Odin because the array math and Vulkan bindings come with the language."
**Related:** C, Zig, allocator, struct of arrays
**Plain:** A programming language for fast software such as games. It aims to be simpler and tidier than the older language C.
**Simple:** The same workshop as before, but with the tools finally hung in labelled places.

### Lua (LuaJIT)
**Meaning:** A small, dynamically typed scripting language written in C and designed to be embedded in other programs, used in games, editors and network tools. Its main data structure is the table. LuaJIT is a fast just-in-time compiler for a Lua dialect.
**Usage:** "Users can write plugins in Lua, so they never have to touch our C++ code."
**Related:** metatable, embedded scripting, just-in-time compilation, coroutine
**Plain:** Lua is a compact programming language that is often tucked inside a larger program so people can customize it.
**Simple:** A small control panel added to a big machine, letting owners change its habits without opening it up.

### Dart
**Meaning:** A statically typed, object-oriented language from Google with null safety, best known as the language of Flutter. It compiles ahead of time to native code for release builds, just in time during development, and also to JavaScript and WebAssembly.
**Usage:** "The app is written in Dart, so one code base covers both phones."
**Related:** Flutter, null safety, ahead-of-time compilation, hot reload
**Plain:** Dart is a programming language mostly used to build apps that run on phones, computers and the web.
**Simple:** One recipe that can be cooked in several different kitchens without being rewritten.

### Julia
**Meaning:** A dynamic language for numeric and scientific computing that compiles functions to native code as they are first used. Multiple dispatch, choosing a method by all argument types, is its central idea.
**Usage:** "We prototyped it in Julia and didn't have to rewrite the hot loop in C."
**Related:** multiple dispatch, just-in-time compilation, numerical computing, REPL
**Plain:** Julia is a language for heavy math that aims to be easy to write and still fast to run.
**Simple:** A bike that rides as comfortably as a city bike but keeps up with racers.

### R
**Meaning:** A language and environment for statistics and data graphics, built around vectors and data frames. Many of its packages come from the CRAN archive, and it is widely used in research.
**Usage:** "The analysis is in R, just run the script and the plots land in the output folder."
**Related:** data frame, vectorization, CRAN, statistics
**Plain:** R is a programming language made for analyzing numbers and drawing charts from them.
**Simple:** A calculator that takes a whole column of survey answers at once and turns it into a graph.

### MATLAB
**Meaning:** A commercial language and environment from MathWorks for numeric work, where matrices are the basic data type. Engineers use it for signal processing, control design and simulation, often with paid toolboxes.
**Usage:** "The control team gave us a MATLAB script, we need to port the filter to C."
**Related:** matrix, GNU Octave, Simulink, numerical computing
**Plain:** MATLAB is a paid program and language that engineers use to calculate with large tables of numbers.
**Simple:** A spreadsheet's math-loving cousin that works on entire grids of numbers with one command.

### Fortran
**Meaning:** One of the oldest high-level languages, designed for numeric computing and still developed. It has built-in array operations, and large simulation codes and math libraries such as LAPACK are written in it.
**Usage:** "The solver underneath is Fortran, we only call it from Python."
**Related:** BLAS and LAPACK, numerical computing, high performance computing, legacy code
**Plain:** Fortran is a very old programming language that is still used for big scientific calculations.
**Simple:** An old stone mill that keeps grinding because it does that one job extremely well.

### Pascal (Delphi, Object Pascal)
**Meaning:** A statically typed language created for teaching structured programming. Its descendant Object Pascal, used in the Delphi product and the Free Pascal compiler, builds native desktop applications with classes and a visual form designer.
**Usage:** "That old billing tool is Delphi, someone has to keep the Pascal skills alive."
**Related:** structured programming, static typing, native code, legacy code
**Plain:** Pascal is a language many people learned programming with, and a newer form of it is still used to make desktop programs.
**Simple:** Like learning to drive in a careful training car, then finding a sturdier version of it used as a delivery van.

### BASIC language (Visual Basic, VB.NET)
**Meaning:** A family of languages meant to be easy for beginners, popular on early home computers. Visual Basic added drag-and-drop Windows forms, and VB.NET is its later form on the .NET platform.
**Usage:** "The inventory app is VB.NET, it can call our C# library directly."
**Related:** .NET, VBA (Visual Basic for Applications), rapid application development, event-driven programming
**Plain:** BASIC is a group of programming languages designed to read fairly close to English, so newcomers can get started.
**Simple:** A starter cookbook with plain wording, which later editions grew into something professionals also use.

### VBA (Visual Basic for Applications)
**Meaning:** The macro language built into Microsoft Office programs for automating documents, such as filling an Excel sheet or sending mail. Since macros can run harmful code, files from unknown sources are often blocked from executing them.
**Usage:** "Finance runs the month-end report from a VBA macro nobody dares to touch."
**Related:** macro, BASIC language (Visual Basic, VB.NET), spreadsheet automation, macro malware
**Plain:** VBA lets you write small programs inside Word or Excel to do repetitive office work automatically.
**Simple:** Teaching a spreadsheet to do your Friday copy-and-paste routine with one button.

### assembly language
**Meaning:** A low-level language where each line mostly corresponds to one processor instruction, written with short names and registers. It differs per CPU architecture and appears in boot code, compiler output and performance-critical spots.
**Usage:** "Look at the assembly to see whether the compiler really removed that check."
**Related:** machine code, assembler, register, instruction set architecture
**Plain:** A very detailed way of programming where you tell the processor each tiny step, using short words instead of raw numbers.
**Simple:** Instead of "make tea", you spell out every movement of your hand, one line each.

### machine code
**Meaning:** The binary instructions a processor executes directly, specific to its instruction set. Compilers and just-in-time compilers produce it from higher-level languages, so programmers rarely write it by hand.
**Usage:** "The JIT turns the hot method into machine code after enough calls."
**Related:** assembly language, compiler, instruction set architecture, bytecode
**Plain:** The raw numbers a computer chip actually understands. All programs end up as this in one way or another.
**Simple:** The pins on a music box cylinder: the mechanism plays them directly, no reading or translating.

### SQL
**Meaning:** A declarative language for defining and querying data in relational databases: you describe the result you want and the database plans how to get it. Application code often embeds it as strings or generates it through libraries.
**Usage:** "Don't build SQL by gluing strings together, use parameters."
**Related:** relational database, ORM, prepared statement, declarative programming
**Plain:** SQL is the language used to ask a database for information or to change it.
**Simple:** Telling a librarian "all books from 1990, sorted by author" without saying how to walk the shelves.

### Bash (shell script)
**Meaning:** The command language of the Bash shell, common on Linux. Shell scripts chain programs with pipes, variables and loops to automate tasks, and unquoted variables with spaces are a classic source of bugs.
**Usage:** "Quote that variable in your Bash script, the path has a space in it."
**Related:** pipe, shebang (#!), exit code (return code), shell
**Plain:** Bash lets you type commands to a computer, or save a series of them in a file to run in one go.
**Simple:** A foreman who doesn't do the work but tells each specialist what to do and passes results along.

### PowerShell
**Meaning:** Microsoft's shell and scripting language, built on .NET and available on Windows, Linux and macOS. Its pipeline passes objects with properties instead of plain text, and commands are named as verb and noun.
**Usage:** "Filter by the Status property in PowerShell, no text parsing needed."
**Related:** cmdlet, Bash (shell script), pipeline, .NET
**Plain:** A command tool and language for controlling computers, where results come as structured records.
**Simple:** Instead of handing over a printed list, each step passes on filled-in index cards with labeled fields.

### HTML and CSS (markup language)
**Meaning:** HTML is a markup language that describes the structure of a page, and CSS is a style sheet language for its look. They are usually not counted as general programming languages, since logic on a page is normally written in JavaScript.
**Usage:** "That's pure HTML and CSS, no script needed for the hover effect."
**Related:** JavaScript, markup, declarative programming, DOM
**Plain:** HTML says what is on a web page, such as headings and pictures. CSS says how it looks.
**Simple:** HTML is the walls and rooms of a house, CSS is the paint and furniture arrangement.

### Racket
**Meaning:** A language descended from Scheme, in the Lisp family, with a strong macro system for building new languages. It is popular in teaching and programming language research and ships with its own editor, DrRacket.
**Usage:** "The course uses Racket, so you spend your time on ideas instead of syntax."
**Related:** Scheme, Lisp, macro, functional programming
**Plain:** Racket is a programming language often used to teach how programs and programming languages work.
**Simple:** A construction kit that also lets you design new kinds of building pieces.

### Common Lisp
**Meaning:** A standardized Lisp dialect with macros, the CLOS object system and a condition system that can resume after errors. Developers often change a running program from an interactive prompt.
**Usage:** "In Common Lisp you can fix the function and carry on from the debugger."
**Related:** Lisp, macro, REPL, multiple dispatch
**Plain:** An old and very flexible programming language where code is written as nested lists in parentheses.
**Simple:** A car you can repair while it's still rolling.

### Smalltalk
**Meaning:** A pioneering language where everything is an object and all work happens by sending messages, even conditionals. It shaped object-oriented design, integrated development environments and languages such as Ruby and Objective-C.
**Usage:** "Method calls that read like messages come straight from Smalltalk."
**Related:** object-oriented programming, message passing, Ruby, dynamic typing
**Plain:** An early programming language built entirely around objects that send each other requests. Many later ideas came from it.
**Simple:** An office where nothing gets done except by one colleague asking another, even for the smallest task.

### Groovy
**Meaning:** A dynamic language for the Java virtual machine that can call Java code directly and allows optional types. Developers meet it mostly in Gradle build files and Jenkins pipelines.
**Usage:** "The build script is Groovy, so you can just call the Java class in it."
**Related:** JVM, Gradle, Jenkins, Kotlin
**Plain:** Groovy is a relaxed relative of Java, often used to describe how software gets built and tested.
**Simple:** The casual version of a formal language: same country, shorter sentences, everyone still understands.

### Crystal
**Meaning:** A statically typed, compiled language whose syntax closely resembles Ruby. It infers most types, checks for nil at compile time and produces native programs through LLVM.
**Usage:** "It reads like Ruby, but the Crystal compiler catches the nil before we ship."
**Related:** Ruby, type inference, LLVM, static typing
**Plain:** A language that looks friendly like Ruby but is translated in advance into a fast program.
**Simple:** The same familiar handwriting, but now proofread before the letter is sent.

### D
**Meaning:** A statically typed systems language with C-like syntax, optional garbage collection, compile-time function execution and direct linking to C code. It aims at the performance of C++ with simpler, higher-level features.
**Usage:** "We can link the C library straight into our D code, no wrapper layer."
**Related:** systems programming language, C++, compile-time function execution, garbage collection
**Plain:** D is a programming language for fast software that tries to be more comfortable than C++.
**Simple:** A sports car with a few family-car comforts added, such as an optional automatic gearbox.

### V
**Meaning:** A young, statically typed compiled language with a small syntax that resembles Go. It emphasizes fast builds and readability, and has a much smaller ecosystem than established languages.
**Usage:** "V is fun for a side tool, but I wouldn't base the product on it yet."
**Related:** Go, compiled language, static typing, ecosystem
**Plain:** V is a newer programming language that tries to stay small and simple.
**Simple:** A newly opened shop with a short menu: easy to learn, but not much else is around it yet.

### Elm
**Meaning:** A pure functional language for web front ends that compiles to JavaScript. Its strict types aim to rule out run-time exceptions, and its model, update and view pattern influenced other UI libraries.
**Usage:** "In Elm the compiler makes you handle the failed request, so the screen can't just blow up."
**Related:** functional programming, Elm architecture, type inference, state management
**Plain:** Elm is a language for building the part of websites you see, designed so that many crashes can't happen.
**Simple:** A form that won't let you hand it in until every box is filled.

### PureScript and ReScript
**Meaning:** Two typed functional languages that compile to JavaScript. PureScript is pure and close to Haskell, while ReScript grew out of the OCaml world, with a JavaScript-like syntax and fast compiling.
**Usage:** "ReScript would let us type the front end strictly and still call our existing JavaScript."
**Related:** TypeScript, functional programming, transpiler (source-to-source compiler), Haskell
**Plain:** Two languages that check your code strictly and then turn it into JavaScript, the language browsers run.
**Simple:** Writing a letter with a strict editor who translates it for the recipient only after every mistake is fixed.

### Standard ML (ML family)
**Meaning:** A typed functional language with a formal definition, known for type inference, pattern matching and a powerful module system. It belongs to the ML family that shaped OCaml, F# and many features in newer languages.
**Usage:** "If you've used Standard ML, OCaml pattern matching will feel like home."
**Related:** OCaml, type inference, pattern matching, algebraic data type
**Plain:** An influential language in which the computer works out the kinds of data by itself and still checks them strictly.
**Simple:** A grandparent whose features you recognize in the faces of several younger languages.

### Idris and Agda
**Meaning:** Two functional languages with dependent types, where a type can depend on a value, such as a list of exactly n items. Agda is mostly used as a proof assistant, while Idris also aims at writing ordinary programs.
**Usage:** "In Idris the type can say the result has the same length as the input."
**Related:** dependent types, proof assistant, Haskell, total function
**Plain:** Languages where you can state very precise rules about your program, and the computer checks that they always hold.
**Simple:** A jigsaw where only the correct piece physically fits, so a wrong solution can't be assembled.

### Lean and Rocq (Coq)
**Meaning:** Proof assistants based on dependent type theory that are also functional languages. Users write definitions and proofs that the system checks mechanically. Rocq is the new name of Coq, and Lean has a large community mathematics library.
**Usage:** "They proved the core of the compiler correct in Rocq."
**Related:** proof assistant, formal verification, dependent types, theorem proving
**Plain:** Tools where you write mathematical proofs as code, and the computer checks every step.
**Simple:** A tireless examiner who accepts no "obviously" and wants each step of the argument shown.

### APL (J, BQN)
**Meaning:** A family of array languages where operations apply to whole arrays and short symbols stand for them, so programs are very compact. APL uses its own character set, J uses ASCII, and BQN is a newer redesign.
**Usage:** "That one line of APL does what our twenty-line loop did."
**Related:** array programming, NumPy, vectorization, point-free style
**Plain:** Languages that work on whole tables of numbers at once and write commands as short symbols.
**Simple:** Like shorthand notes or music notation: strange at first, but very dense once you can read it.

### Forth
**Meaning:** A tiny stack-based language where words take their inputs from a data stack and are combined into new words. The system can include its own compiler and fit on very small machines, so it appears in firmware and embedded work.
**Usage:** "The boot monitor speaks Forth, so you can poke registers straight from the prompt."
**Related:** stack, reverse Polish notation, firmware, interpreter
**Plain:** A very small programming language where you put values on a pile and then apply actions to the top of it.
**Simple:** Stack two plates of numbers, say "add", and they are replaced by one plate with the sum.

### Tcl (Tk)
**Meaning:** A scripting language where every command is a list of words and values behave as strings, made to be embedded in applications. Tk is its toolkit for graphical interfaces, also used from Python through Tkinter.
**Usage:** "The chip design tools are scripted in Tcl, so we automate the flow that way."
**Related:** scripting language, Tkinter, embedded scripting, command language
**Plain:** A simple language for automating programs, with a companion kit for making windows and buttons.
**Simple:** A universal remote that steers other equipment, with a box of knobs for building its own front panel.

### Scratch (block-based programming)
**Meaning:** A visual language from the MIT Media Lab where programs are built by snapping blocks together, so syntax errors are largely impossible. It teaches loops, conditions and events to children and beginners.
**Usage:** "My kid learned loops in Scratch before ever typing a line of code."
**Related:** visual programming, event-driven programming, syntax, educational programming
**Plain:** Scratch lets you make games and animations by dragging colored blocks together instead of typing.
**Simple:** Toy bricks for instructions: pieces only click together in ways that make sense.

### GDScript
**Meaning:** The Godot engine's own scripting language, with indentation-based syntax similar to Python and optional static typing. It is tied closely to Godot's nodes and signals.
**Usage:** "Add type hints to that GDScript, the editor will catch mistakes and autocomplete better."
**Related:** Godot, gradual typing, signal, scripting language
**Plain:** The language made for telling things in the Godot game engine how to behave.
**Simple:** House rules written specifically for one board game, short because they already know the board.

### Solidity
**Meaning:** A statically typed, contract-oriented language for writing smart contracts that compile to bytecode for the Ethereum Virtual Machine and compatible chains. Deployed code is hard to change and handles value, so mistakes are costly.
**Usage:** "Get the Solidity reviewed before deploying, we can't just patch it afterwards."
**Related:** smart contract, Ethereum Virtual Machine, bytecode, gas
**Plain:** A programming language for small programs that live on a blockchain and move digital money by fixed rules.
**Simple:** Setting the rules of a vending machine that will be sealed shut once it stands on the street.

### Raku
**Meaning:** A language designed as Perl 6 and later renamed, since it is a separate language rather than a new Perl version. It offers gradual typing, built-in grammars for parsing and several programming styles.
**Usage:** "Raku grammars make that log parser much easier to read than one giant regex."
**Related:** Perl, grammar, regular expression, gradual typing
**Plain:** Raku is a sister of the Perl language, redesigned from the ground up and especially good at handling text.
**Simple:** A sibling who shares the family looks but grew up to be a clearly different person.

### Hack
**Meaning:** A language derived from PHP, created at Facebook, that adds a static type system and features such as async functions. It runs on the HHVM virtual machine and has moved away from PHP compatibility.
**Usage:** "That code base is Hack, so plain PHP tooling won't understand all of it."
**Related:** PHP, HHVM, gradual typing, static analysis
**Plain:** A relative of PHP that checks more strictly what kind of data goes where, before the code runs.
**Simple:** The same road as before, now with lane markings and signs that stop many wrong turns.

### Carbon
**Meaning:** An experimental language started at Google as a possible successor to C++, designed to work together with existing C++ code so teams could move gradually. It is not yet meant for production use.
**Usage:** "Carbon is interesting to follow, but we're not rewriting anything in it today."
**Related:** C++, interoperability, memory safety, systems programming language
**Plain:** A trial programming language that might one day take over from C++, still being worked out.
**Simple:** A prototype of a new train designed to run on the old tracks, not yet carrying passengers.

### Vala
**Meaning:** A language with C#-like syntax that compiles to C using the GObject type system. It is mainly used to write GNOME and GTK applications with native performance and direct access to C libraries.
**Usage:** "The settings panel is in Vala, so it links against GTK like any C program."
**Related:** GTK, GNOME, GObject, transpiler (source-to-source compiler)
**Plain:** A language for making Linux desktop programs that is translated into C before being built.
**Simple:** You dictate in a comfortable language and a scribe writes it down in the older official one.

### WebAssembly (Wasm)
**Meaning:** A compact binary instruction format for a sandboxed virtual machine, used as a compile target by C, C++, Rust, Go and others. It runs in browsers and in standalone runtimes on servers.
**Usage:** "Compile the image filter to Wasm and call it from JavaScript."
**Related:** bytecode, JavaScript, sandbox, WASI
**Plain:** A common format that lets programs written in many languages run quickly and safely inside a web browser.
**Simple:** A universal power plug: appliances from different countries fit one socket.

### esoteric language (esolang, Brainfuck)
**Meaning:** A programming language created as a joke, puzzle or experiment rather than for practical work. Brainfuck, for example, has only eight single-character commands yet can express any computation, given enough memory.
**Usage:** "Someone wrote the FizzBuzz in Brainfuck and now nobody can review it."
**Related:** Turing completeness, interpreter, code golf, syntax
**Plain:** A deliberately strange programming language made for fun or to explore an idea.
**Simple:** Building a working clock out of spaghetti: possible, entertaining and not how you'd do it at work.

### domain-specific vs general-purpose language
**Meaning:** A domain-specific language is designed for one kind of task, such as SQL for queries or regular expressions for text patterns. A general-purpose language such as Python or Java is meant for almost any program.
**Usage:** "Let the rules live in a small domain-specific language and keep the engine in Java."
**Related:** embedded DSL (internal DSL), SQL, regular expression, Turing completeness
**Plain:** Some languages are built for one job only, others can be used to write nearly anything.
**Simple:** A cheese slicer does one thing very well. A chef's knife does almost everything.

### high-level vs low-level language
**Meaning:** A measure of how far a language abstracts from the hardware. High-level languages handle memory and machine details for you, low-level ones such as assembly and, relatively, C expose them for control.
**Usage:** "Go high-level for the business logic and drop lower only where profiling says so."
**Related:** abstraction, assembly language, memory management, systems programming language
**Plain:** Some languages are closer to how people think, others closer to how the chip works.
**Simple:** Telling a driver "take me to the station" versus working the pedals and gear shift yourself.

### systems programming language
**Meaning:** A language suited for operating systems, drivers, engines and other software others build on, offering control over memory, layout and performance. C, C++, Rust and Zig are typical examples.
**Usage:** "We need a systems language here, a garbage collector pause would ruin the audio."
**Related:** manual memory management, native code, memory safety, high-level vs low-level language
**Plain:** A language for writing the deep machinery of computers, where speed and precise control matter.
**Simple:** The tools for building the foundation and plumbing of a house, not for decorating the rooms.

### programming language ranking (TIOBE index, developer survey)
**Meaning:** A list ordering languages by popularity, based on proxies such as search results, repository activity or survey answers. Methods differ, so rankings disagree and say little about which language suits a project.
**Usage:** "One ranking has it in the top five, that still doesn't mean we can hire for it here."
**Related:** ecosystem, developer experience, technology choice
**Plain:** A chart of which programming languages seem popular. Each chart measures differently, so take it with care.
**Simple:** Judging the best restaurant by counting online mentions: it shows buzz, not how the food tastes to you.

### Ruby on Rails (Rails)
**Meaning:** A web framework written in Ruby, organized around model, view and controller, that favors convention over configuration. It made Ruby widely popular and relies heavily on Ruby's metaprogramming.
**Usage:** "Rails finds the table from the class name, you don't have to configure it."
**Related:** convention over configuration, MVC, ActiveRecord, metaprogramming
**Plain:** Rails is a ready-made foundation for building websites with the Ruby language, with many decisions already made for you.
**Simple:** A prefab house: the rooms are where everyone expects them, so you can move in and decorate quickly.

### Ruby block (proc)
**Meaning:** A chunk of code written with do and end or braces and handed to a method, which runs it with yield. Turned into a Proc object, it can be stored and passed on, and it remembers surrounding variables.
**Usage:** "Pass a block to the method, and it closes the file for you afterwards."
**Related:** closure, lambda, yield, iterator
**Plain:** In Ruby you can hand a method a small set of instructions for it to carry out when it's ready.
**Simple:** You give a dog walker a note: "when you get back, do this." They decide the moment, you decide the action.

### Ruby gem (RubyGems, Bundler)
**Meaning:** A packaged Ruby library or tool with its version and metadata. RubyGems installs and publishes gems, and Bundler resolves the versions a project lists in its Gemfile and records them in Gemfile.lock.
**Usage:** "Add the gem to the Gemfile and run bundle install."
**Related:** package manager (package registry), lock file, semantic versioning (semver), dependency
**Plain:** A gem is a ready-made add-on for Ruby programs that you can install instead of writing it yourself.
**Simple:** Like a ready-made spice mix: someone else blended it, and you note which batch you used.

### Ruby symbol
**Meaning:** An immutable, named value written with a leading colon, such as :id. Every use of the same symbol is the same object, which makes it a cheap choice for hash keys, options and method names.
**Usage:** "The hash uses symbol keys, looking it up with a string returns nil."
**Related:** string interning, hash, string, immutable object
**Plain:** A symbol is a fixed label that Ruby programs use to name things.
**Simple:** The colored tag on a key ring: you don't rewrite it, you just recognize it every time.

### Composer (Packagist)
**Meaning:** The standard dependency manager for PHP projects. It reads composer.json, downloads libraries, mostly from the Packagist registry, records exact versions in composer.lock and sets up class autoloading.
**Usage:** "Run composer install, the lock file gives you the same versions as on the server."
**Related:** package manager (package registry), lock file, autoloading, PHP
**Plain:** Composer fetches the ready-made parts a PHP program needs and keeps track of which versions it got.
**Simple:** A shopping assistant who takes your list, buys everything and keeps the receipt so it can be repeated exactly.

### Laravel
**Meaning:** A popular open-source PHP web framework with routing, the Eloquent ORM, Blade templates, queues and the artisan command-line tool. It follows the model, view, controller style.
**Usage:** "Generate the migration with artisan, Laravel names the file for you."
**Related:** PHP, Composer (Packagist), Eloquent ORM, MVC
**Plain:** Laravel is a toolkit that gives PHP developers most of the common parts of a website ready to use.
**Simple:** A furnished workshop: bench, drawers and tools are in place, you bring the thing you want to build.

### PHP-FPM
**Meaning:** The FastCGI process manager for PHP. It keeps a pool of worker processes that a web server such as nginx hands requests to, and each worker serves one request at a time.
**Usage:** "All PHP-FPM workers are busy with slow queries, so new requests are queueing."
**Related:** FastCGI, nginx, process pool, PHP
**Plain:** A service that keeps several copies of PHP waiting, so website visitors get answered without starting from scratch each time.
**Simple:** A row of open bank counters: each serves one customer, and when all are taken a line forms.

### Haskell IO monad (do notation)
**Meaning:** Haskell's way to keep effects in a pure language: a value of type IO describes an action, and actions run in the order they are chained. The do notation writes that chain as a readable sequence of lines.
**Usage:** "You can't pull the string out of IO, bind it in the do block and work with it there."
**Related:** monad, pure function, side effect, lazy evaluation
**Plain:** Haskell keeps actions like reading a file or printing clearly marked, and lets you list them in the order they should happen.
**Simple:** A recipe card isn't a meal. It describes the steps, and the kitchen carries them out in order.

### GHC (Glasgow Haskell Compiler)
**Meaning:** The main compiler and interactive environment for Haskell, which produces native code. Besides the standard language it offers many extensions that a file or project switches on, for example with LANGUAGE pragmas.
**Usage:** "That syntax needs an extension, GHC even tells you which pragma to add."
**Related:** Haskell, GHCi, language extension, pragma
**Plain:** GHC is the main program that turns Haskell code into something a computer can run.
**Simple:** A translator who knows the official grammar and also accepts extra expressions if you ask in advance.

### space leak (thunk buildup)
**Meaning:** In lazy languages such as Haskell, memory growing because unevaluated expressions, called thunks, pile up or stay referenced. Forcing values earlier, for instance with seq or a strict fold, usually fixes it.
**Usage:** "The sum builds a million thunks before adding anything, use the strict fold."
**Related:** lazy evaluation, thunk, memory leak, strictness
**Plain:** The program keeps postponing calculations, and the pile of unfinished work takes up more and more memory.
**Simple:** Saving every unopened bill to add up later fills the whole desk. Adding each on arrival needs one number.

### Elixir Phoenix (LiveView)
**Meaning:** Phoenix is a web framework for Elixir on the Erlang virtual machine. LiveView renders interactive pages on the server and sends changes to the browser over a persistent connection, with one lightweight process per view.
**Usage:** "LiveView updates the table in real time without us writing a separate front end."
**Related:** Elixir, BEAM process (gen_server), WebSocket, server-side rendering
**Plain:** A toolkit for building websites that update themselves live, with most of the work done on the server.
**Simple:** A scoreboard run by someone in the booth, who changes only the digits that changed.

### BEAM process (gen_server)
**Meaning:** A very lightweight, isolated unit of execution in the Erlang virtual machine that shares no memory and communicates by messages. A gen_server is a standard behavior for a process that holds state and answers requests.
**Usage:** "Put the cart in its own gen_server, if it crashes the supervisor restarts just that one."
**Related:** actor model, supervisor, message passing, Erlang
**Plain:** Erlang and Elixir programs are made of huge numbers of tiny independent workers that only talk by sending messages.
**Simple:** Many clerks in separate booths passing notes: if one faints, the others keep working.

### hot code reloading (hot code upgrade)
**Meaning:** Replacing code in a running program without restarting it. Erlang can load new module versions in a live system, and many development tools reload changed code while keeping some state.
**Usage:** "We pushed the fix with a hot upgrade, no open calls were dropped."
**Related:** Erlang, hot module replacement, zero-downtime deployment, REPL
**Plain:** Updating a program while it is still running, so users aren't interrupted.
**Simple:** Changing a stage backdrop while the play continues in front of it.

### metatable
**Meaning:** A Lua table attached to another value that defines special behavior, such as what happens on a missing key, addition or comparison. Lua programs use metatables with __index to build objects and inheritance.
**Usage:** "Set the metatable and missing methods get looked up on the prototype."
**Related:** Lua (LuaJIT), prototype-based programming, operator overloading, table
**Plain:** A set of extra rules you attach to a Lua table to change how it reacts.
**Simple:** A forwarding note on a mailbox: if a letter isn't for anyone here, it says where to look next.

### Zig allocator parameter
**Meaning:** A Zig convention where code that needs heap memory takes an Allocator argument instead of using a hidden global one. The caller picks the strategy, and tests can use an allocator that detects leaks.
**Usage:** "Pass the testing allocator in and the test fails if anything isn't freed."
**Related:** custom allocator, arena allocation (region-based memory, bump allocator), Zig, memory leak
**Plain:** In Zig, a function that needs memory must be told where to get it from.
**Simple:** A painter who asks which bucket to use instead of helping themselves from somewhere you can't see.

### language server (LSP)
**Meaning:** A program that understands a particular language and gives editors completion, diagnostics, go to definition and renaming. It talks to them through the Language Server Protocol, so one server works in many editors.
**Usage:** "Autocomplete is gone, restart the language server."
**Related:** Language Server Protocol, IDE, linter, code formatter
**Plain:** A helper running in the background that reads your code so the editor can suggest words and point out mistakes.
**Simple:** One knowledgeable assistant who can sit beside any writer, whatever notebook that writer uses.

### code formatter
**Meaning:** A tool that rewrites source code layout, such as indentation, line breaks and spacing, to a consistent style without meaning to change behavior. Examples include gofmt, Prettier and Black, often run on save or in CI.
**Usage:** "Run the formatter before you commit, so the diff only shows real changes."
**Related:** linter, code style, indentation, pre-commit hook
**Plain:** A tool that tidies code so everyone's looks the same.
**Simple:** A hedge trimmer for text: the plant stays the same, it just gets an even shape.

### linter
**Meaning:** A tool that analyzes source code without running it and reports likely bugs, risky patterns and style violations, such as unused variables or missing break statements. Rules are configurable, and some findings can be fixed automatically.
**Usage:** "The linter flagged an unawaited promise, that was our missing save."
**Related:** static analysis, code formatter, warning (compiler warning), type checker
**Plain:** A checker that reads your code and points out things that look wrong or messy.
**Simple:** A proofreader who circles suspicious sentences before the text goes to print.

### compiler
**Meaning:** A program that translates source code into another form, such as machine code or bytecode, before it runs. On the way it parses and checks the code, reports errors and often optimizes.
**Usage:** "The compiler rejects it, you're returning a string where it expects a number."
**Related:** interpreter, just-in-time compilation, bytecode, compile error
**Plain:** A compiler turns the code people write into a form a computer or virtual machine can run, and complains about mistakes on the way.
**Simple:** Translating a whole book before anyone reads it, and flagging unclear sentences to the author.

### interpreter
**Meaning:** A program that executes code directly, without producing a separate executable first. Many, such as CPython, first compile source to bytecode and then run that step by step.
**Usage:** "The interpreter only hits that typo when the branch actually runs."
**Related:** compiler, bytecode, REPL, virtual machine
**Plain:** An interpreter reads your program and carries it out right away.
**Simple:** A live interpreter at a meeting translates sentence by sentence as the speaker talks.

### transpiler (source-to-source compiler)
**Meaning:** A compiler whose output is source code in another language or an older version of the same one, such as TypeScript to JavaScript. Source maps often link the output back to the original for debugging.
**Usage:** "The transpiler rewrites the new syntax so older browsers can run it."
**Related:** compiler, source map, TypeScript, polyfill
**Plain:** A tool that turns code written in one programming language into code in another.
**Simple:** Rewriting a recipe from cups into grams: still a recipe, now usable in another kitchen.

### bytecode
**Meaning:** A compact instruction format for a virtual machine rather than a real processor, such as Java class files or Python .pyc files. The machine interprets it or compiles it further while running.
**Usage:** "Delete the stale pyc files, Python will regenerate the bytecode."
**Related:** virtual machine, just-in-time compilation, interpreter, machine code
**Plain:** A halfway form of a program, no longer meant for humans and not yet tied to a particular chip.
**Simple:** Flat-packed furniture: already cut to shape, and assembled wherever it arrives.

### language runtime
**Meaning:** The support code a program needs while it runs, such as memory management, exception handling, scheduling and core libraries. It may be a large virtual machine like the JVM or a thin layer like C's startup code.
**Usage:** "The binary is big because Go links its runtime into every program."
**Related:** virtual machine, garbage collection, standard library, runtime error
**Plain:** The behind-the-scenes helpers that keep a program working while it runs.
**Simple:** The stage crew of a theater: the audience watches the actors, but lights and curtains need someone too.

### language specification (reference implementation)
**Meaning:** A specification is the document that defines a language's syntax and behavior. A reference implementation is the official or de facto program others compare against, such as CPython, which can matter where documents are silent.
**Usage:** "The spec leaves that undefined, so don't rely on what this compiler happens to do."
**Related:** undefined behavior, language standard, compiler, backward compatibility
**Plain:** One is the rulebook of a programming language, the other is a working program that shows the rules in action.
**Simple:** The written rules of a sport, and the referee whose calls everyone else copies.

### breaking change (backward compatibility)
**Meaning:** A change to a language or library that makes previously working code fail to build or behave differently. Keeping backward compatibility means old code keeps working, which is why languages change cautiously.
**Usage:** "Renaming that parameter is a breaking change, people pass it by name."
**Related:** semantic versioning (semver), deprecated, public API, migration
**Plain:** An update that makes things which used to work stop working until they are adjusted.
**Simple:** Changing the locks on a building: every old key stops opening the door.

### deprecated
**Meaning:** Marked as discouraged and possibly due for removal, while still working for now. Compilers and libraries often emit a warning that names the replacement, giving users time to move.
**Usage:** "That method is deprecated, switch to the new one before the next major version."
**Related:** breaking change (backward compatibility), warning (compiler warning), migration, semantic versioning (semver)
**Plain:** It still works, but you're advised to stop using it because something better replaces it or it may disappear.
**Simple:** A footbridge with a sign "closing soon, use the new one". You can still cross today.

### package manager (package registry)
**Meaning:** A tool that downloads, installs and updates libraries and their dependencies, such as pip, npm or Cargo. The registry, such as PyPI, is the server where packages and their versions are published.
**Usage:** "Install it through the package manager, don't copy the files into the repo."
**Related:** lock file, dependency, semantic versioning (semver), supply chain attack
**Plain:** A tool that fetches ready-made code written by others and keeps it up to date.
**Simple:** An app store for building blocks: ask for one by name and it arrives with the pieces it needs.

### semantic versioning (semver)
**Meaning:** A version scheme of the form major.minor.patch, where major signals incompatible changes, minor adds features compatibly and patch fixes bugs. It is a promise by authors, not something tools can guarantee.
**Usage:** "It's only a patch release according to semver, so the update should be safe."
**Related:** breaking change (backward compatibility), lock file, package manager (package registry), version range
**Plain:** Version numbers in three parts that tell you how risky an update is likely to be.
**Simple:** House work labeled as new floor plan, extra shelf or fixed leak: you know how much will change.

### lock file
**Meaning:** A generated file recording the exact versions, often with checksums, of every direct and indirect dependency. Installing from it gives teammates and servers the same set, so it is normally committed for applications.
**Usage:** "It works locally but not in CI, did you commit the lock file?"
**Related:** package manager (package registry), reproducible build, dependency, semantic versioning (semver)
**Plain:** A list that pins down exactly which versions of borrowed code a project uses.
**Simple:** A shopping list that names the exact brand and size, not just "some flour".
