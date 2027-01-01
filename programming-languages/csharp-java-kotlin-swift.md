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

### C# (C Sharp)
**Meaning:** A statically typed, garbage-collected, mainly object-oriented language from Microsoft that runs on .NET. It is used for web services, desktop and mobile apps and for scripting games in Unity.
**Usage:** "The backend is C#, and the same team writes the Unity tools."
**Related:** .NET, CLR (Common Language Runtime), NuGet, Roslyn analyzer
**Plain:** A popular programming language from Microsoft for building many kinds of software.
**Simple:** An all-round family car: it handles office commutes, long trips and the odd weekend adventure.

### Kotlin
**Meaning:** A statically typed language from JetBrains that runs on the JVM and can also compile to JavaScript or native code. It is concise, checks nullability in its type system and is Google's preferred language for Android.
**Usage:** "New Android screens are written in Kotlin, the old ones are still Java."
**Related:** JVM (Java Virtual Machine), Kotlin coroutines (suspend function), Kotlin Multiplatform (KMP), val vs var
**Plain:** A modern programming language that works together with Java and is widely used for Android apps.
**Simple:** A newer dialect that old Java speakers understand, with shorter sentences and fewer common slips.

### Swift
**Meaning:** A compiled, statically typed language created by Apple for iOS, macOS and its other platforms, also usable on Linux and elsewhere. It has optionals, value types and automatic reference counting.
**Usage:** "The iPhone app is all Swift now, apart from one old wrapper."
**Related:** Objective-C, Swift Package Manager (SwiftPM), raw pointer
**Plain:** Apple's main programming language for making iPhone and Mac apps.
**Simple:** If you want to build furniture for Apple's house, this is the toolset its makers hand you.

### Objective-C
**Meaning:** A superset of C that adds classes and Smalltalk-style message sending, long the main language for Apple platforms. It is still found in older code and frameworks and interoperates with Swift.
**Usage:** "We call the legacy Objective-C class from Swift through a bridging header."
**Related:** Swift, header file (.h, .hpp), Swift Package Manager (SwiftPM)
**Plain:** An older programming language for Apple devices that many long-running apps still contain.
**Simple:** The old wiring in a renovated house: new work uses newer parts, but the two are still connected.

### .NET
**Meaning:** Microsoft's open source, cross-platform development platform with a runtime, standard libraries, SDK and compilers for C#, F# and Visual Basic. The older .NET Framework is the Windows-only predecessor.
**Usage:** "Check whether that library targets modern .NET or only .NET Framework."
**Related:** C# (C Sharp), CLR (Common Language Runtime), NuGet, Native AOT (ahead-of-time .NET)
**Plain:** The foundation that programs written in C# and related languages are built and run on.
**Simple:** A fully equipped workshop with tools, materials and a power supply that several kinds of craftspeople share.

### JVM (Java Virtual Machine)
**Meaning:** The virtual machine that loads and runs Java bytecode, managing memory and compiling hot code to machine code. It lets Java, Kotlin, Scala and other languages run on any system with a suitable JVM.
**Usage:** "Give the JVM more heap or it will spend its life collecting garbage."
**Related:** Java bytecode (.class file), just-in-time compilation (JIT, HotSpot), class loader, JDK and JRE
**Plain:** A program that acts as a standard computer inside your computer, so the same code runs on different systems.
**Simple:** An interpreter at each border who lets the same traveler be understood in every country.

### CLR (Common Language Runtime)
**Meaning:** The execution engine of .NET, which loads assemblies, compiles their intermediate language to machine code, manages memory with a garbage collector and handles exceptions and type safety.
**Usage:** "The CLR JIT-compiles the method on its first call, that's why the first request is slower."
**Related:** .NET, C# (C Sharp), just-in-time compilation (JIT, HotSpot), JVM (Java Virtual Machine)
**Plain:** The engine that actually runs C# programs and tidies up unused memory while they work.
**Simple:** A stage crew that sets up scenery and clears away props, so the actors only have to play their parts.

### JDK and JRE
**Meaning:** The JDK (Java Development Kit) contains the compiler and tools for building Java programs plus a runtime. A JRE (Java Runtime Environment) is only what is needed to run them, and many vendors now ship mainly JDKs.
**Usage:** "The build fails because the machine only has a JRE, install a JDK."
**Related:** JVM (Java Virtual Machine), Java bytecode (.class file), Maven and Gradle
**Plain:** One package is for making Java programs, the smaller one only for running them.
**Simple:** A full baking kit with oven and mixing tools, versus just the toaster to warm what someone else baked.

### Java bytecode (.class file)
**Meaning:** The platform-independent instruction format that the Java compiler writes into .class files and the JVM verifies and executes. Other JVM languages compile to the same format, which is how they call each other.
**Usage:** "That class was compiled for a newer bytecode version than our runtime supports."
**Related:** JVM (Java Virtual Machine), JAR file, class loader, just-in-time compilation (JIT, HotSpot)
**Plain:** The halfway form of a Java program: no longer readable text, not yet instructions for a specific processor.
**Simple:** Sheet music: no longer the composer's idea, not yet sound, and any suitable orchestra can play it.

### JAR file
**Meaning:** A Java archive in zip format that bundles class files, resources and a manifest. It is how Java libraries are distributed, and with a main class in the manifest it can be run with java -jar.
**Usage:** "Ship it as a single JAR with all the dependencies inside."
**Related:** classpath (ClassNotFoundException), Java bytecode (.class file), Maven and Gradle
**Plain:** One file that packs up all the pieces of a Java program or library.
**Simple:** A lunch box holding the whole meal, easy to carry and hand to someone else.

### classpath (ClassNotFoundException)
**Meaning:** The list of directories and JAR files where the JVM and compiler look for classes and resources. When a class requested at run time is not found there, you get errors such as ClassNotFoundException or NoClassDefFoundError.
**Usage:** "The driver JAR isn't on the classpath, that's your ClassNotFoundException."
**Related:** class loader, JAR file, Maven and Gradle, Java module system (JPMS, module-info.java)
**Plain:** The list of places where Java searches for the pieces it needs. A missing place means a missing piece.
**Simple:** You only search the drawers on your list, so the scissors in an unlisted drawer stay unfound.

### class loader
**Meaning:** The JVM component that finds a class's bytes and turns them into a loaded class when first needed. Class loaders form a hierarchy, and the same class loaded by two of them counts as two different types.
**Usage:** "The cast fails because each plugin's class loader loaded its own copy of that interface."
**Related:** classpath (ClassNotFoundException), JVM (Java Virtual Machine), ClassCastException (InvalidCastException), JAR file
**Plain:** The part of Java that fetches each piece of a program at the moment it is first needed.
**Simple:** A stagehand brings each prop from storage only when a scene calls for it.

### just-in-time compilation (JIT, HotSpot)
**Meaning:** Compiling bytecode to machine code while the program runs, focusing on the parts executed most. HotSpot, the common JVM, starts by interpreting, then optimizes hot methods using what it has observed.
**Usage:** "Run a warm-up before benchmarking, otherwise you're measuring the interpreter and not the JIT."
**Related:** JVM (Java Virtual Machine), Java bytecode (.class file), GraalVM native image, Native AOT (ahead-of-time .NET)
**Plain:** The program gets faster as it runs, because the busiest parts are translated into the processor's own language.
**Simple:** A cook who reads a new recipe line by line but learns the dishes ordered all day by heart.

### GraalVM native image
**Meaning:** A tool that compiles a Java application ahead of time into a native executable that starts quickly and uses less memory. Reflection and other dynamic features may need extra configuration because unused code is left out.
**Usage:** "The native image starts almost instantly, but we had to register the reflective classes."
**Related:** just-in-time compilation (JIT, HotSpot), JVM (Java Virtual Machine), Native AOT (ahead-of-time .NET), Spring (Spring Boot)
**Plain:** A way to turn a Java program into a ready-to-run file that needs no separate Java installation.
**Simple:** A ready meal cooked in advance: quick to serve, but you can't change the ingredients at the table.

### Maven and Gradle
**Meaning:** The two main build tools for JVM projects. They download dependencies, compile, test and package code, with Maven configured in an XML pom file and Gradle in Groovy or Kotlin scripts.
**Usage:** "Bump the version in the pom, or in the Gradle build file on the other project."
**Related:** JAR file, JDK and JRE, NuGet, classpath (ClassNotFoundException)
**Plain:** Tools that fetch the outside code a Java project needs and assemble everything into a finished program.
**Simple:** A site manager who orders the materials and runs the building steps in the right order.

### NuGet
**Meaning:** The package manager for .NET, with packages distributed as .nupkg files from nuget.org or private feeds. Projects list their package references, and restore downloads them.
**Usage:** "Restore the NuGet packages first, the build can't find the JSON library."
**Related:** .NET, C# (C Sharp), Maven and Gradle, Swift Package Manager (SwiftPM)
**Plain:** A shop and delivery service for reusable code that C# projects can plug in.
**Simple:** An app store, except the items are building blocks for programmers.

### Swift Package Manager (SwiftPM)
**Meaning:** The official tool for managing Swift dependencies and building packages, described by a Package.swift manifest. Xcode integrates it, and it fetches packages from Git repositories or registries.
**Usage:** "Add it through Swift Package Manager, we're moving away from the other dependency tool."
**Related:** Swift, NuGet, Maven and Gradle
**Plain:** A helper that collects outside code for a Swift app and builds it all together.
**Simple:** A grocery service that reads your ingredient list and delivers exactly those items before you cook.

### Spring (Spring Boot)
**Meaning:** A widely used Java framework built around dependency injection, with modules for web, data and security. Spring Boot adds auto-configuration and an embedded server so applications start with little setup.
**Usage:** "It's a Spring Boot service, annotate the class and the container wires it up."
**Related:** annotation (C# attribute), Lombok, Maven and Gradle, JAR file
**Plain:** A large ready-made foundation for building Java server programs, which handles much of the setup for you.
**Simple:** A prefabricated house frame with wiring and plumbing in place, so you mainly furnish the rooms.

### Lombok
**Meaning:** A Java library that generates code such as getters, setters, constructors and builders at compile time from annotations. It cuts boilerplate but needs tool support and hooks into compiler internals.
**Usage:** "Add @Getter from Lombok instead of writing twenty methods by hand."
**Related:** annotation (C# attribute), Java record, Spring (Spring Boot)
**Plain:** A helper that writes the repetitive parts of Java code for you when the program is built.
**Simple:** A stamp that fills in your return address on every envelope so you don't write it each time.

### public static void main
**Meaning:** The classic signature of a Java program's entry point, public static void main(String[] args). public lets the launcher call it, static needs no object and void returns nothing. Newer Java versions also allow shorter forms.
**Usage:** "Find the class with public static void main, that's where the app starts."
**Related:** JVM (Java Virtual Machine), JAR file, top-level statements, JShell
**Plain:** The traditional line that tells Java where to begin running a program.
**Simple:** The "start here" arrow on a board game: without it, nobody knows which square to begin on.

### NullPointerException (NPE)
**Meaning:** The Java exception thrown when code calls a method or reads a field through a reference that is null. It is prevented by checking inputs, avoiding null returns or using types such as Optional.
**Usage:** "NPE on line 42, the user lookup returns null for unknown IDs."
**Related:** Java Optional (java.util.Optional), NullReferenceException, autoboxing (Integer vs int)
**Plain:** The program tries to use something that isn't there and reports an error.
**Simple:** You pick up the TV remote to press a button, but the spot where it should be is empty.

### NullReferenceException
**Meaning:** The .NET exception thrown when C# code accesses a member through a reference that is null. Nullable reference types let the compiler warn about many such cases before run time.
**Usage:** "Turn on nullable reference types and the compiler will point out where this NullReferenceException comes from."
**Related:** NullPointerException (NPE), C# (C Sharp), init and required members, Elvis operator
**Plain:** A C# program tries to do something with an object that was never put there.
**Simple:** Trying to open the door of a car that hasn't been delivered yet.

### ConcurrentModificationException
**Meaning:** A Java exception thrown when a collection is structurally changed while being iterated, often by the same thread inside a for-each loop. Use the iterator's remove, removeIf or a concurrent collection instead.
**Usage:** "You're removing from the list inside the for loop, hence the ConcurrentModificationException."
**Related:** Java Collections Framework (ArrayList, HashMap), concurrent collection (concurrent hash map), ArrayList vs LinkedList
**Plain:** A list was changed while the program was still going through it, so Java stops and complains.
**Simple:** Someone removes pages while you are reading through the stack, and you lose your place.

### ClassCastException (InvalidCastException)
**Meaning:** An exception raised when an object is cast to a type it is not an instance of, called ClassCastException in Java and InvalidCastException in .NET. Type checks or generics usually prevent it.
**Usage:** "Check with instanceof before casting, that list holds mixed types."
**Related:** instanceof (pattern matching for instanceof), class loader, NullPointerException (NPE)
**Plain:** The program insists something is of one kind when it is really another.
**Simple:** Trying to play a cookbook in a DVD player because you were sure it was a movie.

### StackOverflowError and OutOfMemoryError
**Meaning:** Java errors for exhausted resources. StackOverflowError usually means recursion that is too deep, and OutOfMemoryError means the JVM cannot allocate more, often because the heap is full of objects still referenced.
**Usage:** "StackOverflowError is your recursion, OutOfMemoryError is probably that cache that never evicts."
**Related:** JVM (Java Virtual Machine), thread dump, setjmp and longjmp
**Plain:** The program ran out of working space: either too many steps stacked on each other or too much data kept.
**Simple:** A pile of plates that reaches the ceiling, or a garage so full that nothing else fits in.

### Java Collections Framework (ArrayList, HashMap)
**Meaning:** Java's standard interfaces and classes for groups of objects, such as List, Set, Map and Queue, with implementations like ArrayList, HashSet and HashMap plus utility methods.
**Usage:** "Declare it as List, and pick ArrayList only where you create it."
**Related:** ArrayList vs LinkedList, ConcurrentModificationException, concurrent collection (concurrent hash map), autoboxing (Integer vs int)
**Plain:** Ready-made containers in Java for keeping lists, unique items and key-value pairs.
**Simple:** A set of storage boxes of different shapes: one keeps order, one refuses doubles, one files by label.

### ArrayList vs LinkedList
**Meaning:** ArrayList stores elements in a resizable array with fast access by index, while LinkedList chains separate nodes and is cheap to change only at a position already reached. In practice ArrayList is usually faster and uses less memory.
**Usage:** "Just use ArrayList, the LinkedList walks node by node on every get."
**Related:** Java Collections Framework (ArrayList, HashMap), std::vector, ConcurrentModificationException
**Plain:** Two kinds of list: one keeps items side by side in numbered slots, the other links each item to the next.
**Simple:** Numbered cinema seats you can walk straight to, versus a treasure hunt where each clue leads to the next.

### StringBuilder
**Meaning:** A mutable text buffer in Java and .NET for building a string piece by piece without creating a new string at each step. It matters mostly for concatenation in loops, and Java's version is not thread-safe.
**Usage:** "Use a StringBuilder in that loop instead of += on the string."
**Related:** std::string, Java Collections Framework (ArrayList, HashMap), thread safety (thread-safe)
**Plain:** A scratchpad for putting text together efficiently before producing the finished sentence.
**Simple:** Adding words to a whiteboard instead of rewriting the whole sheet of paper for every new word.

### Java Optional (java.util.Optional)
**Meaning:** A container object that either holds a non-null value or is empty, used mainly as a return type to show that a result may be missing. It prompts callers to decide what to do in the empty case.
**Usage:** "Return an Optional from findById so nobody forgets the not-found case."
**Related:** NullPointerException (NPE), method reference (::), Elvis operator
**Plain:** A box that may or may not contain a result, so you have to check before using it.
**Simple:** A gift box that might be empty: you open it and plan for both cases.

### Java record
**Meaning:** A compact class declaration for carrying data, where listing the components generates final fields, a constructor, accessors, equals, hashCode and toString. Objects held in those fields can still be mutable.
**Usage:** "Make the DTO a record and delete sixty lines of boilerplate."
**Related:** Lombok, Kotlin data class, C# record (with expression), final, finally and finalize
**Plain:** A short way in Java to describe a bundle of values that can't be swapped out after creation.
**Simple:** A printed ticket: seat, date and time are fixed once issued.

### autoboxing (Integer vs int)
**Meaning:** Java's automatic conversion between primitives like int and wrapper objects like Integer. Comparing wrappers with == checks identity, not value, and unboxing a null throws a NullPointerException.
**Usage:** "It works up to 127 and then == fails, that's autoboxing and cached Integer objects."
**Related:** Java Collections Framework (ArrayList, HashMap), NullPointerException (NPE), final, finally and finalize
**Plain:** Java silently wraps plain numbers in objects and unwraps them again, which can make comparisons surprising.
**Simple:** Two gift boxes each holding a 50 dollar bill are different boxes, even though the money inside is the same.

### functional interface (Supplier, Consumer, Predicate)
**Meaning:** A Java interface with exactly one abstract method, which a lambda or method reference can implement. Supplier produces a value, Consumer takes one and Predicate answers true or false.
**Usage:** "Accept a Predicate so callers can pass their own filter as a lambda."
**Related:** method reference (::), default method, C# delegate (Func, Action)
**Plain:** A slot in Java for one action, so you can hand a small piece of behavior to other code.
**Simple:** A job ad with exactly one duty: whoever can do that one thing fits the position.

### method reference (::)
**Meaning:** Java syntax that points to an existing method or constructor where a lambda would be expected, such as String::length or System.out::println.
**Usage:** "Replace the lambda with a method reference, it reads better."
**Related:** functional interface (Supplier, Consumer, Predicate), C# delegate (Func, Action), Java Optional (java.util.Optional)
**Plain:** A short way to say "use that existing action here" without writing it out again.
**Simple:** Saying "do it like on page 12" instead of copying the instructions.

### default method
**Meaning:** A method with a body declared in a Java interface with the default keyword. Implementing classes inherit it, which lets an interface gain methods without breaking existing implementations.
**Usage:** "Add it as a default method so the old implementations still compile."
**Related:** functional interface (Supplier, Consumer, Predicate), sealed, virtual and override in C#, annotation (C# attribute)
**Plain:** A ready-made behavior that comes with an agreement, used unless a class writes its own.
**Simple:** A new phone setting ships with a sensible preset, so nobody has to configure it for the phone to work.

### synchronized keyword
**Meaning:** A Java keyword that makes a method or block run while holding an object's intrinsic lock, so only one thread at a time can be in code guarded by that lock. It also makes changes visible to the next thread that takes it.
**Usage:** "Synchronize on a private lock object, not on this."
**Related:** monitor (monitor object), reentrant lock (recursive mutex), Java memory model (JMM), deadlock
**Plain:** A Java word that lets only one part of a program at a time run a protected section.
**Simple:** A single talking stick for a group: only its holder speaks, and hears what the previous holder wrote down.

### ExecutorService
**Meaning:** A Java interface for running submitted tasks, usually on a thread pool, returning futures and offering controlled shutdown. Since Java 19 it is also AutoCloseable.
**Usage:** "Shut the ExecutorService down, otherwise its threads keep the JVM running."
**Related:** executor, CompletableFuture, thread starvation (thread pool exhaustion), synchronized keyword
**Plain:** A manager in Java that takes jobs and gives them to a team of ready workers.
**Simple:** A temp agency: you hand over tasks, get a slip for each result, and close the account when done.

### CompletableFuture
**Meaning:** A Java class representing an asynchronous result that can be completed by code and chained with further steps, combined with others and given error handling. Without a specified executor, its async methods typically use the common pool.
**Usage:** "Chain it with thenApply instead of blocking on get."
**Related:** ExecutorService, promise chaining, task (async task), functional interface (Supplier, Consumer, Predicate)
**Plain:** A placeholder for a result that isn't ready, where you can already list what to do once it is.
**Simple:** Leaving instructions with a neighbor: when the parcel arrives, bring it in and water the plants.

### Java memory model (JMM)
**Meaning:** The part of the Java specification that defines what values a thread may see when memory is shared. It rests on happens-before relations created by locks, volatile fields and thread start and join.
**Usage:** "Without volatile there's no happens-before, so the memory model promises nothing."
**Related:** visibility (memory visibility), synchronized keyword, double-checked locking
**Plain:** The rulebook for when one part of a Java program is sure to see what another part wrote.
**Simple:** A colleague is only sure to know your change once it has gone through the shared handover log.

### Java module system (JPMS, module-info.java)
**Meaning:** The Java Platform Module System, introduced in Java 9, where a module-info.java file declares which modules are required and which packages are exported. Packages not exported stay hidden from other modules.
**Usage:** "The package isn't exported in module-info.java, so the other module can't see it."
**Related:** classpath (ClassNotFoundException), package-private, JAR file
**Plain:** A way to group Java code and state what each group needs and what it lets others use.
**Simple:** A shop with a front counter for customers and a stockroom only staff may enter.

### try-with-resources (AutoCloseable)
**Meaning:** A Java try statement that declares resources implementing AutoCloseable and closes them automatically in reverse order when the block ends, even after an exception.
**Usage:** "Wrap the stream in try-with-resources so it gets closed on errors too."
**Related:** final, finally and finalize, ExecutorService, C# (C Sharp)
**Plain:** Java closes files and connections for you when a section of code is done.
**Simple:** A fridge door on a spring shuts behind you, even if you walk off in a hurry.

### serialVersionUID
**Meaning:** A static final long field identifying the version of a serializable Java class. If the value in saved data differs from the loaded class, deserialization fails with InvalidClassException.
**Usage:** "Declare serialVersionUID yourself, or a small class change can break old stored objects."
**Related:** annotation (C# attribute), Java record, ClassCastException (InvalidCastException)
**Plain:** A version number that checks saved data still matches the program trying to read it.
**Simple:** A key with a model number: if the lock has been changed to another model, the old key is refused.

### final, finally and finalize
**Meaning:** Three unrelated Java words: final stops reassignment, overriding or subclassing; finally is a block that runs after try and catch; finalize is a deprecated method once called before garbage collection.
**Usage:** "Close it in finally, and never rely on finalize."
**Related:** try-with-resources (AutoCloseable), sealed, virtual and override in C#, Java record
**Plain:** Three look-alike Java words: one means unchangeable, one means always do this, one is an outdated clean-up hook.
**Simple:** Like "desert", "dessert" and "deserted": nearly the same letters, very different things.

### package-private
**Meaning:** Java's default access level, applied when no modifier is written: the class or member is visible only to code in the same package. Subclasses in other packages cannot see it.
**Usage:** "Leave the helper package-private so tests in the same package can reach it."
**Related:** Java module system (JPMS, module-info.java), annotation (C# attribute), linkage (internal and external linkage)
**Plain:** Code marked this way, by writing nothing, can only be used by neighbors in the same folder-like group.
**Simple:** The office kitchen on your floor: colleagues on that floor use it, people from other floors don't.

### instanceof (pattern matching for instanceof)
**Meaning:** A Java operator that tests whether an object is of a given type. With pattern matching it can bind a typed variable in the same step, as in obj instanceof String s, so no separate cast is needed.
**Usage:** "Use the pattern form of instanceof and drop the cast on the next line."
**Related:** ClassCastException (InvalidCastException), Java record, Kotlin when expression
**Plain:** A question to Java, "is this thing of that kind?", which can also hand it to you ready to use.
**Simple:** Checking whether an animal is a dog and, if so, calling it by a leash you clip on at the same moment.

### JShell
**Meaning:** The interactive Java shell included in the JDK since Java 9. You type declarations and expressions and see results at once, without writing a class or a main method.
**Usage:** "I tried the date formatting in JShell before putting it in the service."
**Related:** JDK and JRE, public static void main, top-level statements
**Plain:** A window where you can try out Java one line at a time and see what happens.
**Simple:** A pocket calculator for code: type something, get the answer, try again.

### C# delegate (Func, Action)
**Meaning:** A type that holds a reference to one or more methods with a matching signature and can be invoked like a method. The built-in Func types return a value and Action types return nothing.
**Usage:** "Pass a Func so the caller decides how to compute the key."
**Related:** C# event, functional interface (Supplier, Consumer, Predicate), std::function
**Plain:** A variable that holds an action, so code can be handed around and run later.
**Simple:** A speed dial button: it stores whom to call, and you press it when the time comes.

### C# event
**Meaning:** A class member built on delegates that lets other objects subscribe with += and be notified when the owner raises it. Forgetting to unsubscribe can keep subscribers alive and leak memory.
**Usage:** "Unsubscribe from the event in Dispose, or the window never gets collected."
**Related:** C# delegate (Func, Action), SynchronizationContext, NullReferenceException
**Plain:** A way for one object to announce that something happened to everyone who signed up.
**Simple:** A newsletter: you subscribe, get each issue, and it keeps arriving until you cancel.

### Task and ValueTask
**Meaning:** .NET types representing an asynchronous operation that can be awaited. Task is the common choice, while ValueTask can avoid an allocation when results are often ready at once but should normally be awaited only once.
**Usage:** "Return Task by default, switch to ValueTask only if profiling says so."
**Related:** task (async task), cancellation token, SynchronizationContext, sync over async
**Plain:** C# objects standing for work that is still under way, which you can wait on for the result.
**Simple:** A reusable receipt you can show again, versus a tear-off stub that is good for one collection.

### SynchronizationContext
**Meaning:** A .NET abstraction for posting work to a particular environment, such as a UI thread. await captures it and resumes there by default, unless ConfigureAwait(false) is used.
**Usage:** "Library code should use ConfigureAwait(false) so it doesn't hop back to the caller's SynchronizationContext."
**Related:** thread affinity, sync over async, Task and ValueTask, main thread
**Plain:** It remembers where a piece of work came from, so the program can continue in the right place afterwards.
**Simple:** A hospital porter takes you for an X-ray and then brings you back to the same ward you came from.

### IEnumerable and yield return
**Meaning:** IEnumerable is the .NET interface for sequences that can be iterated. A method using yield return builds such a sequence lazily, running only as far as needed to produce each next item.
**Usage:** "With yield return we don't load the whole file just to read the first ten lines."
**Related:** deferred execution (LINQ deferred execution), asynchronous iterator (async generator), C# indexer (this[])
**Plain:** A C# way to hand out items one at a time, making each only when asked.
**Simple:** A deli slicer cutting the next slice when you want it, not the whole ham up front.

### deferred execution (LINQ deferred execution)
**Meaning:** The LINQ behavior where operators like Where and Select only describe a query, which runs when results are enumerated. Enumerating twice runs it twice and sees the data as it is then.
**Usage:** "Call ToList once, deferred execution is hitting the database every time we loop."
**Related:** IEnumerable and yield return, C# delegate (Func, Action), C# (C Sharp)
**Plain:** Writing a query does nothing yet. The work happens when you actually ask to see the results.
**Simple:** A shopping list buys nothing until someone takes it to the store, and each trip brings today's stock.

### C# struct vs class
**Meaning:** A struct is a value type, copied on assignment and when passed by value, while a class is a reference type whose variables point to one shared object. Small immutable data suits a struct.
**Usage:** "You changed a copy, it's a struct and not a class."
**Related:** ref, out and in parameters, ref struct, C# record (with expression), autoboxing (Integer vs int)
**Plain:** One kind of object is duplicated when handed over, the other is shared by everyone holding it.
**Simple:** Emailing a file attachment makes a separate copy, while sharing a link lets both edit the same document.

### C# record (with expression)
**Meaning:** A C# type with compiler-generated value equality, printing and copying. The with expression creates a shallow copy with selected properties changed, leaving the original untouched.
**Usage:** "Use order with { Status = Paid } instead of mutating the object."
**Related:** C# struct vs class, init and required members, Java record, Kotlin data class
**Plain:** A data bundle that counts as equal when its contents match, and is easy to copy with one change.
**Simple:** Photocopy a form, change only the date, and keep the original as it was.

### init and required members
**Meaning:** An init accessor lets a property be set only while the object is being created. The required modifier makes the compiler insist that callers set the member during initialization.
**Usage:** "Make Id required and init-only so nobody forgets it or changes it later."
**Related:** C# auto-property (get; set;), C# record (with expression), NullReferenceException
**Plain:** Rules in C# for values that must be filled in at the start or can't be changed afterwards.
**Simple:** A passport application: some fields must be filled in, and the birth date is not editable later.

### C# auto-property (get; set;)
**Meaning:** A property declared with just accessors, such as { get; set; }, for which the compiler creates the hidden backing field. It can later get custom logic without changing how callers use it.
**Usage:** "An auto-property is fine until we need validation in the setter."
**Related:** init and required members, C# indexer (this[]), Lombok
**Plain:** A short way to give an object a value that can be read and written, without extra code.
**Simple:** A mailbox that comes with its own compartment: you post and collect without building the storage.

### C# indexer (this[])
**Meaning:** A member declared with this[...] that lets instances be accessed with square brackets, like an array or dictionary, using any parameter types.
**Usage:** "Add an indexer so you can write config["port"]."
**Related:** C# auto-property (get; set;), IEnumerable and yield return, std::map and std::unordered_map
**Plain:** It lets you look things up inside your own object by putting a number or name in square brackets.
**Simple:** A vending machine where you type B4 to get what is in that slot.

### ref, out and in parameters
**Meaning:** C# modifiers that pass a variable by reference. ref allows reading and writing, out requires the method to assign it before returning, and in passes it read-only.
**Usage:** "TryParse gives the number back through an out parameter."
**Related:** C# struct vs class, ref struct, const reference (const T&)
**Plain:** Ways to let a function work with your original variable instead of a copy.
**Simple:** Lending your notebook to be written in, handing over a blank page to be filled, or showing it read-only.

### ref struct
**Meaning:** A C# struct that is restricted so it can't escape to the managed heap, for example by being boxed or stored in a class field. Span and ReadOnlySpan are ref structs, which lets them point safely at stack memory.
**Usage:** "You can't keep a Span in a field, it's a ref struct."
**Related:** C# struct vs class, ref, out and in parameters, unsafe context in C# (unsafe, fixed)
**Plain:** A special short-lived value that must stay close to the code using it and can't be stored away.
**Simple:** A day visitor pass that may not leave the building, so it can never outlive the visit.

### unsafe context in C# (unsafe, fixed)
**Meaning:** Code marked unsafe may use pointers and pointer arithmetic, and must be enabled in the project. The fixed statement pins an object so the garbage collector won't move it while a pointer refers to it.
**Usage:** "The image filter uses unsafe code and fixed to walk the pixel buffer directly."
**Related:** raw pointer, ref struct, CLR (Common Language Runtime)
**Plain:** A clearly marked area where C# lets you work with memory directly and drops some of its safety checks.
**Simple:** Opening the fuse box: allowed if you label it, but the usual guards are off while your hands are in there.

### dynamic keyword in C#
**Meaning:** A type that bypasses compile-time checking, so member calls are resolved at run time. It helps with COM and loosely typed data, and mistakes only show up as exceptions when the code runs.
**Usage:** "That dynamic hid a typo until production."
**Related:** C# (C Sharp), Roslyn analyzer, CLR (Common Language Runtime)
**Plain:** It tells C# to stop checking a value in advance and find out while running whether an action works.
**Simple:** Ordering "whatever you have that does this" and only learning at the table that there is nothing.

### C# namespace and global using
**Meaning:** A namespace groups related types under a common name, and a using directive lets you refer to them without the full name. A global using applies that import to every file in the project.
**Usage:** "Add a global using for the logging namespace and drop it from every file."
**Related:** top-level statements, using namespace std, NuGet
**Plain:** Names for groups of code, and a way to mention a group once so the whole project can use its short names.
**Simple:** Introducing the "design team" to the whole company once, so everyone can just say first names.

### top-level statements
**Meaning:** A C# feature that lets one file in a project contain statements directly, without declaring a class or Main method. The compiler generates the entry point.
**Usage:** "With top-level statements the whole console tool is ten lines."
**Related:** public static void main, C# namespace and global using, JShell
**Plain:** You can start a C# program by just writing the instructions, without the usual wrapping.
**Simple:** Starting a note with the first sentence instead of first drawing up a cover page.

### sealed, virtual and override in C#
**Meaning:** In C#, methods can only be replaced in a subclass if marked virtual or abstract, and the replacement uses override. sealed forbids inheriting from a class or overriding a method further.
**Usage:** "It isn't virtual, so your new method only hides the base one."
**Related:** override and final specifiers, default method, vtable (virtual method table)
**Plain:** Words that decide whether a more specific version of an object may change how an inherited action works.
**Simple:** A family recipe marked "adapt freely", a cousin's own version, and one marked "never change again".

### Native AOT (ahead-of-time .NET)
**Meaning:** A .NET publishing mode that compiles the application to native code in advance, giving fast startup without a JIT or installed runtime. Code that relies on runtime code generation or heavy reflection may not work.
**Usage:** "We publish the CLI with Native AOT and it starts instantly."
**Related:** .NET, CLR (Common Language Runtime), GraalVM native image, just-in-time compilation (JIT, HotSpot)
**Plain:** A C# program is fully translated before delivery, so it starts quickly and needs no extra installation.
**Simple:** A printed translation handed to the reader, instead of an interpreter translating while you wait.

### Roslyn analyzer
**Meaning:** A component built on the .NET compiler platform (Roslyn) that inspects C# or Visual Basic code during editing and building, reporting diagnostics and often offering code fixes.
**Usage:** "The analyzer turns a forgotten await into a build warning."
**Related:** C# (C Sharp), annotation (C# attribute), dynamic keyword in C#
**Plain:** A checker that reads your C# as you type and points out mistakes or poor habits.
**Simple:** A spell checker for code that underlines the problem and suggests a correction.

### Kotlin data class
**Meaning:** A class declared with data, for which Kotlin generates equals, hashCode, toString, copy and component functions from the properties in its primary constructor.
**Usage:** "Use copy on the data class to change just one field."
**Related:** Java record, C# record (with expression), val vs var, Kotlin sealed class (sealed interface)
**Plain:** A quick way to define a bundle of values that can be compared, printed and copied without extra code.
**Simple:** A contact card template that already knows how to compare, show and duplicate itself.

### Kotlin sealed class (sealed interface)
**Meaning:** A type whose direct subtypes are all known at compile time, because they must be in the same module and package. A when over it can be checked for completeness without an else branch.
**Usage:** "Model the screen state as a sealed interface so when forces us to handle errors."
**Related:** Kotlin when expression, Kotlin object declaration, Kotlin data class, enum class (scoped enumeration)
**Plain:** A fixed family of types: the translator knows every member and can warn if you forget one.
**Simple:** A traffic light has a known set of states, so a driving rule that skips yellow stands out.

### Kotlin when expression
**Meaning:** Kotlin's branching construct, which can match values, ranges, types and conditions and can return a result. Used as an expression it must cover every possible case.
**Usage:** "Replace that if-else ladder with a when and return it directly."
**Related:** Kotlin sealed class (sealed interface), instanceof (pattern matching for instanceof), Elvis operator
**Plain:** A neat way to say "in this case do this, in that case do that" and get a result back.
**Simple:** A coin sorting machine: each coin drops into the slot that matches it, and there is a slot for everything.

### val vs var
**Meaning:** In Kotlin, val declares a reference that cannot be reassigned and var one that can. A val does not make the object it refers to immutable.
**Usage:** "Make it a val, nothing ever reassigns it."
**Related:** Kotlin data class, Kotlin delegated property (by lazy), final, finally and finalize
**Plain:** One word makes a name that stays with its first value, the other a name you can point somewhere new.
**Simple:** A name plate screwed to one locker can't move, though you can still change what is inside the locker.

### Kotlin coroutines (suspend function)
**Meaning:** Kotlin's approach to asynchronous code, where functions marked suspend can pause without blocking their thread. The language provides the suspension mechanism and the kotlinx.coroutines library adds launching, cancellation and dispatching.
**Usage:** "Make the repository call a suspend function instead of using callbacks."
**Related:** CoroutineScope and dispatcher, Kotlin Flow (StateFlow, SharedFlow), coroutine, stackful vs stackless coroutine
**Plain:** A way in Kotlin to write waiting code that reads top to bottom while the app stays responsive.
**Simple:** A waiter takes your order, serves other tables while the food cooks, and returns to you when it is ready.

### CoroutineScope and dispatcher
**Meaning:** A CoroutineScope ties coroutines to a lifetime, so canceling it cancels them. A dispatcher decides which threads run them, such as Main for UI work, Default for computation and IO for blocking calls.
**Usage:** "Launch it in the view model's scope and switch to the IO dispatcher for the file read."
**Related:** Kotlin coroutines (suspend function), Kotlin Flow (StateFlow, SharedFlow), executor, main thread
**Plain:** One setting says how long background jobs may live, the other which workers carry them out.
**Simple:** A festival wristband sets when your crew goes home, and the schedule says which stage each person works.

### Kotlin Flow (StateFlow, SharedFlow)
**Meaning:** A Kotlin coroutine type for asynchronous streams of values. A plain Flow starts producing when collected, StateFlow always holds a current value, and SharedFlow broadcasts values to several collectors.
**Usage:** "Expose the UI state as a StateFlow and collect it in the screen."
**Related:** Kotlin coroutines (suspend function), CoroutineScope and dispatcher, asynchronous iterator (async generator), backpressure
**Plain:** A stream of values that arrive over time, which parts of an app can watch and react to.
**Simple:** A video you start yourself, a scoreboard always showing the latest score, and a radio many people hear at once.

### Elvis operator
**Meaning:** The ?: operator in Kotlin, which returns the left side if it is not null and otherwise evaluates and returns the right side. The right side can also be a return or throw.
**Usage:** "Use the Elvis operator to fall back to an empty string."
**Related:** double-bang operator (!!), platform type (T! in Kotlin), Java Optional (java.util.Optional)
**Plain:** A short way to say "use this, but if there is nothing, use that instead".
**Simple:** Take the window seat, and if there is none, take the aisle.

### double-bang operator (!!)
**Meaning:** The Kotlin not-null assertion, which converts a nullable value to a non-null type and throws a NullPointerException if it is null. Safe calls, the Elvis operator or explicit checks are usually better.
**Usage:** "Every !! in this file is a crash waiting to happen."
**Related:** Elvis operator, NullPointerException (NPE), platform type (T! in Kotlin)
**Plain:** The programmer insists "there is definitely something here", and the program crashes if that is wrong.
**Simple:** Sitting down without looking because you are sure the chair is there.

### Kotlin delegated property (by lazy)
**Meaning:** A property declared with by, whose get and set are handled by another object. by lazy computes the value on first access and caches it, and it is thread-safe by default on the JVM.
**Usage:** "Initialize the client by lazy so tests that never use it don't pay for it."
**Related:** val vs var, Kotlin object declaration, double-checked locking
**Plain:** A value whose handling is passed to a helper, for example one that creates it only when first needed.
**Simple:** A concierge orders your newspaper only the first time you ask and keeps it at the desk afterwards.

### Kotlin object declaration
**Meaning:** The object keyword declares a class with exactly one instance, created on first access. It is used for singletons, and a companion object holds members tied to a class itself.
**Usage:** "Make the registry an object, there's only ever one."
**Related:** static keyword in C and C++, Kotlin delegated property (by lazy), Kotlin sealed class (sealed interface)
**Plain:** A way to define something that exists only once in the whole program.
**Simple:** A building has one reception desk, and everyone who asks for "reception" reaches that same desk.

### platform type (T! in Kotlin)
**Meaning:** The type Kotlin gives values coming from Java code without nullability information, shown as T! in messages. The compiler lets you treat it as nullable or not, so a null can still slip through and crash.
**Usage:** "That getter returns a platform type, declare it as String? to be safe."
**Related:** double-bang operator (!!), Elvis operator, NullPointerException (NPE), annotation (C# attribute)
**Plain:** A value from Java where Kotlin can't tell whether it might be empty, so it trusts the programmer.
**Simple:** An unlabeled box from another warehouse: it may be empty, and you decide whether to check.

### Kotlin inline function (reified, crossinline)
**Meaning:** A function marked inline has its body, and usually its lambdas, copied into each call site. This allows reified type parameters usable at run time, while crossinline forbids a lambda from returning out of the caller.
**Usage:** "Make it inline with a reified type so we can drop the class argument."
**Related:** template instantiation, Kotlin delegated property (by lazy), Kotlin coroutines (suspend function)
**Plain:** The function's contents are pasted where it is used, which saves some overhead and allows extra tricks.
**Simple:** Instead of writing "see appendix", the author prints the paragraph right where it is needed.

### Kotlin Multiplatform (KMP)
**Meaning:** A Kotlin technology for sharing code across Android, iOS, web, desktop and server targets. Common code is written once, and platform-specific parts are supplied separately, for example with expect and actual declarations.
**Usage:** "We share the networking and models with KMP and keep the UI native."
**Related:** Kotlin, Swift, Kotlin coroutines (suspend function), Maven and Gradle
**Plain:** A way to write part of an app once and use it on several kinds of devices.
**Simple:** One cake base baked from one recipe, with different toppings for each occasion.

### Swift optional
**Meaning:** A Swift type, written with a question mark such as String?, that holds either a value or nil. The compiler makes you unwrap it before using the value, so a missing value can't slip into code that expects one.
**Usage:** "The middle name is a Swift optional, so you can't just concatenate it without unwrapping."
**Related:** optional binding (if let, guard let), force unwrap, optional chaining, nil coalescing
**Plain:** A value that might be there or might not. Swift makes the programmer deal with the empty case before using it.
**Simple:** A gift box that may be empty. You have to open it and check before you can play with what's inside.

### optional binding (if let, guard let)
**Meaning:** A Swift construct that checks an optional and, if it holds a value, assigns that value to a new non-optional name. With if let the name lives inside the block, while guard let keeps it available after the guard.
**Usage:** "Use guard let for the user here, then the rest of the function doesn't need any question marks."
**Related:** Swift optional, guard statement, force unwrap, pattern matching
**Plain:** A safe way to say: if there really is a value, give it a name and use it, otherwise do something else.
**Simple:** Checking the mailbox: if there is a letter, you take it out and read it. If not, you just walk back inside.

### force unwrap
**Meaning:** Taking the value out of a Swift optional with an exclamation mark, without checking first. If the optional is nil, the program stops with a runtime crash.
**Usage:** "That crash report points at a force unwrap on the image URL."
**Related:** Swift optional, optional binding (if let, guard let), implicitly unwrapped optional, crash
**Plain:** The programmer promises that a value is there. If the promise is wrong, the app closes on the spot.
**Simple:** Sitting down without looking because you are sure the chair is there. If someone moved it, you hit the floor.

### guard statement
**Meaning:** A Swift statement that requires a condition to be true for execution to continue. Its else block must leave the current scope, for example with return or throw, which keeps the normal path unindented.
**Usage:** "Put a guard at the top for the empty cart and keep the real logic flat."
**Related:** optional binding (if let, guard let), early return, precondition, Swift optional
**Plain:** A check at the start of a piece of code that sends you out right away if something isn't right.
**Simple:** A doorman who turns people without a ticket away at the entrance, so nobody inside has to check again.

### Swift protocol (protocol conformance)
**Meaning:** A Swift declaration of methods and properties that a type promises to provide. Structs, classes, enums and actors can conform, and code written against the protocol works with any of them.
**Usage:** "Add protocol conformance to Comparable and you get sorting for free."
**Related:** protocol extension, interface, generics, protocol-oriented programming
**Plain:** A list of abilities a type signs up to have. Other code can then rely on those abilities without knowing the exact type.
**Simple:** A driving license says you can drive. The rental desk doesn't care whether you are a baker or a pilot.

### protocol extension
**Meaning:** A Swift extension that adds method or computed property implementations to a protocol, so every conforming type gets them. A type can supply its own version of a method the protocol itself requires.
**Usage:** "Put the default logging method in a protocol extension so each service doesn't have to repeat it."
**Related:** Swift protocol (protocol conformance), default method, extension, static dispatch
**Plain:** Ready-made behavior that every type following a rule list receives automatically, without writing it again.
**Simple:** Everyone who joins the gym gets the same starter workout plan, and members who want something else write their own.

### ARC (automatic reference counting)
**Meaning:** Swift's memory management for class instances: the compiler inserts code that counts strong references and frees an object when the count reaches zero. It is not a tracing garbage collector, so reference cycles keep objects alive.
**Usage:** "ARC frees the view model as soon as the screen lets go of it, unless a closure still holds it."
**Related:** retain cycle, weak and unowned, deinitializer, garbage collection
**Plain:** The language keeps count of who still uses each object and throws it away when nobody does. ARC stands for automatic reference counting.
**Simple:** The last person to leave a meeting room switches off the light, because they can see nobody else is still there.

### weak and unowned
**Meaning:** Swift reference kinds that don't increase an object's reference count, used to break retain cycles. A weak reference is optional and becomes nil when the object is freed. Accessing an unowned reference after that stops the program.
**Usage:** "Capture self as weak in that closure, or the controller never gets deallocated."
**Related:** ARC (automatic reference counting), retain cycle, closure capture list, Swift optional
**Plain:** Ways of pointing at an object without keeping it alive. One notices when the object is gone, the other assumes it never will be.
**Simple:** Having a friend's phone number doesn't stop them from moving away. Calling the old number tells you whether they are still there.

### escaping closure (@escaping)
**Meaning:** A closure passed to a Swift function that may be stored or run after the function has returned, such as a completion handler. The parameter must be marked @escaping, and in classes it usually requires care about capturing self.
**Usage:** "The completion has to be escaping because we call it when the download finishes, not before."
**Related:** trailing closure, completion handler, weak and unowned, closure capture list
**Plain:** A piece of code you hand to a function that it keeps and runs later, after the function itself is done.
**Simple:** Leaving a note with the tailor: call me when the suit is ready. You have left the shop long before the call.

### trailing closure
**Meaning:** Swift syntax that lets you write a closure argument after the parentheses of a call when it comes at the end. If it is the only argument, the parentheses can be dropped.
**Usage:** "With trailing closure syntax the button action reads like a normal block of code."
**Related:** closure, escaping closure (@escaping), result builder (@resultBuilder), higher-order function
**Plain:** A neater way of writing a block of code that you give to a function, placed after the call so it is easier to read.
**Simple:** Writing a short address on the envelope but putting the long delivery instructions underneath, where there is room for them.

### Swift enum with associated values
**Meaning:** A Swift enumeration whose cases each carry their own data, for example success with a result or failure with an error. A switch must handle every case and can pull the data out.
**Usage:** "Model the screen state as an enum with associated values: loading, loaded with items, or failed with an error."
**Related:** sum type, pattern matching, discriminated union (tagged union), exhaustive switch
**Plain:** A choice between a fixed set of options where each option can bring its own extra information along.
**Simple:** A delivery update is either shipped with a tracking number, delayed with a reason, or delivered with a time.

### Codable
**Meaning:** A Swift type alias combining the Encodable and Decodable protocols. When a type's properties are Codable, the compiler can generate the conversion to and from formats such as JSON or property lists.
**Usage:** "Just mark the response struct Codable and decode it directly from the data."
**Related:** serialization, deserialization, JSON, CodingKeys
**Plain:** A label that lets Swift turn your data into text that can be saved or sent, and read it back again.
**Simple:** A flat-pack chair with its own instructions: it can be taken apart to fit in a box and rebuilt the same way.

### property wrapper (@Published, @propertyWrapper)
**Meaning:** A Swift type marked @propertyWrapper that adds logic around reading and writing a property, reused by writing its name as an attribute. @Published, for instance, announces every change to subscribers.
**Usage:** "We wrote a property wrapper that clamps the volume between zero and one."
**Related:** computed property, property observer, result builder (@resultBuilder), Swift macros (@Observable)
**Plain:** A reusable add-on for a stored value that does something extra whenever the value is read or changed.
**Simple:** A thermostat dial with a built-in stop: turn it as hard as you like, it never goes past the safe maximum.

### result builder (@resultBuilder)
**Meaning:** A Swift feature that turns the statements in a block into one combined value by calling static build methods on a builder type. SwiftUI relies on it to collect several views written one after another.
**Usage:** "The HTML DSL uses a result builder, so you just list the elements with no commas or append calls."
**Related:** domain-specific language, trailing closure, SwiftUI, property wrapper (@Published, @propertyWrapper)
**Plain:** A trick that lets you list items one under another in code, and the language glues them into one result.
**Simple:** You drop ingredients into a blender one by one and get a single smoothie, without pouring anything together yourself.

### Swift actor
**Meaning:** A Swift reference type that protects its mutable state by letting only one task at a time run on it. Calls from outside are asynchronous and need await, and other work can interleave at suspension points inside the actor.
**Usage:** "Make the image cache an actor and the data race goes away without any locks."
**Related:** MainActor (@MainActor), Sendable, async/await, data race
**Plain:** An object that handles requests one at a time, so two parts of a program can't change its data at once.
**Simple:** A bank teller with one window. Customers queue, and only the teller touches the cash drawer.

### MainActor (@MainActor)
**Meaning:** A global actor in Swift that runs code on the main thread. Marking a type or function @MainActor lets the compiler enforce that user interface updates happen there.
**Usage:** "Annotate the view model with MainActor so the compiler stops us from updating the list from a background task."
**Related:** Swift actor, main thread, Sendable, strict concurrency checking (Swift 6 language mode)
**Plain:** A mark that says this code must run on the one lane of the program that draws the screen.
**Simple:** Only the stage manager moves props during the show. Anyone else with a change has to hand it to them.

### Sendable
**Meaning:** A Swift marker protocol for types whose values can safely cross between concurrent tasks or actors. Value types with Sendable members qualify, while classes need to be immutable or synchronize access themselves.
**Usage:** "The compiler complains that this class isn't Sendable, so we can't pass it into the task."
**Related:** Swift actor, strict concurrency checking (Swift 6 language mode), value type, data race
**Plain:** A label saying this piece of data can be handed to another part of the program running at the same time without trouble.
**Simple:** A photocopy can be given to a colleague safely. The only original, which you are still writing on, cannot.

### strict concurrency checking (Swift 6 language mode)
**Meaning:** Swift compiler analysis that tracks which data crosses task and actor boundaries and reports possible data races at build time. In the Swift 6 language mode these findings are errors.
**Usage:** "Turn on strict concurrency one module at a time before switching the whole app to Swift 6 mode."
**Related:** Sendable, Swift actor, MainActor (@MainActor), data race
**Plain:** A setting that makes the language check, before the app ever runs, that parts working at once can't trip over each other's data.
**Simple:** A planner that refuses to accept a schedule where two teams book the same room at the same hour.

### Swift macros (@Observable)
**Meaning:** Swift code generators that run during compilation and expand an annotation or expression into more source code, which you can inspect. @Observable, for example, rewrites a class so that changes to its properties can be tracked.
**Usage:** "Right-click the Observable macro and expand it if you want to see what it actually generates."
**Related:** code generation, property wrapper (@Published, @propertyWrapper), metaprogramming, boilerplate
**Plain:** A short tag that tells the compiler to write a pile of repetitive code for you while it builds the program.
**Simple:** Stamping a form letter: you press one stamp and the same full paragraph appears, ready to read and check.

### fatalError and precondition
**Meaning:** Swift functions that stop the program on purpose. fatalError always stops with a message, while precondition stops only when its condition is false and stays active in normal release builds.
**Usage:** "Add a precondition that the index is in range, and use fatalError for the branch that should never run."
**Related:** debug assertion, crash, unreachable code marker (unreachable!, assert_never), force unwrap
**Plain:** A way for the programmer to say: if this ever happens, stop immediately, because carrying on would make things worse.
**Simple:** A factory emergency stop that halts the line when a guard is open, rather than letting it run damaged.

### inout parameter
**Meaning:** A Swift parameter marked inout whose changes are written back to the caller's variable when the function returns. The caller passes the variable with an ampersand to show it may be modified.
**Usage:** "Take the array as inout so we sort it in place instead of returning a copy."
**Related:** pass by reference, value type, mutating method, side effect
**Plain:** An input that the function is allowed to change, so you see the new value after it finishes.
**Simple:** Handing your coat to a tailor: you get the same coat back, now with shorter sleeves.
