### TAA (Temporal Anti-Aliasing)
**Meaning:** A temporal anti-aliasing technique that accumulates samples across frames using motion vectors and a history buffer to reduce aliasing while preserving detail.
**Usage:** "TAA smooths jaggies but we get ghosting; we adjust the accumulation length per scene."
**Related:** motion vectors, history buffer, disocclusion, ghosting

### FXAA (Fast Approximate Anti-Aliasing)
**Meaning:** A fast, post-process anti-aliasing method that detects edges and applies a approximate smoothing pass; low performance cost but blurry results.
**Usage:** "FXAA is our fallback when the GPU can't afford TAA; the image is softer."
**Related:** post-process, edge detection, blurriness, performance

### MSAA (Multisample Anti-Aliasing)
**Meaning:** A hardware-accelerated anti-aliasing technique that samples multiple pixels per fragment to resolve edge aliasing; preserves coverage information.
**Usage:** "MSAA on the geometry edges removes stair-stepping without affecting transparency."
**Related:** resolve, coverage sampling, geometry edges, shader cost

### SMAA (Subpixel Morphological Anti-Aliasing)
**Meaning:** An edge-detection based anti-aliasing method that combines morphological filtering with subpixel accuracy; higher quality than FXAA with moderate cost.
**Usage:** "SMAA gives us cleaner edges than FXAA at a reasonable performance price."
**Related:** edge detection, morphology, subpixel quality, performance

### DLSS (Deep Learning Super Sampling)
**Meaning:** NVIDIA's AI-upscaling technology that renders at a lower resolution and uses a neural network to reconstruct a high-quality image; temporal accumulation included.
**Usage:** "DLSS Performance mode gives us 4K-quality at 1440p render resolution; frame rate doubled."
**Related:** AI upscaling, temporal accumulation, motion vectors, RTX

### FSR (FidelityFX Super Resolution)
**Meaning:** AMD's open-source upscaling technology that renders at lower resolution and uses a spatial upscaler to reconstruct detail; no AI required.
**Usage:** "FSR 2. quality mode is our default upscaling; it works on AMD and NVIDIA alike."
**Related:** spatial upscaling, sharpening, open-source, cross-vendor

### XeSS (Intel Xe Super Sampling)
**Meaning:** Intel's open-source upscaling technology compatible with Xe graphics and competing vendors; renders at lower resolution and reconstructs using spatial algorithms.
**Usage:** "XeSS balance mode gives us a quality uplift without the AI dependency; compatible with our GPU fleet."
**Related:** spatial upscaling, cross-vendor, sharpening, performance

### TSR (Temporal Super Resolution)
**Meaning:** A temporal upscaling technique that accumulates frames using motion vectors and history buffers to reconstruct higher effective resolution; used in console games.
**Usage:** "TSR temporal accumulation gives us effective 4K from a 1440p render target; stable over long sessions."
**Related:** motion vectors, history buffer, accumulation, console optimization

### checkerboard rendering
**Meaning:** A rendering technique that renders only half the pixels (checkerboard pattern) and upsamples the missing pixels; used for cost-effective high-res output.
**Usage:** "Checkerboard rendering hits our 60fps target; the image looks close to native 4K."
**Related:** half-resolution, upsampling, temporal accumulation, resolution scaling

### dynamic resolution scaling (DRS)
**Meaning:** An adaptive system that changes the render resolution each frame based on GPU load, targeting a consistent frame rate.
**Usage:** "Dynamic resolution scaling drops to 900p during the combat encounter; we smooth the transitions."
**Related:** frame budget, resolution switching, smoothing, hitch prevention

### temporal accumulation
**Meaning:** Collecting pixel data (color, depth, motion vectors) across multiple frames to improve signal-to-noise ratio or enable upscaling.
**Usage:** "Temporal accumulation in TAA/TSR reduces noise but adds latency; we add a reset on camera cuts."
**Related:** history buffer, motion vectors, disocclusion, ghosting

### disocclusion
**Meaning:** The exposure of previously hidden geometry when the camera moves; temporal methods must handle newly visible pixels correctly.
**Usage:** "Disocclusion causes flickering in TAA; we use a history reset on camera reorientation."
**Related:** motion vectors, ghosting, accumulation, history buffer

### ghosting / softness trade-offs
**Meaning:** The balance between reducing aliasing (good) and introducing ghosting/softness (bad) in temporal anti-aliasing; adjustable via accumulation length and sharpening.
**Usage:** "We increased accumulation length to reduce aliasing but noticed more ghosting; we added a sharpen pass to compensate."
**Related:** TAA, accumulation length, sharpening, motion vectors

---
### supersampling (SSAA, supersample anti-aliasing)
**Meaning:** Rendering the frame at a higher resolution than the display and downsampling, the most brute-force and effective anti-aliasing.
**Usage:** "SSAA at 2x fixed the fence shimmer, but the GPU budget laughed at us."
**Related:** downsampling, MSAA, render scale, aliasing

### coverage sampling (CSAA, EQAA)
**Meaning:** MSAA variants that add extra coverage-only samples per pixel, trading geometric fidelity for cheaper edge quality.
**Usage:** "EQAA kept edges decent on the old console target at half the MSAA cost."
**Related:** MSAA, coverage samples, sample count, edge quality

### alpha-to-coverage (A2C)
**Meaning:** Converting alpha-tested transparency into coverage samples, so MSAA smooths cutout edges like foliage without transparent sorting.
**Usage:** "Alpha-to-coverage smoothed the leaves nicely; watch the implicit LOD on the alpha."
**Related:** alpha-tested transparency, MSAA, cutout material, dithered transparency

### morphological anti-aliasing (MLAA)
**Meaning:** A post-process AA that detects edges and patterns in the luminance buffer and blurs along them to reduce aliasing.
**Usage:** "MLAA cleaned the console build's edges without a temporal history buffer."
**Related:** SMAA, FXAA, post-process AA, edge detection

### temporal anti-aliasing (TAA) quality presets (low / medium / high accumulation)
**Meaning:** Tunable TAA settings trading accumulation length and history rejection strictness against ghosting and sharpness.
**Usage:** "Drop TAA to medium on the perf preset; high still ghosts on the rotating fan."
**Related:** TAA, accumulation length, history rejection, ghosting

### temporal AA upscaling (TAAU)
**Meaning:** Using temporal accumulation itself to reconstruct a higher-resolution image from a lower-resolution render.
**Usage:** "TAAU at 115% upscale looks better than native here because the history is clean."
**Related:** TSR, DLSS, FSR, temporal accumulation

### DLAA (DLSS anti-aliasing mode)
**Meaning:** A DLSS mode rendering at native resolution and using the network purely to anti-alias, without upscaling.
**Usage:** "DLAA on the capture rig removed crawling; the game GPU still prefers upscaling."
**Related:** DLSS, TAA, super resolution, sharpening

### DLSS Frame Generation
**Meaning:** Generating interpolated frames between rendered frames using motion vectors and optical flow, increasing perceived frame rate.
**Usage:** "Frame generation doubled the UI frame rate here, but HUD ghosting gave it away in menus."
**Related:** FSR frame generation, XeSS frame generation, motion vectors, input latency

### DLSS Ray Reconstruction (RR)
**Meaning:** Replacing hand-tuned denoising of ray-traced effects with a neural network that reconstructs clean color from noisy radiance and guides.
**Usage:** "Ray Reconstruction cleaned the RT reflections better than the temporal denoiser did."
**Related:** DLSS, denoising, ray-traced reflections, temporal accumulation

### FSR frame generation
**Meaning:** Optical-flow-based synthetic frame insertion in AMD's FidelityFX Super Resolution, generating frames between simulated ones.
**Usage:** "FSR frame generation is smoother on this thin geometry than the competing solution."
**Related:** DLSS Frame Generation, optical flow, motion vectors, latency

### XeSS frame generation
**Meaning:** Frame generation in Intel's Xe Super Sampling stack, using motion vectors and depth at a lower base resolution.
**Usage:** "XeSS frame generation runs on the integrated GPU; the raw frame rate was the bottleneck."
**Related:** XeSS, DLSS Frame Generation, FSR frame generation, optical flow

### spatial upscaling (bilinear / bicubic / Lanczos upscaling)
**Meaning:** Enlarging a low-resolution image with a fixed filter and no temporal or learned information.
**Usage:** "Lanczos spatial upscale is fine for menus, but in-game it just smears the foliage."
**Related:** FSR 1, NIS, render scale, sharpening

### Nvidia Image Scaling (NIS)
**Meaning:** A spatial upscaler and sharpening filter that works on any GPU without motion vectors or temporal history.
**Usage:** "NIS got the old laptop playable; no temporal artifacts, just a softer image."
**Related:** spatial upscaling, CAS, sharpening, FSR 1

### contrast-adaptive sharpening (CAS)
**Meaning:** A sharpening filter that strengthens detail in flat areas while avoiding overshoot on already-sharp edges and text.
**Usage:** "CAS at 0.6 clawed back the texture detail TAA took, without ringing on the UI."
**Related:** RCAS, sharpening pass, halo artifacts, FSR 1

### RCAS (robust contrast-adaptive sharpening)
**Meaning:** AMD's context-aware sharpening used inside FSR 2, analyzing local contrast to sharpen without amplifying noise or aliasing.
**Usage:** "RCAS in the FSR chain is why foliage doesn't sparkle after the sharpen step."
**Related:** CAS, FSR, sharpening, specular sparkle

### sharpening halo artifacts (overshoot / ringing)
**Meaning:** Bright or dark halos along edges caused by aggressive sharpening, a ringing artifact around high-contrast boundaries.
**Usage:** "Cranked sharpening left halos on every doorway; back it off 0.2."
**Related:** CAS, ringing, unsharp mask, edge overshoot

### jitter pattern (Halton jitter sequence)
**Meaning:** A deterministic low-discrepancy sequence of subpixel offsets applied per frame so temporal samples cover the pixel evenly.
**Usage:** "The jitter pattern repeats every 8 frames; lengthen the Halton sequence to kill the pulsing."
**Related:** TAA, temporal accumulation, subpixel sampling, Halton sequence

### subpixel jitter (projection jitter)
**Meaning:** Offsetting the projection center by a fraction of a pixel each frame so the temporal resolver gathers subpixel information.
**Usage:** "Subpixel jitter is fighting the HUD; apply it only to the 3D view, not the UI pass."
**Related:** jitter pattern, TAA, motion vectors, render scale

### history buffer (temporal history)
**Meaning:** The accumulated previous frames kept by temporal methods, reprojected and blended with the current frame.
**Usage:** "History buffer is stale after the teleport; flush it on scene cuts."
**Related:** temporal accumulation, history rejection, motion vectors, disocclusion

### history clipping (neighbourhood clamp, AABB clipping)
**Meaning:** Clamping reprojected history colors to the current frame's local color neighborhood to reject outliers and reduce ghosting.
**Usage:** "Tighten history clipping on the menu blur; ghost trails are everywhere."
**Related:** history rejection, luminance variance clipping, ghosting, TAA

### luminance variance clipping
**Meaning:** Rejecting history samples whose luminance deviates beyond the local variance of the current pixel neighborhood.
**Usage:** "Variance clipping stopped the explosion flash from smearing across three frames."
**Related:** history clipping, history rejection, TAA ghosting

### motion vector dilation
**Meaning:** Expanding motion vectors from foreground objects over background pixels at disocclusion edges so history rejection works correctly.
**Usage:** "Without dilation, the background behind the sprinting character ghosts for a full second."
**Related:** motion vectors, disocclusion, velocity buffer, history rejection

### velocity buffer (motion vector buffer)
**Meaning:** A render target storing per-pixel screen-space motion, consumed by TAA, upscalers, and motion blur.
**Usage:** "The velocity buffer is half-res; thin geometry loses its vectors and ghosts."
**Related:** motion vectors, depth prepass, TAA, motion blur

### depth prepass for motion vectors
**Meaning:** Rendering depth early so motion vectors and disocclusion masks can be computed before the color pass.
**Usage:** "We added a depth prepass; TAA disocclusion handling finally had clean edges to work with."
**Related:** velocity buffer, disocclusion mask, early-Z, G-buffer

---
### disocclusion handling (history rejection on disocclusion)
**Meaning:** Detecting pixels whose history was occluded last frame (newly revealed areas) and discarding stale history there.
**Usage:** "Disocclusion around the swinging gate leaves trails; reject history where depth disagrees."
**Related:** disocclusion, history rejection, motion vector dilation, ghosting

### transparent object TAA ghosting
**Meaning:** Semi-transparent and alpha-tested objects ghosting under TAA because they lack proper motion vectors or write no depth.
**Usage:** "Transparent TAA ghosting on the waterfall; give particles real motion vectors."
**Related:** ghosting, velocity buffer, alpha-tested transparency, particles

### temporal sample count (accumulation taps)
**Meaning:** How many past frames a temporal method accumulates, trading noise and aliasing reduction against motion smear.
**Usage:** "Sixteen temporal taps cleaned the wires, but the car interior smears in turns."
**Related:** temporal accumulation, history buffer, accumulation length, ghosting

### blue-noise sampling pattern (spatial dithering pattern)
**Meaning:** A spatially uncorrelated sample distribution used for jitter and dithering so residual error looks like fine grain instead of patterns.
**Usage:** "Blue-noise jitter hides the banding in the sky gradient far better than Halton did."
**Related:** jitter pattern, dithering, banding, temporal samples

### checkerboard temporal reconstruction
**Meaning:** Rendering alternating checkerboard tiles in alternate frames and reconstructing the full image temporally, half the shading cost of full res.
**Usage:** "Checkerboard reconstruction held up in motion, but static text shimmers between tiles."
**Related:** checkerboard rendering, temporal reconstruction, render scale, disocclusion

### dynamic resolution hysteresis
**Meaning:** Lag and thresholds in DRS so resolution does not oscillate every frame between steps as load fluctuates.
**Usage:** "Add hysteresis to DRS; it was yo-yoing resolution every second in the market scene."
**Related:** DRS, render scale, frame budget, resolution steps

### render scale (resolution scale, internal resolution percentage)
**Meaning:** The render target size as a percentage of display resolution, the main knob for dynamic resolution and upscaling inputs.
**Usage:** "Render scale at 67% feeds the upscaler; UI still renders crisp at full res."
**Related:** internal resolution, upscale ratio, DRS, output resolution

### upscale ratio (scaling factor)
**Meaning:** The ratio between internal render resolution and output resolution, determining how much detail the reconstructor must invent.
**Usage:** "At a 2x upscale ratio the foliage turns to mush; cap it at 1.5x on this preset."
**Related:** render scale, reconstruction error, super resolution, TSR

### reconstruction error (upscaling artifacts)
**Meaning:** Errors introduced when an upscaler invents detail, seen as ringing, wobble, or lost texture detail compared to native rendering.
**Usage:** "Reconstruction error shows on the brickwork; the motion vectors are too coarse."
**Related:** ringing, upscale ratio, motion vectors, ghosting

### geometric aliasing
**Meaning:** Jagged stair-step edges from rasterizing geometry at pixel resolution, the classic aliasing on silhouettes.
**Usage:** "Geometric aliasing on the crane cables; MSAA or a higher render scale both help."
**Related:** texture aliasing, temporal aliasing, MSAA, edge crawl

### texture aliasing (specular aliasing on textures)
**Meaning:** Shimmering and sparkle from texture detail that changes per frame at distance, worsened by insufficient mip filtering.
**Usage:** "Texture aliasing on the gravel road; push the mip bias down half a level."
**Related:** mip bias, anisotropic filtering, specular sparkle, shimmering

### temporal aliasing
**Meaning:** Flicker, crawl, and swimming caused by sampling a moving scene at discrete frame times, visible even when single frames look clean.
**Usage:** "Temporal aliasing on the fence line only shows in motion; TAA is the fix, not more spatial samples."
**Related:** edge crawl, texture swimming, TAA, ghosting

### edge crawl (texture crawl)
**Meaning:** Edges appearing to crawl or boil frame to frame as aliasing patterns shift with subpixel motion.
**Usage:** "Edge crawl on the roof tiles; temporal accumulation calmed it right down."
**Related:** temporal aliasing, texture swimming, TAA, shimmering

### texture swimming (boiling)
**Meaning:** Texture detail appearing to swim or boil over a surface as the camera moves, from unstable filtering and sampling.
**Usage:** "Swimming on the plaster wall; the texture has detail finer than the mip chain supports."
**Related:** edge crawl, mip bias, texture aliasing, temporal stability

### specular sparkle (fireflies)
**Meaning:** Isolated bright pixels flashing as specular highlights hit micro-normal detail at subpixel scale, a form of specular aliasing.
**Usage:** "Specular sparkle on the snow glittered like a disco; roughen the micro-normal detail."
**Related:** specular aliasing, glints, normal filtering, roughness increase

### glints (glint aliasing)
**Meaning:** Tiny subpixel specular glints that alias as sparkles, typically from high-frequency normal or roughness variation.
**Usage:** "Glints on the sandstone are clipping to white everywhere; Toksvig filtering tamed them."
**Related:** specular sparkle, Toksvig filtering, LEAN mapping, normal detail

### Toksvig filtering (specular AA by normal filtering)
**Meaning:** Filtering normal-map detail based on footprint to increase effective roughness, reducing specular aliasing without losing base detail.
**Usage:** "Toksvig filtering mostly fixed the sparkle on the chain-link fence."
**Related:** LEAN mapping, specular AA, roughness increase, normal mapping

### LEAN mapping (LEAN specular anti-aliasing)
**Meaning:** Transforming normal distributions into a Gaussian footprint, filtering both detail and roughness for specular anti-aliasing.
**Usage:** "LEAN mapping is heavier than Toksvig but the brushed metal stopped sparkling."
**Related:** Toksvig filtering, specular AA, anisotropic filtering

### anisotropic filtering (AF) as texture anti-aliasing
**Meaning:** Filtering texture samples along stretched footprints at grazing angles, preventing texture aliasing on floors and roads.
**Usage:** "AF 8x mostly killed the road shimmer; the texture itself was fine."
**Related:** texture aliasing, mip bias, trilinear filtering, grazing angle

### mip bias (LOD bias)
**Meaning:** Shifting texture mip selection up or down to trade sharpness against aliasing and swimming.
**Usage:** "Negative mip bias sharpened the ground, but the shimmer came straight back."
**Related:** texture aliasing, anisotropic filtering, texture swimming, trilinear filtering

### analytic anti-aliasing (SDF coverage AA)
**Meaning:** Computing exact pixel coverage analytically, often via signed distance fields, instead of sampling.
**Usage:** "Analytic coverage on the UI text looks native-crisp at any scale."
**Related:** SDF, coverage, text rendering, MSAA comparison

### alpha-tested foliage anti-aliasing (cutout edge AA)
**Meaning:** Smoothing hard alpha-tested leaf and fence edges, usually with alpha-to-coverage, mip-aware alpha erosion, or higher sample counts.
**Usage:** "Foliage aliasing is the worst shimmer in the game; alpha-to-coverage helped most."
**Related:** alpha-to-coverage, cutout material, foliage rendering, MSAA

### HUD ghosting with frame generation
**Meaning:** Synthetic frames smearing UI and HUD elements because the generator interpolates screen-space elements that should stay locked.
**Usage:** "Frame generation ghosts the minimap; exclude HUD from generated frames or accept it."
**Related:** frame generation, optical flow, UI rendering, latency

### input latency with temporal methods and frame generation
**Meaning:** Extra frames of delay from temporal accumulation and generated frames, which must be measured separately from raw frame time.
**Usage:** "Latency crept 12 ms with generation on; the competitive mode disables it."
**Related:** DLSS Frame Generation, render queue depth, click-to-photon, TAA latency

### super-resolution inputs (depth, motion vectors, jitter metadata)
**Meaning:** The auxiliary buffers an upscaler needs (depth, motion, exposure) alongside low-res color to reconstruct the high-res frame.
**Usage:** "FSR quality fell off a cliff because we fed it half-res motion vectors from denoise."
**Related:** upscale ratio, velocity buffer, depth prepass, reconstruction error

### TSR flicker on thin geometry
**Meaning:** Temporal flickering on subpixel geometry under temporal super-resolution, where history is too unstable to converge.
**Usage:** "Power lines strobe under TSR; thin geometry needs wider samples or a different method."
**Related:** TSR, thin geometry, temporal aliasing, specular sparkle

### temporal reprojection
**Meaning:** Using motion vectors to find where a pixel was in the previous frame and fetching its history there, the core step behind TAA, temporal upscalers and temporal denoisers.
**Usage:** "The reprojection is off by a frame on the vehicle; its motion vectors use this frame's transform twice."
**Related:** history buffer, velocity buffer, disocclusion, temporal accumulation

### frame generation (frame interpolation)
**Meaning:** Creating extra displayed frames between rendered ones from motion vectors and optical flow, raising the displayed frame rate without lowering input latency.
**Usage:** "Frame generation takes us from 60 to 110 fps on screen, but input still feels like 60, so keep it off for competitive modes."
**Related:** DLSS Frame Generation, FSR frame generation, input latency with temporal methods and frame generation, HUD ghosting with frame generation
