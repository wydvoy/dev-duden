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
