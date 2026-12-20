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
