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
