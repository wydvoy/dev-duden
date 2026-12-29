### RHI (render hardware interface)
**Meaning:** The thin abstraction over GPU driver APIs (Direct3D, Vulkan, Metal, OpenGL) that exposes device, command queues, swapchains, and resources in a hardware-agnostic way.
**Usage:** "The RHI layer translates our API calls to the appropriate DX12/Vulkan commands."
**Related:** graphics API, swapchain, command queue, resource
**Plain:** A thin layer that hides the differences between graphics programming interfaces (the ways programs command the graphics chip) such as Direct3D, Vulkan and Metal. The rest of the engine uses one common set of commands.
**Simple:** A universal travel adapter: your charger plugs into the same adapter whether the wall socket is British, American or European.

### graphics abstraction layer (GAL)
**Meaning:** A higher-level wrapper around the RHI that provides unified types and functions for rendering resources, independent of the underlying API.
**Usage:** "We use the GAL to create buffers and textures without knowing if we're on DX12 or Vulkan."
**Related:** RHI, renderer, resource, API bridge
**Plain:** A higher-level layer built on top of the render hardware interface. It gives the engine one consistent set of types and functions for graphics resources, whichever graphics interface runs underneath.
**Simple:** A TV remote with simple buttons like Play and Volume that works the same no matter which brand of TV is behind it.

### frame graph (FG)
**Meaning:** A dependency graph of render passes that the engine generates each frame; encodes resource usage and insertion points for custom render logic.
**Usage:** "The frame graph schedules G-buffers, shadows, and post-process in the correct order."
**Related:** render pass, resource barrier, pass dependency
**Plain:** A map, built fresh each frame, of the drawing steps and which images and data each one uses. It shows the order they must run in and where custom drawing steps can be added.
**Simple:** A recipe card for each meal listing every step, which bowls it uses, and where you can add your own topping.

### render pass (pass)
**Meaning:** A unit of rendering work that reads/writes a set of resources; bounded by begin/end markers and can have associated load/store actions.
**Usage:** "Each forward+ render pass clears its G-buffer attachments before shading."
**Related:** frame graph, resource barrier, load action, store action
**Plain:** One chunk of drawing work that reads and writes a known set of images or data. It has clear start and end points, with rules for what happens to those images when it begins and finishes.
**Simple:** Painting one coat on a wall: you start with a primed wall, finish the coat, and leave it to dry.

### resource barrier (barrier)
**Meaning:** A command that transitions a resource between layouts or states (e.g., general -> render target) before the next pass uses it.
**Usage:** "Insert a barrier after the G-buffer to transition depth to shader-read."
**Related:** frame graph, render pass, state transition, GPU resource
**Plain:** A command telling the graphics chip that an image or data block is switching roles, such as from being drawn into to being read from, so the next step uses it correctly.
**Simple:** Flipping a café sign from 'Kitchen prep' to 'Open' before customers come in.

### shader permutation management (perm)
**Meaning:** The strategy of generating or selecting shader variants based on enabled features (LOD, shadows, skinning, etc.) to avoid pipeline state changes.
**Usage:** "The perm generator emits DX12 root signatures for all feature combinations."
**Related:** shader, pipeline state, feature set, compile cache
**Plain:** Deciding how to create or pick the right version of a shader (a small program run on the graphics chip) for each mix of features, like shadows or animated characters.
**Simple:** A sandwich shop keeps pre-made versions with and without cheese, so the right one is ready for each order.

### GPU resource lifetime (gpu resource life)
**Meaning:** The allocation, usage, and deallocation cycle of GPU memory (buffers, textures, images); managed via heaps, allocators, or explicit barriers.
**Usage:** "Track GPU resource lifetime to avoid stale heap references across frames."
**Related:** RHI, memory allocator, command queue, swapchain
**Plain:** How memory on the graphics chip is set aside, used and released for things like images and data blocks. Engines manage this with memory pools, memory managers or explicit commands.
**Simple:** A rented storage locker: you sign for it, fill and use it, then clear it out and return the key.

### swapchain management (swapchain)
**Meaning:** The creation, presentation, and reconstruction of the chain of back buffers used for frame rendering vs. VSync/present interval control.
**Usage:** "Recreate the swapchain on window resize; keep the old buffers until the new chain is ready."
**Related:** RHI, back buffer, present, VSync
**Plain:** Creating, showing and rebuilding the set of images that take turns being drawn and displayed, and controlling how showing them lines up with the screen's refresh.
**Simple:** Two flip-book pages: you draw on one while the viewer looks at the other, then you swap them.

### PC display/output handling (display output)
**Meaning:** The handling of monitor enumeration, resolution modes, refresh rates, HDR signaling and color space conversion for PC output.
**Usage:** "Enumerate available display modes and select the one matching the user's desktop resolution."
**Related:** RHI, swapchain management, HDR output, color space
**Plain:** Dealing with PC screens: finding connected monitors and their available resolutions and refresh rates, and handling extra-bright high-range color signals and color conversions.
**Simple:** Plugging a laptop into a TV, the game notices the TV, its sharpest picture size, and its brighter colors.

### device object (device)
**Meaning:** The central GPU abstraction representing the graphics hardware (VkDevice, ID3D12Device); all resources and commands are created through it.
**Usage:** "Create the device object once at startup and keep it alive for the engine's lifetime."
**Related:** RHI, graphics abstraction layer, command queue, adapter
**Plain:** The main object that stands for the graphics hardware inside the program. Every image, data block and command for the graphics chip is created through it.
**Simple:** A printer's control panel: every print job, paper choice and setting you make goes through it.

### adapter (GPU adapter)
**Meaning:** The physical GPU enumerated from the driver, with vendor, memory and feature info used to pick and validate hardware.
**Usage:** "Query the adapter's feature levels before creating any resources."
**Related:** device object, RHI, feature levels, explicit multi-GPU
**Plain:** A physical graphics chip as reported by its driver, with details like maker, memory size and supported features. Programs use this to pick a suitable graphics chip and check it can run them.
**Simple:** Checking the specs on each car at a rental desk, then choosing one big enough and with automatic gears.

### command list (command buffer)
**Meaning:** A recorded sequence of GPU commands built on the CPU and later submitted; recording happens into command lists per frame.
**Usage:** "Record the shadow pass into its own command list to submit it separately."
**Related:** command queue submission, render pass, frame graph, multithreaded command recording
**Plain:** A list of drawing commands written up by the main processor and sent to the graphics chip later. Fresh lists are recorded each frame.
**Simple:** Writing a full shopping list at home, then handing it to someone who does all the shopping in one trip.

### command queue submission (queue submit)
**Meaning:** Handing recorded command lists to the GPU queue for execution, with semaphores ordering present and compute work.
**Usage:** "Queue submit waits on the presentation semaphore before executing the frame's lists."
**Related:** command list, swapchain management, GPU timestamp, present interval
**Plain:** Handing finished command lists to the graphics chip's queue to run. Signals between them make sure things like drawing and showing the frame happen in the right order.
**Simple:** Dropping completed order tickets into a kitchen window, with notes saying the soup must go out before the main course.

### multithreaded command recording
**Meaning:** Recording command lists on worker threads in parallel, with the render thread only executing or submitting them.
**Usage:** "Multithreaded command recording keeps the render thread free while six workers record passes."
**Related:** command list, job system, render thread, frame graph
**Plain:** Several worker threads write command lists for the graphics chip at the same time. The render thread then only sends the finished lists on.
**Simple:** Several waiters each write up their own table's order, and one runner carries all the slips to the kitchen.

### pipeline state object (PSO)
**Meaning:** A precompiled bundle of full graphics pipeline state (shaders, blend, raster, topology) validated and created up front.
**Usage:** "Cache PSOs so we don't recompile pipeline state on every state change."
**Related:** shader permutation management, pipeline cache, RHI, rasterizer state
**Plain:** A bundle of all the settings for how something gets drawn, including its shaders and how colors blend, checked and prepared ahead of time instead of while drawing.
**Simple:** A preset on a camera that saves lens, flash and color settings together, so one tap sets everything.

### pipeline cache
**Meaning:** Serialized compiled pipeline state stored on disk so subsequent runs skip expensive driver-side PSO compilation.
**Usage:** "Ship the pipeline cache with the game; first launch after install is smooth."
**Related:** PSO, shader compilation, frame pacing, asset pipeline
**Plain:** Prepared drawing setups are saved to disk, so the next time the game runs it can load them instead of slowly preparing them again.
**Simple:** Saving your favourite pizza order in the app, so next time you tap once instead of choosing every topping.

### descriptor binding (descriptor sets, root signatures)
**Meaning:** The declaration of how shaders access resources (uniform buffers, textures, samplers) via descriptor sets (Vulkan) or root signatures (DX12).
**Usage:** "Update the descriptor binding each frame with the new camera and material buffers."
**Related:** uniform buffer, storage buffer, PSO, RHI
**Plain:** Describing how shaders (small programs run on the graphics chip) find the images and data they use. Vulkan and DirectX 12 each have their own form for these descriptions.
**Simple:** A seating chart telling each guest which table and chair is theirs before they arrive.

### buffer object (vertex/index buffers)
**Meaning:** GPU memory blocks holding vertex attribute or index data used by the pipeline during draw calls.
**Usage:** "Upload the mesh vertex buffer to a GPU-visible heap at load time."
**Related:** RHI, GPU memory heaps, staging buffer, texture object and view
**Plain:** Blocks of graphics-chip memory holding the corner points of shapes and the order in which to join them, used whenever something is drawn.
**Simple:** A connect-the-dots sheet: a list of dots, plus the numbers telling you which dot connects to which.

### uniform buffer (UBO, constant buffer)
**Meaning:** A small GPU buffer holding per-draw or per-frame scalar data (matrices, lights) bound to shader stages.
**Usage:** "Pack the view-projection matrix into the uniform buffer each frame."
**Related:** descriptor binding, storage buffer, GPU memory heaps, frame graph
**Plain:** A small block of graphics-chip memory holding values that stay the same for one object or one frame, like positions or lights, readable by shaders.
**Simple:** A note taped to every painter's easel: 'sun from the left, warm light', the same for the whole picture.

### storage buffer (SSBO)
**Meaning:** A large read/write GPU buffer enabling GPU-driven workloads like culling, particle simulation and indirect draws.
**Usage:** "The GPU writes visible object indices into a storage buffer for indirect draws."
**Related:** GPU-driven rendering, bindless rendering, buffer object, compute shader
**Plain:** A large block of graphics-chip memory that shaders can both read and write. It lets the graphics chip do work itself, like moving particles or deciding what to draw.
**Simple:** A shared whiteboard where the art team both reads instructions and writes back updates without asking the manager.

### texture object and view
**Meaning:** A texture separates raw GPU memory (texture object) from the typed view (image view, RTV, SRV) shaders and passes use it with.
**Usage:** "Create one texture object and alias views for depth, color and sampling."
**Related:** render target view, resource aliasing, sampler object, RHI
**Plain:** An image on the graphics chip is split into its raw memory and one or more views. Each view describes how a shader or drawing step should read or write that memory.
**Simple:** One sheet of paper can be used as a drawing canvas or as a tracing page, depending on how you hold it.

### sampler object
**Meaning:** GPU state defining filtering, addressing and comparison behavior applied when a texture is sampled.
**Usage:** "Reuse one linear-wrap sampler across all material textures."
**Related:** texture object and view, descriptor binding, filtering
**Plain:** Settings on the graphics chip that control how an image is read: how its pixels are blended, what happens past its edges, and how values are compared.
**Simple:** Zooming into a photo: you choose whether it looks smooth and blurry or blocky and sharp.

### render target view (RTV) and depth-stencil view (DSV)
**Meaning:** Typed views onto color and depth/stencil surfaces that passes write into, defining format and dimensions.
**Usage:** "Attach the RTV and DSV to the pass before issuing draws."
**Related:** framebuffer, texture object and view, render pass, depth-stencil state
**Plain:** Two views tell the graphics card where and how to store a picture. One handles color. The other tracks distance and can mark which parts of the picture may be drawn over.
**Simple:** You draw a mirror. The first view stores colors. The second records how close the mirror is and limits the reflection to its outline.

### framebuffer (render pass attachment)
**Meaning:** The collection of color, depth and resolve attachments a pass renders into, described by their formats and samples.
**Usage:** "The framebuffer declares eight-bit color plus 24-bit depth attachments."
**Related:** render target view, load/store action, MSAA, render pass
**Plain:** The set of images a drawing step draws into, such as color, depth (how far away each pixel is) and final combined results, described by their formats and samples.
**Simple:** An artist's easel holding a color canvas plus a tracing sheet that marks how far away each object is.

### load/store action
**Meaning:** Per-attachment hints telling the GPU whether to clear, load existing content or discard/resolve data at pass boundaries, enabling tile-memory optimization.
**Usage:** "Set store-action discard on the transient G-buffer to keep it on tile memory."
**Related:** framebuffer, render pass, bandwidth, load action
**Plain:** Before and after each drawing step, the game tells the graphics chip (the part that draws images) whether to wipe each image, keep its old contents, or throw it away, so it can skip slow memory work.
**Simple:** A painter is told: start this canvas blank, and toss the rough sketch afterward. No time wasted carrying the sketch to storage.

### multisample anti-aliasing (MSAA)
**Meaning:** Hardware edge antialiasing that samples coverage per pixel, resolved to a single-sample target at pass end.
**Usage:** "Four-sample MSAA with a resolve attachment gives clean edges cheaply."
**Related:** framebuffer, load/store action, render target view, bandwidth
**Plain:** The graphics hardware checks several spots inside each pixel to see how much of it a shape's edge covers, then blends them into one color per pixel when the step ends. Jagged edges look smoother.
**Simple:** A pixel half covered by a red roof and half by blue sky becomes purple-ish, so the roof edge looks smooth instead of stair-stepped.

### depth-stencil state
**Meaning:** Pipeline configuration controlling depth testing, writing, comparison function and stencil operations.
**Usage:** "Disable depth writes for transparents but keep depth testing on."
**Related:** PSO, blending state, render target view, rasterizer state
**Plain:** A group of settings that decides how the graphics chip checks which surface is in front, whether it records new distances, how it compares them, and how it uses a mask (stencil) to allow or block drawing.
**Simple:** A wall stands in front of a crate. The setting makes the game hide the crate behind it instead of painting it on top.

### blending state
**Meaning:** Pipeline configuration defining how source and destination colors combine (alpha blend, additive, multiply) per attachment.
**Usage:** "Switch blending state to additive for the glow pass."
**Related:** PSO, depth-stencil state, render pass, transparency
**Plain:** Settings that decide how a new color being drawn combines with the color already on screen, such as see-through mixing, adding brightness together, or multiplying to darken, chosen separately for each image being drawn.
**Simple:** A glowing torch drawn over a dark cave adds its light to the rock behind it, making the spot brighter instead of covering it.

### rasterizer state
**Meaning:** Pipeline configuration for cull mode, front/back face winding, polygon mode and viewport/scissor setup.
**Usage:** "The rasterizer state enables back-face culling for opaque meshes."
**Related:** PSO, depth-stencil state, blending state, render pass
**Plain:** Settings that control how triangles become pixels: whether faces pointing away are skipped, which way round counts as the front, whether shapes are filled or outlined, and which screen area is drawn.
**Simple:** The back sides of a sealed box can never be seen, so the game skips painting them and saves effort.

### shader stage
**Meaning:** A programmable point in the graphics pipeline (vertex, hull, domain, geometry, mesh, fragment/pixel, compute) each running its own shader program.
**Usage:** "Move the lighting math into the mesh shader stage to cut vertex work."
**Related:** shader compilation, PSO, compute shader, shader permutation management
**Plain:** One step in the graphics process where a small program (a shader) runs on the graphics chip. Each step, such as positioning corners or coloring pixels, runs its own program.
**Simple:** A car factory line: one station places the parts, a later station paints them. Each station follows its own instruction card.

### shader compilation (DXC, SPIR-V)
**Meaning:** Translating shader source into GPU-targetable bytecode (DXC/HLSL, SPIR-V) ahead of time or at runtime with caching.
**Usage:** "Precompile all shaders with DXC at build time and embed the binaries."
**Related:** PSO, pipeline cache, shader variant explosion, stutter
**Plain:** Turning the written code of small graphics programs (shaders) into a compact form the graphics chip can run, either before the game ships or while it runs, saving the results to avoid repeating the work.
**Simple:** A recipe written in English is translated into the kitchen's own shorthand once, then kept, so cooks never wait for translation again.

### shader variant explosion
**Meaning:** The combinatorial growth of shader permutations when many features multiply together, causing build bloat and PSO compile stalls.
**Usage:** "Cut shader variant explosion by folding fog and fog-color into one keyword."
**Related:** shader permutation management, pipeline cache, PSO, shader compilation
**Plain:** When many on/off graphics features can be combined, the number of program versions multiplies. Building them all bloats the game and causes pauses while new versions are prepared.
**Simple:** A burger shop offering every mix of ten toppings would need over a thousand pre-made burgers. The kitchen drowns in prep work.

### flip model (flip vs blit)
**Meaning:** A present mode where the app rotates through OS-owned back buffers, the low-overhead Windows default; blit copies to a scanout target instead.
**Usage:** "Use flip model present; fall back to blit only for legacy borderless needs."
**Related:** swapchain management, present interval, frame pacing, triple buffering
**Plain:** A way of showing frames where the game takes turns drawing into screen images owned by the operating system, which simply swaps the finished one onto the display. The older blit way copies each frame instead.
**Simple:** Two whiteboards: draw on one while the class views the other, then swap them, instead of copying your drawing onto the viewed board.

### present interval (vsync)
**Meaning:** The presentation timing mode (wait for vertical blank, immediate, or targeted) controlling tearing, latency and framerate caps.
**Usage:** "Present interval one gives us low latency without tearing."
**Related:** swapchain management, flip model, frame pacing, triple buffering
**Plain:** A setting for when finished frames reach the screen: wait for the monitor's next refresh, show immediately, or aim for a set pace. This trades off torn images, delay and maximum frame rate.
**Simple:** Waiting for the monitor's refresh keeps the picture whole; showing frames instantly can cut a car in half, top and bottom slightly mismatched.

### triple buffering
**Meaning:** Keeping three or more back buffers so the GPU can render the next frame while one is queued and one is displayed, hiding stalls.
**Usage:** "Triple buffering lets the GPU run ahead when vsync jitters."
**Related:** swapchain management, frame queue depth, present interval, flip model
**Plain:** Keeping at least three screen images so the graphics chip can draw the next frame while one waits in line and another is on screen. This hides pauses when timing gets uneven.
**Simple:** Three plates at a buffet: one being eaten from, one ready on the counter, one being filled in the kitchen. Nobody waits.

### frame queue depth
**Meaning:** How many completed frames the GPU may run ahead of presentation; too deep adds latency, too shallow risks stalls.
**Usage:** "Cap frame queue depth at two to keep input latency predictable."
**Related:** triple buffering, present interval, frame pacing, swapchain management
**Plain:** How many finished frames the graphics chip may get ahead of what is shown. Too many adds delay between your input and the screen; too few risks pauses.
**Simple:** A long line of finished pictures waiting means your jump button shows up late; a very short line risks the screen briefly freezing.

### HDR output
**Meaning:** Signaling and rendering to high-dynamic-range display standards (ST 2084, HLG) with metadata and extended luminance.
**Usage:** "Detect HDR output support and enable the scRGB path on compatible displays."
**Related:** color space, swapchain management, tonemapping, PC display/output handling
**Plain:** Drawing and sending images to screens that support high dynamic range, with extra information so the screen can show much brighter highlights and a wider range between dark and bright.
**Simple:** On a supporting TV, the sun in a game glows dazzlingly bright while shadows under trees still show detail.

### color space (gamma, scRGB)
**Meaning:** The numeric encoding of colors (sRGB, linear, scRGB) and conversion points where the pipeline must convert correctly.
**Usage:** "Sample textures as sRGB and keep lighting math in linear space."
**Related:** HDR output, render target view, PC display/output handling, tonemapping
**Plain:** The number system used to store colors, such as screen-ready or straight-light-amount values. The graphics process must convert between them at the right points, or colors and lighting come out wrong.
**Simple:** Mixing paint using a recipe in cups when the paint is measured in spoons gives the wrong shade. Convert first, then mix.

### dynamic resolution scaling
**Meaning:** Adjusting internal render resolution up or down to hold a framerate target, then upsampling to the display resolution.
**Usage:** "Dynamic resolution scaling dropped us to 85% during heavy combat."
**Related:** frame pacing, present interval, frame timing budget, upscaling
**Plain:** The game raises or lowers how many pixels it draws behind the scenes to keep a steady frame rate, then stretches the image to fit the screen.
**Simple:** During a huge explosion, the game quietly draws a slightly smaller picture and stretches it, so movement stays smooth.

### explicit multi-GPU (mGPU)
**Meaning:** Using multiple GPUs via explicit multi-adapter APIs, splitting frames or alternate-frame rendering across devices.
**Usage:** "Explicit multi-GPU lets the test rig combine two cards for headroom."
**Related:** adapter, device object, command queue submission, frame pacing
**Plain:** The game directly controls two or more graphics chips, splitting parts of a frame between them or letting them take turns drawing whole frames.
**Simple:** Two artists share a comic: one draws odd pages, the other even pages, so the book finishes faster.

### GPU timestamp (timestamp queries)
**Meaning:** GPU-side timing marks written by timestamp queries to measure per-pass GPU duration without CPU round trips.
**Usage:** "GPU timestamps show the shadow pass takes 2.1 ms on this card."
**Related:** profiling, command queue submission, frame graph, render capture
**Plain:** The graphics chip writes down time marks as it works, so developers can measure how long each drawing step takes without asking the main processor to check in between.
**Simple:** A runner's watch records each lap automatically, so the coach sees lap times later without stopping the runner.

### resource aliasing (suballocation)
**Meaning:** Overlapping multiple resources into shared memory regions whose lifetimes don't intersect, cutting total VRAM use.
**Usage:** "Resource aliasing fits the whole G-buffer set into one 16 MB allocation."
**Related:** GPU resource lifetime, GPU memory heaps, texture object and view, bandwidth
**Plain:** Several pieces of graphics data share the same memory space, as long as they are never needed at the same time. This lowers the total graphics memory used.
**Simple:** A meeting room hosts the morning class, then the afternoon club. One room serves both because they never overlap.

### GPU memory heaps (upload heap, default heap)
**Meaning:** Named memory pools with different access characteristics (upload heaps are CPU-writable, default heaps GPU-optimized) chosen per resource usage.
**Usage:** "Put dynamic meshes in the upload heap and static textures in the default heap."
**Related:** staging buffer, GPU resource lifetime, buffer object, resource aliasing
**Plain:** Named pools of memory with different strengths: some the main processor can write into easily, others fastest for the graphics chip. Each piece of data goes in the pool that suits how it is used.
**Simple:** Groceries you change daily stay on the counter; things you use constantly but never change go in the handy fridge shelf.

### staging buffer
**Meaning:** A CPU-accessible buffer used to stage data before copying it to GPU-only memory, often with async transfer.
**Usage:** "Fill the staging buffer on a worker thread, then copy-upload during the frame."
**Related:** GPU memory heaps, buffer object, async compute, readback
**Plain:** A holding area the main processor can write into. Data is placed there first, then copied into memory only the graphics chip uses, often in the background.
**Simple:** Packages wait on the loading dock before the truck moves them into the locked warehouse.

### readback
**Meaning:** Copying GPU results (picking buffers, occlusion results, GPU culling output) back to CPU memory, usually one or more frames delayed.
**Usage:** "Readback gives us the click-picked entity id a frame later."
**Related:** occlusion query, staging buffer, GPU-driven rendering, GPU timeline
**Plain:** Copying results the graphics chip produced, such as which object is under the mouse, back to the main processor's memory. The answer usually arrives a frame or more later.
**Simple:** You click a tree; the game learns which tree it was a moment later, after the answer comes back from the drawing side.

### async compute
**Meaning:** Running compute and graphics work concurrently on separate queues or interleaved, using shader cores the rasterizer leaves idle.
**Usage:** "Async compute overlaps the particle simulation with the opaque pass."
**Related:** command queue submission, compute shader, storage buffer, bandwidth
**Plain:** Running general calculations at the same time as drawing work, using parts of the graphics chip that drawing leaves idle.
**Simple:** While the oven bakes bread, the cook uses the empty stovetop to make soup instead of waiting.

### bindless rendering
**Meaning:** A scheme where shaders index resources from large GPU-resident tables instead of binding per-draw descriptors, enabling massive scene counts.
**Usage:** "Bindless rendering removes per-draw descriptor updates entirely."
**Related:** descriptor binding, storage buffer, GPU-driven rendering, RHI
**Plain:** Instead of attaching each texture or data set before every draw, all of them sit in big tables on the graphics chip and the drawing programs look up what they need by number.
**Simple:** Instead of handing a chef each ingredient per dish, the whole pantry is labeled and the chef grabs item 42 directly.

### GPU-driven rendering (GPU culling, indirect draw)
**Meaning:** Moving scene management to the GPU (culling, LOD selection, draw command generation) with the CPU issuing few or indirect draws.
**Usage:** "GPU-driven rendering keeps the CPU at one indirect dispatch regardless of object count."
**Related:** storage buffer, occlusion query, readback, bindless rendering
**Plain:** The graphics chip itself decides which objects are visible, picks their detail level and writes its own draw commands. The main processor only sends a few general orders.
**Simple:** A manager says once, "paint whatever the customer can see," and the painters sort out every wall themselves.

### occlusion query
**Meaning:** A GPU query counting pixels that pass the depth test, telling the CPU whether an object was visible last frame.
**Usage:** "Occlusion queries cull the buildings hidden behind the hill."
**Related:** GPU-driven rendering, spatial culling, readback, profiling
**Plain:** The graphics chip counts how many pixels of an object passed the in-front check, telling the main processor whether the object was visible in the previous frame.
**Simple:** A house behind a hill showed zero pixels last frame, so the game skips drawing it next time.

### ray tracing pipeline
**Meaning:** The hardware RT pipeline (BLAS/TLAS, ray generation, hit groups) used for reflections, shadows, AO and GI.
**Usage:** "Build the TLAS each frame and run the ray tracing pipeline for reflections."
**Related:** RHI, shader stage, acceleration structure, render pass
**Plain:** The hardware process for tracing light rays through the scene, using organized lists of shapes and programs that run when a ray hits something, to produce reflections, shadows and realistic lighting.
**Simple:** A puddle in the game shows the street lamp and passing car mirrored in it, because the game followed light bouncing off the water.

### render capture (API debugging)
**Meaning:** Recording a frame's API calls (RenderDoc, PIX) for offline inspection of passes, resources and state.
**Usage:** "Take a render capture of the glitched frame and step through the passes."
**Related:** render pass, profiling, command list, GPU timestamp
**Plain:** Recording every graphics command in one frame with a tool, so a developer can later step through each drawing step and inspect what was drawn and how.
**Simple:** A glitchy frame is saved like a recipe card, so you can replay each cooking step and spot where it went wrong.

### draw call
**Meaning:** One CPU-to-GPU command submitting geometry with its bound state; the unit engines batch and minimize for performance.
**Usage:** "Merge the props into one material to cut the draw call count."
**Related:** GPU instancing, PSO, bindless rendering, GPU-driven rendering
**Plain:** One command from the main processor telling the graphics chip to draw a set of shapes with its current settings. Engines group and reduce these because each one costs time.
**Simple:** Mailing a hundred letters in one big envelope instead of a hundred separate trips to the post office.

### GPU instancing
**Meaning:** Drawing many copies of the same geometry with per-instance data in one or few calls, cutting state changes and CPU work.
**Usage:** "GPU instancing renders the whole forest in a single call."
**Related:** draw call, storage buffer, GPU-driven rendering, buffer object
**Plain:** Drawing many copies of the same shape in one or a few commands, each copy with its own position or color, which saves the main processor a lot of work.
**Simple:** One stamp pressed with a list of spots prints a whole forest of identical trees, each in its own place.

### transparency sorting
**Meaning:** Ordering transparent draws back-to-front (per-object or per-pixel) so blended layers composite correctly.
**Usage:** "Transparency sorting flips the order when the camera crosses the glass."
**Related:** blending state, render pass, draw call, depth-stencil state
**Plain:** Ordering see-through objects from farthest to nearest before drawing them, so layered glass, smoke or water mix in the correct order.
**Simple:** Look through a green window at a red bottle: draw the bottle first, then the window over it, or the colors look wrong.

### tonemapping
**Meaning:** Mapping HDR scene-referred colors to display-referred output, controlling contrast, exposure and highlight rolloff.
**Usage:** "Tonemapping with a filmic curve keeps the sunset highlights from clipping."
**Related:** HDR output, color space, post-processing, render target view
**Plain:** Converting the very wide brightness range of a rendered scene into what a normal screen can show, controlling contrast, overall brightness, and how bright highlights fade instead of turning flat white.
**Simple:** A sunset that would blind your eyes is squeezed so the sky glows orange on your phone without becoming a white blob.

### post-processing
**Meaning:** Full-screen effects applied after the scene pass (bloom, depth of field, color grading, AA) as chained passes.
**Usage:** "The post-processing chain runs bloom before the final grade."
**Related:** tonemapping, render pass, framebuffer, dynamic resolution scaling
**Plain:** Effects applied to the whole finished image after the scene is drawn, such as glow, background blur, color tuning or edge smoothing, done one after another.
**Simple:** Like adding a photo filter: take the picture first, then add glow, blur and warm colors before posting.

### shadow pass
**Meaning:** The render pass producing depth maps from the light's viewpoint used to shadow the scene.
**Usage:** "The shadow pass renders the depth atlas before the main lighting pass."
**Related:** render pass, depth-stencil state, framebuffer, render capture
**Plain:** A drawing step that looks at the scene from the light's point of view and records how far away surfaces are. That record is later used to decide what lies in shadow.
**Simple:** Stand where the lamp is and note what you can see; anything hidden from that spot ends up in shadow.

### G-buffer (deferred targets)
**Meaning:** The set of render targets storing per-pixel material data (albedo, normal, roughness) enabling deferred shading.
**Usage:** "Encode roughness in the G-buffer's fourth channel for the lighting pass."
**Related:** render target view, framebuffer, load/store action, tiled/clustered lighting
**Plain:** A set of images storing surface details for each pixel, such as base color, which way the surface faces and how rough it is. Lighting is then calculated afterward from these stored details.
**Simple:** First a sketch notes each spot's color and texture; later a painter adds lighting to the whole page at once using those notes.

### tiled/clustered lighting
**Meaning:** Dividing the view into screen tiles or 3D clusters so each region only tests the lights affecting it, scaling to many lights.
**Usage:** "Clustered lighting handles two hundred dynamic lights without per-object loops."
**Related:** G-buffer, compute shader, render pass, storage buffer
**Plain:** The view is split into screen squares or 3D boxes, and each one only checks the lights that actually reach it. This lets a scene use many lights at once.
**Simple:** In a big city, each neighborhood only checks its own streetlights, not every lamp in town.

### upscaling
**Meaning:** Reconstructing a higher output resolution from a lower internal resolution, spatially or temporally, to reclaim framerate.
**Usage:** "Upscaling from 720p to 1440p buys us headroom in crowded scenes."
**Related:** dynamic resolution scaling, frame pacing, post-processing, present interval
**Plain:** Building a sharper, larger image from a smaller one drawn internally, using the current picture or recent frames, so the game runs faster.
**Simple:** The game draws a small picture, then fills in detail to fill your big TV, and the action stays smooth.

### GPU timeline (fences, semaphores)
**Meaning:** Synchronization primitives ordering GPU work against CPU reads and presentation, marking when submitted work completes.
**Usage:** "Wait on the fence before reading back the occlusion results."
**Related:** command queue submission, readback, swapchain management, occlusion query
**Plain:** Signals that put graphics work in order with the main processor and the screen, marking when submitted work has finished so nothing reads results too early.
**Simple:** A bakery's "ready" light: you wait for it to turn on before picking up the cake.

### Direct3D 12 (D3D12, DirectX 12)
**Meaning:** Microsoft's explicit, low-overhead graphics API for Windows and Xbox, part of DirectX. Applications manage command lists, descriptor heaps, resource barriers and synchronisation themselves in exchange for lower CPU cost and better multithreading.
**Usage:** "The D3D12 backend records command lists on four threads; the D3D11 path was stuck on one."
**Related:** Vulkan, descriptor heap / descriptor table, pipeline state object (PSO), graphics abstraction layer (GAL)
**Plain:** A toolkit from Microsoft that Windows and Xbox games use to talk directly to the graphics card, giving more control and speed but more work.
**Simple:** Driving a manual car instead of an automatic: more control and efficiency, but you must shift gears yourself.

### Metal (Apple graphics API)
**Meaning:** Apple's low-overhead graphics and compute API for macOS, iOS and other Apple platforms. It exposes command buffers, pipeline states and shared memory on Apple silicon, and replaced OpenGL there as the supported path.
**Usage:** "Mac builds go through the Metal backend; OpenGL is deprecated on Apple platforms."
**Related:** Vulkan, OpenGL (OpenGL ES), graphics abstraction layer (GAL)
**Plain:** Apple's own toolkit that apps and games on iPhones, iPads and Macs use to draw graphics and run heavy math on the graphics chip.
**Simple:** Like a power socket standard used only in one country: devices there all plug into it, but other countries use different ones.

### OpenGL (OpenGL ES)
**Meaning:** A long-standing cross-platform graphics API from Khronos built around an implicit global state machine, with OpenGL ES as its mobile and embedded subset and WebGL based on ES. It is simpler but less efficient than explicit APIs like Vulkan.
**Usage:** "We keep the OpenGL ES path for old Android devices that don't support Vulkan."
**Related:** Vulkan, GLSL (OpenGL Shading Language), Metal (Apple graphics API)
**Plain:** An older, widely supported toolkit programs use to draw 2D and 3D graphics on many kinds of devices, including phones through its smaller ES version.
**Simple:** Like a universal remote that works with most TVs; it's handy everywhere but not the fastest for any one TV.

### Vulkan
**Meaning:** Khronos's explicit, low-overhead cross-platform graphics and compute API, used on Windows, Linux, Android and other systems. The application handles memory, synchronisation and command buffers itself, trading complexity for predictable performance and multithreaded recording.
**Usage:** "The Vulkan validation layers caught a missing barrier before the image was sampled."
**Related:** Direct3D 12 (D3D12, DirectX 12), OpenGL (OpenGL ES), SPIR-V, pipeline state object (PSO)
**Plain:** A modern, free-to-use toolkit for drawing graphics on many systems. It is fast because the program, not the driver, makes most of the decisions.
**Simple:** Cooking from raw ingredients instead of a meal kit: more effort and planning, but you control every step.

### Direct3D 11 (D3D11, DirectX 11)
**Meaning:** Microsoft's Windows graphics API where the driver manages memory, synchronisation and resource state for the application; easier to use than explicit APIs like Direct3D 12 and still widely supported as a fallback.
**Usage:** "Keep the D3D11 path as a fallback for older drivers that crash on DX12."
**Related:** Direct3D 12 (D3D12, DirectX 12), immediate mode / immediate context (D3D11), Vulkan
**Plain:** A Windows toolkit games use to draw graphics, where the graphics driver handles many low-level details automatically.
**Simple:** An automatic car: easier to drive, but you get less control than with a manual gearbox.

### material system (material instances, material parameters)
**Meaning:** The engine layer that turns material assets into shaders and pipeline state, and lets material instances override parameters such as colours, textures and scalars without compiling new shaders.
**Usage:** "Make a material instance for each crate colour instead of duplicating the master material."
**Related:** material graph, shader permutation, material layering (layered materials)
**Plain:** The part of the engine that decides how surfaces look, letting artists make many variations from one base look by changing settings.
**Simple:** One cake recipe, with different icing colours and toppings for each batch.

### render pipeline (scriptable render pipeline, render features)
**Meaning:** The configurable sequence of rendering passes an engine runs to draw a frame, such as shadows, opaque, transparent and post-processing; scriptable variants let projects add, remove or reorder passes in code.
**Usage:** "Add a custom render feature to the pipeline for the outline pass instead of hacking the shader."
**Related:** render graph, deferred shading, post-processing
**Plain:** The ordered list of drawing steps the engine follows to build each picture on screen, which some engines let teams customise.
**Simple:** An assembly line: frame, then paint, then wheels, with stations you can add or swap.

### render proxy (scene proxy)
**Meaning:** A render-thread-side copy of an object's drawing data, created and updated from the game thread through commands, so the game and render threads never read and write the same object state at once.
**Usage:** "Changing the mesh doesn't show because the render proxy isn't marked dirty."
**Related:** render thread, main thread / game thread (simulation thread), double buffering (state double buffering)
**Plain:** A separate copy of an object's drawing information kept for the drawing process, so game logic and drawing don't interfere.
**Simple:** A stage actor and a stunt double: the double does the dangerous scene while the actor keeps rehearsing.

### WebGL
**Meaning:** A JavaScript browser graphics API based on OpenGL ES that renders hardware-accelerated 2D and 3D graphics into an HTML canvas; WebGL 2 corresponds to OpenGL ES 3.0 and is widely used for browser games.
**Usage:** "The web build falls back to WebGL 2 on browsers without WebGPU."
**Related:** OpenGL (OpenGL ES), WebGPU, GLSL (OpenGL Shading Language)
**Plain:** A built-in web browser feature that lets websites draw fast 3D and 2D graphics using the computer's graphics chip.
**Simple:** A browser game that shows spinning 3D cars without installing anything.

### WebGPU
**Meaning:** A modern browser API for GPU graphics and compute, modelled on Vulkan, Metal and Direct3D 12, with explicit pipelines, bind groups and command encoders and the WGSL shading language.
**Usage:** "Port the particle sim to a WebGPU compute shader; WebGL can't do compute."
**Related:** WebGL, Vulkan, compute shader / GPU compute
**Plain:** A newer web browser feature that gives websites more direct and efficient use of the graphics chip, including general number crunching.
**Simple:** A modern kitchen in the browser: more powerful tools, used with a bit more care.

### render extraction (extract phase, render world)
**Meaning:** A frame stage that copies the visible game data needed for drawing into a separate render world or snapshot, after which simulation of the next frame can run in parallel with rendering the current one.
**Usage:** "Anything the shader needs has to be copied in the extract phase; the render world can't see the game world."
**Related:** render proxy, render thread, pipelined rendering
**Plain:** Copying just the information needed for drawing into a separate place, so the game can keep running while the picture is drawn.
**Simple:** A photographer snaps the scene, then develops the photo while the people move on.

### work graphs (GPU work graphs)
**Meaning:** A Direct3D 12 feature where GPU shader nodes can produce records that launch further shader work on the GPU itself, letting dynamic, data-dependent pipelines run without round-trips to the CPU.
**Usage:** "With work graphs, the culling node can launch the material shading nodes directly on the GPU."
**Related:** Direct3D 12 (D3D12, DirectX 12), indirect draw (ExecuteIndirect), GPU-driven rendering
**Plain:** A way for the graphics chip to decide on its own what extra work to do next, without asking the main processor.
**Simple:** A kitchen where cooks hand dishes straight to the next station, without waiting for the head chef.

### resizable BAR (ReBAR, Smart Access Memory)
**Meaning:** A PCI Express feature that lets the CPU address all of the graphics card's memory instead of a small window, typically 256 MB. Engines can write directly into video memory and skip some staging copies, if CPU, board and driver support it.
**Usage:** "With resizable BAR we write instance data straight to VRAM, otherwise we fall back to an upload heap."
**Related:** GPU memory heaps, staging buffer, write-combined memory, readback
**Plain:** A setting that gives the main processor access to all of the graphics card's memory at once, instead of a small part.
**Simple:** Opening the whole warehouse door instead of passing goods through a small hatch.

### validation layers (D3D12 debug layer, Vulkan validation)
**Meaning:** Optional software between an app and a graphics API that checks for wrong usage, such as missing barriers or invalid parameters, and reports it. Drivers skip most of these checks, and the layers are too slow for release builds.
**Usage:** "Run it with validation layers first, it may only work by luck on that driver."
**Related:** Vulkan, Direct3D 12, resource barrier, render capture
**Plain:** A checking tool that watches how a program talks to the graphics card and reports mistakes. It is used only during development.
**Simple:** A driving instructor in the passenger seat who comments on every missed mirror check.

### device lost (device removed, DXGI_ERROR_DEVICE_REMOVED)
**Meaning:** The state in which the graphics device can no longer be used, for example after a GPU hang, driver update or unplugged external GPU. The app must recreate the device and all its resources or exit cleanly.
**Usage:** "Handle device lost by saving, rebuilding the device and reloading the level."
**Related:** device object, GPU breadcrumbs, GPU resource lifetime, crash handler
**Plain:** The connection to the graphics card has broken off. The program has to start its graphics from scratch or close.
**Simple:** The projector dies mid-talk: a new one must be connected and every slide loaded again.

### GPU breadcrumbs (GPU crash markers, DRED)
**Meaning:** Small markers a command list writes to memory as the GPU executes it, so after a hang the last finished step is known. D3D12's Device Removed Extended Data, or DRED, can record them automatically.
**Usage:** "The GPU breadcrumbs end at the particle dispatch, so look for an endless loop there."
**Related:** device lost, command list, render capture, crash handler
**Plain:** The graphics card leaves small marks as it works. After a crash, they show how far it got.
**Simple:** A hiker signs the book at each hut, so rescuers know where to start looking.

### GPU residency (residency management, MakeResident)
**Meaning:** Whether a resource is currently in memory the GPU can access. In Direct3D 12 the app decides what to evict and bring back; going over the video memory budget causes paging and heavy stutter.
**Usage:** "We're 500 MB over budget, so residency thrashes every time the camera turns."
**Related:** GPU memory budget, eviction, texture streaming pool, sparse resource
**Plain:** The question whether some data is currently in the graphics card's own memory or has been moved out to make room.
**Simple:** A small desk: the folder you need may be on it or back in the cabinet.

### sparse resource (tiled resource, reserved resource, partially resident texture)
**Meaning:** A texture or buffer with a large virtual size where only some tiles are backed by real GPU memory. It is the hardware basis for virtual texturing, sparse shadow maps and volumes; updating the tile mappings can be slow.
**Usage:** "The shadow map is a 16K sparse resource, but only the visible tiles have memory."
**Related:** virtual memory, GPU residency, texture streaming pool, bindless rendering
**Plain:** A huge image that exists in full only on paper. Memory is used just for the pieces that are really needed.
**Simple:** A hotel with a thousand room numbers that only furnishes the rooms guests have booked.

### transient resource (transient attachment)
**Meaning:** A render target or buffer that is only needed for part of one frame. A frame graph can place several of them in the same memory when their lifetimes don't overlap, saving a lot of video memory.
**Usage:** "Mark the blur targets as transient resources so they share memory with the shadow atlas."
**Related:** frame graph, resource aliasing, memoryless attachment, render target view
**Plain:** A picture the graphics card needs only briefly within a frame. Afterwards its space is used for something else.
**Simple:** One meeting room booked by three teams in a row, instead of building three rooms.

### memoryless attachment (lazily allocated memory, tile memory)
**Meaning:** A render target on tile-based GPUs that exists only in fast on-chip tile memory and never gets system memory. It suits depth or MSAA data that isn't needed after the pass, saving memory and bandwidth.
**Usage:** "Make the MSAA color target a memoryless attachment, only the resolved image is stored."
**Related:** load/store action, transient resource, render pass, multisample anti-aliasing
**Plain:** Temporary picture data stays inside the graphics chip and is never written to main memory. This saves power on phones.
**Simple:** Doing the sum in your head and writing down only the result.

### Vulkan dynamic rendering (VK_KHR_dynamic_rendering)
**Meaning:** A way to start rendering in Vulkan by naming the attachments directly, without creating render pass and framebuffer objects beforehand. It became core in Vulkan 1.3 and makes pipeline management much simpler.
**Usage:** "We dropped 2,000 lines of render pass caching after moving to dynamic rendering."
**Related:** Vulkan, render pass, framebuffer, pipeline state object
**Plain:** A newer, simpler way to tell the graphics card where to draw. Fewer things have to be prepared in advance.
**Simple:** Telling the taxi driver the address as you get in, instead of filing a route plan the day before.

### graphics pipeline library (GPL, VK_EXT_graphics_pipeline_library)
**Meaning:** A Vulkan extension that compiles parts of a graphics pipeline separately and links them quickly later. Shaders can be compiled when loaded instead of at first draw, which greatly reduces stutter; DXVK relies on it.
**Usage:** "With graphics pipeline library support the first-use hitch is gone."
**Related:** pipeline cache, pipeline state object, shader compilation, shader variant explosion
**Plain:** Parts of the drawing instructions are prepared in advance and joined quickly when needed. The game then stutters less.
**Simple:** Prefabricated wall sections that are bolted together on site in a morning.

### Vulkan descriptor heap (VK_EXT_descriptor_heap)
**Meaning:** A Vulkan extension from 2026 that puts descriptors directly into two memory heaps, one for samplers and one for all other resources, instead of descriptor sets. It is intended to replace VK_EXT_descriptor_buffer and resembles the Direct3D 12 model.
**Usage:** "The new backend uses the Vulkan descriptor heap where available and descriptor sets everywhere else."
**Related:** descriptor binding, bindless rendering, Vulkan, Direct3D 12
**Plain:** A newer way to give the graphics card its list of images and buffers. The list is kept in ordinary memory that the program manages itself.
**Simple:** Replacing filled-in request forms with one open shelf where everything has a number.

### buffer device address (GPU pointer, BDA)
**Meaning:** A 64-bit GPU address of a buffer that shaders can store, pass around and read through like a pointer. It allows linked data and simpler binding, but a wrong address can hang the GPU instead of just reading zero.
**Usage:** "Pass one buffer device address in push constants and let the shader find the rest."
**Related:** bindless rendering, storage buffer, vertex pulling, device lost
**Plain:** The graphics card gets the exact memory location of data and can go there directly. A wrong location can crash it.
**Simple:** Giving someone GPS coordinates instead of a guided tour.

### vertex pulling (programmable vertex fetching)
**Meaning:** Reading vertex data from buffers inside the vertex shader using the vertex index, instead of describing a fixed vertex layout to the API. It enables custom packing and suits bindless, GPU-driven rendering.
**Usage:** "Vertex pulling lets us mix compressed and full vertices without a new pipeline."
**Related:** buffer object, storage buffer, GPU-driven rendering, buffer device address
**Plain:** The drawing program fetches the corner points of a shape itself, instead of having them delivered in a fixed form.
**Simple:** A buffet where you take what you need, instead of a set menu brought to your seat.

### specialization constant (function constant)
**Meaning:** A constant in compiled shader code whose value is set when the pipeline is created, so the driver can optimize for it. Vulkan calls it a specialization constant, Metal a function constant. It avoids shipping many shader variants, though each value still needs its own pipeline.
**Usage:** "Make the sample count a specialization constant instead of four separate shaders."
**Related:** shader permutation management, pipeline state object, shader variant explosion, shader compilation
**Plain:** A value left open in a finished graphics program and filled in just before use. One program can then serve several cases.
**Simple:** A printed form letter with one blank that is filled in before mailing.

### shader reflection (shader resource reflection)
**Meaning:** Reading a compiled shader's inputs, buffers, textures and constant layouts from its metadata. Engines use it to build pipeline layouts, material editors and C++ structs automatically.
**Usage:** "Generate the binding layout with shader reflection so it can't drift from the shader source."
**Related:** shader compilation, descriptor binding, material system, uniform buffer
**Plain:** A program looks into a finished graphics program to learn which data it needs. Nobody has to write that list by hand.
**Simple:** Reading the ingredients on the packet instead of asking the baker.

### copy queue (transfer queue, DMA queue)
**Meaning:** A GPU queue dedicated to copying data, running alongside graphics and compute. It is ideal for uploading streamed textures without disturbing the frame, but needs a fence before the data is used.
**Usage:** "Textures go through the copy queue, and the material switches once the fence signals."
**Related:** command queue submission, staging buffer, GPU timeline, async compute
**Plain:** A separate lane on the graphics card just for moving data. Drawing can continue undisturbed.
**Simple:** A goods lift next to the passenger lift.

### draw sort key (render sort key, draw bucket)
**Meaning:** A packed integer describing a draw call's pass, material, pipeline and depth, so sorting these numbers produces an efficient draw order. Which field takes the highest bits decides what is grouped first.
**Usage:** "Put the pipeline above depth in the draw sort key, state changes cost us more than overdraw."
**Related:** draw call, transparency sorting, pipeline state object, render proxy
**Plain:** Every item to be drawn gets a number that encodes its properties. Sorting the numbers puts similar items next to each other.
**Simple:** Postcodes on letters: sort the numbers and all mail for one street ends up together.

### D3D12 Agility SDK (DirectX 12 Agility SDK)
**Meaning:** A package that lets a game ship a newer Direct3D 12 runtime with itself instead of waiting for a Windows update. Players on older supported Windows versions get new API features, although many still need matching drivers.
**Usage:** "Update the Agility SDK in the build and check that the new feature is reported on our test cards."
**Related:** Direct3D 12, platform capability query, work graphs, advanced shader delivery
**Plain:** Games can bring the latest graphics software along. They don't have to wait until Windows itself is updated.
**Simple:** Bringing your own good knife to a holiday flat, instead of hoping the kitchen has one.

### advanced shader delivery (ASD, SODB, PSDB)
**Meaning:** A Microsoft system that ships shaders already compiled for the player's hardware with the game download. Developers supply a State Object Database (SODB), which is compiled offline into Precompiled Shader Databases (PSDB). It targets first-run stutter, but needs store and driver support.
**Usage:** "Upload the SODB with the package so players get advanced shader delivery."
**Related:** D3D12 Agility SDK, pipeline cache, shader compilation, graphics pipeline library
**Plain:** Graphics programs arrive ready-made for your device together with the game. The first start is faster and stutters less.
**Simple:** A meal delivered cooked and hot, instead of a box of ingredients and a recipe.

### wgpu (Rust WebGPU implementation)
**Meaning:** An open-source graphics library in Rust that implements the WebGPU API on top of Vulkan, Metal, Direct3D 12 and OpenGL, and also runs in browsers. Bevy uses it, and it powers WebGPU in Firefox.
**Usage:** "We build the tool on wgpu so the same renderer runs on desktop and web."
**Related:** WebGPU, Dawn, WGSL, graphics abstraction layer
**Plain:** A free building block for programs that draw graphics. The same code works on different computers and in the browser.
**Simple:** One remote control that works with every brand of television in the house.

### Dawn (Chromium WebGPU implementation)
**Meaning:** Google's open-source C++ implementation of WebGPU, used by Chromium-based browsers and usable as a standalone native library. It translates calls to Direct3D, Metal or Vulkan.
**Usage:** "Link Dawn for the native build and use the browser's WebGPU on the web."
**Related:** WebGPU, wgpu, WGSL, graphics abstraction layer
**Plain:** The part of Chrome that lets web pages use the graphics card. Other programs can use it too.
**Simple:** An interpreter who works for one big hotel but can also be hired for private events.

### WGSL (WebGPU Shading Language)
**Meaning:** The shading language of WebGPU, a text format with a Rust-like syntax and strict checks for safe use on the web. Browsers translate it into the platform's native shader format.
**Usage:** "The browser build needs WGSL, so we generate it from our existing shaders."
**Related:** WebGPU, shader compilation, wgpu, Dawn
**Plain:** The language used to write graphics programs for modern web browsers.
**Simple:** The one official language at an international airport, whatever is spoken outside.

### bgfx (cross-platform rendering library)
**Meaning:** An open-source rendering library with a C and C++ API that hides Direct3D, Metal, Vulkan and OpenGL behind one draw-call-based interface. Suited to small engines and tools that don't need every modern API feature.
**Usage:** "For a two-person engine, bgfx saves us writing four backends."
**Related:** graphics abstraction layer, RHI, draw sort key, SDL GPU API
**Plain:** A free library that lets one graphics program run on many kinds of devices.
**Simple:** A power strip that hides which kind of wall socket the building has.

### SDL GPU API (SDL3 GPU, SDL_GPU)
**Meaning:** The graphics interface in SDL 3 that covers modern rendering and compute over Vulkan, Direct3D 12 and Metal. It offers command buffers and pipelines with far less setup than the native APIs, but shaders must be supplied in each backend's format.
**Usage:** "The SDL GPU API is enough for our 2.5D renderer, no need for raw Vulkan."
**Related:** graphics abstraction layer, bgfx, wgpu, command list
**Plain:** A part of a popular free game library that draws modern graphics on many systems with much less preparation.
**Simple:** A semi-automatic camera: more control than a phone, less fiddling than a studio setup.
