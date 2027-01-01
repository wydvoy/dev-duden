# Paradigms

Terms for programming paradigms and styles.

### declarative programming
**Meaning:** A paradigm where code describes the desired result or relationships rather than the step-by-step procedure, leaving execution to an engine. SQL, HTML, CSS, configuration languages and infrastructure-as-code tools are typical examples.
**Usage:** "The infra is declarative: we describe the target state and the tool figures out the changes."
**Related:** imperative programming, functional programming, SQL, infrastructure as code
**Plain:** Writing down what you want as the end result, and letting the computer work out how to get there.
**Simple:** Ordering "a large latte" instead of telling the barista each step to make it.

### functional programming (FP)
**Meaning:** A paradigm that builds programs from pure functions, immutable data and function composition, avoiding shared mutable state and side effects. Higher-order functions, map/filter/reduce and closures are core tools.
**Usage:** "Use a functional style here: map over the list instead of mutating it in a loop."
**Related:** pure function, immutability, higher-order function, side effect
**Plain:** A style of programming built from small functions that always give the same answer for the same input and don't change anything else.
**Simple:** A calculator button: put in 2 and 3, press add, always get 5, and nothing else in the room changes.

### imperative programming
**Meaning:** A paradigm where the program is a sequence of statements that change state step by step, using variables, assignments and loops. Most mainstream code is imperative; procedural and object-oriented styles are forms of it.
**Usage:** "The loop is very imperative; a filter and a sum would say the same thing in two lines."
**Related:** declarative programming, procedural programming, state, functional programming
**Plain:** Writing a program as an ordered list of commands telling the computer exactly what to do, step by step.
**Simple:** A recipe that says: boil water, add pasta, wait ten minutes, drain.

### programming paradigm
**Meaning:** A fundamental style of structuring programs and reasoning about computation, such as imperative, object-oriented, functional, declarative or logic programming. Most modern languages are multi-paradigm.
**Usage:** "The language is multi-paradigm, so the team needs to agree on how functional we want to be."
**Related:** object-oriented programming, functional programming, declarative programming, imperative programming
**Plain:** A general approach or way of thinking about how to write programs. Different approaches suit different problems.
**Simple:** Like cooking styles: following a recipe step by step versus describing the dish and letting the chef decide.

### generic programming
**Meaning:** A style of writing algorithms and data structures in terms of types to be specified later, so one implementation works for many types without losing type safety or speed. C++'s STL is the classic example; generics and templates are the language tools.
**Usage:** "Write the sort with generic programming so it works for any comparable element."
**Related:** generics (generics / parametric polymorphism), C++ concepts, type parameter (type variable, generic parameter)
**Plain:** Writing a piece of code once so it can work with many different kinds of data, while still checking each use is valid.
**Simple:** One cookie cutter that shapes any dough you put under it: sugar, chocolate or gingerbread.

### procedural programming
**Meaning:** An imperative style that organizes a program into procedures (functions) which run statements in sequence and change shared or passed-in state. C, Pascal and shell scripts are typical; it contrasts with object-oriented and functional styles.
**Usage:** "It's plain procedural code: read the file, transform each line, write the output."
**Related:** imperative programming, structured programming, object-oriented programming, functional programming (FP)
**Plain:** Writing a program as a list of step-by-step instructions grouped into named routines that run in order.
**Simple:** A recipe broken into sections like 'make the sauce' and 'boil the pasta', each a list of steps.

### homoiconicity (code as data)
**Meaning:** A language property where program code is represented using the language's own basic data structures, so programs can read, build and transform code as ordinary data. Lisp, with code written as lists, is the classic example and enables powerful macros.
**Usage:** "Because Clojure is homoiconic, the macro just rearranges the list that is the code."
**Related:** Lisp (Lisp family, Scheme, Clojure), metaprogramming, abstract syntax tree (AST)
**Plain:** A language where the program itself is written in the same form as the data it handles, so programs can easily rewrite programs.
**Simple:** A recipe written as a shopping list, so you can edit the steps with the same pen and tricks you use for groceries.

### lambda calculus
**Meaning:** A minimal formal system, introduced by Alonzo Church in the 1930s, that expresses all computation using only function definition, variables and function application. It underpins functional languages, type theory and the term lambda for anonymous functions.
**Usage:** "In lambda calculus even numbers and booleans are just functions."
**Related:** functional programming (FP), lambda (anonymous function, arrow function), currying, Turing completeness
**Plain:** A tiny mathematical model showing that any calculation can be built from nothing but functions that take inputs and return outputs.
**Simple:** Like proving you can build any Lego model using only one shape of brick.

### logic programming (Prolog)
**Meaning:** A declarative paradigm where programs consist of facts and rules in formal logic, and the runtime answers queries by searching for values that satisfy them, using unification and backtracking. Prolog and Datalog are the best-known languages.
**Usage:** "The policy engine is basically logic programming: declare the rules and ask whether access is allowed."
**Related:** declarative programming, unification, backtracking, Datalog
**Plain:** Instead of giving step-by-step instructions, you state facts and rules, then ask a question and the computer works out the answer.
**Simple:** Telling a detective the clues and rules, then asking 'who did it?' and letting them reason it out.

### structured programming
**Meaning:** A style that builds programs from sequences, branches, loops and subroutines with clear entry and exit, instead of arbitrary jumps. It is the base that nearly all mainstream languages now build on.
**Usage:** "Replace those jumps with a loop and an early return, so the flow reads from top to bottom."
**Related:** goto, control flow, procedural programming, subroutine
**Plain:** Code is organized into neat blocks that run in a predictable order. You can follow it without hopping randomly around the file.
**Simple:** A recipe with numbered steps and "stir until thick" is easy to follow. One that keeps saying "now jump to page 12" is not.

### array programming (vectorized code)
**Meaning:** A style where operations apply to whole arrays at once, such as adding two columns of numbers in one expression, without writing the loop yourself. APL, MATLAB and NumPy work this way, and the loop usually runs in fast compiled code.
**Usage:** "Replace the Python loop over a million rows with one vectorized expression."
**Related:** NumPy, broadcasting, SIMD, declarative programming
**Plain:** Instead of handling numbers one by one, you tell the computer to do something to the whole list in one go. The code is shorter and often much faster.
**Simple:** Raising every price in a spreadsheet column by applying one formula to the column, instead of retyping each cell.

### data-oriented design
**Meaning:** A way of structuring programs around how data is laid out and processed, not around objects that model real things. Data used together is stored together, often as plain arrays, so the processor's cache is used well.
**Usage:** "Keep all positions in one array instead of one object per particle, that's the data-oriented design fix."
**Related:** cache locality, struct of arrays, entity component system (ECS), object-oriented programming
**Plain:** You first ask what information the program works through and arrange it so the computer can read it quickly. The code is then written to fit that layout.
**Simple:** A baker weighing flour for fifty loaves keeps the flour sacks at the bench, instead of fetching one ingredient per loaf from different rooms.

### persistent data structure
**Meaning:** A data structure where an update returns a new version and leaves the old one intact. The two versions share the unchanged parts, so no full copy is needed. Common in functional languages such as Clojure and Haskell.
**Usage:** "With a persistent map, undo is trivial: keep a reference to the previous version."
**Related:** immutability, structural sharing, functional programming, copy-on-write
**Plain:** Changing it gives you a new version while the old one stays as it was. The new one reuses most of the old one, so this is cheap.
**Simple:** Adding a transparent sheet with one correction on top of a map. The original map is untouched and both views share almost everything.

### stateless vs stateful
**Meaning:** Stateless code keeps nothing between calls, so the same input is handled the same way each time. Stateful code remembers things, such as a counter or an open connection, and its behavior can depend on what happened before.
**Usage:** "Make the formatter stateless, otherwise two callers will interfere with each other."
**Related:** pure function, side effect, global state, closure
**Plain:** Stateless code has no memory of earlier use. Stateful code does, so what it did before can change what it does now.
**Simple:** A light switch that toggles remembers whether the lamp is on. A calculator key for "square this number" gives the same answer no matter what came before.

### functional core, imperative shell
**Meaning:** An architecture style where decisions and calculations live in pure functions, and a thin outer layer does the input, output and other side effects. The shell reads data, passes it to the core and carries out what the core returns.
**Usage:** "Move the discount rules into the functional core, so we can test them without a database."
**Related:** pure function, side effect, unit test, hexagonal architecture
**Plain:** The thinking part of the program only calculates. A small outer part does the talking to files, screens and networks.
**Simple:** An accountant only works out the numbers from the papers given. An assistant fetches the papers and mails the result.

### multi-paradigm language
**Meaning:** A language that supports several programming styles, such as procedural, object-oriented and functional, and lets you mix them. Python, C++, Kotlin and Scala are common examples.
**Usage:** "It's a multi-paradigm language, so use a plain function here instead of inventing a class."
**Related:** programming paradigm, object-oriented programming, functional programming, procedural programming
**Plain:** The language doesn't force one way of writing programs. You can pick the style that suits each problem.
**Simple:** A kitchen with a stove, an oven and a grill. You choose whichever suits the dish, even within one meal.

### type-driven development
**Meaning:** A way of working where you first write the types that describe the data and function signatures, then fill in the code so that it type-checks. The compiler's errors point to what is still missing or wrong.
**Usage:** "Let's sketch the order states as types first and let the compiler tell us which cases we forgot."
**Related:** type system, making illegal states unrepresentable, typed hole, test-driven development
**Plain:** You first describe what kinds of information exist and what goes in and out. Then you write the code, and the computer checks that it fits the description.
**Simple:** Cutting the slots of a shape-sorting box before making the blocks. A block that doesn't fit shows at once that it's wrong.

### literate programming
**Meaning:** A style introduced by Donald Knuth where a program is written as an explanation for people, with code pieces embedded in the text. Tools extract the code to run it and produce readable documentation from the same source.
**Usage:** "The parser is written as a literate program, so the reasoning sits right next to each code block."
**Related:** documentation comment, computational notebook, Markdown, doctest
**Plain:** The program is written like an article that explains itself. The computer picks out the code parts and runs them.
**Simple:** A cooking blog where the story explains each choice and the exact recipe steps can be pulled out and followed.

### constraint programming
**Meaning:** A style where you state variables, their possible values and the rules they must satisfy, and a solver searches for values that fit. It is used for scheduling, timetables and puzzles.
**Usage:** "Don't write the shift planner by hand, describe the rules and let a constraint solver fill the slots."
**Related:** declarative programming, logic programming, SAT solver, backtracking
**Plain:** You tell the computer which rules an answer must follow, not how to find it. The computer then searches for an answer that obeys them all.
**Simple:** Solving a sudoku: you only know the rules and the given numbers, and the task is to find values that break none.

### clean code
**Meaning:** Code that is easy to read and safe to change, with clear names, small focused functions, little duplication and no surprises. The term was popularized by Robert C. Martin's book, and teams disagree on some of its detailed rules.
**Usage:** "It works, but let's clean it up before merging, nobody will understand these variable names next month."
**Related:** refactoring, code smell, code review, naming convention
**Plain:** Code written so that the next person can understand it quickly. Readability counts, not only whether it runs.
**Simple:** A tidy toolbox where every tool has a labeled spot. Anyone can find the right one without asking you.

### DRY (don't repeat yourself)
**Meaning:** The principle that each piece of knowledge, such as a rule or formula, should live in one place in the code. It targets repeated meaning, so two blocks that only look alike by chance don't have to be merged.
**Usage:** "The tax rate is written in three files, let's make it DRY before one of them gets out of date."
**Related:** refactoring, single source of truth, abstraction, code smell
**Plain:** Write each important fact or rule once and reuse it. Then a change only has to be made in one spot.
**Simple:** Keeping one phone number list on the fridge, instead of copies in every room that slowly drift apart.

### KISS and YAGNI
**Meaning:** Two design rules of thumb. KISS ("keep it simple, stupid") favors the plainest solution that works. YAGNI ("you aren't gonna need it") says not to build features or flexibility before there is a real need.
**Usage:** "We have one export format, so skip the plugin system. YAGNI."
**Related:** premature optimization, over-engineering, refactoring, DRY
**Plain:** Keep things simple, and don't build something just because you might want it someday. You can add it when the need shows up.
**Simple:** You buy a bike for a short commute, not a truck in case you might one day move house.

### separation of concerns
**Meaning:** Splitting a program so that each module, class or function deals with one topic, such as data access, business rules or display. A change to one topic then mostly stays in one place.
**Usage:** "Don't build the SQL inside the button handler, keep some separation of concerns."
**Related:** modularity, coupling, cohesion, single responsibility principle
**Plain:** Different jobs are kept in different parts of the program. That way changing one job doesn't break the others.
**Simple:** In a house, plumbing and electricity run separately, so fixing a faucet doesn't mean rewiring the lights.

### code smell
**Meaning:** A visible trait of code, such as a very long function or the same logic copied around, that hints at a deeper design problem. It isn't necessarily a bug, but it is worth a closer look.
**Usage:** "A function with nine boolean parameters is a code smell, what is it really doing?"
**Related:** refactoring, technical debt, linter, long method
**Plain:** A warning sign that code may be built badly, even if it still works.
**Simple:** A damp spot on a wall. The room is still usable, but you should check for a leaking pipe behind it.

### refactoring
**Meaning:** Changing the internal structure of code without changing what it does from the outside, for example renaming, extracting a function or splitting a class. Done in small steps with tests, so mistakes show up early.
**Usage:** "I'll refactor that method first, then adding the new payment type is easy."
**Related:** unit test, code smell, technical debt, extract method
**Plain:** Tidying up the inside of a program while it keeps behaving the same. It makes later changes easier.
**Simple:** Reorganizing a messy wardrobe. You own the same clothes afterwards, but you can find them now.

### spaghetti code
**Meaning:** Code whose control flow and dependencies are so tangled that you can't follow one path without pulling on many others. It typically comes from jumps, deep nesting, shared global state and repeated quick fixes.
**Usage:** "Every fix in this spaghetti code breaks something two screens away."
**Related:** structured programming, global state, coupling, refactoring
**Plain:** A program so knotted that nobody can tell what leads to what. Small changes cause unexpected trouble elsewhere.
**Simple:** A drawer full of tangled cables: pull one and three others come with it.

### Turing complete
**Meaning:** A language or system that can express any computation a Turing machine can, given enough time and memory. Loops or recursion with unbounded storage are typical signs. It says nothing about how convenient or fast the language is.
**Usage:** "The config format turned Turing complete once they added loops, and now it can hang forever."
**Related:** halting problem, domain-specific language (DSL), lambda calculus, recursion
**Plain:** The system is powerful enough to carry out any step-by-step calculation, if it had unlimited time and space. It may also run forever.
**Simple:** A big enough box of basic building bricks can build any shape, though some shapes take far more patience than others.
