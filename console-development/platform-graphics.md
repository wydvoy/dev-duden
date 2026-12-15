# Platform Graphics

### graphics API (platform graphics API)
**Meaning:** The GPU programming interface supplied by the console platform, often vendor-specific or an exposed subset of a cross-platform API. It defines command recording, memory layout and resource types no PC API fully matches.
**Usage:** "The platform graphics API rejects our PC habit of creating textures at runtime without budgeting."
**Related:** GPU bytecode, command buffer, shader model, fixed memory pools

### GPU bytecode (GPU ISA)
**Meaning:** The compiled machine language a console GPU executes, produced by the platform shader compiler. Games ship bytecode for the target, not portable source.
**Usage:** "The GPU bytecode differs from the desktop one, so shader bugs rarely cross cleanly."
**Related:** shader compiler, shader model, driver, graphics API

### shader model (platform shader model)
**Meaning:** The platform's defined capabilities and language version for GPU programs, including register counts and special operations. It is stricter than desktop shader models.
**Usage:** "Our shader exceeds the platform shader model's temporary registers, so split the pass."
**Related:** GPU bytecode, shader compiler, graphics API, GPU registers

### shader compiler target (GPU target)
**Meaning:** The specific GPU architecture the shader compiler outputs for, tied to console hardware revisions. Bytecode for one target does not run on another.
**Usage:** "Rebuild shader bytecode for the new GPU target before profiling again."
**Related:** GPU bytecode, toolchain pairing, silicon revision, shader compiler

### command buffer (command list, command stream)
**Meaning:** A recorded list of GPU draw and dispatch commands submitted to the console GPU. Console APIs often require explicit, aligned command buffers with strict lifetime rules.
**Usage:** "Allocate command buffers from the GPU's own pool, not general memory."
**Related:** graphics API, command submission, deferred rendering, GPU memory

### command submission (GPU submit)
**Meaning:** Handing a recorded command buffer to the GPU for execution, synchronised with fences or events. Submission ordering and synchronization differ from desktop driver behaviour.
**Usage:** "Submit the UI pass on its own command buffer or it stalls behind the terrain frame."
**Related:** command buffer, fences, GPU timing, frame pacing

### fence (GPU fence, synchronization primitive)
**Meaning:** A signal object marking GPU completion that CPU code waits on or polls. Console fences can have different signaling latency and threading rules than PC.
**Usage:** "Wait on the fence only on the present thread, never inside a render callback."
**Related:** command submission, GPU timing, synchronization, frame pacing

### event (GPU event)
**Meaning:** A GPU-side marker usable for timing, CPU signaling or dependency ordering between commands. Events are platform primitives with specific creation and wait semantics.
**Usage:** "Use a GPU event to time the shadow pass without stalling the pipeline."
**Related:** fences, GPU timing, command buffer, profiler

### render target (render target, colour buffer)
**Meaning:** A GPU image buffer used for drawing, with platform-defined formats, alignments and memory types. Console render targets often must come from a dedicated allocator.
**Usage:** "Render targets must come from the platform memory pool or the swap fails."
**Related:** GPU memory, memory pools, graphics API, framebuffers

### framebuffer (swap chain, back buffer)
**Meaning:** The display-facing buffers a game presents into, governed by platform display rules and modes. Framebuffer creation and presentation differ from desktop swap chains.
**Usage:** "The framebuffer rejects our desktop-style presentation timing; use the platform queue."
**Related:** display output, present, graphics API, vsync

### present (present frame, queue present)
**Meaning:** Displaying a rendered frame on the console output, subject to platform queue and scheduling rules. Presentation can block on vsync or queue depth.
**Usage:** "Present through the system queue, not a custom presentation path."
**Related:** framebuffer, vsync, display output, frame pacing

### vsync (vertical synchronization)
**Meaning:** The platform display cadence that presentation must honour, often tied to console output modes. Console vsync is more rigid than adaptive desktop options.
**Usage:** "Lock to vsync on the console; tearing is a certification failure."
**Related:** present, display output, frame pacing, certification

### display mode (resolution and refresh)
**Meaning:** The console's supported picture modes, such as fixed resolutions, refresh rates and HDR combinations. Games must select and adapt modes legally.
**Usage:** "The display mode query returns the active output before we choose UI scale."
**Related:** display output, safe area, HDR, television

### display output (AV output, video output)
**Meaning:** The video signal and modes a console can produce, including resolution, refresh, colour and HDR. PC porters assume modes exist that consoles constrain.
**Usage:** "Do not assume 2160p; query display output and fall back to the safe maximum."
**Related:** display mode, safe area, HDR, television

### safe area (title-safe area, overscan area)
**Meaning:** The central display region guaranteed visible after television overscan, used for critical text and prompts. Console UI design must fit inside it.
**Usage:** "Keep button prompts inside the safe area or certification will flag them."
**Related:** display output, overscan, certification, UI layout

### overscan (picture cropping)
**Meaning:** Television cropping of image edges historically and still a safe-area concern. Games must not rely on full-frame visibility on all displays.
**Usage:** "Account for overscan by shrinking the HUD inward from the screen edges."
**Related:** safe area, display output, certification, television

### HDR (High Dynamic Range)
**Meaning:** Wide-colour, high-contrast output supported on console platforms with defined metadata and mapping rules. HDR requires platform-specific colour pipeline handling.
**Usage:** "HDR output needs the platform metadata format, not the PC desktop tone mapping path."
**Related:** display output, colour space, tone mapping, certification

### colour space (colour profile)
**Meaning:** The colour encoding a display expects, such as specific gamut and transfer functions, governed by platform rules. Console HDR and SDR paths differ from PC defaults.
**Usage:** "Query the colour space before building the post-process LUT."
**Related:** HDR, display output, tone mapping, graphics API

### GPU memory pools (dedicated GPU memory)
**Meaning:** Console APIs require GPU resources allocated from platform-managed pools, not arbitrary host memory. Pool sizes, alignments and lifetimes are enforced.
**Usage:** "Every render target must live in the platform GPU pool, not our engine allocator."
**Related:** graphics API, memory pools, fixed budgets, texture upload

### memory alignment (GPU alignment rules)
**Meaning:** Platform-required address boundaries for GPU buffers, textures and command structures. Misaligned resources fail on consoles where desktop drivers tolerate them.
**Usage:** "Respect the alignment rule or the texture upload faults on retail hardware."
**Related:** GPU memory pools, hardware constraints, graphics API, driver

### texture compression format (platform texture format)
**Meaning:** Compressed texture formats supported by the console GPU, often vendor-specific block formats. Games must choose formats the platform supports and cook accordingly.
**Usage:** "The platform texture format must be selected during cooking, not at runtime."
**Related:** asset compiler, GPU memory, texture upload, graphics API

### texture upload (texture initialisation)
**Meaning:** Moving source texture data into GPU-visible memory, often asynchronous and budget-limited on consoles. Upload paths must respect pool alignment and streaming rules.
**Usage:** "Batch texture uploads; individual uploads stall the GPU during loading."
**Related:** GPU memory pools, streaming, asynchronous operations, load performance

### asynchronous texture upload
**Meaning:** Background copying of texture data to the GPU without blocking the CPU. Console upload queues are finite and monitored, so flooding them stalls frames.
**Usage:** "Throttle asynchronous texture upload or the platform queue overflows during streaming."
**Related:** texture upload, GPU timing, streaming, frame pacing

### GPU timing (GPU timestamps)
**Meaning:** Measuring GPU execution time using platform events or timestamp queries. Console timing has different resolution and synchronization rules than PC.
**Usage:** "Read GPU timing from the platform query, not from wall-clock wrapping the submit."
**Related:** GPU events, fences, profiling tools, frame pacing

### GPU profiling (GPU capture, graphics capture)
**Meaning:** Platform tools capturing frame-by-frame GPU command and timing information. Captures are essential for finding console-specific passes and stalls.
**Usage:** "Take a GPU capture on the kit; the PC profiler hides the memory copy stall."
**Related:** profiling tools, GPU timing, command buffer, platform SDK

### command buffer capture (renderdoc-style capture)
**Meaning:** A recorded record of commands for offline analysis in host tools, where the platform API is mirrored. Captures must be taken from the target, not the host build.
**Usage:** "Capture the command buffer on the devkit and open it in the host analyser."
**Related:** GPU profiling, command buffer, profiling tools, devkit

### deferred rendering (tiler, tile-based GPU)
**Meaning:** Some console GPUs use tiler architectures where tile-based rendering changes best practices. PC-style deferred pipelines can thrash tiler memory.
**Usage:** "On the tiler GPU, avoid full-screen deferred passes that spill tile memory."
**Related:** GPU architecture, mobile-style GPU, performance, graphics API

### GPU architecture (vendor GPU design)
**Meaning:** The fundamental design of the console GPU, such as unified shaders, tiling or fixed-function blocks. Porting PC renderers means understanding the architecture, not just the API.
**Usage:** "The GPU architecture explains why our compute-heavy pass loses to a simpler raster path."
**Related:** graphics API, shader model, performance profiling, silicon revision

### shader registers (shader model registers)
**Meaning:** Finite register spaces defined by the platform shader model, limiting live values and temporaries. Exceeding registers causes spills that tank performance.
**Usage:** "The shader spills because shader registers are exhausted; split the computation."
**Related:** shader model, GPU bytecode, shader compiler, performance

### shader compilation (shader generation, shader build)
**Meaning:** Producing GPU bytecode from shader source, either offline at build time or online on device. Console shader compilation timing affects first-frame and hitch behaviour.
**Usage:** "Precompile shader bytecode at packaging; online shader compilation causes first-frame stalls."
**Related:** shader compiler, first-frame failure, shader cache, boot time

### shader cache (shader precompilation)
**Meaning:** Stored compiled shader bytecode shipped with the package to avoid runtime compilation. Console shader caches must match the exact GPU target and driver version.
**Usage:** "Ship a shader cache or every shader compiles live on first launch."
**Related:** shader compilation, first-frame failure, boot time, package contents

### pipeline state (graphics pipeline state)
**Meaning:** The configured set of states for a GPU pipeline, such as blends, depth and shaders. Console pipelines are often created once and reused, unlike desktop dynamic state.
**Usage:** "Create pipeline state at boot; creating it per draw kills performance on console."
**Related:** graphics API, shader model, command buffer, performance

### pipeline cache (pipeline state cache)
**Meaning:** Cached pipeline state objects shipped to avoid expensive runtime pipeline creation. Console pipeline compilation can stall frames on first use.
**Usage:** "Load the pipeline cache before the first gameplay frame, not lazily."
**Related:** pipeline state, shader cache, first-frame failure, boot time

### GPU timing query (timestamp query)
**Meaning:** GPU-side timing objects used to measure pass durations without CPU blocking. Platform rules govern query creation, resolution and synchronization.
**Usage:** "Use timestamp queries around the post pass instead of CPU timing around the submit."
**Related:** GPU timing, GPU events, profiling tools, frame pacing

### draw call overhead (command overhead)
**Meaning:** The CPU cost of issuing GPU commands, which is often higher or more rigid on consoles. Excessive draw calls starve the GPU or stall command submission.
**Usage:** "Batch the draw calls; command overhead on console is much steeper than on PC."
**Related:** command buffer, command submission, performance, CPU budget

### command buffer reuse (frame command buffers)
**Meaning:** Reusing command buffers across frames with recorded fences, a common console discipline. Re-recording or leaking command buffers breaks synchronization.
**Usage:** "Reuse command buffers per frame, never allocate a new one per present."
**Related:** command buffer, fences, GPU memory pools, frame pacing

### GPU-resident memory (mapped GPU memory)
**Meaning:** Memory mapped for both CPU and GPU access with platform alignment and cache rules. PC code assumes uniform virtual memory; consoles expose mapping explicitly.
**Usage:** "Map the GPU-resident buffer with the platform flags, not generic host memory."
**Related:** GPU memory pools, memory alignment, cache coherence, graphics API

### cache flush (CPU cache flush)
**Meaning:** Explicitly flushing CPU caches so written data becomes visible to the GPU or DMA devices. Console platforms expose cache duties desktop drivers hide.
**Usage:** "Flush the cache after writing the index buffer or the GPU reads stale data."
**Related:** cache coherence, DMA, GPU memory pools, memory model

### cache invalidate (cache invalidation)
**Meaning:** Discarding stale cached data after GPU or DMA writes, ensuring CPU reads see fresh content. Consoles require it where PC hardware coheres automatically.
**Usage:** "Invalidate the cache after reading the async texture upload result."
**Related:** cache flush, DMA, asynchronous operations, GPU memory

### GPU resource lifecycle
**Meaning:** The strict creation, mapping, usage and destruction rules for GPU objects on consoles. Leaked or wrongly timed resources exhaust pools or stall submission.
**Usage:** "Free GPU resources immediately after the frame uses them, not at scene end."
**Related:** GPU memory pools, fences, command buffer, handle budget

### GPU memory pressure
**Meaning:** Exhaustion of GPU memory pools causing allocation failure or forced eviction. Console GPUs rarely oversubscribe; pressure must be engineered away.
**Usage:** "GPU memory pressure during streaming traces to per-frame allocation churn."
**Related:** GPU memory pools, streaming, physical memory budget, hardware budgets

### render resolution (internal resolution)
**Meaning:** The resolution at which a game renders before scaling to display output, constrained by GPU budgets. Console performance targets often force internal-resolution scaling.
**Usage:** "Render resolution drops dynamically when the GPU budget is exceeded on the base model."
**Related:** hardware budgets, display output, performance, dynamic resolution

### dynamic resolution (resolution scaling)
**Meaning:** Runtime adjustment of render resolution to maintain frame pacing under GPU load. Console implementations must respect platform display mode changes.
**Usage:** "Dynamic resolution helps the busy scenes but must not flicker between display modes."
**Related:** render resolution, frame pacing, hardware budgets, display output

### frame pacing (pacing, frame time consistency)
**Meaning:** The consistency of frame presentation times, which consoles demand as strictly as raw frame rate. Jitter fails certification even when average rate passes.
**Usage:** "Frame pacing is bad on console because the loading thread blocks the render thread."
**Related:** frame-rate, present, vsync, performance certification

### frame rate (FPS target)
**Meaning:** The rendering rate a console title must sustain, often 30 or 60, judged on worst scenes. Platform expectations are fixed, not adaptive as on PC.
**Usage:** "The frame rate target is 60 in gameplay, not in the menu, and it must hold."
**Related:** performance certification, frame pacing, hardware budgets, dynamic resolution

### GPU utilisation (GPU load)
**Meaning:** The fraction of GPU capacity consumed by a frame, measured with platform tools. High utilisation without visual complexity indicates wasted passes or bandwidth.
**Usage:** "GPU utilisation is 90 percent for a 2D menu; something is wrong in the post chain."
**Related:** profiling tools, GPU timing, performance, bandwidth

### bandwidth (memory bandwidth)
**Meaning:** The finite throughput between GPU, memory and storage on fixed console hardware. Bandwidth hogs such as large uncompressed textures fail on consoles.
**Usage:** "Compress the textures; we are bandwidth-bound, not compute-bound, on console."
**Related:** hardware budgets, texture compression, streaming, GPU memory

### memory bandwidth (bandwidth budget)
**Meaning:** The platform-defined maximum memory throughput for CPU, GPU and storage engines. Budgeting bandwidth is a console optimisation discipline absent on expandable PCs.
**Usage:** "Respect the bandwidth budget or streaming stalls the render loop."
**Related:** bandwidth, hardware budgets, streaming, texture compression

### performance counters (platform counters)
**Meaning:** Hardware counters exposed by the console for GPU and CPU measurement, such as occupancy or cache misses. Counters guide optimisation where PC counters are noisy.
**Usage:** "Check the platform counters for cache misses before guessing at shader cost."
**Related:** profiling tools, GPU timing, hardware budgets, optimisation

### GPU occupancy (occupancy, utilisation metrics)
**Meaning:** How much of the GPU's parallel capacity is usefully active, measured via platform counters. Low occupancy signals poor shader or dispatch design on fixed hardware.
**Usage:** "Occupancy is low in the compute pass; the dispatch size is wrong for the GPU."
**Related:** performance counters, shader model, hardware budgets, GPU profiling

### driver overhead (platform driver)
**Meaning:** The platform driver layer translating API calls to GPU hardware, with console-specific costs. Drivers are frozen per console, so overheads are stable but real.
**Usage:** "Driver overhead on console makes small draws far costlier than on PC."
**Related:** command overhead, GPU bytecode, graphics API, frame pacing

### fixed function (fixed-function hardware)
**Meaning:** Hardware blocks for scaling, blending or texture filtering still exposed on some console architectures. Legacy paths can outperform shaders for specific operations.
**Usage:** "Use the fixed-function blit for the UI upscale; shader blits cost more."
**Related:** GPU architecture, shader model, graphics API, performance

### compute shader (compute pass)
**Meaning:** General-purpose GPU compute support as defined by the platform shader model. Console compute differs from PC in register, memory and dispatch rules.
**Usage:** "The compute pass exceeds console limits, so move the reduction to CPU."
**Related:** shader model, GPU bytecode, performance counters, hardware budgets

### render pass (pass, GPU pass)
**Meaning:** A distinct GPU drawing operation within a frame, tracked separately by platform profilers. Pass boundaries matter because state changes and submissions cost differently.
**Usage:** "Split the lighting render pass; combining it with shadows breaks tile efficiency."
**Related:** command buffer, GPU profiling, tiler GPU, frame pacing

### tiler (tile-based rendering)
**Meaning:** A GPU design processing images in tiles, common in mobile-derived and some console architectures. Tiler GPUs reward different rendering patterns than PC tiled or immediate modes.
**Usage:** "On the tiler, keep geometry small and avoid full-screen deferred passes."
**Related:** GPU architecture, deferred rendering, performance, graphics API

### GPU power budget (thermal GPU limits)
**Meaning:** The power and thermal envelope constraining sustained GPU performance on fixed console hardware. Benchmarks on cool consoles overstate shipping performance.
**Usage:** "The GPU power budget throttles after ten minutes; the benchmark does not show it."
**Related:** thermal throttling, hardware budgets, performance certification, stress testing

### thermal throttling (GPU thermal limits)
**Meaning:** GPU clock reduction under sustained heat on a fixed console enclosure. Games must remain stable when throttled, not just at peak clocks.
**Usage:** "Test under thermal throttling; the GPU clocks drop and our frame budget assumes they do not."
**Related:** GPU power budget, hardware budgets, stress testing, performance

### GPU stress test (thermal stress)
**Meaning:** Deliberately loading the GPU to reveal thermal and stability limits before certification. Consoles throttle differently from open desktop cases.
**Usage:** "A GPU stress test on a retail kit shows throttling the devkit never hits."
**Related:** thermal throttling, certification, hardware budgets, stress testing

### HDR metadata (HDR signalling)
**Meaning:** Platform-required metadata describing HDR output format, colour primaries and mastering. Incorrect metadata causes wrong tone mapping on televisions.
**Usage:** "Send the HDR metadata the platform expects, not the desktop HDR format."
**Related:** HDR, display output, colour space, certification

### colour grading LUT (lookup table)
**Meaning:** Precomputed colour transforms applied in post-processing, stored and sampled under GPU constraints. Console LUT formats and filtering differ from PC pipelines.
**Usage:** "The colour grading LUT must fit the platform texture format and GPU pool."
**Related:** HDR, colour space, GPU memory pools, post-processing

### post-processing (post effects)
**Meaning:** Screen-space effects applied after the main render, constrained by console bandwidth and tiler behaviour. Full-screen passes can be disproportionately expensive.
**Usage:** "Post-processing costs too much bandwidth; merge the bloom and tonemap passes."
**Related:** bandwidth, tiler GPU, render pass, frame pacing

### anti-aliasing (AA, temporal AA)
**Meaning:** Edge-smoothing techniques supported by the platform, from fixed multisampling to temporal methods. Console choices are platform-defined, not PC-configurable.
**Usage:** "Use the platform anti-aliasing path; our PC temporal AA does not port cleanly."
**Related:** graphics API, render resolution, display output, performance

### multisampling (MSAA)
**Meaning:** Hardware multisample anti-aliasing, with sample counts and memory costs defined by console GPUs. MSAA memory use counts against fixed budgets.
**Usage:** "Four-sample MSAA costs more GPU memory than the budget allows; drop to two."
**Related:** anti-aliasing, GPU memory pools, hardware budgets, render targets

### render target format (surface format)
**Meaning:** Supported pixel formats for render targets and textures, dictated by the console GPU. Unsupported formats fail or force expensive conversion.
**Usage:** "Switch to a supported render target format or the swap fails at creation."
**Related:** GPU memory, texture compression format, graphics API, memory pools

### depth buffer (depth-stencil buffer)
**Meaning:** The depth and stencil storage format and allocation rules defined by the platform. Depth-stencil formats have platform-specific supported combinations.
**Usage:** "The depth buffer format must match the platform's supported depth-stencil combination."
**Related:** render target format, GPU memory, graphics API, memory pools

### stencil (stencil buffer)
**Meaning:** Stencil testing support and memory layout governed by the platform GPU and render target formats. Stencil use can affect tile efficiency on tiler GPUs.
**Usage:** "Stencil on the tiler GPU forces an extra tile resolve; measure before using it."
**Related:** render target format, tiler GPU, graphics API, performance

### GPU initialisation (GPU boot, device creation)
**Meaning:** Creating the platform graphics device and queues under strict boot-time rules. Failure here produces the black screen failure certification case.
**Usage:** "GPU initialisation must finish before the first present or certification fails."
**Related:** first-frame failure, black screen failure, boot time, graphics API

### graphics device (platform device)
**Meaning:** The central graphics object representing the console GPU to API calls. Device creation is entitlement-checked and tied to the title process.
**Usage:** "Create the graphics device once at boot and never recreate it mid-game."
**Related:** GPU initialisation, graphics API, command buffer, fences

### queue (graphics queue, submit queue)
**Meaning:** The platform-defined command submission queue ordering GPU work. Queues have platform-specific types and priorities.
**Usage:** "Submit render commands to the platform queue, not a private driver queue."
**Related:** command submission, command buffer, fences, present

### GPU synchronization (fence/event synchronization)
**Meaning:** Ordering CPU and GPU work using platform fences and events. Synchronization bugs manifest as random crashes or black frames on consoles.
**Usage:** "GPU synchronization fails when we wait on a fence from the wrong thread."
**Related:** fences, events, command submission, thread model

### GPU crash (GPU hang, TDR)
**Meaning:** The console OS detecting an unresponsive or hung GPU and resetting or failing the title. GPU hangs are severe certification defects.
**Usage:** "The GPU hang was caused by a shader that loops forever on the tiler."
**Related:** hang detection, GPU timing, certification, shader model

### display refresh rate (refresh rate)
**Meaning:** The fixed or limited refresh modes a console output supports, unlike adaptive desktop displays. Games must lock pacing to supported modes.
**Usage:** "Query the display refresh rate before choosing the frame-rate cap."
**Related:** display mode, vsync, frame pacing, present

### display mode switching (resolution change)
**Meaning:** Runtime changes to display mode by the system OS or user settings, which titles must handle. PC code rarely anticipates mid-session resolution changes.
**Usage:** "Handle display mode switching by rebuilding render targets and UI scale."
**Related:** display output, render resolution, suspend/resume, certification

### television overscan (TV safe area)
**Meaning:** Legacy television cropping still governing safe-area design on modern displays. Certification checks text placement against safe-area rules.
**Usage:** "The television overscan means our subtitle line is cut on older TVs."
**Related:** safe area, display output, certification, UI layout

### HDR certification
**Meaning:** Platform checks that HDR output, metadata and tone mapping behave correctly on reference displays. HDR failures fail submission on HDR-capable platforms.
**Usage:** "HDR certification failed our build because metadata did not match the reference display."
**Related:** HDR, certification, display output, colour space

### GPU bandwidth compression (compression, bandwidth optimisation)
**Meaning:** Use of platform-supported compression for textures and buffers to reduce bandwidth and memory pressure. Console optimisation often hinges on compression choices.
**Usage:** "Enable GPU bandwidth compression on the texture stream; uncompressed streaming stalls loading."
**Related:** texture compression format, bandwidth, GPU memory pools, streaming
