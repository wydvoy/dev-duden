### rasterization (raster)
**Meaning:** The process of converting geometric primitives (triangles, lines, points) into a raster image (pixels) via scan conversion and fragment shading.
**Usage:** "The raster pass takes ~3ms; we need to optimize the vertex shader to get below 2ms."
**Related:** draw calls, fragment shading, screen-space effects, overdraw
**Plain:** Turning shapes such as triangles, lines and points into the grid of coloured pixels you see on screen, by working out which pixels each shape covers and colouring them.
**Simple:** A triangle drawn on graph paper, then every square it covers coloured in, gives a blocky picture of the triangle.

### deferred rendering (deferred)
**Meaning:** Geometry is rendered to a set of render targets (G-buffers) storing material properties, then lighting is computed in a separate pass using those stored attributes.
**Usage:** "Switching to deferred let us add 8 lights per frame without per-light geometry traversal."
**Related:** forward rendering, tiled shading, G-buffer, light index
**Plain:** The scene is first drawn into several stored images holding surface details like colour and direction. Lighting is then calculated in a separate step using those stored details.
**Simple:** A painter first sketches every object and labels its colour, then adds all the lamps' light in one final pass.

### forward rendering (forward)
**Meaning:** Geometry and lighting are processed in a single pass; each light shades the affected geometry immediately after vertex processing.
**Usage:** "Forward is simpler but we cap at 4 lights; adding more kills the frame rate."
**Related:** per-light culling, shader complexity, lighting budget
**Plain:** Each object is drawn and lit in a single pass: as soon as its shape is placed, every light that affects it is applied. Cost grows as more lights are added.
**Simple:** A painter paints each apple fully lit, shadow and all, before moving to the next apple.

### tiled/clustered rendering (clustered)
**Meaning:** The view frustum is tiled in screen space; each tile accumulates visible light indices, enabling many lights with stable performance.
**Usage:** "Clustered shading lets us run 100+ lights at 60fps without the G-buffer overhead."
**Related:** tiled light culling, compute shaders, GPU/CPU frame time
**Plain:** The screen is divided into tiles, and each tile keeps a list of only the lights that reach it. Each pixel then checks just its tile's lights, so many lights stay affordable.
**Simple:** Each room in a house keeps a list of its own lamps, so you never check the kitchen lamps when lighting the bedroom.

### draw call (draw call)
**Meaning:** A single GPU command (e.g. DrawIndexed, DrawInstanced) that submits geometry for rendering; each changes GPU state.
**Usage:** "We reduced draw calls from 2000 to 350 with instancing and batching."
**Related:** batching, instancing, material sorting, command list
**Plain:** A single instruction from the game to the graphics chip (GPU) to draw a set of shapes. Each one can change the chip's settings, so many of them add overhead.
**Simple:** Telling a printer "print this page" once per page, instead of sending the whole stack in one go.

### batching (batch)
**Meaning:** Merging multiple meshes or primitives into a single draw call, often sharing the same material or shader.
**Usage:** "GPU instancing batches thousands of identical trees into one draw call."
**Related:** merge meshes, material ID, GPU instancing, mesh aggregation
**Plain:** Merging several shapes or models into a single drawing instruction, usually when they share the same material or appearance.
**Simple:** Mailing ten letters to the same town in one big envelope instead of ten separate trips to the post office.

### instancing (GPU instancing)
**Meaning:** A GPU feature that draws multiple instances of the same mesh using per-instance data (transform, material index) in one draw call.
**Usage:** "Instancing reduces 5000 tree draw calls to 1; the artist approved the LOD switch."
**Related:** mesh shares, per-instance constants, material variance, hardware limits
**Plain:** A graphics chip feature that draws many copies of the same model in one instruction, each copy getting its own position and small differences.
**Simple:** A stamp prints the same tree across a forest drawing, just moved and turned a bit each time.

### GPU frame time / CPU frame time
**Meaning:** The time (ms) the GPU or CPU takes to submit and render a single frame; target is typically 16.7ms for 60Hz.
**Usage:** "GPU frame time spiked to 22ms after the post-process pass; check the shader compiler traces."
**Related:** frame budget, stuttering, hitching, render thread
**Plain:** The time in milliseconds the processor (CPU) or graphics chip (GPU) needs to prepare and draw one frame. Hitting 60 frames per second needs under about 16.7 milliseconds each.
**Simple:** Two cooks make each plate: one preps, one cooks. Whichever is slower decides how many plates leave the kitchen each minute.

### overdraw (overdraw)
**Meaning:** The situation where multiple fragments write to the same pixel; each overdraw pass adds shading work without adding new visible content.
**Usage:** "The UI overlay has excessive overdraw; consolidating canvas layers cuts the fragment count by 40%."
**Related:** fragment shading, alpha blending, pixel fill rate, depth test
**Plain:** When several layers are coloured onto the same pixel, only the top one is seen. Each extra layer adds drawing work without adding anything visible.
**Simple:** Painting a wall blue, then green, then red: only the red shows, but you spent paint and time on all three.

### culling (frustum culling)
**Meaning:** Excluding objects outside the camera's view frustum before they enter the rendering pipeline, reducing vertex and fragment work.
**Usage:** "Frustum culling removed 60% of the scene; the remaining draw calls fit the GPU budget."
**Related:** occlusion culling, LOD switching, portal rendering, visible set
**Plain:** Objects outside the camera's field of view are dropped before drawing starts, so the graphics work only covers what the camera could actually see.
**Simple:** A stage crew doesn't bother setting up props behind the audience, only the ones on the visible stage.

### LOD (level-of-detail)
**Meaning:** Multiple representations of a model at different resolutions; the engine selects the appropriate LOD based on distance or screen size.
**Usage:** "LOD 3 replaces the high-poly character at 15m; vertex count drops from 50k to 8k."
**Related:** mesh simplification, seam handling, distance fade, lod group
**Plain:** A model is stored in several versions, from detailed to simple. The engine picks which version to draw based on how far away it is or how big it looks on screen.
**Simple:** A tree up close shows every leaf, but far off on a hill it's drawn as a simple green blob.

### LOD popping (LOD pop)
**Meaning:** A visible jump or flicker when the engine snaps from one LOD level to another, typically without smooth transition.
**Usage:** "LOD popping is visible at the 20m radius; we need a blend transition or higher-res transition."
**Related:** LOD blending, screen-space error, continuous LOD, lod bias
**Plain:** A visible jump or flicker when the engine suddenly swaps one detail version of a model for another, usually because there is no smooth blend between them.
**Simple:** As you walk toward a house, its windows suddenly appear in one jolt instead of sharpening gradually.

### texture streaming / streaming (texture streaming)
**Meaning:** Asynchronously loading and unloading texture mips based on camera distance and visibility, streaming them into video memory.
**Usage:** "Texture streaming streams high-res mips only when the camera approaches; open-world load times improved."
**Related:** virtual texturing, mip streaming, async upload, texture budget
**Plain:** Surface images (textures) are loaded and unloaded in the background at different sharpness levels, depending on how close and visible things are, and moved into graphics memory as needed.
**Simple:** A wall looks blurry from afar, then sharpens to show every brick as you walk up to it.

### shader compilation stall / PSO cache (PSO cache)
**Meaning:** Precompiled pipeline state objects (PSOs) that avoid runtime shader compilation stalls; caching them after the first compile.
**Usage:** "Warming the PSO cache at startup eliminates the 2-second freeze on first level load."
**Related:** compile cache, shader caching, DX12 pipeline state, Vulkan pipeline cache
**Plain:** Preparing the graphics chip's drawing programs and settings for the first time can freeze the game briefly. Saving the prepared versions (a cache) lets later uses skip that preparation and avoid the freeze.
**Simple:** A chef writes out a new recipe card the first time a dish is ordered; later orders just grab the card.

### DX12 / Vulkan / D3D11 terms
**Meaning:** API-specific terms: DX12 explicit command lists, Vulkan swap chains, D3D11 immediate context; each has distinct overhead and features.
**Usage:** "Switching to DX12 gave us per-frame command lists and better multi-core scaling."
**Related:** command queue, descriptor heaps, swapchain, synchronization primitives
**Plain:** Words that belong to specific graphics toolkits, like DX12's recorded lists of drawing commands, Vulkan's swap chains (a queue of finished frames waiting to show) or D3D11's immediate context. Each toolkit has its own costs and features.
**Simple:** Two cooks in different kitchens both make soup, but each kitchen names its tools differently and has its own limits.

### early-z / early fragment test
**Meaning:** A GPU optimization that discards fragments before shading when the depth buffer already determines they are occluded.
**Usage:** "Enabling early-z reduces fragment shading on occluded geometry; the depth-only pass runs before lighting."
**Related:** depth test, fragment shader, early rejection, GPU pipeline
**Plain:** The graphics chip checks whether a pixel is already hidden behind something closer, and skips colouring it before doing that work.
**Simple:** Before painting a fence post, a painter sees it's behind a wall and skips it entirely.

### hierarchical-Z (HZB)
**Meaning:** A depth representation that stores compressed depth blocks for tile groups; enables efficient occlusion culling and T&A.
**Usage:** "Hierarchical-Z in the depth prepass lets the GPU skip entire tiles behind opaque geometry."
**Related:** depth compression, tile-based, occlusion, shadow mapping
**Plain:** A compact summary of how far away things are on screen, stored for groups of pixels. It lets the graphics chip quickly skip whole areas that are hidden behind closer objects.
**Simple:** From a hilltop you see a big building blocks a whole valley, so you don't bother looking for houses behind it.

### resolve / resolve target
**Meaning:** A render target that stores the resolved (averaged) result of multi-sampled color/depth; used after MSAA rendering.
**Usage:** "The resolve pass converts the MSAA render target to a single-sampled buffer for display."
**Related:** MSAA, coverage sampling, post-process, blit
**Plain:** When each pixel is drawn with several samples to smooth jagged edges, the resolve step averages them into one colour per pixel and stores the result in a separate image for display.
**Simple:** Four friends each guess a colour for one tile; you mix their guesses into one shade and paint the tile.

### sample shading
**Meaning:** A programmable per-fragment sample count that allows custom anti-aliasing filters instead of fixed hardware resolve.
**Usage:** "Sample shading with 8 samples per pixel gives us high-quality AA; we control the filter in the shader."
**Related:** MSAA, custom filter, programmable AA, performance trade-off
**Plain:** A setting that makes the colouring program run separately for several sample points inside each pixel, so the program can control how edges are smoothed instead of using the fixed built-in method.
**Simple:** Instead of one paint dab per tile, you paint four tiny spots per tile and choose how to blend them.

### gamma / sRGB transfer
**Meaning:** The color space encoding used for rendering; sRGB transfer applies gamma correction for accurate display of colors and lighting.
**Usage:** "Forgetting sRGB framebuffer write causes colors to look washed out on capture."
**Related:** color space, linear space, bloom, tone mapping
**Plain:** Colours are stored using a standard curve (sRGB) that matches how screens and eyes respond to brightness. Converting correctly keeps colours and lighting looking right; skipping it makes images look too dark or washed out.
**Simple:** A photo saved with the wrong brightness setting looks pale and faded on your phone screen.

### render target / framebuffer
**Meaning:** A GPU memory object that stores rendered pixels; can be a window surface, texture, or multi-color attachment for deferred shading.
**Usage:** "We render the G-buffer to a multi-render target; each attachment stores albedo, normal, and depth."
**Related:** FBO, attachments, deferred shading, swapchain
**Plain:** A block of graphics memory that holds drawn pixels. It can be the image shown in a window, a texture used later, or several images filled at once.
**Simple:** A blank canvas the painter works on; it might be hung on the wall or cut up for another painting.

### swapchain
**Meaning:** A queue of render presentation buffers; the application renders to back-pictures and swaps the visible front buffer.
**Usage:** "The swapchain count of 3 enables triple-buffering; vsync stays smooth under load."
**Related:** back/front buffer, present, vsync, triple-buffer
**Plain:** A small queue of images: the program draws into a hidden one while another is shown on screen, then they swap so the finished picture appears at once.
**Simple:** A flipbook where you draw the next page underneath, then flip to it so the viewer never sees half a drawing.

### pipeline state object (PSO)
**Meaning:** A cached collection of shader stages, root signatures, and rasterizer state; changing PSO incurs a GPU stall.
**Usage:** "PSO compilation happens once; subsequent draws use the cached state for zero overhead."
**Related:** DX12, Vulkan pipeline, compile cache, render pipeline
**Plain:** A bundle that stores a full set of drawing settings and programs for the graphics chip, prepared ahead so it can be reused. Switching between bundles has a cost.
**Simple:** A coffee machine with saved presets: pick "latte" and every setting changes at once instead of adjusting each knob.

### renderDoc / PIX capture
**Meaning:** GPU debugging tools that capture frame images and API calls; expose draw order, shader logs, and resource states.
**Usage:** "RenderDoc capture shows the vertex shader reading garbage; we inspect the constant buffer layout."
**Related:** frame capture, API validation, shader debug, resource debug
**Plain:** Tools that record one frame along with every graphics instruction behind it, so developers can inspect drawing order, the programs used and the state of each resource.
**Simple:** Freezing a recipe video and reviewing every step and ingredient to see where the cake went wrong.

### viewport / scissor rect
**Meaning:** The rectangular region of the framebuffer where rendering occurs; scissor clips geometry to a sub-rectangle.
**Usage:** "The viewport matches the swapchain size; the scissor rect clips the UI to the game area."
**Related:** render area, GUI clipping, pixel rectangle, camera frustum
**Plain:** The viewport is the rectangle of the screen image where drawing lands. The scissor rectangle cuts off anything drawn outside a smaller area within it.
**Simple:** Painting through a window frame, then taping off one corner so any paint outside the tape is ignored.

### blending / alpha blending
**Meaning:** Combining source and destination pixel colors using a factor; essential for transparency and compositing.
**Usage:** "SrcAlpha, InvSrcAlpha blending makes the UI semi-transparent; the compositor respects the factor."
**Related:** factor, source, destination, transparency
**Plain:** Mixing the colour being drawn with the colour already on screen, using a weight. This is how see-through effects and layered images are made.
**Simple:** Holding a sheet of tinted glass over a picture: you see both, mixed together.

### stencil test / stencil buffer
**Meaning:** A per-pixel integer test that can mask or modify rendering based on stencil values; used for portal rendering and shadows.
**Usage:** "The stencil test prevents the stencil buffer from writing through portal walls; only the corridor renders."
**Related:** mask, reference, compare, decal
**Plain:** Each pixel has a small extra number stored alongside it. A test checks that number to decide whether drawing is allowed there, which is useful for things like portals or shadows.
**Simple:** A cardboard stencil with a star cut out: spray paint only lands where the star hole is.

### depth buffer / depth attachment
**Meaning:** A render target format that stores per-pixel depth values; used for occlusion and the depth test.
**Usage:** "A 24-bit depth buffer gives ~16.7 million depth values; precision drops near the far plane."
**Related:** format, clear value, floating-point depth, projective texturing
**Plain:** A stored image holding how far away the surface at each pixel is. It's used to decide which things are in front, so hidden surfaces aren't shown over closer ones.
**Simple:** Two cards on a table: the one nearer your eye hides the one behind wherever they overlap.

### render pass / subpass
**Meaning:** A logical rendering phase within a pipeline; subpasses reuse attachments and reduce memory bandwidth.
**Usage:** "The lighting pass is a subpass of the G-buffer pass; we shade using stored material attributes."
**Related:** attachment load Op, resolve, graphics pipeline, deferred shading
**Plain:** A render pass is one stage of drawing a frame. Subpasses are steps within it that reuse the same images directly, which saves moving data around in memory.
**Simple:** Baking and icing a cake on the same tray, without moving it to a new plate between steps.

### render queue / render priority
**Meaning:** The ordering of draw calls based on material, render type, and distance; ensures correct overdraw and transparency.
**Usage:** "The render queue sorts transparent objects back-to-front; the compositor composites correctly."
**Related:** priority, material ID, sort key, overdraw reduction
**Plain:** The order in which things are drawn, sorted by their material, type and distance. Correct ordering keeps see-through objects looking right and avoids wasted drawing.
**Simple:** Painting the far mountains first, then the trees, then the foggy glass window in front.

### render thread / render worker
**Meaning:** The CPU thread that builds command buffers and submits them to the GPU; separates rendering from game logic.
**Usage:** "The render thread stalls waiting for the GPU; we moved animation skinning to a job system."
**Related:** command buffer, job system, submission, sync primitives
**Plain:** A separate processor thread (a worker running alongside the main game) that prepares drawing instructions and sends them to the graphics chip, so game logic and drawing don't wait on each other.
**Simple:** One person plans the next move in a board game while a helper keeps setting the pieces on the board.

### command buffer / command list
**Meaning:** A recorded sequence of GPU commands (draw, clear, copy) submitted to a queue; DX12/Vulkan primary/secondary.
**Usage:** "Secondary command buffers batch static geometry; the main list records dynamic draw calls."
**Related:** recording, queue submission, heap, draw indirect
**Plain:** A recorded list of instructions for the graphics chip, such as draw, clear or copy, that is handed over to be run in order. Some toolkits let one list contain smaller sub-lists.
**Simple:** Writing a full shopping list first, then handing it to someone who collects every item in order.

### descriptor heap / descriptor table
**Meaning:** A GPU memory region that holds descriptor handles (SRV, UAV, RTV, DSV); bound before drawing.
**Usage:** "The material's descriptor heap contains the SRV for the albedo texture and the CBV for constants."
**Related:** SRV, UAV, RTV, DSV
**Plain:** A block of graphics memory holding small labels that point to textures, data and drawing targets. It is connected before drawing so the programs know where to find what they need.
**Simple:** A key rack by the door with labelled hooks, so anyone can grab the right key without searching.

### root signature / pipeline layout
**Meaning:** A DX12/Vulkan object that defines constant buffers, shader resource views, and sampler locations visible to shaders.
**Usage:** "Root signature root constants are the material constants; the shader reads them by index."
**Related:** descriptor heap, constant buffer, shader visibility, API-specific
**Plain:** An object in modern graphics toolkits that describes where the drawing programs will find their settings, textures and sampling options, like a fixed layout of slots.
**Simple:** A lunchbox with shaped slots: sandwich here, apple there, so you always know where each item goes.

### sync object / fence
**Meaning:** A GPU synchronization object that signals when a command queue reaches a point; used for CPU-GPU coordination.
**Usage:** "We signal a fence after the render command list; the CPU waits on it before freeing resources."
**Related:** wait, signal, GPU progress, resource barrier
**Plain:** A marker that the graphics chip signals when it reaches a certain point in its work. The main processor can wait for that signal before, for example, reusing or freeing memory.
**Simple:** A runner hands over a baton; the next runner waits until the baton arrives before starting.

### barrier / resource barrier
**Meaning:** A transition command that changes resource states or layouts (e.g., from copy to shader read).
**Usage:** "A barrier transitions the texture from copy destination to shader resource; the GPU waits for completion."
**Related:** state transition, layout, aliasing, synchronization
**Plain:** An instruction that changes how a piece of graphics data is set up for its next use, such as from being copied into to being read. Work waits until the change is safe.
**Simple:** A traffic light turns red so trucks finish unloading at the dock before shoppers are let in.

### renderdoc debug layer
**Meaning:** A runtime validation layer that inserts debug markers, validates API usage, and inserts breakpoints in RenderDoc.
**Usage:** "Enabling the debug layer inserts messages; we track the lost device error at initialization."
**Related:** validation, markers, insert API, error logging
**Plain:** An extra checking layer that runs while the program does, checking that graphics instructions are used correctly, adding labels for debugging tools, and reporting mistakes.
**Simple:** A driving instructor riding along, pointing out each wrong move and writing notes about it as you drive.

### programmable rasterizer
**Meaning:** A hypothetical or future pipeline stage where the rasterization algorithm can be customized via shader code.
**Usage:** "Programmable raster allows custom line anti-aliasing; we experiment with edge detect in the hull shader."
**Related:** geometry shader, stream output, custom primitive, API extension
**Plain:** A possible or future drawing stage where developers could write their own rules for turning shapes into pixels, instead of using the fixed built-in method.
**Simple:** Instead of a cookie cutter with a fixed shape, imagine one you could bend into any outline you like.

### tile-based deferred rendering (TBDR)
**Meaning:** A rendering architecture (used in mobile GPUs) that renders tiles independently; limits on render target attachments.
**Usage:** "TBDR mobile GPUs require small render targets; we split the G-buffer across multiple passes."
**Related:** mobile GPU, PowerVR, tile caching, attachment limits
**Plain:** A design used in many phone graphics chips: the screen is split into small tiles and each tile is drawn separately. This limits how many output images can be filled at once.
**Simple:** Painting a big mural one small square at a time on a tiny easel that only fits a few colours.

### immediate mode / immediate context (D3D11)
**Meaning:** The D3D11 rendering path where commands are recorded and executed immediately; no explicit command lists.
**Usage:** "D3D11 immediate context records draw calls each frame; no command list reuse across frames."
**Related:** deferred context, immediate context, API overhead, state management
**Plain:** In the older D3D11 toolkit, drawing instructions are sent and carried out straight away, rather than first being recorded into reusable lists.
**Simple:** Ordering at a counter and getting each item handed over right away, instead of writing out a list first.

### persistent command buffer
**Meaning:** A command buffer that is reused across frames; only the changed state is updated, reducing allocation overhead.
**Usage:** "Persistent command buffers avoid reallocating 4KB of state each frame; the GPU driver maps the memory once."
**Related:** allocation, fences, state tracking, command pool
**Plain:** A list of graphics instructions kept and reused from frame to frame. Only the parts that changed are updated, which avoids rebuilding the list and grabbing new memory every frame.
**Simple:** A weekly shopping list pinned on the fridge where you only cross out and change a couple of items.

### async compute / command queue
**Meaning:** GPU command queues that execute compute and graphics operations concurrently; improves utilization on multi-core GPUs.
**Usage:** "Async compute hides the cost of physics simulation; the compute queue runs particle updates while the graphics queue rasterizes."
**Related:** concurrency, queue priority, stall reduction, GPU utilization
**Plain:** The graphics chip has separate queues for work, so calculation tasks and drawing tasks can run at the same time. This keeps more of the chip busy instead of idle.
**Simple:** One oven bakes bread while the stovetop simmers soup, so dinner is ready sooner than cooking each in turn.

### adaptive resolution / dynamic resolution
**Meaning:** A runtime system that adjusts the render resolution each frame to maintain a target frame time.
**Usage:** "Adaptive resolution drops to 90p during the combat encounter; we smooth transitions with a history buffer."
**Related:** frame budget, resolution scaling, smoothing, hitch prevention
**Plain:** The game changes how many pixels it draws each frame, lowering or raising sharpness to keep frames arriving on time.
**Simple:** During a busy battle the picture gets slightly blurrier so the game stays smooth, then sharpens again when it calms down.

### variable rate shading (VRS)
**Meaning:** A shading rate that varies across the screen; reduces shading load on less important regions (corners, periphery).
**Usage:** "VRS at rate 2 for the peripheral vision; the frame time drops 3ms without visible quality loss."
**Related:** shading rate, hardware support, pixel quality, performance trade-off
**Plain:** Instead of coloring every pixel with full care, the game spends less work on less important parts of the screen, such as edges and corners, so each frame takes less time.
**Simple:** A painter details the face in a portrait carefully but fills the blurry background with quick, broad brush strokes.

### mesh shader / task shader
**Meaning:** DX12 Ultimate / Vulkan 1.3 stages that replace the fixed-function vertex shader with programmable pipelines; enable scalable geometry.
**Usage:** "Mesh shaders cull invisible geometry on the GPU; the vertex shader count drops 80%."
**Related:** task shader, geometry shader, scalability, NVIDIA RTX
**Plain:** Newer graphics card stages that let programmers decide how groups of 3D shape pieces are built and skipped, replacing the older fixed steps, so huge amounts of detail can be handled flexibly.
**Simple:** Instead of a factory line that handles every brick the same way, a foreman sorts bricks into crates and tosses out crates nobody will ever see.

### ray-query / ray-tracing core
**Meaning:** A dedicated hardware unit in modern GPUs that accelerates bounding-box intersection and ray-triangle hits.
**Usage:** "The ray-tracing core accelerates BVH traversal; we sustain 60fps with diffuse global illumination."
**Related:** RT cores, BVH, hardware acceleration, DXR
**Plain:** A special part of modern graphics chips that quickly works out where a light ray hits boxes and triangles in a 3D scene, which makes realistic reflections and shadows faster.
**Simple:** A friend with a laser pointer instantly tells you which toy on a crowded shelf the beam lands on, instead of you checking every toy.

### sample counting / adaptive sample count
**Meaning:** A temporal accumulator that increases sample count when motion is detected and decreases when static; reduces noise vs. cost.
**Usage:** "Adaptive sample count starts at 4 per pixel; if motion vectors change, we ramp up to 16 for convergence."
**Related:** temporal AA, convergence, noise, history buffer
**Plain:** A technique that adjusts how many samples (separate color measurements) each pixel gets over time: more when things move and the image gets noisy, fewer when the scene stays still.
**Simple:** A photographer snaps extra shots of a running dog to get one clear picture, but only one shot of a sleeping cat.

### skinning / vertex skinning
**Meaning:** The process of transforming mesh vertices by a bone hierarchy; per-vertex bone weights and bone transform matrices.
**Usage:** "GPU skinning in the vertex shader; 4 bones per vertex is the typical limit for performance."
**Related:** bone matrix palette, GPU skinning, CPU skinning, four-bone limit
**Plain:** The points that make up a character's 3D shape follow an invisible skeleton. Each point has weights saying how much each bone pulls it when the bones move.
**Simple:** When a puppet's elbow bends, the cloth near the joint stretches partly with the upper arm and partly with the forearm.

### geometry shader / stream output
**Meaning:** A shader stage that can generate new geometry (points, lines, primitives) or transform feedback output.
**Usage:** "Geometry shader emits particle trails; the stream output buffer captures positions for the CPU."
**Related:** transform feedback, primitive generation, max vertices, GPU pipeline
**Plain:** A graphics card step that can create new shapes, like extra points, lines or triangles, from the ones it receives, and can save its results for later use.
**Simple:** You hand a machine one dot, and it hands back a little streak behind it, like a comet's tail on a moving spark.

### tessellation control / evaluation
**Meaning:** Fixed-function or programmable stages that subdivide patch geometry; TCS patches and TEVS generate surface points.
**Usage:** "Tessellation controls the patch size; the evaluation shader computes the vertex position inside the patch."
**Related:** subdivison, patch, TCS, TEV
**Plain:** Stages that split a curved surface patch into many smaller pieces. One stage decides how finely to split, and another works out where each new point sits on the surface.
**Simple:** A baker decides how many slices to cut a round cake into, then marks exactly where each cut lands along the curve.

### compute shader / GPU compute
**Meaning:** A shader stage that performs arbitrary computation on the GPU; not tied to rasterization; used for physics, sim, data processing.
**Usage:** "A compute shader raytraces shadows; the GPU drives the BVH traverse and shadow queries."
**Related:** SIMD, work group, shared memory, API dispatch
**Plain:** A graphics card program that does general number-crunching not tied to drawing pixels, so games can run physics, simulations or data work on the graphics chip.
**Simple:** A game's graphics chip, built for painting scenes, is instead told to move thousands of falling leaves each frame, with no painting involved.

### pipeline statistics query
**Meaning:** A GPU query that returns counters (primitives generated, fragments shaded, etc.); helps optimize rendering performance.
**Usage:** "A statistics query tells us the fragment shader ran 2M times; we profile the light loop."
**Related:** query object, counter, timestamp, GPU performance
**Plain:** A request asking the graphics card to count what it did while drawing, such as how many shapes it made or pixels it colored, to find where rendering is slow.
**Simple:** A shop's checkout counter tallies how many items each cashier scanned today, showing which lane is doing the most work.

### occlusion query result available
**Meaning:** A synchronization point that the CPU can poll to learn whether the GPU has finished an occlusion query result.
**Usage:** "We poll the occlusion query result before rendering UI elements; only visible items are drawn."
**Related:** query result, GPU readback, CPU stall, visibility set
**Plain:** A checkpoint the main processor can keep checking to see whether the graphics card has finished working out if an object was hidden behind others.
**Simple:** You keep peeking at the oven light to see whether the timer finished, before deciding to take the cookies out.

### render quality preset
**Meaning:** A preconfigured set of rendering options (shadow resolution, AA level, VRS rate, texture quality) for different hardware tiers.
**Usage:** "Quality preset enables 4x MSAA, medium VRS, and 4K textures; the budget is 33ms per frame."
**Related:** graphics settings, tiered rendering, hardware class, config file
**Plain:** A ready-made bundle of graphics settings, like shadow sharpness, edge smoothing and texture detail, picked to suit weaker or stronger computers.
**Simple:** A game's settings menu offers Low, Medium and High; picking High turns on sharper shadows and crisper textures all at once.

### post-process bloom
**Meaning:** A blur-based effect that simulates light scattering; often requires multiple downsample/upsample passes.
**Usage:** "Bloom uses a ping-pong rt; the blur pass reduces luminance and adds a glow halo."
**Related:** HDR, Gaussian blur, luminance threshold, render target
**Plain:** An effect applied after the scene is drawn that blurs bright areas outward so lights seem to glow, often by shrinking and re-enlarging the image several times.
**Simple:** A streetlight in a night scene gets a soft glowing halo around it, like looking at it through misty glasses.

### post-process depth of field
**Meaning:** A bokeh-like effect that blurs areas beyond a focal distance; simulates camera aperture and focus.
**Usage:** "Depth of field uses the depth buffer; the circle of confusion size depends on aperture and focal length."
**Related:** focal length, aperture, focus distance, bokeh
**Plain:** An effect applied after the scene is drawn that blurs things closer or farther than a chosen focus distance, imitating how a camera focuses.
**Simple:** In a phone's portrait mode, your friend's face stays sharp while the trees behind them turn soft and blurry.

### post-process motion blur
**Meaning:** A temporal or spatial blur that simulates fast movement; often accumulates motion vectors over several frames.
**Usage:** "Motion blur accumulates motion vectors; the accumulation length controls the trail length."
**Related:** motion vectors, history buffer, accumulation, shader pass
**Plain:** An effect applied after the scene is drawn that smears fast-moving things along their path, using how far each pixel moved, sometimes gathered over several frames.
**Simple:** A race car zooms past and its wheels and body leave a streaky smear, like a photo taken from a moving train.

### post-process color grading
**Meaning:** A look-up table (LUT) or color space transform that adjusts the overall mood and consistency of the image.
**Usage:** "Color grading applies a custom LUT; the scene gains a teal-orange cinematic tone."
**Related:** LUT, ACEScg, ODT, input transform
**Plain:** An effect applied after the scene is drawn that changes its colors as a whole, often through a lookup table (a chart mapping each color to a new one), to set mood.
**Simple:** A photo app filter turns a bright beach picture warm orange with teal shadows, making it feel like a movie poster.

### post-process screen-space reflections
**Meaning:** Reflections computed solely from what's visible in the screen-space depth buffer; fast but limited to visible geometry.
**Usage:** "Screen-space reflections reflect the environment; missing geometry causes black holes in the reflection."
**Related:** depth buffer, mirror, roughness, Fresnel
**Plain:** Reflections made only from what is already visible on screen. They are fast, but anything off screen or hidden cannot appear in the reflection.
**Simple:** A puddle reflects the building in view, but where the reflection should show something behind the camera, there is just a dark gap.

### post-process SSAO / HBAO / GTAO
**Meaning:** Screen-space approximations of ambient occlusion that read the depth buffer and darken creases and contact areas. SSAO samples nearby points, while HBAO and GTAO search for the horizon around each pixel and look more accurate.
**Usage:** "Switch from SSAO to GTAO at half resolution, it costs about the same and loses the dirty halos."
**Related:** ambient occlusion, depth buffer, screen-space ambient occlusion, ground-truth ambient occlusion
**Plain:** Quick screen-based ways to darken creases and corners where nearby surfaces block light, imitating soft shadows in tight spots.
**Simple:** The corner where a couch meets the wall looks a bit darker, just like in a real room where less light reaches.

### post-process bloom composer
**Meaning:** A full-screen post-process pass that combines multiple bloom levels (simple, intermediate, strong) into the final image.
**Usage:** "The bloom composer blends three mip levels; the bright areas contribute to the glow cascade."
**Related:** mip levels, luminance threshold, blend, artifact reduction
**Plain:** A full-screen step that blends several bloom glows of different strengths into the final image, so bright spots have layered halos.
**Simple:** A neon sign gets a tight bright glow, a wider softer glow, and a faint large haze, all stacked together.

### post-process tonemapper
**Meaning:** An operator that maps HDR linear light values to SDR 0-1 range; includes Reinhard, ACES, and Filmic curves.
**Usage:** "The ACES tonemapper gives filmic contrast; we avoid clipped highlights and crushed shadows."
**Related:** HDR, SDR, exposure, color space
**Plain:** A step that squeezes very wide brightness values into the range a normal screen can show, using a chosen curve so bright and dark parts both keep detail.
**Simple:** A sunset photo keeps both the glowing sun and the shadowy trees visible instead of a white blob and black blobs.

### post-process lens flare
**Meaning:** A graphical effect that simits light artifacts (streaks, rings) from bright light sources; often uses texture samples from the depth buffer.
**Usage:** "Lens flare renders radial streaks; the intensity is proportional to the light source brightness."
**Related:** bright pass, texture atlas, ghosting, artistic control
**Plain:** An effect that adds streaks and rings around bright lights, imitating the reflections that happen inside a real camera lens.
**Simple:** Looking toward the sun in a racing game, a row of colored circles and a bright streak stretch across the screen.

### post-process vignette
**Meaning:** A darkening of the image periphery that simulates lens characteristics; often used for cinematic framing.
**Usage:** "Vignette darkens the edges; the falloff function creates a smooth transition to the center."
**Related:** falloff, radius, intensity, camera simulation
**Plain:** An effect that darkens the outer edges of the image, imitating real camera lenses and drawing the eye toward the center.
**Simple:** An old photo with dim, shadowy corners, so your gaze naturally lands on the people in the middle.

### post-process chromatic aberration
**Meaning:** A color shift offset that simulates lens imperfections; separates red and blue channels laterally.
**Usage:** "Chromatic aberration offsets the RGB channels; the effect is subtle and removed in VR."
**Related:** color shift, lateral displacement, lens distortion, VR disable
**Plain:** An effect that slightly separates red and blue color layers sideways, imitating an imperfect lens and creating colored fringes along edges.
**Simple:** A dark tree branch against a bright sky shows thin red and blue outlines, like a cheap camera picture.

### post-process sharpening
**Meaning:** A high-pass filter that enhances edge detail; often applied after tone mapping and bloom.
**Usage:** "Sharpening applies a 3x3 kernel; the strength parameter controls the edge enhancement amount."
**Related:** high-pass, edge enhancement, unsharp mask, visual fidelity
**Plain:** A filter that boosts the difference along edges so detail looks crisper, often applied after brightness adjustment and glow effects.
**Simple:** A slightly soft photo of a cat gets its whiskers and fur edges looking sharper after tapping Enhance.

### post-process uprezzing / upscaling
**Meaning:** A super-resolution technique that renders at lower resolution and reconstructs higher detail; includes TAAU, FSR, DLSS, XeSS.
**Usage:** "Upscaling from 1440p to 4K via FSR 2.0; the image quality is nearly native resolution."
**Related:** temporal accumulation, motion vectors, reconstruction, fidelity
**Plain:** The game draws each frame at a lower resolution, then rebuilds a sharper, larger image from it, saving work while keeping the picture detailed.
**Simple:** A small sketch is enlarged onto a poster, and an artist fills in the missing fine lines so it still looks crisp.

### post-process disocclusion handling
**Meaning:** A technique to handle pixels that become newly visible after a camera move; temporal methods must reset or interpolate.
**Usage:** "Disocclusion resets the TAA history; the newly visible area converges over 2 frames."
**Related:** motion vectors, ghosting, history buffer, reset trigger
**Plain:** Handling screen spots that suddenly come into view after the camera moves. Effects that reuse past frames must restart or fill in those spots because no history exists for them.
**Simple:** You step aside and a painting hidden behind a pillar appears; the game has no earlier look at it, so it must draw it fresh.

### post-process ghosting reducer
**Meaning:** A shader technique that minimizes temporal accumulation artifacts; uses a velocity-dependent weighting or bloom reset.
**Usage:** "Ghosting reducer weights samples by velocity magnitude; fast motion gets lower weight to reduce trails."
**Related:** TAA, motion sensitivity, accumulation, stability
**Plain:** A technique that reduces faint trailing copies left by effects that blend past frames, by trusting old frames less when things move fast.
**Simple:** A ball flies across the screen and leaves no blurry ghost trail behind, because older images of it fade out quickly.

### post-process dithering
**Meaning:** Adding a tiny noise pattern to the image before it is reduced to the display's bit depth, which hides visible steps in gradients such as skies and fog. Blue noise is less noticeable than plain random noise.
**Usage:** "The night sky shows bands, so add dithering after tone mapping before we write to 8 bit."
**Related:** banding, dithering, ordered dithering, tone mapping
**Plain:** Adding a tiny, deliberate speckle to the colors so that smooth areas, like skies, don't show visible stripes.
**Simple:** A sunset sky shows ugly color stripes; sprinkling tiny random speckles blends them into one smooth fade.

### depth of field focus plane (focus debug view)
**Meaning:** The distance at which a depth of field effect is perfectly sharp. Many engines can draw it as a colored plane or layer in the view, so artists see which areas will be in focus and which will blur.
**Usage:** "Turn on the focus plane, I think we're focusing on the wall and not on her eyes."
**Related:** depth of field, circle of confusion, focal length, aperture
**Plain:** The exact distance where the game's camera is sharp. A colored guide can show it, so artists see what will be clear and what will be blurred.
**Simple:** A colored line drawn across a garden scene marks the flower bed in focus; everything farther away will look soft.

### post-process material overlay
**Meaning:** A full-screen pass that adds material-specific effects (wear, dirt, decal blending) on top of the base render.
**Usage:** "Material overlay adds dirt masks; the shader blends grunge texture based on world position."
**Related:** world position, tri-planar mapping, decal projection, surface detail
**Plain:** A full-screen step that adds surface effects such as wear, dirt or stuck-on marks on top of the already drawn scene.
**Simple:** A clean new street gets painted over with mud splashes and scuffs, making it look lived-in.

### post-process film grain
**Meaning:** A randomized noise pattern that simulates photographic film; adds organic texture to digital renders.
**Usage:** "Film grain 0.3%; the noise texture is modulated by luminance; the image feels less digital."
**Related:** noise texture, luminance modulation, organic, retro look
**Plain:** An effect that adds a random speckle pattern like old photographic film, giving computer-made images a more natural texture.
**Simple:** A clean, sharp scene gets a faint flickering speckle, like watching an old movie in a cinema.

### post-process anamorphic flare
**Meaning:** A geometric light streak effect that simulates anamorphic lens optics; often combined with lens flare systems.
**Usage:** "Anamorphic flare renders horizontal streaks; the brightness is proportional to the light intensity."
**Related:** lens geometry, streak texture, brightness, artistic
**Plain:** An effect that adds long, usually horizontal light streaks to bright lights, imitating a special wide-screen camera lens.
**Simple:** Car headlights at night stretch into long thin blue lines across the screen, like in an action movie.

### post-process refractive caustics
**Meaning:** A light-focusing effect that simulates light patterns at the bottom of a water glass or pool; computationally expensive.
**Usage:** "Caustics are precomputed and projected; the light patterns dance at the pool bottom."
**Related:** photon mapping, caustic texture, water surface, expensive
**Plain:** An effect that imitates the bright, wavy light patterns made when light bends through water or glass. Doing this accurately takes a lot of computing work.
**Simple:** Sunlight through a swimming pool makes shimmering, wiggly bright lines dance across the tiles at the bottom.

### post-process sub-surface scattering edge
**Meaning:** A rim lighting pass that simulates light penetrating and exiting subsurface materials (skin, wax).
**Usage:** "SSS edge detects the silhouette; the rim glows with a warm subsurface color."
**Related:** rim lighting, diffusion profile, radial fade, skin shading
**Plain:** A step that adds a glow along the edges of soft materials like skin or wax, imitating light that enters the material and comes back out.
**Simple:** A candle's edges glow warmly where light seems to seep through the wax.

### post-process outline / toon shading
**Meaning:** A edge-detection pass that renders a stylized outline around geometry; commonly used for cel-shaded or UI highlighting.
**Usage:** "Outline pass uses the depth buffer; the toon shader renders a solid-color rim around objects."
**Related:** edge detection, sobel, sobel kernel, wireframe
**Plain:** A step that finds the edges of objects and draws a stylized outline around them, used for cartoon looks or to highlight items.
**Simple:** In a cartoon-style game, every character has a thick black outline, like a comic book drawing.

### post-process cel-shading / toon pipeline
**Meaning:** A rendering pipeline that quantizes light levels into discrete steps; produces flat shaded, cartoon-like results.
**Usage:** "Cel-shading quantizes the N dot L into 4 levels; the toon look is achieved without smooth gradients."
**Related:** quantize, N dot L, rim lighting, flat shading
**Plain:** A way of drawing scenes where lighting is cut into a few flat steps instead of smooth shading, giving a cartoon look.
**Simple:** A ball is drawn with just one light patch and one dark patch, no smooth fade between, like an anime frame.

### post-process edge detect / sobel
**Meaning:** A kernel that computes the gradient of the depth or color buffer; highlights geometric boundaries.
**Usage:** "Sobel edge detect highlights object boundaries; the post-process pass renders a wireframe overlay."
**Related:** kernel, gradient, Sobel operator, wireframe
**Plain:** A filter that measures how sharply depth or color changes between neighboring pixels, marking where object boundaries are.
**Simple:** A photo of a coffee mug turns into a black picture with bright white lines only around the mug's outline.

### post-process debug / G-buffer visualizer
**Meaning:** A set of shader passes that visualize intermediate render targets (albedo, normal, depth) for debugging.
**Usage:** "Debug visualizer renders the normal buffer as colors; we spot incorrect tangent space mapping."
**Related:** render target, color mapping, debugging, artist tool
**Plain:** Tools that show the hidden in-between images the game builds while drawing, such as base color, surface direction and depth, to help find mistakes.
**Simple:** A cake maker cuts a slice to check each layer separately and spots that the middle layer is lopsided.

### post-process motion vector pass
**Meaning:** A shader that writes per-pixel motion vectors to a render target; used by TAA, motion blur, and upscaling.
**Usage:** "Motion vectors encode the per-pixel movement; the velocity buffer drives TAA convergence."
**Related:** velocity, history buffer, TAA, blur
**Plain:** A step that records, for every pixel, how far and which way it moved since the last frame. Later effects like blur and upscaling use this.
**Simple:** Each runner in a race photo gets a small arrow showing where they moved since the previous snapshot.

### backface culling (face culling)
**Meaning:** A rasterizer stage that discards triangles facing away from the camera, determined by the winding order of their vertices in screen space. Roughly halves the work for closed meshes; disabled for thin two-sided surfaces like leaves.
**Usage:** "The plane disappears from behind because of backface culling; mark the foliage material two-sided."
**Related:** winding order, culling (frustum culling), rasterization, cull mode mapping (backface culling translation)
**Plain:** A speed trick where the graphics card skips drawing the sides of objects that face away from the viewer, since they can't be seen.
**Simple:** Like a painter skipping the back of a statue that stands against a wall.

### frustum (view frustum)
**Meaning:** The truncated pyramid of space a perspective camera can see, bounded by its near and far clip planes and the sides set by field of view and aspect ratio. Defines the projection and is used to cull objects outside view.
**Usage:** "Shrink the shadow camera's frustum to the play area so we get sharper shadows."
**Related:** culling (frustum culling), near and far clip planes, field of view, model-view-projection (MVP)
**Plain:** The shape of the space a game camera can see, like a pyramid with its tip cut off, pointing out from the camera.
**Simple:** Like a spotlight with a square opening: everything inside its widening beam is seen, everything outside stays dark.

### model-view-projection (MVP) and coordinate spaces
**Meaning:** The chain of transforms a vertex goes through: the model matrix takes object space to world space, the view matrix to camera (view) space, the projection matrix to clip space, then perspective divide and viewport mapping to screen.
**Usage:** "Lighting looks wrong because the normal is in object space while the light is in world space."
**Related:** transform, frustum, vertex shader, homogeneous coordinates
**Plain:** The series of steps that turn a 3D model's points into positions on your flat screen: placing it in the world, viewing it from the camera, then flattening it.
**Simple:** Like placing a toy on a table, walking to a spot to look at it, then taking a photo.

### perspective vs orthographic projection (camera projection)
**Meaning:** The two standard ways a camera maps 3D space onto the screen. Perspective projection shrinks distant objects toward a vanishing point; orthographic projection keeps sizes constant with distance, suiting 2D games, isometric views, UI and CAD.
**Usage:** "Switch the minimap camera to orthographic so buildings don't lean outward at the edges."
**Related:** projection matrix, Field of View (FOV), camera manipulation (fly camera)
**Plain:** Two ways a game camera can show a 3D world on a flat screen. One makes far things look smaller, like real eyes; the other keeps everything the same size.
**Simple:** A photo of railway tracks shows them meeting in the distance; an architect's floor plan draws both rails perfectly parallel.

### projection matrix
**Meaning:** A 4x4 matrix that transforms view-space positions into clip space, encoding field of view, aspect ratio and near and far planes. Combined with model and view matrices it forms the model-view-projection (MVP) transform applied in the vertex shader.
**Usage:** "The depth looks wrong because the projection matrix still uses the old aspect ratio after the resize."
**Related:** perspective vs orthographic projection (camera projection), Field of View (FOV), vertex shader
**Plain:** A small grid of numbers that tells the graphics card how to squash the 3D scene seen by the camera onto the flat screen, including how wide the view is.
**Simple:** Like the lens setting on a camera: the same scene looks wide or zoomed depending on which lens you choose.

### render texture (render to texture, RTT)
**Meaning:** A texture that a camera or render pass draws into instead of the screen, which can then be sampled by other materials. It powers mirrors, minimaps, security-camera screens, portals and many post-processing effects.
**Usage:** "The in-game monitor shows a render texture from the security camera at quarter resolution."
**Related:** render target / framebuffer, planar reflections, post-process screen-space reflections
**Plain:** Drawing a view of the game into a picture instead of onto your screen, so that picture can be shown somewhere else in the game, like on a TV.
**Simple:** A security guard's monitor shows what a hallway camera sees; the picture on the monitor is live, not painted.

### depth testing (z-test, z-buffering)
**Meaning:** The per-pixel check that compares a fragment's depth with the value already stored in the depth buffer and discards it if something closer was drawn. It hides occluded surfaces without sorting opaque geometry.
**Usage:** "Turn off depth writes for the particles but keep depth testing so they still disappear behind walls."
**Related:** depth buffer / depth attachment, transparency sorting, overdraw
**Plain:** For each dot on the screen, the computer remembers how far away the nearest thing is, and skips drawing anything farther behind it.
**Simple:** Painting a scene where you never paint a tree over a house that stands in front of it.

### near and far clip planes (near plane, far plane)
**Meaning:** The two distances that bound a camera's view frustum; geometry closer than the near plane or beyond the far plane is not drawn. Their ratio controls depth precision, so a tiny near value causes z-fighting.
**Usage:** "Set the near plane to 0.1, not 0.001; the distant mountains are z-fighting."
**Related:** frustum (view frustum), z-fighting, depth buffer (depth-stencil buffer), reverse-Z (reversed depth buffer)
**Plain:** The closest and farthest distances a game camera can see. Anything nearer or further than these limits is simply not drawn.
**Simple:** A torch that only lights objects between one step and one hundred steps away.

### render layers and culling masks (camera layers)
**Meaning:** A system for tagging objects with layers and filtering by layer, so each camera or light only renders or affects certain objects, such as a minimap camera seeing only icons.
**Usage:** "Put the first-person arms on their own layer and exclude it from the world camera's culling mask."
**Related:** camera stacking (overlay cameras), render texture (render to texture, RTT), light linking, layer mask
**Plain:** Labels you put on objects so that each camera or light can be told to show or ignore certain groups of them.
**Simple:** Transparent sheets on an overhead projector: choose which sheets each projector shows.

### reverse-Z (reversed depth buffer)
**Meaning:** A depth mapping that stores the near plane as 1 and the far plane as 0 in a floating-point depth buffer. It balances float precision against perspective distribution, nearly eliminating z-fighting at long distances.
**Usage:** "With reverse-Z and a float depth buffer we can push the far plane out to 50 km."
**Related:** depth buffer (depth-stencil buffer), near and far clip planes (near plane, far plane), z-fighting, logarithmic depth buffer
**Plain:** A trick that flips how the graphics card records distance, so faraway objects get much more accurate depth and stop flickering through each other.
**Simple:** Moving a ruler's finest markings to the far end, where measuring was blurriest, instead of where it was already sharp.

### fill rate (pixel fill rate)
**Meaning:** How many pixels per second a GPU can shade and write to render targets. Fill-rate bound scenes slow down with resolution, overdraw and heavy transparency rather than with triangle count.
**Usage:** "We're fill-rate bound; halving the particle overdraw gained more than any mesh LOD."
**Related:** overdraw, overdraw reduction (overdraw optimization, fill-rate optimization), GPU bound, dynamic resolution
**Plain:** How many dots on the screen a graphics card can colour in each second. Higher resolutions and stacked see-through effects use it up fastest.
**Simple:** How fast a painter can cover a wall: bigger walls and more coats take longer.

### quad overdraw (small-triangle inefficiency)
**Meaning:** Wasted pixel shading caused because GPUs shade pixels in 2x2 quads: triangles covering only a few pixels still pay for whole quads, so dense, tiny triangles multiply shading cost. LOD and micro-triangle rasterizers reduce it.
**Usage:** "The quad overdraw view is all red on distant trees; their LODs swap far too late."
**Related:** overdraw, LOD (level-of-detail), fill rate (pixel fill rate), visibility buffer rendering
**Plain:** When triangles are so small they cover only a few screen dots, the graphics card still does work for a block of four, wasting effort.
**Simple:** Buying eggs only by the four-pack, even when the recipe needs just one.

### Gaussian splatting (3D Gaussian splatting, 3DGS)
**Meaning:** A technique that represents a scene as millions of 3D Gaussian blobs with colour, opacity and orientation, fitted from photos, and renders them by sorting and blending splats. It gives photorealistic captured scenes at real-time frame rates.
**Usage:** "We captured the courtyard as a Gaussian splat and render it as the background behind gameplay."
**Related:** photogrammetry, point cloud, radiance field, rasterization
**Plain:** A way of turning photos of a real place into a 3D scene made of millions of soft, coloured blobs that can be viewed from any angle in real time.
**Simple:** Recreating a room by spraying millions of tiny, coloured, fuzzy dots that together look like the real thing.

### stereo rendering (single-pass instanced, multiview)
**Meaning:** Rendering the two eye views needed for VR or AR efficiently, for example drawing both eyes in one pass with instancing or GPU multiview instead of rendering the scene twice.
**Usage:** "Switching to single-pass instanced stereo nearly halved our draw-call cost on the headset."
**Related:** foveated rendering, reprojection for VR (timewarp, spacewarp), draw call, GPU instancing
**Plain:** Drawing the slightly different pictures for each eye in a virtual reality headset, ideally in one go rather than twice.
**Simple:** Taking a photo with a two-lens camera in one click instead of two separate shots.

### foveated rendering (fixed and eye-tracked)
**Meaning:** Rendering at full detail only where the eye looks and at lower resolution or shading rate in the periphery. Fixed foveation assumes the lens centre; eye-tracked foveation follows the gaze, which saves much more GPU time.
**Usage:** "With eye-tracked foveated rendering we can afford the higher resolution on the headset."
**Related:** variable rate shading (VRS), stereo rendering (single-pass instanced, multiview), dynamic resolution, eye tracking
**Plain:** Making only the spot you are looking at sharp and the edges blurrier, which you don't notice but which saves a lot of graphics work, especially in VR.
**Simple:** A painter detailing the face in a portrait but using quick strokes for the background.

### material quality levels (shader LOD, fallback shaders)
**Meaning:** Cheaper variants of materials or shaders selected per platform, quality setting or distance, such as dropping parallax or extra texture layers on low settings or mobile devices.
**Usage:** "On low quality the rock material falls back to a two-texture variant without POM."
**Related:** shader permutations (shader variants), LOD (level-of-detail), scalability settings, GPU bound
**Plain:** Simpler versions of an object's look that the game uses on weaker devices or lower settings so it runs smoothly.
**Simple:** A restaurant that serves the same dish with a simpler garnish when the kitchen is busy.

### camera stacking (overlay cameras)
**Meaning:** Compositing several cameras into one image, with overlay cameras drawn on top of a base camera, for example a separate camera for first-person weapons or 3D UI so they never clip into walls.
**Usage:** "The weapon renders with an overlay camera in the stack, so it never pokes through walls."
**Related:** render layers and culling masks (camera layers), render texture (render to texture, RTT), field of view (FOV)
**Plain:** Using several game cameras at once and layering their pictures, such as one for the world and one for your weapon on top.
**Simple:** Laying a clear sheet with a drawing on top of a photo so both show together.

### logarithmic depth buffer (log depth)
**Meaning:** A technique that writes a logarithmically distributed depth value from the shader instead of standard perspective depth, spreading precision across huge view ranges such as planets plus cockpits. Writing depth per pixel disables early depth testing, so reverse-Z is often preferred.
**Usage:** "For the space scenes we use a logarithmic depth buffer; planets and cockpit both need precision."
**Related:** reverse-Z (reversed depth buffer), z-fighting, near and far clip planes (near plane, far plane), depth buffer (depth-stencil buffer)
**Plain:** Ways to keep the graphics card's distance measurements accurate when a scene contains both very close and very distant objects.
**Simple:** A ruler with millimetre marks up close and kilometre marks far away, so both stay readable.

### primitive topology (triangle list, triangle strip)
**Meaning:** The setting that tells the GPU's input assembly stage how to group vertices into primitives: point lists, line lists or strips, and triangle lists, strips or fans.
**Usage:** "The terrain patches use triangle strips; the index buffer assumes a list, hence the spikes."
**Related:** index buffer, vertex buffer, rasterization, draw call
**Plain:** The rule that tells the graphics card how to join a list of corner points into dots, lines or triangles.
**Simple:** Connect-the-dots: the rule decides whether you join every pair, every three, or each new dot to the last two.

### visibility buffer rendering
**Meaning:** A rendering approach that first writes only triangle and instance IDs per pixel, then reconstructs attributes and shades in a later pass. It decouples geometry from shading cost and suits very dense geometry, as in virtualized-geometry renderers.
**Usage:** "The visibility buffer lets us shade once per pixel no matter how many micro-triangles hit it."
**Related:** deferred rendering (deferred), G-buffer, quad overdraw (small-triangle inefficiency), virtualized geometry
**Plain:** A way of drawing where the game first records which tiny triangle is seen at each screen dot, and only afterwards works out its colour.
**Simple:** Labelling each seat in a theatre with who sits there first, then dressing only the people actually seen.

### neural rendering (neural texture compression, neural shaders)
**Meaning:** Using small neural networks inside the real-time renderer, for example to decompress textures, evaluate complex materials, denoise ray tracing or upscale frames, often accelerated by GPU tensor hardware.
**Usage:** "Neural texture compression cut the material VRAM by half at similar quality."
**Related:** DLSS (deep learning super sampling), denoising, texture compression (BC / ASTC), tensor cores
**Plain:** Using tiny trained AI models inside the graphics process of a game to store textures more compactly, add detail or sharpen images.
**Simple:** A chef who remembers a recipe as a short note and reconstructs the whole dish from it.

### reprojection for VR (timewarp, spacewarp)
**Meaning:** Warping the most recent rendered frame to match the latest head pose (timewarp) or extrapolating motion to synthesize frames (spacewarp), so a VR headset never shows a stale or missing frame, which reduces judder and motion sickness.
**Usage:** "We dipped below 90 fps and spacewarp hid it, but the hands smear."
**Related:** temporal reprojection, frame generation, motion vectors, stereo rendering (single-pass instanced, multiview)
**Plain:** Tricks a virtual reality headset uses to shift or fill in images when the game is late, so the view always follows your head smoothly.
**Simple:** Quickly sliding last second's photo to match where you now look, while the new photo develops.

### portal rendering (render-to-texture portals)
**Meaning:** Rendering a second view of the world through an in-world opening, such as a mirror, window or teleport portal, by drawing from a virtual camera into a render texture or into a stencil-masked region with an oblique near plane.
**Usage:** "The portal uses a stencil pass and an oblique clip plane so geometry behind the exit doesn't leak."
**Related:** render texture (render to texture, RTT), stencil test / stencil buffer, planar reflections, portal culling (cell and portal systems)
**Plain:** Showing another place inside a window or doorway in the game by drawing what a second camera sees there.
**Simple:** A live video screen on a wall showing the room next door, lined up so it looks like a hole.

### pre-rendered backgrounds (FMV, Bink video)
**Meaning:** Using images or video rendered offline instead of real-time geometry, such as painted backgrounds with 3D characters on top, or full-motion video cutscenes played through codecs such as Bink.
**Usage:** "The intro is a pre-rendered Bink video; in-game scenes stay real-time."
**Related:** cutscene (cinematic, in-engine cinematic), video playback, skybox, matte painting
**Plain:** Pictures or videos made ahead of time and played back in the game, instead of being drawn live by the game.
**Simple:** A stage play with a painted backdrop behind the live actors.

### GPU (graphics card)
**Meaning:** The processor that draws the game picture, running thousands of small calculations in parallel for vertices and pixels. Its power and video memory largely set the resolution, effects and frame rate a player can use, so games offer quality settings.
**Usage:** "We're GPU bound at high resolution, turning shadows down helps more than anything on the CPU."
**Related:** VRAM, shader, draw call, GPU bound
**Plain:** GPU means graphics processing unit. It's the chip that paints the game's images, many times per second.
**Simple:** The CPU is a director giving orders. The GPU is a large crew painting millions of tiny squares all at once.

### CPU vs GPU work in games
**Meaning:** The CPU usually runs game logic, AI and much of the physics and prepares draw commands, while the GPU transforms geometry and shades pixels. The slower side limits the frame rate, so optimizing starts by finding which one it is.
**Usage:** "Lowering the resolution did nothing, so it's the CPU, not the GPU."
**Related:** draw call, CPU bound, GPU bound, profiler
**Plain:** The main processor decides what happens in the game, and the graphics chip draws it. Either one can slow things down.
**Simple:** One person writes the orders and another paints the signs. If orders arrive slowly, a faster painter doesn't help.

### graphics API
**Meaning:** The programming interface a game or engine uses to send textures, shaders and draw commands to the GPU through its driver, such as Direct3D, Vulkan, Metal or OpenGL. Which ones exist depends on the platform, so engines often support several.
**Usage:** "The bug only happens on one graphics API, force the other backend and compare."
**Related:** driver, Vulkan, DirectX 12, render backend
**Plain:** API means application programming interface. This one is the agreed set of commands a game uses to talk to the graphics card.
**Simple:** Like the buttons on a printer: your program presses them and doesn't need to know how the inside works.

### DirectX 12 (Direct3D 12, DX12)
**Meaning:** Microsoft's low-level graphics API for Windows and Xbox, part of DirectX. Compared with Direct3D 11 it gives the engine more direct control over memory, synchronization and command recording on several threads, and more responsibility for getting it right.
**Usage:** "Our DX12 path crashes because a texture is read before the barrier transitions it."
**Related:** graphics API, command list, resource barrier, HLSL
**Plain:** It's Microsoft's way for games to control the graphics card very directly on Windows and Xbox.
**Simple:** Like a manual gearbox: you can drive more efficiently, but you can also stall the car.

### Vulkan
**Meaning:** A low-level, cross-platform graphics and compute API from the Khronos Group, used by games on Windows, Linux and Android. The application manages memory, synchronization and command buffers itself, which lowers driver overhead but takes much more code.
**Usage:** "The Vulkan renderer needs a semaphore between acquiring the swapchain image and drawing to it."
**Related:** graphics API, command buffer, SPIR-V, validation layer
**Plain:** Vulkan is a set of detailed commands for graphics chips that works on many kinds of devices.
**Simple:** Like cooking from raw ingredients instead of a ready mix: far more steps, and you decide every one.

### Metal
**Meaning:** Apple's low-level graphics and compute API for its platforms, with its own shading language. Games targeting iPhone, iPad or Mac use it directly or through an engine or translation layer, and it exposes features suited to Apple's tile-based GPUs.
**Usage:** "The shader compiles for Vulkan but the Metal translation fails on this array."
**Related:** graphics API, Metal Shading Language, tile-based GPU, MoltenVK
**Plain:** Metal is how games talk to the graphics chip on Apple devices.
**Simple:** A different power plug for Apple devices: the appliance is the same, but it needs the right plug or an adapter.

### OpenGL (OpenGL ES)
**Meaning:** A long-established cross-platform graphics API, with OpenGL ES as its variant for phones and embedded devices. Many older games and learning tutorials use it. The driver handles much bookkeeping, which is easier to start with but gives less control than Vulkan.
**Usage:** "Keep the OpenGL ES fallback, some old phones have poor Vulkan drivers."
**Related:** GLSL, graphics API, Vulkan, WebGL
**Plain:** OpenGL is an older and widely used way for programs to draw graphics, and a common starting point for learners.
**Simple:** Like an automatic car: fewer things to handle yourself, less say over what happens under the hood.

### rendering pipeline (graphics pipeline)
**Meaning:** The sequence of steps that turns 3D data into pixels: the vertex shader places points, triangles are assembled, clipped and rasterized into fragments, the fragment shader colors them, and depth testing and blending write the result.
**Usage:** "Follow it through the graphics pipeline: vertices look right, so the problem is in the fragment stage."
**Related:** vertex shader, rasterization, fragment shader, depth buffer
**Plain:** It's the assembly line that turns a 3D model into the flat picture on your screen.
**Simple:** First mark the corners, then outline the shape, then color it in, then check what's hidden behind what.

### rendering (render)
**Meaning:** Producing the image for a frame from scene data: meshes, materials, lights and the camera. In games it happens again every frame within a tight time budget, so much of graphics work is choosing what to draw and what to fake.
**Usage:** "Rendering takes most of the frame, mainly shadows and the water pass."
**Related:** rendering pipeline, frame budget, draw call, culling
**Plain:** Rendering is the computer drawing the picture you see from its description of the game world.
**Simple:** Like taking a photo of a toy scene: the toys are the data, and the photo is the rendered picture.

### frame (rendered frame)
**Meaning:** One complete image the game shows. The game updates its state and draws a new frame many times per second, and the time each one takes determines frame rate and smoothness. At 60 frames per second there are about 16.7 milliseconds for each.
**Usage:** "The spike shows up on one frame every few seconds, capture that one."
**Related:** frame rate, frame time, frame budget, vsync
**Plain:** A frame is a single still picture. Showing many of them quickly creates movement.
**Simple:** Like one page of a flipbook: flip fast enough and the drawing seems to move.

### real-time vs offline rendering
**Meaning:** Real-time rendering must finish each image in milliseconds so the player can interact, so games rely on approximations. Offline rendering, used for films and some cutscenes, may spend minutes or hours per image for more accurate light.
**Usage:** "That trailer shot was rendered offline, don't promise the same look in real time."
**Related:** frame budget, path tracing, pre-rendered cutscene, lightmap baking
**Plain:** Games draw pictures instantly as you play. Films can take a very long time for each picture.
**Simple:** A quick sketch made while you watch, compared with an oil painting finished over days.

### fragment (pixel candidate)
**Meaning:** The data the rasterizer creates where a triangle covers a pixel position or sample, with interpolated values such as depth and UVs. It becomes a visible pixel only if it survives tests like depth and stencil, possibly blending with what's there.
**Usage:** "Discard the fragment when the alpha is below the cutoff, so leaves get hard edges."
**Related:** rasterization, fragment shader, depth test, overdraw
**Plain:** A fragment is a possible pixel. It might end up on screen or be thrown away because something is in front.
**Simple:** Like an entry in a contest for one spot on the wall: several may apply, but not all get hung.

### G-buffer (geometry buffer)
**Meaning:** A set of screen-sized images that deferred rendering fills first, holding for each pixel values such as base color, normal, roughness and depth. A later lighting pass reads them, so lighting cost depends on pixels and lights, not on scene geometry.
**Usage:** "Pack roughness and metallic into one channel pair to keep the G-buffer small."
**Related:** deferred rendering, multiple render targets, lighting pass, depth buffer
**Plain:** The game first notes what is at every spot on the screen, and works out the lighting afterwards.
**Simple:** Like a coloring page with notes in each area, "shiny, red, tilted left", which you shade once the lamps are chosen.

### double buffering (front and back buffer)
**Meaning:** Drawing the next image into a hidden back buffer while the display shows the front buffer, then swapping them. This stops players from seeing half-drawn frames, and with vsync the swap waits for the screen's refresh to avoid tearing.
**Usage:** "The flicker is because we draw straight to the front buffer, switch to double buffering."
**Related:** vsync, screen tearing, swap chain, triple buffering
**Plain:** The game paints the next picture out of sight and shows it only once it's finished.
**Simple:** A teacher with two boards writes on the hidden one, then flips it around for the class.

### triple buffering
**Meaning:** Using one front buffer and two back buffers so the GPU can keep drawing while a finished frame waits for the screen's refresh. With vsync it avoids sharp frame rate drops, at the cost of memory and, depending on the present mode, extra input delay.
**Usage:** "Make triple buffering an option, some players would rather have less latency."
**Related:** double buffering, vsync, input lag, swap chain
**Plain:** A third picture in reserve lets the graphics card keep working while it waits for the screen.
**Simple:** A baker with a spare tray can start the next batch while one waits to go into the shop window.

### clear color and clear flags (background clear)
**Meaning:** Before drawing, a render target is usually reset: color to a chosen value, and depth and stencil to defaults. Camera settings often control what gets cleared. Skipping it leaves old content, which shows as smeared trails where nothing new is drawn.
**Usage:** "The weapon camera should clear only depth, otherwise it wipes the whole world behind it."
**Related:** depth buffer, stencil buffer, skybox, render target
**Plain:** Before painting a new picture, the game wipes the canvas, often to a single background color.
**Simple:** Wiping a whiteboard before the next drawing, or else the old lines show through.

### blit (fullscreen copy, full-screen triangle)
**Meaning:** Copying one image into another, often through a shader that can scale or change it. Post-processing typically draws a single triangle large enough to cover the screen, which avoids the diagonal seam work of two triangles.
**Usage:** "Blit the scene texture to the backbuffer at the end, with the color grading in the same pass."
**Related:** post-processing, render target, render pass, fragment shader
**Plain:** A blit copies a whole picture from one place in graphics memory to another, sometimes changing it on the way.
**Simple:** Like photocopying a page and choosing "lighter" or "bigger" on the way through.

### ping-pong buffers (swap textures)
**Meaning:** Two images that take turns as input and output across repeated passes, because a pass usually can't safely read and write the same texture. It's used for multi-step blurs, simulations such as water ripples and other iterative effects.
**Usage:** "Ping-pong between the two targets for each blur iteration."
**Related:** render target, Gaussian blur, compute shader, feedback effect
**Plain:** The game reads from one picture and writes to another, then swaps their roles and repeats.
**Simple:** Copying a drawing onto fresh paper with small changes, then using that copy as the next original.

### multiple render targets (MRT)
**Meaning:** Letting one fragment shader write several output images in the same pass, for example color, normals and material values. It's the usual way to fill a G-buffer without drawing the geometry once per image.
**Usage:** "With MRT we get the normals for outlines for free in the main pass."
**Related:** G-buffer, deferred rendering, render target, fragment shader
**Plain:** One drawing step produces several pictures at once, each holding different information.
**Simple:** Like a form with carbon sheets, except each copy records something different from one pass of the pen.

### indirect draw (GPU-driven rendering)
**Meaning:** A draw command whose arguments, such as vertex and instance counts, are read from a GPU buffer. A compute shader can cull objects and fill that buffer itself, which reduces CPU work for scenes with huge numbers of objects.
**Usage:** "Do the grass culling in compute and issue one indirect draw for the survivors."
**Related:** compute shader, GPU instancing, frustum culling, draw call
**Plain:** The graphics card gets a list it wrote itself that says what to draw, so the main processor has less to do.
**Simple:** The painting crew checks which walls are visible and writes its own work list, without asking the boss each time.

### bindless textures (bindless resources)
**Meaning:** A technique where shaders choose textures or buffers by index from a very large table, not by binding a few to fixed slots before each draw. It cuts state changes and suits GPU-driven rendering, but needs hardware and API support.
**Usage:** "Store a texture index per instance and go bindless, then everything batches together."
**Related:** descriptor, texture atlas, indirect draw, draw call batching
**Plain:** All pictures stay available in one big numbered list, and the shader just picks a number.
**Simple:** A jukebox with every record loaded, so you press a number instead of swapping discs.

### render graph (frame graph)
**Meaning:** A description of a frame's render passes and which resources each reads and writes. From it the engine can order passes, insert barriers, reuse memory for temporary textures and drop passes whose output nobody uses.
**Usage:** "Declare the blur output in the render graph, then it gets aliased with the bloom buffer."
**Related:** render pass, resource barrier, transient resource, render target
**Plain:** It's a plan of all drawing steps and what each needs, so the engine can organize them well.
**Simple:** A cooking plan showing which dish needs which pot, so one pot gets washed and reused.

### geometry pass and lighting pass
**Meaning:** The two main stages of deferred rendering. The geometry pass draws visible objects and stores their surface data in the G-buffer. The lighting pass then computes light per screen pixel from that data, for each light or light group.
**Usage:** "The geometry pass is cheap, the lighting pass is where the two hundred torches hurt."
**Related:** deferred rendering, G-buffer, forward rendering, light culling
**Plain:** First the game records what every visible surface looks like, then it adds the light.
**Simple:** Set up a whole stage first, then switch on the spotlights and only light what the audience can see.

### opaque and transparent pass (render order)
**Meaning:** Engines usually draw solid objects first, often front to back so the depth test skips hidden pixels, and see-through objects afterwards, back to front so blending looks right. Wrong order causes the typical transparency glitches.
**Usage:** "The window disappears behind smoke because both are transparent and sorted by their centers."
**Related:** alpha blending, depth test, transparency sorting, overdraw
**Plain:** Solid things are drawn first, and glass or smoke are layered on top, farthest first.
**Simple:** You place the furniture in a dollhouse first, and only then hang the thin curtains in front.

### painter's algorithm
**Meaning:** Drawing objects from farthest to nearest so that closer ones cover those behind. It's common in 2D layering and transparency, but fails when objects overlap in a cycle or intersect, which is why 3D rendering of solids uses a depth buffer.
**Usage:** "For the 2D village we just sort sprites by their feet and use the painter's algorithm."
**Related:** depth buffer, Y-sorting, draw order, transparency sorting
**Plain:** Things far away are painted first, and nearer things are painted over them.
**Simple:** A painter does the sky, then the mountains, then the tree in front.

### winding order (clockwise, counterclockwise)
**Meaning:** The order in which a triangle's three vertices appear on screen, clockwise or counterclockwise, which the GPU uses to tell front from back. Backface culling discards one side, so a wrong or mirrored order makes surfaces vanish.
**Usage:** "The mirrored mesh looks inside out because the negative scale flipped the winding order."
**Related:** backface culling, vertex, index buffer, normals
**Plain:** By the direction in which a triangle's corners are listed, the computer knows which side faces you.
**Simple:** Numbers on a clear sheet of glass run clockwise from one side and counterclockwise from the other.

### clip space and NDC (normalized device coordinates)
**Meaning:** Clip space is the four-component position a vertex shader outputs, used to cut away what's outside view. Dividing by w gives NDC, a small fixed box that is then mapped to pixels. The depth range and Y direction differ between graphics APIs.
**Usage:** "Depth is broken after porting because one API expects NDC z from zero to one."
**Related:** projection matrix, perspective divide, screen space, vertex shader
**Plain:** These are in-between coordinates, used before positions turn into actual pixels on your screen.
**Simple:** Like fitting every photo into the same square frame first, then enlarging that frame to whatever wall you have.

### screen space (pixel coordinates)
**Meaning:** The 2D coordinate system of the final image, measured in pixels or from 0 to 1. Mouse picking, HUD markers and post-processing work here, and the corner that counts as zero differs between engines and APIs.
**Usage:** "Convert the enemy's position to screen space and put the health bar there."
**Related:** world space, view space, viewport, world to screen projection
**Plain:** These are positions on the flat screen: how far across and how far down or up.
**Simple:** Like seat numbers on a flat cinema chart, no matter how deep the film's scenery looks.

### view space (camera space)
**Meaning:** Coordinates measured relative to the camera, which sits at the origin looking along one axis. The view matrix converts world positions into it. Lighting, fog and screen space effects often calculate here. Which axis points forward depends on the convention.
**Usage:** "Fog should use the distance in view space, not the height in world space."
**Related:** world space, view matrix, projection matrix, clip space
**Plain:** It describes where things are as seen from the camera: to its left, above it or in front of it.
**Simple:** "The chair is two steps ahead of me and one to the right", not "the chair is in the north corner".

### camera field of view (FOV)
**Meaning:** The angle the camera can see, given vertically or horizontally depending on the engine. A wider FOV shows more but distorts the edges, and a narrow one zooms in. PC players often expect a slider, especially in first-person games.
**Usage:** "Add an FOV slider, some testers get motion sick at the narrow default."
**Related:** perspective projection, aspect ratio, motion sickness, frustum
**Plain:** FOV means field of view: how much of the world fits on your screen at once.
**Simple:** Looking through a cardboard tube shows very little. Looking without it shows almost the whole room.

### aspect ratio
**Meaning:** The ratio of screen width to height, such as 16:9 or 21:9. Games have to decide whether wider screens see more, get black bars or crop the view, and the UI needs anchoring so it stays in place.
**Usage:** "On ultrawide the minimap drifts toward the middle, anchor it to the corner."
**Related:** screen resolution, letterboxing, UI anchor, camera field of view (FOV)
**Plain:** It's the shape of the screen: how wide it is compared with how tall.
**Simple:** A square photo and a long panorama of the same view: the shape decides what fits in.

### screen resolution (1080p, 1440p, 4K)
**Meaning:** The number of pixels in an image, such as 1920×1080 (1080p), 2560×1440 (1440p) or 3840×2160 (4K UHD). More pixels look sharper but cost more GPU time and memory, so many games render lower and upscale.
**Usage:** "At 4K the fill rate kills us, render the 3D at 1440p and keep the UI native."
**Related:** render scale, upscaling, fill rate, aspect ratio
**Plain:** Resolution is how many tiny dots make up the picture. More dots show finer detail but take more work.
**Simple:** A mosaic made of more, smaller tiles looks sharper and takes longer to lay.

### depth precision (16, 24 or 32-bit depth)
**Meaning:** How finely the depth buffer can tell distances apart. With perspective projection most precision sits near the camera, so far surfaces can flicker. A larger near plane distance, a deeper format or reversed-Z improves it.
**Usage:** "Push the near plane out a bit, the distant roofs are z-fighting."
**Related:** depth buffer, z-fighting, near plane, reversed-Z
**Plain:** The game stores how far away each dot is, and with too little accuracy far objects start to shimmer.
**Simple:** A ruler with wide marks can't say which of two nearly equal sticks is longer.

### linear depth (linearize depth)
**Meaning:** Converting the value in a perspective depth buffer, which is not spread evenly over distance, into real distance from the camera using the near and far plane settings. Effects like soft particles, fog and depth of field need it.
**Usage:** "The soft edge looks wrong because we're comparing raw depth, linearize it first."
**Related:** depth buffer, view space, near plane, depth of field
**Plain:** The stored depth numbers are stretched unevenly, so the game turns them back into normal distances before using them.
**Simple:** Like reading a thermometer with unevenly spaced marks: convert the reading before you compare two of them.

### warp and wavefront (GPU thread group)
**Meaning:** The batch of threads a GPU core runs in lockstep, called a warp by NVIDIA and a wavefront by AMD, often 32 or 64 wide. When threads in it take different branches, the hardware runs both paths, which wastes time.
**Usage:** "Keep the thread group size a multiple of the wavefront or some lanes sit idle."
**Related:** compute shader, numthreads, branching in shaders, occupancy
**Plain:** The graphics chip works on small teams of pixels or items that all do the same step at the same time.
**Simple:** A rowing crew: everyone strokes together, so if some need to do something else, the rest wait.

### software rasterizer (software renderer)
**Meaning:** A renderer that draws triangles with ordinary CPU code, without using the graphics card's drawing hardware. People write one to learn how projection, rasterization and depth testing work, and engines sometimes use one for special jobs such as occlusion culling.
**Usage:** "I wrote a tiny software rasterizer over the weekend and finally understood perspective correct UVs."
**Related:** rasterization, barycentric coordinates, depth buffer, occlusion culling
**Plain:** It's a program that calculates every dot of a 3D picture itself, mostly as a learning project.
**Simple:** Doing long division by hand: slower than a calculator, but you learn what actually happens.

### raycaster engine (Wolfenstein-style renderer)
**Meaning:** A simple pseudo-3D renderer that casts one ray per screen column across a 2D grid map and draws a wall slice whose height depends on the distance. Early first-person games used it, and it's a popular beginner project.
**Usage:** "The raycaster shows fisheye distortion until you use the perpendicular distance."
**Related:** ray casting, DDA algorithm, tile map, sprite billboarding
**Plain:** It fakes a 3D maze from a flat floor plan by drawing near walls tall and far walls short.
**Simple:** Looking at a map, you measure how far the wall is in each direction and draw a taller strip when it's closer.

### Mode 7
**Meaning:** A Super Nintendo background mode that can rotate and scale one tile layer. Changing its settings on every scanline creates a flat ground stretching into the distance, known from racing games. Developers recreate the look today with a small shader.
**Usage:** "For the world map, let's fake Mode 7 with a perspective shader on one big texture."
**Related:** scanline effect, affine transformation, parallax scrolling, retro rendering
**Plain:** It's an old console trick that tilts a flat picture so it looks like ground stretching away from you.
**Simple:** Tip a printed map away from your eyes and turn it: it starts to feel like driving over it.

### tile-based GPU (mobile tile memory)
**Meaning:** A GPU design common in phones that splits the screen into small tiles and renders each in fast on-chip memory before writing it out. Extra passes that store and reload images cost bandwidth and battery, so mobile renderers avoid them.
**Usage:** "That extra fullscreen pass is painful on a tile-based GPU, merge it into the main one."
**Related:** load and store actions, render pass, overdraw, thermal throttling
**Plain:** Many phone graphics chips draw the screen in small squares, one at a time, to save power.
**Simple:** Tiling a wall while keeping only one section's supplies on your small table. Every trip back to the storeroom costs time.

### load and store actions (render pass load ops)
**Meaning:** Settings for a render pass that say whether the old contents of each target are loaded, cleared or ignored at the start, and kept or discarded at the end. On tile-based GPUs, choosing discard where possible saves much bandwidth.
**Usage:** "Set depth to don't care on store, nothing reads it after this pass."
**Related:** render pass, tile-based GPU, render target, memory bandwidth
**Plain:** The game tells the graphics chip which old pictures it still needs and which it may throw away.
**Simple:** Before washing up, you say which leftovers go back in the fridge and which go in the bin.

### HDR render buffer (R11G11B10, RGBA16F)
**Meaning:** A floating point image format that can store color values brighter than white, used before tone mapping. RGBA16F has an alpha channel and more precision, while R11G11B10 uses half the memory but has no alpha or negative values.
**Usage:** "Bloom clips at one because that buffer is 8-bit, switch it to an HDR format."
**Related:** HDR, tone mapping, bloom, render target
**Plain:** HDR means high dynamic range. This image type remembers very bright light instead of cutting it off at white.
**Simple:** A kitchen scale that still reads correctly with a heavy pot, instead of stopping at its top mark.

### bit depth of render targets (8-bit, 10-bit)
**Meaning:** The number of bits stored per color channel. Eight bits give 256 steps, which can show bands in dark gradients and fog. Ten or more bits give finer steps, and dithering can hide banding when the format stays small.
**Usage:** "The night sky shows stripes, add some dithering or render to a 10-bit target."
**Related:** color banding, dithering, HDR render buffer, gamma correction
**Plain:** It's how many shades of each color the game can store. Too few shades make visible stripes in smooth areas.
**Simple:** A staircase with few tall steps looks jagged. Many small steps look almost like a smooth ramp.

### UI rendering pass (overlay UI)
**Meaning:** Drawing menus, HUD and text after the 3D scene and most post-processing, so they stay sharp and aren't affected by blur or tone mapping. It uses its own camera or canvas and can still run at native resolution when the scene is upscaled.
**Usage:** "The subtitles get blurred by depth of field, move them into the UI pass."
**Related:** HUD, post-processing, render scale, canvas
**Plain:** The buttons and health bars are drawn last, on top of the game world.
**Simple:** Like writing a caption on a printed photo, so the photo's blur doesn't affect your words.

### mesh disappears at screen edge (wrong bounds)
**Meaning:** An object vanishes while still partly visible because culling tests its bounding volume, not its actual triangles. Skinned animation or vertex shader displacement can move vertices outside the stored bounds, so the bounds need to be enlarged or updated.
**Usage:** "The flag pops out at the screen edge, the wind shader moves it past its bounds."
**Related:** frustum culling, bounding box, vertex displacement, skinned mesh
**Plain:** The game thinks the object is off screen because the invisible box around it is too small.
**Simple:** A guard checks only whether your body is in the doorway, decides you've left and switches off the light, though your arm is still inside.

### missing texture (purple checkerboard, pink texture)
**Meaning:** A loud placeholder the engine shows when something fails to load or compile, such as a purple and black checkerboard or solid magenta. It usually points to a wrong path, a file left out of the build or a shader unsupported by the platform.
**Usage:** "Everything is pink in the build, the shader variant must have been stripped."
**Related:** asset pipeline, fallback shader, shader stripping, material
**Plain:** Bright pink or checkered surfaces mean the game couldn't find or use the right picture or shader.
**Simple:** A neon "item missing" card on an empty shelf, ugly on purpose so that someone notices.

### GPU crash (device removed, TDR)
**Meaning:** The graphics device stops responding or is reset, often because a draw or compute job ran too long or accessed memory wrongly. Windows calls its recovery Timeout Detection and Recovery (TDR). Games lose the device and must recreate it or exit.
**Usage:** "We get device removed on one effect, there's a loop in that compute shader that can run forever."
**Related:** driver, validation layer, crash dump, compute shader
**Plain:** The graphics chip gets stuck, so the system restarts it and the game often closes.
**Simple:** A frozen washing machine you have to unplug, losing the load that was running.

### validation layer (Vulkan validation layers)
**Meaning:** An optional layer that checks the game's graphics API calls during development and reports mistakes such as missing synchronization or invalid parameters. Vulkan drivers do little checking themselves, and the layers are turned off in release builds for speed.
**Usage:** "Run it once with validation layers on, the log will name the bad image layout."
**Related:** Vulkan, debug layer, graphics debugger, driver
**Plain:** It's a checker that watches how your program talks to the graphics card and points out mistakes.
**Simple:** A driving instructor with a second brake who comments on errors, and isn't there after you pass.

### LearnOpenGL (graphics programming tutorial)
**Meaning:** A widely used free online tutorial site that teaches graphics programming with OpenGL, starting with a window and a triangle and continuing through lighting and model loading to topics such as physically based rendering (PBR). Its ideas carry over to other APIs.
**Usage:** "Follow LearnOpenGL up to the lighting chapter before you touch our renderer."
**Related:** OpenGL, GLFW, hello triangle, shader
**Plain:** It's a popular website with step-by-step lessons on how to draw 3D graphics with code.
**Simple:** Like a cookbook that starts with boiling an egg and ends with a full dinner.

### hello triangle
**Meaning:** The first exercise in graphics programming: getting a single triangle on screen. It already needs a window, a device or context, vertex data, shaders and a draw call, so success shows that the whole chain works.
**Usage:** "My Vulkan hello triangle is finally up, only took a few hundred lines."
**Related:** rendering pipeline, vertex buffer, shader, Hello World
**Plain:** It's the beginner's first picture: one plain triangle, which proves the setup works.
**Simple:** The first light bulb you wire yourself: small, but the whole circuit has to be right.

### porting Shadertoy shaders (coordinate differences)
**Meaning:** Adapting shaders from the Shadertoy website to an engine: its inputs such as iTime and iResolution must be replaced, and its pixel origin is bottom-left while some targets use top-left. Check the shader's license before shipping it.
**Usage:** "The ported fire burns downward, flip the y coordinate."
**Related:** GLSL, UV coordinates, fragment shader, HLSL
**Plain:** Shader examples from that website need small changes, such as new names and sometimes turning upside down, to work in a game.
**Simple:** Using a recipe from another country: convert the units and check which oven settings mean what.

### wgpu and bgfx (graphics abstraction libraries)
**Meaning:** Libraries that give one interface over several graphics APIs, so the same renderer runs on more platforms. wgpu is a Rust implementation based on the WebGPU standard, and bgfx is a C++ library with its own shader tooling.
**Usage:** "Write the renderer against wgpu and we get desktop and browser from one codebase."
**Related:** graphics API, WebGPU, render backend, Vulkan
**Plain:** These are helper libraries: you write your drawing code once, and they translate it for different systems.
**Simple:** A universal travel adapter: one plug on your side, many socket types on the other.

### GLFW and window creation (GLFW, GLAD)
**Meaning:** GLFW is a small library that opens windows, creates OpenGL contexts and reads input across desktop systems, and it also works with Vulkan. GLAD is a loader that fetches the OpenGL function addresses. Custom engines and tutorials often pair them.
**Usage:** "Black screen and a crash on the first gl call usually means GLAD wasn't loaded after the context."
**Related:** OpenGL, SDL, hello triangle, input handling
**Plain:** These are helpers that open the game's window and connect your code to the graphics functions.
**Simple:** Before you can paint, someone has to set up the easel and open the paint tubes.
