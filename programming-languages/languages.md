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
