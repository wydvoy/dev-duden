# Programming basics

The first words of programming.

### programming (coding)
**Meaning:** Writing instructions in a programming language so a computer performs a task, which also involves breaking down the problem, testing and fixing mistakes.
**Usage:** "Most of programming today was reading code and working out why it does that."
**Related:** code, programming language, debugging, algorithm
**Plain:** Telling a computer what to do by writing it down in a language it can follow.
**Simple:** Writing a very exact recipe for a cook who does precisely what it says and nothing more.

### program (computer program)
**Meaning:** A set of instructions, stored as files, that a computer can run to do a task. While it is running, the operating system calls that running instance a process.
**Usage:** "The program exits right away because it can't find its config file."
**Related:** process, executable, source code, software
**Plain:** Something a computer runs to do a job, such as a calculator or a game.
**Simple:** Sheet music is the program. The performance of it is the running program.

### software
**Meaning:** The programs and related data that tell hardware what to do, including operating systems, applications and firmware. Unlike hardware it can be copied and updated without changing the physical machine.
**Usage:** "The device is fine, it's a software problem that an update will fix."
**Related:** hardware, program, operating system, firmware
**Plain:** The parts of a computer you can't touch: the programs that make the machine useful.
**Simple:** A music player is hardware. The songs and the instructions that play them are software.

### programming language
**Meaning:** A formal language with exact rules of form and meaning for writing programs, which a compiler or interpreter turns into actions. Languages differ in how much they handle for you and what they suit.
**Usage:** "Pick the programming language the team can maintain, not the newest one."
**Related:** syntax, semantics, compiler, interpreter
**Plain:** A language made for giving computers precise instructions.
**Simple:** Music notation is a strict written language that tells a player exactly what to do. Code does that for computers.

### syntax
**Meaning:** The rules for how code must be written to be valid, such as where brackets, keywords and punctuation go. Syntax says nothing about whether the program does the right thing.
**Usage:** "The syntax is different in this language, there are no braces around blocks."
**Related:** semantics, syntax error, parser, syntax highlighting
**Plain:** The spelling and grammar of a programming language.
**Simple:** "Dog the barked" breaks English grammar. A missing bracket does the same in code.

### semantics
**Meaning:** What valid code means, that is, what it does when it runs. Two lines can look alike in different languages and still behave differently.
**Usage:** "It compiles in both languages, but the semantics of integer division differ."
**Related:** syntax, type system, undefined behavior, specification
**Plain:** The meaning behind correctly written code.
**Simple:** "The chair ate the soup" is good grammar but odd meaning. Code can be well formed and still do something you didn't intend.

### variable
**Meaning:** A named reference to a value that the program can read and, in many cases, change while it runs. Where it is declared decides which code can see it and how long it lives.
**Usage:** "Give that variable a clearer name than x2."
**Related:** constant, assignment, scope, data type
**Plain:** A name for a piece of information the program remembers and can update.
**Simple:** A labeled box called "score" whose contents you swap as the game goes on.

### constant
**Meaning:** A named value that isn't meant to change after it is set, such as a maximum retry count. It documents intent and lets the compiler or linter catch accidental reassignment.
**Usage:** "Make that magic number a constant called MAX_RETRIES."
**Related:** variable, immutability, magic number, configuration
**Plain:** A named value that stays the same while the program runs.
**Simple:** The number of days in a week: you give it a name once and never change it.

### data type (type)
**Meaning:** The kind of a value, such as integer, text, boolean or list, which decides what operations are allowed on it and how it is stored.
**Usage:** "The data type of that column is text, so sorting puts 10 before 9."
**Related:** type error, type conversion, static typing, variable
**Plain:** The sort of information something is, such as a number or a word. Computers treat each sort differently.
**Simple:** You can add two prices, but adding two street names makes no sense.

### integer (int)
**Meaning:** A whole number without a fractional part. In many languages an int has a fixed size, such as 32 or 64 bits, which limits its range, and signed and unsigned versions differ in whether negatives are allowed.
**Usage:** "Store money as an integer number of cents, not as a float."
**Related:** floating-point number, integer overflow, unsigned integer, data type
**Plain:** A number with nothing after the decimal point, such as -3, 0 or 42.
**Simple:** You can count 5 apples or 6 apples, and this type has no way to say five and a half.

### integer overflow
**Meaning:** A calculation produces a number too large or small for its fixed-size integer type. Depending on the language it wraps around, raises an error or is undefined behavior, and unchecked overflows can cause serious bugs.
**Usage:** "The counter went negative after two billion, classic integer overflow."
**Related:** integer, bit width, undefined behavior, bounds checking
**Plain:** A number grows bigger than the space reserved for it, and the result comes out wrong.
**Simple:** A two-digit counter that reaches 99 and then shows 00.

### floating-point number (float, double)
**Meaning:** A number format that stores a sign, digits and an exponent in binary, covering a huge range with limited precision. A float usually has 32 bits and a double 64, and many decimal fractions are only approximated.
**Usage:** "Use a double for the coordinates, a float loses precision that far from zero."
**Related:** integer, rounding error, IEEE 754, decimal type
**Plain:** The usual way computers store numbers with a decimal point. It is close, but not always exact.
**Simple:** Like scientific notation with a fixed number of digits: very big and very small fit, but the fine detail gets cut off.

### floating-point rounding error (0.1 + 0.2)
**Meaning:** Tiny inaccuracies that appear because binary floating point can't represent many decimal fractions exactly, so 0.1 + 0.2 gives slightly more than 0.3. Compare with a tolerance, and use integers or decimal types for money.
**Usage:** "The test fails because of floating-point rounding, compare with a tolerance."
**Related:** floating-point number, epsilon, decimal type, IEEE 754
**Plain:** Computers can be off by a hair when doing math with decimals, and an exact comparison then fails.
**Simple:** One third written as 0.333 never quite adds up to 1. Computers have the same trouble with 0.1.

### string
**Meaning:** A sequence of characters used to hold text, such as a name or a message. Many languages make strings immutable, and their length in bytes can differ from the number of characters a reader sees.
**Usage:** "The ID is a string, don't parse it as a number or you'll lose the leading zeros."
**Related:** character, string interpolation, Unicode, string escaping
**Plain:** A piece of text inside a program, usually written between quotes.
**Simple:** Letters threaded like beads on a cord: "h", "e", "l", "l", "o".

### string interpolation (template string)
**Meaning:** Writing variables or expressions directly inside a string so their values are filled in, as in "Hello {name}". It must not be used to build database queries or shell commands from user input.
**Usage:** "Use string interpolation for the log line, it's easier to read than all those plus signs."
**Related:** string, concatenation, template, SQL injection
**Plain:** Putting changing values straight into a sentence in the code.
**Simple:** A greeting card with a blank that fills itself with each person's name.

### string escaping (escape character)
**Meaning:** Marking characters inside a string so they are read as data or as special codes, often with a backslash: \" for a quote and \n for a new line. Each context, such as HTML or SQL, has its own rules.
**Usage:** "Escape the quotes inside the string or it ends too early."
**Related:** string, HTML entities, raw string, regular expression
**Plain:** A small signal that tells the computer "treat the next character differently".
**Simple:** In a quoted sentence that itself contains quotes, you need a mark showing which quote ends the sentence.

### character (char)
**Meaning:** A single letter, digit or symbol in text. What a char type holds varies by language, from one byte to one Unicode code unit or code point, so one visible character may need several.
**Usage:** "Don't assume one char is one letter, accented names will break."
**Related:** string, Unicode, code point, character encoding
**Plain:** One sign of text, such as A, 7 or ?. Char is short for character.
**Simple:** A single tile in a word game. Line up tiles and you get a word.

### boolean (bool, true or false)
**Meaning:** A data type with only two values, true and false, used for conditions and flags. It is named after the mathematician George Boole.
**Usage:** "Call the boolean isActive so the condition reads like a sentence."
**Related:** if statement, logical operator, feature flag, data type
**Plain:** A value that can only be yes or no.
**Simple:** A light switch: on or off, with nothing in between.

### null (nil, None)
**Meaning:** A special value meaning that there is no value or object. Using it as if it were real causes a common kind of crash, so code checks for it or uses types that make absence explicit.
**Usage:** "The user has no address, so the field is null and the page crashes."
**Related:** null pointer exception, undefined, optional type, default value
**Plain:** A marker that says "nothing here". It differs from zero or an empty text.
**Simple:** An empty parking space. A car with an empty tank is still a car, but here there is no car at all.

### undefined
**Meaning:** In JavaScript, the value of a variable that has no assigned value, a missing property or a function that returns nothing. It differs from null, which code sets on purpose to mean empty.
**Usage:** "You're getting undefined because the property is spelled userName, not username."
**Related:** null, variable, optional chaining, type error
**Plain:** The program looked for a value and found that none was ever given.
**Simple:** A labeled drawer nobody has put anything into yet, or a drawer label that doesn't exist.

### list
**Meaning:** An ordered collection of values that can usually grow and shrink, with each item reachable by position. Behind the name there may be a dynamic array or a linked list, which differ in speed.
**Usage:** "Append the result to the list and sort it at the end."
**Related:** array, index, loop, data structure
**Plain:** Several values kept in order under one name.
**Simple:** A shopping list you can add to, cross off and read from top to bottom.

### index (zero-based indexing)
**Meaning:** The number that gives an item's position in a list or array. Many languages count from zero, so the first item is at index 0 and the last at length minus one.
**Usage:** "Index 5 is out of range, the list only has five items, 0 to 4."
**Related:** array, list, off-by-one error, loop
**Plain:** An item's position number. Programmers often start counting at 0 instead of 1.
**Simple:** In some buildings the ground floor is 0, so the fifth level from the bottom is labeled 4.

### off-by-one error
**Meaning:** A bug where a count, index or boundary is one too many or one too few, often from confusing < with <= or forgetting that counting starts at zero.
**Usage:** "The last row is missing, probably an off-by-one in the loop condition."
**Related:** index, loop, boundary testing, array
**Plain:** A mistake of exactly one, such as skipping the last item or going one step too far.
**Simple:** A 10 meter fence with a post every meter needs 11 posts, not 10.

### loop (for loop, while loop)
**Meaning:** A construct that repeats a block of code. A for loop typically walks over a range or collection, and a while loop runs as long as a condition stays true. A condition that never ends gives an infinite loop.
**Usage:** "Loop over the orders and add up the totals."
**Related:** iteration, condition, infinite loop, recursion
**Plain:** Code that does the same steps again and again until it's done.
**Simple:** Washing dishes: take a plate, wash it, repeat while dirty plates remain.

### loop iteration (iterating)
**Meaning:** One pass through the body of a loop, or more broadly the act of going through the items of a collection one by one.
**Usage:** "It fails on the third iteration, when it hits the empty record."
**Related:** loop, iterator, index, collection
**Plain:** One round of a repeated step.
**Simple:** Each lap around a running track is one iteration of the same run.

### iterator
**Meaning:** An object that gives out the items of a collection or sequence one at a time and remembers its position, so code can loop without knowing how the data is stored.
**Usage:** "That iterator is already used up, which is why the second loop prints nothing."
**Related:** loop, collection, generator, lazy evaluation
**Plain:** A helper that hands you the next item each time you ask.
**Simple:** A ticket dispenser that gives one slip per pull until the roll is empty.

### if statement (conditional)
**Meaning:** A construct that runs one block of code only when a condition is true, optionally with else branches for other cases.
**Usage:** "Add an if statement for the empty cart, right now it charges zero."
**Related:** boolean, switch statement, guard clause, ternary operator
**Plain:** A fork in the code: do this if something is true, otherwise do that.
**Simple:** If it's raining, take an umbrella, else wear sunglasses.

### switch statement (pattern matching)
**Meaning:** A construct that chooses among several branches based on one value. Pattern matching extends it to match the shape or type of data and pull out parts. In some languages a case falls through to the next without a break.
**Usage:** "Replace that chain of ifs with a switch on the order status."
**Related:** if statement, enum, default case, fall-through
**Plain:** A way to pick one of many paths depending on a value.
**Simple:** A vending machine: button 1 gives water, button 2 juice, and anything else shows an error.

### function (method, procedure)
**Meaning:** A named block of code that performs a task, can take inputs and can return a result, so it can be reused and tested on its own. A method is a function that belongs to a class or object.
**Usage:** "Pull that into a function, we have the same ten lines in three places."
**Related:** parameter, return value, function call, refactoring
**Plain:** A small named recipe inside a program that you can use whenever you need it.
**Simple:** "Make coffee" is one name for several steps. You say the name and the steps happen.

### parameter vs argument
**Meaning:** A parameter is the name listed in a function's definition, and an argument is the actual value passed when the function is called. People often use the words loosely.
**Usage:** "The function has a timeout parameter, but you're passing the argument in seconds instead of milliseconds."
**Related:** function, function signature, default argument, return value
**Plain:** One is the blank in the instructions, the other is what you fill into it.
**Simple:** A form has a "name" field. The field is the parameter, and "Sam" written in it is the argument.

### return value
**Meaning:** The result a function hands back to the code that called it, usually ending the function at that point.
**Usage:** "You call save but ignore the return value, which says whether it worked."
**Related:** function, void function, function call, error handling
**Plain:** What you get back after asking a piece of code to do something.
**Simple:** You send a friend to check the mailbox, and the return value is the letter they bring back.

### function signature
**Meaning:** A function's name, parameters and, in many languages, return type, which together say how to call it. What counts as part of the signature differs between languages.
**Usage:** "Changing the function signature breaks every caller, add an optional parameter instead."
**Related:** function, parameter, return type, overloading
**Plain:** The label of a function that says what it needs and what it gives back.
**Simple:** A recipe card's top line: name, ingredients required and what comes out, without the cooking steps.

### void function (no return value)
**Meaning:** A function that gives no result back and is called only for what it does, such as writing a log line or updating a screen. void is the keyword for this in C, Java and several other languages.
**Usage:** "It's a void function, so you can't assign it to a variable."
**Related:** return value, side effect, function signature, data type
**Plain:** A piece of code that does a job but hands nothing back.
**Simple:** Asking someone to close the window: something happens, but they bring you nothing.

### scope (local, global)
**Meaning:** The region of code where a name can be used. A local name exists only inside its function or block, while a global one is visible across the program or module.
**Usage:** "The variable is out of scope after the loop, declare it outside."
**Related:** variable, global variable, closure, variable shadowing
**Plain:** Where in the code a name is known.
**Simple:** A nickname used only inside your family versus a legal name known everywhere.

### global variable
**Meaning:** A variable that any part of the program can read and often change. It makes behavior hard to follow and test, because a change in one place affects others without any visible connection.
**Usage:** "Something resets that global variable between requests, pass the value in instead."
**Related:** scope, shared state, side effect, dependency injection
**Plain:** A value that every part of a program can reach and change, which easily causes surprises.
**Simple:** A single whiteboard in the office that anyone can erase. When your note vanishes, it could have been anybody.

### variable shadowing
**Meaning:** A variable declared in an inner scope with the same name as an outer one, hiding the outer one inside that block. Changes to the inner variable don't affect the outer, which can cause confusing bugs.
**Usage:** "You declared count again inside the loop and shadowed the outer one."
**Related:** scope, variable, linter, closure
**Plain:** Two things share a name, and the nearer one hides the other.
**Simple:** In a room with its own "Alex", people mean that Alex, not the famous one with the same name.

### statement vs expression
**Meaning:** An expression is code that produces a value, such as a + b. A statement performs an action, such as a declaration or a loop. Some languages make constructs like if an expression too.
**Usage:** "You can't put an if statement there, the template only accepts an expression."
**Related:** syntax, operator, ternary operator, return value
**Plain:** One kind of code gives back an answer. The other kind is a command to do something.
**Simple:** "Two plus three" is something with a value. "Close the door" is an instruction.

### operator
**Meaning:** A symbol or keyword that performs an operation on one or more values, such as +, ==, && or not. Some languages let you define what operators do for your own types.
**Usage:** "That's the wrong operator, you want && so both conditions must hold."
**Related:** operand, operator precedence, expression, operator overloading
**Plain:** A sign in code that does something with values, such as adding or comparing them.
**Simple:** In 4 + 2, the plus is the operator and the numbers are what it works on.

### operator precedence
**Meaning:** The rules for which operators are applied first when an expression has several, such as multiplication before addition. Parentheses override it and make the intent clear.
**Usage:** "Add parentheses, operator precedence makes that && bind tighter than the ||."
**Related:** operator, associativity, expression, parentheses
**Plain:** The order in which a computer works through a calculation.
**Simple:** 2 + 3 * 4 is 14, not 20, because the multiplication happens first.

### assignment vs comparison (= vs ==)
**Meaning:** In many languages = stores a value in a variable while == tests whether two values are equal. Writing = inside a condition can silently change data, so compilers or linters often warn about it.
**Usage:** "That if always runs because you wrote = instead of ==."
**Related:** operator, if statement, strict equality, linter
**Plain:** One sign says "make this equal to that", the doubled one asks "are these equal?".
**Simple:** "Set the thermostat to 20" changes something. "Is the thermostat at 20?" only checks.

### short-circuit evaluation
**Meaning:** With logical and or or, the right side is only evaluated if the left side doesn't already settle the result. It is often used to guard against null before accessing a value.
**Usage:** "Put the null check first, short-circuit evaluation stops before the crash."
**Related:** boolean, logical operator, null, guard clause
**Plain:** The computer stops checking conditions as soon as the answer is certain.
**Simple:** If you need a ticket and an ID, and you have no ticket, nobody bothers asking for the ID.

### ternary operator (conditional expression)
**Meaning:** A compact form of if and else that produces a value, written condition ? a : b in many languages. It reads well for simple choices but badly when nested.
**Usage:** "A ternary is fine for the label, but don't nest three of them."
**Related:** if statement, expression, operator, readability
**Plain:** A one-line way to pick one of two values depending on a yes or no question.
**Simple:** "Is it cold? Then coat, otherwise T-shirt" said in one short line.

### increment and decrement (++, --)
**Meaning:** Operators that add or subtract one from a variable. Placed before or after it, they differ in whether the expression yields the new or the old value, and some languages leave them out in favor of += 1.
**Usage:** "Increment the retry counter before you check the limit."
**Related:** operator, loop, assignment, off-by-one error
**Plain:** Counting up or down by one.
**Simple:** A hand clicker at a door that adds one for every person who walks in.

### type conversion (casting, coercion)
**Meaning:** Turning a value of one type into another, such as the text "42" into a number. Casting is written explicitly by the programmer, while coercion happens automatically and can surprise you or lose information.
**Usage:** "Convert the input to a number first, otherwise it glues the strings together."
**Related:** data type, type error, parsing, strong typing
**Plain:** Changing what kind of information something is, such as making a number out of written digits.
**Simple:** "5" plus "5" can give "55" as text. Turn both into numbers first and you get 10.

### static vs dynamic typing
**Meaning:** In static typing, types are checked before the program runs, which catches many mistakes early. In dynamic typing they are checked as the code executes, which is flexible but lets some errors appear only at run time.
**Usage:** "With static typing the editor would have caught that wrong argument."
**Related:** type error, type inference, compiler, strong vs weak typing
**Plain:** Some languages check what kind of data you use before starting, others only while running.
**Simple:** Checking everyone's tickets at the entrance versus checking each one when the person reaches a seat.

### strong vs weak typing
**Meaning:** A loose description of how readily a language converts between types on its own. Strongly typed languages refuse many mixed operations, while weakly typed ones guess a conversion, which can hide bugs. It is separate from static versus dynamic.
**Usage:** "Weak typing is why that comparison between a number and a string passed."
**Related:** static vs dynamic typing, type conversion, type error, data type
**Plain:** How strict a language is about mixing different kinds of data, such as text and numbers.
**Simple:** A strict cashier refuses a handwritten "ten". A lenient one guesses you meant ten dollars.

### type inference
**Meaning:** The compiler or type checker works out the types of variables and expressions from how they are used, so you don't have to write them all. The code stays statically typed.
**Usage:** "No need to annotate that, type inference already knows it's a list of users."
**Related:** static typing, compiler, type annotation, generics
**Plain:** The language figures out what kind of data something is without being told.
**Simple:** If you put milk in a jug, anyone can tell it's a milk jug without a label.

### type error
**Meaning:** An error from using a value in a way its type doesn't allow, such as calling something that isn't a function. Statically typed languages report many of these before the program runs, others only when the line executes.
**Usage:** "The type error says it can't read name of undefined, so the user object never got loaded."
**Related:** data type, static typing, null, type conversion
**Plain:** The program tried to do something with the wrong kind of information.
**Simple:** Trying to pour a chair into a glass: the action just doesn't fit that kind of thing.

### class
**Meaning:** A definition that describes what data its objects hold and what they can do. Code creates objects from it, each with its own data.
**Usage:** "Make a class for Invoice so the totals and the rules live together."
**Related:** object, constructor, method, inheritance
**Plain:** A blueprint for making similar things in a program.
**Simple:** A cookie cutter: one shape, many cookies, and each can be decorated differently.

### object (instance)
**Meaning:** A concrete value that bundles data and the operations on it, often created from a class, in which case it is called an instance. Two instances of one class hold their own data.
**Usage:** "Both variables point to the same object, so changing one changes the other."
**Related:** class, constructor, method, reference
**Plain:** One actual thing inside a program, with its own information.
**Simple:** "Dog" is the general idea. The particular dog on your sofa, with its own name and age, is an instance.

### object-oriented programming (OOP)
**Meaning:** A style that organizes a program as objects combining data and behavior, using ideas such as encapsulation, inheritance and polymorphism to manage complexity and change.
**Usage:** "You don't need deep OOP hierarchies for this, a few functions will do."
**Related:** class, encapsulation, inheritance, polymorphism
**Plain:** Building a program out of self-contained things that hold information and know what to do with it.
**Simple:** A toy town where each vehicle keeps its own fuel level and knows how to drive itself.

### constructor
**Meaning:** A special function that runs when an object is created and sets it up, typically storing the values passed in and making sure it starts in a valid state.
**Usage:** "Don't call the network from the constructor, it makes the class hard to test."
**Related:** class, object, factory function, dependency injection
**Plain:** The setup steps that run the moment a new thing is made in a program.
**Simple:** Setting up a new phone: before you can use it, it asks for your language and account.

### inheritance
**Meaning:** A class takes over the fields and methods of a parent class and can add or override some. Deep chains become hard to change, so many designs prefer composing objects from smaller parts.
**Usage:** "AdminUser gets login from User through inheritance."
**Related:** class, polymorphism, method overriding, composition over inheritance
**Plain:** One kind of thing gets the features of a more general kind and adds its own.
**Simple:** An electric bike has everything a bike has, plus a motor.

### polymorphism
**Meaning:** Different types answer the same call in their own way, so code can use them without checking which one it has. Interfaces and method overriding are common ways to get it.
**Usage:** "With polymorphism we just call render on every widget and drop the switch."
**Related:** interface, inheritance, method overriding, generics
**Plain:** One instruction works on different things, and each does it its own way.
**Simple:** Say "make a sound" to a dog and a cat. One barks, the other meows.

### encapsulation (information hiding)
**Meaning:** Keeping an object's or module's inner data and workings private and offering a small set of operations instead. The inside can then change without breaking the code that uses it, and rules can be enforced in one place.
**Usage:** "Don't change the balance directly, go through deposit so encapsulation does its job."
**Related:** public vs private, getter and setter, interface, abstraction
**Plain:** Hiding the inner workings and offering only safe buttons to press.
**Simple:** You use an ATM's keypad. You can't reach into the cash drawer yourself.

### public vs private (access modifier)
**Meaning:** Keywords or conventions that decide who may use a class member. Public members can be used by any code, private ones only inside the class, and many languages add levels in between such as protected.
**Usage:** "Make that helper private, nothing outside the class should depend on it."
**Related:** encapsulation, class, protected member, API
**Plain:** Marking which parts others may touch and which are for internal use only.
**Simple:** A shop's counter is open to customers, while the door marked "staff only" leads to the stockroom.

### getter and setter (accessor)
**Meaning:** Methods or properties that read or change a value held inside an object. A setter can check new values, and a getter can compute one on demand, without callers knowing how it is stored.
**Usage:** "Put the range check in the setter so nobody can set a negative age."
**Related:** encapsulation, property, private field, validation
**Plain:** Controlled ways to look at or change information inside a thing.
**Simple:** A bank teller tells you your balance and accepts deposits, but refuses an impossible request.

### static method (class method)
**Meaning:** A method that belongs to the class itself and is called without creating an object. Some languages distinguish it from a class method, which receives the class as its first argument.
**Usage:** "It doesn't use any instance data, so make it a static method."
**Related:** class, object, function, factory function
**Plain:** An action that belongs to the blueprint, not to any one thing made from it.
**Simple:** Asking a car maker how many models exist is a question for the company, not for your particular car.

### enum (enumeration)
**Meaning:** A type whose values come from a fixed set of named options, such as PENDING, PAID and CANCELLED. It prevents typos and invalid values and makes the choices visible in code.
**Usage:** "Use an enum for the status instead of comparing strings."
**Related:** switch statement, data type, constant, type safety
**Plain:** A short list of allowed choices with names.
**Simple:** A traffic light can only be red, yellow or green. Purple isn't on the list.

### struct (record)
**Meaning:** A type that groups several named fields into one value, such as a point with x and y. Details differ by language, including whether it is copied or shared when passed around.
**Usage:** "Return a struct with the total and the currency instead of two loose values."
**Related:** class, tuple, field, data type
**Plain:** A bundle of related pieces of information kept together under one name.
**Simple:** A contact card holding name, phone number and birthday in labeled fields.

### tuple
**Meaning:** A fixed-size, ordered group of values that may have different types, reached by position and often unpacked into separate variables. In many languages it can't be changed after creation.
**Usage:** "The function returns a tuple of status and message."
**Related:** list, struct, destructuring, immutability
**Plain:** A small set of values that belong together in a set order.
**Simple:** A map coordinate: first the north-south number, then the east-west one, always in that order.

### generics (type parameters)
**Meaning:** Writing functions or types with a placeholder for the type, such as a list of T, so one implementation works for many types while type checking still catches mistakes.
**Usage:** "Make the cache generic so it keeps the value's type instead of returning a plain object."
**Related:** type safety, static typing, type inference, polymorphism
**Plain:** Writing code once that works with many kinds of data, without losing track of which kind is used.
**Simple:** A box design that fits books or shoes, with a label saying which this one holds, so nobody mixes them.

### functional programming
**Meaning:** A style that builds programs by combining functions, favoring pure functions and values that don't change over shared mutable state. This makes code easier to test and to run in parallel.
**Usage:** "Keep it functional: return a new list instead of modifying the one passed in."
**Related:** pure function, immutability, higher-order function, side effect
**Plain:** Programming by chaining small steps that each turn input into output without changing things elsewhere.
**Simple:** An assembly line where each station passes on a new piece and never reaches back to alter an earlier one.

### pure function
**Meaning:** A function whose result depends only on its arguments and that changes nothing outside itself. The same input always gives the same output, so it is easy to test and safe to cache.
**Usage:** "Make the price calculation a pure function and test it without a database."
**Related:** side effect, functional programming, memoization, deterministic behavior
**Plain:** A piece of code that always gives the same answer for the same question and does nothing else.
**Simple:** A calculator: 3 times 4 is always 12, and working it out changes nothing in the room.

### side effect
**Meaning:** Anything a function does besides returning a value, such as writing to a file, changing a variable outside it or sending a request. Programs need side effects, but keeping them in few places makes code predictable.
**Usage:** "This getter has a side effect, it also marks the message as read."
**Related:** pure function, shared state, idempotency, functional programming
**Plain:** Something a piece of code changes in the world beyond just giving an answer.
**Simple:** Asking what time it is shouldn't rearrange the furniture.

### higher-order function (map, filter, reduce)
**Meaning:** A function that takes other functions as arguments or returns one. map transforms each item, filter keeps the matching ones and reduce combines all into a single result.
**Usage:** "Replace the loop with a filter and a map, it says what it does."
**Related:** lambda, closure, functional programming, iterator
**Plain:** A tool that you hand a small instruction, which it then applies to many items.
**Simple:** Tell a helper "peel each one", "keep only the ripe ones" or "add them all up" for a basket of fruit.

### lambda (anonymous function, arrow function)
**Meaning:** A function written inline without a name, often passed to another function. Arrow functions are JavaScript's short form, which also takes this from the surrounding code.
**Usage:** "Pass a lambda that sorts by date, it's only needed there."
**Related:** higher-order function, closure, callback, function
**Plain:** A tiny one-off piece of code written right where it's used.
**Simple:** A quick spoken instruction such as "sort these by height", not a procedure written into the office manual.

### closure
**Meaning:** A function together with the variables from the place where it was created, which it can still use after that outer code has finished. Callbacks and factory functions rely on this.
**Usage:** "The closure still holds the old value, that's why the button shows a stale count."
**Related:** scope, lambda, callback, higher-order function
**Plain:** A piece of code that remembers things from where it was made.
**Simple:** A worker sent to another office still carries the notebook from the old desk and can look things up in it.

### declarative vs imperative
**Meaning:** Declarative code states the result you want and leaves the steps to the system, as in SQL or HTML. Imperative code spells out the steps in order, such as loops that change variables.
**Usage:** "The declarative config says we want three replicas, not how to start them."
**Related:** SQL, functional programming, infrastructure as code, abstraction
**Plain:** One style says what you want. The other says exactly how to get it.
**Simple:** "Take me to the station" versus "turn left, drive 200 meters, then turn right".

### event-driven programming
**Meaning:** A style where code waits for events, such as clicks, messages or timers, and runs the handlers registered for them, usually dispatched by a loop.
**Usage:** "It's event-driven, so nothing happens until the click handler is attached."
**Related:** event loop, event handler, callback, asynchronous programming
**Plain:** The program waits for something to happen and then reacts.
**Simple:** A doorbell: nobody keeps opening the door to check, you go when it rings.

### exception (throw)
**Meaning:** An object that signals a failure and interrupts the normal flow, passing up through the callers until some code catches it. If nothing does, the program or current task usually stops with a stack trace.
**Usage:** "Throw an exception if the file is corrupt instead of returning an empty result."
**Related:** error handling, stack trace, try/catch, fail fast
**Plain:** A program's way of raising an alarm when something goes wrong in the middle of its work.
**Simple:** A worker who can't finish a task hands the problem to their boss, who passes it up until someone can deal with it.

### error handling (try/catch)
**Meaning:** Deciding what a program does when something fails: retry, use a fallback, tell the user or stop. try/catch is a common syntax for it, and catching errors without acting on them hides problems.
**Usage:** "The happy path works, but there's no error handling for a timeout."
**Related:** exception, retry, logging, silent failure
**Plain:** Planning for things going wrong, so the program responds sensibly instead of just crashing.
**Simple:** If the card payment fails, the shop asks for another card rather than closing the store.

### syntax error
**Meaning:** Code that breaks the language's writing rules, such as a missing bracket, so it can't be parsed and won't run. The reported line is sometimes just after the real mistake.
**Usage:** "Syntax error on line 40, but the missing quote is on line 39."
**Related:** syntax, parser, linter, compilation error
**Plain:** A grammar or typing mistake in the code that stops the computer from understanding it.
**Simple:** A recipe that ends mid-sentence: the cook can't even start because the instructions can't be read properly.

### runtime error
**Meaning:** A failure that happens while a program is running, such as dividing by zero or opening a missing file, even though the code was written validly and started fine.
**Usage:** "It compiles, then throws a runtime error as soon as the list is empty."
**Related:** exception, crash, stack trace, syntax error
**Plain:** The program starts properly but runs into trouble partway through.
**Simple:** The directions are clear, but halfway there you find the bridge is closed.

### logic error
**Meaning:** A bug where the program runs without complaint but gives a wrong result because the instructions don't express what was intended, such as using > where >= was needed. Tests with known answers help find it.
**Usage:** "No crash, but the discount is applied twice, so it's a logic error."
**Related:** unit test, debugging, off-by-one error, runtime error
**Plain:** The program does exactly what was written, but what was written is wrong.
**Simple:** Following a recipe perfectly that says salt where it should say sugar.

### compile-time vs runtime
**Meaning:** Compile time is when source code is being translated and checked, before the program runs. Runtime is while the program is actually executing with real input. Errors caught at compile time never reach users, while runtime errors appear only when that code runs.
**Usage:** "A wrong type fails at compile time, but a missing config file only blows up at runtime."
**Related:** compiler, type checking, build, runtime error
**Plain:** Some mistakes are found while the program is still being built. Others only show up when someone is using it.
**Simple:** A spelling check catches a typo in a recipe before printing. You only notice the missing salt once you're actually cooking.

### compiler
**Meaning:** A program that translates source code into another form, usually machine code or bytecode, before it runs. Along the way it checks for errors such as syntax or type mistakes and often optimizes the result.
**Usage:** "Read the first compiler error, the other twenty are probably caused by it."
**Related:** interpreter, linker, machine code, build
**Plain:** A compiler turns the code a person writes into instructions a computer can run, and points out many mistakes before anything starts.
**Simple:** A translator turns a whole book into another language before it's sold, and flags sentences that make no sense.

### interpreter
**Meaning:** A program that reads code and executes it directly, without first producing a separate executable file. Many interpreters turn the code into bytecode internally and then run that step by step.
**Usage:** "Check which Python interpreter your editor uses, it isn't the one with the packages installed."
**Related:** compiler, bytecode, REPL, script
**Plain:** An interpreter is a program that runs your code for you as it reads it. You don't have to build a finished app first.
**Simple:** A live interpreter at a meeting translates each sentence as it's spoken, instead of handing out a translated document later.

### compiled vs interpreted language
**Meaning:** A compiled language is normally translated into machine code or bytecode before running, while an interpreted one is executed by another program at run time. This describes the usual tooling, and many languages mix both.
**Usage:** "We prototype in an interpreted language and rewrite the slow part in a compiled one."
**Related:** compiler, interpreter, just-in-time compilation (JIT), bytecode
**Plain:** Some code is translated completely before it runs. Other code is read and carried out on the spot by a helper program.
**Simple:** You can get a ready-built cupboard, or have someone read you the instructions step by step while you assemble it.

### machine code (native code)
**Meaning:** The binary instructions that a processor executes directly. It is specific to a processor architecture, so code built for x86 doesn't run on ARM without being rebuilt or emulated.
**Usage:** "That download is native code for Intel chips, we need a separate build for ARM."
**Related:** assembly language, compiler, processor architecture, bytecode
**Plain:** Machine code is the only language a computer's chip truly understands. It's made of numbers, and different kinds of chips speak different versions.
**Simple:** A music box plays only the pins on its own cylinder. A cylinder made for another model doesn't fit.

### assembly language
**Meaning:** A low-level language where each line mostly stands for one processor instruction, written with short names such as mov or add. An assembler turns it into machine code, and each architecture has its own version.
**Usage:** "Step into the assembly in the debugger to see what the compiler really did with that loop."
**Related:** machine code, assembler, register, compiler
**Plain:** Assembly language is a readable way of writing the tiny steps a chip performs. People rarely write it by hand today.
**Simple:** Instead of "make tea", you write "lift kettle, open tap, fill, close tap" and every other tiny movement.

### bytecode
**Meaning:** A compact set of instructions for a virtual machine instead of a real processor. Source code is compiled into it, and any system with that virtual machine can run it. Java and Python both use it.
**Usage:** "The JVM doesn't read your Java source, it runs the bytecode in the class files."
**Related:** virtual machine, just-in-time compilation (JIT), interpreter, compiler
**Plain:** Bytecode is a halfway form between human code and chip instructions. A special program on each computer runs it.
**Simple:** Sheet music is not sound yet, but any trained pianist anywhere can play it on their own piano.

### just-in-time compilation (JIT)
**Meaning:** Translating code into machine code while the program is running, often only for the parts that run frequently. It can use what actually happens at run time to optimize, at the cost of some warm-up time.
**Usage:** "The first requests are slow because the JIT hasn't warmed up yet."
**Related:** bytecode, interpreter, ahead-of-time compilation, virtual machine
**Plain:** The computer translates parts of the program into its own fast language while it's running, especially the parts used again and again.
**Simple:** You look up a foreign phrase each time at first. After the tenth time you know it by heart.

### transpiler (source-to-source compiler)
**Meaning:** A compiler that turns source code in one language into source code in another at a similar level, such as TypeScript into JavaScript, or new JavaScript syntax into older syntax.
**Usage:** "The transpiler rewrites optional chaining so that old browsers can run it."
**Related:** compiler, source map, TypeScript, polyfill
**Plain:** A transpiler rewrites code from one programming language into another that people can still read, often so it runs in more places.
**Simple:** A British cookbook gets an American edition: still English, still readable, but with cups instead of grams.

### linker
**Meaning:** A tool that combines compiled object files and libraries into one executable or library. It connects each reference to a function or variable with its definition and fails if one is missing or defined twice.
**Usage:** "Undefined reference means the linker can't find that function, check that the library is listed."
**Related:** compiler, object file, static library, dynamic library
**Plain:** A linker glues the separately translated pieces of a program together and makes sure every piece that is asked for exists.
**Simple:** Assembling a report from chapters by different authors and filling in every "see page ..." with a real page number.

### runtime environment (runtime)
**Meaning:** The software a program needs while it runs, such as a virtual machine or interpreter, core libraries and memory management. Node.js and the Java Runtime Environment are examples.
**Usage:** "It works on my laptop, but the server has an older runtime."
**Related:** virtual machine, standard library, interpreter, container
**Plain:** A runtime is the supporting software that must be installed for a program to work. Without it, the program can't start.
**Simple:** A game disc is useless without a console. The console provides everything the game relies on while you play.

### executable (binary, .exe)
**Meaning:** A file the operating system can load and run as a program, usually holding machine code plus information needed to start it. On Windows it typically ends in .exe, while Linux and macOS rely on permissions and contents.
**Usage:** "Ship a single executable so people don't have to install anything else."
**Related:** machine code, linker, build, installer
**Plain:** An executable is a file that is a program: open it and it runs. Documents and pictures need a program to open them.
**Simple:** A wind-up toy moves by itself when you turn the key. A record stays silent until you put it on a player.

### entry point (main function)
**Meaning:** The place where execution of a program begins, such as the main function in C, Java or Rust. In scripting languages it is usually the top of the file you run.
**Usage:** "Start reading at the entry point and follow the calls from there."
**Related:** executable, command-line arguments, call stack, bootstrap
**Plain:** The entry point is the first line of work a program does when it starts. Everything else is reached from there.
**Simple:** A building may have hundreds of rooms, but visitors come in through the front door and go on from there.

### script (scripting)
**Meaning:** A small program that is usually run directly from its source file, often to automate a task such as renaming files, importing data or deploying an app.
**Usage:** "I wrote a quick script so nobody has to copy those files by hand again."
**Related:** automation, interpreter, Bash script, one-liner
**Plain:** A script is a short list of instructions for the computer that saves you from doing the same steps by hand.
**Simple:** A coffee machine's "morning" button grinds, brews and adds milk in order, so you press once instead of three times.

### pseudocode
**Meaning:** An informal description of an algorithm that mixes plain language with code-like structure such as loops and conditions. No computer runs it, and it ignores the exact rules of any language.
**Usage:** "Sketch it in pseudocode on the whiteboard before we argue about the syntax."
**Related:** algorithm, flowchart, design, implementation
**Plain:** Pseudocode is a plan for a program written half in everyday words. It shows the steps without strict spelling rules.
**Simple:** "For each guest: if they have a ticket, let them in, otherwise send them to the desk."

### module (import, export)
**Meaning:** A unit of code, often one file, with its own names. It exports what others may use, and other code imports it. The rest stays private, which keeps large programs organized.
**Usage:** "Move the date helpers into their own module and import them where you need them."
**Related:** software package, namespace, encapsulation, library
**Plain:** A module is one separate part of a program. It offers some things to other parts and keeps its inner details to itself.
**Simple:** A toolbox lends you the hammer and saw it offers, while the spare screws in the bottom drawer stay its own business.

### library
**Meaning:** A collection of reusable code that your program calls to do a particular job, such as handling dates or drawing charts. Your code stays in control and calls it when needed.
**Usage:** "Don't write your own date math, use a well-tested library."
**Related:** software framework, software package, dependency, API
**Plain:** A library is ready-made code other people wrote that you can use in your program, so you don't build everything yourself.
**Simple:** A box of cake mix does the fiddly measuring for you. You still decide when to bake and what goes on top.

### software framework
**Meaning:** A reusable base that provides the overall structure of an application. You fill in your own parts, and the framework decides when to call them and which conventions to follow.
**Usage:** "The framework already handles routing, you only write what happens for each page."
**Related:** library, inversion of control, convention over configuration, boilerplate
**Plain:** A framework is a half-built program with rules. You add your own pieces in the places it provides.
**Simple:** A coloring book gives you the outlines and page order. You choose the colors but stay within its drawings.

### library vs framework
**Meaning:** With a library, your code is in charge and calls the library when needed. With a framework, the framework is in charge and calls your code. This reversal is known as inversion of control.
**Usage:** "Swapping a library is a day's work, swapping the framework means rewriting the app."
**Related:** inversion of control, software framework, library, dependency
**Plain:** You use a library like a tool. A framework instead sets the plan and asks you to fill in certain steps.
**Simple:** Hiring a drill is using a library. Joining a franchise with a fixed shop layout and daily routine is using a framework.

### software package (code package)
**Meaning:** A bundle of code with a name, a version and a description of what it needs, published so others can install it. Registries such as npm or PyPI host packages.
**Usage:** "Check when that package was last updated before we add it."
**Related:** package manager, dependency, package registry, semantic versioning
**Plain:** A package is code wrapped up for sharing, with a label saying its name, its version and what else it needs.
**Simple:** A flat-pack box has the parts, a model number and a list of tools required. Anyone can order the same one.

### dependency (third-party dependency)
**Meaning:** Code or a service your project needs in order to build or run, most often a package written by someone else. Each one saves work but must be kept updated and trusted.
**Usage:** "Do we really need a whole dependency just to pad a string?"
**Related:** software package, package manager, transitive dependency, lock file
**Plain:** A dependency is something made by others that your program can't do without. If it breaks or changes, you may be affected.
**Simple:** A bakery depends on its flour supplier. If the flour changes or stops arriving, the bread does too.

### transitive dependency (indirect dependency)
**Meaning:** A package your project doesn't list itself but gets because one of your dependencies needs it. Much of an installed dependency tree is often made of these, including their bugs and vulnerabilities.
**Usage:** "We don't import that library, it's a transitive dependency of the test tool."
**Related:** dependency, dependency tree, lock file, supply chain attack
**Plain:** These are the things your building blocks need themselves. You get them automatically, often without noticing.
**Simple:** You buy a toy that needs a remote, and the remote needs batteries. You never asked for batteries, but you need them.

### package manager (npm, pip, Cargo)
**Meaning:** A tool that installs, updates and removes packages and resolves which versions fit together. npm is used for JavaScript, pip for Python and Cargo for Rust.
**Usage:** "Add it through the package manager instead of copying the files into the repo."
**Related:** software package, package registry, lock file, dependency
**Plain:** A package manager is a helper that fetches the ready-made code your project needs and keeps track of which versions you have.
**Simple:** An app store on the command line: ask for something by name and it brings everything that goes with it.

### lock file (lockfile)
**Meaning:** A file generated by the package manager that records the exact version of every installed package, including indirect ones, usually with checksums. Committing it lets other machines and build servers install the same set.
**Usage:** "Commit the lock file, otherwise CI may pull a newer version than yours."
**Related:** package manager, dependency, reproducible build, checksum
**Plain:** A lock file is an exact receipt of all the building blocks used. With it, everyone gets the identical set.
**Simple:** Not just "buy cereal" but the exact brand, size and recipe number, so every household ends up with the same box.

### standard library (stdlib)
**Meaning:** The set of modules that ships with a programming language, covering common needs such as text, files, collections and math. It is available without installing anything extra.
**Usage:** "The standard library can already parse that format, drop the extra package."
**Related:** library, dependency, runtime environment, API
**Plain:** The standard library is the starter toolkit that comes with a programming language. Common jobs are already solved there.
**Simple:** A new kitchen that comes with an oven and a sink already fitted. You only buy what's special.

### SDK (software development kit)
**Meaning:** A bundle of libraries, tools, documentation and examples for building software for a particular platform or service.
**Usage:** "Use their SDK, it handles the login and retries for you."
**Related:** API, library, emulator, documentation
**Plain:** An SDK, short for software development kit, is a set of everything needed to build apps for a certain device or service.
**Simple:** A model railway starter set: matching tracks, a controller and a booklet, all made to work with that system.

### REPL (interactive console)
**Meaning:** An interactive prompt that reads what you type, evaluates it, prints the result and waits for more. REPL stands for read-eval-print loop and is handy for trying out code.
**Usage:** "Try the regex in the REPL first, then paste it into the code."
**Related:** interpreter, terminal, debugger, notebook
**Plain:** A REPL is a window where you type one line of code and immediately see what it does.
**Simple:** A pocket calculator answers each sum as you enter it, and you can keep going with the last result.

### pointer
**Meaning:** A variable that holds the memory address of another value instead of the value itself. It allows sharing and changing data without copying it, but a wrong or outdated address causes crashes or security bugs.
**Usage:** "The pointer is still used after the object was freed, that's why it crashes."
**Related:** memory management, null pointer, reference, memory safety
**Plain:** A pointer is a note saying where something is stored in memory, not the thing itself.
**Simple:** A slip with a locker number. Follow it to the locker, but if someone else has taken over that locker, you get their stuff.

### pass by reference vs pass by value
**Meaning:** Passing by value gives a function its own copy, so changes don't affect the caller. Passing by reference gives it the caller's original. Many languages pass a copy of a reference to an object, so mutating the object is still visible outside.
**Usage:** "The list changed outside the function because you only got a copy of the reference."
**Related:** reference, pointer, mutability, shallow copy
**Plain:** A function can work on a copy of your data or on the original. Only with the original do all its changes stick.
**Simple:** Emailing someone a photocopy of a form versus sharing the online document: scribbles on the copy never reach yours.

### shallow copy vs deep copy
**Meaning:** A shallow copy creates a new outer object that still points to the same inner objects. A deep copy also duplicates everything inside, so changes to nested data don't affect the original.
**Usage:** "Spread only makes a shallow copy, the nested settings are still shared."
**Related:** pass by reference vs pass by value, mutability, reference, cloning
**Plain:** One kind of copy duplicates only the outer wrapper and shares the contents. The other duplicates everything.
**Simple:** Copying a folder of shortcuts leaves you pointing at the same files. Copying the files too gives you your own.

### stack vs heap
**Meaning:** Two areas of program memory. The stack holds data for active function calls and is freed automatically when they return. The heap holds data that can live longer and vary in size, freed by the program or a garbage collector.
**Usage:** "That array is too big for the stack, allocate it on the heap."
**Related:** call stack, memory management, garbage collection, stack overflow
**Plain:** One part of memory is for short-lived notes that clean themselves up. The other is a larger space for things that stay longer.
**Simple:** Sticky notes piled on your desk, removed from the top when a task ends, versus a storage room you must clear out yourself.

### call stack
**Meaning:** The record of which functions are currently running and where each should continue afterwards. Each call adds a frame on top and each return removes it. A stack trace shows this list when an error happens.
**Usage:** "Look further down the call stack to see who passed in the empty value."
**Related:** stack trace, stack frame, recursion, stack overflow
**Plain:** The computer keeps a pile of reminders about which tasks are paused while a smaller one gets done.
**Simple:** You're cooking, the phone rings, then the doorbell. You finish at the door, then the call, then go back to cooking.

### stack overflow
**Meaning:** An error that happens when the call stack runs out of space, usually because a function keeps calling itself without reaching a stopping condition.
**Usage:** "The recursion is missing its base case, so we get a stack overflow."
**Related:** call stack, recursion, base case, stack vs heap
**Plain:** The program keeps starting new tasks before finishing old ones until it runs out of room to remember them, and crashes.
**Simple:** Stacking plates higher and higher without ever washing one. Eventually the pile hits the ceiling and falls.

### memory management
**Meaning:** How a program gets memory, uses it and gives it back. It can be done by hand, by ownership rules checked by the compiler, or automatically by garbage collection or reference counting. Mistakes lead to leaks or crashes.
**Usage:** "The service keeps growing all night, something is wrong with our memory management."
**Related:** garbage collection, memory leak, stack vs heap, pointer
**Plain:** Programs borrow space in the computer's memory and have to return it when done. Otherwise it fills up.
**Simple:** A shared office with few desks: if people leave their stuff behind when they go, newcomers have nowhere to sit.

### memory safety
**Meaning:** The property that a program cannot read or write memory it shouldn't, such as past the end of an array or after it was freed. Languages like Rust, Java and Python enforce most of this, while C and C++ leave it to the programmer.
**Usage:** "Writing the new parser in a memory-safe language removes a whole class of bugs."
**Related:** buffer overflow, use-after-free, garbage collection, undefined behavior
**Plain:** Memory safety means a program can't accidentally poke into parts of memory that aren't its business. That prevents many crashes and security holes.
**Simple:** A parking garage with barriers around every space, so a car can't roll into the neighbor's spot.

### undefined behavior (UB)
**Meaning:** Code for which a language standard, for example C or C++, defines no outcome, such as reading past an array. It may crash, give wrong results or seem to work, and the compiler may optimize assuming it never happens.
**Usage:** "It only breaks in release builds, which smells like undefined behavior."
**Related:** memory safety, compiler optimization, buffer overflow, sanitizer
**Plain:** Some mistakes in code have no guaranteed result at all. The program might seem fine today and fail tomorrow.
**Simple:** A board game rulebook says nothing about a move, so anything can happen, and a different table may decide differently.

### magic number
**Meaning:** A literal number written directly in code without explaining what it stands for, such as 86400 in a calculation. Giving it a named constant makes the intent clear and the value easy to change.
**Usage:** "What is 37 here? Give that magic number a name."
**Related:** constant, readability, hardcoding, code smell
**Plain:** A mysterious number in a program that only its author understands. Giving it a name tells everyone what it means.
**Simple:** A note saying "remember 14" helps nobody. "Rent is due on day 14" does.

### code block (indentation, braces)
**Meaning:** A group of statements treated as one unit, for example the body of a function, loop or condition. Many languages mark it with braces, while Python uses indentation.
**Usage:** "That line is outside the code block, so it runs even when the condition is false."
**Related:** syntax, scope, indentation, function
**Plain:** A set of code lines that belong together, marked with curly brackets or by shifting them to the right.
**Simple:** In a recipe, the indented steps under "if using frozen fruit" all apply only to that case.

### nesting (nested code)
**Meaning:** Placing structures inside other structures, such as a condition inside a loop inside another condition. A few levels are normal, but deep nesting makes code hard to follow.
**Usage:** "Five levels of nesting, let's pull the inner part into its own function."
**Related:** code block, guard clause, refactoring, cyclomatic complexity
**Plain:** Nesting means instructions tucked inside other instructions. The more layers there are, the harder it is to keep track.
**Simple:** A box inside a box inside a box: to close everything again, you must remember every lid you opened.

### guard clause (early return)
**Meaning:** A check at the start of a function that exits right away when the input is invalid or a special case applies. The main logic then stays unindented and easier to read.
**Usage:** "Add a guard clause for the empty list and the nested if goes away."
**Related:** nesting, input validation, return statement, refactoring
**Plain:** The code first deals with the cases where it shouldn't continue, and leaves. What follows is the normal path.
**Simple:** A doorman turns away people without tickets at the entrance, so the ushers inside don't have to check again.

### domain-specific language (DSL)
**Meaning:** A language designed for one kind of problem rather than general programming, such as SQL for querying data or CSS for styling. It is more limited but expresses its topic concisely.
**Usage:** "We wrote a tiny DSL so the rules can be edited without touching the app code."
**Related:** SQL, configuration, parser, general-purpose language
**Plain:** A mini language built for just one job. It can't do everything, but it does that one job neatly.
**Simple:** Knitting patterns have their own shorthand. Great for describing a scarf, useless for writing a shopping list.

### metaprogramming
**Meaning:** Writing code that treats other code as data: it inspects, generates or modifies it, at compile time or while running. Examples include macros, reflection and decorators.
**Usage:** "The metaprogramming saves typing, but nobody can find where that method comes from."
**Related:** macro, reflection, decorator, code generation
**Plain:** Programming that works on programs. The code writes or adjusts other code for you.
**Simple:** Instead of writing fifty similar invitations, you build a template that writes them from a guest list.

### code generation (codegen)
**Meaning:** Having a tool produce source code from a more compact description, such as client code from an API schema. The description is the source of truth, so generated files are normally not edited by hand.
**Usage:** "Don't fix that file, change the schema and run codegen again."
**Related:** schema, boilerplate, OpenAPI, metaprogramming
**Plain:** A tool writes the repetitive parts of the code automatically from a short description.
**Simple:** A mail merge turns one list of names into a hundred ready letters. To fix a name, you fix the list.

### decorator (annotation)
**Meaning:** A marker written above a function, class or field. In Python, a decorator wraps or replaces the function it marks. Annotations in languages like Java attach information that tools or frameworks read.
**Usage:** "Put the retry decorator on that function instead of writing the loop again."
**Related:** metaprogramming, higher-order function, framework, reflection
**Plain:** A small label on a piece of code that adds extra behavior or information without changing the code itself.
**Simple:** A "fragile" sticker on a parcel changes how it's handled, while the contents stay the same.

### serialization (deserialization)
**Meaning:** Turning data in memory into text or bytes, such as JSON, so it can be saved or sent. Deserialization rebuilds the data from that form. Deserializing untrusted input with unsafe formats is a security risk.
**Usage:** "The dates come back as strings after deserialization, we need to convert them."
**Related:** JSON, parsing, data format, schema
**Plain:** Information inside a program gets written out in a form that can be stored or sent, and later turned back.
**Simple:** You take apart a wardrobe and pack the parts with a list, then rebuild it in the new flat.

### parsing (parser)
**Meaning:** Reading raw text or bytes according to rules and turning them into a structure a program can work with. A parser rejects input that doesn't follow the format.
**Usage:** "The parser chokes on the trailing comma in that JSON file."
**Related:** token, abstract syntax tree (AST), grammar, serialization
**Plain:** Making sense of written input by splitting it into its parts and understanding how they fit together.
**Simple:** Reading an envelope, you pick out the name, street, number and city instead of seeing one long line.

### token (lexical token)
**Meaning:** The smallest unit a lexer splits source code into, such as a keyword, name, number or operator. The parser then works on this stream of tokens instead of single characters.
**Usage:** "The error says unexpected token, so look for a missing bracket just before it."
**Related:** lexer, parser, syntax error, abstract syntax tree (AST)
**Plain:** A token is one meaningful chunk of code, like a single word or punctuation mark in a sentence.
**Simple:** "Cats sleep!" breaks into "Cats", "sleep" and "!". Code is chopped up the same way before it's understood.

### abstract syntax tree (AST)
**Meaning:** A tree that represents the structure of parsed code, with nodes for things like functions, conditions and operators, and without details such as extra spaces. Compilers, linters and formatters work on it.
**Usage:** "The lint rule walks the AST and flags every call to that old function."
**Related:** parser, token, compiler, linter
**Plain:** A tree-shaped map of code that shows what belongs inside what. Tools use it to understand and change code.
**Simple:** For the sum 2 + 3 × 4, the plus sits on top and the multiplication hangs below it, like a family tree.

### state (application state)
**Meaning:** All the data a program holds at a given moment that affects what it does next, such as who is logged in, what's in the cart or which tab is open. Keeping it consistent is a common source of bugs.
**Usage:** "The page shows old data because the state wasn't updated after saving."
**Related:** variable, state management, stateless, persistence
**Plain:** State is what a program currently remembers. It changes as you use the app and decides what you see.
**Simple:** A paused board game: where every piece stands and whose turn it is decide the next move.

### session
**Meaning:** A stretch of interaction during which a system remembers a particular user or connection. On the web, the server often keeps session data and the browser sends an ID in a cookie with each request.
**Usage:** "Users get logged out after an hour because the session expires."
**Related:** cookie, login, access token, timeout
**Plain:** The time during which an app remembers you, so you don't have to sign in on every click.
**Simple:** A wristband at a swimming pool: staff recognize you all day, and tomorrow you need a new one.

### context
**Meaning:** The surrounding information a piece of code needs, such as the current user, request or settings, often passed along as an object. The word also means the background a person needs to understand a change.
**Usage:** "Pass the request context down so the logs include the request ID."
**Related:** scope, state, dependency injection, environment
**Plain:** The background information that tells a piece of code where it is and for whom it's working.
**Simple:** "Put it over there" only makes sense if you can see the room and know what "it" is.

### configuration
**Meaning:** Settings that control how a program behaves, kept outside the code in files, environment variables or a settings service. The same build can then run differently in development and production.
**Usage:** "The database address belongs in the configuration, not in the code."
**Related:** environment variable, default value, feature flag, deployment
**Plain:** The adjustable settings of a program. You can change them without rewriting it.
**Simple:** The same washing machine washes wool or jeans depending on the dial. Nobody rebuilds the machine.

### default value (fallback value)
**Meaning:** The value used when none is provided, for a parameter, setting or field. A sensible default makes the common case easy and should be safe if nobody changes it.
**Usage:** "If the timeout isn't set, we fall back to thirty seconds."
**Related:** configuration, parameter, null, optional
**Plain:** What a program assumes when you don't choose anything yourself.
**Simple:** Order "a coffee" without details and you get the regular size with no extras.

### placeholder (foo, bar, baz)
**Meaning:** A stand-in name or value used in examples and drafts where the real one doesn't matter or isn't known yet. foo, bar and baz are traditional throwaway names in code examples.
**Usage:** "Replace the placeholder with your own key, foo won't get you far."
**Related:** sample data, variable, template, lorem ipsum
**Plain:** A fill-in name that holds the spot until the real thing goes there.
**Simple:** "John Doe" on a sample form, or a blank line saying "your name" on a certificate template.
