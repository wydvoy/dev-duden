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

### real-time GI (dynamic GI)
**Meaning:** Global illumination computed every frame, or updated incrementally, so indirect light reacts to moving lights, time of day and changing geometry without a bake.
**Usage:** "Real-time GI lets us drop the lightmap bake, but it costs about 3 ms on the base console."
**Related:** baked lighting / lightmaps, DDGI, SSGI, radiance cache

### irradiance volume (probe grid)
**Meaning:** A regular 3D grid of irradiance probes over a level; shading points interpolate the nearest probes to get diffuse indirect light for any position.
**Usage:** "Tighten the irradiance volume spacing in the corridor; the probes are straddling the wall and leaking."
**Related:** irradiance probe, light probe leak, DDGI, spherical harmonics

### hybrid GI (Lumen-style GI)
**Meaning:** A GI system that combines several tracing methods, typically screen-space traces first, then distance-field or software traces, then hardware ray tracing, falling back to a surface or radiance cache.
**Usage:** "Hybrid GI traces screen space first and only falls back to the distance fields when the ray leaves the screen."
**Related:** SSGI, radiance cache, distance field shadows, hardware ray tracing

### color bleeding (colour bleeding)
**Meaning:** Indirect light picking up the colour of the surface it bounced from, so a red wall tints the floor next to it.
**Usage:** "With GI on you get the green bleed from the grass onto the white walls, which sells the scene."
**Related:** multi-bounce GI, albedo, global illumination

### skylight occlusion (sky visibility)
**Meaning:** How much of the sky a point can see; it darkens skylight under overhangs and indoors, where a plain skylight would over-light everything.
**Usage:** "Interiors glow blue because the skylight has no occlusion; bake sky visibility or turn on distance field AO."
**Related:** skylight, bent normal, distance field AO, ambient occlusion

### HDRI (HDR environment map)
**Meaning:** A panoramic image with high dynamic range, usually captured on location, used as both the background and the light source for image-based lighting.
**Usage:** "Light the turntable with the overcast HDRI first, then check it under the noon one."
**Related:** image-based lighting, reflection probe, look development, prefiltered environment map

### light portal (sky portal)
**Meaning:** An invisible area placed in a window or doorway that tells the renderer where sky light enters an interior, so samples aim through openings instead of at walls.
**Usage:** "Add light portals to the windows; the interior bake is noisy because most rays never find the sky."
**Related:** skylight, importance sampling, path tracing, next-event estimation

### many-light sampling (many-lights problem)
**Meaning:** Choosing which of hundreds or thousands of lights to sample per pixel, usually from a light BVH or a weighted list, because evaluating every light is too expensive.
**Usage:** "The night market has 900 lights, so we sample a few per pixel from the light BVH instead of looping all of them."
**Related:** ReSTIR, next-event estimation, tiled/clustered rendering, stochastic lighting

### stochastic lighting (MegaLights-style direct lighting)
**Meaning:** Direct lighting that traces a fixed small number of shadow rays per pixel to randomly chosen lights and denoises the result, so cost stays flat as the light count grows.
**Usage:** "With stochastic lighting every lamp can cast a real area shadow; the cost no longer scales with the light count."
**Related:** many-light sampling, ReSTIR, ray-traced shadows, real-time denoiser

### RTGI (ray-traced global illumination)
**Meaning:** Indirect diffuse lighting computed by tracing hardware rays from visible surfaces, usually at low sample counts with a cache and a denoiser.
**Usage:** "RTGI fixes the light leaking under the doors that SSGI could never see."
**Related:** DDGI, radiance cache, real-time denoiser, hardware ray tracing

### RT translucency (ray-traced refraction)
**Meaning:** Glass and other transparent surfaces rendered by tracing refracted and reflected rays, giving correct see-through distortion and multiple layers.
**Usage:** "RT translucency shows the bottles behind the bar through the glass; the raster path only blurs the scene colour."
**Related:** refraction, order-independent transparency, transmission, ray-traced reflections

### hardware ray tracing (HWRT)
**Meaning:** Ray tracing that uses dedicated GPU units for BVH traversal and triangle tests; software ray tracing does the same work in compute shaders against simpler proxies such as distance fields.
**Usage:** "Hardware RT gives us exact shadows from skinned meshes; the software path only sees the distance-field proxy."
**Related:** acceleration structure, ray-query / ray-tracing core, hybrid GI, RTGI

### real-time denoiser (NRD-style denoising)
**Meaning:** A spatiotemporal filter tuned for a specific ray-traced signal (diffuse, specular, shadow) that turns one or two noisy samples per pixel into a stable image using normals, depth, roughness and history.
**Usage:** "Feed the specular denoiser hit distance as well; without it the reflections smear on rough metal."
**Related:** SVGF, a-trous filter, DLSS Ray Reconstruction, temporal reprojection

### Hi-Z SSR (hierarchical-Z ray marching)
**Meaning:** Screen-space reflections that march rays through the depth pyramid, skipping large empty regions at coarse mips and refining near hits, which makes long rays cheap.
**Usage:** "Switching to Hi-Z tracing cut SSR from 1.2 ms to 0.4 ms and fixed the missed thin-pole hits."
**Related:** hierarchical-Z (HZB), post-process screen-space reflections, stochastic SSR

### stochastic SSR
**Meaning:** Screen-space reflections that sample ray directions from the surface BRDF, so roughness produces correctly blurred reflections after temporal and spatial filtering.
**Usage:** "Stochastic SSR gives us proper glossy streaks on the wet asphalt instead of a mirror that we blur."
**Related:** Hi-Z SSR, glossy reflections, importance sampling, real-time denoiser
