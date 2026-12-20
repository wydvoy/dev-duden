### lexer (lexical analyzer)
**Meaning:** A program that converts source code text into a sequence of tokens based on language grammar rules.
**Usage:** "const tokens = lexer("let x = 1;");"
**Related:** parser, token, grammar
**Plain:** A lexer reads code and breaks it into meaningful pieces called tokens, following the rules of the programming language.
**Simple:** The lexer takes your code and cuts it into small labeled parts, like splitting a sentence into words and punctuation.

### parser (syntax analyzer)
**Meaning:** A component that analyzes token sequences against a grammar to produce a parse tree or AST.
**Usage:** "const ast = parser(tokens);"
**Related:** lexer, AST, grammar
**Plain:** A parser checks whether code tokens appear in an order the language's rules allow. It builds a tree-like structure showing how the code is organized.
**Simple:** The parser gets tokens for 1 + 2 * 3. Following the language's rules, it builds a tree where 2 * 3 sits under the +.

### LL parser
**Meaning:** A top-down parser that reads input left-to-right and constructs a leftmost derivation, suitable for unambiguous grammars.
**Usage:** "parser = new LLParser(grammar);"
**Related:** top-down, LL(1), grammar
**Plain:** An LL parser reads input left to right and builds its structure from the top down, starting with the whole program and splitting it into parts. It suits rules that allow only one reading.
**Simple:** To read 1 + 2, the parser starts with the goal 'an expression', then matches 1, +, and 2 from left to right.

### LR parser
**Meaning:** A bottom-up parser that reads input left-to-right and reduces rightmost derivations, capable of handling larger grammar classes.
**Usage:** "parser = new LRParser(grammar);"
**Related:** bottom-up, LR(1), conflict resolution
**Plain:** An LR parser reads input left to right, collecting pieces and combining them into larger structures from the bottom up. It can handle a wider range of language rules than LL parsers.
**Simple:** For 1 + 2, the parser reads 1, then +, then 2, and combines them into one sum after seeing all three.

### GLR parser
**Meaning:** A generalized LR parser that can handle ambiguous and context-free grammars by forking parse paths when conflicts arise.
**Usage:** "parser = new GLRParser(grammar);"
**Related:** generalized, ambiguous, context-free
**Plain:** A GLR parser handles confusing rules by splitting into several parse attempts whenever more than one choice fits. It follows all of them, drops those that fail, and can report several valid readings.
**Simple:** Code 'a * b;' could mean multiply or declare a variable. The parser follows both paths and drops one if later code contradicts it.

### AST (abstract syntax tree)
**Meaning:** An abstract syntax tree representing the hierarchical syntactic structure of source code after parsing.
**Usage:** "ast = parse(source);"
**Related:** syntax tree, representation, hierarchical
**Plain:** A compiler breaks down code into a tree structure showing how parts connect. Each branch represents a code element and its relationships.
**Simple:** Imagine a recipe written as a list. The AST turns it into a tree where each step and ingredient is a branch connected to the main dish.

### semantic analysis
**Meaning:** The process of checking source code for meaningful consistency, such as variable scoping, type rules, and context constraints.
**Usage:** "checkSemantics(ast);"
**Related:** type checking, scope, context
**Plain:** Semantic analysis checks whether code makes sense in context, such as whether every variable was declared and whether types match, even when the spelling and order are valid.
**Simple:** You use a variable named total without ever creating it. The compiler checks meaning, finds no such variable, and reports an error.

### type checking
**Meaning:** A phase of semantic analysis that verifies that operations use compatible types and that type rules are upheld.
**Usage:** "typeCheck(ast);"
**Related:** static typing, type safety, verify
**Plain:** Type checking ensures that operations in code use compatible data types, catching errors before the program runs.
**Simple:** You try to add a word to a number. The compiler stops you and says, 'These don't mix.'

### diagnostics
**Meaning:** Compiler-produced error and warning messages that help developers identify and fix problems in source code.
**Usage:** "reporter.error(node, "invalid type");"
**Related:** error messages, feedback, reporting
**Plain:** Diagnostics are the error and warning messages a compiler prints to point out problems in code, so developers can find and fix them.
**Simple:** You misspell a variable name in your code. The compiler prints a message with the line number saying the name is unknown.

### error recovery
**Meaning:** Techniques that allow a parser to continue parsing after encountering errors, producing partial results or recovery tokens.
**Usage:** "recover(token);"
**Related:** resilience, partial parse, resumption
**Plain:** Error recovery lets a parser continue after finding a mistake, for example by skipping ahead to a safe point. This lets it report more problems and still produce a partial result.
**Simple:** You forget a semicolon on line 3. The parser reports it, skips ahead to line 4, and still finds a typo there.

### token (lexical element)
**Meaning:** The smallest unit of meaning produced by a lexer, such as identifiers, keywords, literals, and operators.
**Usage:** "const tok = nextToken();"
**Related:** lexer, scanner, symbol
**Plain:** A lexer breaks code into small meaningful pieces called tokens. Each token represents a specific part of the code, like a word, number, or symbol.
**Simple:** When you type 'let x = 5;', the lexer splits it into 'let', 'x', '=', '5' and ';' so the computer can handle each part.

### grammar (formal grammar)
**Meaning:** A formal description of the syntax rules governing a language's valid token sequences and structure.
**Usage:** "grammar = BNF();"
**Related:** syntax, BNF, productions
**Plain:** A grammar is a set of rules describing which arrangements of tokens are valid in a language and how they are structured. It tells what is allowed and what isn't.
**Simple:** A grammar says a sum is number, plus, number. So '2 + 3' is accepted, while '2 + + 3' is rejected.

### parse tree (concrete syntax tree)
**Meaning:** A concrete tree representing the full hierarchical structure of parsed input, keeping every grammar symbol including implicit ones.
**Usage:** "tree = parseTree(tokens);"
**Related:** AST, derivation, syntax tree
**Plain:** A parse tree shows exactly how input matched the grammar, keeping every symbol, including brackets and commas. A simpler abstract syntax tree drops symbols that add no meaning.
**Simple:** A parser reads (1 + 2). Because the tree keeps every symbol, it still holds the parentheses and plus sign, not just the numbers.

### token stream
**Meaning:** The ordered sequence of tokens produced by the lexer and consumed by the parser.
**Usage:** "parse the token stream lazily;"
**Related:** lexer, parser, streaming
**Plain:** A lexer breaks code into small meaningful parts called tokens. These tokens are arranged in order and passed to the parser for further processing.
**Simple:** A lexer cuts 'x = 5' into x, =, and 5, in order. The parser takes them one at a time to understand the line.

### scanner (scannerless parsing)
**Meaning:** An alternative parsing style that consumes characters directly from the source without a separate lexer phase.
**Usage:** "we use scannerless parsing for the mini-language;"
**Related:** lexer, PEG, character-level
**Plain:** A scannerless parser reads the raw characters of source code directly. It has no separate step that first groups them into tokens, so it recognizes words and grammar structure together.
**Simple:** You read 'cat sat' letter by letter, spotting words and sentence pattern at once, without first writing out a list of words.

### recursive descent parser
**Meaning:** A hand-written top-down parser implemented as mutually recursive functions, one per grammar rule.
**Usage:** "the expression parser is recursive descent;"
**Related:** top-down, hand-written parser, PEG
**Plain:** A parser reads code by breaking it into parts, using functions that call each other to handle each rule in the grammar.
**Simple:** You read a recipe step by step, and each step tells you to read another part of the recipe next.

### precedence climbing
**Meaning:** A parsing technique for expressions that respects operator precedence without enumerating productions per level.
**Usage:** "use precedence climbing for operator expressions;"
**Related:** operator precedence, expressions, Pratt parsing
**Plain:** A way to parse expressions that uses each operator's priority number to decide grouping. It needs one routine instead of a separate grammar rule for each priority level.
**Simple:** For 3 + 4 * 2, the parser reads 3 and +, then sees * outranks +, so it groups 4 * 2 first.

### Pratt parser (top-down operator precedence)
**Meaning:** A parsing method that assigns binding powers to tokens to handle operators and precedences compactly.
**Usage:** "the expression grammar is a Pratt parser;"
**Related:** precedence climbing, binding power, expressions
**Plain:** A Pratt parser gives each operator a binding power, a number showing how tightly it grabs its neighbors. Reading left to right, it keeps taking operators that bind tighter than the previous one.
**Simple:** In 3 + 4 * 2, * has a bigger number than +, so 4 pairs with * first. Then 3 + takes that result.

### context-free grammar (CFG)
**Meaning:** A grammar whose production rules depend only on the symbol being expanded, not on surrounding context.
**Usage:** "most language grammars are context-free;"
**Related:** Chomsky, productions, non-terminal
**Plain:** A set of rules that define how to build sentences in a language. Each rule applies to a symbol without considering what surrounds it.
**Simple:** A recipe for making sentences where each step only looks at the current ingredient, not what's next or before.

### regular grammar
**Meaning:** The lowest class in the Chomsky hierarchy, describing token patterns recognized by finite automata.
**Usage:** "token patterns are regular grammars;"
**Related:** finite automaton, Chomsky hierarchy, regex
**Plain:** A regular grammar describes simple token patterns, like a number or name. A finite automaton, a simple machine that remembers only its current state, can recognize them.
**Simple:** A pattern for numbers allows only digits. The checker reads '123' one character at a time and accepts it, but rejects '12a'.

### Chomsky hierarchy
**Meaning:** The classification of grammars into regular, context-free, context-sensitive, and unrestricted classes by expressive power.
**Usage:** "C++ is not strictly in the Chomsky hierarchy;"
**Related:** grammar classes, context-free, unrestricted
**Plain:** The Chomsky hierarchy sorts grammars into four classes: regular, context-free, context-sensitive, and unrestricted. Each class can describe more patterns than the one before it.
**Simple:** A simple rulebook can check a number's digits but not matching brackets. A stronger rulebook can check brackets, so each class does more.

### ambiguity
**Meaning:** A property of a grammar that admits more than one parse tree for the same input string.
**Usage:** "we resolved the dangling-else ambiguity;"
**Related:** dangling else, parse trees, conflict
**Plain:** A grammar is ambiguous if one input can be parsed into more than one valid structure, called a parse tree. The parser then cannot tell which structure was intended.
**Simple:** With no grouping rule, 1 - 2 - 3 reads two ways: (1 - 2) - 3 is -4; 1 - (2 - 3) is 2.

### shift-reduce conflict
**Meaning:** A parser-table conflict between shifting the next token and reducing by a production, common in LR parsing.
**Usage:** "fix the shift-reduce conflict with precedence;"
**Related:** LR parser, reduce, operator precedence
**Plain:** In shift-reduce parsing, the parser must either read the next token (shift) or group tokens already read using a rule (reduce). A conflict means the grammar allows both here, so it can't choose.
**Simple:** The parser has read 'if a then if b then x' and sees 'else'. Does else join the inner if, or does that if close first?

### reduce-reduce conflict
**Meaning:** A parser-table conflict between two applicable reductions for the same prefix, usually fixed by splitting rules.
**Usage:** "the reduce-reduce conflict came from overlapping rules;"
**Related:** LR parser, productions, grammar refactor
**Plain:** A reduce-reduce conflict happens when two grammar rules both fit the tokens just read. The parser can't choose between them. Splitting the rules so only one fits usually fixes it.
**Simple:** Two rules both match the tokens just read: a name could become a variable or a type. The parser can't tell which.

### lookahead
**Meaning:** The number of input tokens a parser inspects ahead when choosing a production.
**Usage:** "LL(1) needs only one lookahead;"
**Related:** LL parser, k tokens, decision
**Plain:** Lookahead is how many upcoming tokens a parser peeks at, without consuming them, to choose which rule to use. LL(1) means it looks at one token.
**Simple:** A parser has read x. It peeks at the next token: = means assignment, but ( means function call.

### FIRST set
**Meaning:** The set of terminals that can begin strings derived from a grammar symbol, used in LL parsing decisions.
**Usage:** "build the FIRST sets for table construction;"
**Related:** LL parser, FOLLOW set, table-driven
**Plain:** A FIRST set lists the tokens that can start anything a grammar symbol can produce. A parser checks it against the next token to choose a rule.
**Simple:** A statement rule can start with if or while. The next token is while, so the parser picks the while rule.

### FOLLOW set
**Meaning:** The set of terminals that can appear immediately after a grammar symbol, used to choose productions in LL and LR parsing.
**Usage:** "compute FOLLOW sets before building the table;"
**Related:** FIRST set, LL parser, table-driven
**Plain:** A FOLLOW set lists the tokens that can appear right after a grammar symbol. A parser uses it to choose a rule or to know when a symbol is complete.
**Simple:** A parser finishes reading a number. A + or ) can follow a number, so seeing ) tells it the number is complete.

### parser table
**Meaning:** A lookup structure that maps parser states and lookahead tokens to actions (shift, reduce, accept) in table-driven parsing.
**Usage:** "generate the parser table from the grammar;"
**Related:** LR parser, LALR, table-driven parsing
**Plain:** A parser table is a lookup chart. Given the parser's current state and next token, it says whether to shift (take in the token), reduce (group tokens by a rule), or accept (finish).
**Simple:** The parser, in state 5, sees '+'. It looks in row 5, column '+', finds 'shift', and takes in the token.

### LALR parser
**Meaning:** A canonical LR parser variant with merged states, offering most of LR's power with smaller tables.
**Usage:** "bison generates an LALR table;"
**Related:** LR parser, state merging, yacc/bison
**Plain:** An LALR parser is an LR parser that merges states built from the same rules, pooling their lookahead tokens. Tables stay small and most grammars still work, though merging can occasionally create conflicts.
**Simple:** A parser has two states with the same rules but different expected next tokens. LALR merges them, pooling both token sets, so the table shrinks.

### SLR parser
**Meaning:** A simple LR parser using global follow sets for reductions, the least powerful but smallest of the LR family.
**Usage:** "SLR is fine for this small grammar;"
**Related:** LR parser, follow sets, state machine
**Plain:** A simple parser (a program that reads code by grammar rules) from the LR family. It decides when to combine pieces using one shared list of what can follow, making it small but less capable.
**Simple:** A mail sorter uses one short rulebook for every pile. It handles simple letters fine but gets confused by tricky addresses.

### Earley parser
**Meaning:** An algorithm that parses any context-free grammar in cubic time without precomputed tables.
**Usage:** "we use an Earley parser for the experimental grammar;"
**Related:** chart parsing, context-free, ambiguity
**Plain:** An Earley parser checks text against any context-free grammar, even an ambiguous one, without precomputed tables. Its worst-case time grows with the cube of input length.
**Simple:** Reading 'the cat', the parser keeps a list of every grammar rule that could still match. Each new word advances some rules and drops others.

### PEG (parsing expression grammar)
**Meaning:** A grammar formalism with ordered choice and no separate lexer, parsed by recursive descent with memoization.
**Usage:** "the config language is defined as a PEG;"
**Related:** packrat parsing, ordered choice, recursive descent
**Plain:** A PEG is a set of grammar rules where alternatives are tried in order and the first that matches wins. It needs no separate lexer, and a parser can remember results to avoid repeating work.
**Simple:** To read 'cat', the parser tries the 'dog' rule first, fails, backs up, then tries the 'cat' rule and succeeds.

### packrat parsing
**Meaning:** Memoized recursive descent parsing that guarantees linear time on PEG grammars.
**Usage:** "packrat parsing avoids re-expanding the same rule;"
**Related:** PEG, memoization, recursive descent
**Plain:** A parser remembers previous results to avoid repeating work. It processes grammar rules in linear time, even with complex structures.
**Simple:** A parser reads a recipe, noting each step once. If it needs a step again, it uses the note instead of re-reading the whole recipe.

### tokenization
**Meaning:** The act of splitting raw source text into tokens, discarding whitespace and comments.
**Usage:** "tokenization happens before parsing;"
**Related:** lexer, whitespace, comments
**Plain:** Tokenization splits raw code text into tokens, the smallest meaningful pieces such as names, numbers, and symbols. It throws away spaces and comments.
**Simple:** For print("hi") # greet, the lexer produces print, (, "hi", and ), then drops the spaces and the comment.

### lexical error
**Meaning:** An error in the input that cannot be matched by any token pattern, such as an unterminated string.
**Usage:** "the lexer reported a lexical error on line 12;"
**Related:** lexer, diagnostics, unterminated literal
**Plain:** A lexical error happens when the lexer finds text that matches no valid token pattern, such as a string that never closes.
**Simple:** You type print("hi and forget the closing quote. The lexer finds no end to the string, so it reports an error.

### symbol table
**Meaning:** A data structure mapping declared names to their scopes and attributes during semantic analysis.
**Usage:** "insert the identifier into the symbol table."
**Related:** scope, semantic analysis, identifier
**Plain:** A compiler keeps a table of declared names, like variables and functions, with details such as type and scope. It looks names up there to check they are used correctly.
**Simple:** You write int age = 5. The compiler stores 'age' as a number. Later, on age + 1, it looks 'age' up to check it exists.

### scope resolution
**Meaning:** Determining which declaration a name refers to based on lexical nesting and visibility rules.
**Usage:** "scope resolution happens during semantic analysis;"
**Related:** symbol table, lexical scope, shadowing
**Plain:** A compiler decides which declaration a name refers to by looking at where it appears and which surrounding blocks are visible. The nearest matching declaration usually wins.
**Simple:** count = 1 sits outside a loop, and a new count = 5 sits inside it. Inside the loop, the compiler picks the inner count.

### name mangling
**Meaning:** Encoding language-level names into unique symbol names for overloading and namespaces at the object level.
**Usage:** "C++ name mangling encodes the parameter types."
**Related:** overloading, linkage, Itanium ABI
**Plain:** A compiler changes function names to unique ones based on their parameters and namespaces. This helps distinguish between different versions of the same function.
**Simple:** You write two add functions: one for numbers and one for strings. The compiler changes their names so the computer knows which to use.

### parse error message
**Meaning:** A diagnostic produced when input violates the grammar, ideally pointing at the offending token.
**Usage:** "the parse error message pointed right at the stray comma;"
**Related:** diagnostics, error recovery, source location
**Plain:** A compiler tells you when code has a grammar mistake, showing where the problem is in the code.
**Simple:** You type a comma where it doesn't belong. The compiler highlights that comma and says it's wrong.

### panic-mode recovery
**Meaning:** An error recovery strategy that skips tokens until a synchronizing token is found, then resumes parsing.
**Usage:** "the parser used panic-mode recovery after the missing semicolon;"
**Related:** error recovery, synchronization, diagnostics
**Plain:** When a parser finds an error, it skips over incorrect parts until it finds a known good point, then continues processing.
**Simple:** You type a sentence with a missing period. The app skips to the next full stop and keeps reading the rest of the text.

### phrase-level recovery
**Meaning:** An error recovery strategy that corrects local mistakes, such as inserting a missing token or fixing a delimiter.
**Usage:** "phrase-level recovery inserts the missing closing brace;"
**Related:** error recovery, correction, token insertion
**Plain:** When a compiler finds a small mistake in code, it fixes it locally without stopping the whole process. It might add a missing symbol or correct a separator.
**Simple:** The compiler sees a missing end bracket in your code and adds it automatically so the rest of the code can still be checked.

### production rule
**Meaning:** A grammar rule that expands a non-terminal into a sequence of terminals and non-terminals.
**Usage:** "each production rule maps to an AST node;"
**Related:** grammar, non-terminal, derivation
**Plain:** A production rule is a grammar rule saying that a category symbol can be replaced by a sequence of other symbols, such as words or smaller categories.
**Simple:** A rule says Sentence becomes Noun then Verb. You replace Sentence with those two, then swap Noun for 'dog' and Verb for 'runs'.

### non-terminal
**Meaning:** A grammar symbol that can be expanded by productions, representing syntactic categories.
**Usage:** "expression is a non-terminal in the grammar;"
**Related:** production rule, terminal, category
**Plain:** A non-terminal is a grammar symbol that can be replaced by other symbols according to production rules. It represents a category of syntax, like expressions or statements.
**Simple:** In a recipe, 'ingredients' is a non-terminal that can be replaced by lists of items like flour, sugar, and eggs.

### terminal
**Meaning:** A grammar symbol that appears in the language itself, corresponding to tokens produced by the lexer.
**Usage:** "identifiers are terminals in the expression grammar;"
**Related:** token, production rule, leaf
**Plain:** A terminal is a grammar symbol that appears as itself in the code, such as a keyword, number, or name. Grammar rules never expand it into anything smaller.
**Simple:** A rule says Sentence becomes Noun then Verb. Noun can be swapped for 'dog', but 'dog' is final: no rule swaps it further.

### derivation
**Meaning:** A step-by-step application of grammar productions that generates a sentence of the language.
**Usage:** "the parser builds a leftmost derivation;"
**Related:** leftmost, rightmost, grammar
**Plain:** A derivation is a series of steps that starts from a grammar's start symbol and applies production rules, each replacing one symbol, until only the final words or tokens remain.
**Simple:** Start with Sentence. Swap it for Noun Verb, then Noun for 'dog' and Verb for 'runs'. Each swap builds 'dog runs'.

### abstract syntax (intermediate representation of syntax)
**Meaning:** The simplified syntactic view of code where implementation details like parentheses and punctuation are omitted.
**Usage:** "the abstract syntax keeps only the meaning-bearing nodes;"
**Related:** AST, CST, normalization
**Plain:** A compiler removes extra symbols from code, keeping only the essential parts that define what the code does.
**Simple:** You write 'if (x > 5) { ... }'. The compiler sees 'if x greater than 5 then ...' without the parentheses and braces.

### source location (span)
**Meaning:** The file, line, and column range attached to syntax nodes to map results back to the original text.
**Usage:** "attach a source span to every AST node;"
**Related:** diagnostics, spans, source mapping
**Plain:** A compiler adds information about where each code part came from in the original file. This helps track errors and warnings to the exact lines and columns they came from.
**Simple:** When you write a program, the compiler notes which lines of your code each part came from, so it can tell you exactly where mistakes are.

### preprocessor
**Meaning:** A program that transforms source text before parsing, handling directives like includes and macro expansion.
**Usage:** "the preprocessor expands the macros before parsing;"
**Related:** macro, include directive, token pasting
**Plain:** A preprocessor is a program that edits source text before parsing. It pastes in other files and replaces macros, which are named shortcuts, with their full text.
**Simple:** You write SIZE as a shortcut for 10. Before the compiler reads your code, the preprocessor swaps every SIZE for 10.

### macro expansion
**Meaning:** The textual substitution of macro invocations with their defined bodies before or during parsing.
**Usage:** "macro expansion can surprise you with parenthesization;"
**Related:** preprocessor, object-like macro, function-like macro
**Plain:** A compiler replaces every macro call with the code it was defined to produce, changing how the code is read and processed.
**Simple:** You type 'square(x)' and the compiler changes it to 'x * x' before checking the rest of the code.

### compiler front end
**Meaning:** The portion of a compiler from source text through semantic analysis, producing a target-independent representation.
**Usage:** "the front end emits a typed AST;"
**Related:** lexer, parser, semantic analysis
**Plain:** A compiler front end reads code and checks its meaning. It creates a structure that can be used for different types of output.
**Simple:** You write a recipe in English. The front end checks if you used the right ingredients and makes a list of steps for any kitchen.

### intermediate representation (IR)
**Meaning:** The internal code representation between front-end analysis and back-end code generation.
**Usage:** "lower the AST to a typed IR;"
**Related:** AST, codegen, lowering
**Plain:** A compiler translates code into a simplified form that's easier to process before turning it into the final output.
**Simple:** You write a recipe in English. The compiler changes it into a numbered list before printing it as a cookbook.
