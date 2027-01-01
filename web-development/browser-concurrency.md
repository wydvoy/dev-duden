# Concurrency in the browser

Workers, async code and threads on the web.

### multithreading (browser multithreading, threads in JavaScript)
**Meaning:** Running code on several threads in a web app. Page JavaScript runs on one main thread, so heavy work such as parsing big files or image processing is moved into web workers, which exchange data with the page by messages and can run on other CPU cores.
**Usage:** "Move the CSV parsing into a web worker so the page stays clickable."
**Related:** web worker, main thread, postMessage, SharedArrayBuffer
**Plain:** Multithreading lets a website do heavy work in the background while you keep clicking and scrolling. Without it, the page freezes until the work is done.
**Simple:** A shop with one cashier who also unpacks deliveries makes you wait. A helper in the back unpacks while the cashier keeps serving.

### single-threaded JavaScript
**Meaning:** JavaScript in a page runs on one thread with one call stack, so only one piece of your code executes at a time. Timers and network requests are handled by the browser, and their callbacks run only when the stack is empty.
**Usage:** "It's single-threaded, your timeout can't fire while that loop is still running."
**Related:** call stack, event loop, web worker, blocking the main thread
**Plain:** A web page's code does one thing at a time. Anything else waits until the current step is finished.
**Simple:** One person at one desk: phone calls and emails can arrive anytime, but they're handled one after another.

### concurrency (async concurrency in JavaScript)
**Meaning:** Having many tasks in progress at once by switching between them when they wait. In JavaScript, dozens of requests can be pending while one thread handles each result as it arrives. The code itself still doesn't run simultaneously.
**Usage:** "Start all the fetches together, the waiting overlaps even on one thread."
**Related:** event loop, promise, parallelism, Promise.all
**Plain:** The program juggles several jobs by working on one while the others are waiting for something.
**Simple:** One waiter serves six tables: while one table is still reading the menu, the waiter takes another's order.

### parallelism (parallel work in workers)
**Meaning:** Several computations actually running at the same instant on different CPU cores. In the browser this needs web workers, and it helps CPU-heavy work such as image filters. It doesn't make waiting on the network faster.
**Usage:** "Split the image into strips and give one to each worker."
**Related:** web worker, concurrency, navigator.hardwareConcurrency, worker pool
**Plain:** Several parts of the computer work at the same time on pieces of one big job.
**Simple:** Four people each painting one wall finish far sooner than one person painting all four.

### asynchronous code (async JavaScript)
**Meaning:** Code that starts an operation, such as a fetch or timer, and carries on instead of waiting. The follow-up runs later through a callback, promise or await, so the page stays responsive.
**Usage:** "The data is undefined because the fetch is async and you log before it arrives."
**Related:** promise, async/await, callback, event loop
**Plain:** The program asks for something, does other things meanwhile and comes back when the answer is there.
**Simple:** You put laundry in the machine, do the dishes and return when it beeps.

### synchronous code (blocking call)
**Meaning:** Code that runs step by step, each line finishing before the next starts. That's fine for quick work, but a slow synchronous call, such as a huge loop, holds the only thread and nothing else happens until it returns.
**Usage:** "That synchronous XHR blocks the whole tab, use fetch instead."
**Related:** asynchronous code, call stack, blocking the main thread, long task
**Plain:** The program waits for each step to finish before doing anything else. A slow step makes everything stand still.
**Simple:** A line at a single ticket window: one complicated customer and everyone behind waits.

### blocking the main thread (UI freeze)
**Meaning:** Keeping the browser's main thread busy so it can't handle input or paint. Long loops, huge renders or parsing large JSON cause it. Fixes include splitting work into small chunks, yielding between them or using a web worker.
**Usage:** "Typing lags because we filter the whole list on every keystroke and block the main thread."
**Related:** long task, web worker, Interaction to Next Paint, debounce
**Plain:** The page is so busy with one job that it can't react to clicks or scrolling for a moment.
**Simple:** A receptionist buried in one long phone call can't even nod at people arriving at the desk.

### Page Unresponsive dialog
**Meaning:** A browser warning that a tab's main thread has been busy too long, offering to wait or close the page. Typical causes are infinite loops or very heavy processing. Record a performance profile or pause in the debugger to find the code.
**Usage:** "Importing the big file triggers Page Unresponsive, that loop has to move to a worker."
**Related:** blocking the main thread, infinite loop, long task, Performance panel
**Plain:** The browser tells you a website has stopped reacting and asks whether to wait or close it.
**Simple:** Someone has been silent on the phone so long that you ask, "Should I hold on or hang up?"

### thread (browser thread)
**Meaning:** A separate line of execution inside a browser process. The main thread runs page scripts, layout and much of painting, workers run their own scripts, and a compositor thread assembles layers on screen. Web code mostly chooses between main and worker.
**Usage:** "The profile shows the time is all on the main thread, the worker is idle."
**Related:** main thread, web worker, compositor thread, renderer process
**Plain:** A thread is one stream of work inside a running program. Browsers use several, so some things continue while others are busy.
**Simple:** In a theater, the actors, lighting operator and curtain puller each follow their own cues at the same time.

### compositor thread
**Meaning:** A browser thread that combines painted layers into the final frame, often with the GPU. It can scroll and run transform and opacity animations even while the main thread is busy, which is why those properties animate smoothly.
**Usage:** "Animate transform instead of left so the compositor can handle it."
**Related:** compositing layer, main thread, reflow, GPU acceleration
**Plain:** A part of the browser that moves already drawn pieces of a page around, so scrolling stays smooth while scripts work.
**Simple:** A stagehand slides painted scenery across the stage without anyone having to repaint it.

### process model (one process per site)
**Meaning:** How a browser divides work among operating system processes: a browser process, a GPU process and separate renderer processes, typically one per site where site isolation applies. A crash or compromise in one tab then has limited reach.
**Usage:** "The embedded widget is cross-site, so it runs in its own process."
**Related:** renderer process, site isolation, browser sandbox, same-site
**Plain:** The browser runs different websites in separate compartments, so one can't easily crash or spy on another.
**Simple:** A ship with watertight compartments: a leak in one doesn't flood the rest.

### renderer process (tab process)
**Meaning:** A sandboxed browser process that parses HTML, runs JavaScript and draws the page for a site. It has no direct access to files or devices and asks the main browser process for them. Tabs of one site may share it.
**Usage:** "The renderer ran out of memory, that's why only this tab shows the crash page."
**Related:** process model, browser sandbox, site isolation, memory leak
**Plain:** The part of the browser that turns a website's code into what you see, kept in its own locked box.
**Simple:** A cook in a closed booth who gets ingredients only through a hatch, never walking into the storeroom.

### setTimeout (clearTimeout)
**Meaning:** A function that runs a callback once after at least the given number of milliseconds. It may run later if the thread is busy or the tab is hidden. It returns an ID that clearTimeout uses to cancel it.
**Usage:** "Clear the old timeout before setting a new one, that's your debounce."
**Related:** setInterval, event loop, debounce, callback
**Plain:** It tells the browser to do something after a short wait, and you can cancel it before it happens.
**Simple:** A kitchen timer you can switch off. It rings no earlier than set, but you may answer it late.

### setInterval (clearInterval)
**Meaning:** A function that queues a callback repeatedly at a set interval until clearInterval is called with its ID. Timing drifts and is slowed in background tabs. Single-page apps must clear it when the component goes away.
**Usage:** "The polling interval is never cleared, every visit to the page adds another one."
**Related:** setTimeout, polling, memory leak, requestAnimationFrame
**Plain:** It repeats an action every so often until you tell it to stop.
**Simple:** A repeating phone alarm that keeps going off each day until you turn it off.

### setTimeout 0 (zero-delay timer)
**Meaning:** A trick that schedules a callback as a new task, so it runs after the current code and pending microtasks have finished and the browser gets a chance to paint. The real delay is often a few milliseconds, longer in nested or background cases.
**Usage:** "The spinner never shows, defer the heavy part with setTimeout 0."
**Related:** event loop, task queue, queueMicrotask, requestAnimationFrame
**Plain:** It means "do this right after what you're doing now", not "do it this very instant".
**Simple:** "I'll reply as soon as I finish this sentence": quick, but only after you're done.

### queueMicrotask
**Meaning:** A function that puts a callback on the microtask queue. It runs after the current script finishes but before timers, events and rendering. Queuing microtasks endlessly blocks the page just like an infinite loop.
**Usage:** "Use queueMicrotask to batch the updates, no need for a timeout."
**Related:** microtask queue, promise, event loop, setTimeout 0
**Plain:** It schedules a tiny follow-up job to happen immediately after the current one, before the screen updates.
**Simple:** Before leaving your desk, you finish the quick note you told yourself to write, and only then answer the door.

### timer throttling (background tab throttling)
**Meaning:** Browsers delaying or batching timers in hidden or inactive tabs to save CPU and battery. A countdown built by counting ticks then falls behind, so compute from timestamps and refresh when the page becomes visible.
**Usage:** "The session countdown is wrong after switching tabs, that's throttling."
**Related:** setInterval, Page Visibility API, web worker, requestAnimationFrame
**Plain:** A website you aren't looking at is allowed to do less, so its clocks and repeated actions may run slower.
**Simple:** A shop clerk with no customers checks the door less often, to save energy.

### async race condition (out-of-order responses, stale response)
**Meaning:** A bug where an older request finishes after a newer one and overwrites current data, even though JavaScript has one thread. Cancel the old request with AbortController, or ignore any response that doesn't match the latest request.
**Usage:** "Search shows results for 'rea' after you typed 'react', abort the previous fetch."
**Related:** AbortController, debounce, stale state, TanStack Query
**Plain:** Answers come back in a different order than the questions were asked, and an old answer replaces the new one on screen.
**Simple:** You text a changed order, but the reply to your first message arrives last and you believe it's the current one.

### promise
**Meaning:** A JavaScript object representing the eventual result of an asynchronous operation. It starts pending and settles once, either fulfilled with a value or rejected with a reason, and then, catch or await let you react.
**Usage:** "You're logging the promise itself, you need to await it."
**Related:** async/await, promise chaining, fetch, event loop
**Plain:** A stand-in for a result that isn't there yet. It later turns into either the answer or an error.
**Simple:** The buzzer a food stall gives you: it isn't your meal, but it will tell you when it's ready or canceled.

### async/await
**Meaning:** Syntax for working with promises in a top-to-bottom style. An async function always returns a promise, and await pauses only that function until a promise settles, letting the rest of the page keep running. Errors can be caught with try and catch.
**Usage:** "You forgot the await, so the check passes before the user is even loaded."
**Related:** promise, try/catch, event loop, top-level await
**Plain:** A way to write code that waits for slow things, such as data from a server, while reading like simple step-by-step instructions.
**Simple:** You bookmark a recipe at "let the dough rise", do something else and continue from there when it's ready.

### Promise.all (Promise.allSettled)
**Meaning:** Helpers that wait for several promises at once. Promise.all returns all results in input order but rejects as soon as one fails; Promise.allSettled waits for every one and reports each outcome. Neither cancels the others.
**Usage:** "Use allSettled for the widgets, one broken feed shouldn't blank the dashboard."
**Related:** promise, async/await, concurrency, sequential await
**Plain:** Start several slow tasks together and continue when they're done, either giving up at the first failure or collecting every result.
**Simple:** Waiting for friends before dinner: either call it off when one cancels, or wait to hear from everyone.

### Promise.race (Promise.any)
**Meaning:** Helpers that settle early. Promise.race takes the first promise to settle, success or failure; Promise.any takes the first success and rejects only if all fail. The slower operations keep running unless you abort them.
**Usage:** "Race the request against a timeout, and abort the fetch if the timer wins."
**Related:** Promise.all, AbortController, timeout, promise
**Plain:** Start several tasks and go with whichever finishes first, or whichever succeeds first.
**Simple:** You phone three taxi companies: one version takes the first reply, even a "no", the other the first "yes".

### unhandled promise rejection
**Meaning:** A rejected promise with no catch handler. Browsers report it in the console and fire an unhandledrejection event; recent Node.js versions terminate the process by default. Await or return promises and catch errors where you can act.
**Usage:** "The server keeps restarting because of an unhandled rejection in the mail call."
**Related:** promise, try/catch, error handling, async/await
**Plain:** A background task failed and no part of the program was prepared to deal with it.
**Simple:** A smoke alarm going off in a house where nobody is assigned to respond.

### callback
**Meaning:** A function passed to other code to be called later, such as on a click, when a timer fires or when data arrives. Older asynchronous APIs rely on callbacks, and array methods call them immediately for each item.
**Usage:** "Pass a callback to the dialog so the parent knows when it's closed."
**Related:** event listener, promise, higher-order function, setTimeout
**Plain:** Instructions you hand over to be carried out when something happens.
**Simple:** Leaving your number at a shop: "call me when the part arrives."

### callback hell (pyramid of doom)
**Meaning:** Many asynchronous callbacks nested inside one another, producing deeply indented code with repeated error handling. Named functions, promises or async/await flatten it.
**Usage:** "This upload script is pure callback hell, rewrite it with async/await."
**Related:** callback, promise chaining, async/await, refactoring
**Plain:** Code where each step is tucked inside the previous one until it's very hard to follow.
**Simple:** Russian nesting dolls: to reach the last step, you open one doll inside another inside another.

### promise chaining (.then, .catch, .finally)
**Meaning:** Linking steps by calling then on a promise; each returns a new promise that receives the previous handler's result. catch handles errors from earlier steps, and finally runs either way. Forgetting to return inside then breaks the chain.
**Usage:** "Add a return in that then, the next step gets undefined."
**Related:** promise, async/await, error handling, fetch
**Plain:** Setting up a series of steps, each starting when the one before finishes, with one place to catch problems.
**Simple:** A relay race: each runner starts on receiving the baton, and a coach steps in if it's dropped.

### sequential await (request waterfall in code)
**Meaning:** Awaiting independent operations one after another, so each starts only when the previous one finishes and the times add up. Start them first and await them together with Promise.all, unless one needs another's result.
**Usage:** "User, orders and settings don't depend on each other, stop awaiting them one by one."
**Related:** Promise.all, async/await, network waterfall, latency
**Plain:** The program fetches things one at a time when it could have asked for all of them at once.
**Simple:** Waiting for the kettle to boil before even putting the bread in the toaster.

### async iteration (for await...of)
**Meaning:** A loop that consumes values arriving over time, such as chunks from a stream or pages from a paginated API. It waits for each item before running the loop body and works with async iterables and async generators.
**Usage:** "Loop over the response stream with for await and append each chunk."
**Related:** async generator, ReadableStream, iterator, pagination
**Plain:** A way to handle items one by one as they show up, without needing them all first.
**Simple:** Eating sushi from a conveyor belt: you take each plate as it arrives instead of waiting for the whole meal.

### top-level await
**Meaning:** Using await directly in an ES module, outside any function. Modules that import it wait until it resolves before running, so a slow or failing call there can delay or break app startup.
**Usage:** "The config module uses top-level await, so everything importing it waits for that fetch."
**Related:** ES modules, async/await, dynamic import, module graph
**Plain:** A file can wait for something to load before other files that depend on it start working.
**Simple:** A shop doesn't open its doors until the morning delivery has been put on the shelves.

### concurrency limit (request pool)
**Meaning:** Capping how many asynchronous jobs run at once, for example five uploads, with a new one starting as another finishes. It avoids hitting rate limits, running out of memory or flooding a server.
**Usage:** "Don't fire 2,000 requests in one Promise.all, limit it to ten at a time."
**Related:** rate limiting, Promise.all, worker pool, backpressure
**Plain:** Only a few tasks are allowed to run at the same time, and the rest wait their turn.
**Simple:** A swimming pool lets in the next person only when someone leaves.

### SharedArrayBuffer
**Meaning:** A block of memory that the main thread and workers can access at the same time, without copying. Browsers allow it only on cross-origin isolated pages, set up with the COOP and COEP headers, and access needs coordination with Atomics.
**Usage:** "SharedArrayBuffer is undefined, we're missing the isolation headers."
**Related:** Atomics, web worker, cross-origin isolation, WebAssembly
**Plain:** A piece of memory several background workers can use together instead of sending copies to each other.
**Simple:** One shared whiteboard that everyone writes on, instead of passing photocopies around.

### Atomics
**Meaning:** A JavaScript object with operations on shared memory that can't be interrupted halfway, such as adding to a counter, plus wait and notify for coordination between workers. Blocking wait isn't allowed on a page's main thread.
**Usage:** "Use Atomics.add for the progress counter or workers will lose increments."
**Related:** SharedArrayBuffer, web worker, race condition, mutex
**Plain:** Safe tools for several workers to change the same memory without stepping on each other.
**Simple:** A ticket dispenser gives each person one number in a single pull, so two people never get the same one.

### worker pool
**Meaning:** A fixed set of web workers or Node.js worker threads that stay alive and take jobs from a queue. It avoids the cost of starting a worker per task and limits how many run at once, often based on the number of cores.
**Usage:** "Create four workers once and reuse them for all the thumbnails."
**Related:** web worker, worker_threads, job queue, navigator.hardwareConcurrency
**Plain:** A small team of background helpers that is kept ready and handed one job after another.
**Simple:** A car wash with three bays: the next car drives into whichever bay becomes free.

### module worker (type: module)
**Meaning:** A web worker created with the type: "module" option, so its script is an ES module that can use import statements. Bundlers such as Vite can then split and bundle worker code like other modules.
**Usage:** "Make it a module worker, then you can import the parser instead of using importScripts."
**Related:** web worker, ES modules, importScripts, code splitting
**Plain:** A background script that can bring in other pieces of code the same modern way the rest of the app does.
**Simple:** A remote employee who gets the same shared toolbox as the office, not a separate pile of loose tools.

### nested worker and inline worker (blob worker)
**Meaning:** A nested worker is started by another worker, where the browser supports it. An inline worker is built from a code string turned into a Blob URL, so no separate file is needed; a Content Security Policy must then allow blob workers.
**Usage:** "The inline worker fails in production because our CSP blocks blob URLs."
**Related:** web worker, Blob, Content Security Policy, object URL
**Plain:** Background helpers can be started by other helpers, or made on the spot from code the page already holds.
**Simple:** A contractor hires a subcontractor, or writes the job instructions on a slip and hands them to a temp.

### Comlink (worker RPC)
**Meaning:** A small library that wraps postMessage in a proxy, so functions in a web worker can be called like async functions from the page. Arguments are still copied or transferred behind the scenes. RPC means remote procedure call.
**Usage:** "With Comlink we just await the worker method, no more message type switch."
**Related:** web worker, postMessage, Proxy, structured clone
**Plain:** A helper package that makes talking to a background worker look like calling an ordinary function.
**Simple:** Instead of writing and mailing forms to another department, you pick up a phone and just ask.

### OffscreenCanvas
**Meaning:** A canvas that isn't tied to the DOM and can be rendered in a web worker, including 2D and WebGL contexts. A visible canvas can hand over its control, so drawing continues even while the main thread is busy.
**Usage:** "Render the chart with OffscreenCanvas in a worker, scrolling stays smooth."
**Related:** canvas, web worker, WebGL, transferable objects
**Plain:** A drawing surface that a background worker can paint on, so heavy graphics don't slow down the page.
**Simple:** An artist paints in a back room while the front desk keeps greeting visitors.

### MessageChannel (MessagePort)
**Meaning:** An API that creates two linked ports; a message sent into one arrives at the other. Transferring a port to an iframe or worker gives two parties a private line without routing everything through the global message event.
**Usage:** "Pass one port to the iframe and keep the other, then you don't filter messages by origin every time."
**Related:** postMessage, web worker, iframe, transferable objects
**Plain:** A private two-way pipe between two parts of a web app that run separately.
**Simple:** Two cups joined by a string: hand one to a friend and only you two can talk through it.

### DataCloneError
**Meaning:** The error thrown when postMessage or structuredClone meets a value that can't be copied, such as a function or a DOM node. Send plain data instead and rebuild behavior on the other side.
**Usage:** "DataCloneError because the object you post still has a callback on it."
**Related:** structured clone, postMessage, serialization, web worker
**Plain:** The browser couldn't make a copy of something you tried to send to a background worker.
**Simple:** You can fax a picture of a hammer, but the other side can't hit nails with it.

### worker termination (worker.terminate)
**Meaning:** Stopping a web worker from outside with worker.terminate(), which ends it immediately without letting it finish or clean up. A worker can close itself with close(). Terminate unused workers to free memory, or to cancel a long computation.
**Usage:** "If the user cancels, terminate the worker and spin up a fresh one."
**Related:** web worker, worker pool, memory leak, AbortController
**Plain:** Switching off a background helper at once, even in the middle of its job.
**Simple:** Pulling the plug on a machine: it stops right away, and whatever was half made stays unfinished.

### importScripts
**Meaning:** A function in classic web workers and service workers that loads and runs one or more scripts synchronously in the worker's global scope. Module workers can't use it and use import instead.
**Usage:** "importScripts throws here because the worker was created with type module."
**Related:** web worker, module worker, service worker, ES modules
**Plain:** An older way for a background script to pull in other code files before carrying on.
**Simple:** Before starting, a handyman fetches extra tools from the van and waits until they're all in hand.

### Prioritized Task Scheduling API (scheduler.postTask)
**Meaning:** A browser API for scheduling work with a priority: user-blocking, user-visible or background. Tasks can be delayed, canceled or reprioritized, which helps keep input responsive. Check support and provide a fallback.
**Usage:** "Post the analytics work as a background task so it stays out of the way of clicks."
**Related:** event loop, long task, requestIdleCallback, scheduler.yield
**Plain:** A way for a website to tell the browser which jobs are urgent and which can wait.
**Simple:** A hospital triage desk sorts patients so urgent cases are seen before routine checkups.

### worker_threads (Node.js worker threads)
**Meaning:** A Node.js module for running JavaScript on additional threads inside one process, each with its own event loop. It suits CPU-heavy work in servers, such as hashing or image processing, which would otherwise stall other requests.
**Usage:** "Move the report generation into worker_threads, it's freezing the API."
**Related:** event loop, worker pool, libuv thread pool, Node.js cluster module
**Plain:** A way for a JavaScript server to do heavy calculations on the side while it keeps answering visitors.
**Simple:** A clerk passes a long sum to a colleague and keeps serving the counter.

### Node.js cluster module
**Meaning:** A Node.js module that forks several copies of a server process that share a listening port, so requests spread across CPU cores. Processes don't share memory, so sessions and caches belong in an external store. Many deployments use containers instead.
**Usage:** "Sessions vanish at random since we clustered, they're stored in each process's memory."
**Related:** worker_threads, load balancing, process manager, horizontal scaling
**Plain:** It runs several copies of the same server program so a computer with multiple processor cores can serve more people.
**Simple:** Opening several checkout counters behind one entrance: each works alone with its own notepad.

### libuv thread pool (UV_THREADPOOL_SIZE)
**Meaning:** A small set of background threads inside Node.js, provided by libuv, that runs file operations, dns.lookup, compression and some crypto functions. Network sockets don't use it. UV_THREADPOOL_SIZE changes its size, which is 4 by default.
**Usage:** "Password hashing fills the libuv pool, so file reads queue up behind it."
**Related:** event loop, non-blocking I/O, worker_threads, libuv
**Plain:** Node.js has a few hidden helpers for certain slow jobs. If they're all busy, the next job waits.
**Simple:** A restaurant with four dishwashers: a fifth load of plates sits until one of them is free.

### blocking the event loop (Node.js)
**Meaning:** Running long synchronous work on a Node.js server's main thread, such as big loops, huge JSON parsing or sync file calls. Every other request waits meanwhile. Use async APIs, split the work or move it to workers or a job queue.
**Usage:** "One export request blocks the event loop and the whole API stops answering."
**Related:** event loop, worker_threads, non-blocking I/O, job queue
**Plain:** One slow task on the server makes every other visitor wait, because the server handles their requests one step at a time.
**Simple:** A single receptionist stops to count a jar of coins while the phones ring unanswered.

### process.nextTick and setImmediate
**Meaning:** Two Node.js scheduling functions. process.nextTick runs a callback as soon as the current operation ends, ahead of promises queued there and any I/O. setImmediate runs in the event loop's check phase, after pending I/O has been polled.
**Usage:** "Recursive nextTick starves I/O, use setImmediate for that loop."
**Related:** event loop, microtask queue, setTimeout, libuv
**Plain:** Two ways to tell a server "do this soon". One cuts to the front of the line, the other lets waiting input be handled first.
**Simple:** "Before anything else, jot this down" versus "do it after you've checked the inbox".

### non-blocking I/O
**Meaning:** Starting a network or disk operation and continuing with other work until the result is ready, instead of waiting idle. It lets one Node.js thread handle many connections. I/O means input and output.
**Usage:** "The server is mostly waiting on the database, non-blocking I/O handles that fine."
**Related:** event loop, asynchronous code, libuv, concurrency
**Plain:** The server doesn't stand around waiting for slow things like the database. It helps others and comes back when the data arrives.
**Simple:** A waiter puts your order in and serves other tables instead of standing at the kitchen door.

### child process (child_process, spawn)
**Meaning:** A separate operating system process started from Node.js, for example to run a video converter or a shell tool, with functions such as spawn, execFile and fork. Never build shell commands from user input.
**Usage:** "Spawn the converter with an argument array and read its progress from stderr."
**Related:** command injection, stream, worker_threads, exit code
**Plain:** A server program starts another program to do a job and listens for its results.
**Simple:** You hire an outside specialist, hand over written instructions and wait for their report.
