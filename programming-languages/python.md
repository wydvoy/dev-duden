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
