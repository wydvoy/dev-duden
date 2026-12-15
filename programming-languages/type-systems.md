### static typing (static type system)
**Meaning:** Type checking is performed at compile time; type errors are caught before the program runs, enabling early bug detection and better tooling.
**Usage:** "Rust's static type system catches mismatched types before the code even compiles."
**Related:** dynamic typing, gradual typing, type inference, soundness, sound type system

### dynamic typing (dynamic type system)
**Meaning:** Type checking is performed at runtime; values carry type information and the runtime dispatches operations based on the actual type.
**Usage:** "Python's dynamic type system lets you write flexible code without declaring types up front."
**Related:** static typing, gradual typing, duck typing, late binding, runtime type error

### generics (generics / parametric polymorphism)
**Meaning:** Type parameters that allow writing code that works for multiple types without re-compiling for each one; provides type safety at use-site.
**Usage:** "Vec<T> in Rust is a generic type that works for any T that implements the required traits."
**Related:** parametric polymorphism, type variable, template, code reuse, monomorphization

### parametric polymorphism (parametric polymorphism)
**Meaning:** Polymorphism where a function or type is written generically over one or more type parameters; the same code operates on values of any type.
**Usage:** "Haskell's map function is parametrically polymorphic over the element type."
**Related:** generics, type variable, ad-hoc polymorphism, subtyping, bounded quantification

### variance (variance)
**Meaning:** How subtyping between type arguments relates to subtyping between composite types; covariant, contravariant, and invariant.
**Usage:** "Array<Dog> is covariant in Dog, so Array<Dog> is a subtype of Array<Animal>."
**Related:** contravariance, invariance, subtyping, generic, type parameter, bounded type

### covariance (covariance)
**Meaning:** If S is a subtype of T, then Container<S> is a subtype of Container<T>; allows more-derived types to be used where base types are expected.
**Usage:** "Read-only container is covariant so List<Out> works with List<In> when Out extends In."
**Related:** variance, contravariance, invariance, generic, subtype, subtyping

### contravariance (contravariance)
**Meaning:** If S is a subtype of T, then Container<T> is a subtype of Container<S>; reverses the subtyping direction for type arguments.
**Usage:** "Function parameter types are contravariant so (Animal) -> void is a subtype of (Dog) -> void."
**Related:** variance, covariance, invariance, generic, subtype, subtyping

### invariance (invariance)
**Meaning:** Container<S> and Container<T> are unrelated types even if S and T have a subtype relationship; no automatic subtyping through the container.
**Usage:** "Java's generic classes are invariant by default so List<Animal> is not a subtype of List<Dog>."
**Related:** variance, covariance, contravariance, generic, subtype, type erasure

### traits (trait / interface)
**Meaning:** A named collection of methods and associated type information that a type can implement; provides a form of behavioral subtyping without inheritance.
**Usage:** "In Rust, a trait defines shared functionality; types implement it with the `impl` block."
**Related:** interface, protocol, capability, structural typing, duck typing, method table

### type inference (type inference)
**Meaning:** The compiler automatically deduces the types of expressions and variables without explicit annotations; preserves readability while keeping safety.
**Usage:** "TypeScript can infer the return type from the function body, so you don't need to annotate it."
**Related:** static typing, type annotation, Hindley-Milner, local inference, global inference

### dependent types (dependent type)
**Meaning:** Types that depend on values; enables encoding richer invariants in the type system, such as array lengths or matrix dimensions.
**Usage:** "In Idris, a vector's type includes its length so the compiler prevents out-of-bounds access."
**Related:** refinement type, indexed type, theorem proving, propositional equality, type-level computation

### algebraic data types (ADT)
**Meaning:** A composite type formed by combining other types via product (struct/record) and sum (enum/variant) constructors; enables pattern matching.
**Usage:** "Rust's enums are algebraic data types; `Option<T>` is `None | Some(T)`."
**Related:** sum type, product type, variant, constructor, pattern matching, tagged union

### sum type (sum type)
**Meaning:** A type that represents a value as one of several possible variants; each variant can carry different data; also called tagged union or variant.
**Usage:** "The `Either` type is a sum type: Left(value) or Right(value), used for error handling."
**Related:** algebraic data type, tag, discriminant, disjoint union, variant, case

### product type (product type)
**Meaning:** A type that combines multiple values into one; the total number of possible values is the product of the individual types' possibilities.
**Usage:** "A struct with a name field (string) and age field (int) is a product type with 2^32 * |string| possibilities."
**Related:** algebraic data type, record, struct, tuple, item, pair

### null safety (null safety)
**Meaning:** Language features that prevent null dereferences by making the absence of a value explicit in the type system; often via Option/Maybe types.
**Usage:** "Kotlin's null safety distinguishes between String and String?, eliminating NullPointerException at compile time."
**Related:** Option type, Maybe, union type, nullable, non-null assertion, type system

### union type (union type)
**Meaning:** A type that can be one of several specified types; the set of allowed values is the union of the alternatives.
**Usage:** "A JSON parser might return String | null to represent a field that may be absent."
**Related:** sum type, variant, tag, discriminated union, nullable, type narrowing

### option type (Option / Maybe)
**Meaning:** A sum type that wraps a value or represents absence; eliminates nil from ordinary code paths and forces handling of both cases.
**Usage:** "In Rust, `Option<T>` is either `Some(value)` or `None`, forcing the caller to handle the missing case."
**Related:** null safety, Maybe, nil, union type, pattern matching, sum type

### maybe type (Maybe)
**Meaning:** A polymorphic type representing an optional value; some languages call it Option, Others Maybe; used for null-safe code.
**Usage:** "Haskell's Maybe a is Nothing or Just a; functions must handle the Nothing case to type-check."
**Related:** Option type, null safety, Nothing, Just, sum type, maybe monad

### refinement type (refinement type)
**Meaning:** A type enriched with a predicate or logical constraint; allows expressing fine-grained invariants such as "positive integer" or "non-empty string."
**Usage:** "Liquid Haskell can verify that a division function's argument is never zero via refinement types."
**Related:** dependent type, dependent typing, predicate, boolean predicate, bounded type

### bounded type (bounded type parameter)
**Meaning:** A type parameter constrained to a specific type or interface; ensures the generic code only works with types that satisfy the bound.
**Usage:** "In Java, `extends Number` bounds the type parameter to numeric subclasses."
**Related:** generic, type parameter, variance, subtyping, upper bound, lower bound

### structural typing (structural typing)
**Meaning:** A type system that determines compatibility based on the shape or structure of values rather than their explicit name or inheritance.
**Usage:** "Duck typing at the type level: if it quacks like a Duck type, it's accepted."
**Related:** nominal typing, duck typing, row typing, structural subtyping, width typing

### nominal typing (nominal typing)
**Meaning:** A type system that determines compatibility based on explicit name declarations and inheritance relationships.
**Usage:** "In Java, a class must explicitly extend or implement another to be considered its subtype."
**Related:** structural typing, class, interface, inheritance, named type, named subtyping

### row typing (row typing)
**Meaning:** A refinement of structural typing that tracks the exact set of fields (the "row") a record type possesses.
**Usage:** "Row polymorphism lets `length` work on any record that has a `length` field, regardless of other fields."
**Related:** structural typing, record, field projection, variant record, polymorphism

### existential type (existential type)
**Meaning:** A type that hides the specific implementation behind an abstract interface; packages a value with a hidden type.
**Usage:** "An existential `Box<T>` packs a value of any T and exposes only the shared interface."
**Related:** abstraction, packaging, hidden type, rank-n, universal quantification

### rank-n type (rank-n type)
**Meaning:** A type involving a universal quantifier nested inside a function type; allows higher-order polymorphism.
**Usage:** "A function accepting `forall a. a -> a` can accept identity functions over any type."
**Related:** polymorphic type, universal quantification, higher-rank, rank-2, rank-k

### higher-rank type (higher-rank)
**Meaning:** A function type that quantifies its type variables at or beyond the first level of arrow; enables impredicativity.
**Usage:** "Iterating over a list with `forall a. (a -> a) -> List a -> List a` requires a higher-rank type."
**Related:** rank-n type, impredicative, polymorphism, quantification, function type

### impredicative (impredicative)
**Meaning:** A type system that allows quantification over types that themselves are quantified; controversial for consistency.
**Usage:** "System F is impredicative because it can quantify over polymorphic types in argument position."
**Related:** rank-n, System F, logical consistency, type inference, parametricity

### let-polymorphism (let-polymorphism)
**Meaning:** A restricted form of polymorphism where type variables are generalized only at let-bound definitions, not at arbitrary function calls.
**Usage:** "Hindley-Milner type system uses let-polymorphism so `let id = \\x. x in id True` type-checks."
**Related:** Hindley-Milner, prenex, rank-1, let-binding, type generalization

### prenex type (prenex type)
**Meaning:** A type where all quantifiers appear at the outermost level before any arrow; common in System F and ML variants.
**Usage:** "A prenex type `forall a. a -> a -> a` represents a function taking two arguments of any type."
**Related:** universal quantification, rank-1, System F, let-polymorphism, type scheme

### kind (kind)
**Meaning:** The "type of a type"; in Haskell, `*` is the kind of concrete types, `* -> *` is the kind of type constructors.
**Usage:** "Maybe has kind `* -> *` because it takes a type and returns a type."
**Related:** type constructor, * , * -> *, data kind, kind inference

### type constructor (type constructor)
**Meaning:** A function at the type level that maps types to other types; often used to build containers.
**Usage:** "List is a type constructor: `List Int` is a type, and `List` has kind `* -> *`."
**Related:** kind, * -> *, functor, generic, parametric, higher-kinded

### higher-kinded type (higher-kinded)
**Meaning:** A type constructor that takes another type constructor as a parameter; enables abstractions like monads and functors.
**Usage:** "`Functor f => f a` is a higher-kinded constraint because `f` itself is a type constructor."
**Related:** type constructor, Functor, Monad, type class, polymorphism, FP

### type class (type class)
**Meaning:** A Haskell-like overloading mechanism where functions can operate on any type that implements the class specification.
**Usage:** "The `Eq` type class provides `==` and `/=` for any type that defines equality."
**Related:** overloading, interface, trait, polymorphism, adhoc, dictionary passing

### dictionary passing (dictionary passing)
**Meaning:** A runtime technique for implementing type classes by passing an implicit record of method implementations.
**Usage:** "After resolving the Num dictionary, the compiler generates calls to the appended methods."
**Related:** type class, overloading, instance, runtime dispatch, ad-hoc polymorphism

### ad-hoc polymorphism (ad-hoc polymorphism)
**Meaning:** Polymorphism where a function can operate on different types but each implementation may differ; includes overloading and type classes.
**Usage:** "The `+` function is ad-hoc: it adds integers or concatenates strings depending on the operand types."
**Related:** function overloading, type class, coercion, parametric polymorphism, FP

### bounded quantification (bounded quantification)
**Meaning:** A type variable can be quantified only over types that satisfy a given bound or constraint.
**Usage:** "In Java, `extends Comparable<T>` introduces bounded quantification on the type parameter."
**Related:** generic, type parameter, variance, subtyping, upper bound, lower bound

### universal quantification (universal quantification)
**Meaning:** A type variable that ranges over all types; written `forall a. ...` in System F or Haskell.
**Usage:** "`id = \\x. x` has type `forall a. a -> a` because `x` can be any type."
**Related:** rank-n type, let-polymorphism, prenex, type variable,forall

### kind inference (kind inference)
**Meaning:** The compiler's ability to deduce the kind of a type constructor automatically from its usage.
**Usage:** "GHC can infer that `data T a = MkT a` has kind `* -> *` without an explicit kind signature."
**Related:** kind, type constructor, * -> *, data kind, GHC, automated

### higher-kinded polymorphism (higher-kinded polymorphism)
**Meaning:** Polymorphism over type constructors; allows writing functions that operate on any functor or monad.
**Usage:** "`forall f m. (Functor f, Monad m) => f (m a) -> m (f a)` is higher-kinded polymorphism."
**Related:** type class, Functor, Monad, polymorphism, FP, type constructor

### type family (type family)
**Meaning:** A parametric type that can define type-level functions; supports equality constraints and associated types.
**Usage:** "A type family `F a` can associate a type with each type `a`, such as `F Int = String`."
**Related:** type-level function, associated type, GHC extension, kind, parametric

### associated type (associated type)
**Meaning:** A type declared inside a type class or type family that is associated with a type parameter.
**Usage:** "The `Add` type class has an associated type `Sum` that represents the result of addition."
**Related:** type class, type family, associated type, associated type, associated type

### data kind (data kind)
**Meaning:** Promoting data types to the kind level; allows type-level programming with the promoted constructors.
**Usage:** "Promoting `True` and `False` to the kind level allows kind-level conditionals."
**Related:** kind, type-level, GHC, type promotion, type constructor

### type promotion (type promotion)
**Meaning:** Raising a data type to the kind level so its constructors can be used in type positions.
**Usage:** "Data kind `Bool` with constructors `True` and `False` enables type-level booleans."
**Related:** data kind, kind, type-level, GHC, type constructor

### type-level function (type-level function)
**Meaning:** A construct at the type level that computes a type from other types; examples include type families and functional dependencies.
**Usage:** "A type-level function `Append` computes the concatenation of two type-level lists."
**Related:** type family, associated type, functional dependency, type computation

### functional dependency (functional dependency)
**Meaning:** A constraint in a type class that relates multiple type parameters; determines one from the other.
**Usage:** "The `Add` class with fundep `a -> b` determines the result type from the argument types."
**Related:** type class, associated type, fundep, type improvement, GHC extension

### type improvement (type improvement)
**Meaning:** GHC's ability to deduce new type information from functional dependencies and instance contexts.
**Usage:** "From `Add Int Bool ctx`, type improvement may infer `Sum Int Bool = Maybe String`."
**Related:** functional dependency, fundep, type class, GHC, inferred type

### monomorphism restriction (monomorphism restriction)
**Meaning:** A Haskell restriction that prevents generalization of a bound variable unless it has an explicit type signature.
**Usage:** "Without a type signature, `let x = head` gives `x` a monomorphic type restricted to lists."
**Related:** Haskell, generalization, let-binding, type inference, ambiguity

### impredicative polymorphism (impredicative polymorphism)
**Meaning:** Polymorphism where a type quantifies over polymorphic types; extends rank-n beyond first-order quantification.
**Usage:** "System F supports impredicative instantiation: `id [forall a. a -> a] id`."
**Related:** rank-n, System F, logical consistency, type inference, parametricity

### kind polymorphism (kind polymorphism)
**Meaning:** Type variables that range over kinds; allows writing functions that operate on type constructors of any kind.
**Usage:** "A kind-polymorphic function `id :: forall k. k -> k` works for any kind."
**Related:** kind, type variable, polymorphic, GHC extension, kind var

### open data type (open data type)
**Meaning:** A data type whose constructors can be extended from other modules; contrasted with closed data types.
**Usage:** "In OCaml, `type 'a t = ...` is open by default; new constructors can be added later."
**Related:** data type, closed data type, module, extensibility, variant

### closed data type (closed data type)
**Meaning:** A data type whose set of constructors is fixed at definition time and cannot be extended.
**Usage:** "In Haskell with GADTs, a data type can be made closed so all cases are known."
**Related:** data type, open data type, exhaustive, pattern match, compile-time

### exhaustiveness check (exhaustiveness)
**Meaning:** A compiler check that ensures all constructors of a data type are handled in a pattern match.
**Usage:** "The compiler warns about non-exhaustive patterns on `data Shape = Circle | Rectangle`."
**Related:** pattern match, constructor, compile-time, warning, total

### total function (total function)
**Meaning:** A function that is defined for every possible input in its domain; partial functions are undefined for some inputs.
**Usage:** "A total function over `Maybe a` returns a value for `Nothing` as well as `Just`."
**Related:** partial function, domain, codomain, bottom, domain error

### partial function (partial function)
**Meaning:** A function that is not defined for some inputs in its domain; may crash or return an error for those inputs.
**Usage:** "Division is a partial function: it is undefined when the divisor is zero."
**Related:** total function, domain, codomain, bottom, domain error

### bottom type (bottom)
**Meaning:** The type that represents computation that never terminates or raises an error; denoted `_|_` or `Void`.
**Usage:** "In Haskell, `error 'oh no'` has type `bottom` (or `Void`)."
**Related:** bottom type, non-termination, error, denotational semantics, _|_

### unit type (unit type)
**Meaning:** A type with exactly one value, often denoted `()` or `Unit`; represents absence of useful information.
**Usage:** "The function `unit()` returns the unit value `()` and performs no meaningful computation."
**Related:** unit type, `()`, no value, no information, void

### void type (void type)
**Meaning:** A type with no values; used as the return type of functions that never return normally.
**Usage:** "The `error` function has type `String -> Void` so it never returns normally."
**Related:** unit type, `()`, no values, exceptional return, non-termination

### newtype (newtype)
**Meaning:** A Haskell-like declaration that creates a distinct type from an existing one with zero-cost abstraction.
**Usage:** "`newtype Meter = Meter Double` creates a distinct type with no runtime overhead."
**Related:** type alias, zero-cost, distinct type, phantom type, wrapper

### type alias (type alias)
**Meaning:** A textual alternative name for an existing type; no runtime cost, just syntactic sugar.
**Usage:** "`type Kilometers = Double` aliases `Double` with a more descriptive name."
**Related:** newtype, distinct type, zero-cost, rename, type synonym

### type synonym (type synonym)
**Meaning:** An alias for an existing type; in most languages interchangeable with type alias.
**Usage:** "In Rust, `type Kilometers = f32` is a type synonym for `f32`."
**Related:** type alias, rename, f32, descriptive name, no overhead
