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

### renderer (rendering engine)
**Meaning:** The engine subsystem that takes the camera, objects, materials and lights each frame, decides what is visible and issues GPU commands to produce the image.
**Usage:** "The gameplay code only sets transforms, the renderer decides what actually gets drawn."
**Related:** graphics API, shader, forward rendering (Forward+), deferred shading (deferred rendering)
**Plain:** The part of a game that turns the description of the world into the picture on your screen, many times a second.
**Simple:** A painter who gets a list of what is in the room and where you stand, and paints that view.

### GPU (graphics processing unit)
**Meaning:** In an engine, the processor that executes draw calls and compute work with thousands of parallel threads. It has its own command queue and often its own memory, and runs behind the CPU, so the renderer must manage uploads and synchronization.
**Usage:** "The CPU finished the frame long ago, we're waiting on the GPU."
**Related:** graphics API, shader, GPU timeline (fences, semaphores), CPU-bound and GPU-bound
**Plain:** The graphics processing unit is a chip built to do many small calculations at once, such as coloring millions of dots on the screen.
**Simple:** One expert solves hard problems one by one. A whole stadium of helpers can color one square each at the same moment.

### graphics API
**Meaning:** The programming interface an engine uses to drive the GPU, such as Direct3D, Vulkan, Metal or OpenGL. Engines usually hide the differences behind their own abstraction layer so one renderer can target several platforms.
**Usage:** "The bug only shows up on the Vulkan backend, so compare it with the Direct3D path."
**Related:** graphics driver (GPU driver), renderer (rendering engine), feature level (graphics feature tier), shader
**Plain:** An API, or application programming interface, here is the agreed set of commands a game uses to ask the graphics chip to draw.
**Simple:** A remote control: you press standard buttons and do not need to know the electronics inside the television.

### graphics driver (GPU driver)
**Meaning:** Software from the GPU vendor or platform that translates graphics API calls and shaders into what the hardware runs. Bugs and differences between versions cause many crashes and glitches that only some players see.
**Usage:** "Log the driver version in crash reports, half of these come from one old release."
**Related:** graphics API, driver shader cache, shader compilation stutter (PSO hitch), GPU (graphics processing unit)
**Plain:** The translator program between the game and the graphics chip. An outdated one can cause strange pictures or crashes.
**Simple:** An interpreter between two people: if they mistranslate a phrase, the instructions come out wrong even though both sides did fine.

### shader
**Meaning:** A small program that runs on the GPU, for example once per vertex, once per pixel or across a block of compute threads. Engines build materials and effects from shaders and compile them for each target platform.
**Usage:** "The water looks flat because the shader ignores the normal map."
**Related:** vertex shader, pixel shader (fragment shader), compute shader (GPU compute), material
**Plain:** A small program on the graphics chip that decides how things look, such as shiny metal or rippling water.
**Simple:** A recipe card followed by thousands of cooks at once, each finishing one tiny part of the picture.

### vertex shader
**Meaning:** The GPU program run for each vertex that transforms its position from model space toward the screen and passes values such as normals and UVs on. It also does skinning and wind sway.
**Usage:** "Animate the grass in the vertex shader instead of updating the mesh on the CPU."
**Related:** pixel shader (fragment shader), vertex, vertex layout (input layout, vertex format), rasterization
**Plain:** A program that places every corner point of a 3D object where it should appear on screen.
**Simple:** A tent crew putting each peg in the right spot before the fabric is stretched between them.

### pixel shader (fragment shader)
**Meaning:** The GPU program run for each fragment produced by rasterization, which computes its color and other outputs from textures, material values and lights. Its cost grows with the number of pixels covered.
**Usage:** "Halving the resolution doubles the frame rate, so the pixel shader is the problem."
**Related:** vertex shader, fragment (pixel candidate), fill rate (pixel-bound), overdraw
**Plain:** A program that picks the color of each dot on the screen. More dots or fancier lighting means more work.
**Simple:** Coloring a picture square by square, checking the light and the material for each one.

### compute shader (GPU compute)
**Meaning:** A GPU program outside the drawing stages that reads and writes buffers and textures freely. Engines use it for particles, culling, skinning, post-processing and other work that splits into many similar pieces.
**Usage:** "Move the particle update to a compute shader and the CPU is off the hook."
**Related:** compute dispatch (thread group, workgroup), GPU thread and wave (wavefront, warp, lane), shader
**Plain:** A program that uses the graphics chip for general number crunching, not just drawing, such as moving millions of sparks.
**Simple:** Borrowing the painters' large team to sort the mail, because sorting is also many small, similar jobs.

### compute dispatch (thread group, workgroup)
**Meaning:** The command that launches a compute shader over a 3D grid of thread groups (workgroups in Vulkan). The shader declares the group size, and threads within a group can share fast memory and synchronize.
**Usage:** "Round up the dispatch count, or the last few rows of the image are never processed."
**Related:** compute shader (GPU compute), GPU thread and wave (wavefront, warp, lane), GPU stall (pipeline bubble)
**Plain:** The order that starts a job on the graphics chip, with the workers split into teams of a set size.
**Simple:** A thousand exam papers handed out in bundles of sixty-four: you need enough bundles, even if the last one is partly empty.

### GPU thread and wave (wavefront, warp, lane)
**Meaning:** A GPU thread is one lane of work, and a wave (warp, wavefront) is the hardware group of lanes that execute the same instruction together. When lanes take different branches, both paths cost time, which is called divergence.
**Usage:** "That branch splits the wave, so most lanes sit idle while a few run the expensive path."
**Related:** compute dispatch (thread group, workgroup), compute shader (GPU compute), GPU (graphics processing unit)
**Plain:** The graphics chip runs its workers in squads that move in step. If some need to do something different, the others wait.
**Simple:** A rowing crew pulls together. If half must do another stroke first, the boat does one and then the other.

### geometry and tessellation shaders
**Meaning:** Optional pipeline stages after the vertex shader. Tessellation subdivides patches into finer triangles, and geometry shaders can emit or drop primitives. Geometry shaders perform poorly on much hardware, so modern renderers often use compute or mesh shaders.
**Usage:** "Replace the geometry shader for the sparks, it's slow on half our target GPUs."
**Related:** mesh shader (meshlet, task shader), vertex shader, compute shader (GPU compute)
**Plain:** Extra steps on the graphics chip that can add detail or new shapes to a 3D object while it is being drawn.
**Simple:** A sculptor receives a rough block shape and adds finer folds just before it goes on display.

### mesh shader (meshlet, task shader)
**Meaning:** A newer GPU stage that replaces the vertex and geometry stages with compute-like threads that output small batches of triangles. Meshes are pre-split into meshlets, and an optional task or amplification shader can cull them first.
**Usage:** "With mesh shaders we cull meshlets on the GPU before any of their triangles are processed."
**Related:** geometry and tessellation shaders, compute shader (GPU compute), Nanite (virtualized geometry), occlusion culling (Hi-Z culling)
**Plain:** A newer way for the graphics chip to draw objects in small chunks, and to skip chunks that can't be seen.
**Simple:** Packing for a trip in small pouches: you leave whole pouches at home instead of deciding sock by sock.

### HLSL (High-Level Shader Language)
**Meaning:** Microsoft's C-like shader language for Direct3D, also widely compiled to SPIR-V for Vulkan with the DirectX Shader Compiler. Many engines use it as their main shader source.
**Usage:** "Write the shader once in HLSL and compile it for both the D3D12 and Vulkan builds."
**Related:** GLSL (OpenGL Shading Language), shader cross-compilation (SPIRV-Cross), Slang (shader language), shader bytecode (compiled shader binary)
**Plain:** A programming language for the graphics chip, short for High-Level Shader Language, used to describe how surfaces should look.
**Simple:** Like sheet music: it was written for one orchestra, but others have learned to play from it too.

### GLSL (OpenGL Shading Language)
**Meaning:** The C-like shader language of OpenGL, OpenGL ES and WebGL, also compiled to SPIR-V for Vulkan. Versions and vendor compilers differ, so shaders need testing on several devices.
**Usage:** "The GLSL compiles on desktop but fails on the phone because of a missing precision qualifier."
**Related:** HLSL (High-Level Shader Language), shader cross-compilation (SPIRV-Cross), graphics API
**Plain:** A programming language for telling the graphics chip how to draw, used with the OpenGL family of graphics commands.
**Simple:** A recipe written with slightly different kitchens in mind: it usually works, but check it in each one.

### shader bytecode (compiled shader binary)
**Meaning:** The intermediate binary an engine ships instead of source, such as SPIR-V for Vulkan or DXIL for Direct3D 12. The driver still compiles it into machine code for the specific GPU.
**Usage:** "We compile to SPIR-V at build time, so a syntax error never reaches the player."
**Related:** HLSL (High-Level Shader Language), GLSL (OpenGL Shading Language), driver shader cache, shader compilation stutter (PSO hitch)
**Plain:** A shader, already half translated into a compact form. The graphics driver finishes the translation on the player's machine.
**Simple:** Flat-pack furniture: the parts are cut at the factory, and final assembly happens in your living room.

### Slang (shader language)
**Meaning:** An open-source shader language close to HLSL that adds modules, generics and interfaces and compiles to targets such as SPIR-V, DXIL, Metal and CUDA. It is hosted by the Khronos Group.
**Usage:** "Slang modules let us share the lighting code instead of pasting it through include files."
**Related:** HLSL (High-Level Shader Language), GLSL (OpenGL Shading Language), shader cross-compilation (SPIRV-Cross)
**Plain:** A language for writing graphics chip programs that can be turned into versions for different systems and helps keep large projects tidy.
**Simple:** One master manual, organized in chapters, that is printed in whatever language each customer needs.

### shader cross-compilation (SPIRV-Cross)
**Meaning:** Producing shader versions for several graphics APIs from one source. A common route compiles to SPIR-V and uses SPIRV-Cross to turn that into GLSL, HLSL or Metal Shading Language.
**Usage:** "The Metal version comes out of SPIRV-Cross, so don't edit the generated file."
**Related:** shader bytecode (compiled shader binary), HLSL (High-Level Shader Language), GLSL (OpenGL Shading Language), graphics API
**Plain:** Writing a graphics program once and having tools rewrite it for each kind of device.
**Simple:** A recipe converted automatically from cups to grams for a kitchen that only has a scale.

### vertex
**Meaning:** A single point of a mesh as the renderer sees it: a position plus attributes such as normal, texture coordinates, color and bone weights. A corner with two different normals or UVs is stored as two vertices.
**Usage:** "The cube has 24 vertices, not 8, because every face needs its own normals."
**Related:** triangle mesh (mesh, polygon mesh), buffer object (vertex/index buffers), vertex shader, UV coordinates (texture coordinates)
**Plain:** A corner point of a 3D shape, with notes about its place, direction and where the picture on it belongs.
**Simple:** A pin on a dressmaker's form: it marks a spot and records which part of the fabric goes there.

### triangle mesh (mesh, polygon mesh)
**Meaning:** A surface made of connected triangles, defined by vertices and the indices that join them. It is the standard form of geometry in games, because GPUs rasterize triangles and modeling polygons are split into them.
**Usage:** "The mesh has two million triangles for a doorknob, decimate it before import."
**Related:** vertex, buffer object (vertex/index buffers), level of detail (LOD), backface culling (winding order)
**Plain:** The shell of a 3D object, built from many small triangles joined at their edges.
**Simple:** A paper model folded from lots of little triangles: with enough of them, a ball looks round.

### vertex layout (input layout, vertex format)
**Meaning:** The description of how each vertex attribute is stored in a buffer: its type, offset, stride and which shader input receives it. A mismatch with the shader or data produces errors or exploded geometry.
**Usage:** "The mesh turns into spikes because the vertex layout still says the UVs are floats."
**Related:** buffer object (vertex/index buffers), vertex shader, PSO precaching (shader warmup)
**Plain:** A map telling the graphics chip which numbers in a long list mean position, color and so on.
**Simple:** A form with fixed boxes: if you read the phone number box as the age, the results make no sense.

### rasterization
**Meaning:** The fixed-function GPU step that takes projected triangles and finds which pixel samples each one covers, producing fragments with interpolated values. It is the basis of real-time rendering, often combined with ray tracing for some effects.
**Usage:** "Tiny triangles waste work in rasterization, that's why the distant LOD matters."
**Related:** fragment (pixel candidate), vertex shader, pixel shader (fragment shader), depth buffer (z-buffer)
**Plain:** The step where flat triangles are turned into the colored dots that make up the screen.
**Simple:** Filling in squares on graph paper to show where a drawn triangle lies.

### fragment (pixel candidate)
**Meaning:** A candidate value for one pixel or sample, generated when a triangle covers it. It may be discarded by depth, stencil or alpha tests, or blended with what is already there, before anything reaches the screen.
**Usage:** "The foliage shader discards most fragments, which also hurts early depth testing."
**Related:** rasterization, pixel shader (fragment shader), depth buffer (z-buffer), overdraw
**Plain:** A possible color for one dot of the screen, offered by one shape. It only shows if nothing is in front of it.
**Simple:** Several people apply for one seat, and only the one who passes the checks actually sits in it.

### texture
**Meaning:** Image-like data in GPU memory that shaders sample, holding colors or other values such as normals, roughness or lookup tables. Engines compress textures and stream their mip levels to fit memory budgets.
**Usage:** "That rock texture is 8K and uncompressed, it's eating the whole memory budget."
**Related:** mipmaps (mip levels), UV coordinates (texture coordinates), texture filtering (bilinear, anisotropic), material
**Plain:** A picture wrapped onto a 3D object, or a grid of numbers that tells the graphics chip how each spot should look.
**Simple:** Wallpaper on a plain wall: the wall stays flat, but it now looks like brick.

### mipmaps (mip levels)
**Meaning:** A chain of precomputed, successively half-sized copies of a texture. The GPU picks a level that matches the on-screen size, which reduces shimmering and memory bandwidth at about a third more storage.
**Usage:** "The distant floor shimmers because that texture was imported without mipmaps."
**Related:** texture, texture filtering (bilinear, anisotropic), level of detail (LOD), virtual texturing (sparse texture streaming)
**Plain:** Smaller ready-made copies of a picture, used when an object is far away so it looks calm and loads faster.
**Simple:** A large poster and a postcard of the same image: from across the street, the postcard's detail is all you could see anyway.

### texture filtering (bilinear, anisotropic)
**Meaning:** The rule for reading a texture between its texels. Bilinear blends four neighbors, trilinear also blends two mip levels, and anisotropic takes extra samples to keep surfaces seen at a steep angle sharp.
**Usage:** "The road gets blurry toward the horizon, turn on anisotropic filtering."
**Related:** texture, mipmaps (mip levels), UV coordinates (texture coordinates)
**Plain:** How the game smooths a picture that is stretched or tilted, so it doesn't look blocky or blurry.
**Simple:** Enlarging a small photo: you can show hard square blocks or blend the neighboring colors softly.

### UV coordinates (texture coordinates)
**Meaning:** Two-dimensional coordinates stored per vertex that map a point of the mesh to a point in a texture. They are interpolated across each triangle, and unwrapping a model creates them.
**Usage:** "The logo is mirrored on the left sleeve because the UVs overlap."
**Related:** texture, vertex, light baking (lightmap), triangle mesh (mesh, polygon mesh)
**Plain:** Numbers that say which spot of a flat picture goes onto which spot of a 3D object.
**Simple:** A sewing pattern: marks on the flat fabric show where each piece ends up on the finished shirt.

### depth buffer (z-buffer)
**Meaning:** A screen-sized buffer storing the depth of the closest surface so far at each pixel. A new fragment is kept only if it passes the depth test, so objects can be drawn in any order and still overlap correctly.
**Usage:** "Transparent glass shouldn't write to the depth buffer, or things behind it vanish."
**Related:** z-fighting (depth fighting), reversed-Z (reverse depth), depth prepass (early Z), fragment (pixel candidate)
**Plain:** The game keeps a note for every screen dot of how near the thing drawn there is, so close things cover far ones.
**Simple:** For each seat in a photo you remember only the nearest person, and anyone behind them stays hidden.

### z-fighting (depth fighting)
**Meaning:** Flickering stripes where two surfaces lie at almost the same depth, so limited depth precision makes either one win from pixel to pixel. Separating the surfaces, a depth bias, a farther near plane or reversed-Z help.
**Usage:** "The road decal is z-fighting with the ground, give it a depth bias."
**Related:** depth buffer (z-buffer), reversed-Z (reverse depth), depth prepass (early Z)
**Plain:** Two overlapping surfaces flicker because the game can't decide which one is in front.
**Simple:** Two stickers placed in exactly the same spot in a drawing program, each trying to be on top.

### reversed-Z (reverse depth)
**Meaning:** Mapping the near plane to depth 1 and the far plane to 0, usually with a floating point depth buffer. The float format's fine precision near zero then offsets the perspective crowding, greatly reducing z-fighting at distance.
**Usage:** "After switching to reversed-Z we flipped the depth compare and cleared to zero."
**Related:** depth buffer (z-buffer), z-fighting (depth fighting), depth prepass (early Z)
**Plain:** A trick that counts distance backwards inside the graphics chip, which makes far objects sort much more accurately.
**Simple:** A ruler with very fine marks at one end: you turn it around so the fine end measures where you struggle most.

### depth prepass (early Z)
**Meaning:** Drawing opaque geometry to the depth buffer first with cheap shaders, then shading only the fragments that match it. It cuts wasted pixel work but processes the geometry twice, so it pays off mainly with heavy shading and much overlap.
**Usage:** "The depth prepass costs more than it saves in the desert level, there's hardly any overlap."
**Related:** depth buffer (z-buffer), overdraw, pixel shader (fragment shader), occlusion culling (Hi-Z culling)
**Plain:** The game first notes what is in front everywhere, and only then spends effort coloring those visible parts.
**Simple:** Before painting a stage set, you check which boards the audience can see and paint only those.

### overdraw
**Meaning:** Shading the same screen pixel more than once in a frame because surfaces are layered on top of each other. Transparent effects such as smoke and foliage are typical causes, since they can't rely on the depth test to skip work.
**Usage:** "The explosion tanks the frame rate because of overdraw from all those big smoke quads."
**Related:** fill rate (pixel-bound), depth prepass (early Z), render queue (render order), pixel shader (fragment shader)
**Plain:** The same spot on the screen gets painted again and again, which wastes time.
**Simple:** Painting a wall blue, then green, then white: only the last coat is seen, but you paid for all three.

### fill rate (pixel-bound)
**Meaning:** How many pixels or samples a GPU can process and write per second. A frame is fill or pixel bound when its time grows with resolution and overlap rather than with the amount of geometry.
**Usage:** "Lower the render scale, and if the frame time drops we're pixel-bound."
**Related:** overdraw, render scale (internal resolution), CPU-bound and GPU-bound, pixel shader (fragment shader)
**Plain:** There is a limit to how many screen dots the graphics chip can color each second. Big, layered images hit it.
**Simple:** A house painter covers only so many square meters an hour, however simple the shape of the room.

### back buffer and front buffer
**Meaning:** The front buffer is the image the display is currently reading, and the back buffer is the one the renderer draws into. Swapping them after a frame is done keeps half-drawn pictures off the screen.
**Usage:** "Don't read last frame from the back buffer, its contents aren't guaranteed."
**Related:** present (buffer swap), screen tearing, render target (offscreen texture)
**Plain:** The game paints the next picture out of sight while you look at the current one, then swaps them.
**Simple:** A sign painter prepares the new board in the back room and hangs it only when it's finished.

### present (buffer swap)
**Meaning:** The call that hands a finished back buffer to the display system to be shown. Its sync mode decides whether it waits for the display's refresh, which affects tearing, latency and frame pacing.
**Usage:** "Most of that CPU time in present is just waiting for vsync."
**Related:** back buffer and front buffer, screen tearing, variable refresh rate (VRR, G-Sync, FreeSync)
**Plain:** The moment the game says the picture is done and asks for it to appear on screen.
**Simple:** A waiter lifts the finished plate onto the pass: cooking is over and it is on its way to the table.

### screen tearing
**Meaning:** A visible horizontal split where the display shows parts of two or more frames at once, because the buffer changed during a refresh. Vertical sync or variable refresh rate prevents it.
**Usage:** "Players report tearing in fullscreen, so check that vsync is actually applied."
**Related:** present (buffer swap), back buffer and front buffer, variable refresh rate (VRR, G-Sync, FreeSync)
**Plain:** The picture looks cut and shifted in the middle, because the screen switched images while still drawing one.
**Simple:** Someone swaps the page while you are photocopying it, so the copy's top and bottom don't match.

### variable refresh rate (VRR, G-Sync, FreeSync)
**Meaning:** Display technology where the screen refreshes when a new frame arrives, within a supported range, instead of at a fixed rate. It reduces tearing and stutter, but engines should still aim for even frame pacing and stay within the range.
**Usage:** "With VRR on, the drop to 50 frames is barely noticeable."
**Related:** screen tearing, present (buffer swap), frame generation (interpolated frames)
**Plain:** The screen waits until the game's next picture is ready, which makes motion look smoother. G-Sync and FreeSync are brand names for it.
**Simple:** A bus driver who leaves when the passenger is aboard, not strictly by the clock, within reasonable limits.

### frame generation (interpolated frames)
**Meaning:** A technique where the GPU creates extra frames from rendered ones, using motion vectors and optical flow, to raise the displayed frame rate. It does not make the game read input faster and can add latency and artifacts around the UI.
**Usage:** "Draw the HUD after frame generation, otherwise the text warps."
**Related:** motion vectors (velocity buffer), temporal anti-aliasing (TAA), ghosting (temporal artifact), render scale (internal resolution)
**Plain:** The graphics chip invents in-between pictures to make motion look smoother. The game itself does not react any quicker.
**Simple:** Adding drawn in-between pages to a flipbook: it flows better, but the story doesn't move ahead any sooner.

### forward rendering (Forward+)
**Meaning:** A rendering path that computes lighting while each object is drawn. Forward+ first assigns lights to screen tiles or clusters, so each pixel only loops over nearby lights. It handles MSAA and transparency more easily than deferred.
**Usage:** "For the VR build we use Forward+, we want MSAA and we only have a few dozen lights."
**Related:** deferred shading (deferred rendering), depth prepass (early Z), visibility buffer, material
**Plain:** Each object is lit as it is painted. A smarter version first notes which lamps reach which part of the screen.
**Simple:** A painter finishes each object with its light and shadow right away, checking only the lamps near it.

### deferred shading (deferred rendering)
**Meaning:** A rendering path that first writes surface data such as normals, color and roughness into a set of screen buffers (the G-buffer), then computes lighting per pixel. Many lights become cheaper, but transparency needs a separate pass.
**Usage:** "The glass is drawn in a forward pass after the deferred lighting."
**Related:** forward rendering (Forward+), visibility buffer, render target (offscreen texture), ambient occlusion (SSAO)
**Plain:** The game first notes what each screen dot is made of, then adds the light in a second step.
**Simple:** Sketch the whole scene with labels like wood or metal first, then shine the lamps over the finished sketch.

### visibility buffer
**Meaning:** A rendering approach that first stores only which triangle and instance covers each pixel. A later pass fetches the vertex data and evaluates materials once per visible pixel, which suits scenes full of tiny triangles.
**Usage:** "With a visibility buffer the material cost no longer explodes on the dense foliage."
**Related:** deferred shading (deferred rendering), Nanite (virtualized geometry), overdraw, material
**Plain:** The game first notes only which shape is seen at each dot, and works out how it looks afterwards.
**Simple:** At a crowded event you collect only name tags at the door and look up the details later, once per guest.

### render queue (render order)
**Meaning:** The order in which the renderer draws groups of objects, typically opaque first roughly front to back, then cut-outs, then sky, then transparent surfaces back to front, then UI.
**Usage:** "The glass disappears behind the water, check which render queue each material uses."
**Related:** overdraw, depth buffer (z-buffer), draw call batching (static and dynamic batching), material
**Plain:** The game draws things in a set order, because see-through objects only look right if what is behind them is painted first.
**Simple:** Stacking layers in a collage: background first, then the figures, and the clear film goes on top.

### draw call batching (static and dynamic batching)
**Meaning:** Combining many objects that share a material into fewer draw calls to save CPU time. Static batching merges fixed geometry ahead of time or at load, and dynamic batching merges small moving meshes each frame.
**Usage:** "The fences share one material, so batching drops the draw calls from hundreds to a handful."
**Related:** CPU-bound and GPU-bound, material, 2D renderer (sprite batcher), render queue (render order)
**Plain:** Instead of asking the graphics chip to draw each item separately, the game sends similar items together.
**Simple:** Taking all your parcels to the post office in one trip instead of one trip per parcel.

### CPU-bound and GPU-bound
**Meaning:** Which processor currently limits the frame rate. A CPU-bound game waits on game logic, physics or draw submission, and a GPU-bound one on rendering work. Profiling both timelines tells you where optimizing will actually help.
**Usage:** "Resolution makes no difference, so we're CPU-bound."
**Related:** fill rate (pixel-bound), GPU stall (pipeline bubble), draw call batching (static and dynamic batching), GPU timeline (fences, semaphores)
**Plain:** Either the main processor or the graphics chip is the slower one and holds the game back. Speeding up the other one won't help.
**Simple:** A bakery with a fast mixer and a slow oven: buying a faster mixer won't produce more bread.

### GPU stall (pipeline bubble)
**Meaning:** Time where the GPU or parts of it sit idle, waiting for the CPU to submit work, for memory, or for a barrier that forces earlier work to finish. Overly broad barriers are a common cause.
**Usage:** "The GPU trace has a gap after the shadow pass, that barrier is waiting on far too much."
**Related:** GPU timeline (fences, semaphores), CPU-bound and GPU-bound, compute dispatch (thread group, workgroup)
**Plain:** The graphics chip is standing around waiting when it could be working, so frames take longer.
**Simple:** A builder with nothing to do because the bricks haven't arrived or the mortar must dry first.

### frustum culling
**Meaning:** Skipping objects that lie entirely outside the camera's view volume, the frustum, by testing their bounding volumes before they are sent to be drawn. It is cheap and nearly always on.
**Usage:** "The mesh vanishes at the screen edge because its bounds are wrong for frustum culling."
**Related:** occlusion culling (Hi-Z culling), backface culling (winding order), bounding volume hierarchy (BVH), level of detail (LOD)
**Plain:** The game doesn't bother drawing things that are out of the camera's view, such as anything behind you.
**Simple:** A photographer only tidies what will be inside the frame and ignores the mess beside the camera.

### occlusion culling (Hi-Z culling)
**Meaning:** Skipping objects hidden behind other geometry. It can use precomputed visibility, GPU queries or a hierarchical depth buffer (Hi-Z) to test bounding boxes against what is already drawn.
**Usage:** "Occlusion culling saves a lot indoors, the walls hide most of the building."
**Related:** frustum culling, depth buffer (z-buffer), mesh shader (meshlet, task shader), overdraw
**Plain:** The game skips drawing things you couldn't see anyway because something solid is in front of them.
**Simple:** You don't need to set the table in a room whose door stays closed during the visit.

### backface culling (winding order)
**Meaning:** Discarding triangles that face away from the camera, judged by whether their vertices appear clockwise or counterclockwise on screen. It roughly halves pixel work on closed meshes, and a wrong winding order makes surfaces vanish.
**Usage:** "The imported model looks inside out, the mirroring flipped its winding order."
**Related:** frustum culling, triangle mesh (mesh, polygon mesh), rasterization
**Plain:** The game skips the back sides of surfaces, which you can't see on a solid object.
**Simple:** When you look at a closed box, there is no need to paint the inside faces.

### level of detail (LOD)
**Meaning:** Using simpler versions of a model, material or effect when it is small on screen or far away. Engines switch by screen size or distance, saving vertex, shading and memory cost with little visible difference.
**Usage:** "The distant trees still use the full mesh, set up the LOD chain."
**Related:** LOD popping (dithered LOD transition), impostor (billboard LOD), mipmaps (mip levels), Nanite (virtualized geometry)
**Plain:** Faraway objects are drawn in less detail, because you couldn't tell the difference anyway.
**Simple:** From a plane, a house is a small box. Only when you walk up do you see the window frames.

### LOD popping (dithered LOD transition)
**Meaning:** The visible jump when an object switches between detail levels. Engines hide it by tuning switch distances, adding hysteresis, or cross-fading both versions with a dither pattern that TAA smooths.
**Usage:** "The rocks pop as you walk up, turn on the dithered transition."
**Related:** level of detail (LOD), impostor (billboard LOD), temporal anti-aliasing (TAA)
**Plain:** You notice an object suddenly change shape as you get closer. Games fade between the versions to hide it.
**Simple:** A slideshow that fades from one photo to the next instead of jumping.

### impostor (billboard LOD)
**Meaning:** A flat card showing a pre-rendered picture of a 3D object, turned toward the camera and used at long distance. Better versions store views from several angles so lighting and shape still look plausible.
**Usage:** "Beyond 300 meters the forest is just impostors."
**Related:** level of detail (LOD), LOD popping (dithered LOD transition), texture
**Plain:** A faraway 3D object is replaced by a flat picture of itself, which is much cheaper to draw.
**Simple:** A painted backdrop of distant mountains on a theater stage: from the seats it looks deep.

### material
**Meaning:** A shader combined with its settings and textures that defines how a surface looks and is rendered, such as opacity and culling. Many material instances can share one shader with different values.
**Usage:** "Make a material instance with a red tint instead of duplicating the shader."
**Related:** shader, texture, physically based rendering (PBR), draw call batching (static and dynamic batching)
**Plain:** The recipe for a surface's appearance, such as rusty metal or wet stone, that can be put on any object.
**Simple:** Fabric choices for a sofa: the frame stays the same, and the cover decides whether it looks like leather or velvet.

### physically based rendering (PBR)
**Meaning:** Shading that follows how light behaves on real surfaces, conserving energy and using parameters such as base color, roughness and metalness. Assets then look consistent under different lighting.
**Usage:** "The roughness map is inverted, that's why the PBR material looks wet."
**Related:** material, global illumination (GI), texture, light probe (irradiance volume)
**Plain:** A way of drawing surfaces that imitates real light, so metal looks like metal in sunshine and indoors.
**Simple:** A real spoon reflects the room and a wool scarf doesn't. The game uses rules that produce that difference on its own.

### global illumination (GI)
**Meaning:** Lighting that includes light bouncing between surfaces, not just direct light from sources. Engines approximate it with baked lightmaps, probes, screen-space methods or ray tracing.
**Usage:** "The room is pitch black under the table because we have no GI in this build."
**Related:** light baking (lightmap), light probe (irradiance volume), ambient occlusion (SSAO), Lumen (Unreal global illumination)
**Plain:** Light that bounces off walls and floors and brightens places the lamp doesn't reach directly.
**Simple:** A white floor in sunlight brightens the ceiling, even though no sun shines up there.

### light baking (lightmap)
**Meaning:** Computing the lighting of static objects ahead of time and storing it in textures called lightmaps. It is cheap at runtime and can look very good, but moving lights and objects don't update it.
**Usage:** "You moved the wall after the bake, rebuild the lightmaps."
**Related:** global illumination (GI), light probe (irradiance volume), UV coordinates (texture coordinates), shadow map (cascaded shadow maps)
**Plain:** The game calculates the light for scenery in advance and paints it on, so it doesn't have to work it out while you play.
**Simple:** Painting shadows directly onto a model railway: it looks great until you move the lamp.

### light probe (irradiance volume)
**Meaning:** A point, or grid of points, that stores the light arriving from all directions, usually baked. Moving objects blend nearby probes to get indirect light that matches the static lightmapped scene.
**Usage:** "The character stays bright in the cave, there are no light probes in there."
**Related:** light baking (lightmap), global illumination (GI), physically based rendering (PBR)
**Plain:** Invisible sample spots that remember how the light looks there, so a passing character is lit like its surroundings.
**Simple:** Someone notes the brightness at spots around a house, and visitors are made up to match the nearest note.

### shadow map (cascaded shadow maps)
**Meaning:** A depth image rendered from a light's view; a pixel is in shadow if something is closer to the light than it is. Cascades use several maps at different distances so sun shadows stay sharp near the camera.
**Usage:** "The blocky shadow edge is where the second cascade takes over."
**Related:** depth buffer (z-buffer), ambient occlusion (SSAO), light baking (lightmap), render target (offscreen texture)
**Plain:** The game first looks from the lamp's point of view to see what it can reach. Everything else is drawn in shadow.
**Simple:** Stand where the lamp is: whatever you can't see from there is in the dark.

### ambient occlusion (SSAO)
**Meaning:** Darkening of creases, corners and contact areas where surrounding geometry blocks ambient light. Screen-space ambient occlusion (SSAO) estimates it from the depth buffer, so it misses things that are off screen.
**Usage:** "Without SSAO the furniture looks like it's floating."
**Related:** global illumination (GI), depth buffer (z-buffer), deferred shading (deferred rendering), ghosting (temporal artifact)
**Plain:** Corners and gaps are made a bit darker, as in real life, which makes objects look like they touch the ground.
**Simple:** The dust-colored shade in the corner of a room where walls and floor meet.

### temporal anti-aliasing (TAA)
**Meaning:** Smoothing jagged and shimmering edges by shifting the camera slightly each frame and blending with previous frames, reprojected using motion vectors. It is cheap and effective but can blur the image or leave trails.
**Usage:** "TAA smears the thin wires, check that they write motion vectors."
**Related:** motion vectors (velocity buffer), ghosting (temporal artifact), denoiser, render scale (internal resolution)
**Plain:** The game smooths rough edges by mixing the current picture with the recent ones.
**Simple:** Averaging several slightly shifted photos of a staircase edge gives a softer line than any single shot.

### motion vectors (velocity buffer)
**Meaning:** A per-pixel record of how far each visible surface moved on screen since the previous frame. TAA, upscalers, frame generation and motion blur use it to find where a pixel came from.
**Usage:** "The animated flag ghosts because its shader doesn't output motion vectors."
**Related:** temporal anti-aliasing (TAA), frame generation (interpolated frames), ghosting (temporal artifact)
**Plain:** For each dot on screen, the game notes which way and how far it moved, so it can reuse the last picture correctly.
**Simple:** Little arrows on a photo of a race showing where each runner was a moment ago.

### ghosting (temporal artifact)
**Meaning:** Faint copies or trails behind moving things, caused when an effect reuses history that no longer matches, through missing or wrong motion vectors or newly revealed areas. History rejection and clamping reduce it.
**Usage:** "There's ghosting behind the sword swing, tighten the history clamp."
**Related:** temporal anti-aliasing (TAA), motion vectors (velocity buffer), denoiser, frame generation (interpolated frames)
**Plain:** A faint shadow of where something just was stays visible on screen.
**Simple:** A long-exposure photo of a waving hand shows see-through copies trailing behind it.

### acceleration structure (BLAS, TLAS)
**Meaning:** The GPU tree that lets rays find triangles quickly. Bottom-level structures (BLAS) hold each mesh's geometry, and a top-level structure (TLAS) holds placed instances of them and is updated as objects move.
**Usage:** "Skinned characters need their BLAS refit every frame, which is where the time goes."
**Related:** bounding volume hierarchy (BVH), denoiser, global illumination (GI), triangle mesh (mesh, polygon mesh)
**Plain:** A sorted index of all the shapes in a scene that helps the graphics chip find what a ray of light would hit.
**Simple:** A building directory: first find the right floor, then the right office, instead of knocking on every door.

### denoiser
**Meaning:** A filter that turns the grainy result of ray tracing with very few samples per pixel into a clean image, using neighboring pixels, previous frames and hints such as normals and depth. It can blur detail or lag behind changes.
**Usage:** "The reflections crawl in the corners, the denoiser isn't getting enough samples there."
**Related:** acceleration structure (BLAS, TLAS), temporal anti-aliasing (TAA), ghosting (temporal artifact), global illumination (GI)
**Plain:** A cleanup step that removes speckles from a picture made with only a little light calculation.
**Simple:** Smoothing a grainy night photo taken on a phone, so faces look clear again.

### shader compilation stutter (PSO hitch)
**Meaning:** A frame hitch when the driver has to compile a new pipeline state object (PSO), the bundle of shaders and render settings, the first time it is used during play. Building pipelines ahead of time avoids it.
**Usage:** "The first time each spell is cast the game hitches, that's shader compilation."
**Related:** PSO precaching (shader warmup), driver shader cache, shader bytecode (compiled shader binary), graphics driver (GPU driver)
**Plain:** The game freezes for a moment when it first needs a new visual effect, because that program is still being prepared.
**Simple:** A band stops mid-concert to tune an instrument they only take out for one song.

### PSO precaching (shader warmup)
**Meaning:** Creating the needed pipeline state objects during loading or in the background before they are first drawn, based on recorded lists or on what the loaded assets require. It moves compile time out of gameplay.
**Usage:** "Warm up the PSOs behind the loading screen so the first fight doesn't hitch."
**Related:** shader compilation stutter (PSO hitch), driver shader cache, material, shader bytecode (compiled shader binary)
**Plain:** The game prepares its visual effects in advance, so it doesn't pause to prepare them while you play.
**Simple:** Laying out all the ingredients before guests arrive instead of shopping halfway through dinner.

### driver shader cache
**Meaning:** A store on disk where the graphics driver keeps compiled shader machine code for reuse in later runs. A driver update or a changed shader invalidates entries, so hitches can return.
**Usage:** "Delete the driver shader cache before you test, or you won't see the first run stutter."
**Related:** shader compilation stutter (PSO hitch), PSO precaching (shader warmup), graphics driver (GPU driver)
**Plain:** The graphics software saves its prepared effect programs, so the next start is smoother.
**Simple:** Keeping the notes from a translation so you don't translate the same letter twice.

### feature level (graphics feature tier)
**Meaning:** A defined set of GPU capabilities that a renderer can require or check for, such as Direct3D feature levels. Engines use tiers to pick fallback paths on older or weaker hardware.
**Usage:** "That GPU only reports the lower feature level, so fall back to the simple shadow path."
**Related:** graphics API, graphics driver (GPU driver), software renderer (WARP, CPU rasterizer)
**Plain:** A grade that says which graphics abilities a device has, so the game knows what it can ask for.
**Simple:** A driving license class: it tells you which kinds of vehicles you are allowed to drive.

### software renderer (WARP, CPU rasterizer)
**Meaning:** A renderer that draws entirely on the CPU. Microsoft's WARP implements Direct3D this way, and engines use such renderers for headless test machines, fallbacks and for learning how the pipeline works.
**Usage:** "The build server has no graphics card, so run the screenshot tests on WARP."
**Related:** rasterization, graphics API, feature level (graphics feature tier), GPU (graphics processing unit)
**Plain:** The main processor draws the pictures itself, without a graphics chip. It works but is much slower.
**Simple:** Calculating by hand what a calculator could do: fine for checking, too slow for heavy use.

### 2D renderer (sprite batcher)
**Meaning:** The part of an engine that draws sprites and shapes, collecting many quads that share a texture and state into one vertex buffer and one draw call. Texture atlases and stable sort order keep batches large.
**Usage:** "Put the UI icons in one atlas so the sprite batcher doesn't break the batch every quad."
**Related:** draw call batching (static and dynamic batching), texture, render queue (render order), text rendering (glyph atlas, SDF fonts)
**Plain:** The part that draws flat pictures such as characters in a side-view game, and groups them to go faster.
**Simple:** Printing many stickers on one sheet in a single pass instead of one pass per sticker.

### text rendering (glyph atlas, SDF fonts)
**Meaning:** Drawing text by laying out characters and rendering each glyph from a shared texture atlas. Signed distance field (SDF) fonts store the distance to the letter's edge, so text stays crisp when scaled and gets cheap outlines.
**Usage:** "Use an SDF font for the damage numbers, they scale up without turning blurry."
**Related:** 2D renderer (sprite batcher), texture, texture filtering (bilinear, anisotropic), Unreal Slate and UMG
**Plain:** Game text is often drawn from one big sheet of letters. A clever kind of sheet keeps them sharp at any size.
**Simple:** A set of letter stamps kept in one tray: you pick each letter and press it onto the page.

### render target (offscreen texture)
**Meaning:** A texture the GPU draws into instead of the screen, so a later pass can read it. Shadow maps, mirrors, minimaps and post-processing all work this way.
**Usage:** "Render the security camera view into a render target and put it on the monitor mesh."
**Related:** back buffer and front buffer, deferred shading (deferred rendering), shadow map (cascaded shadow maps), texture
**Plain:** A hidden canvas the game paints on first and then uses as a picture inside the scene.
**Simple:** Drawing a picture on a separate sheet and then sticking it into a frame on the wall of a bigger drawing.

### render scale (internal resolution)
**Meaning:** The factor between the resolution the 3D scene is rendered at and the output resolution. Lower values save GPU time and are upscaled to the display, higher values supersample, and UI is usually drawn at full resolution.
**Usage:** "Drop the render scale to 80 percent on that laptop and keep the HUD sharp."
**Related:** fill rate (pixel-bound), temporal anti-aliasing (TAA), frame generation (interpolated frames), render target (offscreen texture)
**Plain:** The game can draw the world a bit smaller and stretch it to fit the screen, which runs faster.
**Simple:** Print a small photo and enlarge it: quicker and cheaper, but a little softer than printing large.

### split-screen rendering (multiple views)
**Meaning:** Rendering two or more camera views into parts of the same frame for local multiplayer. Each view needs its own culling and draw work, so detail and effects are often reduced to keep the frame rate.
**Usage:** "In four player split screen we shorten the draw distance and halve the shadow quality."
**Related:** frustum culling, level of detail (LOD), render target (offscreen texture), stereo rendering (multiview, single-pass stereo)
**Plain:** Two or more players share one screen, and the game has to draw the world once from each point of view.
**Simple:** One artist painting four views of the same room at once has to keep each painting simpler.

### stereo rendering (multiview, single-pass stereo)
**Meaning:** Drawing a slightly different view for each eye in VR. Multiview or single-pass instanced techniques submit the scene once and have the GPU write both views, which saves much CPU and some geometry work.
**Usage:** "That effect only shows in the left eye, its shader ignores the multiview index."
**Related:** split-screen rendering (multiple views), forward rendering (Forward+), variable refresh rate (VRR, G-Sync, FreeSync)
**Plain:** A virtual reality headset needs one picture per eye. Newer methods draw both without doing all the preparation twice.
**Simple:** A stamp with two pads that prints the left and right picture in one press.

### virtual texturing (sparse texture streaming)
**Meaning:** Treating huge textures as small tiles and keeping only the ones visible at the needed mip level in GPU memory. A page table redirects lookups, and missing tiles appear blurry until they load.
**Usage:** "The terrain is blurry for a second after teleporting, the virtual texture tiles are still streaming in."
**Related:** mipmaps (mip levels), texture, World Partition (Unreal), Nanite (virtualized geometry)
**Plain:** The game loads only the pieces of giant pictures that you can currently see, to save memory.
**Simple:** You only unfold the part of a huge wall map that covers the street you are looking for.

### Direct3D root constants and push constants
**Meaning:** A few values written straight into the command stream and read by shaders without creating a buffer: root constants in Direct3D 12 and push constants in Vulkan. Space is very limited, so they suit indices and small per-draw data.
**Usage:** "Pass the object index as a push constant instead of updating a uniform buffer per draw."
**Related:** graphics API, shader, draw call batching (static and dynamic batching), GPU timeline (fences, semaphores)
**Plain:** A very small note sent along with a drawing order, carrying a few numbers the graphics program needs.
**Simple:** Writing the table number directly on the order slip instead of filing it in a separate folder.
