### iterator (iterator)
**Meaning:** An object that enables traversing over a container's elements one at a time; encapsulates iteration logic and state.
**Usage:** "The for-each loop pulls the next element from the iterator until exhaustion."
**Related:** generator, enumerable, fold, reduce

### generator (generator)
**Meaning:** A function that can exit and resume, yielding a sequence of values rather than computing them all at once; language-supported in Python, JS, C#, etc.
**Usage:** "A generator function uses yield to produce values lazily one at a time."
**Related:** iterator, yield, lazy evaluation, coroutine

### select (select)
**Meaning:** A Go statement that waits on multiple channel operations and proceeds when the first one is ready; provides non-blocking choice.
**Usage:** "Select between the response channel and the timeout channel to handle either promptly."
**Related:** channel, goroutine, default, non-blocking

### promise (promise)
**Meaning:** An object representing the eventual result of an asynchronous operation; a deferred value that may resolve or reject later.
**Usage:** "The async function returns a promise that resolves with the fetched data."
**Related:** future, deferred, thenable, async/await

### future (future)
**Meaning:** A read-only placeholder for a value that will be available at some point in the future; used to query or wait for async computation.
**Usage:** "Await the future to get the result of the background database query."
**Related:** promise, thenable, async/await, blocking

### async/await (async/await)
**Meaning:** Syntactic sugar for promise-based asynchronous code that looks sequential; the compiler transforms it into a state machine.
**Usage:** "Mark the function as async and use await to pause until the promise resolves."
**Related:** promise, future, thenable, coroutine

### decorator (decorator)
**Meaning:** A function that modifies the behavior of another function or method without changing its source code; often uses @ syntax.
**Usage:** "@login_required checks authentication before the view function executes."
**Related:** wrapper, higher-order function, meta-programming, aspect

### goroutine pattern (goroutine pattern)
**Meaning:** Common Go idiom of launching concurrent work with goroutines and coordinating via channels and WaitGroups.
**Usage:** "The worker pool dispatches tasks via goroutines and waits with WaitGroup for completion."
**Related:** goroutine, channel, WaitGroup, worker

### smart pointer (smart pointer)
**Meaning:** A type that wraps a raw pointer and overrides pointer semantics, providing automatic memory management, bounds checking, or other safety features.
**Usage:** "Use RefCell-wrapped Rc for single-owner shared data with runtime borrowing checks."
**Related:** RAII, ownership, move semantics, garbage collection

### package (package)
**Meaning:** A namespace-organizing grouping of code and data; in Go, a directory of .go files; in Python, a directory with __init__.py; in Rust, a crate.
**Usage:** "The github.com/dude/package provides utility functions for string manipulation."
**Related:** module, library, namespace, dependency

### ecosystem (ecosystem)
**Meaning:** The complete set of libraries, tools, conventions, and community practices surrounding a programming language; often language-specific.
**Usage:** "The npm ecosystem offers millions of packages for JavaScript projects."
**Related:** package manager, dependency, library, framework

### module (module)
**Meaning:** A portable, versioned unit of code distribution; in Node.js, a directory with package.json; in Python, a folder with __init__.py; in Rust, a crate.
**Usage:** "Import the serde module to deserialize JSON into structs."
**Related:** package, namespace, dependency, library

### framework (framework)
**Meaning:** A reusable API or platform that provides a foundation for building applications; inverts control between the framework and user code.
**Usage:** "Express is a minimal web framework for Node.js that handles routing and middleware."
**Related:** library, opinionated, unopinionated, platform

### library (library)
**Meaning:** A collection of pre-written code and functions that can be linked into an application to provide specific functionality.
**Usage:** "Link the math library to use sine, cosine, and square root functions."
**Related:** module, package, dependency, header

### aspect (aspect)
**Meaning:** A cross-cutting concern that is applied modularly to multiple parts of a program; often implemented via AOP or decorators.
**Usage:** "The timing aspect logs how long each business method takes without modifying the method body."
**Related:** decorator, AOP, cross-cutting concern, interceptor

### cross-cutting concern (cross-cutting concern)
**Meaning:** A feature or requirement that spans multiple modules of an application, such as logging, security, or caching; cannot be cleanly separated into one section.
**Usage:** "Error handling is a cross-cutting concern because every operation may raise an exception."
**Related:** aspect, decorator, AOP, modularization

### unopinionated (unopinionated)
**Meaning:** A framework or library that makes minimal assumptions about how code should be structured, leaving choices to the developer.
**Usage:** "Flask is unopinionated so you choose the database, ORM, and templating engine."
**Related:** framework, opinionated, scaffolding, choice

### opinionated (opinionated)
**Meaning:** A framework or library that makes strong assumptions about the "right" way to structure and build software, reducing decision fatigue.
**Usage:** "Rails is opinionated about MVC structure, conventions, and tooling out of the box."
**Related:** framework, unopinionated, convention, decision fatigue

### yield (yield)
**Meaning:** A keyword in generator functions that produces a value and suspends execution; the function resumes on the next call.
**Usage:** "The iterator yields the next prime number each time next() is called."
**Related:** generator, iterator, lazy evaluation, coroutine

### thenable (thenable)
**Meaning:** An object implementing a `.then()` method thenable-based asynchronous flow; the foundation of promise-like interfaces.
**Usage:** "Any thenable can be passed to Promise.resolve() and will honor its .then() callbacks."
**Related:** promise, future, deferred, async/await

### WaitGroup (WaitGroup)
**Meaning:** A synchronization primitive in Go that waits for a collection of goroutines to finish; increments a counter and decrements as each completes.
**Usage:** "Call wg.Add(1) before spawning each goroutine; defer wg.Done() inside and wg.Wait() after."
**Related:** goroutine, channel, synchronization, counter

### sentinel (sentinel)
**Meaning:** A special value or constant used to mark the end of a list, stream, or search space; often -1 or null.
**Usage:** "Use nil as a sentinel to indicate no more items in the channel."
**Related:** terminator, marker, special value, signal

### pipeline (pipeline)
**Meaning:** A chain of processing stages where the output of one becomes the input of the next; often constructed with function composition.
**Usage:** "The data pipeline reads, validates, transforms, and persists each record in sequence."
**Related:** chain, composition, stage, transformer

### currying (currying)
**Meaning:** The technique of transforming a function that takes multiple arguments into a sequence of functions that each take a single argument.
**Usage:** "Curry the add function so that add(1)(2) returns 3."
**Related:** partial application, higher-order function, function composition, point-free style

### partial application (partial application)
**Meaning:** Fixing a number of arguments of a function, producing a new function of reduced arity.
**Usage:** "Bind the base URL to create a partial application of the request function."
**Related:** currying, higher-order function, reduce arity, bind

### monad (monad)
**Meaning:** A design pattern from functional programming that encapsulates computation logic via wrap (return) and bind (>>=) operations; used for sequencing effectful computations.
**Usage:** "The Option monad chains operations that may fail, short-circuiting on None."
**Related:** functor, applicative, bind, return

### functor (functor)
**Meaning:** A type constructor that implements map, allowing a function to be applied over or inside the context without unwrapping it.
**Usage:** "List is a functor: map applies a function to each element and returns a new list."
**Related:** map, type constructor, applicative, monad

### applicative (applicative)
**Meaning:** A abstraction that generalizes functor's map and allows applying a function wrapped in a context to a value wrapped in the same context.
**Usage:** "The list applicative applies each function in one list to each value in another, producing a cartesian product."
**Related:** functor, monad, map, apply

### tail call (tail call)
**Meaning:** A subroutine call performed as the final action of a function; if the language supports tail call optimization, the stack frame is reused.
**Usage:** "Scheme guarantees tail-call optimization so recursive functions run in constant stack space."
**Related:** recursion, stack overflow, optimization, continuation

### continuation (continuation)
**Meaning:** A representation of the "rest of the computation" at a given point; used in CPS transformation and coroutine implementation.
**Usage:** "A continuation captures the remainder of the computation so the coroutine can resume later."
**Related:** CPS, coroutine, control flow, Scheme

### lazy evaluation (lazy evaluation)
**Meaning:** Expressions are not evaluated until their values are needed; supports infinite data structures and performance optimization.
**Usage:** "Haskell uses lazy evaluation so `take 5 [1..]` produces the first five naturals without computing the rest."
**Related:** generator, iterator, coroutine, thunk

### strict evaluation (strict)
**Meaning:** Expressions are evaluated as soon as they are bound; the default evaluation strategy in most imperative languages.
**Usage:** "OCaml uses strict evaluation by default; arguments are evaluated before the function call."
**Related:** lazy evaluation, strict, evaluation strategy, argument

### eager evaluation (eager)
**Meaning:** Synonym for strict evaluation; expressions are evaluated immediately when bound.
**Usage:** "Java uses eager evaluation; all arguments are evaluated before the function body runs."
**Related:** strict evaluation, eager, strict, argument

### point-free style (point-free)
**Meaning:** A style of writing functions without explicitly mentioning their arguments; often uses function composition and point-free combinators.
**Usage:** "The function `compose f g` is point-free because neither `f` nor `g` mentions their arguments explicitly."
**Related:** currying, function composition, point-free, combine

### tacit programming (tacit)
**Meaning:** Programming style that avoids naming arguments; combinators and function composition are used instead.
**Usage:** "Tacit programming point-free style: `((. ) . ()) f g x = f (g x)`."
**Related:** point-free, function composition, combinator, combinators

### function composition (function composition)
**Meaning:** Combining two or more functions such that the output of one becomes the input of the next; denoted (f . g) in mathematics.
**Usage:** " `(f . g) x = f (g x)` composes `f` and `g` into a new function."
**Related:** point-free, combine, (f . g), compose

### higher-order function (higher-order)
**Meaning:** A function that takes one or more functions as arguments or returns a function as its result.
**Usage:** "Map is a higher-order function because it takes a function as its first argument."
**Related:** first-class, map, filter, reduce

### first-class (first-class)
**Meaning:** Values that can be passed as arguments, returned from functions, and assigned to variables just like any other value.
**Usage:** "In JavaScript, functions are first-class citizens; they can be stored in variables and passed around."
**Related:** function, value, assign, pass

### callback (callback)
**Meaning:** A function passed as an argument to another function, which is expected to call it at the appropriate time.
**Usage:** "The event handler is a callback that the UI framework invokes on click."
**Related:** higher-order, function, call, event

### async callback (async callback)
**Meaning:** A callback that is invoked asynchronously, typically after an operation completes; used in event-driven and promise-based code.
**Usage:** "The `then` callback is invoked when the promise resolves with the result."
**Related:** callback, promise, then, async

### reduce (reduce)
**Meaning:** A higher-order function that sequentially combines the elements of a collection into a single accumulator value.
**Usage:** "Reduce the list of numbers to their sum using the + operator."
**Related:** fold, accumulate, aggregate, iterator

### fold (fold)
**Meaning:** Similar to reduce; sequentially combines elements of a collection, but may have a base case and associate direction.
**Usage:** "Fold the list from the right with the concatenation operator to produce a string."
**Related:** reduce, accumulate, aggregate, list

### accumulate (accumulate)
**Meaning:** To gather or collect results from a computation over a sequence; often used interchangeably with reduce or fold.
**Usage:** "Accumulate the squares of a list into a new list of results."
**Related:** reduce, fold, aggregate, collection

### aggregate (aggregate)
**Meaning:** To combine multiple values into a single summary value; often used in database contexts or data analysis.
**Usage:** "Aggregate the sales by region to produce total revenue per region."
**Related:** reduce, fold, data, summary

### summary (summary)
**Meaning:** A concise representation of the main points; in data analysis, the result of aggregation operations.
**Usage:** "The summary statistics show count, mean, and standard deviation for each column."
**Related:** aggregate, statistics, count, mean

### map (map)
**Meaning:** A higher-order function that applies a given function to each element of a collection, returning a new collection of results.
**Usage:** "Map the function `x -> x + 1` over the list [1, 2, 3] to produce [2, 3, 4]."
**Related:** functor, higher-order, element, transform

### filter (filter)
**Meaning:** A higher-order function that selects elements from a collection that satisfy a predicate; returns a new collection.
**Usage:** "Filter the list of numbers to keep only even values."
**Related:** higher-order, list, predicate, select

### map-filter-reduce (map-filter-reduce)
**Meaning:** The three fundamental operations of data processing pipelines; each transforms, selects, or summarizes a collection.
**Usage:** "Use map to transform, filter to select, and reduce to summarize the data."
**Related:** map, filter, reduce, pipeline

### chain (chain)
**Meaning:** A linked sequence of operations or functions where the output of one becomes the input of the next; common in fluent APIs.
**Usage:** "The fluent API chains method calls: builder.setMode().setColor().build()."
**Related:** composition, fluent, method chaining, link

### fluent API (fluent API)
**Meaning:** An API designed for method chaining; each method returns an object that supports the next method call.
**Usage:** "The builder pattern uses a fluent API so calls can be cascaded: configure().style().finish()."
**Related:** chain, method chaining, builder, DSL

### method chaining (method chaining)
**Meaning:** A style of calling multiple methods on the same object in a single expression; each method returns the object itself.
**Usage:** "Set the options with method chaining: opt1().opt2().opt3().value()."
**Related:** fluent API, configure, return this, builder

### builder pattern (builder pattern)
**Meaning:** A creational design pattern that separates the construction of a complex object from its representation; often uses a fluent API.
**Usage:** "Use a builder to construct the configuration step by step: builder.setTimeout(30).setRetries(5).create()."
**Related:** pattern, creational, object, fluent API

### strategy pattern (strategy pattern)
**Meaning:** A behavioral design pattern that enables selecting an algorithm at runtime; encapsulates each algorithm in a separate class.
**Usage:** "The sorting context uses the strategy pattern to switch between quicksort and mergesort at runtime."
**Related:** pattern, behavioral, algorithm, runtime

### observer pattern (observer pattern)
**Meaning:** A behavioral design pattern where an object (subject) maintains a list of dependents (observers) and notifies them of state changes.
**Usage:** "The subject notifies all observers when its data changes; each observer updates its display."
**Related:** pattern, behavioral, subject, dependency

### decorator pattern (decorator pattern)
**Meaning:** A structural design pattern that adds behavior to objects dynamically without affecting other objects of the same class.
**Usage:** "Wrap the core stream in a compression decorator to add transparent compression."
**Related:** pattern, structural, dynamic, transparent

### singleton pattern (singleton pattern)
**Meaning:** A creational design pattern that ensures a class has only one instance and provides a global point of access to it.
**Usage:** "The database connection uses the singleton pattern so there is only one active connection."
**Related:** pattern, creational, instance, global

### factory pattern (factory pattern)
**Meaning:** A creational design pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created.
**Usage:** "The factory method creates the appropriate logger subclass based on the configuration."
**Related:** pattern, creational, interface, subclass

### adapter pattern (adapter pattern)
**Meaning:** A structural design pattern that allows incompatible interfaces to work together; converts the interface of one class into another expected by clients.
**Usage:** "The adapter makes the old API work with the new system by converting its interface."
**Related:** pattern, structural, incompatible, interface

### proxy pattern (proxy pattern)
**Meaning:** A structural design pattern that provides a surrogate or placeholder for another object to control access to it.
**Usage:** "The proxy controls access to the remote service, handling connection and authentication."
**Related:** pattern, structural, surrogate, remote

### mixin (mixin)
**Meaning:** A class that provides methods that can be used by other classes without being their parent; supports multiple inheritance concepts.
**Usage:** "The Mixin class provides `draw()` and `serialize()` that other classes can use."
**Related:** class, inheritance, trait, capability

### trait (trait)
**Meaning:** A construct that provides reusable pieces of behavior; similar to a interface but can include method implementations.
**Usage:** "In Rust, a trait defines shared functionality; types implement it with the `impl` block."
**Related:** interface, capability, mixin, protocol

### mixin class (mixin class)
**Meaning:** A class whose purpose is to be mixed into other classes; provides methods without being a base class.
**Usage:** "The `JsonMixin` class adds `to_json()` and `from_json()` to any class that inherits from it."
**Related:** class, mixin, trait, capability

### strategy (strategy)
**Meaning:** A reusable algorithm encapsulated in a class; interchangeable at runtime; part of the strategy pattern.
**Usage:** "The pricing strategy calculates the price differently based on customer type."
**Related:** pattern, algorithm, runtime, encapsulate

### command pattern (command pattern)
**Meaning:** A behavioral design pattern that encapsulates a request as an object, thereby allowing for parameterization of clients with different requests.
**Usage:** "The menu command is encapsulated as a command object that can be executed, undone, or queued."
**Related:** pattern, behavioral, encapsulate, request

### visitor pattern (visitor pattern)
**Meaning:** A behavioral design pattern that represents an operation to be performed on the elements of an object structure; lets you define a new operation without changing the classes of the elements.
**Usage:** "The visitor traverses the AST and performs type-checking or code generation."
**Related:** pattern, behavioral, traverse, element

### template method pattern (template method pattern)
**Meaning:** A behavioral design pattern that defines the skeleton of an algorithm in an operation, deferring some steps to subclasses.
**Usage:** "The abstract class defines the template method `execute()` with steps that subclasses implement."
**Related:** pattern, behavioral, algorithm, skeleton

### state pattern (state pattern)
**Meaning:** A behavioral design pattern that allows an object to alter its behavior when its internal state changes; the object appears to change its class.
**Usage:** "The TCP connection uses the state pattern to handle different states: LISTEN, SYN_RECEIVED, ESTABLISHED."
**Related:** pattern, behavioral, internal state, change

### command (command)
**Meaning:** An object that represents an action to be taken; encapsulates the action and its parameters.
**Usage:** "The menu command object knows how to execute and undo the action."
**Related:** command pattern, encapsulate, object, execute

### event (event)
**Meaning:** A notification that something has happened; often handled by callbacks or listeners in an event-driven system.
**Usage:** "The button click event triggers the registered handler function."
**Related:** notification, handler, DOM, signal

### event-driven (event-driven)
**Meaning:** A programming paradigm where the flow of the program is determined by events such as user actions, sensor outputs, or message passing.
**Usage:** "Node.js is event-driven; I/O callbacks fire when data arrives on the socket."
**Related:** event, handler, paradigm, reactive

### reactive (reactive)
**Meaning:** A programming paradigm oriented around data flows and the propagation of change; often used for asynchronous data streams.
**Usage:** "RxJS provides reactive streams for composing asynchronous operations."
**Related:** event-driven, data flow, observable, stream

### observable (observable)
**Meaning:** An object that sends out notifications to its subscribers when its value changes; central to reactive programming.
**Usage:** "The observable emits a sequence of numbers; the subscriber receives each one."
**Related:** reactive, data flow, notification, subscriber

### subscriber (subscriber)
**Meaning:** An entity that receives notifications from an observable; subscribes to the data stream and reacts to emitted values.
**Usage:** "The subscriber prints each value emitted by the observable as it arrives."
**Related:** reactive, observable, stream, react

### stream (stream)
**Meaning:** A sequence of data elements made available over time; central to reactive and functional reactive programming.
**Usage:** "The stream of user clicks fires events as the user interacts with the button."
**Related:** reactive, observable, sequence, data flow

### functional reactive programming (FRP)
**Meaning:** A programming paradigm combining functional programming and reactive programming; models time-varying values and event streams.
**Usage:** "FRP combines observables and functional operators to build responsive UIs."
**Related:** reactive, functional, stream, event
