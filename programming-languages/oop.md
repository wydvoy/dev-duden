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
