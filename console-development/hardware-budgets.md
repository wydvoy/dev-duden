# Hardware Budgets

### fixed hardware (fixed-spec hardware)
**Meaning:** A console's unchanging CPU, GPU, memory and storage specification for its whole lifetime, unlike expandable PCs. Every optimisation target is a fixed number, not a range of user machines.
**Usage:** "Fixed hardware means one memory number to design against, not a tier list."
**Related:** hardware budgets, memory budget, performance targets, platform holder

### hardware budgets (performance budgets)
**Meaning:** The fixed amounts of CPU, GPU, memory, bandwidth and storage a title may consume on a console. Budgets define the engineering envelope from first design to certification.
**Usage:** "Every subsystem lead owns a slice of the hardware budgets and defends it."
**Related:** fixed hardware, memory budget, CPU budget, GPU budget

### memory budget (RAM budget)
**Meaning:** The fixed RAM a title may use on a given console model, enforced by the OS with no swap fallback. Budgets are split across code, assets, audio and streaming.
**Usage:** "The memory budget left almost nothing for streaming, so we compressed the audio."
**Related:** fixed hardware, no-swap environment, hardware budgets, peak usage

### peak memory usage
**Meaning:** The highest memory consumption a title reaches under any legal play condition, including streaming and suspend. Certification measures peaks, not idle averages.
**Usage:** "Peak memory usage during fast travel blew the budget by ten megabytes."
**Related:** memory budget, streaming, hardware budgets, stress testing

### steady-state memory (idle memory)
**Meaning:** Memory use in typical sustained play, distinct from transient peaks. Engines tune pools so steady state leaves headroom for peaks.
**Usage:** "Steady-state memory is fine; it is the streaming peaks that fail certification."
**Related:** peak memory usage, memory budget, pools, streaming

### memory headroom (reserve)
**Meaning:** Unused margin held below the hard memory budget to absorb fragmentation and unexpected allocations. Headroom is planned, not accidental.
**Usage:** "We keep five percent headroom for the OS and fragmentation."
**Related:** memory budget, fragmentation, pools, allocation failure

### fragmentation (memory fragmentation)
**Meaning:** Wasted free memory in unusable slivers that prevents large allocations despite total free space. Console titles cannot lean on swapping, so fragmentation is a real failure mode.
**Usage:** "Fragmentation stranded the arena after hours of streaming; pool allocation fixed it."
**Related:** memory budget, pools, arenas, long-session stability

### pool allocation (memory pools)
**Meaning:** Pre-allocating fixed-size blocks from arenas to avoid per-object allocation overhead and fragmentation. Console engines rely on pools because budgets are fixed.
**Usage:** "Every entity comes from a pool; there is no per-frame malloc on the console target."
**Related:** arenas, fragmentation, memory budget, steady-state memory

### arena allocator
**Meaning:** A large reserved block sub-allocated linearly or by size class, sized to the hardware budget. Arenas make usage predictable and certification peaks measurable.
**Usage:** "The arena allocator caps gameplay memory at the budget by construction."
**Related:** pool allocation, memory budget, reservation, fragmentation

### scratch memory (transient allocation)
**Meaning:** Short-lived memory reused across frames for temporary computations, sized from budget headroom. Scratch buffers avoid allocation churn during play.
**Usage:** "The culling pass reuses scratch memory instead of allocating every frame."
**Related:** arenas, frame pacing, memory budget, allocation churn

### stack budget (call stack limits)
**Meaning:** The finite stack space per console thread, smaller than desktop defaults. Deep recursion or large stack objects fail on consoles where PC would shrug.
**Usage:** "The stack budget forbids deep recursion, so the parser is iterative."
**Related:** thread model, memory model, recursion, hardware budgets

### allocation failure (out of memory)
**Meaning:** An allocation exceeding the title budget or address space, returning failure instead of paging. Titles must handle allocation failure gracefully, not crash.
**Usage:** "Allocation failure during streaming evicted the oldest cache entry and retried."
**Related:** memory budget, no-swap environment, pools, error handling

### CPU budget (processor budget)
**Meaning:** The share of console CPU capacity a title may consume, with cores partly reserved by the system. Budgets are per-frame or per-subsystem and fixed.
**Usage:** "The CPU budget leaves two cores for gameplay; the rest is system and audio."
**Related:** thread model, reserved cores, hardware budgets, frame budget

### frame budget (frame time budget)
**Meaning:** The time available per frame at the target rate, such as 16.6 milliseconds at 60 hertz. Every subsystem is engineered against the frame budget.
**Usage:** "The frame budget is sixteen milliseconds; loading alone takes twelve."
**Related:** frame pacing, CPU budget, GPU budget, performance targets

### CPU profiling (CPU analysis)
**Meaning:** Measuring per-thread and per-function CPU cost on target hardware with platform tools. Profiling against the CPU budget finds overruns PC testing hides.
**Usage:** "CPU profiling showed the physics thread eating half the CPU budget."
**Related:** CPU budget, profiling tools, hardware budgets, optimisation

### GPU budget (graphics budget)
**Meaning:** The GPU capacity and memory a title may consume per frame and overall, fixed by the console hardware. GPU budgets constrain resolution, passes and effects.
**Usage:** "The GPU budget cannot afford four-sample multisampling plus HDR bloom together."
**Related:** GPU memory, render resolution, hardware budgets, platform graphics

### bandwidth budget (memory bandwidth budget)
**Meaning:** The fixed memory throughput available to CPU, GPU, storage and network engines combined. Bandwidth often binds before compute on console hardware.
**Usage:** "We are bandwidth-bound, not compute-bound, so compress the streaming textures."
**Related:** bandwidth, hardware budgets, GPU budget, streaming

### cache budget (cache utilisation)
**Meaning:** Effective use of the console's fixed cache hierarchy to reduce bandwidth and latency. Console cache sizes are known and constant, enabling targeted tuning.
**Usage:** "The cache budget rewards blocking-friendly data layout on this hardware."
**Related:** bandwidth, memory layout, hardware budgets, optimisation

### memory layout (data layout)
**Meaning:** How structures and buffers are arranged in memory for the console's caches and GPU. Fixed hardware makes layout tuning stable and measurable.
**Usage:** "The memory layout change cut cache misses on the entity arrays."
**Related:** cache budget, hardware budgets, alignment, optimisation

### alignment (data alignment)
**Meaning:** Platform-required address boundaries for CPU data, DMA buffers and GPU resources. Alignment rules are stricter on consoles than PC.
**Usage:** "Respect the alignment or the DMA transfer faults only on retail hardware."
**Related:** memory layout, GPU resources, hardware budgets, memory mapping

### storage budget (disk budget)
**Meaning:** The fixed or limited storage a title occupies, including install size, saves and caches. Storage budgets shape compression and streaming decisions.
**Usage:** "The storage budget forced the audio into a separate download pack."
**Related:** install size, package contents, hardware budgets, compression

### install size (installed footprint)
**Meaning:** The disk space a title consumes after installation, governed by platform limits and user storage. Install size affects launch decisions and store listings.
**Usage:** "Install size dropped after we switched to a stronger texture compression."
**Related:** storage budget, package contents, compression, store packaging

### download size (download footprint)
**Meaning:** The data a user must download before or during play, often smaller than install size via compression and streaming. Download size affects launch conversion.
**Usage:** "The download size stays under a gigabyte with streaming assets deferred."
**Related:** storage budget, streaming, compression, store packaging

### streaming (asset streaming)
**Meaning:** Loading assets from storage during play instead of all at once, bounded by fixed storage speed and memory budgets. Console streaming exploits predictable hardware.
**Usage:** "Streaming keeps the memory budget intact by evicting what is no longer near the player."
**Related:** storage budget, memory budget, bandwidth, load performance

### load time (loading performance)
**Meaning:** The time to reach play from launch or a scene transition, judged against platform expectations. Load times are engineered against fixed storage speed.
**Usage:** "The load time target is five seconds on cold launch, measured on a retail kit."
**Related:** cold boot, storage budget, streaming, boot time requirement

### I/O budget (storage throughput)
**Meaning:** The fixed storage throughput available to a title for reads, writes and streaming. I/O budgets constrain asset sizes and streaming design.
**Usage:** "The I/O budget cannot stream 4K textures and uncompressed audio together."
**Related:** streaming, storage budget, bandwidth, load time

### thermal throttling (thermal limits)
**Meaning:** Clock reduction under sustained heat in a fixed console enclosure, unlike open desktop cases. Performance targets must hold when throttled.
**Usage:** "The frame budget must hold after thirty minutes of thermal throttling."
**Related:** fixed hardware, stress testing, GPU budget, performance targets

### sustained performance (sustained frame rate)
**Meaning:** Performance maintained over long sessions as thermals and caches settle, distinct from burst benchmarks. Consoles throttle where desktops hold clocks.
**Usage:** "Sustained performance drops five percent after an hour; the design absorbs it."
**Related:** thermal throttling, stress testing, frame budget, performance targets

### stress testing (load testing)
**Meaning:** Deliberately heavy scenarios pushing CPU, GPU, memory and thermals to reveal budget overruns. Stress tests run on retail kits to include thermal behaviour.
**Usage:** "The stress test filled every streaming queue and found the memory peak."
**Related:** peak memory usage, thermal throttling, soak testing, hardware budgets

### worst-case scenario (worst case)
**Meaning:** The heaviest legal play condition used to size budgets, such as a crowded scene plus fast travel. Consoles have no spare capacity to absorb worst cases silently.
**Usage:** "We budget for the worst-case scenario: crowded city at night with rain."
**Related:** hardware budgets, peak memory usage, stress testing, load time

### average versus worst case (averaging trap)
**Meaning:** The PC habit of tuning to averages fails on fixed hardware where worst-case hitches fail certification. Budgets are planned against worst cases.
**Usage:** "Do not average the frame times; the certification tester plays the worst checkpoint."
**Related:** frame pacing, worst-case scenario, performance certification, frame budget

### frame pacing (pacing consistency)
**Meaning:** Consistent frame delivery within the frame budget, not just a passing average. Pacing failures fail certification even when the average rate is fine.
**Usage:** "Frame pacing failed because the loading hitch repeats every scene change."
**Related:** frame budget, hitches, performance certification, GPU budget

### hitches (frame hitches, stalls)
**Meaning:** Single or recurring frame-time spikes exceeding the frame budget during play. Console hitches trace to loading, allocation or shader compilation.
**Usage:** "The hitches came from per-frame allocation, not from the GPU budget."
**Related:** frame pacing, frame budget, allocation, streaming

### stutter (micro-stutter)
**Meaning:** Small irregular pacing variations below full hitch level that still hurt perceived smoothness. Fixed hardware makes stutter reproducible and tunable.
**Usage:** "Micro-stutter every few seconds traced to the streaming queue refilling."
**Related:** frame pacing, streaming, hitches, hardware budgets

### performance targets (frame-rate targets)
**Meaning:** The platform or publisher frame-rate and responsiveness bars a title must meet on fixed hardware. Targets are fixed numbers, not adaptive ranges.
**Usage:** "The performance target is sixty frames in gameplay, thirty in cutscenes."
**Related:** frame budget, hardware budgets, performance certification, frame pacing

### performance certification (performance requirements)
**Meaning:** Platform expectations that a title meets frame-rate, hitch and loading bars at submission. Performance fails certification when budgets are missed in defined scenes.
**Usage:** "Performance certification passed only after we cut the post-processing chain."
**Related:** performance targets, frame pacing, certification, hardware budgets

### optimisation targets (performance goals)
**Meaning:** Per-subsystem goals derived from the hardware budgets, such as draw time, allocation count or bandwidth use. Targets guide engineering decisions before profiling proves them.
**Usage:** "The optimisation target for the UI pass is one millisecond on the frame budget."
**Related:** hardware budgets, frame budget, profiling, performance targets

### profiling-driven optimisation (measure first)
**Meaning:** Tuning fixed-hardware performance from platform profiler data rather than guesswork. Predictable hardware makes measurement-to-fix loops fast.
**Usage:** "Profiling-driven optimisation found the bandwidth hog in one capture, not ten guesses."
**Related:** profiling tools, hardware budgets, GPU budget, CPU budget

### deterministic performance (predictable performance)
**Meaning:** The console advantage that fixed hardware makes performance predictable and repeatable across all units. Titles can tune to exact numbers and trust they hold everywhere.
**Usage:** "Deterministic performance means the console tune is the shipping tune."
**Related:** fixed hardware, performance targets, profiling, hardware budgets

### no-tier design (single-spec design)
**Meaning:** Designing for exactly one hardware specification instead of PC-style tiers and settings menus. Console design fixes quality targets rather than offering scalable options.
**Usage:** "No-tier design means one texture set tuned to the fixed memory budget."
**Related:** fixed hardware, hardware budgets, optimisation targets, performance targets

### scalable quality (quality scaling)
**Meaning:** Where consoles do offer scaling, such as resolution or effect levels, within fixed budgets rather than hardware tiers. Quality scaling is a tuning knob, not a tier system.
**Usage:** "Scalable quality adjusts effects within the budget instead of swapping hardware tiers."
**Related:** render resolution, hardware budgets, optimisation targets, frame pacing

### dynamic resolution scaling (adaptive resolution)
**Meaning:** Runtime render-resolution adjustment to hold the frame budget under GPU load on fixed hardware. Console scaling respects fixed display modes.
**Usage:** "Dynamic resolution scaling holds sixty frames in the busiest scenes."
**Related:** render resolution, GPU budget, frame pacing, hardware budgets

### quality/performance trade-offs (quality trade-offs)
**Meaning:** Deliberate choices trading visual fidelity for budget adherence on fixed hardware. Trade-offs are made once and tuned, not per user.
**Usage:** "The quality trade-offs kept volumetric fog but halved its resolution."
**Related:** optimisation targets, hardware budgets, render resolution, performance targets

### fixed-function advantage (platform advantages)
**Meaning:** Console hardware traits, such as fixed blocks or unified budgets, that reward specific optimisations absent on PCs. Understanding the advantage guides engine design.
**Usage:** "The fixed-function advantage lets us upscale the UI almost for free."
**Related:** fixed hardware, GPU architecture, platform graphics, optimisation

### console porting budgets (port budgets)
**Meaning:** The discipline of re-deriving per-subsystem budgets when porting from a scalable PC baseline to fixed console hardware. PC habits like per-frame allocation must be re-planned.
**Usage:** "Console porting budgets replace our PC settings menu with one tuned configuration."
**Related:** hardware budgets, porting, optimisation targets, fixed hardware

### memory breakdown (budget allocation)
**Meaning:** The planned split of the memory budget across code, scenes, audio, streaming and UI. Breakdowns are owned per subsystem and reviewed against peaks.
**Usage:** "The memory breakdown allocates half to scenes and a quarter to streaming."
**Related:** memory budget, peak memory usage, pools, hardware budgets

### streaming cache (streaming buffer)
**Meaning:** A fixed-size memory region holding recently streamed assets, sized from the memory budget. Cache size bounds how far ahead streaming can read.
**Usage:** "The streaming cache is capped so fast travel cannot exhaust the memory budget."
**Related:** streaming, memory budget, storage budget, eviction

### eviction (cache eviction)
**Meaning:** Discarding least-needed streamed or cached data to make room under fixed budgets. Eviction policies must never evict something immediately needed.
**Usage:** "Eviction by distance keeps the streaming cache within its budget."
**Related:** streaming, streaming cache, memory budget, no-swap environment

### compression (asset compression)
**Meaning:** Reducing asset size for storage and bandwidth budgets using platform-supported formats. Compression choices trade CPU decode cost against fixed budgets.
**Usage:** "Compression cut the download size in half at a small CPU decode cost."
**Related:** storage budget, bandwidth, texture compression format, load time

### CPU decode cost (decompression cost)
**Meaning:** The CPU time spent decompressing assets, counted against the CPU budget. Compression trades storage and bandwidth against decode cost.
**Usage:** "The CPU decode cost of the audio codec fits the budget at thirty-two streams."
**Related:** compression, CPU budget, hardware budgets, optimisation targets

### audio budget (audio memory and CPU)
**Meaning:** The memory, CPU and stream counts allocated to audio on fixed hardware. Audio budgets include voice, music and effects simultaneously.
**Usage:** "The audio budget caps concurrent streams to keep the memory budget intact."
**Related:** memory budget, streaming, compression, hardware budgets

### voice budget (voice channels)
**Meaning:** Limits on concurrent voice channels and their memory and bandwidth cost on consoles. Voice budgets interact with platform voice and party features.
**Usage:** "The voice budget allows eight channels plus one party mix."
**Related:** audio budget, bandwidth, platform services, compression

### input latency (system latency)
**Meaning:** The end-to-end delay from controller input to visible response, engineered within fixed budgets. Console input latency is a tuned, reproducible number.
**Usage:** "Input latency is under two frames at sixty hertz on the console target."
**Related:** frame budget, frame pacing, hardware budgets, input

### responsiveness (system responsiveness)
**Meaning:** How quickly a console title reacts to input and system events, including menus and lifecycle. Responsiveness expectations differ from PC background-heavy behaviour.
**Usage:** "Responsiveness includes suspend resume, not just gameplay input lag."
**Related:** input latency, suspend/resume, frame pacing, hardware budgets

### boot performance (launch performance)
**Meaning:** Time from launch selection to interactive title screen under fixed hardware and storage conditions. Boot performance is measured on retail kits with full installs.
**Usage:** "Boot performance improved after we deferred the audio pack load."
**Related:** cold boot, load time, storage budget, first-frame failure

### thermal design (thermal envelope)
**Meaning:** The console's fixed thermal envelope constraining sustained clocks, fans and enclosure design. Titles are tested against throttled, not ideal, performance.
**Usage:** "The thermal design means hour-two performance is the real performance."
**Related:** thermal throttling, sustained performance, fixed hardware, stress testing

### long-session stability (endurance)
**Meaning:** Performance and memory stability over multi-hour sessions without reboot, including leaks and fragmentation. Endurance is certified through soak tests.
**Usage:** "Long-session stability held for eight hours of continuous play with no leak."
**Related:** soak testing, fragmentation, memory budget, handle budget

### leak detection (memory leaks)
**Meaning:** Finding allocations never released across long play, which quietly consume fixed budgets. Leaks surface in soaks, not short sessions.
**Usage:** "Leak detection found one gigabyte lost over a six-hour soak."
**Related:** soak testing, memory budget, fragmentation, hardware budgets

### handle leaks (resource leaks)
**Meaning:** OS handles, files or GPU resources never released, exhausting finite console budgets over time. Handle leaks fail late in soak tests.
**Usage:** "The handle leak surfaced at hour six, when audio streamed its thousandth file."
**Related:** handle budget, leak detection, certification, soak testing

### GPU memory budget (video memory budget)
**Meaning:** The fixed GPU-resident memory available for textures, render targets and buffers on consoles. GPU budgets are separate from and stricter than PC assumptions.
**Usage:** "The GPU memory budget cannot hold every level's textures resident at once."
**Related:** GPU memory, memory budget, streaming, hardware budgets

### texture memory (texture budget)
**Meaning:** The portion of the GPU memory budget devoted to textures, sized by level count and resolution. Texture budgets drive compression and streaming choices.
**Usage:** "The texture budget forced mip streaming on the open-world levels."
**Related:** GPU memory budget, texture compression format, streaming, hardware budgets

### render target memory (surface budget)
**Meaning:** GPU memory devoted to render targets, including HDR, multisampling and post-processing surfaces. Surface formats and counts count against fixed budgets.
**Usage:** "The render target memory shrank when we merged the bloom surfaces."
**Related:** GPU memory budget, render target, hardware budgets, platform graphics

### budget validation (budget checks)
**Meaning:** Automated or disciplined checking that builds stay within hardware budgets across scenes and sessions. Validation catches budget regressions before certification.
**Usage:** "Budget validation runs every night and flags any scene over the memory budget."
**Related:** hardware budgets, profiling tools, peak memory usage, certification

### budget regressions (performance regressions)
**Meaning:** Slow erosion of budgets across development as features accumulate. Consoles feel regressions sooner because there is no headroom of faster hardware.
**Usage:** "Budget regressions creep in weekly; the nightly validation caught the last one."
**Related:** hardware budgets, profiling tools, performance targets, certification

### performance measurement (benchmarking)
**Meaning:** Repeated, repeatable measurement of CPU, GPU, memory and loading metrics on target hardware. Fixed hardware makes before-and-after comparisons exact.
**Usage:** "Performance measurement uses the same scene and camera path every build."
**Related:** profiling tools, hardware budgets, benchmarking, performance targets

### benchmark scenes (test scenes)
**Meaning:** Representative fixed scenes used to measure performance consistently across builds. Console benchmarks include worst-case scenes, not just pretty ones.
**Usage:** "The benchmark scenes include the crowded plaza, not just the menu."
**Related:** performance measurement, worst-case scenario, profiling tools, hardware budgets

### thermal soak (thermal endurance test)
**Meaning:** Long runs designed to reach thermal steady state and reveal throttling-driven budget overruns. Thermal soaks use retail kits with real enclosures.
**Usage:** "The thermal soak showed frame pacing degrading after the enclosure warmed."
**Related:** thermal throttling, sustained performance, stress testing, hardware budgets

### power budget (power envelope)
**Meaning:** The fixed power allocation of a console influencing clocks, thermals and sustained performance. Power budgets shape what titles can demand continuously.
**Usage:** "The power budget means sustained sixty hertz needs efficient post-processing."
**Related:** thermal throttling, fixed hardware, GPU budget, sustained performance

### memory compression (hardware compression)
**Meaning:** Hardware-assisted compression of memory-resident data on consoles, stretching fixed budgets. Titles exploit platform compression features within budgets.
**Usage:** "Hardware memory compression doubled the effective texture budget in practice."
**Related:** memory budget, compression, GPU memory budget, hardware budgets

### cache-friendly design (cache-conscious design)
**Meaning:** Structuring data and algorithms to exploit the console's fixed cache hierarchy. Predictable hardware rewards cache-conscious layout consistently.
**Usage:** "Cache-friendly design kept the entity loop inside the bandwidth budget."
**Related:** cache budget, memory layout, hardware budgets, optimisation

### predictable performance (deterministic hardware)
**Meaning:** The engineering benefit of fixed hardware: identical performance characteristics on every unit. Titles tune once and ship the same tune everywhere.
**Usage:** "Predictable performance means the lab measurements are the living-room measurements."
**Related:** fixed hardware, deterministic performance, hardware budgets, profiling
