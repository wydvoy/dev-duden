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
