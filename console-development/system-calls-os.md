# System Calls and Console OS

### game OS (title OS, application runtime)
**Meaning:** The constrained runtime environment in which a game executes, presenting file, memory, graphics and service APIs. It is deliberately narrower than a desktop OS and is controlled by the system OS.
**Usage:** "The game OS gives us threads and files, but no shell, registry or arbitrary process launch."
**Related:** system OS, sandboxing, system calls, entitlement
**Plain:** The limited environment a game runs inside, offering files, memory, graphics and online services. The console's main system controls it and deliberately gives it fewer powers than a computer would.
**Simple:** A game is like a hotel guest: it gets a bed, lights and room service, but can't wander into the kitchen.

### system OS (console OS, platform OS)
**Meaning:** The privileged operating system running the dashboard, store, accounts, updates and title lifecycle. It owns hardware allocation and can suspend, resume or terminate a game at will.
**Usage:** "The system OS suspended the game when the user opened the friends overlay."
**Related:** game OS, privileged mode, suspend/resume, dashboard
**Plain:** The main, most powerful software on a console, running the home screen, store, accounts and updates. It hands out the hardware and can pause, resume or close a game whenever it decides.
**Simple:** You press the home button mid-game. The console freezes your match and shows the friends list on top.

### dashboard (system UI, home screen)
**Meaning:** The system OS interface from which users launch games, manage accounts and change settings, hosting the game as a background process. Returning to the dashboard is a lifecycle event, not program exit.
**Usage:** "Go to the dashboard mid-race and check that our audio ducks within a second."
**Related:** system OS, suspend/resume, lifecycle, quick resume
**Plain:** The console's home screen, where players launch games, manage accounts and change settings. Going back to it keeps the game waiting in the background rather than quitting it.
**Simple:** Mid-race you jump to the home screen to check a message. The race is still waiting when you come back.

### system call (syscall)
**Meaning:** A request from game code into console OS services for files, memory, threads, time or devices. Calls are mediated, checked and often asynchronous, unlike direct PC library calls.
**Usage:** "That system call blocks, so move it off the render thread."
**Related:** game OS, system OS, API, privileged calls
**Plain:** Game code asks the console's system to do work for it, such as reading a file, getting memory or checking the time. The system checks each request and often answers later rather than instantly.
**Simple:** A hotel guest can't enter the storeroom, so they call the front desk for towels. Staff check the room number, then deliver them later.

### privileged call (system-authenticated call)
**Meaning:** An OS service callable only with elevated entitlement, such as installing packages or managing accounts. Games cannot invoke it merely because the function exists in headers.
**Usage:** "The privileged call returns access denied on retail, even though the devkit allowed it."
**Related:** entitlement checks, sandboxing, system calls, signing
**Plain:** A system service that only programs with special permission can use, such as installing games or managing accounts. A game can't use it just because its name appears in the game's code library.
**Simple:** You find the hotel manager's office door, but your room key won't open it.

### unprivileged call (title call)
**Meaning:** A normal game-accessible service within the title's granted capabilities. Unprivileged does not mean unrestricted: paths, sizes and concurrency are still policed.
**Usage:** "File reads are unprivileged calls but must stay inside the mounted package."
**Related:** privileged call, sandboxing, entitlements, system calls
**Plain:** A normal system service any game may use within the permissions it was given. Even these are checked, so limits on which files, how much data and how many at once still apply.
**Simple:** Any hotel guest can use the pool, but only during opening hours and only in their own lane.

### capability (OS capability)
**Meaning:** A discrete permission granted to a title, such as camera access, network use or cloud saves. Capabilities are declared in a manifest and enforced by the system OS.
**Usage:** "Declare the microphone capability or the OS hides the device from the game."
**Related:** entitlement, sandboxing, manifest, permissions
**Plain:** A single permission a game is given, such as using the camera, the internet or online saves. The game lists the ones it wants in a settings file (manifest), and the console enforces them.
**Simple:** A game never asked to use the microphone, so when you plug in a headset, the game acts like no microphone exists.

### entitlement (title entitlement)
**Meaning:** A platform-granted right for a specific title, account or console to use content or features, such as owned DLC or online play. Entitlements are checked by the system, not trusted from game code.
**Usage:** "The entitlement check failed offline, so show the cached owned state, not a cart."
**Related:** capability, account system, DLC, licence
**Plain:** A right the console platform grants to a game, account or console to use certain content or features, like bought add-ons or online play. The system checks it; the game's own claims aren't trusted.
**Simple:** You bought a bonus racetrack. The console confirms you own it before the track appears in the menu.

### entitlement check
**Meaning:** The system-mediated verification that a user or console may access content or a service. Checks can be online, cached or hardware-bound depending on the feature.
**Usage:** "Run the entitlement check again after account switching; do not cache it per boot."
**Related:** entitlement, account switching, offline mode, platform services
**Plain:** The system confirming that a player or console is allowed to use some content or service. Depending on the feature, it may check online, use a stored answer, or rely on the console itself.
**Simple:** You pick the bonus level. The console quickly confirms your account bought it, then the level opens.

### sandbox (title sandbox)
**Meaning:** Isolation enforced by the system OS limiting a game to its package, save area, memory budget and declared capabilities. Escape attempts fail rather than reaching host files or other titles.
**Usage:** "The sandbox blocks absolute paths, so resolve every file under the package mount."
**Related:** capabilities, entitlement, process model, security
**Plain:** The console walls each game off so it can only reach its own files, save area, memory allowance and approved permissions. Attempts to reach beyond those walls simply fail.
**Simple:** A kid plays in a fenced sandbox. They can build anything inside, but the fence stops them wandering into the neighbor's yard.

### process model (title process)
**Meaning:** How a console represents a running game as one or more processes with defined memory, threads and lifecycle. Most consoles run a single foreground title process with strict resource ownership.
**Usage:** "Our process model assumes one foreground title, so design for suspend, not multitasking."
**Related:** game OS, memory model, suspend/resume, foreground title
**Plain:** How a console represents a running game as one or more running programs, each with set memory, parallel tasks and stages of life. Usually just one game runs up front, strictly owning its resources.
**Simple:** Each running game is like a food stall with its own counter and staff. The console lets only one stall serve customers at a time.

### foreground title (active title)
**Meaning:** The game currently shown and receiving focus in the system OS. Only one title is normally foreground, and background titles face suspension or termination.
**Usage:** "Pause networking retries while we are not the foreground title."
**Related:** process model, background title, suspend/resume, focus
**Plain:** The game currently on screen and receiving the player's input. Normally only one game is up front; games in the background may be paused or closed.
**Simple:** You switch from a puzzle game to a racing game. The racer now gets your button presses; the puzzle game is frozen behind it.

### background title (suspended title)
**Meaning:** A game kept in memory while the user is in the dashboard or another app, subject to resource reclaim and termination. Background execution guarantees are minimal on consoles.
**Usage:** "Assume the background title can be killed; persist state before returning to the dashboard."
**Related:** suspend/resume, quick resume, foreground title, lifecycle
**Plain:** A game kept in memory while the player is on the home screen or in another app. The console may take back its resources or close it, and promises very little about keeping it running.
**Simple:** You leave a game paused and go watch a video. When you return, the game was closed and starts from the title screen.

### lifecycle (title lifecycle)
**Meaning:** The system-controlled states of a game from launch through foreground, suspend, resume and termination. Console games must react to lifecycle callbacks promptly and correctly.
**Usage:** "Handle every lifecycle transition in testing, especially low-memory termination."
**Related:** suspend/resume, foreground title, launch, termination
**Plain:** The stages the console moves a game through: starting, being on screen, pausing, coming back and closing. The game must respond quickly and correctly each time the system announces a change.
**Simple:** A shop opens, serves customers, closes for lunch, reopens and shuts for the night. Staff must be ready for every one of those changes.

### launch (title launch)
**Meaning:** Starting a game from the dashboard, icon or deep link, including package mounting and process creation. Launch can arrive with arguments, account context or networking hints.
**Usage:** "Cold launch must reach the title screen without a network connection."
**Related:** lifecycle, fast launch, deep link, boot time
**Plain:** Starting a game from the home screen, an icon or a direct link, which includes attaching its files and creating its running program. The start can come with extra details, such as which account is playing.
**Simple:** You tap a friend's invite link. The game starts and opens straight into their match with your account signed in.

### cold boot (cold launch)
**Meaning:** Starting a game when no suspended process exists, requiring full load from package and storage. Cold boot timing and save compatibility are both certification concerns.
**Usage:** "Measure cold boot on a retail kit with the full package, not the devkit shortcut."
**Related:** launch, quick resume, suspend/resume, boot performance
**Plain:** Starting a game when no paused copy of it is waiting in memory, so everything loads fresh from storage. How long this takes and whether old saves still work are both checked before release.
**Simple:** After restarting your console, you open a game. It shows the full loading screens instead of jumping back to where you were.

### suspend (title suspension)
**Meaning:** The system OS freezing a game in memory while the user leaves it, with a short window to quiesce rendering, audio and network activity. Suspended state may be discarded under memory pressure.
**Usage:** "On suspend, flush the save and stop the voice stream within the grace period."
**Related:** suspend/resume, quick resume, lifecycle, background title
**Plain:** The console freezes a game in memory when the player leaves it, giving it a short moment to stop drawing, sound and network traffic. If memory runs short, the frozen game may be thrown away.
**Simple:** You press home mid-match. The game quickly saves, the music stops, and everything freezes until you return.

### resume (title resumption)
**Meaning:** Returning a suspended game to the foreground, often with little or no reload. Resume must reconcile time, network sessions, input focus and rendering state.
**Usage:** "On resume, revalidate the session token instead of trusting the pre-suspend one."
**Related:** suspend/resume, quick resume, lifecycle, session expiry
**Plain:** A paused game comes back to the screen, usually with little or no reloading. It must then fix up the time, online connections, controller focus and graphics, since things may have changed while it was away.
**Simple:** You return to a paused online game after an hour. It reconnects to the server before letting you move.

### suspend/resume semantics
**Meaning:** The contract governing what a game may assume across suspension: timers, threads, sockets, GPU resources and audio are all affected. Semantics are platform-defined and certification-tested.
**Usage:** "Document our suspend/resume semantics for audio before QA writes the test cases."
**Related:** suspend, resume, certification, lifecycle callbacks
**Plain:** The rules for what a game can still rely on after being paused and resumed, covering timers, parallel tasks, network connections, graphics and sound. Each console sets these rules, and its approval tests check them.
**Simple:** Before a freeze-tag game, everyone agrees what frozen players may do: no moving, but they can still call out until someone unfreezes them.

### quick resume (instant resume, suspended-state restore)
**Meaning:** Restoring a suspended game process directly to gameplay without reloading from the package. It depends on the system OS retaining the full process image in memory.
**Usage:** "Quick resume exposed a stale clock because we cached wall time at launch."
**Related:** suspend/resume, cold boot, background title, system OS
**Plain:** A paused game jumps straight back into play without reloading its files. This works only because the console kept the whole running game stored in memory.
**Simple:** You switch from a racing game to a shooter and back. The race picks up mid-lap with no loading screen.

### termination (title termination)
**Meaning:** The system OS ending a game process, after suspend timeout, crash, user close or resource enforcement. Termination may give no callback, so critical state must already be persisted.
**Usage:** "Autosave after every match because termination can arrive without a shutdown handler."
**Related:** lifecycle, suspend, crash, process model
**Plain:** The console ends a game after a pause runs too long, a crash, the player closing it, or a rule being broken. The game may get no warning, so important progress must already be saved.
**Simple:** The power goes out mid-game. Only progress saved before then is still there when you turn it back on.

### memory model (console memory model)
**Meaning:** How the system OS partitions physical memory among system, game and reserved pools. Games receive a fixed allocation and must operate inside it, with no PC-style swap to disk.
**Usage:** "Our memory model reserves graphics memory up front; there is no overcommit to lean on."
**Related:** process model, fixed budgets, allocation, memory pools
**Plain:** How the console splits its working memory between the system, games and reserved areas. Each game gets a fixed share and must stay inside it, because extra room can't be borrowed from the disk.
**Simple:** At a shared dinner, each person gets one plate, with no refills and no extra plates, so you choose what fits.

### physical memory budget (RAM budget)
**Meaning:** The fixed amount of RAM a title may use on a given console model, enforced by the OS. Exceeding it causes allocation failure or termination, not paging.
**Usage:** "The texture pool blew the physical memory budget on the lower-memory model."
**Related:** memory model, hardware budgets, allocation failure, pool
**Plain:** The fixed amount of working memory a game may use on a particular console version, enforced by the system. Going over it makes memory requests fail or the game close, instead of spilling onto the disk.
**Simple:** A backpack fits exactly ten books. Try to squeeze in an eleventh and the zipper won't close.

### virtual memory (address space)
**Meaning:** The per-process address ranges a game can map, distinct from total physical RAM. Console titles often reserve large address spaces while physical residency stays strictly budgeted.
**Usage:** "Reserve the virtual memory arena at boot, then commit pages as assets load."
**Related:** memory model, mapping, reservation, physical budget
**Plain:** The range of memory addresses one running program can use, which is separate from how much real memory exists. Console games often reserve huge ranges while the real memory they actually use stays strictly limited.
**Simple:** A city plans a thousand house numbers on a new street, but only ten houses are actually built so far.

### memory mapping (mapping, mmap-style allocation)
**Meaning:** Reserving and committing address ranges as backed, aligned memory for code, data or GPU resources. Alignment and residency rules on consoles are stricter than desktop defaults.
**Usage:** "Align every GPU resource mapping to the platform's required boundary."
**Related:** virtual memory, alignment, GPU resources, allocation
**Plain:** Setting aside a range of memory addresses and backing it with real memory for code, data or graphics. Consoles have stricter rules than computers about where these ranges must start and how they stay loaded.
**Simple:** A parking lot only lets cars park in marked spaces that begin exactly at each painted line, never halfway between.

### reservation (address reservation)
**Meaning:** Claiming an address range without yet committing physical memory behind it. Reservations let engines plan arenas while respecting the fixed physical budget.
**Usage:** "Make the reservation at startup so later fragmentation cannot strand the arena."
**Related:** virtual memory, commit, arena allocator, fragmentation
**Plain:** Claiming a range of memory addresses without putting real memory behind them yet. This lets a game plan its memory layout while staying inside its fixed memory allowance.
**Simple:** You reserve a whole row at the cinema, but only pay for seats as your friends actually arrive.

### commit (physical commit)
**Meaning:** Backing reserved addresses with actual physical memory accounted against the title budget. Committing beyond budget fails even when addresses remain available.
**Usage:** "Commit texture pages just before first use to keep the peak budget honest."
**Related:** reservation, memory budget, allocation, paging
**Plain:** Putting real memory behind addresses a game has already reserved, which counts against its memory allowance. If the allowance is used up, this fails even when unused addresses are still available.
**Simple:** You hold tickets for ten seats, but your wallet only covers six. The seventh friend can't actually sit down.

### no-swap environment
**Meaning:** The common console rule that memory is not swapped to disk when physical RAM is exhausted. Allocation pressure must be engineered away with pools and budgets, not paging.
**Usage:** "We are in a no-swap environment, so streaming must evict before it allocates."
**Related:** memory model, fixed budgets, eviction, streaming
**Plain:** On most consoles, when working memory runs out, the system won't move data onto the disk to make room. Games must avoid running out by carefully planning and reusing memory.
**Simple:** Your desk is full and there's no drawer to shove things into. Before opening a new book, you must put one away.

### thread model (console threading)
**Meaning:** The scheduling, priorities and core assignments the system OS gives title threads. Consoles often reserve cores for the system, so game-visible cores are fewer than the chip advertises.
**Usage:** "Respect the thread model: core zero is partly system-owned, so do not pin the render loop there blindly."
**Related:** CPU budget, cores, scheduling, system OS
**Plain:** How the console schedules a game's parallel tasks (threads), sets their importance and assigns them to processor cores. The system often keeps some cores for itself, so games get fewer than the chip has.
**Simple:** A kitchen has eight stoves, but the owner keeps two for staff meals. The cooks plan dinner using only six.

### reserved cores (system cores)
**Meaning:** CPU cores or time slices reserved by the system OS for dashboard, services and interrupts. Title code cannot assume exclusive use of the full processor.
**Usage:** "Stress tests must leave headroom for reserved cores during dashboard overlays."
**Related:** thread model, CPU budget, system OS, performance
**Plain:** Processor cores, or slices of their time, that the console keeps for its home screen, services and hardware signals. A game can't assume it has the whole processor to itself.
**Simple:** A bus has eight seats, but two are always kept for the driver's crew. Passengers can only count on six.

### priority (thread priority)
**Meaning:** The scheduling importance assigned to a title thread relative to siblings. Wrong priorities starve loading or audio even when total CPU looks idle.
**Usage:** "Raise the audio thread priority or suspend resumption will clip every effect."
**Related:** thread model, scheduling, starvation, CPU budget
**Plain:** How important one of a game's tasks is compared with its other tasks when the system picks what runs next. Wrong settings can starve loading or sound of turns even when the processor looks mostly idle.
**Simple:** A kitchen always serves pizza orders first, so salad orders wait forever, even though the stove is often free.

### preemption (thread preemption)
**Meaning:** The OS interrupting a running thread to schedule another, including system threads. Console code must tolerate preemption at any instruction boundary.
**Usage:** "Assume preemption between lock-free queue operations; test under heavy system load."
**Related:** threading, scheduling, race conditions, system OS
**Plain:** The system interrupts a running task to let another run, including the console's own tasks. Game code must still work correctly if it's paused at any step.
**Simple:** You're halfway through writing a sentence when someone borrows your pen. Later you get it back and must finish without losing your place.

### asynchronous operation (async OS operation)
**Meaning:** An OS request that completes later through callback, handle polling or event. File, network, package and save operations on consoles are predominantly asynchronous.
**Usage:** "Treat every save write as an asynchronous operation and handle completion explicitly."
**Related:** system calls, callbacks, completion handling, blocking calls
**Plain:** A request to the system that finishes later, with the game told by a reply, a status check or a signal. On consoles, most file, network, package and save requests work this way.
**Simple:** You order a pizza and keep playing. The doorbell rings when it arrives; you didn't stand by the door waiting.

### blocking call (synchronous call)
**Meaning:** A call that waits for completion before returning, freezing the calling thread. Blocking system work on the render or audio thread is a common console defect.
**Usage:** "That blocking call stalls frame production, so move it to the IO thread."
**Related:** asynchronous operation, system calls, thread model, frame pacing
**Plain:** A request that makes the asking task wait until the work is done before it can continue. Doing this kind of waiting on the task that draws the screen or plays sound is a common console bug.
**Simple:** The cashier stops serving everyone to phone for a price check. The whole line freezes until the call ends.

### callback (OS callback)
**Meaning:** A game function invoked by the system OS for events such as suspend, input focus or operation completion. Callbacks have strict timing, threading and re-entrancy rules.
**Usage:** "Do nothing heavy in the OS callback; queue the work for the main thread."
**Related:** lifecycle, asynchronous operation, events, threading
**Plain:** A game function that the console system runs when something happens, such as pausing, controller focus changing or a request finishing. These have strict rules about timing and where they run.
**Simple:** You leave your number with a restaurant. When your table is ready, they call you, and you must answer quickly.

### event queue (system event queue)
**Meaning:** The ordered stream of OS events delivered to a title, from button focus changes to network state. Events must be drained regularly or lifecycle transitions go stale.
**Usage:** "Drain the event queue every frame, especially the suspend notifications."
**Related:** callbacks, lifecycle, input focus, polling
**Plain:** The ordered list of messages the console sends a game, from focus changes to network status. The game must read through it often, or it falls behind on changes like being paused.
**Simple:** A mailbox fills with letters in order. If nobody empties it, the urgent 'we're closing soon' note sits unread.

### handle (OS handle)
**Meaning:** An opaque reference to an OS object such as a file, device, socket or GPU resource. Handles encode ownership, lifetime and permitted operations for sandbox checks.
**Usage:** "Close every handle we open or the title will exhaust its handle budget."
**Related:** object lifetime, resource management, sandboxing, ownership
**Plain:** A ticket the system gives a game to refer to something it opened, like a file or device, without seeing inside. The ticket records who owns it, how long it lasts and what's allowed.
**Simple:** A coat check gives you a numbered tag. You can't walk into the back room, but the tag gets your coat back.

### handle budget
**Meaning:** The finite number of OS objects a title may hold simultaneously. Leaked handles surface at certification as late-run failures rather than early crashes.
**Usage:** "Track the handle budget in soak tests; audio leaks one handle per streamed file."
**Related:** handle, resource leaks, certification, soak testing
**Plain:** The limited number of system tickets a game can hold at once for open files, devices and connections. A game that forgets to return them often fails late in long testing rather than crashing early.
**Simple:** A library lets you borrow twenty books. Forget to return each one and, weeks later, you suddenly can't borrow any more.

### file system model (console file system)
**Meaning:** The read-only package mount plus writable per-title storage enforced by the system OS. Games cannot assume a general-purpose writable disk or POSIX paths.
**Usage:** "Write only under the title's storage root; the package mount is read-only."
**Related:** package mount, save storage, sandboxing, path rules
**Plain:** A console gives each game a read-only copy of its installed files plus its own writable storage area, enforced by the system. Games can't treat the drive as a general place to write anywhere.
**Simple:** In a museum you can look at the paintings but not touch them; you may only draw in your own sketchbook.

### package mount (mounted package)
**Meaning:** The OS-attached read-only view of installed game content presented at a logical root. File offsets map to package storage, often with streaming optimisation from the packer.
**Usage:** "Mount the package before opening assets, and keep the handle for the title's lifetime."
**Related:** package format, file system model, streaming, store packaging
**Plain:** The system attaches the installed game files as a read-only folder the game can open. Spots within those files map to where they sit in the package, often arranged for fast streaming.
**Simple:** A library puts a whole encyclopedia on a shelf for you. You can read any page, but you can't write in it.

### title storage (per-title storage)
**Meaning:** The writable, sandboxed area owned by one game for saves, caches and settings. Storage is quota-limited and may be cleared by the system OS.
**Usage:** "Keep caches inside title storage with a quota, or the OS will purge them mid-session."
**Related:** save data, file system model, storage quota, sandbox
**Plain:** A writable, walled-off area belonging to one game for saves, temporary files and settings. It has a size limit, and the console may clear it.
**Simple:** Each student gets one locker for their stuff. It's only so big, and the school may empty it.

### storage quota
**Meaning:** The maximum disk space a title may consume for saves, caches and downloads. Exceeding quota fails writes that PC code expects to succeed.
**Usage:** "Enforce the storage quota ourselves and evict caches before save writes fail."
**Related:** title storage, save data, cache eviction, disk constraints
**Plain:** The most disk space a game may use for saves, temporary files and downloads. Going over makes writing fail, which code written for computers may not expect.
**Simple:** Your photo folder is full. The next photo simply won't save until you delete old ones.

### user profiles (system user slots)
**Meaning:** Console-level identities for players, distinct from in-game accounts, each owning saves, trophies and settings. The active primary user determines save ownership and service context.
**Usage:** "Listen for profile switches; the primary user changed while we were suspended."
**Related:** account system, primary user, saves, platform services
**Plain:** Player identities kept by the console itself, separate from accounts inside a game, each with its own saves, trophies and settings. The main signed-in player decides whose saves and online services are used.
**Simple:** Two siblings share a console. Each picks their own profile, so their saves and trophies never mix.

### primary user (active user)
**Meaning:** The signed-in console profile the foreground title is bound to, who owns privileges, entitlements and save slots. Input from other profiles does not change the primary user automatically.
**Usage:** "Prompt to switch the primary user before loading that profile's save."
**Related:** user profiles, entitlement checks, account switching, saves
**Plain:** The signed-in console profile that the running game belongs to, owning its permissions, purchases and save slots. Pressing buttons on another player's controller doesn't make that player the primary user.
**Simple:** Your friend grabs the second controller and plays along, but the game still saves to your profile.

### account switching (profile switching)
**Meaning:** Changing the signed-in console user while a title runs or is suspended. Games must unload or rebind user-bound state such as saves, achievements and entitlements.
**Usage:** "Account switching invalidates our cached entitlements, so recheck on every switch."
**Related:** primary user, entitlement checks, suspend/resume, saves
**Plain:** Changing which console profile is signed in while a game runs or is paused. The game must drop or reconnect anything tied to the old player, like saves, achievements and purchases.
**Simple:** Your sister signs in while your game is paused. The game reloads to show her saves and her unlocked items, not yours.

### guest user (temporary profile)
**Meaning:** A limited profile usable without full account registration, often dropped at session end. Guest saves and progress may not persist or earn rewards.
**Usage:** "Warn guests that progress will not save to the cloud under a guest user."
**Related:** user profiles, account system, save persistence, entitlements
**Plain:** A limited profile a person can use without creating a full account, often removed when the session ends. A guest's saves and progress may not be kept and may not earn rewards.
**Simple:** A visiting friend plays as a guest. When they leave, their high score disappears with the guest profile.

### time source (system clock)
**Meaning:** The OS-provided wall-clock and monotonic timers available to a title. Console clocks can change with user settings, network sync or suspend gaps.
**Usage:** "Use the monotonic time source for frame pacing, not the wall clock."
**Related:** timers, suspend/resume, monotonic clock, wall clock
**Plain:** The clocks the console gives a game: the everyday calendar clock and a steady counting timer. The calendar clock can jump when users change settings, the network corrects it, or the game was paused.
**Simple:** Someone moves the wall clock forward for daylight saving time. A stopwatch you started earlier keeps counting smoothly.

### monotonic clock
**Meaning:** A timer that advances steadily regardless of wall-clock adjustments, stopping or gap behaviour depending on platform rules. Frame and timeout logic should prefer it.
**Usage:** "Measure the hitch with the monotonic clock so suspend gaps do not inflate it."
**Related:** time source, timers, suspend/resume, frame pacing
**Plain:** A timer that only moves forward steadily, ignoring changes to the calendar clock. Whether it keeps counting during a pause depends on the console; game timing and time limits should use it.
**Simple:** A stopwatch keeps ticking upward even when someone sets the kitchen clock back an hour.

### locale and region handling (system locale)
**Meaning:** User-selected language, region, date and number formats supplied by the system OS. Games must localise from these signals rather than hard-coding PC conventions.
**Usage:** "Read the system locale at boot and rebuild text layout before first display."
**Related:** localisation, region codes, store packaging, user settings
**Plain:** The player's chosen language, region, and date and number formats, supplied by the console system. Games must follow these settings instead of assuming one country's style.
**Simple:** A player in Germany opens the game and sees German menus with dates written day first, without changing anything inside the game.

### power state (console power states)
**Meaning:** Console-wide states such as on, standby, rest-instant-on or fully off, controlled by the system OS. Titles receive warnings or lose power entirely depending on the transition.
**Usage:** "Flush pending saves when the power state changes to standby."
**Related:** suspend/resume, lifecycle, system OS, update handling
**Plain:** Console-wide modes like on, rest mode or fully off, controlled by the system. Depending on the change, a game may get a warning first or simply lose power.
**Simple:** Your console drops into rest mode. The game gets a moment to save before the screen goes dark.

### crash handling (title crash reporting)
**Meaning:** The system OS capture of a fatal title exception, producing dumps and error codes instead of a desktop crash dialog. Games rarely see their own crash handling; the platform does.
**Usage:** "Crash handling uploaded the dump automatically; check the developer portal for the report."
**Related:** crash dump, certification, exception, diagnostics
**Plain:** When a game crashes, the console system records a snapshot of the problem and an error number, instead of showing a computer-style error popup. The console handles this, not the game itself.
**Simple:** A game freezes and closes. The console shows a short error message and quietly sends a report to the game's makers.

### error codes (OS result codes)
**Meaning:** Structured return values from system calls distinguishing retryable, fatal and user-actionable failures. Console code must branch on codes, not on message text.
**Usage:** "Branch on the error code: storage full and network busy need opposite responses."
**Related:** system calls, asynchronous operations, retry policy, diagnostics
**Plain:** Organized result values a system request returns, telling apart failures worth retrying, permanent failures and ones the player must fix. Code should decide what to do from the code, not the message wording.
**Simple:** A vending machine shows 'E1' for sold out and 'E2' for jammed coins. The repair crew acts on the number, not the wording.

### retryable error
**Meaning:** A transient failure, such as a busy device or network hiccup, where repeating the operation later may succeed. Policy decides backoff and user visibility.
**Usage:** "Network busy is a retryable error, so back off instead of failing the save."
**Related:** error codes, backoff, asynchronous operations, network errors
**Plain:** A temporary failure, like a busy device or a brief network drop, where trying again later may work. Set rules decide how long to wait between tries and whether to tell the player.
**Simple:** You call a friend and hear a busy tone. You wait a minute and call again, and this time they answer.

### fatal error (non-recoverable error)
**Meaning:** A failure from which the operation or title cannot continue, such as corrupt package data or exhausted memory. Fatal errors must fail cleanly and early, not loop forever.
**Usage:** "Treat a corrupt mount as a fatal error and show the platform error screen."
**Related:** error codes, crash handling, certification, recovery
**Plain:** A failure that the operation or game can't recover from, such as damaged game files or no memory left. It should stop cleanly and early instead of trying again forever.
**Simple:** A puzzle box is missing pieces. You stop and report it right away instead of searching the same box over and over.

### versioned structs (versioned API structs)
**Meaning:** API parameter blocks carrying an explicit size or version field so the OS tolerates growth across SDK releases. Games must zero and stamp them exactly as documented.
**Usage:** "Set the versioned struct size from the SDK macro, never a hand-counted number."
**Related:** API versioning, ABI, platform SDK, compatibility
**Plain:** Bundles of settings passed to the system that include a size or version number, so the system can handle newer, bigger versions over time. Games must fill and label them exactly as the instructions say.
**Simple:** A form has a 'version 3' box in the corner. The office reads it and knows which fields to expect.

### zero-initialisation requirement
**Meaning:** The rule that API structs and buffers must be fully zeroed before calls on some console SDKs. Uninitialised tails cause nondeterministic platform-specific bugs.
**Usage:** "Zero-initialise every request struct; the OS reads reserved fields we left as garbage."
**Related:** versioned structs, ABI, undefined behaviour, debugging
**Plain:** Some consoles require every bundle of settings and data area to be filled with zeros before it goes to the system. Leftover junk in unused parts causes random, hard-to-repeat bugs on specific hardware.
**Simple:** You reuse an old form but forget to erase a box you skipped. The office reads the old scribbles and processes it wrong.

### alignment requirement (memory alignment)
**Meaning:** The platform-mandated address boundaries for data, DMA buffers and GPU resources. Misaligned access can fault on consoles where PC hardware silently tolerates it.
**Usage:** "Respect the alignment requirement or the GPU upload faults only on retail hardware."
**Related:** memory mapping, GPU resources, ABI, hardware
**Plain:** The console demands that certain data start at specific memory positions, such as multiples of a set number. Data placed off those positions can crash on consoles even when a computer quietly copes.
**Simple:** Egg cartons only hold eggs in their cups. Place an egg between two cups and it rolls off.

### direct memory access (DMA)
**Meaning:** Hardware moving data between memory and devices without CPU copying, used for storage, network and GPU transfers. Buffers for DMA must meet alignment, residency and cache rules.
**Usage:** "Pin the DMA staging buffer so the transfer survives until completion."
**Related:** alignment, asynchronous operations, storage IO, GPU uploads
**Plain:** Hardware moves data directly between memory and devices like storage, network or graphics, without the main processor copying it. The memory used must follow rules about position, staying loaded and cached copies.
**Simple:** A conveyor belt carries boxes from the truck straight to the shelves, so the store manager doesn't carry each one.

### cache coherence (CPU/GPU cache coherence)
**Meaning:** The rules ensuring CPU-written data is visible correctly to GPUs and DMA devices after flush or invalidate operations. Consoles expose coherence duties that PC APIs often hide.
**Usage:** "Flush the cache after writing the vertex buffer or the GPU renders stale data."
**Related:** GPU resources, DMA, memory model, graphics APIs
**Plain:** Rules that make sure data the main processor writes is seen correctly by the graphics chip and other devices, after quick-access copies are pushed out or cleared. Consoles make games handle this; computers often hide it.
**Simple:** You update a recipe in your notebook but forget to pin the new copy on the kitchen board. The cook follows the old one.

### foreground restriction (single-title policy)
**Meaning:** The policy that one full game runs in the foreground while others are suspended or closed. PC-style multitasking assumptions do not translate.
**Usage:** "The foreground restriction means our PC toy-mode second window has no console equivalent."
**Related:** process model, background title, system OS, multitasking
**Plain:** The rule that only one full game runs on screen at a time while others are paused or closed. Habits of running several things side by side, like on a computer, don't carry over.
**Simple:** A TV shows one channel at a time. Switching channels pauses the first show rather than playing both side by side.

### system software update (OS update)
**Meaning:** A platform-issued update to the console operating system, drivers and system apps. Updates can change APIs, performance and suspend behaviour under shipped games.
**Usage:** "Regression-test on the preview system software update before the lab upgrades."
**Related:** firmware, devkit provisioning, compatibility, platform holder
**Plain:** An update from the console maker to the console's main system, hardware-control software and built-in apps. It can change how features, speed and pausing behave for games already released.
**Simple:** After a console update, an older game's pause menu acts differently, though the game itself never changed.

### kernel (console kernel)
**Meaning:** The lowest privileged core of the system OS mediating hardware, processes and security. Games never run in kernel mode and interact only through the game OS surface.
**Usage:** "Our code is user-mode only; kernel services arrive as validated system calls."
**Related:** system OS, privileged calls, sandboxing, game OS
**Plain:** The innermost, most powerful part of the console's system, controlling hardware, running programs and security. Games never run at this level and reach it only through the limited game environment.
**Simple:** In a bank, customers talk to tellers at the counter. Only staff enter the vault; customers never do.

### user mode (unprivileged execution)
**Meaning:** The restricted execution mode of title code, separated from kernel and system services. Faults and policy violations are contained by this boundary.
**Usage:** "User mode means every device access is a checked system call, never a direct register write."
**Related:** privileged calls, sandboxing, kernel, game OS
**Plain:** The restricted way game code runs, kept apart from the console's core and system services. If the game breaks or breaks a rule, this boundary keeps the damage inside the game.
**Simple:** A kid drives a bumper car inside the rink. However hard they crash, the barrier keeps them away from the control booth.

### console backward compatibility (back-compat)
**Meaning:** A newer console's ability to run games made for earlier hardware, through compatible hardware, emulation or recompilation, sometimes with boost modes. Titles may need patches or testing on the new hardware.
**Usage:** "Back-compat runs the old version fine, but the boost mode exposes a physics bug tied to frame rate."
**Related:** console generation (current-gen, last-gen, next-gen), emulation, CPU and GPU clock profiles (performance profiles, boost mode), cross-gen development (last-gen and current-gen)
**Plain:** A newer console being able to play games made for the older one.
**Simple:** Like a new DVD player that can still play your old CDs.

### save data mounting (save container)
**Meaning:** On many consoles, save data lives in a per-user container that a title must explicitly mount or open before reading and writing, then commit and unmount, giving the platform atomic writes, quotas and cloud sync.
**Usage:** "Mount the save container, write the slot, commit, then unmount, or the data won't sync to the cloud."
**Related:** save data requirements, atomic save (safe save write), cloud saves (save sync, online save storage), user profiles (system user slots)
**Plain:** Consoles keep each player's saved games in a locked box that a game must open before saving and close afterwards so nothing gets lost.
**Simple:** Like a bank safe-deposit box: you open it, add your papers, and lock it again before leaving.

### system dialogs (platform error UI)
**Meaning:** Standard dialogs provided by the console OS, such as network errors, storage warnings, purchase and sign-in prompts, that titles invoke instead of drawing their own, so messages are consistent and localized. Certification often mandates them.
**Usage:** "Don't draw our own 'no network' popup, call the system dialog with the error code."
**Related:** insufficient storage handling (storage space checks), certification, error code, virtual keyboard (on-screen keyboard)
**Plain:** Standard pop-up messages provided by the console itself, like 'no internet connection', that games use instead of making their own.
**Simple:** Like every shop in a mall using the same official 'closed' signs, so customers always recognise them.

### system overlay (guide button, home menu)
**Meaning:** Console system UI drawn on top of a running game when the player presses the platform button or a notification appears. Titles must keep running or pause correctly, and handle input focus loss and constrained rendering while it is shown.
**Usage:** "Pause gameplay when the system overlay takes input focus, but keep the network heartbeat going."
**Related:** suspend (title suspension), activities and game help (deep-linked activity cards), input focus, certification
**Plain:** The console's own menu that pops up over the game when you press the home button, which the game must handle without breaking.
**Simple:** Like a TV's settings menu appearing over a film while it keeps playing or pauses behind it.

### rest mode (console sleep mode)
**Meaning:** A console low-power standby state where the system keeps memory powered so suspended games resume instantly, and may download updates. Titles must survive suspend and resume, including expired network sessions and changed time.
**Usage:** "After rest mode the session token is stale, so reconnect on resume instead of assuming we're still online."
**Related:** suspend (title suspension), quick resume (instant resume, suspended-state restore), background download (background install), suspend/resume semantics
**Plain:** A sleep setting where a console uses little power but keeps your game paused in memory, so you can pick up instantly later.
**Simple:** Like closing a laptop lid and opening it hours later to find everything where you left it.

### virtual keyboard (on-screen keyboard)
**Meaning:** The console system's text entry screen that titles call to let players type names, search terms or chat with a controller, returning the entered text. It handles localization, input methods and accessibility.
**Usage:** "Use the system virtual keyboard for the clan name so we get IME support and the text filter for free."
**Related:** system dialogs (platform error UI), platform text filtering (profanity filter, string validation), localization, input method editor (IME)
**Plain:** A keyboard drawn on screen that players use with their controller to type things like names or messages.
**Simple:** Picking letters one by one on a TV screen to search for a film, like on a smart TV.

### battery level API (handheld power state)
**Meaning:** Platform functions on handheld consoles that report battery charge, charging state and power mode, so a title can warn players, save before shutdown or lower power use when battery is low.
**Usage:** "Hook the battery level API and trigger an autosave when the handheld drops under five percent."
**Related:** docked vs handheld mode (hybrid console modes), CPU and GPU clock profiles (performance profiles, boost mode), autosave requirements, battery status integration
**Plain:** A way for games on handheld consoles to check how much battery is left and react, for example by saving before it runs out.
**Simple:** Like a phone warning you at 5% so you can save your document before it switches off.

### SteamOS (Valve's gaming operating system)
**Meaning:** Valve's Arch Linux-based operating system for Steam Deck and other gaming PCs. It boots into a controller-friendly game mode, runs Windows games through Proton, and updates its mostly read-only system as a whole image.
**Usage:** "On SteamOS the installer can't write outside home, because the system partition is read-only."
**Related:** Proton, gamescope, Steam Deck Verified, Steam Linux Runtime
**Plain:** An operating system by Valve that turns a small computer into something like a games console.
**Simple:** A holiday flat with fixed furniture: ready to use, but you don't move the walls.

### gamescope (Steam Deck compositor)
**Meaning:** Valve's small Wayland compositor for games, used by SteamOS game mode. It gives a game its own virtual screen and handles upscaling, frame limiting, HDR and overlays outside the game process.
**Usage:** "The game thinks it runs at 720p because gamescope does the upscaling afterwards."
**Related:** SteamOS, Proton, XWayland, frame pacing
**Plain:** A helper program that shows a game on screen and can scale or limit its pictures.
**Simple:** A picture framer: the painting stays as it is, but the frame decides its size on the wall.

### custom firmware on consoles (CFW)
**Meaning:** Modified system software installed on a console to remove restrictions and run unsigned code. For developers it matters as a source of tampered saves, modified clients and unusual crash reports.
**Usage:** "These crash dumps come from custom firmware, so filter them out of the statistics."
**Related:** homebrew, console ban, modchip, unsigned firmware / custom firmware
**Plain:** Changed system software that lets a console run programs its maker did not allow.
**Simple:** A rented flat where the tenant changed all the locks: the caretaker's rules no longer apply.

### anti-rollback fuses (eFuses, one-time programmable version)
**Meaning:** One-time programmable bits in the chip that record the minimum allowed system version. Newer firmware burns further fuses, so older firmware with known flaws no longer starts. The step is permanent because a burned fuse cannot be reset.
**Usage:** "The anti-rollback fuses are burned on that unit, so it can never boot the old firmware again."
**Related:** secure boot, firmware, system software update, custom firmware on consoles
**Plain:** Tiny one-time switches that stop a console from returning to an old, less secure version.
**Simple:** A turnstile that only turns forward: once through, you can't go back.

### file system path (case sensitivity)
**Meaning:** The text address of a file in the game's data. Some targets treat upper and lower case as different and some restrict separators, length or writable locations, so a path that works on a Windows PC may fail elsewhere.
**Usage:** "The file is Hero.png but the code asks for hero.png, that's why it only breaks on the console."
**Related:** build pipeline, pak file (archive file, asset bundle), save data, build break
**Plain:** The address of a file. Some systems see capital and small letters as different, so the spelling must match exactly.
**Simple:** A strict clerk who says there is no "smith" on file, only "Smith".

### memory page (page size)
**Meaning:** The fixed-size block in which the system reserves, maps and protects memory. Console allocators often choose between smaller and larger page sizes, trading wasted space against fewer address translation misses.
**Usage:** "Use large pages for the streaming pool, but not for lots of tiny allocations."
**Related:** virtual memory, translation lookaside buffer (TLB), memory allocator, memory protection (read, write, execute permissions)
**Plain:** Memory is handed out in equal-sized chunks. Bigger chunks are quicker to keep track of but can waste room.
**Simple:** Storage units come in fixed sizes: rent a large one for one chair and most of it sits empty.

### page fault (access violation)
**Meaning:** A processor exception raised when code touches memory that is not mapped or not permitted. On a console an unhandled one usually ends the title and produces a crash dump with the faulting address.
**Usage:** "Access violation reading near zero, someone dereferenced a null pointer."
**Related:** crash (title crash), memory protection (read, write, execute permissions), null pointer, symbolication (symbolicated crash dump)
**Plain:** The game tried to use memory it was not allowed to, and the system stopped it.
**Simple:** Trying to open a hotel room with no key for it: the alarm sounds and you're escorted out.

### memory protection (read, write, execute permissions)
**Meaning:** Rules on each memory page saying whether it may be read, written or executed, enforced by hardware. They catch stray writes during development and stop retail code from turning data into instructions.
**Usage:** "Mark the config block read-only after loading and see who tries to write to it."
**Related:** memory page (page size), page fault (access violation), just-in-time compilation restriction (JIT ban), memory stomp (memory corruption)
**Plain:** Each part of memory has a sign saying what may be done with it. Breaking the rule stops the program.
**Simple:** A museum where some things may be touched, some only looked at, and staff step in otherwise.

### module loading (PRX, DLL)
**Meaning:** Loading extra code files into a running title, such as PRX modules on PlayStation or DLLs on Xbox. Retail consoles accept only signed modules shipped with the title or provided by the system.
**Usage:** "The middleware comes as a separate module, so load it before the first audio call."
**Related:** dynamic linking, code signing, static library, platform SDK
**Plain:** Parts of the program can be kept in separate files and brought in when needed, as long as they are officially approved.
**Simple:** Calling in a specialist who must show a company badge before entering the workshop.

### just-in-time compilation restriction (JIT ban)
**Meaning:** The rule that retail console titles generally may not create new executable code while running. Scripting languages must then use interpreters or ahead-of-time compilation, which can make script-heavy code noticeably slower than on PC.
**Usage:** "Profile the Lua code on the kit, without JIT it's a lot slower than on your desktop."
**Related:** ahead-of-time compilation (AOT on console), IL2CPP (console scripting backend), memory protection (read, write, execute permissions), interpreter
**Plain:** Just-in-time means translating code while the program runs. Consoles usually forbid it for safety, so games prepare their code beforehand.
**Simple:** An exam where you may bring finished notes but may not write new ones into the rule book.

### hypervisor
**Meaning:** A thin layer that some consoles run beneath the operating system to control access to hardware and memory. On Xbox it keeps the game and the system in separate partitions with their own resources, and elsewhere it mainly helps protect the platform against tampering.
**Usage:** "Your title runs in its own partition, the hypervisor keeps the system apps out of your cores."
**Related:** virtual machine, reserved system resources, secure boot (chain of trust), operating system
**Plain:** A supervisor program below the operating system. It can divide one machine into separate sections and guards what each part may touch.
**Simple:** A building manager who gives each tenant separate rooms and holds the master keys.

### secure boot (chain of trust)
**Meaning:** A startup sequence in which each stage verifies the digital signature of the next, beginning with code fixed in the chip. It ensures the console runs only official system software, and a failed check stops the boot.
**Usage:** "Retail units won't start our unsigned build because the chain of trust rejects it."
**Related:** code signing, digital signature, hypervisor, jailbreak (console jailbreak)
**Plain:** When the console starts, every step checks that the next one really comes from the maker before running it.
**Simple:** A relay where each runner checks the next one's official badge before handing over the baton.

### constrained mode
**Meaning:** An Xbox state in which a title keeps running with reduced resources because something else is in front, for example after the player goes to Home. The title should lower its work and pause gameplay where fitting, and it is suspended if it stays out of focus long enough.
**Usage:** "In constrained mode we drop to a cheaper render path and pause the single-player game."
**Related:** focus loss (input focus), suspend and resume, title lifecycle, reserved system resources
**Plain:** When you leave a game for the console's home screen, it keeps running for a while but gets less computing power, so it should take it easy.
**Simple:** A cook called away from the stove turns the burners down and lets the soup simmer until they are back.

### focus loss (input focus)
**Meaning:** The moment a system menu, dialog or overlay takes over controller input from the title. The game should pause if it can, release held inputs and resume cleanly, and certification checks this behavior.
**Usage:** "The character keeps running after you open the system menu, we never clear input on focus loss."
**Related:** constrained mode, suspend and resume, certification, pause menu
**Plain:** The console's own menu grabs your button presses for a while. The game should wait and not carry on as if you were still playing.
**Simple:** When someone rings the doorbell mid board game, everyone holds their move until you're back.

### suspend deadline (suspend time limit)
**Meaning:** The short time a platform gives a title to react to a suspend notification before it is frozen or terminated. The game must release resources and finish critical writes within it, so long saves cannot start at that point.
**Usage:** "Don't compress the whole save inside the suspend handler, you'll miss the deadline."
**Related:** suspend and resume, save data, certification, title lifecycle
**Plain:** When the console goes to sleep, the game gets only a few moments to wrap up.
**Simple:** The last call before a shop closes: pay for what's in your hand, no time to start browsing.

### HDMI-CEC (one-touch play)
**Meaning:** Consumer Electronics Control, a feature of HDMI that lets a console, television and audio system send commands over the cable. One-touch play turns on the TV and switches input when the console wakes. The console system handles it, not the game.
**Usage:** "The TV switching on by itself during testing is just HDMI-CEC."
**Related:** HDMI, rest mode, remote control, video output
**Plain:** Devices joined by an HDMI cable, the usual screen cable, can wake each other and pick the right input.
**Simple:** Opening your car door switches on the inside light without you touching a switch.
