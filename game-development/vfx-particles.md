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

### particle (single particle)
**Meaning:** One small element of a visual effect, usually a flat image or little mesh with its own position, velocity, size, color and lifetime. Alone it looks like little, but hundreds together read as smoke, sparks or rain.
**Usage:** "Each spark particle lives about half a second and shrinks as it fades."
**Related:** particle system, emitter, lifetime, billboard
**Plain:** A tiny piece of an effect. Lots of them together make things like fire, dust or snow.
**Simple:** One grain of confetti: easy to miss alone, a celebration by the handful.

### emission rate (spawn rate)
**Meaning:** How many new particles an emitter creates per second. Together with lifetime it sets how many are alive at once, which affects both the density of the effect and its performance cost.
**Usage:** "Halve the spawn rate and make the particles bigger, it looks the same and costs less."
**Related:** particle lifetime, burst emission, particle budget, overdraw
**Plain:** It is how fast an effect produces its little pieces: a trickle or a flood.
**Simple:** A tap: open it more and more water comes out each second.

### emission shape (cone, sphere, mesh emitter)
**Meaning:** The area or surface where particles appear, and often the direction they start moving. A cone suits jets and sprays, a sphere suits bursts, and a mesh shape lets particles rise from a character or object.
**Usage:** "Emit from the sword mesh so the flames follow the whole blade."
**Related:** emitter, particle velocity and gravity, emission rate, local vs world simulation space
**Plain:** It decides where an effect's pieces are born, such as from a point, a ball or the outline of a figure.
**Simple:** Different shower heads: one makes a narrow jet, another a wide round spray.

### particle velocity and gravity (particle forces)
**Meaning:** The motion settings of particles: a starting speed and direction, then forces that change it over time, such as gravity, drag and wind. Sparks arc and fall with gravity, while smoke is pushed upward and slowed.
**Usage:** "Add some drag, the sparks fly off like they're in space."
**Related:** emission shape, drag, noise and turbulence, particle collision
**Plain:** These settings say how fast the pieces fly and what pulls or slows them afterwards.
**Simple:** Throwing a handful of sand: it starts fast, then air slows it and it falls.

### particle looping and prewarm
**Meaning:** Looping makes an emitter repeat continuously, as for a torch or waterfall. Prewarm simulates one full cycle in advance, so the effect already looks filled when it first appears instead of starting from nothing.
**Usage:** "Turn on prewarm for the chimney smoke, it starts empty every time you enter the room."
**Related:** emitter, particle lifetime, burst emission, ambient effect
**Plain:** An effect can repeat forever, and can be set to look as if it had been running for a while when you first see it.
**Simple:** A fountain that was switched on before the guests walked in.

### local vs world simulation space (particles)
**Meaning:** A setting for which coordinates particles move in. In local space they stay attached to the emitter and move with it, as for a shield aura. In world space they stay where they were born, leaving a trail behind a moving object.
**Usage:** "Set the exhaust to world space, right now the smoke sticks to the car."
**Related:** emitter, particle trail, coordinate space, emission shape
**Plain:** It chooses whether the pieces of an effect travel along with their source or are left behind.
**Simple:** Passengers inside a moving bus travel with it, while the bus's exhaust stays on the road behind.

### noise and turbulence (particle turbulence)
**Meaning:** Smoothly varying random forces or offsets applied to particles so they swirl and wander instead of moving in straight lines. Strength and frequency control how far and how tightly they curl. It makes smoke, embers and magic feel alive.
**Usage:** "A touch of curl noise and the embers stop looking like they're on rails."
**Related:** curl noise, vector field, Perlin noise, particle velocity and gravity
**Plain:** It adds gentle, irregular wobbling so effects don't look mechanical.
**Simple:** Falling leaves drifting and spinning in gusts instead of dropping straight down.

### vector field
**Meaning:** In game effects, a 3D grid of directions and strengths that pushes particles as they pass through. Artists author or simulate it to make tornadoes, swirls and flowing streams that would be hard to animate by hand.
**Usage:** "Feed the dust into a vortex vector field and the tornado shapes itself."
**Related:** noise and turbulence, particle velocity and gravity, Niagara, flow map
**Plain:** An invisible set of little arrows in space that tells the floating pieces which way to go.
**Simple:** Wind patterns in a room: wherever a feather drifts, the air there decides its direction.

### particle sorting (particle draw order)
**Meaning:** Deciding the order in which see-through particles are drawn, usually far to near by distance from the camera, or by age. Wrong order makes smoke layers pop or look inside out. Additive effects don't depend on order.
**Usage:** "The smoke flickers when I circle it, turn on sort by view depth."
**Related:** alpha blending, additive blending, transparency sorting, overdraw
**Plain:** The game has to paint the see-through bits in the right order, or the back ones look like they're in front.
**Simple:** Stacking tinted glass panes: swapping which is on top changes what you see.

### explosion effect
**Meaning:** A layered game effect, typically a brief flash, an expanding fireball, lingering smoke, flying debris and a shockwave, often with light, camera shake and sound. Staggering the layers' timing sells the force more than adding particles does.
**Usage:** "Make the flash two frames and let the smoke hang longer, it'll hit harder."
**Related:** shockwave, camera shake, debris, flipbook
**Plain:** A game explosion is several effects played together: a bright pop, fire, smoke and flying bits.
**Simple:** A drum hit with a sharp strike first and a long rumble after.

### smoke effect (smoke puffs)
**Meaning:** Smoke built mostly from soft, semi-transparent sprites that drift, rotate, grow and fade. Flipbook textures and soft blending against geometry keep the sprites from looking like flat cards, and large overlapping ones can be costly to draw.
**Usage:** "Use fewer, bigger puffs with a flipbook, the overdraw on this smoke is killing us."
**Related:** flipbook, soft particles, overdraw, alpha blending
**Plain:** Game smoke is many fuzzy pictures that slowly swell and disappear.
**Simple:** Layers of thin cotton wool spreading apart until you can see through them.

### fire effect (campfire, torch)
**Meaning:** Flames made from animated sprites or shaders with scrolling noise, plus embers, smoke, heat distortion and a flickering light. The light on nearby surfaces does much of the work in making the fire feel real.
**Usage:** "The torch looks pasted on, add a flickering point light that matches the flames."
**Related:** flipbook, point light, heat distortion, emissive material
**Plain:** A game fire combines moving flame pictures, little sparks and a light that wavers.
**Simple:** A stage campfire: orange cloth, a fan and a flickering lamp together convince the audience.

### magic effect (spell effect)
**Meaning:** The visuals of an ability, built from glows, trails, particles and animated shapes in clear stages: wind-up, release, travel and impact. Color and shape language tell players which spell it is and where it will hit.
**Usage:** "Give the cast a longer wind-up so enemies can read it before it lands."
**Related:** telegraphing, anticipation, particle trail, VFX readability
**Plain:** The lights and sparkles for a spell, designed to show when it starts, where it goes and what it hits.
**Simple:** A magician's big arm movement before the trick: you know something is coming and where to look.

### healing and buff effect (status effect visuals)
**Meaning:** Visuals showing that a character is being healed or strengthened, such as rising particles, a ground ring or a soft glow. Lasting states should stay subtle and distinct from each other, often paired with an icon in the UI.
**Usage:** "Keep the buff aura low around the feet so it doesn't hide the animation."
**Related:** buff, status effect, aura, VFX readability
**Plain:** Little visual signals that show a character is getting better or stronger.
**Simple:** Green sparkles floating up say "recovering" the way a blanket and tea say someone is being looked after.

### dash and landing dust (dust puff)
**Meaning:** Small, short-lived clouds spawned when a character starts a dash, skids, jumps or lands. They add weight and make speed and timing easier to see, often with a few sprites and a color matched to the ground.
**Usage:** "Add a dust puff on landing, the jump feels floaty without it."
**Related:** game feel, squash and stretch, animation event, Physical Material
**Plain:** Tiny dust clouds at the feet that make running and jumping feel solid.
**Simple:** The cartoon puff left behind when a character sprints off.

### blood and hit gore effects (gore toggle)
**Meaning:** Splashes, decals and damage visuals that confirm hits, from stylized sparks to detailed gore. Many games offer a setting to reduce or recolor them, since age ratings and player preference differ by audience and region.
**Usage:** "Route all blood through one system so the gore toggle catches every effect."
**Related:** decal, age rating, hit feedback, accessibility settings
**Plain:** What the game shows when someone is hurt, with an option to tone it down.
**Simple:** A film with a family edit: the fight still happens, but the graphic parts are softened.

### portal effect
**Meaning:** The look of a gateway, usually a surface with a swirling or distorting shader, a glowing rim and particles pulled inward or thrown out. A portal that shows the other side also needs an extra camera rendering into a texture.
**Usage:** "Start with a scrolling swirl on a disc, we can add the see-through view later."
**Related:** distortion, UV scrolling, render target, emissive material
**Plain:** The swirling doorway effect that shows you can step through to somewhere else.
**Simple:** Water spinning down a drain, framed by a glowing ring.

### laser beam effect
**Meaning:** A visual line from a source to a hit point, usually a bright core inside a softer glow, with scrolling texture and sparks at the impact. The end point is updated from a raycast so the beam stops at whatever it strikes.
**Usage:** "The beam goes through walls, set the end point from the trace hit."
**Related:** raycast, beam weapon, bloom, line renderer
**Plain:** The glowing line of a laser that ends in sparks where it touches something.
**Simple:** A flashlight beam in fog that stops at the wall and makes a bright spot there.

### freeze and burn overlay (status material)
**Meaning:** A material layer blended over a character to show a status, such as frost spreading with an icy tint or glowing char lines for burning. A parameter drives the amount, so it can creep in and fade out.
**Usage:** "Drive the frost amount from the freeze timer so players see it thawing."
**Related:** status effect, Dynamic Material Instance, dissolve shader, noise texture
**Plain:** A temporary coating on a character that shows at a glance they are frozen or on fire.
**Simple:** Frost creeping across a car window and clearing again as it warms.

### VFX readability (visual clutter in effects)
**Meaning:** How easily players can still see enemies, dangers and their own character while effects are playing. Designers limit size, brightness and duration, give threats distinct colors and shapes, and tone down effects from allies in crowded fights.
**Usage:** "In four-player fights nobody can see the boss slam, dim other players' effects."
**Related:** telegraphing, visual hierarchy, particle budget, accessibility settings
**Plain:** Effects should look exciting without hiding what you need to see to play.
**Simple:** Confetti at a football match is fun until nobody can find the ball.
