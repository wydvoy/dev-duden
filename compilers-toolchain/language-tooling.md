# Language Tooling

Terms for editor and language tooling such as language servers, completion and formatters.

### code completion (autocomplete, IntelliSense)
**Meaning:** An editor feature that suggests identifiers, members, signatures and snippets as you type, based on semantic analysis of the code. IntelliSense is a common product name for it.
**Usage:** "Completion broke because the language server can't find the include paths."
**Related:** language server protocol (LSP), IDE, static analysis
**Plain:** Code completion is when a code editor suggests the rest of a word or command as you type, based on what fits there.
**Simple:** Like your phone keyboard suggesting the next word in a text message.

### Language Server Protocol (LSP)
**Meaning:** A JSON-RPC protocol between editors and language servers, so one server can provide completion, diagnostics, go-to-definition and refactorings to any editor that speaks LSP.
**Usage:** "We wrote one language server and got support in every editor that speaks LSP."
**Related:** code completion (autocomplete, IntelliSense), JSON-RPC, IDE
**Plain:** LSP is a shared way for code editors to get smart help, like suggestions and error checking, from a separate language helper program.
**Simple:** Like a standard phone charger port: one charger works with every phone that has it.

### clang-format
**Meaning:** A command-line formatter for C, C++, Objective-C, Java, JavaScript and protobuf that rewrites code layout according to a .clang-format style file. Usually run on save or in CI to stop style debates.
**Usage:** "Run clang-format before pushing; CI fails on any diff from the style file."
**Related:** Formatter, clang-tidy (C++ linter), Pre-commit
**Plain:** A tool that automatically tidies the spacing and layout of C and C++ code to match a team's agreed style.
**Simple:** Like an automatic paragraph formatter that makes every document in the office use the same margins and spacing.

### compilation database (compile_commands.json)
**Meaning:** A JSON file listing the exact compiler command, flags and working directory for each source file in a build. Language servers like clangd and tools like clang-tidy use it to understand code as the compiler sees it.
**Usage:** "Turn on CMAKE_EXPORT_COMPILE_COMMANDS so clangd stops showing bogus missing-include errors."
**Related:** Language Server Protocol (LSP), clang-tidy (C++ linter), include path (-I), CMake
**Plain:** A file that records exactly how each code file is built, so editors and checking tools understand the project correctly.
**Simple:** Like a recipe index listing exactly which oven setting each dish needs, so a helper can cook it the same way.

### go to definition (find references)
**Meaning:** Editor navigation that jumps from a symbol's use to its declaration or definition, and conversely lists every place it is used. Powered by language servers or indexers that resolve names semantically, not by text search.
**Usage:** "Go to definition lands in the interface; use go to implementation to reach the actual class."
**Related:** Language Server Protocol (LSP), name resolution (name lookup)
**Plain:** Editor features that jump from where something is used to where it's created, or list everywhere it is used.
**Simple:** Like clicking a name in an e-book to jump to where that character is introduced.

### syntax highlighting
**Meaning:** Coloring and styling source code by token kind, such as keywords, strings, comments and types, to make structure readable at a glance. Implemented with regex grammars, tree-sitter parsers or semantic tokens from a language server.
**Usage:** "Highlighting broke after the template literal, so the grammar doesn't handle nested backticks."
**Related:** tree-sitter (incremental parsing), lexer (lexical analyzer), Language Server Protocol (LSP)
**Plain:** Coloring different parts of code, like commands, text and notes, so it's easier to read.
**Simple:** Like using different highlighter colors for names, dates and places in your study notes.

### clang-tidy (C++ linter)
**Meaning:** A Clang-based linter for C and C++ with hundreds of checks for bugs, style, performance and modernization, many with automatic fixes. It reads the compilation database to analyze code with real build flags.
**Usage:** "clang-tidy flagged the use-after-move; enable modernize checks too so it suggests auto and nullptr."
**Related:** lint (linting, static analysis), clang-format, compilation database (compile_commands.json)
**Plain:** A tool that scans C and C++ code for likely bugs and outdated patterns, and can often fix them automatically.
**Simple:** Like a spellchecker for code that also suggests rewording old-fashioned sentences.

### automated refactoring (refactoring tool, rename symbol)
**Meaning:** Tooling that rewrites code across a project while preserving behavior, such as renaming a symbol everywhere, extracting a function or changing a signature, using semantic analysis rather than text replace.
**Usage:** "Use rename symbol instead of find-and-replace so it doesn't touch the unrelated field with the same name."
**Related:** refactoring (cleanup, improvement), Language Server Protocol (LSP), go to definition (find references)
**Plain:** Tools that safely change code across a whole project, like renaming something everywhere it's used, without breaking it.
**Simple:** Like updating a person's name in every contact list at once, without changing other people who share that name.

### clangd
**Meaning:** The LLVM project's language server for C and C++, which gives editors completion, navigation, diagnostics and refactoring using the real Clang front end. It needs a compilation database to know each file's flags; without one, it reports false errors.
**Usage:** "Export compile_commands.json, then clangd will stop flagging every include."
**Related:** Language Server Protocol, compilation database, Clang, clang-tidy
**Plain:** A helper that lets code editors truly understand C and C++ programs.
**Simple:** A tour guide who needs the city map first, or every street looks wrong.

### inlay hints
**Meaning:** Small annotations that an editor shows inside the code, such as inferred types or parameter names, without changing the file. They come from the language server.
**Usage:** "Turn on inlay hints, then you can see which type the chain infers at each step."
**Related:** Language Server Protocol, type inference, code completion, named arguments
**Plain:** Small grey notes in the editor that explain the code but aren't part of it.
**Simple:** Subtitles on a film: helpful on screen, yet not in the actors' script.

### code action (quick fix)
**Meaning:** An automatic edit that an editor offers at the cursor, such as adding a missing import, applying a compiler's suggestion or extracting a function. In the Language Server Protocol, the server computes the list.
**Usage:** "Use the code action to fill in the missing match arms instead of typing them."
**Related:** Language Server Protocol, automated refactoring, diagnostics, lint
**Plain:** A ready-made fix or change that the editor offers with one click.
**Simple:** A mechanic who not only names the fault but is already holding the right part.

### include-what-you-use (IWYU)
**Meaning:** A Clang-based tool, and the rule behind it, that every C or C++ file should directly include the headers for what it uses, and nothing else. Relying on indirect includes breaks when some other header is cleaned up.
**Usage:** "That build break is a missing include-what-you-use fix: vector only came in through another header."
**Related:** include path, forward declaration, transitive dependency, incremental build
**Plain:** A rule that each file must name exactly what it needs, not rely on others bringing it along.
**Simple:** Bring your own umbrella rather than hoping a friend always has one.

### mypy and Pyright
**Meaning:** Two widely used static type checkers for Python, which read type annotations and report mismatches without running the code. Python itself ignores the annotations; Pyright, from Microsoft, also powers editor features, and the two can disagree on edge cases.
**Usage:** "Run Pyright in CI, since the annotations are worthless if nothing checks them."
**Related:** type annotation, gradual typing, typing.Protocol, static typing
**Plain:** Tools that check whether the notes about data kinds in Python code add up.
**Simple:** A proofreader who compares the labels on the boxes with the packing list, without opening them.

### Ruff
**Meaning:** A very fast Python linter and formatter written in Rust that replaces tools such as Flake8, isort and Black for many projects. It can fix many findings automatically and is configured in pyproject.toml.
**Usage:** "Add Ruff as a pre-commit hook; it checks the whole repo in under a second."
**Related:** lint, uv, pyproject.toml, Formatter
**Plain:** A fast tool that finds common mistakes in Python code and tidies its layout.
**Simple:** A dishwasher that finishes before you have put the towel down.

### Oxc (Oxlint, Oxfmt)
**Meaning:** A collection of JavaScript and TypeScript tools written in Rust, including a parser, transformer, minifier, the linter Oxlint and the formatter Oxfmt. Rolldown and Vite 8 build on it, and Oxlint is often run instead of or before ESLint for speed.
**Usage:** "Let Oxlint run first in CI, so obvious mistakes fail within seconds."
**Related:** Rolldown, ESLint, Biome, parser
**Plain:** A set of very fast tools for checking and converting website code.
**Simple:** A kitchen where vegetables are washed and cut once, then every station from salad to soup uses them.

### Biome
**Meaning:** A single Rust-based tool that formats and lints JavaScript, TypeScript, JSON and CSS, meant to replace a separate Prettier and ESLint setup. One configuration file avoids conflicts between the two, but ESLint's plugin ecosystem is larger.
**Usage:** "Biome replaced four dev dependencies and two configs, but we lost one custom ESLint plugin."
**Related:** ESLint, Prettier, Oxc, lint
**Plain:** One tool that both tidies website code and checks it for mistakes.
**Simple:** Shampoo and conditioner in one bottle.

### gofmt and go vet
**Meaning:** Go's standard formatter and its built-in checker. gofmt has practically no style options, so Go code looks the same everywhere; go vet reports suspicious constructs such as wrong Printf arguments, and part of it runs automatically with go test.
**Usage:** "CI fails because the file isn't gofmt formatted; just turn on format on save."
**Related:** Formatter, lint, Go, struct tag
**Plain:** Two tools that come with Go: one tidies the code, the other looks for likely mistakes.
**Simple:** School uniforms: nobody argues about clothes, so everyone gets on with the lesson.

### Clippy and rustfmt
**Meaning:** Rust's official linter and formatter, run with cargo clippy and cargo fmt. Clippy groups hundreds of lints by category, from likely bugs to style, and often suggests a simpler, more idiomatic form.
**Usage:** "Clippy says this clone is unnecessary, and it's right."
**Related:** lint, Formatter, Cargo, rustup
**Plain:** Two helpers for Rust: one suggests better code, the other tidies how it looks.
**Simple:** A driving instructor who comments on every gear change, plus a valet who parks the car straight.

### rustup
**Meaning:** The installer and version manager for Rust toolchains, which switches between stable, beta and nightly and adds cross-compilation targets and components. A rust-toolchain.toml file pins the version per project.
**Usage:** "Run rustup target add for ARM before you cross-compile."
**Related:** toolchain, Cargo, reproducible toolchain pinning, cross-compilation
**Plain:** The tool that installs Rust and keeps the right version ready for each project.
**Simple:** A wardrobe manager who hands each actor the right costume for tonight's play.

### tsc (TypeScript compiler)
**Meaning:** The official TypeScript compiler, which checks types and emits JavaScript and declaration files. Many projects let a bundler do the conversion and run tsc --noEmit only for checking. TypeScript 7, released in July 2026, is a native port to Go that is often around ten times faster.
**Usage:** "The bundler doesn't check types, so keep tsc --noEmit in the pipeline."
**Related:** TypeScript, tsconfig.json, type stripping, transpiler
**Plain:** The official tool that checks TypeScript code and turns it into JavaScript.
**Simple:** An editor who both corrects the manuscript and sends it to print, though many only hire them for corrections.

### type stripping (erasable syntax)
**Meaning:** Running TypeScript by simply removing the type annotations, without checking them, as Node.js can do directly. It works only for syntax that disappears completely; enums and parameter properties generate code, so the erasableSyntaxOnly option forbids them.
**Usage:** "Replace the enum with a const object, and Node can run the script with type stripping."
**Related:** tsc, type erasure, TypeScript, Deno / Bun
**Plain:** Running TypeScript by ignoring its extra notes, without checking whether they are right.
**Simple:** Peeling the price tags off before using the plates: nobody checks whether the prices were correct.

### Roslyn
**Meaning:** The open-source .NET compiler platform for C# and Visual Basic, which exposes its syntax trees and semantic analysis as an API. Analyzers, code fixes and source generators are built on it.
**Usage:** "Write a Roslyn analyzer that flags DateTime.Now, instead of repeating it in every review."
**Related:** source generator, AST, C#, diagnostics
**Plain:** Microsoft's tool for building C# programs, which other tools can also ask questions about the code.
**Simple:** A judge who not only gives verdicts but lets you read the full reasoning.

### linter (static code checker)
**Meaning:** A tool that reads source code without running it and reports likely bugs, suspicious constructs and style violations by rule. Compared with the compiler, it enforces team conventions and catches legal but risky code.
**Usage:** "The linter flags that unused promise, fix it before you open the review."
**Related:** static analysis, formatter, autofix, compiler warning
**Plain:** It is an automatic proofreader for code that points out probable mistakes and untidy habits.
**Simple:** A spell checker underlines questionable words while you write, before anyone else reads the letter.

### formatter (code formatter)
**Meaning:** A tool that parses code and prints it again in a consistent layout, handling indentation, line breaks and spacing. It changes appearance, not behavior, and ends style debates in reviews.
**Usage:** "Run the formatter before committing so the diff only shows real changes."
**Related:** linter, abstract syntax tree, pre-commit hook, Prettier
**Plain:** It tidies the layout of code automatically so that everyone's files look alike.
**Simple:** A machine that irons every shirt the same way, no matter who washed it.

### static analysis (static analyzer)
**Meaning:** Examining source or compiled code without executing it to find bugs, security flaws or violated rules. Analyzers reason over syntax, data flow and paths, and must trade missed problems against false alarms.
**Usage:** "Static analysis found a path where we use the pointer after freeing it."
**Related:** data-flow analysis, linter, false positive, abstract interpretation
**Plain:** A tool studies the code on paper, so to speak, and warns about problems before the program is ever run.
**Simple:** An inspector checks the building plans for a missing emergency exit before anything is built.

### taint analysis
**Meaning:** Tracking data from untrusted sources, such as request input, through a program to see whether it reaches a dangerous operation without being sanitized. It can be done statically or while running.
**Usage:** "Taint analysis traced the query parameter straight into the SQL string."
**Related:** data flow, static analysis, sanitizer function, SQL injection
**Plain:** It marks data from outsiders and follows where it goes, warning if it lands somewhere sensitive without being cleaned.
**Simple:** Dye added to water at one pipe shows whether it ever reaches the drinking tap without passing the filter.

### IDE (integrated development environment)
**Meaning:** An application that combines a code editor with building, debugging and code understanding such as completion and refactoring. It gets much of that knowledge from compiler front ends or language servers and drives the toolchain for you.
**Usage:** "It builds in the IDE but not on the command line, compare which compiler each one picks up."
**Related:** language server, debugger, build system, toolchain
**Plain:** It is one program with everything for writing software: typing the code, checking it, building it and finding mistakes.
**Simple:** A fully fitted workbench with the tools mounted around it, instead of fetching each one from a different room.

### language server
**Meaning:** A background process that analyzes a codebase and answers editor requests such as completion, go to definition and diagnostics, usually over the Language Server Protocol. It reuses compiler techniques and updates incrementally as you type.
**Usage:** "Restart the language server, it's still reporting errors from the old branch."
**Related:** Language Server Protocol, incremental parsing, rust-analyzer, gopls
**Plain:** A helper program that understands your code and feeds suggestions and error marks to whatever editor you use.
**Simple:** One expert on call for many different offices: each editor phones in the same kind of questions.

### semantic highlighting
**Meaning:** Coloring source code using what the compiler front end or language server knows about each name, so parameters, fields, types and mutable variables can look different even when their text patterns are identical.
**Usage:** "Semantic highlighting shows that's a field, not a local, which explains the weird value."
**Related:** language server, syntax highlighting, name resolution, symbol table
**Plain:** The editor colors words according to what they actually mean in the program, not just how they are spelled.
**Simple:** A script where every character's name has its own color, even if two of them are both called Alex.

### ESLint
**Meaning:** A configurable, plugin-based linter for JavaScript that also handles TypeScript through additional tooling. It walks the syntax tree and applies rules that can report problems and often fix them automatically.
**Usage:** "ESLint complains about the missing dependency in that hook, don't just disable the rule."
**Related:** linter, abstract syntax tree, autofix, Prettier
**Plain:** A popular checker for JavaScript code that warns about likely mistakes according to rules you choose.
**Simple:** A driving instructor with an adjustable checklist who speaks up whenever you break one of the rules you agreed on.

### Prettier
**Meaning:** An opinionated code formatter for JavaScript, TypeScript, CSS, HTML, Markdown and related formats. It parses the file and reprints it with few options, so teams get one style with little configuration.
**Usage:** "Let Prettier own the formatting and turn off the style rules in the linter."
**Related:** formatter, ESLint, abstract syntax tree, pre-commit hook
**Plain:** It automatically rewrites the layout of web code into one standard look.
**Simple:** A school uniform for code: few choices, and everyone stops arguing about what to wear.

### rust-analyzer
**Meaning:** The language server for Rust, providing completion, type hints, navigation, refactorings and diagnostics in editors. It has its own incremental front end and can run cargo check for full compiler errors.
**Usage:** "rust-analyzer shows the inferred type inline, so you don't need to guess what that chain returns."
**Related:** language server, Language Server Protocol, cargo, incremental compilation
**Plain:** The helper that makes code editors understand Rust, with suggestions and hints as you type.
**Simple:** A knowledgeable passenger who reads the road signs aloud while you drive, before you miss a turn.

### gopls
**Meaning:** The official language server for Go, maintained by the Go team. It provides completion, navigation, refactoring, formatting and diagnostics to any editor that speaks the Language Server Protocol.
**Usage:** "If the imports stop being added automatically, check the gopls log."
**Related:** language server, Language Server Protocol, gofmt, go vet
**Plain:** The standard background helper that gives code editors knowledge about Go programs.
**Simple:** The manufacturer's own service assistant, which any brand of dashboard can talk to.

### ccls and cquery
**Meaning:** Language servers for C, C++ and Objective-C built on Clang that index a whole project for navigation and completion. cquery is no longer maintained, ccls grew out of it, and many teams now use clangd.
**Usage:** "Your editor config still points at cquery, move it to ccls or clangd."
**Related:** language server, clangd, Clang, compilation database
**Plain:** Older helper programs that let code editors jump around and complete code in C and C++ projects.
**Simple:** Two earlier editions of a road atlas: one is out of print, and many drivers have switched to a newer brand.

### Cppcheck
**Meaning:** An open source static analyzer for C and C++ that looks for bugs such as out-of-bounds access, leaks and uninitialized variables, aiming for few false alarms. It runs without compiling the project.
**Usage:** "Cppcheck caught a leak on the error path that the compiler never mentioned."
**Related:** static analysis, memory leak, false positive, clang-tidy
**Plain:** A free tool that reads C and C++ code and points out likely programming mistakes.
**Simple:** A second pair of eyes reading a contract for traps after the first reader only checked the grammar.

### SonarQube
**Meaning:** A server-based platform that collects code quality and security findings, coverage and duplication across languages. CI runs a scan, and quality gates can block a change that doesn't meet set thresholds.
**Usage:** "The pipeline is red because SonarQube's quality gate failed on new code coverage."
**Related:** static analysis, quality gate, code coverage, continuous integration
**Plain:** A central dashboard that checks a team's code and tracks its problems over time.
**Simple:** A health record that keeps every checkup result and warns when a value moves past the agreed limit.

### Coverity and CodeQL
**Meaning:** Deeper static analysis tools that follow data and control flow across functions. Coverity is a commercial analyzer for defects, and CodeQL turns code into a database that you query for patterns, including vulnerabilities.
**Usage:** "Write a CodeQL query for that bug and see whether it exists anywhere else."
**Related:** static analysis, taint analysis, data-flow analysis, SAST
**Plain:** Tools that trace how information moves through large programs to find bugs and security holes that simple checks miss.
**Simple:** A detective who follows a clue from room to room instead of only glancing into each one.

### Semgrep
**Meaning:** A static analysis tool whose rules look like the code they match, with placeholders for variable parts. It parses code into syntax trees, so matches ignore formatting, and it supports many languages.
**Usage:** "A ten-line Semgrep rule now blocks that unsafe call in every repo."
**Related:** AST matcher, static analysis, linter, taint analysis
**Plain:** A search tool that finds risky code by example, understanding its structure rather than just its spelling.
**Simple:** Showing a picture of the kind of chair you want found, so the color of the cushion doesn't matter.

### MISRA C
**Meaning:** A set of coding guidelines for C in safety-related and embedded software that restricts error-prone, undefined or implementation-dependent constructs. Analyzers check most rules, and justified deviations are documented.
**Usage:** "MISRA C flags the implicit conversion, so either fix it or file a deviation."
**Related:** static analysis, undefined behavior, functional safety, coding standard
**Plain:** A strict rule list for writing C code in things like cars or medical devices, where mistakes can hurt people.
**Simple:** Pilots follow a checklist that forbids shortcuts which might be harmless on a bicycle.

### false positive (static analysis)
**Meaning:** A report from an analyzer about a problem that can't actually occur, often because the tool had to approximate values or paths. Too many of them lead people to ignore or disable the checks.
**Usage:** "It's a false positive, that branch can't be null, but add an assert so the analyzer knows too."
**Related:** static analysis, lint suppression, path sensitivity, false negative
**Plain:** The tool warns about a mistake that isn't there.
**Simple:** A smoke alarm that goes off because of toast. Annoying enough, and someone will take out the battery.

### lint suppression (NOLINT, noqa)
**Meaning:** A comment or setting that silences a specific diagnostic at a line, file or project level, such as NOLINT for clang-tidy or noqa for Python linters. Naming the rule and the reason keeps it from hiding other problems.
**Usage:** "Don't use a bare noqa, name the rule and say why it doesn't apply here."
**Related:** linter, false positive, lint baseline, compiler warning
**Plain:** A note in the code telling the checking tool to stay quiet about one particular thing.
**Simple:** A sticker on a fire door saying it may stay open during deliveries, naming who decided and why.

### lint baseline
**Meaning:** A recorded list of existing findings that the linter ignores, so only newly introduced problems fail the build. It lets a team adopt strict rules on old code and shrink the list over time.
**Usage:** "Generate a baseline now and we'll burn down the old warnings module by module."
**Related:** linter, lint suppression, continuous integration, technical debt
**Plain:** The tool remembers the old problems and only complains about new ones.
**Simple:** When renting a flat you note the existing scratches, so only fresh damage counts against you.

### autofix (linter autofix)
**Meaning:** A linter or analyzer feature that rewrites code to resolve a reported problem. Safe fixes keep behavior, while riskier suggestions need a person to review them before they are applied.
**Usage:** "Run autofix for the import order, but read the diff before accepting the rest."
**Related:** linter, codemod, formatter, abstract syntax tree
**Plain:** The checking tool doesn't just point out a problem, it corrects it for you.
**Simple:** A phone that fixes an obvious typo by itself, though you still want to glance over names it changes.

### codemod (jscodeshift)
**Meaning:** A script that applies a systematic source change across many files by transforming syntax trees rather than raw text, typically for API migrations. jscodeshift is a common toolkit for JavaScript and TypeScript.
**Usage:** "Write a codemod for the renamed prop, I'm not editing four hundred call sites by hand."
**Related:** abstract syntax tree, refactoring, AST matcher, ts-morph and recast
**Plain:** A small program that makes the same kind of edit everywhere in a large codebase, understanding the code while it does.
**Simple:** Changing every "Mr. Lee" to "Dr. Lee" in a thousand letters, without touching the street named Lee.

### AST matcher
**Meaning:** A pattern that selects nodes in a syntax tree by their kind, properties and relationships, such as every call to a function with a literal argument. Clang offers a matcher library used by clang-tidy checks.
**Usage:** "Write an AST matcher for calls to strcpy, grep keeps hitting the comments."
**Related:** abstract syntax tree, clang-tidy, codemod, visitor pattern
**Plain:** A precise search that looks for code by its structure instead of by its letters.
**Simple:** Asking for every house with a red door next to a garage, rather than searching for the word "red".

### ts-morph and recast
**Meaning:** JavaScript libraries for changing source code through its syntax tree. ts-morph wraps the TypeScript compiler API, including type information, and recast reprints modified trees while preserving the original formatting of untouched parts.
**Usage:** "Use ts-morph if the rewrite depends on types, otherwise recast keeps the diff tiny."
**Related:** codemod, abstract syntax tree, TypeScript compiler API, jscodeshift
**Plain:** Two toolkits that let a program edit JavaScript or TypeScript code in a careful, structured way.
**Simple:** One is an editor who knows what every word refers to, the other changes a sentence and leaves your handwriting elsewhere untouched.

### declaration file (.d.ts)
**Meaning:** A TypeScript file containing only type declarations that describe the shape of JavaScript code or compiled modules. The compiler uses it for checking and editor help, and it produces no runtime code.
**Usage:** "The package ships no types, so add a small .d.ts for the two functions we use."
**Related:** TypeScript, type annotation, tsconfig.json, header file
**Plain:** A description sheet saying what a piece of JavaScript offers and what kinds of data it expects.
**Simple:** A menu lists the dishes and what's in them, without containing any food.

### tsconfig.json
**Meaning:** The configuration file of a TypeScript project, setting which files are included and how tsc checks and emits them, such as target, module settings and strictness. Other tools and editors read it too.
**Usage:** "The editor shows errors the build doesn't, check that both read the same tsconfig.json."
**Related:** TypeScript, strict mode, compiler options, declaration file
**Plain:** The settings file that tells the TypeScript translator what to check and what to produce.
**Simple:** The dial settings written on a washing machine's program card: same laundry, different results depending on the card.

### strict mode (TypeScript strict)
**Meaning:** The strict option in tsconfig.json, which turns on a group of stricter type checks such as strict null checks and rejecting implicit any. It finds more bugs and takes effort to adopt in an existing codebase.
**Usage:** "Turning on strict surfaced three hundred errors, so we're migrating folder by folder."
**Related:** tsconfig.json, null safety, gradual typing, type annotation
**Plain:** A single switch that makes TypeScript much pickier about possible mistakes.
**Simple:** A piano teacher who used to let small slips pass now stops you at every wrong note.

### isolatedModules
**Meaning:** A TypeScript compiler option that reports constructs which can't be translated correctly one file at a time. It matters when a faster tool such as esbuild or Babel strips types without seeing the whole program.
**Usage:** "isolatedModules wants export type there, the bundler can't tell it's only a type."
**Related:** tsconfig.json, transpiler, translation unit, esbuild
**Plain:** A setting that makes sure every file can be converted on its own, without reading the others.
**Simple:** Each page of instructions must make sense alone, because different helpers each get only one page.

### source generator (C# source generator)
**Meaning:** A compiler component in the C# toolchain that inspects the code being compiled and adds new source files to the same compilation. It can't modify existing code and is often used to replace runtime reflection.
**Usage:** "Switch the serializer to the source generator so it survives trimming."
**Related:** Roslyn, code generation, reflection, annotation processor
**Plain:** While the program is being built, a plugin writes extra code for you so nobody has to type the repetitive parts.
**Simple:** A form service reads your application and attaches the extra pages it requires, without editing what you wrote.

### annotation processor (Java)
**Meaning:** A plugin that javac runs during compilation to inspect annotated elements and generate new source, class or resource files, or report errors. Libraries use it to avoid hand-written boilerplate and reflection.
**Usage:** "The mapper class is missing because the annotation processor didn't run in the IDE build."
**Related:** javac, code generation, annotation, source generator
**Plain:** A helper that reads special labels in Java code during the build and creates the matching extra code.
**Simple:** Color tags on laundry tell the assistant which extra care card to print for each item.

### compiler plugin
**Meaning:** Code loaded into a compiler through an extension interface to add diagnostics, transform the program or generate code, without forking the compiler. Plugin APIs are often tied to particular compiler versions.
**Usage:** "The upgrade broke our compiler plugin, the internal API it uses changed."
**Related:** compiler pass, code generation, intermediate representation, annotation processor
**Plain:** An add-on that gives the compiler an extra job while it translates your program.
**Simple:** A clip-on attachment for a kitchen mixer adds a new function without building a new mixer.

### Doxygen (documentation generator)
**Meaning:** A tool that extracts specially formatted comments and declarations from source code and produces reference documentation, with cross links and optional diagrams. It is common in C and C++ projects.
**Usage:** "Add a Doxygen comment to the public header so it shows up in the API docs."
**Related:** documentation comment, header file, API reference, javadoc
**Plain:** It turns the notes programmers write inside their code into browsable manual pages.
**Simple:** Captions written on the back of photos are collected into a printed album with an index.

### ctags
**Meaning:** A program that scans source files and writes an index of definitions with their locations, which editors use to jump to a function or type. It is lightweight and needs no build, but knows little about meaning.
**Usage:** "Regenerate the ctags file, the jump still goes to where the function used to be."
**Related:** symbol table, language server, code navigation, Universal Ctags
**Plain:** It makes a list of where everything is defined in the code so an editor can take you straight there.
**Simple:** The index at the back of a cookbook says which page each dish is on, without knowing how to cook.

### pre-commit hook
**Meaning:** A script Git runs before creating a commit, commonly used to format and lint the staged files and abort on failures. It can be skipped locally, so CI should repeat the checks.
**Usage:** "The pre-commit hook reformatted two files, stage them and commit again."
**Related:** Git hooks, linter, formatter, continuous integration
**Plain:** An automatic check that runs just before you save a change to the project history.
**Simple:** A quick look in the mirror before leaving the house: easy to skip, but it catches the obvious.

### cyclomatic complexity
**Meaning:** A metric counting the linearly independent paths through a function's control-flow graph, roughly one plus the number of decision points. Analyzers flag high values as code that is harder to test and understand.
**Usage:** "The linter caps cyclomatic complexity, so split that parser function by token type."
**Related:** control-flow graph, code coverage, refactoring, linter
**Plain:** A score for how many different routes a piece of code can take. A higher number means more cases to think about.
**Simple:** A walk with one fork is easy to describe. A maze with twenty takes far longer to check completely.

### REPL (interactive shell)
**Meaning:** A read-eval-print loop that reads one piece of code, compiles or interprets it, runs it and shows the result, keeping definitions between inputs. Compiled languages may implement it with incremental or JIT compilation.
**Usage:** "Try the expression in the REPL before you put it in the module."
**Related:** interpreter, just-in-time compilation, incremental compilation, playground
**Plain:** A window where you type a line of code and immediately see what it does.
**Simple:** A pocket calculator answers each entry right away and remembers what you stored a moment ago.

### playground (online compiler)
**Meaning:** A web page that compiles or runs code snippets on a server or in the browser, often with a choice of compiler versions and options. Developers use it to test ideas and share reproductions.
**Usage:** "Here's a playground link that triggers the type error in twelve lines."
**Related:** REPL, Compiler Explorer, minimal reproducible example, sandbox
**Plain:** A website where you can try out code without installing anything and send it to others.
**Simple:** A demo piano in a shop lets anyone try a tune without buying or carrying one home.

### objdump
**Meaning:** A GNU Binutils and LLVM tool that displays information from object files and executables, including section headers, symbols, relocations and disassembly. Developers use it to see what the compiler and linker produced.
**Usage:** "Run objdump -d on the object file and check whether that call really got inlined."
**Related:** disassembler, readelf, binutils, object file
**Plain:** It opens a compiled file and shows what is inside, including the machine instructions in readable form.
**Simple:** An X-ray of a sealed package shows how it was packed without changing anything inside.

### readelf
**Meaning:** A GNU Binutils tool, also provided by LLVM, that prints the structure of ELF files: headers, sections, segments, symbols, relocations and dynamic entries. It is common when debugging linking and loading on Linux.
**Usage:** "Use readelf -d and see which shared libraries the binary says it needs."
**Related:** ELF, objdump, dynamic linker, symbol table
**Plain:** A tool that lists the internal table of contents of a Linux program file.
**Simple:** Reading the packing slip of a crate to learn what's inside and what else it expects to be delivered.

### otool
**Meaning:** A command-line tool in Apple's developer tools that displays parts of Mach-O files, such as headers, load commands, linked libraries and disassembly.
**Usage:** "otool -L shows the app still points at a library path on your machine."
**Related:** Mach-O, install_name_tool, dynamic library, objdump
**Plain:** A tool that shows what is inside Mac and iPhone program files.
**Simple:** Opening the hood of a car to see which parts it relies on, without replacing any.

### dumpbin
**Meaning:** A tool shipped with Microsoft's C++ build tools that shows headers, sections, symbols, imports and exports of object files, libraries, executables and DLLs.
**Usage:** "Check with dumpbin /exports whether the DLL actually exports that function."
**Related:** PE format, DLL, import address table, linker
**Plain:** A Windows tool that reveals what a compiled program file contains and what it offers to others.
**Simple:** Checking the directory board in a building lobby to see which offices are actually in there.

### c++filt (demangler)
**Meaning:** A command-line tool that converts mangled C++ symbol names, such as those in linker errors or disassembly, back into readable declarations with namespaces and parameter types.
**Usage:** "Pipe the linker output through c++filt before we guess which overload is missing."
**Related:** name mangling, symbol, linker error, binutils
**Plain:** Compilers scramble function names into codes, and this turns them back into something people can read.
**Simple:** Typing a parcel tracking code into a site to get back who it's from and what it is.

### strings command
**Meaning:** A utility that prints sequences of printable characters found in any file, including binaries. It gives a quick look at embedded messages, paths and version text, and can expose secrets that were compiled in.
**Usage:** "Run strings on the release build and make sure no internal paths are left in it."
**Related:** string literal, binutils, stripping symbols, reverse engineering
**Plain:** It pulls all the readable text out of a file that otherwise looks like gibberish.
**Simple:** Shaking out an old coat and reading every scrap of paper that falls from the pockets.

### size command (section sizes)
**Meaning:** A binutils and LLVM utility that reports how many bytes the code, initialized data and zero-initialized data of an object file or executable occupy. It is a quick check for embedded memory budgets.
**Usage:** "Run size before and after, I want to know whether the flash or the RAM grew."
**Related:** .text section, .data .bss and .rodata, binutils, code size
**Plain:** It tells you how big the different parts of a compiled program are.
**Simple:** Weighing each suitcase separately to see which one pushed you over the limit.

### Bloaty
**Meaning:** A size profiler for binaries that attributes bytes to sections, symbols, source files and other categories, and can compare two builds. It helps find why a program grew.
**Usage:** "Bloaty says the growth is mostly template instantiations from the logging header."
**Related:** code size, size command, monomorphization, debug symbols
**Plain:** A tool that shows what is taking up room inside a compiled program.
**Simple:** A phone's storage screen that shows which apps and files are eating your space.

### hyperfine (command benchmark)
**Meaning:** A command-line benchmarking tool that runs commands many times and reports statistics, with warmup runs and preparation steps. Developers use it to compare build times, compiler flags or tool versions.
**Usage:** "Use hyperfine with a clean step before each run, so we compare full builds fairly."
**Related:** benchmarking, build time, warmup, incremental build
**Plain:** It times a command repeatedly and tells you which of two ways is faster and by how much.
**Simple:** Instead of timing your commute once, you time both routes many times and compare the averages.

### cargo expand (macro expansion view)
**Meaning:** A cargo subcommand, installed separately, that prints Rust code after macros and derives have been expanded. It shows what a macro generated when errors point into invisible code.
**Usage:** "Use cargo expand on that module and look at what the derive actually wrote."
**Related:** procedural macro, macro expansion, preprocessed output, cargo
**Plain:** It shows your Rust code with all the automatic shortcuts written out in full.
**Simple:** Unfolding a zip-up bag to see everything that was packed into that small shape.

### binutils (GNU Binutils)
**Meaning:** The GNU collection of tools for object files and executables, including the assembler as, the linker ld, ar, nm, objdump, readelf and strip. Compiler toolchains such as GCC builds commonly rely on it.
**Usage:** "The cross toolchain needs its own binutils, the host assembler can't emit that architecture."
**Related:** assembler, linker, GCC, objdump
**Plain:** A bundle of behind-the-scenes tools that assemble, join and inspect compiled programs.
**Simple:** A standard tool roll that comes along with the main machine: glue, clamps and a magnifying glass.
