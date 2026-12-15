### rasterization (raster)
**Meaning:** The process of converting geometric primitives (triangles, lines, points) into a raster image (pixels) via scan conversion and fragment shading.
**Usage:** "The raster pass takes ~3ms; we need to optimize the vertex shader to get below 2ms."
**Related:** draw calls, fragment shading, screen-space effects, overdraw

### deferred rendering (deferred)
**Meaning:** Geometry is rendered to a set of render targets (G-buffers) storing material properties, then lighting is computed in a separate pass using those stored attributes.
**Usage:** "Switching to deferred let us add 8 lights per frame without per-light geometry traversal."
**Related:** forward rendering, tiled shading, G-buffer, light index

### forward rendering (forward)
**Meaning:** Geometry and lighting are processed in a single pass; each light shades the affected geometry immediately after vertex processing.
**Usage:** "Forward is simpler but we cap at 4 lights; adding more kills the frame rate."
**Related:** per-light culling, shader complexity, lighting budget

### tiled/clustered rendering (clustered)
**Meaning:** The view frustum is tiled in screen space; each tile accumulates visible light indices, enabling many lights with stable performance.
**Usage:** "Clustered shading lets us run 100+ lights at 60fps without the G-buffer overhead."
**Related:** tiled light culling, compute shaders, GPU/CPU frame time

### draw call (draw call)
**Meaning:** A single GPU command (e.g. DrawIndexed, DrawInstanced) that submits geometry for rendering; each changes GPU state.
**Usage:** "We reduced draw calls from 2000 to 350 with instancing and batching."
**Related:** batching, instancing, material sorting, command list

### batching (batch)
**Meaning:** Merging multiple meshes or primitives into a single draw call, often sharing the same material or shader.
**Usage:** "GPU instancing batches thousands of identical trees into one draw call."
**Related:** merge meshes, material ID, GPU instancing, mesh aggregation

### instancing (GPU instancing)
**Meaning:** A GPU feature that draws multiple instances of the same mesh using per-instance data (transform, material index) in one draw call.
**Usage:** "Instancing reduces 5000 tree draw calls to 1; the artist approved the LOD switch."
**Related:** mesh shares, per-instance constants, material variance, hardware limits

### GPU frame time / CPU frame time
**Meaning:** The time (ms) the GPU or CPU takes to submit and render a single frame; target is typically 16.7ms for 60Hz.
**Usage:** "GPU frame time spiked to 22ms after the post-process pass; check the shader compiler traces."
**Related:** frame budget, stuttering, hitching, render thread

### overdraw (overdraw)
**Meaning:** The situation where multiple fragments write to the same pixel; each overdraw pass adds shading work without adding new visible content.
**Usage:** "The UI overlay has excessive overdraw; consolidating canvas layers cuts the fragment count by 40%."
**Related:** fragment shading, alpha blending, pixel fill rate, depth test

### culling (frustum culling)
**Meaning:** Excluding objects outside the camera's view frustum before they enter the rendering pipeline, reducing vertex and fragment work.
**Usage:** "Frustum culling removed 60% of the scene; the remaining draw calls fit the GPU budget."
**Related:** occlusion culling, LOD switching, portal rendering, visible set

### occlusion culling (occlusion query)
**Meaning:** Excluding objects whose geometry is hidden behind other geometry or walls, using depth queries or hand-authored visibility data.
**Usage:** "Occlusion culling skips the hidden corridor rooms; the level feels less crowded."
**Related:** hierarchical Z, stencil shadows, PVS, depth buffer testing

### LOD (level-of-detail)
**Meaning:** Multiple representations of a model at different resolutions; the engine selects the appropriate LOD based on distance or screen size.
**Usage:** "LOD 3 replaces the high-poly character at 15m; vertex count drops from 50k to 8k."
**Related:** mesh simplification, seam handling, distance fade, lod group

### LOD popping (LOD pop)
**Meaning:** A visible jump or flicker when the engine snaps from one LOD level to another, typically without smooth transition.
**Usage:** "LOD popping is visible at the 20m radius; we need a blend transition or higher-res transition."
**Related:** LOD blending, screen-space error, continuous LOD, lod bias

### texture streaming / streaming (texture streaming)
**Meaning:** Asynchronously loading and unloading texture mips based on camera distance and visibility, streaming them into video memory.
**Usage:** "Texture streaming streams high-res mips only when the camera approaches; open-world load times improved."
**Related:** virtual texturing, mip streaming, async upload, texture budget

### shader compilation stall / PSO cache (PSO cache)
**Meaning:** Precompiled pipeline state objects (PSOs) that avoid runtime shader compilation stalls; caching them after the first compile.
**Usage:** "Warming the PSO cache at startup eliminates the 2-second freeze on first level load."
**Related:** compile cache, shader caching, DX12 pipeline state, Vulkan pipeline cache

### DX12 / Vulkan / D3D11 terms
**Meaning:** API-specific terms: DX12 explicit command lists, Vulkan swap chains, D3D11 immediate context; each has distinct overhead and features.
**Usage:** "Switching to DX12 gave us per-frame command lists and better multi-core scaling."
**Related:** command queue, descriptor heaps, swapchain, synchronization primitives

### early-z / early fragment test
**Meaning:** A GPU optimization that discards fragments before shading when the depth buffer already determines they are occluded.
**Usage:** "Enabling early-z reduces fragment shading on occluded geometry; the depth-only pass runs before lighting."
**Related:** depth test, fragment shader, early rejection, GPU pipeline

### hierarchical-Z (HZB)
**Meaning:** A depth representation that stores compressed depth blocks for tile groups; enables efficient occlusion culling and T&A.
**Usage:** "Hierarchical-Z in the depth prepass lets the GPU skip entire tiles behind opaque geometry."
**Related:** depth compression, tile-based, occlusion, shadow mapping

### resolve / resolve target
**Meaning:** A render target that stores the resolved (averaged) result of multi-sampled color/depth; used after MSAA rendering.
**Usage:** "The resolve pass converts the MSAA render target to a single-sampled buffer for display."
**Related:** MSAA, coverage sampling, post-process, blit

### sample shading
**Meaning:** A programmable per-fragment sample count that allows custom anti-aliasing filters instead of fixed hardware resolve.
**Usage:** "Sample shading with 8 samples per pixel gives us high-quality AA; we control the filter in the shader."
**Related:** MSAA, custom filter, programmable AA, performance trade-off

### gamma / sRGB transfer
**Meaning:** The color space encoding used for rendering; sRGB transfer applies gamma correction for accurate display of colors and lighting.
**Usage:** "Forgetting sRGB framebuffer write causes colors to look washed out on capture."
**Related:** color space, linear space, bloom, tone mapping

### render target / framebuffer
**Meaning:** A GPU memory object that stores rendered pixels; can be a window surface, texture, or multi-color attachment for deferred shading.
**Usage:** "We render the G-buffer to a multi-render target; each attachment stores albedo, normal, and depth."
**Related:** FBO, attachments, deferred shading, swapchain

### swapchain
**Meaning:** A queue of render presentation buffers; the application renders to back-pictures and swaps the visible front buffer.
**Usage:** "The swapchain count of 3 enables triple-buffering; vsync stays smooth under load."
**Related:** back/front buffer, present, vsync, triple-buffer

### pipeline state object (PSO)
**Meaning:** A cached collection of shader stages, root signatures, and rasterizer state; changing PSO incurs a GPU stall.
**Usage:** "PSO compilation happens once; subsequent draws use the cached state for zero overhead."
**Related:** DX12, Vulkan pipeline, compile cache, render pipeline

### renderDoc / PIX capture
**Meaning:** GPU debugging tools that capture frame images and API calls; expose draw order, shader logs, and resource states.
**Usage:** "RenderDoc capture shows the vertex shader reading garbage; we inspect the constant buffer layout."
**Related:** frame capture, API validation, shader debug, resource debug

### viewport / scissor rect
**Meaning:** The rectangular region of the framebuffer where rendering occurs; scissor clips geometry to a sub-rectangle.
**Usage:** "The viewport matches the swapchain size; the scissor rect clips the UI to the game area."
**Related:** render area, GUI clipping, pixel rectangle, camera frustum

### blending / alpha blending
**Meaning:** Combining source and destination pixel colors using a factor; essential for transparency and compositing.
**Usage:** "SrcAlpha, InvSrcAlpha blending makes the UI semi-transparent; the compositor respects the factor."
**Related:** factor, source, destination, transparency, premultiplied

### stencil test / stencil buffer
**Meaning:** A per-pixel integer test that can mask or modify rendering based on stencil values; used for portal rendering and shadows.
**Usage:** "The stencil test prevents the stencil buffer from writing through portal walls; only the corridor renders."
**Related:** mask, reference, compare, decal, shadow volumes

### depth buffer / depth attachment
**Meaning:** A render target format that stores per-pixel depth values; used for occlusion and the depth test.
**Usage:** "A 24-bit depth buffer gives ~16.7 million depth values; precision drops near the far plane."
**Related:** format, clear value, floating-point depth, projective texturing

### render pass / subpass
**Meaning:** A logical rendering phase within a pipeline; subpasses reuse attachments and reduce memory bandwidth.
**Usage:** "The lighting pass is a subpass of the G-buffer pass; we shade using stored material attributes."
**Related:** attachment load Op, resolve, graphics pipeline, deferred shading

### render queue / render priority
**Meaning:** The ordering of draw calls based on material, render type, and distance; ensures correct overdraw and transparency.
**Usage:** "The render queue sorts transparent objects back-to-front; the compositor composites correctly."
**Related:** priority, material ID, sort key, overdraw reduction

### render thread / render worker
**Meaning:** The CPU thread that builds command buffers and submits them to the GPU; separates rendering from game logic.
**Usage:** "The render thread stalls waiting for the GPU; we moved animation skinning to a job system."
**Related:** command buffer, job system, submission, sync primitives

### command buffer / command list
**Meaning:** A recorded sequence of GPU commands (draw, clear, copy) submitted to a queue; DX12/Vulkan primary/secondary.
**Usage:** "Secondary command buffers batch static geometry; the main list records dynamic draw calls."
**Related:** recording, queue submission, heap, draw indirect

### descriptor heap / descriptor table
**Meaning:** A GPU memory region that holds descriptor handles (SRV, UAV, RTV, DSV); bound before drawing.
**Usage:** "The material's descriptor heap contains the SRV for the albedo texture and the CBV for constants."
**Related:** SRV, UAV, RTV, DSV, root signature, binding slot

### root signature / pipeline layout
**Meaning:** A DX12/Vulkan object that defines constant buffers, shader resource views, and sampler locations visible to shaders.
**Usage:** "Root signature root constants are the material constants; the shader reads them by index."
**Related:** descriptor heap, constant buffer, shader visibility, API-specific

### sync object / fence
**Meaning:** A GPU synchronization object that signals when a command queue reaches a point; used for CPU-GPU coordination.
**Usage:** "We signal a fence after the render command list; the CPU waits on it before freeing resources."
**Related:** wait, signal, GPU progress, resource barrier, double-buffering

### barrier / resource barrier
**Meaning:** A transition command that changes resource states or layouts (e.g., from copy to shader read).
**Usage:** "A barrier transitions the texture from copy destination to shader resource; the GPU waits for completion."
**Related:** state transition, layout, aliasing, synchronization, GPU hang

### renderdoc debug layer
**Meaning:** A runtime validation layer that inserts debug markers, validates API usage, and inserts breakpoints in RenderDoc.
**Usage:** "Enabling the debug layer inserts messages; we track the lost device error at initialization."
**Related:** validation, markers, insert API, error logging, production filtering

### programmable rasterizer
**Meaning:** A hypothetical or future pipeline stage where the rasterization algorithm can be customized via shader code.
**Usage:** "Programmable raster allows custom line anti-aliasing; we experiment with edge detect in the hull shader."
**Related:** geometry shader, stream output, custom primitive, API extension

### tile-based deferred rendering (TBDR)
**Meaning:** A rendering architecture (used in mobile GPUs) that renders tiles independently; limits on render target attachments.
**Usage:** "TBDR mobile GPUs require small render targets; we split the G-buffer across multiple passes."
**Related:** mobile GPU, PowerVR, tile caching, attachment limits, split rendering

### immediate mode / immediate context (D3D11)
**Meaning:** The D3D11 rendering path where commands are recorded and executed immediately; no explicit command lists.
**Usage:** "D3D11 immediate context records draw calls each frame; no command list reuse across frames."
**Related:** deferred context, immediate context, API overhead, state management

### persistent command buffer
**Meaning:** A command buffer that is reused across frames; only the changed state is updated, reducing allocation overhead.
**Usage:** "Persistent command buffers avoid reallocating 4KB of state each frame; the GPU driver maps the memory once."
**Related:** allocation, fences, state tracking, command pool, Vulkan

### async compute / command queue
**Meaning:** GPU command queues that execute compute and graphics operations concurrently; improves utilization on multi-core GPUs.
**Usage:** "Async compute hides the cost of physics simulation; the compute queue runs particle updates while the graphics queue rasterizes."
**Related:** concurrency, queue priority, stall reduction, GPU utilization

### adaptive resolution / dynamic resolution
**Meaning:** A runtime system that adjusts the render resolution each frame to maintain a target frame time.
**Usage:** "Adaptive resolution drops to 90p during the combat encounter; we smooth transitions with a history buffer."
**Related:** frame budget, resolution scaling, smoothing, hitch prevention

### variable rate shading (VRS)
**Meaning:** A shading rate that varies across the screen; reduces shading load on less important regions (corners, periphery).
**Usage:** "VRS at rate 2 for the peripheral vision; the frame time drops 3ms without visible quality loss."
**Related:** shading rate, hardware support, pixel quality, performance trade-off

### mesh shader / task shader
**Meaning:** DX12 Ultimate / Vulkan 1.3 stages that replace the fixed-function vertex shader with programmable pipelines; enable scalable geometry.
**Usage:** "Mesh shaders cull invisible geometry on the GPU; the vertex shader count drops 80%."
**Related:** task shader, geometry shader, scalability, NVIDIA RTX, AMD RDNA

### ray-query / ray-tracing core
**Meaning:** A dedicated hardware unit in modern GPUs that accelerates bounding-box intersection and ray-triangle hits.
**Usage:** "The ray-tracing core accelerates BVH traversal; we sustain 60fps with diffuse global illumination."
**Related:** RT cores, BVH, hardware acceleration, DXR, Vulkan Ray Tracing

### variable rate shading (revisited)
**Meaning:** Shading at non-uniform rates across the frame; common patterns include per-triangle, per-pixel, and per-sample rate control.
**Usage:** "Variable rate shading at rate 4 for UI overlays; text remains crisp while the game world is cheaper to shade."
**Related:** rate control, API support, quality vs. performance, NVIDIA VRS

### sample counting / adaptive sample count
**Meaning:** A temporal accumulator that increases sample count when motion is detected and decreases when static; reduces noise vs. cost.
**Usage:** "Adaptive sample count starts at 4 per pixel; if motion vectors change, we ramp up to 16 for convergence."
**Related:** temporal AA, convergence, noise, history buffer, motion magnitude

### skinning / vertex skinning
**Meaning:** The process of transforming mesh vertices by a bone hierarchy; per-vertex bone weights and bone transform matrices.
**Usage:** "GPU skinning in the vertex shader; 4 bones per vertex is the typical limit for performance."
**Related:** bone matrix palette, GPU skinning, CPU skinning, four-bone limit

### geometry shader / stream output
**Meaning:** A shader stage that can generate new geometry (points, lines, primitives) or transform feedback output.
**Usage:** "Geometry shader emits particle trails; the stream output buffer captures positions for the CPU."
**Related:** transform feedback, primitive generation, max vertices, GPU pipeline

### tessellation control / evaluation
**Meaning:** Fixed-function or programmable stages that subdivide patch geometry; TCS patches and TEVS generate surface points.
**Usage:** "Tessellation controls the patch size; the evaluation shader computes the vertex position inside the patch."
**Related:** subdivison, patch, TCS, TEV, GPU displacement

### compute shader / GPU compute
**Meaning:** A shader stage that performs arbitrary computation on the GPU; not tied to rasterization; used for physics, sim, data processing.
**Usage:** "A compute shader raytraces shadows; the GPU drives the BVH traverse and shadow queries."
**Related:** SIMD, work group, shared memory, API dispatch, general purpose GPU

### pipeline statistics query
**Meaning:** A GPU query that returns counters (primitives generated, fragments shaded, etc.); helps optimize rendering performance.
**Usage:** "A statistics query tells us the fragment shader ran 2M times; we profile the light loop."
**Related:** query object, counter, timestamp, GPU performance, optimization

### occlusion query result available
**Meaning:** A synchronization point that the CPU can poll to learn whether the GPU has finished an occlusion query result.
**Usage:** "We poll the occlusion query result before rendering UI elements; only visible items are drawn."
**Related:** query result, GPU readback, CPU stall, visibility set

### render quality preset
**Meaning:** A preconfigured set of rendering options (shadow resolution, AA level, VRS rate, texture quality) for different hardware tiers.
**Usage:** "Quality preset enables 4x MSAA, medium VRS, and 4K textures; the budget is 33ms per frame."
**Related:** graphics settings, tiered rendering, hardware class, config file

### post-process bloom
**Meaning:** A blur-based effect that simulates light scattering; often requires multiple downsample/upsample passes.
**Usage:** "Bloom uses a ping-pong rt; the blur pass reduces luminance and adds a glow halo."
**Related:** HDR, Gaussian blur, luminance threshold, render target

### post-process depth of field
**Meaning:** A bokeh-like effect that blurs areas beyond a focal distance; simulates camera aperture and focus.
**Usage:** "Depth of field uses the depth buffer; the circle of confusion size depends on aperture and focal length."
**Related:** focal length, aperture, focus distance, bokeh, blur shader

### post-process motion blur
**Meaning:** A temporal or spatial blur that simulates fast movement; often accumulates motion vectors over several frames.
**Usage:** "Motion blur accumulates motion vectors; the accumulation length controls the trail length."
**Related:** motion vectors, history buffer, accumulation, shader pass

### post-process color grading
**Meaning:** A look-up table (LUT) or color space transform that adjusts the overall mood and consistency of the image.
**Usage:** "Color grading applies a custom LUT; the scene gains a teal-orange cinematic tone."
**Related:** LUT, ACEScg, ODT, input transform, output transform

### post-process screen-space reflections
**Meaning:** Reflections computed solely from what's visible in the screen-space depth buffer; fast but limited to visible geometry.
**Usage:** "Screen-space reflections reflect the environment; missing geometry causes black holes in the reflection."
**Related:** depth buffer, mirror, roughness, Fresnel, ray-traced GI

### post-process SSAO / HBAO / HOOI
**Meaning:** Screen-space or horizon-based approximations of ambient occlusion; simulates light blocked by surrounding geometry.
**Usage:** "HBAO+ samples the depth buffer; the result adds contact hardening and indirect lighting cues."
**Related:** depth buffer, radius, bias, screen-space, horizon-based

### post-process bloom composer
**Meaning:** A full-screen post-process pass that combines multiple bloom levels (simple, intermediate, strong) into the final image.
**Usage:** "The bloom composer blends three mip levels; the bright areas contribute to the glow cascade."
**Related:** mip levels, luminance threshold, blend, artifact reduction

### post-process tonemapper
**Meaning:** An operator that maps HDR linear light values to SDR 0-1 range; includes Reinhard, ACES, and Filmic curves.
**Usage:** "The ACES tonemapper gives filmic contrast; we avoid clipped highlights and crushed shadows."
**Related:** HDR, SDR, Reinhard, exposure, color space

### post-process lens flare
**Meaning:** A graphical effect that simits light artifacts (streaks, rings) from bright light sources; often uses texture samples from the depth buffer.
**Usage:** "Lens flare renders radial streaks; the intensity is proportional to the light source brightness."
**Related:** bright pass, texture atlas, ghosting, artistic control

### post-process vignette
**Meaning:** A darkening of the image periphery that simulates lens characteristics; often used for cinematic framing.
**Usage:** "Vignette darkens the edges; the falloff function creates a smooth transition to the center."
**Related:** falloff, radius, intensity, camera simulation, artistic

### post-process chromatic aberration
**Meaning:** A color shift offset that simulates lens imperfections; separates red and blue channels laterally.
**Usage:** "Chromatic aberration offsets the RGB channels; the effect is subtle and removed in VR."
**Related:** color shift, lateral displacement, lens distortion, VR disable

### post-process sharpening
**Meaning:** A high-pass filter that enhances edge detail; often applied after tone mapping and bloom.
**Usage:** "Sharpening applies a 3x3 kernel; the strength parameter controls the edge enhancement amount."
**Related:** high-pass, edge enhancement, unsharp mask, visual fidelity

### post-process contrast adaptation
**Meaning:** A automatic exposure system that adjusts the scene's brightness based on the average luminance; simulates the human eye's iris.
**Usage:** "Luminance adaptation brightens the dark areas; the histogram bucket ensures consistent brightness."
**Related:** auto-exposure, histogram, key value, display Nits, HDR/SDR

### post-process uprezzing / upscaling
**Meaning:** A super-resolution technique that renders at lower resolution and reconstructs higher detail; includes TAAU, FSR, DLSS, XeSS.
**Usage:** "Upscaling from 1440p to 4K via FSR 2.0; the image quality is nearly native resolution."
**Related:** temporal accumulation, motion vectors, reconstruction, fidelity

### post-process disocclusion handling
**Meaning:** A technique to handle pixels that become newly visible after a camera move; temporal methods must reset or interpolate.
**Usage:** "Disocclusion resets the TAA history; the newly visible area converges over 2 frames."
**Related:** motion vectors, ghosting, history buffer, reset trigger, camera cut

### post-process ghosting reducer
**Meaning:** A shader technique that minimizes temporal accumulation artifacts; uses a velocity-dependent weighting or bloom reset.
**Usage:** "Ghosting reducer weights samples by velocity magnitude; fast motion gets lower weight to reduce trails."
**Related:** TAA, motion sensitivity, accumulation, sharpening, stability

### post-process color jitter
**Meaning:** A deliberate random shift in color channels used for dithering; reduces banding in gradients and skies.
**Usage:** "Color jitter adds randomness to the sky gradient; the steps break up and look like noise."
**Related:** dithering, banding reduction, noise, gradient, quantization

### post-process depth of view / focus line
**Meaning:** A gradient line that indicates the focal plane; helps artists visualize which areas are in focus and which are blurred.
**Usage:** "The focus line visualizer draws a plane; areas in front/behind are blurred based on distance."
**Related:** focal distance, circle of confusion, artist preview, debug shader

### post-process material overlay
**Meaning:** A full-screen pass that adds material-specific effects (wear, dirt, decal blending) on top of the base render.
**Usage:** "Material overlay adds dirt masks; the shader blends grunge texture based on world position."
**Related:** world position, tri-planar mapping, decal projection, surface detail

### post-process vignette (revisited)
**Meaning:** A radial fade-out that mimics camera lens falloff; adjustable center, radius, and intensity for creative look.
**Usage:** "Vignette intensity 0.5; the edges darken gently while the center remains bright."
**Related:** radial falloff, artistic look, camera simulation, post-process stack

### post-process chromatic aberration (revisited)
**Meaning:** An offset that shifts the RGB channels independently; configurable per-axis and magnitude for subtle distortion.
**Usage:** "Chromatic aberration 0.002; the color shift is only visible on high-contrast edges."
**Related:** color shift, lateral displacement, console CV, VR disabled

### post-process film grain
**Meaning:** A randomized noise pattern that simulates photographic film; adds organic texture to digital renders.
**Usage:** "Film grain 0.3%; the noise texture is modulated by luminance; the image feels less digital."
**Related:** noise texture, luminance modulation, organic, retro look, render quality

### post-process anamorphic flare
**Meaning:** A geometric light streak effect that simulates anamorphic lens optics; often combined with lens flare systems.
**Usage:** "Anamorphic flare renders horizontal streaks; the brightness is proportional to the light intensity."
**Related:** lens geometry, streak texture, brightness, artistic, compliment flare

### post-process refractive caustics
**Meaning:** A light-focusing effect that simulates light patterns at the bottom of a water glass or pool; computationally expensive.
**Usage:** "Caustics are precomputed and projected; the light patterns dance at the pool bottom."
**Related:** photon mapping, caustic texture, water surface, optics, expensive

### post-process sub-surface scattering edge
**Meaning:** A rim lighting pass that simulates light penetrating and exiting subsurface materials (skin, wax).
**Usage:** "SSS edge detects the silhouette; the rim glows with a warm subsurface color."
**Related:** rim lighting, diffusion profile, radial fade, skin shading

### post-process outline / toon shading
**Meaning:** A edge-detection pass that renders a stylized outline around geometry; commonly used for cel-shaded or UI highlighting.
**Usage:** "Outline pass uses the depth buffer; the toon shader renders a solid-color rim around objects."
**Related:** edge detection, sobel, sobel kernel, wireframe, silhouette

### post-process cel-shading / toon pipeline
**Meaning:** A rendering pipeline that quantizes light levels into discrete steps; produces flat shaded, cartoon-like results.
**Usage:** "Cel-shading quantizes the N dot L into 4 levels; the toon look is achieved without smooth gradients."
**Related:** quantize, N dot L, rim lighting, flat shading, outline

### post-process edge detect / sobel
**Meaning:** A kernel that computes the gradient of the depth or color buffer; highlights geometric boundaries.
**Usage:** "Sobel edge detect highlights object boundaries; the post-process pass renders a wireframe overlay."
**Related:** kernel, gradient, Sobel operator, wireframe, silhouette

### post-process debug / G-buffer visualizer
**Meaning:** A set of shader passes that visualize intermediate render targets (albedo, normal, depth) for debugging.
**Usage:** "Debug visualizer renders the normal buffer as colors; we spot incorrect tangent space mapping."
**Related:** render target, color mapping, debugging, artist tool, inspector

### post-process motion vector pass
**Meaning:** A shader that writes per-pixel motion vectors to a render target; used by TAA, motion blur, and upscaling.
**Usage:** "Motion vectors encode the per-pixel movement; the velocity buffer drives TAA convergence."
**Related:** velocity, camera move, history buffer, TAA, blur
