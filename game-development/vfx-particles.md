### particle system (emitter)
**Meaning:** A system that spawns, updates and draws many small short-lived elements, such as sparks, smoke or dust, from emitters with rules for rate, lifetime, velocity, size and colour.
**Usage:** "The muzzle flash is three emitters: a flipbook flash, spark particles and a light."
**Related:** GPU particles, flipbook texture, effects cost

### GPU particles
**Meaning:** Particles spawned, simulated and sorted in compute shaders, allowing hundreds of thousands at once and collision against the depth buffer, but with little CPU-side gameplay access.
**Usage:** "Move the embers to GPU particles; on the CPU we can't go past 2,000 of them."
**Related:** particle system, compute shader / GPU compute, depth buffer

### VFX graph (Niagara-style node-based VFX)
**Meaning:** A node-based system for authoring effects, where artists build emitter spawn, update and render logic from modules and parameters instead of fixed particle settings.
**Usage:** "Expose the impact colour as a parameter in the VFX graph so gameplay can tint it per surface."
**Related:** particle system, GPU particles, visual scripting

### flipbook texture (sprite sheet animation)
**Meaning:** A texture holding a grid of animation frames that a particle or material steps through over time, often with motion-vector blending between frames to hide stepping.
**Usage:** "The explosion flipbook is only 16 frames; turn on motion-vector blending so it doesn't stutter."
**Related:** particle system, texture atlas, soft particles

### soft particles (depth fade)
**Meaning:** Fading particle opacity as it nears the scene depth behind it, so smoke and fog sprites don't show hard lines where they cut through geometry.
**Usage:** "The steam shows a hard line where it meets the floor; turn on soft particles with a 30 cm fade."
**Related:** depth buffer, blending / alpha blending, particle system

### real-time fluid simulation (grid or SPH)
**Meaning:** Simulating liquids or gases at interactive rates, on a grid in a local volume or with particles (SPH), for effects such as splashes, poured liquids or swirling smoke.
**Usage:** "The fluid sim runs in a 64-cube volume around the cauldron and we only render its surface."
**Related:** smoothed-particle hydrodynamics, smoke and fire simulation, GPU particles

### smoke and fire simulation (volumetric pyro)
**Meaning:** Simulated smoke and fire as density and temperature fields in a 3D grid, rendered by raymarching, either baked to flipbooks or volume textures or simulated live.
**Usage:** "Bake the big pyro to a VDB sequence; we only simulate the small campfires live."
**Related:** real-time fluid simulation, flipbook texture, participating media

### impact effects (surface impacts)
**Meaning:** The combined response to a hit, a particle burst, decal, sound and sometimes camera shake, chosen by the surface material that was hit.
**Usage:** "Bullets into wood should spit splinters and a dark hole decal; right now every surface throws concrete dust."
**Related:** decals, footstep surface system, hitstop, impact frame

### screen-space effects (screen-space techniques)
**Meaning:** The family of effects computed only from what is in the current frame's buffers, such as SSAO, SSR, SSGI and screen-space shadows; cheap, but blind to anything off-screen or hidden.
**Usage:** "That reflection vanishes when you look down because it's screen-space; the source just left the frame."
**Related:** post-process screen-space reflections, SSGI, screen-space shadows, hierarchical-Z (HZB)
