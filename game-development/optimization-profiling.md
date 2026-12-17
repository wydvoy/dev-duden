### frame budget
**Meaning:** The maximum time (ms) available to render and update a single frame; at 60fps the budget is ~16.7ms, at 30fps ~33.3ms.
**Usage:** "We exceeded the frame budget during the boss fight; the GPU took 18ms and CPU 14ms on a 32ms total budget."
**Related:** CPU/GPU bound, hitching, stuttering, frame time

### hitching / stuttering
**Meaning:** Short, temporary freezes or frame time spikes that break the illusion of smooth motion; often caused by GC, streaming, or thread contention.
**Usage:** "GC hitching every 2 seconds; we moved asset loading to a streaming thread to smooth the frame time."
**Related:** frame time spikes, GC pause, thread contention, streaming

### CPU / GPU bound
**Meaning:** A rendering pipeline where the CPU or GPU is the limiting factor; CPU-bound means submit overhead, GPU-bound means fragment/vertex shading.
**Usage:** "The scene is GPU-bound at 1440p; we reduce draw calls and texture resolution to shift the balance."
**Related:** render thread, command queue, fillrate, vertex processing

### RenderDoc / PIX / Insights
**Meaning:** GPU profiling tools (RenderDoc for cross-platform, PIX for DX12, Insights for Xbox) that capture frames and expose draw calls, shader stalls, and resource usage.
**Usage:** "RenderDoc capture shows the pixel shader is the bottleneck; we optimize the lighting math."
**Related:** frame capture, API validation, shader profiler, GPU timeline

### memory budgeting
**Meaning:** Tracking and limiting the total video memory (VRAM) used by textures, buffers, and resources; exceeding budget causes swaps or crashes.
**Usage:** "Memory budgeting caps textures at 256MB; streaming unloads low-priority assets when approaching the limit."
**Related:** VRAM, asset bundles, unloading, texture resolution

### asset bundles
**Meaning:** Platform-specific packages of assets (meshes, textures, audio) that can be loaded asynchronously at runtime; reduces initial install size.
**Usage:** "Asset bundles for the DLC; the downloader fetches them after the main game launches."
**Related:** DLC, lazy loading, resource manager, platform-specific

### draw-call reduction
**Meaning:** Techniques (batching, instancing, texture atlases) to minimize the number of GPU submit calls per frame.
**Usage:** "Merge-meshes and material ID sorting reduced draw calls from 2500 to 450; frame time dropped 4ms."
**Related:** instancing, batching, material sorting, GPU command list

---
### frame time (frame duration, milliseconds per frame)
**Meaning:** Wall-clock time to produce one frame, the reciprocal of frame rate and the primary performance metric.
**Usage:** "Frame time in the market scene is 22 ms; the budget is 16.6 at 60 fps."
**Related:** frame budget, GPU frame time, hitch, frame pacing

### frame pacing / frame-time spikes (1% and 0.1% lows)
**Meaning:** Consistency of frame times; 1% and 0.1% lows capture the worst frames players actually feel as stutter.
**Usage:** "Average 120 fps but 0.1% lows at 25 ms; the pacing, not the average, is the complaint."
**Related:** frame time graph, stutter, 1% lows, hitch

### vsync and presentation timing (frame presentation)
**Meaning:** Locking presentation to display refresh (vsync) or presenting as fast as possible, each with latency and tearing trade-offs.
**Usage:** "Vsync off removed the input lag; tearing is invisible on this panel at high refresh."
**Related:** tearing, frame pacing, latency, swapchain present

### screen tearing
**Meaning:** A visible horizontal seam where the display shows two parts of different frames at once when unsynchronized.
**Usage:** "Tearing in the pan shots; variable refresh killed it without vsync latency."
**Related:** vsync, VRR, presentation timing

### variable refresh rate (VRR, G-Sync / FreeSync style)
**Meaning:** Displays adapting refresh to frame output within a range, hiding tearing and pacing jitter without classic vsync lag.
**Usage:** "VRR made 45 fps look smooth on the TV; frame pacing still stuttered on dips below the range."
**Related:** vsync, tearing, LFC (low framerate compensation), frame pacing

### CPU-bound vs GPU-bound diagnosis (bottleneck analysis)
**Meaning:** Determining whether frame time is limited by simulation/submission (CPU) or shading/geometry (GPU) work.
**Usage:** "CPU-bound at 11 ms main thread; resolution scaling did nothing, as expected."
**Related:** frame budget split, profiler capture, render thread, GPU time

### main thread / game thread (simulation thread)
**Meaning:** The thread running gameplay simulation and issuing work; a common bottleneck when render and jobs finish early.
**Usage:** "Main thread is the long pole at 9 ms; move the crowd update to a worker."
**Related:** worker threads, job system, frame budget, tick cost

### render thread bottleneck (render submission)
**Meaning:** Time spent building and submitting draw work on the render thread, often from draw-call and state-change volume.
**Usage:** "Render thread at 7 ms from 3,000 state changes; instancing fixed it."
**Related:** draw calls, state changes, command buffers, submission cost

### job system / worker pool (task parallelism)
**Meaning:** Parallel execution of independent tasks (animation, physics, AI) across cores with a scheduler and dependencies.
**Usage:** "Job system parallelized skinning and physics; main thread dropped 4 ms."
**Related:** worker threads, task graph, thread safety, main thread offload

### GPU occupancy and utilization (GPU idle bubbles)
**Meaning:** How fully the GPU's compute units are fed; low occupancy or launch gaps waste silicon.
**Usage:** "GPU utilization shows bubbles between passes; the CPU is starving it between draws."
**Related:** draw-call gaps, async compute, kernel launch overhead, profiling

### draw call batching (dynamic batching, static batching)
**Meaning:** Merging multiple meshes or objects into fewer draw calls: static merges baked geometry, dynamic merges small moving meshes per frame.
**Usage:** "Static batching of the city props cut a thousand draw calls to sixty."
**Related:** GPU instancing, SRP batcher style batching, draw-call reduction, merged meshes

### GPU instancing (instanced rendering)
**Meaning:** Drawing many copies of one mesh with per-instance data in a single call, ideal for repeated props and crowds.
**Usage:** "GPU instancing renders 40,000 grass blades in one draw; per-blade draws were suicide."
**Related:** batching, mesh merging, per-instance data, crowd rendering

### state changes (pipeline state switches)
**Meaning:** Runtime switches of textures, shaders, blend and raster state between draws, each costing driver and GPU time.
**Usage:** "State changes dominated the profile; sort by material before submitting."
**Related:** draw calls, PSO switches, material sorting, command buffers

### overdraw reduction (overdraw optimization, fill-rate optimization)
**Meaning:** Reducing pixels shaded multiple times by opaque and transparent layers, a fill-rate cost invisible in triangle counts.
**Usage:** "Overdraw of 6x in the smoke stacks; depth-prepass the opaque scene first."
**Related:** fill rate, transparency sorting, early-Z, depth prepass

### triangle budget / vertex cost (geometry throughput)
**Meaning:** The total triangles processed per frame against vertex-shader and raster throughput limits on target hardware.
**Usage:** "Triangle budget blew past 12 million in the vista; LOD the mountains."
**Related:** LOD, vertex shader cost, mesh streaming, bandwidth

### texture memory budget (VRAM texture footprint)
**Meaning:** Total GPU memory consumed by textures at their selected mips, planned against console and PC VRAM tiers.
**Usage:** "Texture budget at 1080p is 2 GB; the uncompressed hero textures ate half."
**Related:** mip streaming, texture compression, VRAM, streaming pool

### texture streaming pool (mip streaming budget)
**Meaning:** A fixed memory pool from which streaming textures pick their resident mip levels, evicting under pressure.
**Usage:** "Streaming pool thrashes in the market; raise it or cut two texture sets."
**Related:** texture streaming, mip levels, memory pressure, eviction

### shader compile hitch (PSO compile stall)
**Meaning:** A frame hitch when a new shader permutation compiles on demand instead of being precompiled or cached.
**Usage:** "Shader compile hitch on first scope-in; warm the PSO cache at load."
**Related:** PSO cache, shader permutations, warmup, hitch

### PSO cache (pipeline state object cache)
**Meaning:** Persisted compiled pipeline states reused across runs and devices, avoiding runtime compilation stalls.
**Usage:** "PSO cache hit rate is 92 percent; the missing 8 percent are the menu variants."
**Related:** shader compile hitch, pipeline states, cache warmup, driver overhead

### allocation churn / GC pressure (managed memory churn)
**Meaning:** Frequent short-lived allocations causing garbage-collection pauses in managed codebases.
**Usage:** "GC pressure from per-frame LINQ is the micro-stutter; pool the buffers."
**Related:** object pooling, zero-allocation updates, profiler GC indicators, hitch

### object pooling (reuse instead of allocate)
**Meaning:** Recycling reusable objects (projectiles, particles, UI) instead of allocating and freeing them per use.
**Usage:** "Object pooling for arrows killed both the GC spikes and the mesh alloc churn."
**Related:** allocation churn, preallocation, lifetime management

### cache-friendly data layout (SoA, data-oriented design)
**Meaning:** Storing data in arrays-of-structs or structs-of-arrays ordered for the access pattern, maximizing CPU cache and SIMD use.
**Usage:** "SoA layout for the particles doubled throughput; the AoS stride was cache poison."
**Related:** SIMD, memory bandwidth, cache misses, ECS-style design

### SIMD math (vectorized operations)
**Meaning:** Processing four or eight floats at once with vector instructions, assuming data is packed and aligned for it.
**Usage:** "SIMD-friendly packed positions let the physics broadphase run 3x faster."
**Related:** data layout, vectorization, compiler autovectorization, SoA

### LOD streaming / mesh streaming (geometry streaming)
**Meaning:** Streaming mesh LODs and chunks based on distance and visibility so only needed geometry is resident.
**Usage:** "Mesh streaming pops the far LOD in late on fast travel; prefetch by heading."
**Related:** texture streaming, LOD popping, virtual texturing, chunk loading

### virtual texturing (feedback-driven texture streaming)
**Meaning:** A giant virtual texture space paged in by visibility feedback from render passes, hiding resolution limits.
**Usage:** "Virtual texturing pages in tiles as you look; the feedback loop is the whole trick."
**Related:** texture streaming, page tables, mip residency, feedback passes

### occlusion culling (visibility culling)
**Meaning:** Skipping objects hidden behind nearer occluders, using preprocessed cells or hardware occlusion queries.
**Usage:** "Occlusion culling in the city removed 70 percent of draws the frustum kept."
**Related:** frustum culling, portal culling, occlusion queries, cell visibility

### portal culling (cell and portal systems)
**Meaning:** Precomputed visibility between partitioned level cells through portals, culling whole rooms at once.
**Usage:** "Portal culling suits the dungeon; rooms vanish the moment their portal leaves the frustum."
**Related:** occlusion culling, spatial partitioning, visibility preprocessing

### distance culling / visibility ranges
**Meaning:** Hard or faded cutoff distances beyond which objects stop rendering, tuned per category against fog and view distance.
**Usage:** "Distance culling at 300 m with fog matched; past the fog nobody sees the pop."
**Related:** LOD distances, fog range, HLOD, pop-in

### HLOD (hierarchical level of detail)
**Meaning:** Pre-merged proxy meshes representing clusters of objects at far distances, replacing thousands of small draws.
**Usage:** "HLOD proxies merged the village into twelve draws at vista distance."
**Related:** LOD, mesh merging, impostors, vista layers

### impostor sprites (billboard impostors)
**Meaning:** Camera-facing quads (baked or rendered) standing in for distant 3D objects or characters.
**Usage:** "Impostor sprites for the far crowd; the hero path keeps real meshes."
**Related:** billboarding, HLOD, LOD proxies, distant characters

### billboarding (camera-facing quads)
**Meaning:** Geometry rotated to always face the camera, used for particles, labels, distant trees, and effects.
**Usage:** "Billboarding the health bars avoids the sideways-text problem."
**Related:** impostor sprites, sprites, particles, cylindrical vs spherical billboards

### async compute (overlapping GPU work)
**Meaning:** Running compute workloads concurrently with graphics on separate GPU queues to fill idle bubbles.
**Usage:** "Async compute overlaps particle simulation with the shadow pass; utilization jumped."
**Related:** GPU occupancy, command queues, overlap scheduling

### GPU readback stall (sync readback, pipeline stall)
**Meaning:** Forcing the CPU to wait for GPU results (reading pixels or buffers), draining the pipeline and stalling frames.
**Usage:** "GPU readback for the minimap every frame was the stall; move it to every sixth frame."
**Related:** pipeline bubbles, async readback, fences, frame hitches

### memory bandwidth bottleneck (bandwidth-bound kernels)
**Meaning:** Performance limited by moving data through memory rather than arithmetic, common in post-processing and particles.
**Usage:** "Bandwidth-bound at 400 GB/s; fuse the post passes to stop round-tripping memory."
**Related:** data layout, pass fusion, VRAM bandwidth, cache

### thermal throttling (sustained-load throttling)
**Meaning:** Clock reduction when sustained load overheats the device, making benchmarks lie about steady-state performance.
**Usage:** "Thermal throttling after five minutes in the benchmark; real frame time is the hot number."
**Related:** sustained performance, mobile budgets, benchmark methodology, power limits

### power budget (perf-per-watt targeting)
**Meaning:** Designing frame cost against a power envelope, critical on handhelds and phones where heat caps clocks.
**Usage:** "Power budget of 6 W for the handheld mode; that's the real spec, not fps."
**Related:** thermal throttling, dynamic resolution, efficiency targets

### profiler capture (frame capture analysis)
**Meaning:** A recorded frame trace (CPU timeline, GPU passes, memory) used to find where time actually goes.
**Usage:** "The capture shows the animation job finishing last on the critical path."
**Related:** RenderDoc-style captures, timeline view, bottleneck hunting

### critical path (frame critical path)
**Meaning:** The chain of dependent work determining frame completion; speeding anything off it doesn't help.
**Usage:** "Physics is off the critical path; only the skinning wait matters this frame."
**Related:** job dependencies, latency chains, main thread, tail latency

### tail latency (worst-frame latency)
**Meaning:** The slowest frames in a distribution, which dominate perceived smoothness and input responsiveness.
**Usage:** "Tail latency at the 99.9th is what tournament players feel; averages hide it."
**Related:** 1% lows, frame pacing, hitch, percentile metrics

### resolution scaling as optimization lever (render scale tuning)
**Meaning:** Using internal resolution to trade sharpness for frame time on GPU-bound scenes, often dynamically.
**Usage:** "Resolution scaling lever got us from 74 to 90 fps without touching content."
**Related:** DRS, upscaling, GPU-bound scenes, quality presets

### quality presets and scalability groups (low/medium/high scaling)
**Meaning:** Bundled settings (resolution, shadows, effects, streaming) scaled per device tier, often via scalability groups.
**Usage:** "Scalability groups define Low versus Epic; medium is where the laptop lands."
**Related:** auto quality, device tiers, shadow quality, streaming budgets

### auto quality / benchmark-based tuning (device capability probing)
**Meaning:** Running a short benchmark at startup to pick quality settings matched to the actual device.
**Usage:** "Auto quality benchmark runs during loading; the first frame guesses were embarrassingly wrong."
**Related:** quality presets, device tiers, calibration scene, first-run tuning

### artificial intelligence upscaling cost accounting (upscaler budget)
**Meaning:** Counting temporal upscalers' real cost including their required prepasses (depth, motion vectors) and sharpening.
**Usage:** "Upscaler budget includes the velocity pass; the headline feature cost isn't free."
**Related:** TAA cost, motion vectors, prepasses, net frame benefit

### effects cost (particle and post-effect budgets)
**Meaning:** Per-effect budget lines for particles, bloom, and post passes, preventing visual features from silently eating the frame.
**Usage:** "Effects cost ballooned in the boss fight; cap concurrent emitters by priority."
**Related:** particle budgets, post-process cost, overdraw, fill rate

### physics cost / timestep cost (simulation budget)
**Meaning:** Time spent stepping physics and collision, including broadphase pairs and solver iterations.
**Usage:** "Physics cost spikes with the debris pile; cap contacts per body."
**Related:** solver iterations, contact limits, fixed timestep, broadphase

### AI tick cost (agent update budgets)
**Meaning:** Time spent updating agent perception, decisions, and steering, scaled by distance LOD and staggered ticks.
**Usage:** "AI tick cost at 200 agents forced staggered perception updates."
**Related:** staggered updates, LOD ticks, perception budgets

### animation update cost (pose evaluation budget)
**Meaning:** Time evaluating animation graphs and skinning, reduced by LOD update rates and pose caching.
**Usage:** "Animation update cost dropped with distance-based tick rates on the crowd."
**Related:** pose culling, LOD updates, skinning cost, graph evaluation

### audio CPU cost (mixer and voice CPU)
**Meaning:** CPU spent mixing voices, running DSP effects, and spatializing, which spikes with voice count and effect chains.
**Usage:** "Audio CPU spiked with 60 simultaneous voices; virtualize the inaudible tail."
**Related:** voice budgeting, DSP cost, mixing load

### asset import / cooking cost (build pipeline cost)
**Meaning:** Time to process and package assets (textures, meshes, shaders) into shipping formats during builds.
**Usage:** "Cooking cost is 40 minutes after the texture pass change; incremental cooks saved us."
**Related:** build time, incremental builds, asset pipeline, CI time

### incremental build / hot reload iteration cost (iteration time)
**Meaning:** How fast a change reaches a running build (shader hot reload, blueprint edits, asset swap) without restart.
**Usage:** "Hot reload iteration cost is seconds; full rebuilds are the dev-loop killer."
**Related:** live coding, shader recompilation, editor iteration, cook times

### frame hitch from asset loading (loading stall / synchronous load)
**Meaning:** A visible freeze when an asset loads synchronously on the main thread instead of streaming asynchronously.
**Usage:** "Frame hitch opening the inventory; shields were loading synchronously."
**Related:** async loading, streaming, hitch, preload

### memory fragmentation (heap fragmentation)
**Meaning:** Scattered free holes in the heap that prevent large allocations despite enough total free memory.
**Usage:** "Fragmentation blocked the world-partition load; pool sizes by category instead."
**Related:** allocation strategy, pooling, arena allocators, memory budgets

### arena / linear allocator (bump allocator)
**Meaning:** Allocation by bumping a pointer in a preallocated block, freed wholesale per frame or per level.
**Usage:** "Arena allocator for frame temp data; zero fragmenting frees."
**Related:** memory fragmentation, scratch memory, stack allocators

### loading screen optimization (preload vs stream-in)
**Meaning:** Balancing upfront preload time against streamed pop-in so players wait less and see fewer assets late.
**Usage:** "Loading screen shrank when navmesh tiles streamed instead of preloading."
**Related:** streaming, preload, hitch, first-frame latency

### hierarchical instanced meshes (HISM)
**Meaning:** Instanced meshes grouped into a spatial tree so whole clusters of instances can be culled and given a LOD together, used for foliage and repeated props.
**Usage:** "Put the fence posts in a HISM; as separate actors they cost 4,000 draw calls."
**Related:** GPU instancing, occlusion culling, HLOD

### octahedral impostor
**Meaning:** An impostor that stores many views of an object captured over an octahedron-mapped hemisphere or sphere, picking and blending the nearest views by camera angle.
**Usage:** "Octahedral impostors hold up from any angle, so the trees still look right from the helicopter."
**Related:** impostor sprites, billboarding, octahedral probe encoding

### runtime virtual texturing (RVT)
**Meaning:** A virtual texture filled on the GPU at runtime by rendering materials into pages, used to cache expensive terrain blends and let meshes sample the terrain under them.
**Usage:** "Bake the layered terrain into RVT; the rocks then blend into it by reading the same texture."
**Related:** virtual texturing, terrain blending, landscape layers

### PSO precaching (pipeline warm-up)
**Meaning:** Compiling pipeline state objects before they are needed, from a recorded cache or by predicting them from loaded assets, to avoid compile hitches in play.
**Usage:** "The first explosion hitches for 60 ms; add its materials to PSO precaching during the loading screen."
**Related:** PSO cache, shader compile hitch, shader cache
