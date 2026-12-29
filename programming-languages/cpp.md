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
