### thin-film interference (iridescence)
**Meaning:** Colour shifts with viewing angle caused by light reflecting from both sides of a very thin layer, as in soap bubbles and oil.
**Usage:** "Add thin-film interference to the visor coating, around 400 nm thick."
**Related:** clearcoat layer, Fresnel, anisotropy

### detail map
**Meaning:** A small tiling texture blended over the base at close range to add fine grain the main texture cannot hold.
**Usage:** "The detail map fades out at four metres, so it costs nothing in wide shots."
**Related:** texel density, normal mapping, texture bombing

### texture bombing (anti-tiling, stochastic texturing)
**Meaning:** Hiding visible repetition by placing, rotating or blending random patches of the same texture.
**Usage:** "Texture bombing on the grass hid the grid you could see from the tower."
**Related:** triplanar mapping, detail map, value noise / Perlin / simplex / Worley noise

### weathering mask (wear mask)
**Meaning:** A mask that places rust, dirt, scratches or fading where use and weather would cause them, often from curvature, occlusion and height.
**Usage:** "The weathering mask darkens below the bolts because that is where water runs."
**Related:** edge wear, material layering, ambient occlusion

### surface wetness (puddles)
**Meaning:** Changing a material when wet: darker base colour, lower roughness, flatter normals and standing water in low areas.
**Usage:** "Wetness follows the rain intensity, and puddles fill from the height map."
**Related:** shoreline wetness, rain effects, material layering

### snow and dust accumulation
**Meaning:** Covering upward-facing and sheltered surfaces with a layer that grows over time and reacts to contact.
**Usage:** "Snow accumulation uses world-space normals plus an occlusion map, so nothing lies under the roof."
**Related:** material layering, surface wetness, displacement mapping

### photogrammetry (scanned assets)
**Meaning:** Reconstructing geometry and textures from many photographs of a real object. Scans need cleanup and removal of baked-in light.
**Usage:** "The photogrammetry rock still has sun in its albedo, so delight it first."
**Related:** texel density, PBR, retopology

### material layering (layered materials)
**Meaning:** Building a surface from stacked materials with masks, such as metal, paint, scratches and dust, instead of one flattened texture set.
**Usage:** "With material layering we change the paint colour and keep every scratch."
**Related:** weathering mask, clearcoat layer, material graph

### atmospheric scattering (physically based sky)
**Meaning:** Computing sky colour from how air molecules and particles scatter sunlight, which gives correct blue skies, sunsets and haze from one model.
**Usage:** "Atmospheric scattering drives the sky, the ambient light and the haze, so sunset stays consistent."
**Related:** aerial perspective, scattering phase function, physical sun and sky intensity

### aerial perspective
**Meaning:** Distant objects losing contrast and shifting toward the sky colour because of the air in between.
**Usage:** "Without aerial perspective the mountain looks like a small rock nearby."
**Related:** atmospheric scattering, volumetric fog, readability

### froxel (frustum voxel)
**Meaning:** A cell of a 3D grid aligned to the camera frustum, used to store fog density and light for volumetric effects or light lists.
**Usage:** "The fog uses a 160 by 90 by 64 froxel grid with temporal reprojection."
**Related:** volumetric fog, participating media, tiled/clustered rendering

### volumetric clouds
**Meaning:** Clouds rendered by marching rays through a 3D density field and estimating how light scatters inside.
**Usage:** "Volumetric clouds run at quarter resolution and are rebuilt over 16 frames."
**Related:** participating media, atmospheric scattering, temporal accumulation

### rain effects (rain streaks, splashes)
**Meaning:** Rain shown as a set of linked parts: streaks near the camera, splashes on surfaces, ripples, wetness, sound and reduced visibility.
**Usage:** "The rain looked pasted on until splashes respected roofs through a top-down depth map."
**Related:** surface wetness, volumetric fog, ambience bed

### FFT ocean (spectral ocean)
**Meaning:** An ocean surface made by summing many waves from a statistical wind spectrum with an inverse Fourier transform each frame.
**Usage:** "We blend three FFT ocean cascades so the tiling is not visible from the cliff."
**Related:** whitecaps, displacement mapping, buoyancy

### whitecaps (foam)
**Meaning:** White water where waves fold over, break or hit objects, usually triggered where the surface compresses and faded over time.
**Usage:** "Whitecaps spawn where the wave Jacobian goes negative and decay over three seconds."
**Related:** FFT ocean, shoreline wetness, decals

### shoreline wetness
**Meaning:** The dark, glossy band that waves leave on sand or rock and that dries over time.
**Usage:** "The shoreline wetness stores the highest recent wave and dries in about 20 seconds."
**Related:** surface wetness, whitecaps, terrain blending

### underwater absorption (water extinction)
**Meaning:** Light losing intensity and colour with distance through water. Red disappears first, which sets how deep water looks.
**Usage:** "Underwater absorption is per metre and per channel, so shallow water stays clear."
**Related:** participating media, refraction, caustics

### refraction
**Meaning:** Light bending when it passes between materials with different density, seen as distortion through glass, water or heat.
**Usage:** "Screen-space refraction cannot show objects behind the camera, so glass balls need a probe."
**Related:** caustics, underwater absorption, Fresnel

### virtualized geometry
**Meaning:** Splitting meshes into small clusters with several detail levels, streaming and drawing only the clusters the current view can resolve.
**Usage:** "With virtualized geometry we import the film asset directly, but foliage still needs care."
**Related:** meshlet, mesh shader, GPU-driven rendering

### meshlet (mesh cluster)
**Meaning:** A small group of connected triangles, often up to 64 vertices and about 124 triangles, that can be culled and drawn as a unit.
**Usage:** "Cone culling per meshlet removed a third of the triangles before rasterisation."
**Related:** mesh shader, virtualized geometry, culling

### alpha testing (cutout)
**Meaning:** Discarding pixels below an opacity threshold, so leaves and fences work with the depth buffer but get hard edges.
**Usage:** "The alpha testing threshold makes the trees thinner at distance, so we rescale coverage per mip."
**Related:** alpha-to-coverage, blending / alpha blending, overdraw

### order-independent transparency (OIT)
**Meaning:** Drawing overlapping transparent surfaces correctly without sorting them, by storing or approximating several layers per pixel.
**Usage:** "Smoke through the car window only sorts correctly with order-independent transparency."
**Related:** blending / alpha blending, overdraw, depth buffer

### strand hair (groom)
**Meaning:** Hair or fur drawn as individual curves with its own shading and simulation instead of textured cards.
**Usage:** "Strand hair is for the hero characters, and crowds use cards."
**Related:** hair shading, cloth / soft body, alpha-to-coverage

### silhouette detail
**Meaning:** Geometry that changes an object's outline, which the eye notices sooner than surface detail.
**Usage:** "Spend triangles on silhouette detail, the normal map handles the rest."
**Related:** readability, bevelled edges, LOD

### bevelled edges
**Meaning:** Small rounded or chamfered edges that catch a highlight, since perfectly sharp edges do not exist on real objects.
**Usage:** "Two-millimetre bevelled edges made the crate look real without a new texture."
**Related:** edge wear, silhouette detail, normal mapping

### edge wear
**Meaning:** Paint loss, scratches or polish on exposed edges where objects get touched or bumped.
**Usage:** "The edge wear is even on every side, which looks generated, so mask it by use."
**Related:** weathering mask, bevelled edges, material layering

### foliage translucency
**Meaning:** Light passing through leaves so they glow when backlit, approximated with a thickness map and a second diffuse term.
**Usage:** "Foliage translucency is what sells the forest at low sun."
**Related:** translucent shading and thickness, subsurface scattering, wind animation

### wind animation
**Meaning:** Layered plant motion: slow trunk sway, branch movement with phase offsets and fast leaf flutter, all driven by one wind field.
**Usage:** "The wind animation reads the same gust map as the cloth, so everything bends together."
**Related:** foliage translucency, grass blades, procedural animation

### grass blades
**Meaning:** Grass drawn as individual blades, normally generated on the GPU with clumping, wind and distance thinning.
**Usage:** "Grass blades get wider as they get sparser, so density looks constant."
**Related:** wind animation, procedural scattering, GPU instancing

### procedural scattering
**Meaning:** Placing many objects by rules such as slope, height, spacing and noise instead of by hand, with room for manual overrides.
**Usage:** "Procedural scattering puts ferns in shade near water, and artists can still paint exceptions."
**Related:** biome rules, leaf litter, procedural placement tools

### biome rules (ecotope)
**Meaning:** The conditions, such as temperature, moisture, slope and soil, that decide which plants, animals and materials appear where and how areas blend.
**Usage:** "The biome rules had no transition, so desert met forest in one step."
**Related:** procedural scattering, hydrology, systemic design

### L-system (Lindenmayer system)
**Meaning:** A grammar that rewrites symbols step by step and draws the result as branches, good for regular, self-similar plants.
**Usage:** "The fern is an L-system with five iterations and a bit of random angle."
**Related:** space colonization, procedural scattering, fractal brownian motion

### space colonization (branch growth algorithm)
**Meaning:** Growing branches toward scattered attraction points and removing points once reached, which gives natural crowns that avoid each other.
**Usage:** "Space colonization lets the tree grow around the building instead of through it."
**Related:** L-system, procedural scattering, biome rules

### leaf litter
**Meaning:** Fallen leaves, twigs and debris on the ground that tie plants to the terrain and respond to wind and wetness.
**Usage:** "Leaf litter collects against walls, so we scatter it from a wind shadow mask."
**Related:** procedural scattering, terrain blending, decals

### terrain blending
**Meaning:** Mixing terrain material, normals and height into the base of objects so rocks and roads do not look placed on top.
**Usage:** "Terrain blending over 30 cm removed the hard line around every rock."
**Related:** material layering, decals, displacement mapping

### hydraulic erosion (erosion simulation)
**Meaning:** Simulating water that carries and drops sediment over a height field, which carves valleys and builds fans.
**Usage:** "Two hundred thousand droplets of hydraulic erosion made the noise look like real mountains."
**Related:** hydrology network, biome rules, fractal brownian motion

### hydrology network (river network)
**Meaning:** Deriving rivers, lakes and drainage from terrain so water always flows downhill, joins and ends somewhere plausible.
**Usage:** "The hydrology network showed two rivers crossing, which cannot happen."
**Related:** hydraulic erosion, biome rules, shoreline wetness

### albedo (base color)
**Meaning:** The surface's own colour with no lighting, shadow or highlight baked in; in the metal/roughness workflow it also holds the reflectance colour of metals.
**Usage:** "The albedo has AO painted into it, so the crevices go black twice; strip the shading out."
**Related:** metalness / roughness workflow, PBR, color bleeding

### roughness map
**Meaning:** A greyscale texture giving per-pixel microsurface roughness, from 0 for a mirror to 1 for fully matte; it is usually what makes a material read as real.
**Usage:** "Most of the realism comes from the roughness map; break up the floor with smudges and wear."
**Related:** metalness / roughness workflow, GGX distribution, specular highlight

### height map
**Meaning:** A greyscale texture storing surface height, used to drive parallax, displacement, height blending and normal map generation, and as the base data for terrain.
**Usage:** "Export a height map with the bricks so the puddles can fill the mortar lines."
**Related:** parallax occlusion mapping, displacement mapping, height-based blending, terrain sculpting

### micro-displacement (adaptive displacement)
**Meaning:** Displacement applied to geometry subdivided down to about one triangle per pixel, giving real silhouettes and self-shadowing from a height map instead of faked parallax.
**Usage:** "With micro-displacement the cobbles actually stick out of the road edge, so we can drop the POM."
**Related:** displacement mapping, tessellation control / evaluation, virtualized geometry

### height-based blending (height blend)
**Meaning:** Blending two materials using their height maps so the transition follows the surface, such as sand filling the gaps between stones before covering their tops.
**Usage:** "Use a height blend on the path; a linear fade makes the dirt look like a transparent overlay."
**Related:** material layering, vertex paint, terrain blending, height map

### two-sided foliage shading
**Meaning:** A shading model for thin leaves and grass that lets light pass through to the back face with a tint, so foliage glows when backlit.
**Usage:** "Switch the leaves to two-sided foliage; with standard shading the canopy goes dark against the sun."
**Related:** foliage translucency, translucent shading and thickness, wrap lighting

### transmission (thin-surface transmission)
**Meaning:** Light passing through a surface rather than reflecting, as in glass, thin fabric or paper; it can be refractive and clear or diffuse and blurry.
**Usage:** "The curtain needs diffuse transmission so the window light shows through it."
**Related:** refraction, RT translucency, two-sided foliage shading

### deferred decals
**Meaning:** Decals rendered as boxes that project into the G-buffer and overwrite selected channels, such as colour, normal or roughness, before lighting runs.
**Usage:** "Make the blood a deferred decal that only writes albedo and roughness so the surface normals stay."
**Related:** decals, mesh decals, deferred rendering

### mesh decals
**Meaning:** Decals modelled as thin geometry floating just off a surface, used for panel lines, trims and details that need to follow the shape exactly.
**Usage:** "Use mesh decals for the hull panel lines; projected decals stretch on the curved nose."
**Related:** deferred decals, trim sheet, z-fighting

### grime mask (dirt mask)
**Meaning:** A mask, usually generated from AO, cavity and a world-up direction, that places dirt where it naturally collects: in creases, corners and under ledges.
**Usage:** "Drive the grime from the cavity map so the dirt collects in the seams, not across flat panels."
**Related:** weathering mask, curvature map, ambient occlusion

### moss and age layers
**Meaning:** Material layers that add growth and age, such as moss, lichen or stains, placed by world-up direction, height or moisture so they land where nature would put them.
**Usage:** "Moss on the north-facing tops only; it's on the undersides now because the mask uses the local normal."
**Related:** material layering, weathering mask, height-based blending

### sky dome (skybox)
**Meaning:** A large sphere, dome or cube around the scene that shows the sky, either as a painted texture or as a physically computed sky.
**Usage:** "The sky dome clips at the far plane on the mountain; scale it or render it at infinite depth."
**Related:** atmospheric scattering, night sky, HDRI

### night sky (star field)
**Meaning:** Rendering of stars, moon and the Milky Way, sometimes from a star catalogue, with brightness that has to survive tone mapping and exposure at night.
**Usage:** "Stars vanish when auto exposure adapts to the torch; give the star field a fixed exposure offset."
**Related:** sky dome, moonlight, time-of-day lighting

### moonlight (night lighting)
**Meaning:** Night lighting from the moon as a dim, slightly blue directional light, usually exaggerated in brightness so the player can still see.
**Usage:** "Real moonlight is far too dark to play in; we cheat it up and push it blue so it still reads as night."
**Related:** directional light, time-of-day lighting, colour temperature

### weather system
**Meaning:** A system that drives rain, snow, wind, cloud cover, fog and wetness from shared weather states and blends between them over time.
**Usage:** "When the weather system goes to storm it raises wetness, wind strength and cloud cover together."
**Related:** wind system, rain effects, surface wetness, volumetric clouds

### wind system (global wind field)
**Meaning:** One shared wind direction, strength and gust pattern that foliage, cloth, particles, clouds and audio all read, so everything moves together.
**Usage:** "The flags blow east and the trees west; both need to read the global wind field."
**Related:** wind animation, weather system, cloud shadows

### atmospheric haze (dust, mist)
**Meaning:** Low, diffuse scattering from dust, smoke or moisture that softens distance and adds depth, often coloured warmer or dirtier than clean aerial perspective.
**Usage:** "Add warm dust haze to the canyon; the clean blue fog makes it look like an alpine lake."
**Related:** aerial perspective, exponential height fog, volumetric fog

### heat shimmer (heat haze)
**Meaning:** A screen-space distortion that wobbles the image above hot surfaces, fires and exhausts, faking the refraction of rising hot air.
**Usage:** "Put heat shimmer over the engine exhaust, but fade it out with distance or the horizon swims."
**Related:** refraction, post-process material overlay, screen-space effects

### Gerstner waves (trochoidal waves)
**Meaning:** Waves that move vertices in circles as well as up and down, giving sharp crests and flat troughs; a few summed together make a cheap, controllable ocean.
**Usage:** "Four Gerstner waves are enough for the harbour; the FFT ocean is only for open sea."
**Related:** FFT ocean, shoreline waves, whitecaps

### flow map
**Meaning:** A texture whose colour channels store 2D direction vectors, used to scroll water, lava or cloud textures along a painted flow, with two phases cross-faded to hide resets.
**Usage:** "Paint a flow map around the rocks so the river bends past them instead of scrolling straight through."
**Related:** refraction, whitecaps, hydrology network

### shoreline waves (breaking waves)
**Meaning:** Waves that steepen, break and wash up as they reach shallow water, driven by water depth or a distance field to the coast.
**Usage:** "Drive the shoreline waves from the depth field so they break on the sandbar, not in the open sea."
**Related:** Gerstner waves, shoreline wetness, whitecaps

### ripples (dynamic water ripples)
**Meaning:** Small rings and wakes on a water surface from rain, characters or objects, usually simulated in a local height texture that follows the camera.
**Usage:** "Feed footsteps into the ripple sim so wading leaves rings behind the player."
**Related:** flow map, rain effects, grass interaction

### pivot painter (per-element pivot baking)
**Meaning:** Baking each branch's or leaf's pivot point and direction into vertex data or textures so a shader can rotate parts of a tree on their own for wind.
**Usage:** "Bake pivots for the branches; with vertex-colour wind alone the whole canopy bends like jelly."
**Related:** wind animation, vertex paint, wind system

### grass interaction (grass trampling)
**Meaning:** Grass and foliage bending away from characters, vehicles or explosions, usually from a render target of nearby interactors that the foliage shader reads.
**Usage:** "The grass ignores the horse; add it to the interaction render target."
**Related:** grass blades, wind animation, ripples

### dithered LOD transition (LOD crossfade)
**Meaning:** Fading between two LODs over a few frames with a dither or screen-door pattern, drawing both briefly so the swap doesn't pop.
**Usage:** "Use the dithered crossfade on trees; TAA smooths the dither and the pop is gone."
**Related:** LOD popping, alpha testing, TAA
