# System Calls and Console OS

### game OS (title OS, application runtime)
**Meaning:** The constrained runtime environment in which a game executes, presenting file, memory, graphics and service APIs. It is deliberately narrower than a desktop OS and is controlled by the system OS.
**Usage:** "The game OS gives us threads and files, but no shell, registry or arbitrary process launch."
**Related:** system OS, sandboxing, system calls, entitlement

### system OS (console OS, platform OS)
**Meaning:** The privileged operating system running the dashboard, store, accounts, updates and title lifecycle. It owns hardware allocation and can suspend, resume or terminate a game at will.
**Usage:** "The system OS suspended the game when the user opened the friends overlay."
**Related:** game OS, privileged mode, suspend/resume, dashboard

### dashboard (system UI, home screen)
**Meaning:** The system OS interface from which users launch games, manage accounts and change settings, hosting the game as a background process. Returning to the dashboard is a lifecycle event, not program exit.
**Usage:** "Go to the dashboard mid-race and check that our audio ducks within a second."
**Related:** system OS, suspend/resume, lifecycle, quick resume

### system call (syscall)
**Meaning:** A request from game code into console OS services for files, memory, threads, time or devices. Calls are mediated, checked and often asynchronous, unlike direct PC library calls.
**Usage:** "That system call blocks, so move it off the render thread."
**Related:** game OS, system OS, API, privileged calls

### privileged call (system-authenticated call)
**Meaning:** An OS service callable only with elevated entitlement, such as installing packages or managing accounts. Games cannot invoke it merely because the function exists in headers.
**Usage:** "The privileged call returns access denied on retail, even though the devkit allowed it."
**Related:** entitlement checks, sandboxing, system calls, signing

### unprivileged call (title call)
**Meaning:** A normal game-accessible service within the title's granted capabilities. Unprivileged does not mean unrestricted: paths, sizes and concurrency are still policed.
**Usage:** "File reads are unprivileged calls but must stay inside the mounted package."
**Related:** privileged call, sandboxing, entitlements, system calls

### capability (OS capability)
**Meaning:** A discrete permission granted to a title, such as camera access, network use or cloud saves. Capabilities are declared in a manifest and enforced by the system OS.
**Usage:** "Declare the microphone capability or the OS hides the device from the game."
**Related:** entitlement, sandboxing, manifest, permissions

### entitlement (title entitlement)
**Meaning:** A platform-granted right for a specific title, account or console to use content or features, such as owned DLC or online play. Entitlements are checked by the system, not trusted from game code.
**Usage:** "The entitlement check failed offline, so show the cached owned state, not a cart."
**Related:** capability, account system, DLC, licence

### entitlement check
**Meaning:** The system-mediated verification that a user or console may access content or a service. Checks can be online, cached or hardware-bound depending on the feature.
**Usage:** "Run the entitlement check again after account switching; do not cache it per boot."
**Related:** entitlement, account switching, offline mode, platform services

### sandbox (title sandbox)
**Meaning:** Isolation enforced by the system OS limiting a game to its package, save area, memory budget and declared capabilities. Escape attempts fail rather than reaching host files or other titles.
**Usage:** "The sandbox blocks absolute paths, so resolve every file under the package mount."
**Related:** capabilities, entitlement, process model, security

### process model (title process)
**Meaning:** How a console represents a running game as one or more processes with defined memory, threads and lifecycle. Most consoles run a single foreground title process with strict resource ownership.
**Usage:** "Our process model assumes one foreground title, so design for suspend, not multitasking."
**Related:** game OS, memory model, suspend/resume, foreground title

### foreground title (active title)
**Meaning:** The game currently shown and receiving focus in the system OS. Only one title is normally foreground, and background titles face suspension or termination.
**Usage:** "Pause networking retries while we are not the foreground title."
**Related:** process model, background title, suspend/resume, focus

### background title (suspended title)
**Meaning:** A game kept in memory while the user is in the dashboard or another app, subject to resource reclaim and termination. Background execution guarantees are minimal on consoles.
**Usage:** "Assume the background title can be killed; persist state before returning to the dashboard."
**Related:** suspend/resume, quick resume, foreground title, lifecycle

### lifecycle (title lifecycle)
**Meaning:** The system-controlled states of a game from launch through foreground, suspend, resume and termination. Console games must react to lifecycle callbacks promptly and correctly.
**Usage:** "Handle every lifecycle transition in testing, especially low-memory termination."
**Related:** suspend/resume, foreground title, launch, termination

### launch (title launch)
**Meaning:** Starting a game from the dashboard, icon or deep link, including package mounting and process creation. Launch can arrive with arguments, account context or networking hints.
**Usage:** "Cold launch must reach the title screen without a network connection."
**Related:** lifecycle, fast launch, deep link, boot time

### cold boot (cold launch)
**Meaning:** Starting a game when no suspended process exists, requiring full load from package and storage. Cold boot timing and save compatibility are both certification concerns.
**Usage:** "Measure cold boot on a retail kit with the full package, not the devkit shortcut."
**Related:** launch, quick resume, suspend/resume, boot performance

### suspend (title suspension)
**Meaning:** The system OS freezing a game in memory while the user leaves it, with a short window to quiesce rendering, audio and network activity. Suspended state may be discarded under memory pressure.
**Usage:** "On suspend, flush the save and stop the voice stream within the grace period."
**Related:** suspend/resume, quick resume, lifecycle, background title

### resume (title resumption)
**Meaning:** Returning a suspended game to the foreground, often with little or no reload. Resume must reconcile time, network sessions, input focus and rendering state.
**Usage:** "On resume, revalidate the session token instead of trusting the pre-suspend one."
**Related:** suspend/resume, quick resume, lifecycle, session expiry

### suspend/resume semantics
**Meaning:** The contract governing what a game may assume across suspension: timers, threads, sockets, GPU resources and audio are all affected. Semantics are platform-defined and certification-tested.
**Usage:** "Document our suspend/resume semantics for audio before QA writes the test cases."
**Related:** suspend, resume, certification, lifecycle callbacks

### quick resume (instant resume, suspended-state restore)
**Meaning:** Restoring a suspended game process directly to gameplay without reloading from the package. It depends on the system OS retaining the full process image in memory.
**Usage:** "Quick resume exposed a stale clock because we cached wall time at launch."
**Related:** suspend/resume, cold boot, background title, system OS

### termination (title termination)
**Meaning:** The system OS ending a game process, after suspend timeout, crash, user close or resource enforcement. Termination may give no callback, so critical state must already be persisted.
**Usage:** "Autosave after every match because termination can arrive without a shutdown handler."
**Related:** lifecycle, suspend, crash, process model

### memory model (console memory model)
**Meaning:** How the system OS partitions physical memory among system, game and reserved pools. Games receive a fixed allocation and must operate inside it, with no PC-style swap to disk.
**Usage:** "Our memory model reserves graphics memory up front; there is no overcommit to lean on."
**Related:** process model, fixed budgets, allocation, memory pools

### physical memory budget (RAM budget)
**Meaning:** The fixed amount of RAM a title may use on a given console model, enforced by the OS. Exceeding it causes allocation failure or termination, not paging.
**Usage:** "The texture pool blew the physical memory budget on the lower-memory model."
**Related:** memory model, hardware budgets, allocation failure, pool

### virtual memory (address space)
**Meaning:** The per-process address ranges a game can map, distinct from total physical RAM. Console titles often reserve large address spaces while physical residency stays strictly budgeted.
**Usage:** "Reserve the virtual memory arena at boot, then commit pages as assets load."
**Related:** memory model, mapping, reservation, physical budget

### memory mapping (mapping, mmap-style allocation)
**Meaning:** Reserving and committing address ranges as backed, aligned memory for code, data or GPU resources. Alignment and residency rules on consoles are stricter than desktop defaults.
**Usage:** "Align every GPU resource mapping to the platform's required boundary."
**Related:** virtual memory, alignment, GPU resources, allocation

### reservation (address reservation)
**Meaning:** Claiming an address range without yet committing physical memory behind it. Reservations let engines plan arenas while respecting the fixed physical budget.
**Usage:** "Make the reservation at startup so later fragmentation cannot strand the arena."
**Related:** virtual memory, commit, arena allocator, fragmentation

### commit (physical commit)
**Meaning:** Backing reserved addresses with actual physical memory accounted against the title budget. Committing beyond budget fails even when addresses remain available.
**Usage:** "Commit texture pages just before first use to keep the peak budget honest."
**Related:** reservation, memory budget, allocation, paging

### no-swap environment
**Meaning:** The common console rule that memory is not swapped to disk when physical RAM is exhausted. Allocation pressure must be engineered away with pools and budgets, not paging.
**Usage:** "We are in a no-swap environment, so streaming must evict before it allocates."
**Related:** memory model, fixed budgets, eviction, streaming

### thread model (console threading)
**Meaning:** The scheduling, priorities and core assignments the system OS gives title threads. Consoles often reserve cores for the system, so game-visible cores are fewer than the chip advertises.
**Usage:** "Respect the thread model: core zero is partly system-owned, so do not pin the render loop there blindly."
**Related:** CPU budget, cores, scheduling, system OS

### reserved cores (system cores)
**Meaning:** CPU cores or time slices reserved by the system OS for dashboard, services and interrupts. Title code cannot assume exclusive use of the full processor.
**Usage:** "Stress tests must leave headroom for reserved cores during dashboard overlays."
**Related:** thread model, CPU budget, system OS, performance

### priority (thread priority)
**Meaning:** The scheduling importance assigned to a title thread relative to siblings. Wrong priorities starve loading or audio even when total CPU looks idle.
**Usage:** "Raise the audio thread priority or suspend resumption will clip every effect."
**Related:** thread model, scheduling, starvation, CPU budget

### preemption (thread preemption)
**Meaning:** The OS interrupting a running thread to schedule another, including system threads. Console code must tolerate preemption at any instruction boundary.
**Usage:** "Assume preemption between lock-free queue operations; test under heavy system load."
**Related:** threading, scheduling, race conditions, system OS

### asynchronous operation (async OS operation)
**Meaning:** An OS request that completes later through callback, handle polling or event. File, network, package and save operations on consoles are predominantly asynchronous.
**Usage:** "Treat every save write as an asynchronous operation and handle completion explicitly."
**Related:** system calls, callbacks, completion handling, blocking calls

### blocking call (synchronous call)
**Meaning:** A call that waits for completion before returning, freezing the calling thread. Blocking system work on the render or audio thread is a common console defect.
**Usage:** "That blocking call stalls frame production, so move it to the IO thread."
**Related:** asynchronous operation, system calls, thread model, frame pacing

### callback (OS callback)
**Meaning:** A game function invoked by the system OS for events such as suspend, input focus or operation completion. Callbacks have strict timing, threading and re-entrancy rules.
**Usage:** "Do nothing heavy in the OS callback; queue the work for the main thread."
**Related:** lifecycle, asynchronous operation, events, threading

### event queue (system event queue)
**Meaning:** The ordered stream of OS events delivered to a title, from button focus changes to network state. Events must be drained regularly or lifecycle transitions go stale.
**Usage:** "Drain the event queue every frame, especially the suspend notifications."
**Related:** callbacks, lifecycle, input focus, polling

### handle (OS handle)
**Meaning:** An opaque reference to an OS object such as a file, device, socket or GPU resource. Handles encode ownership, lifetime and permitted operations for sandbox checks.
**Usage:** "Close every handle we open or the title will exhaust its handle budget."
**Related:** object lifetime, resource management, sandboxing, ownership

### handle budget
**Meaning:** The finite number of OS objects a title may hold simultaneously. Leaked handles surface at certification as late-run failures rather than early crashes.
**Usage:** "Track the handle budget in soak tests; audio leaks one handle per streamed file."
**Related:** handle, resource leaks, certification, soak testing

### file system model (console file system)
**Meaning:** The read-only package mount plus writable per-title storage enforced by the system OS. Games cannot assume a general-purpose writable disk or POSIX paths.
**Usage:** "Write only under the title's storage root; the package mount is read-only."
**Related:** package mount, save storage, sandboxing, path rules

### package mount (mounted package)
**Meaning:** The OS-attached read-only view of installed game content presented at a logical root. File offsets map to package storage, often with streaming optimisation from the packer.
**Usage:** "Mount the package before opening assets, and keep the handle for the title's lifetime."
**Related:** package format, file system model, streaming, store packaging

### title storage (per-title storage)
**Meaning:** The writable, sandboxed area owned by one game for saves, caches and settings. Storage is quota-limited and may be cleared by the system OS.
**Usage:** "Keep caches inside title storage with a quota, or the OS will purge them mid-session."
**Related:** save data, file system model, storage quota, sandbox

### storage quota
**Meaning:** The maximum disk space a title may consume for saves, caches and downloads. Exceeding quota fails writes that PC code expects to succeed.
**Usage:** "Enforce the storage quota ourselves and evict caches before save writes fail."
**Related:** title storage, save data, cache eviction, disk constraints

### user profiles (system user slots)
**Meaning:** Console-level identities for players, distinct from in-game accounts, each owning saves, trophies and settings. The active primary user determines save ownership and service context.
**Usage:** "Listen for profile switches; the primary user changed while we were suspended."
**Related:** account system, primary user, saves, platform services

### primary user (active user)
**Meaning:** The signed-in console profile the foreground title is bound to, who owns privileges, entitlements and save slots. Input from other profiles does not change the primary user automatically.
**Usage:** "Prompt to switch the primary user before loading that profile's save."
**Related:** user profiles, entitlement checks, account switching, saves

### account switching (profile switching)
**Meaning:** Changing the signed-in console user while a title runs or is suspended. Games must unload or rebind user-bound state such as saves, achievements and entitlements.
**Usage:** "Account switching invalidates our cached entitlements, so recheck on every switch."
**Related:** primary user, entitlement checks, suspend/resume, saves

### guest user (temporary profile)
**Meaning:** A limited profile usable without full account registration, often dropped at session end. Guest saves and progress may not persist or earn rewards.
**Usage:** "Warn guests that progress will not save to the cloud under a guest user."
**Related:** user profiles, account system, save persistence, entitlements

### time source (system clock)
**Meaning:** The OS-provided wall-clock and monotonic timers available to a title. Console clocks can change with user settings, network sync or suspend gaps.
**Usage:** "Use the monotonic time source for frame pacing, not the wall clock."
**Related:** timers, suspend/resume, monotonic clock, wall clock

### monotonic clock
**Meaning:** A timer that advances steadily regardless of wall-clock adjustments, stopping or gap behaviour depending on platform rules. Frame and timeout logic should prefer it.
**Usage:** "Measure the hitch with the monotonic clock so suspend gaps do not inflate it."
**Related:** time source, timers, suspend/resume, frame pacing

### locale and region handling (system locale)
**Meaning:** User-selected language, region, date and number formats supplied by the system OS. Games must localise from these signals rather than hard-coding PC conventions.
**Usage:** "Read the system locale at boot and rebuild text layout before first display."
**Related:** localisation, region codes, store packaging, user settings

### power state (console power states)
**Meaning:** Console-wide states such as on, standby, rest-instant-on or fully off, controlled by the system OS. Titles receive warnings or lose power entirely depending on the transition.
**Usage:** "Flush pending saves when the power state changes to standby."
**Related:** suspend/resume, lifecycle, system OS, update handling

### crash handling (title crash reporting)
**Meaning:** The system OS capture of a fatal title exception, producing dumps and error codes instead of a desktop crash dialog. Games rarely see their own crash handling; the platform does.
**Usage:** "Crash handling uploaded the dump automatically; check the developer portal for the report."
**Related:** crash dump, certification, exception, diagnostics

### error codes (OS result codes)
**Meaning:** Structured return values from system calls distinguishing retryable, fatal and user-actionable failures. Console code must branch on codes, not on message text.
**Usage:** "Branch on the error code: storage full and network busy need opposite responses."
**Related:** system calls, asynchronous operations, retry policy, diagnostics

### retryable error
**Meaning:** A transient failure, such as a busy device or network hiccup, where repeating the operation later may succeed. Policy decides backoff and user visibility.
**Usage:** "Network busy is a retryable error, so back off instead of failing the save."
**Related:** error codes, backoff, asynchronous operations, network errors

### fatal error (non-recoverable error)
**Meaning:** A failure from which the operation or title cannot continue, such as corrupt package data or exhausted memory. Fatal errors must fail cleanly and early, not loop forever.
**Usage:** "Treat a corrupt mount as a fatal error and show the platform error screen."
**Related:** error codes, crash handling, certification, recovery

### versioned structs (versioned API structs)
**Meaning:** API parameter blocks carrying an explicit size or version field so the OS tolerates growth across SDK releases. Games must zero and stamp them exactly as documented.
**Usage:** "Set the versioned struct size from the SDK macro, never a hand-counted number."
**Related:** API versioning, ABI, platform SDK, compatibility

### zero-initialisation requirement
**Meaning:** The rule that API structs and buffers must be fully zeroed before calls on some console SDKs. Uninitialised tails cause nondeterministic platform-specific bugs.
**Usage:** "Zero-initialise every request struct; the OS reads reserved fields we left as garbage."
**Related:** versioned structs, ABI, undefined behaviour, debugging

### alignment requirement (memory alignment)
**Meaning:** The platform-mandated address boundaries for data, DMA buffers and GPU resources. Misaligned access can fault on consoles where PC hardware silently tolerates it.
**Usage:** "Respect the alignment requirement or the GPU upload faults only on retail hardware."
**Related:** memory mapping, GPU resources, ABI, hardware

### direct memory access (DMA)
**Meaning:** Hardware moving data between memory and devices without CPU copying, used for storage, network and GPU transfers. Buffers for DMA must meet alignment, residency and cache rules.
**Usage:** "Pin the DMA staging buffer so the transfer survives until completion."
**Related:** alignment, asynchronous operations, storage IO, GPU uploads

### cache coherence (CPU/GPU cache coherence)
**Meaning:** The rules ensuring CPU-written data is visible correctly to GPUs and DMA devices after flush or invalidate operations. Consoles expose coherence duties that PC APIs often hide.
**Usage:** "Flush the cache after writing the vertex buffer or the GPU renders stale data."
**Related:** GPU resources, DMA, memory model, graphics APIs

### foreground restriction (single-title policy)
**Meaning:** The policy that one full game runs in the foreground while others are suspended or closed. PC-style multitasking assumptions do not translate.
**Usage:** "The foreground restriction means our PC toy-mode second window has no console equivalent."
**Related:** process model, background title, system OS, multitasking

### system software update (OS update)
**Meaning:** A platform-issued update to the console operating system, drivers and system apps. Updates can change APIs, performance and suspend behaviour under shipped games.
**Usage:** "Regression-test on the preview system software update before the lab upgrades."
**Related:** firmware, devkit provisioning, compatibility, platform holder

### kernel (console kernel)
**Meaning:** The lowest privileged core of the system OS mediating hardware, processes and security. Games never run in kernel mode and interact only through the game OS surface.
**Usage:** "Our code is user-mode only; kernel services arrive as validated system calls."
**Related:** system OS, privileged calls, sandboxing, game OS

### user mode (unprivileged execution)
**Meaning:** The restricted execution mode of title code, separated from kernel and system services. Faults and policy violations are contained by this boundary.
**Usage:** "User mode means every device access is a checked system call, never a direct register write."
**Related:** privileged calls, sandboxing, kernel, game OS
