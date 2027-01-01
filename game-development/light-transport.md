### linear colour space (linear workflow)
**Meaning:** Doing lighting maths on values proportional to light intensity, converting sRGB textures on read and encoding for the display at the end.
**Usage:** "The falloff looked wrong because the albedo was sampled as linear while it was stored as sRGB."
**Related:** gamma / sRGB transfer, tone mapping, PBR
**Plain:** Lighting calculations are done on numbers that match real light strength. Images stored in the usual display format are converted before the math and converted back for the screen at the end.
**Simple:** Two equal lamps on one spot should look twice as bright. Add the screen's brightness numbers directly and the spot looks wrong.

### multi-bounce GI
**Meaning:** Global illumination that follows light through several surface bounces, which fills interiors that a single bounce leaves too dark.
**Usage:** "The corridor only looks right with multi-bounce GI, one bounce leaves the far end black."
**Related:** global illumination, radiance cache, path tracing
**Plain:** Lighting that follows light as it bounces off several surfaces in turn, which brightens indoor spaces that a single bounce would leave too dark.
**Simple:** Sunlight enters a doorway, bounces off the floor, then the wall, then the ceiling, until even the back of the hallway is lit.

### acceleration structure (BVH, BLAS, TLAS)
**Meaning:** The tree ray tracing hardware searches. Bottom-level structures hold the geometry of a mesh, and a top-level structure holds instances of them with transforms.
**Usage:** "Refit the BLAS for skinned meshes and rebuild the TLAS every frame."
**Related:** ray tracing, ray-query, Bounding Volume Hierarchy
**Plain:** A tree-shaped index of a scene's 3D shapes that ray tracing graphics hardware searches. Lower levels hold each object's shape; the top level holds placed copies of those objects.
**Simple:** Like a library catalog: first find the right shelf, then the right book, then the right page, instead of checking every page.

### radiance cache
**Meaning:** A store of light leaving points in the scene, reused across frames so rays can stop early and read the cached value.
**Usage:** "Secondary rays end in the radiance cache, so we pay for one bounce and get many."
**Related:** irradiance cache, multi-bounce GI, DDGI
**Plain:** A stored record of how much light leaves points in the scene, reused across frames so light calculations can stop early and read the saved value.
**Simple:** Instead of retracing light bouncing around a room every frame, the game jots down how bright each spot is and just looks it up.

### irradiance cache
**Meaning:** A store of incoming diffuse light at sparse points, interpolated between them because indirect diffuse light changes slowly.
**Usage:** "The irradiance cache leaks through thin walls unless we weight samples by visibility."
**Related:** radiance cache, irradiance probe, light leaks
**Plain:** A store of soft incoming light measured at a few spread-out points. Between them, values are blended, because soft bounced light changes slowly across a surface.
**Simple:** Light readings are taken at a few spots on a wall, and the space between them is filled by smoothly blending nearby readings.

### DDGI (dynamic diffuse global illumination)
**Meaning:** A grid of probes updated with a few rays per frame, storing irradiance and depth so surfaces get moving diffuse GI with fewer leaks.
**Usage:** "DDGI takes about half a second to react when the door opens, so we raise the update rate nearby."
**Related:** irradiance probe, radiance cache, light probe leak
**Plain:** A grid of measuring points in the scene that each update a little every frame, storing soft incoming light and distances, so bounced light can change without seeping through walls.
**Simple:** You open a door to a sunny room and the dark hallway gradually brightens over a moment as the light spreads in.

### surfel (surface element)
**Meaning:** A small disc on a surface that stores lighting, spawned where the view needs it and used as a cache for indirect light.
**Usage:** "Surfels spawn by screen coverage, so distant walls get few of them."
**Related:** radiance cache, DDGI, voxel GI
**Plain:** A small disc placed on a surface that stores lighting. Discs are added where the current view needs them and reused as a saved record of bounced light.
**Simple:** Tiny paper dots stuck on walls each note how bright that spot is. Nearby walls get many dots, faraway walls just a few.

### voxel GI (voxel cone tracing)
**Meaning:** Global illumination from a voxelised copy of the scene, gathered by tracing cones through its mip levels.
**Usage:** "Voxel GI gave us soft bounce light, but walls thinner than a voxel leak."
**Related:** surfel, DDGI, light leaks
**Plain:** Bounced lighting computed from a blocky copy of the scene built from little cubes, gathered by sending widening cone shapes through coarser and coarser versions of that copy.
**Simple:** The game rebuilds the room from tiny cubes, like a Minecraft copy, and uses it to figure out where soft light bounces.

### SSGI (screen-space global illumination)
**Meaning:** Indirect light gathered from what is visible on screen. It is cheap and detailed but loses light from anything off screen or hidden.
**Usage:** "SSGI handles small-scale bounce, and probes fill in what is off screen."
**Related:** screen-space reflections, ambient occlusion, hybrid reflections
**Plain:** Bounced light computed only from what is currently visible on screen. It is cheap and detailed but misses light from anything off screen or hidden.
**Simple:** A red sofa tints the floor near it pink, until you turn the camera away from the sofa and the pink glow disappears.

### ReSTIR (reservoir spatiotemporal importance resampling)
**Meaning:** A sampling method that keeps good light samples in small reservoirs and reuses them across neighbouring pixels and frames. DI covers direct light, GI covers indirect paths.
**Usage:** "With ReSTIR DI we handle thousands of emissive triangles at one shadow ray per pixel."
**Related:** importance sampling, next-event estimation, denoising
**Plain:** A method that keeps the best light samples found so far in small stores and shares them with neighbouring pixels and later frames. One version handles direct light, another bounced light.
**Simple:** A dark room with a thousand tiny lamps: each spot remembers which lamp mattered most and tells its neighbours, so nobody checks all thousand.

### next-event estimation (NEE, direct light sampling)
**Meaning:** Sampling a light directly at each path vertex and testing its visibility, instead of waiting for a random bounce to hit it.
**Usage:** "Without next-event estimation the small lamp produced almost nothing but noise."
**Related:** path tracing, importance sampling, Russian roulette
**Plain:** When tracing a light path, the renderer checks a light source directly at each bounce point and whether it is blocked, rather than hoping a random bounce happens to hit it.
**Simple:** At each bounce, the renderer asks: can this spot see the lamp? Rather than waiting for a random bounce to stumble on it.

### Russian roulette (path termination)
**Meaning:** Ending low-contribution paths at random and raising the weight of the survivors, which saves work and keeps the result unbiased.
**Usage:** "Start Russian roulette after the third bounce, earlier it adds too much variance."
**Related:** path tracing, importance sampling, next-event estimation
**Plain:** Light paths that contribute little are randomly ended early, and the survivors are counted more strongly, which saves work without making the final image wrong on average.
**Simple:** Out of ten dim light paths, the game randomly stops nine and counts the remaining one ten times as much.

### photometric light (IES profile)
**Meaning:** A light defined in real units whose angular distribution comes from a measured IES file of a real fixture.
**Usage:** "The IES profile gives the wall washer its scalloped edge for free."
**Related:** light units, light cookie, physically correct lighting
**Plain:** A virtual light set in real-world units, whose brightness in each direction comes from a measurement file of an actual lamp.
**Simple:** A virtual wall lamp casts the same scalloped light pattern on the wall as the real store-bought lamp it was measured from.

### caustics
**Meaning:** Bright patterns where a curved reflective or refractive surface focuses light, as under water or behind a glass.
**Usage:** "The pool caustics are a projected animated texture, real ones need photon mapping."
**Related:** refraction, path tracing, light cookie
**Plain:** Bright patterns that appear where a curved shiny or see-through surface focuses light, like the rippling lines on a pool floor.
**Simple:** Sunlight shines through a glass of water and leaves a bright wobbly spot on the table beside it.

### physical sun and sky intensity
**Meaning:** Setting sun and sky in real photometric values, about 100,000 lux for direct sun, so exposure and indoor lights balance without per-scene cheats.
**Usage:** "With physical sun and sky intensity the desk lamp is invisible at noon, as it should be."
**Related:** light units, exposure adaptation, atmospheric scattering
**Plain:** Setting sun and sky brightness to real measured values, so camera exposure and indoor lights balance naturally without special adjustments for each scene.
**Simple:** At noon a desk lamp outside is barely noticeable, just like in real life, while at night the same lamp lights the street.

### ray-traced shadows
**Meaning:** Shadows found by tracing rays to the light, with correct contact and penumbra for area lights at the cost of noise and denoising.
**Usage:** "Ray-traced shadows for the sun and shadow maps for the small lights fit the budget."
**Related:** shadow map, penumbra and umbra, denoising
**Plain:** Shadows found by tracing lines toward the light. They touch objects correctly and get soft edges from large lights, but come out grainy and need cleaning up.
**Simple:** A lamp with a large shade casts a shadow that's crisp where a cup touches the table and softer further away.

### RTAO (ray-traced ambient occlusion)
**Meaning:** Ambient occlusion from short rays against real geometry, so it has no screen-edge or hidden-surface errors.
**Usage:** "RTAO fixed the halo behind the character that SSAO always had."
**Related:** ambient occlusion, ground-truth ambient occlusion, denoising
**Plain:** Darkening of corners and creases, computed by sending short rays against the real 3D scene, so it doesn't break at screen edges or around hidden objects.
**Simple:** The shadowy gap under a couch stays dark even when the couch's edge slides off the side of the screen.

### specular occlusion
**Meaning:** Reducing reflected environment light where nearby geometry blocks it, so cavities do not glow.
**Usage:** "Without specular occlusion the inside of the mouth reflects the sky."
**Related:** bent normal, ambient occlusion, reflection probe
**Plain:** Reflections of the surroundings are dimmed where nearby objects block them, so creases and holes don't shine unrealistically.
**Simple:** Inside a character's open mouth, the teeth and tongue stay dark instead of reflecting the bright blue sky above.

### capsule shadow
**Meaning:** A soft shadow or occlusion term computed from capsules that approximate a character's limbs, useful in indirect light where shadow maps give nothing.
**Usage:** "Capsule shadows ground the characters in the overcast scenes."
**Related:** ambient occlusion, contact shadow, blob shadow
**Plain:** A soft shadow made by approximating a character's arms, legs and body as pill shapes. It helps in soft, indirect light where regular shadows give nothing.
**Simple:** On a cloudy day, a soft dark smudge appears under a character's feet, so they look grounded instead of floating.

### ray-traced reflections
**Meaning:** Reflections found by tracing rays into the scene, including objects off screen. Rough surfaces need more rays or denoising.
**Usage:** "We trace ray-traced reflections only below 0.3 roughness and use probes above it."
**Related:** hybrid reflections, screen-space reflections, glossy reflections
**Plain:** Reflections made by tracing lines of light into the scene, so they can show objects that are off screen. Rough surfaces need more of these lines or extra cleanup.
**Simple:** A shiny car door reflects a lamppost behind the camera that isn't even visible on screen.

### planar reflections
**Meaning:** Rendering the scene again from a mirrored camera for one flat surface. The result is sharp and correct but costs close to a second scene pass.
**Usage:** "The bathroom mirror uses planar reflections at half resolution with a reduced object list."
**Related:** reflection probe, screen-space reflections, render target
**Plain:** The scene is drawn a second time from a camera mirrored across one flat surface. The reflection is sharp and correct, but nearly doubles the drawing work.
**Simple:** A bathroom mirror shows the whole room perfectly, because the game secretly draws the room again from behind the glass.

### box projection (parallax-corrected cubemap)
**Meaning:** Correcting a reflection probe lookup as if the room were a box, so reflections line up with walls and floor.
**Usage:** "Enable box projection on the hallway probe, the windows slide across the floor without it."
**Related:** reflection probe, image-based lighting, hybrid reflections
**Plain:** A stored reflection picture is adjusted as if the room were a box, so reflections line up with the actual walls and floor.
**Simple:** In a polished hallway, reflected windows slide across the floor as you walk, until the game treats the room as a box and they stay put.

### glossy reflections
**Meaning:** Blurred reflections from rough surfaces, where each pixel averages light over a cone of directions.
**Usage:** "Glossy reflections stretch vertically on wet asphalt, and a plain blur does not."
**Related:** prefiltered environment map, ray-traced reflections, GGX distribution
**Plain:** Blurry reflections on rough surfaces, where each point averages light from a spread of directions instead of just one.
**Simple:** Streetlights reflect in wet asphalt as long, soft, stretched streaks instead of sharp mirror images.

### hybrid reflections (reflection fallback chain)
**Meaning:** Using screen-space reflections first, then ray tracing or probes where screen data is missing, blended so the switch is not visible.
**Usage:** "The hybrid reflections go from SSR to ray tracing to probe, and the debug view colours each source."
**Related:** screen-space reflections, ray-traced reflections, reflection probe
**Plain:** Reflections first use what's already on screen, then switch to tracing light lines or stored pictures where screen information is missing, blended so the switch can't be seen.
**Simple:** A puddle reflects nearby buildings from the screen, and the tower behind you from a backup source, with no visible seam between them.

### SVGF (spatiotemporal variance-guided filtering)
**Meaning:** A denoiser that accumulates samples over time, estimates variance and uses it to steer an edge-aware spatial filter.
**Usage:** "SVGF cleans one sample per pixel but lags behind moving shadows."
**Related:** a-trous filter, temporal accumulation, ghosting
**Plain:** A cleanup filter for grainy images that collects samples over several frames, measures how noisy each spot is and uses that to blur carefully without crossing edges.
**Simple:** A speckled shadow looks smooth after a few frames, but when the light moves, the clean shadow trails a little behind.

### a-trous filter (edge-avoiding wavelet filter)
**Meaning:** A small blur repeated with growing gaps between samples, which covers a wide area cheaply while normals, depth and luminance stop it at edges.
**Usage:** "Five a-trous passes cover a 125-pixel footprint with a 5 by 5 kernel."
**Related:** SVGF, denoising, temporal accumulation
**Plain:** A small blur repeated several times with wider and wider gaps between the points it samples, covering a large area cheaply while stopping at object edges.
**Simple:** Like smoothing frosting with a spatula, then spreading wider strokes each time, but stopping neatly at the cake's edge.

### real-time GI (dynamic GI)
**Meaning:** Global illumination computed every frame, or updated incrementally, so indirect light reacts to moving lights, time of day and changing geometry without a bake.
**Usage:** "Real-time GI lets us drop the lightmap bake, but it costs about 3 ms on the base console."
**Related:** baked lighting / lightmaps, DDGI, SSGI, radiance cache
**Plain:** Bounced lighting computed every frame, or updated bit by bit, so it reacts to moving lights, time of day and changing scenes without a lengthy precomputation.
**Simple:** As the game's sun sets, the orange glow bouncing off a wall into the room shifts and fades in real time.

### irradiance volume (probe grid)
**Meaning:** A regular 3D grid of irradiance probes over a level; shading points interpolate the nearest probes to get diffuse indirect light for any position.
**Usage:** "Tighten the irradiance volume spacing in the corridor; the probes are straddling the wall and leaking."
**Related:** irradiance probe, light probe leak, DDGI, spherical harmonics
**Plain:** A regular 3D grid of light-measuring points over a level. Any spot blends its nearest points to get its soft bounced light.
**Simple:** Floating thermometers fill a building in a neat grid. To know a spot's warmth, blend the readings from the thermometers around it.

### hybrid GI (Lumen-style GI)
**Meaning:** A GI system that combines several tracing methods, typically screen-space traces first, then distance-field or software traces, then hardware ray tracing, falling back to a surface or radiance cache.
**Usage:** "Hybrid GI traces screen space first and only falls back to the distance fields when the ray leaves the screen."
**Related:** SSGI, radiance cache, distance field shadows, hardware ray tracing
**Plain:** A bounced-lighting system that combines several methods, starting with cheap ones using what's on screen and moving to costlier ones only when the cheap ones fail, then reading saved results.
**Simple:** Looking for lost keys: check your pockets first, then the table, and only search the whole house if those fail.

### color bleeding (colour bleeding)
**Meaning:** Indirect light picking up the colour of the surface it bounced from, so a red wall tints the floor next to it.
**Usage:** "With GI on you get the green bleed from the grass onto the white walls, which sells the scene."
**Related:** multi-bounce GI, albedo, global illumination
**Plain:** Bounced light picks up the colour of the surface it reflected from, so a red wall tints the floor next to it.
**Simple:** A white bowl sitting on green grass gets a faint green tint on its underside from light bouncing off the lawn.

### skylight occlusion (sky visibility)
**Meaning:** How much of the sky a point can see; it darkens skylight under overhangs and indoors, where a plain skylight would over-light everything.
**Usage:** "Interiors glow blue because the skylight has no occlusion; bake sky visibility or turn on distance field AO."
**Related:** skylight, bent normal, distance field AO, ambient occlusion
**Plain:** How much of the sky a point can see. It darkens sky light under overhangs and indoors, where sky light would otherwise brighten everything too much.
**Simple:** Under a deep porch the floor stays shaded, while the open lawn nearby is lit by the whole bright sky.

### HDRI (HDR environment map)
**Meaning:** A panoramic image with high dynamic range, usually captured on location, used as both the background and the light source for image-based lighting.
**Usage:** "Light the turntable with the overcast HDRI first, then check it under the noon one."
**Related:** image-based lighting, reflection probe, look development, prefiltered environment map
**Plain:** A wide panoramic photo that keeps a huge range from dark to bright, often taken on location. It serves as both the background and the light source for a scene.
**Simple:** A 3D toy car is placed inside a photo of a cloudy beach, and the photo itself lights the car realistically.

### light portal (sky portal)
**Meaning:** An invisible area placed in a window or doorway that tells the renderer where sky light enters an interior, so samples aim through openings instead of at walls.
**Usage:** "Add light portals to the windows; the interior bake is noisy because most rays never find the sky."
**Related:** skylight, importance sampling, path tracing, next-event estimation
**Plain:** An invisible shape placed in a window or doorway that tells the renderer where sky light comes into a room, so it aims at the openings instead of at walls.
**Simple:** Like putting a sign on a window saying 'daylight comes in here', so the game checks that window first when lighting the room.

### many-light sampling (many-lights problem)
**Meaning:** Choosing which of hundreds or thousands of lights to sample per pixel, usually from a light BVH or a weighted list, because evaluating every light is too expensive.
**Usage:** "The night market has 900 lights, so we sample a few per pixel from the light BVH instead of looping all of them."
**Related:** ReSTIR, next-event estimation, tiled/clustered rendering, stochastic lighting
**Plain:** With hundreds or thousands of lights, the renderer picks just a few to check for each pixel, using an organised list that favours important lights, because checking every light costs too much.
**Simple:** A night market with hundreds of lanterns: each spot only checks the few lanterns that matter most, not all of them.

### stochastic lighting (MegaLights-style direct lighting)
**Meaning:** Direct lighting that traces a fixed small number of shadow rays per pixel to randomly chosen lights and denoises the result, so cost stays flat as the light count grows.
**Usage:** "With stochastic lighting every lamp can cast a real area shadow; the cost no longer scales with the light count."
**Related:** many-light sampling, ReSTIR, ray-traced shadows, real-time denoiser
**Plain:** Each pixel checks a fixed small number of randomly chosen lights for shadows and then the image is cleaned up, so the cost stays the same however many lights there are.
**Simple:** A street with ten lamps or a thousand lamps takes the same effort to light, and every lamp still casts soft shadows.

### RTGI (ray-traced global illumination)
**Meaning:** Indirect diffuse lighting computed by tracing hardware rays from visible surfaces, usually at low sample counts with a cache and a denoiser.
**Usage:** "RTGI fixes the light leaking under the doors that SSGI could never see."
**Related:** DDGI, radiance cache, real-time denoiser, hardware ray tracing
**Plain:** Soft bounced light computed by tracing lines with dedicated graphics hardware from visible surfaces, usually with few samples, a saved record of light and a cleanup filter.
**Simple:** Light no longer seeps under a closed door into a dark room, because the game checks where light really travels.

### RT translucency (ray-traced refraction)
**Meaning:** Glass and other transparent surfaces rendered by tracing refracted and reflected rays, giving correct see-through distortion and multiple layers.
**Usage:** "RT translucency shows the bottles behind the bar through the glass; the raster path only blurs the scene colour."
**Related:** refraction, order-independent transparency, transmission, ray-traced reflections
**Plain:** Glass and other see-through materials drawn by tracing bent and reflected light lines, giving correct distortion and several layers visible through each other.
**Simple:** Through a wine glass on the bar, you can see the bottles behind it, bent and warped just like real glass.

### hardware ray tracing (HWRT)
**Meaning:** Ray tracing that uses dedicated GPU units for BVH traversal and triangle tests; software ray tracing does the same work in compute shaders against simpler proxies such as distance fields.
**Usage:** "Hardware RT gives us exact shadows from skinned meshes; the software path only sees the distance-field proxy."
**Related:** acceleration structure, ray-query / ray-tracing core, hybrid GI, RTGI
**Plain:** Ray tracing that uses special graphics chip parts to search the scene and test triangles quickly. Software ray tracing does similar work on regular processing units against simpler stand-in shapes.
**Simple:** A dedicated calculator solves sums instantly, while doing them by hand works too but uses rough rounded numbers.

### real-time denoiser (NRD-style denoising)
**Meaning:** A spatiotemporal filter tuned for a specific ray-traced signal (diffuse, specular, shadow) that turns one or two noisy samples per pixel into a stable image using normals, depth, roughness and history.
**Usage:** "Feed the specular denoiser hit distance as well; without it the reflections smear on rough metal."
**Related:** SVGF, a-trous filter, DLSS Ray Reconstruction, temporal reprojection
**Plain:** A filter tuned to one kind of traced light, such as shadows or reflections, that turns a few noisy samples per pixel into a stable image, using surface details and earlier frames.
**Simple:** A grainy, speckled reflection on a metal floor becomes smooth and steady after the filter compares it with recent frames.

### Hi-Z SSR (hierarchical-Z ray marching)
**Meaning:** Screen-space reflections that march rays through the depth pyramid, skipping large empty regions at coarse mips and refining near hits, which makes long rays cheap.
**Usage:** "Switching to Hi-Z tracing cut SSR from 1.2 ms to 0.4 ms and fixed the missed thin-pole hits."
**Related:** hierarchical-Z (HZB), post-process screen-space reflections, stochastic SSR
**Plain:** Screen reflections that step through a set of shrunken depth images, jumping over large empty areas quickly and taking smaller steps near a hit, which makes long searches cheap.
**Simple:** Finding a word in a dictionary: flip big chunks of pages first, then go page by page once you're close.

### stochastic SSR
**Meaning:** Screen-space reflections that sample ray directions from the surface BRDF, so roughness produces correctly blurred reflections after temporal and spatial filtering.
**Usage:** "Stochastic SSR gives us proper glossy streaks on the wet asphalt instead of a mirror that we blur."
**Related:** Hi-Z SSR, glossy reflections, importance sampling, real-time denoiser
**Plain:** Screen reflections that send lines in random directions chosen by how the surface scatters light, so rough surfaces give correctly blurred reflections after filtering.
**Simple:** Wet asphalt shows long soft streaks of a neon sign, matching the road's roughness, instead of a sharp mirror image smudged afterward.

### shader execution reordering (SER)
**Meaning:** A GPU ray tracing feature that lets shaders regroup threads by hit material or a coherence hint before running hit shading, reducing divergence. Available via vendor extensions and DirectX Raytracing 1.2, it can significantly speed up path tracing.
**Usage:** "Reorder by material ID before shading; SER cut our path tracing pass by a third."
**Related:** ray tracing, path tracing, warp divergence, any-hit shader
**Plain:** A graphics card feature that sorts similar light-simulation work together before doing it, so the work runs faster.
**Simple:** Like sorting a pile of letters by street before delivering them.

### opacity micromaps (OMM)
**Meaning:** A ray tracing feature that stores per-triangle maps of opaque, transparent or unknown micro-regions derived from alpha textures, so hardware can skip any-hit shader calls for most rays through foliage and fences. Part of DirectX Raytracing 1.2.
**Usage:** "Baking opacity micromaps for the trees removed most of the any-hit calls."
**Related:** alpha testing (cutout), any-hit shader, ray tracing, BVH
**Plain:** A graphics feature that marks which parts of see-through surfaces like leaves are solid, so the computer doesn't have to check each time.
**Simple:** Like a stencil showing where the holes in a fence are, so you don't feel each plank.

### radiance cascades
**Meaning:** A real-time global illumination technique that stores light in a hierarchy of probe cascades: near-field cascades have many probes with few directions, far ones fewer probes with more directions and longer rays. Merging them gives noise-free GI.
**Usage:** "Radiance cascades gave our 2D game soft bounced light without any denoiser."
**Related:** global illumination, light probes, DDGI (dynamic diffuse global illumination), spherical harmonics
**Plain:** A way of simulating light bouncing around a scene in real time, mixing detailed nearby light with rougher faraway light so it looks smooth.
**Simple:** Like seeing nearby details sharply but distant hills only as broad shapes, then combining both views.

### light propagation volumes (LPV)
**Meaning:** An early real-time global illumination technique that injects light from reflective shadow maps into a 3D grid of spherical harmonic cells, then iteratively spreads it to neighbours to approximate one diffuse bounce.
**Usage:** "LPV leaks light through thin walls; we'll replace it with probe-based GI."
**Related:** global illumination, spherical harmonics, reflective shadow maps, DDGI (dynamic diffuse global illumination)
**Plain:** An older way for games to fake light bouncing around a room by spreading light step by step through a 3D grid.
**Simple:** Like dye spreading through water from cell to cell in an ice cube tray.

### rendering equation
**Meaning:** The formula stating that light leaving a surface point equals the light it emits plus all incoming light from every direction, weighted by how the material reflects it and by the angle. Renderers approximate it in different ways.
**Usage:** "Path tracing is basically estimating the rendering equation with random rays."
**Related:** BRDF, path tracing, global illumination, Monte Carlo rendering (random light sampling)
**Plain:** The basic math rule for how bright a point on an object should look, adding up all the light that reaches and leaves it.
**Simple:** A white wall's brightness is its own glow plus light from the window, the lamp and the red rug, all added together.

### Monte Carlo rendering (random light sampling)
**Meaning:** Estimating the light at each pixel by following many randomly chosen light paths and averaging the results. The estimate gets closer to the right answer with more samples, and with too few it looks grainy.
**Usage:** "It's Monte Carlo, so to halve the noise you need about four times the samples."
**Related:** path tracing, importance sampling, noise in ray tracing (samples per pixel, spp), denoising
**Plain:** The computer can't follow all light, so it tries many random rays and takes the average.
**Simple:** To guess the average height in a crowd, you measure random people. The more you measure, the better the guess.

### importance sampling
**Meaning:** Choosing random ray directions more often where the light or the material contributes most, such as toward bright lamps or along a glossy reflection, and weighting each result so the average stays correct. It reduces noise for the same number of rays.
**Usage:** "Importance sample the sun, random directions almost never hit it."
**Related:** Monte Carlo rendering (random light sampling), BRDF, noise in ray tracing (samples per pixel, spp), path tracing
**Plain:** The renderer spends more of its rays where they matter, which gives a cleaner picture with the same effort.
**Simple:** Searching for lost keys, you check the table and coat pockets more often than the ceiling.

### noise in ray tracing (samples per pixel, spp)
**Meaning:** Grain in a ray-traced image caused by estimating each pixel from only a few random light paths. It falls as samples per pixel rise, and real-time games rely on denoisers and reuse over frames because they can afford very few.
**Usage:** "At one spp the shadows are pure static, the denoiser has to do the heavy lifting."
**Related:** denoising, Monte Carlo rendering (random light sampling), importance sampling, temporal accumulation
**Plain:** A speckled, grainy picture because the computer tried too few light rays per dot on screen.
**Simple:** A photo taken in a dim room looks grainy because too little light information was collected.

### ray bounce count (max bounces)
**Meaning:** The limit on how many times a traced ray may reflect or scatter before the renderer stops following it. More bounces add indirect light and correct glass and mirrors, at higher cost, with smaller visible gains after a few.
**Usage:** "The inside of the lamp shade is black, raise the max bounces."
**Related:** path tracing, global illumination, Russian roulette, noise in ray tracing (samples per pixel, spp)
**Plain:** How many times the computer lets light jump from surface to surface before giving up.
**Simple:** Two facing mirrors show reflections within reflections. The limit says how deep into that tunnel to look.

### any-hit shader
**Meaning:** A ray tracing shader that runs for candidate intersections with non-opaque geometry and can reject them, for example where a leaf texture is transparent. It can run many times per ray, so marking geometry opaque where possible saves time.
**Usage:** "The foliage is killing ray performance, the any-hit shader runs on every leaf card."
**Related:** closest-hit shader, ray tracing pipeline, alpha testing, shader
**Plain:** A small program that decides whether a light ray really hit something or passed through a see-through part.
**Simple:** A ball thrown at a chain link fence: you check whether it hit wire or flew through a gap.

### real-time reflections (choosing a reflection method)
**Meaning:** Picking how shiny surfaces mirror the scene: reflection probes are cheap but approximate, screen-space reflections only show what is on screen, planar reflections suit flat water or mirrors, and ray tracing is the most complete and costly.
**Usage:** "Use probes as the fallback and add screen-space reflections on the wet floor."
**Related:** reflection probe, screen space reflections (SSR), planar reflection, ray tracing
**Plain:** There are several tricks for making mirrors and wet floors in games, each trading accuracy for speed.
**Simple:** A painted backdrop in a mirror is cheap. A real mirror shows everything but, in a game, costs far more work.

### cubemap (environment cubemap)
**Meaning:** Six square images arranged as the faces of a cube, showing the surroundings in every direction from one point. Shaders look them up by direction for skies, reflections and ambient light.
**Usage:** "Capture a new cubemap for this room, the helmet still reflects the sky."
**Related:** skybox, reflection probe, image-based lighting, equirectangular texture
**Plain:** A set of six pictures that surround a point like the inside of a box, used for skies and reflections.
**Simple:** Stand inside a box whose walls, floor and ceiling are painted with the view. Look any way and you see scenery.

### Ray Tracing in One Weekend
**Meaning:** A free online book series that walks beginners through writing a small path tracer, usually in C++, starting from writing an image file and adding spheres, materials and a camera. Graphics programmers often use it as a first project.
**Usage:** "I followed Ray Tracing in One Weekend and finally understood why the image is noisy."
**Related:** path tracing, ray tracing, Monte Carlo rendering (random light sampling), C++
**Plain:** A popular beginner book that teaches you to write a program that draws pictures by following light rays.
**Simple:** Like a guided woodworking project: by the last page you have built a small working thing yourself.
