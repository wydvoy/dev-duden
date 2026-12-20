### macros (macro)
**Meaning:** Textual substitution or pattern-based code generation that operates at compile time; can be hygienic (protecting bindings) or non-hygienic.
**Usage:** "A macro expands `print!()` into a formatted `println!()` at compile time."
**Related:** hygienic macro, procedural macro, compile-time evaluation, code generation
**Plain:** A rule that rewrites a short piece of code into longer code before the program is built. Some macros protect names from clashing with the surrounding code; others just paste text.
**Simple:** You type omw and your phone expands it into On my way, see you soon! before the message sends.

### hygienic macro (hygienic)
**Meaning:** A macro that captures and resolves identifiers in its expansion context, preventing clashes with the call-site bindings.
**Usage:** "Rust macros by default are hygienic so the variable `x` in the macro doesn't capture the caller's `x`."
**Related:** macro, procedural macro, capture, binding
**Plain:** A macro that keeps its own internal names separate from names at the place where it is used, so the code it produces cannot accidentally clash with the caller's variables.
**Simple:** Two classrooms each have a kid named Sam. Notes for Sam in Room A never land on Sam's desk in Room B.

### non-hygienic macro (non-hygienic)
**Meaning:** A macro that blindly substitutes text; the expanded code operates in the macro's scope and can clash with caller identifiers.
**Usage:** "C's preprocessor macros are non-hygienic so `SQUARE(x+1)` expands with the literal text."
**Related:** macro, hygienic, text substitution, capture
**Plain:** A macro that pastes text in blindly. Names inside the pasted code can collide with names where the macro is used, causing surprising bugs.
**Simple:** A note template says give it to Sam. Pasted into the wrong class, it goes to a different Sam than intended.

### procedural macro (procedural macro)
**Meaning:** A Rust macro that runs user-defined code at compile time to transform the syntax tree; full Turing-power over expansion.
**Usage:** "A procedural macro can generate an entire struct and its `impl` block from a single attribute."
**Related:** macro, derive macro, compile-time evaluation, syntax tree
**Plain:** A Rust macro that runs your own code while the program is being built, reading and reshaping the code's structure. It can carry out any calculation to decide what to produce.
**Simple:** You write one line describing a form, and a little helper builds the whole form's fields and buttons before the app opens.

### compile-time evaluation (compile-time)
**Meaning:** Execution of code during compilation; enables constant folding, generic specialization, and macro expansion results to be computed before runtime.
**Usage:** " constexpr functions execute at compile time and their results become literals in the final binary."
**Related:** metaprogramming, constexpr, meta-function, constant expression
**Plain:** Running some code while the program is being built rather than when it runs. Results such as fixed calculations are baked straight into the finished program.
**Simple:** A recipe card already says 12 cookies instead of 3 times 4, so the baker never has to work it out.

### reflection (reflection)
**Meaning:** The ability of a program to inspect its own structure, types, and members at runtime; sometimes also at compile time.
**Usage:** "Java's reflection API can enumerate all fields of a class even if they're private."
**Related:** introspection, reification, runtime type information, class
**Plain:** A program's ability to look at its own parts while it runs, such as listing the fields and types an object has, and sometimes doing so while it is being built.
**Simple:** A robot opens its own toolbox and reads the label on every compartment before deciding which tool to grab.

### codegen (code generation)
**Meaning:** The process of generating source code or binary artifacts programmatically; often performed by compilers or build systems.
**Usage:** "The protobuf compiler's codegen produces strongly-typed accessors from .proto definitions."
**Related:** compiler, backend, plugin, build system
**Plain:** Producing source code or finished program files automatically with another program, rather than writing them by hand. Compilers and build tools often do this.
**Simple:** You fill in a short form about your pet, and a website builder writes the whole web page for you.

### templates (template / specialiation)
**Meaning:** C++ compile-time generics that generate concrete function or class instances for each instantiated type; supports partial and full specialization.
**Usage:** "A template function `max<T>` generates `max<int>` and `max<double>` separately at compile time."
**Related:** generic, specialization, compile-time, overload
**Plain:** A C++ feature where you write a function or class once with a placeholder type, and the compiler builds a separate real version for each type used. Special versions can replace it for chosen types.
**Simple:** One cookie cutter shape makes star cookies from chocolate dough and from plain dough, each batch baked separately.

### DSL (domain-specific language)
**Meaning:** A language or notation specialized for a particular application domain; can be embedded (eql, queries) or external (YAML, DSL text).
**Usage:** "SQL is an embedded DSL for database queries; routes are defined in a routing DSL."
**Related:** embedded DSL, external DSL, parser, codegen
**Plain:** A small language made for one kind of job, such as database questions or settings files, instead of general programming. It can live inside another language or stand alone.
**Simple:** A knitting pattern uses short codes like k2 p2 that only make sense for knitting, not for cooking or driving.

### hygiene (macro hygiene)
**Meaning:** The set of rules that prevent macro-generated identifiers from unintentionally capturing or being captured by the call-site identifiers.
**Usage:** "Rust's macro hygiene uses three namespaces: bare, lifetime, and type, to avoid capture."
**Related:** macro, capture, binding, scope
**Plain:** The rules that stop names created by a macro from accidentally grabbing, or being grabbed by, names at the place where the macro is used.
**Simple:** Each team's jerseys carry the team name, so two players called number 7 on different teams never get mixed up.

### macro expansion (macro expansion)
**Meaning:** The process of replacing a macro call with its expanded code; performed by the compiler before code generation.
**Usage:** "Macro expansion turns `square!(5)` into `5 * 5` before compilation."
**Related:** macro, hygienic, expansion, compiler
**Plain:** The step where the compiler replaces each macro call with the full code it stands for, before turning the program into something the machine runs.
**Simple:** You write brb in a draft, and before sending, it becomes be right back everywhere it appears.

### macro by-example (by-example)
**Meaning:** A macro that matches input text against patterns and expands only when the patterns match; common in Lisp and Rust.
**Usage:** "A by-example macro `square!($x)` expands only when the argument matches the pattern."
**Related:** macro, by-name, by-pattern, pattern matching
**Plain:** A macro that compares what you write against example patterns and expands only when one matches. Lisp and Rust commonly use this style.
**Simple:** A vending machine accepts a coin only if it fits one of the slot shapes; otherwise nothing happens.

### macro by-name (by-name)
**Meaning:** A macro that substitutes the argument's name literally into the expansion, without evaluating it first.
**Usage:** "A by-name parameter `($x)` in a macro is substituted as the literal text `$x`."
**Related:** macro, capture, evaluation, by-name
**Plain:** A macro that pastes the argument exactly as written into its output, without working out its value first.
**Simple:** You tell a friend to say 2 plus 2, and they say the words 2 plus 2, not 4.

### macro by-pattern (by-pattern)
**Meaning:** A macro that matches arguments against syntax patterns before expanding; supports complex transformations.
**Usage:** "A by-pattern macro can deconstruct a list structure and rebuild it in a new form."
**Related:** macro, syntax pattern, transformation, match
**Plain:** A macro that checks each argument against shapes of code before expanding, letting it take input apart and rebuild it in a new form.
**Simple:** A sorting machine recognizes a shopping list, pulls out each item and reprints them grouped by store aisle.

### macro derive (derive macro)
**Meaning:** A Rust procedural macro that derives implementations of traits from the struct definition.
**Usage:** "Derive `Debug` to automatically get fmt formatting for a struct."
**Related:** procedural macro, derive, trait, auto-derive
**Plain:** A Rust macro, attached to a struct definition, that automatically writes the code giving that struct some standard behavior, such as printing itself for debugging.
**Simple:** You tick a box saying printable on a new recipe card, and a print button appears on it automatically.

### macro attribute (macro attribute)
**Meaning:** An annotation placed before an item (function, struct, enum) that triggers a macro's expansion or transformation.
**Usage:** "#[derive(Debug)] adds automatic debugging support to the item."
**Related:** attribute, derive, macro, annotation
**Plain:** A label placed just before a function, struct or other piece of code that tells a macro to expand or transform that piece.
**Simple:** A sticky note saying gift wrap on a box tells the shop to wrap that box before it ships.

### macro fragment (macro fragment)
**Meaning:** A piece of syntax that a macro can manipulate; token trees in Rust, s-expressions in Lisp.
**Usage:** "A macro fragment `$node` can be any syntactically valid piece of code."
**Related:** macro, token tree, s-expression, syntax
**Plain:** A piece of code that a macro is allowed to take in and rearrange, such as a group of tokens in Rust or a parenthesized list in Lisp.
**Simple:** A collage artist cuts out magazine pieces and glues them into a new picture.

### macro token tree (token tree)
**Meaning:** The Rust parser's internal representation of macro fragments; groups of tokens that form a syntactic unit.
**Usage:** "A macro receives token trees as its input and can reconstruct them in the output."
**Related:** macro, fragment, token, parser
**Plain:** How Rust's parser groups the small pieces of code (tokens) a macro receives into nested chunks, which the macro can take apart and reassemble in its output.
**Simple:** Lego bricks arrive in small bags, each bag a group that builds one part. You can open bags and rebuild something else.

### macro s-expression (s-expression)
**Meaning:** The parenthesized syntax used in Lisp macros; lists of expressions and symbols that macros manipulate.
**Usage:** "A Lisp macro receives s-expressions as arguments and can generate new s-expressions."
**Related:** macro, Lisp, list, abstract syntax
**Plain:** The parenthesized format Lisp code is written in: nested lists of symbols and values. Lisp macros receive and produce code in this same list form.
**Simple:** A shopping list with sublists in brackets, like (fruit (apples pears)), which you can rearrange into a new list.

### macro quasi-quote (quasi-quote)
**Meaning:** A syntax in Lisp macros that allows embedding literal code while splicing in macro arguments with `,` and `,@`.
**Usage:** "`(list 1 ,x 3)` quasi-quotes a list with the value of `x` spliced in."
**Related:** macro, Lisp, backquote, unquote-splicing
**Plain:** A Lisp feature that writes out a chunk of code mostly as-is, while marked spots get filled in with values from the macro's arguments.
**Simple:** A birthday card is pre-printed except a blank for the name, which you fill in before handing it over.

### macro splice (splice)
**Meaning:** Inserting macro arguments into the expansion at a specific point; `,@` in Lisp, `$$` in some other macro systems.
**Usage:** "The splice `,@args` inserts all elements of `args` into the expanded code."
**Related:** macro, quasi-quote, unquote-splicing, insertion
**Plain:** Inserting a macro's arguments into the generated code at a chosen spot. In Lisp, one form drops in all the items of a list rather than the list as a whole.
**Simple:** You pour a bag of marbles into a row of cups, adding each marble separately instead of placing the whole bag.

### macro capture (macro capture)
**Meaning:** When a macro's expansion inadvertently uses a binding from the macro definition scope instead of the call site.
**Usage:** "Non-hygienic macros are prone to capture of the caller's variables."
**Related:** hygiene, macro hygiene, binding, scope

### macro alpha-equivalence (alpha-equivalence)
**Meaning:** The property of renaming bound variables in macros without changing their meaning; part of hygiene theory.
**Usage:** "Alpha-equivalent macros have the same effect even if variable names differ."
**Related:** hygiene, capture, binding, scope
**Plain:** The idea that renaming the variables a macro uses internally does not change what the macro does. Hygiene theory relies on this to rename names safely.
**Simple:** Calling the two dice A and B, or Red and Blue, doesn't change the roll's total.

### macro template (macro template)
**Meaning:** A pre-written macro expansion that can be parameterized; often used with code generation patterns.
**Usage:** "A template macro generates a getter for each field in a struct definition."
**Related:** macro, code generation, parameterized, field
**Plain:** A ready-made macro output with blanks that are filled in each time it is used, often to produce repeated code such as one getter per field.
**Simple:** A form letter reads Dear ___, your order of ___ shipped. You fill blanks for each customer.

### macro code generation (macro code generation)
**Meaning:** Using macros to generate boilerplate code such as getters, setters, or trait implementations.
**Usage:** "A macro generates `impl Display for MyStruct` with one line of source."
**Related:** macro, boilerplate, code generation, generate
**Plain:** Using macros to write repetitive, predictable code for you, such as functions that read or set each field, or standard behaviors for a type.
**Simple:** A label maker prints Name, Address and Phone labels for every folder, so you don't write each by hand.

### macro meta-circular (meta-circular)
**Meaning:** A macro system that is defined using itself; enables powerful metaprogramming via self-application.
**Usage:** "A meta-circular macro system can define new syntactic forms at runtime."
**Related:** macro, metaprogramming, self-application, interpreter

### macro two-phase (two-phase)
**Meaning:** A macro expansion model where the first phase collects bindings and the second phase performs substitution; central to hygiene.
**Usage:** "Rust's two-phase expansion prevents most capture issues by separating capture and substitution."
**Related:** hygiene, two-phase, capture, substitution

### macro compile-time (compile-time)
**Meaning:** Macros that execute during compilation; their results are embedded in the output binary.
**Usage:** "Compile-time macros can compute values that become constants in the final program."
**Related:** macro, compile-time, evaluation, runtime
**Plain:** Macros that run while the program is being built, with their results written into the finished program.
**Simple:** A cake mix box already contains the measured flour, so the baker never weighs it in the kitchen.

### macro runtime (runtime)
**Meaning:** Macros that execute at runtime; less common, often for dynamic code generation or Lisp-style eval.
**Usage:** "Some Lisp implementations provide runtime macros that can modify the running program."
**Related:** macro, runtime, dynamic, eval
**Plain:** Macros that run while the program is running instead of while it is built. They are less common and are used for creating code on the fly, as some Lisp systems allow.
**Simple:** A chef rewrites tonight's recipe card mid-service after seeing what ingredients are left in the fridge.

### macro generator (macro generator)
**Meaning:** A function or tool that produces macro definitions; often used to avoid writing repetitive macros.
**Usage:** "A generator function creates dozens of micro-benchmark macros with different parameter names."
**Related:** macro, generator, produce, avoid duplication
**Plain:** A function or tool that writes macro definitions for you, so you don't have to write many nearly identical macros by hand.
**Simple:** A stamp-making machine carves dozens of rubber stamps, each with a different name, from one design.

### macro splice Lisp (splice Lisp)
**Meaning:** The `,@` operator in Lisp that inserts multiple arguments into a quoted list during macro expansion.
**Usage:** "`(cons ,@rest x)` inserts all elements of `rest` at the front of `x`."
**Related:** macro, Lisp, insert, list
**Plain:** The Lisp marker that, during macro expansion, drops every item of a list into the surrounding code one by one, instead of inserting the list as a single item.
**Simple:** Instead of placing a bag of apples into the fruit bowl, you tip it so each apple rolls in alone.

### macro C preprocessor (C preprocessor)
**Meaning:** The limited textual substitution system used by C compilers; provides `#define`, `#include`, and conditional compilation.
**Usage:** "#define SQUARE(x) ((x)*(x)) performs text substitution before compilation."
**Related:** macro, preprocessor, textual, substitution
**Plain:** The simple text-replacing step C compilers run before compiling. It defines shortcuts, pastes in other files and keeps or drops code sections based on conditions.
**Simple:** Before printing, a mail merge swaps every [NAME] for the real name and pastes in the standard footer.

### macro CPP macro (CPP macro)
**Meaning:** Preprocessor macros in C/C++; provide textual substitution but lack hygiene, pattern matching, or Turing completeness.
**Usage:** "CPP macros are simple text substitution; they cannot capture or transform syntax."
**Related:** macro, C preprocessor, textual, substitution
**Plain:** Preprocessor macros in C and C++. They only replace text, without protecting names, matching patterns or doing general calculations.
**Simple:** A find-and-replace swaps cat for dog everywhere, even turning category into dogegory.

### macro Rust procedural (Rust procedural)
**Meaning:** Macros that run Rust code at compile time via the procedural macro API; full access to the syntax tree.
**Usage:** "A procedural macro `#[derive]` can generate an entire `impl` block from a struct definition."
**Related:** procedural macro, derive, syntax tree, Rust
**Plain:** Rust macros that run Rust code while the program is built, with full access to the code's structure, so they can read it and produce new code.
**Simple:** A robot reads your floor plan and builds all the furniture to fit each room before you move in.

### macro Lisp hygienic (Lisp hygienic)
**Meaning:** Lisp's macro system uses alpha-equivalence and capture-avoiding substitution to prevent variable capture.
**Usage:** "Lisp hygienic macros avoid capture by renaming bound variables uniquely."
**Related:** macro, Lisp, hygiene, capture

### macro textbook (textbook)
**Meaning:** The classic textbook introduction to macros; covers text substitution, capture, and hygiene in detail.
**Usage:** "The Dragon Book chapter on macros explains text substitution and alpha-equivalence."
**Related:** textbook, macro, introduction, capture

### macro PL theory (PL theory)
**Meaning:** Macros in the context of programming language theory; studied for their formal semantics and impact on language design.
**Usage:** "PL theory analyzes macros as language extensions and their impact on type safety."
**Related:** macro, language design, formal semantics, extension

### macro practical (practical)
**Meaning:** Real-world guidance on when and how to use macros effectively; avoids common pitfalls.
**Usage:** "Use macros for boilerplate reduction; avoid them for complex logic where functions suffice."
**Related:** macro, boilerplate, function, pitfall

### macro best practice (best practice)
**Meaning:** Recommended guidelines for writing maintainable and correct macros; balance power with readability.
**Usage:** "Keep macros simple; prefer functions for complex logic, macros for repetitive code generation."
**Related:** macro, function, complex, readability

### macro hygiene paper (hygiene paper)
**Meaning:** The foundational academic paper on macro hygiene by Brian and Kathleen Donner; establishes the theory.
**Usage:** "The 1996 paper on macro hygiene defines the two-phase expansion model."
**Related:** macro, hygiene, theory, two-phase

### macro system design (system design)
**Meaning:** The design of a programming language's macro system; trade-offs between power, safety, and implementability.
**Usage:** "Language designers balance hygienic vs non-hygienic, textual vs syntactic macro systems."
**Related:** macro, language design, hygienic, trade-off

### macro evolution (evolution)
**Meaning:** How macro systems have evolved across language generations; from C preprocessor to Rust macros to Lisp.
**Usage:** "Macros evolved from C's textual substitution to Rust's hygienic procedural macros to Lisp's s-expression power."
**Related:** macro, C, Lisp, Rust

### macro use case (use case)
**Meaning:** A practical scenario where a macro provides clear benefit; often boilerplate reduction or domain-specific syntax.
**Usage:** "A macro generates an HTML component's Rust struct, impl, and JSX from a single definition."
**Related:** macro, practical, boilerplate, domain-specific

### macro trade-off (trade-off)
**Meaning:** The balance between macro power (what they can do) and safety (what they prevent); central to language design.
**Usage:** "More powerful macros can generate more code but risk capture and harder debugging."
**Related:** macro, power, safety, hygiene
**Plain:** The balance between how much a macro system can do and how well it prevents mistakes. More power can mean name mix-ups and harder bug hunting.
**Simple:** A power drill builds faster than a screwdriver, but one slip can damage the wall.

### macro limitations (limitations)
**Meaning:** Known constraints of macro systems; e.g., C preprocessor lacks hygiene, Rust macros cannot access runtime values.
**Usage:** "CPP macros cannot capture variables; Rust procedural macros cannot run at runtime."
**Related:** macro, C, hygiene, runtime
**Plain:** Known limits of macro systems. For example, C's preprocessor does not protect names from clashing, and Rust macros cannot see values that only exist while the program runs.
**Simple:** A recipe card can't know how ripe tomorrow's bananas will be; it was written before you went shopping.

### macro future (future)
**Meaning:** Emerging trends and research directions in macro systems; safer, more expressive, or more modular macro designs.
**Usage:** "Future macro systems may offer better error messages, modular expansion, or gradual hygiene."
**Related:** macro, research, safer, more expressive
