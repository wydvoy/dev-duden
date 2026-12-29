# Language Basics

The basic building blocks shared by most programming languages.

### boolean (bool)
**Meaning:** A data type with exactly two values, true and false, produced by comparisons and logical operators and used to drive conditions. Some languages also treat other values as truthy or falsy in boolean contexts.
**Usage:** "Make it a boolean flag instead of a string that's either 'yes' or 'no'."
**Related:** truthy and falsy, control flow, operator, primitive type
**Plain:** A value that can only be true or false, used by programs to make yes-or-no decisions.
**Simple:** A light switch: it's either on or off, never anything in between.

### collection (container type)
**Meaning:** A data structure that holds a group of values, such as a list, set, map or queue, usually provided generically by the language's standard library with operations to add, remove, look up and iterate.
**Usage:** "Return a read-only collection so callers can't modify our internal list."
**Related:** array, hash map, set, standard library
**Plain:** A ready-made way in a programming language to store a group of items together, like a list of names or a lookup table.
**Simple:** Kitchen containers: a spice rack, a cutlery tray and a recipe box each hold many things in their own way.

### compile-time error vs runtime error
**Meaning:** A compile-time error is detected by the compiler or type checker before the program runs, such as a type mismatch or syntax error. A runtime error happens while the program executes, such as a null dereference or division by zero.
**Usage:** "Moving the check into the type system turns this runtime error into a compile-time error."
**Related:** type checking, exception, static typing, compiler
**Plain:** Some mistakes are caught before a program runs, when it is being prepared. Others only show up while it is running, often in front of users.
**Simple:** A spell-checker flagging a typo before you print, versus noticing the wrong date only at the event.

### compiled vs interpreted language
**Meaning:** A compiled language is translated ahead of time into machine code or bytecode; an interpreted language is executed by an interpreter at run time. It's really a property of implementations: many languages compile to bytecode and use JIT compilation.
**Usage:** "Python feels interpreted, but CPython compiles to bytecode first."
**Related:** compiler, interpreter, JIT compilation, bytecode
**Plain:** Some programs are fully translated into computer instructions before they run; others are translated step by step while running.
**Simple:** Reading a book already translated into your language, versus having an interpreter translate it aloud as you go.

### constant (const)
**Meaning:** A named value that cannot be reassigned after it is initialized, declared with keywords such as const, final or val. In many languages const prevents rebinding the name but does not make the referenced object immutable.
**Usage:** "Pull the timeout into a constant instead of repeating 30000 everywhere."
**Related:** variable, mutable vs immutable, literal, compile-time evaluation
**Plain:** A named value in a program that is set once and never changes, like a fixed tax rate.
**Simple:** Writing a recipe's oven temperature on a label and sticking it to the oven, so nobody changes it mid-bake.

### control flow (if/else, loops, branching)
**Meaning:** The order in which a program's statements run, changed by conditionals, loops, function calls, returns, breaks and exceptions. Readable control flow keeps nesting shallow and exits clear.
**Usage:** "Use early returns to flatten the control flow instead of five nested ifs."
**Related:** loop, boolean, control flow graph (CFG), exception
**Plain:** The path a program follows through its instructions: which step comes next, which steps are skipped, and which are repeated.
**Simple:** A recipe saying "if the dough is sticky, add flour; knead until smooth; then bake".

### enum (enumeration)
**Meaning:** A type whose values come from a fixed set of named constants, such as Red, Green, Blue. Some languages attach data or methods to each variant, making enums powerful for modelling states.
**Usage:** "Make status an enum so the compiler warns when we forget the Refunded case."
**Related:** pattern matching, constant, sum type, type safety
**Plain:** A list of all allowed choices for a value, each with a name, so a program can't use anything else.
**Simple:** A drop-down menu with only "small, medium, large", so nobody can order a "huge-ish".

### expression vs statement
**Meaning:** An expression evaluates to a value, such as 2 + 3 or f(x). A statement performs an action and may not produce a value, such as an assignment or a loop. Some languages make if and match expressions too.
**Usage:** "In Rust, if is an expression, so you can assign its result directly."
**Related:** operator, literal, control flow, function
**Plain:** An expression is a piece of code that works out a value. A statement is a full instruction that does something.
**Simple:** "Two plus three" is something you work out; "write the answer on the board" is an instruction you carry out.

### function (subroutine, procedure, method)
**Meaning:** A named, reusable block of code that takes parameters, runs its body and optionally returns a value. Functions attached to objects or classes are called methods.
**Usage:** "Extract that into a function; it's duplicated in three handlers."
**Related:** parameter vs argument, return value, pure function, lambda
**Plain:** A named set of instructions you can reuse whenever you need it, optionally giving it inputs and getting a result back.
**Simple:** A coffee machine button: press "latte" with your cup and milk choice, and a latte comes out each time.

### import statement (include, require, use)
**Meaning:** A statement that brings names from another module, package or file into the current scope, such as import, from ... import, use, require or #include. Imports define dependencies between modules.
**Usage:** "The import pulls in the whole library, which doubles the bundle size."
**Related:** module, package, namespace, dependency
**Plain:** A line at the top of a code file that says "I want to use things defined in that other file or library".
**Simple:** Borrowing a cookbook from a friend so you can use their recipes in your kitchen.

### integer type (int, signed/unsigned)
**Meaning:** A type for whole numbers stored in a fixed number of bits, such as 8, 16, 32 or 64. Signed types hold negative and positive values; unsigned types only zero and up. Exceeding the range causes overflow.
**Usage:** "Use a 64-bit integer for the counter; 32-bit overflows after about two billion."
**Related:** integer overflow, fixed-width integer types, primitive type, floating point
**Plain:** A kind of value for whole numbers with a fixed maximum size. Some can be negative and some can't.
**Simple:** A car's odometer with six digits: it counts whole kilometres, and past 999,999 it rolls back to zero.

### lambda (anonymous function, arrow function)
**Meaning:** A function written inline without a name, often passed as an argument to sort, filter or event handlers. Most lambdas can capture variables from the surrounding scope, which makes them closures.
**Usage:** "Pass a lambda as the sort key instead of writing a whole comparator class."
**Related:** closure, higher-order function, function, callback
**Plain:** A small unnamed function written right where it is needed, often handed to another function to use.
**Simple:** Scribbling a quick note "sort by date" on a sticky note for a helper, instead of writing a full manual.

### literal (string literal, numeric literal)
**Meaning:** A fixed value written directly in source code, such as 42, 3.14, "hello", true or [1, 2]. Repeated unnamed literals with hidden meaning are often called magic numbers.
**Usage:** "Replace the literal 86400 with a named constant SECONDS_PER_DAY."
**Related:** constant, magic number, primitive type, string
**Plain:** A value typed directly into a program's code, like the number 42 or the word "hello".
**Simple:** Writing "3 eggs" in a recipe, instead of "the number of eggs from the list".

### loop (for, while, do-while)
**Meaning:** A construct that repeats a block of code: for loops iterate over a range or collection, while loops repeat while a condition holds, and do-while runs the body at least once. break and continue alter the flow.
**Usage:** "That while loop never terminates if the queue is empty at the start."
**Related:** control flow, iterator, recursion, infinite loop
**Plain:** An instruction to repeat a set of steps, either a set number of times or until something becomes true.
**Simple:** Stirring the soup until it boils, or folding each of ten towels one after another.

### mutable vs immutable (mutability)
**Meaning:** A mutable value can be changed in place after creation; an immutable value cannot, so any change produces a new value. Immutability makes sharing across threads and reasoning about state safer, at some cost in copying.
**Usage:** "Strings are immutable in Java, so each += creates a new object."
**Related:** constant, pure function, side effect, persistent data structure
**Plain:** Some data can be changed after it is created; other data is fixed, and "changing" it really means making a new copy.
**Simple:** A whiteboard you can wipe and rewrite, versus a printed page you have to reprint to change.

### operator (operand)
**Meaning:** A symbol or keyword, such as +, ==, && or not, that performs an operation on one or more operands. Precedence and associativity rules decide how operators combine, and some languages let types overload them.
**Usage:** "Add parentheses; and binds tighter than or, so the operator precedence isn't what you think."
**Related:** expression vs statement, operator overloading, boolean, literal
**Plain:** A symbol like + or = that tells a program to do something with values, such as add or compare them. The values are called operands.
**Simple:** In "2 + 3", the plus sign is the action, and 2 and 3 are what it acts on.

### parameter vs argument
**Meaning:** A parameter is the named input in a function's definition; an argument is the actual value passed in a specific call. In def greet(name), name is a parameter; in greet("Ana"), "Ana" is the argument.
**Usage:** "The parameter is optional, so callers can omit that argument."
**Related:** function, pass by value vs pass by reference, return value, default parameter
**Plain:** A parameter is the empty slot a function is designed to receive. An argument is the real value you put into that slot when using it.
**Simple:** A form field labelled "Name" is the parameter; what you write in it, "Ana", is the argument.

### pass by value vs pass by reference
**Meaning:** With pass by value, a function receives a copy and changes don't affect the caller. With pass by reference, it receives an alias to the caller's variable. Many languages pass references by value, so mutating an object is visible but reassigning it is not.
**Usage:** "The list changed because Python passes object references, not copies."
**Related:** parameter vs argument, pointer, mutable vs immutable, reference
**Plain:** Whether a function gets its own copy of your data to work on, or works directly on your original.
**Simple:** Handing someone a photocopy to scribble on, versus handing them your only original.

### structural pattern matching (match expression)
**Meaning:** A language feature that branches on the shape of a value, checking its type, structure or contents and binding parts to variables in one step, as in match or switch expressions. Compilers can check that all cases are covered.
**Usage:** "Pattern matching on the enum lets the compiler flag the case we forgot."
**Related:** enum, destructuring, switch statement, sum type
**Plain:** A way for a program to check what kind of data it has and pull out the pieces it needs, all in one go.
**Simple:** Sorting post by shape: "if it's a parcel, read the weight; if it's a letter, read the stamp".

### pointer
**Meaning:** A variable that holds a memory address of another value, letting code refer to data indirectly. Pointers enable dynamic data structures and sharing without copying, but invalid ones cause crashes and security bugs.
**Usage:** "The crash is a null pointer dereference in the config loader."
**Related:** dangling pointer, reference, null, pass by value vs pass by reference
**Plain:** A value that holds the location of other data in memory, rather than the data itself.
**Simple:** A library catalogue card telling you which shelf a book is on, instead of being the book.

### primitive type (built-in type)
**Meaning:** A basic type provided directly by a language, such as int, float, bool and char, usually stored compactly and not built from other types. Which types count as primitive differs by language.
**Usage:** "Use the primitive int here; boxing it into Integer costs an allocation."
**Related:** integer type, boolean, type system, literal
**Plain:** The simplest kinds of data a programming language provides, like whole numbers, decimals, true/false and single letters.
**Simple:** The basic Lego bricks in the box, before you build anything bigger from them.

### pure function
**Meaning:** A function whose result depends only on its inputs and which has no side effects, so the same inputs always return the same output. Pure functions are easy to test, cache and run in parallel.
**Usage:** "Keep the pricing logic in pure functions so we can test it without a database."
**Related:** side effect, referential transparency, memoization, functional programming
**Plain:** A function that always gives the same answer for the same inputs and doesn't change anything else in the program or the world.
**Simple:** A calculator: 2 + 2 always shows 4, and pressing it doesn't change anything else.

### return value
**Meaning:** The value a function hands back to its caller when it finishes, specified with a return statement or as the last expression. Functions may return nothing, multiple values or errors.
**Usage:** "Check the return value; that call returns -1 on failure instead of throwing."
**Related:** function, parameter vs argument, error handling, return value convention
**Plain:** The result a function sends back once it has finished its work.
**Simple:** Handing your shirt to a dry cleaner and getting it back pressed: the pressed shirt is the result.

### scope (lexical scope, block scope)
**Meaning:** The region of code where a name is visible and usable. With lexical scope, visibility follows where code is written; block scope limits names to the enclosing braces, and function scope to the whole function.
**Usage:** "The variable is out of scope after the loop, which is why the compiler complains."
**Related:** closure, namespace, variable shadowing, global variable
**Plain:** The part of a program where a particular name can be used. Outside that part, the program doesn't know the name.
**Simple:** A nickname used within your family: at home everyone knows who you mean, at work nobody does.

### side effect
**Meaning:** Any observable change a piece of code makes beyond returning a value, such as modifying a variable or argument, writing a file, sending a request or printing. Side effects make code harder to test and reorder.
**Usage:** "That getter has a side effect: it writes to the cache on every call."
**Related:** pure function, idempotency, mutable vs immutable, global variable
**Plain:** Anything a piece of code changes in the wider world besides giving back an answer, like saving a file or sending an email.
**Simple:** Asking someone the time, and they also rearrange your desk while answering.

### standard library (stdlib)
**Meaning:** The library of modules, types and functions shipped with a language implementation, covering things like collections, strings, files, networking and dates. Using it avoids extra dependencies.
**Usage:** "Don't add a package for that; the standard library already has a JSON parser."
**Related:** collection, import statement, package manager, runtime
**Plain:** The built-in toolkit that comes with a programming language, ready to use without installing anything extra.
**Simple:** The basic tools that come in a new toolbox, before you buy any specialised ones.

### string (str)
**Meaning:** A value type holding a sequence of characters, usually stored as encoded bytes such as UTF-8 or UTF-16. Many languages make strings immutable, so operations like concatenation create new strings.
**Usage:** "Don't build the SQL by concatenating strings; use parameters."
**Related:** character encoding, Unicode, string interpolation, immutability
**Plain:** A piece of text stored in a program, like a name, a sentence or a password, kept as a row of characters.
**Simple:** The words "Hello, Ana" shown on a greeting screen are stored in the program as one string.

### struct (structure, record type)
**Meaning:** A composite type that groups a fixed set of named fields, possibly of different types, into one value. In C-like languages a struct has a defined memory layout; in others it is often a lightweight value type.
**Usage:** "Return a struct with width and height instead of two out-parameters."
**Related:** field, class, tuple, value type
**Plain:** A way to bundle several related pieces of data under one name, each piece with its own label.
**Simple:** A contact card with name, phone and email boxes is like a struct: one card, several labeled entries.

### switch statement (case statement)
**Meaning:** A control-flow statement that compares one value against several cases and runs the matching branch, with an optional default. Some languages require break to avoid fall-through; newer forms like pattern matching return values and check exhaustiveness.
**Usage:** "Replace that if-else chain with a switch on the status enum."
**Related:** if statement, pattern matching, enum, control flow
**Plain:** An instruction that looks at one value and picks which of several actions to take depending on what that value is.
**Simple:** A vending machine: press A1 and get water, B2 and get chips, anything else and it shows an error.

### syntax error (parse error)
**Meaning:** An error raised when source code breaks the grammar rules of the language, such as a missing bracket or misplaced keyword. The compiler or interpreter rejects the code before it runs.
**Usage:** "CI failed on a syntax error, there's a missing closing brace in the config parser."
**Related:** parser, compiler error, linter, runtime error
**Plain:** A mistake in how code is written, like a missing bracket, so the computer cannot even read it, let alone run it.
**Simple:** Like a sentence with a missing word and jumbled punctuation: the reader gives up before even getting the meaning.

### ternary operator (conditional operator, ?:)
**Meaning:** An operator that takes a condition and two expressions and evaluates to one of them, written cond ? a : b in C-like languages or a if cond else b in Python. It is an expression, so it can be used inline in assignments.
**Usage:** "A ternary is fine here, but nesting three of them makes it unreadable."
**Related:** if statement, expression, operator, switch statement
**Plain:** A short way to write "if this is true use this value, otherwise use that one" in a single line.
**Simple:** "Kids eat free if under five, otherwise pay ten": one quick rule picking between two prices.

### undefined behavior (UB)
**Meaning:** Program operations for which the language standard imposes no requirements, such as signed integer overflow or out-of-bounds access in C and C++. Compilers may assume UB never happens, so it can cause crashes, silent corruption or surprising optimizations.
**Usage:** "That loop reads past the array end, which is UB, so the optimizer is free to delete the check."
**Related:** C, C++, memory safety, sanitizer
**Plain:** Situations where the rules of a programming language say nothing about what happens, so the program may crash, misbehave or appear fine by luck.
**Simple:** Like using a machine against the manual: it might work today, break tomorrow, and nobody promised anything.

### variable (var)
**Meaning:** A named storage location that holds a value which the program can read and, unless declared constant, change. Variables have a scope that limits where the name is visible and, in typed languages, a type.
**Usage:** "Rename that variable from x to retryCount so the intent is obvious."
**Related:** constant, scope, type, assignment
**Plain:** A named box in a program where a value is kept, so the program can look it up or change it later.
**Simple:** A scoreboard labeled "Home" shows 3 now and 4 after the next goal: same label, changing value.

### array slice (slicing)
**Meaning:** Selecting a contiguous sub-range of an array, list or string by start and end indices, as in Python's a[1:4]. Depending on the language a slice is a copy or a view sharing the original memory, as in Go and Rust.
**Usage:** "Careful: a Go slice shares the backing array, so writing to it changes the original."
**Related:** array (static array), index, string (str)
**Plain:** Taking a section of a list, such as items two to five, by giving where to start and stop.
**Simple:** Cutting three slices from the middle of a loaf of bread without taking the whole loaf.

### break and continue
**Meaning:** Loop control statements: break exits the innermost loop immediately, while continue skips the rest of the current iteration and moves to the next one. Some languages allow labels to target an outer loop.
**Usage:** "Use continue for the invalid rows instead of wrapping the whole loop body in an if."
**Related:** loop (for, while, do-while), control flow (if/else, loops, branching), guard clause (early return)
**Plain:** Commands inside a repeating section of code: one stops the repeating completely, the other skips straight to the next round.
**Simple:** Sorting mail: "continue" skips a junk letter and keeps sorting; "break" means you stop sorting altogether.

### default parameter (default argument)
**Meaning:** A function parameter with a predefined value that is used when the caller omits that argument. In Python the default is evaluated once at definition, so mutable defaults like lists are shared between calls.
**Usage:** "Give timeout a default parameter of 30 seconds so most callers don't have to pass it."
**Related:** parameter vs argument, named arguments (keyword arguments), function overloading
**Plain:** A setting in a piece of code that has a preset value, used automatically unless you choose a different one.
**Simple:** A coffee order that comes with regular milk unless you ask for oat milk.

### dereference (indirection)
**Meaning:** Following a pointer or reference to the value stored at the address it holds, for example *p in C or p->field. Dereferencing a null or dangling pointer is a classic crash or undefined behavior.
**Usage:** "It segfaults when we dereference the config pointer before init has run."
**Related:** pointer, null pointer dereference, reference (C++ reference, alias), pointer arithmetic
**Plain:** Using a stored address to go and get the actual thing it points to.
**Simple:** Reading a locker number on a slip, then opening that locker to take out what's inside.

### destructuring (unpacking, destructuring assignment)
**Meaning:** Syntax that binds several variables to parts of a tuple, array or object in one statement, such as const {id, name} = user or a, b = pair. It often supports defaults and a rest element.
**Usage:** "Destructure the props at the top so the component body reads cleaner."
**Related:** spread operator (splat, rest/spread syntax), structural pattern matching (match expression), variable (var)
**Plain:** A shortcut for pulling several values out of a group and giving each its own name in one go.
**Simple:** Unpacking a lunchbox and setting out the sandwich, apple and drink in one motion.

### equality vs identity (value equality, reference equality)
**Meaning:** Equality asks whether two values are considered the same, often via a user-definable method; identity asks whether two references point to the same object in memory. Examples: == vs is in Python, equals() vs == in Java.
**Usage:** "Use equals() for those strings; == only checks identity and fails for strings built at runtime."
**Related:** pass by value vs pass by reference, operator overloading, reference (C++ reference, alias)
**Plain:** Checking whether two things look the same versus whether they are actually the very same single thing.
**Simple:** Two identical copies of a book are equal; your own copy is identical only to itself.

### escape sequence (escape character)
**Meaning:** A sequence starting with an escape character, usually a backslash, that represents a character that is hard to type or has special meaning, such as \n for newline, \t for tab or \" for a quote inside a string.
**Usage:** "The path broke because \t in the Windows string was read as a tab escape sequence."
**Related:** raw string literal, literal (string literal, numeric literal), string (str)
**Plain:** A short code in text, usually starting with a backslash, that stands for a special character like a new line or a quotation mark.
**Simple:** Writing "[new paragraph]" in a dictated letter so the typist knows to start a new line.

### function overloading
**Meaning:** Defining several functions with the same name but different parameter types or counts in the same scope; the compiler picks one based on the call's arguments. Supported in C++, Java and C#, but not in C or Python.
**Usage:** "Add an overload that takes a Duration so callers stop passing raw milliseconds."
**Related:** operator overloading, default parameter (default argument), ad-hoc polymorphism (ad-hoc polymorphism)
**Plain:** Having several versions of a command with the same name, where the computer picks the right one based on what you give it.
**Simple:** "Print" means one thing for a photo and another for a document, depending on what you hand over.

### global state
**Meaning:** Data accessible and modifiable from anywhere in a program, such as global variables, singletons or module-level caches. It creates hidden dependencies between distant code, makes testing harder and causes race conditions under concurrency.
**Usage:** "The tests pass alone but fail together because they share global state in the config module."
**Related:** global variable, singleton pattern (singleton pattern), side effect
**Plain:** Information that any part of a program can read or change. It's handy, but changes in one place can cause surprises somewhere else.
**Simple:** A shared office whiteboard anyone can erase, so you never know who changed your note.

### goto statement
**Meaning:** A statement that jumps unconditionally to a labeled point in the same function. It is widely discouraged because it makes control flow hard to follow, but remains idiomatic in C for centralized error cleanup.
**Usage:** "The goto cleanup pattern is fine here; every error path frees the buffers in one place."
**Related:** control flow (if/else, loops, branching), break and continue
**Plain:** A command that makes a program jump straight to another marked spot in the code instead of continuing line by line.
**Simple:** A board game square saying "Go directly to square 40."

### guard clause (early return)
**Meaning:** A check at the start of a function that returns or throws immediately when a precondition fails, so the main logic runs unindented without nested if-else blocks.
**Usage:** "Replace those three nested ifs with guard clauses and the happy path becomes obvious."
**Related:** return value, control flow (if/else, loops, branching), fail-fast (fail-fast)
**Plain:** Checking at the start whether something is wrong and stopping right there, so the rest of the instructions stay simple.
**Simple:** A bouncer checking ID at the door, so nobody inside has to check again.

### identifier
**Meaning:** The name a programmer gives to a variable, function, type, module or other entity, which must follow the language's rules, for example starting with a letter or underscore and not being a reserved keyword.
**Usage:** "The linter rejects identifiers shorter than three characters, except loop counters."
**Related:** keyword (reserved word), variable (var), naming convention (camelCase, snake_case, PascalCase, kebab-case)
**Plain:** The name you give to something in your code, like a value or a set of instructions, so you can refer to it later.
**Simple:** Writing a label on a storage box so you know what's inside.

### integer division and modulo (floor division, remainder)
**Meaning:** Division between integers that discards the fractional part, written // in Python or / on integer types in C and Java, paired with % for the remainder. Languages differ in rounding negative results toward zero or toward negative infinity.
**Usage:** "Use modulo to pick the shard: user ID % 16."
**Related:** integer type (int, signed/unsigned), operator (operand), floating-point number (floating point)
**Plain:** Dividing whole numbers and keeping only the whole part of the answer, with a separate operation giving what's left over.
**Simple:** Sharing 17 sweets among 5 kids: each gets 3, and 2 are left over.

### iterable (iterable protocol)
**Meaning:** An object that can produce an iterator, so it can be used in for loops, spread or unpacking. In Python it implements __iter__; in JavaScript it implements Symbol.iterator.
**Usage:** "Make the result set an iterable so callers can loop over it without loading every row."
**Related:** iterator (iterator), generator (generator), loop (for, while, do-while)
**Plain:** Anything a program can go through one item at a time, like a list or the lines of a file.
**Simple:** A deck of cards you can deal one by one.

### keyword (reserved word)
**Meaning:** A word with fixed meaning in a language's grammar, such as if, class or return, which cannot be used as a variable or function name. Some languages also have contextual keywords that are reserved only in certain positions.
**Usage:** "You can't name the field class; it's a reserved word, so call it className."
**Related:** identifier, syntax error (parse error), syntax vs semantics
**Plain:** A word a programming language keeps for its own use, so you can't use it to name your own things.
**Simple:** You can't name your dog "Sit" because the word already means a command.

### lambda capture (closure capture, capture list)
**Meaning:** How an anonymous function takes outer variables into its body: by value as a copy, or by reference to the original. C++ makes this explicit with capture lists like [=] and [&]; capturing by reference can dangle after the scope ends.
**Usage:** "Capture the counter by value; the lambda runs after the loop, so the reference will dangle."
**Related:** lambda (anonymous function, arrow function), scope (lexical scope, block scope), pass by value vs pass by reference
**Plain:** A small unnamed piece of code can take along values from around it, either as a copy or as a link to the original.
**Simple:** Taking a photo of a whiteboard versus taking a live video link to it: one is frozen, one changes.

### list comprehension
**Meaning:** Concise syntax for building a list by transforming and filtering items from an iterable in one expression, such as [x * 2 for x in items if x > 0]. Python also has dict and set comprehensions and generator expressions.
**Usage:** "Turn that five-line loop into a list comprehension."
**Related:** iterable (iterable protocol), map-filter-reduce (map-filter-reduce), generator expression
**Plain:** A short way to write "make a new list by taking each item from another list, changing it, and keeping only some."
**Simple:** "Give me the peeled versions of every ripe banana in the bowl," said in one sentence.

### named arguments (keyword arguments)
**Meaning:** Passing arguments by parameter name instead of position, such as connect(host="db", timeout=5). It makes calls self-documenting, lets callers skip defaulted parameters and makes argument order irrelevant.
**Usage:** "Pass retries as a named argument; nobody remembers what the third boolean means."
**Related:** default parameter (default argument), parameter vs argument, function (subroutine, procedure, method)
**Plain:** Giving each value to a command along with its label, so the order doesn't matter and it's clear what each one is.
**Simple:** Filling a form by field name, "Name: Sam, City: Leeds," instead of listing answers in order.

### null coalescing operator (??)
**Meaning:** An operator that returns its left operand unless it is null (or undefined in JavaScript), otherwise its right operand. Unlike ||, it keeps valid falsy values such as 0 or an empty string.
**Usage:** "Use ?? for the port default; with || a configured port of 0 would be overwritten."
**Related:** optional chaining (?.), null pointer (null), ternary operator (conditional operator, ?:)
**Plain:** A shortcut that says "use this value, but if it's empty, use that backup instead."
**Simple:** "Use the guest's chosen name; if they left it blank, write 'Guest'."

### null-terminated string (C string)
**Meaning:** A string stored as a character array ending in a zero byte, the convention used by C. Length must be found by scanning for the terminator, and a missing terminator causes buffer over-reads.
**Usage:** "strlen ran off the end because the buffer wasn't null-terminated after the copy."
**Related:** string (str), buffer overflow, pointer
**Plain:** A way of storing text where a special invisible marker at the end shows where the text stops.
**Simple:** A sentence written in sand that ends with a stone, so you know where to stop reading.

### operator overloading
**Meaning:** Defining what built-in operators like +, == or [] do for user-defined types, so a Vector or Money class can be added or compared naturally. Supported in C++, Python, Rust and C#, but not Java.
**Usage:** "Overload + on Money, but make it throw when the currencies differ."
**Related:** function overloading, operator (operand), equality vs identity (value equality, reference equality)
**Plain:** Teaching familiar symbols like plus or equals what to do with new kinds of things a programmer has created.
**Simple:** Teaching a calculator that "+" on two shopping lists means combine them.

### operator precedence and associativity
**Meaning:** Rules deciding how an expression without parentheses is grouped: precedence says which operators bind tighter, such as * before +, and associativity says how equal-precedence operators group, left to right or right to left.
**Usage:** "Add parentheses: & binds looser than == in C, so that check doesn't do what it reads like."
**Related:** operator (operand), expression vs statement, Pratt parser (top-down operator precedence)
**Plain:** The rules for which part of a calculation is done first when there are no brackets, and in which direction ties are worked out.
**Simple:** In 2 + 3 x 4, you multiply first and get 14, not 20.

### optional chaining (?.)
**Meaning:** An operator that accesses a property or calls a method only if the receiver is not null, otherwise short-circuiting the whole chain to null or undefined. Available in JavaScript, TypeScript, C#, Swift and Kotlin.
**Usage:** "Use user?.address?.city so the page doesn't crash for users without an address."
**Related:** null coalescing operator (??), null pointer dereference, short-circuit evaluation
**Plain:** A safe way to look something up inside something else that just gives back "nothing" if a step is missing instead of crashing.
**Simple:** Asking "if there's a drawer, and a box in it, what's in the box?" and getting "nothing" if not.

### pointer arithmetic
**Meaning:** Adding or subtracting integers to a pointer to move through memory in units of the pointed-to type's size, as in p + 1 for the next array element. Going outside the array is undefined behavior in C and C++.
**Usage:** "The bug is pointer arithmetic on a char* where we meant to step by whole structs."
**Related:** pointer, array (static array), undefined behavior (UB), buffer overflow
**Plain:** Moving a memory address forward or backward by a number of items to reach nearby data.
**Simple:** Counting three houses down the street from a known address to find the one you want.

### reference (C++ reference, alias)
**Meaning:** In C++, a reference is an alias for an existing object, declared with &, that must be initialized, cannot be null and cannot be reseated. Many languages more loosely call any handle to a heap object a reference.
**Usage:** "Take the vector by const reference so it isn't copied on every call."
**Related:** pointer, pass by value vs pass by reference, lvalue and rvalue (value categories)
**Plain:** Another name for an existing thing, so using the new name works directly on the original, not a copy.
**Simple:** A nickname: calling "Liz" or "Elizabeth" reaches the same person.

### REPL (read-eval-print loop)
**Meaning:** An interactive prompt that reads an expression, evaluates it, prints the result and waits for the next, as in the Python, Node.js or Clojure shells. It is used to explore APIs, test snippets and debug.
**Usage:** "Paste that regex into the REPL and try it on a few sample strings."
**Related:** interpreter (bytecode), scripting language, Jupyter notebook (notebook)
**Plain:** A window where you type one line of code, see the result immediately, then type the next, like a conversation with the computer.
**Simple:** A calculator: type a sum, see the answer, type the next.

### scripting language
**Meaning:** A language aimed at automating tasks and gluing programs together, usually interpreted, dynamically typed and quick to write, such as Bash, Python, Lua or JavaScript. The line with general-purpose languages is blurry.
**Usage:** "Don't write the deploy step in Go; a short Bash or Python script is plenty."
**Related:** compiled vs interpreted language, Lua (embedded scripting language), REPL (read-eval-print loop)
**Plain:** A programming language made for writing quick, short programs that automate tasks or connect other programs together.
**Simple:** A sticky-note to-do list for a helper, versus a detailed engineering blueprint.

### short-circuit evaluation
**Meaning:** Evaluating logical operators left to right and stopping as soon as the result is known: in a && b, b is skipped if a is false; in a || b, b is skipped if a is true. Often used to guard against null.
**Usage:** "Short-circuit evaluation means the null check before && protects the method call."
**Related:** boolean (bool), null coalescing operator (??), optional chaining (?.)
**Plain:** When checking several conditions, the computer stops as soon as it knows the answer and skips the rest.
**Simple:** If the shop is closed, you don't bother checking whether they have milk.

### spread operator (splat, rest/spread syntax)
**Meaning:** Syntax that expands an iterable or object into individual elements, arguments or properties, such as ...args in JavaScript or *args and **kwargs in Python. The same syntax in a parameter list collects rest arguments.
**Usage:** "Spread the defaults first, then the user options, so user values win."
**Related:** destructuring (unpacking, destructuring assignment), variadic function, named arguments (keyword arguments)
**Plain:** A shortcut that spills all the items of a group out individually, for example to pass them one by one or copy them into a new group.
**Simple:** Tipping a bag of marbles onto the table so each marble is separate.

### format string (printf-style formatting)
**Meaning:** A template string with placeholders such as %d, %s or {:.2f} that a formatting function replaces with values, controlling width, precision and padding. Passing untrusted input as the format itself can cause security bugs.
**Usage:** "Use %.2f in the format string so prices always show two decimals."
**Related:** string interpolation (template string, f-string), format string bug, string (str)
**Plain:** A piece of text with blank slots marked by special codes, which the program fills in with values in a chosen style.
**Simple:** A form letter reading "Dear ___, your balance is ___" where you fill in each blank neatly.

### string interpolation (template string, f-string)
**Meaning:** Embedding expressions directly inside a string literal so their values are inserted at runtime, such as f"Hi {name}" in Python or `Hi ${name}` in JavaScript. It is more readable than concatenation.
**Usage:** "Use an f-string instead of + concatenation; it's easier to read and handles the number conversion."
**Related:** format string (printf-style formatting), string (str), literal (string literal, numeric literal)
**Plain:** Writing text with named gaps that the program fills in automatically with current values, such as a person's name.
**Simple:** A greeting card that prints "Happy birthday, Sam!" with the right name each time.

### syntactic sugar
**Meaning:** Syntax that makes code easier to read or write but adds no new capability, because it can be rewritten into more basic constructs, like a for-each loop over an iterator or async/await over promises.
**Usage:** "The arrow function is just syntactic sugar here; the behavior is the same."
**Related:** syntax vs semantics, list comprehension, lambda (anonymous function, arrow function)
**Plain:** A nicer, shorter way to write something that could also be written in a longer, plainer way, with the same result.
**Simple:** Saying "ASAP" instead of "as soon as possible": quicker, same meaning.

### syntax vs semantics
**Meaning:** Syntax is the set of rules for how valid code is written and structured; semantics is what that code means and does when it runs. Code can be syntactically valid yet semantically wrong.
**Usage:** "It parses fine, so the syntax is valid; the bug is in the semantics of the comparison."
**Related:** syntax error (parse error), AST (abstract syntax tree), syntactic sugar
**Plain:** Syntax is the grammar of code, how it must be written. Semantics is what the code actually means and does.
**Simple:** "Colorless green ideas sleep furiously" is good grammar but means nothing.

### variable shadowing
**Meaning:** When a variable declared in an inner scope has the same name as one in an outer scope, hiding the outer one inside that scope. Sometimes idiomatic, as in Rust, but often a source of bugs that linters flag.
**Usage:** "The err inside the if shadows the outer one, so the function returns nil instead of the error."
**Related:** scope (lexical scope, block scope), variable (var), identifier
**Plain:** Using the same name for a new value inside a smaller section of code, which hides the original with that name.
**Simple:** Two people named Alex in one room: when you call "Alex," only the closer one answers.

### implementation-defined behavior
**Meaning:** Behavior that a language standard leaves to each compiler or platform to choose, but requires to be documented and consistent, such as the size of int or right-shifting a negative number in C. Unlike undefined behavior, the program remains valid.
**Usage:** "The size of long is implementation-defined, so use int64_t for the on-disk format."
**Related:** undefined behavior (UB), integer type (int, signed/unsigned), endianness and portable formats
**Plain:** Parts of a programming language's rules left for each tool maker to decide, as long as they write down what they chose.
**Simple:** Each country decides which side of the road to drive on, but it is always posted.

### lvalue and rvalue (value categories)
**Meaning:** An lvalue is an expression that names a persistent object with an address, which can appear on the left of an assignment. An rvalue is a temporary value without a lasting identity. C++ refines these into value categories used for move semantics.
**Usage:** "You can't bind a non-const reference to that rvalue; it's a temporary."
**Related:** move semantics (move), reference (C++ reference, alias), perfect forwarding
**Plain:** Some values in code have a fixed place where they live and can be changed; others are temporary results that vanish right after use.
**Simple:** A labeled jar on a shelf you can refill, versus a drink handed to you to finish now.

### mutual recursion
**Meaning:** Two or more functions that call each other in a cycle, such as is_even calling is_odd and vice versa. It appears naturally in recursive descent parsers and needs a base case to terminate.
**Usage:** "parseExpr and parseTerm are mutually recursive, so deep nesting can still overflow the stack."
**Related:** recursion (recursive function), recursive descent parser, stack overflow
**Plain:** Two or more sets of instructions that take turns calling each other until a stopping point is reached.
**Simple:** Two friends passing a note back and forth, each adding a line, until one writes "The end."

### nested function (inner function)
**Meaning:** A function defined inside another function, visible only within it and able to access the outer function's variables, which makes it a closure if it outlives the call. Common in Python and JavaScript.
**Usage:** "Make the helper a nested function since nothing else uses it and it needs the outer config."
**Related:** scope (lexical scope, block scope), lambda (anonymous function, arrow function), function (subroutine, procedure, method)
**Plain:** A small set of instructions written inside a bigger one, used only there and able to see its information.
**Simple:** A recipe for the sauce printed inside the main recipe card, used only for that dish.

### perfect forwarding
**Meaning:** A C++ technique where a template function passes its arguments to another function while preserving whether each was an lvalue or rvalue, using forwarding references (T&&) and std::forward, so moves are not lost.
**Usage:** "Use std::forward in emplace so the strings are moved through instead of copied."
**Related:** lvalue and rvalue (value categories), move semantics (move), generics (generics / parametric polymorphism)
**Plain:** Passing values through a middle step exactly as they arrived, so the final step can treat them the same way as if given directly.
**Simple:** A courier delivering a parcel unopened, so it arrives exactly as packed, fragile labels and all.

### raw string literal
**Meaning:** A string literal in which backslashes and other escape sequences are not processed, such as r"C:\path" in Python or R"(...)" in C++. It is handy for regexes and Windows paths.
**Usage:** "Write the regex as a raw string literal so you don't need double backslashes everywhere."
**Related:** escape sequence (escape character), literal (string literal, numeric literal), regular expression (regex)
**Plain:** Text in code that is taken exactly as written, without treating any special symbols as codes.
**Simple:** Quoting someone word for word, including odd punctuation, instead of tidying it up.

### referential transparency
**Meaning:** The property that an expression can be replaced by its value without changing the program's behavior, which holds when it has no side effects and depends only on its inputs. It enables memoization and equational reasoning.
**Usage:** "Because the pricing function is referentially transparent, we can cache results by input."
**Related:** pure function, side effect, memoization, functional programming (FP)
**Plain:** A piece of code always gives the same answer for the same inputs and changes nothing else, so you could just swap it for its answer.
**Simple:** Writing "4" wherever "2 + 2" appears in a recipe changes nothing.

### string view (string slice, &str)
**Meaning:** A non-owning reference to a contiguous run of characters, stored as a pointer plus length, such as std::string_view in C++ or &str in Rust. It lets functions read strings without copying, but must not outlive the data it points to.
**Usage:** "Take a string_view parameter so callers can pass literals or std::string without an allocation."
**Related:** slice, borrowing (borrow), dangling pointer, zero-copy
**Plain:** A lightweight way to look at part of some text without making a copy of it. The original text must still exist while you look.
**Simple:** A bookmark pointing at a passage in a book: it shows you the words but isn't a copy, and is useless once the book is gone.

### union (C union, untagged union)
**Meaning:** A type whose members all share the same memory, so it is at least as large as its largest member and only one member is meaningful at a time. Nothing records which member is active, so reading the wrong one is a bug or undefined behavior.
**Usage:** "Wrap the C union in a tagged struct so we always know which field is valid."
**Related:** tagged union, union type (union type), type punning, struct (structure, record type)
**Plain:** A storage slot that can hold one of several kinds of values, but only one at a time, and it doesn't remember which kind it holds.
**Simple:** One small locker used for either shoes or a coat; if you forget which you put in, you might reach for the wrong thing.

### closure
**Meaning:** A function together with the variables it uses from the scope where it was created, which stay available even after that scope has returned. Closures enable callbacks and private state, but they can also keep large objects alive or share one loop variable by accident.
**Usage:** "The handler is a closure over the user object, so that object stays in memory until we remove the listener."
**Related:** lambda capture, scope, higher-order function, first-class
**Plain:** A piece of code that remembers the values around it when it was made. It can still use them later, somewhere else.
**Simple:** A packed lunch: you left the kitchen hours ago, but what you took from it is still with you.

### namespace (code namespace)
**Meaning:** A named scope that groups identifiers so the same name can be used in different parts of a program without conflict. Languages express it with namespaces, packages or modules; importing everything from one brings the collisions back.
**Usage:** "Move those helpers into their own namespace, because `Log` now clashes with the vendor library."
**Related:** scope, identifier, package, module
**Plain:** A way to group names in a program so two things can share a name without being mixed up.
**Simple:** Two streets named Main Street cause no confusion once you add the city.

### tuple (pair)
**Meaning:** A fixed-size, ordered group of values that may have different types, usually accessed by position or by unpacking. It is handy for returning several values; once the positions need explaining, a named struct is clearer.
**Usage:** "Return a tuple of status and body for now, but make it a struct if we add a third value."
**Related:** struct, destructuring, product type, return value
**Plain:** A small fixed bundle of values kept in a set order, such as a name and an age.
**Simple:** Map coordinates: always two numbers, and swapping them puts you in the wrong country.

### function signature (method signature)
**Meaning:** The part of a function's declaration that tells callers how to use it: its name, parameter types and order, and usually its return type and declared errors. Changing it can break every caller; what counts for overloading differs by language, and Java ignores the return type.
**Usage:** "Keep the function signature as it is and add a second function, or every plugin will stop compiling."
**Related:** function, parameter vs argument, function overloading, arity
**Plain:** The outside description of a piece of code: what it is called, what it needs and what it gives back.
**Simple:** The plug shape on an appliance: change it and none of the old sockets fit.

### arity
**Meaning:** The number of arguments a function or operator takes: unary for one, binary for two, variadic for any number. In some languages, such as Erlang and Elixir, functions with the same name but different arity are different functions.
**Usage:** "The callback is called with three arguments but its arity is two, so the index gets dropped."
**Related:** variadic function, currying, parameter vs argument, function overloading
**Plain:** How many inputs a piece of code expects.
**Simple:** A seesaw needs two riders, a swing needs one, and a bus takes as many as turn up.

### main function (program entry function)
**Meaning:** The function a program's own code starts in, such as main in C, Rust, Go and Java. The runtime sets things up before calling it, so global constructors and library initialization may already have run by then, and its result often becomes the exit code.
**Usage:** "Keep the main function tiny: parse the arguments, build the app and return its exit code."
**Related:** entry point, startup code, exit code, standard streams
**Plain:** The place where a program begins its own work.
**Simple:** The front door on opening day: staff already switched on the lights, but visitors start here.

### zero-cost abstraction
**Meaning:** A high-level language feature that compiles to code as efficient as an equivalent handwritten low-level version, so you pay nothing at runtime for using it. It is a design goal of C++ and Rust; compile time, binary size and unoptimized builds can still pay a price.
**Usage:** "Iterators are a zero-cost abstraction in release builds, but the debug build of this loop is ten times slower."
**Related:** monomorphization, inline function, iterator, C++
**Plain:** A convenient way of writing code that does not make the finished program any slower.
**Simple:** A shortcut on the map that is no longer than the route an expert would have walked anyway.
