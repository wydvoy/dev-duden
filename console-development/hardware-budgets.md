# Hardware Budgets

### fixed hardware (fixed-spec hardware)
**Meaning:** A console's unchanging CPU, GPU, memory and storage specification for its whole lifetime, unlike expandable PCs. Every optimisation target is a fixed number, not a range of user machines.
**Usage:** "Fixed hardware means one memory number to design against, not a tier list."
**Related:** hardware budgets, memory budget, performance targets, platform holder
**Plain:** A console's processor, graphics, memory and storage stay the same for its entire life, unlike PCs that can be upgraded. Developers aim for one known machine, not many different ones.
**Simple:** Every player's console has exactly the same memory and parts, so a game's designers can plan around one known machine.

### hardware budgets (performance budgets)
**Meaning:** The fixed amounts of CPU, GPU, memory, bandwidth and storage a title may consume on a console. Budgets define the engineering envelope from first design to certification.
**Usage:** "Every subsystem lead owns a slice of the hardware budgets and defends it."
**Related:** fixed hardware, memory budget, CPU budget, GPU budget
**Plain:** The fixed amounts of processing power, graphics power, memory, data speed and storage a game may use on a console. These limits guide the work from first design to the console maker's final approval.
**Simple:** A team gets one fixed box of building bricks. The castle, moat and towers must all fit using only those bricks.

### memory budget (RAM budget)
**Meaning:** The fixed RAM a title may use on a given console model, enforced by the OS with no swap fallback. Budgets are split across code, assets, audio and streaming.
**Usage:** "The memory budget left almost nothing for streaming, so we compressed the audio."
**Related:** fixed hardware, no-swap environment, hardware budgets, peak usage
**Plain:** The fixed amount of working memory a game may use on one console model. The system enforces the limit with no overflow space on disk, so the team splits it between code, art, sound and loading.
**Simple:** A suitcase has one fixed size. Clothes, shoes and books must share it, so packing bulky boots means leaving something else behind.

### peak memory usage
**Meaning:** The highest memory consumption a title reaches under any legal play condition, including streaming and suspend. Certification measures peaks, not idle averages.
**Usage:** "Peak memory usage during fast travel blew the budget by ten megabytes."
**Related:** memory budget, streaming, hardware budgets, stress testing
**Plain:** The most memory a game ever uses at one moment in any allowed way of playing, including loading new areas and pausing. Console approval checks this highest point, not the calm average.
**Simple:** A bathtub rarely overflows while you sit still. The test is the moment someone cannonballs in and the water rises highest.

### steady-state memory (idle memory)
**Meaning:** Memory use in typical sustained play, distinct from transient peaks. Engines tune pools so steady state leaves headroom for peaks.
**Usage:** "Steady-state memory is fine; it is the streaming peaks that fail certification."
**Related:** peak memory usage, memory budget, pools, streaming
**Plain:** How much memory a game uses during normal, ongoing play, as opposed to brief spikes. Teams tune it so enough room stays free for those spikes.
**Simple:** A fridge is usually half full on a normal week. You keep it that way so the holiday shopping still fits.

### memory headroom (reserve)
**Meaning:** Unused margin held below the hard memory budget to absorb fragmentation and unexpected allocations. Headroom is planned, not accidental.
**Usage:** "We keep five percent headroom for the OS and fragmentation."
**Related:** memory budget, fragmentation, pools, allocation failure
**Plain:** Unused memory deliberately kept free below the hard limit. That spare room soaks up wasted gaps and surprise needs, and teams plan it on purpose.
**Simple:** You leave the last inch of a cup empty so the drink doesn't spill when someone bumps the table.

### fragmentation (memory fragmentation)
**Meaning:** Wasted free memory in unusable slivers that prevents large allocations despite total free space. Console titles cannot lean on swapping, so fragmentation is a real failure mode.
**Usage:** "Fragmentation stranded the arena after hours of streaming; pool allocation fixed it."
**Related:** memory budget, pools, arenas, long-session stability
**Plain:** Free memory gets broken into small scattered gaps, so a large request fails even though enough total space is free. Consoles cannot borrow disk space as backup, so this really breaks games.
**Simple:** A parking lot has five empty spots, all far apart. The bus needing five spots in a row still can't park.

### pool allocation (memory pools)
**Meaning:** Pre-allocating fixed-size blocks from arenas to avoid per-object allocation overhead and fragmentation. Console engines rely on pools because budgets are fixed.
**Usage:** "Every entity comes from a pool; there is no per-frame malloc on the console target."
**Related:** arenas, fragmentation, memory budget, steady-state memory
**Plain:** Setting aside many same-size memory slots ahead of time, then handing them out and taking them back. This avoids the cost and scattered gaps of grabbing memory piece by piece.
**Simple:** A bowling alley keeps a rack of identical shoes. Players borrow a pair and return it instead of buying new ones each game.

### arena allocator
**Meaning:** A large reserved block sub-allocated linearly or by size class, sized to the hardware budget. Arenas make usage predictable and certification peaks measurable.
**Usage:** "The arena allocator caps gameplay memory at the budget by construction."
**Related:** pool allocation, memory budget, reservation, fragmentation
**Plain:** One big block of memory is reserved up front, sized to the limit, and then handed out in pieces from inside it. Memory use stays predictable and its highest point easy to measure.
**Simple:** A family gets one shelf in a shared fridge. Each person takes space only on that shelf, so the family can never take more.

### scratch memory (transient allocation)
**Meaning:** Short-lived memory reused across frames for temporary computations, sized from budget headroom. Scratch buffers avoid allocation churn during play.
**Usage:** "The culling pass reuses scratch memory instead of allocating every frame."
**Related:** arenas, frame pacing, memory budget, allocation churn
**Plain:** Short-lived memory used for temporary calculations, cleared and reused every frame (each single picture the game draws). Reusing it avoids constantly grabbing and releasing memory during play.
**Simple:** A whiteboard holds quick math for one problem, gets wiped, then holds the next. Nobody buys a new board each time.

### stack budget (call stack limits)
**Meaning:** The finite stack space per console thread, smaller than desktop defaults. Deep recursion or large stack objects fail on consoles where PC would shrug.
**Usage:** "The stack budget forbids deep recursion, so the parser is iterative."
**Related:** thread model, memory model, recursion, hardware budgets
**Plain:** Each console task gets a small, fixed workspace for its chain of steps, smaller than on a desktop computer. Code that nests too deeply or stores big things there crashes on console.
**Simple:** A small notepad holds your list of tasks within tasks. Nest too many, and you run out of pages mid-thought.

### allocation failure (out of memory)
**Meaning:** An allocation exceeding the title budget or address space, returning failure instead of paging. Titles must handle allocation failure gracefully, not crash.
**Usage:** "Allocation failure during streaming evicted the oldest cache entry and retried."
**Related:** memory budget, no-swap environment, pools, error handling
**Plain:** A request for memory fails because it goes over the game's limit or available space, and the console returns a failure instead of borrowing disk space. Games must handle this calmly, not crash.
**Simple:** Your backpack is full when you try to add a book. You take out an old one first instead of ripping the bag.

### CPU budget (processor budget)
**Meaning:** The share of console CPU capacity a title may consume, with cores partly reserved by the system. Budgets are per-frame or per-subsystem and fixed.
**Usage:** "The CPU budget leaves two cores for gameplay; the rest is system and audio."
**Related:** thread model, reserved cores, hardware budgets, frame budget
**Plain:** The share of the console's processor (the chip that runs game logic) a game may use, since the system keeps some for itself. The share is fixed, set per frame or per game part.
**Simple:** A family shares one kitchen, but Grandma always keeps two burners. Everyone else cooks dinner on the remaining ones.

### frame budget (frame time budget)
**Meaning:** The time available per frame at the target rate, such as 16.6 milliseconds at 60 hertz. Every subsystem is engineered against the frame budget.
**Usage:** "The frame budget is sixteen milliseconds; loading alone takes twelve."
**Related:** frame pacing, CPU budget, GPU budget, performance targets
**Plain:** The time available to prepare each picture the game shows, such as about 16.6 thousandths of a second at 60 pictures per second. Every game part is built to fit inside that time.
**Simple:** A flipbook artist must finish each page before the next flip. Too slow on one page, and the animation jerks.

### CPU profiling (CPU analysis)
**Meaning:** Measuring per-thread and per-function CPU cost on target hardware with platform tools. Profiling against the CPU budget finds overruns PC testing hides.
**Usage:** "CPU profiling showed the physics thread eating half the CPU budget."
**Related:** CPU budget, profiling tools, hardware budgets, optimisation
**Plain:** Measuring how much processor time each task and each piece of code uses, on the real console with its own tools. Comparing against the limit finds overruns that desktop testing misses.
**Simple:** A stopwatch on every runner in a relay shows exactly which one is making the team late.

### GPU budget (graphics budget)
**Meaning:** The GPU capacity and memory a title may consume per frame and overall, fixed by the console hardware. GPU budgets constrain resolution, passes and effects.
**Usage:** "The GPU budget cannot afford four-sample multisampling plus HDR bloom together."
**Related:** GPU memory, render resolution, hardware budgets, platform graphics
**Plain:** The graphics chip's work and memory a game may use per picture and overall, fixed by the console's hardware. That limit decides sharpness, drawing steps and visual effects.
**Simple:** A painter has a set amount of paint per poster. Adding sparkle means making the sky less detailed.

### bandwidth budget (memory bandwidth budget)
**Meaning:** The fixed memory throughput available to CPU, GPU, storage and network engines combined. Bandwidth often binds before compute on console hardware.
**Usage:** "We are bandwidth-bound, not compute-bound, so compress the streaming textures."
**Related:** bandwidth, hardware budgets, GPU budget, streaming
**Plain:** The fixed amount of data that can move in and out of memory each moment, shared by every part of the console. On consoles this often runs out before raw processing power does.
**Simple:** A highway has a set number of lanes shared by cars, trucks and buses. Fast engines don't help when traffic jams.

### cache budget (cache utilisation)
**Meaning:** Effective use of the console's fixed cache hierarchy to reduce bandwidth and latency. Console cache sizes are known and constant, enabling targeted tuning.
**Usage:** "The cache budget rewards blocking-friendly data layout on this hardware."
**Related:** bandwidth, memory layout, hardware budgets, optimisation
**Plain:** Making good use of the console's small, fast holding spots for recently used data (caches), which are a known, fixed size. Fitting data well cuts trips to slower memory and waiting time.
**Simple:** A cook keeps the most-used spices on the counter. Fewer trips to the pantry mean dinner cooks faster.

### memory layout (data layout)
**Meaning:** How structures and buffers are arranged in memory for the console's caches and GPU. Fixed hardware makes layout tuning stable and measurable.
**Usage:** "The memory layout change cut cache misses on the entity arrays."
**Related:** cache budget, hardware budgets, alignment, optimisation
**Plain:** How a game's data is arranged in memory so the console's chips can reach it quickly. Because the hardware never changes, layout improvements give steady, measurable gains.
**Simple:** Arranging groceries in store order means one smooth walk through the aisles instead of zigzagging back and forth.

### alignment (data alignment)
**Meaning:** Platform-required address boundaries for CPU data, DMA buffers and GPU resources. Alignment rules are stricter on consoles than PC.
**Usage:** "Respect the alignment or the DMA transfer faults only on retail hardware."
**Related:** memory layout, GPU resources, hardware budgets, memory mapping
**Plain:** Rules that data must start at certain memory positions the platform requires, for the processor, direct memory copies and graphics. Consoles enforce these rules more strictly than desktop computers.
**Simple:** Egg cartons only work when each egg sits in its own cup. Put one between cups and the lid won't close.

### storage budget (disk budget)
**Meaning:** The fixed or limited storage a title occupies, including install size, saves and caches. Storage budgets shape compression and streaming decisions.
**Usage:** "The storage budget forced the audio into a separate download pack."
**Related:** install size, package contents, hardware budgets, compression
**Plain:** The fixed or limited disk space a game takes up, including installation, saved games and stored temporary files. That limit shapes how much data is squeezed and loaded during play.
**Simple:** A phone almost full forces a choice: keep the game, but move extra music into a separate optional download.

### download size (download footprint)
**Meaning:** The data a user must download before or during play, often smaller than install size via compression and streaming. Download size affects launch conversion.
**Usage:** "The download size stays under a gigabyte with streaming assets deferred."
**Related:** storage budget, streaming, compression, store packaging
**Plain:** How much data a player must download before or during play. Squeezing data and fetching some later can make it smaller than the installed size, and it affects how many people start playing.
**Simple:** A game starts after a short download, then quietly fetches later levels while you play the first.

### streaming (asset streaming)
**Meaning:** Loading assets from storage during play instead of all at once, bounded by fixed storage speed and memory budgets. Console streaming exploits predictable hardware.
**Usage:** "Streaming keeps the memory budget intact by evicting what is no longer near the player."
**Related:** storage budget, memory budget, bandwidth, load performance
**Plain:** Loading game content from storage while the player plays, instead of all at once, limited by storage speed and memory. Consoles rely on their predictable hardware to plan this.
**Simple:** A train track crew lays new rails just ahead of the train and picks up the ones behind.

### load time (loading performance)
**Meaning:** The time to reach play from launch or a scene transition, judged against platform expectations. Load times are engineered against fixed storage speed.
**Usage:** "The load time target is five seconds on cold launch, measured on a retail kit."
**Related:** cold boot, storage budget, streaming, boot time requirement
**Plain:** The time from starting a game, or changing scenes, until you can play, judged against platform expectations. Teams plan it around the console's fixed storage speed.
**Simple:** You press Start, watch a spinning logo, and finally run around. That wait is what the team works to shorten.

### I/O budget (storage throughput)
**Meaning:** The fixed storage throughput available to a title for reads, writes and streaming. I/O budgets constrain asset sizes and streaming design.
**Usage:** "The I/O budget cannot stream 4K textures and uncompressed audio together."
**Related:** streaming, storage budget, bandwidth, load time
**Plain:** The fixed amount of reading and writing to storage a game can do, shared by loading and saving. That limit restricts how big game content can be and how loading during play works.
**Simple:** One straw for a thick milkshake. You can't drink two shakes at once through it, however thirsty you are.

### thermal throttling (thermal limits)
**Meaning:** Automatic reduction of CPU and GPU clocks under sustained heat, more likely in a compact enclosure. Performance targets must hold when throttled.
**Usage:** "The frame budget must hold after thirty minutes of thermal throttling."
**Related:** fixed hardware, stress testing, GPU budget, performance targets
**Plain:** When a console gets hot for a long time, it automatically slows its chips to cool down. Small console cases make this more likely, so speed goals must still be met while slowed.
**Simple:** A runner slows down on a hot day to avoid overheating. The race plan must still work at that slower pace.

### sustained performance (sustained frame rate)
**Meaning:** Performance maintained over long sessions as thermals and caches settle, distinct from burst benchmarks. Consoles throttle where desktops hold clocks.
**Usage:** "Sustained performance drops five percent after an hour; the design absorbs it."
**Related:** thermal throttling, stress testing, frame budget, performance targets
**Plain:** How well a game keeps its speed over long play sessions, after heat builds up and the chips settle, as opposed to short test bursts. Consoles slow down when hot, where desktops often hold full speed.
**Simple:** A sprinter wins the first hundred meters. The marathon shows who can keep a steady pace for hours.

### stress testing (load testing)
**Meaning:** Deliberately heavy scenarios pushing CPU, GPU, memory and thermals to reveal budget overruns. Stress tests run on retail kits to include thermal behaviour.
**Usage:** "The stress test filled every streaming queue and found the memory peak."
**Related:** peak memory usage, thermal throttling, soak testing, hardware budgets
**Plain:** Running deliberately heavy scenes that push the processor, graphics, memory and heat to find where limits break. Tests run on store-bought consoles so real heat behavior is included.
**Simple:** Before the party, you pile every guest's coat on the bed to see if it collapses.

### worst-case scenario (worst case)
**Meaning:** The heaviest legal play condition used to size budgets, such as a crowded scene plus fast travel. Consoles have no spare capacity to absorb worst cases silently.
**Usage:** "We budget for the worst-case scenario: crowded city at night with rain."
**Related:** hardware budgets, peak memory usage, stress testing, load time
**Plain:** The heaviest allowed situation a player could create, used to set limits, such as a crowded scene during fast travel. Consoles have no spare power to quietly absorb such moments.
**Simple:** A bridge is built for rush hour with packed trucks, not for a quiet Sunday morning.

### average versus worst case (averaging trap)
**Meaning:** The PC habit of tuning to averages fails on fixed hardware where worst-case hitches fail certification. Budgets are planned against worst cases.
**Usage:** "Do not average the frame times; the certification tester plays the worst checkpoint."
**Related:** frame pacing, worst-case scenario, performance certification, frame budget
**Plain:** Tuning a game to average speed works on adjustable desktop computers but fails on consoles, where one bad slow moment fails approval. Limits are planned for the worst moments instead.
**Simple:** A pizza delivery averaging twenty minutes sounds fine, until one customer waits two hours and complains.

### hitches (frame hitches, stalls)
**Meaning:** Single or recurring frame-time spikes exceeding the frame budget during play. Console hitches trace to loading, allocation or shader compilation.
**Usage:** "The hitches came from per-frame allocation, not from the GPU budget."
**Related:** frame pacing, frame budget, allocation, streaming
**Plain:** Sudden single or repeated frame delays (frames are the separate pictures a game draws) that go over the time allowed. On consoles they usually come from loading, grabbing memory or preparing graphics on the spot.
**Simple:** A movie freezes for a split second during a chase, then continues. Everyone notices the jump.

### stutter (micro-stutter)
**Meaning:** Small irregular pacing variations below full hitch level that still hurt perceived smoothness. Fixed hardware makes stutter reproducible and tunable.
**Usage:** "Micro-stutter every few seconds traced to the streaming queue refilling."
**Related:** frame pacing, streaming, hitches, hardware budgets
**Plain:** Small, uneven timing differences between pictures, smaller than a full freeze, that still make motion feel less smooth. On consoles the same stutter happens every time, so teams can find and fix it.
**Simple:** A clock's second hand ticks slightly unevenly. Each tick arrives, but the rhythm feels off.

### performance targets (frame-rate targets)
**Meaning:** The platform or publisher frame-rate and responsiveness bars a title must meet on fixed hardware. Targets are fixed numbers, not adaptive ranges.
**Usage:** "The performance target is sixty frames in gameplay, thirty in cutscenes."
**Related:** frame budget, hardware budgets, performance certification, frame pacing
**Plain:** The fixed speed and quick-reaction goals a console or publisher sets for a game. They are exact numbers, not flexible ranges.
**Simple:** A teacher says the essay must be exactly two pages. Close enough doesn't count.

### performance certification (performance requirements)
**Meaning:** Platform expectations that a title meets frame-rate, hitch and loading bars at submission. Performance fails certification when budgets are missed in defined scenes.
**Usage:** "Performance certification passed only after we cut the post-processing chain."
**Related:** performance targets, frame pacing, certification, hardware budgets
**Plain:** The console maker's check, before release, that a game meets its speed, smoothness and loading goals. The game fails when it misses those limits in specific scenes.
**Simple:** A driving examiner checks your parking, turns and stops. Miss the parallel parking and you don't get the license.

### optimisation targets (performance goals)
**Meaning:** Per-subsystem goals derived from the hardware budgets, such as draw time, allocation count or bandwidth use. Targets guide engineering decisions before profiling proves them.
**Usage:** "The optimisation target for the UI pass is one millisecond on the frame budget."
**Related:** hardware budgets, frame budget, profiling, performance targets
**Plain:** Engineers set limits for each part of a game's system based on hardware capabilities. These limits help decide how to build features before testing.
**Simple:** A game's menu must load in one second. Designers choose simple graphics to meet this time goal.

### profiling-driven optimisation (measure first)
**Meaning:** Tuning fixed-hardware performance from platform profiler data rather than guesswork. Predictable hardware makes measurement-to-fix loops fast.
**Usage:** "Profiling-driven optimisation found the bandwidth hog in one capture, not ten guesses."
**Related:** profiling tools, hardware budgets, GPU budget, CPU budget
**Plain:** Improving console speed based on measurements from the platform's tools rather than guessing. Because the hardware never changes, measuring and then fixing goes quickly.
**Simple:** A plumber uses a camera to find the clog instead of digging up the whole yard.

### deterministic performance (predictable performance)
**Meaning:** The console advantage that fixed hardware makes performance predictable and repeatable across all units. Titles can tune to exact numbers and trust they hold everywhere.
**Usage:** "Deterministic performance means the console tune is the shipping tune."
**Related:** fixed hardware, performance targets, profiling, hardware budgets
**Plain:** Because every console unit has identical hardware, a game runs the same way on all of them. Teams can tune to exact numbers and trust them everywhere.
**Simple:** A cake recipe tested in one oven works the same in a million identical ovens.

### no-tier design (single-spec design)
**Meaning:** Designing for exactly one hardware specification instead of PC-style tiers and settings menus. Console design fixes quality targets rather than offering scalable options.
**Usage:** "No-tier design means one texture set tuned to the fixed memory budget."
**Related:** fixed hardware, hardware budgets, optimisation targets, performance targets
**Plain:** Designing a game for exactly one hardware setup, instead of offering low, medium and high settings like on desktop computers. The quality is decided once rather than chosen by players.
**Simple:** A restaurant serves one set menu cooked perfectly, instead of letting each guest pick spice level and portion.

### scalable quality (quality scaling)
**Meaning:** Where consoles do offer scaling, such as resolution or effect levels, within fixed budgets rather than hardware tiers. Quality scaling is a tuning knob, not a tier system.
**Usage:** "Scalable quality adjusts effects within the budget instead of swapping hardware tiers."
**Related:** render resolution, hardware budgets, optimisation targets, frame pacing
**Plain:** When consoles do offer adjustable quality, such as sharpness or effect levels, it works inside the fixed limits rather than splitting players by machine strength. Quality is a dial, not separate tiers.
**Simple:** A volume knob turns the sound up or down, but the speaker has one fixed maximum. Nobody buys a stronger speaker to go louder.

### dynamic resolution scaling (adaptive resolution)
**Meaning:** Runtime render-resolution adjustment to hold the frame budget under GPU load on fixed hardware. Console scaling respects fixed display modes.
**Usage:** "Dynamic resolution scaling holds sixty frames in the busiest scenes."
**Related:** render resolution, GPU budget, frame pacing, hardware budgets
**Plain:** The game lowers or raises the sharpness of each picture while running, so busy moments still fit the time per picture. On consoles this stays within the TV output settings the system supports.
**Simple:** During a huge explosion the picture gets slightly blurrier, but the action never slows down.

### quality/performance trade-offs (quality trade-offs)
**Meaning:** Deliberate choices trading visual fidelity for budget adherence on fixed hardware. Trade-offs are made once and tuned, not per user.
**Usage:** "The quality trade-offs kept volumetric fog but halved its resolution."
**Related:** optimisation targets, hardware budgets, render resolution, performance targets
**Plain:** Deliberate choices to give up some visual detail so the game stays within its fixed limits. The choices are made once and tuned by the team, not set by each player.
**Simple:** The team shrinks the forest's shadows so the game keeps running smoothly. Every player sees the same trimmed shadows.

### fixed-function advantage (platform advantages)
**Meaning:** Console hardware traits, such as fixed blocks or unified budgets, that reward specific optimisations absent on PCs. Understanding the advantage guides engine design.
**Usage:** "The fixed-function advantage lets us upscale the UI almost for free."
**Related:** fixed hardware, GPU architecture, platform graphics, optimisation
**Plain:** Special console hardware features, such as built-in chips for specific jobs or shared memory, that reward certain techniques desktop computers lack. Knowing them guides how game technology is built.
**Simple:** A kitchen has a built-in pizza oven, so the chef plans pizza night instead of using the regular stove.

### console porting budgets (port budgets)
**Meaning:** The discipline of re-deriving per-subsystem budgets when porting from a scalable PC baseline to fixed console hardware. PC habits like per-frame allocation must be re-planned.
**Usage:** "Console porting budgets replace our PC settings menu with one tuned configuration."
**Related:** hardware budgets, porting, optimisation targets, fixed hardware
**Plain:** Working out new limits for each part of a game when moving it from adjustable desktop computers to fixed console hardware. Desktop habits, like grabbing memory every picture, must be planned again.
**Simple:** Moving from a big house into a small apartment means deciding again what furniture fits in each room.

### memory breakdown (budget allocation)
**Meaning:** The planned split of the memory budget across code, scenes, audio, streaming and UI. Breakdowns are owned per subsystem and reviewed against peaks.
**Usage:** "The memory breakdown allocates half to scenes and a quarter to streaming."
**Related:** memory budget, peak memory usage, pools, hardware budgets
**Plain:** The planned split of the memory limit between code, scenes, sound, loading and menus. Each part has an owner, and the split is checked against the highest memory moments.
**Simple:** A monthly allowance split: half for food, some for rent, some for fun. Each envelope has its own owner.

### streaming cache (streaming buffer)
**Meaning:** A fixed-size memory region holding recently streamed assets, sized from the memory budget. Cache size bounds how far ahead streaming can read.
**Usage:** "The streaming cache is capped so fast travel cannot exhaust the memory budget."
**Related:** streaming, memory budget, storage budget, eviction
**Plain:** A fixed-size memory area holding recently loaded game content, sized from the memory limit. Its size sets how far ahead loading can work.
**Simple:** A small waiting room holds the next few patients. More can't arrive until earlier ones are called in.

### eviction (cache eviction)
**Meaning:** Discarding least-needed streamed or cached data to make room under fixed budgets. Eviction policies must never evict something immediately needed.
**Usage:** "Eviction by distance keeps the streaming cache within its budget."
**Related:** streaming, streaming cache, memory budget, no-swap environment
**Plain:** A cache holds temporary copies for quick access. When space runs low, the program chooses which copies to discard based on what it expects to need next.
**Simple:** Your game frees memory for the next town by dropping a copy of the previous town’s map. The original stays on disk.

### compression (asset compression)
**Meaning:** Reducing asset size for storage and bandwidth budgets using platform-supported formats. Compression choices trade CPU decode cost against fixed budgets.
**Usage:** "Compression cut the download size in half at a small CPU decode cost."
**Related:** storage budget, bandwidth, texture compression format, load time
**Plain:** Shrinking game content to fit storage and data-speed limits using formats the platform supports. Smaller files cost processor time to unpack, so teams balance the two.
**Simple:** Vacuum bags squash clothes into a tiny suitcase, but unpacking them at the hotel takes extra time.

### CPU decode cost (decompression cost)
**Meaning:** The CPU time spent decompressing assets, counted against the CPU budget. Compression trades storage and bandwidth against decode cost.
**Usage:** "The CPU decode cost of the audio codec fits the budget at thirty-two streams."
**Related:** compression, CPU budget, hardware budgets, optimisation targets
**Plain:** The processor time spent unpacking squeezed game content, counted against the processor's limit. Squeezing saves storage and data speed but costs this unpacking time.
**Simple:** Flat-pack furniture fits in your car, but you still spend an evening building it.

### audio budget (audio memory and CPU)
**Meaning:** The memory, CPU and stream counts allocated to audio on fixed hardware. Audio budgets include voice, music and effects simultaneously.
**Usage:** "The audio budget caps concurrent streams to keep the memory budget intact."
**Related:** memory budget, streaming, compression, hardware budgets
**Plain:** The memory, processor time and number of simultaneous sound streams set aside for sound on a console. That share must cover voices, music and effects playing together.
**Simple:** A band gets one stage. Singer, drums and guitar must all fit and play at once.

### voice budget (voice channels)
**Meaning:** Limits on concurrent voice channels and their memory and bandwidth cost on consoles. Voice budgets interact with platform voice and party features.
**Usage:** "The voice budget allows eight channels plus one party mix."
**Related:** audio budget, bandwidth, platform services, compression
**Plain:** Limits on how many voice-chat channels can run at once on a console, and their memory and data cost. These limits interact with the console's own voice and group-chat features.
**Simple:** A group call allows only a set number of people talking. Add more friends and someone can't join.

### input latency (system latency)
**Meaning:** The end-to-end delay from controller input to visible response, engineered within fixed budgets. Console input latency is a tuned, reproducible number.
**Usage:** "Input latency is under two frames at sixty hertz on the console target."
**Related:** frame budget, frame pacing, hardware budgets, input
**Plain:** The total delay from pressing a controller button to seeing the result on screen. On consoles this is tuned within fixed limits and gives the same number every time.
**Simple:** You press Jump, and the hero leaps almost instantly. Any delay makes the game feel sluggish.

### responsiveness (system responsiveness)
**Meaning:** How quickly a console title reacts to input and system events, including menus and lifecycle. Responsiveness expectations differ from PC background-heavy behaviour.
**Usage:** "Responsiveness includes suspend resume, not just gameplay input lag."
**Related:** input latency, suspend/resume, frame pacing, hardware budgets
**Plain:** How quickly a console game reacts to player input and system events, including menus, pausing and resuming. Console players expect quicker reactions than desktop programs juggling background tasks often give.
**Simple:** You open the pause menu, close it, and return from sleep mode. Each one snaps back without waiting.

### boot performance (launch performance)
**Meaning:** Time from launch selection to interactive title screen under fixed hardware and storage conditions. Boot performance is measured on retail kits with full installs.
**Usage:** "Boot performance improved after we deferred the audio pack load."
**Related:** cold boot, load time, storage budget, first-frame failure
**Plain:** The time from choosing a game to reaching its playable title screen. Teams measure it on store-bought consoles with the game fully installed.
**Simple:** You tap the game icon and wait for the title screen. Shaving seconds off that wait is the goal.

### thermal design (thermal envelope)
**Meaning:** The console's fixed thermal envelope constraining sustained clocks, fans and enclosure design. Titles are tested against throttled, not ideal, performance.
**Usage:** "The thermal design means hour-two performance is the real performance."
**Related:** thermal throttling, sustained performance, fixed hardware, stress testing
**Plain:** A console can only shed so much heat, which limits how fast its chips can run for long periods. Games are tested at the slower speed the console settles into once warm.
**Simple:** A game runs smoothly at first. After a long evening the console warms up, slows itself to stay cool, and the big battle starts stuttering.

### long-session stability (endurance)
**Meaning:** Performance and memory stability over multi-hour sessions without reboot, including leaks and fragmentation. Endurance is certified through soak tests.
**Usage:** "Long-session stability held for eight hours of continuous play with no leak."
**Related:** soak testing, fragmentation, memory budget, handle budget
**Plain:** A game keeps running smoothly for many hours without a restart, with no memory slowly leaking away or breaking into scattered pieces. Long test runs check this.
**Simple:** Someone plays all weekend without turning the console off, and the game still loads levels as quickly as on the first morning.

### leak detection (memory leaks)
**Meaning:** Finding allocations never released across long play, which quietly consume fixed budgets. Leaks surface in soaks, not short sessions.
**Usage:** "Leak detection found one gigabyte lost over a six-hour soak."
**Related:** soak testing, memory budget, fragmentation, hardware budgets
**Plain:** Finding memory a game takes but never gives back. Each loss is small, so it only shows up during long test runs, as the console's fixed memory slowly fills.
**Simple:** Each time you open a door, the game sets aside a little space and forgets it. Hours later, the console runs out of room.

### handle leaks (resource leaks)
**Meaning:** OS handles, files or GPU resources never released, exhausting finite console budgets over time. Handle leaks fail late in soak tests.
**Usage:** "The handle leak surfaced at hour six, when audio streamed its thousandth file."
**Related:** handle budget, leak detection, certification, soak testing
**Plain:** A game opens things like files or graphics resources and never closes them. The console allows only a set number, so after hours of play it runs out and something fails.
**Simple:** A library lets you borrow fifty books. You keep borrowing without returning any, and one day the librarian says no more.

### GPU memory budget (video memory budget)
**Meaning:** The fixed GPU-resident memory available for textures, render targets and buffers on consoles. GPU budgets are separate from and stricter than PC assumptions.
**Usage:** "The GPU memory budget cannot hold every level's textures resident at once."
**Related:** GPU memory, memory budget, streaming, hardware budgets
**Plain:** A console's graphics chip has a fixed amount of its own memory for images, drawing surfaces and other graphics data. That limit is firmer and tighter than developers usually assume on PCs.
**Simple:** A paint box has exactly twelve wells. You can't fill all twenty colors you want, so some go in only when needed.

### texture memory (texture budget)
**Meaning:** The portion of the GPU memory budget devoted to textures, sized by level count and resolution. Texture budgets drive compression and streaming choices.
**Usage:** "The texture budget forced mip streaming on the open-world levels."
**Related:** GPU memory budget, texture compression format, streaming, hardware budgets
**Plain:** The share of graphics memory set aside for textures (the images painted onto 3D objects). How many there are and how detailed decides whether they get squeezed smaller or loaded only when needed.
**Simple:** A photo album has room for fifty pictures. To fit a whole vacation, you shrink some photos and swap others in later.

### render target memory (surface budget)
**Meaning:** GPU memory devoted to render targets, including HDR, multisampling and post-processing surfaces. Surface formats and counts count against fixed budgets.
**Usage:** "The render target memory shrank when we merged the bloom surfaces."
**Related:** GPU memory budget, render target, hardware budgets, platform graphics
**Plain:** Graphics memory used by the in-between images a game draws before the final picture, such as for glow or brightness effects. Their number and format all count against the console's fixed memory.
**Simple:** An artist sketches lighting on separate tracing sheets before the final painting. The desk holds only so many sheets, so two get combined.

### budget validation (budget checks)
**Meaning:** Automated or disciplined checking that builds stay within hardware budgets across scenes and sessions. Validation catches budget regressions before certification.
**Usage:** "Budget validation runs every night and flags any scene over the memory budget."
**Related:** hardware budgets, profiling tools, peak memory usage, certification
**Plain:** Regularly checking each new version of a game to confirm every scene stays within the console's memory and speed limits. Problems are caught before the game goes for platform approval.
**Simple:** Every night, someone weighs each packed suitcase for a trip and flags any bag over the airline's weight limit.

### budget regressions (performance regressions)
**Meaning:** Slow erosion of budgets across development as features accumulate. Consoles feel regressions sooner because there is no headroom of faster hardware.
**Usage:** "Budget regressions creep in weekly; the nightly validation caught the last one."
**Related:** hardware budgets, profiling tools, performance targets, certification
**Plain:** As new features pile up, a game slowly uses more memory and time than allowed. On a console this hurts sooner, because no faster hardware exists to make up the difference.
**Simple:** Each week someone adds one small item to a backpack. None seems heavy, but one day the zipper won't close.

### performance measurement (benchmarking)
**Meaning:** Repeated, repeatable measurement of CPU, GPU, memory and loading metrics on target hardware. Fixed hardware makes before-and-after comparisons exact.
**Usage:** "Performance measurement uses the same scene and camera path every build."
**Related:** profiling tools, hardware budgets, benchmarking, performance targets
**Plain:** Measuring speed, memory use and loading times the same way, again and again, on the actual console. Since every console is identical, before-and-after numbers can be compared directly.
**Simple:** A runner times the same lap on the same track each week, so any change comes from the runner, not the course.

### benchmark scenes (test scenes)
**Meaning:** Representative fixed scenes used to measure performance consistently across builds. Console benchmarks include worst-case scenes, not just pretty ones.
**Usage:** "The benchmark scenes include the crowded plaza, not just the menu."
**Related:** performance measurement, worst-case scenario, profiling tools, hardware budgets
**Plain:** Fixed parts of a game used to measure speed the same way in every new version. They include the busiest, hardest moments, not only the easy or good-looking ones.
**Simple:** To test a new game version, you check the crowded market full of effects, not just the calm main menu.

### thermal soak (thermal endurance test)
**Meaning:** Long runs designed to reach thermal steady state and reveal throttling-driven budget overruns. Thermal soaks use retail kits with real enclosures.
**Usage:** "The thermal soak showed frame pacing degrading after the enclosure warmed."
**Related:** thermal throttling, sustained performance, stress testing, hardware budgets
**Plain:** Running a game for a long time on a store-bought console in its normal case until the heat stops rising. This reveals slowdowns that only happen once the hardware is fully warm.
**Simple:** A game looks smooth at first. After a long session inside a warm cabinet, the console slows itself to cool off and movement stutters.

### power budget (power envelope)
**Meaning:** The fixed power allocation of a console influencing clocks, thermals and sustained performance. Power budgets shape what titles can demand continuously.
**Usage:** "The power budget means sustained sixty hertz needs efficient post-processing."
**Related:** thermal throttling, fixed hardware, GPU budget, sustained performance
**Plain:** A console can draw only a fixed amount of electricity. That limit affects how fast its chips run and how warm they get, so it caps what a game can demand nonstop.
**Simple:** Run the heater, oven and kettle together and the fuse trips, so you pick which ones matter most.

### memory compression (hardware compression)
**Meaning:** Hardware-assisted compression of memory-resident data on consoles, stretching fixed budgets. Titles exploit platform compression features within budgets.
**Usage:** "Hardware memory compression doubled the effective texture budget in practice."
**Related:** memory budget, compression, GPU memory budget, hardware budgets
**Plain:** Special parts of the console squeeze data stored in memory so it takes less room. Games use this feature to fit more into the console's fixed memory.
**Simple:** Vacuum-sealing winter clothes lets the same closet hold far more sweaters.

### cache-friendly design (cache-conscious design)
**Meaning:** Structuring data and algorithms to exploit the console's fixed cache hierarchy. Predictable hardware rewards cache-conscious layout consistently.
**Usage:** "Cache-friendly design kept the entity loop inside the bandwidth budget."
**Related:** cache budget, memory layout, hardware budgets, optimisation
**Plain:** Arranging a game's data and work so the chip finds what it needs in its small, fast nearby memory (cache). Because every console is the same, a good arrangement pays off reliably.
**Simple:** A cook lines up every ingredient on the counter in recipe order, instead of running to the pantry for each one.

### predictable performance (deterministic hardware)
**Meaning:** The engineering benefit of fixed hardware: identical performance characteristics on every unit. Titles tune once and ship the same tune everywhere.
**Usage:** "Predictable performance means the lab measurements are the living-room measurements."
**Related:** fixed hardware, deterministic performance, hardware budgets, profiling
**Plain:** Every unit of a console has the same hardware, so a game behaves the same speed-wise on all of them. Developers tune it once, and that tuning holds for every player.
**Simple:** A baker tests a cake in one oven model, and every kitchen has that exact oven, so the cake bakes the same everywhere.

### SSD streaming (NVMe asset streaming)
**Meaning:** Designing loading and world streaming around current consoles' fast NVMe SSDs and hardware decompression, so assets are fetched on demand in fractions of a second instead of preloaded or hidden behind corridors and loading screens.
**Usage:** "With SSD streaming we dropped the elevator rides that hid loading."
**Related:** asset streaming, texture streaming, I/O budget
**Plain:** Modern consoles have very fast storage, so games can load what you need moments before you see it, instead of long loading screens.
**Simple:** Like a chef fetching ingredients from a fridge right beside the stove instead of a warehouse across town.

### performance mode vs quality mode (graphics modes)
**Meaning:** Player-selectable presets on consoles that trade image quality for frame rate: quality modes favor resolution and effects at around 30 fps, performance modes target 60 fps or more with lower resolution or fewer effects.
**Usage:** "Performance mode drops to dynamic 1440p to hold 60."
**Related:** frame rate target, dynamic resolution scaling, frame budget
**Plain:** Many console games let players choose between sharper, prettier graphics or smoother, faster motion, because the machine cannot do both at full strength.
**Simple:** Like choosing between a detailed painting done slowly or quick sketches that keep up with the action.

### unified memory architecture (UMA, shared CPU/GPU memory)
**Meaning:** A hardware design where CPU and GPU share one physical memory pool, as on current consoles and Apple Silicon. It avoids copies between separate memories but makes both processors compete for the same capacity and bandwidth.
**Usage:** "With UMA there's no upload copy, but the GPU's bandwidth spikes slow the CPU's memory reads."
**Related:** unified memory (managed memory), GPU memory budget (VRAM budget), memory bandwidth
**Plain:** In this design the main processor and the graphics chip use one shared pool of memory instead of separate ones.
**Simple:** Like two cooks sharing one fridge: no carrying food between kitchens, but they can get in each other's way.

### docked vs handheld mode (hybrid console modes)
**Meaning:** The two operating modes of a hybrid console: docked on a TV with higher GPU clocks and output resolution, and handheld on battery with lower clocks and a smaller screen. Games must budget, test and often scale resolution for both.
**Usage:** "Handheld mode drops the GPU clock, so we render at 540p and upscale to the panel."
**Related:** dynamic resolution scaling, performance mode vs quality mode (graphics modes), hardware budgets (performance budgets), thermal throttling
**Plain:** A console that plugs into a TV or is held in your hands runs at different speeds in each case, so games must work well in both.
**Simple:** A laptop runs faster when plugged in and slows down on battery to save power; the game has to look fine either way.

### APU (accelerated processing unit)
**Meaning:** A single chip combining CPU cores, a GPU and memory controllers, sharing one pool of memory. Modern home consoles are built on custom APUs, which shapes their memory budgets and bandwidth trade-offs.
**Usage:** "The CPU and GPU sit on one APU, so heavy GPU bandwidth slows the CPU's memory access too."
**Related:** unified memory architecture (UMA, shared CPU/GPU memory), SoC (system on a chip), memory bandwidth (bandwidth budget), GPU architecture (vendor GPU design)
**Plain:** A single computer chip that does both general work and graphics work, sharing the same memory. Most modern game consoles use one.
**Simple:** Like a kitchen where the baker and the decorator share one counter; when one spreads out, the other has less room.

### console generation (current-gen, last-gen, next-gen)
**Meaning:** The grouping of consoles into hardware eras released around the same time, used to describe targets and support plans. Next-gen means the upcoming or newest hardware, and last-gen the previous one still being supported.
**Usage:** "We're current-gen only, the last-gen memory budget was too tight for the streaming system."
**Related:** cross-gen development (last-gen and current-gen), mid-generation refresh (pro console), console backward compatibility, hardware budget
**Plain:** The idea that game consoles come in waves, roughly every several years, and people group them as old, current or upcoming hardware.
**Simple:** Like phone models: last year's, this year's and the one that's coming out next.

### hardware decompression unit (decompression block)
**Meaning:** Dedicated silicon in some modern consoles that decompresses data as it streams from storage, for formats such as zlib or Kraken, freeing CPU cores and letting effective read speeds exceed raw SSD bandwidth.
**Usage:** "Pack assets in the format the hardware decompression unit supports, or we burn CPU cores unpacking them."
**Related:** CPU decode cost (decompression cost), asset streaming, DirectStorage (low-overhead storage API), compression
**Plain:** A special part of the console's chip that unpacks squashed game files automatically as they load, so the main processor doesn't have to.
**Simple:** Like a vacuum-packed duvet that fluffs back up by itself the moment you open the bag, without you shaking it.

### mid-generation refresh (pro console)
**Meaning:** An upgraded console model released partway through a generation with a faster GPU or more memory, running the same game library. Games may add enhanced modes, such as higher resolution, when they detect it.
**Usage:** "On the pro console we bump to 4K output and keep the base model at 1440p."
**Related:** console generation (current-gen, last-gen, next-gen), performance mode vs quality mode (graphics modes), hardware budget, SKU (stock keeping unit, platform build variant)
**Plain:** A more powerful version of a console released a few years after the original, which plays the same games but can make them look or run better.
**Simple:** Like a newer model of the same car that takes the same parts but has a bigger engine.

### CPU and GPU clock profiles (performance profiles, boost mode)
**Meaning:** Platform-selectable configurations of CPU and GPU clock speeds and power limits that a title can request or the system applies, such as favouring GPU speed or enabling higher clocks for back-compatible titles.
**Usage:** "Request the GPU-favoured clock profile for gameplay and drop to the low-power one in menus."
**Related:** hardware budget, thermal design (thermal envelope), SMT mode (simultaneous multithreading toggle), docked vs handheld mode (hybrid console modes)
**Plain:** Preset speed settings for a console's processors that a game can choose, trading power use and heat for performance.
**Simple:** Like choosing eco or sport mode in a car: one saves fuel, the other goes faster.

### SMT mode (simultaneous multithreading toggle)
**Meaning:** A console setting that lets a title choose whether CPU cores run two hardware threads each, which adds parallel throughput, or one thread per core at a slightly higher clock, which favours single-thread speed.
**Usage:** "Our job system scales well, so we keep SMT on and take the lower clock."
**Related:** hyper-threading, CPU and GPU clock profiles (performance profiles, boost mode), job system, thread affinity
**Plain:** A choice for games on some consoles: let each processor core juggle two tasks at once, or run one task per core a little faster.
**Simple:** Like a chef deciding to cook two dishes at once a bit slower, or one dish at a time at full speed.

### sampler feedback streaming (SFS)
**Meaning:** A GPU feature, used on Xbox Series X and S, that records which parts of which texture detail levels a shader really sampled, so the game loads only those tiles. It cuts texture memory and I/O compared with loading whole mip levels.
**Usage:** "With sampler feedback streaming, the texture pool holds only what the camera sees."
**Related:** virtual texturing, texture memory, SSD streaming
**Plain:** The graphics chip reports which pieces of an image are really visible, so only those are loaded.
**Simple:** A library that only fetches the pages readers have actually opened, not the entire book.

### asymmetric memory (split memory pools, fast and slow memory)
**Meaning:** A console memory layout in which part of the unified RAM has much higher bandwidth than the rest, as on Xbox Series X and S. Render targets and hot GPU data belong in the fast part, while audio, code and other CPU data can use the slower one.
**Usage:** "The shadow maps landed in the slow part of the asymmetric memory, and the GPU time jumped."
**Related:** unified memory architecture, bandwidth budget, render target memory, memory breakdown
**Plain:** One part of the console's memory is quicker than the other, so important data must go in the quick part.
**Simple:** A post office with one express counter: if birthday cards block it, the urgent parcels wait at the slow one.

### Tempest 3D AudioTech (PS5 3D audio engine)
**Meaning:** The PlayStation 5's dedicated audio hardware and software for 3D sound, which can place many sound sources around the listener using head-related transfer functions. It takes much of this processing off the main CPU cores.
**Usage:** "Send the rain drops to Tempest as separate 3D objects instead of a stereo bed."
**Related:** binaural rendering, audio budget, HRTF, voice budget
**Plain:** A special part of the PS5 that makes sounds seem to come from all around you, even on headphones.
**Simple:** Closing your eyes in a forest and still being able to point at every bird.

### 16.67 ms and 33.33 ms (60 fps and 30 fps budget)
**Meaning:** The time available to produce one frame at 60 or 30 frames per second. On a console, CPU work, GPU work and submission must fit these limits in every scene, or frames arrive late.
**Usage:** "The GPU takes 19 ms in the forest, so we're over the 16.67 budget for 60."
**Related:** frame budget (frame time budget), frame pacing, 120 Hz mode, performance mode vs quality mode
**Plain:** For smooth motion the console must finish each picture within a tiny slice of a second: about 17 thousandths for 60 pictures.
**Simple:** A baker who must pull out a tray every minute: at double that time, only half as many trays leave the oven.

### frame drop (dropped frame)
**Meaning:** A moment where a new image isn't ready for its display refresh, so the previous one is shown again. On a fixed-refresh TV it appears as a hitch, and repeated drops can matter in certification and reviews.
**Usage:** "We drop frames every time three explosions overlap, capture it on the testkit."
**Related:** frame pacing, screen tearing, variable refresh rate (VRR), one percent low (frame time percentile)
**Plain:** The console was too slow to draw the next picture in time, so the old one stays on screen a moment longer.
**Simple:** In a flip book, one page is printed twice, and the running figure seems to stumble.

### bottleneck
**Meaning:** The part of the frame that limits performance, such as CPU game logic, GPU fill work, memory bandwidth or disk reads. On a fixed console you find it by profiling on the kit, because speeding up anything else changes little.
**Usage:** "Lowering resolution did nothing, so the bottleneck is on the CPU."
**Related:** CPU profiling (CPU analysis), GPU profiling (GPU capture, graphics capture), profiling-driven optimisation, hardware budgets
**Plain:** It is the slowest step, the one that holds everything else back.
**Simple:** Four supermarket checkouts don't help if everyone must first squeeze through one narrow door.

### Zen 2 (console CPU cores)
**Meaning:** The AMD processor design used for the CPU cores in PS5 and Xbox Series consoles. It is far faster than the previous generation's cores, and games use it by spreading work across several cores and threads.
**Usage:** "On the Zen 2 cores the simulation fits easily, the old consoles needed it cut in half."
**Related:** Jaguar (previous-gen CPU cores), SMT mode (simultaneous multithreading toggle), L1, L2 and L3 cache, reserved cores (system cores)
**Plain:** Zen 2 is the type of main processor inside the newer PlayStation and Xbox consoles.
**Simple:** Swapping a team of slow workers for a team of quick, experienced ones of the same size.

### Jaguar (previous-gen CPU cores)
**Meaning:** The low-power AMD processor cores in PS4 and Xbox One. Each core is weak, so games there must split CPU work across many threads and watch cache misses closely to hold frame rate.
**Usage:** "Animation updates that are free on PS5 take half the frame on Jaguar."
**Related:** Zen 2 (console CPU cores), PlayStation 4 (PS4, PS4 Pro), cache-friendly design (cache-conscious design), CPU budget (processor budget)
**Plain:** Jaguar is the fairly slow processor design in the older PlayStation and Xbox.
**Simple:** Eight people with small shovels: they only get a big hole dug in time if the work is shared well.

### Tegra X1 and T239
**Meaning:** NVIDIA system chips associated with Nintendo hardware: the Switch is based on the Tegra X1, and the custom chip in Switch 2 is widely identified as T239. The newer one adds DLSS and ray tracing support.
**Usage:** "Don't tune for Switch 2 using Switch numbers, going from Tegra X1 to T239 changes the budgets completely."
**Related:** unified memory architecture (UMA, shared CPU/GPU memory), Nintendo Switch, Nintendo Switch 2, DLSS on Switch 2
**Plain:** These are the names of the main chips inside the two Switch consoles.
**Simple:** Two engine models from the same supplier, one in the older scooter and a much stronger one in the new.

### GDDR6
**Meaning:** A type of high-bandwidth graphics memory that PS5 and Xbox Series use as shared memory for CPU and GPU. Games budget both its capacity and the traffic to it, since textures, render targets and game data all compete.
**Usage:** "We have space left in GDDR6, it's bandwidth that runs out with all the transparencies."
**Related:** unified memory architecture (UMA, shared CPU/GPU memory), memory bandwidth (bandwidth budget), asymmetric memory (split memory pools, fast and slow memory), memory budget (RAM budget)
**Plain:** GDDR6 is the fast working memory of these consoles, where the game keeps what it needs right now.
**Simple:** A wide workbench shared by two craftspeople: both the room on it and how fast things move across it matter.

### L1, L2 and L3 cache
**Meaning:** Small, fast memories between CPU cores and RAM; L1 is smallest and quickest, L3 larger and slower but shared by cores. Console code keeps hot data compact and contiguous so it stays in them.
**Usage:** "Pack the transform data into one array, we're missing L2 on every other entity."
**Related:** cache budget (cache utilisation), memory layout (data layout), cache coherence (CPU/GPU cache coherence), Zen 2 (console CPU cores)
**Plain:** Caches are little stores of very fast memory close to the processor, holding what it will likely need next.
**Simple:** A pen in your hand, pens in the desk drawer, pens in the supply room: each farther away but holding more.

### NVMe SSD expansion (storage expansion card)
**Meaning:** Extra fast storage a player can add. PS5 accepts compatible M.2 NVMe drives, Xbox Series uses expansion cards and Switch 2 uses microSD Express, so games should work the same from any approved location.
**Usage:** "Run the load test from the expansion card as well as the internal SSD."
**Related:** external storage (USB storage, extended storage), SSD streaming (NVMe asset streaming), install location (package location), storage management (disk management)
**Plain:** It is extra storage space you plug into a console so you can keep more games on it.
**Simple:** Adding a second bookshelf that is just as quick to reach as the first.

### install on hard disk vs SSD
**Meaning:** Previous consoles load from slow hard disks, current ones from solid state drives. For disks, developers duplicate data, order files for sequential reads and hide waits; SSDs allow fine-grained streaming on demand, so cross-gen games need both designs.
**Usage:** "The fast-travel works on SSD, on hard disk we need a loading screen or the world pops in."
**Related:** streaming (asset streaming), load time (loading performance), DirectStorage (low-overhead storage API), cross-gen development (last-gen and current-gen)
**Plain:** Newer consoles read game files much faster than older ones, which changes how a game loads its world.
**Simple:** Finding songs on a cassette means winding through tape; on a phone you jump straight to any track.

### Oodle and Kraken (data compression)
**Meaning:** Oodle is a family of compression libraries for games, and Kraken is one of its formats. PS5 can unpack Kraken in dedicated hardware, which raises effective loading speed without spending CPU time.
**Usage:** "Package the streaming data with Kraken so the PS5 unpacks it in hardware."
**Related:** hardware decompression unit (decompression block), zlib and LZ4 (loading compression), compression (asset compression), I/O budget (storage throughput)
**Plain:** These tools shrink game files, and the console unpacks them very quickly while loading.
**Simple:** Vacuum bags for clothes, plus a machine that unpacks them the moment they come out of storage.

### zlib and LZ4 (loading compression)
**Meaning:** Two widely used lossless compression choices. zlib packs tighter but unpacks more slowly; LZ4 unpacks very fast with larger files. Console teams pick per data type, balancing download size against CPU time during loading.
**Usage:** "Use LZ4 for the chunks we stream in mid-game, zlib costs too much CPU there."
**Related:** Oodle and Kraken (data compression), CPU decode cost (decompression cost), download size (download footprint), streaming (asset streaming)
**Plain:** These are two ways to shrink files: one makes them smaller, the other is quicker to open.
**Simple:** A tightly rolled sleeping bag saves room, a loosely folded blanket is ready sooner.

### draw distance (view distance)
**Meaning:** How far from the camera objects and terrain are still drawn. Console ports often reduce it on weaker hardware or in performance mode, balancing it against pop-in and gameplay visibility.
**Usage:** "Pull the draw distance in on Series S, but keep enemies visible at the same range."
**Related:** level of detail (LOD), occlusion culling, scalable quality (quality scaling), performance mode vs quality mode
**Plain:** It is how far you can see in the game world before things are no longer drawn.
**Simple:** In fog you only see nearby trees, and there is much less for your eyes to take in.

### battery life budget (handheld power use)
**Meaning:** A target for how much power a game draws in portable play. Teams lower frame rate caps, resolution or background CPU work on Switch or handheld PCs so a session lasts longer and the device stays cooler.
**Usage:** "Cap handheld mode at 30, we're burning battery for frames nobody asked for."
**Related:** power budget (power envelope), thermal throttling (thermal limits), docked vs handheld mode (hybrid console modes), uncapped menu frame rate
**Plain:** It is a plan for not draining the battery too fast when playing away from the charger.
**Simple:** Dimming a flashlight a little so it lasts the whole night hike.

### fan noise
**Meaning:** The sound of a console's cooling working hard because the chips are using a lot of power. Testers listen for it, since a loud fan in a pause menu or map screen points to wasted GPU work.
**Usage:** "The fans spin up on the inventory screen, something is rendering flat out behind it."
**Related:** uncapped menu frame rate, thermal design (thermal envelope), thermal soak (thermal endurance test), power budget (power envelope)
**Plain:** When a console works very hard it gets hot, and its fan gets loud to cool it down.
**Simple:** A car engine revving while parked tells you something is pressing the pedal for no reason.

### uncapped menu frame rate
**Meaning:** A menu or loading screen with no frame limit, so the console renders a simple image as fast as it can. It wastes power, heats the machine and raises fan noise; a cap or vsync prevents it.
**Usage:** "The title screen is running at thousands of frames, cap it before someone calls it a hardware fault."
**Related:** vsync (vertical synchronization), fan noise, frame pacing, power budget (power envelope)
**Plain:** A simple screen gets redrawn far more often than anyone can see, which only heats up the console.
**Simple:** Rereading the same short note hundreds of times a second: lots of effort, nothing new learned.

### one percent low (frame time percentile)
**Meaning:** A measure based on the slowest one percent of frames, often shown as a frame rate. It reveals stutter that an average hides, so console performance checks look at it across long captures.
**Usage:** "Average is 60, but the one percent low is 38, and players feel exactly that."
**Related:** average versus worst case (averaging trap), frame pacing, hitches (frame hitches, stalls), performance measurement (benchmarking)
**Plain:** It looks at the worst moments of a game's smoothness instead of the typical ones.
**Simple:** A bus that is on time on average can still leave you waiting half an hour now and then.
