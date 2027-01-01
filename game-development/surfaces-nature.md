### thin-film interference (iridescence)
**Meaning:** Colour shifts with viewing angle caused by light reflecting from both sides of a very thin layer, as in soap bubbles and oil.
**Usage:** "Add thin-film interference to the visor coating, around 400 nm thick."
**Related:** clearcoat layer, Fresnel, anisotropy
**Plain:** Colours that change as you shift your viewing angle. Light bounces off both the top and bottom of a very thin layer, and the two reflections mix.
**Simple:** Tilt a soap bubble and its swirls slide from pink to green to blue.

### detail map
**Meaning:** A small tiling texture blended over the base at close range to add fine grain the main texture cannot hold.
**Usage:** "The detail map fades out at four metres, so it costs nothing in wide shots."
**Related:** texel density, normal mapping, texture bombing
**Plain:** A small, repeating texture laid over the main surface picture up close, adding fine grain that the main picture is too coarse to show.
**Simple:** From far away a stone wall looks smooth. Walk right up and tiny cracks and sand grains appear on its surface.

### texture bombing (anti-tiling, stochastic texturing)
**Meaning:** Hiding visible repetition by placing, rotating or blending random patches of the same texture.
**Usage:** "Texture bombing on the grass hid the grid you could see from the tower."
**Related:** triplanar mapping, detail map, value noise / Perlin / simplex / Worley noise
**Plain:** Hiding obvious repeating patterns by scattering randomly placed, rotated or blended patches of the same texture across a surface.
**Simple:** From a tower, a grass field showed the same tuft in neat rows. Shuffling and turning patches made it look like one natural meadow.

### weathering mask (wear mask)
**Meaning:** A mask that places rust, dirt, scratches or fading where use and weather would cause them, often from curvature, occlusion and height.
**Usage:** "The weathering mask darkens below the bolts because that is where water runs."
**Related:** edge wear, material layering, ambient occlusion
**Plain:** A map that decides where rust, dirt, scratches or fading go, usually based on edges, hidden corners and height, so damage lands where real use and weather would put it.
**Simple:** An old bike shows rust only around the bolts and chain, where rain sits, while the top of the frame stays painted.

### surface wetness (puddles)
**Meaning:** Changing a material when wet: darker base colour, lower roughness, flatter normals and standing water in low areas.
**Usage:** "Wetness follows the rain intensity, and puddles fill from the height map."
**Related:** shoreline wetness, rain effects, material layering
**Plain:** Changing a surface to look wet: darker colour, shinier finish, smoother bumps, and water pooling in the low spots.
**Simple:** After a game rainstorm, the road turns darker and glossy, and puddles collect in the dips.

### snow and dust accumulation
**Meaning:** Covering upward-facing and sheltered surfaces with a layer that grows over time and reacts to contact.
**Usage:** "Snow accumulation uses world-space normals plus an occlusion map, so nothing lies under the roof."
**Related:** material layering, surface wetness, displacement mapping
**Plain:** Adding a layer, like snow or dust, onto surfaces that face up or are sheltered. The layer grows over time and reacts when things touch it.
**Simple:** Snow slowly piles on top of a fence and a car roof, but stays off the ground under a porch. Footsteps leave marks in it.

### photogrammetry (scanned assets)
**Meaning:** Reconstructing geometry and textures from many photographs of a real object. Scans need cleanup and removal of baked-in light.
**Usage:** "The photogrammetry rock still has sun in its albedo, so delight it first."
**Related:** texel density, PBR, retopology
**Plain:** Building a 3D model and its colours from many photos of a real object. The result needs cleanup, including removing the light and shadows captured in the photos.
**Simple:** You walk around a mossy rock snapping fifty photos. Software turns them into a 3D rock, but the sunny side looks painted bright.

### material layering (layered materials)
**Meaning:** Building a surface from stacked materials with masks, such as metal, paint, scratches and dust, instead of one flattened texture set.
**Usage:** "With material layering we change the paint colour and keep every scratch."
**Related:** weathering mask, clearcoat layer, material graph
**Plain:** Making a surface out of stacked material layers, such as metal, paint, scratches and dust, each placed with its own mask, instead of one merged picture.
**Simple:** A game car has metal, red paint, scratches and dust as separate layers. Change the paint to blue and every scratch stays put.

### atmospheric scattering (physically based sky)
**Meaning:** Computing sky colour from how air molecules and particles scatter sunlight, which gives correct blue skies, sunsets and haze from one model.
**Usage:** "Atmospheric scattering drives the sky, the ambient light and the haze, so sunset stays consistent."
**Related:** aerial perspective, scattering phase function, physical sun and sky intensity
**Plain:** A game calculates sky colors by simulating how molecules and tiny particles in the air redirect different colors of sunlight.
**Simple:** You lower the sun in a game. Its light travels through more air, scattering more blue light away and leaving a redder sunset.

### aerial perspective
**Meaning:** Distant objects losing contrast and shifting toward the sky colour because of the air in between.
**Usage:** "Without aerial perspective the mountain looks like a small rock nearby."
**Related:** atmospheric scattering, volumetric fog, readability
**Plain:** Far-away things lose contrast and take on the sky's colour because of the air between you and them.
**Simple:** Mountains on the horizon look pale blue and faded, while the hill nearby looks dark green and sharp.

### froxel (frustum voxel)
**Meaning:** A cell of a 3D grid aligned to the camera frustum, used to store fog density and light for volumetric effects or light lists.
**Usage:** "The fog uses a 160 by 90 by 64 froxel grid with temporal reprojection."
**Related:** volumetric fog, participating media, tiled/clustered rendering
**Plain:** One small box in a 3D grid that stretches out from the camera in the shape of its view. Each box stores fog thickness and light for misty effects.
**Simple:** Picture stacking tiny boxes in a cone in front of your eyes, each holding how foggy and bright its bit of air is.

### volumetric clouds
**Meaning:** Clouds rendered by marching rays through a 3D density field and estimating how light scatters inside.
**Usage:** "Volumetric clouds run at quarter resolution and are rebuilt over 16 frames."
**Related:** participating media, atmospheric scattering, temporal accumulation
**Plain:** Clouds drawn by stepping along view lines through a 3D map of cloud thickness and estimating how light bounces around inside.
**Simple:** In a flight game you fly into a cloud. It has real depth, thinning wisps, and sunlit edges on its fluffy bulges.

### rain effects (rain streaks, splashes)
**Meaning:** Rain shown as a set of linked parts: streaks near the camera, splashes on surfaces, ripples, wetness, sound and reduced visibility.
**Usage:** "The rain looked pasted on until splashes respected roofs through a top-down depth map."
**Related:** surface wetness, volumetric fog, ambience bed
**Plain:** Rain made from many connected parts: streaks near the camera, splashes on surfaces, ripples in puddles, wet surfaces, sound and reduced visibility.
**Simple:** In a game storm, drops streak past, splash on the street, ring the puddles, and the far buildings fade behind grey rain.

### FFT ocean (spectral ocean)
**Meaning:** An ocean surface made by summing many waves from a statistical wind spectrum with an inverse Fourier transform each frame.
**Usage:** "We blend three FFT ocean cascades so the tiling is not visible from the cliff."
**Related:** whitecaps, displacement mapping, buoyancy
**Plain:** An ocean surface built by adding up many waves whose sizes follow a statistical pattern for a given wind, combined using a fast math trick (Fourier transform) every frame.
**Simple:** A sailing game's sea shows big swells with smaller waves riding on them, all shifting naturally, like a windy day at the beach.

### whitecaps (foam)
**Meaning:** White water where waves fold over, break or hit objects, usually triggered where the surface compresses and faded over time.
**Usage:** "Whitecaps spawn where the wave Jacobian goes negative and decay over three seconds."
**Related:** FFT ocean, shoreline wetness, decals
**Plain:** White water that forms where waves fold over, break or hit objects. It usually appears where the surface squeezes together, then fades over time.
**Simple:** A wave curls and crashes, leaving a patch of white foam that slowly thins and disappears.

### shoreline wetness
**Meaning:** The dark, glossy band that waves leave on sand or rock and that dries over time.
**Usage:** "The shoreline wetness stores the highest recent wave and dries in about 20 seconds."
**Related:** surface wetness, whitecaps, terrain blending
**Plain:** The dark, shiny strip that waves leave on sand or rock, which slowly dries out.
**Simple:** A wave rolls back, leaving the sand dark and glossy. Seconds later, it fades back to dry tan.

### underwater absorption (water extinction)
**Meaning:** Light losing intensity and colour with distance through water. Red disappears first, which sets how deep water looks.
**Usage:** "Underwater absorption is per metre and per channel, so shallow water stays clear."
**Related:** participating media, refraction, caustics
**Plain:** Light getting dimmer and losing colour as it travels through water. Red fades first, which decides how deep water appears.
**Simple:** Diving deeper in a game, a red ball turns brownish, then dark, while everything else slowly turns blue-green.

### refraction
**Meaning:** Light bending when it passes between materials with different density, seen as distortion through glass, water or heat.
**Usage:** "Screen-space refraction cannot show objects behind the camera, so glass balls need a probe."
**Related:** caustics, underwater absorption, Fresnel
**Plain:** Light bending as it passes between materials of different density, which makes things behind glass, water or hot air look distorted.
**Simple:** A straw in a glass of water looks broken at the waterline.

### virtualized geometry
**Meaning:** Splitting meshes into small clusters with several detail levels, streaming and drawing only the clusters the current view can resolve.
**Usage:** "With virtualized geometry we import the film asset directly, but foliage still needs care."
**Related:** meshlet, mesh shader, GPU-driven rendering
**Plain:** Splitting 3D models into many small pieces, each with several detail levels, and loading and drawing only the pieces the current view can actually show.
**Simple:** A detailed statue fills the screen up close. Step back and the game swaps in fewer, simpler pieces without you noticing.

### meshlet (mesh cluster)
**Meaning:** A small group of connected triangles, often up to 64 vertices and about 124 triangles, that can be culled and drawn as a unit.
**Usage:** "Cone culling per meshlet removed a third of the triangles before rasterisation."
**Related:** mesh shader, virtualized geometry, culling
**Plain:** A small group of connected triangles that the graphics card can skip or draw together as one unit. Sizes are often capped at around 64 corner points.
**Simple:** A rock model is chopped into little patches of triangles. Patches facing away are skipped entirely instead of checked one triangle at a time.

### alpha testing (cutout)
**Meaning:** Discarding pixels below an opacity threshold, so leaves and fences work with the depth buffer but get hard edges.
**Usage:** "The alpha testing threshold makes the trees thinner at distance, so we rescale coverage per mip."
**Related:** alpha-to-coverage, blending / alpha blending, overdraw
**Plain:** Throwing away pixels whose see-through value falls below a cutoff. Leaves and fences then sort correctly with other objects, but their edges look sharp and jagged.
**Simple:** A leaf picture has see-through areas around the shape. The game simply erases those pixels, leaving a cut-out leaf with crisp edges.

### order-independent transparency (OIT)
**Meaning:** Drawing overlapping transparent surfaces correctly without sorting them, by storing or approximating several layers per pixel.
**Usage:** "Smoke through the car window only sorts correctly with order-independent transparency."
**Related:** blending / alpha blending, overdraw, depth buffer
**Plain:** Drawing overlapping see-through surfaces correctly without sorting them first, by storing or estimating several layers for each pixel.
**Simple:** Smoke drifts behind a car's tinted window. Both show up correctly layered, no matter which one the game draws first.

### strand hair (groom)
**Meaning:** Hair or fur drawn as individual curves with its own shading and simulation instead of textured cards.
**Usage:** "Strand hair is for the hero characters, and crowds use cards."
**Related:** hair shading, cloth / soft body, alpha-to-coverage
**Plain:** Hair or fur drawn as many separate thin curves, each with its own lighting and movement, instead of flat cards with hair painted on them.
**Simple:** A game hero's ponytail swings, and single strands catch the light and separate, rather than moving like one painted ribbon.

### silhouette detail
**Meaning:** Geometry that changes an object's outline, which the eye notices sooner than surface detail.
**Usage:** "Spend triangles on silhouette detail, the normal map handles the rest."
**Related:** readability, bevelled edges, LOD
**Plain:** Shape detail that changes an object's outline. Eyes notice outline changes sooner than detail painted on the surface.
**Simple:** A cog drawn as a plain circle with teeth painted on looks fake. Real teeth sticking out of its edge instantly look right.

### bevelled edges
**Meaning:** Small rounded or chamfered edges that catch a highlight, since perfectly sharp edges do not exist on real objects.
**Usage:** "Two-millimetre bevelled edges made the crate look real without a new texture."
**Related:** edge wear, silhouette detail, normal mapping
**Plain:** Small rounded or angled cuts on an object's edges that catch a line of light, since perfectly sharp edges don't exist on real things.
**Simple:** A wooden crate with softened corners shows thin bright lines where light hits its edges, making it look real instead of paper-cut.

### edge wear
**Meaning:** Paint loss, scratches or polish on exposed edges where objects get touched or bumped.
**Usage:** "The edge wear is even on every side, which looks generated, so mask it by use."
**Related:** weathering mask, bevelled edges, material layering
**Plain:** Worn paint, scratches or polish on the exposed edges of objects, where they get touched or bumped most.
**Simple:** An old toolbox has shiny bare metal on its corners and handle, while its flat sides keep their red paint.

### foliage translucency
**Meaning:** Light passing through leaves so they glow when backlit, approximated with a thickness map and a second diffuse term.
**Usage:** "Foliage translucency is what sells the forest at low sun."
**Related:** translucent shading and thickness, subsurface scattering, wind animation
**Plain:** Light shining through leaves so they glow when the light is behind them. Games fake it with a map of leaf thickness and an extra lighting step.
**Simple:** At sunset you look up at a tree, and its leaves glow bright yellow-green as the sun shines through them.

### wind animation
**Meaning:** Layered plant motion: slow trunk sway, branch movement with phase offsets and fast leaf flutter, all driven by one wind field.
**Usage:** "The wind animation reads the same gust map as the cloth, so everything bends together."
**Related:** foliage translucency, grass blades, procedural animation
**Plain:** Plant movement built from layers: the trunk sways slowly, branches move slightly out of step, and leaves flutter quickly, all driven by one shared wind.
**Simple:** A gust hits a tree: the trunk leans gently, branches wave one after another, and leaves shiver fast.

### grass blades
**Meaning:** Grass drawn as individual blades, normally generated on the GPU with clumping, wind and distance thinning.
**Usage:** "Grass blades get wider as they get sparser, so density looks constant."
**Related:** wind animation, procedural scattering, GPU instancing
**Plain:** Grass drawn as separate blades, usually created by the graphics card, grouped in clumps, moved by wind, and thinned out in the distance.
**Simple:** In a field, each blade of grass bends in the wind. Far away there are fewer blades, but the meadow still looks full.

### procedural scattering
**Meaning:** Placing many objects by rules such as slope, height, spacing and noise instead of by hand, with room for manual overrides.
**Usage:** "Procedural scattering puts ferns in shade near water, and artists can still paint exceptions."
**Related:** biome rules, leaf litter, procedural placement tools
**Plain:** Placing many objects automatically using rules like slope, height, spacing and randomness instead of by hand, while still allowing manual changes.
**Simple:** A game fills a valley with ferns in shady spots near the river. A designer then removes a few by hand to clear a path.

### biome rules (ecotope)
**Meaning:** The conditions, such as temperature, moisture, slope and soil, that decide which plants, animals and materials appear where and how areas blend.
**Usage:** "The biome rules had no transition, so desert met forest in one step."
**Related:** procedural scattering, hydrology, systemic design
**Plain:** The conditions, such as temperature, moisture, slope and soil, that decide which plants, animals and materials appear where, and how neighbouring areas blend.
**Simple:** Walking in a game, dry sand slowly gives way to shrubs, then grass, then forest, instead of desert snapping straight into trees.

### L-system (Lindenmayer system)
**Meaning:** A grammar that rewrites symbols step by step and draws the result as branches, good for regular, self-similar plants.
**Usage:** "The fern is an L-system with five iterations and a bit of random angle."
**Related:** space colonization, procedural scattering, fractal brownian motion
**Plain:** A set of rewrite rules that expands symbols step by step, then draws the result as branches. It suits plants that repeat their own shape.
**Simple:** Start with one stick. Each round, every stick sprouts two smaller sticks. After five rounds you have a fern-like plant.

### space colonization (branch growth algorithm)
**Meaning:** Growing branches toward scattered attraction points and removing points once reached, which gives natural crowns that avoid each other.
**Usage:** "Space colonization lets the tree grow around the building instead of through it."
**Related:** L-system, procedural scattering, biome rules
**Plain:** Growing branches toward scattered target points and removing each point once a branch reaches it. Branches spread naturally and avoid crowding each other.
**Simple:** Sprinkle dots around a tree. Branches reach out to grab the nearest dots, filling the space and growing around a wall.

### leaf litter
**Meaning:** Fallen leaves, twigs and debris on the ground that tie plants to the terrain and respond to wind and wetness.
**Usage:** "Leaf litter collects against walls, so we scatter it from a wind shadow mask."
**Related:** procedural scattering, terrain blending, decals
**Plain:** Fallen leaves, twigs and bits on the ground that make plants look rooted in the terrain, and that react to wind and wetness.
**Simple:** In an autumn forest, dry leaves pile against a fence and scatter when a gust blows through.

### terrain blending
**Meaning:** Mixing terrain material, normals and height into the base of objects so rocks and roads do not look placed on top.
**Usage:** "Terrain blending over 30 cm removed the hard line around every rock."
**Related:** material layering, decals, displacement mapping
**Plain:** Mixing the ground's colour, bumps and height into the bottom of objects so rocks and roads look embedded rather than sitting on top.
**Simple:** A boulder dropped on grass looks pasted on. Blending dirt and moss around its base makes it look half-buried.

### hydraulic erosion (erosion simulation)
**Meaning:** Simulating water that carries and drops sediment over a height field, which carves valleys and builds fans.
**Usage:** "Two hundred thousand droplets of hydraulic erosion made the noise look like real mountains."
**Related:** hydrology network, biome rules, fractal brownian motion
**Plain:** Simulating water that picks up and drops soil as it flows over the land, carving valleys and building fan-shaped deposits.
**Simple:** Rain runs down a lumpy digital hill, cutting gullies and piling mud at the bottom until it looks like real mountains.

### hydrology network (river network)
**Meaning:** Deriving rivers, lakes and drainage from terrain so water always flows downhill, joins and ends somewhere plausible.
**Usage:** "The hydrology network showed two rivers crossing, which cannot happen."
**Related:** hydraulic erosion, biome rules, shoreline wetness
**Plain:** Working out rivers, lakes and drainage from the land's shape so water always runs downhill, joins up, and ends somewhere believable.
**Simple:** On a game map, small streams flow downhill, merge into one river, and pour into a lake, never crossing each other.

### albedo (base color)
**Meaning:** The surface's own colour with no lighting, shadow or highlight baked in; in the metal/roughness workflow it also holds the reflectance colour of metals.
**Usage:** "The albedo has AO painted into it, so the crevices go black twice; strip the shading out."
**Related:** metalness / roughness workflow, PBR, color bleeding
**Plain:** A surface's own colour with no lighting, shadows or shine painted in. For metals it also holds the colour of their reflections.
**Simple:** Photograph a red apple under flat, even light with no shadows. That pure red is the colour you'd save.

### roughness map
**Meaning:** A greyscale texture giving per-pixel microsurface roughness, from 0 for a mirror to 1 for fully matte; it is usually what makes a material read as real.
**Usage:** "Most of the realism comes from the roughness map; break up the floor with smudges and wear."
**Related:** metalness / roughness workflow, GGX distribution, specular highlight
**Plain:** A black-and-white picture saying how rough each spot of a surface is, from black for mirror-smooth to white for fully dull. It often makes materials look real.
**Simple:** A tile floor has polished areas that reflect lamps sharply and greasy smudges where the reflection turns soft and blurry.

### height map
**Meaning:** A greyscale texture storing surface height, used to drive parallax, displacement, height blending and normal map generation, and as the base data for terrain.
**Usage:** "Export a height map with the bricks so the puddles can fill the mortar lines."
**Related:** parallax occlusion mapping, displacement mapping, height-based blending, terrain sculpting
**Plain:** A black-and-white picture where brightness means height. It's used to raise surfaces, blend materials, create bump details, and shape terrain.
**Simple:** A brick wall's picture has bright bricks and dark gaps between them, so rainwater can fill the dark gaps first.

### micro-displacement (adaptive displacement)
**Meaning:** Displacement applied to geometry subdivided down to about one triangle per pixel, giving real silhouettes and self-shadowing from a height map instead of faked parallax.
**Usage:** "With micro-displacement the cobbles actually stick out of the road edge, so we can drop the POM."
**Related:** displacement mapping, tessellation control / evaluation, virtualized geometry
**Plain:** Splitting a surface into extremely tiny triangles, about one per pixel, and pushing them up using a height picture, so bumps truly stick out and cast real shadows.
**Simple:** On a cobblestone road, the stones really bulge past the road's edge, and each casts a tiny shadow on its neighbour.

### height-based blending (height blend)
**Meaning:** Blending two materials using their height maps so the transition follows the surface, such as sand filling the gaps between stones before covering their tops.
**Usage:** "Use a height blend on the path; a linear fade makes the dirt look like a transparent overlay."
**Related:** material layering, vertex paint, terrain blending, height map
**Plain:** Blending two materials using their heights, so the change follows the surface shape, like sand filling gaps between stones before covering their tops.
**Simple:** Sand blows over a stone path. It fills the cracks first, while the stone tops stay clear until the sand gets deeper.

### two-sided foliage shading
**Meaning:** A shading model for thin leaves and grass that lets light pass through to the back face with a tint, so foliage glows when backlit.
**Usage:** "Switch the leaves to two-sided foliage; with standard shading the canopy goes dark against the sun."
**Related:** foliage translucency, translucent shading and thickness, wrap lighting
**Plain:** A way of lighting thin leaves and grass that lets light pass through to the back side with a colour tint, so foliage glows when lit from behind.
**Simple:** Facing the sun in a game forest, the canopy glows green overhead instead of turning into a dark silhouette.

### transmission (thin-surface transmission)
**Meaning:** Light passing through a surface rather than reflecting, as in glass, thin fabric or paper; it can be refractive and clear or diffuse and blurry.
**Usage:** "The curtain needs diffuse transmission so the window light shows through it."
**Related:** refraction, RT translucency, two-sided foliage shading
**Plain:** Light passing through a surface instead of bouncing off it, as with glass, thin fabric or paper. It can be clear and bending, or soft and blurry.
**Simple:** Morning sun hits a thin curtain, and a soft glowing patch of window light shows through it.

### deferred decals
**Meaning:** Decals rendered as boxes that project into the G-buffer and overwrite selected channels, such as colour, normal or roughness, before lighting runs.
**Usage:** "Make the blood a deferred decal that only writes albedo and roughness so the surface normals stay."
**Related:** decals, mesh decals, deferred rendering
**Plain:** Stickers drawn as invisible boxes that project onto surfaces, overwriting chosen details such as colour, bumpiness or shininess before the scene is lit.
**Simple:** A paint splat is projected onto a brick wall, changing only its colour, so the bricks' bumps still show through the paint.

### mesh decals
**Meaning:** Decals modelled as thin geometry floating just off a surface, used for panel lines, trims and details that need to follow the shape exactly.
**Usage:** "Use mesh decals for the hull panel lines; projected decals stretch on the curved nose."
**Related:** deferred decals, trim sheet, z-fighting
**Plain:** Stickers built as thin 3D shapes floating just above a surface, used for panel lines, trims and details that must follow the shape exactly.
**Simple:** Panel lines on a spaceship's curved nose are thin strips hugging the hull, so they bend smoothly instead of stretching.

### grime mask (dirt mask)
**Meaning:** A mask, usually generated from AO, cavity and a world-up direction, that places dirt where it naturally collects: in creases, corners and under ledges.
**Usage:** "Drive the grime from the cavity map so the dirt collects in the seams, not across flat panels."
**Related:** weathering mask, curvature map, ambient occlusion
**Plain:** A map, usually made from hidden corners, crevices and which way is up, that places dirt where it naturally builds up: in creases, corners and under ledges.
**Simple:** On an old kitchen cabinet, grime gathers in the corners and handle grooves, while the flat doors stay fairly clean.

### moss and age layers
**Meaning:** Material layers that add growth and age, such as moss, lichen or stains, placed by world-up direction, height or moisture so they land where nature would put them.
**Usage:** "Moss on the north-facing tops only; it's on the undersides now because the mask uses the local normal."
**Related:** material layering, weathering mask, height-based blending
**Plain:** Material layers that add age and growth, such as moss, lichen or stains, placed by up-direction, height or moisture so they appear where nature would put them.
**Simple:** A stone statue in a park has moss on top of its head and shoulders, and dark streaks below where rain runs.

### sky dome (skybox)
**Meaning:** A large sphere, dome or cube around the scene that shows the sky, either as a painted texture or as a physically computed sky.
**Usage:** "The sky dome clips at the far plane on the mountain; scale it or render it at infinite depth."
**Related:** atmospheric scattering, night sky, HDRI
**Plain:** A huge sphere, dome or box around the whole scene that shows the sky, either as a painted picture or as a sky calculated from light physics.
**Simple:** In a game, the clouds and sunset never get closer no matter how far you walk, because they're painted on a giant surrounding bubble.

### night sky (star field)
**Meaning:** Rendering of stars, moon and the Milky Way, sometimes from a star catalogue, with brightness that has to survive tone mapping and exposure at night.
**Usage:** "Stars vanish when auto exposure adapts to the torch; give the star field a fixed exposure offset."
**Related:** sky dome, moonlight, time-of-day lighting
**Plain:** Drawing stars, the moon and the Milky Way, sometimes from a real star catalogue, bright enough to stay visible after the game adjusts overall brightness at night.
**Simple:** You light a torch in a night game and the stars vanish, because the screen dimmed to handle the bright flame.

### moonlight (night lighting)
**Meaning:** Night lighting from the moon as a dim, slightly blue directional light, usually exaggerated in brightness so the player can still see.
**Usage:** "Real moonlight is far too dark to play in; we cheat it up and push it blue so it still reads as night."
**Related:** directional light, time-of-day lighting, colour temperature
**Plain:** Night lighting from the moon as a dim, slightly blue light from one direction, usually made brighter than real so players can still see.
**Simple:** A game's night forest is lit pale blue. It's far brighter than a real moonlit night, but it still feels dark.

### weather system
**Meaning:** A system that drives rain, snow, wind, cloud cover, fog and wetness from shared weather states and blends between them over time.
**Usage:** "When the weather system goes to storm it raises wetness, wind strength and cloud cover together."
**Related:** wind system, rain effects, surface wetness, volumetric clouds
**Plain:** A system that controls rain, snow, wind, clouds, fog and wetness from shared weather states and blends smoothly between them over time.
**Simple:** A sunny game day turns stormy: clouds thicken, wind picks up, rain starts, and roads darken, all changing together.

### wind system (global wind field)
**Meaning:** One shared wind direction, strength and gust pattern that foliage, cloth, particles, clouds and audio all read, so everything moves together.
**Usage:** "The flags blow east and the trees west; both need to read the global wind field."
**Related:** wind animation, weather system, cloud shadows
**Plain:** One shared wind direction, strength and gust pattern that plants, cloth, particles, clouds and sound all read, so everything moves together.
**Simple:** A gust sweeps across a village: flags, trees and smoke all lean the same way at the same moment.

### atmospheric haze (dust, mist)
**Meaning:** Low, diffuse scattering from dust, smoke or moisture that softens distance and adds depth, often coloured warmer or dirtier than clean aerial perspective.
**Usage:** "Add warm dust haze to the canyon; the clean blue fog makes it look like an alpine lake."
**Related:** aerial perspective, exponential height fog, volumetric fog
**Plain:** Soft, low haze from dust, smoke or moisture that blurs distance and adds depth, often warmer or dirtier in colour than clean distant-sky fading.
**Simple:** Looking down a desert canyon, the far cliffs fade into warm orange dust instead of clean blue.

### heat shimmer (heat haze)
**Meaning:** A screen-space distortion that wobbles the image above hot surfaces, fires and exhausts, faking the refraction of rising hot air.
**Usage:** "Put heat shimmer over the engine exhaust, but fade it out with distance or the horizon swims."
**Related:** refraction, post-process material overlay, screen-space effects
**Plain:** A wobbling distortion of the image above hot surfaces, fires and exhausts, faking how rising hot air bends light.
**Simple:** Behind a jet engine, the runway and trees ripple and wobble like they're seen through moving water.

### Gerstner waves (trochoidal waves)
**Meaning:** Waves that move vertices in circles as well as up and down, giving sharp crests and flat troughs; a few summed together make a cheap, controllable ocean.
**Usage:** "Four Gerstner waves are enough for the harbour; the FFT ocean is only for open sea."
**Related:** FFT ocean, shoreline waves, whitecaps
**Plain:** Waves that move points in small circles as well as up and down, giving sharp peaks and flat dips. Adding a few together makes a cheap, controllable ocean.
**Simple:** A harbour's water shows pointy wave tops and wide, flat troughs between them, rolling steadily toward the dock.

### flow map
**Meaning:** A texture whose colour channels store 2D direction vectors, used to scroll water, lava or cloud textures along a painted flow, with two phases cross-faded to hide resets.
**Usage:** "Paint a flow map around the rocks so the river bends past them instead of scrolling straight through."
**Related:** refraction, whitecaps, hydrology network
**Plain:** A picture whose colours store directions, used to slide water, lava or cloud patterns along a painted path. Two copies fade between each other to hide restarts.
**Simple:** A painted arrow pattern tells a river's texture to curve around rocks, so ripples flow past them instead of straight through.

### shoreline waves (breaking waves)
**Meaning:** Waves that steepen, break and wash up as they reach shallow water, driven by water depth or a distance field to the coast.
**Usage:** "Drive the shoreline waves from the depth field so they break on the sandbar, not in the open sea."
**Related:** Gerstner waves, shoreline wetness, whitecaps
**Plain:** Waves that get steeper, break and wash up as water gets shallow near the coast, controlled by water depth or distance to the shore.
**Simple:** In a beach game, waves stay smooth offshore, then curl and crash over the sandbar before washing up the sand.

### ripples (dynamic water ripples)
**Meaning:** Small rings and wakes on a water surface from rain, characters or objects, usually simulated in a local height texture that follows the camera.
**Usage:** "Feed footsteps into the ripple sim so wading leaves rings behind the player."
**Related:** flow map, rain effects, grass interaction
**Plain:** Small rings and trails on water caused by rain, characters or objects, usually simulated in a small height picture that moves along with the camera.
**Simple:** Your character wades through a pond, and rings spread out behind each step, fading as they widen.

### pivot painter (per-element pivot baking)
**Meaning:** Baking each branch's or leaf's pivot point and direction into vertex data or textures so a shader can rotate parts of a tree on their own for wind.
**Usage:** "Bake pivots for the branches; with vertex-colour wind alone the whole canopy bends like jelly."
**Related:** wind animation, vertex paint, wind system
**Plain:** Saving each branch's or leaf's pivot point and direction into the model's data, so the game can rotate each part separately in the wind.
**Simple:** In a breeze, each branch swings from where it joins the trunk, instead of the whole tree wobbling like jelly.

### grass interaction (grass trampling)
**Meaning:** Grass and foliage bending away from characters, vehicles or explosions, usually from a render target of nearby interactors that the foliage shader reads.
**Usage:** "The grass ignores the horse; add it to the interaction render target."
**Related:** grass blades, wind animation, ripples
**Plain:** Grass and plants bending away from characters, vehicles or explosions, usually by checking a small picture that marks where nearby movers are.
**Simple:** A horse gallops across a meadow, and the grass parts around its hooves, then slowly springs back up.

### dithered LOD transition (LOD crossfade)
**Meaning:** Fading between two LODs over a few frames with a dither or screen-door pattern, drawing both briefly so the swap doesn't pop.
**Usage:** "Use the dithered crossfade on trees; TAA smooths the dither and the pop is gone."
**Related:** LOD popping, alpha testing, TAA
**Plain:** Swapping between a detailed and a simpler version of an object by fading over a few frames with a fine dot pattern, briefly drawing both so the change doesn't pop.
**Simple:** Walking away from a tree, its simpler version fades in through a fine speckle, so you never see it suddenly jump.

### terrain splatmap (texture splatting)
**Meaning:** A texture whose channels store blend weights for terrain layers such as grass, rock and sand; the terrain shader samples it to mix those layer textures per pixel.
**Usage:** "Paint more rock into the splatmap's green channel on the steep slopes."
**Related:** landscape layers (terrain paint layers), terrain blending, heightmap terrain (heightfield), texture arrays (2D array textures)
**Plain:** A hidden map that tells the ground where to show grass, rock or sand, and how much of each to mix.
**Simple:** A colouring guide saying red means grass here, blue means rock there.

### geometry clipmaps (terrain clipmaps)
**Meaning:** A terrain level-of-detail method that renders nested square rings of a regular grid centred on the camera, each ring at half the resolution of the one inside it, and updates them as the camera moves.
**Usage:** "The ocean and terrain both use geometry clipmaps, so LOD follows the camera smoothly."
**Related:** LOD (level-of-detail), heightmap terrain (heightfield), terrain splatmap (texture splatting), virtual texturing
**Plain:** A way to draw huge landscapes with lots of detail near the viewer and less further away, using rings of grids that follow the camera.
**Simple:** Rings of ever-bigger floor tiles around your feet: fine tiles close by, big slabs far away.

### water surface (water plane)
**Meaning:** The mesh that represents a lake, river or sea in a level, from a flat plane to a finely divided grid that can ripple. It carries the water material and often has matching volumes for swimming, buoyancy and underwater effects.
**Usage:** "The water plane ends before the shore, you can see a gap from the cliff."
**Related:** water shader, buoyancy, trigger volume, waterfall effect
**Plain:** It is the sheet placed in a game world where the water is. It can be flat and calm or move with waves.
**Simple:** A blue tablecloth laid across a model landscape shows where the lake is, and shaking it makes waves.

### waterfall effect
**Meaning:** A combination of a mesh with downward scrolling water and foam textures, plus particles for spray and mist and a splash at the base. Sound and wet rocks around it help sell the effect without any fluid simulation.
**Usage:** "The waterfall looks like a sliding poster, add mist at the bottom and two scroll speeds."
**Related:** UV scrolling, particle system, foam, flow map
**Plain:** Games fake a waterfall with a moving picture of water, a cloud of spray at the bottom and a roaring sound.
**Simple:** A spinning striped pole seems to flow downward. A moving water pattern on a curved sheet works much the same way.

### tree rendering (tree LOD and billboards)
**Meaning:** Drawing many trees efficiently. Near trees use full trunks, branches and alpha-tested leaf cards, farther ones use simpler meshes, and the most distant become billboards or impostors, which are flat images that stand in for the model.
**Usage:** "The billboard swap pops badly, crossfade the tree LODs."
**Related:** level of detail, impostor, alpha clipping, GPU instancing
**Plain:** Trees close to you are shown in detail, while faraway ones are simple flat pictures. That lets a game show whole forests.
**Simple:** A painted backdrop of a forest looks fine from the audience, but the tree next to the actor needs real branches.

### ivy and vine generator
**Meaning:** A tool that grows climbing plants over walls and props by following rules such as stick to surfaces, reach upward, branch at intervals and hang under gravity. It outputs a mesh and leaves that artists can tune and regenerate.
**Usage:** "Regenerate the ivy after moving the arch, it's floating in the air now."
**Related:** procedural generation, spline, foliage, mesh scattering
**Plain:** It is a helper that draws creeping plants onto buildings by itself, following simple growth rules.
**Simple:** Real ivy starts at the ground and feels its way up a wall, splitting as it goes. The tool imitates that.

### footprints in snow (snow deformation)
**Meaning:** Letting characters and wheels leave tracks by writing their positions into a texture, which the snow shader reads to push vertices or parallax down and adjust the normals. Tracks can fade over time as snow refills them.
**Usage:** "The snow deformation texture only follows the player, so enemy tracks vanish out of range."
**Related:** render texture, tessellation, vertex displacement, decal
**Plain:** The game remembers where you stepped and pushes the snow down there, so you can see the trail behind you.
**Simple:** Press your hand into soft dough and the shape stays until it slowly smooths out.

### sand and dune shader
**Meaning:** A desert surface shader that layers wind ripples from normal maps, view-dependent glitter from tiny bright grains and softened lighting on slopes. It often blends textures by slope so steep dune faces look different from flat areas.
**Usage:** "Tone down the sparkle in the sand shader, it shimmers like TV static at distance."
**Related:** detail normal map, glint, slope blending, noise
**Plain:** It makes a desert look convincing, with small wave lines in the sand and grains that sparkle as you move.
**Simple:** On a sunny beach a few grains flash as you walk, and the wind leaves rows of little ridges.

### ice shader (frozen surface)
**Meaning:** A shader for ice that combines sharp reflections with fake depth: cracks and bubbles shifted by parallax to look below the surface, blurred or distorted view of what lies behind, and frost that roughens patches.
**Usage:** "Offset the crack layer with parallax in the ice shader so it looks thick."
**Related:** parallax mapping, refraction, roughness, subsurface scattering
**Plain:** It makes a surface look frozen: glossy, cloudy in places and with cracks that seem to be deep inside.
**Simple:** Looking into a frosty ice cube you see lines trapped inside that shift as you tilt it.

### lava shader
**Meaning:** A shader that shows molten rock by scrolling and distorting noise to move dark crust over bright cracks, using emission so the hot parts glow and bloom. Flow maps can steer the movement around obstacles.
**Usage:** "Raise the emission on the cracks only, the whole lava lake is blowing out."
**Related:** emission, flow map, bloom, noise texture
**Plain:** It makes a surface look like slowly flowing hot rock, with glowing seams between darker lumps.
**Simple:** A pot of thick tomato sauce moves slowly, with a skin on top that cracks to show the hot part underneath.

### wet-to-dry transition (drying surfaces)
**Meaning:** Gradually returning surfaces to normal after rain by driving a wetness value down over time. Wet areas are darker and glossier, and noise or height masks let raised spots dry first while puddles linger in dips.
**Usage:** "Drying happens all at once, use the height map so puddles disappear last."
**Related:** wetness shader, roughness, height map, weather system
**Plain:** After the rain stops, the ground slowly turns from dark and shiny back to its usual look, with puddles lasting longest.
**Simple:** A washed patio dries at the edges and bumps first, while water sits in the low spots for a while.
