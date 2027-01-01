# Builds and profiling

Build types, packaging and measuring engine performance.

### build (game build)
**Meaning:** A specific runnable version of the game for one platform, made by compiling code, cooking content and packaging both. Testers and players receive builds, and each should be traceable to the code and data it came from.
**Usage:** "Which build did you see the crash in?"
**Related:** build number (build version stamp), asset cook (cooking), asset packaging (bundling, pak), build automation (build graphs)
**Plain:** One finished, playable copy of the game made from the project at a certain point.
**Simple:** One printing of a book: the text may keep changing, but this copy is fixed.

### debug build
**Meaning:** A build compiled with little or no optimization and full debug information and checks. Code is easy to step through, but the engine can run many times slower, so teams often debug only selected modules this way.
**Usage:** "The debug build runs at 8 FPS, I can't even reach the bug."
**Related:** development build, symbols and stripping (debug symbols, PDB), assert (engine assertion, check macro), engine profiles (build variants)
**Plain:** A slow version of the game made for programmers to find mistakes step by step.
**Simple:** Rehearsing a dance in slow motion with mirrors, so every wrong step can be seen.

### development build
**Meaning:** The everyday build for making a game: mostly optimized, but keeping the developer console, logs, profiler hooks and assertions. It is close enough to real speed to test while still showing what goes wrong.
**Usage:** "Profile in a development build, and confirm the final numbers without the dev tools."
**Related:** debug build, shipping build (retail build, release build), engine profiles (build variants)
**Plain:** A version of the game that runs reasonably fast but still has extra tools for the people making it.
**Simple:** A test car that drives normally but carries extra gauges on the dashboard.

### shipping build (retail build, release build)
**Meaning:** The build players get, fully optimized, with cheats, debug menus, most checks and verbose logging removed. Because code paths differ from development builds, it needs its own testing.
**Usage:** "It only crashes in shipping, probably something with side effects inside an assert."
**Related:** development build, conditional compilation (preprocessor defines, #if), symbols and stripping (debug symbols, PDB)
**Plain:** The final version of the game that is sold or released, without the tools used while making it.
**Simple:** A finished house after the scaffolding and construction lights have been taken away.

### conditional compilation (preprocessor defines, #if)
**Meaning:** Including or leaving out code at compile time based on symbols for platform, configuration or editor. Engines use it to remove tools from shipping builds and isolate platform code, but untested combinations easily stop compiling.
**Usage:** "Wrap the debug draw in an ifdef so it's not in the retail build."
**Related:** editor-only code (editor guards), shipping build (retail build, release build), platform abstraction layer (PAL)
**Plain:** Switches that decide which parts of the program get included when the game is built.
**Simple:** A recipe that says to add nuts only for the version without an allergy warning.

### unity build (jumbo build)
**Meaning:** Compiling by including many C++ source files into a few large ones, so shared headers are processed less often. Full builds get much faster, but name clashes can appear and missing includes can stay hidden. It has no link to the Unity engine.
**Usage:** "Turn off the unity build for your module to catch the includes you forgot."
**Related:** precompiled header (PCH), distributed compilation (IncrediBuild, FASTBuild, distcc), engine build tool (module build rules)
**Plain:** A trick that glues many code files together before translating them into a program, to save waiting time.
**Simple:** Washing one full load instead of twenty tiny ones, though now a red sock can stain more shirts.

### precompiled header (PCH)
**Meaning:** A set of large, rarely changing headers that the compiler processes once and reuses across source files. It shortens engine builds, but editing anything inside it forces everything using it to rebuild.
**Usage:** "Don't put our own gameplay headers in the PCH, every tweak rebuilds the world."
**Related:** unity build (jumbo build), build caching (incremental build), engine build tool (module build rules)
**Plain:** Commonly used code descriptions are prepared once, so the computer doesn't reread them for every file.
**Simple:** Making a big pot of stock in advance and using it in several dishes.

### link-time optimization (LTO)
**Meaning:** Letting the toolchain optimize across source files at the link step, for example inlining small engine functions from other modules. It can speed up shipping builds at the cost of much longer, memory-hungry linking.
**Usage:** "Enable LTO only for shipping, nobody wants that link time during iteration."
**Related:** profile-guided optimization (PGO), shipping build (retail build, release build), monolithic vs modular builds
**Plain:** At the last step of building, the computer looks at the whole program at once to find ways to make it faster.
**Simple:** Planning all your errands together instead of one by one, so you can cut out repeated trips.

### profile-guided optimization (PGO)
**Meaning:** Building an instrumented game, running typical play to record how code behaves, then recompiling with that data. The compiler lays out and inlines the busy paths better, as long as the recorded runs match real play.
**Usage:** "Record the PGO run on the heaviest level, not the main menu."
**Related:** link-time optimization (LTO), hot path (hot loop), automated performance test (flythrough benchmark)
**Plain:** The game is first watched while it runs, then rebuilt so the parts used most work faster.
**Simple:** A shop moves its best-selling items near the door after watching what customers buy.

### CMake (build generator)
**Meaning:** A cross-platform tool that reads a project description and generates build files for tools such as Ninja or Visual Studio. Custom engines and many libraries use it to define targets, dependencies and platform options once.
**Usage:** "Add the new renderer backend as its own target in CMake."
**Related:** engine build tool (module build rules), static and dynamic linking, cross-platform engine (multiplatform)
**Plain:** A tool that writes the building instructions for a program, suited to each computer system.
**Simple:** One master plan from which each local builder gets instructions in their own language.

### build farm (build machines)
**Meaning:** A pool of machines that compile code, cook content, package builds and run tests for a team. It keeps developers' computers free and produces builds from a clean, known setup.
**Usage:** "The farm is busy cooking all platforms, your build is queued."
**Related:** continuous integration for games (CI), distributed compilation (IncrediBuild, FASTBuild, distcc), headless build
**Plain:** A group of computers whose job is to turn the project into playable versions of the game.
**Simple:** A central print shop that handles big orders so your office printer isn't tied up all day.

### continuous integration for games (CI)
**Meaning:** Automatically building and testing every submitted change, code and content alike. For games that includes cooking assets, validating them and booting levels, and large binaries and long cook times shape how it is set up.
**Usage:** "CI went red because a new material doesn't compile for one platform."
**Related:** build farm (build machines), smoke test (boot test), asset validation (content validation)
**Plain:** Every change is checked by machines right away, so a broken game is noticed quickly.
**Simple:** A smoke alarm that goes off when the toast starts burning, not after the kitchen is gone.

### static and dynamic linking
**Meaning:** Static linking copies library code into the executable at build time. Dynamic linking keeps it in a separate file loaded at run time. Engines weigh startup, size and optimization against modularity and faster iteration.
**Usage:** "Link modules dynamically in the editor for quick rebuilds and statically for release."
**Related:** monolithic vs modular builds, dynamic loading (shared library), link-time optimization (LTO)
**Plain:** Extra code can be built right into the program or kept in its own file that the program opens when it runs.
**Simple:** Printing the appendix inside the book, or handing it out as a separate booklet.

### compile error and link error
**Meaning:** A compile error means one source file can't be translated, for example because of a typo or wrong type. A link error happens afterward when the pieces are combined, often a declared function with no definition or a module dependency left out.
**Usage:** "It compiles fine but fails to link, did you add the physics module to the build rules?"
**Related:** static and dynamic linking, engine build tool (module build rules), precompiled header (PCH)
**Plain:** The first error means a line of code is wrong. The second means the parts can't be joined because something is missing.
**Simple:** A misspelled instruction on one page versus a manual that says "see part B" when there is no part B.

### symbols and stripping (debug symbols, PDB)
**Meaning:** Symbols map machine addresses back to function names, files and lines. Shipping builds strip them from the executable, and the team archives the matching files, such as PDBs, to decode crash reports.
**Usage:** "We can't read that callstack, nobody saved the PDB for that build."
**Related:** crash report (minidump, callstack), build number (build version stamp), shipping build (retail build, release build)
**Plain:** A lookup list that turns the program's internal numbers back into readable names. It is removed from the released game and kept by the developers.
**Simple:** Hotel room numbers tell you nothing about the guests unless you have the front desk's list of names.

### crash report (minidump, callstack)
**Meaning:** Data captured when the game crashes: the callstack of function calls, thread and module information, logs and build ID, often as a minidump. Matching symbols turn it into readable code locations.
**Usage:** "Forty crash reports share the same callstack in the audio shutdown."
**Related:** crash handler, symbols and stripping (debug symbols, PDB), build number (build version stamp), hang report (freeze report)
**Plain:** A record the game saves when it crashes, showing what it was doing at that moment.
**Simple:** A flight recorder for the game: after the accident it helps investigators see what happened.

### profiling
**Meaning:** Measuring where frame time, memory and loading time actually go on target hardware before changing code. Engine programmers find whether CPU, GPU or memory limits the frame, fix that, then measure again.
**Usage:** "Don't rewrite it yet, profile first and see if it even shows up."
**Related:** frame profiler (CPU profiler), bottleneck, sampling profiler, frame timing budget
**Plain:** Measuring which parts of the game take the most time, so you fix the right thing.
**Simple:** Timing each step of your morning routine to find what really makes you late.

### frame profiler (CPU profiler)
**Meaning:** A tool that records how long functions, jobs and systems took within each frame and shows them per thread on a timeline. It lets you inspect the one slow frame instead of an average.
**Usage:** "Capture the spike in the frame profiler and see which job ran long."
**Related:** instrumentation markers (profiler scopes, zones), timeline view (thread timeline), sampling profiler
**Plain:** A tool that shows what the processor did during each picture the game drew and how long each task took.
**Simple:** A slow-motion replay of a relay race with a stopwatch on every runner.

### instrumentation markers (profiler scopes, zones)
**Meaning:** Named begin and end points that programmers add around code so the profiler records its duration, thread and nesting. They're cheap but not free, and are often compiled out of shipping builds.
**Usage:** "Add a scope around the visibility pass, right now it's just one big unknown block."
**Related:** frame profiler (CPU profiler), Tracy Profiler (Tracy), job profiling (timing markers), sampling profiler
**Plain:** Labels placed in the program that tell the measuring tool where a task starts and ends.
**Simple:** Pressing the lap button on a stopwatch each time you finish one part of a workout.

### sampling profiler
**Meaning:** A profiler that interrupts the program many times a second and records the callstack. Without code changes it shows which functions use the most CPU, though very short events can be missed.
**Usage:** "The sampling profiler says we spend a fifth of the time in a string compare nobody marked."
**Related:** frame profiler (CPU profiler), instrumentation markers (profiler scopes, zones), flame graph (flame chart), Superluminal
**Plain:** A tool that keeps peeking at what the program is doing and counts what it sees most.
**Simple:** Glancing at a colleague's screen every few minutes tells you roughly how they spend the day.

### Tracy Profiler (Tracy)
**Meaning:** An open-source real-time profiler for games and other C++ applications. Code is marked with zones and streams data to a separate viewer showing frames, threads, locks, memory and GPU work.
**Usage:** "Connect Tracy to the running build and watch where the workers sit idle."
**Related:** instrumentation markers (profiler scopes, zones), frame profiler (CPU profiler), timeline view (thread timeline)
**Plain:** A free tool that shows, live, what a running game is spending its time on.
**Simple:** A heart monitor for the game: you watch each beat while it happens.

### Unreal Insights
**Meaning:** Unreal Engine's tool for recording and viewing traces from a running game or editor. It shows CPU and GPU timing per frame, task and loading activity, and memory or network data from the enabled trace channels.
**Usage:** "Record a trace and open it in Unreal Insights, the hitch is probably in asset loading."
**Related:** frame profiler (CPU profiler), instrumentation markers (profiler scopes, zones), memory profiler (allocation view), timeline view (thread timeline)
**Plain:** The Unreal game engine's tool for seeing where a game spends time and memory.
**Simple:** Like a fitness tracker's day report: you scroll back and see when the effort spiked.

### RenderDoc
**Meaning:** A free, open-source graphics debugger that captures a frame and lets you step through its API calls, inspecting draw calls, textures, buffers, shaders and pipeline state. It is mainly for finding rendering bugs.
**Usage:** "Grab a RenderDoc capture and check what's bound when the shadow disappears."
**Related:** render capture (API debugging), PIX (PIX on Windows), NVIDIA Nsight Graphics, draw call
**Plain:** A tool that freezes one picture of a game and shows every step the graphics chip took to draw it.
**Simple:** Rewinding a painter's work stroke by stroke to find where the wrong color went on.

### PIX (PIX on Windows)
**Meaning:** Microsoft's performance and debugging tool for DirectX 12 games. It takes GPU captures to inspect and time rendering work and timing captures that show CPU threads, GPU activity and file or memory events.
**Usage:** "Take a PIX timing capture to see whether the CPU or the GPU is late."
**Related:** RenderDoc, NVIDIA Nsight Graphics, GPU timestamp (timestamp queries), Direct3D 12 (D3D12, DirectX 12)
**Plain:** Microsoft's tool for checking what a Windows game does and how long each part takes.
**Simple:** A mechanic's diagnostic computer made for one family of engines.

### NVIDIA Nsight Graphics
**Meaning:** NVIDIA's tool for debugging and profiling graphics applications on its GPUs. It inspects captured frames and traces hardware activity to show which passes and shader units limit performance.
**Usage:** "Run a GPU trace in Nsight to see why that compute pass starves the graphics queue."
**Related:** RenderDoc, PIX (PIX on Windows), async compute, bottleneck
**Plain:** A tool from a graphics card maker that shows how hard each part of the chip works while drawing a game.
**Simple:** An X-ray of the factory floor showing which machines are busy and which stand waiting.

### Superluminal
**Meaning:** A commercial sampling profiler used in game development that shows per-thread timelines and callstacks, including when threads wait and what wakes them. Optional markers add engine-specific events.
**Usage:** "Superluminal shows the render thread blocked on a lock the loader holds."
**Related:** sampling profiler, Tracy Profiler (Tracy), timeline view (thread timeline), flame graph (flame chart)
**Plain:** A paid tool that shows what every part of a running program is doing and why some parts are waiting.
**Simple:** A traffic camera that shows not only the queue of cars but what is blocking the road.

### flame graph (flame chart)
**Meaning:** A stacked picture of nested calls where bar width shows time. A flame graph merges identical callstacks to show total cost, while a flame chart keeps time order, which suits finding the one bad frame.
**Usage:** "That wide bar under the AI update is your problem."
**Related:** sampling profiler, frame profiler (CPU profiler), hot path (hot loop), timeline view (thread timeline)
**Plain:** A chart of stacked bars where the widest ones mark the code taking the most time.
**Simple:** Boxes packed inside boxes: the widest box on each layer shows where most of the room went.

### timeline view (thread timeline)
**Meaning:** A profiler view with one lane per thread and the GPU, showing tasks as bars along a time axis. It reveals gaps, waits, uneven job spread and which chain of work decided the frame's length.
**Usage:** "Look at the timeline, six workers are idle while the main thread does everything."
**Related:** frame profiler (CPU profiler), critical path, worker thread (worker pool), flame graph (flame chart)
**Plain:** A chart showing what each worker inside the program did and when, including when it just waited.
**Simple:** A shared calendar for a team: the empty slots stand out as clearly as the meetings.

### stat overlay (stats HUD, FPS counter)
**Meaning:** Live numbers or graphs drawn over the game, such as frame rate, CPU and GPU time, draw calls and memory. It gives a quick health check on the device before reaching for a full profiler.
**Usage:** "Turn on the stats overlay and tell me the GPU time in that room."
**Related:** frame time (ms per frame), frames per second (FPS, frame rate), console variable (cvar), profiling
**Plain:** Small readouts on the screen that show how well the game is running. HUD means heads-up display.
**Simple:** A car's dashboard: speed and fuel at a glance, without opening the hood.

### percentile frame time (1 percent low)
**Meaning:** A measure of the worst frames, such as the time that 99 percent of frames stay under. The related "1 percent low" FPS summarizes the slowest hundredth, though tools calculate it differently. Both expose stutter that averages hide.
**Usage:** "Average FPS is fine, but the 99th percentile frame time doubled."
**Related:** frame time (ms per frame), frame hitch (stutter, spike), performance regression (perf regression), benchmark mode (built-in benchmark)
**Plain:** A number describing the slowest moments of a game, not the typical ones.
**Simple:** A bus that is usually on time but sometimes twenty minutes late. The late days are what you remember.

### bottleneck
**Meaning:** The stage or resource that currently limits frame rate or load speed, such as the main thread, GPU pixel work, memory bandwidth or disk. Speeding up other parts changes little, and fixing one usually reveals the next.
**Usage:** "Lowering the resolution didn't help, so the bottleneck is on the CPU."
**Related:** profiling, critical path, frame timing budget, optimization pass
**Plain:** The one slow part that holds everything else back.
**Simple:** Four lanes of traffic squeezing into one: widening the road elsewhere changes nothing.

### optimization pass
**Meaning:** A planned stretch of work to bring a game or feature within its time, memory and size budgets. The team measures on target hardware, fixes the largest costs in code and content, and measures again.
**Usage:** "The level ships after one more optimization pass on draw calls."
**Related:** profiling, bottleneck, frame timing budget, memory budget
**Plain:** A dedicated round of making the game run faster and use less.
**Simple:** Before a hiking trip you unpack your bag and remove or swap the heaviest things.

### hot path (hot loop)
**Meaning:** Code that runs extremely often, such as per entity or per vertex each frame, and so takes a large share of time. Engine programmers avoid allocations, virtual calls and scattered memory access there.
**Usage:** "That lookup is fine at load time but not in the hot loop."
**Related:** profiling, data locality, virtual function call cost (vtable lookup), bottleneck
**Plain:** The part of the program that runs again and again, so even tiny delays in it add up.
**Simple:** One extra second is nothing once, but a lot if you do it ten thousand times a day.

### performance regression (perf regression)
**Meaning:** A drop in frame time, memory or load speed compared with an earlier build. Regular measurements on fixed hardware and scenes catch it while the few changes that could have caused it are still easy to check.
**Usage:** "Frame time went up 3 ms since Tuesday's build, let's bisect."
**Related:** automated performance test (flythrough benchmark), build number (build version stamp), percentile frame time (1 percent low)
**Plain:** A new version of the game runs worse than the old one.
**Simple:** Your usual run takes five minutes longer this week, so you ask what changed since last week.

### automated performance test (flythrough benchmark)
**Meaning:** A scripted run, often a camera following a fixed path through levels, that records frame times and memory on known hardware. Results are compared across builds to flag regressions.
**Usage:** "The nightly flythrough flagged a spike near the harbor."
**Related:** performance regression (perf regression), benchmark mode (built-in benchmark), continuous integration for games (CI), percentile frame time (1 percent low)
**Plain:** The computer plays the same route through the game on its own and notes whether it got slower.
**Simple:** Driving the same test track every day with a timer running.

### benchmark mode (built-in benchmark)
**Meaning:** A repeatable sequence shipped with the game that players run to measure performance with their settings. Fixed camera and simulation make results comparable, though it may not match the heaviest real gameplay.
**Usage:** "Run the benchmark before and after changing the shadow quality."
**Related:** automated performance test (flythrough benchmark), scalability settings (quality presets, low to ultra), percentile frame time (1 percent low), determinism
**Plain:** A test scene inside the game that tells you how well your computer can run it.
**Simple:** An eye chart: everyone reads the same one, so results can be compared.

### soak test (long-run test)
**Meaning:** Leaving the game running for many hours, idle or driven by a script, to expose slow memory leaks, fragmentation, timer precision problems and rare crashes that short sessions miss.
**Usage:** "The overnight soak test died after nine hours, memory had been creeping up."
**Related:** leak detection, fragmentation, automated playthrough bot (AI tester), memory profiler (allocation view)
**Plain:** Running the game for a very long time to see whether something slowly goes wrong.
**Simple:** A dripping tap seems harmless for a minute and floods the sink overnight.

### smoke test (boot test)
**Meaning:** A quick automated check that a fresh build starts, reaches the menu, loads a level and exits cleanly. Failing builds are stopped before testers waste time on them.
**Usage:** "Don't send it to QA, the smoke test can't load the first map."
**Related:** continuous integration for games (CI), exit code (engine exit code), build farm (build machines), soak test (long-run test)
**Plain:** A short first check that the game turns on and basically works.
**Simple:** Before a road trip you see that the car starts and rolls, long before testing it on a mountain.

### automated playthrough bot (AI tester)
**Meaning:** A script or AI agent that plays the game through input or gameplay hooks, exploring levels and performing actions to find crashes, stuck spots and performance drops without a human at the controls.
**Usage:** "The bot fell through the floor in the same corner three nights in a row."
**Related:** soak test (long-run test), replay-based debugging (deterministic replay), automated performance test (flythrough benchmark)
**Plain:** A computer player that tries out the game by itself to find problems.
**Simple:** A robot vacuum bumping into every corner finds the loose cable you never noticed.

### unit test for engine code
**Meaning:** A small automated test of one piece of the engine, such as vector math, a container or an allocator, run without starting a whole game. It is quick and points straight at the broken part.
**Usage:** "Write a test for the ring buffer wraparound before touching it again."
**Related:** continuous integration for games (CI), golden image test (screenshot comparison), engine math library (vectors, matrices, quaternions)
**Plain:** A tiny check that one building block of the game software gives the right answers.
**Simple:** Testing a light bulb on its own before blaming the whole lamp.

### golden image test (screenshot comparison)
**Meaning:** Rendering a fixed scene and comparing the picture with an approved reference, usually with a tolerance because GPUs and drivers differ slightly. It catches unintended visual changes from code, shader or asset edits.
**Usage:** "The golden image test fails on the water shader, is that change intended?"
**Related:** screenshot and capture tools, continuous integration for games (CI), determinism
**Plain:** The game takes a picture and compares it with a picture known to be correct.
**Simple:** Holding a new print next to the approved sample to spot differences.

### replay-based debugging (deterministic replay)
**Meaning:** Recording inputs, timing and random seeds, then running them through the simulation again to reproduce a bug exactly. It only works if the simulation is deterministic, so any hidden source of variation must be controlled.
**Usage:** "Attach the replay file to the ticket and I can trigger the desync on my machine."
**Related:** replay system (demo recording), determinism, gameplay RNG streams (seeded per-system random), heisenbug in threaded code
**Plain:** The game records what the player did so developers can run it again and watch the problem happen.
**Simple:** Writing down every chess move lets anyone rebuild the exact position where things went wrong.

### time-travel debugging (rewind debugging)
**Meaning:** Recording a program run so the debugger can step backward as well as forward. In engine work you can stop at corrupted data and go back to the write that damaged it, at the cost of slower recording and large traces.
**Usage:** "Set a data breakpoint in the recording and run backward to whoever stomped that pointer."
**Related:** memory stomp (stomp allocator), replay-based debugging (deterministic replay), breakpoint freezes the game (attach debugger)
**Plain:** A way to rewind a running program and see what happened just before something broke.
**Simple:** Playing security footage backward from the broken vase to see who bumped the table.

### breakpoint freezes the game (attach debugger)
**Meaning:** Stopping at a breakpoint halts game threads while real time and remote peers keep going. On resume there may be a huge delta time, audio glitches or a dropped connection, so engines clamp time steps and relax timeouts when debugging.
**Usage:** "Every time I hit a breakpoint the server kicks me, raise the timeout in dev builds."
**Related:** delta time clamping (max delta time), thread watchdog (hang detection), heisenbug in threaded code, development build
**Plain:** Pausing the program to inspect it also freezes the game, but the outside world carries on.
**Simple:** Nodding off during a phone call: when you wake up, time has passed and the other person has hung up.

### heisenbug in threaded code
**Meaning:** A timing-dependent bug, often a data race, that changes or vanishes when you add logging, attach a debugger or use a debug build. Thread sanitizers, stress tests and recorded traces help catch it.
**Usage:** "It disappears the moment I add a print, so it's a classic heisenbug."
**Related:** thread safety contract, memory ordering (acquire-release), replay-based debugging (deterministic replay), debug build
**Plain:** A mistake that hides when you try to look at it, because looking changes the timing of things running side by side.
**Simple:** A rattle in the car that stops every time the mechanic listens.

### thermal throttling
**Meaning:** A phone, handheld or laptop lowering its processor clocks to control heat. A game that ran well for a few minutes slows later, so engines target sustained load and can reduce resolution, effects or frame rate.
**Usage:** "Test for twenty minutes, not two, or you'll never see thermal throttling."
**Related:** power budget (battery drain), dynamic resolution scaling, soak test (long-run test), on-device testing (target hardware test)
**Plain:** When a device gets too hot, it slows itself down to cool off, and the game gets choppier.
**Simple:** A jogger starts fast on a hot day and has to slow down after a while.

### power budget (battery drain)
**Meaning:** A limit on how much energy a game should draw on battery devices. Engines cap frame rate, let cores sleep instead of spinning, cut redundant GPU work and reduce activity in menus and in the background.
**Usage:** "Cap the menu at 30 FPS, it's draining the battery for a still picture."
**Related:** thermal throttling, background throttling (unfocused frame limit), worker wait strategy (spin vs sleep), performance and efficiency cores (P-cores and E-cores, hybrid CPU, big.LITTLE)
**Plain:** Making sure the game doesn't empty the battery or heat the device more than it has to.
**Simple:** Turning down the screen and closing apps to make your phone last the whole day.

### CPU cycles per frame (cycle budget)
**Meaning:** The number of processor clock ticks available in one frame, roughly clock speed times frame time per core. At 3 GHz and 60 FPS that's about 50 million, which makes per-item costs easy to estimate.
**Usage:** "A cache miss costs hundreds of cycles, and we have tens of thousands of them in this loop."
**Related:** frame timing budget, frame time (ms per frame), hot path (hot loop), cache profiler (hardware counters, VTune)
**Plain:** How many tiny processor steps fit into the time for one picture.
**Simple:** If you have one hour and each dumpling takes six minutes, you can make ten and no more.

### cache profiler (hardware counters, VTune)
**Meaning:** A profiler, such as VTune, that reads CPU hardware counters for cache misses, branch mispredictions and stalls. It explains why a loop with modest instruction counts is slow and whether a better data layout would help.
**Usage:** "The counters show the update loop waiting on memory most of the time."
**Related:** data locality, struct of arrays (SoA), false sharing, sampling profiler
**Plain:** A tool that shows when the processor sits waiting for data to arrive from memory.
**Simple:** Watching a cook and noticing most time goes into walking to the pantry, not cooking.

### memory profiler (allocation view)
**Meaning:** A tool showing how memory is divided by system, asset and allocation call site. Comparing two captures reveals growth and leaks, and it shows what to trim to fit a platform's budget.
**Usage:** "Diff the captures from before and after the level, something keeps 300 MB alive."
**Related:** heap snapshots (memory visualizer), leak detection, memory budget, memory tagging (categorization)
**Plain:** A tool that shows what is filling up the game's memory and who put it there.
**Simple:** Comparing two photos of a garage, a month apart, to see which boxes piled up.

### hang report (freeze report)
**Meaning:** A report created when the main thread or another key thread stops making progress for too long. A watchdog captures callstacks and logs, which shows deadlocks, endless loops or blocking calls that never raise a crash.
**Usage:** "The hang report shows the main thread waiting on a mutex the loader never released."
**Related:** thread watchdog (hang detection), crash report (minidump, callstack), main thread
**Plain:** A record made when the game stops responding, showing where it got stuck.
**Simple:** If a night guard misses a check-in, someone notes where they were last seen.

### on-device testing (target hardware test)
**Meaning:** Running builds on the actual consoles, phones or minimum-spec PCs instead of only the editor on a developer machine. It exposes real performance, memory limits, drivers, input and platform differences.
**Usage:** "It's smooth in the editor, but we haven't tried it on the oldest phone yet."
**Related:** minimum and recommended specs, thermal throttling, development build, cook on the fly (cook by the book)
**Plain:** Trying the game on the same kinds of devices players will use.
**Simple:** A recipe that works in a professional oven still needs a try in an ordinary home oven.
