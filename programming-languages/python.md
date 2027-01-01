# Python

Everyday Python features, idioms and runtime behaviour.

### CPython
**Meaning:** The reference implementation of Python, written in C, which compiles source to bytecode and runs it in an interpreter with reference counting and a cycle collector. It is what most people mean by Python; alternatives such as PyPy trade C extension compatibility for JIT speed.
**Usage:** "That trick relies on CPython freeing objects immediately, so close the file explicitly."
**Related:** Python, bytecode, reference counting, PyPy
**Plain:** The standard program that runs Python code. Other versions exist, but this is the one most people use.
**Simple:** The original recipe that every other bakery's version gets compared with.

### PyPy
**Meaning:** An alternative Python implementation with a tracing JIT compiler, which can run long-lived pure Python code much faster than CPython. Start-up and warm-up take longer, and packages built on the CPython C API may run slower or not at all.
**Usage:** "The simulation is pure Python, so try PyPy before rewriting it in Rust."
**Related:** CPython, tracing JIT, JIT warmup, Python
**Plain:** A different program for running Python code that speeds itself up as it goes.
**Simple:** A runner who starts slowly but overtakes everyone once the muscles are warm.

### free-threaded Python (no-GIL Python)
**Meaning:** A CPython build without the global interpreter lock, so threads can execute Python code in parallel on several cores. It was experimental in 3.13 and became officially supported in 3.14, still as a separate build; code that quietly relied on the lock may now need its own locking.
**Usage:** "On free-threaded Python the worker threads finally scale, but our shared cache needed a real lock."
**Related:** GIL, CPython, data race, thread pool
**Plain:** A version of Python that can truly do several things at once instead of taking turns.
**Simple:** Removing the talking stick from a meeting: more gets said at once, but people must learn not to interrupt.

### subinterpreters (concurrent.interpreters)
**Meaning:** Several isolated Python interpreters inside one process, each with its own modules and, since 3.12, optionally its own global interpreter lock. They allow parallel work with less overhead than separate processes, but objects are mostly copied or passed through queues rather than shared.
**Usage:** "Run the plugins in subinterpreters so they get parallelism without a full process each."
**Related:** GIL, multiprocessing, actor model, CPython
**Plain:** Several separate copies of Python run inside one program without getting in each other's way.
**Simple:** Flats in one building: shared walls and heating, but every tenant has their own kitchen.

### multiprocessing (Python multiprocessing)
**Meaning:** A standard library module that runs Python code in separate processes, so CPU-bound work can use several cores despite the global interpreter lock. Arguments and results are pickled between processes, so shipping large objects can cost more than the parallelism saves.
**Usage:** "Use multiprocessing for the image resizing, but pass file paths instead of the decoded images."
**Related:** GIL, pickle, thread pool, subinterpreters
**Plain:** A way for Python to use several processor cores by starting several copies of the program.
**Simple:** Hiring four cooks with four separate kitchens: faster, but ingredients must be driven between them.

### asyncio
**Meaning:** Python's standard library for asynchronous I/O, which runs coroutines on a single-threaded event loop. It suits many concurrent network operations; calling a blocking function inside a coroutine stalls everything else on the loop.
**Usage:** "Don't call the sync database driver from asyncio code, or every other request waits for it."
**Related:** async/await, coroutine, event loop starvation, structured concurrency
**Plain:** A part of Python for handling many waiting tasks at once, such as thousands of open connections.
**Simple:** A waiter who takes other orders while the kitchen cooks, instead of standing at the stove.

### walrus operator (:=, assignment expression)
**Meaning:** Python's := operator, added in 3.8, which assigns a value to a name inside a larger expression. It avoids computing something twice in a condition, loop or comprehension.
**Usage:** "Use the walrus operator here so the regex match runs once and is still available in the if body."
**Related:** expression vs statement, variable, list comprehension, Python
**Plain:** A Python symbol that saves a result and uses it in the same step.
**Simple:** Writing down the total while you say it aloud, so you don't have to add it up again.

### generator expression (Python genexp)
**Meaning:** A comprehension in parentheses that yields items one at a time instead of building the whole list in memory. It can be consumed only once, so iterating it a second time yields nothing.
**Usage:** "Pass a generator expression to sum, because building the whole list just to add it up wastes memory."
**Related:** generator, list comprehension, lazy evaluation, iterable
**Plain:** A short way to produce values one by one, only when they are asked for.
**Simple:** A ticket dispenser: it prints the next number when you pull, not the whole roll in advance.

### `*args` and `**kwargs` (variadic arguments in Python)
**Meaning:** Parameter forms that collect extra positional arguments into a tuple and extra keyword arguments into a dictionary; the same symbols unpack them in a call. They are common in decorators and wrappers, but they hide the real parameters from readers and tools.
**Usage:** "The wrapper takes `*args` and `**kwargs` and forwards them, so it works for any endpoint function."
**Related:** variadic function, named arguments, spread operator, decorator
**Plain:** A way for a piece of Python code to accept any number of inputs, with or without names.
**Simple:** A travel bag with one pouch for loose items and one for labelled ones.

### `__slots__` (Python slots)
**Meaning:** A Python class attribute that declares a fixed set of instance attributes, so objects need no per-instance dictionary. It cuts memory use when there are millions of small objects, but assigning an undeclared attribute raises an error.
**Usage:** "Adding `__slots__` to the Point class nearly halved memory use, since we create millions of them."
**Related:** field, data class, magic methods, data alignment
**Plain:** A Python setting that fixes which details an object can store, so each one takes less memory.
**Simple:** A cutlery tray with fixed compartments: compact, but there's no place for a whisk.

### descriptor (Python descriptor protocol)
**Meaning:** An object that defines `__get__`, `__set__` or `__delete__` and thereby controls what happens when it is accessed as a class attribute. Descriptors are the mechanism behind properties, bound methods, classmethod and many ORM fields.
**Usage:** "The ORM column is a descriptor, so reading user.name triggers our conversion code."
**Related:** property, magic methods, metaclass, getter and setter
**Plain:** A Python object that steps in whenever a certain detail of another object is read or changed.
**Simple:** A receptionist at one particular door: everyone going in or out passes them.

### typing.Protocol (Python protocol class)
**Meaning:** A way to declare an interface in Python that classes satisfy by having the right methods, without inheriting from it. Static type checkers verify the match, which makes it a typed form of duck typing.
**Usage:** "Accept a typing.Protocol with a read method, so tests can pass any fake file object."
**Related:** structural typing, duck typing, abstract class, mypy and Pyright
**Plain:** A description of what an object must be able to do. Anything that can do it is accepted, whatever its name.
**Simple:** A job ad asking for a driving licence, not for a particular driving school.

### Pydantic
**Meaning:** A Python library that validates and converts data at runtime using type annotations on model classes. Its core is written in Rust and it underpins FastAPI; by default it coerces compatible values, such as the string "5" to the number 5, unless strict mode is on.
**Usage:** "Turn on strict mode in the Pydantic model, because it's quietly accepting strings for the quantity."
**Related:** data class, type annotation, JSON schema, Zod
**Plain:** A Python tool that checks incoming data against a description and reports what does not fit.
**Simple:** A border officer comparing every passport with the entry rules before letting anyone through.

### pickle
**Meaning:** Python's built-in format for serializing objects to bytes and back. Loading a pickle can execute arbitrary code, so it must never be used on untrusted data, and files may stop loading when the classes change.
**Usage:** "Don't accept pickle uploads from users; switch the export to JSON."
**Related:** multiprocessing, deserialization, JSON, safetensors
**Plain:** A way for Python to save its objects to a file and load them again. Files from strangers are dangerous to open.
**Simple:** A flat-pack box that assembles itself when opened: convenient, unless a stranger packed it.

### template string literal (t-string)
**Meaning:** A Python string literal with the t prefix, added in 3.14, that evaluates to a Template object holding the text parts and interpolated values separately. Libraries can then escape or process the values, for example for HTML or SQL, instead of receiving a finished string like an f-string gives.
**Usage:** "Make the query helper accept only a t-string, so interpolated values always become bound parameters."
**Related:** string interpolation, prepared statement, tagged template literal, Python
**Plain:** A Python text with gaps where the filled-in values stay separate, so a tool can check them first.
**Simple:** A form with marked fields instead of a finished letter: the clerk sees exactly what you filled in.

### main guard (`if __name__ == "__main__"`)
**Meaning:** A Python idiom that runs a block only when the file is executed directly, not when it is imported. Without it, importing the module triggers the script, and multiprocessing can fail or respawn endlessly on platforms that start fresh processes.
**Usage:** "Wrap the demo code in the main guard, because importing the module currently starts the server."
**Related:** module, import statement, main function, multiprocessing
**Plain:** A Python check that asks whether a file was started by itself or just used by another file.
**Simple:** A band that performs on its own stage but stays silent when only its sheet music is borrowed.

### pip (requirements.txt)
**Meaning:** Python's standard package installer, which downloads packages, by default from PyPI, and installs them with their dependencies. A requirements.txt file lists what a project needs, often with exact versions, so others can install the same set.
**Usage:** "Run pip install -r requirements.txt inside the venv before starting the app."
**Related:** PyPI (Python Package Index), virtual environment (venv), wheel, lock file
**Plain:** Pip fetches ready-made code that others have shared and installs it for your Python project. The requirements file is the shopping list.
**Simple:** A shopping list you hand to a courier, who brings every item on it plus whatever those items need to work.

### virtual environment (venv)
**Meaning:** A folder with its own installed packages and a link to a Python interpreter, so each project has separate dependencies. Activating it makes python and pip in that shell use this folder.
**Usage:** "Create a venv for this project so the old Django version doesn't clash with the other one."
**Related:** pip, dependency, interpreter, uv
**Plain:** A private box for one project's add-ons. Projects that need different versions don't get in each other's way.
**Simple:** Each hobby gets its own toolbox, so swapping a tool in one never affects the others.

### PyPI (Python Package Index)
**Meaning:** The public online registry of Python packages that pip and other tools download from by default. Anyone can publish there, so check a package's name and origin before installing it.
**Usage:** "Is that library on PyPI, or do we have to install it from the Git repository?"
**Related:** pip, package registry, wheel, typosquatting
**Plain:** A huge online store of free Python code that people share. Your tools fetch from it automatically.
**Simple:** An app store for building blocks: you ask for one by name and it is downloaded to your computer.

### uv
**Meaning:** A fast Python tool, written in Rust, that installs packages, creates virtual environments, manages Python versions and keeps a lock file. It can stand in for pip, venv and several other tools.
**Usage:** "Run uv sync and your environment matches the lock file in a few seconds."
**Related:** pip, virtual environment (venv), pyproject.toml, lock file
**Plain:** One quick tool that sets up Python, the project's private folder of add-ons and the add-ons themselves.
**Simple:** Instead of separate people to find the workshop, set up the bench and buy the parts, one fast assistant does all three.

### Poetry
**Meaning:** A Python tool for dependency management and packaging. It records dependencies in pyproject.toml, writes exact resolved versions to poetry.lock, manages a virtual environment and can build and publish the package.
**Usage:** "Use poetry add instead of pip install, so the lock file stays correct."
**Related:** pyproject.toml, lock file, pip, uv
**Plain:** A tool that keeps track of the add-ons a Python project needs, with exact versions, so every computer gets the same ones.
**Simple:** Like a packing list that also notes the exact model of each item, so two suitcases come out identical.

### conda (Anaconda, Miniforge)
**Meaning:** A package and environment manager that installs Python itself and non-Python libraries, such as C and CUDA libraries, as ready-built packages. Anaconda and Miniforge are distributions that include it, with different default package sources.
**Usage:** "Create a conda environment for this, pip alone won't get the native libraries right."
**Related:** virtual environment (venv), pip, conda-forge, dependency
**Plain:** A tool that creates separate setups for projects and installs both Python add-ons and the other software they rely on.
**Simple:** A furniture delivery that brings not only the shelf but also the screws, wall plugs and tools it needs.

### pyproject.toml
**Meaning:** The standard configuration file at the root of a Python project. It holds the package name, version and dependencies, names the build backend and often carries settings for tools such as linters and test runners.
**Usage:** "Add the dependency to pyproject.toml, not only to your local environment."
**Related:** build backend, TOML, pip, uv
**Plain:** One file that describes a Python project: what it is called, what it needs and how tools should treat it.
**Simple:** The label on a moving box that lists its contents and handling instructions, which every mover reads first.

### wheel (.whl, sdist)
**Meaning:** A wheel is a ready-built Python package that pip can install by unpacking it. A source distribution (sdist) holds the source code and must be built first, which may require a compiler.
**Usage:** "There's no wheel for this Python version, so pip is compiling from the sdist."
**Related:** pip, PyPI (Python Package Index), build backend, C extension
**Plain:** A wheel arrives ready to use. A source package arrives as raw code that your computer has to assemble first.
**Simple:** An assembled chair versus a flat-pack kit: the kit only works if you have the tools to put it together.

### externally managed environment (PEP 668)
**Meaning:** A marker that tells pip a Python installation belongs to the operating system's package manager. pip then refuses to install into it and shows an error, to avoid breaking system tools. The usual fix is a virtual environment.
**Usage:** "That externally-managed-environment error just means you should create a venv first."
**Related:** virtual environment (venv), pip, system Python, pipx
**Plain:** Your computer uses that copy of Python for its own tasks, so pip won't change it. You make a separate space for your project instead.
**Simple:** You may not rewire the building's fuse box, but you can plug your own power strip into a socket.

### PEP (Python Enhancement Proposal)
**Meaning:** A numbered design document that proposes a change to Python or its ecosystem, or records a process or convention. Discussion and the final decision are tracked, so a PEP often explains why a feature works the way it does.
**Usage:** "Read the PEP for that syntax, it explains which alternatives were rejected."
**Related:** PEP 8, CPython, steering council, RFC
**Plain:** A written proposal for changing or describing something in Python. People discuss it before it is accepted or rejected.
**Simple:** A suggestion form for a club's rules that spells out the idea, the reasons and the outcome.

### PEP 8
**Meaning:** Python's style guide, covering indentation with four spaces, naming, line length, imports and layout. Linters and formatters check or apply much of it, and teams often adjust details such as line length.
**Usage:** "PEP 8 says function names are snake_case, so rename getUserData."
**Related:** PEP, linter, code formatter, snake case
**Plain:** The agreed rules for how Python code should look. Following them makes code from different people feel alike.
**Simple:** Like a house style for a newspaper: everyone writes dates and headlines the same way, so readers aren't distracted.

### Zen of Python (import this)
**Meaning:** A short list of guiding sayings by Tim Peters about Python design, such as "Explicit is better than implicit" and "Readability counts". Running import this in the interpreter prints it.
**Usage:** "As the Zen of Python says, flat is better than nested, so use an early return."
**Related:** Pythonic, PEP 8, PEP, clean code
**Plain:** A few short mottos describing what good Python should feel like. The language can print them for you.
**Simple:** Like the few mottos pinned up in a workshop that remind everyone how things are done there.

### Pythonic
**Meaning:** Describes code that uses Python's own idioms, such as comprehensions, context managers and direct iteration, instead of habits carried over from other languages. It usually means shorter and clearer, not clever.
**Usage:** "Looping over range of len works, but iterating over the list directly is more Pythonic."
**Related:** Zen of Python, idiom, list comprehension, PEP 8
**Plain:** Written the way experienced Python programmers naturally would write it.
**Simple:** Speaking a language like a local, instead of translating each sentence word for word from your own.

### EAFP vs LBYL
**Meaning:** Two ways to handle possible failure. EAFP ("easier to ask forgiveness than permission") tries the operation and catches the exception. LBYL ("look before you leap") checks the condition first, which can go stale before the action happens.
**Usage:** "Don't check that the file exists first, just open it and catch FileNotFoundError."
**Related:** exception, try/except, race condition, duck typing
**Plain:** One way just tries and deals with problems if they happen. The other checks everything before trying.
**Simple:** Pushing a door and reacting if it's locked, versus first walking up to read whether there is an "open" sign.

### Ruff and Black
**Meaning:** Black is an opinionated Python code formatter that rewrites files into one consistent layout. Ruff is a very fast linter written in Rust that also includes a formatter largely compatible with Black's style.
**Usage:** "CI fails on the Ruff check, and Black would reformat two files."
**Related:** linter, code formatter, PEP 8, pre-commit hook
**Plain:** Tools that tidy up how Python code looks and point out likely mistakes, without running it.
**Simple:** A spell checker that marks errors, plus an assistant that sets every page in the same layout.

### mypy and Pyright
**Meaning:** Static type checkers for Python. They read type hints and report mismatches, such as passing a string where a number is expected, without running the code. Pyright also powers type features in some editors.
**Usage:** "Pyright says this can be None, so handle that case before calling upper."
**Related:** type hints in Python, static typing, stub file, linter
**Plain:** Tools that check whether the right kinds of values are used in the right places, before the program ever runs.
**Simple:** Someone checking that every plug on a plan matches its socket before anything is switched on.

### type hints in Python (typing module)
**Meaning:** Optional annotations that state the expected types of parameters, return values and variables. Python itself doesn't enforce them at run time; type checkers, editors and some libraries read them. The typing module provides extra constructs.
**Usage:** "Add type hints to the public functions so the editor can autocomplete properly."
**Related:** mypy, Pyright, annotation, gradual typing
**Plain:** Notes in the code saying what kind of value goes where. Python ignores them while running, but helper tools use them.
**Simple:** A label on a jar saying "sugar". The label doesn't stop you pouring salt in, but a careful helper will notice.

### dataclass (@dataclass)
**Meaning:** A decorator that generates methods such as __init__, __repr__ and __eq__ for a class from its annotated fields. It cuts boilerplate for classes that mainly hold data.
**Usage:** "Make it a dataclass instead of writing the constructor and comparison by hand."
**Related:** NamedTuple, type hints, decorator, __eq__
**Plain:** You list what information the class holds, and Python writes the routine setup code for you.
**Simple:** Writing only the field names on a blank form, and getting the filling in, printing and comparing for free.

### NamedTuple (namedtuple)
**Meaning:** A tuple subclass whose positions also have names, created with collections.namedtuple or typing.NamedTuple. It stays immutable and can still be unpacked and indexed like a normal tuple.
**Usage:** "Return a NamedTuple so callers write point.x instead of point[0]."
**Related:** tuple, dataclass, immutability, unpacking
**Plain:** A fixed group of values where each one has a name as well as a position.
**Simple:** A row of lockers with both numbers and name tags, whose contents can't be swapped once filled.

### TypedDict
**Meaning:** A type hint that says which keys a dictionary has and what type each value is. It helps type checkers with dictionary-shaped data such as parsed JSON, but nothing is validated at run time.
**Usage:** "Describe the API response as a TypedDict so a misspelled key gets flagged."
**Related:** type hints, dataclass, Python dict, Pyright
**Plain:** A description of which labels a lookup table should have. Checking tools use it to catch typos before you run anything.
**Simple:** A template saying an address card has "street" and "city". It helps a proofreader but doesn't stop anyone writing nonsense.

### Python Enum (StrEnum)
**Meaning:** A class whose members are a fixed set of named constants, such as Color.RED. StrEnum members are also strings, which is handy for values that go into JSON, databases or comparisons with text.
**Usage:** "Use an enum for the order status instead of loose strings scattered around."
**Related:** constant, stringly typed, match statement, Literal type
**Plain:** A short list of allowed choices, each with a name. A typo in a name raises an error instead of slipping through.
**Simple:** The buttons on a washing machine: you pick one of the listed programs and can't invent a new one.

### self parameter
**Meaning:** The first parameter of a Python instance method, which receives the object the method was called on. Python passes it automatically, and the name self is a strong convention rather than a keyword.
**Usage:** "You forgot self in the method definition, that's why it says one argument too many."
**Related:** instance method, __init__, attribute, classmethod
**Plain:** It is how a method knows which particular object it is working on.
**Simple:** A form that begins with "my name is": the same blank form refers to whoever is filling it in.

### Python __init__ method
**Meaning:** The method Python calls right after creating an object, to set its starting attributes from the constructor arguments. It initializes an object that already exists and must return None.
**Usage:** "Set every attribute in __init__, so nobody gets an AttributeError later."
**Related:** __new__, self parameter, constructor, dataclass
**Plain:** The setup step that runs whenever a new object is made, filling in its first values.
**Simple:** Moving into a new apartment and putting the basics in place before anyone can live there.

### __new__
**Meaning:** The special method that creates and returns a new instance, before __init__ initializes it. You rarely override it, mainly when subclassing immutable types such as int or tuple, or controlling which instance is returned.
**Usage:** "To validate a str subclass you need __new__, because the value is already fixed by the time __init__ runs."
**Related:** __init__, immutability, metaclass, constructor
**Plain:** The step that actually makes the object. Filling it with starting values happens right afterwards.
**Simple:** Casting a metal coin comes before polishing it. Anything stamped into the metal must be decided at the casting step.

### __repr__ and __str__
**Meaning:** Two methods that turn an object into text. __repr__ is meant for developers and should be unambiguous, shown in the interpreter and debuggers. __str__ is the readable form used by print. Without __str__, Python falls back to __repr__.
**Usage:** "Give the class a __repr__ so the logs show more than a memory address."
**Related:** dataclass, f-string, dunder method, logging
**Plain:** An object can describe itself in two ways: a detailed one for programmers and a friendly one for reading.
**Simple:** A parcel has a friendly "Birthday present for Grandma" tag and also a precise tracking label for the delivery staff.

### __init__.py
**Meaning:** A file that marks a folder as a regular Python package and runs when the package is first imported. It is often empty or re-exports names. Folders without it can still act as namespace packages.
**Usage:** "Import the class in __init__.py so users can write from shapes import Circle."
**Related:** package, module, namespace package, import
**Plain:** A special file that tells Python this folder is a bundle of code. It can also prepare things when the bundle is first used.
**Simple:** The front page of a binder: it says this is one collection and can point straight to the important sheets.

### __pycache__ (.pyc files)
**Meaning:** Folders where Python stores compiled bytecode of imported modules as .pyc files, so the next start can skip compiling unchanged source. They are safe to delete and shouldn't be committed.
**Usage:** "Add __pycache__ to the gitignore, those files don't belong in the repo."
**Related:** bytecode, interpreter, CPython, gitignore
**Plain:** A folder of saved, pre-translated versions of your code that lets programs start a bit faster. Python recreates it when needed.
**Simple:** Keeping your notes from translating a letter, so you don't translate it again unless the letter changes.

### property decorator (@property)
**Meaning:** A decorator that makes a method behave like an attribute, so reading obj.area calls code without parentheses. A matching setter can validate assignments, which lets a plain attribute gain logic later without changing callers.
**Usage:** "Turn full_name into a property so the existing code keeps working."
**Related:** getter and setter, descriptor, encapsulation, attribute
**Plain:** Something that looks like a stored value but is actually worked out each time you read it.
**Simple:** A car's remaining-range display: you just read a number, but it is calculated at that moment from fuel and driving style.

### classmethod and staticmethod
**Meaning:** Two method decorators. A classmethod receives the class as its first argument (cls), often used for alternative constructors. A staticmethod receives neither object nor class and is a plain function grouped inside the class.
**Usage:** "Add a from_json classmethod, so subclasses get the right type back."
**Related:** self parameter, factory method, decorator, instance method
**Plain:** Methods that don't work on one particular object. One kind knows which class it belongs to, the other doesn't need to know anything.
**Simple:** A car factory's "build a sports model" is about the factory as a whole. A unit converter kept in the factory's drawer needs no factory at all.

### abstract base class (abc module)
**Meaning:** A class that defines methods its subclasses must implement, using ABC and @abstractmethod. Python refuses to create an instance while any abstract method is still missing.
**Usage:** "Make Storage an abstract base class so a new backend can't forget to implement delete."
**Related:** interface, inheritance, Protocol, duck typing
**Plain:** A template class that lists what every real version has to be able to do. You can't use the template itself.
**Simple:** A job description says every driver must brake and steer. You can't hire the description, only a person who can do both.

### Python decorator (functools.wraps)
**Meaning:** Syntax with @ that passes a function or class to another callable and binds the name to the result, typically to wrap behavior around it. functools.wraps copies the original's name and docstring onto the wrapper.
**Usage:** "Add functools.wraps to your retry decorator, otherwise every function shows up as wrapper in the logs."
**Related:** higher-order function, closure, property decorator, lru_cache
**Plain:** A way to add extra behavior to a function by putting one line above it, without editing its insides.
**Simple:** A phone case adds a card holder without opening the phone. Keeping the phone's name visible is the extra step.

### lru_cache (functools.cache)
**Meaning:** Decorators from functools that remember a function's results by its arguments. lru_cache keeps a limited number and drops the least recently used; cache has no limit. Arguments must be hashable.
**Usage:** "Put lru_cache on the lookup, we call it with the same IDs over and over."
**Related:** memoization, hashable, cache eviction, decorator
**Plain:** Python notes down answers it has already worked out and reuses them instead of calculating again.
**Simple:** Writing the answers to frequent questions on a small card. When the card is full, you erase the one not asked for longest.

### itertools
**Meaning:** A standard library module of fast, memory-saving building blocks for iterators, such as chain, product, combinations, islice and groupby. Most return items lazily, one at a time.
**Usage:** "Use itertools.chain instead of building one giant list just to loop over it."
**Related:** iterator, generator, lazy evaluation, comprehension
**Plain:** A toolbox for working through sequences of items without creating them all at once.
**Simple:** Joining several conveyor belts into one, so items arrive one by one and nothing has to be piled up first.

### functools.partial
**Meaning:** Creates a new callable with some arguments of a function already filled in. It is often used to pass a configured function as a callback.
**Usage:** "Pass partial(send, channel='alerts') as the callback, so it already knows where to post."
**Related:** partial application, currying, lambda, callback
**Plain:** You make a ready-to-use version of a function with some of its inputs decided in advance.
**Simple:** A pre-addressed envelope: the address is already on it, you only add the letter.

### collections module (defaultdict, Counter, deque)
**Meaning:** Standard library containers beyond list and dict. defaultdict creates missing values automatically, Counter counts items and deque adds and removes quickly at both ends.
**Usage:** "Use a Counter for the word frequencies instead of checking the dict by hand."
**Related:** Python dict, deque, namedtuple, hash table
**Plain:** Ready-made special containers for common chores such as counting things or keeping a waiting line.
**Simple:** Instead of one plain box for everything, you get a tally sheet for counting and a tube you can fill from either end.

### Python dict
**Meaning:** Python's built-in mapping from hashable keys to values, with fast average lookup by key. It keeps keys in the order they were inserted, and updating a value doesn't move its key.
**Usage:** "Build a dict keyed by user ID so we stop scanning the list every time."
**Related:** hash table, hashable, set, dict comprehension
**Plain:** A collection where you find a value by its label, not by its position.
**Simple:** A contacts app: you search for a name and get the number, without reading through every entry.

### list vs tuple
**Meaning:** A list is a mutable sequence you can append to and change. A tuple is immutable, often used for a fixed group such as coordinates, and can be a dictionary key if all its items are hashable.
**Usage:** "Return a tuple here, nobody should be appending to the RGB values."
**Related:** immutability, hashable, unpacking, NamedTuple
**Plain:** A list can be changed after you make it. A tuple stays as it was created.
**Simple:** A shopping list you keep adding to, versus your date of birth written as day, month and year.

### dict and set comprehension
**Meaning:** Compact expressions in braces that build a dictionary or set from an iterable, optionally filtering items. With a key: value pair you get a dict, with single values a set.
**Usage:** "A dict comprehension maps each ID to its name in one line."
**Related:** list comprehension, generator expression, Python dict, set
**Plain:** A short way to build a labeled lookup table or a collection without duplicates from another list.
**Simple:** Telling a helper "from this guest list, note each name with its table number" instead of dictating every line.

### enumerate
**Meaning:** A built-in that wraps an iterable and yields pairs of an index and an item. It replaces manual counters, and the start argument sets the first number.
**Usage:** "Use enumerate with start=1 for the line numbers instead of counting yourself."
**Related:** for loop, iterator, zip, range
**Plain:** While going through a list, it also tells you which number each item is.
**Simple:** A ticket machine hands each person in line a number as they step forward.

### zip
**Meaning:** A built-in that walks several iterables in step and yields tuples of matching items. By default it stops at the shortest input; strict=True raises an error if the lengths differ.
**Usage:** "Zip the names with the scores, and use strict mode so a missing score doesn't go unnoticed."
**Related:** enumerate, iterator, tuple, unpacking
**Plain:** It pairs up items from two or more lists: first with first, second with second and so on.
**Simple:** The teeth of a jacket zipper meet one from each side, in order, until one side runs out.

### range
**Meaning:** A built-in immutable sequence of integers defined by start, stop and step. It calculates values on demand instead of storing them, and the stop value is excluded.
**Usage:** "range(1, 10) stops at nine, that's why the last item is missing."
**Related:** for loop, lazy evaluation, sequence, slicing
**Plain:** A run of whole numbers, for example for repeating something a set number of times. The end number itself is not included.
**Simple:** A rule such as "every second house number from 2 up to, but not including, 20" describes the list without writing it down.

### Python slicing (start:stop:step)
**Meaning:** Syntax for taking part of a sequence with start, stop and step, where stop is excluded and negative numbers count from the end. Slicing a list makes a new shallow copy.
**Usage:** "Use items[-5:] to get the last five entries."
**Related:** index, shallow copy, range, sequence
**Plain:** A short way to cut a piece out of a list or text by saying where it begins and ends.
**Simple:** Cutting a ribbon from the third mark up to the seventh, or measuring "the last ten centimeters" from the other end.

### mutable default argument
**Meaning:** A classic trap: a default value such as an empty list is created once, when the function is defined, and then shared by all calls. Changes pile up between calls. Use None as the default and create the object inside.
**Usage:** "The tags keep accumulating across requests, that's a mutable default argument."
**Related:** default parameter, mutability, None, linter
**Plain:** The function reuses the same container every time instead of starting with a fresh one, so old items are still in it.
**Simple:** A café reuses one unwashed cup for every customer who doesn't bring their own. Each finds the leftovers of the ones before.

### late binding closure
**Meaning:** Python closures look up a captured variable when they are called, not when they are created. Lambdas made in a loop therefore all see the loop variable's final value, unless you bind it early, for example as a default argument.
**Usage:** "Every button prints the last index because of late binding in the closure."
**Related:** closure, lambda, scope, functools.partial
**Plain:** The function doesn't save the value at creation time. It checks the variable later, after it may have changed.
**Simple:** Notes saying "meet at the time on the whiteboard" all change meaning when someone rewrites the board.

### is vs ==
**Meaning:** In Python, == asks whether two values are equal, while is asks whether two names refer to the very same object. Use is mainly for None and other single instances, not for numbers or strings.
**Usage:** "Don't compare strings with is, it only works by accident."
**Related:** identity, equality, None, __eq__
**Plain:** One test asks "do they look the same?" and the other asks "is it literally the same thing?"
**Simple:** Two copies of a book are equal in content, but your copy and mine are not the same object.

### None (is None)
**Meaning:** Python's single object for "no value", returned by functions without a return statement. Test for it with is None or is not None, since a plain truth test also treats 0 and empty strings as false.
**Usage:** "Check if price is None, because zero is a valid price."
**Related:** null, truthiness, Optional, is vs ==
**Plain:** A special marker meaning "there is nothing here". It is different from zero or empty text.
**Simple:** A blank answer on a form is not the same as writing "0".

### bytes vs str
**Meaning:** In Python, bytes is a sequence of raw 8-bit values and str is a sequence of Unicode characters. Converting needs an encoding: encode turns str into bytes, decode turns bytes into str.
**Usage:** "The socket gives you bytes, decode them as UTF-8 before splitting."
**Related:** UTF-8, Unicode, encoding, bytearray
**Plain:** One type holds the raw data as stored or sent. The other holds readable text. A conversion rule links them.
**Simple:** Morse beeps are the raw signal and the written message is the text. You need the Morse table to get from one to the other.

### LEGB rule (nonlocal, global)
**Meaning:** Python looks up a name in the local scope, then enclosing functions, then the module's globals, then built-ins. Assigning inside a function makes a name local unless it is declared with global or nonlocal.
**Usage:** "You get UnboundLocalError because the assignment makes count local; declare it nonlocal."
**Related:** scope, closure, namespace, UnboundLocalError
**Plain:** Python searches for a name from the closest place outward: first inside the function, then around it, then the file, then its own built-in words.
**Simple:** Looking for scissors in your own drawer, then the shared room, then the house cupboard, and finally the shop.

### yield from
**Meaning:** An expression that delegates from one generator to another iterable, passing its items straight through. Sent values and exceptions are forwarded, and the sub-generator's return value becomes the expression's result.
**Usage:** "Use yield from for the recursive tree walk instead of a loop that yields each child."
**Related:** generator, yield, iterator, recursion
**Plain:** One item-producing function hands over to another and passes along everything it produces.
**Simple:** A tour guide lets a local expert lead through one room, then takes the group back for the next.

### StopIteration
**Meaning:** The exception an iterator raises from __next__ when it has no more items. A for loop catches it and ends quietly. Inside a generator, letting it escape turns into a RuntimeError.
**Usage:** "next() threw StopIteration because the list was empty, pass a default as the second argument."
**Related:** iterator, generator, for loop, exception
**Plain:** The signal Python uses to say "that was the last one".
**Simple:** A dispenser shows a red stripe when the roll is finished, so you know to stop pulling.

### __enter__ and __exit__
**Meaning:** The two methods that make an object a context manager for the with statement. __enter__ runs at the start, and __exit__ runs when the block ends, even after an exception, usually to release resources.
**Usage:** "Implement __enter__ and __exit__ so the connection is always closed."
**Related:** context manager, with statement, contextlib, exception
**Plain:** One step prepares something when you start using it, and the other cleans up when you're done, even if something went wrong.
**Simple:** A motion-sensor light switches on when you enter a room and off after you leave, however you leave.

### contextlib (contextmanager)
**Meaning:** A standard library module with helpers for with statements. Its contextmanager decorator turns a generator with one yield into a context manager: code before the yield is setup, code after it is cleanup.
**Usage:** "Write a small contextmanager that sets the timeout and restores it in a finally block."
**Related:** context manager, __enter__ and __exit__, generator, decorator
**Plain:** A shortcut for writing "set up, use, clean up" helpers without creating a whole class.
**Simple:** One instruction card reads: lay the tablecloth, wait while people eat, then clear the table.

### hashable (unhashable type)
**Meaning:** An object is hashable if it has a hash value that stays the same for its lifetime and works with equality, so it can be a dict key or set member. Mutable built-ins such as lists raise "unhashable type".
**Usage:** "You can't use a list as a dict key, convert it to a tuple so it's hashable."
**Related:** hash table, Python dict, set, immutability
**Plain:** Only things whose identifying fingerprint never changes can be used as labels in a lookup table.
**Simple:** You can file papers under a fixed customer number, but not under a label whose text keeps changing.

### pass statement (Ellipsis, ...)
**Meaning:** pass is a statement that does nothing, used where Python's syntax needs a body. The Ellipsis literal ... is often used for the same purpose in stubs and unfinished functions.
**Usage:** "Leave pass in the except block only if ignoring the error is really intended."
**Related:** stub, abstract method, indentation, stub file
**Plain:** A placeholder that says "nothing happens here", so the program still reads as complete.
**Simple:** A page marked "intentionally left blank" in a booklet.

### del statement
**Meaning:** Removes a name binding, a list element or slice, a dictionary key or an attribute. Deleting a name doesn't necessarily destroy the object, which lives on while other references exist.
**Usage:** "del data only drops that name, the cache still holds the object."
**Related:** reference counting, garbage collection, Python dict, __del__
**Plain:** It takes away a label or an entry. The thing itself disappears only when nothing else points to it.
**Simple:** Crossing a friend's number off your list doesn't remove the friend, and others may still have the number.

### Python match statement
**Meaning:** Structural pattern matching, added in Python 3.10. It compares a value against patterns that can check shape, types and fields and bind parts to names, running the first case that fits.
**Usage:** "A match statement on the message dict reads better than five nested ifs."
**Related:** pattern matching, if statement, dataclass, Enum
**Plain:** You describe several possible shapes of data, and Python picks the first that fits and pulls out the pieces.
**Simple:** Sorting mail: a flat envelope with a stamp goes one way, a box with a customs form another, and you note the sender.

### relative vs absolute import
**Meaning:** An absolute import names the full path from a top-level package. A relative import uses leading dots to start from the current package, and only works inside a package, not in a file run directly as a script.
**Usage:** "The relative import fails because you ran the file directly, start it with python -m."
**Related:** package, __init__.py, python -m, sys.path
**Plain:** You can say exactly where a piece of code lives, or describe it as "next to me".
**Simple:** A full postal address versus "the house next door". The second only makes sense if you know where you are standing.

### circular import (partially initialized module)
**Meaning:** Two or more modules import each other, directly or through others, so one sees the other before it has finished running. The result is often an ImportError mentioning a partially initialized module.
**Usage:** "Move the shared types into their own module to break the circular import."
**Related:** module, import, dependency cycle, refactoring
**Plain:** Two files each need the other one to be ready first, so one of them finds the other only half built.
**Simple:** Two colleagues each wait for the other's finished report before writing their own.

### sys.path (PYTHONPATH)
**Meaning:** sys.path is the list of places Python searches, in order, when importing a module. It includes the script's folder and installed packages, and the PYTHONPATH environment variable adds more entries.
**Usage:** "Print sys.path, your script is probably importing the wrong copy of the module."
**Related:** import, virtual environment (venv), environment variable, module
**Plain:** The list of folders Python looks through to find the code you ask for.
**Simple:** You check the desk first, then the shelf, then the storeroom, and take the first matching book you find.

### python -m
**Meaning:** Runs a module or package as a program by its import name, searching sys.path. Examples are python -m venv and python -m pytest. It also makes sure the tool belongs to that particular interpreter.
**Usage:** "Run python -m pip so you know which Python the package goes into."
**Related:** sys.path, pip, __main__, virtual environment (venv)
**Plain:** It starts a Python tool by its name, using exactly the Python you typed in front of it.
**Simple:** Asking a particular chef to make a dish from their own recipe book, not just whoever happens to be in the kitchen.

### pathlib
**Meaning:** A standard library module that represents file system paths as objects. Paths are joined with the / operator, and methods read files, list folders and check existence in a cross-platform way.
**Usage:** "Use Path objects so we stop gluing path strings with slashes."
**Related:** file path, os module, file handle, glob
**Plain:** A tidy way to work with file and folder locations that behaves properly on different operating systems.
**Simple:** Instead of writing directions as one long string, you have a map pin you can move into subfolders and ask questions.

### os and sys modules
**Meaning:** Two core standard library modules. os gives access to operating system features such as environment variables, directories and processes. sys exposes the interpreter itself, including argv, the module search path and exit.
**Usage:** "Read the key from os.environ and call sys.exit with an error code if it's missing."
**Related:** environment variable, pathlib, subprocess, sys.path
**Plain:** One module talks to the computer's system, the other to the running Python program itself.
**Simple:** One phone line reaches the building manager, the other controls your own office.

### subprocess
**Meaning:** A standard library module for starting other programs, passing arguments and collecting their output and exit code. Passing a list of arguments without shell=True avoids shell injection problems.
**Usage:** "Use subprocess.run with check=True so a failing git command raises an error."
**Related:** process, exit code, standard streams, shell injection
**Plain:** It lets a Python program run another program and read what it says back.
**Simple:** A manager sends an assistant on an errand with clear instructions and waits for the report on whether it worked.

### argparse
**Meaning:** The standard library module for command-line interfaces. You declare arguments and options, and it parses them, converts types, shows help text and reports mistakes.
**Usage:** "Add a --dry-run flag with argparse so we can test it safely."
**Related:** command-line interface (CLI), sys.argv, option flag, subcommand
**Plain:** It reads the extra words typed after a program's name and turns them into settings the program understands.
**Simple:** A waiter who takes your order, checks that each item is on the menu and hands the kitchen a clear slip.

### logging module
**Meaning:** Python's built-in system for recording messages with severity levels. Loggers pass records to handlers, which send them to the console, files or other places, so output can be configured without editing each call.
**Usage:** "Replace those prints with logger.debug so we can switch them off in production."
**Related:** log level, handler, traceback, structured logging
**Plain:** A diary for programs where each note has an importance level and you decide which ones get kept and where.
**Simple:** A volume knob for messages: turn it up while hunting a problem and down when all is well.

### pytest
**Meaning:** A widely used third-party test framework for Python. Tests are plain functions with assert statements, fixtures supply setup and cleanup, and parametrize runs one test with many inputs.
**Usage:** "Write a fixture for the temporary database and let pytest clean it up."
**Related:** fixture, unit test, assertion, unittest.mock
**Plain:** A tool that runs small checks on your code and shows which ones failed and why.
**Simple:** A checklist that tries every light switch for you and points to exactly the one that didn't work.

### unittest.mock (patch)
**Meaning:** A standard library module for fake objects in tests. patch temporarily replaces a name with a mock and restores it afterwards, and the mock records how it was called. Patch the name where it is looked up.
**Usage:** "Patch the email client so the test doesn't send real messages."
**Related:** mock object, pytest, test double, dependency injection
**Plain:** During a test you swap a real part for a pretend one, then check how it was used.
**Simple:** A fire drill uses a pretend alarm: you can watch how everyone reacts without any real fire.

### pdb (breakpoint())
**Meaning:** Python's built-in command-line debugger. Calling breakpoint() pauses the program there and opens pdb by default, where you can inspect variables, step through lines and move up the call stack.
**Usage:** "Drop a breakpoint() before the crash and look at what payload really contains."
**Related:** debugger, breakpoint, traceback, stack frame
**Plain:** A way to freeze a running program at a chosen line and look around to see what it is doing.
**Simple:** Pausing a movie to examine one frame, then stepping forward one frame at a time.

### IPython and Jupyter
**Meaning:** IPython is an enhanced interactive Python shell with completion, history and extra commands. Jupyter provides notebooks in the browser that mix code, output, charts and text, often running Python through the IPython kernel.
**Usage:** "Try the query in a notebook first, then move the working code into the module."
**Related:** REPL, notebook, kernel, literate programming
**Plain:** Ways to type a bit of code, see the result immediately and keep experimenting. A notebook also keeps your text and charts together.
**Simple:** A scratchpad that answers back: you write one step, see what happens and then decide the next.

### NumPy
**Meaning:** The basic Python library for numerical arrays. Its ndarray stores values of one type in a compact block and runs operations on whole arrays in compiled code. Many scientific and machine learning libraries build on it or follow its style.
**Usage:** "Convert the list to a NumPy array and the average becomes one fast call."
**Related:** array programming, broadcasting, ndarray, Python C extension
**Plain:** An add-on that lets Python calculate with large collections of numbers very quickly.
**Simple:** Instead of stamping a thousand letters one by one, a machine stamps the whole stack in one pass.

### threading module
**Meaning:** Python's standard module for running threads in one process. Threads help when code waits on the network or disk. In standard CPython builds, the global interpreter lock stops them from running Python bytecode in parallel.
**Usage:** "Threads are fine for the downloads, but they won't speed up the number crunching."
**Related:** global interpreter lock (GIL), thread, multiprocessing, asyncio
**Plain:** It lets a program juggle several tasks. In the usual version of Python this helps with waiting, but not much with heavy calculating.
**Simple:** Several cooks share one knife. While one waits for water to boil, another can chop, but two can't chop at once.

### concurrent.futures (ThreadPoolExecutor, ProcessPoolExecutor)
**Meaning:** A standard library interface for running functions in a pool of workers and getting results back as futures. Thread pools suit waiting on I/O; process pools suit CPU-heavy work, with arguments and results passed between processes.
**Usage:** "Wrap the requests in a ThreadPoolExecutor with ten workers."
**Related:** future, thread pool, multiprocessing, global interpreter lock (GIL)
**Plain:** You hand a list of jobs to a team of workers and collect the results as they finish.
**Simple:** A print shop with four machines takes a stack of orders and hands you a claim slip for each.

### asyncio.gather and TaskGroup
**Meaning:** Two ways in asyncio to run several coroutines concurrently and wait for them. gather returns their results as a list, and by default the others keep running if one fails. TaskGroup, added in Python 3.11, cancels the remaining tasks instead.
**Usage:** "Use a TaskGroup so one failed fetch doesn't leave the others running in the background."
**Related:** coroutine, event loop, await, structured concurrency
**Plain:** Ways to start several waiting jobs together and carry on once they are all done.
**Simple:** Starting the washer, dryer and dishwasher together. With a strict group, one breaking down makes you stop the others.

### coroutine was never awaited
**Meaning:** A Python RuntimeWarning that appears when an async function is called but its coroutine object is never awaited or scheduled. The function body never runs, usually because an await is missing.
**Usage:** "The email never went out, the log says coroutine was never awaited."
**Related:** coroutine, await, event loop, asyncio
**Plain:** You asked for a job to be prepared but never told the program to actually do it.
**Simple:** Writing an order slip and leaving it in your pocket. The kitchen never sees it, so no food arrives.

### Cython
**Meaning:** A language close to Python with optional C type declarations, plus a compiler that turns it into C or C++ extension modules. It is used to speed up hot code and to wrap C libraries.
**Usage:** "Move the inner loop to Cython and declare the counters as C integers."
**Related:** C extension, CPython, Numba, static typing
**Plain:** It translates Python-like code into faster machine-ready code, especially when you say what kind of numbers you use.
**Simple:** Turning a handwritten recipe into a factory instruction sheet: the same dish, but made much faster once amounts are fixed.

### Numba
**Meaning:** A just-in-time compiler that turns selected Python functions, mainly numeric loops over NumPy arrays, into machine code while the program runs. You mark a function with a decorator such as @njit.
**Usage:** "Put @njit on the simulation loop, but keep pandas objects out of it."
**Related:** just-in-time compilation, NumPy, Cython, LLVM
**Plain:** A tool that makes number-heavy parts of Python run much faster by translating them on the spot.
**Simple:** The first time you walk a route you work out a shortcut, and every later trip uses it.

### Python C extension (Python.h, C API)
**Meaning:** A module written in C or C++ against CPython's C API, declared through Python.h, and imported like any Python module. It is used for speed or to expose native libraries, and the author must manage reference counts correctly.
**Usage:** "The crash is inside a C extension, so there is no Python traceback to help."
**Related:** CPython, reference counting, foreign function interface (FFI), Cython
**Plain:** A piece of Python written in a lower-level language, used the same way as normal Python code.
**Simple:** A power tool attachment that clips onto a hand tool: you hold it the same way, but a motor does the heavy part.

### stable ABI (abi3, limited API)
**Meaning:** A subset of CPython's C API whose binary interface stays compatible across later Python 3 versions. An extension built against this limited API can ship one abi3 wheel per platform instead of one per Python version.
**Usage:** "Build against the limited API so we don't have to release new wheels for every Python version."
**Related:** ABI, Python C extension, wheel, CPython
**Plain:** A fixed set of connection points, so one ready-built add-on keeps working when Python is upgraded.
**Simple:** A standard plug shape: the same charger keeps fitting the sockets in newer houses.

### Python stub file (.pyi, py.typed)
**Meaning:** A .pyi file holds type signatures without implementations, for code that is untyped or compiled. A py.typed marker file in a package tells type checkers to use the package's own type information.
**Usage:** "The C extension shows up as Any, we need to ship a stub file for it."
**Related:** type hints, mypy, Pyright, typeshed
**Plain:** A side file describing what goes into and comes out of code, so checking tools can understand it.
**Simple:** A label sheet next to a sealed machine that says which plug goes where, without opening the case.

### specializing adaptive interpreter
**Meaning:** An optimization in CPython, introduced in version 3.11, where frequently run bytecode instructions are replaced by faster versions specialized for the types actually seen. If the assumption later fails, it falls back to the general instruction.
**Usage:** "The loop gets faster after warming up because the specializing adaptive interpreter kicks in."
**Related:** CPython, bytecode, inline caching, JIT compilation
**Plain:** Python notices what kind of values a busy piece of code usually handles and takes a shortcut for them.
**Simple:** A cashier who learns that most customers pay by card keeps the card reader ready, but still accepts cash.

### Python JIT (copy-and-patch JIT)
**Meaning:** An experimental, opt-in just-in-time compiler that first shipped with CPython 3.13. It builds machine code for hot paths by copying precompiled templates and patching in values, which keeps compiling cheap. In 2026 its developers withdrew the proposal to make it a supported feature.
**Usage:** "Check whether your Python build has the JIT enabled before comparing the benchmarks."
**Related:** just-in-time compilation, specializing adaptive interpreter, CPython, machine code
**Plain:** An experimental part of some Python versions that turns busy pieces of code into direct processor instructions while running.
**Simple:** Using pre-cut puzzle pieces and only writing in the numbers, which is much quicker than cutting each piece from scratch.

### MicroPython
**Meaning:** A lean implementation of Python 3 designed for microcontrollers and other small devices. It includes a subset of the standard library, plus modules for pins and hardware.
**Usage:** "Flash MicroPython onto the board and toggle the LED from the serial prompt."
**Related:** microcontroller, firmware, REPL, CircuitPython
**Plain:** A small version of Python that runs directly on tiny computer chips inside gadgets.
**Simple:** A pocket edition of a big cookbook: fewer recipes, but it fits where the full one never would.
