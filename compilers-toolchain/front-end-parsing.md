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

### associativity (left-associative, right-associative)
**Meaning:** The rule deciding how operators of equal precedence group when chained: subtraction is left-associative, so a - b - c means (a - b) - c, while assignment and exponentiation are usually right-associative.
**Usage:** "2 ** 3 ** 2 is 512 because exponentiation is right-associative."
**Related:** precedence climbing, Pratt parser (top-down operator precedence), grammar (formal grammar)
**Plain:** The rule for which side gets worked out first when the same kind of operation appears several times in a row.
**Simple:** 10 - 5 - 2 means (10 - 5) - 2 = 3, not 10 - (5 - 2) = 7.

### BNF (Backus-Naur form, EBNF)
**Meaning:** A notation for context-free grammars, writing rules like <expr> ::= <term> "+" <expr>. Extended BNF adds repetition, optional parts and grouping, and is used in language specifications and parser generators.
**Usage:** "The spec's EBNF says the trailing comma is optional, so the parser shouldn't reject it."
**Related:** context-free grammar (CFG), grammar (formal grammar), parser generator (yacc, Bison, ANTLR), PEG (parsing expression grammar)
**Plain:** A standard way of writing down the grammar rules of a language, saying exactly which pieces can follow which.
**Simple:** Like a recipe template: 'a sandwich is bread, then filling, then bread', where each part has its own rule.

### desugaring
**Meaning:** Rewriting convenient surface syntax into simpler core constructs early in compilation, for example turning a for-each loop into an iterator loop or async/await into a state machine. Later phases only handle the core language.
**Usage:** "The for...of loop gets desugared into explicit iterator calls before type checking."
**Related:** IR lowering, AST (abstract syntax tree), compiler pipeline (front end, middle end, back end)
**Plain:** When a compiler rewrites handy shortcuts in code into the plainer, longer form they stand for.
**Simple:** Like expanding 'etc.' into the full list of items before handing a document to a machine.

### finite automaton (NFA, DFA)
**Meaning:** A state machine with finitely many states that reads input symbols and accepts or rejects strings, recognizing exactly the regular languages. Lexers and regex engines build NFAs from patterns and often convert them to faster DFAs.
**Usage:** "The lexer generator turns the token regexes into one DFA, so scanning is a single table lookup per character."
**Related:** regular expression (regex), Thompson's construction (regex to NFA), lexer generator (lex, flex), finite state machine (FSM)
**Plain:** A simple machine with a fixed set of states that reads text one symbol at a time to decide if it matches a pattern.
**Simple:** Like a turnstile: insert coin moves it to 'unlocked', push moves it back to 'locked'; it only remembers its current state.

### name resolution (name lookup)
**Meaning:** The compiler phase that binds each identifier use to the declaration it refers to, following scoping, import and shadowing rules. Errors such as undefined or ambiguous names are reported here.
**Usage:** "Name resolution picks the local variable because it shadows the module-level one."
**Related:** scope (lexical scope, block scope), symbol table, argument-dependent lookup (ADL, Koenig lookup)
**Plain:** The step where the compiler works out which thing each name in the code refers to.
**Simple:** In a class with two Sams, 'Sam' means the one in your group unless you add a surname.

### overload resolution
**Meaning:** The process by which a compiler picks the best function among several with the same name, ranking candidates by how well argument types convert to parameter types. Ambiguity or no viable match is a compile error.
**Usage:** "Passing 0 picked the int overload over the pointer one; use nullptr to get overload resolution right."
**Related:** name resolution (name lookup), integer promotion (usual arithmetic conversions), template instantiation, argument-dependent lookup (ADL, Koenig lookup)
**Plain:** How the compiler chooses which of several same-named functions to call, based on the kinds of values you pass in.
**Simple:** A receptionist routes 'call Alex' to Alex in sales or Alex in IT depending on whether you mention an invoice or a laptop.

### parser combinator
**Meaning:** A technique of building parsers by composing small parser functions with higher-order combinators like sequence, choice and many. Common in functional languages via libraries such as Parsec and nom.
**Usage:** "We wrote the config parser with nom combinators instead of a grammar file."
**Related:** parser (syntax analyzer), recursive descent parser, PEG (parsing expression grammar), higher-order function (higher-order)
**Plain:** Building a text reader out of tiny reader pieces snapped together, each recognizing one small pattern.
**Simple:** Like building a sentence checker from Lego bricks: one brick spots a word, another 'one or more', and you snap them together.

### parser generator (yacc, Bison, ANTLR)
**Meaning:** A tool that takes a grammar specification with actions and generates parser source code, for example LALR parsers from yacc and Bison or adaptive LL(*) parsers from ANTLR.
**Usage:** "Rather than hand-writing the SQL parser, we generate it from the ANTLR grammar."
**Related:** BNF (Backus-Naur form, EBNF), LR parser, lexer generator (lex, flex), context-free grammar (CFG)
**Plain:** A tool that writes the code to read a language automatically, from a description of that language's grammar rules.
**Simple:** Like a machine that builds a custom sorting robot from a list of rules you give it.

### template instantiation
**Meaning:** The compiler generating concrete code from a C++ template, or similar generic, for specific type or value arguments, either implicitly on use or explicitly. Each instantiation is separate code, which can bloat binaries and compile time.
**Usage:** "Compile times exploded because every file instantiates the same giant template; add an extern template."
**Related:** compile time vs runtime, header-only library, two-phase name lookup
**Plain:** The compiler creating a specific, ready-to-use version of general-purpose code for the exact types you use it with.
**Simple:** Like cutting cookies from one cutter: each cookie is a separate copy shaped from the same template.

### tree-sitter (incremental parsing)
**Meaning:** A parser generator and runtime that builds concrete syntax trees and updates them incrementally as text is edited, recovering from errors. Editors use it for fast highlighting, folding and structural navigation.
**Usage:** "Highlighting is tree-sitter based now, so it stays correct even while the file has a syntax error."
**Related:** syntax highlighting, parser generator (yacc, Bison, ANTLR), parse tree (concrete syntax tree), Language Server Protocol (LSP)
**Plain:** A tool that lets code editors understand a file's structure and update that understanding instantly as you type, even mid-mistake.
**Simple:** Like a librarian who re-files only the page you changed instead of re-sorting the whole book.

### argument-dependent lookup (ADL, Koenig lookup)
**Meaning:** A C++ rule that, for an unqualified function call, also searches the namespaces of the argument types. It lets operators and swap overloads be found without qualification, but can pick surprising functions.
**Usage:** "std::cout << x finds our operator<< through ADL because it lives in the same namespace as x's type."
**Related:** name resolution (name lookup), overload resolution, namespace, two-phase name lookup
**Plain:** A C++ rule where the compiler also looks for a function next to the types of the values you pass in.
**Simple:** If you ask for 'the manual' while holding a camera, the shop checks the camera aisle first.

### attribute grammar
**Meaning:** A context-free grammar extended with attributes on symbols and rules computing them, either synthesized from children or inherited from parents. Used to formally specify type checking and code generation over parse trees.
**Usage:** "Type info flows down as inherited attributes and results flow up as synthesized ones in the attribute grammar."
**Related:** context-free grammar (CFG), syntax-directed translation, AST (abstract syntax tree)
**Plain:** Grammar rules that also say how to calculate extra information, like types or values, for each part of the code.
**Simple:** Like a family tree where each person's inheritance is worked out from their parents and passed to children.

### borrow checking (borrow checker)
**Meaning:** Static analysis that enforces ownership and borrowing rules at compile time, as in Rust: many shared references or one mutable reference, never outliving the owner. It prevents use-after-free and data races without a garbage collector.
**Usage:** "The borrow checker rejects it because you hold a reference into the vec while pushing to it."
**Related:** borrowing (borrow), object lifetime (lifetime), use-after-free
**Plain:** A compiler check that makes sure code never uses data after it's gone, or changes data while something else reads it.
**Simple:** Like a library that lets many people read a book or one person annotate it, but never both at once.

### dangling else
**Meaning:** A grammar ambiguity in nested if statements where an else could belong to either if, as in if a then if b then x else y. Most languages bind else to the nearest if, resolved in parsers by a precedence rule.
**Usage:** "The shift/reduce conflict is the dangling else; tell Bison to prefer shift."
**Related:** grammar (formal grammar), parser generator (yacc, Bison, ANTLR)
**Plain:** A classic puzzle where, with two nested 'if's and one 'else', it's unclear which 'if' the 'else' belongs to.
**Simple:** 'If it's sunny, if it's warm, swim, otherwise read': does 'otherwise' mean not sunny or not warm?

### definite assignment analysis
**Meaning:** A compile-time flow analysis that proves every local variable is assigned before it is read on all paths, required by languages like Java, C# and Rust. Code that might read an unassigned variable is rejected.
**Usage:** "It won't compile: definite assignment fails because the catch path never sets result."
**Related:** data flow, control-flow graph (CFG), uninitialized memory
**Plain:** A compiler check that every variable has been given a value before it's used, on every possible path through the code.
**Simple:** Like a form checker that refuses submission until every required box is filled, whichever pages you skipped.

### left recursion
**Meaning:** A grammar rule whose right side starts with itself, such as expr -> expr '+' term. Top-down parsers like recursive descent loop forever on it, so it must be rewritten into iteration or handled by bottom-up parsing.
**Usage:** "The recursive descent parser hangs because the expression rule is left-recursive."
**Related:** LL parser, recursive descent parser, LR parser, grammar (formal grammar)
**Plain:** A grammar rule that begins by referring to itself, which can trap some simple parsers in an endless loop.
**Simple:** Like a dictionary defining 'word' as 'a word followed by letters': looking it up sends you straight back to 'word'.

### lexer generator (lex, flex)
**Meaning:** A tool that turns a list of regular-expression token rules with actions into lexer source code, usually by compiling them into a DFA. lex and flex generate C; similar tools exist for most languages.
**Usage:** "Add the new keyword to the flex rules above the identifier pattern so it matches first."
**Related:** lexer (lexical analyzer), finite automaton (NFA, DFA), parser generator (yacc, Bison, ANTLR), regular expression (regex)
**Plain:** A tool that automatically writes the code that splits text into words and symbols, from a list of patterns.
**Simple:** Like a label maker you program with patterns, and it sorts incoming words into labelled bins.

### syntax-directed translation
**Meaning:** Translating a program by attaching semantic actions to grammar productions that run as the parser recognizes them, building ASTs, checking types or emitting code. It is the basis of actions in yacc and Bison.
**Usage:** "Each production's action builds the AST node, plain syntax-directed translation."
**Related:** attribute grammar, parser generator (yacc, Bison, ANTLR), AST (abstract syntax tree)
**Plain:** A way of translating code where each grammar rule carries a small task that runs when that pattern is recognized.
**Simple:** Like a sorting line where each recognized item triggers its own action: bottles to recycling, cans to crushing.

### Thompson's construction (regex to NFA)
**Meaning:** An algorithm that converts a regular expression into an equivalent NFA by combining small fragments for characters, concatenation, alternation and Kleene star. Simulating the NFA gives linear-time matching without backtracking.
**Usage:** "The engine uses Thompson's construction, so pathological patterns can't cause catastrophic backtracking."
**Related:** finite automaton (NFA, DFA), regular expression (regex), Regex DoS (ReDoS)
**Plain:** A step-by-step method that turns a search pattern into a simple matching machine built from small connected parts.
**Simple:** Like building a maze from standard tile pieces, one per part of the pattern, then walking it with the text.

### two-phase name lookup
**Meaning:** The C++ template rule that names not depending on template parameters are looked up at definition, while dependent names are looked up at instantiation. It is why base-class members need this-> or typename in templates.
**Usage:** "Two-phase lookup can't see the base member; write this->size() inside the template."
**Related:** template instantiation, name resolution (name lookup), argument-dependent lookup (ADL, Koenig lookup)
**Plain:** A C++ rule where some names in general-purpose code are checked when it's written, and others only when it's used with real types.
**Simple:** Like a form letter: fixed words are checked when printed, blanks like the name only when filled in.

### lexeme
**Meaning:** The exact run of characters in the source that the lexer recognized as one token. The token kind says what it is, such as a number, while the lexeme is its actual text, such as 42.
**Usage:** "Keep the lexeme on the token so the error message can quote it."
**Related:** token, lexing, literal, identifier
**Plain:** A lexeme is one word or symbol of code exactly as it was typed.
**Simple:** 'Fruit' is the category, and 'banana' is the actual thing in your hand.

### keyword (reserved word)
**Meaning:** A word the language gives a fixed meaning, such as if or return, so it cannot be used as a name. Some languages also have contextual keywords that are special only in certain places.
**Usage:** "You can't call the field class, that's a keyword."
**Related:** identifier, lexing, grammar, token
**Plain:** Some words are reserved by the programming language for its own use, so you can't name your things with them.
**Simple:** In a card game, 'pass' is a move, so you can't use it as your nickname at the table.

### identifier
**Meaning:** A name chosen for a variable, function, type or label. The lexer recognizes it by rules about allowed characters, and later stages look it up in symbol tables to find which declaration it refers to.
**Usage:** "That identifier collides with a macro from the system header."
**Related:** symbol table, scope, keyword (reserved word), name mangling
**Plain:** An identifier is a name a programmer gives to something in the code.
**Simple:** A name tag on a moving box lets you find the right one later.

### literal
**Meaning:** A value written directly in source code, such as 42, 3.14, 'a' or a quoted string. The compiler determines its type from its form and suffix and may place it in the instruction or in read-only data.
**Usage:** "Replace that literal with a named constant."
**Related:** constant folding, lexeme, immediate (immediate operand), type inference
**Plain:** A literal is a value typed straight into the code rather than stored under a name.
**Simple:** Writing '5 euros' on the price tag itself instead of 'see price list'.

### operator precedence
**Meaning:** The rules deciding which operator groups its operands first, so 1 + 2 * 3 means 1 + (2 * 3). Together with associativity they determine the shape of the expression tree the parser builds.
**Usage:** "The bit mask test is wrong because == has higher precedence than &."
**Related:** associativity, expression tree, Pratt parsing, grammar
**Plain:** These rules say which part of a calculation belongs together first, such as multiplication before addition.
**Simple:** At school you learn to do the times before the plus, even if the plus comes first on the page.

### expression tree
**Meaning:** A tree where each inner node is an operator and its children are the operands, showing how a calculation combines. Compilers walk it to type-check, simplify and generate code, usually from the leaves upward.
**Usage:** "Print the expression tree and you'll see the addition ended up under the multiply."
**Related:** abstract syntax tree (AST), operator precedence, constant folding, AST traversal (tree walk)
**Plain:** It is a branching picture of a calculation that shows which parts are worked out first.
**Simple:** A sports tournament bracket: results from the lower matches feed into the next one, up to the final.

### whitespace and comment handling (trivia)
**Meaning:** How a front end treats spaces, line breaks and comments. A compiler usually discards them after lexing, while formatters and refactoring tools keep them as trivia attached to tokens so the file can be reproduced.
**Usage:** "The refactoring ate our comments because the parser drops trivia."
**Related:** lexing, concrete syntax tree, code formatter, abstract syntax tree (AST)
**Plain:** Blank space and notes don't change what a program does, but tools that rewrite code must not lose them.
**Simple:** A translator may ignore margin scribbles, but someone retyping the manuscript must copy them too.

### automatic semicolon insertion (ASI)
**Meaning:** JavaScript rules that let the parser treat certain line breaks as ending a statement. It can surprise: a value on the line after return is not returned, and a line starting with a bracket may join the previous one.
**Usage:** "ASI puts a semicolon right after that return, so the function gives back undefined."
**Related:** parser, syntax error, linter, code formatter
**Plain:** JavaScript adds missing end marks by its own rules, and sometimes not where you would expect.
**Simple:** A helper adds periods to your dictation and occasionally cuts a sentence in half.

### significant indentation (off-side rule)
**Meaning:** A syntax style where indentation marks the start and end of blocks, as in Python. The lexer tracks indentation levels and emits special indent and dedent tokens for the parser.
**Usage:** "Mixed tabs and spaces break the parse, indentation is significant here."
**Related:** lexing, parser, grammar, whitespace and comment handling (trivia)
**Plain:** The amount of space at the start of a line tells the computer which lines belong together.
**Simple:** In a shopping list, items pushed to the right under 'vegetables' belong to that heading.

### maximal munch (longest match)
**Meaning:** The lexing rule of always taking the longest sequence of characters that forms a valid token. So >= is one operator rather than > and =, and in C a+++b reads as a ++ + b.
**Usage:** "Maximal munch turns those two slashes into a comment, not two divides."
**Related:** lexing, lexeme, regular expression (regex), context-sensitive lexing (lexer hack)
**Plain:** When splitting code into words, the computer grabs as many characters as still make sense as one word.
**Simple:** Reading 'sunflower', you see one flower, not the sun followed by a flower.

### context-sensitive lexing (lexer hack)
**Meaning:** Lexing whose result depends on information from the parser or symbol table. The classic lexer hack in C tells the lexer which names are typedefs, because a statement like a * b; is a declaration or a multiplication depending on a.
**Usage:** "To parse C we need the lexer hack, typedef names change the grammar."
**Related:** lexing, symbol table, grammar, maximal munch (longest match)
**Plain:** Sometimes a word in code can only be understood by knowing what was said earlier.
**Simple:** Whether 'May' is a month or a person depends on who was introduced before.

### regular expression (regex)
**Meaning:** A notation for patterns of characters, used in compiler front ends to define token kinds such as numbers and identifiers. Lexer generators turn the patterns into finite automata that scan input efficiently.
**Usage:** "The regex for float literals doesn't allow an exponent."
**Related:** lexing, lexer generator, maximal munch (longest match), finite automaton
**Plain:** It is a compact way to describe what a piece of text should look like, such as 'one or more digits'.
**Simple:** A description like 'two letters then four numbers' lets you pick out every matching license plate.

### shift and reduce (parser actions)
**Meaning:** The two basic moves of a bottom-up parser. Shift pushes the next token onto a stack, reduce replaces the top items that match a rule's right side with that rule's name. Parser generators report conflicts when both seem possible.
**Usage:** "Bison reports a shift/reduce conflict on the dangling else."
**Related:** top-down vs bottom-up parsing, LR parser, parser generator, grammar
**Plain:** The parser either takes in the next word or bundles the words it already has into a bigger unit.
**Simple:** Sorting laundry: you pick up another sock, or you fold two matching ones into a pair.

### top-down vs bottom-up parsing
**Meaning:** Two parsing strategies. Top-down starts from the grammar's start rule and predicts downward, as recursive descent does. Bottom-up gathers tokens and combines them into larger rules, as LR parsers do.
**Usage:** "We went top-down because the error messages are easier to write."
**Related:** recursive descent parser, LR parser, shift and reduce (parser actions), left recursion
**Plain:** One approach starts with the big picture and breaks it down, the other starts with single words and builds up.
**Simple:** Starting a jigsaw from the picture on the box, or from pieces that happen to click together.

### hand-written parser
**Meaning:** A parser coded directly, usually as recursive descent, instead of generated from a grammar file. It gives full control over error messages, recovery and speed, but the grammar lives in the code and must be kept consistent by hand.
**Usage:** "Most of the big compilers use a hand-written parser for better diagnostics."
**Related:** recursive descent parser, parser generator, error recovery, Pratt parsing
**Plain:** The programmer writes the code that reads the language step by step, without a tool creating it.
**Simple:** Sewing a suit by hand takes longer than buying one off the rack, but every seam is your choice.

### backtracking parser
**Meaning:** A parser that tries one alternative and, if it fails, rewinds the input and tries another. It handles awkward grammars easily, but naive backtracking can take exponential time unless results are memoized.
**Usage:** "Nested generics make our backtracking parser crawl."
**Related:** parsing expression grammar, packrat parsing, lookahead, recursive descent parser
**Plain:** The parser makes a guess about the structure, and if it doesn't work out, goes back and tries another.
**Simple:** In a maze you follow one path, hit a dead end and return to the last fork.

### semantic action
**Meaning:** Code attached to a grammar rule that runs when the parser recognizes it, typically to build a tree node or compute a value. Parser generators let you write these next to each rule.
**Usage:** "The semantic action for that rule builds the call node."
**Related:** parser generator, grammar, AST node, syntax-directed translation
**Plain:** It is the instruction for what to do once a certain structure in the code has been recognized.
**Simple:** A sorting rule: whenever a red envelope arrives, stamp it and put it in the urgent tray.

### visitor pattern (AST visitor)
**Meaning:** A way to keep operations such as type checking or printing separate from syntax tree node classes. A visitor has one method per node type, and traversal dispatches to the matching one.
**Usage:** "Add a visitor that collects all string literals."
**Related:** abstract syntax tree (AST), AST traversal (tree walk), AST node, pattern matching
**Plain:** One helper walks through the program's structure and does a suitable task at each kind of part.
**Simple:** A meter reader visits every building and follows a different routine for houses, shops and factories.

### AST node
**Meaning:** One element of the abstract syntax tree, such as a function call, literal or if statement. It records its kind, its child nodes and usually the source location, and later passes may annotate it with types.
**Usage:** "Each AST node keeps its line and column for error messages."
**Related:** abstract syntax tree (AST), AST traversal (tree walk), visitor pattern (AST visitor), source location
**Plain:** It is one building block in the computer's picture of how your code is structured.
**Simple:** In a family tree, each person is one entry linked to their parents and children.

### AST traversal (tree walk)
**Meaning:** Visiting the syntax tree's nodes in a systematic order. Handling a node before its children suits passing information down, such as scopes, and handling it afterwards suits computing results upward, such as types.
**Usage:** "Resolve names on the way down and infer types on the way back up."
**Related:** visitor pattern (AST visitor), abstract syntax tree (AST), depth-first search, AST node
**Plain:** The compiler goes through every part of the program's structure one by one in a set order.
**Simple:** Checking every room of a house, deciding whether to note each room as you enter or as you leave.

### AST dump (-ast-dump)
**Meaning:** A printed form of the syntax tree, used to see how the front end understood the code. With Clang it is requested through -Xclang -ast-dump, and many language tools offer something similar.
**Usage:** "Check the AST dump to see which implicit casts Clang inserted."
**Related:** abstract syntax tree (AST), parser, clang-tidy, AST node
**Plain:** It shows on screen how the compiler has broken your code into its parts.
**Simple:** An X-ray shows the skeleton inside, which you can't see by looking at the skin.

### include directive (#include)
**Meaning:** A preprocessor line that inserts the contents of another file at that point. Angle brackets search the system and configured include paths, while quotes usually search near the including file first.
**Usage:** "Use quotes in the #include for our own headers."
**Related:** header file (.h, .hpp), preprocessor, include guard, translation unit
**Plain:** This line tells the computer to paste another file's contents right here before translating.
**Simple:** A letter says 'insert the standard terms here', and a clerk copies them in before sending.

### preprocessed output (-E)
**Meaning:** The source text a C or C++ compiler actually parses, after all includes are pasted in, macros are expanded and disabled conditional blocks are dropped. The -E option prints it and stops before compilation.
**Usage:** "Run it with -E and look at what that macro really turns into on line 40."
**Related:** preprocessor, macro expansion, translation unit, include guard
**Plain:** It is the code as the compiler sees it after an earlier tool has done all the copying and replacing. Looking at it shows what the shortcuts in the source really became.
**Simple:** Like reading a form letter after every blank has been filled in and every optional paragraph removed, instead of reading the empty template.

### object-like and function-like macros
**Meaning:** The two kinds of C preprocessor macro. An object-like macro replaces a plain name with some text, while a function-like macro takes arguments and is expanded only where its name is followed by an opening parenthesis.
**Usage:** "Keep the buffer size as an object-like macro, but turn that function-like one into an inline function so arguments aren't evaluated twice."
**Related:** preprocessor, macro expansion, inline function, hygienic macro
**Plain:** A macro is a text replacement done before the code is compiled. One kind swaps a word for fixed text, the other also fills in values you hand to it.
**Simple:** An abbreviation always stands for the same phrase. A fill-in-the-blank sentence changes depending on which words you put into the gaps.

### escape sequence
**Meaning:** A backslash combination inside a string or character literal, such as \n or \", that the lexer translates into a single character. It lets source text express newlines, quotes and other characters that can't be typed there directly.
**Usage:** "The lexer rejects that path because \q isn't a valid escape sequence, so double the backslashes or use a raw string."
**Related:** string literal, raw string literal, lexer, string interpolation parsing
**Plain:** It is a short code written with a backslash that stands for a special character, such as a line break. The program reading the code swaps it for the real character.
**Simple:** In a dictated letter, saying "new line" doesn't put those words on the page. The typist starts a new line instead.

### unterminated string literal
**Meaning:** A lexical error where a string's closing quote is missing, so the lexer reaches the end of the line or file while still reading text. Code after the opening quote may be swallowed into the string, which can cause confusing follow-up errors.
**Usage:** "Ignore the twenty errors below, the first one is an unterminated string literal on line 12."
**Related:** lexer, error recovery, escape sequence, diagnostic
**Plain:** Someone opened a text with a quote mark and never closed it. The compiler can't tell where the text ends and the code starts again.
**Simple:** A friend starts reading a quote aloud and never says where it ends, so you can't tell which words are theirs and which belong to the author.

### string interpolation parsing
**Meaning:** Handling strings that contain embedded expressions, such as "total: ${price * count}". The lexer has to switch between reading plain text and reading code, tracking nested braces and strings, and the parser builds expression nodes for the embedded parts.
**Usage:** "Our highlighter breaks on nested template strings because the string interpolation parsing only counts one level of braces."
**Related:** lexer modes, template literal, abstract syntax tree, escape sequence
**Plain:** Some languages let you put a calculation right inside a text. The compiler has to notice where the ordinary words stop, understand the code there, and then go back to the words.
**Simple:** Reading a recipe card that says "add (twice the number of guests) eggs", you pause the sentence, work out the sum, then carry on reading.

### source encoding (UTF-8 source, BOM)
**Meaning:** The character encoding a compiler assumes when it turns the bytes of a source file into characters. Many toolchains expect UTF-8, and a byte order mark (BOM) at the start is accepted by some tools but trips up others.
**Usage:** "The umlauts come out garbled on the Windows build, so set the source encoding to UTF-8 explicitly."
**Related:** UTF-8, byte order mark, lexer, string literal
**Plain:** A file is stored as numbers, and the encoding is the table that says which number means which letter. If the compiler uses the wrong table, some characters come out wrong.
**Simple:** Two people use different code books for the same secret message. Most letters match, but the unusual ones turn into nonsense.

### Unicode identifiers (confusables)
**Meaning:** Names in source code that use letters beyond ASCII, which many languages allow under Unicode identifier rules. Confusables are different characters that look alike, such as Latin a and Cyrillic a, so compilers may normalize names or warn about them.
**Usage:** "The compiler warns about confusable identifiers here, one of these two variables is spelled with a Cyrillic letter."
**Related:** lexer, source encoding, homoglyph, linter
**Plain:** Code can use letters from many alphabets in its names. Some letters from different alphabets look identical, so two names can seem the same while the computer treats them as different.
**Simple:** A capital I and a small l look alike in some fonts. Two labels using them look identical but point to different boxes.

### forward reference
**Meaning:** A use of a function, type or variable before its definition appears in the source. Some compilers require an earlier declaration, while others collect all names in a first pass and resolve such uses afterwards.
**Usage:** "That forward reference fails in C, so add the prototype above the first call."
**Related:** forward declaration, name resolution, symbol table, single-pass compiler
**Plain:** The code mentions something that is only explained further down. Depending on the language, you either have to announce it first or the compiler looks ahead by itself.
**Simple:** A contract uses the word Tenant on page one and defines it on page three. A reader who hasn't skimmed ahead is stuck.

### most vexing parse
**Meaning:** A C++ parsing rule where a statement that looks like it creates an object, such as Timer t(Clock());, is read as a function declaration. The grammar is ambiguous there, and the language resolves it in favor of the declaration.
**Usage:** "That isn't an object, it's the most vexing parse, so use braces and the compiler will construct it."
**Related:** ambiguous grammar, brace initialization, parser, compiler warning
**Plain:** In C++ a line can look like it makes a new thing but actually only announces a function. When both readings fit, the language rules pick the announcement.
**Simple:** A note saying "call taxi Smith" could mean phone Smith's taxi or name the taxi Smith. The house rule always picks one, even if you meant the other.

### Flex and Bison
**Meaning:** Two classic code generators used together. Flex turns regular expression rules into a lexer, and Bison turns a grammar with attached actions into a parser, mostly for C and C++ projects.
**Usage:** "The config language is old Flex and Bison code, so edit the .l and .y files and never the generated C."
**Related:** lexer generator, parser generator, LALR parser, grammar
**Plain:** These tools write the part of a program that reads text for you. One cuts the text into words, the other checks how the words fit together.
**Simple:** You hand a workshop the spelling rules and the sentence rules, and it builds you a machine that reads sentences.

### Lark and PLY
**Meaning:** Parsing libraries for Python. Lark takes a grammar written in an EBNF style and builds a parse tree, while PLY is a Python take on lex and yacc where rules are defined in Python functions.
**Usage:** "For the query language, Lark is enough: write the grammar, and it hands us a tree to walk."
**Related:** parser generator, EBNF, parse tree, Flex and Bison
**Plain:** Both help a Python program understand a made-up mini language. You describe the rules of that language and the library does the reading.
**Simple:** You write down the rules of a board game once, and a referee can then check any move against them.

### Chevrotain, Nearley and Peggy
**Meaning:** Parser tools for JavaScript. Chevrotain lets you build parsers directly in code without a generation step, Nearley uses Earley parsing and can handle ambiguous grammars, and Peggy generates parsers from parsing expression grammars.
**Usage:** "We prototyped the filter syntax in Peggy, and switched to Chevrotain when we wanted better error recovery."
**Related:** parser generator, parsing expression grammar, Earley parser, abstract syntax tree
**Plain:** These are three ready-made helpers for teaching a JavaScript program to read a custom text format. They differ in how you describe the format and what kinds of rules they cope with.
**Simple:** Three kits for building the same model bridge: one you assemble by hand, one accepts odd designs, and one follows a strict instruction sheet.

### nom, pest and LALRPOP
**Meaning:** Rust parsing tools with different styles. nom combines small parser functions and is popular for binary and text formats, pest generates a parser from a PEG grammar file, and LALRPOP generates LR(1) or LALR(1) parsers.
**Usage:** "Use nom for the binary packet header, LALRPOP is overkill unless we're parsing a real language."
**Related:** parser combinator, parsing expression grammar, LR parser, procedural macro
**Plain:** These are three helpers for Rust programs that need to read structured text or data. One snaps small pieces together, the others build the reader from a written rule book.
**Simple:** You can build a sandwich by stacking ingredients one by one, or hand over a written order and let someone else assemble it.

### railroad diagram (syntax diagram)
**Meaning:** A picture of a grammar rule as tracks running from left to right through tokens and sub-rules. Every path you can follow from start to end is valid syntax, with branches for choices and loops for repetition.
**Usage:** "Put a railroad diagram next to the grammar, people read that much faster than the EBNF."
**Related:** EBNF, grammar, production rule, language specification
**Plain:** It is a drawing that shows what you are allowed to write in a language. You follow the line like a train, and any route to the end is correct.
**Simple:** A coffee order drawn as tracks: pass through size, then drink, then optionally loop through extra toppings before reaching the till.

### generalized parsing forest (SPPF)
**Meaning:** A shared packed parse forest is a compact graph holding every parse tree of an ambiguous input. Identical subtrees are stored once and alternative readings are packed into one node, which parsers such as GLR and GLL can produce.
**Usage:** "Don't expand every tree, walk the SPPF and prune the readings that fail the type check."
**Related:** ambiguous grammar, GLR parser, parse tree, disambiguation
**Plain:** Some sentences can be understood in several ways. This structure keeps all the readings at once without writing the shared parts over and over.
**Simple:** A trip planner draws the common road once and only forks the map where the routes differ, instead of printing a full map per route.

### Brzozowski derivative parsing
**Meaning:** A matching technique that, after reading each character, rewrites the regular expression or grammar into one describing what may still follow. The input is accepted if the final expression can match the empty string.
**Usage:** "The derivative approach gives us a DFA almost for free, every simplified derivative is just another state."
**Related:** regular expression, DFA, lexer generator, term rewriting
**Plain:** Each time a letter is read, the pattern is shortened to what is still expected. If nothing more is required at the end, the text fits.
**Simple:** With a shopping list, you cross off each item as it lands in the cart. You're done when nothing required is left.

### DFA minimization (Hopcroft's algorithm)
**Meaning:** Shrinking a deterministic finite automaton to the fewest states that accept the same strings, by merging states that can't be told apart. Hopcroft's algorithm does this by repeatedly splitting groups of states that behave differently.
**Usage:** "After DFA minimization the lexer tables dropped to a fraction of their size."
**Related:** finite automaton, lexer generator, subset construction, transition table
**Plain:** A machine that recognizes words often has several steps that do exactly the same job. Merging them gives a smaller machine with identical answers.
**Simple:** Two hallway doors lead to the same rooms in every situation, so you keep one door and remove the other.

### lossless syntax tree (red-green tree)
**Meaning:** A syntax tree that keeps every character of the source, including spaces and comments, so the original file can be reproduced exactly. The red-green design uses immutable shared green nodes with positions and parent links supplied by a thin red layer.
**Usage:** "The refactoring tool needs a lossless syntax tree, otherwise every rename throws away the comments."
**Related:** abstract syntax tree, concrete syntax tree, incremental parsing, language server
**Plain:** It is a structured map of code that forgets nothing, not even blank spaces and notes. Editing tools can change one part and leave the rest exactly as written.
**Simple:** A photocopy with labeled sections keeps the coffee stains and margin notes, unlike a summary that only keeps the main points.

### high-level IR (HIR) and mid-level IR (MIR)
**Meaning:** Compiler representations between the syntax tree and machine-oriented code. HIR stays close to the source with names resolved and some sugar removed, while MIR breaks functions into simpler statements and basic blocks that suit analysis and optimization.
**Usage:** "The borrow checker works on MIR, so look there if the HIR seems fine."
**Related:** intermediate representation, lowering, abstract syntax tree, control flow
**Plain:** A compiler rewrites your program in stages. The first form still looks like your code, the later one is broken into small plain steps that are easier to examine.
**Simple:** A recipe goes from the cookbook text, to a tidied outline, to a numbered list of single actions that anyone could follow.

### literal suffix (numeric literal suffix)
**Meaning:** Letters attached to a number in source code, such as 10u or 3.0f in C, that tell the compiler which type the constant has. It affects overload choice, precision and how arithmetic behaves.
**Usage:** "Add the f suffix, or that constant is a double and the whole expression gets promoted."
**Related:** literal, type inference, implicit conversion, lexer
**Plain:** A letter after a number says what sort of number it is, for example one with less precision or one that can't be negative.
**Simple:** Writing 5 kg instead of just 5 tells the reader what kind of five you mean before they calculate with it.
