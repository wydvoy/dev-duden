### macros (macro)
**Meaning:** Textual substitution or pattern-based code generation that operates at compile time; can be hygienic (protecting bindings) or non-hygienic.
**Usage:** "A macro expands `print!()` into a formatted `println!()` at compile time."
**Related:** hygienic macro, procedural macro, compile-time evaluation, template, code generation

### hygienic macro (hygienic)
**Meaning:** A macro that captures and resolves identifiers in its expansion context, preventing clashes with the call-site bindings.
**Usage:** "Rust macros by default are hygienic so the variable `x` in the macro doesn't capture the caller's `x`."
**Related:** macro, non-hygienic, procedural macro, macro hygiene, capture, binding

### non-hygienic macro (non-hygienic)
**Meaning:** A macro that blindly substitutes text; the expanded code operates in the macro's scope and can clash with caller identifiers.
**Usage:** "C's preprocessor macros are non-hygienic so `SQUARE(x+1)` expands with the literal text."
**Related:** macro, hygienic, text substitution, capture, unintended capture, macro hygiene

### procedural macro (procedural macro)
**Meaning:** A Rust macro that runs user-defined code at compile time to transform the syntax tree; full Turing-power over expansion.
**Usage:** "A procedural macro can generate an entire struct and its `impl` block from a single attribute."
**Related:** macro, derive macro, custom derive, compile-time evaluation, syntax tree, token tree

### compile-time evaluation (compile-time)
**Meaning:** Execution of code during compilation; enables constant folding, generic specialization, and macro expansion results to be computed before runtime.
**Usage:** " constexpr functions execute at compile time and their results become literals in the final binary."
**Related:** metaprogramming, constexpr, meta-function, constant expression, build-time

### reflection (reflection)
**Meaning:** The ability of a program to inspect its own structure, types, and members at runtime; sometimes also at compile time.
**Usage:** "Java's reflection API can enumerate all fields of a class even if they're private."
**Related:** introspection, reification, runtime type information, type system, dynamic dispatch, class

### codegen (code generation)
**Meaning:** The process of generating source code or binary artifacts programmatically; often performed by compilers or build systems.
**Usage:** "The protobuf compiler's codegen produces strongly-typed accessors from .proto definitions."
**Related:** compiler, backend, plugin, AST transformation, template, build system

### templates (template / specialiation)
**Meaning:** C++ compile-time generics that generate concrete function or class instances for each instantiated type; supports partial and full specialization.
**Usage:** "A template function `max<T>` generates `max<int>` and `max<double>` separately at compile time."
**Related:** generic, specialization, instantiation, compile-time, overload, SFINAE

### DSL (domain-specific language)
**Meaning:** A language or notation specialized for a particular application domain; can be embedded (eql, queries) or external (YAML, DSL text).
**Usage:** "SQL is an embedded DSL for database queries; routes are defined in a routing DSL."
**Related:** embedded DSL, external DSL, parser, codegen, macro, parser generator

### hygiene (macro hygiene)
**Meaning:** The set of rules that prevent macro-generated identifiers from unintentionally capturing or being captured by the call-site identifiers.
**Usage:** "Rust's macro hygiene uses three namespaces: bare, lifetime, and type, to avoid capture."
**Related:** macro, hygienic, non-hygienic, capture, binding, scope, alpha-equivalence

### macro expansion (macro expansion)
**Meaning:** The process of replacing a macro call with its expanded code; performed by the compiler before code generation.
**Usage:** "Macro expansion turns `square!(5)` into `5 * 5` before compilation."
**Related:** macro, hygienic, non-hygienic, expansion, compiler, substitution

### macro by-example (by-example)
**Meaning:** A macro that matches input text against patterns and expands only when the patterns match; common in Lisp and Rust.
**Usage:** "A by-example macro `square!($x)` expands only when the argument matches the pattern."
**Related:** macro, by-name, by-pattern, pattern matching, expansion

### macro by-name (by-name)
**Meaning:** A macro that substitutes the argument's name literally into the expansion, without evaluating it first.
**Usage:** "A by-name parameter `($x)` in a macro is substituted as the literal text `$x`."
**Related:** macro, by-example, capture, evaluation, lazy, by-name

### macro by-pattern (by-pattern)
**Meaning:** A macro that matches arguments against syntax patterns before expanding; supports complex transformations.
**Usage:** "A by-pattern macro can deconstruct a list structure and rebuild it in a new form."
**Related:** macro, by-name, syntax pattern, transformation, match

### macro derive (derive macro)
**Meaning:** A Rust procedural macro that derives implementations of traits from the struct definition.
**Usage:** "Derive `Debug` to automatically get fmt formatting for a struct."
**Related:** procedural macro, derive, trait, auto-derive, syntax tree

### macro attribute (macro attribute)
**Meaning:** An annotation placed before an item (function, struct, enum) that triggers a macro's expansion or transformation.
**Usage:** "#[derive(Debug)] adds automatic debugging support to the item."
**Related:** attribute, derive, macro, annotation, item transformation

### macro fragment (macro fragment)
**Meaning:** A piece of syntax that a macro can manipulate; token trees in Rust, s-expressions in Lisp.
**Usage:** "A macro fragment `$node` can be any syntactically valid piece of code."
**Related:** macro, token tree, s-expression, syntax, manipulation

### macro token tree (token tree)
**Meaning:** The Rust parser's internal representation of macro fragments; groups of tokens that form a syntactic unit.
**Usage:** "A macro receives token trees as its input and can reconstruct them in the output."
**Related:** macro, fragment, token, parser, syntax, group

### macro s-expression (s-expression)
**Meaning:** The parenthesized syntax used in Lisp macros; lists of expressions and symbols that macros manipulate.
**Usage:** "A Lisp macro receives s-expressions as arguments and can generate new s-expressions."
**Related:** macro, Lisp, list, parentheses, abstract syntax, manipulation

### macro quasi-quote (quasi-quote)
**Meaning:** A syntax in Lisp macros that allows embedding literal code while splicing in macro arguments with `,` and `,@`.
**Usage:** "`(list 1 ,x 3)` quasi-quotes a list with the value of `x` spliced in."
**Related:** macro, Lisp, backquote, splicing ,,@, template

### macro splice (splice)
**Meaning:** Inserting macro arguments into the expansion at a specific point; `,@` in Lisp, `$$` in some other macro systems.
**Usage:** "The splice `,@args` inserts all elements of `args` into the expanded code."
**Related:** macro, quasi-quote, splicing ,,@, insertion

### macro capture (macro capture)
**Meaning:** When a macro's expansion inadvertently uses a binding from the macro definition scope instead of the call site.
**Usage:** "Non-hygienic macros are prone to capture of the caller's variables."
**Related:** hygiene, macro hygiene, binding, unintended, scope, clash

### macro alpha-equivalence (alpha-equivalence)
**Meaning:** The property of renaming bound variables in macros without changing their meaning; part of hygiene theory.
**Usage:** "Alpha-equivalent macros have the same effect even if variable names differ."
**Related:** hygiene, capture, binding, scope, rename, equivalence

### macro template (macro template)
**Meaning:** A pre-written macro expansion that can be parameterized; often used with code generation patterns.
**Usage:** "A template macro generates a getter for each field in a struct definition."
**Related:** macro, code generation, parameterized, generate, field

### macro code generation (macro code generation)
**Meaning:** Using macros to generate boilerplate code such as getters, setters, or trait implementations.
**Usage:** "A macro generates `impl Display for MyStruct` with one line of source."
**Related:** macro, boilerplate, code generation, generate, reduce duplication

### macro meta-circular (meta-circular)
**Meaning:** A macro system that is defined using itself; enables powerful metaprogramming via self-application.
**Usage:** "A meta-circular macro system can define new syntactic forms at runtime."
**Related:** macro, metaprogramming, self-application, self-definition, interpreter

### macro two-phase (two-phase)
**Meaning:** A macro expansion model where the first phase collects bindings and the second phase performs substitution; central to hygiene.
**Usage:** "Rust's two-phase expansion prevents most capture issues by separating capture and substitution."
**Related:** hygiene, two-phase, capture, substitution, first-phase, second-phase

### macro compile-time (compile-time)
**Meaning:** Macros that execute during compilation; their results are embedded in the output binary.
**Usage:** "Compile-time macros can compute values that become constants in the final program."
**Related:** macro, compile-time, constant, evaluation, build-time, runtime

### macro runtime (runtime)
**Meaning:** Macros that execute at runtime; less common, often for dynamic code generation or Lisp-style eval.
**Usage:** "Some Lisp implementations provide runtime macros that can modify the running program."
**Related:** macro, runtime, dynamic, eval, Lisp, code modification

### macro generator (macro generator)
**Meaning:** A function or tool that produces macro definitions; often used to avoid writing repetitive macros.
**Usage:** "A generator function creates dozens of micro-benchmark macros with different parameter names."
**Related:** macro, generator, produce, avoid duplication, meta-program

### macro splice Lisp (splice Lisp)
**Meaning:** The `,@` operator in Lisp that inserts multiple arguments into a quoted list during macro expansion.
**Usage:** "`(cons ,@rest x)` inserts all elements of `rest` at the front of `x`."
**Related:** macro, Lisp, splice ,,@, insert, list

### macro C preprocessor (C preprocessor)
**Meaning:** The limited textual substitution system used by C compilers; provides `#define`, `#include`, and conditional compilation.
**Usage:** "#define SQUARE(x) ((x)*(x)) performs text substitution before compilation."
**Related:** macro, preprocessor, textual, substitution, #define, conditional

### macro CPP macro (CPP macro)
**Meaning:** Preprocessor macros in C/C++; provide textual substitution but lack hygiene, pattern matching, or Turing completeness.
**Usage:** "CPP macros are simple text substitution; they cannot capture or transform syntax."
**Related:** macro, C preprocessor, textual, substitution, #define, limitation

### macro Rust procedural (Rust procedural)
**Meaning:** Macros that run Rust code at compile time via the procedural macro API; full access to the syntax tree.
**Usage:** "A procedural macro `#[derive]` can generate an entire `impl` block from a struct definition."
**Related:** procedural macro, derive, syntax tree, compile-time, Rust, full power

### macro Lisp hygienic (Lisp hygienic)
**Meaning:** Lisp's macro system uses alpha-equivalence and capture-avoiding substitution to prevent variable capture.
**Usage:** "Lisp hygienic macros avoid capture by renaming bound variables uniquely."
**Related:** macro, Lisp, hygiene, capture, alpha-equivalence, substitution

### macro textbook (textbook)
**Meaning:** The classic textbook introduction to macros; covers text substitution, capture, and hygiene in detail.
**Usage:** "The Dragon Book chapter on macros explains text substitution and alpha-equivalence."
**Related:** textbook, macro, introduction, text substitution, alpha-equivalence, capture

### macro PL theory (PL theory)
**Meaning:** Macros in the context of programming language theory; studied for their formal semantics and impact on language design.
**Usage:** "PL theory analyzes macros as language extensions and their impact on type safety."
**Related:** macro, language design, formal semantics, type safety, PL theory, extension

### macro practical (practical)
**Meaning:** Real-world guidance on when and how to use macros effectively; avoids common pitfalls.
**Usage:** "Use macros for boilerplate reduction; avoid them for complex logic where functions suffice."
**Related:** macro, best practice, boilerplate, function, pitfall, guidance

### macro best practice (best practice)
**Meaning:** Recommended guidelines for writing maintainable and correct macros; balance power with readability.
**Usage:** "Keep macros simple; prefer functions for complex logic, macros for repetitive code generation."
**Related:** macro, practical, function, complex, readability, guideline

### macro hygiene paper (hygiene paper)
**Meaning:** The foundational academic paper on macro hygiene by Brian and Kathleen Donner; establishes the theory.
**Usage:** "The 1996 paper on macro hygiene defines the two-phase expansion model."
**Related:** macro, hygiene, theory, two-phase, academic, foundational

### macro system design (system design)
**Meaning:** The design of a programming language's macro system; trade-offs between power, safety, and implementability.
**Usage:** "Language designers balance hygienic vs non-hygienic, textual vs syntactic macro systems."
**Related:** macro, language design, hygienic, non-hygienic, trade-off, implementability

### macro evolution (evolution)
**Meaning:** How macro systems have evolved across language generations; from C preprocessor to Rust macros to Lisp.
**Usage:** "Macros evolved from C's textual substitution to Rust's hygienic procedural macros to Lisp's s-expression power."
**Related:** macro, history, C, Lisp, Rust, evolution, generation

### macro use case (use case)
**Meaning:** A practical scenario where a macro provides clear benefit; often boilerplate reduction or domain-specific syntax.
**Usage:** "A macro generates an HTML component's Rust struct, impl, and JSX from a single definition."
**Related:** macro, practical, boilerplate, code generation, domain-specific, syntax

### macro trade-off (trade-off)
**Meaning:** The balance between macro power (what they can do) and safety (what they prevent); central to language design.
**Usage:** "More powerful macros can generate more code but risk capture and harder debugging."
**Related:** macro, power, safety, hygiene, design, balance

### macro limitations (limitations)
**Meaning:** Known constraints of macro systems; e.g., C preprocessor lacks hygiene, Rust macros cannot access runtime values.
**Usage:** "CPP macros cannot capture variables; Rust procedural macros cannot run at runtime."
**Related:** macro, C, Rust, limitation, hygiene, runtime

### macro future (future)
**Meaning:** Emerging trends and research directions in macro systems; safer, more expressive, or more modular macro designs.
**Usage:** "Future macro systems may offer better error messages, modular expansion, or gradual hygiene."
**Related:** macro, research, evolution, safer, more expressive, modular
