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
