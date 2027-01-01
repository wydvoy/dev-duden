# Concurrency and performance

Threads, responsiveness and speed in desktop apps.

### thread
**Meaning:** A separate path of execution inside an app's process that shares the same memory as the others. A desktop app has one thread for its windows and adds more for slow work, then passes results back before changing anything on screen.
**Usage:** "The export runs on its own thread, but the progress bar update has to go back to the UI thread."
**Related:** UI thread (main thread), multithreading, thread pool
**Plain:** A thread is one line of work inside a running program. A program with several can do one job while you keep using it for another.
**Simple:** In a small shop, one worker stays at the counter talking to you while another packs orders in the back.

### multithreading
**Meaning:** Using several threads in one app so that slow work such as importing files or rendering an export runs beside the interface. The window keeps repainting and reacting, but shared data needs protection and only the UI thread may update controls.
**Usage:** "The window says 'Not Responding' during import, we need multithreading for the parsing."
**Related:** UI thread (main thread), background thread (worker thread), race condition (data race), async/await (desktop)
**Plain:** The program works on more than one thing at once, so it doesn't freeze while doing something long.
**Simple:** A receptionist keeps greeting visitors while a colleague sorts the big pile of mail.

### UI thread (main thread)
**Meaning:** The thread that runs the window's event loop, handles input and draws the interface. In most desktop toolkits only it may touch windows and controls, and any long task on it freezes the app.
**Usage:** "Never call the server from the UI thread, one slow response and the whole window hangs."
**Related:** event loop (main loop), background thread (worker thread), thread affinity (UI objects)
**Plain:** The one line of work in a program that looks after what you see and click. If it is busy elsewhere, the window stops reacting.
**Simple:** The only cashier at a register: if they leave to fetch stock, the whole line stands still.

### background thread (worker thread)
**Meaning:** A thread that does slow work such as disk access, hashing or image processing away from the UI thread. It reports progress and results back through the toolkit's dispatch mechanism instead of touching controls itself.
**Usage:** "Generate the thumbnails on a worker thread and post each one back to the list."
**Related:** UI thread (main thread), thread pool, progress reporting (IProgress)
**Plain:** A helper inside the program that does the slow jobs out of sight, so the screen stays usable.
**Simple:** A baker in the back room prepares dough and passes finished loaves to the front, without ever serving customers.

### thread pool
**Meaning:** A set of reusable threads managed by the runtime or OS that picks up short jobs from a queue, avoiding the cost of creating a thread each time. Blocking pool threads with long waits can stall other background work in the app.
**Usage:** "Don't park a forever loop on the thread pool, give it a dedicated thread."
**Related:** Task (Task.Run), job queue (task queue), background thread (worker thread)
**Plain:** A small team of helpers kept ready inside the program, each taking the next small job when free.
**Simple:** A taxi stand: cars wait, take the next passenger and return, instead of a new car being built for every ride.

### thread safety
**Meaning:** Code being correct even when several threads call it at the same time. In desktop apps this matters for caches, settings and document models shared between the UI and workers, usually solved with locks, immutable data or passing messages.
**Usage:** "That dictionary isn't thread-safe, the indexer and the UI both write to it."
**Related:** race condition (data race), mutex (lock), thread affinity (UI objects)
**Plain:** A piece of a program is safe to share if several helpers can use it at once without making a mess.
**Simple:** A ticket machine that never gives two people the same number, even when both press at once.

### cross-thread operation not valid
**Meaning:** The Windows Forms error raised, notably under the debugger, when code changes a control from a thread other than the one that created it. The fix is to marshal the update to the UI thread, for example with Control.Invoke or BeginInvoke.
**Usage:** "You're setting label.Text from the worker, that's why you get the cross-thread exception."
**Related:** UI thread (main thread), thread affinity (UI objects), progress reporting (IProgress)
**Plain:** An error that says a background helper tried to change the screen directly, which only the screen's own worker may do.
**Simple:** A guest walks into the kitchen to rearrange the pans and is told to ask the chef instead.

### async/await (desktop)
**Meaning:** Language syntax that lets an event handler wait for a file, network call or timer without blocking the UI thread. The method pauses at await and resumes later, while the window stays responsive. It does not by itself move CPU-heavy work elsewhere.
**Usage:** "Make the click handler async and await the download, so the window doesn't freeze."
**Related:** Task (Task.Run), UI thread (main thread), sync over async (.Result deadlock)
**Plain:** A way of writing 'start this, and come back when it is done' so the program keeps reacting in the meantime.
**Simple:** You put laundry in the machine and read a book until it beeps, instead of staring at the drum.

### async void
**Meaning:** An async C# method that returns nothing awaitable. The caller cannot await it or catch its exceptions, which surface on the UI thread and can crash the app. It is meant for event handlers, which should catch errors inside.
**Usage:** "This async void save crashed the app, make it return a Task and await it."
**Related:** async/await (desktop), Task (Task.Run), unhandled exception
**Plain:** A job started without any way to hear back when it finishes or fails, so a failure can bring down the program.
**Simple:** Sending someone on an errand without a phone: you never learn whether it went wrong until trouble lands on you.

### Task (Task.Run)
**Meaning:** The .NET object representing work in progress that may later return a value or an error. Desktop code uses Task.Run to push CPU-heavy work to a pool thread and awaits the result, returning to the UI thread to show it.
**Usage:** "Wrap the image filter in Task.Run and await it before updating the preview."
**Related:** async/await (desktop), thread pool, cancellation (CancellationToken)
**Plain:** A receipt for a job that is still running. The program can check it later to get the result or learn what went wrong.
**Simple:** The pickup slip from a photo lab: you carry on with your day and collect the prints when ready.

### ConfigureAwait(false)
**Meaning:** A .NET call telling an await that it need not resume on the captured context, such as the UI thread. It suits library code that touches no controls. In code that updates the interface after the await, it causes cross-thread errors.
**Usage:** "Add ConfigureAwait(false) in the file library, but not in the view model that updates the list."
**Related:** async/await (desktop), sync over async (.Result deadlock), UI thread (main thread)
**Plain:** A note in the code saying that after waiting, any helper may finish the job, not necessarily the one looking after the screen.
**Simple:** Telling a courier that any colleague may sign for the parcel, which is fine unless only you can open it.

### sync over async (.Result deadlock)
**Meaning:** Blocking on an asynchronous operation with .Result or .Wait(). On a UI thread it can deadlock: the thread waits for the task, while the task waits to resume on that same thread. Awaiting all the way up avoids it.
**Usage:** "The app hangs on Save because someone called .Result in the click handler."
**Related:** async/await (desktop), ConfigureAwait(false), deadlock (frozen app)
**Plain:** The program stops to wait for an answer that can only be delivered to the very part that is stopped, so nothing ever happens.
**Simple:** You block the doorway waiting for a delivery, and the delivery can't get in because you're standing there.

### Grand Central Dispatch (GCD, DispatchQueue)
**Meaning:** Apple's system for running blocks of code from queues on threads it manages. Mac apps send slow work to a background queue and return to the main queue to update the interface. Serial queues run one block at a time, concurrent ones several.
**Usage:** "Do the parsing on a global queue, then dispatch to main before reloading the table."
**Related:** operation queue (NSOperationQueue), main actor (@MainActor), thread pool
**Plain:** A helper built into Apple computers that hands out a program's jobs to workers for you, in lines called queues.
**Simple:** A dispatcher at a depot takes delivery slips and gives each to a free driver, so you never hire drivers yourself.

### main actor (@MainActor)
**Meaning:** Swift's representation of the main thread as an actor. Marking a type or function with @MainActor makes the compiler ensure it runs there, so interface code and the state it reads are not touched from background work by mistake.
**Usage:** "Mark the view model @MainActor and the compiler will flag the background update."
**Related:** Swift concurrency (actors, Sendable), UI thread (main thread), Grand Central Dispatch (GCD, DispatchQueue)
**Plain:** A label in Apple's programming language that says this code must only be run by the worker in charge of the screen.
**Simple:** A sign on a control panel reading 'shift leader only', checked before anyone gets near it.

### Swift concurrency (actors, Sendable)
**Meaning:** Swift's built-in model for concurrent code, with async/await, tasks and actors that protect their own data. The Sendable protocol marks values safe to pass between them, letting the compiler find many data races before the Mac app runs.
**Usage:** "Enabling strict concurrency turned up a class shared across tasks that isn't Sendable."
**Related:** main actor (@MainActor), race condition (data race), Grand Central Dispatch (GCD, DispatchQueue)
**Plain:** Tools in Apple's programming language that stop different parts of a program from stepping on each other's information.
**Simple:** Each clerk keeps their own files and answers requests one at a time, and only copies safe to share leave the desk.

### operation queue (NSOperationQueue)
**Meaning:** A Cocoa queue of operation objects, called OperationQueue in Swift. It can limit how many run at once, order them by dependencies and cancel pending ones. Running operations must check for cancellation and stop themselves.
**Usage:** "Make the upload operation depend on the compress operation and cancel both from one button."
**Related:** Grand Central Dispatch (GCD, DispatchQueue), job queue (task queue), cancellation (CancellationToken)
**Plain:** An organized waiting line of jobs, where some must wait for others and jobs can be called off.
**Simple:** On a building site, painting can't start until plastering is done, and the foreman can cancel jobs not yet begun.

### web worker (Electron renderer)
**Meaning:** A browser thread used inside an Electron or webview window to run heavy JavaScript away from the page. It cannot touch the DOM and talks to the page by posting messages, which keeps scrolling and typing smooth.
**Usage:** "Move the Markdown parsing into a web worker, typing lags on big notes."
**Related:** worker threads (Node.js), structured clone (object could not be cloned), UI thread (main thread)
**Plain:** A hidden helper for the web page inside a program that does heavy thinking while the page stays responsive.
**Simple:** A translator in a side room gets pages slipped under the door and passes results back, while you keep chatting.

### worker threads (Node.js)
**Meaning:** A Node.js module for running JavaScript on additional threads within a process. In Electron it keeps CPU-heavy work such as hashing or indexing from blocking the main process, whose event loop every window and menu depends on.
**Usage:** "The menu freezes while we hash files in main, move that into a worker thread."
**Related:** web worker (Electron renderer), multi-process architecture, UI thread (main thread)
**Plain:** Extra helpers for programs built with JavaScript, so a long calculation doesn't stall everything else.
**Simple:** The manager hands a long inventory count to an assistant and stays free to answer the phone.

### concurrency vs parallelism
**Meaning:** Concurrency is handling several tasks over the same period, possibly by switching between them on one thread. Parallelism is running them at the same instant on different cores. Async file loading gives a desktop app concurrency; splitting an export across cores gives parallelism.
**Usage:** "Async keeps the window alive, but the render won't get faster without real parallelism."
**Related:** async/await (desktop), multithreading, thread pool
**Plain:** One way is juggling several jobs by switching between them. The other is truly doing them at the same time.
**Simple:** One chef switching between two pots is concurrency. Two chefs each stirring a pot is parallelism.

### race condition (data race)
**Meaning:** A bug where the outcome depends on timing, for example two windows or threads saving the same setting, or a late search result replacing a newer one. A data race is the narrower case of unsynchronized access to the same memory with at least one write.
**Usage:** "Old search results overwrite new ones, classic race condition, cancel the previous request."
**Related:** thread safety, mutex (lock), cancellation (CancellationToken)
**Plain:** Two things happen in an order nobody controls, and sometimes the wrong one wins.
**Simple:** You send two letters with different addresses for a party, and the older one arrives last.

### deadlock (frozen app)
**Meaning:** Two or more threads each wait for something the other holds, so neither can continue. If the UI thread is one of them, the window stops responding while using almost no CPU. Taking locks in one fixed order and never blocking the UI helps prevent it.
**Usage:** "CPU is at zero and the app is hung, grab a dump and look for a deadlock."
**Related:** mutex (lock), sync over async (.Result deadlock), UI thread (main thread)
**Plain:** Parts of a program are stuck waiting for each other forever, so it looks frozen.
**Simple:** Two people in a narrow hallway each insist the other must step back first.

### mutex (lock)
**Meaning:** A synchronization object that only one thread can hold at a time, used to protect data such as a shared cache or document model. Keep the locked section short, and avoid waiting for a lock on the UI thread.
**Usage:** "Take the lock, copy the list and release it before you draw anything."
**Related:** deadlock (frozen app), thread safety, named mutex (single-instance mutex)
**Plain:** A lock around shared information. Only the helper holding it may make changes, and the others wait their turn.
**Simple:** A talking stick in a meeting: only the person holding it speaks, then passes it on.

### named mutex (single-instance mutex)
**Meaning:** A mutex with a name that other processes can open, unlike an ordinary in-process lock. A Windows app can create one at startup and, if it already exists, treat itself as a second copy, pass its arguments to the first and exit.
**Usage:** "Check the named mutex first, otherwise double-clicking a file opens a whole second app."
**Related:** mutex (lock), single-instance app, pipe (named pipe, anonymous pipe)
**Plain:** A system-wide marker a program puts up so that a second copy can tell one is already running.
**Simple:** An 'occupied' sign on a meeting room: a second group sees it and doesn't set up in there.

### semaphore
**Meaning:** A synchronization object holding a count of free slots. Each worker takes a slot before starting and returns it afterwards, so a desktop app can cap how many downloads, uploads or image conversions run at once.
**Usage:** "Put a semaphore with four slots around the uploads so we don't saturate the connection."
**Related:** mutex (lock), job queue (task queue), thread pool
**Plain:** A counter that allows only a set number of jobs to run at the same time. Others wait until one finishes.
**Simple:** A parking lot with four spaces: a fifth car waits at the barrier until someone leaves.

### atomic operation (interlocked)
**Meaning:** An update that other threads can never see half done, such as incrementing a counter with .NET's Interlocked class or C++ atomics. It avoids a lock for single values, but several related values still need broader synchronization.
**Usage:** "Use Interlocked.Increment for the processed-files counter, plain ++ loses updates."
**Related:** race condition (data race), mutex (lock), thread safety
**Plain:** A tiny change that happens all in one step, so two helpers can't trip over each other while making it.
**Simple:** A click counter at a door adds one per press, even if two guards press almost together.

### producer-consumer queue
**Meaning:** A thread-safe queue where some code adds work and one or more workers take it off and process it. It lets the interface stay quick while scanning or saving happens at its own pace; a size limit stops a fast producer filling memory.
**Usage:** "The watcher pushes changed files into a queue and one worker indexes them."
**Related:** job queue (task queue), thread pool, background thread (worker thread)
**Plain:** One part of a program puts jobs in a line and another part works through them, so neither has to wait for the other.
**Simple:** Waiters clip orders on a rail and cooks take them down one by one.

### job queue (task queue)
**Meaning:** A list of pending user-level work, such as exports, uploads or renders, processed in order with a status for each item. Desktop apps often show it in a panel with progress, pause and cancel, and save it so work survives a restart.
**Usage:** "Queue the renders and persist the list, people close the app halfway through a batch."
**Related:** producer-consumer queue, progress reporting (IProgress), cancellation (CancellationToken)
**Plain:** A to-do list inside a program: long jobs wait their turn and you can see how far each one is.
**Simple:** A print queue where five documents wait and you can delete the one you no longer need.

### timer (UI timer vs background timer)
**Meaning:** A repeating or delayed callback. A UI timer fires on the UI thread, so it may update controls but is delayed when that thread is busy. A background timer fires on another thread and must marshal any screen changes back.
**Usage:** "Use the UI timer for the clock label, the thread timer throws when it touches it."
**Related:** UI thread (main thread), polling vs events, battery impact (energy usage)
**Plain:** An alarm inside a program that runs something later or again and again, either by the screen's worker or by a helper.
**Simple:** A kitchen timer you watch yourself, versus asking a roommate to check the oven and then tell you.

### idle processing (idle callback)
**Meaning:** Running low-priority work, such as refreshing button states or precomputing previews, only when the event queue has nothing waiting. Each slice must be short, because the callback usually runs on the UI thread and new input has to wait for it.
**Usage:** "Spell-check the rest of the document in idle time, one paragraph per slice."
**Related:** event loop (main loop), responsiveness (UI latency), background thread (worker thread)
**Plain:** The program does small chores while you aren't doing anything, and stops as soon as you are.
**Simple:** A shop assistant tidies shelves between customers, one box at a time so nobody waits.

### debounce
**Meaning:** Delaying an action until events have stopped for a short time, restarting the wait on each new event. Desktop apps debounce search-as-you-type, autosave, window resizing and file change notifications to do the work once instead of many times.
**Usage:** "Debounce the search box by 300 milliseconds so we don't query on every keystroke."
**Related:** throttling (event throttling), file watcher (FileSystemWatcher, FSEvents, inotify), responsiveness (UI latency)
**Plain:** Wait until you've finished typing or dragging before the program reacts.
**Simple:** An elevator door waits until people stop stepping in, then closes once.

### throttling (event throttling)
**Meaning:** Limiting how often a handler runs while events keep arriving, for example at most once per frame during scrolling or mouse movement. Unlike debouncing, it keeps responding during the stream at a steady rate.
**Usage:** "Throttle the mouse-move handler, it repaints the whole chart hundreds of times a second."
**Related:** debounce, event handler (event listener), CPU usage (idle CPU)
**Plain:** The program reacts to a flood of signals only so many times per second, which keeps it smooth.
**Simple:** A sports commentator gives an update every ten seconds, not after every single footstep.

### cancellation (CancellationToken)
**Meaning:** A way to ask a long-running operation to stop. In .NET a CancellationToken is passed into the work, which checks it and exits cooperatively, cleaning up partial files. A Cancel button that only hides the dialog leaves the work running.
**Usage:** "Pass the token down to the file copy so Cancel actually stops it."
**Related:** Task (Task.Run), progress reporting (IProgress), timeout
**Plain:** A polite 'please stop' that a long job checks for, so you can abort it without leaving a mess.
**Simple:** A lifeguard's whistle: swimmers hear it and head for the ladder, rather than vanishing on the spot.

### timeout
**Meaning:** The longest time an app waits for a helper process, device or server before giving up. Without one, a silent peer can leave a spinner forever. The app should report what failed and let the user retry or cancel.
**Usage:** "The scanner driver never answers when it's unplugged, add a timeout and show a message."
**Related:** cancellation (CancellationToken), child process (subprocess), network drive (mapped drive, SMB share)
**Plain:** A limit on waiting: if no answer comes in time, the program stops waiting and tells you.
**Simple:** You ring a doorbell, count to thirty and leave a note instead of standing there all day.

### progress reporting (IProgress)
**Meaning:** Sending status from background work to the interface, such as percent done or the current file. In .NET, IProgress<T> with the Progress<T> class captures the UI context when created, so updates arrive safely on the UI thread.
**Usage:** "Give the import an IProgress so the bar moves instead of sitting at zero."
**Related:** background thread (worker thread), cancellation (CancellationToken), UI thread (main thread)
**Plain:** The helper doing a long job sends back updates, so the screen can show how far it has got.
**Simple:** A moving company texts 'half the boxes loaded' so you don't have to keep walking over to look.

### re-entrancy (DoEvents problem)
**Meaning:** A handler being started again before its earlier run has finished, for instance when code pumps messages with Application.DoEvents or awaits mid-operation and the user clicks twice. Disabling the control or tracking a busy flag prevents overlapping runs.
**Usage:** "Double-clicking Export starts it twice, the await lets the second click back in."
**Related:** event loop (main loop), async/await (desktop), event handler (event listener)
**Plain:** A job gets started a second time while the first is still half done, and the two get tangled.
**Simple:** While you're still filling in a form, someone hands you the same form again and you mix up the answers.

### thread affinity (UI objects)
**Meaning:** The rule that certain objects may only be used by the thread that created them. Windows, controls and many COM objects have it, so background code must hand work to that thread through a dispatcher or invoke call.
**Usage:** "This clipboard object has thread affinity, you can't read it from the pool thread."
**Related:** UI thread (main thread), cross-thread operation not valid, thread safety
**Plain:** Some things in a program belong to one particular worker, and only that worker may handle them.
**Simple:** A rental car with one named driver: friends can ask to go somewhere, but only that driver takes the wheel.

### thread priority
**Meaning:** A hint telling the OS scheduler which threads should get CPU time first. Lowering indexing or export threads keeps typing and audio smooth. Raising priorities widely can starve other work, and a low-priority thread holding a lock can delay the UI.
**Usage:** "Run the indexer at below-normal priority so the editor doesn't stutter."
**Related:** quality of service (QoS class), background thread (worker thread), efficiency cores (P-cores and E-cores, EcoQoS)
**Plain:** A way of saying which jobs inside the computer are more urgent than others.
**Simple:** In a clinic, the urgent patient is seen before the routine check-up, which still happens later.

### quality of service (QoS class)
**Meaning:** A label on macOS work, such as user-interactive, user-initiated, utility or background, that tells the system how urgent it is. The system uses it to set CPU priority, choose core types and save energy.
**Usage:** "Tag the photo analysis as utility so it doesn't spin up the performance cores."
**Related:** Grand Central Dispatch (GCD, DispatchQueue), thread priority, battery impact (energy usage)
**Plain:** A Mac program marks each job as urgent or not, so the computer can spend its power wisely.
**Simple:** Choosing express or standard shipping: both arrive, but only the urgent parcel gets the fast truck.

### efficiency cores (P-cores and E-cores, EcoQoS)
**Meaning:** Many CPUs mix fast performance cores (P-cores) with lower-power efficiency cores (E-cores). The scheduler places work using priority hints; on Windows, EcoQoS marks a process or thread as fine to run efficiently, which suits background tasks in desktop apps.
**Usage:** "Mark the sync process with EcoQoS so the laptop fan stays quiet."
**Related:** quality of service (QoS class), thread priority, battery impact (energy usage)
**Plain:** Many processors have some strong parts and some economical parts. Unhurried jobs can go to the economical ones.
**Simple:** A household uses the big oven for the feast and the small toaster oven for one roll.

### responsiveness (UI latency)
**Meaning:** How quickly the app visibly reacts to clicks, typing and window changes. It depends mostly on keeping the UI thread free. Feedback within about a tenth of a second feels immediate, and longer work needs a progress indicator.
**Usage:** "The save itself can take a while, but the button has to react immediately."
**Related:** UI thread (main thread), latency (input lag), progress reporting (IProgress)
**Plain:** Whether a program feels quick and lively when you use it, even if big jobs take a while.
**Simple:** A good shop assistant says 'one moment' right away, even when fetching your order takes five minutes.

### latency (input lag)
**Meaning:** The delay from a key press, click or pen stroke to the change appearing on screen. Slow handlers, extra buffering, process hops and vertical sync add up, and it is especially noticeable in text editors and drawing apps.
**Usage:** "There's visible input lag when drawing, we're going through three frames of buffering."
**Related:** responsiveness (UI latency), double buffering (flicker reduction), IPC overhead (serialization cost)
**Plain:** The short wait between doing something and seeing it happen.
**Simple:** Clapping in a large hall and hearing the echo a moment later: the gap is what bothers you.

### startup time (launch performance)
**Meaning:** The time from launching an app until its first useful window can be used. Loading libraries, starting a runtime or webview, reading settings and checking servers add to it, so non-essential work should be deferred until after the window appears.
**Usage:** "Lazy-load the plugins, they add two seconds before the window even shows."
**Related:** cold start vs warm start, app startup (launch sequence), performance budget (regression gate)
**Plain:** How long you wait after opening a program before you can actually use it.
**Simple:** A shop that opens its doors first and restocks the back shelves afterwards lets you in sooner.

### memory footprint (RAM usage)
**Meaning:** How much memory an app occupies while running, counting all its processes. Apps that bundle a browser engine start with a high baseline, and leaks or unbounded caches grow it further, which users notice when other programs slow down.
**Usage:** "Each extra window adds its own renderer, that's why the memory footprint keeps climbing."
**Related:** working set (private bytes), multi-process architecture, garbage collection (GC pause)
**Plain:** How much of the computer's short-term memory (RAM) a program takes up while it is open.
**Simple:** Spreading papers over a shared table: the more one person uses, the less room everyone else has.

### working set (private bytes)
**Meaning:** In Windows, the working set is the part of a process's memory currently in physical RAM, including pages shared with others. Private bytes is memory committed only to that process, and steady growth in it often signals a leak.
**Usage:** "Working set dropped after minimizing, but private bytes keep rising, so we still leak."
**Related:** memory footprint (RAM usage), memory leak, Task Manager
**Plain:** Two ways Windows measures a program's memory: what it has in RAM right now, and what is reserved for it alone.
**Simple:** The books open on your desk right now, versus all the books checked out in your name.

### garbage collection (GC pause)
**Meaning:** Automatic freeing of objects no longer in use, in runtimes such as .NET, Java and JavaScript. Some collection phases pause application threads, which can show as a stutter in animation or scrolling when an app creates many short-lived or large objects.
**Usage:** "Scrolling hitches every few seconds, we allocate a new bitmap per row and trigger GC."
**Related:** memory footprint (RAM usage), responsiveness (UI latency), memory leak
**Plain:** The program automatically clears out memory it no longer needs, and may stop for a blink while doing it.
**Simple:** A cleaner asks everyone to lift their feet for a moment while sweeping under the tables.

### CPU usage (idle CPU)
**Meaning:** The share of processor time an app consumes. A desktop app with nothing to do should sit near zero; constant activity usually means a busy loop, a hidden animation or frequent timers, which drain battery and spin up fans.
**Usage:** "We use 8 percent CPU while minimized, some spinner is still animating."
**Related:** polling vs events, battery impact (energy usage), timer (UI timer vs background timer)
**Plain:** How hard the computer's processor is working for a program. A program you aren't using should barely use it.
**Simple:** A parked car with the engine still running burns fuel while going nowhere.

### polling vs events
**Meaning:** Polling means checking repeatedly whether something changed; events mean being notified when it does. Events react faster and let the processor sleep, while polling remains a fallback for sources that send no reliable notifications, such as some network folders.
**Usage:** "Replace the one-second polling loop with a file watcher, it's eating battery."
**Related:** file watcher (FileSystemWatcher, FSEvents, inotify), event handler (event listener), CPU usage (idle CPU)
**Plain:** Either the program keeps asking 'anything new?', or it waits to be told. Being told saves effort.
**Simple:** Checking the mailbox every five minutes, compared with a carrier who rings the bell.

### caching (in-memory cache)
**Meaning:** Keeping results such as decoded images, thumbnails or query answers in memory so they are not loaded or computed again. A desktop app needs a size limit and an eviction rule, otherwise the cache behaves like a memory leak.
**Usage:** "Cache the decoded thumbnails, but cap it at a couple hundred items."
**Related:** cache invalidation, cache directory, memory footprint (RAM usage)
**Plain:** The program keeps things it has already prepared close at hand, so showing them again is quick.
**Simple:** You keep the spices you use daily on the counter, but only as many as fit.

### cache invalidation
**Meaning:** Deciding when stored thumbnails, previews or query results no longer match the source and must be discarded. Desktop apps often compare file modification time, size or a content hash, and also clear caches when the cache format changes.
**Usage:** "The old thumbnail still shows after editing, our cache key ignores the modified time."
**Related:** caching (in-memory cache), file watcher (FileSystemWatcher, FSEvents, inotify), cache directory
**Plain:** Noticing that a saved copy is out of date and making a new one.
**Simple:** You repaint your front door, so the old photo on the rental listing has to be replaced.

### list virtualization (UI virtualization)
**Meaning:** Creating interface elements only for the rows or tiles currently visible, plus a small buffer, and reusing them while scrolling. It lets a list of hundreds of thousands of items open quickly without a control for each one.
**Usage:** "Turn on virtualization, building 50,000 row controls is why the window takes ages."
**Related:** memory footprint (RAM usage), responsiveness (UI latency), caching (in-memory cache)
**Plain:** The program only builds the part of a long list you can actually see, and fills in more as you scroll.
**Simple:** A departure board has a handful of rows that keep changing text, not one row per flight of the year.

### double buffering (flicker reduction)
**Meaning:** Drawing a window's next image into an off-screen buffer and then showing it in one step, so users never see half-drawn content. Many modern toolkits do this automatically; in older ones such as WinForms it may need enabling.
**Usage:** "The custom chart flickers on resize, turn on double buffering for that control."
**Related:** QPainter (paintEvent), latency (input lag), GPU process (Chromium)
**Plain:** The program paints the picture out of sight first and then shows it all at once, so it doesn't blink.
**Simple:** A teacher prepares a whiteboard behind a screen and reveals it when it's finished.

### IPC overhead (serialization cost)
**Meaning:** The time and memory spent sending data between an app's processes through inter-process communication (IPC): copying, serializing, deserializing and waiting. Many tiny calls or huge payloads can make a multi-process desktop app feel slow.
**Usage:** "Don't send the whole image list on every keystroke, the IPC overhead is killing us."
**Related:** structured clone (object could not be cloned), shared memory (between processes), multi-process architecture
**Plain:** Parts of a program that run separately have to pack up messages and send them to each other, and that takes time.
**Simple:** Colleagues in different buildings must box up documents and send a courier, instead of sliding them across a desk.

### memory-mapped file
**Meaning:** A file mapped into a process's address space so it can be read and written like memory, with the OS loading pages on demand. Desktop apps use it for large files, and two processes can map the same region to exchange data.
**Usage:** "Memory-map the log instead of reading 2 GB into a string."
**Related:** shared memory (between processes), file size limit (large file handling), page fault
**Plain:** The computer lets a program treat a file as if it were already in memory, fetching only the parts it touches.
**Simple:** A huge wall map: you look only at the town you need, without copying the whole thing into a notebook.

### shared memory (between processes)
**Meaning:** A region of RAM that two or more processes can access, used to pass large data such as video frames between an app and its helpers without repeated copying. The processes must coordinate access themselves, for example with events or locks.
**Usage:** "Send the decoded frames through shared memory, the pipe can't keep up."
**Related:** memory-mapped file, IPC overhead (serialization cost), named mutex (single-instance mutex)
**Plain:** Two separate programs get a common space in the computer's memory where both can read and write.
**Simple:** A whiteboard between two offices that both can see, with a rule about who writes when.

### pipe (named pipe, anonymous pipe)
**Meaning:** A local channel that carries bytes from one process to another. Anonymous pipes usually connect a parent to a child's standard streams, while named pipes let separate processes find each other, common between a Windows app and its service.
**Usage:** "The second instance sends the file path over a named pipe to the running one."
**Related:** standard streams (stdin, stdout, stderr), Unix domain socket, child process (subprocess)
**Plain:** A private tube through which one program on your computer can send information to another.
**Simple:** A speaking tube between two floors: words go in one end and come out the other in order.

### Unix domain socket
**Meaning:** A local communication endpoint, usually visible as a file path, that processes on the same machine use like a network connection. Desktop apps use it to talk to daemons and helpers, and file permissions can limit who connects.
**Usage:** "The tray app talks to the daemon over a Unix domain socket in the runtime folder."
**Related:** pipe (named pipe, anonymous pipe), JSON-RPC (stdio helper protocol), daemon
**Plain:** A private meeting point on one computer where two programs can talk back and forth without using the network.
**Simple:** An internal phone line in one building: it works like a phone call but never reaches the outside.

### gRPC (local IPC)
**Meaning:** A remote procedure call framework with typed service definitions, usually in Protocol Buffers, also used between a desktop app and a local service over a Unix socket, named pipe or localhost. A localhost port needs authentication, since other local programs can reach it.
**Usage:** "Define the daemon API in proto files and the UI gets a generated gRPC client."
**Related:** JSON-RPC (stdio helper protocol), pipe (named pipe, anonymous pipe), Protocol Buffers
**Plain:** A tool that lets one program ask another to do things, following a strictly written list of requests.
**Simple:** An order form with fixed fields: the other side knows exactly what each request means.

### JSON-RPC (stdio helper protocol)
**Meaning:** A lightweight protocol that sends method calls and replies as JSON messages with an id. Editors and desktop apps often use it over a helper process's standard input and output, as the Language Server Protocol does, so stray log output there breaks it.
**Usage:** "Log to stderr, a print on stdout corrupts the JSON-RPC stream."
**Related:** standard streams (stdin, stdout, stderr), Language Server Protocol, child process (subprocess)
**Plain:** A simple way for programs to send each other numbered requests and answers written as readable text.
**Simple:** Passing notes marked 'question 7' and 'answer 7', so replies can be matched up.

### bundle size (app download size)
**Meaning:** The size of a desktop app's installer and installed files. Bundled runtimes, browser engines, unused dependencies and builds for several processor types increase it, affecting download time, update traffic and disk space.
**Usage:** "The installer doubled because dev dependencies got packed into the app."
**Related:** performance budget (regression gate), Electron vs Tauri, dependency (runtime dependency)
**Plain:** How big the program is to download and how much room it takes on your drive.
**Simple:** A suitcase stuffed with things you never wear is heavier to carry every single trip.

### battery impact (energy usage)
**Meaning:** How much a desktop app drains a laptop through CPU wakeups, frequent timers, GPU drawing, network activity and blocked sleep. Operating system tools list heavy consumers, so pausing work in hidden or idle windows matters.
**Usage:** "Stop the animation when the window is hidden, we're showing up in the battery report."
**Related:** CPU usage (idle CPU), wake lock (prevent sleep), polling vs events
**Plain:** How quickly a program uses up a laptop's battery.
**Simple:** A phone flashlight left on in your pocket does nothing useful and empties the battery anyway.

### wake lock (prevent sleep)
**Meaning:** A request that the operating system not sleep or turn off the display while something important runs, such as playback, a presentation or a long export. The app must release it afterwards, and closing the lid or the user can still force sleep.
**Usage:** "Hold a wake lock during the export and release it even if the export fails."
**Related:** battery impact (energy usage), powerSaveBlocker, app lifecycle
**Plain:** The program asks the computer to stay awake while it finishes something.
**Simple:** Asking the movie theater to keep the lights off until the movie ends, then letting them come back on.

### performance budget (regression gate)
**Meaning:** Agreed limits for measures such as startup time, memory use or installer size, checked automatically in the build pipeline. A change that exceeds a limit fails or gets flagged, so slow growth is caught before release.
**Usage:** "The pull request failed the gate, the installer grew past our size budget."
**Related:** startup time (launch performance), bundle size (app download size), continuous integration
**Plain:** The team sets limits on how slow or big the program may get, and a check warns when a change breaks them.
**Simple:** An airline's baggage scale: over the limit and the bag doesn't go through until you take something out.
