### FFI (foreign function interface)
**Meaning:** A mechanism provided by a programming language to call functions or libraries written in another language; bridges the runtime boundary.
**Usage:** "We use ctypes to call the C library's qsort from Python."
**Related:** binding generator, name mangling, ABI, marshalling
**Plain:** A feature that lets a program written in one programming language call functions or libraries written in another language.
**Simple:** A tour guide lets an English speaker ask a Japanese chef for a dish and get it right.

### binding generator (binding generator)
**Meaning:** A tool that automatically generates language-specific wrappers around a C/C++ library's API; reduces manual FFI boilerplate.
**Usage:** "The c2rust generator produces safe Rust FFI bindings from C headers."
**Related:** FFI, name mangling, ABI, marshalling
**Plain:** A tool that automatically writes the connecting code letting one language use a library written in C or C++, saving people from writing it by hand.
**Simple:** A machine reads a foreign menu and prints a matching menu in your language, so you can order everything.

### name mangling (name mangling)
**Meaning:** The convention of encoding additional information into a function or symbol name to support overloading, namespaces, and language features; varies by compiler.
**Usage:** "C++ mangles `void foo(int)` differently than `void foo(double)` so the linker can distinguish them."
**Related:** demangling, symbol, ABI, linker
**Plain:** A compiler (the tool that turns code into a runnable program) adds extra coded details to function names, so same-named functions in different places stay distinct. Each compiler does this its own way.
**Simple:** Two students named Sam get labels 'Sam-Grade5' and 'Sam-Grade7' so the school office never mixes them up.

### ABI compatibility (ABI compatibility)
**Meaning:** The ability of two binary modules to be linked together without interface changes; requires matching calling conventions, struct layouts, and name mangling.
**Usage:** "The library maintains ABI compatibility across minor versions by keeping the struct layout stable."
**Related:** calling convention, struct layout, name mangling, compatibility
**Plain:** When two already-built pieces of software can be linked together and work without changes, because they agree on low-level details like how calls work and how data is laid out.
**Simple:** A new phone battery fits and works because its connectors and shape exactly match the old one's.

### marshalling (marshalling / marshaling)
**Meaning:** The process of converting data structures or object state into a format that can be stored or transmitted and reconstructed later; often across language boundaries.
**Usage:** "The ORPC runtime marshals the struct across process boundaries using RPC."
**Related:** serialization, encoding, FFI, data conversion
**Plain:** Converting data into a format that can be stored or sent somewhere, then rebuilt on the other side, often between different programs or languages.
**Simple:** You pack furniture flat into a box with instructions, ship it, and it's reassembled in the new home.

### pinned code (pinned / unsafe code)
**Meaning:** Memory or operations marked as unsafe because they bypass the language's safety guarantees; often used for direct hardware access or FFI.
**Usage:** "The Rust FFI block marks the function as unsafe so the caller must be in an unsafe context."
**Related:** unsafe, FFI, memory safety, soundness
**Plain:** Code marked as unsafe because it skips the language's usual safety checks, often to reach hardware directly or call code from another language.
**Simple:** A workshop machine with its safety guard removed, used only for one special cut, marked with a warning sign.

### native interop (native interop)
**Meaning:** Facilities that allow a language to seamlessly interact with code written in another language, typically C/C++; may include foreign function interfaces and foreign data interfaces.
**Usage:** "Swift's native interop lets you import Objective-C classes directly without a generator."
**Related:** FFI, bridging header, ctypes, JNI
**Plain:** Built-in features that let one language work smoothly with code written in another, usually C or C++.
**Simple:** A game written in one language calls a ready-made C library directly, as if both were written in the same language.

### interop layer (interop layer)
**Meaning:** A high-level framework that handles the details of cross-language interaction including marshaling, garbage collection interop, and lifetime management.
**Usage:** "The .NET interop layer handles reference counting when calling unmanaged C++ code."
**Related:** FFI, GC interop, lifetime, pinning
**Plain:** A higher-level framework that handles the messy details when code in different languages works together, such as converting data and managing when shared memory gets cleaned up.
**Simple:** A wedding planner handles translation, seating and timing so two families speaking different languages can celebrate together smoothly.

### ctypes (ctypes)
**Meaning:** A Python foreign function library that provides C-compatible data types and allows calling functions in shared libraries.
**Usage:** "Import the C library with ctypes and call `libc.putchar` directly from Python."
**Related:** FFI, binding generator, shared library, foreign function
**Plain:** A Python library that offers data types matching the C language, letting Python code call functions inside shared C libraries.
**Simple:** A Python app reaches into a ready-made C toolkit and borrows its sorting tool directly.

### jni (Java Native Interface)
**Meaning:** A Java API that allows Java code running in a JVM to call and be called by native applications and libraries written in C, C++, or assembly.
**Usage:** "JNI lets the Java application call a native OpenSSL function for RSA key generation."
**Related:** FFI, JVM, bridge, cross-language
**Plain:** A Java feature that lets Java programs call, and be called by, code written in C, C++ or assembly (low-level machine-oriented code).
**Simple:** A Java game hands a heavy job to a fast C helper and gets the answer back.

### jna (Java Native Access)
**Meaning:** A Java library that allows calling native functions without writing JNI code; uses reflection to determine function signatures.
**Usage:** "JNA provides a simpler alternative to JNI for calling Windows APIs from Java."
**Related:** FFI, Java, reflection, bridge
**Plain:** A Java library that lets Java call code written in other languages without writing the extra connecting code JNI requires. It figures out function details automatically while running.
**Simple:** Instead of building a custom adapter for each gadget, you use one universal plug that adjusts itself to fit.

### com interop (COM interop)
**Meaning:** Facilities in .NET and other environments for interacting with Component Object Model objects; handles vtables, marshaling, and lifetime.
**Usage:** "Use COM interop to create a Word Document automation from C#."
**Related:** FCOM, RCW, marshaling, vtable
**Plain:** Features in .NET and other environments for working with COM objects, an older Windows system for shared components. They handle data conversion and how long objects stay alive.
**Simple:** A modern app tells an older word processor to open a new document and type a heading.

### active scripting (active script)
**Meaning:** A Windows technology that allows scripts written in supported languages to interact with applications; often used for automation and extensibility.
**Usage:** "The host application uses Active Scripting to let JavaScript plugins control its behavior."
**Related:** script engine, host, automation, extensibility
**Plain:** A Windows technology that lets scripts in supported languages control and extend applications, often for automation.
**Simple:** A photo editor lets you add a small script that resizes every picture in a folder automatically.

### foreign data interface (FDI)
**Meaning:** A mechanism for exchanging data between languages; handles type mapping, conversion, and lifetime between managed and unmanaged memory.
**Usage:** "The foreign data interface passes a C struct by value from Rust to C# without copying."
**Related:** FFI, data conversion, type mapping, lifetime
**Plain:** A way to pass data between languages, matching types, converting values and deciding how long the data stays in memory on each side.
**Simple:** Two kids trade cards across a fence, agreeing which card counts as which and who keeps it afterward.

### marshal-by-reference (marshal-by-reference)
**Meaning:** An interop technique where an object is accessed by reference across language boundaries; the object lives in one process but is referenced from another.
**Usage:** "Marshal-by-reference allows the client to call methods on the remote server object as if it were local."
**Related:** interop, reference, remote, object
**Plain:** A technique where an object stays where it lives, and other programs or languages get a reference to it, so their calls go back to the original.
**Simple:** A friend holds the only copy of a shared document; you edit it through a link, and changes land in their copy.

### marshal-by-value (marshal-by-value)
**Meaning:** An interop technique where a copy of the object is passed across language boundaries; the original and copy are independent.
**Usage:** "Marshal-by-value serializes the struct and sends a copy to the calling context."
**Related:** interop, copy, serialize, send
**Plain:** A technique where a copy of an object is sent across to another program or language, so the original and the copy change independently.
**Simple:** You photocopy a recipe for a friend; when they scribble on their copy, your original stays clean.

### GC interop (garbage collection interop)
**Meaning:** Facilities that coordinate garbage collection between a language's runtime and unmanaged code; prevents premature collection or leaks.
**Usage:** "The .NET GC interop ensures that unmanaged memory is not collected while referenced by managed code."
**Related:** FFI, garbage collection, lifetime, pinning
**Plain:** When code in one language passes data to code that runs outside its automatic cleanup, the cleanup system is told about it. That way it neither throws away data still in use nor forgets to free it.
**Simple:** You lend a library book to a friend. The librarian marks it as lent, so nobody shelves or discards it until it comes back.

### pinning (pinning)
**Meaning:** Preventing the garbage collector from moving a managed object in memory; required when passing objects to unmanaged code.
**Usage:** "Pinning the array prevents the GC from relocating it during the FFI call."
**Related:** GC interop, unmanaged, FFI, memory
**Plain:** Pinning tells the automatic memory cleaner not to move an object while outside code is using it. Outside code holds the object's exact address, so moving it would break things.
**Simple:** You tape a map to the table so it can't slide while a friend traces a route on it with a pen.

### demangling (demangling)
**Meaning:** The process of converting a mangled symbol name back to a human-readable form; language-specific tool.
**Usage:** "Run `c++filt` to demangle the symbol `_Z3 fooi` into `void foo(int)`."
**Related:** name mangling, symbol, linker, restore
**Plain:** Compilers turn function names into coded strings with extra details packed in. Demangling turns that coded string back into the readable name and its inputs.
**Simple:** A label reads "Z3fooi". A decoder card turns it back into "foo, takes one whole number" so you can understand it.

### exported symbol (exported symbol)
**Meaning:** A function or variable that is made available from a shared library or module for use by other modules.
**Usage:** "The exported symbol `math_sqrt` is available to any linked module."
**Related:** symbol, ABI, library, function
**Plain:** An exported symbol is a function or variable that a shared code package deliberately makes available by name, so other programs or parts can use it.
**Simple:** A bakery puts some cakes in the front window for anyone to buy, while other recipes stay in the back kitchen.

### symbol (symbol)
**Meaning:** A name that identifies a function, variable, or other entity in a program's symbol table; used by linkers and debuggers.
**Usage:** "The symbol `main` is the entry point of the program."
**Related:** exported symbol, name, function, linker
**Plain:** A symbol is a name for a function, variable or other piece of a program, stored in a list of names. Tools that join program parts or help find bugs use it.
**Simple:** A school directory lists each student's name next to their classroom, so anyone can find "Maya" without searching every room.

### calling convention (calling convention)
**Meaning:** The rule that governs how function arguments are passed and return values are retrieved; affects ABI compatibility.
**Usage:** "The CDECL calling convention passes arguments right-to-left on the stack."
**Related:** ABI, compatibility, struct layout, name mangling
**Plain:** A calling convention is the agreed rule for how a function receives its inputs and hands back its result. Code built with different rules can't call each other correctly.
**Simple:** Two people pass boxes. One expects the heaviest first, the other sends the lightest first, and everything ends up in the wrong place.

### struct layout (struct layout)
**Meaning:** The memory layout of a struct in; affects ABI compatibility and marshaling between languages.
**Usage:** "The struct layout must match between C and Rust to ensure correct FFI calls."
**Related:** ABI, calling convention, memory, alignment
**Plain:** Struct layout is the order, size and spacing of the fields of a grouped record in memory. Two languages sharing that record must agree on it exactly, or they read the wrong values.
**Simple:** Two friends share a pill organizer. One thinks Monday is the left slot, the other thinks it's the right, so the wrong pills get taken.

### data conversion (data conversion)
**Meaning:** The process of transforming data from one type or format to another, typically across language boundaries in FFI.
**Usage:** "The FFI layer handles data conversion from Python's int to C's long long."
**Related:** marshalling, FFI, type mapping, transform
**Plain:** Data conversion changes a value from one type or format to another, often when it passes between code written in different languages.
**Simple:** You hand a price in dollars to a shop abroad, and the cashier turns it into euros before ringing it up.

### type mapping (type mapping)
**Meaning:** The specification of how types in one language correspond to types in another; essential for correct FFI.
**Usage:** "The type mapping says C `int` maps to Java `int` and C `double` maps to Java `double`."
**Related:** FFI, data conversion, marshalling, type
**Plain:** Type mapping is the list that says which kind of value in one language matches which kind in another, so data passed between them keeps its meaning.
**Simple:** A size chart says a US shoe size 9 matches European size 42, so your order fits wherever you buy.

### shared library (shared library)
**Meaning:** A library that is loaded at runtime and provides functions and data that can be used by multiple programs; .so on Linux, .dll on Windows.
**Usage:** "Load the shared library with `ctypes.CDLL('libm.so')` to access math functions."
**Related:** FFI, library, .so, runtime
**Plain:** A shared library is a package of ready-made code that programs load while running. Many programs can use the same copy instead of each carrying their own.
**Simple:** One family recipe book sits on the kitchen shelf, and everyone cooking that day pulls it down instead of writing their own.

### dynamic loading (dynamic loading)
**Meaning:** Loading a shared library at runtime rather than link-time; enables FFI and plugin systems.
**Usage:** "The runtime performs dynamic loading of the plugin shared library on startup."
**Related:** FFI, plugin, shared library, runtime
**Plain:** Dynamic loading means a program brings in a code package while it is already running, rather than having it built in beforehand. This makes add-ons possible.
**Simple:** A game is already running when you install a new map pack, and the game picks it up without being rebuilt.

### plugin system (plugin system)
**Meaning:** A framework that allows third-party code to extend the application at runtime; typically uses dynamic loading and FFI.
**Usage:** "The app's plugin system uses dynamic loading and FFI to call plugin functions."
**Related:** dynamic loading, FFI, extension, module
**Plain:** A plugin system lets outside developers add features to an app while it runs, usually by loading their code packages and calling into them.
**Simple:** You add a new filter to a photo editor, and next time you open it, the filter shows up in the menu.

### bridge (bridge)
**Meaning:** A component that mediates communication between two languages or runtime environments; handles marshaling and type conversion.
**Usage:** "The Java bridge handles all FFI calls between Java and C++ code."
**Related:** FFI, marshaling, type conversion, component
**Plain:** A bridge is a piece of code that lets two languages or running environments talk to each other, translating data and types in both directions.
**Simple:** An interpreter stands between two travelers who speak different languages, turning each sentence into the other's words.

### cross-language (cross-language)
**Meaning:** Programming across multiple languages in the same project; often involves FFI, bindings, and interop layers.
**Usage:** "The project uses cross-language FFI to call C++ performance-critical code from Python."
**Related:** FFI, interop, binding, plugin
**Plain:** Cross-language means one project mixes code written in several programming languages, with connecting layers that let those parts call each other.
**Simple:** A band has a pianist reading sheet music and a guitarist reading chord charts, yet they play one song together.

### foreign language interface (FLI)
**Meaning:** A language-specific API for interacting with code written in another language; similar to FFI but often more type-safe.
**Usage:** "The foreign language interface in Guile provides Scheme bindings to C libraries."
**Related:** FFI, API, type-safe, Scheme
**Plain:** A foreign language interface is one language's built-in way to call code written in another language, usually C, and pass data back and forth.
**Simple:** A program in one language uses a ready-made photo tool written in another, through a built-in bridge that passes the pictures across.

### language binding (language binding)
**Meaning:** A set of APIs and tools that allow code written in one language to call functions and use types from another language.
**Usage:** "The Python language binding for the C library provides high-level wrappers around the C API."
**Related:** FFI, binding generator, API, wrapper
**Plain:** A language binding is a set of tools and ready-made functions that let code in one language call functions and use data types from another language.
**Simple:** A universal remote lets you press your own familiar buttons to control a TV made by a different company.

### binding (binding)
**Meaning:** A concrete implementation of a language binding; often generated or hand-written code that bridges two languages.
**Usage:** "The ctypes binding provides access to the C standard library from Python."
**Related:** language binding, C, Python, concrete
**Plain:** A binding is the actual code, written by hand or generated, that connects one language to another so a specific outside package can be used.
**Simple:** A specific adapter plug lets your laptop charger fit one country's wall socket.

### native wrapper (native wrapper)
**Meaning:** A thin layer of code that translates between a language's idioms and a native library's API; often auto-generated.
**Usage:** "The native wrapper translates Rust's Option type to C's NULL for the FFI call."
**Related:** FFI, wrapper, Option, NULL
**Plain:** A native wrapper is a thin layer that turns a low-level package's way of doing things into the usual style of the language calling it. Tools often generate it automatically.
**Simple:** A cover on an old remote replaces its tiny confusing buttons with big labeled ones, but the same remote works underneath.

### ABI versioning (ABI versioning)
**Meaning:** The practice of incrementing the ABI version number when the binary interface changes; informs users of breaking changes.
**Usage:** "The library bumps the ABI version when it changes the struct layout; users must rebuild."
**Related:** ABI, version, breaking, rebuild
**Plain:** ABI versioning means raising a library's version number whenever the way already-built programs connect to it changes. That tells users their programs may break and need rebuilding.
**Simple:** A phone maker changes the charging port and labels it "Model 2", so you know your old cable won't fit.

### symbol versioning (symbol versioning)
**Meaning:** The practice of associating version numbers with symbols in a shared library; supports gradual upgrades.
**Usage:** "The symbol `foo@V2` indicates version 2 of the `foo` function; V1 is deprecated."
**Related:** symbol, version, library, upgrade
**Plain:** Symbol versioning attaches a version label to each function name in a shared library. Old and new versions can live side by side, so programs can upgrade gradually.
**Simple:** A café keeps both the old and new recipe for its muffin, labeled, so regulars can switch whenever they're ready.

### weak symbol (weak symbol)
**Meaning:** A symbol that can be overridden by another definition; used for optional functionality and fusion.
**Usage:** "The weak symbol `optional_feature` provides a default if no strong definition exists."
**Related:** symbol, optional, fusion, strong
**Plain:** A weak symbol is a function or variable definition that gets replaced if another, stronger definition with the same name exists. It often supplies a default for optional features.
**Simple:** A substitute teacher is listed for a class, but if the regular teacher shows up, the substitute steps aside.

### strong symbol (strong symbol)
**Meaning:** A symbol that cannot be overridden; the default definition in a shared library.
**Usage:** "The strong symbol `math_sqrt` is the primary square root function; weak variants are optional."
**Related:** symbol, weak, optional, primary
**Plain:** A strong symbol is a normal function or variable definition that wins over weak ones with the same name. A weak definition cannot replace it.
**Simple:** The regular teacher shows up, and the substitute steps aside. The regular teacher always keeps the class.

### symbol table (symbol table)
**Meaning:** A data structure that maps symbol names to their addresses or locations in the program or library.
**Usage:** "The linker uses the symbol table to resolve references between object files."
**Related:** symbol, address, location, linker
**Plain:** A symbol table is a stored list that matches each name in a program or library to where that thing is located.
**Simple:** A mall map lists every shop by name with its floor and spot number, so you can walk straight there.

### relocation (relocation)
**Meaning:** The process of adjusting symbol addresses when a shared library is loaded at a different address than expected.
**Usage:** "The dynamic linker performs relocation to adjust the `foo` symbol to the loaded address."
**Related:** symbol, address, adjust, dynamic linker
**Plain:** Relocation adjusts the addresses inside a shared library after it is loaded somewhere different in memory than planned, so its internal references point to the right places.
**Simple:** You move to a new house, so you update the address on every subscription to make sure the mail still finds you.

### position-independent code (PIC)
**Meaning:** Code that can be loaded at any memory address without relocation; essential for shared libraries.
**Usage:** "Compile the shared library with -fPIC to generate position-independent code."
**Related:** shared library, relocation, address, -fPIC
**Plain:** Position-independent code works correctly wherever it is placed in memory, without needing its addresses fixed afterward. Shared libraries rely on this.
**Simple:** Directions say "two doors left of the bakery" instead of a street number, so they work even if the whole street gets renumbered.

### thunk (thunk)
**Meaning:** A small code fragment that redirects a call to the actual function; used in vtables and FFI trampolines.
**Usage:** "The thunk jumps from the caller's code to the real implementation in the shared library."
**Related:** call, vtable, FFI, trampoline
**Plain:** A thunk is a tiny piece of code that sits in the way of a call and passes it on to the real function, sometimes adjusting things first.
**Simple:** You call the front desk, and the receptionist instantly transfers you to the right person's phone.

### trampoline (trampoline)
**Meaning:** A small code fragment that redirects execution to another function; often used in FFI and callbacks.
**Usage:** "The trampoline calls the C function from the C++ wrapper; the thunk redirects to it."
**Related:** FFI, thunk, callback, bridge
**Plain:** A trampoline is a small piece of code that sends running code onward to another function. It is often used when one language calls back into another.
**Simple:** You jump on a trampoline at the pool's edge and it bounces you straight into the water.

### sync callback (sync callback)
**Meaning:** A callback that is invoked synchronously, blocking the caller until the operation completes.
**Usage:** "The sync callback blocks until the C function returns; used for simple FFI calls."
**Related:** callback, sync, block, FFI
**Plain:** A sync callback is a function handed to other code that runs it right away, while the caller waits until it finishes before continuing.
**Simple:** You ask a friend to check a fact and stand there waiting until they answer before you keep talking.

### FFI error (FFI error)
**Meaning:** An error that occurs during a foreign function call; often due to type mismatches, null pointers, or memory errors.
**Usage:** "The FFI error indicates a type mismatch: the C function expected a pointer but received an integer."
**Related:** FFI, error, null pointer, memory
**Plain:** An FFI error happens when one language calls code from another and something goes wrong, often a wrong type of value, a missing value, or a memory mistake.
**Simple:** You put a coin into a vending machine slot meant for cards, and the machine jams.

### FFI timeout (FFI timeout)
**Meaning:** A time limit for a foreign function call; prevents hanging if the native code does not return.
**Usage:** "Set the FFI timeout to 5 seconds so the call does not block indefinitely."
**Related:** FFI, timeout, native code, hang
**Plain:** An FFI timeout is a time limit on a call into code from another language. If that code never finishes, the caller stops waiting instead of freezing.
**Simple:** You knock on a door, wait a while, and then leave if nobody answers instead of standing there all night.

### FFI stub (FFI stub)
**Meaning:** Auto-generated code that acts as a proxy for a foreign function; handles argument passing and return value conversion.
**Usage:** "The FFI stub translates the Python list into a C array before calling the native function."
**Related:** FFI, proxy, argument, conversion
**Plain:** An FFI stub is generated go-between code that stands in for a function from another language. It passes the inputs in the right form and converts the result back.
**Simple:** A courier repacks your parcel into the box size another country requires, delivers it, and repacks the reply for you.

### FFI wrapper (FFI wrapper)
**Meaning:** A hand-written or generated class/module that provides a clean interface over raw FFI calls; encapsulates safety checks.
**Usage:** "The FFI wrapper validates the input and translates errors before calling the raw C function."
**Related:** FFI, hand-written, safety, encapsulates
**Plain:** An FFI wrapper is code, written by hand or generated, that puts a clean, easy interface around raw calls into another language and adds safety checks.
**Simple:** A kettle with an automatic shut-off wraps the bare heating element, so you can boil water without touching anything dangerous.

### FFI safe (FFI safe)
**Meaning:** FFI code that respects the language's safety guarantees; avoids undefined behavior and memory unsafety.
**Usage:** "The safe FFI wrapper uses Rust's type system to prevent buffer overflows in the C call."
**Related:** FFI, safe, undefined behavior, memory
**Plain:** FFI safe describes code that calls into another language while still keeping the calling language's safety promises, avoiding unpredictable behavior and memory mistakes.
**Simple:** A child uses a power drill only through a guard that stops it if it slips, so nobody gets hurt.

### FFI unsafe (FFI unsafe)
**Meaning:** FFI code that bypasses the language's safety guarantees; requires manual memory management and type checking.
**Usage:** "The unsafe FFI block allows direct pointer arithmetic; the programmer must ensure correctness."
**Related:** FFI, unsafe, bypass, manual
**Plain:** FFI unsafe describes code that calls into another language without the calling language's safety checks. The programmer must manage memory and check types by hand.
**Simple:** You take the guard off a power saw. It still cuts, but now only your own care keeps your fingers safe.

### FFI platform (FFI platform)
**Meaning:** The operating system or hardware platform that the FFI targets; affects calling convention and binary compatibility.
**Usage:** "The FFI platform is Windows x86-64; the calling convention is Microsoft x64."
**Related:** FFI, platform, OS, calling convention
**Plain:** The FFI platform is the operating system or hardware that calls between languages are built for. It decides how functions pass values and which built programs fit together.
**Simple:** A charger built for one country's sockets works there but won't fit the wall plugs in another country.

### FFI architecture (FFI architecture)
**Meaning:** The overall design of the FFI system; includes binding generation, marshaling, and interop layer components.
**Usage:** "The FFI architecture consists of the binding generator, marshaler, and interop layer working together."
**Related:** FFI, architecture, binding generator, interop layer
**Plain:** FFI architecture is the overall design of a system for calling between languages, including the parts that generate connecting code, convert data, and link the two sides.
**Simple:** A house's plan shows where pipes, wires and rooms go, so plumbers and electricians know how everything connects.

### FFI best practice (FFI best practice)
**Meaning:** Recommended guidelines for writing correct and maintainable FFI code; language- and platform-dependent.
**Usage:** "Always check the return value of FFI calls; use safe wrappers to avoid memory unsafety."
**Related:** FFI, guideline, correct, maintainable
**Plain:** FFI best practices are recommended habits for writing code that calls between languages correctly and keeps it easy to maintain. They differ by language and platform.
**Simple:** Before driving abroad, you check which side of the road they use and always buckle up.

### FFI anti-pattern (FFI anti-pattern)
**Meaning:** A common but incorrect or harmful approach to FFI; should be avoided.
**Usage:** "Directly passing raw pointers between languages without type checking is an FFI anti-pattern."
**Related:** FFI, anti-pattern, incorrect, type checking
**Plain:** An FFI anti-pattern is a common but wrong or harmful way of calling between languages, one that developers should avoid.
**Simple:** Handing a stranger a key to your whole house just so they can water one plant.

### FFI future (FFI future)
**Meaning:** Emerging trends and research directions in FFI; safer type systems, better tooling, and more modular designs.
**Usage:** "Future FFI systems may offer zero-cost abstractions, automatic marshaling, and improved error messages."
**Related:** FFI, research, safer, tooling
**Plain:** FFI future refers to where calling between languages is heading: research toward safer type checks, better tools and more modular designs.
**Simple:** Engineers sketch chargers that will fit any phone automatically, so nobody has to carry adapters.

### API (application programming interface)
**Meaning:** The functions, types and rules a library or module exposes for other code to call. Callers depend on this surface, so changing it can break them even if the internals improve.
**Usage:** "Keep the helper private, once it's in the public API we have to support it."
**Related:** library, ABI, semantic versioning, encapsulation
**Plain:** The agreed set of requests one piece of software accepts from another. API stands for application programming interface.
**Simple:** A car's pedals and wheel are what you use. The engine behind them can be rebuilt without you relearning to drive.

### dependency
**Meaning:** External code that your program needs to build or run, usually a library declared with a version in a manifest file and fetched by a package manager. Each one brings updates and risks to manage.
**Usage:** "Do we really want a dependency for ten lines of date formatting?"
**Related:** transitive dependency, package manager, lockfile, semantic versioning
**Plain:** Code written by someone else that your program can't work without.
**Simple:** A coffee machine needs a particular capsule: if the capsule maker changes it, your machine is affected.

### transitive dependency
**Meaning:** A library your project doesn't request directly but gets because one of your dependencies needs it. It can cause version conflicts or security issues, and lockfiles record the exact versions.
**Usage:** "We don't import it ourselves, it's a transitive dependency of the HTTP client."
**Related:** dependency, lockfile, DLL hell (version conflict), software bill of materials
**Plain:** Something your program needs only because something else it uses needs it.
**Simple:** You invite a friend, who brings a partner, who brings a dog. You never asked for the dog, but it is here.

### C ABI
**Meaning:** The binary conventions of C on a given platform: how arguments are passed, how structs are laid out and how symbols are named. Most languages can call it, so it serves as the common meeting point between them.
**Usage:** "Expose the Rust library over the C ABI and Python, Go and C# can all call it."
**Related:** calling convention, ownership across FFI, foreign function interface, name mangling
**Plain:** A shared low-level agreement that lets programs written in different languages call each other. ABI means application binary interface.
**Simple:** A standard wall socket: appliances from different makers all work because the plug shape and voltage are agreed.

### wrapper library
**Meaning:** A library that puts a friendlier or safer interface around another one, for example idiomatic classes over a raw C API. It adds convenience but can lag behind the original's features.
**Usage:** "Use the wrapper library so you don't have to free the handles yourself."
**Related:** adapter pattern, facade pattern, language binding, API (application programming interface)
**Plain:** A more comfortable layer over existing code, so you don't deal with its awkward parts.
**Simple:** A phone case with a handle and buttons makes the same phone easier to hold.

### SWIG
**Meaning:** A tool that reads C and C++ declarations, often with an interface file, and generates glue code so that languages such as Python, Java or Ruby can call them. The name stands for Simplified Wrapper and Interface Generator.
**Usage:** "We regenerate the bindings with SWIG whenever the C header changes."
**Related:** pybind11 and nanobind, language binding, code generation, C ABI
**Plain:** A program that automatically writes the connecting code between C software and other programming languages.
**Simple:** A machine that reads a parts catalog and makes the right adapter for each customer's socket.

### pybind11 and nanobind
**Meaning:** C++ libraries for writing Python extension modules, exposing functions and classes with a few lines of binding code. nanobind comes from the author of pybind11 and aims for smaller binaries and faster builds.
**Usage:** "Wrap the C++ solver with pybind11 and call it from the notebook."
**Related:** SWIG, extension module, language binding, ownership across FFI
**Plain:** Tools that let Python use fast code written in C++.
**Simple:** A dashboard that puts simple knobs on a powerful engine, so the driver never opens the hood.

### P/Invoke (DllImport, LibraryImport)
**Meaning:** The .NET mechanism for calling functions in native libraries. You declare the signature in C# with DllImport, or with the source-generated LibraryImport, and the runtime converts the arguments.
**Usage:** "The crash is a P/Invoke signature mismatch, that parameter is a pointer, not an int."
**Related:** marshaling, C ABI, string conversion across FFI, native library
**Plain:** A way for C# programs to use code from libraries written outside the .NET world.
**Simple:** Dialing an outside line from an office phone: you enter the exact number, and the system connects you beyond the building.

### Foreign Function and Memory API (Project Panama)
**Meaning:** A Java API for calling native functions and accessing memory outside the heap without writing JNI glue in C. Arenas control how long that memory lives, and it came out of Project Panama.
**Usage:** "With the Foreign Function and Memory API we can drop the JNI shim entirely."
**Related:** JNI, C ABI, off-heap memory, P/Invoke (DllImport, LibraryImport)
**Plain:** A newer way for Java to use code and memory outside its own managed world.
**Simple:** A direct door into the workshop next door, where before you had to build a passage yourself.

### serialization
**Meaning:** Converting in-memory objects into bytes or text, such as JSON, so they can be stored or sent and rebuilt later. Things like open files, functions or cyclic references may need special handling.
**Usage:** "Serialization fails because the object holds a database connection."
**Related:** deserialization, JSON, schema, protocol buffers
**Plain:** Turning data a program is using into a form that can be saved or sent.
**Simple:** Writing down your chess position on paper so a friend can set up the same board elsewhere.

### deserialization
**Meaning:** Rebuilding objects from serialized bytes or text. Input must be treated as untrusted, since formats that can create arbitrary types, such as Python's pickle, can run code while loading.
**Usage:** "Never use pickle deserialization on uploads, switch to JSON with validation."
**Related:** serialization, input validation, JSON.parse and JSON.stringify, schema
**Plain:** Reading saved or received data and turning it back into something the program can work with.
**Simple:** Following assembly instructions to rebuild a shelf from its box, after checking the parts are what they claim.

### JSON
**Meaning:** A text format for data with objects, arrays, strings, numbers, booleans and null, which almost every language can read and write. It has no comments or date type, and large integers may lose precision in some parsers.
**Usage:** "The Go service and the Python job just exchange JSON."
**Related:** serialization, schema, YAML, JSON.parse and JSON.stringify
**Plain:** A simple written format for sharing data that different programs all understand. JSON stands for JavaScript Object Notation.
**Simple:** A standard shipping form that every country's clerks can fill in and read.

### embedding a scripting language
**Meaning:** Including an interpreter such as Lua or Python inside a larger application, which exposes some of its functions to scripts. Behavior can then change without recompiling the host program.
**Usage:** "Embed Lua and let customers write their own pricing rules, sandboxed."
**Related:** plugin, sandboxing, C ABI, domain-specific language
**Plain:** Putting a small language inside a big program so people can customize it without rebuilding it.
**Simple:** A sewing machine that reads pattern cards: new designs need a new card, not a new machine.

### ownership across FFI
**Meaning:** The agreement about which side frees memory or handles passed between languages. Memory should be released by the same allocator that created it, and garbage-collected sides must keep objects alive while native code uses them.
**Usage:** "Rust allocated that string, so give it back to a Rust free function, don't call free from C."
**Related:** C ABI, memory leak, use-after-free, string conversion across FFI
**Plain:** When two languages share data, someone has to be clearly responsible for cleaning it up, exactly once. FFI means foreign function interface.
**Simple:** A borrowed casserole dish goes back to its owner. If you both assume the other washes it, trouble follows.

### exceptions across language boundaries
**Meaning:** Exceptions and panics generally must not pass through a C interface into another runtime, where the result may be a crash or undefined behavior. Catch them at the boundary and convert them to error codes or the target language's exceptions.
**Usage:** "Wrap every exported function in try and catch and return an error code."
**Related:** C ABI, call stack, error as value, ownership across FFI
**Plain:** An error raised in one language can't simply jump into another, so it has to be translated at the border.
**Simple:** A spoken warning is useless to someone who only reads sign language, so someone must translate it at the doorway.

### string conversion across FFI
**Meaning:** Translating strings between language representations, which differ in encoding, such as UTF-8 or UTF-16, and in marking length by a field or a terminating zero byte. It usually means copying and deciding who frees the copy.
**Usage:** "The text is garbled because we pass UTF-16 to a function that expects null-terminated UTF-8."
**Related:** character encoding, ownership across FFI, marshaling, C ABI
**Plain:** Different languages store text differently, so it must be converted when handed from one to another.
**Simple:** Dates written day first must be rewritten month first before a form from another country accepts them.

### IDL (interface definition language)
**Meaning:** A language-neutral description of types and operations, from which tools generate matching code for different languages. Examples are Protocol Buffers definitions and Web IDL.
**Usage:** "Change the IDL file first, then regenerate the client and server stubs."
**Related:** code generation, protocol buffers, schema, language binding
**Plain:** One shared description of how parts talk to each other, used to write the code for each language.
**Simple:** An architect's drawing that a carpenter and an electrician both work from, each in their own trade.

### WebAssembly Component Model (WIT, WASI)
**Meaning:** A specification that lets WebAssembly modules built from different languages interact through typed interfaces with strings, records and results. WIT describes those interfaces, and WASI defines standard system interfaces built on them.
**Usage:** "Define the plugin interface in WIT and people can write plugins in Rust or Python."
**Related:** IDL (interface definition language), WebAssembly from JavaScript, sandboxing, C ABI
**Plain:** A standard way for small compiled building blocks from different languages to plug into each other.
**Simple:** Toy bricks from different factories that share one stud pattern can be built into the same house.

### DLL hell (version conflict)
**Meaning:** Conflicts where programs or libraries need incompatible versions of the same shared library, so installing or updating one breaks another. The name comes from Windows DLLs, but the problem occurs in any dependency system.
**Usage:** "Two plugins want different major versions of the same library, welcome to DLL hell."
**Related:** transitive dependency, semantic versioning, dependency, static linking
**Plain:** Different programs want different editions of the same shared part, and only one can be in place.
**Simple:** Two roommates share one thermostat and each needs a different temperature to keep their plants alive.
