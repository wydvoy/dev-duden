### static typing (static type system)
**Meaning:** Type checking is performed at compile time; type errors are caught before the program runs, enabling early bug detection and better tooling.
**Usage:** "Rust's static type system catches mismatched types before the code even compiles."
**Related:** dynamic typing, gradual typing, type inference, soundness
**Plain:** Types are checked before the program runs. Mistakes like adding a number to a word are reported early, and editors can offer better help.
**Simple:** A spell-checker underlines a wrong word before you hit Send, so the mistake never reaches anyone.

### dynamic typing (dynamic type system)
**Meaning:** Type checking is performed at runtime; values carry type information and the runtime dispatches operations based on the actual type.
**Usage:** "Python's dynamic type system lets you write flexible code without declaring types up front."
**Related:** static typing, gradual typing, duck typing, late binding
**Plain:** Types are checked while the program runs. Each value carries its own type, and the program decides what an operation does based on the actual value it has.
**Simple:** A vending machine tests each coin as it drops in and only then decides whether to accept it.

### generics (generics / parametric polymorphism)
**Meaning:** Type parameters that allow writing code that works for multiple types without re-compiling for each one; provides type safety at use-site.
**Usage:** "Vec<T> in Rust is a generic type that works for any T that implements the required traits."
**Related:** parametric polymorphism, type variable, template, code reuse
**Plain:** Code written with a placeholder for a type, so the same code works for many types while still checking that each use fits.
**Simple:** A labeled storage box for any one kind of item: set it to toys, and socks get rejected.

### parametric polymorphism (parametric polymorphism)
**Meaning:** Polymorphism where a function or type is written generically over one or more type parameters; the same code operates on values of any type.
**Usage:** "Haskell's map function is parametrically polymorphic over the element type."
**Related:** generics, type variable, ad-hoc polymorphism, bounded quantification
**Plain:** A function or type written once with type placeholders, so exactly the same code works on values of any type.
**Simple:** A conveyor belt moves boxes along without opening them, whether they hold shoes, books or apples.

### variance (variance)
**Meaning:** How subtyping between type arguments relates to subtyping between composite types; covariant, contravariant, and invariant.
**Usage:** "Array<Dog> is covariant in Dog, so Array<Dog> is a subtype of Array<Animal>."
**Related:** contravariance, invariance, subtyping, bounded type
**Plain:** The rule for whether a container of a narrower type can stand in for a container of a broader type. The answer can be yes, reversed, or neither.
**Simple:** Is a basket of apples a basket of fruit? It depends on whether people only take fruit out, or also put fruit in.

### covariance (covariance)
**Meaning:** If S is a subtype of T, then Container<S> is a subtype of Container<T>; allows more-derived types to be used where base types are expected.
**Usage:** "Read-only container is covariant so List<Out> works with List<In> when Out extends In."
**Related:** variance, contravariance, invariance, subtype
**Plain:** When one type is a more specific kind of another, a container of the specific type can be used where a container of the general type is expected.
**Simple:** A display case of apples can be shown wherever a display of fruit is wanted, since viewers only look.

### contravariance (contravariance)
**Meaning:** If S is a subtype of T, then Container<T> is a subtype of Container<S>; reverses the subtyping direction for type arguments.
**Usage:** "Function parameter types are contravariant so (Animal) -> void is a subtype of (Dog) -> void."
**Related:** variance, covariance, invariance, subtype
**Plain:** When one type is a more specific kind of another, the relationship flips for the container: something handling the general type can be used where one for the specific type is expected.
**Simple:** Any vet can stand in when a dog vet is needed, because a vet who treats every animal can treat dogs.

### invariance (invariance)
**Meaning:** Container<S> and Container<T> are unrelated types even if S and T have a subtype relationship; no automatic subtyping through the container.
**Usage:** "Java's generic classes are invariant by default so List<Animal> is not a subtype of List<Dog>."
**Related:** variance, covariance, contravariance, generic
**Plain:** Two containers count as unrelated types even when their contents are related, so neither can automatically stand in for the other.
**Simple:** A pen for dogs can't be called a pen for any animal, or someone could put a cat in it.

### traits (trait / interface)
**Meaning:** A named collection of methods and associated type information that a type can implement; provides a form of behavioral subtyping without inheritance.
**Usage:** "In Rust, a trait defines shared functionality; types implement it with the `impl` block."
**Related:** interface, protocol, capability, structural typing
**Plain:** A named set of abilities (methods) a type can promise to provide. Any type that provides them can be used where those abilities are needed, without sharing a parent type.
**Simple:** Anything with a play button, whether phone, radio or toy, can play the song at the party.

### type inference (type inference)
**Meaning:** The compiler automatically deduces the types of expressions and variables without explicit annotations; preserves readability while keeping safety.
**Usage:** "TypeScript can infer the return type from the function body, so you don't need to annotate it."
**Related:** static typing, type annotation, Hindley-Milner, local inference
**Plain:** The compiler works out the types of values and variables on its own, so you write fewer type labels while still getting type checks.
**Simple:** You write 3 plus 4, and the calculator knows they're numbers without you labeling them.

### dependent types (dependent type)
**Meaning:** Types that depend on values; enables encoding richer invariants in the type system, such as array lengths or matrix dimensions.
**Usage:** "In Idris, a vector's type includes its length so the compiler prevents out-of-bounds access."
**Related:** refinement type, indexed type, theorem proving, propositional equality
**Plain:** Types that can include actual values, such as a list type that records its exact length, letting the compiler check richer rules like never reading past the end.
**Simple:** An egg carton labeled holds exactly 12 refuses a thirteenth egg before you even try.

### algebraic data types (ADT)
**Meaning:** A composite type formed by combining other types via product (struct/record) and sum (enum/variant) constructors; enables pattern matching.
**Usage:** "Rust's enums are algebraic data types; `Option<T>` is `None | Some(T)`."
**Related:** sum type, variant, constructor, pattern matching
**Plain:** Types built by combining others in two ways: bundling several values together, or choosing one of several options. Programs can then check which form a value has.
**Simple:** A meal deal is a burger and a drink and a side; for the side you pick either fries or salad.

### sum type (sum type)
**Meaning:** A type that represents a value as one of several possible variants; each variant can carry different data; also called tagged union or variant.
**Usage:** "The `Either` type is a sum type: Left(value) or Right(value), used for error handling."
**Related:** algebraic data type, tag, discriminant, variant
**Plain:** A type whose value is exactly one of several named options, each able to carry its own kind of data.
**Simple:** A parcel is either Delivered, with a time, or Lost, with a note. It's always just one.

### product type (product type)
**Meaning:** A type that combines multiple values into one; the total number of possible values is the product of the individual types' possibilities.
**Usage:** "A struct with a name field (string) and age field (int) is a product type with 2^32 * |string| possibilities."
**Related:** algebraic data type, record, struct, tuple
**Plain:** A type that bundles several values together. Its number of possible values equals the possibilities of each part multiplied together.
**Simple:** A shirt order needs a size and a color. Three sizes times four colors gives twelve possible orders.

### null safety (null safety)
**Meaning:** Language features that prevent null dereferences by making the absence of a value explicit in the type system; often via Option/Maybe types.
**Usage:** "Kotlin's null safety distinguishes between String and String?, eliminating NullPointerException at compile time."
**Related:** Option type, Maybe, union type, type system
**Plain:** Language features that make 'no value' an explicit part of a type, so the program must handle missing values instead of crashing when one is used.
**Simple:** A form marks the middle name box Optional, so the office checks whether it's blank before printing it.

### union type (union type)
**Meaning:** A type that can be one of several specified types; the set of allowed values is the union of the alternatives.
**Usage:** "A JSON parser might return String | null to represent a field that may be absent."
**Related:** sum type, variant, tag, discriminated union
**Plain:** A type whose values may be any one of several listed types, for example either text or nothing.
**Simple:** A parking spot takes a car or a motorbike. Either is fine; a truck is not.

### option type (Option / Maybe)
**Meaning:** A sum type that wraps a value or represents absence; eliminates nil from ordinary code paths and forces handling of both cases.
**Usage:** "In Rust, `Option<T>` is either `Some(value)` or `None`, forcing the caller to handle the missing case."
**Related:** null safety, union type, pattern matching, sum type
**Plain:** A type that either holds a value or explicitly says there is none. Code using it must handle both possibilities.
**Simple:** A gift box is either empty or holds a present, so you open it before thanking anyone.

### maybe type (Maybe)
**Meaning:** A polymorphic type representing an optional value; some languages call it Option, Others Maybe; used for null-safe code.
**Usage:** "Haskell's Maybe a is Nothing or Just a; functions must handle the Nothing case to type-check."
**Related:** Option type, null safety, Nothing, sum type
**Plain:** A type representing a value that may be missing: it holds either nothing or exactly one value. Some languages call it Option.
**Simple:** A mailbox either has a letter or nothing; you check before reading.

### refinement type (refinement type)
**Meaning:** A type enriched with a predicate or logical constraint; allows expressing fine-grained invariants such as "positive integer" or "non-empty string."
**Usage:** "Liquid Haskell can verify that a division function's argument is never zero via refinement types."
**Related:** dependent type, dependent typing, predicate, bounded type
**Plain:** A type with an extra rule attached, such as positive numbers only or text that is not empty, which tools can check.
**Simple:** The ride sign says taller than this line. Only kids who pass that rule can board.

### bounded type (bounded type parameter)
**Meaning:** A type parameter constrained to a specific type or interface; ensures the generic code only works with types that satisfy the bound.
**Usage:** "In Java, `extends Number` bounds the type parameter to numeric subclasses."
**Related:** generic, type parameter, variance, subtyping
**Plain:** A placeholder type limited to types that meet some requirement, so the code only accepts types that have what it needs.
**Simple:** A charger accepts any phone, as long as it has the right plug.

### structural typing (structural typing)
**Meaning:** A type system that determines compatibility based on the shape or structure of values rather than their explicit name or inheritance.
**Usage:** "Duck typing at the type level: if it quacks like a Duck type, it's accepted."
**Related:** nominal typing, duck typing, row typing, structural subtyping
**Plain:** Two types count as compatible if they have the same shape, the same fields and methods, regardless of their names or family tree.
**Simple:** Any key that fits the lock opens the door; nobody checks which shop made the key.

### nominal typing (nominal typing)
**Meaning:** A type system that determines compatibility based on explicit name declarations and inheritance relationships.
**Usage:** "In Java, a class must explicitly extend or implement another to be considered its subtype."
**Related:** structural typing, class, interface, inheritance
**Plain:** Types count as compatible only if they are declared related by name, for example one is explicitly said to be a kind of the other.
**Simple:** Only people on the guest list get in, even if a stranger looks just like a guest.

### row typing (row typing)
**Meaning:** A refinement of structural typing that tracks the exact set of fields (the "row") a record type possesses.
**Usage:** "Row polymorphism lets `length` work on any record that has a `length` field, regardless of other fields."
**Related:** structural typing, record, field projection, polymorphism
**Plain:** A version of shape-based typing that tracks exactly which fields a record has, so code can require some fields while letting others pass through.
**Simple:** A coat check only needs your ticket number. Whatever else is in your pockets stays with you.

### existential type (existential type)
**Meaning:** A type that hides the specific implementation behind an abstract interface; packages a value with a hidden type.
**Usage:** "An existential `Box<T>` packs a value of any T and exposes only the shared interface."
**Related:** abstraction, packaging, hidden type, universal quantification
**Plain:** A type that hides which exact type is inside, packaging a value so others can only use it through a shared set of abilities.
**Simple:** A sealed toy box is labeled can squeak. You can squeak it without ever knowing which toy is inside.

### rank-n type (rank-n type)
**Meaning:** A type involving a universal quantifier nested inside a function type; allows higher-order polymorphism.
**Usage:** "A function accepting `forall a. a -> a` can accept identity functions over any type."
**Related:** polymorphic type, universal quantification, higher-rank, rank-2
**Plain:** A type where a function's argument must itself work for every type, not just one, enabling more flexible reuse of functions passed around.
**Simple:** A job ad asks for a translator who can handle any language, not one who knows only French.

### higher-rank type (higher-rank)
**Meaning:** A type with universal quantification nested inside a function type, such as a function accepting an argument that must work for every type. The caller can supply a polymorphic function that the recipient uses at multiple types.
**Usage:** "Our Haskell function has type (forall a. a -> [a]) -> ([Int], [Bool]) so it can wrap a number and a Boolean separately."
**Related:** rank-n type, polymorphism, universal quantification, function type
**Plain:** A function can require a helper that works with any type of value. The function receiving it can then use that same helper with different types in one call.
**Simple:** You supply a helper that wraps any value in a list. The receiving function uses it on both the number 7 and the word “cat”.

### impredicative (impredicative)
**Meaning:** A type system that allows quantification over types that themselves are quantified; controversial for consistency.
**Usage:** "System F is impredicative because it can quantify over polymorphic types in argument position."
**Related:** rank-n, System F, logical consistency, type inference
**Plain:** A type system where 'for every type' may also cover types that themselves contain 'for every type'. This is flexible but makes type checking harder.
**Simple:** A rule that works with any container may also be applied to containers holding other work-with-any-container rules.

### let-polymorphism (let-polymorphism)
**Meaning:** A restricted form of polymorphism where type variables are generalized only at let-bound definitions, not at arbitrary function calls.
**Usage:** "Hindley-Milner type system uses let-polymorphism so `let id = \\x. x in id True` type-checks."
**Related:** Hindley-Milner, prenex, rank-1, let-binding
**Plain:** A limited form of reuse where a definition becomes usable with any type only when it is given a name with let, not at every function call.
**Simple:** Once you name a recipe, you can use it with any fruit; an unnamed scribble stays tied to strawberries.

### prenex type (prenex type)
**Meaning:** A type where all quantifiers appear at the outermost level before any arrow; common in System F and ML variants.
**Usage:** "A prenex type `forall a. a -> a -> a` represents a function taking two arguments of any type."
**Related:** universal quantification, rank-1, System F, let-polymorphism
**Plain:** A type where every 'for any type' appears at the very front, before describing the function's inputs and outputs.
**Simple:** A rule card says first, players pick any color, and only then lists the game's steps.

### kind (kind)
**Meaning:** The "type of a type"; in Haskell, `*` is the kind of concrete types, `* -> *` is the kind of type constructors.
**Usage:** "Maybe has kind `* -> *` because it takes a type and returns a type."
**Related:** type constructor, *, data kind, kind inference
**Plain:** The 'type of a type'. It says whether something is a finished type or a builder that needs another type to become one.
**Simple:** A box is ready to use, but a box of ___ needs you to say what goes inside.

### type constructor (type constructor)
**Meaning:** A function at the type level that maps types to other types; often used to build containers.
**Usage:** "List is a type constructor: `List Int` is a type, and `List` has kind `* -> *`."
**Related:** kind, * -> *, functor, generic
**Plain:** A type-level function that takes types and makes new types, often used to build containers like a list of something.
**Simple:** A label printer prints List of ___; give it Books and you get List of Books.

### higher-kinded type (higher-kinded)
**Meaning:** A type constructor that takes another type constructor as a parameter; enables abstractions like monads and functors.
**Usage:** "`Functor f => f a` is a higher-kinded constraint because `f` itself is a type constructor."
**Related:** type constructor, Functor, Monad, type class
**Plain:** A type that takes another type builder as its input, not just a plain type, enabling general patterns for any kind of container.
**Simple:** A shipping service accepts any kind of container, crate or barrel, without caring what fills it.

### type class (type class)
**Meaning:** A Haskell-like overloading mechanism where functions can operate on any type that implements the class specification.
**Usage:** "The `Eq` type class provides `==` and `/=` for any type that defines equality."
**Related:** overloading, interface, trait, dictionary passing
**Plain:** A way to share one set of function names across many types: any type that provides the required operations can use them.
**Simple:** Any game with a reset button can be reset by the same remote, whether it's chess or a puzzle.

### dictionary passing (dictionary passing)
**Meaning:** A runtime technique for implementing type classes by passing an implicit record of method implementations.
**Usage:** "After resolving the Num dictionary, the compiler generates calls to the appended methods."
**Related:** type class, overloading, instance, ad-hoc polymorphism
**Plain:** A way of supporting shared behaviors by quietly passing a bundle of the needed functions alongside each call while the program runs.
**Simple:** With each recipe, the chef hands over a card listing how to chop, stir and bake for this dish.

### ad-hoc polymorphism (ad-hoc polymorphism)
**Meaning:** Polymorphism where a function can operate on different types but each implementation may differ; includes overloading and type classes.
**Usage:** "The `+` function is ad-hoc: it adds integers or concatenates strings depending on the operand types."
**Related:** function overloading, type class, coercion, parametric polymorphism
**Plain:** A function name that works on different types, but each type gets its own separate version, as with overloading.
**Simple:** Pressing play on a phone plays music; on a DVD player it plays a movie. Same button, different action.

### bounded quantification (bounded quantification)
**Meaning:** A type variable can be quantified only over types that satisfy a given bound or constraint.
**Usage:** "In Java, `extends Comparable<T>` introduces bounded quantification on the type parameter."
**Related:** generic, type parameter, variance, subtyping
**Plain:** Placeholder types are allowed only for types that meet a stated requirement.
**Simple:** A race accepts any runner, as long as they can finish a mile.

### universal quantification (universal quantification)
**Meaning:** A type variable that ranges over all types; written `forall a. ...` in System F or Haskell.
**Usage:** "`id = \\x. x` has type `forall a. a -> a` because `x` can be any type."
**Related:** rank-n type, let-polymorphism, type variable, forall
**Plain:** A type placeholder that can stand for any type at all, marked with 'for all'.
**Simple:** A mirror reflects whatever is put in front of it, cat, cup or shoe.

### kind inference (kind inference)
**Meaning:** The compiler's ability to deduce the kind of a type constructor automatically from its usage.
**Usage:** "GHC can infer that `data T a = MkT a` has kind `* -> *` without an explicit kind signature."
**Related:** kind, type constructor, * -> *, data kind
**Plain:** The compiler works out the 'type of a type' for type builders on its own, from how they are used.
**Simple:** Seeing a box marked holds one ___, you guess it needs one item to be complete.

### higher-kinded polymorphism (higher-kinded polymorphism)
**Meaning:** Polymorphism over type constructors; allows writing functions that operate on any functor or monad.
**Usage:** "`forall f m. (Functor f, Monad m) => f (m a) -> m (f a)` is higher-kinded polymorphism."
**Related:** type class, Functor, Monad, type constructor
**Plain:** Writing functions that work across any container-like type builder, not just one, such as anything that can be mapped over.
**Simple:** One instruction says wash everything inside, whether it's a basket, bucket or bag.

### type family (type family)
**Meaning:** A parametric type that can define type-level functions; supports equality constraints and associated types.
**Usage:** "A type family `F a` can associate a type with each type `a`, such as `F Int = String`."
**Related:** type-level function, associated type, kind, parametric
**Plain:** A definition that maps types to other types, like a function working on types, including types attached to a particular class.
**Simple:** A lookup chart: if the dish is pizza, serve on a plate; if soup, use a bowl.

### associated type (associated type)
**Meaning:** A type declared inside a type class or type family that is associated with a type parameter.
**Usage:** "The `Add` type class has an associated type `Sum` that represents the result of addition."
**Related:** type class, type family, associated type
**Plain:** A type declared inside a type class that depends on the type using it, for example the result type of an addition.
**Simple:** Each tool comes with matching parts: a stapler with staples, a printer with ink.

### data kind (data kind)
**Meaning:** Promoting data types to the kind level; allows type-level programming with the promoted constructors.
**Usage:** "Promoting `True` and `False` to the kind level allows kind-level conditionals."
**Related:** kind, type-level, type promotion, type constructor
**Plain:** Lifting ordinary data values up to the type level, so they can be used when writing checks and calculations about types.
**Simple:** Using On and Off switch labels as stickers on folders, so folders get sorted by those labels.

### type promotion (type promotion)
**Meaning:** Raising a data type to the kind level so its constructors can be used in type positions.
**Usage:** "Data kind `Bool` with constructors `True` and `False` enables type-level booleans."
**Related:** data kind, kind, type-level, type constructor
**Plain:** A language feature lifts ordinary data values up a level, so they can be used inside type descriptions. For example, true and false become labels that types themselves can carry.
**Simple:** Your shoe boxes normally hold shoes. Now you write "left" or "right" on the lid itself, so the box label carries the information.

### type-level function (type-level function)
**Meaning:** A construct at the type level that computes a type from other types; examples include type families and functional dependencies.
**Usage:** "A type-level function `Append` computes the concatenation of two type-level lists."
**Related:** type family, associated type, functional dependency, type computation
**Plain:** A rule written in a type description that takes some types and produces a new type, much like a normal function turns inputs into an output, but checked before the program runs.
**Simple:** A recipe card says: give me the words "apple" and "pie", and I hand back the label "apple pie".

### functional dependency (functional dependency)
**Meaning:** A constraint in a type class that relates multiple type parameters; determines one from the other.
**Usage:** "The `Add` class with fundep `a -> b` determines the result type from the argument types."
**Related:** type class, associated type, fundep, type improvement
**Plain:** A rule attached to a group of related types saying that once one type is known, another type is decided automatically. The compiler (the tool that checks and translates code) can then fill it in.
**Simple:** At a vending machine, choosing button B4 decides which snack drops. You never pick the snack separately; the button settles it.

### type improvement (type improvement)
**Meaning:** GHC's ability to deduce new type information from functional dependencies and instance contexts.
**Usage:** "From `Add Int Bool ctx`, type improvement may infer `Sum Int Bool = Maybe String`."
**Related:** functional dependency, fundep, type class, GHC
**Plain:** The Haskell compiler (the tool that checks and translates code) figures out extra facts about types by following declared rules between types, so fewer types must be written out by hand.
**Simple:** A detective knows every key on a ring opens exactly one door. Seeing the key you hold, the detective names the door without asking.

### monomorphism restriction (monomorphism restriction)
**Meaning:** A Haskell restriction that prevents generalization of a bound variable unless it has an explicit type signature.
**Usage:** "Without a type signature, `let x = head` gives `x` a monomorphic type restricted to lists."
**Related:** Haskell, generalization, type inference, ambiguity
**Plain:** A Haskell rule: a name defined without arguments and without a written type is locked to one specific type, instead of being allowed to work with many types. Writing the type explicitly lifts this lock.
**Simple:** A spare key labeled "any door" gets glued to the first lock it opens, unless you write "any door" on its tag first.

### impredicative polymorphism (impredicative polymorphism)
**Meaning:** Polymorphism where a type quantifies over polymorphic types; extends rank-n beyond first-order quantification.
**Usage:** "System F supports impredicative instantiation: `id [forall a. a -> a] id`."
**Related:** rank-n, System F, logical consistency, type inference
**Plain:** A type rule letting a placeholder type stand for types that are themselves flexible, such as "works with anything" functions, so these flexible things can be stored in lists or passed around freely.
**Simple:** A toolbox slot normally holds one specific tool. Here the slot can hold a universal adapter that still fits any bolt later.

### kind polymorphism (kind polymorphism)
**Meaning:** Type variables that range over kinds; allows writing functions that operate on type constructors of any kind.
**Usage:** "A kind-polymorphic function `id :: forall k. k -> k` works for any kind."
**Related:** kind, type variable, polymorphic, GHC extension
**Plain:** Type placeholders that can range over different shapes of types, not just plain ones. One definition then works for simple types and for type-building templates alike.
**Simple:** One label printer prints names for single jars, and also for whole spice racks that hold jars. The same printer handles both.

### open data type (open data type)
**Meaning:** A data type whose constructors can be extended from other modules; contrasted with closed data types.
**Usage:** "In OCaml, `type 'a t = ...` is open by default; new constructors can be added later."
**Related:** data type, closed data type, module, variant
**Plain:** A data type whose list of possible variants can be added to later, even from other files or parts of the program, instead of being fixed in one place.
**Simple:** A sticker album where anyone can print extra sticker slots later, so new kinds of stickers keep fitting in.

### closed data type (closed data type)
**Meaning:** A data type whose set of constructors is fixed at definition time and cannot be extended.
**Usage:** "In Haskell with GADTs, a data type can be made closed so all cases are known."
**Related:** data type, open data type, exhaustive, pattern match
**Plain:** A data type whose list of possible variants is fixed when it is defined. No other part of the program can add new variants later.
**Simple:** A traffic light has red, yellow and green. Nobody can bolt on a purple light later.

### exhaustiveness check (exhaustiveness)
**Meaning:** A compiler check that ensures all constructors of a data type are handled in a pattern match.
**Usage:** "The compiler warns about non-exhaustive patterns on `data Shape = Circle | Rectangle`."
**Related:** pattern match, constructor, compile-time, warning
**Plain:** A compiler check (done by the tool that translates code) that every possible variant of a data type is handled when code chooses what to do for each one. Missing cases trigger a warning.
**Simple:** A teacher checks the sorting bins: circles, squares, triangles. Someone forgot a bin for triangles, so the teacher points it out.

### total function (total function)
**Meaning:** A function that is defined for every possible input in its domain; partial functions are undefined for some inputs.
**Usage:** "A total function over `Maybe a` returns a value for `Nothing` as well as `Just`."
**Related:** partial function, domain, codomain, bottom
**Plain:** A function that gives back a result for every input it can be handed. Nothing it might receive makes it crash or get stuck.
**Simple:** A coin sorter takes any coin you drop in and always places it in some slot. No coin jams it.

### partial function (partial function)
**Meaning:** A function that is not defined for some inputs in its domain; may crash or return an error for those inputs.
**Usage:** "Division is a partial function: it is undefined when the divisor is zero."
**Related:** total function, domain, codomain, bottom
**Plain:** A function that has no proper result for some inputs it can be handed. For those, it may crash or report an error.
**Simple:** A calculator happily divides 10 by 2, but asked to divide 10 by 0, it shows an error.

### bottom type (bottom)
**Meaning:** The type that represents computation that never terminates or raises an error; denoted `_|_` or `Void`.
**Usage:** "In Haskell, `error 'oh no'` has type `bottom` (or `Void`)."
**Related:** bottom type, non-termination, error, _|_
**Plain:** A special type standing for a calculation that never finishes normally, because it loops forever or stops with an error. No real value of it ever appears.
**Simple:** A broken vending machine either spins forever or flashes an error. No soda ever drops out of it.

### unit type (unit type)
**Meaning:** A type with exactly one value, often denoted `()` or `Unit`; represents absence of useful information.
**Usage:** "The function `unit()` returns the unit value `()` and performs no meaningful computation."
**Related:** unit type, `()`, no value, void
**Plain:** A type that has exactly one possible value. It is used when a function must return something but has nothing useful to report.
**Simple:** A doorbell button only says "ding". Pressing it always gives the same ding, carrying no message beyond "done".

### void type (void type)
**Meaning:** A type with no values; used as the return type of functions that never return normally.
**Usage:** "The `error` function has type `String -> Void` so it never returns normally."
**Related:** unit type, `()`, no values, exceptional return
**Plain:** A type that has no values at all. Used as the return type of functions that never come back normally, for example because they always stop with an error.
**Simple:** An emergency exit door only opens outward. Walk through it and you never come back into the room.

### newtype (newtype)
**Meaning:** A Haskell-like declaration that creates a distinct type from an existing one with zero-cost abstraction.
**Usage:** "`newtype Meter = Meter Double` creates a distinct type with no runtime overhead."
**Related:** type alias, zero-cost, distinct type, phantom type
**Plain:** A declaration that wraps an existing type to create a separate, distinct type. The compiler keeps the two apart, yet the wrapper adds no extra cost when the program runs.
**Simple:** Two bottles hold the same water, but one is labeled "for plants". You can't mix them up, and the label weighs nothing.

### type alias (type alias)
**Meaning:** A textual alternative name for an existing type; no runtime cost, just syntactic sugar.
**Usage:** "`type Kilometers = Double` aliases `Double` with a more descriptive name."
**Related:** newtype, distinct type, zero-cost, type synonym
**Plain:** A second name for an existing type. Code reads more clearly, but nothing new is created: both names mean exactly the same type and can be mixed freely.
**Simple:** Your friend Robert is also called Bob. Calling him either name reaches the same person.

### type synonym (type synonym)
**Meaning:** An alias for an existing type; in most languages interchangeable with type alias.
**Usage:** "In Rust, `type Kilometers = f32` is a type synonym for `f32`."
**Related:** type alias, rename, f32, descriptive name
**Plain:** Another name for an existing type, usually the same thing as a type alias. Both names can be used interchangeably everywhere.
**Simple:** A grocery list says "soda"; your friend says "pop". Either way, the same can ends up in the cart.

### subtyping (subtype relation)
**Meaning:** A relation between types where a value of subtype S can be safely used wherever its supertype T is expected. It can be nominal, declared via inheritance, or structural, based on matching shape, and underlies variance rules.
**Usage:** "TypeScript uses structural subtyping, so any object with those fields is accepted."
**Related:** polymorphism, Liskov substitution principle, variance, structural typing
**Plain:** A rule saying one kind of data is a special case of another, so it can be used anywhere the general kind is accepted.
**Simple:** A sports car is a kind of car, so it can park in any spot marked "cars".

### type annotation (type hint)
**Meaning:** An explicit declaration of a type on a variable, parameter or return value, such as x: int in Python or x: number in TypeScript. Checkers and compilers use annotations to catch errors; in Python they are not enforced at runtime.
**Usage:** "Add type hints to the public functions so mypy can catch the None cases."
**Related:** type inference, static typing, TypeScript, type checker
**Plain:** A note written in code saying what kind of data something should hold, such as a number or text, so tools can spot mistakes.
**Simple:** A labeled bin that says "glass only" so sorting mistakes are obvious before the truck comes.

### type conversion (type cast, coercion)
**Meaning:** Converting a value from one type to another, either explicitly with a cast or conversion function, or implicitly through coercion. Conversions can lose precision or fail, and unchecked casts can break type safety.
**Usage:** "Cast to int64 before multiplying or the 32-bit value overflows."
**Related:** type safety, implicit coercion, integer overflow, type system
**Plain:** Changing a piece of data from one kind to another, like turning the text "42" into the number 42.
**Simple:** Converting a price from euros to dollars: same value idea, different form, and some rounding may happen.

### type safety
**Meaning:** The guarantee that a program cannot apply an operation to a value of an incompatible type, enforced at compile time, at runtime, or both. Memory-unsafe casts and undefined behavior break it.
**Usage:** "The API returns any, so we lose type safety at the boundary; add a schema check there."
**Related:** static typing, type system, type conversion, memory safety
**Plain:** A promise from the language that you can't accidentally treat one kind of data as another, like using text as a number.
**Simple:** A plug shaped so it only fits the right socket, so you can't plug the kettle into the phone jack.

### abstract data type
**Meaning:** A type defined by its operations and their behavior, such as push and pop for a stack, independent of how it is implemented. The same ADT can be backed by an array or a linked list.
**Usage:** "Treat the queue as an abstract data type; callers shouldn't care if it's a ring buffer."
**Related:** data structure, interface (public interface, contract), encapsulation (information hiding), stack
**Plain:** A kind of data described by what you can do with it, not by how it is stored inside.
**Simple:** A vending machine is defined by 'insert coin, pick item, get snack', whatever machinery is inside.

### boxing and unboxing
**Meaning:** Boxing wraps a value type, such as an int, in a heap-allocated object so it can be used where an object reference is required; unboxing extracts the value back. It happens implicitly in Java and C# and costs allocations.
**Usage:** "The List<Object> was boxing every int, which is why the GC was so busy."
**Related:** value type, reference type, boxing allocations (C# boxing), garbage collection (GC)
**Plain:** Putting a simple value, like a number, inside a wrapper object so it fits where objects are expected, then taking it out again.
**Simple:** Putting a single coin into a gift box so it can go on a shelf meant for boxes; it takes extra space.

### const correctness
**Meaning:** The practice of consistently marking data, parameters and methods as const when they must not modify state, so the compiler enforces read-only access. In C++ it documents intent and lets const objects call only const methods.
**Usage:** "Make getName() const; const correctness is why you can't call it on a const reference."
**Related:** mutable vs immutable (mutability), const generics, constexpr (consteval), type safety
**Plain:** Clearly marking everything that should never change, so the compiler stops any accidental change.
**Simple:** Labeling museum pieces 'look, don't touch', and having a guard who enforces it.

### duck typing
**Meaning:** Treating an object as compatible with a role if it has the required methods or properties, regardless of its declared type: if it walks like a duck and quacks like a duck. Common in Python and Ruby; structural typing is its static counterpart.
**Usage:** "Thanks to duck typing, anything with a read() method works as the input file."
**Related:** dynamic typing (dynamic type system), structural typing (structural typing), protocol, interface (public interface, contract)
**Plain:** If something can do what's needed, it's accepted, no matter what kind of thing it officially is.
**Simple:** Any object that can hold a door open counts as a doorstop: a book, a shoe or an actual doorstop.

### gradual typing (optional typing)
**Meaning:** A type system that lets statically typed and untyped code coexist in one program, with type annotations added incrementally and an any-like type marking unchecked boundaries. TypeScript and Python type hints with mypy are prominent examples.
**Usage:** "We're migrating with gradual typing: new modules are strict, old ones stay loose until touched."
**Related:** static typing (static type system), dynamic typing (dynamic type system), type annotation (type hint), top type (any, Object, unknown)
**Plain:** A way to add type checking to a program bit by bit, so checked and unchecked parts can live together.
**Simple:** Labeling a messy garage one shelf at a time, instead of having to organize everything at once.

### monomorphization
**Meaning:** A compilation strategy for generics where the compiler produces a separate, specialized copy of generic code for each concrete type used. It enables static dispatch and inlining, at the cost of larger binaries and longer compiles; Rust and C++ templates use it.
**Usage:** "Monomorphization makes the generic sort fast, but it doubled the binary size."
**Related:** generics (generics / parametric polymorphism), static dispatch (early binding), type erasure, code bloat
**Plain:** The compiler makes a dedicated copy of shared code for each kind of data it is used with, which runs fast but takes more space.
**Simple:** Printing a separate instruction booklet in each language instead of one booklet with a translator.

### nullable type (T?)
**Meaning:** A type that explicitly permits null in addition to its normal values, written T? in Kotlin, C# and Swift. With null safety, non-nullable types reject null and the compiler forces checks before using a nullable value.
**Usage:** "Make email a nullable type, since guests don't have one, and the compiler will make us check it."
**Related:** null safety, option type (Option / Maybe), null pointer dereference, type narrowing (type guard, smart cast)
**Plain:** A marking that says a value is allowed to be empty, so the program must check before using it.
**Simple:** A form field marked 'optional': whoever reads the form knows to check whether it was filled in.

### strong vs weak typing
**Meaning:** An informal scale of how strictly a language prevents operations on mismatched types: strongly typed languages reject or require explicit conversions, while weakly typed ones convert implicitly, as when JavaScript evaluates "5" - 1 to 4. It is separate from static versus dynamic typing.
**Usage:** "Python is dynamic but strongly typed, so adding a string to an int raises an error."
**Related:** static typing (static type system), dynamic typing (dynamic type system), type conversion (type cast, coercion), type safety
**Plain:** How strictly a language stops you mixing different kinds of data, like text and numbers, without saying so explicitly.
**Simple:** A strict teacher rejects an answer in the wrong units; a lenient one quietly converts it for you, sometimes wrongly.

### top type (any, Object, unknown)
**Meaning:** The type that is a supertype of every other type, so any value can be assigned to it, such as Object in Java, Any in Kotlin, or any and unknown in TypeScript. unknown is safe because it requires narrowing before use.
**Usage:** "Type the parsed JSON as unknown, not any, so we must validate it before using it."
**Related:** bottom type (never), subtyping (subtype relation), gradual typing (optional typing), type narrowing (type guard, smart cast)
**Plain:** The most general kind in a type system, which can hold any value at all.
**Simple:** A 'miscellaneous' bin that accepts anything, so you must look inside before using what you pull out.

### truthy and falsy
**Meaning:** Values treated as true or false when used in a boolean context, such as an if condition. In JavaScript, 0, "", null, undefined, NaN and false are falsy; Python also treats empty collections as falsy.
**Usage:** "An empty string is falsy, so the default kicked in even though the user cleared the field on purpose."
**Related:** type conversion (type cast, coercion), boolean (bool), nullish coalescing, JavaScript (JS, ECMAScript)
**Plain:** Some languages treat values like zero or empty text as 'no' and most other values as 'yes' when making a decision.
**Simple:** Treating an empty wallet as 'no money' and any wallet with coins as 'yes', without counting.

### type deduction (auto, var)
**Meaning:** The compiler determining a variable's or template argument's type from its initializer or call arguments, as with auto in C++, var in Java and C#, and let in Rust. It is local inference: the type is still fixed at compile time.
**Usage:** "Use auto for the iterator; type deduction gets it right and the line stays readable."
**Related:** type inference (type inference), static typing (static type system), generics (generics / parametric polymorphism)
**Plain:** The compiler works out a variable's type from the value you give it, so you don't have to write the type out.
**Simple:** Labeling a jar 'same as what's inside': pour in rice and it's a rice jar from then on.

### type erasure
**Meaning:** Removing generic type information during compilation so that at runtime all instantiations share one representation, as with Java generics where List<String> and List<Integer> are both just List. In C++ it also names a technique, like std::function, hiding concrete types behind a uniform interface.
**Usage:** "Because of type erasure you can't check instanceof List<String> at runtime."
**Related:** generics (generics / parametric polymorphism), reified generics, monomorphization, Java
**Plain:** The detailed type information used for checking is thrown away after compiling, so the running program sees only a general version.
**Simple:** Packing items into identical plain boxes after checking them; later, nobody can tell what's inside from the outside.

### type narrowing (type guard, smart cast)
**Meaning:** A type checker refining a variable's type within a branch after a runtime check, such as typeof, instanceof, a null check or a custom type guard. TypeScript calls it narrowing; Kotlin performs smart casts.
**Usage:** "After the null check the variable is narrowed to string, so no cast is needed."
**Related:** union type (union type), nullable type (T?), flow-sensitive typing, structural pattern matching (match expression)
**Plain:** After the program checks what kind of value something is, the checker remembers and allows uses that fit that kind.
**Simple:** Once you've confirmed the caller is a doctor, you can ask medical questions without checking again.

### type parameter (type variable, generic parameter)
**Meaning:** A placeholder for a type in a generic class, function or interface, such as T in List<T>, filled in with a concrete type at use. It can be constrained to types meeting a bound, interface or trait.
**Usage:** "Add a second type parameter for the key so the cache isn't hardcoded to strings."
**Related:** generics (generics / parametric polymorphism), bounded type (bounded type parameter), C++ concepts, const generics
**Plain:** A blank in a reusable piece of code that stands for a kind of data, filled in when the code is actually used.
**Simple:** A form letter with 'Dear ___': the blank is filled with a different name each time it's sent.

### C++ concepts
**Meaning:** A C++20 feature for naming compile-time requirements on template arguments, such as std::integral or a custom Sortable, and constraining templates with them. They replace much SFINAE code and produce far clearer error messages.
**Usage:** "Constrain the template with std::integral so passing a float gives a readable error."
**Related:** SFINAE (substitution failure is not an error), type traits, generics (generics / parametric polymorphism), trait (trait)
**Plain:** A C++ feature for stating clearly what a reusable piece of code requires of the data types it works with.
**Simple:** A job ad that lists required skills up front, so unsuitable applicants are turned away with a clear reason.

### const generics (non-type template parameter)
**Meaning:** Generic parameters that are compile-time values rather than types, such as an array length N in Rust's [T; N] or C++'s std::array<T, N>. They let types encode sizes or other constants checked at compile time.
**Usage:** "With const generics the matrix size is part of the type, so multiplying mismatched sizes won't compile."
**Related:** type parameter (type variable, generic parameter), generics (generics / parametric polymorphism), constexpr (consteval), fixed-size array
**Plain:** Letting a reusable piece of code be customized by a fixed number, like a size, that is checked before the program runs.
**Simple:** An egg carton type marked 'holds exactly 12', so a 6-egg box can't be swapped in by mistake.

### Hindley-Milner type inference (HM, Algorithm W)
**Meaning:** A classic type system and inference algorithm that deduces the most general polymorphic type of every expression without annotations, using unification of type constraints. It underlies ML, OCaml and Haskell's core type inference.
**Usage:** "Thanks to Hindley-Milner, the compiler infers map's full polymorphic type with no annotations at all."
**Related:** type inference (type inference), unification, parametric polymorphism (parametric polymorphism), Haskell
**Plain:** A well-known method that lets a compiler figure out the types of everything in a program on its own, in the most general form.
**Simple:** Solving a Sudoku: from a few given numbers, every other cell is worked out by logic alone.

### intersection type (A & B)
**Meaning:** A type whose values satisfy several types at once, having all their members, written A & B in TypeScript. It is used to combine interfaces or mixins, and is the counterpart of a union type.
**Usage:** "The props are an intersection type of BaseProps & WithTheme, so both sets of fields are required."
**Related:** union type (union type), structural typing (structural typing), mixin (mixin), subtyping (subtype relation)
**Plain:** A type that means 'all of these at once': a value must have every feature of each listed type.
**Simple:** A job needing someone who is both a licensed driver and a qualified nurse; one skill isn't enough.

### linear type (affine type)
**Meaning:** A type system feature where a value must be used exactly once (linear) or at most once (affine), so resources cannot be duplicated or used after being consumed. Rust's ownership is affine; Haskell and others offer linear types.
**Usage:** "Rust's moves are affine types: once the socket is passed on, the compiler forbids using it again."
**Related:** borrow checker, ownership (ownership), move semantics (move), resource leak
**Plain:** A rule that a value can only be used once, or at most once, so things like a file or a payment can't be reused by mistake.
**Simple:** A single-use ticket: once scanned at the gate, it can't get anyone else in.

### literal type
**Meaning:** A type with exactly one value, such as the string "GET" or the number 42, used in TypeScript and Python's Literal. Unions of literal types model fixed sets of allowed values with compile-time checking.
**Usage:** "Type method as 'GET' | 'POST', a union of literal types, so typos fail to compile."
**Related:** union type (union type), enum (enumeration), type narrowing (type guard, smart cast), singleton type
**Plain:** A type that allows exactly one specific value, so the checker can catch any other value, like a typo.
**Simple:** A dropdown menu offering only 'Yes' or 'No', instead of a free text box where anything could be typed.

### phantom type
**Meaning:** A type parameter that appears in a type's signature but is not used in its data, serving only as a compile-time tag. It lets the compiler distinguish, for example, validated from unvalidated input or meters from feet at no runtime cost.
**Usage:** "Tag the IDs with a phantom type so a UserId can't be passed where an OrderId is expected."
**Related:** type parameter (type variable, generic parameter), newtype, zero-cost abstraction, type safety
**Plain:** An invisible label added to a type, used only so the checker can tell apart things that look identical underneath.
**Simple:** Two identical keys, one tagged 'front door' and one 'garage', so you never try the wrong one.

### reified generics
**Meaning:** Generics whose type arguments are kept at runtime, so code can inspect them, create instances or check instanceof against a specific instantiation. C# generics are reified, unlike Java's erased generics; Kotlin offers reified type parameters for inline functions.
**Usage:** "In C# reified generics let us call typeof(T) to choose the serializer at runtime."
**Related:** type erasure, generics (generics / parametric polymorphism), reflection (reflection), monomorphization
**Plain:** Reusable code that still remembers, while the program runs, exactly which kind of data it was set up for.
**Simple:** Boxes that keep their contents label after shipping, so the warehouse can sort them without opening each one.

### type soundness (type safety theorem)
**Meaning:** The property that a type system's guarantees hold at runtime: a well-typed program cannot reach a type error such as calling a method that doesn't exist. Many practical systems, such as TypeScript's, are deliberately unsound in places.
**Usage:** "TypeScript isn't sound, so a cast can still smuggle a number where a string is typed."
**Related:** static typing (static type system), type safety, progress and preservation, gradual typing (optional typing)
**Plain:** A guarantee that if the type checker approves a program, the program will never hit a type mix-up while running.
**Simple:** A safety inspector whose approval truly means the building won't collapse, not just that the paperwork looks right.

### typestate (typestate pattern)
**Meaning:** Encoding an object's current state in its type, so that operations invalid in that state do not compile. In Rust it is typically done with ownership and a type parameter: calling connect consumes a disconnected client and returns a connected one.
**Usage:** "Use typestate for the builder so nobody can call send before the address is set."
**Related:** phantom type, state pattern, ownership, builder pattern
**Plain:** The program's rules only offer the actions that make sense right now, and using the wrong one is caught before the program runs.
**Simple:** A washing machine door that cannot be opened while there is water inside.

### effect system (algebraic effects)
**Meaning:** A type system extension that tracks which side effects a function may perform, such as I/O, exceptions or state, as part of its type. Languages with algebraic effect handlers, such as Koka and OCaml 5, let callers decide how an effect is carried out; OCaml does not track them in types.
**Usage:** "With an effect system, the compiler would have told us that this pure-looking helper writes to disk."
**Related:** side effect, pure function, monad, continuation
**Plain:** A way for a language to show what a piece of code may do besides calculate, such as reading files.
**Simple:** A food label that must list every allergen, even traces.

### type system
**Meaning:** The rules a language uses to assign types to values and expressions and to decide which operations are allowed. It can be static or dynamic and shapes which errors are caught and when.
**Usage:** "Lean on the type system so a user ID can't be passed where an order ID goes."
**Related:** static typing, dynamic typing, type inference, type safety
**Plain:** The language's rules about kinds of values, such as numbers and text, and what may be done with each.
**Simple:** Different shaped plugs stop you from connecting things that don't belong together.

### type checking (type checker)
**Meaning:** Verifying that values are used consistently with their types, either before the program runs (static) or while it runs (dynamic). A static checker can be part of the compiler or a separate tool.
**Usage:** "The type checker caught that we return None on one path."
**Related:** type system, compiler, type inference, type error
**Plain:** An automatic check that each kind of value is only used in ways that make sense for it.
**Simple:** A guard at a recycling station checks that glass doesn't end up in the paper bin.

### interface
**Meaning:** A named set of method signatures, and in some languages properties, that a type promises to provide, without fixing how. Code can depend on the interface and accept any implementation.
**Usage:** "Have the function accept a Repository interface so the test can pass a fake."
**Related:** implementation, abstract class, Rust trait, duck typing
**Plain:** A list of things something must be able to do, without saying how it does them.
**Simple:** Any charger with the right plug works with your phone, whoever made it and however it works inside.

### opaque type
**Meaning:** A type whose name is visible but whose internal representation is hidden, so users can only work with it through provided functions. This lets the author change the inside without breaking callers.
**Usage:** "Expose the handle as an opaque type so nobody depends on its fields."
**Related:** encapsulation, abstract data type, newtype, information hiding
**Plain:** You can hold and pass around the thing, but you can't look inside it.
**Simple:** A sealed envelope you can carry and hand over, while only the office that made it opens it.

### reference type vs value type
**Meaning:** A variable of a value type holds the data itself, so assigning it copies the data. A variable of a reference type holds a reference to an object, so several variables can see the same changes.
**Usage:** "It's a struct, so you changed a copy, not the original."
**Related:** struct, class, pass by value, aliasing
**Plain:** Some variables contain the thing itself, others only say where the thing is.
**Simple:** Giving a friend a photocopy of a list, versus giving them a link to the shared list you both see.

### implicit conversion (coercion rules)
**Meaning:** A language changing a value's type automatically, such as turning a number into a string during concatenation. The rules are handy but can cause surprising results, as JavaScript's loose equality shows.
**Usage:** "That '5' + 1 gives '51' because of implicit conversion."
**Related:** type coercion, explicit cast, weak typing, strict equality
**Plain:** The computer quietly changes one kind of value into another to make an operation work.
**Simple:** A helper who, asked to add "two apples" and "3", decides on their own whether you meant a sum or a label.

### upcasting and downcasting
**Meaning:** Upcasting treats an object as its parent type or interface and is always safe. Downcasting treats it as a more specific type, which can fail at run time if the object isn't actually that type.
**Usage:** "Check the type before the downcast, not every Shape is a Circle."
**Related:** inheritance, polymorphism, type check, type cast
**Plain:** Calling a dog "an animal" is always right. Assuming any animal is a dog can be wrong.
**Simple:** Any violin can go on a shelf for instruments, but taking an instrument from it and playing it as a violin may fail.

### type inference failure (type annotations needed)
**Meaning:** The compiler can't work out a unique type from the surrounding code, for example for an empty collection or a generic parse call, and asks you to write the type yourself.
**Usage:** "Rust says type annotations needed on that parse call, tell it you want a u32."
**Related:** type inference, type annotation, generics, turbofish
**Plain:** The computer can't guess what kind of value you mean, so you have to say it.
**Simple:** Someone is told to "bring a container" with nothing else to go on and asks: box, bottle or bag?

### unit of measure type
**Meaning:** A type that attaches a physical or business unit to a number, so meters can't be added to seconds by mistake. F# has built-in units of measure; other languages use wrapper types or libraries.
**Usage:** "Wrap the values in unit types so feet can't be passed where meters are expected."
**Related:** newtype, type safety, primitive obsession, dimensional analysis
**Plain:** Numbers carry a label saying what they measure, and mixing incompatible labels is rejected.
**Simple:** A recipe that refuses to add "200 grams" to "20 minutes".

### numeric tower (numeric promotion)
**Meaning:** The hierarchy of number types and rules for mixing them, such as converting an integer to a float before adding. The term comes from Scheme; languages differ in which promotions happen automatically.
**Usage:** "The int gets promoted to float here, so large IDs lose precision."
**Related:** implicit conversion, integer, floating point, type coercion
**Plain:** The rules for what happens when different kinds of numbers meet in one calculation.
**Simple:** Adding whole cups and half cups: you express everything in halves before adding.

### schema validation (runtime type checking)
**Meaning:** Checking at run time that outside data, such as JSON from an API, has the expected fields and types. Static types alone can't guarantee this, so libraries such as Zod or Pydantic validate and often derive the types.
**Usage:** "Validate the webhook payload against a schema before touching it."
**Related:** JSON Schema, parse don't validate, type annotation, input validation
**Plain:** Checking that incoming information really has the shape you expect before using it.
**Simple:** A doorman checks the names and tickets of arrivals instead of trusting that the guest list was right.

### parse, don't validate
**Meaning:** A design rule: at the boundary, turn raw input into a type that can only hold valid data, instead of checking it and passing the raw value on. Later code then needn't check again. The phrase comes from an essay by Alexis King.
**Usage:** "Parse the string into an Email type once, then the rest of the code can trust it."
**Related:** making illegal states unrepresentable, smart constructor, schema validation, newtype
**Plain:** Check incoming data once and repackage it in a form that proves it was checked.
**Simple:** At the airport your passport check ends with a boarding pass. Later gates trust the pass instead of repeating everything.

### making illegal states unrepresentable
**Meaning:** Designing types so that invalid combinations of data can't be constructed at all, for example using separate variants for logged in and logged out instead of several optional fields.
**Usage:** "Use an enum instead of three booleans and make the illegal states unrepresentable."
**Related:** algebraic data type, sum type, parse don't validate, invariant
**Plain:** Shape the data so that nonsense situations can't even be written down.
**Simple:** A form with one choice between "single" and "married" can't be filled in as both.

### stringly typed
**Meaning:** A joking term for code that passes information around as strings where a more specific type, such as an enum or a structured object, belongs. Typos and wrong values then surface only at run time.
**Usage:** "This status field is stringly typed, 'actve' passed every check."
**Related:** primitive obsession, Python Enum, type safety, magic string
**Plain:** Using free text for things that should be a fixed set of choices or proper data.
**Simple:** Writing your shoe size as free text on a form, and someone enters "big-ish".

### primitive obsession
**Meaning:** A code smell where plain strings, numbers and booleans stand in for concepts such as money, email address or user ID. Small dedicated types carry the meaning and rules and prevent mix-ups.
**Usage:** "Both IDs are plain ints, that's primitive obsession waiting to bite us."
**Related:** code smell, newtype, value object, stringly typed
**Plain:** Using bare numbers and text everywhere instead of giving important things their own kind.
**Simple:** Labeling every jar just "powder" and hoping nobody confuses salt with sugar.

### bidirectional type checking
**Meaning:** A typing technique with two modes: inferring a type from an expression, and checking an expression against an expected type from its context. It lets annotations and context guide inference, for example for lambda parameters.
**Usage:** "The lambda parameter needs no annotation because bidirectional type checking gets it from the function signature."
**Related:** type inference, type annotation, unification, generics
**Plain:** The computer works out types both from the pieces upward and from what the surroundings expect.
**Simple:** You can guess a puzzle piece from its picture, or from the shape of the hole it must fill.

### unification
**Meaning:** The step in type inference that solves equations between types by finding substitutions for unknown type variables, such as matching List<a> with List<Int> to get a = Int. It fails when no substitution works.
**Usage:** "The error says it can't unify String with Int, so one branch returns the wrong thing."
**Related:** type inference, Hindley-Milner, type variable, occurs check
**Plain:** Filling in unknown type blanks so that two descriptions match exactly.
**Simple:** In "x plus 3 equals 5" you find x so both sides agree. Here the unknowns are types instead of numbers.

### value restriction
**Meaning:** A rule in ML-family languages such as OCaml and SML that lets a binding become fully generic only if its definition is a syntactic value, not the result of a computation. It keeps polymorphism safe alongside mutable references.
**Usage:** "OCaml shows a weak type variable here because of the value restriction."
**Related:** let polymorphism, type inference, weak type variable, mutable reference
**Plain:** A safety rule that limits when the language lets one defined thing work with every type.
**Simple:** A blank label may say "fits anything" on a design drawing, but an actual box once made gets one fixed content.

### generalized algebraic data type (GADT)
**Meaning:** An algebraic data type whose constructors can each declare a more specific result type, such as an expression type where a literal yields Expr Int. Pattern matching then teaches the compiler which type applies in each branch.
**Usage:** "With a GADT the evaluator can't even build 'add a boolean to a number'."
**Related:** algebraic data type, pattern matching, type safety, existential type
**Plain:** A data type where each variant also records exactly what kind of result it produces, so the computer can check more.
**Simple:** Vending machine buttons each say what comes out, so you know a drink button can't give you a sandwich.

### type-level programming
**Meaning:** Expressing logic in types so the compiler computes it during type checking, for example with conditional types in TypeScript or templates in C++. It catches more errors early but can make code and error messages hard to read.
**Usage:** "That type-level programming is clever, but nobody can read the error messages."
**Related:** generics, conditional type, template metaprogramming, dependent type
**Plain:** Writing rules in the descriptions of data, so the computer checks them before the program runs.
**Simple:** A form designed so that ticking "under 18" automatically requires a parent's signature line.

### Curry-Howard correspondence
**Meaning:** The correspondence between type systems and logic: a type can be read as a proposition and a program of that type as a proof of it. Proof assistants such as Coq, now Rocq, and Lean build on this idea.
**Usage:** "By Curry-Howard, writing a function with that type is the same as proving the statement."
**Related:** proof assistant, dependent type, lambda calculus, type theory
**Plain:** There is a deep match between writing programs and writing mathematical proofs.
**Simple:** "If you give me flour, I can make bread" is a claim. An actual working recipe proves it.

### Liskov substitution principle (LSP)
**Meaning:** The rule that code using a type must keep working when given any of its subtypes. A subclass shouldn't demand more, promise less or break the parent's invariants. It is the L in SOLID.
**Usage:** "A read-only list that throws on add breaks Liskov substitution."
**Related:** inheritance, subtyping, SOLID, design by contract
**Plain:** A more specific version of something must be usable wherever the general one was expected.
**Simple:** A rental "car" that can't reverse would break the promise, even though it looks like a car.

### session type
**Meaning:** A type that describes the order and kinds of messages exchanged over a communication channel, such as send a request, then receive a reply. The checker can reject code that sends out of turn.
**Usage:** "A session type would stop us from sending data before the handshake finishes."
**Related:** protocol, state machine, typestate, channel
**Plain:** A description of a conversation's steps that the computer can check your code against.
**Simple:** A scripted phone call: greet, ask, answer, goodbye. Saying goodbye before asking is flagged as wrong.

### self type (fluent return type)
**Meaning:** A type that stands for the actual class of the current object, so a method inherited from a parent returns the subclass type. This keeps method chaining typed correctly, as with Self in Python or this in TypeScript.
**Usage:** "Return Self from the setter so the subclass keeps its own methods after chaining."
**Related:** method chaining, fluent interface, generics, inheritance
**Plain:** A method can promise to give back "the same kind of thing you are", even for more specialized versions.
**Simple:** A photocopier rule saying "you get back what you put in": a color page returns a color page, not just "a page".

### declaration-site vs use-site variance
**Meaning:** Two ways to state whether a generic type may be substituted along subtype lines. Declaration-site marks it on the type definition, as with out and in in Kotlin or C#. Use-site marks it where used, as with Java wildcards.
**Usage:** "Java uses use-site variance, so you write ? extends Number at each parameter."
**Related:** covariance, contravariance, generics, wildcard type
**Plain:** The rule for when a box of specific things counts as a box of general things can be set once on the box design or each time it is used.
**Simple:** A sign on the parking garage entrance that holds for everyone, versus each driver asking permission on each visit.
