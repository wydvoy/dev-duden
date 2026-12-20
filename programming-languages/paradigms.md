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
