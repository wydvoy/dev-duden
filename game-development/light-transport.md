### linear colour space (linear workflow)
**Meaning:** Doing lighting maths on values proportional to light intensity, converting sRGB textures on read and encoding for the display at the end.
**Usage:** "The falloff looked wrong because the albedo was sampled as linear while it was stored as sRGB."
**Related:** gamma / sRGB transfer, tone mapping, PBR

### multi-bounce GI
**Meaning:** Global illumination that follows light through several surface bounces, which fills interiors that a single bounce leaves too dark.
**Usage:** "The corridor only looks right with multi-bounce GI, one bounce leaves the far end black."
**Related:** global illumination, radiance cache, path tracing

### acceleration structure (BVH, BLAS, TLAS)
**Meaning:** The tree ray tracing hardware searches. Bottom-level structures hold the geometry of a mesh, and a top-level structure holds instances of them with transforms.
**Usage:** "Refit the BLAS for skinned meshes and rebuild the TLAS every frame."
**Related:** ray tracing, ray-query, Bounding Volume Hierarchy

### radiance cache
**Meaning:** A store of light leaving points in the scene, reused across frames so rays can stop early and read the cached value.
**Usage:** "Secondary rays end in the radiance cache, so we pay for one bounce and get many."
**Related:** irradiance cache, multi-bounce GI, DDGI

### irradiance cache
**Meaning:** A store of incoming diffuse light at sparse points, interpolated between them because indirect diffuse light changes slowly.
**Usage:** "The irradiance cache leaks through thin walls unless we weight samples by visibility."
**Related:** radiance cache, irradiance probe, light leaks

### DDGI (dynamic diffuse global illumination)
**Meaning:** A grid of probes updated with a few rays per frame, storing irradiance and depth so surfaces get moving diffuse GI with fewer leaks.
**Usage:** "DDGI takes about half a second to react when the door opens, so we raise the update rate nearby."
**Related:** irradiance probe, radiance cache, light probe leak

### surfel (surface element)
**Meaning:** A small disc on a surface that stores lighting, spawned where the view needs it and used as a cache for indirect light.
**Usage:** "Surfels spawn by screen coverage, so distant walls get few of them."
**Related:** radiance cache, DDGI, voxel GI

### voxel GI (voxel cone tracing)
**Meaning:** Global illumination from a voxelised copy of the scene, gathered by tracing cones through its mip levels.
**Usage:** "Voxel GI gave us soft bounce light, but walls thinner than a voxel leak."
**Related:** surfel, DDGI, light leaks

### SSGI (screen-space global illumination)
**Meaning:** Indirect light gathered from what is visible on screen. It is cheap and detailed but loses light from anything off screen or hidden.
**Usage:** "SSGI handles small-scale bounce, and probes fill in what is off screen."
**Related:** screen-space reflections, ambient occlusion, hybrid reflections

### ReSTIR (reservoir spatiotemporal importance resampling)
**Meaning:** A sampling method that keeps good light samples in small reservoirs and reuses them across neighbouring pixels and frames. DI covers direct light, GI covers indirect paths.
**Usage:** "With ReSTIR DI we handle thousands of emissive triangles at one shadow ray per pixel."
**Related:** importance sampling, next-event estimation, denoising

### next-event estimation (NEE, direct light sampling)
**Meaning:** Sampling a light directly at each path vertex and testing its visibility, instead of waiting for a random bounce to hit it.
**Usage:** "Without next-event estimation the small lamp produced almost nothing but noise."
**Related:** path tracing, importance sampling, Russian roulette

### Russian roulette (path termination)
**Meaning:** Ending low-contribution paths at random and raising the weight of the survivors, which saves work and keeps the result unbiased.
**Usage:** "Start Russian roulette after the third bounce, earlier it adds too much variance."
**Related:** path tracing, importance sampling, next-event estimation

### photometric light (IES profile)
**Meaning:** A light defined in real units whose angular distribution comes from a measured IES file of a real fixture.
**Usage:** "The IES profile gives the wall washer its scalloped edge for free."
**Related:** light units, light cookie, physically correct lighting

### caustics
**Meaning:** Bright patterns where a curved reflective or refractive surface focuses light, as under water or behind a glass.
**Usage:** "The pool caustics are a projected animated texture, real ones need photon mapping."
**Related:** refraction, path tracing, light cookie

### physical sun and sky intensity
**Meaning:** Setting sun and sky in real photometric values, about 100,000 lux for direct sun, so exposure and indoor lights balance without per-scene cheats.
**Usage:** "With physical sun and sky intensity the desk lamp is invisible at noon, as it should be."
**Related:** light units, exposure adaptation, atmospheric scattering

### ray-traced shadows
**Meaning:** Shadows found by tracing rays to the light, with correct contact and penumbra for area lights at the cost of noise and denoising.
**Usage:** "Ray-traced shadows for the sun and shadow maps for the small lights fit the budget."
**Related:** shadow map, penumbra and umbra, denoising

### RTAO (ray-traced ambient occlusion)
**Meaning:** Ambient occlusion from short rays against real geometry, so it has no screen-edge or hidden-surface errors.
**Usage:** "RTAO fixed the halo behind the character that SSAO always had."
**Related:** ambient occlusion, ground-truth ambient occlusion, denoising

### specular occlusion
**Meaning:** Reducing reflected environment light where nearby geometry blocks it, so cavities do not glow.
**Usage:** "Without specular occlusion the inside of the mouth reflects the sky."
**Related:** bent normal, ambient occlusion, reflection probe

### capsule shadow
**Meaning:** A soft shadow or occlusion term computed from capsules that approximate a character's limbs, useful in indirect light where shadow maps give nothing.
**Usage:** "Capsule shadows ground the characters in the overcast scenes."
**Related:** ambient occlusion, contact shadow, blob shadow

### ray-traced reflections
**Meaning:** Reflections found by tracing rays into the scene, including objects off screen. Rough surfaces need more rays or denoising.
**Usage:** "We trace ray-traced reflections only below 0.3 roughness and use probes above it."
**Related:** hybrid reflections, screen-space reflections, glossy reflections

### planar reflections
**Meaning:** Rendering the scene again from a mirrored camera for one flat surface. The result is sharp and correct but costs close to a second scene pass.
**Usage:** "The bathroom mirror uses planar reflections at half resolution with a reduced object list."
**Related:** reflection probe, screen-space reflections, render target

### box projection (parallax-corrected cubemap)
**Meaning:** Correcting a reflection probe lookup as if the room were a box, so reflections line up with walls and floor.
**Usage:** "Enable box projection on the hallway probe, the windows slide across the floor without it."
**Related:** reflection probe, image-based lighting, hybrid reflections

### glossy reflections
**Meaning:** Blurred reflections from rough surfaces, where each pixel averages light over a cone of directions.
**Usage:** "Glossy reflections stretch vertically on wet asphalt, and a plain blur does not."
**Related:** prefiltered environment map, ray-traced reflections, GGX distribution

### hybrid reflections (reflection fallback chain)
**Meaning:** Using screen-space reflections first, then ray tracing or probes where screen data is missing, blended so the switch is not visible.
**Usage:** "The hybrid reflections go from SSR to ray tracing to probe, and the debug view colours each source."
**Related:** screen-space reflections, ray-traced reflections, reflection probe

### SVGF (spatiotemporal variance-guided filtering)
**Meaning:** A denoiser that accumulates samples over time, estimates variance and uses it to steer an edge-aware spatial filter.
**Usage:** "SVGF cleans one sample per pixel but lags behind moving shadows."
**Related:** a-trous filter, temporal accumulation, ghosting

### a-trous filter (edge-avoiding wavelet filter)
**Meaning:** A small blur repeated with growing gaps between samples, which covers a wide area cheaply while normals, depth and luminance stop it at edges.
**Usage:** "Five a-trous passes cover a 125-pixel footprint with a 5 by 5 kernel."
**Related:** SVGF, denoising, temporal accumulation
