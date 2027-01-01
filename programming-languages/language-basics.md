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

### program
**Meaning:** A set of instructions written in a programming language that a computer can carry out, either after compilation or through an interpreter. When it runs, it takes input, works on data and produces output or effects.
**Usage:** "The program reads the CSV, totals the sales and writes a report."
**Related:** source code, process, compiler, interpreter
**Plain:** A list of instructions that tells a computer what to do, step by step.
**Simple:** A recipe: ingredients go in, steps are followed in order, and a dish comes out.

### source code
**Meaning:** The human-readable text of a program, written in a programming language and kept in files. It is compiled or interpreted to run and is what developers read, change and keep in version control.
**Usage:** "We only have the binary, the source code for that tool is gone."
**Related:** program, compiler, version control, repository
**Plain:** The written instructions people create and edit, before a computer turns them into something it runs.
**Simple:** Sheet music is what the composer writes and corrects. The sound you hear is the performance.

### value
**Meaning:** A concrete piece of data that a program works with, such as the number 5, the text "hi" or a list object. Expressions produce values, variables refer to them and each has a type.
**Usage:** "Print the value right before the call, I think it's an empty string."
**Related:** variable, data type (type), expression vs statement, literal
**Plain:** An actual piece of information in a program, such as a number or a word.
**Simple:** A box on a form is the variable. What you write in it is the value.

### data type (type)
**Meaning:** A classification of values that determines what they can hold and which operations are allowed, such as integer, string or boolean. Static typing checks types before running, dynamic typing while running.
**Usage:** "The ID should be a string type, we never do math on it."
**Related:** value, type system, type inference, type conversion
**Plain:** The kind of a piece of information, which decides what you can do with it.
**Simple:** You can peel an orange but not a glass of juice: what a thing is decides what you can do to it.

### statement
**Meaning:** A unit of code that tells the program to do something, such as assign a value, loop or return. Unlike an expression, it isn't there to produce a value, so many languages don't allow it where a value is expected.
**Usage:** "You can't put an if statement inside the argument list, use the conditional expression there."
**Related:** expression, assignment, code block (block), semicolon
**Plain:** A statement is one instruction in a program. It makes something happen, like saving a number or repeating a step.
**Simple:** In a recipe, "stir for two minutes" is a step you carry out. It doesn't hand you an answer back.

### declaration
**Meaning:** Code that introduces a name to the program and says what kind of thing it is, such as a variable with its type or a function signature. After it, the compiler or interpreter accepts the name in the scope where it was declared.
**Usage:** "The compiler says the symbol is unknown, the declaration comes after the line that uses it."
**Related:** declaration vs definition, initialization, scope, type annotation
**Plain:** A declaration announces a name to the program, and often what sort of data it holds, before the name gets used.
**Simple:** Writing a guest's name on a place card before dinner: the seat now exists for that person, even while it's still empty.

### declaration vs definition
**Meaning:** A declaration says that something exists and what its type is. A definition provides the thing itself, such as a function body or a variable's storage. C and C++ let you declare a name many times but normally define it only once.
**Usage:** "The header has only the declaration, so the linker fails because nobody wrote the definition."
**Related:** declaration, header file, forward declaration, one definition rule
**Plain:** One announces that a thing exists, the other actually spells out what it is or does.
**Simple:** A table of contents lists a chapter on page 40. The chapter itself is the pages you find there.

### initialization
**Meaning:** Giving a variable or object its first value at the moment it comes into existence. Languages differ in what happens without it: Java fields get defaults, while a local int in C holds an indeterminate value.
**Usage:** "Initialize the total to zero, otherwise you're adding to whatever was left in memory."
**Related:** declaration, assignment, constructor, uninitialized variable
**Plain:** Initialization means setting a starting value before anything reads it, so the program doesn't work with junk.
**Simple:** Resetting a kitchen scale to zero before you pour in flour, so the reading means what you think.

### assignment
**Meaning:** Storing a value under a name or in a place such as a field or array slot, often written with =. In value-type languages the data is copied, while in Python or Java objects the name just starts referring to the same object.
**Usage:** "That assignment doesn't copy the list, both names point to the same one now."
**Related:** variable, initialization, compound assignment (+=, -=), reference
**Plain:** Assignment puts a value into a named spot so the program can use or change it later. Here = means "store this", not "is equal to".
**Simple:** Writing a new phone number next to a friend's name in your contacts. The old number is gone.

### compound assignment (+=, -=)
**Meaning:** An operator that combines a calculation with storing the result, so x += 5 adds 5 to x. The target is evaluated only once, and some types, such as Python lists, change in place instead of creating a new object.
**Usage:** "Just write score += points, no need to repeat the whole path to that field."
**Related:** assignment, increment operator (++ and --), operator overloading
**Plain:** It's a shortcut for changing a value based on what it already is, like adding to a running total.
**Simple:** Dropping two more coins into a jar, instead of emptying it, counting everything and filling it again.

### increment operator (++ and --)
**Meaning:** Operators that add or subtract one from a variable, found in C, C++, Java and JavaScript but not in Python. The prefix form ++i yields the new value, the postfix form i++ yields the old one.
**Usage:** "The bug is items[i++], it reads the old index first and only then moves on."
**Related:** compound assignment (+=, -=), for loop, loop counter (iteration variable), evaluation order
**Plain:** A very short way to count up or down by one. Where you put the signs decides whether you get the number before or after the change.
**Simple:** A handheld clicker counter: you can read the number before pressing or after pressing, and you get different answers.

### code block (block)
**Meaning:** A group of statements treated as one unit, marked with braces, keywords such as begin and end, or indentation. It forms the body of an if, loop or function, and in many languages variables declared inside disappear when it ends.
**Usage:** "That variable only lives inside the if block, declare it one level up."
**Related:** scope, curly braces (braces), indentation, statement
**Plain:** A block is a bundle of instructions that belong together and get run, skipped or repeated as a group.
**Simple:** The indented steps under "if the dough is too wet" in a recipe: you do all of them or none.

### indentation
**Meaning:** The space at the start of a line that shows how code is nested. In most languages it only helps readers, but in Python, and languages like it, it defines where blocks begin and end, so a wrong indent changes behavior or causes an error.
**Usage:** "The return is indented one level too far, so the function exits on the first loop pass."
**Related:** code block (block), whitespace, code formatter, curly braces (braces)
**Plain:** Lines are pushed to the right to show which instructions sit inside which. In some languages the computer reads that too.
**Simple:** A nested bullet list: moving one bullet further in changes which item it belongs to.

### comment (code comment)
**Meaning:** Text in source code that the compiler or interpreter ignores, written for the people reading it. Good comments explain why the code does something, since the code already shows what it does.
**Usage:** "Add a comment saying why we retry twice, or someone will delete it next month."
**Related:** doc comment (docstring), self-documenting code, code review
**Plain:** A comment is a note inside a program meant only for humans. The computer skips it.
**Simple:** A pencil note in a cookbook margin: "use less salt." It helps the next cook but isn't an ingredient.

### doc comment (docstring)
**Meaning:** A comment or string in a set format that describes a function, class or module, which tools turn into reference pages and editor hints. Python keeps docstrings available at run time, while Javadoc, XML comments and Rust's /// are read by tools.
**Usage:** "Write a docstring for that function, the editor will show it whenever someone hovers over the call."
**Related:** comment (code comment), Javadoc, API documentation, language server (LSP)
**Plain:** A specially formatted note above or inside code that explains how to use it, and that tools can collect into a manual.
**Simple:** The instruction label sewn into a jacket: it travels with the item and tells the next owner how to handle it.

### semicolon
**Meaning:** The character that ends or separates statements in languages such as C, Java and Rust. Python and Go code rarely shows it, and JavaScript inserts it automatically in many places, which occasionally splits or joins lines in surprising ways.
**Usage:** "The error points at line 12, but the missing semicolon is at the end of line 11."
**Related:** statement, automatic semicolon insertion, syntax error, linter
**Plain:** In many programming languages the semicolon works like the period at the end of a sentence: this instruction is finished.
**Simple:** Saying "stop" at the end of each sentence in an old telegram, so the reader knows where one ends.

### whitespace
**Meaning:** Spaces, tabs and line breaks in source code. Most languages use them only to separate words, but Python treats leading whitespace as block structure, and inside string literals every space counts.
**Usage:** "The diff is huge, but it's all whitespace from switching tabs to spaces."
**Related:** indentation, token, code formatter, string literal
**Plain:** The invisible characters that make gaps and new lines. Often the computer doesn't care, sometimes it matters a lot.
**Simple:** Gaps between words on a sign: one or three spaces read the same, but no space turns "now here" into "nowhere".

### curly braces (braces)
**Meaning:** The characters { and }, which mark where blocks, class bodies and initializer lists start and end in C-like languages. Many of these languages let you omit them for a single statement, a habit that causes bugs when a second line is added.
**Usage:** "Put braces around that if, the second line runs every time right now."
**Related:** code block (block), indentation, scope, object literal
**Plain:** Curly braces are a pair of brackets that wrap instructions belonging together.
**Simple:** Bookends on a shelf: everything between the two counts as one set.

### array
**Meaning:** A sequence of values reached by a numeric index. In C, Java and many others it has a fixed length and sits in one stretch of memory. In JavaScript and PHP the type called array can grow and behaves more loosely.
**Usage:** "The array has five slots, writing to index five is already past the end."
**Related:** list, index (subscript), zero-based indexing, bounds checking
**Plain:** An array is a row of values kept in order, where you fetch each one by its position number.
**Simple:** An egg carton: a set number of cups in a row, and you can point straight at the third one.

### list
**Meaning:** An ordered collection that can grow and shrink, such as Python's list or Java's ArrayList. It may be backed by a resizable array or by linked nodes, and that choice decides which operations are fast.
**Usage:** "Append the results to a list, we don't know up front how many there will be."
**Related:** array, linked list, set, dynamic array
**Plain:** A list keeps items in order and lets you add or remove them as the program runs.
**Simple:** A to-do list on a notepad: you can keep adding lines, cross some out, and the order stays.

### dictionary (associative array)
**Meaning:** A collection of key and value pairs where you look up a value by its key, called dict, map, hash or object depending on the language. Hash-table versions find an entry in roughly constant time on average.
**Usage:** "Keep a dictionary from user ID to user, so we don't scan the whole list every time."
**Related:** hash table, set, key-value pair, list
**Plain:** It stores information in pairs: you give the name and get back what belongs to it.
**Simple:** A coat check: hand over your ticket number and you get your own coat, without anyone searching every hanger.

### set
**Meaning:** A collection that holds each value at most once and answers quickly whether something is in it. Languages provide operations such as union and intersection, and hash-based sets usually promise no particular order.
**Usage:** "Put the seen IDs in a set, checking a list for each one is way too slow."
**Related:** dictionary (associative array), list, hash table, deduplication
**Plain:** A set is a bag of unique items. Adding something that is already there changes nothing.
**Simple:** A guest list at the door: a name is either on it or not, and writing it twice lets nobody in twice.

### index (subscript)
**Meaning:** The number that picks an element from an array, list or string, usually written in square brackets. Some languages accept negative indexes that count from the end, as Python does.
**Usage:** "Use index minus one to grab the last line, no need to compute the length."
**Related:** array, zero-based indexing, slice, off-by-one error (fencepost error)
**Plain:** An index is a position number that tells the program which item in a row you mean.
**Simple:** The seat number in a theater row: it leads you to exactly one chair.

### zero-based indexing
**Meaning:** Numbering elements from 0, so the first is at position 0 and the last at length minus 1. C, Java, Python and JavaScript do this, while Lua, Julia, R, MATLAB and Fortran start at 1 by default.
**Usage:** "It's zero-based, so the third item is at index two."
**Related:** index (subscript), array, off-by-one error (fencepost error), pointer arithmetic
**Plain:** Many programming languages start counting at zero instead of one. The first thing in a row is number 0.
**Simple:** In many buildings the floor you walk in on is floor 0, and the first floor is one flight up.

### off-by-one error (fencepost error)
**Meaning:** A bug where a loop, index or size is wrong by exactly one, typically from mixing up < and <=, or counting gaps instead of items. It shows up as a missing last element or an out-of-bounds access.
**Usage:** "The last row never gets exported, classic off-by-one in the loop condition."
**Related:** zero-based indexing, for loop, bounds checking, boundary value testing
**Plain:** The program does one step too many or one too few.
**Simple:** A straight fence with ten sections needs eleven posts. Order ten and one end is left hanging.

### if statement (conditional)
**Meaning:** A statement that runs a block only when its condition is true, optionally with an else branch for the other case. Languages disagree on what counts as true, for example whether 0 or an empty string does.
**Usage:** "Wrap it in an if, we only send the mail when the address is set."
**Related:** else if (elif), condition (boolean expression), truthy and falsy, switch statement
**Plain:** It lets a program decide: do this only if something is the case.
**Simple:** If it's raining, take an umbrella. Otherwise you just walk out the door.

### else if (elif)
**Meaning:** An extra branch in a conditional that is tested only when all earlier conditions were false. The first true condition wins and the rest are skipped, so order matters. Python spells it elif, and some shells do too.
**Usage:** "Put the premium check above the general one, or the else if never gets reached."
**Related:** if statement (conditional), switch statement, condition (boolean expression), guard clause
**Plain:** It offers a next choice when the first test fails, and you can chain several of these.
**Simple:** Sorting laundry: if it's white, left basket; else if it's wool, top basket; otherwise the right one.

### condition (boolean expression)
**Meaning:** An expression whose result is treated as true or false and that decides whether a branch runs or a loop continues. It is often built from comparisons joined by logical operators.
**Usage:** "That condition is unreadable, pull it into a variable called can_checkout."
**Related:** if statement (conditional), comparison operator, logical operator (and, or, not), truthy and falsy
**Plain:** A condition is a yes-or-no question inside a program. The answer decides what happens next.
**Simple:** A barrier at a parking garage asks one thing: has this ticket been paid? Only a yes lifts it.

### comparison operator
**Meaning:** An operator such as ==, !=, < or >= that compares two values and gives true or false. What equality means varies: some languages compare contents, others whether both are the same object, and JavaScript's == converts types first.
**Usage:** "Use === here, the loose comparison operator treats the string and the number as equal."
**Related:** condition (boolean expression), equality vs identity, type coercion, chained comparison
**Plain:** These are signs that ask how two values relate: equal, different, bigger or smaller.
**Simple:** A height bar at a fairground ride checks whether you are at least as tall as the line.

### logical operator (and, or, not)
**Meaning:** An operator that combines or flips truth values, written &&, || and ! or as the words and, or, not. Most languages short-circuit: the right side is skipped when the left side already decides the result.
**Usage:** "Check user != null first, the and operator won't touch the name if that fails."
**Related:** condition (boolean expression), short-circuit evaluation, bitwise operator, truth table
**Plain:** They join yes-or-no questions: both must be true, at least one must be true, or the answer gets reversed.
**Simple:** To rent a car you need a license and a payment card. To pay, cash or card will do.

### bitwise operator
**Meaning:** An operator that works on the individual bits of integers: & for AND, | for OR, ^ for XOR, ~ for inversion, and shifts. It is used for flags, masks, binary formats and hardware registers.
**Usage:** "You wrote a single ampersand, that's the bitwise operator and it evaluates both sides."
**Related:** bit mask (flags), bit shift, logical operator (and, or, not), binary literal (0b)
**Plain:** These operations change or test the single ones and zeros that make up a number.
**Simple:** Lay two rows of light switches side by side and make a third row that is on only where both are on.

### bit shift
**Meaning:** Moving all bits of an integer left or right with << or >>. A left shift by one doubles a value unless bits fall off the end. A right shift of negative numbers may copy the sign bit or fill zeros, depending on language and operator.
**Usage:** "Shift right by eight to get the green channel, then mask it."
**Related:** bitwise operator, bit mask (flags), signed vs unsigned, integer overflow (wraparound)
**Plain:** The ones and zeros of a number slide sideways, which is like multiplying or dividing by two.
**Simple:** In decimal, sliding digits left and adding a zero makes 45 into 450. In binary the same move doubles.

### bit mask (flags)
**Meaning:** An integer whose bits act as separate on/off switches, each named by a constant. You set one with OR, test it with AND and clear it with AND of the inverted mask, so many options fit in one value.
**Usage:** "Permissions are a bit mask, so just OR in the write flag."
**Related:** bitwise operator, bit shift, enum, bit field
**Plain:** One number can remember many yes-or-no settings at once, one setting per binary digit.
**Simple:** A panel of breakers in one box: each flips on its own, but you carry the whole box around together.

### for loop
**Meaning:** A loop that repeats its body a set number of times or once per item of a collection. C-style versions have a start, a condition and a step, while Python and many newer languages iterate over sequences directly.
**Usage:** "A for loop over the files is fine here, we don't need the index."
**Related:** while loop, iteration, loop counter (iteration variable), iterator
**Plain:** It tells the program to do the same thing for every item, or a certain number of times.
**Simple:** Stamping a stack of envelopes: one stamp for each, and you stop when the stack is empty.

### while loop
**Meaning:** A loop that checks a condition and runs its body again as long as the condition is true. It suits cases where the number of rounds isn't known in advance, such as reading until input ends.
**Usage:** "Use a while loop and keep fetching pages until the next link is empty."
**Related:** for loop, do-while loop (repeat-until), condition (boolean expression), infinite loop
**Plain:** The program keeps repeating something while a certain thing is still true.
**Simple:** Keep bailing while there is water in the boat. You don't know how many buckets it will take.

### infinite loop
**Meaning:** A loop whose exit condition is never met. As a bug it freezes the program or eats a CPU core, but servers, games and firmware run intentional ones that wait for work until told to stop.
**Usage:** "The page hangs because that infinite loop never advances the cursor."
**Related:** while loop, base case, event loop, halting problem
**Plain:** The program goes round and round without ever finishing, sometimes by mistake and sometimes on purpose.
**Simple:** A shampoo bottle that says lather, rinse, repeat, followed to the letter, would never let you leave the shower.

### nested loop
**Meaning:** A loop placed inside another, so the inner one runs completely for every round of the outer one. The work multiplies: two loops over a thousand items each mean a million steps.
**Usage:** "That nested loop is why the report takes minutes, build a dictionary first."
**Related:** for loop, time complexity, labeled break (loop label), iteration
**Plain:** Repetition inside repetition. The total number of steps grows much faster than either part alone.
**Simple:** Every guest clinking glasses with every other guest: easy with four people, endless at a wedding.

### loop counter (iteration variable)
**Meaning:** The variable that tracks where a loop is, often called i, either counting rounds or holding the current item. In some languages closures share one counter across rounds, so callbacks all see its final value.
**Usage:** "Don't change the loop counter inside the body, it makes the exit condition impossible to follow."
**Related:** for loop, iteration, closure, index (subscript)
**Plain:** A variable that keeps track of which round of a repetition the program is on.
**Simple:** Counting laps on your fingers while you swim, so you know when to stop.

### iteration
**Meaning:** One pass through a loop body, or more broadly the act of visiting items one after another. Many languages define a protocol for it, so that custom types work in the same for loop as built-in collections.
**Usage:** "It crashes on the third iteration, print the item before you parse it."
**Related:** for loop, iterator, recursion, generator
**Plain:** An iteration is one round of a repeated task.
**Simple:** Each page you turn and read while going through a photo album is one round.

### recursion
**Meaning:** A function solving a problem by calling itself on smaller pieces, until a case simple enough to answer directly. It fits trees and nested data well, but very deep recursion can exhaust the call stack.
**Usage:** "Use recursion for the folder tree, each subfolder is the same problem again."
**Related:** base case, stack overflow, tail call optimization, divide and conquer
**Plain:** A task is broken into smaller copies of itself, and the same instructions handle each copy.
**Simple:** Opening nesting dolls: open one, then do the same with the doll inside, until you reach the solid one.

### base case
**Meaning:** The branch of a recursive function that returns a result without calling itself again. Every recursive path has to reach one, or the calls pile up until the stack runs out.
**Usage:** "You check for an empty list but not a single element, so the base case is never hit."
**Related:** recursion, stack overflow, guard clause, termination condition
**Plain:** It's the stopping point that tells a self-repeating function the answer is now obvious.
**Simple:** When you count down aloud, reaching zero is where you stop. Without that rule you'd go into negative numbers forever.

### function call (invocation)
**Meaning:** Running a function by naming it and handing it arguments, usually with parentheses. The program jumps into the function, and continues at the calling spot with the return value once it finishes.
**Usage:** "That's a function call inside the loop, so we hit the database once per row."
**Related:** argument, return value, stack frame (activation record), call stack
**Plain:** Calling a function means asking a named set of instructions to run, and giving it what it needs.
**Simple:** Ordering at a counter: you say what you want, wait, and get something handed back.

### early exit (exit, sys.exit)
**Meaning:** Stopping before the normal end. Inside a function it means returning as soon as the result is known or the input is unusable. For a whole program it means ending the process with a call such as exit in C or sys.exit in Python, usually with a status code.
**Usage:** "Add an early exit for the empty list, and only call sys.exit in main, never inside a library."
**Related:** exit code (return code), return value, guard clause (early return), exception
**Plain:** The code stops on purpose before reaching its last line, because there is nothing useful left to do. That can end one task or the whole program.
**Simple:** You check the theater's website, see the show is sold out, and skip the rest of the plan: no bus, no line, no popcorn.

### callable
**Meaning:** Anything that can be invoked with parentheses, including functions, methods, classes and lambdas. In Python, an object becomes callable by defining a __call__ method.
**Usage:** "The sort takes any callable as the key, so pass the method itself, without calling it."
**Related:** function call (invocation), lambda, first-class function, function pointer (function reference)
**Plain:** A callable is any thing in a program that you can tell to run.
**Simple:** A doorbell, a car horn and an elevator button look different, but each does its job when you press it.

### local variable
**Meaning:** A variable declared inside a function or block and visible only there. It is typically created on each entry and gone afterwards, unless a closure captures it and keeps it alive.
**Usage:** "Make it a local variable, nothing outside this function needs it."
**Related:** scope, global variable, stack frame (activation record), shadowing
**Plain:** A local variable is a temporary note that only one part of the program can see.
**Simple:** Scribbles on a waiter's pad for one table, thrown away once that order is done.

### global variable
**Meaning:** A variable declared outside any function and reachable from large parts of the program, or only its module in languages such as Python. Because any code can change it, bugs become hard to trace and tests can affect each other.
**Usage:** "Someone overwrites that global variable during startup, pass the config in as a parameter instead."
**Related:** local variable, scope, mutable state, dependency injection
**Plain:** A global variable is a value that many parts of a program can read and change.
**Simple:** A whiteboard in the office hallway: anyone can use it, and anyone can wipe your note.

### NaN (not a number)
**Meaning:** A special floating-point value for results such as 0.0 divided by 0.0. NaN is not equal to anything, itself included, and most arithmetic with it gives NaN again, so you test with functions such as isNaN.
**Usage:** "One empty field turned into NaN and now the whole total is NaN."
**Related:** floating-point number (float, double), IEEE 754, Infinity, type coercion
**Plain:** NaN is the computer's way of saying a calculation gave no meaningful number.
**Simple:** One smudged, unreadable figure on a bill makes the total unreadable too.

### undefined variable (NameError, ReferenceError)
**Meaning:** An error from using a name that doesn't exist in any visible scope, often because of a typo, a missing import or wrong order. Python raises NameError and JavaScript ReferenceError at run time, while compiled languages reject it at build time.
**Usage:** "ReferenceError on line 40, you declared it inside the try and use it outside."
**Related:** scope, declaration, linter, type error
**Plain:** The program refers to a name that it has never been told about, so it stops and complains.
**Simple:** Asking a waiter for "the usual" at a place you've never visited: the words point to nothing.

### type error
**Meaning:** An error from applying an operation to a value that doesn't support it, such as calling a number or adding text to a list. Static type checkers report it before the program runs, dynamic languages when the line executes.
**Usage:** "The type error says None has no length, the lookup returned nothing."
**Related:** static typing, dynamic typing, type coercion, type checker
**Plain:** The program tried to do something with a kind of data that can't do that.
**Simple:** Trying to peel a brick: peeling is a fine thing to do, just not to that object.

### logic error
**Meaning:** A mistake where the code is valid and runs without complaint but does the wrong thing, such as using < instead of >. No compiler can know what you meant, so tests and debugging are how you find it.
**Usage:** "No crash, no warning, just a logic error: we apply the discount twice."
**Related:** syntax error, runtime error, unit test, debugging
**Plain:** The program works as written, but what was written isn't what the author wanted.
**Simple:** A recipe with sugar and salt swapped: every step can be followed perfectly and the cake is still awful.

### warning (compiler warning)
**Meaning:** A message saying that code is legal but suspicious, such as an unused variable or a comparison between signed and unsigned values. The build still succeeds unless warnings are set to count as errors.
**Usage:** "Don't ignore that warning, the function can reach the end without returning anything."
**Related:** linter, static analysis, compile error, undefined behavior
**Plain:** The compiler builds your program but points out something that looks like a mistake.
**Simple:** A dashboard light in a car: you can still drive, but you'd better check what it means.

### magic number
**Meaning:** A bare number in code whose meaning isn't explained, such as 86400 in the middle of a calculation. Replacing it with a named constant documents the intent and gives one place to change it.
**Usage:** "What is this 37? Give that magic number a name before we merge."
**Related:** constant, hard-coded value, enum, readability
**Plain:** A number that appears in a program with no hint of why it is that number.
**Simple:** A sticky note saying only "4711" on the fridge. A label like "alarm code" would have saved the guessing.

### hard-coded value
**Meaning:** A value such as a path, URL or limit written directly into source code, so changing it means editing and redeploying. Values that differ between environments belong in configuration, and secrets should never be hard-coded.
**Usage:** "The staging URL is hard-coded, production is calling the wrong server."
**Related:** magic number, configuration file, environment variable, constant
**Plain:** Something that might need to change is fixed inside the program itself.
**Simple:** A clock painted onto a wall shows one time. A real clock can be set.

### naming convention (camelCase, snake_case, PascalCase)
**Meaning:** An agreed way of spelling names, such as camelCase for Java methods, snake_case for Python functions and PascalCase for class names in many languages. In Go, a capital first letter also decides whether a name is exported.
**Usage:** "This is a Python file, stick to the naming convention and use snake_case."
**Related:** identifier, code style, linter, case sensitivity
**Plain:** Rules for how to write names made of several words, so a whole code base looks consistent.
**Simple:** One family writes dates day first on every calendar entry, so nobody has to guess.

### case sensitivity
**Meaning:** Whether uppercase and lowercase letters make different identifiers. C, Java, Python and JavaScript treat count and Count as two names, while Pascal, SQL keywords and most of VBA ignore the difference.
**Usage:** "It's case sensitive, you're reading userId but we saved userID."
**Related:** identifier, naming convention (camelCase, snake_case, PascalCase), undefined variable (NameError, ReferenceError)
**Plain:** In many programming languages a capital letter matters: two words that differ only in that are different things.
**Simple:** Like a password, where "Sunset" and "sunset" don't open the same door.

### floating-point number (float, double)
**Meaning:** A number type that stores an approximation in binary with a fixed amount of precision, usually 32 bits for float and 64 for double. Many decimal fractions can't be stored exactly, so 0.1 + 0.2 isn't exactly 0.3.
**Usage:** "Don't compare floats with equals, check that the difference is tiny."
**Related:** IEEE 754, NaN (not a number), rounding error, decimal type
**Plain:** The usual way computers hold numbers with a decimal point. They are very close to the true value but often not exact.
**Simple:** Writing one third as 0.333: good enough for most uses, but three of them don't quite make one.

### integer overflow (wraparound)
**Meaning:** A calculation whose result doesn't fit the integer type. Unsigned C values wrap around, signed overflow in C and C++ is undefined behavior, Java wraps silently, and Python integers simply grow.
**Usage:** "The ID went negative, we overflowed a 32-bit int."
**Related:** signed vs unsigned, fixed-width integer types (int32_t, u8), undefined behavior
**Plain:** A number gets too big for the space reserved for it and turns into something wrong.
**Simple:** A car's odometer with six digits rolls from 999999 back to 000000.

### signed vs unsigned
**Meaning:** A signed integer type can hold negative values, while an unsigned one uses all its bits for zero and above, roughly doubling the upper limit. Mixing them in a C comparison converts values and can give surprising results.
**Usage:** "The length is unsigned, so subtracting from zero gives a huge number, not minus one."
**Related:** two's complement, integer overflow (wraparound), fixed-width integer types (int32_t, u8)
**Plain:** Some number types allow a minus sign and some only count from zero upward, which lets them go higher.
**Simple:** A thermometer shows below zero. A visitor counter never does.

### fixed-width integer types (int32_t, u8)
**Meaning:** Integer types whose size in bits is stated in the name, such as int32_t in C or u8 and i64 in Rust. They are used where layout matters, as in file formats and protocols, because plain C int and long vary between platforms.
**Usage:** "Use uint32_t in the header struct, long has a different size on the other platform."
**Related:** signed vs unsigned, integer overflow (wraparound), binary format, endianness
**Plain:** Number types that promise exactly how much room they take, so data means the same on every machine.
**Simple:** Shipping boxes in stated sizes: a medium box is the same in every warehouse.

### character type (char)
**Meaning:** A type for one unit of text, and its size depends on the language: a byte in C, 16 bits in Java and C#, a full Unicode scalar value in Rust. One visible symbol may need several of them.
**Usage:** "The emoji breaks because a Java char only holds half of it."
**Related:** string, Unicode, UTF-8, byte
**Plain:** A type meant to hold a single letter, digit or sign, though some symbols don't fit into just one.
**Simple:** One tile in a word game holds one letter. Some fancy symbols need two tiles side by side.

### byte
**Meaning:** A unit of eight bits that holds values from 0 to 255, and the basic unit of raw data in files and network traffic. Languages offer it as unsigned char, uint8_t or byte, and Java's byte is signed.
**Usage:** "Read it as bytes first, we don't know the encoding yet."
**Related:** bit, character type (char), encoding, byte array
**Plain:** A byte is a small chunk of computer data made of eight ones and zeros.
**Simple:** A single box on a form that can hold any one of 256 different marks.

### hexadecimal literal (0x)
**Meaning:** A number written in base 16 in source code, starting with 0x and using digits 0 to 9 and letters A to F. Each digit stands for four bits, which makes it handy for colors, masks and addresses.
**Usage:** "Write the mask as 0xFF, it's obvious that it's the lowest byte."
**Related:** binary literal (0b), bit mask (flags), byte, color code
**Plain:** A way to write numbers with sixteen different digits, which fits neatly with how computers store data.
**Simple:** After 9 you keep counting with A to F, as if you had sixteen fingers.

### binary literal (0b)
**Meaning:** A number written directly as ones and zeros with the prefix 0b, supported by Python, Java, JavaScript, Rust, C++ and others. It makes the position of each flag or field visible.
**Usage:** "Write the register value as a binary literal, then you can see which bits are set."
**Related:** hexadecimal literal (0x), bit mask (flags), numeric separator (digit separator), bitwise operator
**Plain:** Code can spell out a number exactly as the computer stores it, digit by digit in ones and zeros.
**Simple:** Drawing a row of switches as up and down marks instead of writing one total for them.

### numeric separator (digit separator)
**Meaning:** A character allowed inside number literals to group digits without changing the value, such as 1_000_000 in Python, Java, JavaScript and Rust, or 1'000'000 in C++.
**Usage:** "Add separators, I can't tell if that's ten million or a hundred million."
**Related:** literal, hexadecimal literal (0x), binary literal (0b), readability
**Plain:** A small mark that splits a long number into groups so people can read it. The computer ignores it.
**Simple:** The same idea as the commas in a large price tag, just with a different mark.

### command-line arguments (argv)
**Meaning:** The strings given to a program when it is started, available as argv, sys.argv or a parameter of main. The first entry is often the program name, and libraries parse the rest into options and values.
**Usage:** "It crashes without arguments, check the length of argv before reading the second one."
**Related:** argument parser, environment variable, shell, exit code (return code)
**Plain:** Extra words typed after a program's name that tell it what to work on or how.
**Simple:** Telling a taxi driver the address and "take the highway" as you get in.

### standard input and output (stdin, stdout, stderr)
**Meaning:** Three streams a process normally starts with: stdin to read from, stdout for results and stderr for errors and diagnostics. The shell can redirect or pipe them, so a program needn't know whether it talks to a terminal or a file.
**Usage:** "Log to stderr, or the progress messages end up in the piped output."
**Related:** pipe, redirection, print (console output), stream
**Plain:** The default doors of a program: one where data comes in, one for results and one for complaints.
**Simple:** An office desk with an inbox, an outbox and a separate tray for problems.

### print (console output)
**Meaning:** Writing text to the terminal or browser console with print, printf, console.log or similar. It is the quickest way to see what code is doing, and output may be buffered, so it can appear late or be lost in a crash.
**Usage:** "Just print the value right before the call and see what we're actually passing."
**Related:** standard input and output (stdin, stdout, stderr), logging, debugger, output buffering
**Plain:** An instruction that makes the program show a message on the screen.
**Simple:** A worker calling out "now adding the eggs" so you can follow along from the next room.

### Hello World
**Meaning:** The traditional first program that only outputs the words Hello, World. Writing it in a new language or setup shows that the compiler or interpreter, build and run steps work before anything bigger is tried.
**Usage:** "I got Hello World running on the new toolchain, now we can port the real code."
**Related:** toolchain, print (console output), REPL, scaffolding
**Plain:** The tiny program people write first, just to see that everything is set up and working.
**Simple:** Saying "testing, one, two" into a microphone before the show starts.

### environment variable
**Meaning:** A named text value that a process inherits from whatever started it, read through calls such as getenv or os.environ. Programs use them for settings and credentials that differ between machines, without changing the code.
**Usage:** "Read the port from an environment variable and fall back to a default."
**Related:** configuration file, command-line arguments (argv), hard-coded value, process
**Plain:** A setting that lives outside the program, which the program looks up when it runs.
**Simple:** A note on the meeting room door saying today's Wi-Fi password: same visitors, different value per room.

### exit code (return code)
**Meaning:** The small integer a process hands back when it ends. By convention 0 means success and anything else a failure, and shells, scripts and CI pipelines decide the next step based on it.
**Usage:** "The script swallows the error and returns exit code zero, so CI stays green."
**Related:** early exit (exit, sys.exit), shell script, CI pipeline, standard input and output (stdin, stdout, stderr)
**Plain:** A number a program leaves behind when it finishes, telling others whether it worked.
**Simple:** A thumbs up or a numbered complaint slip that a courier hands back after a delivery.

### shebang (#!)
**Meaning:** A first line starting with #! that names the interpreter for a script on Unix-like systems, such as #!/usr/bin/env python3. The kernel reads it when the file is executed directly.
**Usage:** "Add a shebang and make it executable, then nobody has to type python first."
**Related:** interpreter, script, Bash (shell script), file permissions
**Plain:** A first line in a script file that says which program should run it.
**Simple:** A label on a sheet of music saying "for violin", so it goes to the right player.

### script
**Meaning:** A program that is run straight from its source by an interpreter or engine, usually to automate a task or glue other things together. The line between script and application is about size and use more than language.
**Usage:** "I wrote a quick script to rename those files, no need for a whole project."
**Related:** interpreter, shebang (#!), automation, scripting language
**Plain:** A short list of instructions for the computer that you run as it is, often to save repetitive work.
**Simple:** The checklist a house sitter follows: water plants, feed the cat, take in the mail.

### snippet
**Meaning:** A small piece of code meant to be copied or inserted, such as a ready loop or API call. Editors store snippets as templates that expand from a short trigger. Copied code still needs reading and adapting.
**Usage:** "Paste the snippet from the docs, then change the timeout to fit our case."
**Related:** boilerplate, code reuse, autocomplete, gist
**Plain:** A short piece of ready-made code you can drop into your own program.
**Simple:** A saved email signature: one short block you insert again and again.

### pseudocode
**Meaning:** A description of an algorithm that looks like code but follows no language's strict rules and can't be run. It lets people discuss the logic in design talks, papers and interviews without syntax details.
**Usage:** "Sketch it in pseudocode first, we can argue about the language later."
**Related:** algorithm, flowchart, design document
**Plain:** A half-way mix of plain words and code used to plan how a program should work.
**Simple:** Sketching a floor plan on a napkin before anyone draws the exact building plans.

### algorithm
**Meaning:** A finite, precise procedure that turns an input into a solution, such as sorting a list or finding the shortest route. The same algorithm can be written in any language, and its cost grows in characteristic ways with input size.
**Usage:** "It's not the language that's slow, the algorithm compares every pair of records."
**Related:** time complexity, data structure, pseudocode, sorting
**Plain:** A clear step-by-step method for solving a problem, which a computer can follow.
**Simple:** Looking up a word by opening a dictionary in the middle and halving the search each time.

### state
**Meaning:** Everything a running program remembers at a given moment, including variable values, object fields and where execution is. The more state that can change and be shared, the harder code is to reason about and test.
**Usage:** "The bug only appears after a second login, some state survives the logout."
**Related:** variable, side effect, pure function, immutability
**Plain:** State is what a program currently knows or has stored, which affects what it does next.
**Simple:** A chess board in mid game: where the pieces stand now decides which moves are possible.

### idempotent function (idempotence)
**Meaning:** A function whose effect is the same whether it runs once or several times on the same input or data, such as setting a flag or removing an item if present. This makes retries safe.
**Usage:** "Make the cleanup idempotent, it can get called twice during shutdown."
**Related:** side effect, pure function, retry, at-least-once delivery
**Plain:** Doing it again changes nothing further, so repeating by accident does no harm.
**Simple:** Pressing the crosswalk button five times asks for the same green light as pressing it once.

### deterministic vs nondeterministic
**Meaning:** Deterministic code gives the same result every time for the same input and starting state. Random numbers, clocks, thread scheduling and unordered iteration can make results differ between runs, which makes tests flaky and bugs hard to reproduce.
**Usage:** "The test is nondeterministic because it depends on the order the threads finish."
**Related:** pure function, race condition, random seed, flaky test
**Plain:** Either a program always does the same thing with the same input, or its result can vary from run to run.
**Simple:** A calculator always gives the same sum. A shuffled deck deals you a different hand each time.

### invariant
**Meaning:** A condition that should always hold at certain points, such as before every loop round or whenever an object's public method returns. Stating and asserting invariants helps catch bugs close to where they start.
**Usage:** "The invariant is that the queue stays sorted, assert it after every insert."
**Related:** assertion, precondition, postcondition, encapsulation
**Plain:** A rule about the program's data that must never be broken while it runs.
**Simple:** In double-entry bookkeeping both sides must balance after every entry. If they don't, something went wrong just now.

### boilerplate
**Meaning:** Repetitive code that a language or framework requires but that says little about the actual task, such as getters, setup or configuration. Generators, macros and newer language features try to reduce it.
**Usage:** "Use a record here and drop forty lines of boilerplate."
**Related:** code generation, macro, snippet, scaffolding
**Plain:** Standard code you have to write again and again before you get to the interesting part.
**Simple:** Filling in your name and address on every single form, even for the same office.

### abstraction
**Meaning:** Giving something a simpler face, such as a function, type or interface, so callers can use it without knowing how it works inside. A good abstraction hides details that may change, a bad one leaks them anyway.
**Usage:** "Put an abstraction over storage, so the caller doesn't care if it's disk or cloud."
**Related:** interface, encapsulation, leaky abstraction, modularity
**Plain:** Hiding the complicated parts behind something simple to use.
**Simple:** You turn a tap and water comes. You don't need to know anything about pumps or pipes.

### chained comparison
**Meaning:** Writing several comparisons in a row, such as 0 < x < 10. Python checks both parts as you'd expect from math. In C or JavaScript the first result, true or false, gets compared with the next number instead.
**Usage:** "That chained comparison works in Python, but here it's always true, split it with and."
**Related:** comparison operator, logical operator (and, or, not), type coercion, operator precedence
**Plain:** Writing a range check in one go. Some languages understand it, others quietly calculate something else.
**Simple:** Asking "is the parcel between 2 and 5 kilos?" in one breath, and some clerks mishear it as two odd questions.

### comma operator
**Meaning:** An operator in C, C++ and JavaScript that evaluates the left expression, discards its result, then evaluates and yields the right one. The commas between function arguments are not this operator.
**Usage:** "The for loop uses the comma operator to move both indexes in one step."
**Related:** evaluation order, sequence point, for loop, side effect
**Plain:** A way to squeeze two actions into a spot meant for one, keeping only the second answer.
**Simple:** "Lock the window, hand me the key": both get done, but you only receive the key.

### evaluation order
**Meaning:** The order in which operands and arguments are computed, which is separate from operator precedence. Java and Python go largely left to right, while C and C++ leave much of it unspecified.
**Usage:** "Both arguments change the counter, and the evaluation order isn't guaranteed in C."
**Related:** operator precedence, side effect, sequence point, undefined behavior
**Plain:** Which part of a line the computer works out first. It matters when one part changes something another part reads.
**Simple:** Two people share one bank card: who withdraws first changes what the second one sees.

### fallthrough
**Meaning:** In a switch, execution continuing from one case into the next because nothing stops it, as happens in C, Java and JavaScript without break. Go requires the keyword fallthrough to do it on purpose.
**Usage:** "Missing break, so the delete case falls through into the archive case."
**Related:** switch statement, break, pattern matching, linter
**Plain:** After handling one choice, the program carries on into the next choice's instructions too.
**Simple:** Taking the stairs down to the second floor and, without a door to stop you, walking on to the first.

### labeled break (loop label)
**Meaning:** A break or continue that names an outer loop, so it acts on that loop instead of the nearest one. Java, JavaScript, Go and Rust have it, while C programmers use a flag, a function return or goto.
**Usage:** "Label the outer loop and break out of both once you find the match."
**Related:** nested loop, break, goto, early return
**Plain:** A way to say which of several nested repetitions you want to leave.
**Simple:** Searching every drawer of every cabinet: once you find the keys, you stop the whole search, not just that drawer.

### do-while loop (repeat-until)
**Meaning:** A loop that runs its body first and checks the condition afterwards, so the body executes at least once. C and Java write do-while, while Pascal and Lua use repeat-until, which stops when the condition becomes true.
**Usage:** "A do-while fits the menu, we have to show it once before we know the choice."
**Related:** while loop, for loop, condition (boolean expression), iteration
**Plain:** The program does the task once and only then asks whether to do it again.
**Simple:** Taste the soup, then decide whether it needs another pinch of salt. You always taste at least once.

### pass by sharing (call by object reference)
**Meaning:** The way Python, Java objects and JavaScript pass arguments: the function gets its own copy of the reference to the same object. Changing the object is visible to the caller, but assigning a new object to the parameter is not.
**Usage:** "It's pass by sharing, appending changes the caller's list, reassigning the parameter doesn't."
**Related:** pass by value, pass by reference, mutability, reference
**Plain:** A function receives directions to the same thing the caller has. It can change that thing, but can't swap the caller's directions for others.
**Simple:** You give a friend your home address. They can paint your door, but moving their own note elsewhere doesn't move you.

### out parameter (output parameter)
**Meaning:** A parameter the function writes a result into, so it can hand back more than the return value. C does it with pointers, C# has the out keyword, and newer code often returns a tuple or struct instead.
**Usage:** "The return value is just success or failure, the parsed number comes back in the out parameter."
**Related:** pass by reference, multiple return values, pointer, return value
**Plain:** The caller hands over an empty slot, and the function fills it with an answer.
**Simple:** Giving the baker your own box and getting it back with the cake inside.

### multiple return values
**Meaning:** A function giving back several results at once. Go supports this directly, while Python, Rust and others return a tuple that the caller can unpack into separate names.
**Usage:** "It returns the value and an error, check the second one before using the first."
**Related:** tuple, destructuring, out parameter (output parameter), error handling
**Plain:** One request to a function can bring back more than one answer.
**Simple:** A cashier hands you both your change and a receipt in one go.

### function pointer (function reference)
**Meaning:** A variable that holds which function to call, so the choice can be made or passed around at run time. C uses it for callbacks and dispatch tables, and higher-level languages offer the same through function references and lambdas.
**Usage:** "Pass a function pointer for the comparison, then one sort routine covers every type."
**Related:** callback, first-class function, vtable, lambda
**Plain:** A program can store which action to run and decide later to run it.
**Simple:** A speed dial button: you choose whose number it holds, and pressing it calls that person.

### variadic function (varargs)
**Meaning:** A function that accepts a varying number of arguments, such as printf in C or a Python function with *args. The extra values arrive as a list or similar, and C offers no automatic check of their count or types.
**Usage:** "Make the logger variadic, so callers can pass as many fields as they like."
**Related:** argument, spread operator, function signature, format string
**Plain:** A function that can be given one thing, five things or none.
**Simple:** A shopping bag takes however many items you put in, unlike an egg box with exactly six spots.

### inline function
**Meaning:** A function whose body the compiler may put directly at the call site, avoiding the cost of a call. In C and C++ the inline keyword mainly affects linkage rules, and the optimizer decides for itself what to inline.
**Usage:** "Don't add inline everywhere hoping for speed, check what the optimizer already does."
**Related:** compiler optimization, macro, header file, code bloat
**Plain:** Instead of jumping off to a helper and back, the helper's instructions are copied right where they're needed.
**Simple:** Writing a short cooking step into the recipe itself instead of saying "see page 90".

### predicate
**Meaning:** A function that returns true or false about a value, such as is_even or a check for an active user. Filter, find and sort helpers often take one as an argument.
**Usage:** "Pass a predicate to filter and keep the loop out of your own code."
**Related:** higher-order function, filter, lambda, condition (boolean expression)
**Plain:** A small yes-or-no test that a program can apply to one thing after another.
**Simple:** A sieve asks each grain one question: are you small enough to pass?

### helper function (utility function)
**Meaning:** A small function that does a supporting job for other code, such as formatting a date or trimming input. It removes repetition and gives a step a name, though large utility modules tend to turn into dumping grounds.
**Usage:** "Pull that parsing into a helper function, we do it in three places."
**Related:** refactoring, code reuse, private method, DRY principle
**Plain:** A little tool inside a program that handles one side task so the main code stays clear.
**Simple:** A bottle opener: a minor tool, but nobody wants to improvise one each time.

### built-in function
**Meaning:** A function the language provides everywhere without an import, such as len and range in Python. Reusing its name for your own variable hides it in that scope.
**Usage:** "You named the variable list, now the built-in is shadowed and the next call fails."
**Related:** standard library, shadowing, import, namespace
**Plain:** A ready-made function that comes with the language and works straight away.
**Simple:** The tools already attached to a pocketknife, there before you buy anything extra.

### swap
**Meaning:** Exchanging the values of two variables or array slots, a basic step in sorting and shuffling. Without a temporary variable the first value gets overwritten, though Python and several other languages can swap in one line.
**Usage:** "Swap the two entries in place, no need to build a new array."
**Related:** assignment, tuple, destructuring, sorting
**Plain:** Two stored values trade places, so each spot ends up holding what the other had.
**Simple:** To trade the drinks in two full glasses, you need a third empty one for a moment.

### dot notation (member access)
**Meaning:** Using a period to reach a field or method belonging to an object, module or struct, as in user.name. Accessing a member of a missing value fails, which is why many languages add a safe form such as ?. for it.
**Usage:** "You can't use dot notation for a key with a hyphen, use brackets."
**Related:** method, field, optional chaining, namespace
**Plain:** A dot in code means "the thing belonging to this thing".
**Simple:** Like saying "kitchen.fridge.milk" to lead someone from the room to the shelf to the item.
