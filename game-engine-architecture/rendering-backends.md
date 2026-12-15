### RHI (render hardware interface)
**Meaning:** The thin abstraction over GPU driver APIs (Direct3D, Vulkan, Metal, OpenGL) that exposes device, command queues, swapchains, and resources in a hardware-agnostic way.
**Usage:** "The RHI layer translates our API calls to the appropriate DX12/Vulkan commands."
**Related:** graphics API, swapchain, command queue, resource

### graphics abstraction layer (GAL)
**Meaning:** A higher-level wrapper around the RHI that provides unified types and functions for rendering resources, independent of the underlying API.
**Usage:** "We use the GAL to create buffers and textures without knowing if we're on DX12 or Vulkan."
**Related:** RHI, renderer, resource, API bridge

### frame graph (FG)
**Meaning:** A dependency graph of render passes that the engine generates each frame; encodes resource usage and insertion points for custom render logic.
**Usage:** "The frame graph schedules G-buffers, shadows, and post-process in the correct order."
**Related:** render pass, resource barrier, render pass, pass dependency

### render pass (pass)
**Meaning:** A unit of rendering work that reads/writes a set of resources; bounded by begin/end markers and can have associated load/store actions.
**Usage:** "Each forward+ render pass clears its G-buffer attachments before shading."
**Related:** frame graph, resource barrier, load action, store action

### resource barrier (barrier)
**Meaning:** A command that transitions a resource between layouts or states (e.g., general -> render target) before the next pass uses it.
**Usage:** "Insert a barrier after the G-buffer to transition depth to shader-read."
**Related:** frame graph, render pass, state transition, GPU resource

### shader permutation management (perm)
**Meaning:** The strategy of generating or selecting shader variants based on enabled features (LOD, shadows, skinning, etc.) to avoid pipeline state changes.
**Usage:** "The perm generator emits DX12 root signatures for all feature combinations."
**Related:** shader, pipeline state, feature set, compile cache

### GPU resource lifetime (gpu resource life)
**Meaning:** The allocation, usage, and deallocation cycle of GPU memory (buffers, textures, images); managed via heaps, allocators, or explicit barriers.
**Usage:** "Track GPU resource lifetime to avoid stale heap references across frames."
**Related:** RHI, memory allocator, command queue, swapchain

### swapchain management (swapchain)
**Meaning:** The creation, presentation, and reconstruction of the chain of back buffers used for frame rendering vs. VSync/present interval control.
**Usage:** "Recreate the swapchain on window resize; keep the old buffers until the new chain is ready."
**Related:** RHI, back buffer, present, VSync, window resize

### PC display/output handling (display output)
**Meaning:** The handling of monitor enumeration, resolution modes, refresh rates, HDR signaling and color space conversion for PC output.
**Usage:** "Enumerate available display modes and select the one matching the user's desktop resolution."
**Related:** RHI, swapchain management, HDR output, color space

### device object (device)
**Meaning:** The central GPU abstraction representing the graphics hardware (VkDevice, ID3D12Device); all resources and commands are created through it.
**Usage:** "Create the device object once at startup and keep it alive for the engine's lifetime."
**Related:** RHI, graphics abstraction layer, command queue, adapter

### adapter (GPU adapter)
**Meaning:** The physical GPU enumerated from the driver, with vendor, memory and feature info used to pick and validate hardware.
**Usage:** "Query the adapter's feature levels before creating any resources."
**Related:** device object, RHI, feature levels, explicit multi-GPU

### command list (command buffer)
**Meaning:** A recorded sequence of GPU commands built on the CPU and later submitted; recording happens into command lists per frame.
**Usage:** "Record the shadow pass into its own command list to submit it separately."
**Related:** command queue submission, render pass, frame graph, multithreaded command recording

### command queue submission (queue submit)
**Meaning:** Handing recorded command lists to the GPU queue for execution, with semaphores ordering present and compute work.
**Usage:** "Queue submit waits on the presentation semaphore before executing the frame's lists."
**Related:** command list, swapchain management, GPU timestamp, present interval

### multithreaded command recording
**Meaning:** Recording command lists on worker threads in parallel, with the render thread only executing or submitting them.
**Usage:** "Multithreaded command recording keeps the render thread free while six workers record passes."
**Related:** command list, job system, render thread, frame graph

### pipeline state object (PSO)
**Meaning:** A precompiled bundle of full graphics pipeline state (shaders, blend, raster, topology) validated and created up front.
**Usage:** "Cache PSOs so we don't recompile pipeline state on every state change."
**Related:** shader permutation management, pipeline cache, RHI, rasterizer state

### pipeline cache
**Meaning:** Serialized compiled pipeline state stored on disk so subsequent runs skip expensive driver-side PSO compilation.
**Usage:** "Ship the pipeline cache with the game; first launch after install is smooth."
**Related:** PSO, shader compilation, frame pacing, asset pipeline

### descriptor binding (descriptor sets, root signatures)
**Meaning:** The declaration of how shaders access resources (uniform buffers, textures, samplers) via descriptor sets (Vulkan) or root signatures (DX12).
**Usage:** "Update the descriptor binding each frame with the new camera and material buffers."
**Related:** uniform buffer, storage buffer, PSO, RHI

### buffer object (vertex/index buffers)
**Meaning:** GPU memory blocks holding vertex attribute or index data used by the pipeline during draw calls.
**Usage:** "Upload the mesh vertex buffer to a GPU-visible heap at load time."
**Related:** RHI, GPU memory heaps, staging buffer, texture object and view

### uniform buffer (UBO, constant buffer)
**Meaning:** A small GPU buffer holding per-draw or per-frame scalar data (matrices, lights) bound to shader stages.
**Usage:** "Pack the view-projection matrix into the uniform buffer each frame."
**Related:** descriptor binding, storage buffer, GPU memory heaps, frame graph

### storage buffer (SSBO)
**Meaning:** A large read/write GPU buffer enabling GPU-driven workloads like culling, particle simulation and indirect draws.
**Usage:** "The GPU writes visible object indices into a storage buffer for indirect draws."
**Related:** GPU-driven rendering, bindless rendering, buffer object, compute shader

### texture object and view
**Meaning:** A texture separates raw GPU memory (texture object) from the typed view (image view, RTV, SRV) shaders and passes use it with.
**Usage:** "Create one texture object and alias views for depth, color and sampling."
**Related:** render target view, resource aliasing, sampler object, RHI

### sampler object
**Meaning:** GPU state defining filtering, addressing and comparison behavior applied when a texture is sampled.
**Usage:** "Reuse one linear-wrap sampler across all material textures."
**Related:** texture object and view, descriptor binding, filtering

### render target view (RTV) and depth-stencil view (DSV)
**Meaning:** Typed views onto color and depth/stencil surfaces that passes write into, defining format and dimensions.
**Usage:** "Attach the RTV and DSV to the pass before issuing draws."
**Related:** framebuffer, texture object and view, render pass, depth-stencil state

### framebuffer (render pass attachment)
**Meaning:** The collection of color, depth and resolve attachments a pass renders into, described by their formats and samples.
**Usage:** "The framebuffer declares eight-bit color plus 24-bit depth attachments."
**Related:** render target view, load/store action, MSAA, render pass

### load/store action
**Meaning:** Per-attachment hints telling the GPU whether to clear, load existing content or discard/resolve data at pass boundaries, enabling tile-memory optimization.
**Usage:** "Set store-action discard on the transient G-buffer to keep it on tile memory."
**Related:** framebuffer, render pass, bandwidth, load action

### multisample anti-aliasing (MSAA)
**Meaning:** Hardware edge antialiasing that samples coverage per pixel, resolved to a single-sample target at pass end.
**Usage:** "Four-sample MSAA with a resolve attachment gives clean edges cheaply."
**Related:** framebuffer, load/store action, render target view, bandwidth

### depth-stencil state
**Meaning:** Pipeline configuration controlling depth testing, writing, comparison function and stencil operations.
**Usage:** "Disable depth writes for transparents but keep depth testing on."
**Related:** PSO, blending state, render target view, rasterizer state

### blending state
**Meaning:** Pipeline configuration defining how source and destination colors combine (alpha blend, additive, multiply) per attachment.
**Usage:** "Switch blending state to additive for the glow pass."
**Related:** PSO, depth-stencil state, render pass, transparency

### rasterizer state
**Meaning:** Pipeline configuration for cull mode, front/back face winding, polygon mode and viewport/scissor setup.
**Usage:** "The rasterizer state enables back-face culling for opaque meshes."
**Related:** PSO, depth-stencil state, blending state, render pass

### shader stage
**Meaning:** A programmable point in the graphics pipeline (vertex, hull, domain, geometry, mesh, fragment/pixel, compute) each running its own shader program.
**Usage:** "Move the lighting math into the mesh shader stage to cut vertex work."
**Related:** shader compilation, PSO, compute shader, shader permutation management

### shader compilation (DXC, SPIR-V)
**Meaning:** Translating shader source into GPU-targetable bytecode (DXC/HLSL, SPIR-V) ahead of time or at runtime with caching.
**Usage:** "Precompile all shaders with DXC at build time and embed the binaries."
**Related:** PSO, pipeline cache, shader variant explosion, stutter

### shader variant explosion
**Meaning:** The combinatorial growth of shader permutations when many features multiply together, causing build bloat and PSO compile stalls.
**Usage:** "Cut shader variant explosion by folding fog and fog-color into one keyword."
**Related:** shader permutation management, pipeline cache, PSO, shader compilation

### flip model (flip vs blit)
**Meaning:** A present mode where the app rotates through OS-owned back buffers, the low-overhead Windows default; blit copies to a scanout target instead.
**Usage:** "Use flip model present; fall back to blit only for legacy borderless needs."
**Related:** swapchain management, present interval, frame pacing, triple buffering

### present interval (vsync)
**Meaning:** The presentation timing mode (wait for vertical blank, immediate, or targeted) controlling tearing, latency and framerate caps.
**Usage:** "Present interval one gives us low latency without tearing."
**Related:** swapchain management, flip model, frame pacing, triple buffering

### triple buffering
**Meaning:** Keeping three or more back buffers so the GPU can render the next frame while one is queued and one is displayed, hiding stalls.
**Usage:** "Triple buffering lets the GPU run ahead when vsync jitters."
**Related:** swapchain management, frame queue depth, present interval, flip model

### frame queue depth
**Meaning:** How many completed frames the GPU may run ahead of presentation; too deep adds latency, too shallow risks stalls.
**Usage:** "Cap frame queue depth at two to keep input latency predictable."
**Related:** triple buffering, present interval, frame pacing, swapchain management

### HDR output
**Meaning:** Signaling and rendering to high-dynamic-range display standards (ST 2084, HLG) with metadata and extended luminance.
**Usage:** "Detect HDR output support and enable the scRGB path on compatible displays."
**Related:** color space, swapchain management, tonemapping, PC display/output handling

### color space (gamma, scRGB)
**Meaning:** The numeric encoding of colors (sRGB, linear, scRGB) and conversion points where the pipeline must convert correctly.
**Usage:** "Sample textures as sRGB and keep lighting math in linear space."
**Related:** HDR output, render target view, PC display/output handling, tonemapping

### dynamic resolution scaling
**Meaning:** Adjusting internal render resolution up or down to hold a framerate target, then upsampling to the display resolution.
**Usage:** "Dynamic resolution scaling dropped us to 85% during heavy combat."
**Related:** frame pacing, present interval, frame timing budget, upscaling

### explicit multi-GPU (mGPU)
**Meaning:** Using multiple GPUs via explicit multi-adapter APIs, splitting frames or alternate-frame rendering across devices.
**Usage:** "Explicit multi-GPU lets the test rig combine two cards for headroom."
**Related:** adapter, device object, command queue submission, frame pacing

### GPU timestamp (timestamp queries)
**Meaning:** GPU-side timing marks written by timestamp queries to measure per-pass GPU duration without CPU round trips.
**Usage:** "GPU timestamps show the shadow pass takes 2.1 ms on this card."
**Related:** profiling, command queue submission, frame graph, render capture

### resource aliasing (suballocation)
**Meaning:** Overlapping multiple resources into shared memory regions whose lifetimes don't intersect, cutting total VRAM use.
**Usage:** "Resource aliasing fits the whole G-buffer set into one 16 MB allocation."
**Related:** GPU resource lifetime, GPU memory heaps, texture object and view, bandwidth

### GPU memory heaps (upload heap, default heap)
**Meaning:** Named memory pools with different access characteristics (upload heaps are CPU-writable, default heaps GPU-optimized) chosen per resource usage.
**Usage:** "Put dynamic meshes in the upload heap and static textures in the default heap."
**Related:** staging buffer, GPU resource lifetime, buffer object, resource aliasing

### staging buffer
**Meaning:** A CPU-accessible buffer used to stage data before copying it to GPU-only memory, often with async transfer.
**Usage:** "Fill the staging buffer on a worker thread, then copy-upload during the frame."
**Related:** GPU memory heaps, buffer object, async compute, readback

### readback
**Meaning:** Copying GPU results (picking buffers, occlusion results, GPU culling output) back to CPU memory, usually one or more frames delayed.
**Usage:** "Readback gives us the click-picked entity id a frame later."
**Related:** occlusion query, staging buffer, GPU-driven rendering, GPU timeline

### async compute
**Meaning:** Running compute and graphics work concurrently on separate queues or interleaved, using shader cores the rasterizer leaves idle.
**Usage:** "Async compute overlaps the particle simulation with the opaque pass."
**Related:** command queue submission, compute shader, storage buffer, bandwidth

### bindless rendering
**Meaning:** A scheme where shaders index resources from large GPU-resident tables instead of binding per-draw descriptors, enabling massive scene counts.
**Usage:** "Bindless rendering removes per-draw descriptor updates entirely."
**Related:** descriptor binding, storage buffer, GPU-driven rendering, RHI

### GPU-driven rendering (GPU culling, indirect draw)
**Meaning:** Moving scene management to the GPU (culling, LOD selection, draw command generation) with the CPU issuing few or indirect draws.
**Usage:** "GPU-driven rendering keeps the CPU at one indirect dispatch regardless of object count."
**Related:** storage buffer, occlusion query, readback, bindless rendering

### occlusion query
**Meaning:** A GPU query counting pixels that pass the depth test, telling the CPU whether an object was visible last frame.
**Usage:** "Occlusion queries cull the buildings hidden behind the hill."
**Related:** GPU-driven rendering, spatial culling, readback, profiling

### ray tracing pipeline
**Meaning:** The hardware RT pipeline (BLAS/TLAS, ray generation, hit groups) used for reflections, shadows, AO and GI.
**Usage:** "Build the TLAS each frame and run the ray tracing pipeline for reflections."
**Related:** RHI, shader stage, acceleration structure, render pass

### render capture (API debugging)
**Meaning:** Recording a frame's API calls (RenderDoc, PIX) for offline inspection of passes, resources and state.
**Usage:** "Take a render capture of the glitched frame and step through the passes."
**Related:** render pass, profiling, command list, GPU timestamp

### draw call
**Meaning:** One CPU-to-GPU command submitting geometry with its bound state; the unit engines batch and minimize for performance.
**Usage:** "Merge the props into one material to cut the draw call count."
**Related:** GPU instancing, PSO, bindless rendering, GPU-driven rendering

### GPU instancing
**Meaning:** Drawing many copies of the same geometry with per-instance data in one or few calls, cutting state changes and CPU work.
**Usage:** "GPU instancing renders the whole forest in a single call."
**Related:** draw call, storage buffer, GPU-driven rendering, buffer object

### transparency sorting
**Meaning:** Ordering transparent draws back-to-front (per-object or per-pixel) so blended layers composite correctly.
**Usage:** "Transparency sorting flips the order when the camera crosses the glass."
**Related:** blending state, render pass, draw call, depth-stencil state

### tonemapping
**Meaning:** Mapping HDR scene-referred colors to display-referred output, controlling contrast, exposure and highlight rolloff.
**Usage:** "Tonemapping with a filmic curve keeps the sunset highlights from clipping."
**Related:** HDR output, color space, post-processing, render target view

### post-processing
**Meaning:** Full-screen effects applied after the scene pass (bloom, depth of field, color grading, AA) as chained passes.
**Usage:** "The post-processing chain runs bloom before the final grade."
**Related:** tonemapping, render pass, framebuffer, dynamic resolution scaling

### shadow pass
**Meaning:** The render pass producing depth maps from the light's viewpoint used to shadow the scene.
**Usage:** "The shadow pass renders the depth atlas before the main lighting pass."
**Related:** render pass, depth-stencil state, framebuffer, render capture

### G-buffer (deferred targets)
**Meaning:** The set of render targets storing per-pixel material data (albedo, normal, roughness) enabling deferred shading.
**Usage:** "Encode roughness in the G-buffer's fourth channel for the lighting pass."
**Related:** render target view, framebuffer, load/store action, tiled/clustered lighting

### tiled/clustered lighting
**Meaning:** Dividing the view into screen tiles or 3D clusters so each region only tests the lights affecting it, scaling to many lights.
**Usage:** "Clustered lighting handles two hundred dynamic lights without per-object loops."
**Related:** G-buffer, compute shader, render pass, storage buffer

### upscaling
**Meaning:** Reconstructing a higher output resolution from a lower internal resolution, spatially or temporally, to reclaim framerate.
**Usage:** "Upscaling from 720p to 1440p buys us headroom in crowded scenes."
**Related:** dynamic resolution scaling, frame pacing, post-processing, present interval

### GPU timeline (fences, semaphores)
**Meaning:** Synchronization primitives ordering GPU work against CPU reads and presentation, marking when submitted work completes.
**Usage:** "Wait on the fence before reading back the occlusion results."
**Related:** command queue submission, readback, swapchain management, occlusion query