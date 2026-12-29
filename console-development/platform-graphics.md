# Platform Graphics

### graphics API (platform graphics API)
**Meaning:** The GPU programming interface supplied by the console platform, often vendor-specific or an exposed subset of a cross-platform API. It defines command recording, memory layout and resource types no PC API fully matches.
**Usage:** "The platform graphics API rejects our PC habit of creating textures at runtime without budgeting."
**Related:** GPU bytecode, command buffer, shader model, fixed memory pools
**Plain:** The set of commands a console provides for telling its graphics chip what to draw. It sets its own rules for preparing work, laying out memory and kinds of resources, which no PC version fully matches.
**Simple:** Ordering at a restaurant abroad: the menu has its own dishes and rules, so your usual order from home doesn't work.

### GPU bytecode (GPU ISA)
**Meaning:** The compiled machine language a console GPU executes, produced by the platform shader compiler. Games ship bytecode for the target, not portable source.
**Usage:** "The GPU bytecode differs from the desktop one, so shader bugs rarely cross cleanly."
**Related:** shader compiler, shader model, driver, graphics API
**Plain:** The low-level instructions a console's graphics chip actually runs, made by the console's own translator (compiler) from graphics programs. Games ship these finished instructions for that console, not the original code.
**Simple:** A recipe rewritten in one cook's private shorthand: that cook works from it instantly, but nobody else's kitchen can read it.

### shader model (platform shader model)
**Meaning:** The platform's defined capabilities and language version for GPU programs, including register counts and special operations. It is stricter than desktop shader models.
**Usage:** "Our shader exceeds the platform shader model's temporary registers, so split the pass."
**Related:** GPU bytecode, shader compiler, graphics API, GPU registers
**Plain:** The console's rulebook for small graphics programs (shaders): which language version they use, how much quick scratch space they get, and which special operations exist. It is stricter than on PCs.
**Simple:** A board game's rulebook says each player holds five cards. A move borrowed from another game, needing seven cards, simply isn't allowed.

### shader compiler target (GPU target)
**Meaning:** The specific GPU architecture the shader compiler outputs for, tied to console hardware revisions. Bytecode for one target does not run on another.
**Usage:** "Rebuild shader bytecode for the new GPU target before profiling again."
**Related:** GPU bytecode, toolchain pairing, silicon revision, shader compiler
**Plain:** The exact graphics chip design that graphics programs are translated for, tied to a console hardware version. Instructions built for one design won't run on another.
**Simple:** A key cut for your front door won't open the back door, even though both keys look alike.

### command buffer (command list, command stream)
**Meaning:** A recorded list of GPU draw and dispatch commands submitted to the console GPU. Console APIs often require explicit, aligned command buffers with strict lifetime rules.
**Usage:** "Allocate command buffers from the GPU's own pool, not general memory."
**Related:** graphics API, command submission, deferred rendering, GPU memory
**Plain:** A list of drawing and calculation jobs that the game writes down, then hands to the console's graphics chip. Consoles often have strict rules for where these lists live and how long they last.
**Simple:** A waiter writes the whole table's order on one slip, then hands it to the kitchen to cook.

### command submission (GPU submit)
**Meaning:** Handing a recorded command buffer to the GPU for execution, synchronised with fences or events. Submission ordering and synchronization differ from desktop driver behaviour.
**Usage:** "Submit the UI pass on its own command buffer or it stalls behind the terrain frame."
**Related:** command buffer, fences, GPU timing, frame pacing
**Plain:** Handing a finished list of graphics jobs to the graphics chip to carry out, with signals marking when work is done. On consoles, the order and timing rules differ from PCs.
**Simple:** A waiter clips order slips to the kitchen rail. They're cooked in order, so a quick dessert waits behind a big roast.

### fence (GPU fence, synchronization primitive)
**Meaning:** A signal object marking GPU completion that CPU code waits on or polls. Console fences can have different signaling latency and threading rules than PC.
**Usage:** "Wait on the fence only on the present thread, never inside a render callback."
**Related:** command submission, GPU timing, synchronization, frame pacing
**Plain:** A signal the graphics chip flips when it finishes some work, which code on the main processor waits for or checks. Consoles have different timing and threading rules for it than PCs.
**Simple:** A laundromat light turns green when the dryer finishes. You wait for it before pulling out your clothes.

### event (GPU event)
**Meaning:** A GPU-side marker usable for timing, CPU signaling or dependency ordering between commands. Events are platform primitives with specific creation and wait semantics.
**Usage:** "Use a GPU event to time the shadow pass without stalling the pipeline."
**Related:** fences, GPU timing, command buffer, profiler
**Plain:** A marker placed among graphics jobs that can record timing, alert the main chip, or make one job wait for another. Each console sets its own rules for creating and waiting on them.
**Simple:** A relay runner can't start until a teammate taps their hand. The tap signals the last leg is done.

### render target (render target, colour buffer)
**Meaning:** A GPU image buffer used for drawing, with platform-defined formats, alignments and memory types. Console render targets often must come from a dedicated allocator.
**Usage:** "Render targets must come from the platform memory pool or the swap fails."
**Related:** GPU memory, memory pools, graphics API, framebuffers
**Plain:** An image in graphics memory that the graphics chip draws into. The console sets its allowed formats and layout, and these images often must come from a special memory area.
**Simple:** A painter must use canvases from the gallery's own supply closet. A canvas brought from home gets turned away at the door.

### framebuffer (swap chain, back buffer)
**Meaning:** The display-facing buffers a game presents into, governed by platform display rules and modes. Framebuffer creation and presentation differ from desktop swap chains.
**Usage:** "The framebuffer rejects our desktop-style presentation timing; use the platform queue."
**Related:** display output, present, graphics API, vsync
**Plain:** The images a game hands to the screen, usually one showing while the next is being drawn. The console's display rules govern how they are made and shown, differently from PCs.
**Simple:** A flipbook artist draws the next page while you look at the current one, then flips it into view.

### present (present frame, queue present)
**Meaning:** Displaying a rendered frame on the console output, subject to platform queue and scheduling rules. Presentation can block on vsync or queue depth.
**Usage:** "Present through the system queue, not a custom presentation path."
**Related:** framebuffer, vsync, display output, frame pacing
**Plain:** Sending a finished frame to the screen. The console's display line decides when it appears, and the game may have to wait for the screen's next refresh or a free spot in line.
**Simple:** A slideshow clicker only advances when the projector is ready. Pressing early just waits for the next slide change.

### vsync (vertical synchronization)
**Meaning:** The platform display cadence that presentation must honour, often tied to console output modes. Console vsync is more rigid than adaptive desktop options.
**Usage:** "Lock to vsync on the console; tearing is a certification failure."
**Related:** present, display output, frame pacing, certification
**Plain:** The screen's steady refresh rhythm, which each new frame must line up with. On consoles this rhythm is set by the output mode and is less flexible than on PCs.
**Simple:** A flipbook page changed mid-glance shows halves of two pictures, so the page only turns during the reader's blink.

### display mode (resolution and refresh)
**Meaning:** The console's supported picture modes, such as fixed resolutions, refresh rates and HDR combinations. Games must select and adapt modes legally.
**Usage:** "The display mode query returns the active output before we choose UI scale."
**Related:** display output, safe area, HDR, television
**Plain:** The picture settings a console supports, such as screen sharpness, refresh speed and HDR combinations. Games must pick one of the allowed settings and adjust to it.
**Simple:** A TV offers a short list of picture settings. The game checks which one is on before deciding how big to draw its menus.

### display output (AV output, video output)
**Meaning:** The video signal and modes a console can produce, including resolution, refresh, colour and HDR. PC porters assume modes exist that consoles constrain.
**Usage:** "Do not assume 2160p; query display output and fall back to the safe maximum."
**Related:** display mode, safe area, HDR, television
**Plain:** The video signal a console can send to a screen, including sharpness, refresh speed, color and HDR. Developers coming from PCs often expect options the console doesn't offer.
**Simple:** Before printing, you check which paper sizes the printer accepts instead of assuming it takes posters.

### overscan (picture cropping)
**Meaning:** Television cropping of image edges historically and still a safe-area concern. Games must not rely on full-frame visibility on all displays.
**Usage:** "Account for overscan by shrinking the HUD inward from the screen edges."
**Related:** safe area, display output, certification, television
**Plain:** Some TVs cut off the outer edges of the picture. Games keep important things like scores and menus inside a safe area so they stay visible on every screen.
**Simple:** A game puts the health bar right in the corner, and an older TV trims that corner, hiding it.

### HDR (High Dynamic Range)
**Meaning:** Wide-colour, high-contrast output supported on console platforms with defined metadata and mapping rules. HDR requires platform-specific colour pipeline handling.
**Usage:** "HDR output needs the platform metadata format, not the PC desktop tone mapping path."
**Related:** display output, colour space, tone mapping, certification
**Plain:** High Dynamic Range: picture output with brighter highlights, deeper darks and wider colors. Each console has its own rules for the extra information sent and how colors are converted.
**Simple:** A sunset scene shows a blazing sun and still-visible shadows under trees, instead of a white blob and black patches.

### colour space (colour profile)
**Meaning:** The colour encoding a display expects, such as specific gamut and transfer functions, governed by platform rules. Console HDR and SDR paths differ from PC defaults.
**Usage:** "Query the colour space before building the post-process LUT."
**Related:** HDR, display output, tone mapping, graphics API
**Plain:** The way a screen expects colors to be described, including which range of colors it shows and how brightness is encoded. Consoles set these rules, which differ from PC defaults.
**Simple:** A paint shop mixes from its own code card. Give them a code from another brand's card and you get the wrong shade.

### GPU memory pools (dedicated GPU memory)
**Meaning:** Console APIs require GPU resources allocated from platform-managed pools, not arbitrary host memory. Pool sizes, alignments and lifetimes are enforced.
**Usage:** "Every render target must live in the platform GPU pool, not our engine allocator."
**Related:** graphics API, memory pools, fixed budgets, texture upload
**Plain:** On consoles, graphics resources must be stored in memory areas the console manages, not just anywhere. The console enforces their sizes, placement and how long items stay.
**Simple:** A campground allows tents only in marked plots. Pitch one anywhere else and the ranger makes you move.

### memory alignment (GPU alignment rules)
**Meaning:** Platform-required address boundaries for GPU buffers, textures and command structures. Misaligned resources fail on consoles where desktop drivers tolerate them.
**Usage:** "Respect the alignment rule or the texture upload faults on retail hardware."
**Related:** GPU memory pools, hardware constraints, graphics API, driver
**Plain:** Consoles require graphics data to start at specific evenly spaced spots in memory. Data placed off those spots fails on a console, even where a PC would let it slide.
**Simple:** Eggs only sit safely in a carton's cups. Set one between two cups and it rolls off and cracks.

### texture compression format (platform texture format)
**Meaning:** Compressed texture formats supported by the console GPU, often vendor-specific block formats. Games must choose formats the platform supports and cook accordingly.
**Usage:** "The platform texture format must be selected during cooking, not at runtime."
**Related:** asset compiler, GPU memory, texture upload, graphics API
**Plain:** The ways a console's graphics chip can store images in a squeezed form, often specific to its maker. Games must use a supported format and convert their images to it ahead of time.
**Simple:** A music player only plays certain file types, so you convert your songs before copying them over.

### texture upload (texture initialisation)
**Meaning:** Moving source texture data into GPU-visible memory, often asynchronous and budget-limited on consoles. Upload paths must respect pool alignment and streaming rules.
**Usage:** "Batch texture uploads; individual uploads stall the GPU during loading."
**Related:** GPU memory pools, streaming, asynchronous operations, load performance
**Plain:** Moving image data into memory the graphics chip can use. On consoles this often happens in the background, is limited in how much moves at once, and must follow memory placement rules.
**Simple:** Movers carry boxes into a new house by the truckload, setting each in its marked room, rather than making one trip per box.

### asynchronous texture upload
**Meaning:** Background copying of texture data to the GPU without blocking the CPU. Console upload queues are finite and monitored, so flooding them stalls frames.
**Usage:** "Throttle asynchronous texture upload or the platform queue overflows during streaming."
**Related:** texture upload, GPU timing, streaming, frame pacing
**Plain:** Copying images to the graphics chip in the background while the game keeps running. The console's copy line has limited room, so sending too much at once makes frames stall.
**Simple:** A dishwasher runs while you cook. Cram in too many pans and it jams, and dinner has to wait.

### GPU timing (GPU timestamps)
**Meaning:** Measuring GPU execution time using platform events or timestamp queries. Console timing has different resolution and synchronization rules than PC.
**Usage:** "Read GPU timing from the platform query, not from wall-clock wrapping the submit."
**Related:** GPU events, fences, profiling tools, frame pacing
**Plain:** Measuring how long the graphics chip takes on its work, using time marks it records itself. Consoles have their own rules for how precise these times are and when they can be read.
**Simple:** A swimmer's touch pad stops the clock the instant they reach the wall, instead of a coach guessing from the stands.

### GPU profiling (GPU capture, graphics capture)
**Meaning:** Platform tools capturing frame-by-frame GPU command and timing information. Captures are essential for finding console-specific passes and stalls.
**Usage:** "Take a GPU capture on the kit; the PC profiler hides the memory copy stall."
**Related:** profiling tools, GPU timing, command buffer, platform SDK
**Plain:** Console tools that record what the graphics chip does each frame and how long each step takes. These recordings reveal slow spots specific to the console.
**Simple:** A coach films one play and watches it frame by frame, spotting the exact moment a player hesitated.

### command buffer capture (renderdoc-style capture)
**Meaning:** A recorded record of commands for offline analysis in host tools, where the platform API is mirrored. Captures must be taken from the target, not the host build.
**Usage:** "Capture the command buffer on the devkit and open it in the host analyser."
**Related:** GPU profiling, command buffer, profiling tools, devkit
**Plain:** Recording the list of graphics jobs a console runs, then studying it later on a computer with tools that understand the console's commands. The recording must come from the console itself.
**Simple:** You record a match on the console, then replay it on your laptop to study every move.

### deferred rendering (tiler, tile-based GPU)
**Meaning:** Some console GPUs use tiler architectures where tile-based rendering changes best practices. PC-style deferred pipelines can thrash tiler memory.
**Usage:** "On the tiler GPU, avoid full-screen deferred passes that spill tile memory."
**Related:** GPU architecture, mobile-style GPU, performance, graphics API
**Plain:** Some console graphics chips draw the screen in small tiles using a little fast memory. PC-style drawing methods that make many full-screen passes can overflow that memory and slow everything.
**Simple:** A painter works on one small square of a mural at a time. Asking for the whole wall again and again forces constant ladder moves.

### GPU architecture (vendor GPU design)
**Meaning:** The fundamental design of the console GPU, such as unified shaders, tiling or fixed-function blocks. Porting PC renderers means understanding the architecture, not just the API.
**Usage:** "The GPU architecture explains why our compute-heavy pass loses to a simpler raster path."
**Related:** graphics API, shader model, performance profiling, silicon revision
**Plain:** The basic design of a console's graphics chip, such as how its drawing units are arranged. Moving a PC game over means understanding this design, not just the commands.
**Simple:** Two cars share the same pedals, but one handles snow very differently. Driving well means knowing how each is built underneath.

### shader registers (shader model registers)
**Meaning:** Finite register spaces defined by the platform shader model, limiting live values and temporaries. Exceeding registers causes spills that tank performance.
**Usage:** "The shader spills because shader registers are exhausted; split the computation."
**Related:** shader model, GPU bytecode, shader compiler, performance
**Plain:** The small, fast slots a graphics program uses to hold values while working. The console limits how many exist; running out pushes values into slower memory and hurts speed.
**Simple:** You add numbers on your fingers. When you need more than ten, you scribble on paper, and everything slows down.

### shader compilation (shader generation, shader build)
**Meaning:** Producing GPU bytecode from shader source, either offline at build time or online on device. Console shader compilation timing affects first-frame and hitch behaviour.
**Usage:** "Precompile shader bytecode at packaging; online shader compilation causes first-frame stalls."
**Related:** shader compiler, first-frame failure, shader cache, boot time
**Plain:** Turning graphics program code into instructions the graphics chip runs. This happens ahead of time or on the console itself, and its timing affects pauses in the first frames.
**Simple:** A cookbook translated before the party lets cooking flow. Translating each recipe as guests arrive makes them wait.

### shader cache (shader precompilation)
**Meaning:** Stored compiled shader bytecode shipped with the package to avoid runtime compilation. Console shader caches must match the exact GPU target and driver version.
**Usage:** "Ship a shader cache or every shader compiles live on first launch."
**Related:** shader compilation, first-frame failure, boot time, package contents
**Plain:** Ready-made graphics instructions shipped with the game so they don't need building during play. They must match the exact console chip and system software version.
**Simple:** A café bakes muffins before opening, so the first customers don't wait for the oven.

### pipeline state (graphics pipeline state)
**Meaning:** The configured set of states for a GPU pipeline, such as blends, depth and shaders. Console pipelines are often created once and reused, unlike desktop dynamic state.
**Usage:** "Create pipeline state at boot; creating it per draw kills performance on console."
**Related:** graphics API, shader model, command buffer, performance
**Plain:** A bundle of drawing settings, like how colors blend, how depth is handled and which graphics programs run. On consoles these are usually made once and reused rather than changed constantly.
**Simple:** A photographer saves camera presets for portraits and landscapes, then picks one instead of turning every dial each shot.

### pipeline cache (pipeline state cache)
**Meaning:** Cached pipeline state objects shipped to avoid expensive runtime pipeline creation. Console pipeline compilation can stall frames on first use.
**Usage:** "Load the pipeline cache before the first gameplay frame, not lazily."
**Related:** pipeline state, shader cache, first-frame failure, boot time
**Plain:** Prepared bundles of drawing settings shipped with the game, so they don't have to be built during play. Building one the first time it's needed can freeze a frame.
**Simple:** Without a saved preset, the first dive into water freezes the game briefly while the splash gets set up.

### GPU timing query (timestamp query)
**Meaning:** GPU-side timing objects used to measure pass durations without CPU blocking. Platform rules govern query creation, resolution and synchronization.
**Usage:** "Use timestamp queries around the post pass instead of CPU timing around the submit."
**Related:** GPU timing, GPU events, profiling tools, frame pacing
**Plain:** Timing markers the graphics chip records around a piece of work, so its duration is measured without making the main chip stop and wait. Console rules govern how these are created and read.
**Simple:** A chip on a runner's shoe logs each lap automatically, so nobody has to stop the runner to check.

### draw call overhead (command overhead)
**Meaning:** The CPU cost of issuing GPU commands, which is often higher or more rigid on consoles. Excessive draw calls starve the GPU or stall command submission.
**Usage:** "Batch the draw calls; command overhead on console is much steeper than on PC."
**Related:** command buffer, command submission, performance, CPU budget
**Plain:** The main chip's work in sending each drawing command to the graphics chip, often higher on consoles. Too many commands leave the graphics chip waiting or jam the hand-off.
**Simple:** Mailing a hundred letters in separate trips wastes the afternoon; one bundled package takes a single trip.

### command buffer reuse (frame command buffers)
**Meaning:** Reusing command buffers across frames with recorded fences, a common console discipline. Re-recording or leaking command buffers breaks synchronization.
**Usage:** "Reuse command buffers per frame, never allocate a new one per present."
**Related:** command buffer, fences, GPU memory pools, frame pacing
**Plain:** A console game keeps a fixed set of command lists (instructions for the graphics chip) and reuses them each frame, waiting for a signal that the chip has finished with one before refilling it.
**Simple:** A restaurant has three order pads. A waiter only rewrites a pad after the kitchen hands it back finished.

### GPU-resident memory (mapped GPU memory)
**Meaning:** Memory mapped for both CPU and GPU access with platform alignment and cache rules. PC code assumes uniform virtual memory; consoles expose mapping explicitly.
**Usage:** "Map the GPU-resident buffer with the platform flags, not generic host memory."
**Related:** GPU memory pools, memory alignment, cache coherence, graphics API
**Plain:** Memory set up so both the main processor and the graphics chip can read and write it. On consoles, the game must request this sharing itself and follow the hardware's layout rules.
**Simple:** Two cooks share one fridge shelf. Each item must sit on its marked spot, or the other cook can't find it.

### cache flush (CPU cache flush)
**Meaning:** Explicitly flushing CPU caches so written data becomes visible to the GPU or DMA devices. Console platforms expose cache duties desktop drivers hide.
**Usage:** "Flush the cache after writing the index buffer or the GPU reads stale data."
**Related:** cache coherence, DMA, GPU memory pools, memory model
**Plain:** The main processor keeps recent writes in a small fast store (cache) first. A flush pushes them out to main memory so the graphics chip sees the new data, not old values.
**Simple:** You update the shopping list on a sticky note in your pocket. Until you copy it to the fridge, your roommate shops from the old list.

### cache invalidate (cache invalidation)
**Meaning:** Discarding stale cached data after GPU or DMA writes, ensuring CPU reads see fresh content. Consoles require it where PC hardware coheres automatically.
**Usage:** "Invalidate the cache after reading the async texture upload result."
**Related:** cache flush, DMA, asynchronous operations, GPU memory
**Plain:** After the graphics chip or another device writes new data to memory, the main processor throws away its saved quick copies (cache) so its next read fetches the fresh data.
**Simple:** A friend repainted the fence while you held an old photo. Toss the photo and look again, or you'll describe the wrong color.

### GPU resource lifecycle
**Meaning:** The strict creation, mapping, usage and destruction rules for GPU objects on consoles. Leaked or wrongly timed resources exhaust pools or stall submission.
**Usage:** "Free GPU resources immediately after the frame uses them, not at scene end."
**Related:** GPU memory pools, fences, command buffer, handle budget
**Plain:** The set rules a console game follows to create, use and destroy graphics objects at the right moments. Forgetting to free them or freeing them at the wrong time can run memory out or freeze drawing.
**Simple:** Borrowed library books must be returned on time. Keep too many and the library runs out; return one mid-read and you're stuck.

### GPU memory pressure
**Meaning:** Exhaustion of GPU memory pools causing allocation failure or forced eviction. Console GPUs rarely oversubscribe; pressure must be engineered away.
**Usage:** "GPU memory pressure during streaming traces to per-frame allocation churn."
**Related:** GPU memory pools, streaming, physical memory budget, hardware budgets
**Plain:** The situation where the graphics chip's memory is nearly full, so new requests fail or older data gets pushed out. On consoles, games must be designed to avoid reaching that point.
**Simple:** A suitcase is packed to the zipper. Adding a jacket means something else falls out, or the jacket just won't fit.

### render resolution (internal resolution)
**Meaning:** The resolution at which a game renders before scaling to display output, constrained by GPU budgets. Console performance targets often force internal-resolution scaling.
**Usage:** "Render resolution drops dynamically when the GPU budget is exceeded on the base model."
**Related:** hardware budgets, display output, performance, dynamic resolution
**Plain:** The picture size a game actually draws at, before stretching it to fit the screen. Consoles often lower it to keep the game running smoothly within what the graphics chip can handle.
**Simple:** A painter makes a small canvas, then projects it onto a big wall. The wall looks full, but the detail came from the small canvas.

### dynamic resolution (resolution scaling)
**Meaning:** Runtime adjustment of render resolution to maintain frame pacing under GPU load. Console implementations must respect platform display mode changes.
**Usage:** "Dynamic resolution helps the busy scenes but must not flicker between display modes."
**Related:** render resolution, frame pacing, hardware budgets, display output
**Plain:** The game changes how many pixels it draws while running, lowering the detail in busy moments so frames keep arriving smoothly. On consoles, this must still work with the screen settings the system allows.
**Simple:** During a huge explosion in a racing game, the image turns slightly softer for a moment, but the car never stutters.

### frame pacing (pacing, frame time consistency)
**Meaning:** The consistency of frame presentation times, which consoles demand as strictly as raw frame rate. Jitter fails certification even when average rate passes.
**Usage:** "Frame pacing is bad on console because the loading thread blocks the render thread."
**Related:** frame-rate, present, vsync, performance certification
**Plain:** How evenly new frames appear on screen over time. Consoles require steady spacing, so a game with a good average speed can still fail review if frames arrive unevenly.
**Simple:** A drummer plays sixty beats a minute but rushes some and drags others. The count is right, yet dancers keep stumbling.

### frame rate (FPS target)
**Meaning:** The rendering rate a console title must sustain, often 30 or 60, judged on worst scenes. Platform expectations are fixed, not adaptive as on PC.
**Usage:** "The frame rate target is 60 in gameplay, not in the menu, and it must hold."
**Related:** performance certification, frame pacing, hardware budgets, dynamic resolution
**Plain:** The number of pictures per second a console game must keep drawing, usually a fixed goal. The goal must hold even in the game's busiest scenes, not just on average.
**Simple:** A flipbook must show sixty pages every second, even on the page crowded with a hundred characters.

### GPU utilisation (GPU load)
**Meaning:** The fraction of GPU capacity consumed by a frame, measured with platform tools. High utilisation without visual complexity indicates wasted passes or bandwidth.
**Usage:** "GPU utilisation is 90 percent for a 2D menu; something is wrong in the post chain."
**Related:** profiling tools, GPU timing, performance, bandwidth
**Plain:** How much of the graphics chip's working capacity one frame uses, measured with the console's own tools. A high reading for a simple-looking scene suggests wasted drawing work.
**Simple:** A blender roars at full power just to stir a glass of water. Something inside is doing useless work.

### bandwidth (memory bandwidth)
**Meaning:** The finite throughput between GPU, memory and storage on fixed console hardware. Bandwidth hogs such as large uncompressed textures fail on consoles.
**Usage:** "Compress the textures; we are bandwidth-bound, not compute-bound, on console."
**Related:** hardware budgets, texture compression, streaming, GPU memory
**Plain:** The limited amount of data that can move each second between the graphics chip, memory and storage on fixed console hardware. Very large, uncompressed images can exceed it and slow the game.
**Simple:** One narrow hallway connects the kitchen and dining room. Carrying huge trays clogs it, and every other waiter has to wait.

### memory bandwidth (bandwidth budget)
**Meaning:** The platform-defined maximum memory throughput for CPU, GPU and storage engines. Budgeting bandwidth is a console optimisation discipline absent on expandable PCs.
**Usage:** "Respect the bandwidth budget or streaming stalls the render loop."
**Related:** bandwidth, hardware budgets, streaming, texture compression
**Plain:** The maximum amount of data the console allows to move through memory each second, shared by the main processor, graphics chip and storage. Developers plan how to split this limit, since console hardware can't be upgraded.
**Simple:** A family shares one shower's hot water. If one person takes a very long shower, the next person gets cold water.

### performance counters (platform counters)
**Meaning:** Hardware counters exposed by the console for GPU and CPU measurement, such as occupancy or cache misses. Counters guide optimisation where PC counters are noisy.
**Usage:** "Check the platform counters for cache misses before guessing at shader cost."
**Related:** profiling tools, GPU timing, hardware budgets, optimisation
**Plain:** Built-in counters in the console hardware that record what the processors are doing, such as how often needed data wasn't in the fast store (cache misses). Developers read them to find slow spots.
**Simple:** A car dashboard shows fuel use and engine temperature, so you check the gauges instead of guessing why the car is slow.

### GPU occupancy (occupancy, utilisation metrics)
**Meaning:** How much of the GPU's parallel capacity is usefully active, measured via platform counters. Low occupancy signals poor shader or dispatch design on fixed hardware.
**Usage:** "Occupancy is low in the compute pass; the dispatch size is wrong for the GPU."
**Related:** performance counters, shader model, hardware budgets, GPU profiling
**Plain:** How much of the graphics chip's many parallel workers are busy doing useful work, read from the console's counters. A low number suggests the work was split up or sent poorly.
**Simple:** A bakery has twenty ovens but only three are baking. The orders were split so badly that most ovens sit empty.

### driver overhead (platform driver)
**Meaning:** The platform driver layer translating API calls to GPU hardware, with console-specific costs. Drivers are frozen per console, so overheads are stable but real.
**Usage:** "Driver overhead on console makes small draws far costlier than on PC."
**Related:** command overhead, GPU bytecode, graphics API, frame pacing
**Plain:** The extra time spent by the driver (software that turns a game's drawing requests into hardware instructions). On a console the driver never changes, so this cost is predictable but still adds up.
**Simple:** Every letter you send goes through the same translator. Each one adds a little delay, so many tiny letters waste more time than one long letter.

### fixed function (fixed-function hardware)
**Meaning:** Hardware blocks for scaling, blending or texture filtering still exposed on some console architectures. Legacy paths can outperform shaders for specific operations.
**Usage:** "Use the fixed-function blit for the UI upscale; shader blits cost more."
**Related:** GPU architecture, shader model, graphics API, performance
**Plain:** Special-purpose circuits on some consoles that do one job, such as resizing or blending images. For that one job, they can be faster than running a general program on the graphics chip.
**Simple:** A can opener opens cans faster than a pocket knife, even though the knife can do many more things.

### compute shader (compute pass)
**Meaning:** General-purpose GPU compute support as defined by the platform shader model. Console compute differs from PC in register, memory and dispatch rules.
**Usage:** "The compute pass exceeds console limits, so move the reduction to CPU."
**Related:** shader model, GPU bytecode, performance counters, hardware budgets
**Plain:** A small program that uses the graphics chip for general calculations instead of drawing. On consoles, the rules for memory, workload size and other limits differ from those on PCs.
**Simple:** Instead of painting, a team of painters uses their many brushes to count beads quickly, each counting one small pile.

### render pass (pass, GPU pass)
**Meaning:** A distinct GPU drawing operation within a frame, tracked separately by platform profilers. Pass boundaries matter because state changes and submissions cost differently.
**Usage:** "Split the lighting render pass; combining it with shadows breaks tile efficiency."
**Related:** command buffer, GPU profiling, tiler GPU, frame pacing
**Plain:** One separate stage of drawing inside a frame, such as shadows or lighting, which profiling tools (speed-measuring tools) track individually. Where one stage ends and the next begins affects speed.
**Simple:** A car wash has separate stations: soap, rinse, dry. Moving cars between stations takes time, so how you group stations matters.

### tiler (tile-based rendering)
**Meaning:** A GPU design processing images in tiles, common in mobile-derived and some console architectures. Tiler GPUs reward different rendering patterns than PC tiled or immediate modes.
**Usage:** "On the tiler, keep geometry small and avoid full-screen deferred passes."
**Related:** GPU architecture, deferred rendering, performance, graphics API
**Plain:** A graphics chip that draws the screen in small squares (tiles), one at a time, instead of all at once. Drawing methods that are fast on PCs can be slow on these chips.
**Simple:** Painting a mural square by square, you finish each square fully before moving on, so huge brushstrokes across the whole wall work poorly.

### GPU power budget (thermal GPU limits)
**Meaning:** The power and thermal envelope constraining sustained GPU performance on fixed console hardware. Benchmarks on cool consoles overstate shipping performance.
**Usage:** "The GPU power budget throttles after ten minutes; the benchmark does not show it."
**Related:** thermal throttling, hardware budgets, performance certification, stress testing
**Plain:** The limit on how much power and heat a console's graphics chip can use over time. A cool console tested briefly can look faster than one running a long play session.
**Simple:** A runner sprints the first lap fast, but on the tenth lap she has slowed down to keep from overheating.

### GPU stress test (thermal stress)
**Meaning:** Deliberately loading the GPU to reveal thermal and stability limits before certification. Consoles throttle differently from open desktop cases.
**Usage:** "A GPU stress test on a retail kit shows throttling the devkit never hits."
**Related:** thermal throttling, certification, hardware budgets, stress testing
**Plain:** Running the graphics chip at heavy load on purpose to find where it overheats, slows down or becomes unstable, before submitting the game for platform approval.
**Simple:** You run a new fridge packed full on the hottest day to see if it still keeps the milk cold.

### HDR metadata (HDR signalling)
**Meaning:** Platform-required metadata describing HDR output format, colour primaries and mastering. Incorrect metadata causes wrong tone mapping on televisions.
**Usage:** "Send the HDR metadata the platform expects, not the desktop HDR format."
**Related:** HDR, display output, colour space, certification
**Plain:** Extra information a console game sends with its HDR (bright, wide-color) picture, describing its color range and brightness. If it's wrong, the television shows colors or brightness incorrectly.
**Simple:** A movie comes with a label saying "show this extra bright." With the wrong label, the TV makes the sunset look dull.

### colour grading LUT (lookup table)
**Meaning:** Precomputed colour transforms applied in post-processing, stored and sampled under GPU constraints. Console LUT formats and filtering differ from PC pipelines.
**Usage:** "The colour grading LUT must fit the platform texture format and GPU pool."
**Related:** HDR, colour space, GPU memory pools, post-processing
**Plain:** A precomputed table that maps each original color to a new color, applied to the finished image to set the game's look. Consoles have their own rules for how this table is stored and read.
**Simple:** A photo filter swaps each color for a preset one: every pale blue becomes warm teal, so the whole photo takes on a new look.

### post-processing (post effects)
**Meaning:** Screen-space effects applied after the main render, constrained by console bandwidth and tiler behaviour. Full-screen passes can be disproportionately expensive.
**Usage:** "Post-processing costs too much bandwidth; merge the bloom and tonemap passes."
**Related:** bandwidth, tiler GPU, render pass, frame pacing
**Plain:** Effects added to the whole picture after the main scene is drawn, such as glow or blur. Each full-screen effect moves a lot of data, so on consoles these can cost more than expected.
**Simple:** After taking a photo, you add a glow filter and a blur filter. Each filter reworks every pixel of the picture again.

### anti-aliasing (AA, temporal AA)
**Meaning:** Edge-smoothing techniques supported by the platform, from fixed multisampling to temporal methods. Console choices are platform-defined, not PC-configurable.
**Usage:** "Use the platform anti-aliasing path; our PC temporal AA does not port cleanly."
**Related:** graphics API, render resolution, display output, performance
**Plain:** Ways of smoothing jagged, stair-step edges on drawn shapes, from checking several points per pixel to blending with earlier frames. On consoles, the available methods are set by the platform.
**Simple:** A diagonal line on screen looks like tiny stairs. After smoothing, the steps blur into a clean, straight edge.

### multisampling (MSAA)
**Meaning:** Hardware multisample anti-aliasing, with sample counts and memory costs defined by console GPUs. MSAA memory use counts against fixed budgets.
**Usage:** "Four-sample MSAA costs more GPU memory than the budget allows; drop to two."
**Related:** anti-aliasing, GPU memory pools, hardware budgets, render targets
**Plain:** A hardware way of smoothing jagged edges by checking several points inside each pixel. More points look smoother but use more memory from the console's fixed budget.
**Simple:** Coloring graph-paper squares along a curve, you shade half-covered squares lighter, so the curve looks smooth instead of blocky.

### render target format (surface format)
**Meaning:** Supported pixel formats for render targets and textures, dictated by the console GPU. Unsupported formats fail or force expensive conversion.
**Usage:** "Switch to a supported render target format or the swap fails at creation."
**Related:** GPU memory, texture compression format, graphics API, memory pools
**Plain:** The pixel storage layout, such as how many bits hold each color, for images the graphics chip draws into. The console decides which layouts work; others fail or need slow conversion.
**Simple:** A photo printer only takes certain paper sizes. Feed it an odd size and it either jams or you must trim each sheet first.

### depth buffer (depth-stencil buffer)
**Meaning:** The depth and stencil storage format and allocation rules defined by the platform. Depth-stencil formats have platform-specific supported combinations.
**Usage:** "The depth buffer format must match the platform's supported depth-stencil combination."
**Related:** render target format, GPU memory, graphics API, memory pools
**Plain:** Memory that stores how far away each drawn pixel is (depth), often with extra marking data (stencil). The console sets which storage layouts and combinations are allowed.
**Simple:** Drawing a scene, you note each spot's distance, so a tree in front correctly covers the house behind it.

### stencil (stencil buffer)
**Meaning:** Stencil testing support and memory layout governed by the platform GPU and render target formats. Stencil use can affect tile efficiency on tiler GPUs.
**Usage:** "Stencil on the tiler GPU forces an extra tile resolve; measure before using it."
**Related:** render target format, tiler GPU, graphics API, performance
**Plain:** A per-pixel marking layer used to allow or block drawing in certain screen areas, such as a mirror's shape. On tile-based graphics chips, using it can add extra work.
**Simple:** You lay a cardboard cutout over a poster and spray paint. Paint only lands where the cutout has holes.

### GPU initialisation (GPU boot, device creation)
**Meaning:** Creating the platform graphics device and queues under strict boot-time rules. Failure here produces the black screen failure certification case.
**Usage:** "GPU initialisation must finish before the first present or certification fails."
**Related:** first-frame failure, black screen failure, boot time, graphics API
**Plain:** Setting up the console's graphics device and work lines at startup, following strict platform rules. If this fails, the player sees a black screen, which fails platform approval.
**Simple:** A stage crew must plug in the lights before the curtain opens. If they don't, the audience sees only darkness.

### graphics device (platform device)
**Meaning:** The central graphics object representing the console GPU to API calls. Device creation is entitlement-checked and tied to the title process.
**Usage:** "Create the graphics device once at boot and never recreate it mid-game."
**Related:** GPU initialisation, graphics API, command buffer, fences
**Plain:** The main software object that stands for the console's graphics chip; all drawing requests go through it. The console checks the game is allowed to create it, and it belongs to that game.
**Simple:** A theater gives each show one stage manager. Every lighting and set request goes through that one person.

### queue (graphics queue, submit queue)
**Meaning:** The platform-defined command submission queue ordering GPU work. Queues have platform-specific types and priorities.
**Usage:** "Submit render commands to the platform queue, not a private driver queue."
**Related:** command submission, command buffer, fences, present
**Plain:** A waiting line the console provides for sending work to the graphics chip in order. Different kinds of lines exist, with set types and priorities.
**Simple:** Orders at a café go on one spike in order, and the barista makes them first to last.

### GPU synchronization (fence/event synchronization)
**Meaning:** Ordering CPU and GPU work using platform fences and events. Synchronization bugs manifest as random crashes or black frames on consoles.
**Usage:** "GPU synchronization fails when we wait on a fence from the wrong thread."
**Related:** fences, events, command submission, thread model
**Plain:** Making sure the main processor and graphics chip do their work in the right order, using console signals (fences and events). Mistakes show up as random crashes or black frames.
**Simple:** A relay runner waits for the baton before running. Start too early and the race falls apart.

### GPU crash (GPU hang, TDR)
**Meaning:** The console OS detecting an unresponsive or hung GPU and resetting or failing the title. GPU hangs are severe certification defects.
**Usage:** "The GPU hang was caused by a shader that loops forever on the tiler."
**Related:** hang detection, GPU timing, certification, shader model
**Plain:** The console system notices the graphics chip has stopped responding, then resets it or ends the game. This is treated as a serious failure during platform approval.
**Simple:** A cashier freezes mid-sale. The manager steps in, closes the register, and the whole line has to start over.

### display refresh rate (refresh rate)
**Meaning:** The fixed or limited refresh modes a console output supports, unlike adaptive desktop displays. Games must lock pacing to supported modes.
**Usage:** "Query the display refresh rate before choosing the frame-rate cap."
**Related:** display mode, vsync, frame pacing, present
**Plain:** How many times per second the screen can update, limited to a few fixed settings on consoles. Games must time their frames to match one of these settings.
**Simple:** A train stops every twenty minutes exactly. Passengers must be on the platform at those times, not in between.

### display mode switching (resolution change)
**Meaning:** Runtime changes to display mode by the system OS or user settings, which titles must handle. PC code rarely anticipates mid-session resolution changes.
**Usage:** "Handle display mode switching by rebuilding render targets and UI scale."
**Related:** display output, render resolution, suspend/resume, certification
**Plain:** The console or player changing the screen's resolution or update speed while the game runs. The game must notice and adjust, for example by rebuilding its drawing surfaces.
**Simple:** Mid-game, the player switches TVs. The menus and picture resize to fit the new screen instead of spilling off the edges.

### television overscan (TV safe area)
**Meaning:** Legacy television cropping still governing safe-area design on modern displays. Certification checks text placement against safe-area rules.
**Usage:** "The television overscan means our subtitle line is cut on older TVs."
**Related:** safe area, display output, certification, UI layout
**Plain:** Older TVs cut off the edges of the picture, so console games still keep important text inside a safe inner area. Platform approval checks that text stays there.
**Simple:** A framed photo hides its edges under the frame, so you write the caption near the center where it stays visible.

### HDR certification
**Meaning:** Platform checks that HDR output, metadata and tone mapping behave correctly on reference displays. HDR failures fail submission on HDR-capable platforms.
**Usage:** "HDR certification failed our build because metadata did not match the reference display."
**Related:** HDR, certification, display output, colour space
**Plain:** Platform checks that a game's HDR (bright, wide-color) output, its description data and brightness adjustment look correct on standard test screens. Failing them blocks release on those platforms.
**Simple:** A judge watches a sunset scene on a reference TV. If the sky looks wrongly bright or dull, the game is sent back.

### GPU bandwidth compression (compression, bandwidth optimisation)
**Meaning:** Use of platform-supported compression for textures and buffers to reduce bandwidth and memory pressure. Console optimisation often hinges on compression choices.
**Usage:** "Enable GPU bandwidth compression on the texture stream; uncompressed streaming stalls loading."
**Related:** texture compression format, bandwidth, GPU memory pools, streaming
**Plain:** Using the console's built-in data-shrinking formats for images and other data, so less data moves through memory and less space is used. These choices often decide how fast a console game runs.
**Simple:** Vacuum-sealing clothes lets you fit more in a suitcase and carry it through a narrow door more easily.

### 120 Hz mode (high frame rate mode)
**Meaning:** An optional game mode on consoles that outputs up to 120 frames per second to displays that support it, usually lowering resolution or effects to fit an 8.3 ms frame budget, often combined with variable refresh rate.
**Usage:** "The 120 Hz mode drops to dynamic 1080p so we can hold the 8.3 millisecond budget."
**Related:** variable refresh rate (VRR, G-Sync / FreeSync style), performance mode vs quality mode (graphics modes), frame budget, dynamic resolution
**Plain:** A game setting that shows up to 120 pictures per second on a compatible TV for smoother motion, usually with slightly less detail.
**Simple:** Like a flipbook with twice as many pages for the same scene, so the movement looks smoother.

### compute unit and wavefront (console GPU execution terms)
**Meaning:** GPU architecture terms: a compute unit is a block of SIMD lanes, caches and schedulers that runs shader work; a wavefront (or wave, warp) is a group of threads, typically 32 or 64, executing the same instruction together on it.
**Usage:** "The shader uses too many registers, so only four wavefronts fit per compute unit and occupancy tanks."
**Related:** occupancy, SIMD (single instruction, multiple data), wave intrinsics (wave operations, subgroup operations), GPU architecture (vendor GPU design)
**Plain:** Names for parts of a graphics chip: compute units are its worker groups, and a wavefront is a batch of tasks they all do in lockstep.
**Simple:** Like a rowing team: each boat is a unit, and all rowers pull together on the same stroke.

### GPU crash dump analysis
**Meaning:** Investigating a GPU hang or crash by capturing the GPU's state at failure, such as in-flight command buffers, shader positions, page faults and breadcrumb markers, then using platform tools to find the draw or dispatch that caused it.
**Usage:** "The GPU crash dump points at a page fault in the shadow pass, so check that descriptor's lifetime."
**Related:** GPU crash (GPU hang, TDR), crash dump, GPU breadcrumbs, graphics debugger
**Plain:** Working out why a graphics chip froze or crashed by saving what it was doing at that moment and studying it afterwards.
**Simple:** Like checking a plane's black box after an incident to see exactly what happened just before.

### HDR calibration screen (brightness calibration)
**Meaning:** An in-game or system settings screen that lets players set peak brightness, paper-white level and black point for HDR (high dynamic range) output using test patterns, so the game's tone mapping matches their display.
**Usage:** "Read the system HDR calibration values first, and only show our own calibration screen if they aren't available."
**Related:** HDR (high dynamic range), tone mapping, HDR metadata (HDR signalling), gamma
**Plain:** A setup screen where players adjust how bright and dark the image looks on a high-contrast TV, using test pictures, so the game looks right.
**Simple:** Adjusting until a logo is barely visible against a dark background, like tuning a TV picture by eye.

### wave intrinsics (wave operations, subgroup operations)
**Meaning:** Shader instructions that let the threads in one GPU wave share data and vote directly, such as wave-wide sums, ballots and lane reads, avoiding shared memory and barriers for reductions and compaction.
**Usage:** "Use a wave prefix sum for the compaction instead of round-tripping through group shared memory."
**Related:** compute unit and wavefront (console GPU execution terms), compute shader, SIMD (single instruction, multiple data), occupancy
**Plain:** Special graphics chip instructions that let a group of tasks running side by side quickly share results with each other.
**Simple:** Like rowers in one boat shouting their counts across, instead of each writing a note and posting it.

### low framerate compensation (LFC)
**Meaning:** A technique for variable refresh rate displays that shows each frame two or more times when the game drops below the display's minimum refresh rate. It needs a display whose maximum refresh is well above its minimum, or judder returns at low frame rates.
**Usage:** "At 40 fps on this panel we're under the VRR floor, so low framerate compensation has to step in."
**Related:** variable refresh rate, frame pacing, 40 fps mode, stutter
**Plain:** When a game gets too slow for the screen, each picture is shown twice so that motion stays even.
**Simple:** A drummer too slow for the band plays every beat twice to stay in time.

### auto low latency mode (ALLM)
**Meaning:** An HDMI feature with which a console tells the television to switch to its low-latency game mode automatically. It removes the need for a manual setting, but does nothing about latency inside the game itself.
**Usage:** "Check whether auto low latency mode is active before you blame the engine for the lag."
**Related:** input latency, variable refresh rate, display mode, frame pacing
**Plain:** The console tells the television to switch to its fastest picture setting for games by itself.
**Simple:** A car that switches the lights on by itself when it enters a tunnel.

### 40 fps mode (120 Hz balanced mode)
**Meaning:** A graphics mode that renders 40 frames per second on a 120 Hz display, holding each frame for exactly three refreshes. A frame then takes 25 ms, halfway between 33.3 ms at 30 fps and 16.7 ms at 60 fps, so it feels clearly smoother while leaving budget for quality.
**Usage:** "The 40 fps mode keeps ray tracing on and still cuts more than 8 ms from the quality mode."
**Related:** 120 Hz mode, performance mode vs quality mode, frame budget, variable refresh rate
**Plain:** A middle setting between beautiful but slow and fast but plainer, for modern televisions.
**Simple:** Medium spicy: noticeably livelier than mild without burning like hot.

### HGiG (HDR Gaming Interest Group)
**Meaning:** An industry group and its guidelines under which the game tone-maps to the display's reported or calibrated limits and the television adds no tone mapping of its own. TVs often offer it as an HDR setting.
**Usage:** "Set the TV to HGiG before comparing, otherwise we're judging two tone mappers at once."
**Related:** HDR calibration screen, HDR metadata, tone mapping, HDR
**Plain:** An agreement that the game adapts very bright pictures to the screen, and the television leaves them alone.
**Simple:** Only one person salts the soup, so it is not salted twice.

### PSSR (PlayStation Spectral Super Resolution)
**Meaning:** Sony's machine-learning upscaler for the PS5 Pro, which reconstructs a higher-resolution image from a lower one using previous frames and motion data. An upgraded version was released for games in 2026.
**Usage:** "PSSR shimmers on the foliage, so check the motion vectors for the wind animation."
**Related:** checkerboard rendering, FSR, DLSS, mid-generation refresh
**Plain:** A feature of the PS5 Pro that makes a smaller picture look sharp and large with trained software.
**Simple:** A restorer who has seen thousands of paintings fills in the missing brush strokes of a small sketch.

### eDRAM and ESRAM (embedded graphics memory)
**Meaning:** A small, very fast memory on or near the GPU, such as the 10 MB of eDRAM in the Xbox 360 or 32 MB of ESRAM in the Xbox One. Render targets had to be sized, split or swapped to fit, which still complicates ports and emulation.
**Usage:** "The original tiles the frame to fit into eDRAM; on PC we can drop that split."
**Related:** render target memory, unified memory architecture, bandwidth budget, tiler
**Plain:** A tiny but very fast memory beside the graphics chip for the things it uses most.
**Simple:** A small worktop next to the stove: quick to reach, but the whole meal won't fit on it.

### GCN and RDNA (AMD GPU architectures)
**Meaning:** The AMD graphics architectures behind recent consoles: GCN in PlayStation 4 and Xbox One, RDNA 2 generation designs in PS5 and Xbox Series X and S. GCN runs shaders in groups of 64 threads, while RDNA also supports 32, so shader tuning differs between generations.
**Usage:** "That wave-size assumption is from GCN; test the shader again in 32-wide mode on RDNA."
**Related:** compute unit and wavefront, wave intrinsics, GPU architecture, async compute
**Plain:** The families of graphics chips inside most modern PlayStation and Xbox consoles.
**Simple:** Two generations of buses: the older always waits for 64 passengers, the newer can leave with 32.
