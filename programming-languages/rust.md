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

### Cargo (Cargo.toml, Cargo.lock)
**Meaning:** Rust's build tool and package manager. Cargo.toml declares the package, its dependencies and version requirements, and Cargo.lock records the exact versions chosen. Cargo builds, tests, runs and publishes crates.
**Usage:** "Run cargo update and check the Cargo.lock diff before merging."
**Related:** crate, crates.io, rustc, semantic versioning
**Plain:** The tool that fetches the code a Rust project needs, builds it and runs it.
**Simple:** A building foreman with a materials list who orders everything, assembles it in the right order and records the exact parts used.

### crates.io (docs.rs)
**Meaning:** crates.io is the official public registry of Rust packages, called crates, which Cargo uses by default. docs.rs automatically builds and hosts API documentation for published crates.
**Usage:** "Look up the crate on crates.io, then read its docs on docs.rs."
**Related:** Cargo, crate, package registry, rustdoc
**Plain:** One website is the shared store of Rust code, and the other shows the instructions for each item.
**Simple:** A hardware store with a manual shelf beside it, where every product has its instructions ready.

### rustup
**Meaning:** The official installer and version manager for Rust toolchains. It installs stable, beta or nightly releases, adds components such as Clippy, adds compilation targets and can pin a toolchain per project.
**Usage:** "Add the WebAssembly target with rustup before you build for the browser."
**Related:** toolchain, Cargo, rustc, cross-compilation
**Plain:** The tool that installs Rust itself and keeps it up to date.
**Simple:** A manager for several editions of the same toolkit who hands you the one each project asks for.

### rustc
**Meaning:** The Rust compiler, which checks types and borrowing and produces machine code through a backend, usually LLVM. Most developers call it indirectly through Cargo.
**Usage:** "The rustc error message usually tells you the fix, read the whole thing."
**Related:** Cargo, borrow checker, LLVM, crate
**Plain:** The program that checks your Rust code and turns it into something the computer can run.
**Simple:** A strict translator who refuses to translate a text with contradictions and points to each one.

### Clippy
**Meaning:** Rust's official linter, run with cargo clippy. It flags likely mistakes, unidiomatic code and performance problems beyond the compiler's own warnings, often with a suggested fix.
**Usage:** "Clippy wants you to pass a slice here instead of a reference to a Vec."
**Related:** linter, rustfmt, Cargo, idiom
**Plain:** An automatic reviewer that points out clumsy or risky Rust code and suggests a better way.
**Simple:** A driving instructor in the passenger seat who says "that works, but there's a safer way to park".

### rustfmt
**Meaning:** The official Rust code formatter, usually run as cargo fmt. It rewrites source files into a standard layout, with project-level options in a rustfmt.toml file.
**Usage:** "Run cargo fmt before pushing, the CI check is strict."
**Related:** code formatter, Clippy, Cargo, style guide
**Plain:** A tool that lays out Rust code the same way for everyone.
**Simple:** A machine that folds all shirts identically, whoever washed them.

### Rust stable, beta and nightly
**Meaning:** Rust's three release channels. Stable is the regular release, beta is the next one being tested, and nightly is built daily and allows unfinished features behind feature gates.
**Usage:** "That syntax needs nightly, so we can't use it in the production build."
**Related:** rustup, release channel, feature gate, edition
**Plain:** Three flavors of Rust: the reliable one, the one being tried out and the newest one with experimental extras.
**Simple:** A shop's regular menu, the dish being trialed for next season and the chef's experiments at the back table.

### feature flag in Cargo (cfg attribute)
**Meaning:** Cargo features are named, optional parts of a crate that users switch on at build time. Code marked with #[cfg(feature = "...")] is compiled only when that feature is enabled, and features can pull in optional dependencies.
**Usage:** "Put the JSON support behind a Cargo feature so users don't pay for it by default."
**Related:** conditional compilation, Cargo, crate, optional dependency
**Plain:** Optional pieces of a library that you include only if you ask for them when building.
**Simple:** Ordering a car with or without a sunroof: it is decided at the factory, not while driving.

### Cargo workspace
**Meaning:** A set of related crates managed together under one root, sharing a single Cargo.lock and output directory. Commands can build or test all members at once.
**Usage:** "Split the parser into its own crate inside the workspace."
**Related:** Cargo, crate, monorepo, Cargo.lock
**Plain:** Several related Rust packages kept and built together, using the same versions of outside code.
**Simple:** Several craftspeople in one workshop sharing a single supply shelf, so everyone uses the same materials.

### build script (build.rs)
**Meaning:** A Rust file named build.rs that Cargo compiles and runs before building a crate. It can generate code, compile C libraries or tell the linker what to link.
**Usage:** "The build.rs compiles the bundled C library, so you need a C compiler installed."
**Related:** Cargo, code generation, linker, foreign function interface (FFI)
**Plain:** A small preparation program that runs before the main code is built.
**Simple:** Before painting, someone sands the walls and mixes the colors that the painting needs.

### mod and use (Rust module system)
**Meaning:** In Rust, mod declares a module, either inline or from a file, which makes it part of the crate. use brings a path into scope so you can refer to it by a short name.
**Usage:** "You wrote use but never declared the mod, so the compiler doesn't know the file exists."
**Related:** module, crate, pub keyword, namespace
**Plain:** One word says "this piece of code is part of the project". The other says "let me call that thing by a short name".
**Simple:** mod is putting a new book on the shelf. use is placing a bookmark so you can reach a page quickly.

### pub keyword (Rust visibility)
**Meaning:** Items in Rust are mostly private to their module by default. pub makes an item visible outside it, and forms such as pub(crate) and pub(super) limit how far that visibility reaches.
**Usage:** "Make it pub(crate), we don't want it in the public API."
**Related:** module, encapsulation, crate, public API
**Plain:** It decides which parts of the code others are allowed to see and use.
**Simple:** Doors in a building: some are for your team only, some for all staff and some open to visitors.

### let mut
**Meaning:** Rust variables declared with let are immutable by default. Adding mut allows the value to be changed or mutably borrowed, which makes mutation visible at the declaration.
**Usage:** "Declare it with let mut, you push to that vector later."
**Related:** immutability, variable binding, shadowing, mutable reference
**Plain:** By default a named value can't be changed. An extra word says this one may change.
**Simple:** Writing in pencil on purpose: everything is in pen unless you mark the spot you intend to rewrite.

### mutable reference (&mut, shared reference)
**Meaning:** Rust allows either one mutable reference (&mut) to a value or any number of shared references (&) at a time. The compiler enforces this, which rules out data races and many aliasing bugs.
**Usage:** "You can't hold a &mut to the list while still reading an item from it."
**Related:** borrowing, borrow checker, ownership, data race
**Plain:** Many may look at something at once, or one may change it, but never both at the same time.
**Simple:** A shared whiteboard: many people can read it, but while someone is rewriting it, everyone else steps away.

### String vs &str
**Meaning:** In Rust, String is an owned, growable UTF-8 text stored on the heap. &str is a borrowed view of UTF-8 text stored elsewhere, such as in a literal or a String.
**Usage:** "Take &str as the parameter so callers don't have to allocate a String."
**Related:** ownership, borrowing, slice, Deref coercion
**Plain:** One is your own copy of a text that you can extend. The other is just a window onto text that belongs to someone else.
**Simple:** Your own notebook, which you can add pages to, versus reading a paragraph over someone's shoulder.

### Vec
**Meaning:** Rust's growable array type, written Vec<T>. It owns its elements in one contiguous block on the heap, reallocating when capacity runs out, and gives fast access by index.
**Usage:** "Reserve the capacity up front if you already know how big the Vec will get."
**Related:** dynamic array, slice, capacity, ownership
**Plain:** A list that can grow, with its items stored side by side so any one can be reached quickly.
**Simple:** A row of numbered seats that gets moved to a bigger hall when it fills up.

### Option in Rust (Some, None)
**Meaning:** The standard enum for a value that may be missing: Some(value) or None. Rust has no null for ordinary references, so the compiler makes you handle the empty case before using the value.
**Usage:** "find returns an Option, so handle None before reading the name."
**Related:** Result, match, unwrap, null
**Plain:** A box that either holds something or is clearly marked empty. You must check before using what is inside.
**Simple:** A gift box with a label saying whether it is empty, so you never reach in blindly.

### Result in Rust (Ok, Err)
**Meaning:** The standard enum for operations that can fail: Ok(value) on success or Err(error) on failure. The ? operator passes errors up to the caller, and the compiler warns if a Result is ignored.
**Usage:** "Return a Result and use ? instead of panicking inside the library."
**Related:** error handling, question mark operator, Option, panic
**Plain:** The answer is either "it worked, here is the value" or "it failed, here is why".
**Simple:** A delivery slip that arrives either with the parcel or with a note explaining why it couldn't be delivered.

### unwrap and expect
**Meaning:** Methods on Option and Result that return the contained value or panic if there is none. expect adds your own message. They suit tests and cases that truly can't happen, less so normal error handling.
**Usage:** "Replace that unwrap with an expect that says which config value was missing."
**Related:** panic, Option, Result, question mark operator
**Plain:** "Give me the value, and crash if it isn't there." One version lets you write why.
**Simple:** Grabbing the milk from the fridge without looking. If there is none, everything stops right there.

### unwrap_or, map and and_then
**Meaning:** Methods on Option and Result that handle values without a full match. unwrap_or supplies a fallback, map transforms a present value, and and_then chains a step that may itself fail or be empty.
**Usage:** "Just use unwrap_or with the default port instead of that match block."
**Related:** combinator, Option, Result, closure
**Plain:** Shortcuts for saying what to do with a value that might be missing.
**Simple:** "Take the note if there is one, translate it, and if there's none, use the standard text."

### if let and let else
**Meaning:** Short Rust forms for a single pattern. if let runs a block when the value matches. let else binds the matched parts into the surrounding scope and must leave, for example by return, when it doesn't match.
**Usage:** "Use let else for the early return, it saves a whole level of nesting."
**Related:** pattern matching, match, Option, guard clause
**Plain:** A quick way to say "if it looks like this, take the inside out", with or without a fallback.
**Simple:** "If the parcel contains a key, take it out. Otherwise go home."

### Rust match (match arm)
**Meaning:** Rust's pattern matching expression. Each arm pairs a pattern with the code to run, and the arms together must cover every possible value, so a new enum variant makes incomplete matches fail to compile.
**Usage:** "Avoid the catch-all arm here, then the compiler will flag new variants for us."
**Related:** pattern matching, exhaustiveness checking, Rust enum, match guard
**Plain:** A list of cases with what to do for each one. The computer refuses the program if a case is forgotten.
**Simple:** A coin sorter needs a slot for every kind of coin, or it isn't allowed to run.

### Rust enum
**Meaning:** A type whose value is exactly one of several named variants, each of which can carry its own data. It is Rust's form of a tagged union and works closely with match.
**Usage:** "Model the connection state as an enum, so a socket only exists in the Connected variant."
**Related:** algebraic data type, match, Option, tagged union
**Plain:** A value that is one of a fixed set of options, and each option can bring its own extra details.
**Simple:** A payment is cash, card or voucher. Only the card carries a number, and only the voucher a code.

### impl block
**Meaning:** The part of Rust code where methods and associated items are written for a type, separate from its field definitions. impl Trait for Type implements a trait, and a type can have several impl blocks.
**Usage:** "Add the helper to the impl block below the struct."
**Related:** struct, method, Rust trait, associated function
**Plain:** The section that says what a type of thing can do, kept apart from what it contains.
**Simple:** One page lists the parts of a blender, another page lists what you can do with it.

### self, &self and &mut self
**Meaning:** The first parameter of a Rust method says how it takes the object: self takes ownership, &self borrows it for reading and &mut self borrows it for changing.
**Usage:** "That method should take &self, it only reads the fields."
**Related:** ownership, borrowing, method, mutable reference
**Plain:** A method states whether it will keep the object, just look at it or change it.
**Simple:** With your bike, a friend may keep it, look at it or borrow it to adjust the saddle.

### associated function (Type::new)
**Meaning:** A function defined in an impl block without a self parameter, called on the type as Type::name. The common example is new, which by convention acts as a constructor.
**Usage:** "Call Config::new to get one with sensible defaults."
**Related:** impl block, constructor, Default trait, static method
**Plain:** A function that belongs to a kind of thing rather than to one particular item, often used to create new items.
**Simple:** You ask the bakery, not a particular loaf, to bake you a new loaf.

### Rust trait
**Meaning:** A named set of methods and associated items that types can implement. Traits express shared behavior, constrain generics and allow dynamic dispatch through dyn. They may provide default method bodies.
**Usage:** "Implement the Display trait so we can print the error directly."
**Related:** impl block, trait bound, interface, dyn Trait
**Plain:** A promise that a type can do certain things. Different types can make the same promise in their own way.
**Simple:** "Can be charged by USB" is a promise both a lamp and a speaker can keep, each with its own insides.

### trait bound (where clause)
**Meaning:** A requirement that a generic type implement certain traits, written after the parameter or in a where clause. It lets the generic code use those traits' methods and rejects types that don't fit.
**Usage:** "Add a Clone bound on T, we need to duplicate the items."
**Related:** generics, Rust trait, monomorphization, type constraint
**Plain:** A rule saying "this works with any type, as long as it can do these things".
**Simple:** A car rental takes any customer, provided they have a driver's license.

### blanket implementation
**Meaning:** An implementation of a trait for every type that satisfies a bound, such as impl<T: Display> ToString for T. One impl covers types that haven't been written yet.
**Usage:** "You get to_string for free through the blanket implementation once you implement Display."
**Related:** trait bound, generics, Rust trait, coherence
**Plain:** One rule that gives a new ability to every type that already has a certain other ability.
**Simple:** A gym rule that anyone with a membership card may use the lockers, including people who join next year.

### supertrait
**Meaning:** A trait that another trait requires. Writing trait Pet: Animal means every type implementing Pet must also implement Animal, so code using Pet can call Animal's methods.
**Usage:** "Make Debug a supertrait of Plugin so we can always log them."
**Related:** Rust trait, trait bound, interface inheritance, dyn Trait
**Plain:** A rule that you can only have one ability if you already have another.
**Simple:** A lifeguard badge requires that you can swim, so anyone with the badge can be sent into the water.

### marker trait
**Meaning:** A trait with no methods that only states a property of a type, which the compiler or generic code can rely on. Send, Sync and Copy are standard examples.
**Usage:** "Send is just a marker trait, there is nothing to implement except the promise."
**Related:** auto trait, Send and Sync, Copy, trait bound
**Plain:** A label on a type that says something about it, without adding any actions.
**Simple:** A "fragile" sticker doesn't change the parcel, but it tells handlers how it may be treated.

### auto trait
**Meaning:** A trait the compiler implements automatically for a type when all of its parts qualify. Send and Sync are the main examples; a single field such as an Rc removes them from the whole type.
**Usage:** "The struct holds an Rc, so the auto trait Send is gone and you can't move it to another thread."
**Related:** marker trait, Send and Sync, Rc, thread safety
**Plain:** Some labels are given to a type automatically, but only if everything inside it earns them too.
**Simple:** A meal counts as vegetarian automatically if every ingredient is, and one slice of ham removes the label.

### Copy vs Clone
**Meaning:** Copy types are duplicated implicitly by copying their bits on assignment, and the original stays usable. Clone is an explicit call to clone(), which may do costly work such as allocating a new buffer.
**Usage:** "A clone here copies the whole vector on every iteration, borrow it instead."
**Related:** move semantics, ownership, marker trait, borrowing
**Plain:** Small simple values are copied without asking. Bigger ones are only duplicated when you say so.
**Simple:** Telling someone a number gives them their own copy instantly. Duplicating a photo album takes a deliberate trip to the print shop.

### Drop trait
**Meaning:** A trait with a drop method that Rust calls automatically when an owned value goes out of scope. It is used to release resources such as files, locks and memory, following the RAII idea.
**Usage:** "The lock releases when the guard is dropped, so keep its scope small."
**Related:** RAII, ownership, scope, destructor
**Plain:** Cleanup that happens by itself the moment something is no longer needed.
**Simple:** A hotel room's lights go off on their own when you take your key card out on the way out.

### From and Into
**Meaning:** Standard Rust traits for conversions between types that can't fail. Implementing From<A> for B also gives A an into() method producing B. Conversions that can fail use TryFrom and TryInto.
**Usage:** "Implement From for your error type and the ? operator converts it for you."
**Related:** TryFrom, type conversion, question mark operator, blanket implementation
**Plain:** An agreed way to turn one kind of value into another when it always works.
**Simple:** Pouring a small cup into a bigger jug always works. The other direction might spill, so it counts as a different kind of job.

### Deref coercion (Deref)
**Meaning:** Rust automatically converts a reference to a type implementing Deref into a reference to its target, for example &String to &str or &Box<T> to &T, when a function call or method lookup needs it.
**Usage:** "You can pass &name straight in, Deref coercion turns the &String into &str."
**Related:** smart pointer, String vs &str, Box, auto-referencing
**Plain:** The language quietly unwraps a container reference to reach what is inside when that is what's needed.
**Simple:** Asked to read the letter, you are handed the envelope and naturally look inside without being told.

### Display and Debug ({} and {:?})
**Meaning:** Two Rust formatting traits. {} uses Display, the user-facing text you implement yourself. {:?} uses Debug, a developer view that can usually be derived automatically.
**Usage:** "Derive Debug on the struct so you can print it with {:?} while testing."
**Related:** derive macro, format string, Rust trait, error type
**Plain:** Rust prints a value in two ways: a nice one for users and a detailed one for programmers.
**Simple:** A product has a shiny front label for shoppers and a spec sheet for the repair technician.

### Default trait (..Default::default())
**Meaning:** A trait that provides a type's standard starting value through default(). It can often be derived, and ..Default::default() fills the remaining fields when building a struct.
**Usage:** "Set only the timeout and fill the rest with ..Default::default()."
**Related:** derive macro, struct update syntax, builder pattern, associated function
**Plain:** Each type can say what a sensible starting version looks like, and you only change what you care about.
**Simple:** A new phone comes with standard settings. You change the ringtone and leave everything else.

### iterator adapter (collect)
**Meaning:** Methods such as map and filter that turn one iterator into another without doing any work yet. A consuming method such as collect or sum then pulls the items through the chain.
**Usage:** "Nothing runs until you collect, the map alone is lazy."
**Related:** iterator, lazy evaluation, closure, method chaining
**Plain:** You describe the processing steps first, and they only happen when you ask for the final result.
**Simple:** An assembly line is set up with its stations, but nothing moves until someone at the end asks for finished goods.

### Fn, FnMut and FnOnce
**Meaning:** The three traits Rust closures implement, based on how they use what they capture. FnOnce can be called at least once and may consume values, FnMut may change them and Fn only reads them, so it can be called repeatedly.
**Usage:** "The callback updates a counter, so the bound has to be FnMut."
**Related:** closure, move closure, trait bound, ownership
**Plain:** A label for what a small inline function does with the things it took from its surroundings: look, change or use up.
**Simple:** Reading a recipe, writing notes in it and tearing out the page are three different uses of the same book.

### move closure
**Meaning:** A Rust closure marked with move takes ownership of the variables it captures, or copies them if they are Copy, instead of borrowing them. It is common when the closure outlives the current function, as with spawned threads.
**Usage:** "Add move to the thread closure, otherwise it borrows a variable that may be gone."
**Related:** closure, ownership, thread spawning, lifetime
**Plain:** The small function takes its belongings with it instead of only pointing at them.
**Simple:** Someone leaving on a trip packs their own map, rather than counting on the one pinned up at home.

### lifetime annotation ('a)
**Meaning:** A name such as 'a that describes how the lifetimes of references relate, for example that a returned reference lives no longer than an argument. It doesn't extend anything; it lets the compiler check validity.
**Usage:** "The function returns part of its input, so tie both to the same lifetime 'a."
**Related:** borrow checker, reference, lifetime elision, 'static
**Plain:** A note telling the computer how long a borrowed thing stays usable, compared with the thing it came from.
**Simple:** A guest pass marked "valid only as long as your host's visit". It states the link but doesn't lengthen the visit.

### static lifetime ('static)
**Meaning:** The lifetime that can last for the whole program, as for string literals. As a bound, T: 'static means a type holds no shorter-lived borrows, which owned values also satisfy; they need not live forever.
**Usage:** "thread::spawn needs 'static data, so clone the name or wrap it in an Arc."
**Related:** lifetime annotation, ownership, Arc, scoped threads
**Plain:** Either something that stays available as long as the program runs, or something that doesn't depend on any temporary loan.
**Simple:** A street's name plate stays up all along. Something you own outright can be thrown out any time, but nobody can demand it back.

### borrow of moved value (E0382)
**Meaning:** A Rust compiler error for using a value after its ownership moved elsewhere, such as into a function or another variable. Fixes include passing a reference, cloning or restructuring so the value isn't needed again.
**Usage:** "E0382: you passed the vector by value and then tried to print it."
**Related:** move semantics, ownership, borrowing, Clone
**Plain:** You gave something away and then tried to use it as if you still had it.
**Simple:** You handed your only ticket to a friend and then try to get in with it.

### cannot borrow as mutable (E0502, E0499)
**Meaning:** Rust errors for conflicting borrows. E0502 means a mutable borrow overlaps with a shared one, or the reverse. E0499 means two mutable borrows of the same value overlap. Shortening one borrow usually fixes it.
**Usage:** "You get E0502 because you push to the list while still holding its first item."
**Related:** borrow checker, mutable reference, shared reference, non-lexical lifetimes
**Plain:** You tried to change something while something else was still looking at it or changing it.
**Simple:** Repainting a sign while someone is still reading from it, or two painters on the same sign at once.

### borrowed value does not live long enough (E0597)
**Meaning:** A Rust error raised when a reference is still used after the value it points to would be destroyed, for example a reference to a local kept outside its block. Return or store an owned value, or widen the owner's scope.
**Usage:** "Move the declaration outside the loop, the borrow doesn't live long enough."
**Related:** lifetime, scope, ownership, dangling reference
**Plain:** You kept a pointer to something that is about to be thrown away.
**Simple:** Keeping the number of a hotel room phone after checking out and expecting to still be reached there.

### fighting the borrow checker
**Meaning:** Slang for repeatedly hitting ownership and borrowing errors, typically while new to Rust. It often signals a design that shares mutable data too freely and gets easier with clearer ownership.
**Usage:** "I spent the afternoon fighting the borrow checker, then just gave each object a single owner."
**Related:** borrow checker, ownership, lifetime annotation, Clone
**Plain:** Struggling with Rust's strict rules about who may use or change each piece of data.
**Simple:** A new driver keeps being stopped by the parking sensors until they learn how much room they really need.

### non-lexical lifetimes (NLL)
**Meaning:** The Rust borrow checker's analysis in which a borrow lasts until its last use, based on control flow, instead of until the end of its block. Many programs that were once rejected now compile.
**Usage:** "Thanks to NLL you can push to the list right after your last read of that reference."
**Related:** borrow checker, lifetime, scope, Polonius
**Plain:** A borrowed item is considered free as soon as you're done with it, not only when the whole section ends.
**Simple:** A shared meeting room becomes free when your talk ends, not when your booking slot runs out.

### Polonius
**Meaning:** A reformulation of Rust's borrow checker analysis that tracks where references can come from, so it can accept some valid programs that the non-lexical lifetimes analysis rejects, such as certain conditional returns of a borrow.
**Usage:** "This pattern is sound, NLL just can't see it, but Polonius accepts it."
**Related:** borrow checker, non-lexical lifetimes (NLL), lifetime, rustc
**Plain:** A newer, smarter way for Rust to check borrowing, which can recognize more safe code as safe.
**Simple:** A guard who follows exactly where each visitor goes can admit some that a simpler rule would turn away.

### Arc and Mutex
**Meaning:** The common Rust pattern Arc<Mutex<T>> for mutable data shared between threads. Arc is an atomically reference-counted pointer that gives several owners, and Mutex lets only one thread access the data at a time.
**Usage:** "Wrap the cache in Arc<Mutex<...>> and clone the Arc for each worker."
**Related:** reference counting, lock, Send and Sync, RwLock
**Plain:** One part lets many workers share the same item, the other makes sure only one of them touches it at a time.
**Simple:** Several roommates each have a key to the cupboard, but it has room for only one person inside.

### Rust channel (mpsc)
**Meaning:** A queue for sending values between threads. The standard library's mpsc channel allows multiple senders and a single receiver, and sending moves ownership of the value to the receiving side.
**Usage:** "Send the results back over a channel instead of sharing a locked vector."
**Related:** message passing, thread, Arc and Mutex, ownership
**Plain:** A pipe that carries items from some workers to one collector.
**Simple:** Several people drop notes into one mail slot, and one person on the other side reads them in turn.

### scoped threads (thread::scope)
**Meaning:** Threads started inside std::thread::scope that are guaranteed to finish before the scope ends. Because of that guarantee they may borrow local variables without needing Arc or 'static data.
**Usage:** "Use thread::scope so the workers can borrow the slice directly."
**Related:** thread spawning, borrowing, 'static, structured concurrency
**Plain:** Helpers that must finish before you leave the room, so they can safely use your things.
**Simple:** Friends may use your tools while visiting because you know they'll all be gone before you lock the shed.

### Rayon
**Meaning:** A popular Rust library for data parallelism. Changing iter() to par_iter() splits the work across a thread pool, with work stealing to balance it, while Rust's type rules prevent data races.
**Usage:** "Switch to par_iter from Rayon and the resize runs on all cores."
**Related:** iterator, work stealing, thread pool, data parallelism
**Plain:** An add-on that lets Rust go through a big list using several processor cores at once, with very little change to the code.
**Simple:** A stack of exam papers is split among several markers, and whoever finishes early takes some from another's pile.

### Future trait (Poll, Waker)
**Meaning:** The trait behind Rust's async code. A future does nothing until polled; poll returns Ready with a value or Pending, and in the latter case it arranges for a Waker to signal when polling again is worthwhile.
**Usage:** "You forgot to await it, and a future that is never polled does nothing."
**Related:** async and await, executor, Pin, coroutine
**Plain:** A job that only moves forward when someone checks on it, and that rings a bell when it is worth checking again.
**Simple:** A restaurant pager: you don't stand at the counter, it buzzes when you should go and look.

### no_std
**Meaning:** A crate attribute, #![no_std], that drops the Rust standard library and keeps only the core library, optionally with alloc for heap types. It is used for embedded firmware, kernels and other environments without an operating system.
**Usage:** "The driver crate is no_std, so you can't pull in anything that needs files or threads."
**Related:** core library, alloc, embedded development, bare metal
**Plain:** Rust without the parts that expect an operating system underneath.
**Simple:** Camping cooking: no built-in kitchen, only the basic gear that works anywhere.

### dyn compatibility (object safety)
**Meaning:** The rules for whether a trait can be used as a trait object behind dyn. For example, its methods callable through dyn can't be generic over types, and the trait can't require Self: Sized.
**Usage:** "That generic method makes the trait not dyn compatible, add where Self: Sized to it."
**Related:** trait object, dynamic dispatch, vtable, Rust trait
**Plain:** Rules deciding whether different types can be handled through one common handle at run time.
**Simple:** A universal remote can only offer buttons that work without knowing the exact device model.

### Sized trait (?Sized, dynamically sized type)
**Meaning:** Sized marks types whose size is known at compile time, and generic parameters require it by default. ?Sized relaxes this, so dynamically sized types such as str, slices or dyn Trait can be used behind a pointer.
**Usage:** "Add ?Sized to the bound so the function also accepts str."
**Related:** slice, trait object, marker trait, reference
**Plain:** Some kinds of data have a fixed size and some don't. The flexible ones can only be handled through a pointer to them.
**Simple:** A box of a known size fits on a shelf directly. A hose of any length is managed by holding a tag on it.

### PhantomData
**Meaning:** A zero-sized marker type, PhantomData<T>, added as a field to tell the compiler that a struct behaves as if it used a type or lifetime parameter it doesn't actually store. It affects checks such as variance and auto traits.
**Usage:** "Add a PhantomData field so the ID types for users and orders can't be mixed."
**Related:** generics, marker trait, variance, newtype
**Plain:** An invisible tag that takes no space but tells the computer what something is meant to be associated with.
**Simple:** Two identical empty key rings, one marked "house" and one "car", so they are never confused.

### Cow
**Meaning:** Short for clone on write, a Rust type that holds either borrowed or owned data. It reads through the borrow and makes an owned copy only when a change is needed.
**Usage:** "Return a Cow so we only allocate when the string actually needs escaping."
**Related:** copy-on-write, borrowing, String vs &str, Clone
**Plain:** It uses the original as long as you only look, and makes a copy only when you want to change something.
**Simple:** You read a shared document as it is and only save your own copy once you want to edit it.

### OnceCell and LazyLock
**Meaning:** Rust standard library types for one-time initialization. OnceCell holds a value that can be set once, and OnceLock is its thread-safe form. LazyLock runs its initializer on first access, safely across threads.
**Usage:** "Put the compiled regex in a static LazyLock so it's only built once."
**Related:** lazy initialization, static, interior mutability, Mutex
**Plain:** Containers that get filled a single time and then stay that way, often only when first needed.
**Simple:** An office coffee pot that the first person to arrive brews, and everyone later just pours from it.

### generic associated types (GATs)
**Meaning:** Associated types in a Rust trait that take their own generic or lifetime parameters, such as type Item<'a>. They allow traits where the returned type borrows from self on each call.
**Usage:** "A lending iterator needs a GAT so each item can borrow from the iterator."
**Related:** associated type, lifetime annotation, generics, Rust trait
**Plain:** A trait can leave a type open that still has blanks of its own to be filled in later.
**Simple:** A form says "each branch names its ticket style", and that style still has a space for the date.

### anyhow and thiserror
**Meaning:** Two popular Rust error crates. anyhow gives one catch-all error type with added context, which suits applications. thiserror derives error implementations for your own enums, which suits libraries whose callers need to tell errors apart.
**Usage:** "Use thiserror in the library and anyhow in the command-line tool."
**Related:** Result, Error trait, question mark operator, derive macro
**Plain:** Two add-ons that make handling errors in Rust less work: one lumps all errors together, the other helps you define distinct ones.
**Simple:** A single "problem report" tray for an office, versus separate labeled forms for each kind of fault.

### Miri
**Meaning:** An interpreter for Rust's mid-level representation that runs programs or tests and detects many kinds of undefined behavior, such as out-of-bounds access in unsafe code. It is run with cargo miri on nightly and only checks the paths executed.
**Usage:** "Run the tests under Miri before we trust that unsafe block."
**Related:** undefined behavior, unsafe Rust, MIR, sanitizer
**Plain:** A slow, very careful way of running Rust code that watches for forbidden memory use.
**Simple:** A practice drive with an instructor watching every move. Mistakes are spotted only on the roads you actually drive.

### cargo test and doctest
**Meaning:** cargo test builds and runs a Rust project's unit tests, integration tests and doctests. Doctests are code examples in documentation comments, compiled and run so that the examples stay correct.
**Usage:** "cargo test fails on a doctest, the example in the docs is out of date."
**Related:** unit test, integration test, documentation comment, rustdoc
**Plain:** One command checks that the code works, including the examples written in its instructions.
**Simple:** Before printing a cookbook, you cook every recipe in it to make sure each one still works.

### bindgen and cbindgen
**Meaning:** Two tools for connecting Rust and C. bindgen generates Rust declarations from C headers, and cbindgen goes the other way, producing C or C++ headers from a Rust library's exported items.
**Usage:** "Let bindgen generate the declarations in build.rs instead of writing them by hand."
**Related:** foreign function interface (FFI), build script, header file, repr C attribute
**Plain:** Tools that write the translation sheets so code in Rust and code in C can call each other.
**Simple:** Two translators working in opposite directions, each turning one side's phrase list into the other's language.

### PyO3 (maturin)
**Meaning:** PyO3 is a Rust library for writing Python extension modules, or for calling Python from Rust. maturin is the companion tool that builds such projects and packages them as Python wheels.
**Usage:** "Rewrite the hot function in Rust with PyO3 and build it with maturin."
**Related:** Python C extension, wheel, foreign function interface (FFI), Cython
**Plain:** A way to write a fast part of a Python program in Rust and use it like normal Python code.
**Simple:** Fitting a strong new motor into a familiar machine, so the buttons stay the same but it runs faster.

### repr C attribute
**Meaning:** The attribute #[repr(C)] tells the Rust compiler to lay out a struct or union by C's rules, keeping fields in declared order with C padding. Without it, Rust may reorder fields, so types shared with C need it.
**Usage:** "Add repr(C) to that struct before passing it across the FFI boundary."
**Related:** foreign function interface (FFI), memory layout, padding, alignment
**Plain:** An instruction to arrange data in memory the way the C language does, so both sides read it correctly.
**Simple:** Agreeing on a fixed order of boxes on a form, so the other office reads each answer from the right box.

### MaybeUninit
**Meaning:** A standard library wrapper for memory that may not yet hold a valid value. It lets unsafe code allocate first and fill later without undefined behavior, and you call assume_init only once the value is fully written.
**Usage:** "Use MaybeUninit for the buffer, creating an uninitialized array directly is undefined behavior."
**Related:** unsafe Rust, undefined behavior, memory initialization, raw pointer
**Plain:** A container that says "there may be nothing sensible in here yet", until the programmer confirms it has been filled.
**Simple:** An empty jar labeled "do not eat yet". You only change the label once you've actually filled it.
