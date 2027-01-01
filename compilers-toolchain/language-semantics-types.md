# Language semantics and types

How compilers see types, scopes and the meaning of code.

### static typing vs dynamic typing
**Meaning:** Static typing checks types before the program runs, usually at compile time, while dynamic typing checks them on values during execution. Static types also give the compiler facts for optimization, which dynamic runtimes must discover by observing.
**Usage:** "With static typing this mix-up fails the build, here we only find it when the request comes in."
**Related:** type checking, type inference, gradual typing, inline caching
**Plain:** The difference is when mistakes about kinds of data are caught: before the program starts or only while it is running.
**Simple:** Checking tickets at the entrance versus checking each seat once the show has started.

### strong vs weak typing
**Meaning:** An informal contrast in how freely a language converts between types. Strongly typed languages reject most mismatched operations unless you convert explicitly, while weakly typed ones convert or reinterpret values on their own.
**Usage:** "That's weak typing for you, the string got turned into a number without anyone asking."
**Related:** type coercion, type cast, type safety, static typing
**Plain:** A strict language complains when you mix different kinds of data. A lax one quietly guesses what you meant.
**Simple:** One vending machine refuses a foreign coin. Another takes it, treats it as whatever fits and gives odd change.

### type system
**Meaning:** The rules a language uses to assign types to values and expressions and to decide which operations are allowed. The compiler's type checker enforces them and uses the information for overloading, memory layout and optimization.
**Usage:** "Encode the unit in the type system so nobody can add meters to seconds."
**Related:** type checking, type inference, type soundness, generics
**Plain:** It is the set of rules about what kind of thing each piece of data is and what you may do with it.
**Simple:** Shape-sorting toys only let the round block go into the round hole, so wrong fits are stopped immediately.

### type inference (Hindley-Milner)
**Meaning:** Deducing types that aren't written out from how values are used. Hindley-Milner is a classic algorithm family that finds the most general type by collecting constraints and solving them with unification, used in ML-style languages.
**Usage:** "You don't need to annotate that, type inference figures out it's a list of users."
**Related:** unification, type variable, type annotation, parametric polymorphism
**Plain:** The compiler works out what kind of data something is from the way you use it, so you don't have to say it every time.
**Simple:** If someone asks for a leash and dog food, you can tell they have a dog without being told.

### bidirectional type checking
**Meaning:** A checking method with two directions: inferring a type from an expression, and checking an expression against a type already expected from context. It handles rich type features with fewer annotations and gives clearer error locations.
**Usage:** "The lambda parameter needs no annotation because bidirectional checking pushes the expected type down into it."
**Related:** type inference, type annotation, unification, type checker
**Plain:** The compiler sometimes works out a type from the code itself and sometimes starts from what the surroundings expect and checks that the code fits.
**Simple:** You can name a puzzle piece by looking at it, or see the gap first and check whether the piece fits.

### unification
**Meaning:** Finding substitutions for type variables that make two type expressions identical, or reporting that none exist. It is the core step of many type inference algorithms, including Hindley-Milner.
**Usage:** "Unification fails here because it would need the variable to be both int and string."
**Related:** type inference, type variable, occurs check, constraint solving
**Plain:** The compiler matches two partly unknown descriptions and fills in the blanks so they become the same, if that is possible.
**Simple:** One note says "red something" and another "something car". Together they only agree if the thing is a red car.

### type variable
**Meaning:** A placeholder standing for a type that isn't fixed yet, either a generic parameter such as T or an unknown created during inference. Constraints later decide or restrict what it can be.
**Usage:** "The error mentions an unresolved type variable, so give the empty list an annotation."
**Related:** generics, type inference, unification, trait bound
**Plain:** It is a blank in a type description that gets filled in later, like an unknown in a math equation.
**Simple:** A form says "Dear ___". The blank is filled differently for each letter, but consistently within one.

### parametric polymorphism (generics)
**Meaning:** Writing a function or type once with type parameters so it works uniformly for many types while staying type checked. Compilers implement it by specializing code per type, sharing one version, or a mix of both.
**Usage:** "Make the cache generic over the value type instead of copying it for every model."
**Related:** monomorphization, type erasure, reified generics, trait bound
**Plain:** You write one recipe with a blank for the ingredient type and reuse it safely for many kinds of data.
**Simple:** A storage box design works for toys, books or shoes, and each labeled box still holds only its own kind.

### monomorphization
**Meaning:** Implementing generics by generating a separate specialized copy of the code for each concrete type it is used with. Calls can then be inlined and optimized per type, at the price of longer builds and larger binaries.
**Usage:** "Compile time exploded because monomorphization stamps out that function for thirty types."
**Related:** generics, type erasure, code bloat, static dispatch
**Plain:** The compiler makes a custom version of a general function for every kind of data you use it with. The result is fast but bigger.
**Simple:** Instead of one adjustable wrench, the workshop forges a separate fixed wrench for each bolt size you actually have.

### type erasure
**Meaning:** Compiling generic or typed code so that type information is dropped after checking, leaving one shared representation at runtime. Java generics and TypeScript types work this way, so those types can't be inspected directly while running.
**Usage:** "You can't check for a list of strings at runtime, type erasure leaves just a list."
**Related:** generics, reified generics, monomorphization, reflection
**Plain:** The types are used to check your code and then thrown away, so the running program no longer knows them.
**Simple:** A seating plan is used to set the tables and then recycled. During dinner nobody can look up who was meant where.

### reified generics
**Meaning:** Generics whose type arguments are still available at runtime, so code can inspect them or tell a list of integers from a list of strings. C# generics are reified, unlike Java's erased ones.
**Usage:** "With reified generics we can just ask for the element type, no need to pass a class object around."
**Related:** generics, type erasure, reflection, runtime type information
**Plain:** The running program still remembers what kind of items each general container was made for.
**Simple:** A jar keeps its label saying "sugar jar" even after it is sealed, so you can still check what it was meant for.

### subtyping
**Meaning:** A relation where a value of one type can be used wherever another, more general type is expected. The compiler checks it through inheritance, interface implementation or matching structure, depending on the language.
**Usage:** "Circle is a subtype of Shape, so the function accepts it without a cast."
**Related:** inheritance, variance, structural vs nominal typing, interface
**Plain:** A more specific kind of thing may stand in wherever the general kind is asked for.
**Simple:** If a sign says "vehicles allowed", a bicycle may enter, because a bicycle is a vehicle.

### variance (covariance, contravariance)
**Meaning:** Rules for how a subtype relation between types carries over to types built from them. Covariance keeps the direction, as in read-only containers, contravariance reverses it, as for function parameters, and invariance allows neither.
**Usage:** "A mutable list has to be invariant, or someone could slip a cat into your list of dogs."
**Related:** subtyping, generics, type soundness, function type
**Plain:** It decides whether a box of apples may be used where a box of fruit is wanted. The answer depends on whether you only take things out or also put things in.
**Simple:** Someone who accepts any animal can fill in where a dog sitter is needed, but a cat-only sitter can't.

### structural vs nominal typing
**Meaning:** Two ways to decide type compatibility. Structural typing accepts types with the required shape, as TypeScript mostly does, while nominal typing requires a matching or explicitly related declared name, as in Java.
**Usage:** "TypeScript is structural, so that plain object passes as a User even though it was never declared one."
**Related:** subtyping, duck typing, interface, type checking
**Plain:** One approach asks what a thing looks like, the other asks what it is officially called.
**Simple:** Any key cut to the right shape opens the lock, but a club door only admits people whose name is on the list.

### duck typing
**Meaning:** Using an object based on the methods and properties it has at runtime rather than its declared type. The runtime looks members up when called, so a missing one only fails when that line executes.
**Usage:** "It's duck typing, anything with a read method works here."
**Related:** dynamic typing, structural typing, protocol, dynamic dispatch
**Plain:** If an object can do what is asked of it, it is accepted, no matter what kind it officially is.
**Simple:** You don't ask for a driving school diploma before letting a friend push your shopping cart. Being able to push it is enough.

### gradual typing
**Meaning:** A design that lets typed and untyped code live in one program, with static checks where annotations exist and dynamic behavior elsewhere. TypeScript and Python type hints are common examples, with differing runtime guarantees.
**Usage:** "We're adopting gradual typing, so annotate the payment module first and leave the scripts alone."
**Related:** static typing, type annotation, any type, type checker
**Plain:** You can add type information little by little instead of all at once. Checked and unchecked parts work together.
**Simple:** Labeling the moving boxes that matter most while leaving the junk boxes unmarked for now.

### type soundness (type safety)
**Meaning:** The property that a program accepted by the type checker never performs the operations the type system promises to rule out. Escape hatches such as unchecked casts weaken it, and some languages trade soundness for convenience.
**Usage:** "That cast through any punches a hole in type soundness, the compiler will believe whatever we claim."
**Related:** type system, memory safety, type cast, formal semantics
**Plain:** If the checker approves your program, certain kinds of mistakes are guaranteed not to happen when it runs.
**Simple:** A fitted plug that can't go into the wrong socket protects you only as long as nobody files the pins down.

### type coercion (implicit conversion)
**Meaning:** A conversion between types that the compiler or runtime inserts without the programmer writing it, such as widening an int to a double in arithmetic. It is convenient but can lose precision or change which overload runs.
**Usage:** "The comparison is wrong because of an implicit conversion from signed to unsigned."
**Related:** type cast, integer promotion, weak typing, compiler warning
**Plain:** The language quietly changes one kind of value into another so an operation can go ahead.
**Simple:** A cashier silently rounds your amount to fit the register, which is handy until the missing cents matter.

### type cast (explicit cast)
**Meaning:** Syntax by which the programmer requests that a value be treated as or converted to another type. Depending on the cast, it produces a new value, checks the type at runtime, or only tells the compiler to trust you.
**Usage:** "Don't silence the warning with a cast, the value really can overflow a 16-bit field."
**Related:** type coercion, downcasting, type safety, reinterpretation
**Plain:** You tell the program to handle a value as a different kind, for example a decimal number as a whole number. Some information may be lost or the claim may be wrong.
**Simple:** Pouring a large drink into a small glass because you said so. Whatever doesn't fit is gone.

### type annotation
**Meaning:** A type written in the source next to a variable, parameter or return value. The compiler checks code against it and uses it to guide inference, and it documents intent for readers.
**Usage:** "Add a return type annotation so the error points at this function instead of its callers."
**Related:** type inference, type checking, gradual typing, declaration file
**Plain:** It is a note in the code saying what kind of data goes somewhere, which the computer can check.
**Simple:** A drawer labeled "batteries" tells everyone what belongs there and makes a stray fork easy to spot.

### algebraic data type (ADT, sum type)
**Meaning:** A type composed from other types as products, holding several fields together, and sums, holding exactly one of several named variants. Compilers store sum types with a tag and use it to check and compile pattern matching.
**Usage:** "Model the result as a sum type, either a value or an error, never both."
**Related:** pattern matching, exhaustiveness checking, tagged union, enum
**Plain:** It lets you say a value is one of a fixed set of options, each carrying its own details.
**Simple:** A delivery is either at home with an address or at a pickup point with a code, never a muddle of both.

### pattern matching compilation
**Meaning:** Translating match arms with nested patterns into efficient code, usually a decision tree or jump table that tests each part of the value as few times as practical. The same analysis finds unreachable arms.
**Usage:** "The compiler turns that long match into a jump on the tag, so reordering arms for speed is pointless."
**Related:** algebraic data type, exhaustiveness checking, jump table, decision tree
**Plain:** The compiler turns a list of cases into a quick series of checks that finds the right one without trying them all one by one.
**Simple:** Sorting mail by country first, then city, then street, instead of comparing every letter against every full address.

### exhaustiveness checking
**Meaning:** A compile-time check that a match or switch handles every possible value of the matched type. Depending on the language, a missing case is an error or a warning, which catches forgotten variants when a type grows.
**Usage:** "Don't add a catch-all, or exhaustiveness checking can't tell us where to handle the new variant."
**Related:** pattern matching, algebraic data type, compiler warning, enum
**Plain:** The compiler makes sure you have covered every possible option and tells you which one you forgot.
**Simple:** A checklist that refuses to be signed off while any box is still empty.

### null safety (nullable types)
**Meaning:** A type system feature that distinguishes values that may be null from those that never are, and requires a check before using a nullable one. The guarantee can be weakened by unchecked operators or interop with older code.
**Usage:** "The type is nullable, so the compiler won't let you call that without checking first."
**Related:** flow-sensitive typing, option type, null pointer dereference, static analysis
**Plain:** The compiler keeps track of which values might be empty and forces you to deal with that before using them.
**Simple:** A parcel marked "may be empty" must be opened and checked before you promise anyone what's inside.

### flow-sensitive typing (type narrowing)
**Meaning:** Refining a variable's static type at points in the code based on earlier checks, such as treating a value as a string after testing for it. The compiler follows control flow and drops the refinement when a change could invalidate it.
**Usage:** "Inside that if, type narrowing knows it's not null, so no assertion needed."
**Related:** null safety, union type, type guard, data-flow analysis
**Plain:** After you check what something is, the compiler remembers the answer for that part of the code.
**Simple:** Once you've peeked in the box and seen a cat, you handle it as a cat until someone could have swapped it.

### type class and trait resolution
**Meaning:** The compiler's search for the implementation that satisfies a type class or trait requirement for a particular type. It follows generic bounds and blanket implementations, and reports ambiguity, overlap or a missing instance.
**Usage:** "Trait resolution fails because nothing implements that trait for a reference to your type."
**Related:** trait, generics, overload resolution, static dispatch
**Plain:** When code needs a type to have some ability, the compiler looks up where that ability was defined for it.
**Simple:** Needing a plumber for an old house, you search the directory for someone listed as handling exactly that kind of pipe.

### dependent type
**Meaning:** A type that depends on a value, such as a vector whose type includes its length. It lets the type checker verify much stronger properties, often requiring proofs and evaluating expressions during checking.
**Usage:** "With dependent types, appending two vectors has a type that states the summed length."
**Related:** type system, proof assistant, refinement type, formal verification
**Plain:** The description of a thing can mention actual numbers, such as a list of exactly three items, and the compiler checks it.
**Simple:** An egg carton for exactly six eggs is a different product from one for twelve, and a seventh egg has nowhere to go.

### linear and affine types
**Meaning:** Types that restrict how often a value is used: a linear value exactly once, an affine value at most once. They let compilers track ownership of resources, and Rust's move rules are close to affine typing.
**Usage:** "The handle is affine, so once you pass it to close you can't touch it again."
**Related:** ownership, move semantics, borrow checker, RAII
**Plain:** Some values can be handed over only once. This stops the program from using something that was already given away or used up.
**Simple:** A concert ticket is torn at the door and can't be used again, though you may also never use it at all.

### effect system
**Meaning:** An extension of a type system that records what a function may do besides returning a value, such as I/O, mutation or throwing. The compiler can then require callers to handle or declare those effects.
**Usage:** "The effect system stops us from calling that network function inside a pure one."
**Related:** type system, pure function, checked exceptions, effect handler
**Plain:** The code states which side actions a function may perform, and the compiler makes sure nothing sneaks in.
**Simple:** A food label lists allergens, so you know what else comes with the snack before you open it.

### lifetime (lifetime analysis)
**Meaning:** The span of program execution during which a reference must remain valid. A compiler such as Rust's analyzes lifetimes to reject code where a reference could outlive the data it points to, without runtime cost.
**Usage:** "The borrow doesn't live long enough, return an owned string instead."
**Related:** borrow checker, ownership, dangling pointer, escape analysis
**Plain:** The compiler tracks how long something stays available and refuses code that might use it after it is gone.
**Simple:** An event pass may not be dated past the last day of the event. The office spots such a pass when printing it, before anyone uses it.

### RAII (destructor insertion)
**Meaning:** Resource Acquisition Is Initialization ties a resource to an object's lifetime. The compiler inserts destructor calls on every way out of a scope, including early returns and exceptions, so cleanup isn't forgotten.
**Usage:** "Wrap the file handle in a class and let RAII close it, even when we throw."
**Related:** destructor, stack unwinding, smart pointer, ownership
**Plain:** When an object goes away, its cleanup happens automatically because the compiler adds that step for you.
**Simple:** A hotel key card that switches off the lights by itself when you pull it out on leaving.

### copy elision (RVO, NRVO)
**Meaning:** Omitting copies or moves by constructing an object directly in its final destination, such as the caller's storage for a return value. Since C++17 some cases are guaranteed, while named return value optimization (NRVO) remains optional.
**Usage:** "Don't wrap the return in std::move, it blocks copy elision."
**Related:** move semantics, return value optimization, constructor, calling convention
**Plain:** Instead of building something and then copying it to where it belongs, the compiler builds it there in the first place.
**Simple:** Assemble the wardrobe in the bedroom rather than building it in the hallway and carrying it in.

### move semantics
**Meaning:** Language rules for transferring ownership of resources from one object to another instead of duplicating them. The compiler picks move operations for temporaries or explicitly marked values, and in some languages forbids using the source afterwards.
**Usage:** "Move the buffer into the worker, copying megabytes per message makes no sense."
**Related:** copy elision, ownership, rvalue reference, linear and affine types
**Plain:** The contents are handed over to a new owner rather than copied, which is much cheaper for large things.
**Simple:** Giving a friend your whole photo album instead of reprinting every picture for them.

### static dispatch vs dynamic dispatch
**Meaning:** Static dispatch picks the function to call at compile time, allowing inlining. Dynamic dispatch picks it at runtime from the actual object, typically through a virtual table, which is more flexible but harder to optimize.
**Usage:** "Use generics for static dispatch in the inner loop and a trait object for the plugin list."
**Related:** virtual method table, devirtualization, monomorphization, inlining
**Plain:** Either the compiler already knows which function will run, or the program decides it at the moment of the call.
**Simple:** Dialing a number you know by heart versus asking the front desk to connect you to whoever is on duty.

### dispatch (method dispatch)
**Meaning:** The process of deciding which function body a method call runs, based on the receiver's type and the language's rules. Compilers implement it with direct calls, virtual tables, lookup caches or runtime name searches.
**Usage:** "Dispatch goes by the runtime class here, so the override in the subclass wins."
**Related:** virtual method table, inline caching, static dispatch vs dynamic dispatch, overload resolution
**Plain:** When the same command name exists for several kinds of objects, this is how the program picks the right version.
**Simple:** Saying "speak" to a dog and to a parrot: the same request leads to a different sound depending on who hears it.

### multiple dispatch
**Meaning:** Choosing a method based on the runtime types of several arguments, not just the first or receiver. Languages such as Julia build on it and specialize compiled code for the argument types seen.
**Usage:** "With multiple dispatch we add a collide method for ship and asteroid without touching either type."
**Related:** method dispatch, overloading, visitor pattern, specialization
**Plain:** Which version of a function runs depends on the kinds of all the things you give it, not only one of them.
**Simple:** The rule for rock meeting paper differs from rock meeting scissors. You need to look at both hands.

### closure (closure compilation)
**Meaning:** A function together with the variables it captures from its surroundings. The compiler turns it into code plus an environment record, allocating it on the heap when the closure may outlive the enclosing call.
**Usage:** "That closure captures the whole request object, so it stays alive as long as the callback does."
**Related:** free variable, escape analysis, lambda lifting, first-class function
**Plain:** It is a function that remembers the values around it from where it was created, even after that place has finished.
**Simple:** A note saying "water my plants" with the spare key taped to it, so whoever gets it later can still get in.

### first-class function
**Meaning:** A function that can be used like any other value: stored in variables, passed as an argument and returned. Supporting this requires the compiler to represent functions as data and often to handle captured variables.
**Usage:** "Functions are first-class here, so just put the handlers in a map."
**Related:** closure, higher-order function, function pointer, lambda expression
**Plain:** A piece of behavior can be passed around like a number or a piece of text.
**Simple:** A recipe card can be filed, handed to a friend or swapped, just like any other card.

### higher-order function
**Meaning:** A function that takes functions as arguments or returns them, such as map or filter. Compiled naively it makes indirect calls, so optimizers try to inline both it and the passed function.
**Usage:** "Map looks costly here, but the compiler inlines the higher-order function and you get a plain loop."
**Related:** first-class function, closure, inlining, deforestation
**Plain:** It is a function that accepts another function as input or hands one back.
**Simple:** A washing machine that takes whichever program card you insert and carries out those steps on the laundry.

### lexical vs dynamic scope
**Meaning:** Under lexical scope a name refers to the binding visible where the code is written. Under dynamic scope it refers to the most recent binding in the chain of active calls, which only runtime can determine.
**Usage:** "It's lexically scoped, so the callback sees the variable from where it was defined, not from who calls it."
**Related:** closure, name resolution, shadowing, binding
**Plain:** The question is whether a name is looked up by where the code sits on the page or by who called it while running.
**Simple:** "The kitchen" can mean the one in the house where the note was written, or the one wherever the reader happens to be standing.

### scope (lexical scope, block scope)
**Meaning:** The region of source code in which a declared name is visible. Compilers track nested scopes in the symbol table to resolve each use to a declaration and report undefined or duplicate names.
**Usage:** "The variable is block scoped, so it doesn't exist after that closing brace."
**Related:** symbol table, name resolution, shadowing, lifetime
**Plain:** It is the part of a program where a name makes sense. Outside that part, the name means nothing or something else.
**Simple:** A nickname used within one family is understood at home, but nobody at work knows whom you mean.

### shadowing
**Meaning:** Declaring a name in an inner scope, or later in some languages, that hides an existing one with the same name. Name resolution picks the newest visible declaration, and linters often warn because it can cause subtle bugs.
**Usage:** "You're shadowing the outer count inside the loop, so the total never changes."
**Related:** scope, name resolution, linter, binding
**Plain:** A new item takes the same name as an older one, and for a while only the new one is seen.
**Simple:** When a second Sam joins the team meeting, "Sam" means the one in the room, not the one at head office.

### namespace (name mangling context)
**Meaning:** A named scope that groups declarations so equal short names don't clash. The compiler resolves qualified names against it and, in languages such as C++, encodes it into the mangled symbol the linker sees.
**Usage:** "Put it in our own namespace, otherwise its symbol collides with the library's init function."
**Related:** name mangling, scope, symbol collision, module
**Plain:** It is a labeled group for names, so two things can share a short name without being confused.
**Simple:** Two streets can both have a number 12, because the street name tells them apart.

### evaluation strategy (call by value, by reference, by name)
**Meaning:** The language rule for when arguments are evaluated and what the called function receives. Call by value passes a copy of the result, by reference gives access to the caller's variable, and by name re-evaluates the expression at each use.
**Usage:** "Java passes object references by value, so reassigning the parameter doesn't affect the caller."
**Related:** lazy evaluation, thunk, calling convention, side effect
**Plain:** It settles whether a function gets a copy of your data, the original itself, or the unsolved question to work out when needed.
**Simple:** Handing a friend a photocopy, your actual notebook, or just instructions on where to look each time they want the answer.

### lazy evaluation (thunk creation)
**Meaning:** Delaying an expression until its value is needed and then remembering the result. The compiler represents the pending computation as a thunk, and strictness analysis removes thunks where evaluating early is safe.
**Usage:** "The memory growth is a pile of unevaluated thunks from that lazy fold."
**Related:** thunk, strictness analysis, memoization, evaluation strategy
**Plain:** Work is put off until somebody actually needs the answer, and never done if nobody asks.
**Simple:** You don't look up the bus timetable until you're about to leave, and once you know it you don't look again.

### short-circuit evaluation
**Meaning:** Evaluating the right operand of a logical AND or OR only if the left one doesn't already decide the result. Compilers implement it with branches, and code often relies on it to guard unsafe accesses.
**Usage:** "The null check comes first, short-circuit evaluation keeps us from dereferencing it."
**Related:** control flow, side effect, boolean expression, branch
**Plain:** If the first half of a yes or no question already settles it, the second half isn't even looked at.
**Simple:** To enter you need a ticket and a bag check. Without a ticket, nobody bothers opening your bag.

### metaprogramming
**Meaning:** Writing code that generates, inspects or transforms other code, during compilation with macros, templates or compile-time execution, or at runtime with reflection. It removes repetition but can make errors and build times harder to manage.
**Usage:** "The metaprogramming here saves fifty lines and costs us unreadable error messages."
**Related:** macro, template, reflection, code generation
**Plain:** It means writing programs that write or change program code for you.
**Simple:** Instead of writing a hundred similar invitations by hand, you build a little press that prints them from a guest list.

### hygienic macro
**Meaning:** A macro whose expansion can't accidentally capture or clash with names at the place of use. The compiler tracks where each identifier came from, so a temporary inside the macro stays separate from the caller's variables.
**Usage:** "The macro's temp can't overwrite yours, Rust's macro_rules is hygienic for local variables."
**Related:** macro expansion, scope, shadowing, procedural macro
**Plain:** A code shortcut that keeps its own private names, so it doesn't accidentally mix them up with yours.
**Simple:** A visiting painter brings their own labeled brushes and never grabs the ones already in your drawer.

### procedural macro (proc macro)
**Meaning:** In Rust, a macro implemented as a function in a separate crate that receives a token stream at compile time and returns new code. It covers custom derives, attribute macros and function-like macros.
**Usage:** "The derive is a proc macro, expand it to see what it generated."
**Related:** macro expansion, token stream, derive macro, cargo expand
**Plain:** It is a small program that runs while your code is being built and writes extra code into it.
**Simple:** A stamping machine in a print shop reads your order and prints the repetitive parts of the form for you.

### reflection (runtime type information)
**Meaning:** A program's ability to examine types, fields and methods while running, and sometimes to call or change them. It needs the compiler or runtime to keep metadata, which adds size and can block optimizations or dead code removal.
**Usage:** "The field got trimmed away because only reflection uses it, so add a keep rule."
**Related:** runtime type information, metadata, serialization, tree shaking
**Plain:** The program can look at itself while running, for example to list what properties an object has.
**Simple:** Reading the ingredient label on a jar you're holding, without knowing in advance what was inside.

### RTTI (run-time type information, -fno-rtti)
**Meaning:** Type data a C++ compiler emits so that dynamic_cast on polymorphic types and typeid work at runtime. The -fno-rtti flag leaves it out to save space, which disables those features.
**Usage:** "We build with -fno-rtti, so swap the dynamic_cast for our own type tag."
**Related:** dynamic_cast, typeid, virtual method table, code size
**Plain:** The program carries small records saying what kind each object really is. Leaving them out makes it smaller but it can no longer ask that question.
**Simple:** Name tags at a conference help you check who someone is. Skipping them saves printing, but then you can't check.

### coroutine lowering (async/await state machine)
**Meaning:** The compiler transformation that turns a suspendable function into a state machine. Local variables that live across a suspension point are stored in a frame object, and each resume jumps to the state after the last await.
**Usage:** "That future is huge because coroutine lowering has to keep the whole buffer across the await."
**Related:** coroutine, state machine, event loop, lowering
**Plain:** The compiler rewrites a function that can pause so that it remembers where it stopped and what it was holding, then continues from there.
**Simple:** A bookmark with notes on it lets you close a puzzle book and pick up the same puzzle later.

### green threads and goroutines
**Meaning:** Lightweight threads scheduled by a language runtime instead of the operating system, with small stacks and cheap switching. Go's goroutines are multiplexed onto OS threads, and compiler and runtime cooperate on stack growth and preemption.
**Usage:** "Spawning a goroutine per connection is fine, they're cheap compared to OS threads."
**Related:** scheduler, coroutine, event loop, OS thread
**Plain:** They are very small tasks that the program itself juggles, so you can have huge numbers of them at once.
**Simple:** A few taxis serve many short rides in turn, instead of buying one car for every passenger.

### operational semantics
**Meaning:** A formal description of a language that defines how programs execute as rules for individual steps or for evaluating expressions to results. It is used to specify behavior precisely and to prove properties such as type soundness.
**Usage:** "Write the small-step operational semantics first, then the soundness proof has something to stand on."
**Related:** denotational semantics, type soundness, formal specification, abstract machine
**Plain:** It explains what a program means by stating exactly what happens at each step when it runs.
**Simple:** The rules of chess say which move is allowed from each position and what the board looks like afterwards.

### denotational semantics
**Meaning:** A formal method that gives each program construct a mathematical object, typically a function, as its meaning. The meaning of a whole is built from the meanings of its parts, independent of execution steps.
**Usage:** "In denotational semantics those two loops are equal because they denote the same function."
**Related:** operational semantics, formal specification, domain theory, compositionality
**Plain:** It describes what a program means as a piece of math, focusing on what comes out for what goes in.
**Simple:** Describing a vending machine by which item each button gives, without mentioning any of the gears inside.

### language specification
**Meaning:** The document that defines a language's syntax, static rules and runtime behavior, including what is left implementation-defined or undefined. Compiler writers implement against it and use it to decide whether something is a bug.
**Usage:** "Check the language specification before calling it a compiler bug, that order is unspecified."
**Related:** undefined behavior, reference implementation, grammar, conformance test
**Plain:** It is the official rule book saying what code means and what every compiler has to do with it.
**Simple:** A sports rule book settles arguments about whether a move was allowed or the referee got it wrong.

### reference implementation
**Meaning:** A compiler or interpreter treated as the authoritative example of how a language behaves. Where no precise specification exists it effectively defines the language, and other implementations copy even some of its quirks.
**Usage:** "The docs are vague here, so we match whatever the reference implementation does."
**Related:** language specification, CPython, conformance test, differential testing
**Plain:** It is the version everyone compares against to see how the language is supposed to act.
**Simple:** A master copy of a key: new copies are judged by whether they open the same doors it does.

### unsafe code (unsafe block)
**Meaning:** A marked region or function where extra operations are allowed that the compiler can't verify, such as dereferencing raw pointers. Memory safety there depends on the programmer upholding the rules, and other checks still apply.
**Usage:** "Keep the unsafe block tiny and write down why that pointer is always valid."
**Related:** memory safety, raw pointer, borrow checker, undefined behavior
**Plain:** It is a fenced-off part of the code where you tell the compiler you will take responsibility for something it can't check.
**Simple:** Removing the safety guard on a saw for one special cut: allowed, but your fingers are now your own job.

### aliasing (mutable aliasing)
**Meaning:** Two or more references or pointers referring to the same memory. Possible aliasing limits what a compiler may reorder or cache, and languages such as Rust forbid aliasing a mutable reference with other live references.
**Usage:** "The compiler reloads it every iteration because the output pointer might alias the input."
**Related:** alias analysis, borrow checker, restrict keyword, points-to set
**Plain:** Two names lead to the same stored value, so changing it through one changes what the other sees.
**Simple:** Two remotes control one television. You can't assume the channel stayed put just because you didn't touch your remote.

### foreign function interface (FFI)
**Meaning:** The mechanism for calling functions written in another language, most often through the C calling convention. The two sides must agree on types, memory layout, ownership and error handling, which the compiler often can't check.
**Usage:** "The crash is on the FFI boundary, we're freeing memory the C library still owns."
**Related:** calling convention, ABI, language binding, marshaling
**Plain:** It lets code written in one programming language use code written in another.
**Simple:** Two companies that speak different languages agree on one standard order form so they can do business.

### language binding (bindgen)
**Meaning:** Wrapper code that exposes a library written in one language to another, translating types and calls. Tools generate it from headers or interface files, and bindgen creates Rust declarations from C headers.
**Usage:** "Don't hand-write those structs, let bindgen generate the binding from the header."
**Related:** foreign function interface, header file, ABI, code generation
**Plain:** It is the connecting layer that lets one programming language use a library made for another.
**Simple:** A travel adapter printed to match the exact plug you have, so nobody has to rewire the device.

### edition (Rust edition)
**Meaning:** An opt-in variant of the Rust language, chosen per crate, that may change syntax or rules in ways older code wouldn't accept. Crates on different editions still link together, and cargo fix helps with migration.
**Usage:** "Run cargo fix --edition first, then bump the edition in Cargo.toml."
**Related:** language specification, cargo, backward compatibility, crate
**Plain:** A project picks which generation of the language rules it follows, so old code keeps working while new code gets improvements.
**Simple:** A game offers updated house rules, but each table decides when to switch and everyone can still play in the same hall.

### syntactic sugar
**Meaning:** Syntax that makes code nicer to write without adding new capability, because the compiler can rewrite it into more basic constructs. Desugaring happens early so later stages handle fewer forms.
**Usage:** "The for loop is syntactic sugar, it becomes a while loop over an iterator in the next IR."
**Related:** desugaring, lowering, abstract syntax tree, macro
**Plain:** It is a shorter, friendlier way of writing something that could be written out longer.
**Simple:** Writing "etc." saves ink, and any reader can expand it into the full meaning.

### orthogonality (language design)
**Meaning:** A design quality where independent features can be combined in every sensible way without special restrictions. It makes a language easier to learn and specify, though compiler writers must support all the combinations.
**Usage:** "Generics don't work on that kind of function, which is a gap in orthogonality."
**Related:** language specification, language feature, composability, syntactic sugar
**Plain:** Features fit together freely, so learning each one once lets you mix them without memorizing exceptions.
**Simple:** Building bricks where every color comes in every shape and all of them snap together.

### recursion and stack depth
**Meaning:** Each recursive call normally adds a stack frame, so deep recursion can overflow the stack. Compilers can turn some tail calls into jumps, but only a few languages guarantee it.
**Usage:** "A deeply nested file blows up our recursive descent parser, cap the stack depth."
**Related:** tail call optimization, stack overflow, stack frame, recursive descent parser
**Plain:** When a function keeps calling itself, each unfinished call takes up a bit of memory, and too many at once crash the program.
**Simple:** Stacking a new tray for every unfinished errand. Eventually the pile reaches the ceiling and topples.
