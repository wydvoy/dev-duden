### particle system (emitter)
**Meaning:** A system that spawns, updates and draws many small short-lived elements, such as sparks, smoke or dust, from emitters with rules for rate, lifetime, velocity, size and colour.
**Usage:** "The muzzle flash is three emitters: a flipbook flash, spark particles and a light."
**Related:** GPU particles, flipbook texture, effects cost
**Plain:** A system that creates, moves and draws many tiny short-lived bits, like sparks, smoke or dust, from sources with rules for how many, how long, how fast, how big and what colour.
**Simple:** A campfire keeps shooting sparks upward. Each flies a moment, shrinks, fades from orange to red, and disappears.

### GPU particles
**Meaning:** Particles spawned, simulated and sorted in compute shaders, allowing hundreds of thousands at once and collision against the depth buffer, but with little CPU-side gameplay access.
**Usage:** "Move the embers to GPU particles; on the CPU we can't go past 2,000 of them."
**Related:** particle system, compute shader / GPU compute, depth buffer
**Plain:** Particles created, moved and sorted entirely on the graphics card. Huge numbers become possible, and they can bounce off scene surfaces, but game logic can barely track them.
**Simple:** A volcano spews thousands of glowing embers that bounce off rocks, but the game can't tell which ember touched the player.

### VFX graph (Niagara-style node-based VFX)
**Meaning:** A node-based system for authoring effects, where artists build emitter spawn, update and render logic from modules and parameters instead of fixed particle settings.
**Usage:** "Expose the impact colour as a parameter in the VFX graph so gameplay can tint it per surface."
**Related:** particle system, GPU particles, visual scripting
**Plain:** A tool where artists build effects by connecting boxes on a screen, each box handling part of how particles appear, move and draw, instead of fixed settings.
**Simple:** An artist links boxes like LEGO bricks: "spawn sparks", "fall with gravity", "glow red", and a sparkler effect appears.

### flipbook texture (sprite sheet animation)
**Meaning:** A texture holding a grid of animation frames that a particle or material steps through over time, often with motion-vector blending between frames to hide stepping.
**Usage:** "The explosion flipbook is only 16 frames; turn on motion-vector blending so it doesn't stutter."
**Related:** particle system, texture atlas, soft particles
**Plain:** A picture holding a grid of animation frames that an effect flips through over time, often blending between frames so the motion looks smooth.
**Simple:** A notebook corner holds drawings of an explosion growing. Flip the pages fast and the blast seems to burst and fade.

### soft particles (depth fade)
**Meaning:** Fading particle opacity as it nears the scene depth behind it, so smoke and fog sprites don't show hard lines where they cut through geometry.
**Usage:** "The steam shows a hard line where it meets the floor; turn on soft particles with a 30 cm fade."
**Related:** depth buffer, blending / alpha blending, particle system
**Plain:** Making smoke or fog fade out as it gets close to the surface behind it, so it doesn't show a hard line where it cuts into objects.
**Simple:** Steam rises from a floor vent and blends softly into the ground, with no sharp line where it meets the floor.

### real-time fluid simulation (grid or SPH)
**Meaning:** Simulating liquids or gases at interactive rates, on a grid in a local volume or with particles (SPH), for effects such as splashes, poured liquids or swirling smoke.
**Usage:** "The fluid sim runs in a 64-cube volume around the cauldron and we only render its surface."
**Related:** smoothed-particle hydrodynamics, smoke and fire simulation, GPU particles
**Plain:** Simulating liquids or gases fast enough to react while you play, either on a grid in a small box or using many particles, for splashes, pouring or swirling smoke.
**Simple:** You stir a witch's cauldron in a game, and the liquid swirls and sloshes around your spoon.

### smoke and fire simulation (volumetric pyro)
**Meaning:** Simulated smoke and fire as density and temperature fields in a 3D grid, rendered by raymarching, either baked to flipbooks or volume textures or simulated live.
**Usage:** "Bake the big pyro to a VDB sequence; we only simulate the small campfires live."
**Related:** real-time fluid simulation, flipbook texture, participating media
**Plain:** Smoke and fire simulated as thickness and temperature values in a 3D grid, drawn by stepping through it, either recorded ahead of time or run live.
**Simple:** A building explosion's billowing fireball is recorded in advance, while small campfires flicker and puff smoke live as you watch.

### impact effects (surface impacts)
**Meaning:** The combined response to a hit, a particle burst, decal, sound and sometimes camera shake, chosen by the surface material that was hit.
**Usage:** "Bullets into wood should spit splinters and a dark hole decal; right now every surface throws concrete dust."
**Related:** decals, footstep surface system, hitstop, impact frame
**Plain:** The combined reaction to a hit, a burst of bits, a mark, a sound and sometimes a shaking camera, picked to match the material that was struck.
**Simple:** A shot hits a wooden crate: splinters fly, a dark hole appears, and a thunk sounds. Hitting metal instead gives sparks and a clang.

### screen-space effects (screen-space techniques)
**Meaning:** The family of effects computed only from what is in the current frame's buffers, such as SSAO, SSR, SSGI and screen-space shadows; cheap, but blind to anything off-screen or hidden.
**Usage:** "That reflection vanishes when you look down because it's screen-space; the source just left the frame."
**Related:** post-process screen-space reflections, SSGI, screen-space shadows, hierarchical-Z (HZB)
**Plain:** Effects calculated only from what's in the current finished image, such as reflections and soft shadows. They're cheap but can't see anything off-screen or hidden.
**Simple:** A puddle reflects a lamp. Tilt the camera down until the lamp leaves the screen, and its reflection vanishes too.

### sub-emitter (child emitter)
**Meaning:** An emitter spawned by an event on a parent particle, such as its birth, collision or death, so one effect can trigger follow-up effects like sparks when a debris particle lands.
**Usage:** "Add a sub-emitter on collision so each falling ember throws a little puff of smoke when it hits the floor."
**Related:** particle system, emitter, particle collision
**Plain:** A smaller effect that is started by an individual particle, for example when it appears, hits something or disappears.
**Simple:** A firework shell bursts, and each falling star pops again into tiny crackles.

### beam and ribbon emitters (trail renderer)
**Meaning:** Particle renderers that draw a connected strip of geometry between points instead of separate sprites: ribbons link particles in spawn order to form trails, while beams stretch between a start and end point for lasers or lightning.
**Usage:** "Swap the sprite sparks for a ribbon so the sword leaves a continuous trail instead of dots."
**Related:** particle system, slash trail mesh, lightning effect
**Plain:** Effects drawn as one continuous stretched strip rather than many separate dots, used for trails, laser beams and lightning.
**Simple:** Waving a sparkler in the dark leaves one smooth glowing line, not a row of separate dots.

### alpha erosion (erosion fade, dissolve fade)
**Meaning:** Fading a particle by raising a cutoff threshold over a noise or gradient texture so it breaks up and shrinks from the edges, instead of uniformly lowering its opacity, which keeps smoke and magic looking crisp as it disappears.
**Usage:** "Don't just fade the smoke alpha; use erosion so the puff eats away from the edges."
**Related:** particle system, flipbook texture, alpha clipping
**Plain:** Making an effect disappear by letting it crumble away from its edges in an uneven pattern, rather than going evenly see-through.
**Simple:** A sugar cube in tea shrinks and crumbles from its edges instead of turning invisible all at once.

### VFX anatomy (anticipation, impact, dissipation)
**Meaning:** Structuring an effect into phases: a short build-up that signals what is coming, a strong peak at the key moment, and a slower fade-out, so the effect reads clearly in gameplay and its timing feels deliberate.
**Usage:** "The fireball has no anticipation; add a quick charge-up glow before the impact so players can read it."
**Related:** hitstop (hit pause, hit lag), impact frame, particle system, impact effects (surface impacts)
**Plain:** Planning a visual effect in three parts: a hint that it is coming, the big moment itself, and a gentle fade afterwards.
**Simple:** A firework hisses up, bursts brightly, then its sparks slowly drift down and fade.

### shockwave effect (shockwave ring)
**Meaning:** An expanding ring, usually a mesh or screen-space distortion, that pushes outward from an explosion or impact to sell its force, often combined with a brief camera shake and dust.
**Usage:** "Add a quick distortion shockwave on the grenade so the blast feels heavier."
**Related:** heat shimmer (heat haze), camera shake, hit effects
**Plain:** A ring that quickly spreads outward from a blast, often warping the picture behind it, to show the power of the hit.
**Simple:** Drop a stone in a pond and a ring of ripples races outward from the splash.

### stylized VFX (anime VFX, toon effects)
**Meaning:** Effects built from shaped meshes, hand-painted textures, hard-edged shapes and stepped or held timing rather than physically realistic simulation, aiming for strong silhouettes and readability that match a non-realistic art style.
**Usage:** "Our art style is toon-shaded, so the explosions should be stylized VFX with hard shapes, not realistic smoke."
**Related:** toon shading (cel shading), flipbook texture, VFX artist
**Plain:** Visual effects drawn in a cartoon or comic style, with bold shapes and snappy timing, instead of trying to look like real fire or smoke.
**Simple:** Explosions in a cartoon are bold orange shapes and jagged lines, not realistic swirling smoke.

### slash trail mesh (swoosh mesh, weapon trail)
**Meaning:** A pre-made curved mesh, usually a partial ring, with a scrolling or panning texture that plays during a weapon swing to show its arc, cheaper and more art-directable than a particle trail.
**Usage:** "Use the swoosh mesh for the greatsword combo; the ribbon trail looks too thin at this camera distance."
**Related:** beam and ribbon emitters, hit effects, game feel
**Plain:** A ready-made curved shape that flashes along a sword's path to show the swing clearly.
**Simple:** In comics, a curved white streak behind a swinging bat shows exactly where it moved.

### VFX artist (real-time VFX artist)
**Meaning:** A game developer role that creates real-time visual effects such as fire, magic, impacts and weather by combining particle systems, shaders, meshes, textures and animation, while keeping effects readable and within performance budgets.
**Usage:** "Ask the VFX artist whether the spell can hit its look with half the particle count."
**Related:** particle system, technical artist, VFX graph
**Plain:** The person on a game team who makes the explosions, magic, smoke and sparks, balancing how good they look with how fast they run.
**Simple:** Like a stage pyrotechnician, they design the flashes and smoke, but all of it on screen.

### destruction VFX (debris, dust bursts)
**Meaning:** The particle and mesh effects layered on top of breaking objects, such as flying chunks, dust clouds, sparks and lingering smoke, which hide the moment a mesh swaps or fractures and make the break feel physical.
**Usage:** "The wall fracture looks fake until the destruction VFX adds a dust burst to hide the pop."
**Related:** destruction (destructible objects), mesh particles, particle system
**Plain:** The dust, flying chunks and smoke that appear when something in a game breaks, making the moment look real.
**Simple:** When a building is demolished, a huge dust cloud and flying rubble make the collapse feel real.

### particle LOD (particle budget, effect scalability)
**Meaning:** Reducing particle work with distance, screen size or platform settings by lowering spawn rates, simplifying shaders or culling emitters, so effects stay within a fixed cost budget per frame.
**Usage:** "The smoke spawns 4,000 particles at 200 metres; add particle LOD so it drops to a cheap card."
**Related:** LOD (level-of-detail), GPU particles, overdraw
**Plain:** Making effects simpler and cheaper when they are far away or the device is slow, so the game keeps running smoothly.
**Simple:** A distant crowd is painted as a blur of colours; only people up close get faces drawn.

### mesh particles and particle collision
**Meaning:** Particles rendered as small 3D meshes such as rocks, shells or leaves instead of flat camera-facing sprites, often combined with collision against the world, via physics queries or the depth buffer, so they bounce or settle.
**Usage:** "Use mesh particles for the shell casings and turn on collision so they bounce on the floor."
**Related:** GPU particles, particle system, billboarding (camera-facing quads)
**Plain:** Effects made of tiny 3D objects, like pebbles or bullet shells, that can bounce off floors and walls.
**Simple:** Throwing a handful of gravel: each stone is a solid little object that bounces and rolls.

### muzzle flash
**Meaning:** The brief burst of flash, smoke and sometimes sparks shown at a gun barrel when it fires, usually a few frames of camera-facing sprites or small meshes plus a short-lived dynamic light.
**Usage:** "The muzzle flash lingers too long; cut it to two frames and kill the light after one."
**Related:** impact effects (surface impacts), particle system, hitstop (hit pause, hit lag)
**Plain:** The quick burst of light and smoke at the end of a gun barrel when a weapon fires in a game.
**Simple:** Like a camera flash going off: a bright pop that is gone almost before you notice it.

### flipbook frame blending (motion vector flipbooks)
**Meaning:** Smoothing low-frame-count flipbook animations by crossfading between adjacent frames or, better, warping each frame using baked per-pixel motion vectors, so slow playback stays fluid without more texture memory.
**Usage:** "Bake motion vectors for the fire flipbook; frame blending alone looks mushy at that playback speed."
**Related:** flipbook texture (sprite sheet animation), motion vector, texture atlas
**Plain:** Making a short sequence of picture frames play smoothly by blending or nudging pixels between frames, instead of storing many more frames.
**Simple:** A flip book with few pages looks jerky; filling the gaps with in-between drawings makes it smooth.

### lightning effect (procedural lightning bolts)
**Meaning:** A lightning visual built by generating a jagged, branching path, typically by recursively displacing segment midpoints, then rendering it with beams, ribbons or meshes plus a bright flash and short flicker.
**Usage:** "Generate the bolt procedurally with midpoint displacement so every strike branches differently."
**Related:** beam and ribbon emitters, noise, procedural content generation (PCG)
**Plain:** A lightning bolt drawn by the computer as a random zig-zag line with branches, so every strike looks a bit different.
**Simple:** Drawing lightning by zig-zagging a pencil line and adding a few side forks each time.

### baked VFX simulation (offline fluid sims, EmberGen-style tools)
**Meaning:** Simulating smoke, fire or explosions with offline fluid solvers in tools such as EmberGen or Houdini, then baking the result into flipbook textures, volume textures or vertex animation for cheap real-time playback.
**Usage:** "We can't simulate the fire live on Switch, so bake a sim to a 64-frame flipbook."
**Related:** flipbook texture (sprite sheet animation), vertex animation texture, VFX artist
**Plain:** Making realistic smoke or fire with slow simulation software ahead of time, then saving it as pictures the game can play back quickly.
**Simple:** Recording a real candle flame on video, then just replaying the clip instead of lighting a candle each time.

### particle lifetime and over-lifetime curves
**Meaning:** Each particle's lifespan, plus curves or gradients evaluated over its normalised age that drive size, colour, opacity, speed or rotation, such as smoke growing and fading as it ages.
**Usage:** "Add a size-over-lifetime curve so the smoke puffs grow and fade out."
**Related:** particle system (emitter), particle burst (burst emission), easing curves (bezier tangents), GPU particles
**Plain:** How long each spark or smoke puff in an effect lasts, and how its size and colour change from birth to disappearing.
**Simple:** A soap bubble that swells, shimmers and then fades before popping.

### trail renderer (ribbon trail)
**Meaning:** A component that builds a ribbon of geometry along the recent path of a moving object, fading it with age, for effects such as sword swings, tracers, skid marks and comet tails.
**Usage:** "The sword swing uses a trail renderer with a 0.2-second lifetime."
**Related:** particle system (emitter), billboarding (camera-facing quads), particle lifetime and over-lifetime curves, motion blur
**Plain:** A visual effect that draws a fading streak behind a moving object, like the swoosh after a sword swing.
**Simple:** The glowing streak left behind when you wave a sparkler in the dark.

### distortion pass (screen-space distortion)
**Meaning:** A rendering pass where particles or meshes write UV offsets, which are applied to the scene color to bend what is behind them, used for heat haze, shockwaves, magic and refractive effects.
**Usage:** "The explosion's shockwave is a ring mesh in the distortion pass."
**Related:** heat shimmer (heat haze), scene color sampling (grab pass, opaque texture), UV distortion (noise-offset UVs), post-processing
**Plain:** A step in drawing the screen that warps part of the picture, so air shimmers above fire or ripples after an explosion.
**Simple:** The wobbly view of the road on a hot day.

### particle burst (burst emission)
**Meaning:** Emitting a set number of particles all at once at a specific time, such as a spark explosion on impact, as opposed to continuous spawn-rate emission over time.
**Usage:** "The hit effect is one burst of 30 sparks, no continuous emission."
**Related:** particle system (emitter), particle lifetime and over-lifetime curves, GPU particles, impact effects
**Plain:** Releasing a whole batch of sparks or bits in one go, like a pop, instead of a steady stream.
**Simple:** Confetti cannon versus a snow machine: one sudden pop, not a steady fall.

### hit spark (impact flash)
**Meaning:** A very short, bright effect at the contact point of an attack that confirms the hit and shows its direction and strength. Different sparks for hit, block and critical hit let players read a fight without looking at numbers.
**Usage:** "Blocked hits need a different spark, blue and flat, so I can tell them from real ones."
**Related:** impact effects, hitstop, hit flash, VFX anatomy
**Plain:** A little burst of light where a blow lands, so you see that it connected.
**Simple:** Like the star shape drawn in a comic when somebody bumps their head.

### afterimage (speed trail, ghost trail)
**Meaning:** Fading copies of a character's earlier poses left behind during a dash or teleport to show speed and path. They are made by capturing the pose as a mesh or sprite at intervals and dissolving it.
**Usage:** "Spawn an afterimage every 40 milliseconds during the dash and tint it blue."
**Related:** trail renderer, double jump and dash, dissolve shader, smear frames
**Plain:** See-through copies of a character that trail behind when moving very fast.
**Simple:** Like waving a sparkler at night and still seeing the line it drew.

### bullet tracer (tracer round)
**Meaning:** A visible streak that shows a shot's path, often drawn only for some bullets and purely cosmetic for instant-hit weapons. It should start at the gun's muzzle even though the actual hit ray starts at the camera.
**Usage:** "The tracer comes out of his forehead; start it at the muzzle and bend it to the hit point."
**Related:** hitscan, muzzle flash, beam and ribbon emitters, damage direction indicator
**Plain:** A bright line that shows where a shot flew.
**Simple:** Like the vapour trail that tells you which way a plane went.

### telegraph decal (ground indicator, AoE marker)
**Meaning:** A shape projected onto the ground that shows where and when an attack will land, usually by filling up. It must stay visible on every floor and match the real damage area exactly.
**Usage:** "The circle shows five metres but the damage hits at six; fix the telegraph decal."
**Related:** telegraphing, area of effect, decals, readability
**Plain:** A mark on the floor that warns you to step away before something hits.
**Simple:** Like the shadow of a falling piano growing on the pavement: enough time to jump aside.

### loot beam (drop beacon, rarity glow)
**Meaning:** A column of light or a glow above dropped items, coloured by rarity and often paired with a sound. It makes valuable drops noticeable in the chaos and gives a small moment of anticipation.
**Usage:** "Legendary drops need a taller loot beam; people are walking right past them."
**Related:** item rarity tiers, loot table, feedback layering, UI sounds
**Plain:** A ray of light above dropped treasure that shows where it is and how good it is.
**Simple:** Like the flag on a golf hole: you can spot it from far across the grass.

### ambient particles (dust motes, embers)
**Meaning:** Sparse floating particles such as dust, pollen, embers or snow that give a scene depth and life. They should be subtle and stay near the camera, since filling a whole level would waste performance.
**Usage:** "Add a few dust motes in the light shafts; the library feels like a photo at the moment."
**Related:** light shaft, ambient life, particle system, atmospheric haze
**Plain:** Tiny floating specks that make the air in a game feel real.
**Simple:** Like the dust you only notice when the sun comes through the attic window.

### particle culling bounds (fixed bounds)
**Meaning:** The box an engine uses to decide whether a particle effect is on screen. If it is too small, the effect vanishes while still partly visible; if it is too large, hidden effects keep costing time.
**Usage:** "The waterfall disappears when you look down; its bounds stop at the top edge."
**Related:** culling, GPU particles, particle LOD, AABB
**Plain:** An invisible box around an effect that tells the game whether it needs to be drawn.
**Simple:** Like a motion-sensor lamp aimed too low: it switches off while you're still standing there.

### shell casing ejection (brass)
**Meaning:** Spawning small physics objects or mesh particles that fly from a weapon with each shot, with a delayed sound when they land. It adds weight to firing but is cosmetic, so casings are pooled and quickly removed.
**Usage:** "Pool forty casings and recycle the oldest; the minigun is allocating hundreds."
**Related:** object pooling, muzzle flash, mesh particles and particle collision, feedback layering
**Plain:** The little metal tubes that fly out of a game weapon when it fires.
**Simple:** Like popcorn kernels jumping out of the pan: not the point, but proof that something is happening.

### screen wipe and fade (iris wipe, fade to black)
**Meaning:** A full-screen effect such as a fade, wipe or shrinking circle that covers a scene change. It hides loading and moves of the camera and gives the player a moment to reorient.
**Usage:** "Hold the black for two more frames after the load, or you see the player snap into place."
**Related:** room-based camera, loading screen optimization, mask texture, UI animation
**Plain:** A short effect such as fading to black while the game switches from one place to another.
**Simple:** Like a theatre curtain: nobody should see the furniture being moved.
