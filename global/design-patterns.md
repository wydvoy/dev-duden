# Design patterns

Classic ways to structure code.

### singleton pattern
**Meaning:** A design pattern that ensures a class has only one instance and gives global access to it. It is used for things like configuration, but hidden global state makes testing and reuse harder, so many prefer passing one instance in.
**Usage:** "Don't make the database client a singleton, inject it so tests can replace it."
**Related:** dependency injection (DI), factory pattern, Gang of Four (GoF)
**Plain:** A rule in code that only one of a certain thing may ever exist, shared by everyone.
**Simple:** A house has one thermostat. Everyone who wants to change the temperature uses that same one.

### factory pattern
**Meaning:** Moving object creation into a dedicated method or class, so calling code asks for what it needs without naming the concrete class. It makes it easy to swap or add implementations in one place.
**Usage:** "A factory picks the right payment provider based on the country."
**Related:** builder pattern, dependency injection (DI), strategy pattern
**Plain:** One part of the program is in charge of making objects, so the rest don't need to know how.
**Simple:** You order "a chair" from a workshop, and the workshop decides which model and how to build it.

### builder pattern
**Meaning:** A pattern that assembles a complex object step by step through separate calls and produces it at the end, often with method chaining. It avoids constructors with long parameter lists and can validate the result before creating it.
**Usage:** "Use the request builder, that constructor with nine arguments is unreadable."
**Related:** factory pattern, fluent interface (method chaining), value object
**Plain:** Instead of stating everything at once, you add the parts one at a time and then say "done".
**Simple:** Ordering a sandwich: choose bread, then filling, then sauce, and only then is it made.

### adapter pattern
**Meaning:** A wrapper that translates one interface into another that the calling code expects. It lets existing or third-party code be used without changing either side.
**Usage:** "Write an adapter for the new mail service so the rest of the code stays as it is."
**Related:** facade pattern, proxy pattern, decorator pattern
**Plain:** A go-between that lets two pieces of software work together although they don't fit directly.
**Simple:** A travel plug adapter lets your charger work in a foreign wall socket.

### facade pattern
**Meaning:** A single simple interface in front of a complicated set of classes or services. Callers use a few high-level methods while the facade handles the details and the order of calls.
**Usage:** "Put a facade over the video library, the app only needs play, pause and seek."
**Related:** adapter pattern, service layer, mediator pattern
**Plain:** A simple front desk for a complex system behind it.
**Simple:** One "movie night" button dims the lights, starts the projector and turns on the speakers.

### decorator pattern
**Meaning:** Wrapping an object in another with the same interface to add behavior, such as caching or logging, without changing the original class. Wrappers can be stacked and combined as needed.
**Usage:** "Wrap the repository in a caching decorator, the callers won't notice."
**Related:** proxy pattern, adapter pattern, composition over inheritance
**Plain:** Adding extra abilities to something by putting a layer around it, leaving the inside untouched.
**Simple:** A phone case with a card pocket: the phone works as before and now carries your card too.

### observer pattern
**Meaning:** Objects register as listeners with a subject and are notified automatically when it changes or something happens. The subject needs no knowledge of what they do, which underlies event handling and reactive interfaces.
**Usage:** "The cart emits an event and the header badge observes it."
**Related:** mediator pattern, MVVM (Model-View-ViewModel), command pattern
**Plain:** Interested parts sign up to be told when something changes, so they don't have to keep checking.
**Simple:** You subscribe to a newsletter and get each new issue without asking for it.

### strategy pattern
**Meaning:** Defining several interchangeable ways to do one task behind a common interface and choosing one at run time. It replaces long if or switch blocks, and new variants can be added without touching the caller.
**Usage:** "Each shipping method is its own strategy, checkout just calls calculate."
**Related:** state pattern, template method pattern, factory pattern, dependency injection (DI)
**Plain:** The program has several methods for the same job and picks the fitting one when needed.
**Simple:** To get to work you can walk, cycle or take the bus. The goal is the same and you choose the way.

### command pattern
**Meaning:** Representing an action as an object that holds what is needed to carry it out. Commands can be queued, logged, repeated or undone when each one also knows how to reverse itself.
**Usage:** "Make every edit a command, then undo and redo come almost for free."
**Related:** memento pattern, observer pattern, message queue
**Plain:** An action is written down as a thing of its own, so it can be saved, run later or taken back.
**Simple:** A list of chess moves: each can be replayed, and stepping back through them restores earlier positions.

### template method pattern
**Meaning:** A base class defines the fixed sequence of an algorithm and leaves certain steps to subclasses to implement. The overall flow stays the same while details vary.
**Usage:** "The base importer opens, validates and saves, each subclass only implements parsing."
**Related:** strategy pattern, composition over inheritance, factory pattern
**Plain:** The order of steps is set once, and different versions fill in some of the steps their own way.
**Simple:** A form letter with fixed opening and closing, where you write your own middle paragraph.

### proxy pattern
**Meaning:** A stand-in object with the same interface as the real one that controls access to it, for example to load it only when needed, check permissions, cache results or forward calls over a network.
**Usage:** "The ORM gives you a proxy, the related record is loaded only when you touch it."
**Related:** decorator pattern, adapter pattern, facade pattern
**Plain:** A representative that sits in front of something and decides when and how it gets used.
**Simple:** An assistant takes calls for a busy manager and only puts through the ones that need them.

### composite pattern
**Meaning:** Arranging objects in a tree where single items and groups share one interface, so code can treat a whole branch like a single element, as with files and folders or nested menu entries.
**Usage:** "A menu item and a submenu both implement render, that's the composite pattern."
**Related:** iterator pattern, visitor pattern, nested data
**Plain:** One thing and a group of things can be handled in exactly the same way.
**Simple:** Deleting a folder works like deleting a file, even if the folder holds many files and more folders.

### iterator pattern
**Meaning:** Giving access to the elements of a collection one after another through a common interface, without exposing how they are stored. Most languages build it into their loops.
**Usage:** "Return an iterator so the caller can loop over the results without loading them all."
**Related:** composite pattern, visitor pattern, factory pattern
**Plain:** A standard way to go through items one by one, whatever kind of container holds them.
**Simple:** A "next song" button plays your list in order without you knowing how the songs are stored.

### visitor pattern
**Meaning:** Putting an operation into a separate visitor object that is passed to each element of a structure, which calls the method for its own type. New operations need no changes to the element classes, but new element types do.
**Usage:** "Add a visitor for the export instead of putting export code into every node class."
**Related:** composite pattern, iterator pattern, strategy pattern
**Plain:** A way to add new jobs for a set of objects without rewriting the objects themselves.
**Simple:** An inspector walks through a building and checks each room by its type, while the rooms stay as they are.

### mediator pattern
**Meaning:** Components communicate through one central object instead of calling each other directly. This reduces tangled dependencies, though the mediator can grow into an overloaded class.
**Usage:** "The dialog acts as mediator, the fields don't know about each other."
**Related:** observer pattern, facade pattern, chain of responsibility
**Plain:** Parts of a program talk through a coordinator rather than all with all.
**Simple:** Planes don't arrange landings among themselves. They all talk to the control tower.

### chain of responsibility
**Meaning:** A request is passed along a sequence of handlers, each of which either deals with it or forwards it. Middleware pipelines in web frameworks are a common form.
**Usage:** "Auth, rate limiting and logging are a chain, and any link can stop the request."
**Related:** mediator pattern, decorator pattern, command pattern
**Plain:** A request travels down a line until someone takes care of it.
**Simple:** A question goes from the shop assistant to the supervisor to the manager until one of them can answer it.

### memento pattern
**Meaning:** Capturing an object's internal state as a snapshot that can later restore it, without letting outside code depend on the object's internals. Used for undo, checkpoints and history.
**Usage:** "Store a memento before each edit so we can roll the form back."
**Related:** command pattern, state pattern, backup and restore
**Plain:** Saving how something looks right now so you can return to it later.
**Simple:** A save point in a game: if things go badly, you load it and continue from there.

### flyweight pattern
**Meaning:** Sharing the identical, unchanging part of many similar objects and keeping only the differing part in each one. It cuts memory use when there are huge numbers of objects.
**Usage:** "All table cells share one style object, that's flyweight and it saves a lot of memory."
**Related:** factory pattern, value object, composite pattern
**Plain:** Things that look the same share one copy of their common details instead of each carrying its own.
**Simple:** A class shares one big wall map rather than printing a separate map for every pupil.

### state pattern
**Meaning:** An object delegates its behavior to a separate state object and switches that object as its situation changes. It replaces repeated conditionals on a status field with one class per state.
**Usage:** "Draft, published and archived each get their own state class, no more switch statements."
**Related:** strategy pattern, memento pattern, command pattern
**Plain:** The same thing reacts differently depending on the situation it is in, with each situation described separately.
**Simple:** Pressing the button on a traffic light controller does something different when it shows red than when it shows green.

### bridge pattern
**Meaning:** Splitting an abstraction from its implementation into two class hierarchies connected by a reference, so both can change independently. It avoids a subclass for every combination, such as each shape for each renderer.
**Usage:** "Use a bridge between notification types and delivery channels, or we'll end up with twelve subclasses."
**Related:** adapter pattern, strategy pattern, composition over inheritance
**Plain:** What something does and how it gets done are kept apart, so either can be changed on its own.
**Simple:** A remote control and a TV are separate: new remotes and new TVs can be designed independently.

### repository pattern
**Meaning:** An interface that lets application code fetch and save domain objects as if working with an in-memory collection, hiding the database or API behind it. It keeps query details in one place and eases testing.
**Usage:** "The service asks the order repository, it never writes SQL itself."
**Related:** service layer, ORM (object-relational mapping), dependency injection (DI), adapter pattern
**Plain:** One part of the program is the only one that knows where data is stored. The others just ask it.
**Simple:** You ask an archivist for a file and never need to know which cabinet it is in.

### service layer
**Meaning:** A layer of classes or functions that holds the steps of each use case, such as placing an order, and coordinates repositories, transactions and external calls. Controllers and user interfaces call it instead of doing that work themselves.
**Usage:** "Move that logic out of the controller into the service layer, the CLI needs it too."
**Related:** repository pattern, facade pattern, transaction, data transfer object (DTO)
**Plain:** The place in a program where the actual business tasks are carried out, separate from screens and storage.
**Simple:** A travel agent takes your request and books flight, hotel and car in the right order.

### data transfer object (DTO)
**Meaning:** A plain object with fields and no business logic, used to carry data between layers or systems, such as an API request or response. It keeps internal models from leaking outward.
**Usage:** "Don't return the user entity, map it to a DTO without the password hash."
**Related:** value object, service layer, data validation, nested data
**Plain:** A simple container that only carries information from one part of a system to another.
**Simple:** A filled-in delivery slip: it travels with the parcel, states the facts and does nothing itself.

### value object
**Meaning:** An object defined only by its contents, such as an amount of money or a date range. Two with equal values count as the same, and it is usually immutable.
**Usage:** "Make Money a value object so nobody adds euros to dollars by accident."
**Related:** data transfer object (DTO), flyweight pattern, data model
**Plain:** A thing that matters for what it says, not for which particular copy it is.
**Simple:** Any 5 euro note is as good as another. Your passport is different, because that exact one belongs to you.

### null object pattern
**Meaning:** Supplying an object that implements the expected interface but does nothing, or returns neutral values, instead of using null. Calling code then needs no special checks for the missing case.
**Usage:** "Pass a silent logger in tests instead of null, then no if checks are needed."
**Related:** strategy pattern, NullPointerException (NullReferenceException), dependency injection (DI)
**Plain:** A harmless stand-in is used where there would otherwise be nothing, so the program doesn't trip over the gap.
**Simple:** A blank tile in a word game fills the space and scores zero, and nobody has to treat it as a hole.

### dependency injection (DI)
**Meaning:** Passing an object the things it depends on from outside, usually through its constructor, instead of letting it create them. This makes parts replaceable and testable, and frameworks can do the wiring automatically.
**Usage:** "Inject the clock so the test can pretend it's next year."
**Related:** factory pattern, composition over inheritance, singleton pattern, mock server
**Plain:** A piece of a program is handed the tools it needs rather than fetching or building them itself.
**Simple:** A drill takes whatever bit you put in. It doesn't come with one welded on.

### composition over inheritance
**Meaning:** A design guideline to build behavior by combining objects that each do one thing, instead of deriving from deep class hierarchies. It keeps parts swappable and avoids subclasses inheriting things they don't want.
**Usage:** "Don't add another subclass, give it a retry policy object. Composition over inheritance."
**Related:** strategy pattern, decorator pattern, dependency injection (DI)
**Plain:** Build things from interchangeable pieces rather than from long family trees of code.
**Simple:** Building with toy bricks lets you swap a wheel. A carved wooden car has to be carved again.

### MVVM (Model-View-ViewModel)
**Meaning:** An interface architecture where the model holds data and rules, the view draws the screen, and a view model exposes state and actions the view binds to. The view updates when that state changes.
**Usage:** "Keep the formatting in the view model so we can test it without a screen."
**Related:** observer pattern, service layer, repository pattern
**Plain:** A way of keeping what you see separate from the information and rules behind it, with a link that keeps both in step.
**Simple:** A car's dashboard shows speed taken from sensors: the dial is the view, and something in between turns signals into readable numbers.

### Gang of Four (GoF)
**Meaning:** The nickname for the four authors of the 1994 book Design Patterns, which catalogued 23 object-oriented patterns such as factory method, observer and strategy. The names it established are still common developer vocabulary.
**Usage:** "That's just the GoF strategy pattern with a lambda instead of a class."
**Related:** strategy pattern, observer pattern, factory pattern, singleton pattern
**Plain:** Four writers whose well-known book named many standard solutions to recurring programming problems.
**Simple:** Like a famous knitting book that gave common stitches names, so knitters can simply say the name to each other.

### fluent interface (method chaining)
**Meaning:** An API style where each method returns an object that accepts the next call, so code reads like a sentence. Common in query builders and test assertions, though long chains can be harder to debug.
**Usage:** "The query builder is fluent: select, where, order by, all in one chain."
**Related:** builder pattern, database query, undefined is not a function
**Plain:** A way of writing several instructions in one flowing line, each building on the one before.
**Simple:** "Take the bread, add cheese, toast it, serve" said in one breath.
