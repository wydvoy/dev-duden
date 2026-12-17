### lexer (lexical analyzer)
**Meaning:** A program that converts source code text into a sequence of tokens based on language grammar rules.
**Usage:** "const tokens = lexer("let x = 1;");"
**Related:** parser, token, grammar

### parser (syntax analyzer)
**Meaning:** A component that analyzes token sequences against a grammar to produce a parse tree or AST.
**Usage:** "const ast = parser(tokens);"
**Related:** lexer, AST, grammar

### LL parser
**Meaning:** A top-down parser that reads input left-to-right and constructs a leftmost derivation, suitable for unambiguous grammars.
**Usage:** "parser = new LLParser(grammar);"
**Related:** top-down, LL(1), grammar

### LR parser
**Meaning:** A bottom-up parser that reads input left-to-right and reduces rightmost derivations, capable of handling larger grammar classes.
**Usage:** "parser = new LRParser(grammar);"
**Related:** bottom-up, LR(1), conflict resolution

### GLR parser
**Meaning:** A generalized LR parser that can handle ambiguous and context-free grammars by forking parse paths when conflicts arise.
**Usage:** "parser = new GLRParser(grammar);"
**Related:** generalized, ambiguous, context-free

### AST (abstract syntax tree)
**Meaning:** An abstract syntax tree representing the hierarchical syntactic structure of source code after parsing.
**Usage:** "ast = parse(source);"
**Related:** syntax tree, representation, hierarchical

### semantic analysis
**Meaning:** The process of checking source code for meaningful consistency, such as variable scoping, type rules, and context constraints.
**Usage:** "checkSemantics(ast);"
**Related:** type checking, scope, context

### type checking
**Meaning:** A phase of semantic analysis that verifies that operations use compatible types and that type rules are upheld.
**Usage:** "typeCheck(ast);"
**Related:** static typing, type safety, verify

### diagnostics
**Meaning:** Compiler-produced error and warning messages that help developers identify and fix problems in source code.
**Usage:** "reporter.error(node, "invalid type");"
**Related:** error messages, feedback, reporting

### error recovery
**Meaning:** Techniques that allow a parser to continue parsing after encountering errors, producing partial results or recovery tokens.
**Usage:** "recover(token);"
**Related:** resilience, partial parse, resumption

### token (lexical element)
**Meaning:** The smallest unit of meaning produced by a lexer, such as identifiers, keywords, literals, and operators.
**Usage:** "const tok = nextToken();"
**Related:** lexer, scanner, symbol

### grammar (formal grammar)
**Meaning:** A formal description of the syntax rules governing a language's valid token sequences and structure.
**Usage:** "grammar = BNF();"
**Related:** syntax, BNF, productions

### parse tree (concrete syntax tree)
**Meaning:** A concrete tree representing the full hierarchical structure of parsed input, keeping every grammar symbol including implicit ones.
**Usage:** "tree = parseTree(tokens);"
**Related:** AST, derivation, syntax tree

### token stream
**Meaning:** The ordered sequence of tokens produced by the lexer and consumed by the parser.
**Usage:** "parse the token stream lazily;"
**Related:** lexer, parser, streaming

### scanner (scannerless parsing)
**Meaning:** An alternative parsing style that consumes characters directly from the source without a separate lexer phase.
**Usage:** "we use scannerless parsing for the mini-language;"
**Related:** lexer, PEG, character-level

### recursive descent parser
**Meaning:** A hand-written top-down parser implemented as mutually recursive functions, one per grammar rule.
**Usage:** "the expression parser is recursive descent;"
**Related:** top-down, hand-written parser, PEG

### precedence climbing
**Meaning:** A parsing technique for expressions that respects operator precedence without enumerating productions per level.
**Usage:** "use precedence climbing for operator expressions;"
**Related:** operator precedence, expressions, Pratt parsing

### Pratt parser (top-down operator precedence)
**Meaning:** A parsing method that assigns binding powers to tokens to handle operators and precedences compactly.
**Usage:** "the expression grammar is a Pratt parser;"
**Related:** precedence climbing, binding power, expressions

### context-free grammar (CFG)
**Meaning:** A grammar whose production rules depend only on the symbol being expanded, not on surrounding context.
**Usage:** "most language grammars are context-free;"
**Related:** Chomsky, productions, non-terminal

### regular grammar
**Meaning:** The lowest class in the Chomsky hierarchy, describing token patterns recognized by finite automata.
**Usage:** "token patterns are regular grammars;"
**Related:** finite automaton, Chomsky hierarchy, regex

### Chomsky hierarchy
**Meaning:** The classification of grammars into regular, context-free, context-sensitive, and unrestricted classes by expressive power.
**Usage:** "C++ is not strictly in the Chomsky hierarchy;"
**Related:** grammar classes, context-free, unrestricted

### ambiguity
**Meaning:** A property of a grammar that admits more than one parse tree for the same input string.
**Usage:** "we resolved the dangling-else ambiguity;"
**Related:** dangling else, parse trees, conflict

### shift-reduce conflict
**Meaning:** A parser-table conflict between shifting the next token and reducing by a production, common in LR parsing.
**Usage:** "fix the shift-reduce conflict with precedence;"
**Related:** LR parser, reduce, operator precedence

### reduce-reduce conflict
**Meaning:** A parser-table conflict between two applicable reductions for the same prefix, usually fixed by splitting rules.
**Usage:** "the reduce-reduce conflict came from overlapping rules;"
**Related:** LR parser, productions, grammar refactor

### lookahead
**Meaning:** The number of input tokens a parser inspects ahead when choosing a production.
**Usage:** "LL(1) needs only one lookahead;"
**Related:** LL parser, k tokens, decision

### FIRST set
**Meaning:** The set of terminals that can begin strings derived from a grammar symbol, used in LL parsing decisions.
**Usage:** "build the FIRST sets for table construction;"
**Related:** LL parser, FOLLOW set, table-driven

### FOLLOW set
**Meaning:** The set of terminals that can appear immediately after a grammar symbol, used to choose productions in LL and LR parsing.
**Usage:** "compute FOLLOW sets before building the table;"
**Related:** FIRST set, LL parser, table-driven

### parser table
**Meaning:** A lookup structure that maps parser states and lookahead tokens to actions (shift, reduce, accept) in table-driven parsing.
**Usage:** "generate the parser table from the grammar;"
**Related:** LR parser, LALR, table-driven parsing

### LALR parser
**Meaning:** A canonical LR parser variant with merged states, offering most of LR's power with smaller tables.
**Usage:** "bison generates an LALR table;"
**Related:** LR parser, state merging, yacc/bison

### SLR parser
**Meaning:** A simple LR parser using global follow sets for reductions, the least powerful but smallest of the LR family.
**Usage:** "SLR is fine for this small grammar;"
**Related:** LR parser, follow sets, state machine

### Earley parser
**Meaning:** An algorithm that parses any context-free grammar in cubic time without precomputed tables.
**Usage:** "we use an Earley parser for the experimental grammar;"
**Related:** chart parsing, context-free, ambiguity

### PEG (parsing expression grammar)
**Meaning:** A grammar formalism with ordered choice and no separate lexer, parsed by recursive descent with memoization.
**Usage:** "the config language is defined as a PEG;"
**Related:** packrat parsing, ordered choice, recursive descent

### packrat parsing
**Meaning:** Memoized recursive descent parsing that guarantees linear time on PEG grammars.
**Usage:** "packrat parsing avoids re-expanding the same rule;"
**Related:** PEG, memoization, recursive descent

### tokenization
**Meaning:** The act of splitting raw source text into tokens, discarding whitespace and comments.
**Usage:** "tokenization happens before parsing;"
**Related:** lexer, whitespace, comments

### lexical error
**Meaning:** An error in the input that cannot be matched by any token pattern, such as an unterminated string.
**Usage:** "the lexer reported a lexical error on line 12;"
**Related:** lexer, diagnostics, unterminated literal

### symbol table
**Meaning:** A data structure mapping declared names to their scopes and attributes during semantic analysis.
**Usage:** "insert the identifier into the symbol table."
**Related:** scope, semantic analysis, identifier

### scope resolution
**Meaning:** Determining which declaration a name refers to based on lexical nesting and visibility rules.
**Usage:** "scope resolution happens during semantic analysis;"
**Related:** symbol table, lexical scope, shadowing

### name mangling
**Meaning:** Encoding language-level names into unique symbol names for overloading and namespaces at the object level.
**Usage:** "C++ name mangling encodes the parameter types."
**Related:** overloading, linkage, Itanium ABI

### parse error message
**Meaning:** A diagnostic produced when input violates the grammar, ideally pointing at the offending token.
**Usage:** "the parse error message pointed right at the stray comma;"
**Related:** diagnostics, error recovery, source location

### panic-mode recovery
**Meaning:** An error recovery strategy that skips tokens until a synchronizing token is found, then resumes parsing.
**Usage:** "the parser used panic-mode recovery after the missing semicolon;"
**Related:** error recovery, synchronization, diagnostics

### phrase-level recovery
**Meaning:** An error recovery strategy that corrects local mistakes, such as inserting a missing token or fixing a delimiter.
**Usage:** "phrase-level recovery inserts the missing closing brace;"
**Related:** error recovery, correction, token insertion

### production rule
**Meaning:** A grammar rule that expands a non-terminal into a sequence of terminals and non-terminals.
**Usage:** "each production rule maps to an AST node;"
**Related:** grammar, non-terminal, derivation

### non-terminal
**Meaning:** A grammar symbol that can be expanded by productions, representing syntactic categories.
**Usage:** "expression is a non-terminal in the grammar;"
**Related:** production rule, terminal, category

### terminal
**Meaning:** A grammar symbol that appears in the language itself, corresponding to tokens produced by the lexer.
**Usage:** "identifiers are terminals in the expression grammar;"
**Related:** token, production rule, leaf

### derivation
**Meaning:** A step-by-step application of grammar productions that generates a sentence of the language.
**Usage:** "the parser builds a leftmost derivation;"
**Related:** leftmost, rightmost, grammar

### abstract syntax (intermediate representation of syntax)
**Meaning:** The simplified syntactic view of code where implementation details like parentheses and punctuation are omitted.
**Usage:** "the abstract syntax keeps only the meaning-bearing nodes;"
**Related:** AST, CST, normalization

### source location (span)
**Meaning:** The file, line, and column range attached to syntax nodes to map results back to the original text.
**Usage:** "attach a source span to every AST node;"
**Related:** diagnostics, spans, source mapping

### preprocessor
**Meaning:** A program that transforms source text before parsing, handling directives like includes and macro expansion.
**Usage:** "the preprocessor expands the macros before parsing;"
**Related:** macro, include directive, token pasting

### macro expansion
**Meaning:** The textual substitution of macro invocations with their defined bodies before or during parsing.
**Usage:** "macro expansion can surprise you with parenthesization;"
**Related:** preprocessor, object-like macro, function-like macro

### compiler front end
**Meaning:** The portion of a compiler from source text through semantic analysis, producing a target-independent representation.
**Usage:** "the front end emits a typed AST;"
**Related:** lexer, parser, semantic analysis

### intermediate representation (IR)
**Meaning:** The internal code representation between front-end analysis and back-end code generation.
**Usage:** "lower the AST to a typed IR;"
**Related:** AST, codegen, lowering
