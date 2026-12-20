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
