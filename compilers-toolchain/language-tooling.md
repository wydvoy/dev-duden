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
