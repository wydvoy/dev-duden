### TAA (Temporal Anti-Aliasing)
**Meaning:** A temporal anti-aliasing technique that accumulates samples across frames using motion vectors and a history buffer to reduce aliasing while preserving detail.
**Usage:** "TAA smooths jaggies but we get ghosting; we adjust the accumulation length per scene."
**Related:** motion vectors, history buffer, disocclusion, ghosting
**Plain:** A way to smooth jagged edges by blending each new frame with samples from earlier frames, using data about how each pixel moved. This smooths edges while keeping detail.
**Simple:** Each new photo of a scene is blended with the last few, so a fence's jagged edges look smooth after a moment.

### FXAA (Fast Approximate Anti-Aliasing)
**Meaning:** A fast, post-process anti-aliasing method that detects edges and applies a approximate smoothing pass; low performance cost but blurry results.
**Usage:** "FXAA is our fallback when the GPU can't afford TAA; the image is softer."
**Related:** post-process, edge detection, blurriness, performance
**Plain:** A quick smoothing step applied to the finished image: it finds edges and softens them roughly. It costs little computing power, but the whole picture looks blurrier.
**Simple:** Smudging a finished drawing's jagged pencil lines with your finger: fast, but the whole picture gets a bit fuzzy.

### MSAA (Multisample Anti-Aliasing)
**Meaning:** A hardware-accelerated anti-aliasing technique that samples multiple pixels per fragment to resolve edge aliasing; preserves coverage information.
**Usage:** "MSAA on the geometry edges removes stair-stepping without affecting transparency."
**Related:** resolve, coverage sampling, geometry edges, shader cost
**Plain:** Graphics hardware checks several points inside each pixel along object edges to see how much the shape covers, then colors edge pixels by that share. This smooths the outlines of objects.
**Simple:** At a shape's border, each tiny square is checked in several spots; half covered means a half-mixed color, so the edge looks smooth.

### SMAA (Subpixel Morphological Anti-Aliasing)
**Meaning:** An edge-detection based anti-aliasing method that combines morphological filtering with subpixel accuracy; higher quality than FXAA with moderate cost.
**Usage:** "SMAA gives us cleaner edges than FXAA at a reasonable performance price."
**Related:** edge detection, morphology, subpixel quality, performance
**Plain:** A smoothing step on the finished image that finds edges by their shapes and blends them with accuracy finer than one pixel. It looks cleaner than the fastest blur methods at a moderate cost.
**Simple:** Instead of smudging every line, an artist traces each jagged edge's real shape and blends just along it.

### DLSS (Deep Learning Super Sampling)
**Meaning:** NVIDIA's AI-upscaling technology that renders at a lower resolution and uses a neural network to reconstruct a high-quality image; temporal accumulation included.
**Usage:** "DLSS Performance mode gives us 4K-quality at 1440p render resolution; frame rate doubled."
**Related:** AI upscaling, temporal accumulation, motion vectors, RTX
**Plain:** NVIDIA's upscaling: the game draws each frame at a lower resolution, then an AI model rebuilds a sharp, high-resolution image, also using details gathered from earlier frames.
**Simple:** A game draws a small picture, and an AI program fills in the details so it looks sharp on a big screen.

### FSR (FidelityFX Super Resolution)
**Meaning:** AMD's family of upscaling methods that render at a lower resolution and rebuild the full image. FSR 1 is a purely spatial filter, FSR 2 and 3 reuse data from earlier frames, and FSR 4 uses a machine learning model and needs a supported Radeon GPU. AMD now markets them together simply as FSR.
**Usage:** "Ship FSR 3 as the fallback for every GPU, and let the driver switch to FSR 4 where the card supports it."
**Related:** TAA, FSR frame generation, DLSS, post-process sharpening
**Plain:** AMD's technology that draws a game at a lower resolution and rebuilds a sharper, larger picture. Older versions run on almost any graphics card, the newest one uses AI and needs a recent AMD card.
**Simple:** Sketching a small picture quickly, then having a skilled artist redraw it at poster size.

### XeSS (Intel Xe Super Sampling)
**Meaning:** Intel's open-source upscaling technology compatible with Xe graphics and competing vendors; renders at lower resolution and reconstructs using spatial algorithms.
**Usage:** "XeSS balance mode gives us a quality uplift without the AI dependency; compatible with our GPU fleet."
**Related:** spatial upscaling, cross-vendor, sharpening, performance
**Plain:** Intel's open upscaling technology: the game draws at a lower resolution, then XeSS rebuilds a sharper full-size image. It works on Intel graphics and on graphics cards from other makers.
**Simple:** The game draws a smaller picture, then carefully enlarges it so the big screen still shows clear detail.

### TSR (Temporal Super Resolution)
**Meaning:** A temporal upscaling technique that accumulates frames using motion vectors and history buffers to reconstruct higher effective resolution; used in console games.
**Usage:** "TSR temporal accumulation gives us effective 4K from a 1440p render target; stable over long sessions."
**Related:** motion vectors, history buffer, accumulation, console optimization
**Plain:** An upscaling method that collects detail from many recent frames, using data on how each pixel moved, to rebuild an image sharper than the resolution the game actually drew.
**Simple:** Each quick, slightly blurry snapshot adds a few new details, and together they build one sharp picture.

### checkerboard rendering
**Meaning:** A rendering technique that renders only half the pixels (checkerboard pattern) and upsamples the missing pixels; used for cost-effective high-res output.
**Usage:** "Checkerboard rendering hits our 60fps target; the image looks close to native 4K."
**Related:** half-resolution, upsampling, temporal accumulation, resolution scaling
**Plain:** The game draws only half the pixels each frame, in a checkerboard pattern, then fills in the missing squares from the ones it drew. This gives high-resolution output for less work.
**Simple:** Painting only the black squares of a chessboard, then guessing each white square's color from its neighbors.

### dynamic resolution scaling (DRS)
**Meaning:** An adaptive system that changes the render resolution each frame based on GPU load, targeting a consistent frame rate.
**Usage:** "Dynamic resolution scaling drops to 900p during the combat encounter; we smooth the transitions."
**Related:** frame budget, resolution switching, smoothing, hitch prevention
**Plain:** The game changes how many pixels it draws each frame based on how busy the graphics card is, lowering detail during heavy moments to keep the frame rate steady.
**Simple:** During a big explosion the picture turns slightly softer for a moment so the game keeps running smoothly, then sharpens again.

### temporal accumulation
**Meaning:** Collecting pixel data (color, depth, motion vectors) across multiple frames to improve signal-to-noise ratio or enable upscaling.
**Usage:** "Temporal accumulation in TAA/TSR reduces noise but adds latency; we add a reset on camera cuts."
**Related:** history buffer, motion vectors, disocclusion, ghosting
**Plain:** Collecting pixel information, such as color, distance and movement, over several frames and combining it. This cuts visual grain or provides extra detail for upscaling.
**Simple:** A dark photo looks grainy, but stacking ten shots of the same scene gives one clean image.

### disocclusion
**Meaning:** The exposure of previously hidden geometry when the camera moves; temporal methods must handle newly visible pixels correctly.
**Usage:** "Disocclusion causes flickering in TAA; we use a history reset on camera reorientation."
**Related:** motion vectors, ghosting, accumulation, history buffer
**Plain:** When the camera or an object moves, parts of the scene that were hidden become visible. Methods that reuse earlier frames have no past data for these new pixels and must handle them carefully.
**Simple:** A bus drives away and reveals a shop window that wasn't visible a moment ago, so there's no earlier picture of it.

### ghosting / softness trade-offs
**Meaning:** The balance between reducing aliasing (good) and introducing ghosting/softness (bad) in temporal anti-aliasing; adjustable via accumulation length and sharpening.
**Usage:** "We increased accumulation length to reduce aliasing but noticed more ghosting; we added a sharpen pass to compensate."
**Related:** TAA, accumulation length, sharpening, motion vectors
**Plain:** Methods that blend earlier frames remove jagged edges better when they keep more history, but that also adds trails behind moving things and blur. Developers tune how much history is kept and add sharpening.
**Simple:** Blending more old snapshots makes edges smoother, but a waving hand leaves faint copies behind it.

---
### supersampling (SSAA, supersample anti-aliasing)
**Meaning:** Rendering the frame at a higher resolution than the display and downsampling, the most brute-force and effective anti-aliasing.
**Usage:** "SSAA at 2x fixed the fence shimmer, but the GPU budget laughed at us."
**Related:** downsampling, MSAA, render scale, aliasing
**Plain:** The game draws each frame at a higher resolution than the screen, then shrinks it down. This is the most direct and effective way to smooth jagged edges, but very costly.
**Simple:** Drawing a picture much bigger, then shrinking it down, so every jagged line comes out smooth.

### coverage sampling (CSAA, EQAA)
**Meaning:** MSAA variants that add extra coverage-only samples per pixel, trading geometric fidelity for cheaper edge quality.
**Usage:** "EQAA kept edges decent on the old console target at half the MSAA cost."
**Related:** MSAA, coverage samples, sample count, edge quality
**Plain:** Variants of multisample smoothing (checking several points per pixel at edges) that add extra cheap checks recording only whether a shape covers each point. Edges look good for less cost, with less exact shapes.
**Simple:** Checking more spots along a shape's border, but only asking covered or not, cheaply smooths the edge.

### alpha-to-coverage (A2C)
**Meaning:** Converting alpha-tested transparency into coverage samples, so MSAA smooths cutout edges like foliage without transparent sorting.
**Usage:** "Alpha-to-coverage smoothed the leaves nicely; watch the implicit LOD on the alpha."
**Related:** alpha-tested transparency, MSAA, cutout material, dithered transparency
**Plain:** Cutout leaves and fences use see-through pixels. Alpha-to-coverage turns each pixel's see-through amount into edge coverage, so multisample smoothing softens those cutout edges without sorting see-through objects.
**Simple:** Paper-cutout leaves with jagged scissor edges get soft, natural-looking borders instead.

### morphological anti-aliasing (MLAA)
**Meaning:** A post-process AA that detects edges and patterns in the luminance buffer and blurs along them to reduce aliasing.
**Usage:** "MLAA cleaned the console build's edges without a temporal history buffer."
**Related:** SMAA, FXAA, post-process AA, edge detection
**Plain:** A smoothing step on the finished image that looks for edge patterns in pixel brightness and blurs along those edges to hide jaggedness.
**Simple:** Spotting staircase-shaped edges in a finished picture and gently blending along each one until it looks like a straight line.

### temporal anti-aliasing (TAA) quality presets (low / medium / high accumulation)
**Meaning:** Tunable TAA settings trading accumulation length and history rejection strictness against ghosting and sharpness.
**Usage:** "Drop TAA to medium on the perf preset; high still ghosts on the rotating fan."
**Related:** TAA, accumulation length, history rejection, ghosting
**Plain:** Low, medium and high settings for edge smoothing that blends past frames. They change how many past frames are blended and how strictly outdated history is thrown away, trading smoothness against trails and sharpness.
**Simple:** A high setting makes still scenes very smooth, but a spinning fan leaves blurry copies; medium leaves fewer.

### temporal AA upscaling (TAAU)
**Meaning:** Using temporal accumulation itself to reconstruct a higher-resolution image from a lower-resolution render.
**Usage:** "TAAU at 115% upscale looks better than native here because the history is clean."
**Related:** TSR, DLSS, FSR, temporal accumulation
**Plain:** The frame blending used to smooth edges with past frames is also used to rebuild a higher-resolution image from the smaller one the game drew.
**Simple:** Several small, slightly shifted snapshots are combined into one larger, sharper picture.

### DLAA (DLSS anti-aliasing mode)
**Meaning:** A DLSS mode rendering at native resolution and using the network purely to anti-alias, without upscaling.
**Usage:** "DLAA on the capture rig removed crawling; the game GPU still prefers upscaling."
**Related:** DLSS, TAA, super resolution, sharpening
**Plain:** A mode of NVIDIA's DLSS that draws the frame at full screen resolution and uses the AI model only to smooth jagged edges, without any upscaling.
**Simple:** The picture is already full size; an AI program just cleans up its jagged edges.

### DLSS Frame Generation
**Meaning:** Generating interpolated frames between rendered frames using motion vectors and optical flow, increasing perceived frame rate.
**Usage:** "Frame generation doubled the UI frame rate here, but HUD ghosting gave it away in menus."
**Related:** FSR frame generation, XeSS frame generation, motion vectors, input latency
**Plain:** Extra in-between frames are created from motion data and estimates of how pixels moved, then inserted between drawn frames. This raises how smooth the game looks.
**Simple:** A flipbook gets a new drawing slipped between each pair of pages, guessed from both, so the motion looks smoother.

### DLSS Ray Reconstruction (RR)
**Meaning:** Replacing hand-tuned denoising of ray-traced effects with a neural network that reconstructs clean color from noisy radiance and guides.
**Usage:** "Ray Reconstruction cleaned the RT reflections better than the temporal denoiser did."
**Related:** DLSS, denoising, ray-traced reflections, temporal accumulation
**Plain:** Ray-traced lighting starts out grainy. Ray Reconstruction replaces hand-tuned cleanup filters with an AI model that rebuilds clean color from the grainy light and extra guide images.
**Simple:** Reflections in a puddle start speckled like static; an AI program turns them into a clean, clear reflection.

### FSR frame generation
**Meaning:** AMD's technique for inserting synthetic frames between rendered ones. The FSR 3 version uses optical flow and motion vectors and runs on many GPUs; the newer version uses a machine learning model on supported Radeon cards. It raises the displayed frame rate, not the responsiveness.
**Usage:** "FSR frame generation looks smooth at 60 base fps, but at 30 the input lag gives it away."
**Related:** DLSS Frame Generation, optical flow, motion vectors, latency
**Plain:** A feature of AMD's FSR that creates extra frames between the ones the game really drew. Motion looks smoother, but the controls do not react faster.
**Simple:** Between two video frames of a flying ball, a middle frame is invented showing the ball halfway.

### XeSS frame generation
**Meaning:** Frame generation in Intel's Xe Super Sampling stack, using motion vectors and depth at a lower base resolution.
**Usage:** "XeSS frame generation runs on the integrated GPU; the raw frame rate was the bottleneck."
**Related:** XeSS, DLSS Frame Generation, FSR frame generation, optical flow
**Plain:** Frame generation in Intel's XeSS: it uses motion and distance data from frames drawn at a lower resolution to create extra frames in between.
**Simple:** A game shows a ball at two spots; an extra picture between them is guessed so the throw looks smoother.

### spatial upscaling (bilinear / bicubic / Lanczos upscaling)
**Meaning:** Enlarging a low-resolution image with a fixed filter and no temporal or learned information.
**Usage:** "Lanczos spatial upscale is fine for menus, but in-game it just smears the foliage."
**Related:** FSR 1, NIS, render scale, sharpening
**Plain:** A small image is enlarged with a fixed filter that only looks at nearby pixels in that one image, with no information from earlier frames and no trained model.
**Simple:** Zooming into a small photo on your phone: it gets bigger but softer, since nothing new is added.

### Nvidia Image Scaling (NIS)
**Meaning:** A spatial upscaler and sharpening filter that works on any GPU without motion vectors or temporal history.
**Usage:** "NIS got the old laptop playable; no temporal artifacts, just a softer image."
**Related:** spatial upscaling, CAS, sharpening, FSR 1
**Plain:** Nvidia's upscaler and sharpening filter: it enlarges and sharpens each frame, and works on any graphics card because it needs no motion data or earlier frames.
**Simple:** An old laptop draws a small picture, stretches it to fill the screen, and sharpens it a little.

### contrast-adaptive sharpening (CAS)
**Meaning:** A sharpening filter that strengthens detail in flat areas while avoiding overshoot on already-sharp edges and text.
**Usage:** "CAS at 0.6 clawed back the texture detail TAA took, without ringing on the UI."
**Related:** RCAS, sharpening pass, halo artifacts, FSR 1
**Plain:** A sharpening filter that adds more crispness to flat, soft areas and holds back on edges and text that are already sharp, so they don't get harsh outlines.
**Simple:** A blurry brick wall gets sharper, while the menu text, already crisp, stays just as it was.

### RCAS (robust contrast-adaptive sharpening)
**Meaning:** AMD's context-aware sharpening used inside FSR 2, analyzing local contrast to sharpen without amplifying noise or aliasing.
**Usage:** "RCAS in the FSR chain is why foliage doesn't sparkle after the sharpen step."
**Related:** CAS, FSR, sharpening, specular sparkle
**Plain:** AMD's sharpening step inside FSR 2. It checks the contrast around each pixel and sharpens without making grain or jagged edges stronger.
**Simple:** After a picture is enlarged, sharpening makes the leaves crisp without making tiny sparkles flicker.

### sharpening halo artifacts (overshoot / ringing)
**Meaning:** Bright or dark halos along edges caused by aggressive sharpening, a ringing artifact around high-contrast boundaries.
**Usage:** "Cranked sharpening left halos on every doorway; back it off 0.2."
**Related:** CAS, ringing, unsharp mask, edge overshoot
**Plain:** Pushing sharpening too far creates bright or dark outlines along strong edges, where light areas meet dark ones.
**Simple:** Turn a photo app's sharpness all the way up, and a dark rooftop against the sky gets a glowing white outline.

### jitter pattern (Halton jitter sequence)
**Meaning:** A deterministic low-discrepancy sequence of subpixel offsets applied per frame so temporal samples cover the pixel evenly.
**Usage:** "The jitter pattern repeats every 8 frames; lengthen the Halton sequence to kill the pulsing."
**Related:** TAA, temporal accumulation, subpixel sampling, Halton sequence
**Plain:** A fixed, evenly spread list of tiny shifts, smaller than a pixel, applied one per frame so that frame-blending methods sample every part of each pixel evenly over time.
**Simple:** Taking several photos, shifting the camera a hair in a planned pattern each time, so together they capture every spot.

### subpixel jitter (projection jitter)
**Meaning:** Offsetting the projection center by a fraction of a pixel each frame so the temporal resolver gathers subpixel information.
**Usage:** "Subpixel jitter is fighting the HUD; apply it only to the 3D view, not the UI pass."
**Related:** jitter pattern, TAA, motion vectors, render scale
**Plain:** Each frame, the camera's view is nudged by a fraction of a pixel, so methods that combine frames collect detail that falls between pixel centers.
**Simple:** Nudging a camera a hair between shots, so a thin wire missed in one photo shows up in the next.

### history buffer (temporal history)
**Meaning:** The accumulated previous frames kept by temporal methods, reprojected and blended with the current frame.
**Usage:** "History buffer is stale after the teleport; flush it on scene cuts."
**Related:** temporal accumulation, history rejection, motion vectors, disocclusion
**Plain:** The stored result of earlier frames that frame-blending methods keep. Each new frame, it is shifted to match movement and blended with the current image.
**Simple:** A painter keeps yesterday's canvas and adds today's strokes on top, instead of starting fresh every time.

### history clipping (neighbourhood clamp, AABB clipping)
**Meaning:** Clamping reprojected history colors to the current frame's local color neighborhood to reject outliers and reduce ghosting.
**Usage:** "Tighten history clipping on the menu blur; ghost trails are everywhere."
**Related:** history rejection, luminance variance clipping, ghosting, TAA
**Plain:** Before blending, colors from earlier frames are limited to the range of colors around that pixel in the current frame. Colors that don't fit are pulled in, which reduces ghost trails.
**Simple:** A red ball rolls off a green lawn; leftover red where lawn now shows becomes green, so no red trail stays.

### luminance variance clipping
**Meaning:** Rejecting history samples whose luminance deviates beyond the local variance of the current pixel neighborhood.
**Usage:** "Variance clipping stopped the explosion flash from smearing across three frames."
**Related:** history clipping, history rejection, TAA ghosting
**Plain:** Brightness values from earlier frames are rejected when they differ from nearby current pixels by more than their usual spread. This stops sudden flashes from smearing into later frames.
**Simple:** A camera flash lights one photo; the next photo, dark again, ignores that bright leftover instead of mixing it in.

### motion vector dilation
**Meaning:** Expanding motion vectors from foreground objects over background pixels at disocclusion edges so history rejection works correctly.
**Usage:** "Without dilation, the background behind the sprinting character ghosts for a full second."
**Related:** motion vectors, disocclusion, velocity buffer, history rejection
**Plain:** Motion data from objects in front is spread over nearby background pixels at their edges. This lets frame blending correctly throw away outdated history where background is newly revealed.
**Simple:** A runner passes a wall; marking a slightly wider area around the runner as moved stops a blurry outline lingering on the wall.

### velocity buffer (motion vector buffer)
**Meaning:** A render target storing per-pixel screen-space motion, consumed by TAA, upscalers, and motion blur.
**Usage:** "The velocity buffer is half-res; thin geometry loses its vectors and ghosts."
**Related:** motion vectors, depth prepass, TAA, motion blur
**Plain:** A hidden image that records, for each pixel, how far and in which direction it moved on screen since the last frame. Edge smoothing, upscaling and motion blur read it.
**Simple:** A map of arrows over a racing game screen shows how far each spot of the picture moved since the last moment.

### depth prepass for motion vectors
**Meaning:** Rendering depth early so motion vectors and disocclusion masks can be computed before the color pass.
**Usage:** "We added a depth prepass; TAA disocclusion handling finally had clean edges to work with."
**Related:** velocity buffer, disocclusion mask, early-Z, G-buffer
**Plain:** The game first draws only how far away each surface is, before drawing colors. That lets motion data and masks of newly revealed areas be worked out earlier.
**Simple:** Before coloring a page, you first sketch which shapes are in front, so you know what is hidden behind.

---
### disocclusion handling (history rejection on disocclusion)
**Meaning:** Detecting pixels whose history was occluded last frame (newly revealed areas) and discarding stale history there.
**Usage:** "Disocclusion around the swinging gate leaves trails; reject history where depth disagrees."
**Related:** disocclusion, history rejection, motion vector dilation, ghosting
**Plain:** Finding pixels that were hidden behind something last frame and are visible now, and discarding their outdated history there so old images don't leak in.
**Simple:** A gate swings open; the garden behind it is drawn fresh, not smeared with the old picture of the gate.

### transparent object TAA ghosting
**Meaning:** Semi-transparent and alpha-tested objects ghosting under TAA because they lack proper motion vectors or write no depth.
**Usage:** "Transparent TAA ghosting on the waterfall; give particles real motion vectors."
**Related:** ghosting, velocity buffer, alpha-tested transparency, particles
**Plain:** See-through and cutout objects, like particles or water, smear under edge smoothing that blends past frames, because they often record no movement or distance data for the blending to use.
**Simple:** A waterfall leaves blurry streaks as the camera moves, because nothing told the picture where the water went.

### temporal sample count (accumulation taps)
**Meaning:** How many past frames a temporal method accumulates, trading noise and aliasing reduction against motion smear.
**Usage:** "Sixteen temporal taps cleaned the wires, but the car interior smears in turns."
**Related:** temporal accumulation, history buffer, accumulation length, ghosting
**Plain:** How many past frames a method blends together. More frames remove more grain and jagged edges but make moving things smear more.
**Simple:** Blending sixteen snapshots makes thin wires smooth, but turning the car makes its dashboard look smeared.

### blue-noise sampling pattern (spatial dithering pattern)
**Meaning:** A spatially uncorrelated sample distribution used for jitter and dithering so residual error looks like fine grain instead of patterns.
**Usage:** "Blue-noise jitter hides the banding in the sky gradient far better than Halton did."
**Related:** jitter pattern, dithering, banding, temporal samples
**Plain:** A spread of sample points arranged so nearby points form no pattern. Used for tiny shifts and dithering so leftover errors look like fine grain instead of visible stripes or blocks.
**Simple:** A sunset sky with visible color bands gets a light, even sprinkle of grain, and the stripes disappear.

### checkerboard temporal reconstruction
**Meaning:** Rendering alternating checkerboard tiles in alternate frames and reconstructing the full image temporally, half the shading cost of full res.
**Usage:** "Checkerboard reconstruction held up in motion, but static text shimmers between tiles."
**Related:** checkerboard rendering, temporal reconstruction, render scale, disocclusion
**Plain:** The game draws alternating checkerboard squares on alternating frames and combines them over time into a full image, shading about half as many pixels each frame.
**Simple:** One frame paints the black squares, the next paints the white ones, and together they make the whole board.

### dynamic resolution hysteresis
**Meaning:** Lag and thresholds in DRS so resolution does not oscillate every frame between steps as load fluctuates.
**Usage:** "Add hysteresis to DRS; it was yo-yoing resolution every second in the market scene."
**Related:** DRS, render scale, frame budget, resolution steps
**Plain:** Dynamic resolution (lowering detail when the graphics card is busy) waits and uses thresholds before changing, so resolution doesn't bounce up and down every frame as the load wobbles.
**Simple:** A thermostat waits until the room is clearly too cold before heating, instead of clicking on and off every minute.

### render scale (resolution scale, internal resolution percentage)
**Meaning:** The render target size as a percentage of display resolution, the main knob for dynamic resolution and upscaling inputs.
**Usage:** "Render scale at 67% feeds the upscaler; UI still renders crisp at full res."
**Related:** internal resolution, upscale ratio, DRS, output resolution
**Plain:** The size the game draws each frame at, as a percentage of the screen's resolution. It is the main setting for dynamic resolution and for what upscalers receive.
**Simple:** At a lower setting, the game draws a smaller picture, then stretches it to fill the screen.

### upscale ratio (scaling factor)
**Meaning:** The ratio between internal render resolution and output resolution, determining how much detail the reconstructor must invent.
**Usage:** "At a 2x upscale ratio the foliage turns to mush; cap it at 1.5x on this preset."
**Related:** render scale, reconstruction error, super resolution, TSR
**Plain:** How many times larger the final image is than the one the game actually drew. A higher ratio means the upscaler must make up more missing detail.
**Simple:** Blowing a tiny drawing up to poster size leaves much more to guess than enlarging it just a little.

### reconstruction error (upscaling artifacts)
**Meaning:** Errors introduced when an upscaler invents detail, seen as ringing, wobble, or lost texture detail compared to native rendering.
**Usage:** "Reconstruction error shows on the brickwork; the motion vectors are too coarse."
**Related:** ringing, upscale ratio, motion vectors, ghosting
**Plain:** Mistakes an upscaler makes when it fills in missing detail, seen as halos, wobbling or lost texture compared with drawing at full resolution.
**Simple:** An enlarged brick wall looks wavy and smooth where the real wall had sharp, rough bricks.

### geometric aliasing
**Meaning:** Jagged stair-step edges from rasterizing geometry at pixel resolution, the classic aliasing on silhouettes.
**Usage:** "Geometric aliasing on the crane cables; MSAA or a higher render scale both help."
**Related:** texture aliasing, temporal aliasing, MSAA, edge crawl
**Plain:** Jagged staircase edges on the outlines of objects, because each shape's edge is drawn with whole pixels that are either filled or empty.
**Simple:** A thin diagonal crane cable in a game looks like tiny stairs instead of a straight line.

### texture aliasing (specular aliasing on textures)
**Meaning:** Shimmering and sparkle from texture detail that changes per frame at distance, worsened by insufficient mip filtering.
**Usage:** "Texture aliasing on the gravel road; push the mip bias down half a level."
**Related:** mip bias, anisotropic filtering, specular sparkle, shimmering
**Plain:** Shimmer and sparkle when fine texture detail far away changes from frame to frame. Too little filtering, by picking smaller blurred copies of the texture, makes it worse.
**Simple:** A gravel road in the distance twinkles and flickers as you drive, though the gravel itself doesn't move.

### temporal aliasing
**Meaning:** Flicker, crawl, and swimming caused by sampling a moving scene at discrete frame times, visible even when single frames look clean.
**Usage:** "Temporal aliasing on the fence line only shows in motion; TAA is the fix, not more spatial samples."
**Related:** edge crawl, texture swimming, TAA, ghosting
**Plain:** Flickering, crawling and wobbling in a moving scene, because frames capture it only at separate moments. It appears even when each single frame looks clean.
**Simple:** Each screenshot of a fence looks fine, but as you walk past, its slats flicker and crawl.

### edge crawl (texture crawl)
**Meaning:** Edges appearing to crawl or boil frame to frame as aliasing patterns shift with subpixel motion.
**Usage:** "Edge crawl on the roof tiles; temporal accumulation calmed it right down."
**Related:** temporal aliasing, texture swimming, TAA, shimmering
**Plain:** Edges seem to crawl or bubble from frame to frame, because the jagged patterns along them shift with tiny camera or object movements.
**Simple:** As the camera slowly pans, the roof's tile edges look like marching ants.

### texture swimming (boiling)
**Meaning:** Texture detail appearing to swim or boil over a surface as the camera moves, from unstable filtering and sampling.
**Usage:** "Swimming on the plaster wall; the texture has detail finer than the mip chain supports."
**Related:** edge crawl, mip bias, texture aliasing, temporal stability
**Plain:** Detail on a surface seems to swim or bubble across it as the camera moves, caused by unsteady filtering and sampling of the texture.
**Simple:** Walk past a plaster wall and its fine pattern seems to slide and ripple, like water across it.

### specular sparkle (fireflies)
**Meaning:** Isolated bright pixels flashing as specular highlights hit micro-normal detail at subpixel scale, a form of specular aliasing.
**Usage:** "Specular sparkle on the snow glittered like a disco; roughen the micro-normal detail."
**Related:** specular aliasing, glints, normal filtering, roughness increase
**Plain:** Single bright pixels flash on and off as shiny highlights hit bumps in a surface smaller than one pixel. It is a kind of shine flicker.
**Simple:** Snow in a game glitters with random flashing white dots, like a disco ball, as you walk.

### glints (glint aliasing)
**Meaning:** Tiny subpixel specular glints that alias as sparkles, typically from high-frequency normal or roughness variation.
**Usage:** "Glints on the sandstone are clipping to white everywhere; Toksvig filtering tamed them."
**Related:** specular sparkle, Toksvig filtering, LEAN mapping, normal detail
**Plain:** Tiny shiny highlights, smaller than a pixel, that flicker as sparkles, usually because a surface's bumpiness or roughness changes in very fine detail.
**Simple:** A sandstone cliff sparkles with flickering white specks, as if covered in glitter, though it should look dull.

### Toksvig filtering (specular AA by normal filtering)
**Meaning:** Filtering normal-map detail based on footprint to increase effective roughness, reducing specular aliasing without losing base detail.
**Usage:** "Toksvig filtering mostly fixed the sparkle on the chain-link fence."
**Related:** LEAN mapping, specular AA, roughness increase, normal mapping
**Plain:** Normal maps store tiny surface bumps. Toksvig filtering blurs that bump detail based on how much surface one pixel covers and makes the surface rougher to match, reducing flickering highlights.
**Simple:** From far away, a chain-link fence stops twinkling and simply looks a little dull, as it would in real life.

### LEAN mapping (LEAN specular anti-aliasing)
**Meaning:** Transforming normal distributions into a Gaussian footprint, filtering both detail and roughness for specular anti-aliasing.
**Usage:** "LEAN mapping is heavier than Toksvig but the brushed metal stopped sparkling."
**Related:** Toksvig filtering, specular AA, anisotropic filtering
**Plain:** Bump detail on a surface is turned into a smooth bell-shaped spread of directions, so detail and roughness can be blurred together to stop shiny highlights flickering.
**Simple:** Brushed metal seen from afar stops sparkling and shows a soft, even sheen instead.

### anisotropic filtering (AF) as texture anti-aliasing
**Meaning:** Filtering texture samples along stretched footprints at grazing angles, preventing texture aliasing on floors and roads.
**Usage:** "AF 8x mostly killed the road shimmer; the texture itself was fine."
**Related:** texture aliasing, mip bias, trilinear filtering, grazing angle
**Plain:** When a surface like a floor or road is seen at a shallow angle, texture samples are taken along the stretched patch each pixel covers. This keeps it clear and stops shimmer.
**Simple:** A road stretching into the distance stays clearly striped instead of turning into a blurry, shimmering smear.

### mip bias (LOD bias)
**Meaning:** Shifting texture mip selection up or down to trade sharpness against aliasing and swimming.
**Usage:** "Negative mip bias sharpened the ground, but the shimmer came straight back."
**Related:** texture aliasing, anisotropic filtering, texture swimming, trilinear filtering
**Plain:** Textures are stored in several sizes, from sharp to blurry. Mip bias shifts which size gets picked, making textures sharper but more shimmery, or softer and steadier.
**Simple:** Picking a sharper picture of the ground makes it crisp but twinkly; a blurrier one is calm but soft.

### analytic anti-aliasing (SDF coverage AA)
**Meaning:** Computing exact pixel coverage analytically, often via signed distance fields, instead of sampling.
**Usage:** "Analytic coverage on the UI text looks native-crisp at any scale."
**Related:** SDF, coverage, text rendering, MSAA comparison
**Plain:** Instead of testing sample points, the exact share of each pixel a shape covers is calculated, often from maps of each point's distance to the nearest edge.
**Simple:** Text that stays perfectly smooth whether you zoom in or out, never turning blocky.

### alpha-tested foliage anti-aliasing (cutout edge AA)
**Meaning:** Smoothing hard alpha-tested leaf and fence edges, usually with alpha-to-coverage, mip-aware alpha erosion, or higher sample counts.
**Usage:** "Foliage aliasing is the worst shimmer in the game; alpha-to-coverage helped most."
**Related:** alpha-to-coverage, cutout material, foliage rendering, MSAA
**Plain:** Leaves and fences cut out of flat pictures have hard, jagged edges. They are smoothed by turning see-through amounts into edge coverage, by thinning cutouts sensibly at distance, or by checking more points per pixel.
**Simple:** A bush made of paper-cutout leaves stops flickering at its edges and looks soft and leafy.

### HUD ghosting with frame generation
**Meaning:** Synthetic frames smearing UI and HUD elements because the generator interpolates screen-space elements that should stay locked.
**Usage:** "Frame generation ghosts the minimap; exclude HUD from generated frames or accept it."
**Related:** frame generation, optical flow, UI rendering, latency
**Plain:** Generated in-between frames smear the score, map and other on-screen displays, because the generator moves them as if part of the scene when they should stay still.
**Simple:** While you turn, the minimap in the corner leaves a faint copy behind it, though it never actually moves.

### input latency with temporal methods and frame generation
**Meaning:** Extra frames of delay from temporal accumulation and generated frames, which must be measured separately from raw frame time.
**Usage:** "Latency crept 12 ms with generation on; the competitive mode disables it."
**Related:** DLSS Frame Generation, render queue depth, click-to-photon, TAA latency
**Plain:** Blending past frames and inserting generated frames add extra frames of delay between pressing a button and seeing the result. This delay must be measured separately from how fast each frame is drawn.
**Simple:** The game looks smoother, but your jump appears a split second after you press the button.

### super-resolution inputs (depth, motion vectors, jitter metadata)
**Meaning:** The auxiliary buffers an upscaler needs (depth, motion, exposure) alongside low-res color to reconstruct the high-res frame.
**Usage:** "FSR quality fell off a cliff because we fed it half-res motion vectors from denoise."
**Related:** upscale ratio, velocity buffer, depth prepass, reconstruction error
**Plain:** Besides the low-resolution color image, an upscaler needs extra hidden images: how far away each pixel is, how it moved, and brightness settings. It uses them to rebuild the high-resolution frame.
**Simple:** Sharpening a blurry video works far better if you also know which way everything in it was moving.

### TSR flicker on thin geometry
**Meaning:** Temporal flickering on subpixel geometry under temporal super-resolution, where history is too unstable to converge.
**Usage:** "Power lines strobe under TSR; thin geometry needs wider samples or a different method."
**Related:** TSR, thin geometry, temporal aliasing, specular sparkle
**Plain:** Very thin objects, narrower than a pixel, flicker under temporal super resolution, because their past-frame data keeps changing and never settles into a steady image.
**Simple:** Distant power lines blink on and off as you walk, there one moment and gone the next.

### temporal reprojection
**Meaning:** Using motion vectors to find where a pixel was in the previous frame and fetching its history there, the core step behind TAA, temporal upscalers and temporal denoisers.
**Usage:** "The reprojection is off by a frame on the vehicle; its motion vectors use this frame's transform twice."
**Related:** history buffer, velocity buffer, disocclusion, temporal accumulation
**Plain:** Motion data is used to find where a pixel was in the previous frame, and its stored history is fetched from there. This is the core step behind edge smoothing, upscaling and noise cleanup that reuse past frames.
**Simple:** To reuse an old photo of a moving car, you first look where the car was then, not where it is now.

### frame generation (frame interpolation)
**Meaning:** Creating extra displayed frames between rendered ones from motion vectors and optical flow, raising the displayed frame rate without lowering input latency.
**Usage:** "Frame generation takes us from 60 to 110 fps on screen, but input still feels like 60, so keep it off for competitive modes."
**Related:** DLSS Frame Generation, FSR frame generation, input latency with temporal methods and frame generation, HUD ghosting with frame generation
**Plain:** Extra displayed frames are created between drawn ones using motion data, raising the shown frame rate. Controls don't respond any faster, because the extra frames don't react to input.
**Simple:** A game looks twice as smooth, but your button presses still feel as slow as before.

### aliasing (jagged edges)
**Meaning:** In rendering, artifacts from sampling the scene too coarsely for its detail: stair-stepped edges, crawling thin wires and sparkling highlights. It is most noticeable in motion and at low resolution.
**Usage:** "The power lines shimmer badly, that's aliasing, thin geometry keeps slipping between samples."
**Related:** anti-aliasing, mipmap, temporal anti-aliasing
**Plain:** Edges in the picture look like staircases or flicker, because the screen has only so many dots to draw them with.
**Simple:** Draw a slanted line by filling whole squares on graph paper and it turns into steps.

### anti-aliasing (AA)
**Meaning:** Rendering techniques that reduce jagged edges and shimmer. Options include multisampling geometry edges, post-process filters that smooth the finished image and temporal methods that combine several frames, each trading sharpness, cost and stability differently.
**Usage:** "Offer AA in the settings, some players hate the softness of the temporal one."
**Related:** MSAA, FXAA, temporal anti-aliasing, supersampling
**Plain:** A graphics option that smooths rough, flickering edges.
**Simple:** Softly shading the corners of a pixel staircase so from a distance it reads as a straight slope.

### native resolution
**Meaning:** Rendering the game at exactly the pixel count of the display, with no upscaling or downscaling. It is sharpest for a given panel but costs the most GPU time at high resolutions, and is the usual reference for judging upscalers.
**Usage:** "At native 4K we're nowhere near our frame budget, render lower and upscale."
**Related:** upscaling, render scale, supersampling
**Plain:** The game draws one dot for every dot the screen has, without stretching a smaller picture.
**Simple:** Painting directly on a large canvas instead of painting small and enlarging it on a copier.

### quality, balanced and performance modes (upscaler presets)
**Meaning:** Upscaler settings that choose the internal render resolution relative to the output. Quality renders closest to the target, performance renders much smaller for more speed, and balanced sits between. Exact ratios depend on the upscaler and version.
**Usage:** "Default to quality at 1440p and let 4K users pick performance."
**Related:** DLSS, FSR, render scale
**Plain:** A choice between a sharper picture and a faster game, by deciding how small the picture is drawn before being enlarged.
**Simple:** Sketch small and enlarge to finish quickly, or sketch nearly full size for finer lines.

### moiré pattern
**Meaning:** Large wavy or rippling bands that appear when a fine repeating detail, such as a grille, brick wall or striped shirt, is sampled by a pixel grid that can't resolve it. Mipmaps, filtering or coarser patterns reduce it.
**Usage:** "The roof tiles make moiré in the distance, check that the texture has mipmaps."
**Related:** aliasing, mipmap, anisotropic filtering
**Plain:** Strange moving stripes that show up where a picture has very fine, regular lines.
**Simple:** Look through two window screens held together and you see broad waves that are on neither one.

### optical flow in frame generation
**Meaning:** An estimate of how image content moved between two rendered frames, calculated from the pictures themselves. Frame generation combines it with the engine's motion vectors to synthesize in-between frames, including motion of shadows and reflections the vectors miss.
**Usage:** "The HUD smears in generated frames, optical flow is treating it like moving scenery."
**Related:** motion vectors, frame generation, interpolation
**Plain:** The computer compares two pictures to see where things moved, then draws a new picture that belongs between them.
**Simple:** Seeing a ball on the left in one photo and on the right in the next, you sketch it in the middle.

### PSSR (PlayStation Spectral Super Resolution)
**Meaning:** Sony's machine-learning upscaler for PlayStation 5 Pro. The game renders below the output resolution and passes its frames to PSSR, which rebuilds a sharper, higher-resolution image with a neural network running on the console's extended GPU.
**Usage:** "On Pro we drop the internal resolution and let PSSR upscale, then spend the savings on ray tracing."
**Related:** upscaling, motion vectors, DLSS
**Plain:** A feature of the PlayStation 5 Pro that uses trained software to turn a smaller picture into a sharp, large one.
**Simple:** A skilled restorer who has seen countless images enlarges a small print and fills in fine lines convincingly.

### MetalFX
**Meaning:** Apple's upscaling framework for games using the Metal graphics API. Its spatial mode works from one frame, while its temporal mode also uses history, depth and motion vectors. Newer versions add frame interpolation and denoised upscaling. Support depends on the device.
**Usage:** "Use MetalFX temporal on supported hardware and fall back to spatial otherwise."
**Related:** upscaling, Metal, motion vectors
**Plain:** Apple's tool that lets a game draw a smaller picture and enlarge it cleverly, so it runs faster on Mac and iPhone.
**Simple:** A sign painter drafts a small version and then enlarges it with care, saving time while it still looks sharp.
