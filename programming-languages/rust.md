# Rust

Everyday Rust language features, traits and core libraries.

### crate
**Meaning:** The unit of compilation and distribution in Rust: either a binary or a library, made of modules and described by a Cargo.toml in its package. Public crates are shared on crates.io.
**Usage:** "Split the parser into its own crate so it compiles in parallel and can be fuzzed alone."
**Related:** Cargo, module, package, Cargo workspace
**Plain:** A bundle of Rust code that is built and shared as one piece.
**Simple:** A shipping crate: packed, labelled and moved as a whole, whatever is inside.

### question mark operator (?, Rust try operator)
**Meaning:** A Rust operator that unwraps a successful Result or Option and otherwise returns the error or None from the current function at once. It converts errors with the From trait, so different error types can flow into one.
**Usage:** "Use the question mark operator instead of unwrap, so a missing file returns an error rather than panicking."
**Related:** result type, error propagation, option type, panic
**Plain:** A short mark that says: if this failed, stop here and pass the problem on.
**Simple:** A relay runner who, on dropping the baton, immediately tells the coach instead of running on empty-handed.

### trait object (dyn Trait)
**Meaning:** A Rust value used through a trait without knowing its concrete type, written dyn Trait behind a pointer such as Box or a reference. Calls go through a vtable at runtime, which allows mixed collections but usually prevents inlining; not every trait is allowed.
**Usage:** "Store the handlers as `Box<dyn Handler>` trait objects, since each plugin has its own type."
**Related:** dynamic dispatch, traits, vtable, monomorphization
**Plain:** A way to treat different things alike because they can all do the same job.
**Simple:** A universal remote: it presses play without knowing which brand of device is listening.

### impl Trait
**Meaning:** Rust syntax for "some type that implements this trait". In argument position it is shorthand for a generic parameter; in return position it hides one concrete type, which is how closures and iterator chains are returned without boxing.
**Usage:** "Return impl Iterator from the function, so callers don't depend on the exact chain type."
**Related:** trait object, generics, type inference, opaque type
**Plain:** A way to promise what a value can do without saying exactly what it is.
**Simple:** A sealed envelope marked "contains a valid ticket".

### orphan rule (trait coherence)
**Meaning:** A Rust rule that lets a crate implement a trait only if the trait or a type it is implemented for is defined in that crate. Together with the ban on overlapping implementations, it ensures two crates never supply conflicting ones; the usual workaround is a newtype wrapper.
**Usage:** "The orphan rule blocks implementing Display for that library's type, so wrap it in a newtype."
**Related:** traits, newtype, crate, type class
**Plain:** You may only connect two things if at least one of them is yours.
**Simple:** You can put a sticker on your own car or invent a new sticker, but not put their sticker on their car.

### turbofish (`::<>`)
**Meaning:** The Rust syntax `::<T>` for giving generic arguments explicitly in an expression, as in `collect::<Vec<_>>()`. It is needed when the compiler cannot infer the type from context.
**Usage:** "Add a turbofish to parse, because the compiler can't tell which number type you want."
**Related:** generics, type inference, type parameter, const generics
**Plain:** A Rust spelling that tells the compiler exactly which kind of result you want.
**Simple:** Saying "a large coffee, please" when the barista can't guess the size.

### lifetime elision
**Meaning:** Rust rules that let you leave out lifetime annotations in common function signatures because the compiler fills them in by a fixed pattern. If a function takes several references and returns one, the rules often don't apply and you must write the lifetime.
**Usage:** "With two string arguments, lifetime elision can't decide, so annotate which one the result borrows from."
**Related:** lifetime, borrow checker, borrowing, type inference
**Plain:** You can skip some notes about how long things stay valid, because the usual case is assumed.
**Simple:** A return address left off a reply: with one sender it's obvious, with two it's not.

### interior mutability (Cell, RefCell)
**Meaning:** A Rust pattern that allows changing data through a shared reference, using types such as Cell, RefCell or Mutex that enforce the borrowing rules in another way. RefCell checks at runtime, so breaking the rules panics instead of failing to compile.
**Usage:** "The cache uses interior mutability, so lookups can still take a shared reference."
**Related:** borrow checker, borrowing, mutex, mutable vs immutable
**Plain:** Something that looks read-only from outside but can carefully change on the inside.
**Simple:** A sealed display case whose clockwork still moves.

### Box, Rc and Arc (Rust smart pointers)
**Meaning:** Rust's basic owning heap pointers: Box has one owner, Rc shares ownership by reference counting within one thread, and Arc does so across threads with atomic counts. Rc and Arc cycles leak memory unless one side uses Weak.
**Usage:** "Swap the Rc for an Arc, because that config now crosses into the worker threads."
**Related:** smart pointer, reference counting, ownership, unique_ptr and shared_ptr
**Plain:** Three ways for a program to hold on to data: one owner, several owners, or several owners working at once.
**Simple:** A diary with one owner, a shared flat where the last one out locks up, and the same flat with a tamper-proof sign-out sheet.

### Send and Sync
**Meaning:** Rust marker traits that say a type may be moved to another thread (Send) or shared by reference between threads (Sync). The compiler derives them automatically, which turns data races in safe code into compile errors.
**Usage:** "The future isn't Send because it holds an Rc across an await point."
**Related:** data race, traits, ownership, thread
**Plain:** Labels that tell the compiler which data is safe to hand to, or share with, parallel tasks.
**Simple:** Hazard stickers on freight: some goods may travel by air, others may not leave the site.

### Pin (Unpin)
**Meaning:** A Rust pointer wrapper that guarantees the value behind it will not be moved in memory again. It is needed because async state machines may contain references into themselves; types that don't care are Unpin and ignore it.
**Usage:** "Box::pin the future before polling it by hand, since poll expects a Pin."
**Related:** async/await internals, coroutine, move semantics, Tokio
**Plain:** A promise that a piece of data will stay at the same place in memory.
**Simple:** A wall with shelves screwed to it: once things hang from it, you can't move the wall.

### unsafe Rust (unsafe block)
**Meaning:** Rust code marked unsafe, which may do things the compiler cannot verify, such as dereferencing raw pointers or calling foreign functions. It does not switch off the borrow checker; the author takes responsibility for upholding the documented rules.
**Usage:** "Keep the unsafe block to these three lines and write a SAFETY comment explaining why it holds."
**Related:** undefined behavior, memory safety, FFI, Miri
**Plain:** A marked section where the programmer, not the tool, promises that everything is correct.
**Simple:** Taking the guard rail down for a repair: allowed, signposted, and entirely your responsibility.

### Rust edition
**Meaning:** An opt-in language version, such as 2021 or 2024, set per crate, which allows small incompatible changes like new keywords. Crates of different editions link together freely, and cargo fix automates much of the migration.
**Usage:** "Bump the Rust edition in a separate commit, because cargo fix touches a lot of files."
**Related:** crate, Cargo, language standard, backward compatibility
**Plain:** A version of the language rules, published every few years, that each project can switch to when it is ready.
**Simple:** New house rules for new tenants, while old leases stay valid next door.

### Serde
**Meaning:** The standard Rust framework for serializing and deserializing data, with derive macros that generate the code at compile time. Formats such as JSON or TOML are separate crates that plug into the same traits.
**Usage:** "Derive Serialize with Serde and rename the fields to camel case for the API."
**Related:** procedural macro, JSON, traits, crate
**Plain:** A Rust tool that turns program data into common file formats and back.
**Simple:** One adapter with swappable plugs for every country.

### Tokio
**Meaning:** The most widely used asynchronous runtime for Rust, providing a work-stealing task scheduler, timers and non-blocking networking. Rust ships async syntax but no runtime, so a program must choose one; blocking calls belong in spawn_blocking.
**Usage:** "Move the password hashing into spawn_blocking so it doesn't stall Tokio's worker threads."
**Related:** async/await, work stealing, event loop starvation, Pin
**Plain:** The engine that runs waiting tasks in many Rust programs, such as network servers.
**Simple:** The language prints the sheet music, but Tokio is the orchestra that plays it.
