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

### ES6 (ES2015, TC39)
**Meaning:** The 2015 edition of ECMAScript, the JavaScript standard, which added classes, modules, let and const, arrow functions and promises. Since then the TC39 committee publishes a new edition every year.
**Usage:** "That runtime predates ES6, so no arrow functions without transpiling."
**Related:** polyfill, ES modules (ESM, import/export), transpiler, JavaScript class (constructor, extends)
**Plain:** A major update of the JavaScript language from 2015. TC39 is the group that decides what gets added.
**Simple:** One big renovation of a house, followed by small improvements every year after.

### Node.js
**Meaning:** A runtime that executes JavaScript outside the browser, built on the V8 engine, with APIs for files, networking and processes. It is used for servers and developer tools, with an event loop for non-blocking input and output.
**Usage:** "The build script runs on Node.js, so you need it installed even for the frontend."
**Related:** V8 (JavaScript engine), npm (npx), Deno and Bun, event loop
**Plain:** A program that lets JavaScript run on a computer or server, not only inside a web page.
**Simple:** A generator lets you use your appliance out in the field, away from the wall socket it was first made for.

### Deno and Bun
**Meaning:** Alternative JavaScript and TypeScript runtimes to Node.js with built-in tooling. Deno emphasizes permissions and web standard APIs, while Bun bundles a fast runtime, package manager, bundler and test runner.
**Usage:** "For that small script, Deno or Bun runs the TypeScript file directly."
**Related:** Node.js, type stripping (erasable syntax), npm (npx), V8 (JavaScript engine)
**Plain:** Two newer programs for running JavaScript, with more tools included from the start.
**Simple:** Newer kitchen machines that chop, mix and cook in one unit, next to the older setup of separate gadgets.

### V8 (JavaScript engine)
**Meaning:** Google's open source engine that parses, interprets and just-in-time compiles JavaScript and WebAssembly. It powers Chrome, Node.js and other software, and manages memory with a garbage collector.
**Usage:** "V8 deoptimizes that function because the object shapes keep changing."
**Related:** Node.js, just-in-time compilation, garbage collection, hidden class
**Plain:** The part that actually reads and runs JavaScript code, making it fast while it goes.
**Simple:** An interpreter who translates on the spot and memorizes the phrases that come up again and again.

### npm (npx)
**Meaning:** The default package manager for Node.js and the name of the main JavaScript package registry. npm installs dependencies and runs scripts, while npx runs a package's command, downloading it first if needed.
**Usage:** "Run npx create-whatever once, no need to install it globally."
**Related:** package.json, Node.js, lockfile, dependency
**Plain:** A tool and online warehouse for reusable JavaScript code that you can add to your project.
**Simple:** A hardware store with delivery: you order parts for your project, or borrow a tool for one job.

### package.json
**Meaning:** The manifest file of a JavaScript package or project, listing its name, version, dependencies, scripts and settings such as the module type.
**Usage:** "Add a lint script to package.json so everyone runs the same command."
**Related:** npm (npx), lockfile, ES modules (ESM, import/export), tsconfig.json (strict flag)
**Plain:** The information sheet of a JavaScript project: what it is called, what it needs and how to run it.
**Simple:** The label on a flat-pack box listing the contents, required parts and basic steps.

### ES modules (ESM, import/export)
**Meaning:** The standard JavaScript module system using import and export statements. Imports are analyzed before execution, each module has its own scope, and it works in browsers and Node.js.
**Usage:** "Set type to module in package.json so Node treats these files as ESM."
**Related:** CommonJS (CJS, module.exports), dynamic import (import()), tree shaking, default export vs named export
**Plain:** The official way to split JavaScript into files that share pieces with each other.
**Simple:** Each workshop lists what it lends out and what it borrows, on a sign you can read before work starts.

### CommonJS (CJS, module.exports)
**Meaning:** The older module format of Node.js, which loads with require and exposes values through module.exports. Loading is synchronous and happens as the code runs.
**Usage:** "This package is still CommonJS, so the import gives you the whole exports object."
**Related:** ES modules (ESM, import/export), Node.js, dynamic import (import()), module resolution
**Plain:** The earlier way of sharing code between JavaScript files, still common in many packages.
**Simple:** Asking a neighbor for sugar at the moment you need it, and waiting at the door until they hand it over.

### default export vs named export
**Meaning:** A module can have one default export, imported under any name, and many named exports, imported by their names in braces. Named exports are easier to rename safely and to search for.
**Usage:** "Use a named export here, with the default export everyone calls it something different."
**Related:** ES modules (ESM, import/export), CommonJS (CJS, module.exports), tree shaking, barrel file
**Plain:** A file can offer one main item and any number of items that must be asked for by name.
**Simple:** A bakery's house special needs no name, you say the usual. Everything else you order by what it is called.

### dynamic import (import())
**Meaning:** The import() expression, which loads a module at run time and returns a promise for its exports. Bundlers use it to split code so features load only when needed.
**Usage:** "Lazy load the chart library with a dynamic import when the tab opens."
**Related:** ES modules (ESM, import/export), code splitting, lazy initialization (lazy loading), promise
**Plain:** Fetching a piece of code only at the moment the program needs it.
**Simple:** You bring the camping stove up from the cellar only when you decide to go camping.

### tree shaking
**Meaning:** A bundler optimization that drops exports nobody imports from the final JavaScript. It relies on the static structure of ES modules and on knowing that removed code has no side effects.
**Usage:** "Import just debounce from the ES build so tree shaking can drop the rest."
**Related:** dead code, ES modules (ESM, import/export), bundler, side effect
**Plain:** Removing unused code so the download is smaller.
**Simple:** Packing from a list of planned outfits: any piece of clothing that appears in no outfit stays at home, so the suitcase is lighter.

### undefined vs null
**Meaning:** In JavaScript, undefined means no value has been provided, as with a missing property or unassigned variable, while null is usually set on purpose to mean empty. The ?? operator treats both as missing.
**Usage:** "The API sends null for no avatar, undefined means we never loaded the field."
**Related:** loose vs strict equality (== vs ===), optional property, nullish coalescing, typeof operator
**Plain:** Two kinds of nothing: one where nothing was ever filled in, and one where someone deliberately wrote none.
**Simple:** A form field left untouched differs from one where you wrote none.

### loose vs strict equality (== vs ===)
**Meaning:** In JavaScript, == converts operands to a common type before comparing, which gives surprises such as 0 == "" being true. === is false whenever the types differ.
**Usage:** "Use triple equals, the double one makes the string zero match the number."
**Related:** type coercion, typeof operator, undefined vs null, truthy and falsy
**Plain:** One comparison bends the values to fit before checking, the other demands that they really match.
**Simple:** A strict cashier won't treat a voucher marked 5 as a 5 euro note, an easygoing one might.

### typeof operator
**Meaning:** A JavaScript operator returning a string naming a value's type, such as "string" or "function". It reports "object" for null and for arrays, so those need other checks.
**Usage:** "typeof won't tell you it's an array, use Array.isArray."
**Related:** undefined vs null, type guard, instanceof, typeof type query
**Plain:** A question you can ask about any value: what kind of thing are you? Some answers are broader than expected.
**Simple:** A sorting machine labels both a suitcase and an empty space on the belt as luggage, so you check again.

### strict mode (use strict)
**Meaning:** A stricter variant of JavaScript that turns silent mistakes into errors, such as assigning to an undeclared variable. It is enabled with "use strict" and applies automatically in ES modules and class bodies.
**Usage:** "In strict mode that typo throws instead of creating a global."
**Related:** ES modules (ESM, import/export), JavaScript class (constructor, extends), linter, globalThis
**Plain:** A setting that makes JavaScript complain about sloppy code instead of quietly allowing it.
**Simple:** A spell checker that refuses to save a document with an unknown word rather than adding it silently.

### function declaration vs function expression
**Meaning:** A declaration, function name() {}, is hoisted and callable before its line. An expression creates a function as a value, such as const f = () => {}, and is usable only after that assignment runs.
**Usage:** "You call it above the const, so make it a function declaration or move it up."
**Related:** hoisting, arrow function, temporal dead zone, closure
**Plain:** Two ways to write a function: one is available from the start, the other only after the line that creates it.
**Simple:** A name printed in the program is known before the show. A surprise guest exists only once announced.

### JavaScript object (object literal)
**Meaning:** A collection of key and value properties, written directly in braces as an object literal. Keys are strings or symbols, values can be anything including functions, and objects are assigned by reference.
**Usage:** "Just return an object literal with the id and name."
**Related:** JavaScript Map vs object, JSON, computed property name, prototype
**Plain:** A bundle of named values kept together, like a record with labeled fields.
**Simple:** A contact card with labeled lines for name, phone and birthday.

### computed property name
**Meaning:** An object literal key written in square brackets, whose value is calculated when the object is created, for example { [field]: value }.
**Usage:** "Use a computed property name so one handler updates whichever input changed."
**Related:** JavaScript object (object literal), shorthand property, JavaScript Symbol (Symbol.iterator), destructuring
**Plain:** The label of a value is worked out while the program runs and not typed in advance.
**Simple:** A blank name tag that is filled in with whoever walks through the door.

### shorthand property
**Meaning:** Writing { name } in an object literal as a short form of { name: name }, when the variable and the key share a name.
**Usage:** "Use the shorthand and just return { user, token }."
**Related:** JavaScript object (object literal), destructuring, computed property name, ES6 (ES2015, TC39)
**Plain:** A shortcut that avoids writing the same word twice.
**Simple:** Labeling a jar sugar and not "sugar: sugar".

### JavaScript array methods (forEach, some, every, find)
**Meaning:** Built-in methods that take a callback: forEach runs it for each element, some asks whether any matches, every whether all do, and find returns the first match. forEach ignores return values and doesn't await.
**Usage:** "Don't use forEach with async there, loop with for...of or map and Promise.all."
**Related:** higher-order function, for...in vs for...of, callback, splice vs slice
**Plain:** Ready-made ways to go through a list and do something or answer a question about it.
**Simple:** Checking a fruit crate: look at each one, ask if any is rotten, or pick the first ripe one.

### splice vs slice
**Meaning:** splice changes the array itself by removing or inserting elements and returns what was removed. slice leaves the array alone and returns a shallow copy of a range.
**Usage:** "You used splice and mutated the state, you wanted slice."
**Related:** JavaScript array methods (forEach, some, every, find), immutability, spread copy (shallow object copy), mutation
**Plain:** Two similar names with different effects: one cuts up the original list, the other copies a piece of it.
**Simple:** Tearing pages out of a notebook versus photocopying them.

### for...in vs for...of
**Meaning:** for...of loops over the values of an iterable such as an array or string. for...in loops over enumerable property names, including inherited ones, and is meant for objects.
**Usage:** "for...in on an array gives you index strings, use for...of."
**Related:** iterable, is not iterable, for await...of
**Plain:** One loop hands you the items, the other hands you their labels.
**Simple:** Emptying a drawer unit: you can read out the drawer labels, or take out the things inside.

### spread copy (shallow object copy)
**Meaning:** Using { ...obj } or [ ...array ] to make a new object or array with the same top-level entries. Nested objects are not copied, so both versions share them.
**Usage:** "Spread only copies one level, the address object is still the same one."
**Related:** structuredClone, immutability, Object.freeze, reference type
**Plain:** A quick copy of the outer layer, while anything inside is still shared.
**Simple:** Copying a keyring list gives you a new list, but both lists point to the same houses.

### structuredClone
**Meaning:** A built-in function that makes a deep copy of a value, including nested objects, Maps, Sets, dates and cycles. It throws on functions and DOM nodes, and class instances lose their prototype.
**Usage:** "Use structuredClone instead of the JSON round trip, it keeps the Date objects."
**Related:** spread copy (shallow object copy), serialization, deep copy, JSON.parse and JSON.stringify
**Plain:** A way to make a fully independent copy of data, all the way down.
**Simple:** Rebuilding a dollhouse room by room, so moving a chair in the copy leaves the original untouched.

### Object.freeze
**Meaning:** A function that prevents adding, removing or changing an object's own properties. It is shallow, so nested objects stay mutable, and writes are ignored silently outside strict mode.
**Usage:** "Freeze the config so a test can't change it for the next one."
**Related:** immutability, strict mode (use strict), readonly modifier, spread copy (shallow object copy)
**Plain:** Locks an object so its entries can't be changed, though things nested inside still can.
**Simple:** A sealed display case: you can't swap the jewelry box inside, but that box's drawer still opens.

### Object.keys, values and entries
**Meaning:** Functions returning an array of an object's own enumerable string-keyed property names, values, or key and value pairs. They let you use array methods on objects.
**Usage:** "Map over Object.entries to turn the totals into table rows."
**Related:** JavaScript object (object literal), for...in vs for...of, destructuring, JavaScript Map vs object
**Plain:** Ways to turn a record with labels into a list you can go through.
**Simple:** Copying a menu board into a list of dishes, of prices, or of dish and price together.

### JavaScript Map vs object
**Meaning:** Map is a key and value collection that accepts any key type, keeps insertion order, has a size and no inherited keys. Plain objects suit fixed, known fields and convert directly to JSON.
**Usage:** "Use a Map for the cache, the keys are user objects."
**Related:** JavaScript object (object literal), hash table, WeakMap, insertion order
**Plain:** Two ways to store things by key: a purpose-built lookup table, or an ordinary record.
**Simple:** A filing cabinet built for any kind of tag versus a printed form with fixed fields.

### JavaScript Symbol (Symbol.iterator)
**Meaning:** A primitive value that is unique, often used as a property key that can't collide with others. Well-known symbols such as Symbol.iterator let objects hook into language behavior like for...of.
**Usage:** "Add a Symbol.iterator method and you can spread your list class."
**Related:** iterable, is not iterable, computed property name, private class field (#field)
**Plain:** A special one-of-a-kind label, used so that two parts of a program never pick the same name by accident.
**Simple:** Two keys may look alike, but each is cut uniquely and opens only its own lock.

### JavaScript Proxy and Reflect
**Meaning:** A Proxy wraps an object and intercepts operations such as reading, writing or calling through handler functions. Reflect provides methods that perform the default operation, often used inside those handlers.
**Usage:** "The reactivity system uses a Proxy to notice when you assign a property."
**Related:** proxy pattern, getter and setter, metaprogramming, observer pattern
**Plain:** A stand-in that sits in front of an object and can react to everything done to it.
**Simple:** An assistant takes every call for the boss, may note or change it, then passes it through as usual.

### JavaScript class (constructor, extends)
**Meaning:** Syntax for creating objects with a constructor, methods and inheritance through extends. It is built on JavaScript's prototype chain, and a subclass constructor must call super before using this.
**Usage:** "Call super first in the constructor, or this isn't defined yet."
**Related:** prototype, private class field (#field), inheritance, ES6 (ES2015, TC39)
**Plain:** A blueprint for making similar objects, which can be based on another blueprint.
**Simple:** A cookie cutter makes many same-shaped cookies, and a fancier cutter can be made from it.

### private class field (#field)
**Meaning:** A class member whose name starts with #, accessible only inside the class body. The language enforces this at run time, unlike TypeScript's private keyword, which is only checked at compile time.
**Usage:** "Make the token a #field so nothing outside can read it."
**Related:** JavaScript class (constructor, extends), encapsulation, access modifier, closure
**Plain:** Data inside an object that only the object's own code can touch.
**Simple:** A diary with a lock that only its owner's hand can open.

### microtask queue (microtasks vs macrotasks)
**Meaning:** Promise callbacks and queueMicrotask go into the microtask queue, which is emptied completely after the current code finishes and before the next task such as a timer or event. Endless microtasks can starve everything else.
**Usage:** "The then callback runs before your zero millisecond timeout because it's a microtask."
**Related:** event loop, promise, setTimeout and setInterval, async/await
**Plain:** JavaScript has an express line for small follow-up jobs, which is served before the regular waiting line.
**Simple:** A clerk finishes all quick follow-up questions from the current customer before calling the next number.

### setTimeout and setInterval
**Meaning:** Functions that schedule a callback once after a delay or repeatedly at an interval. The delay is a minimum, not exact, and both are canceled with clearTimeout or clearInterval.
**Usage:** "Clear the interval on unmount or it keeps polling forever."
**Related:** event loop, microtask queue (microtasks vs macrotasks), debounce and throttle, callback
**Plain:** Ways to tell a program: do this later, or do this again and again.
**Simple:** An egg timer rings once, while a metronome keeps ticking until you stop it.

### debounce and throttle
**Meaning:** Two ways to limit how often a function runs during rapid events. Debounce waits until the events pause for a set time, while throttle lets it run at most once per interval.
**Usage:** "Debounce the search box and throttle the scroll handler."
**Related:** setTimeout and setInterval, event handler, rate limiting, closure
**Plain:** Tools that stop a program from reacting to every single keystroke or movement.
**Simple:** An elevator door waits until people stop entering. A turnstile lets one through every few seconds however many push.

### top-level await
**Meaning:** Using await directly in an ES module, outside any async function. Modules that import it wait until it finishes, so a slow await can delay startup.
**Usage:** "With top-level await we can load the config before anything imports it."
**Related:** async/await, ES modules (ESM, import/export), promise, dynamic import (import())
**Plain:** A file can pause and wait for something before the rest of the program uses it.
**Simple:** A shop opens its doors only after the morning delivery has arrived.

### for await...of
**Meaning:** A loop over an async iterable, or a list of promises, that waits for each value in turn before running the body. It suits streams and paginated results.
**Usage:** "Read the response chunks with for await...of as they arrive."
**Related:** async iterator, for...in vs for...of, async/await, stream
**Plain:** A loop for items that arrive one at a time, waiting for each before handling it.
**Simple:** Unloading a conveyor belt: you wait for the next box, deal with it, then wait again.

### AbortController
**Meaning:** A web standard object, also available in Node.js, for canceling async work. You pass its signal to fetch or another operation and call abort, which makes the operation fail with an abort error.
**Usage:** "Abort the previous request when the user types again."
**Related:** fetch, promise, timeout, debounce and throttle
**Plain:** A cancel button you can attach to a task that is still waiting to finish.
**Simple:** Calling the pizza place to cancel before the driver leaves, using the order number you kept.

### typed array (Uint8Array, ArrayBuffer)
**Meaning:** An ArrayBuffer is a block of raw bytes, and a typed array such as Uint8Array or Float32Array is a view that reads it as fixed-size numbers. Values that don't fit are converted or wrapped.
**Usage:** "The file comes in as an ArrayBuffer, wrap it in a Uint8Array to read the header."
**Related:** SharedArrayBuffer and Atomics, byte order, binary data, Blob
**Plain:** A list that holds only one kind of number, packed tightly, for working with files, images and other raw data.
**Simple:** An egg carton has fixed slots of one size, unlike a shopping bag that takes anything.

### SharedArrayBuffer and Atomics
**Meaning:** SharedArrayBuffer is memory that several JavaScript workers can access at once, and Atomics provides indivisible operations and wait and notify on it. In browsers it requires a cross-origin isolated page.
**Usage:** "Use Atomics.add on the shared counter, a plain increment would race."
**Related:** Web Worker and worker_threads, typed array (Uint8Array, ArrayBuffer), race condition, atomic operations
**Plain:** A piece of memory several background tasks share, with safe ways to change it without collisions.
**Simple:** A shared scoreboard with a clicker that counts each press fully, even when two people press at once.

### Web Worker and worker_threads
**Meaning:** Ways to run JavaScript on separate threads: Web Workers in browsers and worker_threads in Node.js. Each has its own global scope and communicates by messages, so heavy computation doesn't block the main thread.
**Usage:** "Move the image processing into a Web Worker so the page stops freezing."
**Related:** event loop, SharedArrayBuffer and Atomics, postMessage, structuredClone
**Plain:** Helpers that do heavy work in the background while the main program stays responsive. This is JavaScript's form of multithreading.
**Simple:** A shop owner keeps serving customers while an assistant in the back room counts the stock and sends notes out.

### WebAssembly from JavaScript
**Meaning:** Loading a compiled .wasm module and calling its exported functions from JavaScript, typically through the WebAssembly API or generated glue code. Numbers pass directly, while strings and objects need conversion through memory.
**Usage:** "The compression runs in Wasm, we just instantiate it and call the export."
**Related:** WebAssembly Component Model (WIT, WASI), typed array (Uint8Array, ArrayBuffer), language binding, Web Worker and worker_threads
**Plain:** A JavaScript program using fast, precompiled code that was often written in another language.
**Simple:** A home cook puts a factory-made component into the dish and only has to hook it up correctly.

### JSON.parse and JSON.stringify
**Meaning:** Built-in functions that turn JSON text into JavaScript values and back. stringify drops undefined and function properties in objects and turns dates into strings, and parse throws a SyntaxError on invalid text.
**Usage:** "Wrap JSON.parse in try and catch, that response isn't always JSON."
**Related:** JSON, serialization, structuredClone, unexpected token (SyntaxError)
**Plain:** The two translators between data in a JavaScript program and the text form used to send or save it.
**Simple:** Flattening a cardboard box for mailing and folding it up again, though a few loose extras don't make the trip.

### unexpected token (SyntaxError)
**Meaning:** A SyntaxError raised when the parser meets something that can't appear at that position. Common causes are a missing bracket, unsupported syntax such as JSX without a build step, or parsing an HTML error page as JSON.
**Usage:** "Unexpected token < in JSON means the server sent us an HTML page."
**Related:** JSON.parse and JSON.stringify, parser, JSX (TSX), linter
**Plain:** JavaScript hit a character that doesn't make sense where it is, so it can't read the code or data.
**Simple:** A sentence that reads "I would like a, of coffee": you stumble exactly where the wrong mark sits.

### is not iterable
**Meaning:** A TypeError raised when for...of, spread or array destructuring is used on a value without an iterator, such as a plain object, undefined or a promise that wasn't awaited.
**Usage:** "data is not iterable because the API returns an object with an items array inside."
**Related:** iterable, JavaScript Symbol (Symbol.iterator), for...in vs for...of, destructuring
**Plain:** The code tried to go through something item by item, but it isn't a list of any kind.
**Simple:** Trying to flip through the pages of a brick.

### maximum call stack size exceeded
**Meaning:** A RangeError thrown by V8 and several other JavaScript engines when calls nest too deeply, usually from recursion without a stopping case or two functions or setters calling each other.
**Usage:** "The setter assigns to itself, that's why the call stack blows up."
**Related:** stack overflow, recursion, trampolining, base case
**Plain:** Functions kept calling each other without end until there was no more room to remember them.
**Simple:** Stacking a plate for every unfinished chore until the pile hits the ceiling.

### prototype pollution
**Meaning:** Changing a shared prototype such as Object.prototype, so unrelated objects suddenly gain properties. It can happen when untrusted keys like __proto__ are merged into objects, and is prevented by validating keys or using Map or prototype-less objects.
**Usage:** "Patch the deep merge, it allows prototype pollution through the request body."
**Related:** prototype, input validation, JavaScript Map vs object, Object.freeze
**Plain:** Tampering with the template that objects share, so all of them change behavior at once.
**Simple:** Someone scribbles on the master form, and every copy printed or consulted afterwards shows the scribble.

### polyfill
**Meaning:** Code that implements a standard feature in an environment lacking it, so the rest of the program can use the normal API. Syntax can't be polyfilled and needs transpiling instead.
**Usage:** "Older browsers need a polyfill for that array method."
**Related:** transpiler, ES6 (ES2015, TC39), feature detection, shim
**Plain:** An add-on that supplies a missing feature to older software.
**Simple:** A booster seat lets a small child use a table built for taller people.

### Babel, SWC and esbuild
**Meaning:** Tools that transform modern JavaScript, TypeScript and JSX into JavaScript that target environments understand. Babel is plugin-based, SWC is written in Rust and esbuild in Go, and esbuild also bundles. They strip types without checking them.
**Usage:** "esbuild builds it in a blink, but run tsc separately to check the types."
**Related:** polyfill, TypeScript compiler (tsc), type stripping (erasable syntax), bundler
**Plain:** Translators that rewrite newer code into a form that more machines can run.
**Simple:** Rewriting a letter full of new slang so that an older relative can understand it.

### ESLint and Prettier
**Meaning:** ESLint analyzes JavaScript and TypeScript for likely bugs and rule violations, with configurable rules. Prettier reformats code into a consistent layout. They are commonly used together, each for its own job.
**Usage:** "Let Prettier handle the commas and ESLint catch the unused variables."
**Related:** linter, code formatter, static analysis, JSDoc
**Plain:** One tool points out likely mistakes, the other tidies how the code looks.
**Simple:** An editor who checks your facts and a typesetter who lines up the paragraphs.

### JSDoc
**Meaning:** A comment syntax starting with /** that documents JavaScript functions and types with tags such as @param. Editors show it, and TypeScript can type check plain JavaScript using these annotations.
**Usage:** "We can't migrate yet, so add JSDoc types and turn on checkJs."
**Related:** TypeScript compiler (tsc), declaration file (.d.ts, DefinitelyTyped, @types), docstring, type annotation
**Plain:** Specially written notes above code that explain what goes in and what comes out.
**Simple:** A label on a machine saying what to feed it and what it produces, readable by people and inspectors.

### JSX (TSX)
**Meaning:** A syntax extension that lets you write HTML-like elements inside JavaScript, or TypeScript in .tsx files. A compiler turns it into function calls, and expressions go in braces.
**Usage:** "In JSX it's className, not class."
**Related:** React, transpiler, component, virtual DOM
**Plain:** A way of describing what appears on a web page right inside the program code.
**Simple:** A recipe that shows a small picture of the plated dish among the written steps, which the kitchen turns into instructions.

### globalThis
**Meaning:** A standard name for the global object in any JavaScript environment, whether that object is window in a browser, self in a worker or global in Node.js.
**Usage:** "Use globalThis so the same code runs in the browser and on the server."
**Related:** Node.js, Web Worker and worker_threads, strict mode (use strict), global variable
**Plain:** One name that always reaches the top-level shared space, wherever the code runs.
**Simple:** Saying front desk works in every hotel, whatever each one calls it on the sign.

### TypeScript compiler (tsc)
**Meaning:** The official tool that type checks TypeScript and emits JavaScript, configured by tsconfig.json. Types are erased from the output, and it can emit code even when there are type errors unless configured not to.
**Usage:** "Run tsc with noEmit in CI to catch type errors."
**Related:** tsconfig.json (strict flag), type stripping (erasable syntax), transpiler
**Plain:** The program that checks TypeScript for mistakes and turns it into ordinary JavaScript.
**Simple:** A proofreader who marks the errors and also produces the clean copy for printing.

### tsconfig.json (strict flag)
**Meaning:** The configuration file of a TypeScript project, choosing files, output target and checking rules. The strict option turns on a group of stronger checks, including strictNullChecks and noImplicitAny.
**Usage:** "Enable strict in tsconfig before the code base gets any bigger."
**Related:** TypeScript compiler (tsc), noUncheckedIndexedAccess, isolatedModules, project references (composite)
**Plain:** The settings file that tells TypeScript how carefully to check the code.
**Simple:** The sensitivity dial on a smoke detector: one position makes it react to far more.

### declaration file (.d.ts, DefinitelyTyped, @types)
**Meaning:** A file containing only type information that describes existing JavaScript. Libraries ship their own, or the community publishes them in DefinitelyTyped as packages under the @types scope.
**Usage:** "No types for that library, try installing the @types package first."
**Related:** ambient declaration (declare), TypeScript compiler (tsc), JSDoc, type-only import (import type)
**Plain:** A description sheet that tells TypeScript what a plain JavaScript library offers.
**Simple:** An instruction leaflet written for an appliance that arrived without one.

### interface vs type in TypeScript
**Meaning:** Both can describe object shapes. Interfaces can be reopened and merged and use extends, while type aliases can also name unions, tuples and computed types. For plain objects either works.
**Usage:** "Use a type here, an interface can't express that union."
**Related:** structural typing, discriminated union (tagged union), declaration merging, type alias
**Plain:** Two ways to give a name to what some data looks like, with slightly different powers.
**Simple:** A club roster anyone can add lines to later, versus a finished certificate that states exactly one thing.

### any vs unknown
**Meaning:** Both accept every value. any turns off type checking for that value and spreads to whatever it touches, while unknown allows almost nothing until you narrow it with a check.
**Usage:** "Type the parsed body as unknown and validate it, not any."
**Related:** type narrowing, type guard, never type, input validation
**Plain:** One says trust me and do anything, the other says check what it is first.
**Simple:** An unmarked bottle: you can drink it blindly, or read and test it before doing anything.

### never type
**Meaning:** The TypeScript type with no values, used for functions that never return and for impossible cases. Assigning the remaining value to never in a final branch makes the compiler flag unhandled union members.
**Usage:** "The never check broke the build because someone added a new shape."
**Related:** exhaustiveness checking, discriminated union (tagged union), any vs unknown, unreachable code marker (unreachable!, assert_never)
**Plain:** A type meaning this can't happen, which the checker uses to spot forgotten cases.
**Simple:** A tray labeled leftovers that must stay empty: anything landing there shows you missed a category.

### TypeScript enum (const enum)
**Meaning:** A named set of constants that TypeScript turns into a real object at run time. A const enum is instead inlined where used, which causes trouble with tools that compile files one at a time.
**Usage:** "We use a union of string literals instead of an enum, so nothing extra ships."
**Related:** discriminated union (tagged union), isolatedModules, type stripping (erasable syntax), literal type
**Plain:** A fixed list of named choices that, unlike most TypeScript features, still exists when the program runs.
**Simple:** Most building plans are thrown away after construction, but this one leaves a real signboard on the wall.

### optional property
**Meaning:** A property marked with ? that an object may leave out, so reading it gives its type or undefined. With exactOptionalPropertyTypes, TypeScript also distinguishes a missing property from one set to undefined.
**Usage:** "nickname is optional, so handle the undefined case."
**Related:** object is possibly undefined, undefined vs null, optional chaining, Partial
**Plain:** A field that is allowed to be left blank or missing altogether.
**Simple:** The middle name box on a form: many people skip it, and the clerk must cope.

### index signature
**Meaning:** A type member such as [key: string]: number that describes objects whose property names aren't known in advance, only the type of their values.
**Usage:** "Type the counts with an index signature, the keys are whatever words show up."
**Related:** Record, noUncheckedIndexedAccess, JavaScript Map vs object, indexed access type (T[K])
**Plain:** A rule for records whose labels can be anything, as long as the contents are of one kind.
**Simple:** A guest book takes any name, but next to each one goes a number of companions.

### readonly modifier
**Meaning:** A TypeScript marker preventing assignment to a property or changes to an array through that type. It is checked only at compile time and is shallow.
**Usage:** "Mark the id readonly so nobody reassigns it later."
**Related:** Object.freeze, immutability, const, private class field (#field)
**Plain:** A label saying you may look at this but not change it, enforced while the code is being checked.
**Simple:** A museum sign saying do not touch: staff enforce it during inspection, but there is no glass case.

### type assertion in TypeScript (as)
**Meaning:** Writing value as Type to tell the compiler to treat a value as that type. Nothing is converted or checked at run time, so a wrong assertion moves the failure to a later point.
**Usage:** "Don't just cast the response as User, validate it."
**Related:** type guard, any vs unknown, type narrowing, non-null assertion
**Plain:** The programmer insists on what something is, and TypeScript believes it without checking.
**Simple:** Putting a sticker saying oranges on a crate doesn't change the apples inside.

### discriminated union (tagged union)
**Meaning:** A union of object types that share a field with distinct literal values, such as kind. Checking that field narrows the type, so each branch sees only the properties of its variant.
**Usage:** "Make the request state a discriminated union and error only exists when status is failed."
**Related:** type narrowing, never type, literal type, Swift enum with associated values
**Plain:** Several possible shapes of data, each carrying a name tag that says which one it is.
**Simple:** Parcels marked book, plant or glass: read the tag and you know what is inside and how to handle it.

### indexed access type (T[K])
**Meaning:** A TypeScript type expression that looks up the type of a property, such as User["id"], or of array elements with [number]. It keeps derived types in step with the source.
**Usage:** "Type the parameter as Order[\"status\"] so it follows the model."
**Related:** keyof, typeof type query, index signature, utility types
**Plain:** A way of saying: use whatever type that particular field has.
**Simple:** Instead of copying a price onto your list, you write see the catalog entry for lamps.

### typeof type query
**Meaning:** Using typeof in a type position to get the static type of an existing value or property, for example type Config = typeof defaults. It differs from the run time typeof operator.
**Usage:** "Derive the type with typeof instead of writing the shape twice."
**Related:** typeof operator, indexed access type (T[K]), type inference, ReturnType
**Plain:** Asking TypeScript to copy the description of something you have already written.
**Simple:** Tracing around a finished part to make the template, instead of measuring and drawing it again.

### function overload signatures
**Meaning:** Several declared call signatures for one TypeScript function, followed by a single implementation that handles them all. Callers see only the declared forms, and the compiler picks the first that matches.
**Usage:** "Add an overload so passing a string returns a string, not the union."
**Related:** function overloading, generics, union type, declaration file (.d.ts, DefinitelyTyped, @types)
**Plain:** One function that advertises several allowed ways of being called.
**Simple:** One ticket window posts separate rules for adults and groups, but the same person serves both.

### type-only import (import type)
**Meaning:** An import written with import type that brings in types only and is removed entirely from the JavaScript output. It avoids unwanted module loading and some circular import problems.
**Usage:** "Make it import type, we only need the interface."
**Related:** ES modules (ESM, import/export), isolatedModules, type stripping (erasable syntax), circular dependency
**Plain:** Borrowing only a description from another file, which disappears once the code is translated.
**Simple:** You consult a friend's floor plan while building, but none of the paper ends up in the house.

### type stripping (erasable syntax)
**Meaning:** Running or compiling TypeScript by deleting the type annotations without checking them. It works only for syntax that leaves no runtime meaning, so features such as enums need a real transform.
**Usage:** "Node strips the types, so run tsc in CI or nothing ever checks them."
**Related:** TypeScript compiler (tsc), TypeScript enum (const enum), Deno and Bun, Node.js
**Plain:** Removing the extra type notes so the code runs as plain JavaScript, without anyone checking those notes.
**Simple:** Peeling off sticky notes from a document before sending it, without reading whether they were right.

### type is not assignable to type (TS2322)
**Meaning:** A TypeScript error meaning a value's type doesn't satisfy what the target expects. The nested lines of the message show which property conflicts, and the last line is usually the most specific.
**Usage:** "TS2322 again: status is string here but the type wants the literal values."
**Related:** structural typing, literal type, type assertion in TypeScript (as), type narrowing
**Plain:** You tried to put one kind of value where a different kind is required.
**Simple:** A square peg offered to a round hole, and the checker points at the corner that doesn't fit.

### object is possibly undefined
**Meaning:** A TypeScript error under strict null checks when code uses a value that might be undefined. Fix it by checking first, using optional chaining or providing a default.
**Usage:** "find can return nothing, that's why it says object is possibly undefined."
**Related:** type narrowing, optional property, undefined vs null, tsconfig.json (strict flag)
**Plain:** TypeScript warns that the thing you are about to use might not be there.
**Simple:** Before pouring from a jug someone may have taken, you look whether it is on the table.

### ts-ignore and ts-expect-error
**Meaning:** Comments that suppress TypeScript errors on the following line. ts-expect-error also reports when there is no error to suppress, so it doesn't linger after the problem is fixed.
**Usage:** "If you must silence it, use ts-expect-error and say why."
**Related:** type assertion in TypeScript (as), any vs unknown, TypeScript compiler (tsc), linter
**Plain:** Notes that tell the checker to stay quiet about one line. One of them complains if it is no longer needed.
**Simple:** Muting a known alarm, ideally with a mute that beeps once there is nothing left to mute.

### ambient declaration (declare)
**Meaning:** A declare statement that tells TypeScript something exists, such as a global injected by a script or a module without types, without generating any code.
**Usage:** "Add a declare for the build version constant the bundler injects."
**Related:** declaration file (.d.ts, DefinitelyTyped, @types), globalThis, type stripping (erasable syntax), declaration merging
**Plain:** A promise to TypeScript that something is provided from elsewhere. It does not create that thing.
**Simple:** Writing piano provided by venue on the program: the note puts no piano on stage.

### project references (composite)
**Meaning:** A TypeScript feature that splits a code base into projects with their own tsconfig files and declared dependencies. Referenced projects set composite, and tsc --build rebuilds only what changed.
**Usage:** "Set up project references so editing the UI doesn't recheck the whole server."
**Related:** tsconfig.json (strict flag), TypeScript compiler (tsc), monorepo, incremental build
**Plain:** Breaking a big TypeScript project into smaller parts that are checked separately and linked.
**Simple:** A cookbook printed in volumes: fixing a dessert recipe doesn't mean reprinting the soup volume.

### TypeScript decorators
**Meaning:** Functions applied with @ to classes and their members to change or register them. TypeScript supports the form from the JavaScript standards proposal and an older one enabled with experimentalDecorators. The two behave differently, and some frameworks still need the older one.
**Usage:** "That framework expects experimentalDecorators, so check the tsconfig."
**Related:** decorator pattern, metaprogramming, JavaScript class (constructor, extends), tsconfig.json (strict flag)
**Plain:** Tags placed above a piece of a class that give it extra behavior.
**Simple:** A fragile sticker on a parcel changes how it gets handled without changing what is inside.

### noUncheckedIndexedAccess
**Meaning:** A TypeScript compiler option that adds undefined to the type of values read through an index signature or array index. It is not part of the strict group.
**Usage:** "Turn on noUncheckedIndexedAccess and see how many places assume arr[0] exists."
**Related:** tsconfig.json (strict flag), index signature, object is possibly undefined, IndexError (index out of range, ArrayIndexOutOfBoundsException)
**Plain:** A setting that makes TypeScript remember that looking up an item by number or name may find nothing.
**Simple:** A careful assistant who says there might be no file in that drawer before you rely on it.

### isolatedModules
**Meaning:** A TypeScript option that reports code which can't be safely compiled one file at a time, as tools like esbuild or Babel do. It flags, for instance, re-exporting a type without marking it as a type.
**Usage:** "The bundler compiles file by file, so keep isolatedModules on."
**Related:** transpiler, type-only import (import type), TypeScript enum (const enum), tsconfig.json (strict flag)
**Plain:** A setting that makes sure each file can be translated on its own without looking at the others.
**Simple:** Each page of instructions must make sense by itself, because every page goes to a different translator.

### variadic tuple type
**Meaning:** A TypeScript tuple type containing a generic spread, such as [string, ...T], so its length and element types depend on the type argument. It types functions that prepend, append or concatenate argument lists.
**Usage:** "A variadic tuple type keeps the argument types intact through the wrapper."
**Related:** rest parameter, generics, tuple, variadic function
**Plain:** A type for a fixed-order list with a stretchable part whose contents are still tracked precisely.
**Simple:** A train with a known locomotive followed by whatever cars you attach, each still listed by type.
