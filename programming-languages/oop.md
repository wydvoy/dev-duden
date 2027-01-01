# Object-Oriented Programming

Terms for classes, objects, inheritance and other OOP concepts.

### abstract class
**Meaning:** A class that cannot be instantiated directly and may declare abstract methods without implementations that subclasses must provide. It shares common state and behavior among related subclasses, unlike a pure interface.
**Usage:** "Make Shape an abstract class with an abstract area method; each subclass implements it."
**Related:** interface, inheritance, base class and derived class, method overriding
**Plain:** A general template that can't be used on its own; it only exists so more specific versions can be built from it and fill in the missing parts.
**Simple:** "Vehicle" is a category, not something you can buy; you buy a car or a bike, which fill in the details.

### access modifier (visibility modifier, public / private / protected)
**Meaning:** A keyword that controls where a class member can be accessed: public from anywhere, private only within the class, protected also in subclasses, plus language-specific levels such as internal or package-private. It enforces encapsulation.
**Usage:** "Make that field private and add a getter; nothing outside should mutate it."
**Related:** encapsulation, class, field, interface
**Plain:** A label in code that decides who may see or use a part of a program: everyone, only that part itself, or parts built from it.
**Simple:** In a shop, the sales floor is public, the stockroom is staff only, and the safe is manager only.

### base class and derived class (superclass, subclass, parent class, child class)
**Meaning:** In inheritance, the base class (superclass) is the class being extended, and the derived class (subclass) inherits its members and can add or override them. A derived object can usually be used wherever the base type is expected.
**Usage:** "Move the shared retry logic up into the base class so every client subclass gets it."
**Related:** inheritance, method overriding, abstract class, polymorphism
**Plain:** A parent definition and a child definition: the child automatically gets everything the parent has and can add or change some of it.
**Simple:** "Dog" is a child of "Animal": it gets eating and sleeping for free and adds barking.

### class
**Meaning:** A definition, in object-oriented languages, that describes the fields (data) and methods (behavior) shared by a kind of object. Objects are created as instances of a class, and classes can inherit from other classes.
**Usage:** "Pull those helper functions into a class that owns the connection state."
**Related:** object (instance), method, field, inheritance
**Plain:** A description or template that says what data a kind of thing has and what it can do. Actual things are then made from that template.
**Simple:** A cookie cutter is the class; each cookie you cut out is an object made from it.

### dynamic dispatch (late binding, runtime dispatch)
**Meaning:** Selecting which implementation of a method to call at runtime based on the actual type of the receiving object, typically via a vtable lookup. It enables polymorphism but can block inlining compared with static dispatch.
**Usage:** "That call goes through dynamic dispatch, so the profiler shows the vtable indirection in the hot loop."
**Related:** virtual method, polymorphism, vtable, method overriding
**Plain:** Deciding which version of an action to run only while the program is running, based on what kind of thing it is acting on.
**Simple:** You say "speak" to a pet; the dog barks and the cat meows, decided by who hears it, not by you.

### encapsulation (information hiding)
**Meaning:** Bundling data with the operations on it and hiding internal state behind a public interface, so other code cannot depend on or corrupt implementation details. It lets internals change without breaking callers.
**Usage:** "Good encapsulation means we can swap the cache implementation without touching any caller."
**Related:** access modifier, abstraction, interface, coupling
**Plain:** Keeping the inner workings of a part of a program hidden, and letting others use it only through a few approved controls.
**Simple:** You drive with pedals and a wheel; the engine is under the hood, and you don't need to touch it.

### field (member variable, instance variable, attribute)
**Meaning:** A named piece of data stored in each object or struct, defined by its class or type. Instance fields hold per-object state; static fields are shared across all instances.
**Usage:** "Add a createdAt field to the Order class and set it in the constructor."
**Related:** class, struct, property, static member
**Plain:** One labeled piece of information that each object carries, such as a person's name or a car's color.
**Simple:** On a library card, "name" and "card number" are fields; each card fills them with its own values.

### inheritance (class inheritance)
**Meaning:** An object-oriented mechanism where a class derives from another class and automatically gains its fields and methods, adding or overriding behavior. It models "is-a" relationships but deep hierarchies create tight coupling.
**Usage:** "Don't use inheritance just to share two helper methods; composition is simpler here."
**Related:** base class and derived class, composition over inheritance, polymorphism, method overriding
**Plain:** A way for one kind of thing in code to automatically get the features of another, more general kind, then add its own.
**Simple:** An electric car inherits wheels, seats and steering from "car" and only adds a battery.

### method (member function)
**Meaning:** A function defined as part of a class or type and called on an object, with access to that object's data through a receiver such as this or self. Static methods belong to the class instead.
**Usage:** "Add a validate method on the Order class instead of a free function."
**Related:** function, class, this / self, static member
**Plain:** An action that belongs to a particular kind of object, like "send" for an email or "open" for a door.
**Simple:** A TV remote's power button is a method: an action built into that specific device.

### method overriding (override)
**Meaning:** A subclass providing its own implementation of a method already defined in its superclass, with the same signature, so calls through the base type run the subclass version. Many languages use an override keyword or annotation to check it.
**Usage:** "Mark it with override so the compiler catches it if the base signature changes."
**Related:** virtual method, dynamic dispatch, inheritance, base class and derived class
**Plain:** When a more specific kind of thing replaces an inherited action with its own version of that action.
**Simple:** All birds inherit "move by flying", but penguins override it with "move by swimming".

### object (instance)
**Meaning:** A concrete value created from a class or type at runtime, holding its own field values and responding to its methods. Each object has an identity separate from other objects with equal data.
**Usage:** "We create a new client object per request, which is why the connection pool is exhausted."
**Related:** class, field, method, constructor
**Plain:** One actual thing made from a template in a program, with its own data, such as one specific customer or order.
**Simple:** "Car" is the design; your blue car with its own plate number is one object.

### object-oriented programming (OOP)
**Meaning:** A programming paradigm that organizes code around objects combining state and behavior, using classes, encapsulation, inheritance and polymorphism. Languages such as Java, C# and C++ are built around it.
**Usage:** "The old code is heavy OOP with deep hierarchies; we're moving to plain data and functions."
**Related:** class, encapsulation, polymorphism, functional programming
**Plain:** A style of programming where the program is built from "objects" that each hold their own information and know how to act on it.
**Simple:** A restaurant where each worker owns one job and its tools: the chef cooks, the waiter serves, the cashier bills.

### polymorphism (subtype polymorphism)
**Meaning:** The ability to use values of different types through one common interface, where each type supplies its own behavior. In object-oriented code it usually means calling an overridden method through a base-type reference.
**Usage:** "Thanks to polymorphism, the exporter just calls render on every shape, whatever its type."
**Related:** dynamic dispatch, interface, method overriding, parametric polymorphism
**Plain:** Treating different kinds of things the same way through one shared command, while each kind does it in its own way.
**Simple:** "Play" works on a CD player, a phone and a radio; each produces music in its own way.

### static member (static method, static field)
**Meaning:** A field or method that belongs to the class itself rather than to any instance, so it is accessed without creating an object and shared by all instances. Static methods have no this or self.
**Usage:** "Make the parser a static method; it doesn't touch any instance state."
**Related:** class, method, field, singleton
**Plain:** A piece of data or action that belongs to the whole kind of thing, not to any one example of it, so all share it.
**Simple:** A school's opening hours belong to the school, not to any single student.

### this / self (receiver)
**Meaning:** The implicit reference inside a method to the object the method was called on, named this in Java, C++, C# and JavaScript, and self in Python, Rust and Swift. It is how a method reaches its own object's fields.
**Usage:** "Inside the callback this is undefined; use an arrow function or bind it."
**Related:** method, object (instance), closure, field
**Plain:** A special word that, inside an object's action, means "me", the specific object doing the action.
**Simple:** Like saying "my locker" at school: the word stays the same, but whose locker depends on who says it.

### virtual method (virtual function)
**Meaning:** A method that derived classes can override and that is resolved at runtime by the object's actual type, usually through a vtable. Java methods are virtual by default, while C++ and C# methods must be declared virtual.
**Usage:** "The destructor must be virtual or deleting through a base pointer leaks the derived part."
**Related:** dynamic dispatch, method overriding, vtable, abstract class
**Plain:** An action that child versions of a thing are allowed to replace, where the program picks the right version while running.
**Simple:** A generic "start" button that runs a different startup routine depending on which machine is plugged in.

### abstract method (pure virtual function)
**Meaning:** A method declared in a base class or interface without an implementation, which concrete subclasses must override. A class containing one cannot be instantiated directly; in C++ it is written as a pure virtual function with = 0.
**Usage:** "Make render() an abstract method so every new widget is forced to implement it."
**Related:** abstract class, interface (public interface, contract), virtual method (virtual function), method overriding (override)
**Plain:** A step a parent design names but leaves blank, so every specific version must fill it in itself.
**Simple:** A job form says 'describe your experience' but leaves the box empty; each applicant must fill it in before it counts.

### copy constructor and copy assignment
**Meaning:** Special member functions that define how an object is created as a copy of another (copy constructor) or overwritten by one (copy assignment operator). In C++ the defaults copy member by member, which is wrong for classes owning raw resources.
**Usage:** "The default copy constructor just copied the pointer, so both objects freed the same buffer."
**Related:** rule of three / five / zero, deep copy, move semantics (move), copy-and-swap idiom
**Plain:** The instructions a program follows when it makes a duplicate of an object, deciding what exactly gets copied.
**Simple:** Photocopying a house key list copies the paper, not the keys; a proper copy rule decides whether to cut new keys too.

### data class (record class)
**Meaning:** A class whose main purpose is holding data, for which the language generates the constructor, equality, hashing and string form automatically, often immutable. Examples are Kotlin data classes, Java records, C# records and Python dataclasses.
**Usage:** "Make the DTO a record so equality and toString come for free."
**Related:** value object, mutable vs immutable (mutability), equals and hashCode contract, struct (structure, record type)
**Plain:** A simple container for a few related pieces of information, where the language writes the routine parts, like comparing two of them, for you.
**Simple:** A pre-printed address label: you just fill in name, street and city, and the format is already done.

### getter and setter (accessor and mutator)
**Meaning:** Methods that read (getter) or write (setter) an object's field instead of exposing it directly. They allow validation, lazy computation or change notification while keeping the internal representation private.
**Usage:** "Add validation in the setter so the age can never go negative."
**Related:** encapsulation (information hiding), property (computed property), mutable vs immutable (mutability), data class (record class)
**Plain:** Small helper steps for reading or changing a stored value, so the object can check or control every change.
**Simple:** A bank teller handles your deposit and withdrawal instead of letting you reach into the vault, checking each request first.

### multiple inheritance (diamond problem)
**Meaning:** A class inheriting from more than one base class. It enables combining behaviors but causes the diamond problem: when two bases share an ancestor, it is ambiguous which inherited member or which copy of the ancestor applies.
**Usage:** "Avoid multiple inheritance here; the diamond problem made the override order impossible to follow."
**Related:** method resolution order (MRO, C3 linearization), mixin (mixin), virtual inheritance, composition over inheritance
**Plain:** A design where one kind of object takes traits from two or more parent kinds at once, which can be confusing when both parents disagree.
**Simple:** A child told by two parents, who learned from the same grandparent, to do a chore two different ways: whose rule wins?

### property (computed property)
**Meaning:** A class member that looks like a field to callers but runs getter and setter code when read or assigned. Languages such as C#, Swift, Kotlin and Python support them, letting a plain field later gain logic without changing callers.
**Usage:** "Make fullName a computed property so it always reflects the current first and last name."
**Related:** getter and setter (accessor and mutator), encapsulation (information hiding), lazy initialization, field (member variable, instance variable, attribute)
**Plain:** Something on an object that looks like a simple stored value but is actually worked out, or checked, every time you use it.
**Simple:** A car's fuel gauge looks like a fixed number but is measured fresh each time you glance at it.

### prototype-based inheritance (prototype chain)
**Meaning:** An inheritance model where objects inherit directly from other objects: a missing property is looked up on the object's prototype, then that prototype's prototype, and so on. JavaScript works this way; its class syntax is built on top of prototypes.
**Usage:** "The method isn't on the instance; it's found further up the prototype chain."
**Related:** JavaScript (JS, ECMAScript), inheritance (class inheritance), Prototype pollution, delegation
**Plain:** Objects learn behavior by copying from, or deferring to, another existing object, which may in turn defer to another.
**Simple:** If you don't know a word, you ask your parent, who asks their parent, until someone in the family knows it.

### static dispatch (early binding)
**Meaning:** Choosing which function implementation to call at compile time, based on the static types involved. It allows inlining and avoids indirect calls, unlike dynamic dispatch through vtables; generics in Rust and C++ templates use it by default.
**Usage:** "Use generics instead of a trait object so it's static dispatch and the call gets inlined."
**Related:** dynamic dispatch (late binding, runtime dispatch), vtable (virtual method table), monomorphization, inlining
**Plain:** The program decides which exact piece of code to run before it starts, rather than while it runs, which makes calls faster.
**Simple:** Booking a fixed train seat in advance instead of choosing a seat when you board.

### super (base class call)
**Meaning:** A keyword that refers to the parent class, used to call its constructor or an overridden method from a subclass. Examples are super() in Java, Python and JavaScript, and base in C#.
**Usage:** "Call super().__init__() first or the parent's fields never get set up."
**Related:** base class and derived class (superclass, subclass, parent class, child class), method overriding (override), constructor, method resolution order (MRO, C3 linearization)
**Plain:** A way for a specialized version of something to use the original version's behavior before or after adding its own.
**Simple:** A chef following a family recipe, then adding their own twist on top of what grandma's version already does.

### equals and hashCode contract
**Meaning:** The rule that objects which compare equal must return the same hash code, and that both methods must stay consistent over the object's life. Breaking it makes hash maps and sets lose or duplicate entries.
**Usage:** "You overrode equals but not hashCode, so the set treats identical users as different."
**Related:** hash table, data class (record class), value object, hash function
**Plain:** If two things count as the same, they must also get the same filing label, or lookup systems can't find them.
**Simple:** Two copies of the same book must be shelved under the same number, or the library will think one is missing.

### nested class (inner class, anonymous class)
**Meaning:** A class defined inside another class, or inline without a name. In Java an inner class holds a reference to its outer instance, while static nested classes do not; anonymous classes are one-off implementations often used for callbacks.
**Usage:** "Make it a static nested class; the inner class was keeping the whole activity alive."
**Related:** closure, lambda (anonymous function, arrow function), encapsulation (information hiding), memory leak
**Plain:** A class written inside another one because it is only useful there, sometimes without even giving it a name.
**Simple:** A small pocket sewn inside a jacket, made only for that jacket and useless on its own.

### method resolution order (MRO, C3 linearization)
**Meaning:** The order in which a language searches a class and its base classes to find a method or attribute. Python computes it with C3 linearization, giving a consistent order even with multiple inheritance.
**Usage:** "Check the MRO; the mixin listed first wins, so its save() runs before the base class's."
**Related:** multiple inheritance (diamond problem), super (base class call), mixin (mixin), method overriding (override)
**Plain:** The fixed order a program follows to decide which parent's version of a behavior to use when several could apply.
**Simple:** A queue of relatives to ask for advice, always asked in the same order, so the answer is predictable.

### multiple dispatch (multimethods)
**Meaning:** Selecting which function implementation runs based on the runtime types of all its arguments, not just the receiver object. It is central to Julia and Common Lisp's CLOS and avoids double-dispatch workarounds like the visitor pattern.
**Usage:** "With multiple dispatch, collide(ship, asteroid) and collide(asteroid, asteroid) are just separate methods."
**Related:** dynamic dispatch (late binding, runtime dispatch), function overloading, visitor pattern (visitor pattern), Julia
**Plain:** The program picks which version of an action to run by looking at the kinds of all the things involved, not just one.
**Simple:** How you greet someone depends on both who you are and who they are: a child greeting a grandparent differs from two friends.

### object lifecycle
**Meaning:** The stages an object goes through: memory allocation, construction and initialization, use, then cleanup by a destructor, finalizer or dispose call, and deallocation. Managing it correctly prevents leaks, use-after-free and half-initialized objects.
**Usage:** "Release the file handle in the destructor so it's tied to the object lifecycle."
**Related:** constructor, finalizer / destructor, RAII (Resource Acquisition Is Initialization), garbage collection (GC)
**Plain:** The life story of a piece of program data: it is created, set up, used, cleaned up and finally removed.
**Simple:** Renting a flat: you sign in, move furniture in, live there, clean up and hand back the keys.

### rule of three / five / zero
**Meaning:** C++ guidelines: if a class defines a destructor, copy constructor or copy assignment, it likely needs all three; with move semantics, five. The rule of zero says prefer members like smart pointers so none need writing.
**Usage:** "Follow the rule of zero: hold the buffer in a vector and delete the custom destructor."
**Related:** copy constructor and copy assignment, move semantics (move), RAII (Resource Acquisition Is Initialization), smart pointer (smart pointer)
**Plain:** A C++ rule of thumb: the special cleanup and copying steps of an object come as a set, so write all or, ideally, none.
**Simple:** If you change a lock, you must also update every spare key; better yet, use a lock that manages its own keys.

### sealed class (final class)
**Meaning:** A class that cannot be subclassed (final in Java, sealed in C#) or, in Kotlin, Java and Scala sealed hierarchies, can only be subclassed by a known, fixed set of types. A closed set lets the compiler check that matches are exhaustive.
**Usage:** "Make Result a sealed class so the compiler complains if a when branch misses a case."
**Related:** algebraic data types (ADT), structural pattern matching (match expression), exhaustiveness checking, inheritance (class inheritance)
**Plain:** A type that is locked against new variations, or allows only a fixed list of them, so the program knows every possible case.
**Simple:** A menu with exactly three set meals: the kitchen knows every order it could possibly receive.

### constructor
**Meaning:** A special method or function that sets up a new object so it starts in a valid state. It receives the initial values, and failing there usually means the object isn't created at all.
**Usage:** "Validate the email in the constructor, then nobody can create a broken user."
**Related:** instantiation (new keyword), destructor, constructor chaining, factory method
**Plain:** The instructions that run when a new object is made, to fill in its starting details.
**Simple:** The assembly step at a factory: a bike leaves only after wheels and brakes are fitted.

### instantiation (new keyword)
**Meaning:** Creating a concrete object from a class, which reserves memory and runs the constructor. Java, C# and JavaScript write new, while Python just calls the class.
**Usage:** "You're instantiating a new client on every request, create one and reuse it."
**Related:** constructor, class, object, dependency injection
**Plain:** Making an actual thing from a blueprint in the code.
**Simple:** Using one cookie cutter to press out a real cookie.

### composition over inheritance
**Meaning:** A design guideline to build behavior by combining objects that each do one thing, instead of extending ever deeper class hierarchies. Parts can be swapped and tested separately, at the cost of some forwarding code.
**Usage:** "Give the report a formatter object instead of three subclasses, composition over inheritance."
**Related:** delegation, inheritance, interface, strategy pattern
**Plain:** Build things out of parts you can exchange, rather than from a long chain of parent and child types.
**Simple:** A drill with swappable bits beats owning a separate drill for every kind of hole.

### association, aggregation and composition
**Meaning:** Terms for how objects relate. Association means one knows another, aggregation is a loose whole-part link where parts live on, and composition means the whole owns its parts and they end with it.
**Usage:** "An order owns its line items, that's composition, but it only references the customer."
**Related:** class diagram (UML class diagram), object lifetime, ownership, composition over inheritance
**Plain:** Three strengths of connection between objects: just knowing each other, loosely belonging together, or being inseparable parts.
**Simple:** You know your neighbor, a team has players who can leave, and a house has rooms that go when it's demolished.

### delegation
**Meaning:** An object handling a request by passing it to a helper object that does the work. It reuses behavior without inheritance, and Kotlin offers language support for it with the by keyword.
**Usage:** "The class just delegates caching to a separate object."
**Related:** composition over inheritance, proxy pattern, decorator pattern, interface
**Plain:** One object asks another to do part of its job.
**Simple:** A manager accepts your request and hands it to the colleague who handles that sort of thing.

### SOLID principles
**Meaning:** Five object-oriented design guidelines: single responsibility, open-closed, Liskov substitution, interface segregation and dependency inversion. They aim at code that is easier to change, and applying them mechanically can add needless layers.
**Usage:** "SOLID is a good review checklist, not a reason to add five interfaces to a script."
**Related:** single responsibility principle (SRP), open-closed principle (OCP), Liskov substitution principle, dependency inversion principle (DIP)
**Plain:** Five rules of thumb for organizing code so that later changes don't break everything.
**Simple:** Like basic kitchen habits that keep cooking manageable: helpful guidance, not laws of physics.

### single responsibility principle (SRP)
**Meaning:** The guideline that a class or module should have one reason to change, meaning it serves one concern or group of stakeholders. It doesn't mean one method per class.
**Usage:** "This class formats invoices and sends mail, split it up."
**Related:** SOLID principles, coupling and cohesion, god object, separation of concerns
**Plain:** Each part of a program should be in charge of one thing.
**Simple:** The person who bakes the bread shouldn't also do the accounts, or every tax change disturbs the baking.

### open-closed principle (OCP)
**Meaning:** The guideline that code should be open for extension but closed for modification: new behavior is added through new implementations or plugins instead of editing working code.
**Usage:** "Add a new payment class rather than another branch in the big switch."
**Related:** SOLID principles, polymorphism, strategy pattern, plugin architecture
**Plain:** You should be able to add features without rewriting what already works.
**Simple:** A power strip lets you plug in a new device without rewiring the wall.

### interface segregation principle (ISP)
**Meaning:** The guideline that clients shouldn't be forced to depend on methods they don't use, so several small, focused interfaces are better than one large one.
**Usage:** "The read-only report shouldn't have to implement delete, split the interface."
**Related:** SOLID principles, interface, coupling and cohesion, role interface
**Plain:** Don't make a part of a program promise abilities it doesn't need or have.
**Simple:** A job ad for a driver shouldn't also require cooking and plumbing.

### dependency inversion principle (DIP)
**Meaning:** The guideline that high-level code shouldn't depend on low-level details. Both depend on abstractions, such as an interface that the business logic defines and a database class implements.
**Usage:** "The service should depend on a repository interface, not on the concrete database client."
**Related:** SOLID principles, dependency injection, inversion of control (IoC), interface
**Plain:** The important logic states what it needs, and the technical parts adapt to that.
**Simple:** A lamp fits a standard socket, so it doesn't care which power station is behind the wall.

### inversion of control (IoC)
**Meaning:** A design where a framework or container controls the flow and calls your code, instead of your code calling everything itself. Event handlers, lifecycle hooks and dependency injection are common forms.
**Usage:** "You don't call that method, the framework does, that's inversion of control."
**Related:** dependency injection, callback, framework, dependency inversion principle (DIP)
**Plain:** You write the pieces, and a larger system decides when to use them.
**Simple:** An actor doesn't run the show: the director calls them on stage when it's their turn.

### coupling and cohesion
**Meaning:** Coupling is how much one module depends on another's details. Cohesion is how strongly the things inside one module belong together. Good designs aim for low coupling and high cohesion.
**Usage:** "Every change touches both files, they're way too tightly coupled."
**Related:** modularity, encapsulation, single responsibility principle (SRP), Law of Demeter (principle of least knowledge)
**Plain:** Parts of a program should stick together inside and depend little on each other.
**Simple:** A sewing kit keeps related things in one box, and using it doesn't require rearranging the toolbox.

### Law of Demeter (principle of least knowledge)
**Meaning:** A guideline that a method should talk only to its own object, its parameters, objects it creates and its direct parts, not reach through them. Long chains of getters are a typical warning sign.
**Usage:** "Don't call order.customer.address.city here, ask the order for the shipping city."
**Related:** coupling and cohesion, encapsulation, method chaining
**Plain:** A piece of code should deal with its close neighbors and not dig through them to reach strangers.
**Simple:** Ask the shop assistant for a receipt. Don't reach into their pocket for the printer key.

### tell, don't ask
**Meaning:** A design guideline to ask an object to do something, instead of reading its data, deciding outside and writing it back. It keeps rules next to the data they protect.
**Usage:** "Call account.withdraw and let it check the balance itself, tell, don't ask."
**Related:** encapsulation, anemic domain model, Law of Demeter (principle of least knowledge), invariant
**Plain:** Give an object the job rather than pulling out its information and doing the job for it.
**Simple:** Ask the barista for a coffee instead of asking how much milk there is and making it yourself.

### god object
**Meaning:** A class that holds too much data and responsibility, so much of the program depends on it. It is hard to test and change, and is usually split step by step into focused classes.
**Usage:** "The manager class is a god object, every new feature lands in it."
**Related:** single responsibility principle (SRP), coupling and cohesion, refactoring, code smell
**Plain:** One part of a program that tries to know and do nearly everything.
**Simple:** The one colleague who holds every key and password: nothing moves when they're away.

### anemic domain model
**Meaning:** A design where business objects are little more than fields with getters and setters, while the rules live in separate service classes. Critics call it an anti-pattern because objects can't protect their own invariants.
**Usage:** "Any service can set the order to shipped, that's the anemic domain model biting us."
**Related:** domain-driven design, data transfer object (DTO), invariant
**Plain:** Objects that only store information and leave all the thinking to other code.
**Simple:** A filing cabinet that accepts any paper, leaving every check to whoever opens it.

### value object
**Meaning:** A small object defined only by its values, such as a money amount or date range, with no identity of its own. It is normally immutable and two with equal contents count as equal.
**Usage:** "Make Money a value object, so nobody adds euros to a bare number."
**Related:** immutable object, equality vs identity, domain-driven design, record type
**Plain:** An object that matters only for what it contains, not for which particular copy it is.
**Simple:** Any ten-euro note pays the same: you care about the amount, not the serial number.

### immutable object
**Meaning:** An object whose state can't change after construction. Changes produce a new object, which makes sharing between callers and threads safe and lets it serve as a stable dictionary key.
**Usage:** "The config is immutable, create a copy with the new timeout instead."
**Related:** immutability, value object, record type, thread safety
**Plain:** Once made, the object stays exactly as it is.
**Simple:** A printed photo: you can't edit it, only take a new one.

### plain old object (POJO, POCO)
**Meaning:** An ordinary class that doesn't have to extend or implement anything from a framework. The terms POJO in Java and POCO in .NET stress that the class stays independent and easy to test.
**Usage:** "Keep the entities as plain objects, no framework base class."
**Related:** data transfer object (DTO), value object, framework, coupling and cohesion
**Plain:** A simple, ordinary object with no special ties to any toolkit.
**Simple:** A plain backpack that works on any trip, unlike a bag that only clips onto one bike model.

### data transfer object (DTO)
**Meaning:** An object that only carries data across a boundary, such as between an API and its client, without business logic. It lets the external format differ from internal domain objects.
**Usage:** "Don't return the entity directly, map it to a DTO so the password hash stays inside."
**Related:** serialization, mapping, value object, anemic domain model
**Plain:** A simple container used to pass information from one part of a system to another.
**Simple:** A lunch box packed with just what the other person needs, not your whole fridge.

### fragile base class problem
**Meaning:** A change in a parent class that looks harmless but breaks subclasses, because they depend on how it works internally, for example which of its methods call each other.
**Usage:** "The base now calls add from addAll, and our subclass counts everything twice."
**Related:** inheritance, composition over inheritance, method overriding, encapsulation
**Plain:** Changing a shared parent can break the types built on top of it without anyone noticing at first.
**Simple:** Alter the base of a wedding cake and the tiers stacked on it by someone else start to lean.

### abstract class vs interface
**Meaning:** An abstract class can't be instantiated and may hold state and shared code, and a class usually extends only one. An interface mainly states what a type can do, and a class can implement several, some languages allowing default methods.
**Usage:** "Use an interface here, these classes share a promise but no code."
**Related:** interface, inheritance, multiple inheritance, default method
**Plain:** One is a half-built parent that shares code, the other is a list of abilities a type agrees to offer.
**Simple:** A partly furnished apartment you move into, versus a checklist any home must meet.

### constructor chaining
**Meaning:** One constructor calling another in the same class or in the parent class, so setup logic lives in one place. In Java and C# the parent part is initialized before the child's own body runs.
**Usage:** "Let the short constructor chain to the full one with default values."
**Related:** constructor, inheritance, default argument, initialization
**Plain:** One setup routine hands over to another instead of repeating the same steps.
**Simple:** A simple order is filled in with the usual choices and then passed to the standard order process.

### class diagram (UML class diagram)
**Meaning:** A UML drawing showing classes with their fields and methods, and relations such as inheritance and composition as lines with different arrowheads. Teams use it to discuss or document a design.
**Usage:** "Sketch a quick class diagram before we argue about who owns the session."
**Related:** UML, inheritance, design document
**Plain:** A chart of the kinds of objects in a program and how they are connected.
**Simple:** An organization chart, but for the building blocks of the code instead of staff.

### covariant return type
**Meaning:** An overriding method declaring a more specific return type than the parent method, which Java and C++ allow. Callers who use the subclass get the precise type without casting.
**Usage:** "With a covariant return type, Dog.reproduce can promise a Dog, so the cast goes away."
**Related:** method overriding, polymorphism, variance, Liskov substitution principle
**Plain:** A child version of a method may promise a narrower kind of result than the parent promised.
**Simple:** A shop promises "fruit". Its apple stand, a branch of that shop, can promise "apples".

### open class (class reopening)
**Meaning:** A class that can be reopened after its definition to add or replace methods, as in Ruby, where this works even for built-in classes such as String. The change affects the whole program, including objects that already exist.
**Usage:** "Someone reopened String and changed a method, and now a library behaves strangely."
**Related:** monkey patching, extension method, mixin, refinement
**Plain:** Some languages let you add new abilities to a type that already exists, even one that came with the language. Everyone using that type then sees the change.
**Simple:** Writing an extra rule into the shared office handbook. From then on it applies to everyone, including people who never asked for it.

### slots and signals
**Meaning:** A notification mechanism, best known from Qt, where an object emits a signal when something happens and any slot connected to it gets called. Sender and receiver are connected while the program runs and don't need to know each other's class.
**Usage:** "Connect the button's clicked signal to the save slot, so the button doesn't need to know about the document."
**Related:** observer pattern, event handler, callback, publish-subscribe
**Plain:** One part of a program announces that something happened, and other parts that signed up react. The announcer doesn't need to know who is listening.
**Simple:** A doorbell doesn't know who is home. It just rings, and whoever was wired to hear it comes to the door.
