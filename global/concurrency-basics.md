# Concurrency basics

Threads, locks and doing several things at once.

### multithreading (threading)
**Meaning:** Running several threads inside one program, all sharing its memory. Their work can overlap while some wait, or run truly at once on several cores, though some runtimes limit the latter. It improves speed or responsiveness and brings race conditions.
**Usage:** "Multithreading the import cut the time a lot, until two threads started writing to the same list."
**Related:** thread, concurrency, parallelism (parallel computing), race condition
**Plain:** One program doing several things side by side, for example loading a file while still reacting to your clicks.
**Simple:** Several cooks working in one kitchen with one shared fridge. Dinner comes faster, until two reach for the last egg.

### concurrency
**Meaning:** Structuring a program so several tasks are in progress during overlapping periods, whether by taking turns on one core or running on many. It is about managing many things at once, such as thousands of waiting network requests.
**Usage:** "The server handles concurrency fine on a single thread, since most requests just wait for the database."
**Related:** parallelism (parallel computing), async programming (asynchronous), multithreading (threading), event loop
**Plain:** Juggling several tasks so they all move forward, even if only one is worked on at any instant.
**Simple:** One person doing laundry, cooking and answering messages, switching between them while each one has to wait.

### parallelism (parallel computing)
**Meaning:** Executing multiple computations at the same instant on several cores, processors or machines. It speeds up work that can be divided, and the part that must stay sequential and the cost of coordination limit the gain.
**Usage:** "Split the images across all cores, that's easy parallelism."
**Related:** concurrency, CPU core (multi-core), embarrassingly parallel, Amdahl's law
**Plain:** Actually doing several pieces of work at the very same moment to finish sooner.
**Simple:** Four people painting four walls of a room at once. The paint still needs the same time to dry.

### thread
**Meaning:** A sequence of instructions that the system or runtime schedules independently within a process. Threads of one process share its memory and open files but each has its own call stack, which makes communication easy and mistakes with shared data likely.
**Usage:** "The stack dump shows one thread holding the lock and twenty others waiting for it."
**Related:** process vs thread, multithreading (threading), thread pool, scheduler (task scheduling)
**Plain:** One line of work inside a running program. A program can have several going at once.
**Simple:** Two readers with their own bookmarks in the same book: each keeps their own place, and both see any notes scribbled in it.

### single-threaded
**Meaning:** Describes code or a runtime that executes on one thread, so only one thing runs at a time and no two parts of it change data simultaneously. Long computations block everything else, while waiting on input and output can still be handled asynchronously.
**Usage:** "Your code in Node runs single-threaded, so that heavy loop freezes every request."
**Related:** event loop, blocking vs non-blocking, multithreading (threading), concurrency
**Plain:** A program that can only work on one step at a time, in order.
**Simple:** A shop with one cashier: simple and orderly, but one slow customer holds up the whole line.

### main thread (UI thread)
**Meaning:** The thread a program starts on. In apps with a user interface it usually draws the screen and handles input, and many UI toolkits only allow changes from it, so slow work there freezes the app.
**Usage:** "Don't call the server on the main thread, the button stays stuck until it answers."
**Related:** worker thread (background thread), event loop, blocking vs non-blocking
**Plain:** The program's front-of-house worker, who keeps the screen updated and reacts to your taps. UI stands for user interface.
**Simple:** A receptionist who leaves the desk to dig through the basement can't greet anyone until they're back.

### worker thread (background thread)
**Meaning:** An additional thread that does slow or heavy work, such as parsing a large file, so the main thread stays responsive. It typically reports results back through a queue, callback or message instead of touching the user interface itself.
**Usage:** "Move the PDF generation to a worker and show a progress bar meanwhile."
**Related:** main thread (UI thread), thread pool, message passing, cancellation (cancellation token)
**Plain:** A helper that does the slow job out of sight, so the program stays usable.
**Simple:** A waiter takes your order and stays available while someone in the back does the long cooking.

### thread pool
**Meaning:** A fixed or managed set of reusable threads that take tasks from a queue. It avoids the cost of creating a thread per task and caps how many run at once. Tasks that block for long can use up the pool and stall everything behind them.
**Usage:** "All pool threads are waiting on that slow API, so new requests just queue."
**Related:** thread, worker thread (background thread), producer-consumer pattern, scheduler (task scheduling)
**Plain:** A ready team of workers that picks up jobs one after another instead of hiring someone new for each job.
**Simple:** A taxi rank with ten cabs: rides are handed to whichever is free, and everyone else waits in line.

### green thread (virtual thread, goroutine)
**Meaning:** A lightweight thread scheduled by a language runtime instead of directly by the operating system, with many of them multiplexed onto few system threads. Programs can run huge numbers of them. Java's virtual threads and Go's goroutines are examples.
**Usage:** "One goroutine per connection is fine, they're cheap, just make sure each one can exit."
**Related:** thread, coroutine, scheduler (task scheduling), thread leak (goroutine leak)
**Plain:** A very cheap kind of thread that the programming language manages itself, so a program can have enormous numbers of them.
**Simple:** A few real buses carrying thousands of passengers who take turns, instead of a private car for each person.

### coroutine
**Meaning:** A function that can suspend itself at certain points and resume later with its local state intact. Many can share one thread, switching cooperatively, which suits waiting for input and output. Async functions and generators build on the idea.
**Usage:** "The coroutine suspends while it waits for the response, so the thread can serve someone else."
**Related:** async/await, green thread (virtual thread, goroutine), generator, event loop
**Plain:** A piece of code that can pause in the middle, let other things happen and then carry on where it stopped.
**Simple:** Putting a bookmark in a recipe while the dough rises, doing something else, and returning to the same line.

### multiprocessing
**Meaning:** Running work in several operating system processes, each with its own memory. It uses multiple cores and contains crashes better than threads, but data must be passed between processes, which costs time and memory. Standard Python often uses it for CPU-heavy work.
**Usage:** "Threads didn't speed up the Python script, multiprocessing did."
**Related:** process vs thread, inter-process communication (IPC), multithreading (threading), parallelism (parallel computing)
**Plain:** Splitting work among several separate running programs, each with its own memory.
**Simple:** Four food stalls, each with its own kitchen. A fire in one doesn't stop the others, but sharing ingredients means carrying them over.

### multitasking (preemptive, cooperative)
**Meaning:** A system running several tasks by switching between them quickly. In preemptive multitasking the scheduler can interrupt a task at any time, in cooperative multitasking each task has to give up control itself, so one that never does stalls the rest.
**Usage:** "This loop never yields, and with cooperative multitasking nothing else gets a turn."
**Related:** scheduler (task scheduling), context switch, concurrency, coroutine
**Plain:** A computer switching between jobs so fast that they seem to run together. Either it decides when to switch, or each job has to hand over.
**Simple:** A moderator with a timer cuts speakers off. Without one, everyone waits for the current speaker to stop on their own.

### mutex (mutual exclusion lock)
**Meaning:** A synchronization object that only one thread can hold at a time, protecting data or code that must not be used concurrently. A thread acquires it, does its work and releases it, and others wait. Keep the locked section short.
**Usage:** "Guard the map with a mutex, and release it before you do the network call."
**Related:** lock (locking), semaphore, deadlock, condition variable
**Plain:** A lock that lets only one part of a program use something at a time. Mutex is short for mutual exclusion.
**Simple:** A changing room with one door latch: while it's closed from inside, the next person waits outside.

### lock (locking)
**Meaning:** Any mechanism that makes others wait while data or a resource is in use, whether in threads, databases or files. Variants allow shared or exclusive access. Locking too much slows everything down, and holding several locks carelessly can cause deadlocks.
**Usage:** "The page hangs because the migration is holding a lock on the users table."
**Related:** mutex (mutual exclusion lock), read-write lock (RWLock), deadlock, optimistic vs pessimistic locking
**Plain:** A way to say "I'm using this, wait your turn" so that two changes don't collide.
**Simple:** A "reserved" card on a table keeps others from sitting down until it's taken away.

### semaphore
**Meaning:** A synchronization tool holding a count of permits. A task takes a permit before proceeding and returns it afterwards, and waits when none are left. It limits how many can use a resource at once and can also signal between threads.
**Usage:** "Put a semaphore around the downloads so no more than five run at a time."
**Related:** mutex (mutual exclusion lock), thread pool, rate limiting, deadlock
**Plain:** A counter that lets only a set number of workers in at the same time.
**Simple:** A climbing gym hands out twenty wristbands. When all are taken, the next person waits until one is returned.

### spinlock
**Meaning:** A lock where a waiting thread keeps checking in a tight loop until the lock is free, instead of going to sleep. It avoids the cost of switching threads for very short waits but burns CPU time if the lock is held long.
**Usage:** "That spinlock is held across a disk write, no wonder the CPU is maxed out."
**Related:** mutex (mutual exclusion lock), compare-and-swap (CAS), busy waiting, context switch
**Plain:** A lock where the one waiting keeps asking "free yet?" without ever taking a break.
**Simple:** Standing at the microwave pressing the door handle every second: fine for a few seconds, exhausting for half an hour.

### read-write lock (RWLock)
**Meaning:** A lock with two modes: any number of readers may hold it together, while a writer needs it alone. It helps when reads far outnumber writes, and some implementations can leave writers waiting a long time.
**Usage:** "The config is read on every request and changed once a day, a read-write lock fits."
**Related:** lock (locking), mutex (mutual exclusion lock), starvation, thread safety (thread-safe)
**Plain:** Many may look at the same time, but whoever wants to change something needs everyone else to step back.
**Simple:** Lots of people can read a wall timetable together. To repaint it, the painter needs them all out of the way.

### condition variable
**Meaning:** A synchronization tool that lets a thread sleep until another signals that some condition may have changed. It is used with a mutex, which is released while waiting, and the condition must be rechecked after waking because wakeups can be spurious.
**Usage:** "Wait on the condition variable in a loop, not with a single if."
**Related:** mutex (mutual exclusion lock), producer-consumer pattern, spinlock, deadlock
**Plain:** A way for one part of a program to nap until another part taps it and says something changed.
**Simple:** You wait for the laundry buzzer instead of checking the machine every minute, and still look inside before unloading.

### barrier (sync barrier)
**Meaning:** A synchronization point where each thread or process in a group waits until all of them have arrived, then everyone continues. It separates phases of parallel work, and one slow or crashed participant holds up the rest.
**Usage:** "Put a barrier after loading, so no worker starts computing on half-filled data."
**Related:** parallelism (parallel computing), condition variable, thread
**Plain:** A checkpoint where all the workers wait for the last one before anyone moves on.
**Simple:** A tour guide waits at the museum exit until the whole group is there, then everyone boards.

### atomic operation (atomicity)
**Meaning:** An operation that happens as one indivisible step, so other threads or users see either the state before or after it, never a half-done one. Processors offer atomic instructions, and database transactions provide atomicity across several changes.
**Usage:** "The counter needs an atomic increment, plain plus one loses updates."
**Related:** compare-and-swap (CAS), race condition, transaction, thread safety (thread-safe)
**Plain:** An action that either happens completely or not at all, with no visible in-between.
**Simple:** A vending machine swaps coin for drink as one deal. You shouldn't lose the coin and get nothing.

### compare-and-swap (CAS)
**Meaning:** An atomic instruction that writes a new value only if the current value still equals the expected one, and reports whether it did. It is the building block of many lock-free structures, where a failed attempt is simply retried.
**Usage:** "Read the version, compute the update, then CAS it and loop if someone got there first."
**Related:** atomic operation (atomicity), lock-free, optimistic vs pessimistic locking, ABA problem
**Plain:** "Change this only if it still looks the way I last saw it", done in one uninterruptible step.
**Simple:** You erase a number on the board and write yours only if it's still the one you copied down a moment ago.

### thread safety (thread-safe)
**Meaning:** The property that code or a data structure behaves correctly when used by several threads at once, without the caller adding synchronization for its single operations. Combining several safe calls can still race.
**Usage:** "The client is documented as thread-safe, so share one instance instead of creating one per request."
**Related:** race condition, mutex (mutual exclusion lock), atomic operation (atomicity), reentrancy (reentrant function)
**Plain:** Code that still works properly when many parts of a program use it at the same time.
**Simple:** A ticket dispenser gives everyone a different number even if they grab at once. A handwritten list might not.

### shared state (shared mutable state)
**Meaning:** Data that several parts of a program, threads or services can read and change. Because any of them may alter it at any time, it is a frequent source of race conditions and hard-to-trace bugs. Limiting who may write reduces the risk.
**Usage:** "The tests fail only when run together because they share a global cache."
**Related:** race condition, immutability (immutable), message passing, lock (locking)
**Plain:** Information that many parts of a program can all change, so they can easily get in each other's way.
**Simple:** One thermostat in a shared office: everyone can turn it, and nobody knows who just did.

### immutability (immutable)
**Meaning:** The property that a value cannot be changed after it is created. Updates produce new values instead. Immutable data can be shared between threads safely and makes changes easier to track, at the cost of extra allocations unless structure is reused.
**Usage:** "Make the settings object immutable, and swap in a new one when the file changes."
**Related:** shared state (shared mutable state), thread safety (thread-safe), pure function
**Plain:** Something that, once made, is never altered. To get a different version, you make a new one.
**Simple:** A printed receipt isn't edited afterwards. A correction gets a new receipt.

### lock ordering
**Meaning:** The rule that code needing several locks always acquires them in the same agreed order. This prevents the circular waiting that causes deadlock, where one thread holds lock A and wants B while another holds B and wants A.
**Usage:** "Always lock the account with the lower ID first, that's our lock ordering for transfers."
**Related:** deadlock, mutex (mutual exclusion lock), lock (locking)
**Plain:** Everyone grabs the locks in the same sequence, so two workers can't end up each waiting for the other forever.
**Simple:** If everyone must take the plate before the fork, nobody can stand holding a fork while waiting for a plate.

### optimistic vs pessimistic locking
**Meaning:** Pessimistic locking locks data before changing it, so others wait. Optimistic locking lets everyone work and checks at save time, often with a version number, whether the data changed meanwhile, rejecting the late write. The first suits frequent conflicts, the second rare ones.
**Usage:** "Use optimistic locking on the profile form and tell the user if someone else saved first."
**Related:** lock (locking), compare-and-swap (CAS), transaction, race condition
**Plain:** Either block others before you start, or let everyone work and check for clashes when saving.
**Simple:** Taking the only printed form to your desk, versus filling in a copy and finding out at the counter that it's outdated.

### async programming (asynchronous)
**Meaning:** Writing code so that slow operations such as network or disk access are started and their results handled later, while the program does other work. It mainly helps with waiting, and does not by itself make heavy calculations faster.
**Usage:** "The handler is async, so one slow upstream call doesn't tie up the whole thread."
**Related:** async/await, event loop, promise (future), blocking vs non-blocking
**Plain:** Starting a slow task and getting on with other things until it's done.
**Simple:** You start the washing machine and read a book instead of watching the drum turn.

### synchronous vs asynchronous
**Meaning:** A synchronous operation makes the caller wait until the result is ready before continuing. An asynchronous one returns control first and delivers the result later through a callback, promise, message or similar. The same choice applies to calls between services.
**Usage:** "Make sending the email asynchronous, the signup page doesn't need to wait for it."
**Related:** blocking vs non-blocking, async programming (asynchronous), request-response pattern, message queue
**Plain:** Either you wait for the answer before doing anything else, or you carry on and get the answer later.
**Simple:** A phone call is synchronous: you both wait on the line. A text message is asynchronous: the reply comes when it comes.

### async/await
**Meaning:** Language syntax for asynchronous code: an async function can await an operation, pausing that function without blocking the thread, and resume when the result is ready. It reads like sequential code, and awaiting independent calls one by one makes them needlessly slow.
**Usage:** "You forgot the await, so you're returning the promise instead of the user."
**Related:** promise (future), coroutine, event loop, callback hell
**Plain:** Two keywords that let programmers write "wait for this, then do that" without freezing the program.
**Simple:** A recipe step saying "when the water boils, add pasta", while you're free to chop the sauce ingredients meanwhile.

### promise (future)
**Meaning:** An object standing for the result of an operation that may not have finished yet. It later succeeds with a value or fails with an error, and code can attach follow-up steps or await it. Names and details differ between languages.
**Usage:** "Start both requests, then await the two promises together."
**Related:** async/await, callback (callback function), async programming (asynchronous)
**Plain:** A stand-in for an answer that isn't there yet but will arrive, either with the result or with bad news.
**Simple:** The buzzer a food stall hands you: not your meal, but it lets you collect it when ready.

### blocking vs non-blocking
**Meaning:** A blocking call stops the calling thread until the operation completes. A non-blocking call returns right away, possibly with nothing yet, and the program learns later when it can continue. Blocking is simpler, non-blocking serves many waits with few threads.
**Usage:** "That synchronous file read is blocking the event loop."
**Related:** synchronous vs asynchronous, event loop, async programming (asynchronous)
**Plain:** Either the program stands still until something is finished, or it gets control back immediately and checks again later.
**Simple:** Queuing at a counter until your order is ready, versus taking a number and walking off.

### event loop
**Meaning:** A loop that waits for events such as input, timers or network responses and runs the matching handler code one at a time. It lets one thread juggle many waiting tasks, and a long-running handler delays all others.
**Usage:** "One huge JSON parse blocked the event loop and every request timed out."
**Related:** callback (callback function), async programming (asynchronous), single-threaded, blocking vs non-blocking
**Plain:** A program's endless round of "what happened next?", dealing with one thing and then the next.
**Simple:** A lone bartender scanning the counter, serving whoever is ready, and never stopping to chat for ten minutes.

### callback (callback function)
**Meaning:** A function passed to other code to be called later, for example when a click happens, a request finishes or each item of a list is processed. Callbacks can be synchronous or asynchronous, which affects when they run and where errors surface.
**Usage:** "Pass a callback to the upload function so we can update the progress bar."
**Related:** event loop, promise (future), callback hell, higher-order function
**Plain:** Instructions you hand over now for someone else to carry out when the right moment comes.
**Simple:** Leaving your number at the repair shop with "call me when the bike is ready".

### callback hell
**Meaning:** Code where asynchronous callbacks are nested inside one another many levels deep, making the order of execution and error handling hard to follow. Promises, async/await and named functions flatten it.
**Usage:** "Five levels of callback hell, and only two of them check for errors."
**Related:** callback (callback function), promise (future), async/await
**Plain:** Code with instructions tucked inside instructions inside instructions, until nobody can follow it.
**Simple:** "Call me when you arrive, and then, when I answer, ask your brother, and when he replies..." all in one breath.

### message passing
**Meaning:** Coordinating tasks, processes or machines by sending data as messages instead of letting them modify shared memory. It reduces locking problems, but copying has a cost and tasks can still deadlock by waiting on each other.
**Usage:** "The workers use message passing over a channel, so none of them touches the totals directly."
**Related:** actor model, shared state (shared mutable state), channel, inter-process communication (IPC)
**Plain:** Workers send each other notes instead of all scribbling on the same sheet.
**Simple:** Colleagues emailing their figures to one person who keeps the spreadsheet, rather than everyone editing it at once.

### actor model
**Meaning:** A model of concurrency where independent actors each keep private state and a mailbox, process one message at a time, and can send messages or create other actors. Erlang processes and frameworks such as Akka follow it.
**Usage:** "Each game room is an actor, so its state is never touched by two threads."
**Related:** message passing, shared state (shared mutable state), Erlang, supervisor
**Plain:** A program built from many little independent workers that keep their own notes and only talk by sending messages.
**Simple:** Office staff with their own in-trays: each handles one slip at a time and nobody rummages in another's drawer.

### producer-consumer pattern
**Meaning:** A design where producers put work items into a shared queue and consumers take them out and process them, so each side can run at its own pace. A bounded queue makes producers wait when consumers fall behind.
**Usage:** "Make the queue bounded, or a fast producer will eat all the memory."
**Related:** message passing, backpressure, thread pool, condition variable
**Plain:** One side keeps adding jobs to a line, the other keeps taking them off and doing them.
**Simple:** A conveyor belt between a baker and a packer: when the belt is full, the baker has to pause.

### daemon (background process)
**Meaning:** A long-running program that works in the background without a user interacting with it, handling requests or scheduled tasks, such as a web server or logging service. On Windows the comparable thing is called a service.
**Usage:** "The CLI is just a client, the daemon does the real work and has to be running."
**Related:** job scheduler (cron job), inter-process communication (IPC), systemd
**Plain:** A program that runs quietly with no window, waiting to do its job whenever needed.
**Simple:** The night watchman you never see, who is nevertheless there when the alarm goes off.

### job scheduler (cron job)
**Meaning:** A service that starts tasks automatically at set times or intervals, such as nightly backups or reports. A cron job is such a task on Unix-like systems. Plan for missed runs, overlapping runs, time zones and alerts on failure.
**Usage:** "The cron job ran twice because the last run hadn't finished when the next one started."
**Related:** cron expression, daemon (background process), scheduler (task scheduling), automation
**Plain:** A built-in alarm clock that starts chores on the computer by itself.
**Simple:** Setting the dishwasher to start at 2 a.m. every night without anyone pressing the button.

### scheduler (task scheduling)
**Meaning:** The part of an operating system or runtime that decides which thread or task runs next, on which core and for how long, balancing fairness, responsiveness and priority. Programs usually can't rely on a particular order.
**Usage:** "It passed a thousand times until the scheduler happened to run the reader first."
**Related:** context switch, multitasking (preemptive, cooperative), thread, priority inversion
**Plain:** The referee that decides whose turn it is on the processor.
**Simple:** A playground supervisor rotating children on the one swing, letting the urgent cases go a bit sooner.

### process vs thread
**Meaning:** A process is a running program with its own protected memory space. A thread is a line of execution inside a process that shares that memory with its sibling threads. Processes isolate failures better, threads are cheaper to create and exchange data.
**Usage:** "Each tab runs in its own process, so one crash doesn't take the whole browser down."
**Related:** thread, multiprocessing, inter-process communication (IPC), context switch
**Plain:** A process is a program running on its own. Threads are the workers inside it, sharing its things.
**Simple:** Two households have separate fridges. Flatmates in one household share a fridge, which is handy until someone eats your yogurt.

### inter-process communication (IPC)
**Meaning:** The ways separate processes, usually on one machine, exchange data and coordinate despite having separate memory: pipes, sockets, shared memory, signals and message queues. Messages from other processes should be validated, especially across privilege levels.
**Usage:** "The app and its helper talk over IPC, and the helper must check who's asking."
**Related:** process vs thread, message passing, socket, pipe
**Plain:** How two running programs talk to each other. IPC stands for inter-process communication.
**Simple:** Neighbors in separate flats can pass notes through a hatch or call each other, but can't just reach into each other's rooms.

### embarrassingly parallel
**Meaning:** Describes work that splits into independent pieces needing little or no communication, such as resizing many images or running separate simulations. It scales almost linearly with more workers, until input and output or combining results becomes the limit.
**Usage:** "Rendering the thumbnails is embarrassingly parallel, just give each worker a batch."
**Related:** parallelism (parallel computing), thread pool, multiprocessing, MapReduce
**Plain:** A job so easy to split that many workers can each do their share without ever talking to each other.
**Simple:** A thousand envelopes to stamp: hand each friend a pile and nobody needs to wait for anybody.

### memory ordering (memory model)
**Meaning:** The rules for when and in what order one thread sees another thread's memory writes, given that compilers and processors may reorder operations. A language's memory model says which synchronization, such as locks or atomics, guarantees visibility.
**Usage:** "It works on x86 but fails on ARM, that smells like a memory ordering bug."
**Related:** atomic operation (atomicity), memory barrier, race condition, happens-before
**Plain:** The rules about when changes made by one worker become visible to another, which isn't always right away or in the order written.
**Simple:** You send the parcel, then the "it's there" postcard. Without guarantees, the postcard may arrive first.

### reentrancy (reentrant function)
**Meaning:** A function is reentrant if it can safely be entered again before an earlier call has finished, for example from an interrupt, signal handler or callback. That usually means not relying on shared or static data left half updated.
**Usage:** "Don't call that logger in the signal handler, it isn't reentrant."
**Related:** thread safety (thread-safe), recursion vs iteration, signal handler, shared state (shared mutable state)
**Plain:** Code that doesn't get confused if it's started again while it's still in the middle of running.
**Simple:** A cashier interrupted mid-sale to serve someone else needs two separate tallies, or the two bills get mixed.

### thread leak (goroutine leak)
**Meaning:** Threads or goroutines that are started but never finish, often because they wait forever on a lock, channel or network call. They pile up, holding memory and other resources, until the program slows or fails.
**Usage:** "The goroutine count only goes up, something is leaking on every request."
**Related:** green thread (virtual thread, goroutine), cancellation (cancellation token), thread pool, memory leak
**Plain:** Helpers that were sent off to do something and never come back, until there are far too many of them.
**Simple:** Callers left on hold and never hung up on: eventually every phone line is taken.

### cancellation (cancellation token)
**Meaning:** Asking running work to stop in a cooperative way, typically by passing a token or context that the code checks or listens to, so it can clean up and exit. Work that never checks keeps running.
**Usage:** "Pass the cancellation token down, so the query stops when the user closes the page."
**Related:** timeout, async/await, thread leak (goroutine leak), context
**Plain:** A polite "you can stop now" signal that a running task has to notice and obey.
**Simple:** A referee's whistle: it doesn't freeze the players, they have to hear it and stop.

### debounce and throttle
**Meaning:** Two ways to limit how often code runs during rapid events. Debouncing waits until events pause for a set time before running. Throttling runs at most once per interval while events keep coming.
**Usage:** "Debounce the search box and throttle the scroll handler."
**Related:** event loop, rate limiting, callback (callback function)
**Plain:** Stopping a program from reacting to every tiny event: either wait for a pause, or react only every so often.
**Simple:** An elevator door waits until people stop coming in. A bus leaves every ten minutes however many keep arriving.
