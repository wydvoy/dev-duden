# C++

C++ language rules, idioms and pitfalls beyond the basics.

### copy elision (RVO, return value optimization)
**Meaning:** Constructing a returned or temporary object directly at its destination instead of copying or moving it. Since C++17 this is guaranteed for unnamed temporaries, while for named local variables (NRVO) it is optional; writing return std::move(x) can prevent it.
**Usage:** "Just return the local vector; copy elision handles it, and std::move only gets in the way."
**Related:** move semantics, copy constructor and copy assignment, return value, as-if rule
**Plain:** The compiler builds a result right where it is needed, so nothing has to be moved afterwards.
**Simple:** Assembling the wardrobe in the bedroom instead of in the garage and carrying it upstairs.

### small string optimization (SSO, small buffer optimization)
**Meaning:** Storing short strings, or other small objects, inside the string object itself instead of allocating heap memory. The maximum length depends on the standard library, and moving such a string still copies its characters.
**Usage:** "Those keys fit the small string optimization, so shortening the prefix removed almost all allocations."
**Related:** allocator, string, cache locality, move semantics
**Plain:** Short texts are kept right where they are used, so no extra memory has to be fetched.
**Simple:** Writing a phone number on your hand instead of fetching a notebook.

### object slicing
**Meaning:** Losing the derived part of an object when it is copied into a variable of its base class by value in C++. Overridden methods then behave like the base version; pass by reference or pointer to avoid it.
**Usage:** "The vector stores Shape by value, so object slicing turns every circle into a plain Shape."
**Related:** polymorphism, pass by value vs pass by reference, virtual method, inheritance
**Plain:** Copying a detailed thing into a simpler container cuts off everything the container has no room for.
**Simple:** Forcing a double-decker bus into a single-storey garage and losing the top floor.

### iterator invalidation
**Meaning:** The situation in which changing a container makes existing iterators, pointers or references to its elements unusable. A growing std::vector may move all its elements, so using an old iterator afterwards is undefined behavior.
**Usage:** "Calling push_back inside the loop causes iterator invalidation; collect the new items first."
**Related:** iterator, dangling pointer, undefined behavior, use-after-free
**Plain:** Changing a list while someone is still pointing into it can leave them pointing at nothing.
**Simple:** A bookmark noted as "page 40" after someone inserted a new chapter at the front.

### noexcept
**Meaning:** A C++ specifier promising that a function will not throw; if an exception escapes anyway, the program calls std::terminate. Marking move constructors noexcept matters because std::vector otherwise copies elements when it grows.
**Usage:** "Mark the move constructor noexcept, or the vector will copy every buffer on resize."
**Related:** exception safety guarantee, move semantics, exceptions, copy elision
**Plain:** A promise that a piece of code will never raise an alarm. If it does anyway, the program stops.
**Simple:** A courier who signs "no returns accepted": faster handling, but no way back if it fails.

### structured bindings
**Meaning:** C++17 syntax, auto [a, b] = expr, that gives names to the parts of a pair, tuple, array or simple struct. Without a reference it binds to a copy of the whole object.
**Usage:** "Use structured bindings in the map loop, so we can write key and value instead of first and second."
**Related:** destructuring, tuple, type deduction, reference
**Plain:** A short way to give each part of a bundled result its own name.
**Simple:** Unpacking a two-item lunch box and naming them "sandwich" and "apple" right away.

### std::optional, std::variant and std::expected
**Meaning:** C++ vocabulary types for a value that may be absent (optional, C++17), one of several types (variant, C++17), or a result or an error (expected, C++23). Dereferencing an empty optional is undefined behavior, while value() throws.
**Usage:** "Return std::expected from the parser instead of a bool plus an out parameter."
**Related:** option type, sum type, result type, exceptions
**Plain:** Containers that say clearly: maybe nothing, one of these kinds, or either a result or an error.
**Simple:** A gift box that is honest on the outside: empty, a surprise from three choices, or a note explaining what went wrong.

### std::span
**Meaning:** A non-owning C++20 view of a contiguous sequence, basically a pointer plus a length. It replaces pointer-and-size parameters and accepts arrays and vectors alike, but it dangles if the underlying memory goes away.
**Usage:** "Take a std::span of bytes here, so callers can pass an array or a vector without copying."
**Related:** string view, array slice, dangling pointer, Span and Memory
**Plain:** A lightweight way to point at a run of items without copying or owning them.
**Simple:** A cardboard frame held over part of a painting: it shows a section but isn't the painting.

### C++ casts (static_cast, dynamic_cast, const_cast, reinterpret_cast)
**Meaning:** Four named conversions that replace the C-style cast: static_cast for related types, dynamic_cast for runtime-checked class casts, const_cast to remove const, and reinterpret_cast to treat an address as pointing to an unrelated type. The names show intent and are easy to search for.
**Usage:** "Replace the C-style cast with static_cast, so the compiler rejects it if the types are unrelated."
**Related:** type conversion, type punning, const correctness, strict aliasing rule
**Plain:** Four clearly named ways to treat one kind of value as another, from harmless to risky.
**Simple:** Four different tools instead of one crowbar for every door.

### most vexing parse
**Meaning:** A C++ ambiguity in which something meant to create an object, such as Timer t(Clock());, is read as a function declaration. Braces avoid it: Timer t{Clock{}};.
**Usage:** "The error about a function type is the most vexing parse, so use braces to construct the timer."
**Related:** declaration vs definition, ambiguity, parser, C++
**Plain:** The computer misreads "make this thing" as "announce that something like this exists".
**Simple:** "Let's eat Grandma": the words are right, but the reader understands something entirely different.

### three-way comparison (spaceship operator, `<=>`)
**Meaning:** The C++20 operator `<=>` that compares two values once and reports less, equal or greater. Defaulting it in a class generates all the relational operators and equality; other languages, such as PHP and Ruby, have the same operator returning -1, 0 or 1.
**Usage:** "Default the spaceship operator and delete the six handwritten comparison functions."
**Related:** operator overloading, equality vs identity, sorting algorithm, C++
**Plain:** One comparison that tells you at once whether something is smaller, equal or bigger.
**Simple:** A balance scale: one weighing tells you left, right or level.

### if constexpr
**Meaning:** A C++17 if statement whose condition is evaluated at compile time; inside a template, the branch not taken is not instantiated. It replaces many uses of SFINAE and tag dispatch with ordinary-looking code.
**Usage:** "Use if constexpr for the integer case, since the other branch doesn't even compile for ints."
**Related:** constexpr, SFINAE, template instantiation, C++ concepts
**Plain:** A choice made while the program is being built, so the unused option never ends up in it.
**Simple:** Deciding between stairs and a ramp while drawing the plans, not after the house is built.

### placement new
**Meaning:** A C++ form of new that constructs an object in memory you already have instead of allocating it. Containers and allocators rely on it; the memory must be large and aligned enough, and the destructor has to be called by hand.
**Usage:** "The arena hands out raw bytes, so construct the entity with placement new."
**Related:** allocator, memory alignment, object lifecycle, object pooling
**Plain:** Building an object on a spot you have already reserved.
**Simple:** Pitching a tent on a campsite you booked earlier: no need to look for land first.

### static initialization order fiasco
**Meaning:** A C++ problem in which global objects in different source files are initialized in an unspecified order, so one may use another before it is constructed. The usual fix is a function-local static, which is created on first use.
**Usage:** "The logger crashes before main because of the static initialization order fiasco; wrap it in a function."
**Related:** constructor, global state, translation unit, singleton pattern
**Plain:** Two things are set up at the start in no fixed order, and one may need the other too early.
**Simple:** Guests arriving before the host has unlocked the door.

### C++ ranges (range adaptors, views)
**Meaning:** The C++20 library for composing operations on sequences, such as filter and transform, as lazy views chained with the pipe symbol. Algorithms accept whole containers instead of iterator pairs; views may dangle if their source is destroyed.
**Usage:** "With C++ ranges you can filter and transform in one chain without a temporary vector."
**Related:** iterator, lazy evaluation, map-filter-reduce, pipe operator
**Plain:** A way to describe steps on a list, such as pick and change, that are only carried out when needed.
**Simple:** A coffee filter stack: water passes through each layer in turn, with no jug in between.

### C++26 static reflection (std::meta, ^^ operator)
**Meaning:** A C++26 language feature that lets code inspect types, members and enums at compile time through the ^^ operator and generate code from the result. It can replace macros and external generators for serialization, enum names and bindings. GCC 16 supports it behind the -freflection flag; the standard itself still awaits a second ISO ballot.
**Usage:** "With static reflection we could drop the enum-to-string macros and the binding generator."
**Related:** reflection, constexpr, template metaprogramming, source generator
**Plain:** A program can look at its own structure while it is being built and write parts of itself.
**Simple:** A factory that reads its own blueprints and prints matching labels for every part.

### C++26 contracts (pre, post, contract_assert)
**Meaning:** C++26 syntax for stating preconditions, postconditions and assertions directly in code. A build can ignore, observe or enforce the checks, so do not rely on a violation stopping the program unless enforcement is guaranteed. The first ISO ballot on C++26 failed in October 2026 amid dispute over contracts; a second one is pending.
**Usage:** "Put the non-empty requirement in a pre contract, so it shows up in the declaration and not only in a comment."
**Related:** contract, precondition, postcondition, assertion
**Plain:** A way to write down what a piece of code expects and promises, so it can be checked automatically.
**Simple:** The terms printed on a rental form, with an inspector who may or may not be on duty.

### header file (.h, .hpp)
**Meaning:** A file holding declarations such as function prototypes, class definitions, macros and templates that other C and C++ files pull in with #include. It tells the compiler what exists, while most function bodies live in source files.
**Usage:** "Don't define that function in the header file, only declare it there."
**Related:** source file (.c, .cpp), include guard (#pragma once), translation unit, one definition rule (ODR)
**Plain:** A file that lists what other parts of a C or C++ program can use, without all the details of how it works.
**Simple:** The menu tells you which dishes you can order. The recipes stay in the back.

### source file (.c, .cpp)
**Meaning:** A file containing function bodies and variable definitions that the compiler turns into an object file, one source file at a time. The linker later combines the object files into a program.
**Usage:** "Move the implementation into the source file, so a change there only recompiles one thing."
**Related:** header file (.h, .hpp), translation unit, linker error (undefined reference, unresolved external symbol)
**Plain:** A file with the actual working instructions of a C or C++ program. Each one is translated for the computer separately.
**Simple:** Each chapter of a book is typeset on its own, and binding them together makes the book.

### translation unit
**Meaning:** One source file after preprocessing, with all its included headers and expanded macros, which the compiler processes as a single piece. Names with internal linkage are private to it.
**Usage:** "Each translation unit that includes this header gets its own copy of the static variable."
**Related:** source file (.c, .cpp), C preprocessor directive (#include, #define, #if), linkage (internal and external linkage)
**Plain:** Everything the translator of the code reads in one go: one file plus all the files pasted into it.
**Simple:** A contract with all its referenced appendices stapled in, read by someone who sees no other contract.

### include guard (#pragma once)
**Meaning:** A mechanism that stops a header's contents from being processed twice in the same translation unit. The classic form wraps the file in #ifndef and #define, while #pragma once is a widely supported but nonstandard shortcut.
**Usage:** "You get a redefinition error because that header has no include guard."
**Related:** header file (.h, .hpp), C preprocessor directive (#include, #define, #if), translation unit
**Plain:** A few lines that make sure a shared file is read only once, even if it is asked for several times.
**Simple:** A stamp on your hand at a fair: once you have it, you aren't charged entry again.

### C preprocessor directive (#include, #define, #if)
**Meaning:** A line starting with # that is handled before actual compilation, to paste in files, define macros or keep and drop code conditionally. It works on text tokens and knows nothing about C++ types or scopes.
**Usage:** "The platform code is behind a #if, so Linux builds never even see it."
**Related:** header file (.h, .hpp), include guard (#pragma once), translation unit
**Plain:** An instruction that edits the program text before it is translated, for example by pasting in another file.
**Simple:** A form letter tool fills in names and cuts optional paragraphs before anything is printed.

### forward declaration
**Meaning:** Announcing that a class or function exists before its full definition is seen. A forward-declared class is enough for pointers and references and can reduce includes, but not for creating objects or accessing members.
**Usage:** "Forward declare the class in the header and include it only in the .cpp file."
**Related:** header file (.h, .hpp), source file (.c, .cpp), linker error (undefined reference, unresolved external symbol)
**Plain:** You tell the translator a name in advance and give the details later.
**Simple:** A seating plan reserves a chair for "the new colleague" before anyone knows more about them.

### one definition rule (ODR)
**Meaning:** The C++ rule that a variable or non-inline function used by a program must be defined exactly once. Classes, templates and inline functions may be defined in several translation units only if the definitions are identical.
**Usage:** "Two different structs with the same name in two files is an ODR violation, even if it links."
**Related:** translation unit, inline variable, multiple definition error (duplicate symbol), header file (.h, .hpp)
**Plain:** Each thing in the program may have only one real description, or copies that match exactly.
**Simple:** A town may list a street on many maps, but there can't be two different streets with that one address.

### linkage (internal and external linkage)
**Meaning:** The property that decides whether a name refers to the same thing across translation units. External linkage makes it usable from other files, while internal linkage, through static or an unnamed namespace, keeps it private to one.
**Usage:** "Give that helper internal linkage so it can't clash with the one in the other file."
**Related:** translation unit, static keyword in C and C++, extern keyword (extern "C"), one definition rule (ODR)
**Plain:** It settles whether a name in one code file can be seen and used from other files.
**Simple:** An office extension works only inside the building, while a public phone number can be called from anywhere.

### extern keyword (extern "C")
**Meaning:** extern on a variable declares that it is defined elsewhere. In C++, extern "C" gives functions C linkage, which turns off name mangling so that C code and other languages can call them.
**Usage:** "Wrap the exports in extern "C" or the loader won't find them by name."
**Related:** linkage (internal and external linkage), header file (.h, .hpp), linker error (undefined reference, unresolved external symbol)
**Plain:** A way to say "this exists somewhere else", or to name functions so other programming languages can find them.
**Simple:** A note saying "the ladder is in the neighbor's shed" tells you it exists without putting a second one in yours.

### static keyword in C and C++
**Meaning:** A keyword with several jobs: at file level it keeps a name private to the translation unit, inside a function it makes a variable keep its value between calls, and in a C++ class it makes a member belong to the class itself.
**Usage:** "That counter is a static local, so it survives from one call to the next."
**Related:** linkage (internal and external linkage), translation unit, inline variable
**Plain:** One word whose meaning depends on where you put it: keep something private, keep a value around, or share it among all objects.
**Simple:** A tally sheet pinned to the wall keeps its count between visits, unlike notes you throw away on leaving.

### inline variable
**Meaning:** A variable marked inline, available since C++17, that may be defined in a header included by many files without causing multiple definition errors. The program ends up with a single shared instance.
**Usage:** "Make the static member an inline variable and you can drop the separate definition in the .cpp."
**Related:** one definition rule (ODR), header file (.h, .hpp), multiple definition error (duplicate symbol)
**Plain:** A value you can write down in a shared file that many others read, and there is still only one of it.
**Simple:** Every floor plan shows the same single fire alarm panel. Many drawings, one panel.

### constructor initializer list
**Meaning:** The part after a colon in a C++ constructor that initializes base classes and members before the body runs. Members are initialized in the order they are declared in the class, not the order written in the list.
**Usage:** "Put the reference member in the initializer list, you can't assign it in the body."
**Related:** default constructor, aggregate initialization (brace initialization), const reference (const T&)
**Plain:** A place to give an object's parts their first values at the very moment the object is built.
**Simple:** A pizza gets its toppings while it is assembled, not added after it has already been served.

### default constructor
**Meaning:** A constructor that can be called without arguments. The compiler generates one only if the class declares no constructor at all, and it leaves plain built-in members uninitialized unless they have default values.
**Usage:** "Adding that constructor removed the default constructor, so the array of objects no longer compiles."
**Related:** constructor initializer list, deleted and defaulted functions (= delete, = default), explicit constructor (explicit keyword)
**Plain:** The recipe for creating an object when you give no details about it.
**Simple:** Ordering "a coffee" with no extras still gets you a cup, made the standard way.

### explicit constructor (explicit keyword)
**Meaning:** A constructor marked explicit cannot be used for implicit conversions, so a value is never silently turned into the class type. It is the usual choice for constructors that take a single argument.
**Usage:** "Make it explicit, otherwise someone passes 5 and gets a buffer of five bytes by accident."
**Related:** default constructor, narrowing conversion, user-defined literal
**Plain:** It forces programmers to say clearly that they want a new object, instead of letting the language convert a value on its own.
**Simple:** A shop that won't swap your cash for a gift card unless you actually ask for one.

### move constructor and move assignment
**Meaning:** Special members that take over the resources of another object, such as its heap buffer, instead of copying them. The source is left valid but usually in an unspecified state.
**Usage:** "Mark the move constructor noexcept, or std::vector may copy when it grows."
**Related:** std::move, rvalue reference (&&), deleted and defaulted functions (= delete, = default)
**Plain:** Ways for a new or existing object to take another one's contents rather than duplicate them.
**Simple:** Handing over your house keys instead of building an identical house next door.

### std::move
**Meaning:** A cast that turns a named object into an rvalue so that a move constructor or move assignment can be chosen. It moves nothing by itself, and on a const object the result is usually a copy.
**Usage:** "std::move the string into the member, you don't need it afterwards."
**Related:** move constructor and move assignment, rvalue reference (&&), std::forward (forwarding reference, universal reference)
**Plain:** A way of saying "I'm done with this, you may take its contents". The taking is done by other code.
**Simple:** Putting a "free to take" sign on a chair. The sign moves nothing until someone carries the chair off.

### std::forward (forwarding reference, universal reference)
**Meaning:** A cast used inside templates to pass an argument on with the value category it arrived with, so temporaries can still be moved and named objects are not. It goes with forwarding references, written T&& where T is deduced.
**Usage:** "In the factory, std::forward the arguments so we don't copy temporaries."
**Related:** std::move, rvalue reference (&&), template instantiation
**Plain:** A helper for code that hands things on to other code without changing whether their contents may be taken over or must be left alone.
**Simple:** A courier passes on a parcel still marked either "keep" or "yours to have", exactly as it came in.

### rvalue reference (&&)
**Meaning:** A reference type written with && that binds to temporaries and to objects marked with std::move. It lets a function know it may take over the object's resources.
**Usage:** "Add an overload that takes an rvalue reference so temporaries get moved in."
**Related:** std::move, move constructor and move assignment, std::forward (forwarding reference, universal reference), const reference (const T&)
**Plain:** A way to receive a value that is about to be thrown away, so its contents can be reused.
**Simple:** Someone clearing out their apartment lets you take the drawers from a dresser headed for the dump.

### const reference (const T&)
**Meaning:** A reference through which an object can be read but not modified. It is the usual way to pass large objects into C++ functions without copying, and it can also bind to temporaries.
**Usage:** "Take the vector by const reference, you're copying a million elements on every call."
**Related:** raw pointer, rvalue reference (&&), ref-qualifiers and const member functions
**Plain:** You let a function look at your data without giving it a copy and without letting it change anything.
**Simple:** A painting behind glass: visitors see the original itself but cannot touch it.

### std::vector
**Meaning:** The standard C++ growable array, storing elements contiguously on the heap. Appending is fast on average, but growing can move the elements and invalidate pointers, references and iterators into it.
**Usage:** "Reserve the capacity up front so the vector doesn't reallocate in the loop."
**Related:** std::array, standard template library (STL), C++ iterator (begin and end)
**Plain:** A list that grows as you add to it and keeps its entries side by side in memory.
**Simple:** When a row of seats is full, the whole group moves to a longer row, so old seat numbers stop being right.

### std::array
**Meaning:** A standard container wrapping a fixed-size array whose length is part of its type. It knows its size, can be copied and returned like any value and adds no memory overhead over a C array.
**Usage:** "The size never changes, use std::array instead of a vector."
**Related:** std::vector, C array decay (array-to-pointer decay), aggregate initialization (brace initialization)
**Plain:** A list with a set number of slots decided when the program is written.
**Simple:** An egg carton with six places. It always knows it has six.

### std::string
**Meaning:** The standard C++ text type, which owns its characters, manages memory automatically and knows its length. It stores bytes, so with UTF-8 text the length is not the number of visible characters.
**Usage:** "Return a std::string, that char pointer dangles as soon as the function ends."
**Related:** strcpy and strncpy, std::vector, std::format and std::print
**Plain:** The C++ way to hold text. It grows when needed and cleans up after itself.
**Simple:** A notebook that adds pages as you write and is recycled automatically when you finish with it.

### std::map and std::unordered_map
**Meaning:** Two key-value containers of C++. std::map keeps keys sorted in a tree with logarithmic lookup, while std::unordered_map uses a hash table with constant time on average and no ordering.
**Usage:** "Use std::map if we need the keys in order, otherwise unordered_map."
**Related:** standard template library (STL), std::pair and std::tuple, std::vector
**Plain:** Both look up a value by its name or key. One keeps the keys sorted, the other finds them by a quick calculation.
**Simple:** An alphabetical card file versus numbered coat hooks where your ticket sends you straight to yours.

### std::pair and std::tuple
**Meaning:** Standard types that bundle two values (pair) or any fixed number of values (tuple) without declaring a struct. Structured bindings can unpack them into named variables.
**Usage:** "Return a tuple and unpack it with auto [id, name, score] at the call."
**Related:** std::map and std::unordered_map, designated initializers, aggregate initialization (brace initialization)
**Plain:** Quick containers for keeping a few related values together.
**Simple:** A paper bag holding your receipt and your change, handed over as one thing.

### std::function
**Meaning:** A type-erased wrapper that can hold any callable with a given signature, such as a function, lambda or function object. The flexibility costs an indirect call and sometimes a heap allocation.
**Usage:** "Store the callbacks as std::function so we can mix lambdas and plain functions."
**Related:** C++20 coroutines (co_await, co_yield, co_return), std::async and std::future, raw pointer
**Plain:** A box that can hold any piece of code with the right shape of input and output, to run later.
**Simple:** A universal remote's button: you decide later which action it triggers, and pressing it looks the same.

### std::thread and std::jthread
**Meaning:** Standard C++ classes that start and manage operating system threads. A std::thread must be joined or detached before destruction or the program terminates, while std::jthread (C++20) requests a stop and joins automatically.
**Usage:** "Switch to std::jthread, we keep forgetting to join on the error path."
**Related:** thread join (join), std::mutex and lock_guard (scoped_lock, unique_lock), std::async and std::future
**Plain:** Tools for starting extra lines of work in C++. The newer one also waits for its work to end on its own.
**Simple:** One kettle needs you to remember to switch it off. The newer one switches itself off when you walk away.

### std::mutex and lock_guard (scoped_lock, unique_lock)
**Meaning:** std::mutex is the basic C++ lock, and wrapper types lock it on construction and unlock it when they go out of scope. lock_guard is the simplest, scoped_lock can take several mutexes safely, and unique_lock can be unlocked and relocked.
**Usage:** "Never call lock and unlock by hand, use a lock_guard so exceptions can't leave it locked."
**Related:** deadlock, std::thread and std::jthread, std::atomic, lock ordering (lock hierarchy)
**Plain:** A C++ lock for shared data, plus helpers that make sure the lock is always released again.
**Simple:** A door that locks when you step in and unlocks by itself the moment you leave, however you leave.

### std::atomic
**Meaning:** A template whose reads, writes and read-modify-write operations are indivisible and safe to use from several threads without a separate lock. Its memory orderings also control what other threads see, and larger types may use a lock internally.
**Usage:** "A std::atomic counter is enough here, no need for a mutex."
**Related:** std::mutex and lock_guard (scoped_lock, unique_lock), lost update, visibility (memory visibility)
**Plain:** A special value that several parts of a program can change at once without losing any change.
**Simple:** A turnstile counter clicks once per person, and two people cannot slip through as one click.

### std::async and std::future
**Meaning:** std::async runs a function, possibly on another thread, and returns a std::future that later yields the result or rethrows its exception. Pass std::launch::async if it must really run concurrently.
**Usage:** "The future from std::async blocks in its destructor, that's why these calls run one by one."
**Related:** std::thread and std::jthread, task (async task), C++20 coroutines (co_await, co_yield, co_return)
**Plain:** You ask for a calculation to be done on the side and get a claim ticket for the answer.
**Simple:** Order photo prints, take the stub, and trade it for the pictures later, waiting if they aren't ready.

### C++20 coroutines (co_await, co_yield, co_return)
**Meaning:** A language feature where a function using co_await, co_yield or co_return can suspend and resume. The standard defines the low-level machinery, and task or generator types mostly come from libraries, though C++23 adds std::generator.
**Usage:** "We use co_await with the task type from our networking library."
**Related:** coroutine, stackful vs stackless coroutine, std::async and std::future, suspension point
**Plain:** C++ functions that can pause and continue later. The language provides the parts, and libraries usually assemble them.
**Simple:** A construction kit with gears and axles: powerful, but most people use a model someone has already built.

### C++ modules (import std)
**Meaning:** A C++20 feature where code exports named interfaces that others import, instead of textually including headers. Macros don't leak between modules and builds can be faster, and C++23 adds import std for the standard library.
**Usage:** "We can't switch to modules until the build system handles them properly."
**Related:** header file (.h, .hpp), translation unit, C preprocessor directive (#include, #define, #if)
**Plain:** A newer way to share code between C++ files that doesn't copy and paste text every time.
**Simple:** Instead of photocopying the whole manual into every folder, each folder refers to one indexed copy.

### standard template library (STL)
**Meaning:** The part of C++ with generic containers, iterators, algorithms and function objects, originally a separate library that was absorbed into the standard. Many developers also say STL for the whole standard library.
**Usage:** "Don't write your own linked list, the STL already has what you need."
**Related:** STL algorithms (std::sort, std::find), std::vector, C++ iterator (begin and end), template instantiation
**Plain:** The ready-made toolbox that comes with C++ for storing and processing collections of data.
**Simple:** A furnished kitchen: pots and knives are already there, whatever you plan to cook.

### STL algorithms (std::sort, std::find)
**Meaning:** Generic functions in the C++ standard library, such as std::sort, std::find and std::transform, that work on ranges given by iterators or, since C++20, on whole containers through std::ranges.
**Usage:** "Replace that hand-written loop with std::find_if, it says what it does."
**Related:** standard template library (STL), C++ iterator (begin and end), std::vector
**Plain:** Ready-written routines for common jobs like sorting a list or searching it.
**Simple:** A label maker that sorts and finds for any kind of drawer, so you don't invent a method each time.

### C++ iterator (begin and end)
**Meaning:** An object that marks a position in a sequence and can be advanced and dereferenced like a pointer. begin points to the first element and end to one past the last, and changing a container can invalidate iterators.
**Usage:** "Use the iterator returned by erase, the old one is invalid now."
**Related:** standard template library (STL), STL algorithms (std::sort, std::find), std::vector
**Plain:** A finger that points at one item in a list and can move on to the next.
**Simple:** A bookmark that moves line by line, with a final spot just after the last line meaning "done".

### iostream (std::cout, std::cin)
**Meaning:** The C++ stream library for input and output, with std::cin for reading, std::cout and std::cerr for writing and the << and >> operators. It is type-safe, though verbose to format and slower by default than some alternatives.
**Usage:** "Print errors to std::cerr, not std::cout."
**Related:** printf and scanf, std::format and std::print, std::string
**Plain:** The part of C++ that shows text on the screen and reads what you type.
**Simple:** A ticket counter with two slots: one passes papers out to you, the other takes what you hand in.

### std::format and std::print
**Meaning:** std::format (C++20) builds a string from a format string with {} placeholders, checking literal format strings at compile time. std::print (C++23) writes such formatted text directly to output.
**Usage:** "std::format is much easier to read than that chain of stream operators."
**Related:** iostream (std::cout, std::cin), printf and scanf, std::string
**Plain:** A newer C++ way to fill values into a sentence with gaps, with mistakes caught before the program runs.
**Simple:** A form with blanks that refuses to print if you filled a date box with something that can't be a date.

### printf and scanf
**Meaning:** C library functions that print and read data according to a format string with specifiers such as %d and %s. Arguments that don't match the specifiers cause undefined behavior, and an unbounded %s in scanf can overflow a buffer.
**Usage:** "Use snprintf with the buffer size, not sprintf."
**Related:** iostream (std::cout, std::cin), std::format and std::print, strcpy and strncpy
**Plain:** Old and widely used C commands for writing and reading text. The programmer must describe each value's type correctly.
**Simple:** A form filled in by position: put a name where a number is expected and the result is nonsense.

### new and delete
**Meaning:** C++ operators that allocate an object on the heap and construct it, and later destroy it and free the memory. Each new needs a matching delete (new[] with delete[]), so modern code usually leaves this to containers and smart pointers.
**Usage:** "A bare new in application code is a review comment waiting to happen."
**Related:** std::make_unique and std::make_shared, raw pointer, virtual destructor
**Plain:** Commands that create something that lasts until you remove it. Forgetting to remove it wastes memory.
**Simple:** You rent a storage unit and must remember to cancel it, or you keep paying for it.

### std::make_unique and std::make_shared
**Meaning:** Helper functions that create an object and hand it straight to a std::unique_ptr or std::shared_ptr, without a visible new. make_shared also places the object and its reference count in one allocation.
**Usage:** "Use make_unique here, then the early return can't leak."
**Related:** new and delete, weak_ptr, raw pointer
**Plain:** A safer way to create objects in C++, because they are cleaned up automatically.
**Simple:** A library book with a return tag attached from the start, instead of one you must remember to tag later.

### weak_ptr
**Meaning:** A smart pointer that observes an object managed by shared_ptr without keeping it alive. Calling lock gives a shared_ptr if the object still exists. Using a weak_ptr for one direction breaks reference cycles that would otherwise leak.
**Usage:** "The child should hold a weak_ptr to the parent, or neither ever gets freed."
**Related:** std::make_unique and std::make_shared, raw pointer, new and delete
**Plain:** A way to keep track of something without being the reason it stays around.
**Simple:** You have a friend's address but no say in whether they stay. Before visiting, you check they still live there.

### raw pointer
**Meaning:** A built-in pointer such as T*, which holds an address but says nothing about who owns or frees the object and can be left dangling. In modern C++ it is mainly used for non-owning access.
**Usage:** "A raw pointer here is fine, the function only looks at the object and doesn't own it."
**Related:** std::make_unique and std::make_shared, weak_ptr, nullptr, const pointer vs pointer to const
**Plain:** A plain note of where something is in memory, with no rules about who looks after it.
**Simple:** A scribbled house address doesn't tell you who owns the house or whether it still stands.

### virtual destructor
**Meaning:** A destructor declared virtual so that deleting a derived object through a base class pointer runs the derived destructor too. Without it, doing so is undefined behavior.
**Usage:** "This base class needs a virtual destructor, we delete plugins through it."
**Related:** vtable (virtual method table), override and final specifiers, new and delete
**Plain:** It makes sure the whole object is cleaned up, even when the code only knows it by its general type.
**Simple:** Returning a "vehicle" to the rental desk must still include removing the bike rack that this particular car had.

### override and final specifiers
**Meaning:** override asks the compiler to verify that a method really overrides a virtual method of a base class. final forbids further overriding of a method or deriving from a class.
**Usage:** "Add override, then the compiler will tell you the signature doesn't match."
**Related:** vtable (virtual method table), virtual destructor, C++ attributes ([[nodiscard]], [[maybe_unused]])
**Plain:** Two labels in C++: one says "I am replacing an inherited action", the other says "nobody may replace this".
**Simple:** One note reads "this replaces the old rule 4", which gets checked. Another reads "no further changes".

### vtable (virtual method table)
**Meaning:** A table of function pointers that compilers typically create for each class with virtual functions, with each object holding a hidden pointer to it. A virtual call looks up the target there at run time.
**Usage:** "An error about an undefined vtable usually means a virtual function was declared but never defined."
**Related:** virtual destructor, override and final specifiers, linker error (undefined reference, unresolved external symbol)
**Plain:** A hidden lookup list that lets a C++ program pick the right version of an action while it runs.
**Simple:** Each department has its own phone list, so calling "support" reaches whoever handles it for that department.

### friend (friend function, friend class)
**Meaning:** A declaration by which a class grants a specific function or class access to its private and protected members. Friendship is not inherited, not mutual and not passed on.
**Usage:** "Make the stream operator a friend so it can print the private fields."
**Related:** static keyword in C and C++, iostream (std::cout, std::cin), argument-dependent lookup (ADL, Koenig lookup)
**Plain:** A class can name trusted outsiders who are allowed to see its private parts.
**Simple:** You give one neighbor a spare key. That doesn't give the key to the neighbor's friends.

### enum class (scoped enumeration)
**Meaning:** A C++ enumeration whose values must be qualified with the enum's name and do not convert implicitly to integers. It prevents name clashes and accidental comparisons between unrelated enums.
**Usage:** "Use enum class, right now Red from two different enums collides."
**Related:** narrowing conversion, typedef and using, using namespace std
**Plain:** A named list of allowed choices that can't be mixed up with numbers or with another list.
**Simple:** "Large" on the shirt rack and "large" on the drink menu are kept apart by saying which one you mean.

### decltype
**Meaning:** A C++ operator that yields the type of a name or expression without evaluating it. It is mainly used in templates, for example to declare a variable or return type that matches another expression.
**Usage:** "Use decltype so the accumulator gets exactly the type the multiplication returns."
**Related:** typedef and using, class template argument deduction (CTAD), template instantiation
**Plain:** It asks the translator "what kind of thing would this be?" and uses the answer, without running anything.
**Simple:** Reading a parcel's label to pick a matching box, without ever opening the parcel.

### typedef and using
**Meaning:** Two ways to give an existing type another name. typedef comes from C, while the C++11 using form reads left to right and can also be templated. Neither creates a new distinct type.
**Usage:** "Add a using alias, nobody wants to read that whole map type five times."
**Related:** decltype, enum class (scoped enumeration), std::map and std::unordered_map
**Plain:** You give a long or unclear type name a nickname.
**Simple:** Calling your colleague Alexandra "Alex" doesn't make a second person.

### using namespace std
**Meaning:** A directive that makes all names from the std namespace usable without the std:: prefix. It is common in small examples, but in headers or large code bases it invites name clashes and surprising overload choices.
**Usage:** "Please remove using namespace std from the header, it leaks into every file that includes it."
**Related:** argument-dependent lookup (ADL, Koenig lookup), header file (.h, .hpp), C# namespace and global using
**Plain:** A shortcut that lets you leave out a prefix on all standard names, at the risk of two things sharing a name.
**Simple:** At a family reunion, using first names only is quick until there are two people called Sam.

### template instantiation
**Meaning:** The compiler generating a concrete class or function from a template for particular type arguments. It usually requires the template definition to be visible, which is why templates live in headers, and many instantiations slow builds and grow binaries.
**Usage:** "The error is forty lines long because it happens deep inside a template instantiation."
**Related:** class template argument deduction (CTAD), header-only library, standard template library (STL)
**Plain:** The translator takes a general blueprint and builds a specific version for each kind of data you use it with.
**Simple:** A cookie cutter is one shape, but you only get an actual ginger or chocolate cookie when you press it.

### fold expression
**Meaning:** A C++17 syntax that applies a binary operator across all elements of a template parameter pack, such as (args + ...). It replaces many recursive variadic templates.
**Usage:** "The whole recursive sum collapses into one fold expression."
**Related:** template instantiation, decltype, tag dispatch
**Plain:** A short way to combine any number of inputs with the same operation, like adding them all up.
**Simple:** A stack of receipts totaled by adding each one to the running sum, however many there are.

### argument-dependent lookup (ADL, Koenig lookup)
**Meaning:** A C++ rule that makes an unqualified function call also search the namespaces of the argument types. It is why operators and helpers like swap are found without a namespace prefix, and it occasionally picks a function you didn't expect.
**Usage:** "It compiles without the prefix because ADL finds the function next to the type."
**Related:** using namespace std, friend (friend function, friend class), STL algorithms (std::sort, std::find)
**Plain:** When looking for a function, C++ also looks where the things you handed to it come from.
**Simple:** If you ask for help with a piano, people also check the shop the piano came from.

### class template argument deduction (CTAD)
**Meaning:** A C++17 feature where the compiler works out a class template's arguments from the constructor arguments, so you can write std::pair p{1, 2.0} without listing the types.
**Usage:** "With CTAD you can just write std::lock_guard lock(m)."
**Related:** template instantiation, aggregate initialization (brace initialization), std::initializer_list, decltype
**Plain:** You don't have to say what kind of data a container holds if the translator can see it from what you put in.
**Simple:** Drop apples into an unlabeled crate and it is obvious that it's an apple crate.

### designated initializers
**Meaning:** Initializing struct members by name, as in {.width = 800, .height = 600}, available in C since C99 and in C++ since C++20. C++ requires the names in declaration order.
**Usage:** "Use designated initializers, nobody knows what the third true means."
**Related:** aggregate initialization (brace initialization), constructor initializer list, std::pair and std::tuple
**Plain:** You fill in values by naming each field instead of relying on their order alone.
**Simple:** A form with labeled boxes beats a list of bare answers you have to count through.

### aggregate initialization (brace initialization)
**Meaning:** Initializing an array or simple struct directly from a list of values in braces, member by member. Members left out get their default value or are zero-initialized.
**Usage:** "Point is an aggregate, so Point p{3, 4} works without writing a constructor."
**Related:** designated initializers, std::initializer_list, narrowing conversion
**Plain:** You create a bundle of data by listing its values between curly brackets, in order.
**Simple:** Filling an ice cube tray from one end: what you pour goes in order, and the rest stays empty.

### narrowing conversion
**Meaning:** A conversion that may lose information, such as double to int or a large integer to a smaller type. Brace initialization in C++ rejects it, while many other forms allow it silently or only warn.
**Usage:** "Braces caught a narrowing conversion that the old assignment would have hidden."
**Related:** aggregate initialization (brace initialization), explicit constructor (explicit keyword), size_t
**Plain:** Squeezing a value into a type that can't hold all of it, so part of it may be lost.
**Simple:** Pouring a full jug into a small glass: whatever doesn't fit is gone.

### std::initializer_list
**Meaning:** A lightweight, read-only view of a braced list of values of one type, which containers accept in their constructors. Such constructors take priority with braces, so vector{5, 1} has two elements while vector(5, 1) has five.
**Usage:** "Braces picked the initializer_list constructor, that's why the vector has only two elements."
**Related:** aggregate initialization (brace initialization), std::vector, class template argument deduction (CTAD)
**Plain:** It lets you create a collection by writing its contents between curly brackets.
**Simple:** Handing over a written shopping list instead of calling out the items one by one.

### user-defined literal
**Meaning:** A custom suffix that turns a literal into a value of a chosen type, such as 10ms for a duration. Suffixes you define yourself must start with an underscore, as others are reserved for the standard library.
**Usage:** "Add a _km literal so nobody passes meters by mistake."
**Related:** std::chrono, explicit constructor (explicit keyword), std::string
**Plain:** You can attach your own unit to a number in the code so it is clear what it measures.
**Simple:** Writing "5 kg" on a recipe instead of a bare 5 leaves no doubt.

### C++ attributes ([[nodiscard]], [[maybe_unused]])
**Meaning:** Standard annotations in double square brackets that give the compiler extra information. [[nodiscard]] asks for a warning when a return value is ignored, and [[maybe_unused]] silences unused warnings.
**Usage:** "Mark the error-returning function nodiscard so nobody drops the result."
**Related:** static_assert, override and final specifiers, empty base optimization ([[no_unique_address]])
**Plain:** Small notes in the code that tell the translator when to warn you and when to stay quiet.
**Simple:** A sticker on a letter saying "reply needed" makes someone notice if it is simply filed away.

### static_assert
**Meaning:** A check evaluated at compile time that stops the build with a message if its condition is false. It is used to verify type properties, sizes and template arguments at no run-time cost.
**Usage:** "Add a static_assert that the header struct is exactly 16 bytes."
**Related:** sizeof, template instantiation, C++ attributes ([[nodiscard]], [[maybe_unused]])
**Plain:** A test the translator runs while building the program. If it fails, no program is produced.
**Simple:** A factory jig that a wrong-sized part won't fit into, so the faulty product is never assembled.

### type punning (std::bit_cast)
**Meaning:** Reinterpreting the bytes of one type as another, for example reading a float's bits as an integer. Doing it through pointer casts usually breaks C++ aliasing rules, while std::bit_cast (C++20) or memcpy are well defined.
**Usage:** "Replace the reinterpret_cast with std::bit_cast, the optimizer may break the old version."
**Related:** memcpy and memmove, sizeof, unspecified behavior
**Plain:** Looking at the same stored bits as if they were a different kind of value. Only some ways of doing it are safe.
**Simple:** The same row of lit and dark lamps can be read as a number or as a picture.

### bit field
**Meaning:** A struct or class member declared with a width in bits, letting several small values share one storage unit. The exact layout is implementation-defined, so it is risky for file formats or protocols.
**Usage:** "Pack the flags into bit fields, but don't write that struct straight to disk."
**Related:** sizeof, type punning (std::bit_cast), flexible array member
**Plain:** A way to squeeze several tiny values into a very small space in memory.
**Simple:** A pill box split into tiny compartments fits several things where one large tub would sit.

### flexible array member
**Meaning:** In C, a last struct member declared as an array without a size, so that one allocation can hold the header plus as many elements as needed. sizeof does not count the elements, and standard C++ doesn't have this feature.
**Usage:** "The packet struct ends in a flexible array member, so allocate header plus payload in one go."
**Related:** sizeof, memcpy and memmove, C array decay (array-to-pointer decay)
**Plain:** A record whose last part has no fixed length, so you decide how long it is when you create it.
**Simple:** A train with a locomotive of fixed size and as many wagons behind it as the trip needs.

### C array decay (array-to-pointer decay)
**Meaning:** The automatic conversion of a C array into a pointer to its first element in most expressions, including when passed to a function. The length is lost, so it has to be passed separately.
**Usage:** "sizeof inside the function gives the pointer size, the array has decayed."
**Related:** sizeof, std::array, array of pointers vs pointer to array, size_t
**Plain:** When a list is handed to a function in C, only the spot where it starts goes along, not how long it is.
**Simple:** You tell a friend which house is the first in a row, but not how many houses the row has.

### array of pointers vs pointer to array
**Meaning:** In C, int *a[10] declares ten pointers to int, while int (*p)[10] declares one pointer to a whole array of ten ints. The brackets bind more tightly than the star, so parentheses change the meaning.
**Usage:** "You need the parentheses, without them that's an array of pointers."
**Related:** C array decay (array-to-pointer decay), const pointer vs pointer to const, raw pointer
**Plain:** Two lines of C that look almost the same: one is many signposts, the other one signpost to a whole row.
**Simple:** Ten keys on a ring, each to one locker, versus one key to a cabinet with ten shelves.

### strcpy and strncpy
**Meaning:** C functions that copy strings. strcpy doesn't check the destination size, and strncpy stops at a given count but may leave the result without a terminating zero, so both need care.
**Usage:** "Replace that strcpy with snprintf and the size of the destination."
**Related:** memcpy and memmove, std::string, printf and scanf
**Plain:** Old commands for copying text. If the space is too small, data can spill over or the text can lack its end marker.
**Simple:** Copying a sentence onto a small card: one keeps writing onto the table, the other may stop without a period.

### memcpy and memmove
**Meaning:** C functions that copy a given number of bytes. memcpy requires that source and destination do not overlap, while memmove also works correctly when they do.
**Usage:** "These ranges overlap, so it has to be memmove."
**Related:** memset, strcpy and strncpy, type punning (std::bit_cast)
**Plain:** Commands that copy a block of memory. One of them is safe even when the old and new places share some space.
**Simple:** Shifting a row of books one slot along takes care, or you cover a book before you have moved it.

### memset
**Meaning:** A C function that fills a block of memory with one byte value, most often zero. It works on bytes, so setting an int array to 1 this way does not store the number one in each element.
**Usage:** "Don't memset a struct that contains std::string members."
**Related:** memcpy and memmove, sizeof, aggregate initialization (brace initialization)
**Plain:** A command that paints a stretch of memory with the same small value from start to end.
**Simple:** Running a paint roller over a wall: every spot gets the same color, whatever was there before.

### sizeof
**Meaning:** An operator giving the size in bytes of a type or object, normally computed at compile time. For structs it includes padding, and for a pointer it gives the size of the pointer, not of what it points to.
**Usage:** "sizeof says 12, not 9, because of padding between the members."
**Related:** size_t, C array decay (array-to-pointer decay), bit field
**Plain:** It tells the programmer how much memory a thing takes up.
**Simple:** Measuring a suitcase on the outside includes the empty corners, not just the clothes inside.

### size_t
**Meaning:** An unsigned integer type big enough to hold the size of any object, returned by sizeof and used for lengths and indexes in C and C++. Subtracting past zero wraps around to a huge value.
**Usage:** "The loop runs forever because i is a size_t and can never be below zero."
**Related:** sizeof, narrowing conversion, std::vector
**Plain:** A number type for counting sizes. It cannot be negative.
**Simple:** A car's mileage counter rolled back past zero would show all nines, not minus one.

### nullptr
**Meaning:** The keyword for a null pointer constant, introduced in C++11 and added to C in C23. It has its own type, so unlike 0 or NULL it cannot be mistaken for an integer during overload resolution.
**Usage:** "Use nullptr, passing NULL picks the int overload or is ambiguous."
**Related:** raw pointer, const pointer vs pointer to const, NullPointerException (NPE)
**Plain:** A clear way to write "this points to nothing".
**Simple:** A signpost marked "no destination" is clearer than one showing the number 0.

### mutable keyword
**Meaning:** In C++, a mutable member can be changed even inside const member functions or on const objects, typically for caches or mutexes. On a lambda it allows changing the copies captured by value.
**Usage:** "The cache is mutable so the getter can stay const."
**Related:** ref-qualifiers and const member functions, const reference (const T&), std::mutex and lock_guard (scoped_lock, unique_lock)
**Plain:** It marks the one part that may still change inside something otherwise treated as unchangeable.
**Simple:** A framed certificate stays as it is, but the visitor tally taped to its corner may be updated.

### const pointer vs pointer to const
**Meaning:** A pointer to const (const T*) cannot change the data through it but can point elsewhere. A const pointer (T* const) always holds the same address but may change the data there.
**Usage:** "Read it right to left: this is a const pointer to a non-const int."
**Related:** const reference (const T&), raw pointer, array of pointers vs pointer to array
**Plain:** One promises not to change what it points at, the other promises to keep pointing at the same spot.
**Simple:** A visitor who may visit any house but touch nothing, versus a caretaker tied to one house but free to repaint it.

### restrict keyword
**Meaning:** A C qualifier (since C99) by which the programmer promises that, while the pointer is in use, the data it accesses and changes is reached only through it. The compiler can then optimize more, and breaking the promise is undefined behavior.
**Usage:** "Adding restrict let the compiler vectorize the loop."
**Related:** raw pointer, memcpy and memmove, const pointer vs pointer to const
**Plain:** You assure the translator that nobody else touches the same data by another route, so it may take shortcuts.
**Simple:** If you are sure you're the only one using the fridge, you needn't check the milk again before each cup.

### setjmp and longjmp
**Meaning:** C library calls where setjmp saves a point in execution and longjmp later jumps back to it, even from deeply nested functions. No cleanup runs on the way, and in C++ skipping destructors this way can be undefined behavior.
**Usage:** "The library reports errors with longjmp, so don't keep C++ objects with destructors across that call."
**Related:** unspecified behavior, C preprocessor directive (#include, #define, #if), StackOverflowError and OutOfMemoryError
**Plain:** A way to save a spot in a C program and leap straight back to it later, skipping the normal way out.
**Simple:** A fire pole drops you to the ground floor without closing any doors on the floors you pass.

### unspecified behavior
**Meaning:** Behavior where the C or C++ standard allows several outcomes and the implementation need not document which one occurs, such as the order in which function arguments are evaluated. The program is still valid, unlike with undefined behavior.
**Usage:** "Which argument is evaluated first is unspecified, so don't put side effects in both."
**Related:** restrict keyword, type punning (std::bit_cast), one definition rule (ODR)
**Plain:** The rules permit more than one result, and you may not rely on getting a particular one.
**Simple:** Asking for "a mint from the bowl": you will get a mint, but no promise which one.

### linker error (undefined reference, unresolved external symbol)
**Meaning:** A build failure at the linking step because something was declared and used but no definition was found among the object files and libraries. Common causes are a missing source file, a missing library or a mismatched signature.
**Usage:** "It compiles but gives an undefined reference, you forgot to add the file to the build."
**Related:** multiple definition error (duplicate symbol), linkage (internal and external linkage), forward declaration, extern keyword (extern "C")
**Plain:** The pieces of the program are being joined and one that was promised is missing.
**Simple:** A manual says "see part B", but part B was never put in the box.

### multiple definition error (duplicate symbol)
**Meaning:** A linker failure caused by the same non-inline function or variable being defined in more than one object file. The usual reason is a definition placed in a header that several source files include.
**Usage:** "Duplicate symbol: you defined the global in the header instead of declaring it extern."
**Related:** one definition rule (ODR), inline variable, linker error (undefined reference, unresolved external symbol), include guard (#pragma once)
**Plain:** When the parts of a program are joined, two of them claim the same name, and the tool can't choose.
**Simple:** Two people in the office both claim desk 12, and the floor plan can't be printed.

### C++ standard versions (C++11, C++17, C++20, C++23)
**Meaning:** Published editions of the ISO C++ standard, named after their year, which determine the available language and library features. Projects select one with a compiler flag, and compiler support for the newest can be incomplete.
**Usage:** "We're still on C++17, so concepts aren't available."
**Related:** C standard versions (C89, C99, C11, C23), C++ modules (import std), C++ Core Guidelines
**Plain:** C++ is updated every few years, and the number says which edition of the rules your project uses.
**Simple:** Like editions of a rulebook: a move added in the newest one isn't allowed in a game played by an older one.

### C standard versions (C89, C99, C11, C23)
**Meaning:** Editions of the ISO C standard. C89 is the first standardized form, C99 added features such as designated initializers, C11 added threads and atomics, and C23 added items like nullptr.
**Usage:** "That compiler only does C89, so declare variables at the top of the block."
**Related:** C++ standard versions (C++11, C++17, C++20, C++23), restrict keyword, designated initializers
**Plain:** Dated versions of the rules of the C language. Newer ones add features that older tools don't understand.
**Simple:** An old player can't use features that came out on later discs.

### Boost
**Meaning:** A large collection of peer-reviewed, open source C++ libraries covering areas from networking to math. Several parts of the standard library, such as smart pointers, started or matured there.
**Usage:** "Check whether the standard library has it now before pulling in Boost."
**Related:** header-only library, standard template library (STL), std::filesystem
**Plain:** A big, well-known bundle of extra ready-made code for C++ programmers.
**Simple:** A large add-on toolbox beside the one that came with the house, and some of its tools later became standard.

### header-only library
**Meaning:** A C++ library delivered entirely in header files, used by including them, with nothing separate to compile or link. It is easy to adopt but can lengthen build times because every including file compiles the code again.
**Usage:** "It's header-only, just drop it into the include folder."
**Related:** header file (.h, .hpp), template instantiation, Boost, translation unit
**Plain:** A bundle of reusable code you can use just by pointing to its files, with no extra setup step.
**Simple:** Flat recipe cards you cook from directly, instead of an appliance you first have to install.

### C++ Core Guidelines
**Meaning:** A public set of rules and advice for writing modern, safe C++, started by Bjarne Stroustrup and Herb Sutter. Some static analysis tools can check code against parts of it.
**Usage:** "The linter flagged it under the Core Guidelines rule about owning raw pointers."
**Related:** C++ standard versions (C++11, C++17, C++20, C++23), raw pointer, std::make_unique and std::make_shared
**Plain:** A shared book of good habits for writing C++. The language doesn't force them on you.
**Simple:** A highway code of advice for drivers who could technically do far riskier things.

### policy-based design
**Meaning:** A C++ technique where a class template takes small classes as parameters, each supplying one behavior such as allocation, locking or error handling. The choice is fixed at compile time with no virtual call overhead.
**Usage:** "The logger takes a locking policy, so single-threaded builds pay nothing for mutexes."
**Related:** tag dispatch, empty base optimization ([[no_unique_address]]), template instantiation
**Plain:** You build a component from interchangeable rule pieces that are chosen when the program is built.
**Simple:** Ordering a bike from the factory: you pick the brakes and gears, and it arrives assembled that way.

### tag dispatch
**Meaning:** Selecting a function overload by passing an extra argument of an empty marker type that encodes a property, such as an iterator category. The decision happens at compile time, and concepts or if constexpr often replace it today.
**Usage:** "The old code uses tag dispatch to pick the fast path for random access iterators."
**Related:** policy-based design, C++ iterator (begin and end), template instantiation
**Plain:** An empty label is passed along only so the translator can choose the right version of a function.
**Simple:** A colored sticker on a parcel carries nothing itself but decides which chute it goes down.

### empty base optimization ([[no_unique_address]])
**Meaning:** A C++ layout optimization where an empty base class takes no space in the derived object. The [[no_unique_address]] attribute (C++20) allows similar overlap for empty members, though compiler support for it differs.
**Usage:** "The stateless allocator costs zero bytes thanks to the empty base optimization."
**Related:** sizeof, policy-based design, C++ attributes ([[nodiscard]], [[maybe_unused]]), allocator-aware container (std::pmr)
**Plain:** A part that holds no data doesn't need to take up any memory of its own.
**Simple:** A guest who brings no luggage doesn't need a spot in the coatroom.

### allocator-aware container (std::pmr)
**Meaning:** A container whose memory source can be chosen through an allocator. The std::pmr versions (C++17) take a memory resource at run time, such as a buffer or pool, without changing the container's type for each source.
**Usage:** "Use a pmr vector backed by a stack buffer to avoid heap allocations per request."
**Related:** std::vector, standard template library (STL), empty base optimization ([[no_unique_address]])
**Plain:** A collection that lets you decide where the memory it uses comes from.
**Simple:** A caterer who can draw water from the tap or from your own tank, and cooks the same way either way.

### deleted and defaulted functions (= delete, = default)
**Meaning:** C++ syntax to forbid a function with = delete, so any use is a compile error, or to request the compiler's standard version of a special member with = default.
**Usage:** "Delete the copy constructor, this handle must not be duplicated."
**Related:** default constructor, move constructor and move assignment, explicit constructor (explicit keyword)
**Plain:** You can tell C++ "nobody may do this" or "do this the usual way".
**Simple:** On a hotel door hanger you either tick "do not clean" or "clean as normal".

### ref-qualifiers and const member functions
**Meaning:** A const after a member function promises not to modify the object and lets it be called on const objects. Ref-qualifiers, & or &&, restrict a method to lvalue or rvalue objects.
**Usage:** "Mark the getter const or you can't call it through a const reference."
**Related:** const reference (const T&), mutable keyword, rvalue reference (&&), deducing this (explicit object parameter)
**Plain:** Labels on an object's actions that say whether they change it, or whether they work on lasting or temporary objects.
**Simple:** In a museum some actions are marked "look only", so they are allowed even on the protected exhibits.

### deducing this (explicit object parameter)
**Meaning:** A C++23 feature that lets a member function declare its object as an explicit first parameter written with this. One template can then cover const, non-const, lvalue and rvalue cases.
**Usage:** "With deducing this we can merge the const and non-const getters into one."
**Related:** ref-qualifiers and const member functions, std::forward (forwarding reference, universal reference), C++ standard versions (C++11, C++17, C++20, C++23)
**Plain:** A newer C++ way for a function to name the object it works on, which saves writing near copies.
**Simple:** Instead of four forms for four kinds of applicant, one form has a field where you state which you are.

### std::chrono
**Meaning:** The C++ standard library for time: durations with units, clocks and time points, plus calendar and time zone support since C++20. The types catch unit mix-ups, and steady_clock is the one for measuring intervals.
**Usage:** "Take the timeout as a std::chrono duration, not a bare int."
**Related:** user-defined literal, timeout, std::format and std::print
**Plain:** C++ tools for working with time, where seconds and milliseconds can't be confused by accident.
**Simple:** A stopwatch for timing a race, unlike a wall clock that someone may reset halfway through.

### std::filesystem
**Meaning:** The C++17 standard library part for working with paths, files and directories, such as listing a folder, copying or checking existence, in a portable way.
**Usage:** "Build the path with std::filesystem instead of gluing strings with slashes."
**Related:** std::string, iostream (std::cout, std::cin), Boost
**Plain:** Ready-made C++ tools for finding, copying and organizing files that work across operating systems.
**Simple:** A travel adapter for folders: you write the request once and it fits each system's way of writing paths.
