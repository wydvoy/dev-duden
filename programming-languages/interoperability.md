### FFI (foreign function interface)
**Meaning:** A mechanism provided by a programming language to call functions or libraries written in another language; bridges the runtime boundary.
**Usage:** "We use ctypes to call the C library's qsort from Python."
**Related:** binding generator, name mangling, ABI, marshalling, pinvoke, dynamic loading

### binding generator (binding generator)
**Meaning:** A tool that automatically generates language-specific wrappers around a C/C++ library's API; reduces manual FFI boilerplate.
**Usage:** "The c2rust generator produces safe Rust FFI bindings from C headers."
**Related:** FFI, name mangling, ABI, marshalling, c2rust, auto-generator

### name mangling (name mangling)
**Meaning:** The convention of encoding additional information into a function or symbol name to support overloading, namespaces, and language features; varies by compiler.
**Usage:** "C++ mangles `void foo(int)` differently than `void foo(double)` so the linker can distinguish them."
**Related:** demangling, symbol, ABI, exported symbol, compiler, linker

### ABI compatibility (ABI compatibility)
**Meaning:** The ability of two binary modules to be linked together without interface changes; requires matching calling conventions, struct layouts, and name mangling.
**Usage:** "The library maintains ABI compatibility across minor versions by keeping the struct layout stable."
**Related:** calling convention, struct layout, name mangling, binary interface, linkage, compatibility

### marshalling (marshalling / marshaling)
**Meaning:** The process of converting data structures or object state into a format that can be stored or transmitted and reconstructed later; often across language boundaries.
**Usage:** "The ORPC runtime marshals the struct across process boundaries using RPC."
**Related:** serialization, encoding, FFI, data conversion, protocol buffer, binary format

### pinned code (pinned / unsafe code)
**Meaning:** Memory or operations marked as unsafe because they bypass the language's safety guarantees; often used for direct hardware access or FFI.
**Usage:** "The Rust FFI block marks the function as unsafe so the caller must be in an unsafe context."
**Related:** unsafe, FFI, memory safety, soundness, dereference, raw pointer

### native interop (native interop)
**Meaning:** Facilities that allow a language to seamlessly interact with code written in another language, typically C/C++; may include foreign function interfaces and foreign data interfaces.
**Usage:** "Swift's native interop lets you import Objective-C classes directly without a generator."
**Related:** FFI, bridging header, ctypes, JNI, JNA, platform invocation

### interop layer (interop layer)
**Meaning:** A high-level framework that handles the details of cross-language interaction including marshaling, garbage collection interop, and lifetime management.
**Usage:** "The .NET interop layer handles reference counting when calling unmanaged C++ code."
**Related:** FFI, marshaling, GC interop, lifetime, pinning, interop framework

### ctypes (ctypes)
**Meaning:** A Python foreign function library that provides C-compatible data types and allows calling functions in shared libraries.
**Usage:** "Import the C library with ctypes and call `libc.putchar` directly from Python."
**Related:** FFI, binding generator, shared library, foreign function, Python, data type mapping

### jni (Java Native Interface)
**Meaning:** A Java API that allows Java code running in a JVM to call and be called by native applications and libraries written in C, C++, or assembly.
**Usage:** "JNI lets the Java application call a native OpenSSL function for RSA key generation."
**Related:** FFI, native library, JVM, bridge, C++, marshaling, cross-language

### jna (Java Native Access)
**Meaning:** A Java library that allows calling native functions without writing JNI code; uses reflection to determine function signatures.
**Usage:** "JNA provides a simpler alternative to JNI for calling Windows APIs from Java."
**Related:** FFI, native library, Java, reflection, bridge, no native code

### com interop (COM interop)
**Meaning:** Facilities in .NET and other environments for interacting with Component Object Model objects; handles vtables, marshaling, and lifetime.
**Usage:** "Use COM interop to create a Word Document automation from C#."
**Related:** FCOM, RCW, CCW, marshaling, vtable, IDispatch

### active scripting (active script)
**Meaning:** A Windows technology that allows scripts written in supported languages to interact with applications; often used for automation and extensibility.
**Usage:** "The host application uses Active Scripting to let JavaScript plugins control its behavior."
**Related:** script engine, JScript, VBScript, host, automation, extensibility

### corelink (corelink)
**Meaning:** A generic term for cross-language communication layers that handle data conversion, type mapping, and runtime interop; varies by platform.
**Usage:** "The corelink subsystem in the engine routes messages between the C# game logic and C++ physics."
**Related:** FFI, interop, messaging, data conversion, bridge, cross-language

### foreign data interface (FDI)
**Meaning:** A mechanism for exchanging data between languages; handles type mapping, conversion, and lifetime between managed and unmanaged memory.
**Usage:** "The foreign data interface passes a C struct by value from Rust to C# without copying."
**Related:** FFI, data conversion, type mapping, lifetime, managed, unmanaged

### marshal-by-reference (marshal-by-reference)
**Meaning:** An interop technique where an object is accessed by reference across language boundaries; the object lives in one process but is referenced from another.
**Usage:** "Marshal-by-reference allows the client to call methods on the remote server object as if it were local."
**Related:** interop, reference, remote, proxy, distributed, object

### marshal-by-value (marshal-by-value)
**Meaning:** An interop technique where a copy of the object is passed across language boundaries; the original and copy are independent.
**Usage:** "Marshal-by-value serializes the struct and sends a copy to the calling context."
**Related:** interop, copy, serialize, send, independent, original

### GC interop (garbage collection interop)
**Meaning:** Facilities that coordinate garbage collection between a language's runtime and unmanaged code; prevents premature collection or leaks.
**Usage:** "The .NET GC interop ensures that unmanaged memory is not collected while referenced by managed code."
**Related:** FFI, garbage collection, lifetime, pinning, unmanaged, managed

### pinning (pinning)
**Meaning:** Preventing the garbage collector from moving a managed object in memory; required when passing objects to unmanaged code.
**Usage:** "Pinning the array prevents the GC from relocating it during the FFI call."
**Related:** GC interop, unmanaged, FFI, memory, prevent, move

### demangling (demangling)
**Meaning:** The process of converting a mangled symbol name back to a human-readable form; language-specific tool.
**Usage:** "Run `c++filt` to demangle the symbol `_Z3 fooi` into `void foo(int)`."
**Related:** name mangling, symbol, compiler, linker, human-readable, restore

### exported symbol (exported symbol)
**Meaning:** A function or variable that is made available from a shared library or module for use by other modules.
**Usage:** "The exported symbol `math_sqrt` is available to any linked module."
**Related:** symbol, ABI, linkage, library, function, variable

### symbol (symbol)
**Meaning:** A name that identifies a function, variable, or other entity in a program's symbol table; used by linkers and debuggers.
**Usage:** "The symbol `main` is the entry point of the program."
**Related:** exported symbol, name, function, variable, linker, debug

### calling convention (calling convention)
**Meaning:** The rule that governs how function arguments are passed and return values are retrieved; affects ABI compatibility.
**Usage:** "The CDECL calling convention passes arguments right-to-left on the stack."
**Related:** ABI, compatibility, struct layout, name mangling, argument, return

### struct layout (struct layout)
**Meaning:** The memory layout of a struct in; affects ABI compatibility and marshaling between languages.
**Usage:** "The struct layout must match between C and Rust to ensure correct FFI calls."
**Related:** ABI, compatibility, calling convention, memory, marshaling, alignment

### data conversion (data conversion)
**Meaning:** The process of transforming data from one type or format to another, typically across language boundaries in FFI.
**Usage:** "The FFI layer handles data conversion from Python's int to C's long long."
**Related:** marshalling, encoding, FFI, type mapping, format, transform

### type mapping (type mapping)
**Meaning:** The specification of how types in one language correspond to types in another; essential for correct FFI.
**Usage:** "The type mapping says C `int` maps to Java `int` and C `double` maps to Java `double`."
**Related:** FFI, data conversion, marshalling, type, correspond, essential

### shared library (shared library)
**Meaning:** A library that is loaded at runtime and provides functions and data that can be used by multiple programs; .so on Linux, .dll on Windows.
**Usage:** "Load the shared library with `ctypes.CDLL('libm.so')` to access math functions."
**Related:** FFI, library, .so, .dll, runtime, load

### dynamic loading (dynamic loading)
**Meaning:** Loading a shared library at runtime rather than link-time; enables FFI and plugin systems.
**Usage:** "The runtime performs dynamic loading of the plugin shared library on startup."
**Related:** FFI, plugin, shared library, load, runtime, link-time

### plugin system (plugin system)
**Meaning:** A framework that allows third-party code to extend the application at runtime; typically uses dynamic loading and FFI.
**Usage:** "The app's plugin system uses dynamic loading and FFI to call plugin functions."
**Related:** dynamic loading, FFI, extension, module, hook, architecture

### bridge (bridge)
**Meaning:** A component that mediates communication between two languages or runtime environments; handles marshaling and type conversion.
**Usage:** "The Java bridge handles all FFI calls between Java and C++ code."
**Related:** FFI, interop, marshaling, type conversion, mediator, component

### cross-language (cross-language)
**Meaning:** Programming across multiple languages in the same project; often involves FFI, bindings, and interop layers.
**Usage:** "The project uses cross-language FFI to call C++ performance-critical code from Python."
**Related:** FFI, interop, binding, plugin, multi-language, integration

### foreign language interface (FLI)
**Meaning:** A language-specific API for interacting with code written in another language; similar to FFI but often more type-safe.
**Usage:** "The foreign language interface in Guile provides Scheme bindings to C libraries."
**Related:** FFI, API, type-safe, bindings, C, Scheme

### language binding (language binding)
**Meaning:** A set of APIs and tools that allow code written in one language to call functions and use types from another language.
**Usage:** "The Python language binding for the C library provides high-level wrappers around the C API."
**Related:** FFI, binding generator, API, wrapper, C, Python

### binding (binding)
**Meaning:** A concrete implementation of a language binding; often generated or hand-written code that bridges two languages.
**Usage:** "The ctypes binding provides access to the C standard library from Python."
**Related:** language binding, API, wrapper, C, Python, concrete

### native wrapper (native wrapper)
**Meaning:** A thin layer of code that translates between a language's idioms and a native library's API; often auto-generated.
**Usage:** "The native wrapper translates Rust's Option type to C's NULL for the FFI call."
**Related:** FFI, wrapper, translation, Option, NULL, translate

### ABI versioning (ABI versioning)
**Meaning:** The practice of incrementing the ABI version number when the binary interface changes; informs users of breaking changes.
**Usage:** "The library bumps the ABI version when it changes the struct layout; users must rebuild."
**Related:** ABI, compatibility, version, breaking, increment, rebuild

### symbol versioning (symbol versioning)
**Meaning:** The practice of associating version numbers with symbols in a shared library; supports gradual upgrades.
**Usage:** "The symbol `foo@V2` indicates version 2 of the `foo` function; V1 is deprecated."
**Related:** symbol, version, library, deprecation, gradual, upgrade

### weak symbol (weak symbol)
**Meaning:** A symbol that can be overridden by another definition; used for optional functionality and fusion.
**Usage:** "The weak symbol `optional_feature` provides a default if no strong definition exists."
**Related:** symbol, override, optional, fusion, strong, definition

### strong symbol (strong symbol)
**Meaning:** A symbol that cannot be overridden; the default definition in a shared library.
**Usage:** "The strong symbol `math_sqrt` is the primary square root function; weak variants are optional."
**Related:** symbol, weak, override, optional, fusion, primary

### symbol table (symbol table)
**Meaning:** A data structure that maps symbol names to their addresses or locations in the program or library.
**Usage:** "The linker uses the symbol table to resolve references between object files."
**Related:** symbol, address, location, linker, resolve, reference

### relocation (relocation)
**Meaning:** The process of adjusting symbol addresses when a shared library is loaded at a different address than expected.
**Usage:** "The dynamic linker performs relocation to adjust the `foo` symbol to the loaded address."
**Related:** symbol, address, adjust, dynamic linker, load, expected

### position-independent code (PIC)
**Meaning:** Code that can be loaded at any memory address without relocation; essential for shared libraries.
**Usage:** "Compile the shared library with -fPIC to generate position-independent code."
**Related:** shared library, relocation, address, -fPIC, compile, loading

### thunk (thunk)
**Meaning:** A small code fragment that redirects a call to the actual function; used in vtables and FFI trampolines.
**Usage:** "The thunk jumps from the caller's code to the real implementation in the shared library."
**Related:** call, redirect, vtable, FFI, trampoline, jump

### trampoline (trampoline)
**Meaning:** A small code fragment that redirects execution to another function; often used in FFI and callbacks.
**Usage:** "The trampoline calls the C function from the C++ wrapper; the thunk redirects to it."
**Related:** call, redirect, FFI, thunk, callback, bridge

### callback (callback)
**Meaning:** A function passed to another function or FFI call that will be invoked later; often used for completion handlers.
**Usage:** "Pass a callback to the C function so it notifies the caller when the operation completes."
**Related:** FFI, call, invoke, completion, handler, asynchronous

### async callback (async callback)
**Meaning:** A callback that is invoked asynchronously, typically after an operation completes; used in FFI and event-driven code.
**Usage:** "The async callback is invoked when the C function finishes; the JS runtime resumes."
**Related:** callback, async, FFI, completion, handler, event-driven

### sync callback (sync callback)
**Meaning:** A callback that is invoked synchronously, blocking the caller until the operation completes.
**Usage:** "The sync callback blocks until the C function returns; used for simple FFI calls."
**Related:** callback, sync, block, FFI, synchronous, immediate

### FFI error (FFI error)
**Meaning:** An error that occurs during a foreign function call; often due to type mismatches, null pointers, or memory errors.
**Usage:** "The FFI error indicates a type mismatch: the C function expected a pointer but received an integer."
**Related:** FFI, error, type mismatch, null pointer, memory, call

### FFI timeout (FFI timeout)
**Meaning:** A time limit for a foreign function call; prevents hanging if the native code does not return.
**Usage:** "Set the FFI timeout to 5 seconds so the call does not block indefinitely."
**Related:** FFI, timeout, native code, block, prevent, hang

### FFI stub (FFI stub)
**Meaning:** Auto-generated code that acts as a proxy for a foreign function; handles argument passing and return value conversion.
**Usage:** "The FFI stub translates the Python list into a C array before calling the native function."
**Related:** FFI, proxy, argument, conversion, auto-generated, translate

### FFI wrapper (FFI wrapper)
**Meaning:** A hand-written or generated class/module that provides a clean interface over raw FFI calls; encapsulates safety checks.
**Usage:** "The FFI wrapper validates the input and translates errors before calling the raw C function."
**Related:** FFI, hand-written, safety, encapsulates, checks, raw

### FFI safe (FFI safe)
**Meaning:** FFI code that respects the language's safety guarantees; avoids undefined behavior and memory unsafety.
**Usage:** "The safe FFI wrapper uses Rust's type system to prevent buffer overflows in the C call."
**Related:** FFI, safe, undefined behavior, memory, type system, prevent

### FFI unsafe (FFI unsafe)
**Meaning:** FFI code that bypasses the language's safety guarantees; requires manual memory management and type checking.
**Usage:** "The unsafe FFI block allows direct pointer arithmetic; the programmer must ensure correctness."
**Related:** FFI, unsafe, bypass, manual, pointer arithmetic, correctness

### FFI platform (FFI platform)
**Meaning:** The operating system or hardware platform that the FFI targets; affects calling convention and binary compatibility.
**Usage:** "The FFI platform is Windows x86-64; the calling convention is Microsoft x64."
**Related:** FFI, platform, OS, hardware, calling convention, x64

### FFI architecture (FFI architecture)
**Meaning:** The overall design of the FFI system; includes binding generation, marshaling, and interop layer components.
**Usage:** "The FFI architecture consists of the binding generator, marshaler, and interop layer working together."
**Related:** FFI, architecture, design, binding generator, marshaler, interop layer

### FFI best practice (FFI best practice)
**Meaning:** Recommended guidelines for writing correct and maintainable FFI code; language- and platform-dependent.
**Usage:** "Always check the return value of FFI calls; use safe wrappers to avoid memory unsafety."
**Related:** FFI, guideline, correct, maintainable, safe wrapper, avoid

### FFI anti-pattern (FFI anti-pattern)
**Meaning:** A common but incorrect or harmful approach to FFI; should be avoided.
**Usage:** "Directly passing raw pointers between languages without type checking is an FFI anti-pattern."
**Related:** FFI, anti-pattern, incorrect, harmful, avoid, type checking

### FFI future (FFI future)
**Meaning:** Emerging trends and research directions in FFI; safer type systems, better tooling, and more modular designs.
**Usage:** "Future FFI systems may offer zero-cost abstractions, automatic marshaling, and improved error messages."
**Related:** FFI, research, evolution, safer, tooling, modular
