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

### templates (template / specialization)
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
**Meaning:** A bug where a name introduced by a macro's expansion and a name at the place of use accidentally bind to each other, so code refers to the wrong variable. Hygienic macro systems prevent this automatically.
**Usage:** "The swap macro declares its own tmp, so a caller variable named tmp gets captured."
**Related:** hygiene (macro hygiene), non-hygienic macro, variable shadowing
**Plain:** A macro (a code template) creates a temporary name that matches one the programmer already uses. The pasted code then reads or changes the wrong variable.
**Simple:** A recipe card says 'use the blue bowl' as scratch space, but your blue bowl already holds the batter, which gets ruined.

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

### phase separation (macro phases)
**Meaning:** Keeping the code that runs while a program is compiled, including macro transformers, separate from the code that runs later, each with its own set of definitions. A macro can use a helper only if the helper is available at compile time.
**Usage:** "The macro cannot see that helper because of phase separation; import it for syntax."
**Related:** macro expansion (macro expansion), macro compile-time, macro runtime
**Plain:** Code that builds other code runs first, while the program is being prepared. It can use only helpers made available for that stage, not ordinary ones meant for later.
**Simple:** Tools in the workshop build the stall before opening day. A tool locked in the stall's own drawer is no help to the builders.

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

### annotation (C# attribute)
**Meaning:** Structured metadata attached to declarations such as classes, methods or fields, written like @Override in Java or [Serializable] in C#. Compilers, frameworks and tools read it at build time or via reflection to change behavior.
**Usage:** "Mark the endpoint with @Transactional and the framework wraps it in a transaction."
**Related:** decorator (decorator), reflection (reflection), source generator (annotation processor), custom attribute (property metadata)
**Plain:** A label attached to a piece of code that tells tools or frameworks to treat it in a special way.
**Simple:** A 'fragile' sticker on a parcel: it doesn't change the contents, but tells handlers how to treat it.

### constexpr (consteval)
**Meaning:** A C++ specifier marking variables and functions that can be evaluated at compile time when given constant inputs, so results are baked into the program. consteval forces compile-time evaluation; Rust and Zig have similar const fn and comptime.
**Usage:** "Make the lookup table constexpr so it's computed by the compiler instead of at startup."
**Related:** compile-time evaluation (compile-time), template metaprogramming (TMP), constant folding, const generics
**Plain:** A C++ marker that lets certain calculations be done once while building the program, instead of every time it runs.
**Simple:** Pre-printing a times table on a card instead of calculating 7×8 each time someone asks.

### eval function (runtime code evaluation)
**Meaning:** A function in many dynamic languages that parses and executes a string as source code at runtime. It is powerful but slow and dangerous with untrusted input, since it can run arbitrary code.
**Usage:** "Never call eval on the request body; that's remote code execution waiting to happen."
**Related:** code injection, dynamic typing (dynamic type system), REPL, metaprogramming
**Plain:** A feature that takes text and runs it as program instructions on the spot, which is risky if the text comes from strangers.
**Simple:** Letting anyone write a note that your assistant will follow without question, even 'hand over the keys'.

### introspection (type introspection)
**Meaning:** The ability of a program to examine the type, attributes and methods of objects at runtime, such as type() and dir() in Python or instanceof in Java. Reflection extends it with the ability to modify or invoke what is found.
**Usage:** "The serializer uses introspection to list the dataclass fields."
**Related:** reflection (reflection), dynamic typing (dynamic type system), duck typing, metaprogramming
**Plain:** A program's ability to look at its own objects while running and see what kind they are and what they contain.
**Simple:** Reading the label on a jar to see what's inside before deciding how to use it.

### metaclass
**Meaning:** A class whose instances are themselves classes, controlling how classes are created and behave. In Python, type is the default metaclass, and custom metaclasses can register, validate or modify classes when they are defined.
**Usage:** "The ORM's metaclass turns the field declarations into column mappings when the model class is defined."
**Related:** class, metaprogramming, reflection (reflection), decorator (decorator)
**Plain:** A blueprint for making blueprints: it decides how new kinds of objects are themselves set up.
**Simple:** A cookie-cutter factory that decides how every cookie cutter it makes will be shaped.

### SFINAE (substitution failure is not an error)
**Meaning:** A C++ template rule: if substituting template arguments into a function template's signature fails, that overload is silently removed from consideration instead of causing a compile error. It enables compile-time feature detection, now largely replaced by C++20 concepts.
**Usage:** "Use enable_if with SFINAE so this overload only exists for integral types."
**Related:** C++ concepts, template metaprogramming (TMP), type traits, function overloading
**Plain:** A C++ rule that quietly ignores a version of a function that doesn't fit the given types, instead of stopping with an error.
**Simple:** A job posting that auto-skips applicants missing a licence instead of shutting down the whole hiring process.

### source generator (annotation processor)
**Meaning:** A compiler plugin that inspects source code during compilation and generates additional source files, for example serializers, mappers or dependency wiring. Examples include C# source generators, Java annotation processors and Kotlin KSP.
**Usage:** "A source generator writes the JSON serializer at build time, so there's no reflection at runtime."
**Related:** code generation, annotation (C# attribute), KSP / KAPT (Annotation Processing)
**Plain:** A build tool add-on that automatically writes extra program code during the build, based on code you already wrote.
**Simple:** A form letter template that fills in each customer's name and address while printing, so nobody types them.

### template metaprogramming (TMP)
**Meaning:** Using the C++ template system to perform computation at compile time, with templates as functions over types and values and specialization as branching. It powers type traits and expression templates but can be hard to read and slow to compile.
**Usage:** "The unit checking is template metaprogramming, so mixing meters and seconds fails to compile."
**Related:** type traits, SFINAE (substitution failure is not an error), constexpr (consteval), variadic template (parameter pack)
**Plain:** Using C++'s template feature to make the compiler itself do calculations and checks before the program ever runs.
**Simple:** Having the print shop check every form's math while printing, so no wrong total ever leaves the shop.

### type traits
**Meaning:** Compile-time templates in C++ that answer questions about types, such as std::is_integral or std::is_trivially_copyable, or transform them, such as std::remove_const. Generic code uses them to choose implementations or reject unsuitable types.
**Usage:** "Check is_trivially_copyable in a static_assert before memcpy'ing the struct."
**Related:** template metaprogramming (TMP), SFINAE (substitution failure is not an error), C++ concepts, static_assert
**Plain:** Built-in C++ checks that let code ask questions about a kind of data, like 'is this a whole number?', before the program runs.
**Simple:** Checking a package's label for 'liquid' or 'fragile' before choosing how to ship it.

### variadic template (parameter pack)
**Meaning:** A C++ template that accepts any number of type or value arguments, captured as a parameter pack and expanded with ... or fold expressions. It enables type-safe functions like std::make_tuple and printf-style formatting.
**Usage:** "Make log() a variadic template so it takes any number of arguments with full type checking."
**Related:** variadic function, template metaprogramming (TMP), fold expression, tuple
**Plain:** A C++ way to write one function or type that can accept any number of inputs, each with its own type checked.
**Simple:** A shopping bag that fits however many items you buy, while still checking each item at the till.

### metaprogramming
**Meaning:** Writing code that reads, generates or changes code, through macros, templates, reflection, decorators or code generators. It removes repetition, at the price of code that can be harder to follow and debug.
**Usage:** "A bit of metaprogramming generates all the getters, but the stack traces get weird."
**Related:** macro, reflection, code generation, decorator
**Plain:** Programs that write or modify other programs, or themselves.
**Simple:** Instead of writing a hundred invitations by hand, you design the machine that writes them.

### abstract syntax tree (AST)
**Meaning:** A tree representation of source code's structure, where nodes are things such as function calls, operators and declarations. Compilers, linters, formatters and macro systems read or transform it.
**Usage:** "Don't rewrite that with regex, walk the AST and change the call nodes."
**Related:** parser, macro, linter, compiler
**Plain:** The computer's organized map of a program, showing which parts sit inside which.
**Simple:** A family tree of a sentence: the whole line at the top, its parts branching below.

### compile-time reflection
**Meaning:** Inspecting types, fields or functions while the program is being compiled and generating code from that information, with no run-time lookup cost. Languages offer it through features such as Zig's comptime.
**Usage:** "With compile-time reflection the serializer is generated per struct, no run-time type lookup."
**Related:** runtime type information (RTTI, typeid), comptime (Zig comptime), metaprogramming, code generation
**Plain:** The compiler looks at how your data is shaped and writes matching code before the program ever runs.
**Simple:** A tailor measures you and sews the suit in advance, instead of pinning it while you're at the party.

### comptime (Zig comptime)
**Meaning:** Zig's feature for evaluating ordinary code during compilation, where types are values too. It covers what other languages do with generics, macros and constant expressions.
**Usage:** "Build the lookup table at comptime, then it costs nothing at startup."
**Related:** compile-time reflection, generics, constexpr, macro
**Plain:** Some calculations are done while the program is being built, so the finished program doesn't have to do them.
**Simple:** Printing a multiplication table once on the back of a notebook instead of working it out each time.

### X macro
**Meaning:** A C preprocessor technique where one list of entries is defined once and expanded several times with different macro definitions, for example to produce an enum and its matching name strings.
**Usage:** "Use an X macro so the error codes and their messages can't drift apart."
**Related:** C preprocessor, macro, enum, code generation
**Plain:** A trick in C that writes a list once and lets the computer build several matching lists from it.
**Simple:** One guest list used to print both the name cards and the seating chart, so they always agree.

### conditional compilation
**Meaning:** Including or leaving out code at build time based on platform, features or settings, with #ifdef in C or cfg in Rust. Excluded branches can silently rot if no build ever compiles them.
**Usage:** "The Windows path is behind a conditional compile, so our Linux CI never checked it."
**Related:** C preprocessor, feature flag, build configuration, cross-platform
**Plain:** Choosing which parts of the code go into the finished program, depending on what it is built for.
**Simple:** A printed manual where the chapter for the other model is simply left out of your copy.

### template engine
**Meaning:** A library that fills placeholders, loops and conditions in a text template with data, such as Jinja or Mustache. It produces web pages, emails, configuration or source code. Untrusted input should never become the template itself.
**Usage:** "Generate the config files with a template engine instead of concatenating strings."
**Related:** code generation, string interpolation, template injection, server-side rendering
**Plain:** A tool that takes a document with blanks and fills them in with real information.
**Simple:** A mail merge: one letter, and each copy gets its own name and date.

### dynamic attribute access (getattr, method_missing)
**Meaning:** Looking up members by name at run time, or answering for ones that don't exist, with getattr or __getattr__ in Python and method_missing in Ruby. It is flexible but hides members from editors and type checkers.
**Usage:** "That method isn't defined anywhere, method_missing handles it."
**Related:** reflection, duck typing, metaprogramming, proxy object
**Plain:** A program can decide while running which part of an object to use, even making one up on request.
**Simple:** A receptionist who takes messages for anyone you name, even people with no desk.

### runtime type information (RTTI, typeid)
**Meaning:** Data about an object's actual type kept available while the program runs. C++ uses it for dynamic_cast and typeid, and some builds disable it to save space.
**Usage:** "The build turns off RTTI, so dynamic_cast won't compile."
**Related:** reflection, dynamic_cast, polymorphism, compile-time reflection
**Plain:** A running program can ask what kind of thing it is actually holding.
**Simple:** A name badge on each visitor, so staff can check who someone really is before letting them through.

### bytecode manipulation
**Meaning:** Reading and changing compiled bytecode, often as classes are loaded, to add behavior without touching source. Mocking, profiling and persistence tools on the JVM use libraries such as ASM or Byte Buddy.
**Usage:** "The mocking library rewrites the class with bytecode manipulation, which is why final classes can be tricky."
**Related:** bytecode, instrumentation, aspect-oriented programming (AOP), JVM
**Plain:** Editing a program after it has been translated, right before it runs.
**Simple:** Adding an extra track to a finished recording, without bringing the band back into the studio.

### aspect-oriented programming (AOP)
**Meaning:** A style that puts cross-cutting concerns such as logging, security or transactions in separate aspects, which are applied around chosen methods by a compiler or framework. The added behavior isn't visible at the call site.
**Usage:** "The transaction comes from an aspect, that's why you don't see a commit in the method."
**Related:** cross-cutting concern, decorator, proxy object, bytecode manipulation
**Plain:** Chores that many parts of a program need are written once and attached to those parts automatically.
**Simple:** A building's door sensor logs every entry, so no employee has to remember to sign in.

### embedded DSL (internal DSL)
**Meaning:** A small task-specific language built from the syntax of a host language, using functions, blocks and operator tricks. Build scripts and test frameworks often read this way, and you keep the host's tools.
**Usage:** "The routes file looks like its own language, but it's just a Ruby DSL."
**Related:** domain-specific vs general-purpose language, fluent interface, metaprogramming, operator overloading
**Plain:** Code shaped to read like a special mini-language, while really being an ordinary programming language underneath.
**Simple:** Chess players use ordinary letters and numbers in a special way, and suddenly it's a language about chess.

### quine
**Meaning:** A program that outputs exactly its own source code without reading its file. It usually stores a description of itself and prints that both as data and as code, a classic programming puzzle.
**Usage:** "Writing a quine in a new language is a fun way to learn its string escaping."
**Related:** self-reference, metaprogramming, string literal, code golf
**Plain:** A program whose only result is a perfect copy of its own text.
**Simple:** A note that says how to write out this very note, word for word.

### partial evaluation
**Meaning:** Running the parts of a program whose inputs are already known ahead of time and leaving a specialized program for the rest. Constant folding is a small everyday case of the idea.
**Usage:** "Since the format string is fixed, partial evaluation can turn the formatter into straight-line code."
**Related:** constant folding, comptime (Zig comptime), compiler optimization, code specialization
**Plain:** Doing early whatever can already be done, so less work is left for later.
**Simple:** Chopping vegetables in the morning because you already know dinner needs them, leaving only the cooking.
