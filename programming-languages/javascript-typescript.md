# JavaScript and TypeScript

Everyday JavaScript and TypeScript features, type-level tools and common pitfalls.

### var, let and const
**Meaning:** JavaScript's three variable declarations: var is function-scoped and hoisted, while let and const are block-scoped. const only prevents reassigning the name, so the object it refers to can still be changed.
**Usage:** "Replace var with let in that loop, otherwise every callback sees the last index."
**Related:** scope, constant, temporal dead zone, mutable vs immutable
**Plain:** The three ways to name a value in JavaScript. They differ in where the name works and whether it can point to something else.
**Simple:** const is a fixed parking space: the car can't be swapped, but you can still repaint it.

### temporal dead zone (TDZ, JavaScript hoisting)
**Meaning:** The part of a scope between its start and a let, const or class declaration, where using the name throws a ReferenceError. Declarations are hoisted, meaning registered before the code runs, but only var starts as undefined and function declarations are ready at once.
**Usage:** "You get that ReferenceError because the config is read inside the temporal dead zone, a line above its declaration."
**Related:** scope, variable, definite assignment analysis
**Plain:** The stretch of code where a name already exists but may not be used yet.
**Simple:** A reserved table with a sign on it: the place is yours, but you can't sit before it's laid.

### this binding (call, apply, bind)
**Meaning:** How JavaScript decides what this refers to: for normal functions it depends on how the function is called, not where it is defined. Arrow functions take this from the surrounding scope, and bind, call or apply set it explicitly.
**Usage:** "Passing the method as a callback loses the this binding, so use an arrow function."
**Related:** this / self, lambda, method, callback
**Plain:** In JavaScript, the word this can mean different objects depending on how a piece of code is started.
**Simple:** The word "here": its meaning changes with whoever is saying it.

### Promise combinators (Promise.all, allSettled, race, any)
**Meaning:** JavaScript functions that combine several promises: all fails as soon as one rejects, allSettled waits for every outcome, race takes the first to settle and any the first to succeed. None of them cancels the remaining work.
**Usage:** "Use Promise.allSettled for the widgets, so one failing request doesn't blank the whole dashboard."
**Related:** promise, async/await, AbortController, concurrency limit
**Plain:** Ways to wait for several background jobs together, either for all of them or for the fastest.
**Simple:** A group dinner: start when everyone has arrived, or as soon as the first guest does.

### tagged template literal (template tag)
**Meaning:** A JavaScript template string prefixed with a function, which receives the text parts and the interpolated values separately. Libraries use it for CSS, GraphQL, or SQL where values become bound parameters instead of text.
**Usage:** "The sql helper is a tagged template literal, so the user ID is sent as a parameter, not pasted into the query."
**Related:** string interpolation, DSL, prepared statement, template string literal
**Plain:** A way to hand a text with filled-in gaps to a helper that can treat the gaps specially.
**Simple:** Handing a tailor the pattern and the fabric separately instead of a finished shirt.

### IIFE (immediately invoked function expression)
**Meaning:** A function that is defined and called in the same expression. Before ES modules it was the standard way to keep variables out of the global scope; today it mostly appears in bundler output and to use await inside a non-async context.
**Usage:** "The old widget is wrapped in an IIFE, so none of its variables leak onto window."
**Related:** scope, closure, global state, ES modules
**Plain:** A piece of code that runs once, right where it is written, and keeps its names to itself.
**Simple:** A pop-up shop: set up, used and gone, with nothing left on the street.

### automatic semicolon insertion (ASI)
**Meaning:** The JavaScript rule by which the parser adds missing semicolons at certain line breaks. A line break right after return ends the statement, so the value on the next line is ignored, and a line starting with ( or [ can attach to the previous one.
**Usage:** "The function returns undefined because automatic semicolon insertion ended the return at the line break."
**Related:** Prettier, parser, token, syntax error
**Plain:** JavaScript adds missing end marks to code by itself, and sometimes puts them in the wrong place.
**Simple:** An overeager editor who adds a full stop at the end of every line, even in mid-sentence.

### BigInt
**Meaning:** A JavaScript primitive for integers of arbitrary size, written with an n suffix such as 10n. Normal numbers are exact only up to 2^53 - 1; BigInt values cannot be mixed with them in arithmetic, and JSON.stringify throws on them.
**Usage:** "Those 64-bit IDs lose their last digits in JavaScript, so parse them as BigInt or keep them as strings."
**Related:** integer type, floating point, primitive type, JSON
**Plain:** A kind of number in JavaScript that can be as large as you like and stays exact.
**Simple:** An odometer that just grows another digit instead of rounding.

### WeakMap and WeakRef (weak collections)
**Meaning:** JavaScript objects that refer to other objects without keeping them alive: a WeakMap attaches data to a key object, and a WeakRef may return undefined once its target was collected. WeakMap suits caches and private data; collection timing is unpredictable, so logic must not depend on it.
**Usage:** "Cache the layout in a WeakMap keyed by the element, so it disappears when the element does."
**Related:** garbage collection, weak reference, memory leak, cache
**Plain:** A way to remember something about an object without stopping the computer from clearing that object away.
**Simple:** A sticky note on a parcel: when the parcel is thrown out, the note goes too.

### Temporal (JavaScript Temporal API)
**Meaning:** The modern JavaScript date and time API, finished in 2026 and due in the ES2027 standard, with immutable types for instants, plain dates, times, durations and time zones. It fixes long-standing problems of Date, such as mutability, months counted from zero and missing time zone support.
**Usage:** "Store the meeting as a Temporal.ZonedDateTime so the daylight saving change doesn't shift it."
**Related:** time zone, mutable vs immutable, Polyfill, Unix timestamp
**Plain:** A newer way for JavaScript to handle dates and times correctly, including time zones.
**Simple:** Swapping a wall clock with one hand for a proper calendar, watch and world clock.

### using declaration (explicit resource management)
**Meaning:** A JavaScript and TypeScript declaration that automatically calls an object's Symbol.dispose method when the scope ends, even after an error. await using does the same for asynchronous cleanup.
**Usage:** "Declare the file handle with using, so it's closed even if the parser throws."
**Related:** context manager, RAII, defer statement, IDisposable and using
**Plain:** A way to say that something should be tidied up automatically as soon as you are done with it.
**Simple:** A tap in a public restroom that shuts itself off when you walk away.

### conditional type (infer)
**Meaning:** A TypeScript type that picks between two types with the form T extends U ? X : Y, optionally extracting part of a type with infer. Over a naked type parameter it is applied to each member of a union separately, which often surprises.
**Usage:** "Write a conditional type that unwraps the promise, so callers see the resolved value's type."
**Related:** type-level function, mapped type, union type, generics
**Plain:** A rule for data descriptions that says: if it looks like this, use one description, otherwise the other.
**Simple:** A sorting machine at the post office: letters go left, parcels go right.

### mapped type (keyof)
**Meaning:** A TypeScript type that builds a new object type by looping over the keys of another, often obtained with keyof, and changing each property. Built-in helpers such as Partial and Readonly are written this way.
**Usage:** "Use a mapped type to derive the form errors from the form values, so new fields can't be forgotten."
**Related:** utility types, conditional type, generics, structural typing
**Plain:** A way to describe a new kind of object by going through every part of an existing one and adjusting it.
**Simple:** A photocopier with a filter: same form, but every field now says "optional".

### template literal type
**Meaning:** A TypeScript type that builds string types from other types with template syntax, for example combining size and colour names into every allowed CSS class. Large combinations multiply quickly and slow down the type checker.
**Usage:** "A template literal type makes the event name `on` plus any field name, so typos no longer compile."
**Related:** literal type, mapped type, union type, string interpolation
**Plain:** A pattern that says exactly which texts are allowed, built from smaller pieces.
**Simple:** A licence plate rule: two letters, a dash, then four digits, and nothing else is accepted.

### utility types (Partial, Pick, Omit, Record)
**Meaning:** Generic helper types shipped with TypeScript that derive new types from existing ones, such as Partial for all-optional, Pick and Omit for choosing properties, and Record for key-value objects. Omit does not check that the listed keys exist.
**Usage:** "Type the update payload as a Partial of User using the utility types, instead of copying the interface."
**Related:** mapped type, conditional type, type alias, generics
**Plain:** Ready-made tools for turning one data description into a slightly different one.
**Simple:** Cookie cutters for dough you already have, instead of mixing a new batch.

### satisfies operator
**Meaning:** A TypeScript operator that checks an expression against a type without changing the expression's own inferred type. Unlike a type annotation it keeps precise literal types, and unlike an as assertion it does not silence errors.
**Usage:** "Use satisfies on the routes object, so typos are caught but we still get the exact keys."
**Related:** type annotation, type inference, literal type, const assertion
**Plain:** A way to have data checked against a rule without losing the finer details about it.
**Simple:** A height check at the ride entrance: you must pass it, but nobody rewrites your exact height.

### const assertion (as const)
**Meaning:** A TypeScript assertion that infers the narrowest possible type for a literal: exact values instead of string or number, and readonly properties and tuples. It exists only for the type checker, so the object is not frozen at runtime.
**Usage:** "Add as const to the list of roles, then derive the role type from it."
**Related:** literal type, satisfies operator, type inference, tuple
**Plain:** A note telling TypeScript that these values are exact and will not change.
**Simple:** Writing in pen instead of pencil: the label now says exactly this, not something like it.

### type predicate (user-defined type guard)
**Meaning:** A TypeScript return type such as x is User, which tells the checker that the argument has that type whenever the function returns true. The compiler does not verify the logic, so a wrong check misleads every caller.
**Usage:** "The type predicate only checks for an id field, so a product passes as a user."
**Related:** type narrowing, union type, Zod, type safety
**Plain:** A yes-or-no check that also tells the tool what kind of thing it is looking at.
**Simple:** A bouncer's stamp: everyone inside trusts it, so a careless bouncer causes trouble all night.

### non-null assertion (!)
**Meaning:** The TypeScript postfix ! that tells the checker a value is not null or undefined. It produces no runtime check, so a wrong assumption still crashes later.
**Usage:** "Drop the non-null assertion and handle the missing element, because that page variant doesn't render it."
**Related:** null safety, strictNullChecks, optional chaining, force unwrap
**Plain:** A mark in the code that says: trust me, there is something here. Nobody checks whether that is true.
**Simple:** Telling the delivery driver someone is definitely home without ringing first.

### strictNullChecks
**Meaning:** The TypeScript compiler option, part of strict mode, that makes null and undefined separate types which must be handled explicitly. Without it, every type silently allows them and many crashes go unreported.
**Usage:** "Turn on strictNullChecks one folder at a time; it found real bugs in the first hour."
**Related:** null safety, tsconfig.json, nullable type, non-null assertion
**Plain:** A setting that makes the tool warn whenever a value might be missing.
**Simple:** Switching on the dashboard light that tells you a door is open.

### excess property check
**Meaning:** A TypeScript check that reports unknown properties when an object literal is assigned directly to a type. It does not apply once the object goes through a variable, because structural typing allows extra properties.
**Usage:** "The typo in the options slipped through because the excess property check only looks at inline literals."
**Related:** structural typing, satisfies operator, literal, type safety
**Plain:** The tool complains about extra fields you typed by mistake, but only when you write them right there.
**Simple:** Airport staff weigh bags at the counter, not the ones already waved through at the gate.

### declaration merging (module augmentation)
**Meaning:** TypeScript combining several declarations with the same name, such as two interfaces, into one. It lets projects extend library types, for example adding a user field to a request object, but the change is global and can be hard to trace.
**Usage:** "The extra session field comes from declaration merging in our types folder, not from the library."
**Related:** type definitions, monkey patching, namespace, type alias
**Plain:** Several descriptions with the same name are joined into one bigger description.
**Simple:** Two people adding items to the same shopping list on the fridge.

### branded type (opaque type in TypeScript)
**Meaning:** A TypeScript pattern that adds a phantom marker to a base type so that, for example, a user ID and an order ID cannot be swapped even though both are strings. The marker exists only at compile time, so values must be created through a cast or a validating function.
**Usage:** "Make OrderId a branded type; we passed a customer ID to the refund call last week."
**Related:** newtype, phantom type, nominal typing, structural typing
**Plain:** A label that keeps two kinds of values apart even though they look the same.
**Simple:** Identical keys with different coloured caps, so you don't try the office key at home.

### Zod
**Meaning:** A TypeScript library in which you define a schema once, validate unknown data against it at runtime and infer the static type from it. It closes the gap left by erased types at boundaries such as API responses and forms.
**Usage:** "Parse the webhook body with Zod instead of casting it, so a changed field fails loudly."
**Related:** Pydantic, JSON schema, type erasure, type predicate
**Plain:** A tool that checks whether incoming data has the expected shape before a program uses it.
**Simple:** Checking a delivery against the order slip before signing for it.
