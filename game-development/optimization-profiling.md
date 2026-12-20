### frame budget
**Meaning:** The maximum time (ms) available to render and update a single frame; at 60fps the budget is ~16.7ms, at 30fps ~33.3ms.
**Usage:** "We exceeded the frame budget during the boss fight; the GPU took 18ms and CPU 14ms on a 32ms total budget."
**Related:** CPU/GPU bound, hitching, stuttering, frame time
**Plain:** The longest time the game has to update and draw each picture on screen. To show more pictures per second, each one must be finished faster.
**Simple:** A flipbook artist must finish each page before the next flip. If any page takes too long, the animation pauses.

### hitching / stuttering
**Meaning:** Short, temporary freezes or frame time spikes that break the illusion of smooth motion; often caused by GC, streaming, or thread contention.
**Usage:** "GC hitching every 2 seconds; we moved asset loading to a streaming thread to smooth the frame time."
**Related:** frame time spikes, GC pause, thread contention, streaming
**Plain:** Short freezes or sudden slow pictures that break smooth motion on screen. Common causes are memory cleanup, loading new content, or parts of the program waiting on each other.
**Simple:** You're running smoothly through a forest when the screen freezes for a blink, then jumps ahead.

### CPU / GPU bound
**Meaning:** A rendering pipeline where the CPU or GPU is the limiting factor; CPU-bound means submit overhead, GPU-bound means fragment/vertex shading.
**Usage:** "The scene is GPU-bound at 1440p; we reduce draw calls and texture resolution to shift the balance."
**Related:** render thread, command queue, fillrate, vertex processing
**Plain:** Describes which part slows the game down: the main processor (busy preparing and sending drawing instructions) or the graphics chip (busy drawing shapes and colors).
**Simple:** A kitchen where either the person writing orders is too slow, or the cook can't keep up. Speeding up the other one doesn't help.

### RenderDoc / PIX / Insights
**Meaning:** GPU profiling tools (RenderDoc for cross-platform, PIX for DX12, Insights for Xbox) that capture frames and expose draw calls, shader stalls, and resource usage.
**Usage:** "RenderDoc capture shows the pixel shader is the bottleneck; we optimize the lighting math."
**Related:** frame capture, API validation, shader profiler, GPU timeline
**Plain:** Tools that capture a single frame (one picture on screen) and show every drawing step, slow spots and memory use inside the graphics chip, each made for different platforms.
**Simple:** Like pausing a cooking show and listing every step the chef took for one dish, how long each took and what was used.

### memory budgeting
**Meaning:** Tracking and limiting the total video memory (VRAM) used by textures, buffers, and resources; exceeding budget causes swaps or crashes.
**Usage:** "Memory budgeting caps textures at 256MB; streaming unloads low-priority assets when approaching the limit."
**Related:** VRAM, asset bundles, unloading, texture resolution
**Plain:** A game keeps track of how much graphics-card memory its pictures and other data use and sets a limit. Going over that limit can force slow swapping of data or crash the game.
**Simple:** A backpack holds only so many books. Cram one more in and the zipper bursts, so you leave the least needed book at home.

### asset bundles
**Meaning:** Platform-specific packages of assets (meshes, textures, audio) that can be loaded asynchronously at runtime; reduces initial install size.
**Usage:** "Asset bundles for the DLC; the downloader fetches them after the main game launches."
**Related:** DLC, lazy loading, resource manager, platform-specific
**Plain:** Game content such as 3D models, pictures and sounds is packed into separate bundles made for each device. The game loads them while running, so the first download can be smaller.
**Simple:** You install a game quickly, then a new level's pictures and sounds download in the background while you already play.

### draw-call reduction
**Meaning:** Techniques (batching, instancing, texture atlases) to minimize the number of GPU submit calls per frame.
**Usage:** "Merge-meshes and material ID sorting reduced draw calls from 2500 to 450; frame time dropped 4ms."
**Related:** instancing, batching, material sorting, GPU command list
**Plain:** Techniques that cut how many separate drawing requests the game sends to the graphics card each frame, for example by combining objects or sharing one picture sheet among many objects.
**Simple:** Instead of mailing fifty separate postcards, you put all fifty in one big envelope and make a single trip to the post office.

---
### frame time (frame duration, milliseconds per frame)
**Meaning:** Wall-clock time to produce one frame, the reciprocal of frame rate and the primary performance metric.
**Usage:** "Frame time in the market scene is 22 ms; the budget is 16.6 at 60 fps."
**Related:** frame budget, GPU frame time, hitch, frame pacing
**Plain:** How long the computer takes to produce one picture on screen. It is the flip side of frame rate: shorter frame time means more pictures per second, and it is the main speed measure.
**Simple:** A flipbook artist needs a certain time per page. The faster each page is drawn, the more pages flip by each second.

### frame pacing / frame-time spikes (1% and 0.1% lows)
**Meaning:** Consistency of frame times; 1% and 0.1% lows capture the worst frames players actually feel as stutter.
**Usage:** "Average 120 fps but 0.1% lows at 25 ms; the pacing, not the average, is the complaint."
**Related:** frame time graph, stutter, 1% lows, hitch
**Plain:** How evenly the pictures arrive over time. The 1% and 0.1% lows measure the very slowest frames, which players notice as stutter even when the average speed looks high.
**Simple:** A movie plays smoothly, but every few seconds one picture hangs a little too long, and you feel a jolt.

### vsync and presentation timing (frame presentation)
**Meaning:** Locking presentation to display refresh (vsync) or presenting as fast as possible, each with latency and tearing trade-offs.
**Usage:** "Vsync off removed the input lag; tearing is invisible on this panel at high refresh."
**Related:** tearing, frame pacing, latency, swapchain present
**Plain:** The choice between showing each new picture only when the screen is ready to refresh (vsync), or showing it right away. Waiting adds a small delay; not waiting can show torn images.
**Simple:** You wait for the bus doors to open before stepping in, a bit slower, or jump through as they close and get caught halfway.

### screen tearing
**Meaning:** A visible horizontal seam where the display shows two parts of different frames at once when unsynchronized.
**Usage:** "Tearing in the pan shots; variable refresh killed it without vsync latency."
**Related:** vsync, VRR, presentation timing
**Plain:** A visible horizontal line across the screen where the top shows one picture and the bottom shows the next, because the screen and the game were not in step.
**Simple:** You pan across a race track and the top half of the car sits slightly ahead of the bottom half, split by a line.

### variable refresh rate (VRR, G-Sync / FreeSync style)
**Meaning:** Displays adapting refresh to frame output within a range, hiding tearing and pacing jitter without classic vsync lag.
**Usage:** "VRR made 45 fps look smooth on the TV; frame pacing still stuttered on dips below the range."
**Related:** vsync, tearing, LFC (low framerate compensation), frame pacing
**Plain:** The display changes how often it refreshes to match when the game delivers each picture, within a set range. This hides tearing and uneven timing without the delay of classic vsync.
**Simple:** Instead of the screen flipping on a strict beat, it waits and flips the moment each new picture arrives, so motion looks smooth.

### CPU-bound vs GPU-bound diagnosis (bottleneck analysis)
**Meaning:** Determining whether frame time is limited by simulation/submission (CPU) or shading/geometry (GPU) work.
**Usage:** "CPU-bound at 11 ms main thread; resolution scaling did nothing, as expected."
**Related:** frame budget split, profiler capture, render thread, GPU time
**Plain:** Finding out which part limits frame time: the main processor (CPU), which runs the game logic and prepares drawing work, or the graphics processor (GPU), which draws the shapes and colors.
**Simple:** A restaurant is slow. Is it the waiter taking orders, or the cook in the kitchen? You check who is waiting on whom.

### main thread / game thread (simulation thread)
**Meaning:** The thread running gameplay simulation and issuing work; a common bottleneck when render and jobs finish early.
**Usage:** "Main thread is the long pole at 9 ms; move the crowd update to a worker."
**Related:** worker threads, job system, frame budget, tick cost
**Plain:** The main line of work that runs the game's rules and hands out tasks. It often becomes the slowdown when the drawing and helper work finish early and sit waiting.
**Simple:** Every worker in a kitchen is done, but the head chef is still reading out orders, so no plate leaves.

### render thread bottleneck (render submission)
**Meaning:** Time spent building and submitting draw work on the render thread, often from draw-call and state-change volume.
**Usage:** "Render thread at 7 ms from 3,000 state changes; instancing fixed it."
**Related:** draw calls, state changes, command buffers, submission cost
**Plain:** A slowdown when the part of the program that prepares and sends drawing instructions takes too long, usually because there are too many separate draws or too many setting changes between them.
**Simple:** A cashier must ring up every item separately and switch registers between them, so the line grows even though the store is fast.

### job system / worker pool (task parallelism)
**Meaning:** Parallel execution of independent tasks (animation, physics, AI) across cores with a scheduler and dependencies.
**Usage:** "Job system parallelized skinning and physics; main thread dropped 4 ms."
**Related:** worker threads, task graph, thread safety, main thread offload
**Plain:** A scheduler splits independent tasks, such as animation, physics and enemy decisions, across several processor cores at once, respecting which tasks must wait for others.
**Simple:** Four friends cook dinner: one chops, one boils pasta, one sets the table, and the sauce waits until the chopping is done.

### GPU occupancy and utilization (GPU idle bubbles)
**Meaning:** How fully the GPU's compute units are fed; low occupancy or launch gaps waste silicon.
**Usage:** "GPU utilization shows bubbles between passes; the CPU is starving it between draws."
**Related:** draw-call gaps, async compute, kernel launch overhead, profiling
**Plain:** How fully the graphics card's many workers are kept busy. Gaps where they wait for work waste the hardware's power.
**Simple:** A pizza oven sits empty between batches because the cook is still slicing toppings, so fewer pizzas come out each hour.

### draw call batching (dynamic batching, static batching)
**Meaning:** Merging multiple meshes or objects into fewer draw calls: static merges baked geometry, dynamic merges small moving meshes per frame.
**Usage:** "Static batching of the city props cut a thousand draw calls to sixty."
**Related:** GPU instancing, SRP batcher style batching, draw-call reduction, merged meshes
**Plain:** Combining several objects into fewer drawing requests. Static batching merges objects that never move ahead of time; dynamic batching merges small moving objects each frame.
**Simple:** Instead of carrying plates to the table one by one, you stack them on a tray and walk once.

### GPU instancing (instanced rendering)
**Meaning:** Drawing many copies of one mesh with per-instance data in a single call, ideal for repeated props and crowds.
**Usage:** "GPU instancing renders 40,000 grass blades in one draw; per-blade draws were suicide."
**Related:** batching, mesh merging, per-instance data, crowd rendering
**Plain:** Drawing many copies of the same 3D shape in one request, each copy getting its own position, size or color. It suits grass, trees and crowds.
**Simple:** A stamp prints a flower once, and the machine presses it a thousand times across a field, each in a different spot.

### state changes (pipeline state switches)
**Meaning:** Runtime switches of textures, shaders, blend and raster state between draws, each costing driver and GPU time.
**Usage:** "State changes dominated the profile; sort by material before submitting."
**Related:** draw calls, PSO switches, material sorting, command buffers
**Plain:** Switching settings like pictures, shading programs or blending between drawing requests. Each switch costs time for the graphics driver and card.
**Simple:** A painter swaps brushes and washes them before each tiny stroke; grouping strokes by color would save most of that cleaning.

### overdraw reduction (overdraw optimization, fill-rate optimization)
**Meaning:** Reducing pixels shaded multiple times by opaque and transparent layers, a fill-rate cost invisible in triangle counts.
**Usage:** "Overdraw of 6x in the smoke stacks; depth-prepass the opaque scene first."
**Related:** fill rate, transparency sorting, early-Z, depth prepass
**Plain:** Cutting how often the same screen dot gets colored several times by stacked layers. This cost does not show up when you just count shapes.
**Simple:** You paint a wall three times, then hang a poster over most of it, wasting all the paint hidden behind.

### triangle budget / vertex cost (geometry throughput)
**Meaning:** The total triangles processed per frame against vertex-shader and raster throughput limits on target hardware.
**Usage:** "Triangle budget blew past 12 million in the vista; LOD the mountains."
**Related:** LOD, vertex shader cost, mesh streaming, bandwidth
**Plain:** A limit on how many small triangles (the pieces 3D shapes are built from) the target device can process each frame before the drawing slows down.
**Simple:** A mosaic made from a million tiny tiles takes far longer to lay than one made of a few hundred big ones.

### texture memory budget (VRAM texture footprint)
**Meaning:** Total GPU memory consumed by textures at their selected mips, planned against console and PC VRAM tiers.
**Usage:** "Texture budget at 1080p is 2 GB; the uncompressed hero textures ate half."
**Related:** mip streaming, texture compression, VRAM, streaming pool
**Plain:** The total graphics-card memory taken by a game's surface pictures at their chosen sharpness, planned to fit the memory of the consoles and PCs being targeted.
**Simple:** You plan a photo album for a small bookshelf: big glossy prints must shrink or some must go so everything fits.

### texture streaming pool (mip streaming budget)
**Meaning:** A fixed memory pool from which streaming textures pick their resident mip levels, evicting under pressure.
**Usage:** "Streaming pool thrashes in the market; raise it or cut two texture sets."
**Related:** texture streaming, mip levels, memory pressure, eviction
**Plain:** A fixed-size memory area from which surface pictures load their sharper or blurrier versions as needed. When space runs short, some sharp versions are thrown out.
**Simple:** A small fridge holds today's groceries. When it fills, older items go back to the pantry to make room for new ones.

### shader compile hitch (PSO compile stall)
**Meaning:** A frame hitch when a new shader permutation compiles on demand instead of being precompiled or cached.
**Usage:** "Shader compile hitch on first scope-in; warm the PSO cache at load."
**Related:** PSO cache, shader permutations, warmup, hitch
**Plain:** A brief freeze when the game must build a new drawing program right when it is first needed, instead of having built or saved it earlier.
**Simple:** You aim a scope for the first time and the game freezes for a moment before showing the zoomed view.

### PSO cache (pipeline state object cache)
**Meaning:** Persisted compiled pipeline states reused across runs and devices, avoiding runtime compilation stalls.
**Usage:** "PSO cache hit rate is 92 percent; the missing 8 percent are the menu variants."
**Related:** shader compile hitch, pipeline states, cache warmup, driver overhead
**Plain:** A saved collection of already-built drawing setups that the game reuses on later runs or other machines, so it does not have to build them during play.
**Simple:** You save the cut-out shapes from last week's craft project, so today you just pick them up instead of cutting again.

### allocation churn / GC pressure (managed memory churn)
**Meaning:** Frequent short-lived allocations causing garbage-collection pauses in managed codebases.
**Usage:** "GC pressure from per-frame LINQ is the micro-stutter; pool the buffers."
**Related:** object pooling, zero-allocation updates, profiler GC indicators, hitch
**Plain:** Creating many short-lived bits of memory over and over makes the language's automatic cleanup (garbage collection) run often, causing small pauses.
**Simple:** You use a fresh paper cup for every sip, and the trash fills so fast that you keep stopping to empty it.

### object pooling (reuse instead of allocate)
**Meaning:** Recycling reusable objects (projectiles, particles, UI) instead of allocating and freeing them per use.
**Usage:** "Object pooling for arrows killed both the GC spikes and the mesh alloc churn."
**Related:** allocation churn, preallocation, lifetime management
**Plain:** Keeping a set of ready-made objects like bullets or sparks and reusing them, instead of creating and throwing away a new one each time.
**Simple:** A bowling alley hands out shoes, collects them when you leave, and gives the same pairs to the next players.

### cache-friendly data layout (SoA, data-oriented design)
**Meaning:** Storing data in arrays-of-structs or structs-of-arrays ordered for the access pattern, maximizing CPU cache and SIMD use.
**Usage:** "SoA layout for the particles doubled throughput; the AoS stride was cache poison."
**Related:** SIMD, memory bandwidth, cache misses, ECS-style design
**Plain:** Arranging data in memory in the order the code will read it, often grouping each kind of value in its own list. The processor's fast nearby memory and many-at-once math then work best.
**Simple:** Sorting socks into one drawer and shirts into another lets you grab all socks in one scoop instead of digging through mixed piles.

### SIMD math (vectorized operations)
**Meaning:** Processing four or eight floats at once with vector instructions, assuming data is packed and aligned for it.
**Usage:** "SIMD-friendly packed positions let the physics broadphase run 3x faster."
**Related:** data layout, vectorization, compiler autovectorization, SoA
**Plain:** The processor does the same math on four or eight numbers in a single step. This only works when those numbers are packed side by side in memory.
**Simple:** A cookie cutter with eight shapes stamps eight cookies in one press, but only if the dough is rolled out in a neat row.

### LOD streaming / mesh streaming (geometry streaming)
**Meaning:** Streaming mesh LODs and chunks based on distance and visibility so only needed geometry is resident.
**Usage:** "Mesh streaming pops the far LOD in late on fast travel; prefetch by heading."
**Related:** texture streaming, LOD popping, virtual texturing, chunk loading
**Plain:** The game loads simpler or more detailed versions of 3D shapes, and pieces of the world, based on distance and whether they are visible, so only the needed shapes sit in memory.
**Simple:** As you ride toward a distant castle, its blurry outline is swapped for a detailed one only when you get close.

### virtual texturing (feedback-driven texture streaming)
**Meaning:** A giant virtual texture space paged in by visibility feedback from render passes, hiding resolution limits.
**Usage:** "Virtual texturing pages in tiles as you look; the feedback loop is the whole trick."
**Related:** texture streaming, page tables, mip residency, feedback passes
**Plain:** The game treats surface pictures as one giant image and loads only the small tiles that drawing reports as visible. This avoids the usual size limits on pictures.
**Simple:** A huge wall map stays rolled up; you unroll only the small patch you are looking at.

### occlusion culling (visibility culling)
**Meaning:** Skipping objects hidden behind nearer occluders, using preprocessed cells or hardware occlusion queries.
**Usage:** "Occlusion culling in the city removed 70 percent of draws the frustum kept."
**Related:** frustum culling, portal culling, occlusion queries, cell visibility
**Plain:** The game skips drawing objects that are hidden behind nearer objects, using visibility worked out in advance or checks asked of the graphics card.
**Simple:** Standing behind a tall building, you can't see the cars on the next street, so the game doesn't bother drawing them.

### portal culling (cell and portal systems)
**Meaning:** Precomputed visibility between partitioned level cells through portals, culling whole rooms at once.
**Usage:** "Portal culling suits the dungeon; rooms vanish the moment their portal leaves the frustum."
**Related:** occlusion culling, spatial partitioning, visibility preprocessing
**Plain:** The level is split into rooms connected by openings (portals). Visibility between rooms is worked out ahead of time, so whole rooms are skipped when their opening can't be seen.
**Simple:** In a dungeon, when the doorway to the next room is out of view, nothing inside that room gets drawn.

### distance culling / visibility ranges
**Meaning:** Hard or faded cutoff distances beyond which objects stop rendering, tuned per category against fog and view distance.
**Usage:** "Distance culling at 300 m with fog matched; past the fog nobody sees the pop."
**Related:** LOD distances, fog range, HLOD, pop-in
**Plain:** Objects stop being drawn past a set distance, either suddenly or by fading out. Each kind of object gets its own distance, tuned to match fog and how far you can see.
**Simple:** Far-off bushes quietly vanish beyond the fog, where nobody could have seen them anyway.

### HLOD (hierarchical level of detail)
**Meaning:** Pre-merged proxy meshes representing clusters of objects at far distances, replacing thousands of small draws.
**Usage:** "HLOD proxies merged the village into twelve draws at vista distance."
**Related:** LOD, mesh merging, impostors, vista layers
**Plain:** Groups of objects far away are replaced by one simple, pre-merged stand-in shape, so thousands of small draws become just a few.
**Simple:** From a hilltop, a whole village is shown as one simple model instead of every house, fence and barrel.

### impostor sprites (billboard impostors)
**Meaning:** Camera-facing quads (baked or rendered) standing in for distant 3D objects or characters.
**Usage:** "Impostor sprites for the far crowd; the hero path keeps real meshes."
**Related:** billboarding, HLOD, LOD proxies, distant characters
**Plain:** A flat picture that always faces the camera stands in for a distant 3D object or character.
**Simple:** The cheering crowd at the far end of the stadium is just flat cardboard cutouts that always turn to face you.

### billboarding (camera-facing quads)
**Meaning:** Geometry rotated to always face the camera, used for particles, labels, distant trees, and effects.
**Usage:** "Billboarding the health bars avoids the sideways-text problem."
**Related:** impostor sprites, sprites, particles, cylindrical vs spherical billboards
**Plain:** Flat shapes are turned every frame so they always face the camera. Used for sparks, labels, faraway trees and effects.
**Simple:** A health bar above an enemy's head always turns toward you, so you never see it from the side.

### async compute (overlapping GPU work)
**Meaning:** Running compute workloads concurrently with graphics on separate GPU queues to fill idle bubbles.
**Usage:** "Async compute overlaps particle simulation with the shadow pass; utilization jumped."
**Related:** GPU occupancy, command queues, overlap scheduling
**Plain:** The graphics card runs general calculation work at the same time as drawing, on separate work lines, to fill moments when parts of it would sit idle.
**Simple:** While bread rises in the oven, the baker kneads the next batch instead of standing and waiting.

### GPU readback stall (sync readback, pipeline stall)
**Meaning:** Forcing the CPU to wait for GPU results (reading pixels or buffers), draining the pipeline and stalling frames.
**Usage:** "GPU readback for the minimap every frame was the stall; move it to every sixth frame."
**Related:** pipeline bubbles, async readback, fences, frame hitches
**Plain:** The main processor stops and waits to read results back from the graphics card, which drains the card's queue of work and holds up frames.
**Simple:** A teacher stops the whole class to collect one student's answer sheet, and nobody can move on until it's handed over.

### memory bandwidth bottleneck (bandwidth-bound kernels)
**Meaning:** Performance limited by moving data through memory rather than arithmetic, common in post-processing and particles.
**Usage:** "Bandwidth-bound at 400 GB/s; fuse the post passes to stop round-tripping memory."
**Related:** data layout, pass fusion, VRAM bandwidth, cache
**Plain:** Speed is limited by how fast data can be moved in and out of memory, not by the math itself. Screen effects and particles often hit this limit.
**Simple:** A fast chef sits waiting because the single narrow door to the pantry lets ingredients through only one at a time.

### thermal throttling (sustained-load throttling)
**Meaning:** Clock reduction when sustained load overheats the device, making benchmarks lie about steady-state performance.
**Usage:** "Thermal throttling after five minutes in the benchmark; real frame time is the hot number."
**Related:** sustained performance, mobile budgets, benchmark methodology, power limits
**Plain:** When heavy work makes a device too hot, it lowers its speed to cool down. Short speed tests can then look better than long-run performance.
**Simple:** A phone game runs smoothly at first, then slows after a while as the phone gets warm in your hand.

### power budget (perf-per-watt targeting)
**Meaning:** Designing frame cost against a power envelope, critical on handhelds and phones where heat caps clocks.
**Usage:** "Power budget of 6 W for the handheld mode; that's the real spec, not fps."
**Related:** thermal throttling, dynamic resolution, efficiency targets
**Plain:** Planning how much work each frame takes so it fits within the power a device can use. This matters on handhelds and phones, where heat limits speed.
**Simple:** A handheld console has a small battery and no fan, so the game is built to look good while sipping power.

### profiler capture (frame capture analysis)
**Meaning:** A recorded frame trace (CPU timeline, GPU passes, memory) used to find where time actually goes.
**Usage:** "The capture shows the animation job finishing last on the critical path."
**Related:** RenderDoc-style captures, timeline view, bottleneck hunting
**Plain:** A recording of one frame showing when each part of the work ran on the main processor and graphics card, plus memory use, to find where time really goes.
**Simple:** A slow-motion replay of a relay race shows exactly which runner took longest to pass the baton.

### critical path (frame critical path)
**Meaning:** The chain of dependent work determining frame completion; speeding anything off it doesn't help.
**Usage:** "Physics is off the critical path; only the skinning wait matters this frame."
**Related:** job dependencies, latency chains, main thread, tail latency
**Plain:** The chain of tasks, each waiting on the one before, that decides when a frame finishes. Speeding up work not on this chain doesn't make the frame finish sooner.
**Simple:** Dinner is ready only when the roast is done. Chopping the salad faster won't get everyone eating any sooner.

### tail latency (worst-frame latency)
**Meaning:** The slowest frames in a distribution, which dominate perceived smoothness and input responsiveness.
**Usage:** "Tail latency at the 99.9th is what tournament players feel; averages hide it."
**Related:** 1% lows, frame pacing, hitch, percentile metrics
**Plain:** The slowest frames in a run. They shape how smooth and responsive a game feels more than the average does.
**Simple:** A game feels fine until one frozen moment makes your jump land late, and that one moment is what you remember.

### resolution scaling as optimization lever (render scale tuning)
**Meaning:** Using internal resolution to trade sharpness for frame time on GPU-bound scenes, often dynamically.
**Usage:** "Resolution scaling lever got us from 74 to 90 fps without touching content."
**Related:** DRS, upscaling, GPU-bound scenes, quality presets
**Plain:** When the graphics card is the slowdown, the game draws at fewer pixels inside, trading some sharpness for faster frames. This is often adjusted automatically.
**Simple:** In a busy battle the picture gets slightly softer, but the action stays smooth instead of stuttering.

### quality presets and scalability groups (low/medium/high scaling)
**Meaning:** Bundled settings (resolution, shadows, effects, streaming) scaled per device tier, often via scalability groups.
**Usage:** "Scalability groups define Low versus Epic; medium is where the laptop lands."
**Related:** auto quality, device tiers, shadow quality, streaming budgets
**Plain:** Bundles of settings, such as picture size, shadows, effects and loading, grouped into levels like Low, Medium and High to suit different devices.
**Simple:** You pick Low on an old laptop and the shadows get simpler, but the game runs smoothly.

### auto quality / benchmark-based tuning (device capability probing)
**Meaning:** Running a short benchmark at startup to pick quality settings matched to the actual device.
**Usage:** "Auto quality benchmark runs during loading; the first frame guesses were embarrassingly wrong."
**Related:** quality presets, device tiers, calibration scene, first-run tuning
**Plain:** At startup the game runs a short speed test on the actual device and picks quality settings to match what it measured.
**Simple:** Before the race starts, the game quietly tests your computer, then chooses Medium settings for you.

### artificial intelligence upscaling cost accounting (upscaler budget)
**Meaning:** Counting temporal upscalers' real cost including their required prepasses (depth, motion vectors) and sharpening.
**Usage:** "Upscaler budget includes the velocity pass; the headline feature cost isn't free."
**Related:** TAA cost, motion vectors, prepasses, net frame benefit
**Plain:** Counting the full cost of tools that enlarge a smaller rendered picture using earlier frames, including the extra passes they need first, such as depth and motion information, and the sharpening.
**Simple:** A cheap printer seems like a bargain until you add the special ink and paper it needs to work.

### effects cost (particle and post-effect budgets)
**Meaning:** Per-effect budget lines for particles, bloom, and post passes, preventing visual features from silently eating the frame.
**Usage:** "Effects cost ballooned in the boss fight; cap concurrent emitters by priority."
**Related:** particle budgets, post-process cost, overdraw, fill rate
**Plain:** Giving sparks, smoke, glow and full-screen effects each their own time limit, so visual extras don't quietly use up the whole frame.
**Simple:** During a boss fight, explosions and smoke pile up until the game slows, so only the most important ones are allowed to play.

### physics cost / timestep cost (simulation budget)
**Meaning:** Time spent stepping physics and collision, including broadphase pairs and solver iterations.
**Usage:** "Physics cost spikes with the debris pile; cap contacts per body."
**Related:** solver iterations, contact limits, fixed timestep, broadphase
**Plain:** The time spent moving physical objects and checking collisions each step, including finding which objects might touch and repeatedly fixing their contacts.
**Simple:** A pile of falling crates makes the game slow down, because every crate keeps bumping into every other crate.

### AI tick cost (agent update budgets)
**Meaning:** Time spent updating agent perception, decisions, and steering, scaled by distance LOD and staggered ticks.
**Usage:** "AI tick cost at 200 agents forced staggered perception updates."
**Related:** staggered updates, LOD ticks, perception budgets
**Plain:** Time spent updating computer-controlled characters' senses, decisions and movement. It is cut by updating faraway characters less often and spreading updates across frames.
**Simple:** Guards far away only look around every few moments, while the guard right next to you reacts instantly.

### animation update cost (pose evaluation budget)
**Meaning:** Time evaluating animation graphs and skinning, reduced by LOD update rates and pose caching.
**Usage:** "Animation update cost dropped with distance-based tick rates on the crowd."
**Related:** pose culling, LOD updates, skinning cost, graph evaluation
**Plain:** Time spent working out each character's pose and bending its skin to match. It is reduced by updating distant characters less often and reusing poses.
**Simple:** Dancers near the stage move smoothly, while the ones far in the back update their steps less often and nobody notices.

### audio CPU cost (mixer and voice CPU)
**Meaning:** CPU spent mixing voices, running DSP effects, and spatializing, which spikes with voice count and effect chains.
**Usage:** "Audio CPU spiked with 60 simultaneous voices; virtualize the inaudible tail."
**Related:** voice budgeting, DSP cost, mixing load
**Plain:** Processor time spent blending sounds, adding effects and placing them in 3D space. It jumps when many sounds play at once or pass through long chains of effects.
**Simple:** Sixty footsteps, gunshots and echoes play at once, and the game hitches, so the quietest ones are dropped.

### asset import / cooking cost (build pipeline cost)
**Meaning:** Time to process and package assets (textures, meshes, shaders) into shipping formats during builds.
**Usage:** "Cooking cost is 40 minutes after the texture pass change; incremental cooks saved us."
**Related:** build time, incremental builds, asset pipeline, CI time
**Plain:** The time a build takes to convert and pack pictures, 3D shapes and drawing programs into the formats the finished game uses.
**Simple:** Before a bakery opens, every loaf must be shaped, baked and wrapped, and that prep takes longer than selling them.

### incremental build / hot reload iteration cost (iteration time)
**Meaning:** How fast a change reaches a running build (shader hot reload, blueprint edits, asset swap) without restart.
**Usage:** "Hot reload iteration cost is seconds; full rebuilds are the dev-loop killer."
**Related:** live coding, shader recompilation, editor iteration, cook times
**Plain:** How quickly a change shows up in the running game, such as a new color or tweaked level, without restarting it.
**Simple:** You change a tree's color in the editor and see it update in the running game seconds later, no restart.

### frame hitch from asset loading (loading stall / synchronous load)
**Meaning:** A visible freeze when an asset loads synchronously on the main thread instead of streaming asynchronously.
**Usage:** "Frame hitch opening the inventory; shields were loading synchronously."
**Related:** async loading, streaming, hitch, preload
**Plain:** A visible freeze when the game loads a file on its main line of work and waits for it, instead of loading it in the background.
**Simple:** You open your inventory and the game freezes a moment while the shield pictures load.

### memory fragmentation (heap fragmentation)
**Meaning:** Scattered free holes in the heap that prevent large allocations despite enough total free memory.
**Usage:** "Fragmentation blocked the world-partition load; pool sizes by category instead."
**Related:** allocation strategy, pooling, arena allocators, memory budgets
**Plain:** Free memory ends up scattered in small gaps, so a large request can fail even though the total free space is enough.
**Simple:** A parking lot has ten empty spaces, but none side by side, so the long bus can't park.

### arena / linear allocator (bump allocator)
**Meaning:** Allocation by bumping a pointer in a preallocated block, freed wholesale per frame or per level.
**Usage:** "Arena allocator for frame temp data; zero fragmenting frees."
**Related:** memory fragmentation, scratch memory, stack allocators
**Plain:** Memory is handed out by moving a marker forward through one big block set aside in advance. The whole block is cleared at once, for example after each frame or level.
**Simple:** You write notes down a whiteboard, line after line, then wipe the entire board clean at the end of class.

### loading screen optimization (preload vs stream-in)
**Meaning:** Balancing upfront preload time against streamed pop-in so players wait less and see fewer assets late.
**Usage:** "Loading screen shrank when navmesh tiles streamed instead of preloading."
**Related:** streaming, preload, hitch, first-frame latency
**Plain:** Balancing how much to load before play starts against how much to load during play, so players wait less but also see fewer things pop in late.
**Simple:** The game opens faster, but if it loads too little upfront, trees suddenly pop into view as you walk.

### hierarchical instanced meshes (HISM)
**Meaning:** Instanced meshes grouped into a spatial tree so whole clusters of instances can be culled and given a LOD together, used for foliage and repeated props.
**Usage:** "Put the fence posts in a HISM; as separate actors they cost 4,000 draw calls."
**Related:** GPU instancing, occlusion culling, HLOD
**Plain:** Many copies of the same shape are grouped into nested clusters by location, so whole clusters can be skipped or simplified together. Used for plants and repeated props.
**Simple:** A fence of hundreds of posts is grouped by section, so whole stretches behind a hill disappear at once.

### octahedral impostor
**Meaning:** An impostor that stores many views of an object captured over an octahedron-mapped hemisphere or sphere, picking and blending the nearest views by camera angle.
**Usage:** "Octahedral impostors hold up from any angle, so the trees still look right from the helicopter."
**Related:** impostor sprites, billboarding, octahedral probe encoding
**Plain:** A flat stand-in for a distant object that stores many pictures of it taken from around it. The game picks and blends the closest pictures for the current camera angle.
**Simple:** A faraway tree looks right whether you see it from the ground or a helicopter, though it's only a set of photos.

### runtime virtual texturing (RVT)
**Meaning:** A virtual texture filled on the GPU at runtime by rendering materials into pages, used to cache expensive terrain blends and let meshes sample the terrain under them.
**Usage:** "Bake the layered terrain into RVT; the rocks then blend into it by reading the same texture."
**Related:** virtual texturing, terrain blending, landscape layers
**Plain:** While the game runs, the graphics card paints expensive surface blends, like layered ground, into stored tiles. Those are reused, and objects can read the ground under them to blend in.
**Simple:** The muddy, grassy ground is painted once into a saved sheet, and rocks on it borrow those colors to blend in.

### PSO precaching (pipeline warm-up)
**Meaning:** Compiling pipeline state objects before they are needed, from a recorded cache or by predicting them from loaded assets, to avoid compile hitches in play.
**Usage:** "The first explosion hitches for 60 ms; add its materials to PSO precaching during the loading screen."
**Related:** PSO cache, shader compile hitch, shader cache
**Plain:** Building drawing setups before they are needed, from a saved list or by guessing from loaded content, so the game doesn't freeze to build them during play.
**Simple:** During the loading screen the game prepares the look of explosions, so the first blast plays without a freeze.

### draw distance (view distance)
**Meaning:** How far from the camera objects, terrain or effects are still rendered before being culled or swapped for cheaper versions. A major performance and visual-quality setting, often per object type and paired with fog and LOD.
**Usage:** "Drop the grass draw distance to 60 metres on consoles; trees can stay at full range."
**Related:** LOD (level-of-detail), culling (frustum culling), pop-in, fog
**Plain:** How far into the distance a game shows things. Further looks better but makes the computer work harder.
**Simple:** Like how far you can see on a foggy morning: nearby houses clear, distant ones gone.

### pop-in (asset pop-in)
**Meaning:** A visible artifact where objects, textures or detail suddenly appear or change near the camera because they finished streaming late or crossed a draw-distance or LOD threshold.
**Usage:** "There's heavy texture pop-in when you sprint; the streamer can't keep up on HDD."
**Related:** draw distance, LOD popping (LOD pop), texture streaming, dithered LOD transition (LOD crossfade)
**Plain:** When things in a game suddenly appear or sharpen in front of you instead of being there all along.
**Simple:** Like walking toward a painted stage set and watching trees get painted in just as you arrive.

### frame rate cap (FPS limit)
**Meaning:** A limit on how many frames the game renders per second, set in options or by the engine. It saves power and heat, keeps frame pacing stable and avoids wasted frames beyond the display refresh rate.
**Usage:** "Cap the menu at 60 FPS; it's burning a full GPU rendering a static screen at 900."
**Related:** frame pacing / frame-time spikes (1% and 0.1% lows), vsync and presentation timing (frame presentation), thermal throttling (sustained-load throttling)
**Plain:** A setting that stops a game from drawing more than a chosen number of pictures per second, to save power and keep motion smooth.
**Simple:** Like a speed limit on a car: going slower than possible but steadily saves fuel and is more comfortable.

### performance overlay (FPS counter, stat HUD)
**Meaning:** An on-screen readout during play that shows frame rate, frame time, CPU and GPU time, memory and similar statistics. It gives quick feedback before opening a full profiler.
**Usage:** "Turn on the stat overlay; GPU time jumps to 25 ms whenever the fog volume is visible."
**Related:** frame time (frame duration, milliseconds per frame), profiler capture (frame capture analysis), CPU-bound vs GPU-bound diagnosis (bottleneck analysis)
**Plain:** Numbers shown in a corner of the screen while playing that tell how smoothly the game runs and how hard the computer is working.
**Simple:** Like a car dashboard showing speed and engine temperature while you drive.

### mesh combining (mesh merging)
**Meaning:** Merging several static meshes into one mesh, offline or at load time, so they render with fewer draw calls. It trades lower CPU cost for larger meshes, coarser culling and more memory.
**Usage:** "Combine the fence pieces into one mesh per block; that's 400 fewer draw calls in the village."
**Related:** draw call batching (dynamic batching, static batching), draw-call reduction, HLOD (hierarchical level of detail)
**Plain:** Joining many small 3D objects into one bigger object so the computer can draw them all in one go, which is faster.
**Simple:** Like gluing a stack of postcards into one poster so you hang it once instead of fifty times.

### update manager (centralized update loop)
**Meaning:** A pattern where one manager object calls an update method on many registered objects instead of each one receiving its own engine callback. In Unity it avoids per-object Update overhead and gives control over order and frequency.
**Usage:** "Two thousand bullets each with their own Update was the hotspot; the update manager fixed it."
**Related:** game loop, tick interval (reduced update frequency), job system / worker pool (task parallelism)
**Plain:** Instead of every object in a game checking in on its own each frame, one helper goes down a list and updates them all together.
**Simple:** Like a teacher reading the register for the class instead of each pupil walking up to report.

### tick interval (reduced update frequency)
**Meaning:** Running an object's update less often than every frame, such as every 0.2 seconds, to save CPU on things that do not need per-frame precision. Distant or idle objects are common candidates.
**Usage:** "Set the tick interval on distant NPCs to 0.25 seconds; nobody notices at that range."
**Related:** AI tick cost (agent update budgets), significance manager (relevance-based scaling), update manager (centralized update loop)
**Plain:** Updating some objects in a game only a few times a second instead of every frame, to save computer power.
**Simple:** Like checking the mailbox twice a day instead of every five minutes.

### significance manager (relevance-based scaling)
**Meaning:** A system that scores objects by how important they are to the player, using distance, visibility or gameplay role, and scales their update rate, animation and effects quality to match. It is built into Unreal Engine and common in large open worlds.
**Usage:** "The significance manager drops background crowd animation to 10 Hz once they're off screen."
**Related:** tick interval (reduced update frequency), LOD (level of detail), animation update cost (pose evaluation budget)
**Plain:** A system that decides which things in a game matter most to the player right now and spends more computer effort on those.
**Simple:** Like a stage crew lighting the actors up front brightly and the background extras only dimly.

### boxing allocations (C# boxing)
**Meaning:** Hidden heap allocations created when a C# value type such as an int or struct is converted to object or an interface. In Unity games, boxing in hot paths adds garbage that triggers collection spikes.
**Usage:** "Using the enum as a Dictionary key was boxing on every lookup; that's our GC spike."
**Related:** allocation churn / GC pressure (managed memory churn), garbage collection (GC, collector), object pooling (reuse instead of allocate)
**Plain:** A hidden cost in some programming languages where a simple number gets wrapped in extra memory, creating clutter that later must be cleaned up.
**Simple:** Like putting every single sweet into its own gift box, then having to bin all those boxes.

### Tracy (frame profiler)
**Meaning:** An open-source real-time, nanosecond-resolution instrumentation profiler for C and C++, widely used in game engines. Developers mark zones in code and inspect CPU, GPU, lock and memory timelines live over the network.
**Usage:** "Add a Tracy zone around the pathfinding update so we can see it in the timeline."
**Related:** profiler capture (frame capture analysis), RenderDoc / PIX / Insights, frame time (frame duration, milliseconds per frame)
**Plain:** A free tool that records exactly how long each part of a program takes, frame by frame, and shows it on a timeline.
**Simple:** Like a stopwatch on every worker in a kitchen to see which dish holds up the order.

### NVIDIA Nsight Graphics
**Meaning:** NVIDIA's GPU frame debugger and profiler for Direct3D, Vulkan and OpenGL. It captures a frame to inspect draw calls and resources, and reports hardware counters such as shader throughput and cache use.
**Usage:** "Nsight shows the shadow pass is limited by memory bandwidth, not shader math."
**Related:** RenderDoc / PIX / Insights, profiler capture (frame capture analysis), GPU occupancy and utilization (GPU idle bubbles)
**Plain:** A tool from a graphics card maker that lets developers pause a single frame of a game and see exactly what the graphics card did.
**Simple:** Like freezing a film frame and checking every brushstroke the painter used.
