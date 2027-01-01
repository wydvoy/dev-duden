### iterator (iterator)
**Meaning:** An object that enables traversing over a container's elements one at a time; encapsulates iteration logic and state.
**Usage:** "The for-each loop pulls the next element from the iterator until exhaustion."
**Related:** generator, enumerable, fold, reduce
**Plain:** An object that hands you the items of a collection one at a time and remembers where it is, so each request gives the next item.
**Simple:** A ticket dispenser at a deli gives out number 41, then 42, then 43, always remembering the last one.

### generator (generator)
**Meaning:** A function that can exit and resume, yielding a sequence of values rather than computing them all at once; language-supported in Python, JS, C#, etc.
**Usage:** "A generator function uses yield to produce values lazily one at a time."
**Related:** iterator, yield, lazy evaluation, coroutine
**Plain:** A function that hands back values one at a time, pausing after each and picking up where it stopped when asked again, instead of making the whole list at once.
**Simple:** A storyteller tells one chapter each night, then stops, and next night continues exactly where the story paused.

### select (select)
**Meaning:** A Go statement that waits on multiple channel operations and proceeds when the first one is ready; provides non-blocking choice.
**Usage:** "Select between the response channel and the timeout channel to handle either promptly."
**Related:** channel, goroutine, default, non-blocking
**Plain:** A Go statement (Go is a programming language) that waits on several message channels at once and continues with whichever one is ready first.
**Simple:** You wait for either a text from your friend or the bus to arrive, and act on whichever happens first.

### promise (promise)
**Meaning:** An object representing the eventual result of an asynchronous operation; a deferred value that may resolve or reject later.
**Usage:** "The async function returns a promise that resolves with the fetched data."
**Related:** future, deferred, thenable, async/await
**Plain:** An object standing in for a result that isn't ready yet. Later it either delivers the value or reports that the work failed.
**Simple:** A café hands you a buzzer. Later it buzzes when your coffee is ready, or the barista tells you they're out.

### future (future)
**Meaning:** A read-only placeholder for a value that will be available at some point in the future; used to query or wait for async computation.
**Usage:** "Await the future to get the result of the background database query."
**Related:** promise, thenable, async/await, blocking
**Plain:** A placeholder you can only read, holding a value that work running in the background will fill in later. You can check on it or wait for it.
**Simple:** A photo printing kiosk gives you a receipt number; you check it or wait until your prints appear.

### async/await (async/await)
**Meaning:** Syntactic sugar for promise-based asynchronous code that looks sequential; the compiler transforms it into a state machine.
**Usage:** "Mark the function as async and use await to pause until the promise resolves."
**Related:** promise, future, thenable, coroutine
**Plain:** A way of writing code that waits for slow tasks while reading like simple step-by-step instructions. Behind the scenes, the language rewrites it into code that pauses and resumes.
**Simple:** A recipe says 'put the cake in the oven, wait until it's done, then frost it' and you read it top to bottom.

### decorator (decorator)
**Meaning:** A function that modifies the behavior of another function or method without changing its source code; often uses @ syntax.
**Usage:** "@login_required checks authentication before the view function executes."
**Related:** wrapper, higher-order function, meta-programming, aspect
**Plain:** A function that wraps another function to change or add to what it does, without editing the original code. Often written with an @ sign above it.
**Simple:** Before any door in a building opens, a guard checks your badge; the doors themselves were never changed.

### goroutine pattern (goroutine pattern)
**Meaning:** Common Go idiom of launching concurrent work with goroutines and coordinating via channels and WaitGroups.
**Usage:** "The worker pool dispatches tasks via goroutines and waits with WaitGroup for completion."
**Related:** goroutine, channel, WaitGroup, worker
**Plain:** In the Go programming language, a common approach: start many small tasks (goroutines) that run at once, pass results through channels (message pipes), and wait until every task finishes.
**Simple:** A head chef hands orders to several cooks at once, they slide finished plates through a window, and the chef waits for all.

### smart pointer (smart pointer)
**Meaning:** A type that wraps a raw pointer and overrides pointer semantics, providing automatic memory management, bounds checking, or other safety features.
**Usage:** "Use RefCell-wrapped Rc for single-owner shared data with runtime borrowing checks."
**Related:** RAII, ownership, move semantics, garbage collection
**Plain:** A wrapper around a raw memory address that adds automatic care, such as freeing memory when it's no longer used or checking access is safe.
**Simple:** A library book with a due-date tag automatically returns itself to the shelf once nobody is reading it anymore.

### package (package)
**Meaning:** A namespace-organizing grouping of code and data; in Go, a directory of .go files; in Python, a directory with __init__.py; in Rust, a crate.
**Usage:** "The github.com/dude/package provides utility functions for string manipulation."
**Related:** module, library, namespace, dependency
**Plain:** A named group of related code files kept together so their names don't clash with others. Each language defines it slightly differently, such as one folder of files.
**Simple:** A toolbox labeled 'Garden' holds its own shovel, so it never gets mixed up with the shovel in the 'Beach' box.

### ecosystem (ecosystem)
**Meaning:** The complete set of libraries, tools, conventions, and community practices surrounding a programming language; often language-specific.
**Usage:** "The npm ecosystem offers millions of packages for JavaScript projects."
**Related:** package manager, dependency, library, framework
**Plain:** Everything that surrounds a programming language: its shared add-on code, tools, habits and community.
**Simple:** A game console isn't just the box; it's also all the games, controllers, guides and players around it.

### module (module)
**Meaning:** A portable, versioned unit of code distribution; in Node.js, a directory with package.json; in Python, a folder with __init__.py; in Rust, a crate.
**Usage:** "Import the serde module to deserialize JSON into structs."
**Related:** package, namespace, dependency, library
**Plain:** A self-contained, versioned unit of code you can share and reuse in other projects. Each language packages it in its own way, often as a folder with a description file.
**Simple:** You download version 2 of a recipe card set and add it to your cookbook without rewriting any recipes.

### framework (framework)
**Meaning:** A reusable API or platform that provides a foundation for building applications; inverts control between the framework and user code.
**Usage:** "Express is a minimal web framework for Node.js that handles routing and middleware."
**Related:** library, opinionated, unopinionated, platform
**Plain:** A ready-made foundation for building apps. Instead of your code calling it, the framework runs the show and calls the pieces of code you plug in.
**Simple:** A cake shop's assembly line runs itself; you only decide the filling and topping it adds at each stop.

### library (library)
**Meaning:** A collection of pre-written code and functions that can be linked into an application to provide specific functionality.
**Usage:** "Link the math library to use sine, cosine, and square root functions."
**Related:** module, package, dependency, header
**Plain:** A collection of ready-made code that you add to your program and call whenever you need a particular job done.
**Simple:** Instead of building a calculator, you borrow one from a drawer and press its buttons whenever you need math.

### aspect (aspect)
**Meaning:** A cross-cutting concern that is applied modularly to multiple parts of a program; often implemented via AOP or decorators.
**Usage:** "The timing aspect logs how long each business method takes without modifying the method body."
**Related:** decorator, AOP, cross-cutting concern, interceptor
**Plain:** A behavior needed in many places of a program, like timing or logging, written once and attached to all those places without editing each one.
**Simple:** A stopwatch clips onto every runner automatically, timing each race without the runners doing anything differently.

### cross-cutting concern (cross-cutting concern)
**Meaning:** A feature or requirement that spans multiple modules of an application, such as logging, security, or caching; cannot be cleanly separated into one section.
**Usage:** "Error handling is a cross-cutting concern because every operation may raise an exception."
**Related:** aspect, decorator, AOP, modularization
**Plain:** A need that shows up across many parts of a program, such as logging, security or saving copies for speed, so it can't be neatly kept in one place.
**Simple:** Every room in a house needs electricity, so wiring runs through all the walls instead of sitting in one room.

### unopinionated (unopinionated)
**Meaning:** A framework or library that makes minimal assumptions about how code should be structured, leaving choices to the developer.
**Usage:** "Flask is unopinionated so you choose the database, ORM, and templating engine."
**Related:** framework, opinionated, scaffolding, choice
**Plain:** Describes a framework or library that assumes little about how you organize your code, leaving most choices to you.
**Simple:** An empty sketchbook: no lines or templates, so you decide what to draw and where.

### opinionated (opinionated)
**Meaning:** A framework or library that makes strong assumptions about the "right" way to structure and build software, reducing decision fatigue.
**Usage:** "Rails is opinionated about MVC structure, conventions, and tooling out of the box."
**Related:** framework, unopinionated, convention, decision fatigue
**Plain:** Describes a framework or library that comes with firm built-in ideas about how to organize and build things, so you make fewer decisions yourself.
**Simple:** A paint-by-numbers kit tells you which color goes where; you just follow along.

### yield (yield)
**Meaning:** A keyword in generator functions that produces a value and suspends execution; the function resumes on the next call.
**Usage:** "The iterator yields the next prime number each time next() is called."
**Related:** generator, iterator, lazy evaluation, coroutine
**Plain:** A keyword inside a generator (a function that gives values one at a time) that hands out one value and pauses; the function continues from there on the next request.
**Simple:** A card dealer deals you one card and waits; when you ask again, the dealer continues from the same deck.

### thenable (thenable)
**Meaning:** An object implementing a `.then()` method thenable-based asynchronous flow; the foundation of promise-like interfaces.
**Usage:** "Any thenable can be passed to Promise.resolve() and will honor its .then() callbacks."
**Related:** promise, future, deferred, async/await
**Plain:** Any object with a then method, which lets you say what to do once a delayed result arrives. Promises are built on this idea.
**Simple:** Any restaurant that hands you a pager works the same way: when it buzzes, you go get your food.

### WaitGroup (WaitGroup)
**Meaning:** A synchronization primitive in Go that waits for a collection of goroutines to finish; increments a counter and decrements as each completes.
**Usage:** "Call wg.Add(1) before spawning each goroutine; defer wg.Done() inside and wg.Wait() after."
**Related:** goroutine, channel, synchronization, counter
**Plain:** A tool in Go (a programming language) that waits until a group of tasks running at the same time have all finished. Its counter goes up per task started, down as each ends.
**Simple:** A teacher counts five kids out on a field trip and waits at the bus until the count of missing kids reaches zero.

### sentinel (sentinel)
**Meaning:** A special value or constant used to mark the end of a list, stream, or search space; often -1 or null.
**Usage:** "Use nil as a sentinel to indicate no more items in the channel."
**Related:** terminator, marker, special value, signal
**Plain:** A special agreed-upon value placed to signal 'this is the end', such as the end of a list or stream. Common choices are -1 or an empty value.
**Simple:** A runner hands the last baton with a red ribbon tied on, so everyone knows no more runners are coming.

### pipeline (pipeline)
**Meaning:** A chain of processing stages where the output of one becomes the input of the next; often constructed with function composition.
**Usage:** "The data pipeline reads, validates, transforms, and persists each record in sequence."
**Related:** chain, composition, stage, transformer
**Plain:** A chain of steps where each step's output becomes the next step's input, so data moves through them in order.
**Simple:** In a car wash, the car is soaped, then rinsed, then dried, each station taking what the last one finished.

### currying (currying)
**Meaning:** The technique of transforming a function that takes multiple arguments into a sequence of functions that each take a single argument.
**Usage:** "Curry the add function so that add(1)(2) returns 3."
**Related:** partial application, higher-order function, function composition, point-free style
**Plain:** Turning a function that takes several inputs at once into a chain of functions that each take just one input.
**Simple:** Instead of ordering 'large latte with oat milk' at once, you say 'large', then 'latte', then 'oat milk', one answer at a time.

### partial application (partial application)
**Meaning:** Fixing a number of arguments of a function, producing a new function of reduced arity.
**Usage:** "Bind the base URL to create a partial application of the request function."
**Related:** currying, higher-order function, reduce arity, bind
**Plain:** Filling in some of a function's inputs ahead of time, which gives you a new function that needs fewer inputs.
**Simple:** You save a coffee order with 'large, oat milk' already filled in, so next time you only pick the drink.

### monad (monad)
**Meaning:** A design pattern from functional programming that encapsulates computation logic via wrap (return) and bind (>>=) operations; used for sequencing effectful computations.
**Usage:** "The Option monad chains operations that may fail, short-circuiting on None."
**Related:** functor, applicative, bind, return
**Plain:** A pattern from functional programming that wraps a value with extra context and offers a way to chain steps on it. It handles side effects or failure so each step stays simple.
**Simple:** A recipe chain: each step passes the dish on, but if a step fails, the whole chain stops and later steps are skipped.

### functor (functor)
**Meaning:** A type constructor that implements map, allowing a function to be applied over or inside the context without unwrapping it.
**Usage:** "List is a functor: map applies a function to each element and returns a new list."
**Related:** map, type constructor, applicative, monad
**Plain:** A container type that lets you apply a function to the values inside it without taking them out first, giving back a container of the same kind.
**Simple:** A machine paints every egg inside a carton without removing them, and hands back the same carton with painted eggs.

### applicative (applicative)
**Meaning:** A abstraction that generalizes functor's map and allows applying a function wrapped in a context to a value wrapped in the same context.
**Usage:** "The list applicative applies each function in one list to each value in another, producing a cartesian product."
**Related:** functor, monad, map, apply
**Plain:** A step beyond a functor: lets you take a function that is itself inside a container and apply it to a value inside the same kind of container.
**Simple:** One box holds cookie cutters, another holds dough; you use each cutter on each dough without unpacking either box.

### tail call (tail call)
**Meaning:** A subroutine call performed as the final action of a function; if the language supports tail call optimization, the stack frame is reused.
**Usage:** "Scheme guarantees tail-call optimization so recursive functions run in constant stack space."
**Related:** recursion, stack overflow, optimization, continuation
**Plain:** A function call made as the very last step of a function. Some languages then reuse the current call's memory slot instead of adding a new one, so long chains don't run out of room.
**Simple:** A relay runner hands off the baton and leaves the track, so the track never gets crowded however many legs there are.

### continuation (continuation)
**Meaning:** A representation of the "rest of the computation" at a given point; used in CPS transformation and coroutine implementation.
**Usage:** "A continuation captures the remainder of the computation so the coroutine can resume later."
**Related:** CPS, coroutine, control flow, Scheme
**Plain:** A way to capture 'everything that is left to do' from a certain point in a program, so the work can be paused and resumed later.
**Simple:** You put a bookmark in a cookbook mid-recipe, noting the remaining steps, then come back later and continue.

### lazy evaluation (lazy evaluation)
**Meaning:** Expressions are not evaluated until their values are needed; supports infinite data structures and performance optimization.
**Usage:** "Haskell uses lazy evaluation so `take 5 [1..]` produces the first five naturals without computing the rest."
**Related:** generator, iterator, coroutine, thunk
**Plain:** A program waits to calculate a value until something actually needs it. This makes it possible to describe endless lists and skip work that's never used.
**Simple:** A pizza shop only bakes a pizza when someone orders it, even though its menu lists endless topping combinations.

### strict evaluation (strict)
**Meaning:** Expressions are evaluated as soon as they are bound; the default evaluation strategy in most imperative languages.
**Usage:** "OCaml uses strict evaluation by default; arguments are evaluated before the function call."
**Related:** lazy evaluation, strict, evaluation strategy, argument
**Plain:** A program calculates each value right away when it is assigned, before it is used. Most everyday languages work this way by default.
**Simple:** A cook prepares every dish on the menu the moment the restaurant opens, before anyone orders.

### eager evaluation (eager)
**Meaning:** Synonym for strict evaluation; expressions are evaluated immediately when bound.
**Usage:** "Java uses eager evaluation; all arguments are evaluated before the function body runs."
**Related:** strict evaluation, eager, strict, argument
**Plain:** Another name for strict evaluation: the program works out each value immediately when it is assigned, rather than waiting until it is needed.
**Simple:** You pack every outfit for a trip the night before, even ones you may never wear.

### point-free style (point-free)
**Meaning:** A style of writing functions without explicitly mentioning their arguments; often uses function composition and point-free combinators.
**Usage:** "The function `compose f g` is point-free because neither `f` nor `g` mentions their arguments explicitly."
**Related:** currying, function composition, point-free, combine
**Plain:** Writing a function by joining other functions together, without ever naming the inputs it works on.
**Simple:** A recipe card says 'wash, then chop, then fry' without ever mentioning which vegetable goes in.

### tacit programming (tacit)
**Meaning:** Programming style that avoids naming arguments; combinators and function composition are used instead.
**Usage:** "Tacit programming point-free style: `((. ) . ()) f g x = f (g x)`."
**Related:** point-free, function composition, combinator, combinators
**Plain:** A way of programming that avoids naming function inputs, building new functions by joining existing ones together instead.
**Simple:** A factory sign reads 'paint then box', describing the line's steps without naming any product that passes through.

### function composition (function composition)
**Meaning:** Combining two or more functions such that the output of one becomes the input of the next; denoted (f . g) in mathematics.
**Usage:** " `(f . g) x = f (g x)` composes `f` and `g` into a new function."
**Related:** point-free, combine, (f . g), compose
**Plain:** Joining two or more functions so the output of one feeds straight into the next, creating one new function.
**Simple:** A juicer's pulp drops straight into a blender, so together they work as one machine making smoothies from whole fruit.

### higher-order function (higher-order)
**Meaning:** A function that takes one or more functions as arguments or returns a function as its result.
**Usage:** "Map is a higher-order function because it takes a function as its first argument."
**Related:** first-class, map, filter, reduce
**Plain:** A function that accepts other functions as inputs, or gives back a function as its result.
**Simple:** A blender with swappable blades: you hand it a blade, and it uses that blade on whatever you put in.

### first-class (first-class)
**Meaning:** Values that can be passed as arguments, returned from functions, and assigned to variables just like any other value.
**Usage:** "In JavaScript, functions are first-class citizens; they can be stored in variables and passed around."
**Related:** function, value, assign, pass
**Plain:** Describes values a language treats like any other value: you can store them in variables, pass them into functions and get them back as results.
**Simple:** Recipes in your house are treated like any item: you can hand one over, file it away or receive one back.

### callback (callback)
**Meaning:** A function passed as an argument to another function, which is expected to call it at the appropriate time.
**Usage:** "The event handler is a callback that the UI framework invokes on click."
**Related:** higher-order, function, call, event
**Plain:** A function you hand to another function, which runs it at the right moment, such as when a task finishes.
**Simple:** You leave your phone number with a repair shop, and they call you when your bike is fixed.

### async callback (async callback)
**Meaning:** A callback that is invoked asynchronously, typically after an operation completes; used in event-driven and promise-based code.
**Usage:** "The `then` callback is invoked when the promise resolves with the result."
**Related:** callback, promise, then, async
**Plain:** A callback that runs later, after some slow task such as loading data has finished, rather than right away.
**Simple:** You order online and leave a note: 'text me when it ships'. Days later, the text arrives.

### reduce (reduce)
**Meaning:** A higher-order function that sequentially combines the elements of a collection into a single accumulator value.
**Usage:** "Reduce the list of numbers to their sum using the + operator."
**Related:** fold, accumulate, aggregate, iterator
**Plain:** A function that goes through a collection item by item, combining each one into a running result until only one value is left.
**Simple:** You drop coins into a jar one by one, and at the end the jar holds one total amount.

### fold (fold)
**Meaning:** Similar to reduce; sequentially combines elements of a collection, but may have a base case and associate direction.
**Usage:** "Fold the list from the right with the concatenation operator to produce a string."
**Related:** reduce, accumulate, aggregate, list
**Plain:** Like reduce: combines a collection's items one by one into a single result, but can start from a given starting value and work from either end.
**Simple:** You stack plates starting on a tray, adding them from the left end of the shelf or the right.

### accumulate (accumulate)
**Meaning:** To gather or collect results from a computation over a sequence; often used interchangeably with reduce or fold.
**Usage:** "Accumulate the squares of a list into a new list of results."
**Related:** reduce, fold, aggregate, collection
**Plain:** To gather up results while working through a sequence of items, often used to mean the same as reduce or fold.
**Simple:** You walk through a store dropping each item you pick into your shopping cart.

### aggregate (aggregate)
**Meaning:** To combine multiple values into a single summary value; often used in database contexts or data analysis.
**Usage:** "Aggregate the sales by region to produce total revenue per region."
**Related:** reduce, fold, data, summary
**Plain:** To combine many values into one summary value, such as a total or average, often for databases or data analysis.
**Simple:** A teacher adds up every student's points to get one total score for each class.

### summary (summary)
**Meaning:** A concise representation of the main points; in data analysis, the result of aggregation operations.
**Usage:** "The summary statistics show count, mean, and standard deviation for each column."
**Related:** aggregate, statistics, count, mean
**Plain:** A short version that keeps only the main points. In data analysis, it means the result of combining many values, like totals or averages.
**Simple:** A fitness app turns a week of workouts into one card: total steps and average sleep.

### map (map)
**Meaning:** A higher-order function that applies a given function to each element of a collection, returning a new collection of results.
**Usage:** "Map the function `x -> x + 1` over the list [1, 2, 3] to produce [2, 3, 4]."
**Related:** functor, higher-order, element, transform
**Plain:** A function that runs another function on every item in a collection and gives back a new collection of the results.
**Simple:** A machine stamps a logo on every T-shirt passing by and hands you a new stack of logo shirts.

### filter (filter)
**Meaning:** A higher-order function that selects elements from a collection that satisfy a predicate; returns a new collection.
**Usage:** "Filter the list of numbers to keep only even values."
**Related:** higher-order, list, predicate, select
**Plain:** A function picks items from a list that match a rule and makes a new list with just those items.
**Simple:** You sort mail by hand, keeping only letters with your name on them.

### map-filter-reduce (map-filter-reduce)
**Meaning:** The three fundamental operations of data processing pipelines; each transforms, selects, or summarizes a collection.
**Usage:** "Use map to transform, filter to select, and reduce to summarize the data."
**Related:** map, filter, reduce, pipeline
**Plain:** Three basic steps for working through data: map changes each item, filter keeps only the items you want, and reduce combines what's left into one result.
**Simple:** Peel every apple, toss out the bruised ones, then blend the rest into one jug of juice.

### chain (chain)
**Meaning:** A linked sequence of operations or functions where the output of one becomes the input of the next; common in fluent APIs.
**Usage:** "The fluent API chains method calls: builder.setMode().setColor().build()."
**Related:** composition, fluent, method chaining, link
**Plain:** One function's result becomes the next function's starting point. This lets you do several things in a row, one after the other, without storing intermediate results.
**Simple:** You add numbers: 2 plus 3, then that result plus 5. Each step uses the answer from the last.

### fluent API (fluent API)
**Meaning:** An API designed for method chaining; each method returns an object that supports the next method call.
**Usage:** "The builder pattern uses a fluent API so calls can be cascaded: configure().style().finish()."
**Related:** chain, method chaining, builder, DSL
**Plain:** A set of commands designed so each call returns something you can call the next command on right away, letting you chain them in one line.
**Simple:** Ordering at a sandwich counter: 'bread, then turkey, then cheese, then toast it', one request leading straight into the next.

### method chaining (method chaining)
**Meaning:** A style of calling multiple methods on the same object in a single expression; each method returns the object itself.
**Usage:** "Set the options with method chaining: opt1().opt2().opt3().value()."
**Related:** fluent API, configure, return this, builder
**Plain:** Calling several actions on the same object one after another in a single line, because each action returns the object again.
**Simple:** Telling a robot 'sit, then shake, then roll over' in one breath, and it does each in turn.

### builder pattern (builder pattern)
**Meaning:** A creational design pattern that separates the construction of a complex object from its representation; often uses a fluent API.
**Usage:** "Use a builder to construct the configuration step by step: builder.setTimeout(30).setRetries(5).create()."
**Related:** pattern, creational, object, fluent API
**Plain:** A design approach that builds a complicated object step by step through a helper, separating how it's put together from the finished result.
**Simple:** At a burger kiosk you tap bun, patty, cheese and sauce, then press Finish to get your custom burger.

### strategy pattern (strategy pattern)
**Meaning:** A behavioral design pattern that enables selecting an algorithm at runtime; encapsulates each algorithm in a separate class.
**Usage:** "The sorting context uses the strategy pattern to switch between quicksort and mergesort at runtime."
**Related:** pattern, behavioral, algorithm, runtime
**Plain:** A design approach where each way of doing a task is packaged separately, so the program can swap which one it uses while running.
**Simple:** A map app lets you switch between driving, walking or biking directions for the same trip.

### observer pattern (observer pattern)
**Meaning:** A behavioral design pattern where an object (subject) maintains a list of dependents (observers) and notifies them of state changes.
**Usage:** "The subject notifies all observers when its data changes; each observer updates its display."
**Related:** pattern, behavioral, subject, dependency
**Plain:** A design approach where one object keeps a list of others that want updates and notifies all of them whenever its state changes.
**Simple:** You and friends follow a band's page; when the band posts a new show, everyone's phone gets notified.

### decorator pattern (decorator pattern)
**Meaning:** A structural design pattern that adds behavior to objects dynamically without affecting other objects of the same class.
**Usage:** "Wrap the core stream in a compression decorator to add transparent compression."
**Related:** pattern, structural, dynamic, transparent
**Plain:** A design approach that adds behavior to one particular object by wrapping it, without changing other objects of the same kind.
**Simple:** You put a protective case with a kickstand on your phone; your friend's identical phone stays unchanged.

### singleton pattern (singleton pattern)
**Meaning:** A creational design pattern that ensures a class has only one instance and provides a global point of access to it.
**Usage:** "The database connection uses the singleton pattern so there is only one active connection."
**Related:** pattern, creational, instance, global
**Plain:** A design approach that makes sure only one copy of a certain object ever exists, and gives the whole program one shared way to reach it.
**Simple:** An office has one shared printer; everyone sends jobs to that same printer, and nobody can add another.

### factory pattern (factory pattern)
**Meaning:** A creational design pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created.
**Usage:** "The factory method creates the appropriate logger subclass based on the configuration."
**Related:** pattern, creational, interface, subclass
**Plain:** A design approach where a shared method creates objects, but more specific versions of it can decide exactly which kind of object gets made.
**Simple:** You order 'a vehicle' from a toy shop; the car branch sends a car, the boat branch sends a boat.

### adapter pattern (adapter pattern)
**Meaning:** A structural design pattern that allows incompatible interfaces to work together; converts the interface of one class into another expected by clients.
**Usage:** "The adapter makes the old API work with the new system by converting its interface."
**Related:** pattern, structural, incompatible, interface
**Plain:** A design approach that sits between two parts that don't fit together, translating one's way of talking into the form the other expects.
**Simple:** A travel plug adapter lets your phone charger fit a foreign wall socket.

### proxy pattern (proxy pattern)
**Meaning:** A structural design pattern that provides a surrogate or placeholder for another object to control access to it.
**Usage:** "The proxy controls access to the remote service, handling connection and authentication."
**Related:** pattern, structural, surrogate, remote
**Plain:** A design approach where a stand-in object takes requests in place of the real one, controlling when and how the real object is reached.
**Simple:** A receptionist takes your request, checks your appointment, then lets you see the doctor.

### mixin (mixin)
**Meaning:** A class that provides methods that can be used by other classes without being their parent; supports multiple inheritance concepts.
**Usage:** "The Mixin class provides `draw()` and `serialize()` that other classes can use."
**Related:** class, inheritance, trait, capability
**Plain:** A class (a blueprint for objects) that offers ready-made methods other classes can borrow without it being their parent, a way to mix in features from several sources.
**Simple:** You add a 'can glow' sticker kit to a toy car and a toy robot; both glow, though they're unrelated toys.

### trait (trait)
**Meaning:** A construct that provides reusable pieces of behavior; similar to a interface but can include method implementations.
**Usage:** "In Rust, a trait defines shared functionality; types implement it with the `impl` block."
**Related:** interface, capability, mixin, protocol
**Plain:** A reusable bundle of behavior that types can adopt. Like an interface (a list of required abilities), but it can also include ready-made working code.
**Simple:** Any toy marked 'Can Swim' must float and paddle; the kit includes a default paddle motor toys can use.

### mixin class (mixin class)
**Meaning:** A class whose purpose is to be mixed into other classes; provides methods without being a base class.
**Usage:** "The `JsonMixin` class adds `to_json()` and `from_json()` to any class that inherits from it."
**Related:** class, mixin, trait, capability
**Plain:** A class (a blueprint for objects) made only to be mixed into other classes, adding methods without serving as their main parent.
**Simple:** A 'save to cloud' button kit you can add to a notes app or a drawing app, giving both a save button.

### strategy (strategy)
**Meaning:** A reusable algorithm encapsulated in a class; interchangeable at runtime; part of the strategy pattern.
**Usage:** "The pricing strategy calculates the price differently based on customer type."
**Related:** pattern, algorithm, runtime, encapsulate
**Plain:** One packaged way of doing a task, kept in its own class so it can be swapped for another while the program runs. Part of the strategy pattern.
**Simple:** A ticket machine uses the 'student discount' rule for students and the 'senior discount' rule for seniors.

### command pattern (command pattern)
**Meaning:** A behavioral design pattern that encapsulates a request as an object, thereby allowing for parameterization of clients with different requests.
**Usage:** "The menu command is encapsulated as a command object that can be executed, undone, or queued."
**Related:** pattern, behavioral, encapsulate, request
**Plain:** A design approach that turns a request into an object holding the action and its details, so it can be passed around, run later, queued or undone.
**Simple:** A waiter writes your order on a slip and pins it in the kitchen queue; it can be cooked later or cancelled.

### visitor pattern (visitor pattern)
**Meaning:** A behavioral design pattern that represents an operation to be performed on the elements of an object structure; lets you define a new operation without changing the classes of the elements.
**Usage:** "The visitor traverses the AST and performs type-checking or code generation."
**Related:** pattern, behavioral, traverse, element
**Plain:** A design approach that keeps a new operation in a separate visitor object that walks over a set of items, so you can add operations without changing the items.
**Simple:** A health inspector visits every shop in a mall and checks each one; the shops don't change to allow the inspection.

### template method pattern (template method pattern)
**Meaning:** A behavioral design pattern that defines the skeleton of an algorithm in an operation, deferring some steps to subclasses.
**Usage:** "The abstract class defines the template method `execute()` with steps that subclasses implement."
**Related:** pattern, behavioral, algorithm, skeleton
**Plain:** A design approach where a parent class lays out the fixed steps of a task, while child classes fill in some of those steps their own way.
**Simple:** Every pizza shop follows dough, sauce, toppings, bake; each shop picks its own toppings.

### state pattern (state pattern)
**Meaning:** A behavioral design pattern that allows an object to alter its behavior when its internal state changes; the object appears to change its class.
**Usage:** "The TCP connection uses the state pattern to handle different states: LISTEN, SYN_RECEIVED, ESTABLISHED."
**Related:** pattern, behavioral, internal state, change
**Plain:** A design approach where an object changes how it behaves when its internal condition changes, as if it had become a different kind of object.
**Simple:** A traffic light's button does nothing when green but starts the walk signal countdown when red.

### command (command)
**Meaning:** An object that represents an action to be taken; encapsulates the action and its parameters.
**Usage:** "The menu command object knows how to execute and undo the action."
**Related:** command pattern, encapsulate, object, execute
**Plain:** An object that stands for an action to perform, bundling the action together with the details it needs.
**Simple:** A TV remote's button stores 'channel 5'; pressing it sends that exact instruction.

### event (event)
**Meaning:** A notification that something has happened; often handled by callbacks or listeners in an event-driven system.
**Usage:** "The button click event triggers the registered handler function."
**Related:** notification, handler, DOM, signal
**Plain:** A message that something has happened, such as a click. The program usually responds by running code that was set up to listen for it.
**Simple:** You tap 'Like' on a photo, and the heart turns red because the app was listening for that tap.

### event-driven (event-driven)
**Meaning:** A programming paradigm where the flow of the program is determined by events such as user actions, sensor outputs, or message passing.
**Usage:** "Node.js is event-driven; I/O callbacks fire when data arrives on the socket."
**Related:** event, handler, paradigm, reactive
**Plain:** A way of building programs where what runs next is decided by things that happen, like user clicks, sensor readings or incoming messages.
**Simple:** A doorbell camera sits idle until someone walks up; then it records and pings your phone.

### reactive (reactive)
**Meaning:** A programming paradigm oriented around data flows and the propagation of change; often used for asynchronous data streams.
**Usage:** "RxJS provides reactive streams for composing asynchronous operations."
**Related:** event-driven, data flow, observable, stream
**Plain:** A way of programming built around flows of data, where changes automatically spread to everything that depends on them.
**Simple:** In a spreadsheet, you change one cell's number and the total at the bottom updates by itself.

### observable (observable)
**Meaning:** An object that sends out notifications to its subscribers when its value changes; central to reactive programming.
**Usage:** "The observable emits a sequence of numbers; the subscriber receives each one."
**Related:** reactive, data flow, notification, subscriber
**Plain:** An object that notifies everyone subscribed to it whenever it has a new or changed value. It is central to reactive programming.
**Simple:** A sports score app pushes each new goal to everyone following the match.

### subscriber (subscriber)
**Meaning:** An entity that receives notifications from an observable; subscribes to the data stream and reacts to emitted values.
**Usage:** "The subscriber prints each value emitted by the observable as it arrives."
**Related:** reactive, observable, stream, react
**Plain:** Something that signs up to receive updates from an observable and reacts to each value it sends out.
**Simple:** You follow a cooking channel, and every new video shows up in your feed for you to watch.

### stream (stream)
**Meaning:** A sequence of data elements made available over time; central to reactive and functional reactive programming.
**Usage:** "The stream of user clicks fires events as the user interacts with the button."
**Related:** reactive, observable, sequence, data flow
**Plain:** A series of data items that arrive over time instead of all at once.
**Simple:** Raindrops landing on a window one after another during a storm.

### functional reactive programming (FRP)
**Meaning:** A programming paradigm combining functional programming and reactive programming; models time-varying values and event streams.
**Usage:** "FRP combines observables and functional operators to build responsive UIs."
**Related:** reactive, functional, stream, event
**Plain:** A way of programming that mixes functional programming (building with small, predictable functions) with reactive programming. It treats values that change over time and series of events as things you can transform.
**Simple:** A music app's progress bar moves smoothly as the song plays, always matching the current time.

### callback hell (pyramid of doom)
**Meaning:** Deeply nested callbacks in asynchronous code, where each step is passed as a function into the previous one, producing rightward-drifting, hard-to-read code with scattered error handling. Promises and async/await largely solve it.
**Usage:** "Convert that callback hell to async/await so the error handling sits in one try block."
**Related:** callback (callback), promise (promise), async/await, continuation
**Plain:** Code where each step waits inside the previous one, creating a tangled staircase that is hard to read and fix.
**Simple:** Directions like 'after the bakery, and after the bridge, and after the church, and after…', nested until nobody can follow.

### composite pattern
**Meaning:** A structural design pattern that lets clients treat individual objects and groups of objects the same way by giving both a common interface, forming a tree. File systems, UI widget trees and scene graphs use it.
**Usage:** "Use the composite pattern so a group of shapes can be moved just like a single shape."
**Related:** design pattern, tree, Gang of Four (GoF design patterns), scene graph
**Plain:** A design where a single item and a group of items can be handled in exactly the same way.
**Simple:** Moving one folder moves every file inside it, just as moving a single file would.

### context manager (with statement)
**Meaning:** An object that defines setup and cleanup around a block of code, used with Python's with statement through __enter__ and __exit__. Cleanup runs even if the block raises, making it ideal for files, locks and transactions.
**Usage:** "Open the file in a context manager so it's closed even if parsing throws."
**Related:** RAII (Resource Acquisition Is Initialization), try-finally, defer statement, resource leak
**Plain:** A helper that automatically prepares something before a task and tidies it up afterwards, even if the task goes wrong.
**Simple:** A library that lends you a book and automatically checks it back in when you leave, whatever happens.

### defer statement
**Meaning:** A statement, as in Go, Swift and Zig, that schedules a call to run when the enclosing function or scope exits, regardless of how it exits. It keeps cleanup next to the acquisition that needs it.
**Usage:** "Put defer f.Close() right after opening, so every return path closes the file."
**Related:** context manager (with statement), RAII (Resource Acquisition Is Initialization), try-finally, Go (Golang)
**Plain:** A way to say 'do this when we're done here' right at the start, so cleanup can't be forgotten.
**Simple:** Writing 'switch off the lights' on a sticky note at the door when you arrive, so you see it whenever you leave.

### event handler
**Meaning:** A function registered to run when a specific event occurs, such as a click, a message arriving or a timer firing. The event source or dispatcher invokes it, often passing an event object with details.
**Usage:** "The click event handler just validates the form and dispatches the save action."
**Related:** event listener (addEventListener), callback (callback), event loop, observer pattern (observer pattern)
**Plain:** A small piece of code that waits for something to happen, like a button press, and then runs in response.
**Simple:** A doorbell wired to a chime: nothing happens until someone presses the button, then the chime responds.

### extension method
**Meaning:** A method defined outside a type that can be called as if it were a member of that type, without modifying or subclassing it. C#, Kotlin, Swift extensions and Dart support them; they cannot access private members.
**Usage:** "Add an extension method so we can write date.IsWeekend() instead of a static helper call."
**Related:** static member (static method, static field), mixin (mixin), monkey patching, trait (trait)
**Plain:** Adding a new ability to an existing kind of thing from the outside, without changing the original.
**Simple:** Clipping a bottle opener onto your keyring: the keys aren't changed, but now they can do more.

### facade pattern
**Meaning:** A structural design pattern that provides one simplified interface over a complex subsystem of classes or APIs, hiding their details from callers. It reduces coupling between client code and the subsystem.
**Usage:** "Wrap the three billing SDK clients behind a facade so the rest of the app calls one service."
**Related:** design pattern, adapter pattern (adapter pattern), Gang of Four (GoF design patterns), abstraction
**Plain:** A simple front door that hides a complicated set of parts behind it.
**Simple:** A hotel reception desk: you ask once, and they deal with housekeeping, kitchen and maintenance for you.

### for-each loop (range-based for loop)
**Meaning:** A loop construct that iterates directly over the elements of a collection without manual index management, such as for x in items in Python or for (auto& x : v) in C++. It relies on the collection's iterator protocol.
**Usage:** "Use a for-each loop; the index counter was the source of the off-by-one bug."
**Related:** iterator (iterator), loop (for, while, do-while), off-by-one error, generator
**Plain:** A loop that simply goes through each item in a list, one by one, without counting positions.
**Simple:** Handing out a flyer to everyone in line, one person at a time, without numbering them.

### Gang of Four (GoF design patterns)
**Meaning:** The four authors of the 1994 book Design Patterns: Elements of Reusable Object-Oriented Software, and by extension its catalog of 23 patterns in creational, structural and behavioral groups, such as singleton, observer and strategy.
**Usage:** "That's just the GoF strategy pattern; pass the pricing rule in as an object."
**Related:** design pattern, facade pattern, composite pattern, chain of responsibility
**Plain:** A famous book from 1994 by four authors that named 23 standard solutions to common software design problems.
**Simple:** Like a classic cookbook of basic recipes that cooks still refer to by name decades later.

### magic methods (dunder methods)
**Meaning:** Specially named methods, such as __init__, __len__ and __eq__ in Python, that the language calls implicitly to implement construction, operators, iteration and other built-in behavior. Dunder means double underscore.
**Usage:** "Implement __eq__ and __hash__ so the objects work as dict keys."
**Related:** operator overloading, protocol, Python, context manager (with statement)
**Plain:** Specially named functions that let your own objects work with built-in features like adding, comparing or printing.
**Simple:** Labeling your own container with a standard plug shape so any existing socket in the house accepts it.

### monkey patching
**Meaning:** Changing or extending the behavior of existing code at runtime by replacing its functions, methods or classes, typically in a dynamic language. It is handy for tests and hotfixes but makes behavior hard to trace.
**Usage:** "The test monkey-patches time.now so the expiry logic sees a fixed date."
**Related:** mocking, extension method, dynamic typing (dynamic type system), hotfix
**Plain:** Swapping out part of a program's behavior while it runs, without editing the original source code.
**Simple:** Taping a new label over a light switch so it now controls the fan; it works, but surprises the next person.

### repository pattern
**Meaning:** A pattern that puts a collection-like interface, such as findById, add and remove, in front of data storage, hiding queries and persistence details from domain code. It eases testing by swapping in an in-memory implementation.
**Usage:** "The service depends on the UserRepository interface, so tests use an in-memory fake."
**Related:** data access layer, ORM (object-relational mapping), dependency injection container (IoC container), unit of work
**Plain:** A middle layer that lets the rest of the program fetch and save data as if from a simple list, without knowing how it's stored.
**Simple:** A librarian who fetches and shelves books for you, so you never need to know how the storage room works.

### chain of responsibility
**Meaning:** A behavioral design pattern where a request passes along a chain of handlers, each deciding to handle it or pass it on. Middleware pipelines and event bubbling follow this idea.
**Usage:** "Auth, rate limiting and logging are a chain of responsibility; any one can stop the request."
**Related:** middleware, design pattern, Gang of Four (GoF design patterns), event bubbling
**Plain:** A request is passed down a line of helpers, and each either deals with it or passes it to the next one.
**Simple:** A support call goes from front desk to supervisor to manager until someone can solve it.

### copy-and-swap idiom
**Meaning:** A C++ technique for writing the copy assignment operator by taking the argument by value (making a copy) and swapping its contents with this. It reuses the copy constructor and gives the strong exception safety guarantee.
**Usage:** "Implement operator= with copy-and-swap so a failed allocation leaves the object untouched."
**Related:** copy constructor and copy assignment, exception safety guarantee (basic, strong, nothrow), rule of three / five / zero, RAII (Resource Acquisition Is Initialization)
**Plain:** A safe way to overwrite an object: make a full new copy first, then swap it in, so a failure halfway changes nothing.
**Simple:** Painting a new sign on a fresh board, then swapping it with the old one, rather than repainting the old sign on the wall.

### CRTP (curiously recurring template pattern)
**Meaning:** A C++ idiom where a class derives from a template base instantiated with the class itself, as in class Foo : Base<Foo>. The base can call derived methods without virtual functions, giving static polymorphism and reusable mixins.
**Usage:** "Use CRTP for the shared vector-math operators so there's no vtable cost."
**Related:** static dispatch (early binding), template metaprogramming (TMP), mixin (mixin), virtual method (virtual function)
**Plain:** A C++ trick where a class hands its own name to its parent template, so shared code can call it directly and quickly.
**Simple:** A form that asks for your own name up front so every later page can address you personally, without looking it up.

### dependency injection container (IoC container)
**Meaning:** A framework component that knows how to construct objects and their dependencies, wiring them together automatically from registrations and managing their lifetimes, such as singleton or per-request. Examples include Spring, .NET's service provider and Dagger.
**Usage:** "Register the mailer in the DI container as a singleton and let it inject it into the controllers."
**Related:** dependency injection, inversion of control, Dependency Injection (Mobile), service locator
**Plain:** A tool that automatically builds the parts a program needs and hands each part the other parts it depends on.
**Simple:** A wedding planner who books the caterer, band and florist and makes sure each knows who they're working with.

### mediator pattern
**Meaning:** A behavioral design pattern where objects communicate through a central mediator instead of referencing each other directly, reducing many-to-many coupling. Dialog controllers and message hubs are typical uses.
**Usage:** "The form fields talk through a mediator, so the checkbox doesn't need to know about the submit button."
**Related:** design pattern, observer pattern (observer pattern), event bus, Gang of Four (GoF design patterns)
**Plain:** A central coordinator that passes messages between parts, so the parts don't have to know about each other.
**Simple:** Air traffic control: planes talk to the tower, not to every other plane.

### memento pattern
**Meaning:** A behavioral design pattern that captures an object's internal state in a snapshot object so it can be restored later, without exposing its internals. It is the basis for undo and checkpoints.
**Usage:** "Each edit stores a memento of the canvas so undo just restores the previous one."
**Related:** undo/redo stack (command pattern), command pattern (command pattern), snapshot, design pattern
**Plain:** Saving a snapshot of something's current state so you can return to exactly that state later.
**Simple:** Taking a photo of how the furniture was arranged before moving it, so you can put everything back.

### PIMPL (pointer to implementation)
**Meaning:** A C++ idiom where a class holds only a pointer to a private, separately defined implementation class. It hides private members from the header, cutting rebuild times and keeping the ABI stable across changes.
**Usage:** "Move the members into a PIMPL so adding a field doesn't recompile half the project."
**Related:** ABI stability, opaque pointer, header file, compilation firewall
**Plain:** A C++ technique that hides an object's inner details in a separate hidden part, so changes there don't ripple into other code.
**Simple:** A shop front that stays the same while the back room is rearranged, so customers never notice.

### pipe operator (pipeline operator, |>)
**Meaning:** An operator that passes the value on its left as an argument to the function on its right, so data transformations read left to right, as in x |> f |> g. F#, Elixir, OCaml and R provide one.
**Usage:** "With the pipe operator the transform reads in order: parse, filter, then sum."
**Related:** function composition, method chaining, pipe (shell pipeline), functional programming (FP)
**Plain:** A symbol that feeds the result of one step straight into the next step, so a chain of steps reads in order.
**Simple:** An assembly line where each station passes the item straight to the next station.

### design pattern
**Meaning:** A named, reusable way of arranging code to solve a recurring design problem, such as Observer or Strategy. It is a template to adapt, not finished code, and many are built into modern language features.
**Usage:** "That's basically the strategy pattern, here it's just a function you pass in."
**Related:** idiom, factory pattern, anti-pattern, refactoring
**Plain:** A well-known solution shape that programmers reuse and can refer to by name.
**Simple:** Knitting has named stitches: say the name and another knitter knows what to do, whatever the sweater.

### idiom
**Meaning:** The customary way to express something in a particular language, such as a list comprehension in Python. Idiomatic code works with the language's features and reads naturally to others who use it.
**Usage:** "It runs, but it's Java written in Python, use the idiom with enumerate."
**Related:** design pattern, code style, linter, list comprehension
**Plain:** The way experienced users of a language would normally write something.
**Simple:** A learner says I have twenty years. A native speaker says I'm twenty. Both are understood, one sounds right.

### abstract factory
**Meaning:** A design pattern providing an interface for creating a family of related objects, such as buttons and menus of one theme, without naming their concrete classes. Swapping the factory swaps the whole family consistently.
**Usage:** "An abstract factory keeps us from mixing dark theme buttons with light theme dialogs."
**Related:** factory pattern, design pattern, dependency injection (DI), builder pattern
**Plain:** One supplier that hands out a matching set of parts, and you can switch suppliers to get a different matching set.
**Simple:** Order from the oak furniture line and table, chairs and shelf all arrive in oak.

### flyweight pattern
**Meaning:** A design pattern that saves memory by sharing the unchanging data among many similar objects, while each keeps only what differs. Examples are shared glyph data for characters or interned strings.
**Usage:** "Every cell holds its own style object, use a flyweight and share them."
**Related:** string interning, immutability, object pool, design pattern
**Plain:** Many objects share one copy of the parts they have in common, so less memory is used.
**Simple:** A choir shares one score projected on the wall, and each singer only remembers where they stand.

### bridge pattern
**Meaning:** A design pattern that splits an abstraction and its implementation into separate hierarchies connected by a reference, so both can vary independently. It avoids a subclass for every combination.
**Usage:** "Bridge the report types to the output formats, or we end up with PdfInvoice, HtmlInvoice and so on."
**Related:** adapter pattern, composition over inheritance, strategy pattern, design pattern
**Plain:** Keep what something does separate from how it does it, so each side can change on its own.
**Simple:** Any remote control style can pair with any TV brand, so nobody builds a new set for each pair.

### prototype pattern
**Meaning:** A design pattern that creates new objects by cloning an existing instance instead of building from scratch. The clone method decides which parts are copied and which are shared.
**Usage:** "Clone the preconfigured request and change the URL, that's the prototype pattern."
**Related:** deep copy, factory pattern, design pattern, copy constructor
**Plain:** Make a new item by copying a ready-made example and then adjusting it.
**Simple:** You duplicate last month's filled-in timesheet and change only the dates.

### interpreter pattern
**Meaning:** A design pattern that represents each grammar rule of a small language as a class, and evaluates a sentence by walking the resulting object tree. It suits simple rule or filter languages.
**Usage:** "For the search filters, an interpreter pattern with And, Or and Equals nodes is enough."
**Related:** abstract syntax tree, visitor pattern, domain-specific language, composite pattern
**Plain:** Code that understands a tiny made-up language by having one building block for each kind of phrase.
**Simple:** Working out 2 + 3 x 4 by hand: each sign has its own rule, and the small results feed the bigger one.

### publish-subscribe (pub/sub)
**Meaning:** A pattern where publishers send messages to named topics and subscribers receive those they registered for, without either knowing the other. Inside a program it is often called an event bus.
**Usage:** "The order service just publishes an event, and email and billing subscribe on their own."
**Related:** event emitter, observer pattern, message broker, loose coupling
**Plain:** Senders post news under a topic, and whoever signed up for that topic gets it.
**Simple:** A magazine subscription: the writers don't know who you are, yet each new issue reaches you.

### event emitter
**Meaning:** An object that lets other code register listeners for named events and calls them when it emits one. Node.js provides EventEmitter, and forgotten listeners can cause memory leaks.
**Usage:** "Make the uploader an event emitter so the UI can listen for progress and done."
**Related:** publish-subscribe (pub/sub), observer pattern, callback, event listener
**Plain:** An object that announces when things happen, and anyone interested can ask to be told.
**Simple:** A kitchen timer rings, and whoever chose to listen for it comes to take out the bread.

### dependency injection (DI)
**Meaning:** Giving an object or function the collaborators it needs from outside, typically through constructor parameters, instead of having it create them. This makes them easy to replace, especially in tests.
**Usage:** "Inject the clock, then the test can pretend it's midnight."
**Related:** inversion of control, mocking (mock object), service locator, factory pattern
**Plain:** Handing a piece of code its helpers, not letting it go and fetch its own.
**Simple:** A lamp with a plug works with any socket, while one wired into the wall is stuck with that supply.

### service locator
**Meaning:** A central registry that code asks for services at run time. It is simple to wire up but hides what a class depends on and turns missing registrations into runtime errors, so it is often considered an anti-pattern.
**Usage:** "Constructor injection is clearer than reaching into the service locator from everywhere."
**Related:** dependency injection (DI), singleton, anti-pattern, inversion of control
**Plain:** One place where code looks up the helpers it needs by asking for them.
**Simple:** A hotel front desk that fetches whatever you ask for, so nobody can tell from your booking what you will need.

### middleware (interceptor chain)
**Meaning:** Functions layered around a request or operation, each doing one job such as logging or authentication and then passing control to the next. Any of them can change the input or output, or stop the chain.
**Usage:** "Put the auth check in middleware so handlers don't repeat it."
**Related:** decorator pattern, chain of responsibility, higher-order function, request handler
**Plain:** A series of checkpoints that every request passes through before and after the main work.
**Simple:** At an airport you pass check-in, security and the gate in order, and any of them can send you back.

### model-view-controller (MVC)
**Meaning:** An architectural pattern that separates data and rules (model), presentation (view) and handling of user actions (controller). Many web frameworks follow a variant of it.
**Usage:** "That SQL query doesn't belong in the view, MVC says it goes in the model layer."
**Related:** separation of concerns, observer pattern, web framework, data access object (DAO)
**Plain:** A way of keeping a program's information, its screen and its handling of clicks in separate parts.
**Simple:** In a puppet show the story, the visible puppets and the person pulling strings are three separate jobs.

### data access object (DAO)
**Meaning:** An object that hides how data is stored behind methods such as findById or save, keeping queries out of business code. The storage can then change or be faked in tests.
**Usage:** "Call the user DAO, don't write SQL in the service."
**Related:** repository pattern, unit of work, separation of concerns, mocking (mock object)
**Plain:** A dedicated helper that does all the saving and loading, so the rest of the program doesn't care how.
**Simple:** You ask the archivist for a file and get it, without knowing which shelf or cabinet holds it.

### unit of work
**Meaning:** A pattern that tracks the objects created, changed and deleted during one operation and writes them together, usually in one transaction. Object-relational mappers implement it in their sessions or contexts.
**Usage:** "Nothing is saved until the unit of work commits, so don't expect the ID before flush."
**Related:** data access object (DAO), transaction, object-relational mapper, rollback
**Plain:** Collect all the changes and save them in one go, so either everything is stored or nothing is.
**Simple:** You fill a whole online cart and pay once, instead of paying each time you pick something.

### specification pattern
**Meaning:** A design pattern that wraps a business rule in an object with a method testing whether something satisfies it. Specifications can be combined with and, or and not.
**Usage:** "Combine the IsPremium and HasOverdueInvoice specifications instead of writing another if chain."
**Related:** predicate, composite pattern, combinator, strategy pattern
**Plain:** Each rule becomes its own small object, and rules can be joined to make bigger ones.
**Simple:** Search filters in a shop: red, under twenty euros and in stock can each be switched on and combined.

### lazy initialization (lazy loading)
**Meaning:** Delaying the creation or loading of something until it is first needed, then keeping it. It saves startup time, but shared lazy values need thread-safe setup.
**Usage:** "Lazy load the dictionary, most commands never touch it."
**Related:** lazy evaluation, memoization, singleton, proxy pattern
**Plain:** Don't prepare something until someone actually asks for it.
**Simple:** You brew coffee when the first guest wants a cup, not at dawn in case anyone shows up.

### dispatch table (jump table of functions)
**Meaning:** A map or array from keys to functions, used to pick behavior by lookup instead of a long if or switch chain. Adding a case means adding an entry.
**Usage:** "Replace that giant switch with a dispatch table keyed on the command name."
**Related:** higher-order function, strategy pattern, switch statement, virtual method table
**Plain:** A lookup list that says for this word, run that piece of code.
**Simple:** A phone menu: press 1 for billing, press 2 for repairs, and each number connects straight to its desk.

### options object
**Meaning:** A single object or struct holding a function's optional settings, passed in place of many positional parameters. Call sites become readable and new settings don't shift the argument order.
**Usage:** "Take an options object, nobody remembers what the third true means."
**Related:** named arguments, default value, functional options pattern, destructuring
**Plain:** Bundle all the optional settings into one labeled package instead of a long list in a fixed order.
**Simple:** A custom bike order form with labeled boxes beats reciting eight choices from memory in the right order.

### tap function
**Meaning:** A helper that passes a value to a side-effecting function, such as logging, and then returns the original value unchanged. It lets you inspect a chain or pipeline without breaking it.
**Usage:** "Drop a tap in the pipeline and log what comes out of the filter."
**Related:** pipeline, method chaining, side effect, print debugging (printf debugging)
**Plain:** A way to peek at data in the middle of a series of steps without altering it.
**Simple:** A glass window in a pipe lets you watch the water pass without changing its flow.

### combinator
**Meaning:** A function that builds new behavior by combining other functions or values, such as compose or a parser that runs two parsers in sequence. In lambda calculus it also means a function with no free variables.
**Usage:** "Write the parser from small combinators and it reads like the grammar."
**Related:** higher-order function, function composition, parser combinator, point-free style
**Plain:** A piece that glues smaller pieces of behavior together into a bigger one.
**Simple:** Toy track connectors join short pieces into a long route, and the result can be joined again.

### lens
**Meaning:** A functional programming tool pairing a getter and an immutable setter for one part of a larger structure. Lenses compose, so deeply nested fields can be updated without copying each level by hand.
**Usage:** "A lens for address.city saves us three levels of spread syntax."
**Related:** immutability, function composition, spread copy (shallow object copy), optics
**Plain:** A reusable focus on one spot inside nested data, for reading it or making a changed copy.
**Simple:** A magnifier fixed on one house on a map lets you read it, or print a new map with just that house repainted.

### scope guard (ScopeExit)
**Meaning:** An object or construct that runs a cleanup action automatically when the current block is left, whether by normal flow, return or exception. It is a C++ idiom, and Go's defer and Swift's defer serve a similar purpose.
**Usage:** "Add a scope guard to remove the temp file, then every early return is covered."
**Related:** RAII, defer, call stack, resource leak
**Plain:** Set the cleanup up right when you start, and it happens no matter how you leave.
**Simple:** A door that swings shut by itself closes whether you stroll out or run out.

### execute around idiom
**Meaning:** A helper does the setup, calls the code you pass in and then does the cleanup, so callers can't forget either side. It is common for transactions, files and timing.
**Usage:** "Give them a withTransaction helper so nobody has to remember the commit."
**Related:** higher-order function, scope guard (ScopeExit), context manager, resource leak
**Plain:** A wrapper that handles the before and after, while you only write the middle.
**Simple:** At a pottery studio they set out the clay, you shape it, and they clean the wheel afterwards.

### catamorphism (recursion schemes)
**Meaning:** A general fold that collapses a recursive data structure into one result by supplying a function for each case. Recursion schemes are a family of such reusable traversal shapes, separating the recursion from the logic.
**Usage:** "Evaluating the expression tree is just a catamorphism over the node types."
**Related:** fold, recursion, algebraic data type, visitor pattern
**Plain:** A standard recipe for boiling a nested structure down to one answer, piece by piece from the inside out.
**Simple:** Totaling a family tree of lemonade sales: each branch adds up its children first, then reports one number upward.

### trampolining
**Meaning:** Replacing deep recursion with a loop: each step returns a function describing the next call instead of making it, and the loop runs these until a final value appears. The call stack stays flat.
**Usage:** "The language has no tail call optimization, so we trampoline the walker."
**Related:** tail call optimization, RecursionError (maximum recursion depth exceeded), continuation-passing style (CPS), stack overflow
**Plain:** A way to do a task that calls itself many times without piling up until the program breaks.
**Simple:** Instead of each clerk waiting on the next, each leaves a note for the following step and goes home.

### continuation-passing style (CPS)
**Meaning:** A style where a function never returns its result directly but passes it to a function given as an argument, which represents what happens next. Compilers and async machinery use it internally.
**Usage:** "Those nested callbacks are just continuation-passing style written by hand."
**Related:** callback, trampolining, async/await, higher-order function
**Plain:** Instead of handing back an answer, you give the function instructions for what to do with it.
**Simple:** Rather than calling you with the test result, the lab forwards it straight to the doctor you named.

### dynamic programming
**Meaning:** An algorithm technique that solves a problem through overlapping subproblems and stores each answer so it is computed once. It can work top down with memoization or bottom up by filling a table.
**Usage:** "The recursive version is exponential, make it dynamic programming with a table."
**Related:** memoization, divide and conquer, recursion, time complexity
**Plain:** Solve small pieces of a problem once, write down the answers and reuse them.
**Simple:** Adding a long column again after one new number is silly when you wrote down the previous total.

### backtracking
**Meaning:** A search technique that builds a solution step by step and undoes the latest choice when it leads to a dead end, then tries the next one. Sudoku solvers and many regex engines work this way.
**Usage:** "That regex backtracks badly on long input, rewrite the nested quantifiers."
**Related:** recursion, depth-first search, catastrophic backtracking, dynamic programming
**Plain:** Try a choice, and if it leads nowhere, step back and try another.
**Simple:** Trying keys and doors in a maze: at a dead end you return to the last fork and take the other path.

### divide and conquer
**Meaning:** An algorithm strategy that splits a problem into smaller independent parts, solves each, often recursively, and combines the results. Merge sort is the classic example.
**Usage:** "Divide and conquer works here, and the halves can run in parallel."
**Related:** recursion, merge sort, dynamic programming, binary search
**Plain:** Cut a big job into small ones, do them separately and put the answers together.
**Simple:** Four friends each count one shelf of coins and add their four totals at the end.

### two-phase initialization
**Meaning:** Creating an object first and making it usable with a separate init call later. It allows failure reporting or late wiring, but leaves a window where the object exists and must not be used.
**Usage:** "Avoid two-phase initialization, someone will call send before init."
**Related:** constructor, factory pattern, lazy initialization (lazy loading), invariant
**Plain:** The object is built in one step and switched on in another, and it isn't ready in between.
**Simple:** A new phone comes out of the box, but it can't make calls until you insert the card and set it up.

### unit test
**Meaning:** A small automated check of one function, method or class in isolation, comparing actual behavior with expected results. It runs fast, so it can be run on every change.
**Usage:** "Write a unit test for the rounding bug before you fix it."
**Related:** mocking (mock object), table-driven test, integration test, test-driven development
**Plain:** A short program that checks one small part of another program still works.
**Simple:** Testing each light bulb on its own before hanging the whole string tells you which one is dead.

### mocking (mock object)
**Meaning:** Replacing a real dependency with a fake object in a test, to control what it returns and check how it was called. Too many mocks make tests pass while the real integration fails.
**Usage:** "Mock the payment client so the test doesn't hit the real API."
**Related:** unit test, dependency injection (DI), stub, test double
**Plain:** A pretend version of a helper, used in tests so nothing real happens.
**Simple:** A flight simulator stands in for the plane, and it records which switches the pilot flipped.

### code comment smell (commented-out code)
**Meaning:** Old code left inside comments instead of being deleted. It goes stale, confuses readers about whether it matters, and is unnecessary because version control keeps the history.
**Usage:** "Delete the commented-out block, we can get it back from git."
**Related:** dead code, version control, code review, technical debt
**Plain:** Leftover lines that are switched off but never removed, which only clutter the file.
**Simple:** Keeping crossed-out ingredients on a recipe card makes the next cook wonder whether to add them.

### dead code
**Meaning:** Code that can never run, or whose results are never used, such as statements after a return or a function nobody calls. Compilers and linters can often detect it, and removing it eases maintenance.
**Usage:** "That whole branch is dead code since we dropped the old format."
**Related:** code comment smell (commented-out code), tree shaking, linter, unreachable code marker (unreachable!, assert_never)
**Plain:** Parts of a program that never do anything useful.
**Simple:** A light switch that isn't wired to any lamp: it is still on the wall, but flipping it changes nothing.

### premature optimization
**Meaning:** Making code faster or more complex before measuring whether that part matters. It costs readability and time, often for no noticeable gain.
**Usage:** "Don't cache it yet, that's premature optimization until the profiler says so."
**Related:** profiling (profiler), hot path, microbenchmark, technical debt
**Plain:** Working hard to speed something up before knowing whether it is slow.
**Simple:** Tuning the doorbell's wiring to ring a millisecond sooner while the front door sticks for a minute.

### hot path
**Meaning:** The code that runs most often or dominates execution time, such as an inner loop or per-request handler. Small costs there, like an allocation, add up.
**Usage:** "No string formatting in the hot path, it runs a million times a second."
**Related:** profiling (profiler), premature optimization, inner loop, allocation
**Plain:** The part of a program that runs over and over, where speed counts most.
**Simple:** The hallway everyone walks all day is where a squeaky floorboard is worth fixing first.

### profiling (profiler)
**Meaning:** Measuring a running program to see which functions take time or allocate memory, either by sampling or by instrumentation. It replaces guesses about bottlenecks with data.
**Usage:** "Run the profiler first, I bet the time isn't where you think."
**Related:** hot path, flame graph, microbenchmark, premature optimization
**Plain:** Watching a program while it runs to find out what makes it slow or hungry for memory.
**Simple:** A fitness tracker shows where your day really went, which is rarely where you assumed.

### microbenchmark
**Meaning:** A timing test of a very small piece of code. Compiler optimizations, warm-up, caching and unused results can easily distort it, so a proper harness and caution are needed.
**Usage:** "Your microbenchmark measures nothing, the compiler removed the loop."
**Related:** profiling (profiler), Go benchmark (testing.B), dead code, premature optimization
**Plain:** A speed test of one tiny operation, which can easily give a wrong picture.
**Simple:** Timing how fast you tie one shoelace says little about how long your whole morning takes.
