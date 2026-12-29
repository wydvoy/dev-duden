# C#, Java, Kotlin and Swift

Everyday features and pitfalls of the main managed and mobile languages.

### LINQ (Language Integrated Query)
**Meaning:** C# query operators such as Where, Select and GroupBy that work on collections, databases and other sources. Queries are usually deferred: they run when enumerated, and run again each time, so call ToList to keep a result.
**Usage:** "That LINQ query hits the database twice because we enumerate it twice; add a ToList."
**Related:** lazy evaluation, map-filter-reduce, expression tree, C#
**Plain:** A way to ask questions about lists of data directly in C# code, such as pick, sort and group.
**Simple:** A standing order at the bakery: nothing is baked until you come, and it's baked anew each time.

### expression tree (C# Expression)
**Meaning:** A data structure that represents code, usually a lambda, so a program can inspect it at runtime instead of just running it. LINQ providers translate expression trees into SQL, which is why arbitrary C# methods inside such a query may fail.
**Usage:** "The provider can't turn that helper method into SQL, because it only sees the expression tree."
**Related:** LINQ, AST, lambda, ORM
**Plain:** Code kept as a readable description, so another tool can translate it instead of running it.
**Simple:** Handing over the recipe rather than the cake, so another kitchen can cook it their way.

### nullable reference types (NRT, C# nullable context)
**Meaning:** A C# 8 feature that, once enabled, treats reference types as non-null by default and warns where null may slip in; string? marks the ones that may be null. The checks happen only at compile time, so null can still arrive from unannotated code.
**Usage:** "Enable nullable reference types in the new project and treat the warnings as errors."
**Related:** nullable type, null safety, non-null assertion, C#
**Plain:** A setting that makes C# warn you wherever a value might be missing.
**Simple:** A parcel form where every field is required unless it is marked "optional".

### IDisposable and using (dispose pattern)
**Meaning:** The .NET interface for releasing resources such as files or connections deterministically, instead of waiting for the garbage collector. A using statement or declaration calls Dispose at the end of the scope, even after an exception.
**Usage:** "Wrap the stream in a using, or the file stays locked until the garbage collector runs."
**Related:** RAII, context manager, garbage collection, finalizer / destructor
**Plain:** A standard way to give things back as soon as you are finished with them.
**Simple:** Returning the meeting room key when you leave, not when cleaning staff find it weeks later.

### ConfigureAwait (ConfigureAwait(false))
**Meaning:** A .NET method that controls whether the code after an await resumes on the captured context, such as the UI thread. Libraries use ConfigureAwait(false) to avoid that hop and the deadlocks caused by blocking on async code; ASP.NET Core has no such context.
**Usage:** "Add ConfigureAwait(false) in the library, since callers with a UI thread can deadlock."
**Related:** async/await, deadlock, thread pool, UI dispatcher
**Plain:** A setting that says whether a paused task must continue in the same place where it started.
**Simple:** After a break, taking any free desk instead of waiting for your old one.

### async void
**Meaning:** A C# async method that returns void instead of a Task, so callers cannot await it or catch its exceptions, which can crash the process. It is meant only for event handlers.
**Usage:** "Change that helper from async void to async Task, because its exception just took down the app."
**Related:** async/await, event handler, ConfigureAwait, fire and forget
**Plain:** A background job nobody can wait for, whose failures cannot be handled normally.
**Simple:** Posting a letter without a return address: if it gets lost, nobody can tell you.

### Span and Memory (`Span<T>`, `ReadOnlySpan<T>`)
**Meaning:** .NET types that represent a slice of contiguous memory from arrays, strings, the stack or native buffers without copying. `Span<T>` can live only on the stack, so it cannot be a class field or cross an await; `Memory<T>` is the storable alternative.
**Usage:** "Parse the header with a ReadOnlySpan of chars instead of creating a substring for every field."
**Related:** std::span, array slice, stack allocation vs heap allocation, garbage collection
**Plain:** A way to look at part of some data without making a copy of it.
**Simple:** Reading a paragraph through a cut-out card instead of photocopying the page.

### partial class
**Meaning:** A C# class whose definition is split across several files that the compiler merges into one. It mainly lets generated code and handwritten code share a class without editing the same file.
**Usage:** "The designer regenerates its half of the partial class, so keep your logic in the other file."
**Related:** source generator, class, build-time code generation, C#
**Plain:** One item described in several files that are joined together when the program is built.
**Simple:** A binder with two authors: each keeps their own section, and readers see one book.

### C# union types
**Meaning:** A C# 15 feature, shipped with .NET 11, in which a union declaration lists a fixed set of case types a value may hold. Conversions from each case are implicit, and the compiler checks that a switch over the union covers all of them.
**Usage:** "Model the payment result as a C# union type, so a new case breaks the build wherever it's not handled."
**Related:** sum type, union type, exhaustiveness check, structural pattern matching
**Plain:** A way to say that a value is exactly one of a few listed kinds, with a check that none is forgotten.
**Simple:** A traffic light: red, yellow or green, and your rules must cover all three.

### Java Stream API (java.util.stream)
**Meaning:** A Java API for processing sequences with chained operations such as filter, map and collect. Intermediate steps are lazy until a terminal operation runs, a stream can be used only once, and parallel streams share a common thread pool.
**Usage:** "That Java stream does nothing because there's no terminal operation at the end."
**Related:** map-filter-reduce, lazy evaluation, LINQ, method chaining
**Plain:** A way to send a list through a series of steps in Java. Nothing moves until you ask for the result.
**Simple:** A conveyor belt that only starts when someone stands at the end with a box.

### virtual threads (Project Loom)
**Meaning:** Lightweight Java threads, final since Java 21, that the JVM schedules onto a few operating system threads. When one blocks on I/O its carrier thread is freed, so simple blocking code scales to very many connections; CPU-bound work gains nothing.
**Usage:** "Switch the request handlers to virtual threads and drop the pool size limit, but cap the database connections."
**Related:** green thread, function coloring, thread pool, JVM
**Plain:** Very cheap workers inside a Java program, so there can be one for every waiting task.
**Simple:** One phone line shared by a thousand callers on hold: nobody occupies it while just waiting.

### PECS (producer extends, consumer super, Java wildcards)
**Meaning:** A mnemonic for Java's wildcard types: use ? extends T for a collection you only read from and ? super T for one you only write to. It makes APIs accept more types while staying type-safe.
**Usage:** "By PECS the source parameter should be a list of ? extends Number, then integer lists work too."
**Related:** variance, covariance, contravariance, bounded type
**Plain:** A memory aid for whether a list hands things out or takes things in.
**Simple:** A fruit stand may sell from an apple crate, but the compost bin accepts any plant waste.

### Kotlin scope functions (let, run, with, apply, also)
**Meaning:** Five Kotlin standard library functions that run a block with an object as its context. They differ in whether the object is called this or it, and whether the result is the object or the block's value; nesting them quickly hurts readability.
**Usage:** "Use apply to configure the request, because it returns the request object itself."
**Related:** lambda, extension method, builder pattern, null safety
**Plain:** Small Kotlin helpers for doing several things with one object without repeating its name.
**Simple:** Picking up one tool and doing all its jobs before putting it back.

### companion object
**Meaning:** An object declared inside a Kotlin class whose members are called through the class name, similar to static members in Java. It is a real object, so it can implement interfaces; Java callers need @JvmStatic for true static methods.
**Usage:** "Put the factory function in the companion object, so callers can write Session.create()."
**Related:** static member, singleton pattern, factory pattern, Kotlin
**Plain:** A shared helper that belongs to a Kotlin class as a whole, not to each item made from it.
**Simple:** The front desk of a hotel: one for the building, not one per room.

### lateinit
**Meaning:** A Kotlin modifier for a non-null var that will be assigned after construction, for example by a framework or in test setup. Reading it too early throws an UninitializedPropertyAccessException; it is not allowed for primitive types such as Int.
**Usage:** "The test fails because the lateinit repository is read before the setup method runs."
**Related:** null safety, definite initialization, uninitialized memory, dependency injection
**Plain:** A promise that a value will be filled in later. Using it before that causes an error.
**Simple:** A nameplate ordered for the door: fine, as long as nobody needs to read it before it arrives.

### some and any (Swift opaque and existential types)
**Meaning:** Swift keywords for using protocols as types: some P stands for one specific hidden type, while any P is a box that can hold any conforming type. some allows static dispatch and keeps type identity; any is more flexible but costs an indirection.
**Usage:** "Return some View here, and use any Shape only for the mixed array."
**Related:** protocol-oriented programming, impl Trait, trait object, existential type
**Plain:** Two ways to describe a thing by its abilities: one fixed kind you don't name, or a mix of kinds.
**Simple:** "The same mystery driver every day" versus "whichever driver is free".
